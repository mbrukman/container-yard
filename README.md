# Container yard

[![Containerfiles lint][container-yard-lint-image]][container-yard-lint-url]

[container-yard-lint-image]: https://github.com/mbrukman/container-yard/actions/workflows/lint.yaml/badge.svg?branch=main
[container-yard-lint-url]: https://github.com/mbrukman/container-yard/actions/workflows/lint.yaml?query=branch%3Amain

A collection of isolated / containerized applications.

## Motivation

Why isolate or containerize applications? Because various apps either have bugs
or features (you decide which) which may end up exfiltrating or deleting your
data. There are many examples, here are just a few well-publicized instances:

* 2026-Nov: [Coding Agents Copy Your Secrets to a Hidden File. Thousands Are on GitHub](https://apiiro.com/blog/coding-agents-leaking-secrets-github-dont-ask-again)
  * See also: [Hacker News](https://news.ycombinator.com/item?id=50407882) discussion
* 2026-Aug: [Nine AI coding agent incidents (in 2025–2026) that ended with deleted data](https://adversa.ai/blog/ai-coding-agent-incidents/)
* 2026-Jul: [Grok Build uploaded entire home directories, including SSH private keys, password manager database, etc. to cloud storage bucket](https://simonwillison.net/2026/Jul/15/grok-build/)
  * See also: [The Register](https://www.theregister.com/ai-and-ml/2026/07/14/musk-promises-purge-after-grok-build-caught-sending-entire-repos-to-the-cloud/5271123) article
* 2026-Jun: [Coding Agent Horror Stories: The `rm -rf ~/` Incident](https://www.docker.com/blog/coding-agent-horror-stories-the-rm-rf-incident/)
* 2015-Jan: [Moved `~/.local/share/steam`. Ran steam. It deleted everything on system owned by user.](https://github.com/ValveSoftware/steam-for-linux/issues/3671)
  * See also: [The Register](https://www.theregister.com/software/2015/01/17/scary-code-of-the-week-valve-steam-cleans-linux-pcs-if-youre-not-careful/1263309) article
* 2011-May: [install script does `rm -rf /usr` for ubuntu](https://github.com/MrMEEE/bumblebee-Old-and-abbandoned/issues/123)

## How to address this?

There are several ways of protecting your systems from bugs above; what they
have in common is limiting access and blast radius of untrusted applications.
For example, you can:

* `chroot` or FreeBSD Jail
* Bubblewrap sandboxing
* LXC/LXD system containers
* Podman, Docker, or other OCI container tools
* virtual machines

<details>
<summary>See a detailed comparison of various approaches</summary>

Each of these approaches has some pros and cons, some are heavier- or
lighter-weight than others. A full comparison of the similarities and
differences is beyond the scope of this README, but here's a brief overview:

| Tool                 | Category / Layer      | Primary Use Case                             | Privilege Required                          | Kernel / Isolation Tech                         | Image / Packaging              |
| :------------------- | :-------------------- | :------------------------------------------- | :------------------------------------------ | :---------------------------------------------- | :----------------------------- |
| **chroot**           | OS Primitive          | Basic filesystem isolation / recovery        | Root                                        | Filesystem root pointer change                  | Directory tree                 |
| **Bubblewrap**       | Sandbox CLI           | Desktop app sandboxing (e.g., Flatpak)       | Unprivileged (User namespaces)              | Linux Namespaces, Bind Mounts, Seccomp          | None (uses host mounts)        |
| **Firejail**         | SUID Sandbox CLI      | Easy CLI/desktop sandboxing with profiles    | SUID Root binary (drops privs after setup)  | Namespaces, Seccomp-bpf, AppArmor/SELinux       | None (uses host mounts)        |
| **FreeBSD Jail**     | System Container      | Full OS-level virtualization (BSD)           | Root                                        | FreeBSD kernel jail subsystem                   | Full base OS tree              |
| **systemd-nspawn**   | System Container      | Lightweight OS containers / testing on Linux | Root (or unprivileged via userns)           | Linux Namespaces, Cgroups, tmpfs/overlay        | Directory tree / raw disk img  |
| **LXC / LXD**        | System Container      | System containers (full Linux VMs-lite)      | Root or Unprivileged                        | Namespaces, Cgroups, AppArmor/SELinux           | OS rootfs tarballs/images      |
| **Docker**           | Container Engine      | Application/microservice deployment          | Root (via daemon) or Rootless               | Delegates to containerd + OCI runtime           | OCI / Docker Images            |
| **Podman**           | Container Engine      | Daemonless application containers            | Unprivileged (Rootless by default)          | Namespaces, Cgroups, OverlayFS (via crun/runc)  | OCI / Docker Images            |
| **containerd**       | High-Level Runtime    | Industry-standard container daemon (K8s)     | Root or Unprivileged (Rootless)             | Manages images/storage; delegates to OCI shim   | OCI Images                     |
| **CRI-O**            | K8s CRI Runtime       | Lightweight Kubernetes container runtime     | Root or Unprivileged (Rootless)             | Delegates to OCI runtimes (runc/crun)           | OCI Images                     |
| **runc**             | OCI Low-Level Runtime | Default reference OCI runtime (Go)           | Root or Unprivileged (Rootless)             | Namespaces, Cgroups, Seccomp, LSMs              | OCI Runtime Bundle             |
| **crun**             | OCI Low-Level Runtime | Fast, low-memory OCI runtime (C)             | Root or Unprivileged (Rootless)             | Namespaces, Cgroups, Seccomp, LSMs              | OCI Runtime Bundle             |
| **Sysbox**           | OCI System Runtime    | Run systemd, Docker, K8s inside containers   | Rootless (maps container root to host user) | User namespaces, procfs/sysfs virtualization    | OCI Runtime Bundle / Images    |
| **gVisor (runsc)**   | Sandboxed OCI Runtime | Untrusted multi-tenant workloads             | Root or Unprivileged                        | User-space kernel (Go) intercepting syscalls    | OCI Runtime Bundle / Images    |
| **Kata Containers**  | MicroVM OCI Runtime   | VM-level security for OCI containers         | Root / Hypervisor access (KVM)              | Lightweight MicroVM + dedicated guest kernel    | OCI Runtime Bundle / Images    |
| **Firecracker**      | MicroVM VMM           | Serverless functions & multi-tenant VMs      | Root / Hypervisor access (KVM)              | Minimalist Rust VMM + guest kernel              | Raw kernel + ext4 rootfs image |
| **Virtual Machines** | Full Hypervisor       | Strongest isolation / running different OSes | Root / Hypervisor access (e.g., KVM)        | Hardware virtualization (VT-x/AMD-V) + guest OS | Disk images (QCOW2, VMDK, ISO) |

</details>

## Approach in this repo

We started with containerizing with Podman since it's using unprivileged
rootless containers, and also it's a fully open-source approach, but you can
use Docker as a drop-in replacement.

We are evaluating providing configs with other options as well, but you should
at least be using one of the tools above to isolate the third-party
applications you run on your machine from the rest of your system.

## Containerized applications in this repo

* [Antigravity](antigravity) by Google

## License

Apache 2.0; see [`LICENSE`](LIENSE) for details.
