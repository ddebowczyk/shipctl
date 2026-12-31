# How Pi Roam runs coding agents in Gondolin sandboxes

Pi Roam lets a session choose a local Linux micro-VM as its working machine.
The agent keeps its usual coding tools. Its shell, file operations and programs
run in the guest. The Pi Roam server owns the VM and decides who can use it.

This is a source review of [badlogic/pi-roam-gondolin][repo] at `ab1218c`,
inspected on 2026-12-24 and recorded on 2026-12-31. The [package manifest][pkg]
identifies plugin 0.1.0, Pi Roam 1.11, Gondolin 0.15.0 and pi-env 1.11.0.
The review did not include a VM boot, test run or independent security audit.

## A session working on Exen

Suppose a developer creates a Gondolin sandbox under **Settings → Machines**
and selects it under **Where it works** for a session. This example replaces
the default network list and adds a folder and a credential.

| Setting | Example |
| --- | --- |
| Host directory | `~/projects/exen` |
| Guest directory | `/workspace/exen`, read/write |
| HTTP(S) hosts | `github.com`, `api.github.com`, `registry.npmjs.org` |
| Credential | `GITHUB_TOKEN` for `api.github.com` only |
| VM defaults | 2 CPUs, 2 GiB RAM, 8 GiB disk, 15 minutes idle |

The agent can edit source files, install dependencies and run tests as root
inside Alpine Linux. The [default settings][contract] start with no host
folders or secrets and a list of common development hosts. New folder links
default to read-only in the [setup UI][setup].

**A writable mount changes the host checkout directly.** Deleting a file
under `/workspace/exen` removes the host file too. Resetting the guest disk
cannot undo that change. A disposable checkout or a separate worktree would
keep those edits away from the developer's current working tree.

## The path of a command

Pi Roam supplies sessions, tools, permissions and the UI. Gondolin runs the
micro-VM and mediates filesystem and network access. The pi-env daemon in the
guest handles commands, terminals and file operations. This plugin connects
those pieces through Pi Roam's machine interfaces.

```text
Session worker                         Pi Roam server
  Agent tools                          Files and terminals
      |                                       |
  MachineEnvs                            MachineHosts
      |                                       |
      +----------- ticketed local relay ------+
                             |
                     Server-owned VM
                             |
                    pi-env in the guest
                      /              \
           Guest disk and mounts    HTTP(S) policy
```

1. The [worker][worker] registers the sandbox as an execution environment.
   For a command such as `npm test`, it asks the server for a connection
   target. The [server connector][connector] uses the same relay for Files
   and terminals.
2. [Target admission][targets] checks the session agent's **Work** permission
   in that workspace. The server returns a local socket address and a ticket
   scoped to the holder and sandbox.
3. The [relay][relay] accepts the ticket and a pi-env session token. The
   [runtime][runtime] checks permission again when opening the channel. If
   the agent loses Work, the runtime closes its active and opening channels.
4. The [VM manager][vms] starts or reuses the sandbox's VM and launches
   `pi-env serve` inside it. The daemon exchanges bytes over standard input
   and output. The worker receives the command result through the relay.

Several sessions can share a sandbox. They get separate connections to the
same guest and disk. Revoking a session's connection and stopping the whole
VM are separate operations.

## What the sandbox controls

### Files and network

[Mount validation][settings] checks host paths and excludes Pi's own data and
state directories and their parents. At startup the VM manager wraps read-only
mounts in Gondolin's read-only provider.

The [network policy][network] requires explicit HTTP(S) hooks on every VM
and requests blocking of internal address ranges. An empty host list becomes
`deny-all.invalid` so an omitted list cannot trigger a permissive default.
The plugin keeps the virtual network device enabled. Its [design notes][setup]
explain the reason for this choice on the pinned krun backend. Git access to
external hosts uses HTTPS.

### Credentials

A person enters a secret in Settings. The [store][store] persists a reference
to Pi's vault. At startup the runtime supplies the value and permitted hosts
to Gondolin. The guest receives a placeholder.

```text
Guest sends Authorization: Bearer <placeholder>
  → Gondolin checks the destination
  → For api.github.com, it substitutes the real token
  → The destination receives the authenticated request
```

The agent can exercise the token's permissions at that destination. Restricting
which hosts receive the token still leaves the token's own scope important.

### Administration

The [agent tools][tools] distinguish working in a machine from administering it.
The [permission contract][contract] assigns Inspect and Manage to Admin by
default. Creating, reconfiguring or resetting a sandbox also requires Work on
the host machine, called **This device** in Pi Roam.

| Tool | Purpose |
| --- | --- |
| `config` | Read settings and VM state without secret values |
| `make`, `configure` | Create a sandbox or change its settings |
| `start`, `stop`, `restart` | Control the running VM |
| `reset` | Replace the guest system disk |
| `try-it` | Run diagnostics in the guest |

## What survives a stop

A first use prepares the [pinned image][image] and creates a per-sandbox
`qcow2` system disk. The server keeps at most one VM running per sandbox.
[Protocol activity tracking][frames] keeps it alive during a command, an
attached terminal or a running program. After an idle stop, the next request
starts it again.

| Resource | After a normal stop and restart |
| --- | --- |
| Installed packages, `/root`, `/etc` | Kept on the guest system disk |
| Linked project files | Kept on the host |
| Processes and terminal sessions | Ended |
| `/tmp`, `/var/tmp`, `/var/cache`, `/var/log` | Cleared |

Reset replaces the guest disk from the image. Deleting the sandbox also
removes its stored secrets. See the [VM lifecycle implementation][vms].

## Reading the repository

Start with the [contract][contract] and [server composition][server]. Follow
the [worker][worker] through the [runtime][runtime] into the [VM manager][vms].
Then read the [end-to-end test][e2e] for the expected session behavior.

| Question | Other useful entry points |
| --- | --- |
| How do users define a machine? | [Web registration][web], [form][form] |
| How are changes saved? | [Sandbox operations][sandbox], [drafts][drafts] |
| Who opens and closes connections? | [Worker connections][connections] |
| Which hypervisor and guest binary run? | [Backend][backend], [daemon][daemon] |
| What do the tests exercise? | [Network policy][nettest], [VM tests][vmtest] |

## Implication for Shipctl

The reusable idea is to let a session select a machine while a separate
component owns execution and enforces access. That keeps the choice of local,
SSH or VM execution out of individual coding tools. The Exen example also
shows why **where a command runs** and **which files it can change** deserve
separate controls. This is a design observation for Shipctl. The review covered
only the Pi Roam plugin.

[repo]: https://github.com/badlogic/pi-roam-gondolin/tree/ab1218c2a18ec5bd6d43a913c4c11afb6e4ebf4e
[pkg]: https://github.com/badlogic/pi-roam-gondolin/blob/ab1218c2a18ec5bd6d43a913c4c11afb6e4ebf4e/package.json
[contract]: https://github.com/badlogic/pi-roam-gondolin/blob/ab1218c2a18ec5bd6d43a913c4c11afb6e4ebf4e/contract.ts
[setup]: https://github.com/badlogic/pi-roam-gondolin/blob/ab1218c2a18ec5bd6d43a913c4c11afb6e4ebf4e/README.md
[worker]: https://github.com/badlogic/pi-roam-gondolin/blob/ab1218c2a18ec5bd6d43a913c4c11afb6e4ebf4e/worker.ts
[connector]: https://github.com/badlogic/pi-roam-gondolin/blob/ab1218c2a18ec5bd6d43a913c4c11afb6e4ebf4e/connector.ts
[targets]: https://github.com/badlogic/pi-roam-gondolin/blob/ab1218c2a18ec5bd6d43a913c4c11afb6e4ebf4e/targets.ts
[relay]: https://github.com/badlogic/pi-roam-gondolin/blob/ab1218c2a18ec5bd6d43a913c4c11afb6e4ebf4e/relay.ts
[runtime]: https://github.com/badlogic/pi-roam-gondolin/blob/ab1218c2a18ec5bd6d43a913c4c11afb6e4ebf4e/runtime.ts
[vms]: https://github.com/badlogic/pi-roam-gondolin/blob/ab1218c2a18ec5bd6d43a913c4c11afb6e4ebf4e/sandboxes.ts
[settings]: https://github.com/badlogic/pi-roam-gondolin/blob/ab1218c2a18ec5bd6d43a913c4c11afb6e4ebf4e/settings.ts
[network]: https://github.com/badlogic/pi-roam-gondolin/blob/ab1218c2a18ec5bd6d43a913c4c11afb6e4ebf4e/network.ts
[store]: https://github.com/badlogic/pi-roam-gondolin/blob/ab1218c2a18ec5bd6d43a913c4c11afb6e4ebf4e/store.ts
[tools]: https://github.com/badlogic/pi-roam-gondolin/blob/ab1218c2a18ec5bd6d43a913c4c11afb6e4ebf4e/agent-tools.ts
[image]: https://github.com/badlogic/pi-roam-gondolin/blob/ab1218c2a18ec5bd6d43a913c4c11afb6e4ebf4e/image.ts
[frames]: https://github.com/badlogic/pi-roam-gondolin/blob/ab1218c2a18ec5bd6d43a913c4c11afb6e4ebf4e/frames.ts
[server]: https://github.com/badlogic/pi-roam-gondolin/blob/ab1218c2a18ec5bd6d43a913c4c11afb6e4ebf4e/server.ts
[e2e]: https://github.com/badlogic/pi-roam-gondolin/blob/ab1218c2a18ec5bd6d43a913c4c11afb6e4ebf4e/test/e2e.test.ts
[web]: https://github.com/badlogic/pi-roam-gondolin/blob/ab1218c2a18ec5bd6d43a913c4c11afb6e4ebf4e/web.tsx
[form]: https://github.com/badlogic/pi-roam-gondolin/blob/ab1218c2a18ec5bd6d43a913c4c11afb6e4ebf4e/sandbox-form.tsx
[sandbox]: https://github.com/badlogic/pi-roam-gondolin/blob/ab1218c2a18ec5bd6d43a913c4c11afb6e4ebf4e/sandbox.ts
[drafts]: https://github.com/badlogic/pi-roam-gondolin/blob/ab1218c2a18ec5bd6d43a913c4c11afb6e4ebf4e/drafts.ts
[connections]: https://github.com/badlogic/pi-roam-gondolin/blob/ab1218c2a18ec5bd6d43a913c4c11afb6e4ebf4e/connections.ts
[backend]: https://github.com/badlogic/pi-roam-gondolin/blob/ab1218c2a18ec5bd6d43a913c4c11afb6e4ebf4e/backend.ts
[daemon]: https://github.com/badlogic/pi-roam-gondolin/blob/ab1218c2a18ec5bd6d43a913c4c11afb6e4ebf4e/daemon.ts
[nettest]: https://github.com/badlogic/pi-roam-gondolin/blob/ab1218c2a18ec5bd6d43a913c4c11afb6e4ebf4e/test/network.test.ts
[vmtest]: https://github.com/badlogic/pi-roam-gondolin/blob/ab1218c2a18ec5bd6d43a913c4c11afb6e4ebf4e/test/vm.test.ts
