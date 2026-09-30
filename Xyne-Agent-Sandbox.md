Xyne Agent Sandbox gives an AI agent a safe place to run code that nobody has reviewed: shell commands, containers, a real browser, or a whole development environment. Every sandbox is a micro-VM with its own kernel. It is ready in seconds because it was prepared ahead of time. A network wall lets it reach only the destinations we approve. When the session ends, the sandbox is destroyed along with everything in it.

# What is Xyne Agent Sandbox and why does it matter?

An agent that writes and runs code needs a computer. The code it runs is untrusted by definition: generated on the fly, pulled from package registries, or asked for by a user. Running that code next to production services is a risk.

Xyne Agent Sandbox gives that code a place to run on our own infrastructure, built around three promises:

| Promise | What it means | How it is kept |
|---|---|---|
| **Contained** | Code in a sandbox cannot touch the host or other workloads | Every sandbox is a micro-VM with its own kernel |
| **Fenced** | Code in a sandbox can only reach destinations we approve | A default-deny network wall with one controlled exit |
| **Instant** | An agent never waits for a sandbox to boot | Sandboxes are prepared ahead of time and handed out on request |

The whole design follows from one idea:

> **Build the environment once. Photograph it. Hand out copies. Keep a few ready so nobody waits.**

# How do the pieces fit together?

![Xyne Agent Sandbox overview](images/overview.svg)

**Step 1 - Request**: The agent files a request for a sandbox with the control plane.

**Step 2 - Pick**: The sandbox controller takes one from the warm pool, a set of sandboxes that have already booted.

**Step 3 - Hand over**: The sandbox leaves the pool and belongs to that one session. The pool starts preparing a replacement.

**Step 4 - Use**: The agent sends commands, files and browser actions through the sandbox router, which finds the sandbox by name. A person can watch the screen or open an editor through the same router.

Traffic from the sandbox to the outside world passes a single egress proxy, which allows approved domains only.

# How does a session work?

A session is one agent's use of one sandbox. It has three phases: get one, use it, give it back.

![Session sequence](images/sequence.svg)

**Step 1 - Request a sandbox**: The agent does not start a machine. It files a *claim* with the control plane, which is built on the open-source [agent-sandbox](https://github.com/kubernetes-sigs/agent-sandbox) controller for Kubernetes: "I need one sandbox of this kind." A claim is a record, not a process, so filing one is instant.

**Step 2 - Adopt a warm one**: The controller watches for claims. When one arrives, it takes a sandbox that has already booted from the warm pool and assigns it to the claim. Nothing is created on the request path.

**Step 3 - Replenish**: The pool is now one short, so it prepares a replacement in the background. The agent checks its claim until the claim names its sandbox. From then on, that name is all the agent needs.

**Step 4 - Use it through the router**: Every command, file transfer and browser action goes to the sandbox router with the sandbox's name attached. The router finds where that sandbox runs and forwards the request. The agent never learns a network address, so it can only reach sandboxes by name, through a single door.

**Step 5 - Release**: The agent deletes its claim, and the control plane destroys the sandbox: the VM, its disk and every process in it. The next session starts from the same known-good copy, so nothing carries over.

Separating the *request* (the claim) from the *machine* is what makes the rest possible. Machines can be prepared before anyone asks. The agent can only file and delete claims and can never touch the machines directly. Deleting the claim is the single action that ends a session and cleans up after it.

# Why is every sandbox a micro-VM?

![Containers vs micro-VMs](images/isolation.svg)

A container is a fenced-off group of processes, but all containers on a machine share **one kernel** with the host. The kernel is the most privileged software on the machine. If code inside a container finds a bug in it, nothing else stands between that code and the host or every neighbouring workload. Container runtimes have had real escapes of exactly this kind, such as the [Leaky Vessels](https://labs.snyk.io/resources/leaky-vessels-docker-runc-container-breakout-vulnerabilities/) vulnerabilities. For code an AI agent just wrote or downloaded, that is not acceptable.

Each Xyne Agent Sandbox runs inside a **micro-VM**: a small, fast-booting virtual machine with **its own kernel**, separated from the host by hardware virtualisation ([KVM](https://www.linux-kvm.org/page/Main_Page)). The micro-VMs come from the open-source [Kata Containers](https://katacontainers.io/) runtime. To the scheduler a sandbox looks like an ordinary container; a Kubernetes [RuntimeClass](https://kubernetes.io/docs/concepts/containers/runtime-class/) tells it to launch a VM instead. This gives two walls instead of one. Breaking out of the container only lands code in its own throwaway VM. From there, it would still have to break the hardware isolation between the VM and the host.

**Proof, not assumption**: The kernel inside a sandbox reports a different version from the host's. Two different kernels can only mean a real VM. We treat this as a mandatory check, because a sandbox that silently skipped the VM would be a plain container.

**Root is fine inside**: The VM is the wall, not the container. Code can be root, and a full Docker engine can run in privileged mode, because that power applies only to a guest kernel that belongs to one disposable sandbox.

| Layer | What it stops |
|---|---|
| Own kernel per sandbox | Kernel exploits reaching the host |
| Dedicated machines | Sandboxes sharing a machine with platform services |
| No cluster credentials | Code talking to the orchestration system |
| No injected secrets | Sensitive values leaking into the sandbox |
| Inbound lock | Anything except the router and the agent connecting in |
| Default-deny outbound | Code reaching unapproved destinations |
| Disposable by design | Anything surviving the end of a session |

# Where can a sandbox connect?

![Network boundaries](images/egress.svg)

By default, **nothing**. A network wall around every sandbox, a Kubernetes [NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/), denies all traffic and opens exactly four exits:

| Exit | Why it exists |
|---|---|
| Name lookup | So names can be resolved at all |
| Package mirror | Fast, cached package installs ([Verdaccio](https://github.com/verdaccio/verdaccio)) |
| Egress proxy | The single path for all web traffic, checked by domain name ([Squid](https://www.squid-cache.org/)) |
| Git over SSH | Code hosting only, because SSH cannot go through a web proxy |

**Domains, not addresses**: Most of the internet sits behind shared content-delivery networks, so a package registry shares its addresses with thousands of unrelated sites. The egress proxy decides by **name**. An approved domain goes through. Anything else is refused, even when it shares the same network. The proxy only checks where a connection is going; it never opens encrypted traffic.

**Why both a wall and a proxy**: Programs use a proxy only because a setting tells them to, and untrusted code can ignore that setting. On its own, the proxy is advice. On its own, the wall works in addresses and cannot express "this domain but not its neighbours". Together, the wall blocks every direct path and makes the proxy **unavoidable**, and the proxy applies the domain rules.

**Silent drops**: The wall drops blocked traffic without replying, so a blocked connection simply waits until it times out. Probing code learns nothing about what lies beyond the wall.

# How does a sandbox start in seconds?

Two ideas work together. The **warm pool** takes the boot off the request path. **Golden images** take the setup out of the boot.

## Warm pools

![Warm pool lifecycle](images/warmpool.svg)

A warm pool holds sandboxes that have already booted and are waiting. Each sandbox moves through four states: **Booting**, then **Warm**, then **In use**, then **Destroyed**. When one is claimed, the pool is one short and boots a replacement at once. The slow part still happens, but in the background, before anyone asks.

Warm sandboxes hold capacity even when unused, so an autoscaler shrinks a pool to zero when its kind of sandbox is not in demand, and grows it back when requests return. The trade-off is explicit: the first request after a quiet period starts cold. Sandboxes in use are never touched.

## Golden images

![Golden image pipeline](images/golden.svg)

Some sandboxes need a full environment: source trees, installed dependencies, compiled artifacts, a seeded database. Preparing that on every boot would take a long time, so it is done **once**:

**Step 1 - Build once**: A build job installs the code, dependencies and tools onto a disk.

**Step 2 - The golden disk**: The result is a fully prepared environment.

**Step 3 - Photograph it**: The disk is frozen as a [volume snapshot](https://kubernetes.io/docs/concepts/storage/volume-snapshots/), several times over. The cloud [limits how often one snapshot can be copied](https://docs.cloud.google.com/compute/docs/disks/snapshot-best-practices), so several identical snapshots share the load when many sandboxes start at once.

**Step 4 - Hand out copies**: Each sandbox gets its own private, writable copy. At boot it only starts its services; nothing has to be installed.

On a schedule, the build job pulls the latest code, rebuilds, and **smoke-tests the result**. The new version is handed out only if the test passes, and the previous one is always kept for rollback.

The same control plane serves two kinds of sandbox. A **workspace sandbox** starts from a standard image with a Docker engine inside, for running arbitrary code and containers. A **project sandbox** starts from a project's golden image, for working inside a complete, pre-built dev environment.

# How do agents and people reach a sandbox?

![Access through the router](images/access.svg)

Sandboxes are short-lived, and their network addresses change every time. The **sandbox router** is the one stable entry point. A caller names the sandbox it wants, and the router works out where that sandbox runs.

| Caller | What it does | How it names the sandbox |
|---|---|---|
| AI agent | Runs commands, moves files | In a request header |
| Browser automation | Drives a real browser inside the sandbox | In a request header, over a long-lived WebSocket |
| Person | Watches the screen live or opens a code editor | In the link, because a browser address bar cannot set headers |

Browser automation, the live screen and the code editor all keep **one long-lived, two-way connection** open, a [WebSocket](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API). The agent drives the browser with [Playwright](https://playwright.dev/) over the [Chrome DevTools Protocol](https://chromedevtools.github.io/devtools-protocol/). The live screen is [noVNC](https://novnc.com/), and the editor is [code-server](https://github.com/coder/code-server), VS Code running in the browser. The router carries WebSocket connections as well as ordinary requests, and it is the only kind of router behind the entry point, so a connection can never land on one that cannot serve it. Every view runs inside the sandbox's own isolation and network boundaries, so opening a view onto a sandbox never opens a path out of it.

# What principles shaped the design?

**The boundary is structural, not a setting**: A sandbox is safe because of what it is, not because of a flag asking code to behave. An environment variable is not a security control.

**Nothing slow on the request path**: Booting, installing and building all happen before a request arrives.

**Everything is disposable**: One sandbox serves one session and is then destroyed. Nothing is cleaned up for reuse, nothing drifts, and nothing is left behind.

**Positive checks over silent success**: The dangerous failures are quiet ones: a skipped VM, a size setting that is silently dropped, a connection that hangs. Every critical property is checked directly. "No error" is never taken as proof.

**"Finished" is not "correct"**: A build that reports success is promoted only after a smoke test of what it actually produced.

**Selectors are contracts**: Routing rules are specific enough that no component can join by accident and quietly take traffic.

**Pin what guards untrusted code**: The isolation layer never changes by surprise during an upgrade.

**Write it down**: Anything that works only because of history, such as a hand-granted permission or data seeded long ago, is captured in configuration.

# Frequently asked questions

**Can code running in a sandbox escape to the host?**
It lands in its own throwaway VM. Reaching the host would also mean breaking hardware virtualisation.

**Does every sandbox get VM isolation?**
Yes. There is no path that falls back to a shared kernel, and a kernel check confirms each VM.

**Can a sandbox run Docker safely?**
Yes. The Docker engine's elevated permissions apply only inside the sandbox's own VM.

**Does software behave as it would on a normal Linux machine?**
Yes. The guest runs a real Linux kernel, and nothing is emulated at the system-call level.

**Can a sandbox reach internal systems or credentials?**
No. It gets no cluster credentials and no injected secrets, and internal domains are not on its allowlist.

**What if code ignores the proxy setting?**
It gets nowhere. The wall blocks every direct path, so the proxy is the only way out.

**Where do the code and data live?**
On our own infrastructure. Nothing leaves our cloud account.

**How big can a sandbox be, and how many can run at once?**
Both are set in configuration. The only ceiling is the capacity we choose to run.

**How long can a session last?**
The platform imposes no session timeout. A sandbox lives exactly as long as its claim.

**Can a sandbox lose files or processes in the middle of a session?**
No. A sandbox is never suspended while its claim exists.

**Do idle warm sandboxes cost money?**
Only while there is demand. Pools shrink to zero when nobody is asking for them.

**Can a person see what the agent is doing?**
Yes. A person can watch the screen live or open a code editor from a web browser.

---

**Xyne Agent Sandbox** · Contributors: [@shivral](https://github.com/shivral), [@anuragdvd](https://github.com/anuragdvd), [@gyash1512](https://github.com/gyash1512)

Questions: [xyne@juspay.in](mailto:xyne@juspay.in)
