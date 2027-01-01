# ObfuscationProject plan

Workspace-level execution plan, written 2026-10-24 from the architecture
review. Component plans: ObfuscationKernel `docs/PLAN.md`, ObfuscationOS
`docs/PLAN.md`, SysToolchain `PLAN.md`, ObfuscationRepo `PLAN.md`,
ObfuscationEvidence `PLAN.md`. The target and the M0–M12 exit gates are in
ObfuscationOS `docs/plans/README.md`; nothing here closes a gate.

## Rules

- Paired worktrees under `wt/`: `python3 scripts/wt_pair.py --topic NAME` creates
  `wt/kernel-NAME` and `wt/os-NAME` (`--os-topic`/`--os-kind` when the OS
  branch differs, as in every P2 pair); the OS side consumes the kernel side's
  SDK export. A worktree lives at most 4–6 weeks.
- Fast lane everywhere: x86_64, arm32 (32-bit), ppc (big-endian). Full ten
  profiles before merging architecture-sensitive work.
- Evidence goes to ObfuscationEvidence, never into a product tree.
- `manifest.json` pins the component commits that were validated together;
  `python3 scripts/sync.py --pin` after each promotion.

## P0: baseline (done 2026-10-24, audited 2026-10-25)

| Item | Result |
| --- | --- |
| Land five weeks of uncommitted work | Kernel `chore/land-2026-10` (10 subsystem commits), OS `chore/land-2026-10` (8 area commits), tag `sdk-abi74-uapi0.16` in both |
| Umbrella repository | This repository: manifest, `scripts/sync.py`, `scripts/wt_pair.py`, `scripts/workspace.py` (`sdk-all`, `distro-all`, `matrix`) |
| Evidence tree | Moved to `ObfuscationEvidence/archive/` (ignored), small text evidence versioned, `build` symlink keeps historical paths valid |
| Build hygiene | SimpleFS rescue image fits without a format change (F1); CI consumes the SysToolchain release archives (installed package cached per architecture, job timeouts), runs a three-architecture fast lane and exports SDK artifacts; xmake layout documented |
| Documentation | 133 per-slice notes moved to `docs/qualification/` in both repositories; stale ABI/QEMU/profile statements fixed; progress log frozen; `STATUS.md` generated from the ledger; decision records 0001–0003 |
| Clutter | Root `.git`, `.agents`, `.codex`, `.aws`, `.xmake`, `rename-uncertainty-attempt-01` and the empty `modules/system-apps` removed; empty `.agents`/`.codex` in Kernel and OS removed |

Audit of 2026-10-25. Pins, tags, the ledger-generated `STATUS.md`, the decision
records and the evidence layout were re-checked; the local fast lane (x86_64,
arm32, ppc) and the x86_64 ext4 and SimpleFS boots pass. The CI row had never
held: no Kernel or OS run had completed since May.

- SysToolchain `v0.1.0` failed in all ten jobs at the static QEMU + SDL2 link,
  and the package source build failed at the xmake-repo libsdl2 install and then
  hung every job for six hours. QEMU now links the host GLib, Pixman and SDL2
  dynamically with `--without-default-features`; the release job declares
  `python3-tomli` and `gawk`; the recipe's source fallback uses host development
  files. All ten archives were built, verified and relocated in `ubuntu:22.04`.
- Kernel and OS resolve the release archives, CI installs the QEMU runtime
  libraries and jobs time out after 60–90 minutes.
- The pinned QEMU 10.2.0 enforces alignment for MMU-off (Device memory)
  accesses, which exposed unaligned accesses in Arm kernel code: aarch64 and
  arm32 stopped at boot. Fixed with `-mstrict-align` / `-mno-unaligned-access`;
  all ten kernel profiles pass `xmake test` on the packaged QEMU, and x86_64 and
  arm32 pass every OS CI step on it.

SysToolchain `v0.1.0` was published on 2026-10-25 (ten archives with checksums,
built by the release workflow) and the Kernel CI passes on all ten profiles.

The OS `artifact-test` step then failed in CI (19 of 1268 tests read the sibling
kernel checkout; four suites assumed x86_64). Suites that need the checkout now
skip without it and run in the workspace lane (`workspace.py cross-tests`), and
the OS CI passes on x86_64 and arm32. The ppc distro step was refused at startup
because `qemu-distro` never selected the e500v2 profile that native PPC ELF
admission requires; it now does, and the full OS CI fast lane passes on the
pinned QEMU 10.2.0 (QEMU 8.2 still stops after timer preemption on ppc).

The standalone kernel qualification scripts now carry the same Arm alignment
flags.

Still open: the journalled-image dependency on a Linux kernel image (OS `fix/mkfs-e2fsprogs`,
needs an e2fsprogs package, P2); and the code refactors below.

## P1: foundations

| Worktree | Component | Size | Depends on |
| --- | --- | --- | --- |
| `feat/mm-general` | Kernel (paired OS `chore/sdk75-consumer`) | XL | P0 |
| `feat/irq-wait-time` | Kernel | L | mm-general |
| `refactor/ext4-layout` | Kernel (paired OS `refactor/ext4-layout`) | M | — (align ABI at merge) |
| `refactor/user-runtime-split` | Kernel | M | — |
| `feat/musl-primary` | OS (freestanding-GCC fallback until the SysToolchain 0.2.0 musl family) | L | mm-general |

Merged: `refactor/user-runtime-split` (kernel PR #1, tag `p1-user-runtime-split`,
ABI 74); `feat/mm-general` with OS `chore/sdk75-consumer` (kernel PR #2, OS PR #4,
tag `sdk-abi75-uapi0.16` in both, module ABI 75); `refactor/ext4-layout` with OS
`refactor/ext4-layout` (kernel PR #3, OS PR #5, tag `sdk-abi76-uapi0.16` in both,
module ABI 76); OS `feat/musl-primary` (OS PR #6, tag `p1-musl-primary`, against
the ABI 76 kernel): BusyBox 1.37.0 on static musl as `/bin` on ten profiles,
guest sh gate on eight. Its exit gate waits for kernel work on `execve`
argv/envp limits and ENOEXEC, the 128-inode ext4 node cache, path component
length, device nodes, unrouted syscalls and MIPS signal-handler resume (OS
`docs/qualification/MUSL_USERLAND.md`).

Review of 2026-10-28: the workspace fast lane (kernel build, `xmake test`, SDK
export, OS consumer, cross-tests) passed on x86_64, arm32 and ppc. The
standalone QEMU execution probes, broken by `feat/mm-general`, were restored and
the runtime-split ratchet and the P1 hosted suites run in CI (Kernel PR #9).
Filed: Kernel #4–#8, OS #7 (musl userland not in CI), SysToolchain #1
(powerpc-eabi without the soft-float multilib).

Merged 2026-10-29: Kernel `chore/hosted-runners` (PR #10, issue #5, every
hosted runner classified and run in CI), `fix/mips-signal-resume` (PR #11,
#8), `fix/ext4-node-cache` (PR #12, #7) and `feat/linux-personality` (PR #13,
#6, module ABI 77 for all four), with OS `fix/ext4-node-cache` and
`feat/linux-personality` (OS PRs #8 and #9); tag `sdk-abi77-uapi0.16` in both.
On ten profiles the musl `/bin` passes 54 sh checks and the BusyBox gate
suite except 8 reviewed failures (31-byte path components). Receipts:
ObfuscationEvidence `receipts/ObfuscationKernel@6968183/feat/linux-personality/`
and `receipts/ObfuscationOS@9d9bae5/feat/linux-personality/`.

Merged 2026-10-31: Kernel `feat/irq-wait-time` (PR #14, issue #4, module ABI
78) with OS `feat/irq-wait-time` (OS PR #10); tag `sdk-abi78-uapi0.16` in both.
Interrupt controllers on ten profiles and the idle wait on interrupts; virtio
block, net and RNG (OS) and the kernel's input complete through interrupts from
the root mount on; Linux `ITIMER_REAL`, `alarm` and the `timer_create` family.
Exit gate: no device wait polled in a shell gate run on ten profiles, the
monotonic clock within 100 ppm of the host's (the PC TSC calibration was 500-700
ppm off and is fixed), timer interrupt latency measured for idle and user ticks
(kernel `docs/qualification/PLATFORM_INTERRUPTS.md`). A four-round pre-merge
review fixed the defects it found before the merge. Receipts: ObfuscationEvidence
`receipts/ObfuscationKernel@1249613/feat/irq-wait-time/` and
`receipts/ObfuscationOS@27ec4c0/feat/irq-wait-time/`. All five P1 worktrees are
merged; the BusyBox gate suite's 8 reviewed failures stay open.

Merged 2026-11-01: Kernel `feat/net-core` (PR #15, WT2.3, module ABI 79) with
OS `feat/net-services` (OS PR #11, the kernel pairing); tag
`sdk-abi79-uapi0.16` in both. The kernel answers ARP, neighbour discovery and
echo over IPv4 and IPv6, autoconfigures IPv6, routes and resolves egress, runs
a NewReno sliding-window TCP with reassembly, offers `AF_INET6` datagram and
stream sockets, and wakes TCP and UDP waiters through per-socket wait queues.
Exit evidence: on ten profiles the OS `net_probe` image passes the kernel link
probe under QEMU against a scripted external peer (gateway ARP, IPv4/IPv6
ping, SLAAC, 8 KiB TCP echo), also with 10 % TCP loss; the pinned QEMU has no
user-mode networking (kernel `docs/qualification/NET_CORE.md`, OS
`docs/qualification/NET_PROBE.md`). Receipts: ObfuscationEvidence
`receipts/ObfuscationKernel@956c7be/feat/net-core/`. OS WT2.3 services (netd,
DHCP, DNS, sntp, `ip`, the HTTP exit gate) stay open.

Merged 2026-11-07: Kernel `feat/smp-bringup` (PR #16, WT2.1, module ABI 80) with
OS `feat/smp-bringup` (OS PR #12, the kernel pairing); tag `sdk-abi80-uapi0.16`
in both. x86_64 (INIT-SIPI), aarch64 (PSCI) and rv64 (CLINT MSIP; M-mode, so no
SBI HSM) start their secondaries; the other seven profiles report UP. Lifted
bring-up limits: Linux identity/clock and ext4 regular-file syscalls run as
kernel sections without the big lock, device lines route to any CPU (GICv2,
PLIC, x86_64 I/O APIC), futex user words are atomic, x86 APs are admitted only
after a verified TSC handshake, user TLB entries carry per-CPU ASIDs/PCIDs,
exec evicts siblings only after its fallible steps, and secondaries can be
stopped and restarted. Exit evidence under QEMU 10.2 TCG: 2-4 vCPU concurrent
file/socket/fork stress on the three profiles with section overlap, hotplug
cycles and futex atomicity gates, and the native OS distro on all ten profiles
(kernel `docs/qualification/SMP_BRINGUP.md`, OS
`docs/qualification/SMP_STRESS.md`). Receipts: ObfuscationEvidence
`receipts/ObfuscationKernel@bf3c63c/feat/smp-bringup/` and
`receipts/ObfuscationKernel@f69c5c5/feat/smp-bringup/`. Other kernel work stays
under the big lock; x86 PCIDs and `IA32_TSC_ADJUST` are unexercised under TCG.

Merged 2026-11-16: Kernel `feat/tty-jobctl` (PR #17, WT2.2, module ABI 81, UAPI
0.17.0); tag `sdk-abi81-uapi0.17` on the kernel merge. The kernel gains termios,
N_TTY, job control, controlling terminals and devpts (kernel
`docs/modules/tty.md`). Receipts: ObfuscationEvidence
`receipts/ObfuscationKernel@86423f5/feat/tty-jobctl/` and `@d07b8a3`. Its OS
consumer change set landed on OS main through `feat/net-socket-gaps` (below);
OS `feat/getty-login` followed (below).

Merged 2026-11-26: Kernel `feat/net-socket-gaps` (PR #18, WT2.3 follow-up,
module ABI 82) with OS `feat/net-socket-gaps` (OS PR #13, which also carries the
ABI 81 consumer); tag `sdk-abi82-uapi0.17` in both. ICMP errors reach TCP
connections and connected UDP sockets, socket errors are reported once
(including `SO_ERROR`/`SO_TYPE`), poll/select work over TCP streams (ENOSYS
before) and polls over sockets sleep on their wait queues, and TCP
getsockname/getpeername are implemented. Exit evidence on ten profiles: kernel
`xmake test`, the OS `net_probe` link probe clean and with 10 % TCP loss, and
`qemu-distro --require-native` userland acceptance (kernel
`docs/qualification/NET_CORE.md`). Receipts: ObfuscationEvidence
`receipts/ObfuscationKernel@43ba0bb/feat/net-socket-gaps/`.

Merged 2026-11-26: Kernel `feat/net-socketcall` (PR #20, no ABI change) with OS
`feat/net-socketcall` (OS PR #15); tag `p2-net-socketcall` in both. TCP works
through legacy socketcall on i386, MIPS O32 and PowerPC (every selector, plus
getsockopt on UDP), sendto/recvfrom work on TCP streams, and connect binds an
unbound stream (ephemeral port). Exit evidence: the OS `net-socketcall` guest
fixture passes on i386, mips and ppc; ten-profile kernel `xmake test`,
`net_probe` (clean and 10 % loss) and `qemu-distro --require-native` stay green
(kernel `docs/qualification/NET_CORE.md`).

Merged 2026-11-26: OS `feat/getty-login` (OS PR #14, WT2.2, no ABI change; tag
`p2-getty-login`) with the kernel fix `fix/jobctl-native-stop` (PR #19, no ABI
change): a native SIGSTOP to a process in an orphaned process group was dropped
on mips/mips64. `/bin/getty` runs `login` and the shell on `/dev/pts/N`, `oksh`
has job control (`&`, `jobs`, `fg`, `bg`), and console login is the journalled
product image's default (other images keep the maintenance shell). Exit evidence
on ten profiles: the getty/login lane (two boots, job control on the pts,
hangup on logout, relogin), the 20-case guest TTY/session/job-control probe
(also in OS CI on x86_64, arm32 and ppc), oksh job control and
`qemu-distro --require-native` (OS `docs/qualification/GETTY_LOGIN.md`).
Receipts: ObfuscationEvidence `receipts/ObfuscationOS@b0fc7d1/feat/getty-login/`
and `receipts/ObfuscationKernel@72eb905/fix/jobctl-native-stop/`.

Merged 2026-12-09: Kernel `feat/net-socket-options` (PR #21, module ABI 83, UAPI
stays 0.17.0) with OS `feat/net-socket-options` (OS PR #16, the ABI 83
consumer); tag `sdk-abi83-uapi0.17` in both. Connect follows Linux's stream
states (EALREADY during the handshake, EISCONN once connected, the error or
ECONNABORTED after a failed attempt, which disconnects so the socket can
reconnect; a send without a connection is EPIPE), and getsockopt/setsockopt
cover SO_REUSEADDR, SO_KEEPALIVE, SO_SNDBUF, SO_RCVBUF, SO_ACCEPTCONN,
SO_PROTOCOL, SO_DOMAIN and TCP_NODELAY with Linux's ENOPROTOOPT and
level/length rules (stored flags do not change behaviour yet). Exit evidence:
the OS socketcall guest fixture reports `reconnect=pass options=pass` on i386,
mips and ppc; the ten-profile matrix (kernel `xmake test`, SDK export, OS
build, `net_probe` clean and with 10 % loss, `qemu-distro --require-native`)
passes (kernel `docs/qualification/NET_CORE.md`). `feat/smp-scaling` takes
module ABI 84 when it merges.

Merged 2026-12-10: OS `chore/musl-ci` (OS PR #17, closes OS #7, no ABI
change). CI builds musl 1.2.5 and BusyBox 1.37.0 from their pinned archives,
stages the ext4 userland image, boots it with `--require-native` and runs the
BusyBox gate on x86_64 and arm32 (54/54 sh checks; suite 134 pass, the 8
reviewed failures, 9 untested); ppc stays on the okcrt lane until SysToolchain
#1. The x86 BIOS disk boot gets `-m 512M` like every other profile (128 MiB
left `bzip2 -9` out of memory with the current debug kernel). The archive fetch
from busybox.net times out on runners at times; a mirror is still open.
Receipts: ObfuscationEvidence `receipts/ObfuscationOS@1da0b14/chore/musl-ci/`.

Merged 2026-12-10: OS `feat/net-services-userland` (OS PR #18, WT2.3 services,
no ABI change; tag `p2-net-services`). `netd`, `resolve`, `sntp`, `ip` and
`fetch` are static musl programs on a pure-C protocol library (DHCPv4 client
state machine, DNS, SNTP, HTTP/1.1, SHA-256), staged only when configured.
Exit evidence: the HTTP gate (netd, `ip`, DNS, sntp and three verified
fetches over IPv4, chunked through a CNAME and IPv6) passes 8/8 on ten
profiles, clean and with 10 % loss plus reordering, against the scripted
services peer (OS `docs/qualification/NET_SERVICES.md`). Still open: a
DHCP-acquired address needs kernel work (privileged ports for root, UDP
setsockopt and broadcast, a 0.0.0.0 source, user-space interface
configuration; an ABI change), so netd falls back to the static link. Receipts:
ObfuscationEvidence `receipts/ObfuscationOS@174dd16/feat/net-services-userland/`.

Merged 2026-12-13: Kernel `feat/net-config` (PR #22, WT2.3 follow-up, module
ABI 84, UAPI stays 0.17.0) with OS `feat/net-config` (OS PR #19); tag
`sdk-abi84-uapi0.17` in both. The kernel reconfigures IPv4 at run time (set
and clear the address, routes, link up/down, following Linux devinet/FIB rules
with one address per interface). Linux sockets gain the eth0 interface and
routing ioctls (SIOCGIFCONF through SIOCADDRT/SIOCDELRT). UDP gains setsockopt
with `SO_BROADCAST` and `SO_BINDTODEVICE`, broadcast send, a 0.0.0.0 source,
ports below 1024 for euid 0 only, and blocking sends. netd applies and renews
its DHCP lease and falls back to static; `ip addr|route|link` changes work.
Exit evidence: the services gate passes 8/8 on ten profiles with
`--require-dhcp`, clean and with 10 % loss plus reordering, and `--renew` 9/9
(OS `docs/qualification/NET_SERVICES.md`). Still open: no route listing or
rtnetlink, no native `SO_BROADCAST`, and netd is not yet supervised (WT3.5).
Branches pushed and awaiting merge restack from 84: `feat/smp-scaling` (kernel
PR #23 / OS PR #20, moves to 85), `feat/storage-durable` with
`fix/mkfs-e2fsprogs` (85), `feat/module-loader` with `feat/drivers-as-modules`
(86), `feat/display-input-uapi` with `feat/display-input-drivers` (87).
Receipts: ObfuscationEvidence `receipts/ObfuscationKernel@0940a47/feat/net-config/`
and `receipts/ObfuscationOS@411bd82/feat/net-config/`.

Merged 2026-12-14: Kernel `feat/smp-scaling` (PR #23, WT2.1 follow-up, module
ABI 85 over net-config's 84, UAPI stays 0.17.0) with OS `feat/smp-scaling` (OS
PR #20); tag `sdk-abi85-uapi0.17` in both. Work packages WP0a–WP7c and WP7d-0
take scheduling, waits, futexes, signals, the I/O families (fd, VFS, pipe,
AF_UNIX, PTY/tty, poll/select, UDP/TCP, the network poller), hotplug and
process reads off the big kernel lock. Per-CPU run queues, ranked locks with
depth asserts (`docs/modules/locking.md`) and an exact poll audit with
owed-wake marks support this. The section machinery is gone (`smp_sections`
became `smp_unlocked`; `=n` still forces everything under the BKL). net-config's
interface ioctls now run under the network service gate. The OS gains `/sys`
CPU hotplug, `chcpu` and an SMP stress probe that requires those calls to run
lock-free on two or more CPUs. Exit evidence: SMP stress matrix 24/24, 4-vCPU
repeats 12/12 with every check counter 0, `qemu-distro --require-native` 10/10,
the net-services DHCP gates on x86_64, arm32, ppc and rv64, and kernel CI 78/78
on GitHub (kernel `docs/qualification/SMP_SCALING_WP*.md`). Fixes found on the
way: a poll lost wakeup, an rv64 user-copy null Space walk, and two hosted
model-test races (`test_group_transition`). The native_vm CI job is split into
five two-profile jobs. Still open: WP7d (fork, clone, exec, exit, wait, setpgid,
setsid and credential setters under the BKL; `SMP_SCALING_WP7D.md`), a
per-process signal gate, and multi-threaded free calls. PRs open and awaiting
an ABI restack from 85: storage-durable (kernel PR #24 / OS PR #21) moves to 86,
module-loader (PR #25 / OS PR #22) to 87, and display-input (PR #26 / OS PR #23,
stacked on module-loader) to 88. Receipts: ObfuscationEvidence
`receipts/ObfuscationKernel@{f77358d,c651410,2015edc,3675b18,cf8126e,88451bb,29793c4}/feat/smp-scaling/`
and `receipts/ObfuscationOS@{a439ac4,2ec8a9a}/feat/smp-scaling/`.

Merged 2026-12-15: Kernel `feat/storage-durable` (PR #24, WT2.4, module ABI 86
over smp-scaling's 85, UAPI stays 0.17.0) with OS `fix/mkfs-e2fsprogs` (OS PR
#21); tag `sdk-abi86-uapi0.17` in both. The kernel's ext4 writer becomes
durable: a JBD2 ordered-mode journal with replay at mount, metadata checksums,
write-back through the page cache, and a clean seal at shutdown
(`docs/qualification/EXT4_DURABLE_WRITER.md`). The OS root is journalled ext4
made with a pinned e2fsprogs. Under the new locking, ext4 `concurrent_io()`
runs under the fs_provider gate (rank 18) with no new lock, housekeeping runs
in CPU 0's BKL-free window, `freeze_clean` stays under the BKL, and SpaceTable
takes arch_spaces. Exit evidence:
- hosted suite 171/0 and durable lanes 61 PASS;
- build-and-test 10/10 and SDK contracts 13/13;
- OS matrix 20/20 and OS unit tests 151;
- the pinned Linux ext4 round-trip gate (7 round trips, 14 replays);
- 4-vCPU durable runs on x86_64, aarch64 and rv64 with lock_violations=0;
- kernel CI 78/78 on GitHub, after one rerun of a shard whose x86_64 probe
  build failed on the runner and passed locally on ten profiles.

The SMP stress probe EIO seen during this work is not storage: it was the OS
Virtio block driver's 5 s request deadline retiring the disk during a host
flush stall (OS PR #24, `fix/smp-stress-eio`, open). Next in restack order:
module-loader (PR #25 / OS PR #22, ABI 87), then display-input (PR #26 / OS PR
#23, ABI 88). Receipts: ObfuscationEvidence
`receipts/ObfuscationKernel@{c231cb7,b036e34,992ef0c,750ea30,3b4dab2}/feat/storage-durable/`
and `receipts/ObfuscationOS@{e941829,e32a86a,5c2fd60,44aef91,3ae26f5}/fix/mkfs-e2fsprogs/`.

Merged 2026-12-15: Kernel `fix/firmware-handoff-inputs` (PR #27) and
`fix/native-probes` (PR #28) repair the four native QEMU probes (firmware
handoff, runtime frames, qualified memory, object isolation): they freeze the
headers their sources include, link the per-CPU and clock units, and use a 16 MiB
BIOS extent; 40/40 rows pass on ten profiles. Then Kernel `feat/module-loader`
(PR #25, WT2.5, module ABI 87, UAPI stays 0.17.0) with OS
`feat/drivers-as-modules` (OS PR #22); tag `sdk-abi87-uapi0.17` in both. The
kernel relocates and links ELF modules on ten profiles against an export table,
with dependency counts, unload refusal, file loads and an rv64 remote fence.i
code-sync; modules share lock state through `ok/core/kernel_state.hpp`. The OS
virtio blk, rng and net drivers are native modules loaded at boot, and the
durable root seals through the published block driver. Exit evidence:
- kernel build-and-test 70/70, module-loader gates 10/10, hosted models 20/20,
  hosted suite 172/0, SDK contracts 109 OK, durable lane 61 PASS;
- after merging main's probe fixes, the four native probes 40/40 and kernel CI
  78/78 on GitHub;
- OS qemu-distro 10/10 with `code_sync=pass`, SMP stress 6/6 on four CPUs,
  distro and musl-userland lanes pass;
- arm32 musl-shell needs more than CI's 300 s on this host about as often as main.
W^X for module sections is not done: no profile has per-page kernel mappings
yet. Next: display-input (PR #26 / OS PR #23, ABI 88), then the P3 shared musl
loader (`feat/shared-loader-support` / `feat/shared-musl-loader`, ABI 89).
Receipts: ObfuscationEvidence
`receipts/ObfuscationKernel@{256f52b,5493255,355d0be,f97e3aa,90b185d}/feat/module-loader/`,
`receipts/ObfuscationOS@{5c9afaf,f8849a6,8a4ad9e,9446df3}/feat/drivers-as-modules/`,
`receipts/ObfuscationKernel@8f1d187/fix/firmware-handoff-inputs/` and
`receipts/ObfuscationKernel@90dc0ab/fix/native-probes/`.

Merged 2026-12-16: Kernel `feat/display-input-uapi` (PR #26, WT2.6, module ABI
88 over module-loader's 87, UAPI stays 0.17.0) with OS
`feat/display-input-drivers` (OS PR #23); tag `sdk-abi88-uapi0.17` in both. The
kernel adds a seat0 UAPI: a seat lease, dumb buffers as page-pool files,
present with a software vblank, and input queues; blocked display and input
readers wait on `device_read` (wait reason 17) with owed wakes, and
Ctrl+Alt+Backspace revokes the lease back to the rescue GUI. Under the
smp-scaling locking, seat0 state stays under the BKL and `display_service` runs
in the runtime's housekeeping. The OS adds virtio-gpu, ramfb, virtio-input,
PS/2, xHCI and USB HID driver modules, acquired at boot under the BKL. Exit
evidence:
- kernel build-and-test 72/72, hosted models 20/20, hosted suite 173/0, SDK
  contracts 11/11, durable sanitize lane, kernel CI 78/78 on GitHub;
- the four native probes 40/40 after merging main's probe fixes;
- OS ten-profile qemu-distro and seat0 gate 10/10, four-CPU seat0 and SMP
  stress on x86_64, aarch64 and rv64 6/6 with every SMP check counter at 0,
  distro and musl-userland lanes pass.
USB HID on Arm and RISC-V, and W^X for module sections, remain open. This closes
the P2 table. Next: the P3 shared musl loader (`feat/shared-loader-support` /
`feat/shared-musl-loader`, to restack to ABI 89), `feat/packages-installer`
and `feat/compositor` (first increments on unmerged branches).
Receipts: ObfuscationEvidence
`receipts/ObfuscationKernel@{1917bd6,bfea246,50352c7,3219b9a,30783ff,b72734c}/feat/display-input-uapi/`
and `receipts/ObfuscationOS@{dcbf1f0,ad35175,b6a3e82,0e15f3f,3a12ed6}/feat/display-input-drivers/`.

Merged 2026-12-19: Kernel fixes `fix/halt-after-udp` (PR #29),
`fix/scheduler-processes-lock` (PR #30), `fix/module-load-credentials`
(PR #33), `fix/durable-persistent-sync` (PR #34) and `feat/ext4-latch-cause`
(PR #36), none of which moves the module ABI: idle UDP sockets no longer
refuse a halt, lock-free VM calls find their own process without scanning the
task table (the ppc and mips64 assertion), `load_module` requires an
administrative caller, persistent sync works on the durable ext4 writer (so
logd starts on the journalled root), and the first ext4 latch prints its
cause once as `OK_EXT4_LATCH`. OS fixes `fix/smp-stress-eio` (OS PR #24, with
`fix/virtio-host-stall`, OS PR #32, merged into it: a 120 s host-stall
deadline for virtio block, RNG and net TX), `fix/shutdown-stop-nic` (OS PR
#25, shutdown stops a started network card), `feat/ext4-latch-cause` (OS PR
#31, the SMP stress runner names the latch) and `feat/packages-installer`
(OS PR #28, WT3.4: OKPKG packages, a signed repository, guest `pkg`, the
recovery image and guest `mke2fs`). Then Kernel `feat/shared-loader-support`
(PR #31, WT3.1, module ABI 89 over display-input's 88, UAPI stays 0.17.0)
with OS `feat/shared-musl-loader` (OS PR #26, with `feat/hosted-libstdcxx`,
OS PR #27, merged into it); tag `sdk-abi89-uapi0.17` in both. The kernel
admits PT_INTERP images on ten profiles, maps Linux pages read+execute
(never write+execute), accepts private mappings past EOF and holds 64 VM
areas; the OS stages musl's `ld.so` with `--shared_musl_build` and builds
hosted libstdc++ for musl programs on nine profiles (i386 waits for an
`i386-linux-musl` compiler). Exit evidence:
- GitHub CI: kernel pull-request runs 39/39 on every kernel PR (the
  shared-loader branch again after merging main's five fixes), OS
  pull-request runs 8/8 (the shared-musl branch after merging OS main, whose
  staging and xmake conflicts with packages resolve as unions; hosted
  libstdc++ re-run once kernel main reached 89);
- locally the OS staging, package, shared-musl, libstdc++ and SDK tool tests
  on the merged tree.
Next: linux-desktop-abi (PR #32 with #39 merged in, restacked to ABI 90) with
the compositor (OS PR #29 with #34 and #35 merged in).

Merged 2026-12-19: Kernel `feat/linux-desktop-abi` (PR #32, WT3.2, with
`feat/linux-desktop-abi-2`, PR #39, merged into it; module ABI 90 over
shared-loader-support's 89, UAPI stays 0.17.0) with OS `feat/compositor`
(OS PR #29, with `feat/compositor-2`, OS PR #34, and `feat/desktop-apps`,
OS PR #35, merged into it); tag `sdk-abi90-uapi0.17` in both. The kernel
gives Linux programs seat0 ioctls, epoll (level, edge, one-shot and nested),
eventfd, timerfd, signalfd, flock, mremap, AF_UNIX path forms and resizable
memfds with private snapshot maps, and 128 VM areas (over shared-loader's
64). The OS runs a Wayland compositor on seat0 (libwayland, pixman, XKB,
damage, cursor, popups, subsurfaces and server-side decorations) and the
desktop applications (okgui on FreeType and HarfBuzz: terminal, editor,
Files, Logs and Settings) in the 朱印夜墨 look. Merging OS main renumbered
the desktop decisions to 0006-0010 after the package format's 0005. Exit
evidence:
- GitHub CI: kernel pull-request run 39/39 after merging shared-loader-support
  and restacking (the max_memory_areas and private-memfd mmap conflicts
  resolved to 128 areas and `shared && shared_file` page flags with the
  Linux executable rule); OS pull-request run 8/8 against kernel main at 90;
- locally: x86_64 build and `xmake test` 2/2, hosted Linux desktop, native VM
  and dynamic-exec models, SDK contract tests with the paired OS consumer at
  90, and the OS port, desktop, compositor and package tool tests.
The guest compositor and desktop gates were not re-run on the merged trees.
Next: platform power (PR #35, ABI 91) with the services (OS PR #30).

Merged 2026-12-19: Kernel `feat/platform-power` (PR #35, module ABI 91 over
linux-desktop-abi's 90, UAPI stays 0.17.0) with OS `feat/services-complete`
(OS PR #30, WT3.5); tag `sdk-abi91-uapi0.17` in both. Each kernel profile
compiles its own platform power backend and discovers it at boot (ACPI PM1
S5 and the 8042 or FADT reset on x86, PSCI on Arm, FDT syscon on RISC-V and
LoongArch, the PIIX4 PM and FPGA reset on Malta, the e500 GPIO and GUTS on
ppc), so power-off and reboot work on all ten. The OS adds seatd, devd,
sessiond, logd rotation, netd under PID1 and the power gates, and admits
each profile's backend names. Exit evidence:
- GitHub CI: kernel pull-request run 39/39 after merging linux-desktop-abi
  and restacking; OS pull-request run 8/8 against kernel main at 91 after
  merging OS main (no conflicts);
- locally: x86_64 build and `xmake test` 2/2, the platform power and terminal
  power export models, SDK contract tests with the paired OS consumer at 91,
  and the OS seat broker, devd, session and console receipt tool tests.
The OS guest power-action and log-rotation gates were not re-run on the
merged trees. Next: ext4 names and sockets (PR #38, ABI 92), then the seat0
input queue (PR #37, ABI 93) with virtio-input (OS PR #33).

Merged 2026-12-19: Kernel `fix/ext4-names-and-sockets` (PR #38, module ABI
92 over platform-power's 91; tag `sdk-abi92-uapi0.17` in the kernel only, no
OS counterpart) and `fix/seat-input-queue` (PR #37, module ABI 93) with OS
`fix/virtio-input-queue` (OS PR #33); tag `sdk-abi93-uapi0.17` in both, UAPI
stays 0.17.0. ext4 names reach 255 bytes across lookup, create, rename,
readdir, htree and the durable writer, directory listings page in 32 entries,
and the durable writer creates AF_UNIX socket inodes (the RAM tree keeps 31
bytes and now answers ENAMETOOLONG). seat0 holds 512 input records per device
and copies reads out through a 64-record chunk; the OS virtio-input driver
keeps 64 buffers and a 256-event staging ring, so a 100-key burst arrives
whole and in order. The OS requires 93 directly (it never pinned 92). Exit
evidence:
- GitHub CI: kernel pull-request runs 39/39 on both after merging their
  predecessor and restacking; OS pull-request run 8/8 against kernel main at
  93 after merging OS main (no conflicts). The first OS run failed the
  musl-userland BusyBox gate on x86_64 and arm32 because the seven old-style
  cases listed as failing on the 31-byte name limit now pass with 255-byte
  ext4 names; they left `ports/busybox/testsuite-gate.txt`;
- locally: x86_64 builds and `xmake test` 2/2, the ext4 names-and-sockets
  model (e2fsck clean, debugfs sees socket inodes and 255-byte names), the
  seat0 display model, and SDK contract tests with the paired OS consumer at
  92 and 93.
The OS input-burst and desktop guest gates were not re-run on the merged
trees. All open kernel and OS PRs of this round are merged; module ABI 94 is
reserved for `feat/gpu-k1`.

Merged 2026-12-19: Kernel `build/systoolchain-0.1.1` (PR #40) and OS
`build/systoolchain-0.1.1` (PR #36) require `systoolchain 0.1.1` (released
2026-12-19: QEMU 10.2.0 adds OpenGL, virglrenderer 1.3.0 and Venus as
loadable modules; GCC and Binutils unchanged) and cache it under a new CI
key. ObfuscationRepo 9428d1a added the 0.1.1 recipe. Module ABI stays 93.
Validation: kernel pull-request run 39/39 and OS 8/8; locally the kernel
x86_64 build and `xmake test` 2/2 with the package installed from the
published release assets.

Merged 2026-12-19: Kernel `feat/gpu-k1` (PR #41, GPU plan stage K1, module
ABI 94 over 93) and OS `feat/gpu-k1-sdk` (PR #37, requires 94). Native
modules get the kernel heap, page runs, identity-domain DMA with per-profile
cache maintenance, kernel mappings (`vmap`/`ioremap` with write-combining:
a 4 KiB window with shootdown on x86_64, aarch64 and ppc; direct aliases on
the other seven), blocking kernel contexts (tasks, wait queues, mutexes,
completions, timers, `msleep`, work queues, RCU) and the module-to-module
import contract (`OK_MODULE_REQUIRES`). User copies (row 13) move to K2.
Validation: kernel pull-request run 84/84 and OS 8/8 (after a full rerun
against kernel main at 94); locally all ten profiles 80/80 build steps,
40/40 module markers, SMP 6/6, hosted models 28/28, hosted suite 184/0, SDK
contracts 16/16, OS x86_64 acceptance with 6 driver modules (receipts
ObfuscationKernel@837806e). Local lanes used SysToolchain 0.1.0 trees; CI
used 0.1.1.

Merged 2026-12-20: Kernel `feat/gpu-k2` (PR #42, GPU plan stage K2 first
part, module ABI 95 over 94, public UAPI 0.18.0) and OS `feat/gpu-k2` (PR #38,
requires 95 and UAPI 0.18.0). `/dev/displayN` moves off the DRM major to
240:N (display UAPI 2); major 226 is reserved for module character devices.
Native modules get character devices with open/ioctl/read/write/poll under
both personalities and off the big kernel lock, user copies on the calling
process, anonymous files that behave as ordinary open descriptions, and the
sysfs device records libdrm reads. Validation: kernel pull-request run 86/86
and OS 8/8 (after a stale UAPI 0.17 test pin was fixed, bdbdf5b); locally all
ten profiles 80/80 build steps, 50/50 module markers, SMP 6/6, hosted models
29/29, hosted suite 185/0, SDK contracts 16/16, OS x86_64 acceptance and the
seat0 gate at `-smp 4` (receipts ObfuscationKernel@79b992b). The compositor
gate's `runtime-dir errno=12` failure predates K2. Row 15 and the module files
gate follow in kernel PR #43 / OS PR #39 at module ABI 96.

Merged 2026-12-20: Kernel `feat/gpu-k2-mmap` (PR #43, module ABI 96 over 95)
and OS `feat/gpu-k2-gate` (PR #39, requires 96, plus the module files gate).
Native modules can back user mappings of their files (`MAP_SHARED`, a fault
callback run with no lock held, zapping without the `mm` lock, fork/munmap/exit
teardown) on all ten profiles, and module files gain positioned and vector
I/O, `lseek` and anon_inode-style `fstat`. The OS gate boots a fixture driver
and drives native and musl probes through open, ioctl with user copies,
blocking reads, poll/epoll, `SCM_RIGHTS`, mmap with evict and refault, and
threads. Validation: kernel pull-request run 86/86 and OS 8/8 (after a full
rerun against kernel main at 96); locally all ten profiles 80/80 build steps,
SMP 6/6, hosted models 29/29, hosted suite 185/0, SDK contracts 16/16, the
module files gate on all ten profiles and x86_64 `-smp 4` 8/8 (receipts
ObfuscationKernel@d35bcca). Signal interruption of module waits follows in
kernel PR #44 / OS PR #40.

Merged 2026-12-21: Kernel `feat/gpu-k2-signals` (PR #44) and OS
`feat/gpu-k2-signals` (PR #40), still module ABI 96 and UAPI 0.18.0. Signals
now interrupt a native module's interruptible waits inside file calls; a
module's `-ERESTARTSYS` restarts the call under `SA_RESTART` or fails it with
`EINTR`, and parked module reads are interruptible. The module files gate
gains `--require-signals`. Kernel code is not preempted, so an in-place wait is
interruptible only with a second CPU. Validation: kernel pull-request run
86/86 and OS 8/8 (full rerun against kernel main); locally all ten profiles
80/80 build steps, SMP 6/6, hosted models 29/29, hosted suite 185/0, SDK
contracts 16/16, the gate with signals on all ten profiles and x86_64
`-smp 4` 6/6 (receipts ObfuscationKernel@9e4bf91). This completes GPU plan
stage K2.

Merged 2026-12-22: Kernel `feat/desktop-session` (PR #45, module ABI 97 over
96, UAPI 0.19.0) and OS `feat/desktop-session` (PR #41). The machine starts
into a graphical login and a user-space desktop: `seatd`, `sessiond`, the
compositor and the greeter under their own accounts, first-account setup, lock
and log-out, launcher and task list, terminal, files, editor, logs, task
manager and settings, clipboard, Chinese input, absolute pointers, and network,
time and log services. The kernel gains the larger descriptor, pipe, UNIX and
RAM namespace tables, time-fair scheduling, ext4 commits that reads do not
trigger, driver BARs outside RAM and the PC and Malta clocks. Validation:
kernel pull-request run 86/86; OS 11/11 against kernel main; locally the
workflow gate from power on to a second boot on all ten profiles, eleven lane
gates on x86_64 and ppc, hosted suites with ASan and UBSan, and 1608 tool tests.
The first CI runs found timing faults in the hosted desktop tests only; the
fixes are in the PR. Not run: real hardware, and the desktop on more than one
CPU. Follow-ups are on `fix/ds-followups-2` (module ABI 98).

Merged 2026-12-23: Kernel `fix/ds-followups-2` (PR #46, module ABI 98 over
97, UAPI 0.19.0) and OS `fix/ds-followups-2` (PR #42). A UNIX connect waits for
a place in the listen queue and accept for a connection, so libwayland loses its
own wait; the PC profiles have a second PCI driver window for when the first is
covered by another device; the one-shot tick of ppc and MIPS is armed without
losing its expiry when the host stalls; and a session's end leaves its leader
the time to exit. Validation: kernel pull-request run 86/86, OS 11/11 against
kernel main on both triggers; locally the workflow gate on all ten profiles, the
UNIX waiting gate on ten profiles and with four CPUs on three, eleven lane gates
on x86_64 and the tool tests. One CI run failed in the workflow gate itself,
which compared a report and a picture of two different frames; the fix is in the
PR. Not run: real hardware, and the desktop on more than one CPU.

Merged 2026-12-23: `style/pace-format` in Kernel (PR #47) and OS (PR #43), with
no change of module ABI or UAPI. All C and C++ sources follow the PACE
clang-format style; `scripts/format.py` formats with a pinned clang-format and
CI refuses unformatted sources. `.git-blame-ignore-revs` names the two reformat
commits, so blame skips them. The same PRs repair three kernel cross-profile
tests and one lookup in the desktop workflow gate. Validation: kernel
pull-request run 86/86, OS 24/24; locally kernel tests and the workflow gate on
ten profiles. The OS main run before this merge failed on arm32 in the workflow
gate: it missed a report that followed a console prompt on the same row. The fix
is on `feat/native-windows`.

Merged 2026-12-23: `feat/native-windows` in Kernel (PR #48, module ABI 99, UAPI
0.20.0) and OS (PR #44), the first step of our own window protocol
(`docs/plans/NATIVE_WINDOWS.md` in OS, decision 0011). The kernel keeps desktops,
windows and their buffers and serves them through `/dev/windows`; composition
stays in user space, and Wayland and X11 remain as a bridge for foreign programs.
No program uses the service yet. The PRs also give `EAFNOSUPPORT` its own number
in the Linux personality again and make the guest gates see a report that follows
a console prompt. Validation: kernel pull-request run 86/86 and its main run, OS
24/24; locally kernel tests and the window probe on ten profiles, with four CPUs
on three, and the desktop workflow on x86_64 and aarch64. The first OS run
failed on a test that still named UAPI 0.19.0; it is skipped without
`OK_TEST_KERNEL_SDK`, so local runs must set it. Not run: real hardware, and the
desktop on more than one CPU.

Merged 2026-12-27: the first alpha's sources, module ABI 100 and UAPI 0.20.0,
tag `sdk-abi100-uapi0.20` in both components.

- Kernel PR #49 (`fix/linux-write-and-net`): whole file requests, process
  limits, a stack that grows, page tables allocated in place. PR #50
  (`fix/stale-wait-prune`): a write that waited never starts again from its
  first byte. PR #51 (`feat/alpha-release`): an SDK in release mode, without
  paths of the build machine. PR #53 (`fix/malta-clock`): the MIPS clock rate is
  checked against the board's own seconds.
- OS PR #45 (ABI 100), PR #46 (`feat/alpha-release`: product image, packages,
  `docs/RELEASES.md`), PR #47 (`fix/alpha-audit`: notices and no build paths in
  packages), PR #49 (`fix/release-zip-check`: compressed bytes are not read as
  paths).

Validation: every merged pull request had a green run on its head commit. The
release images of all ten profiles passed the desktop workflow with a second
boot in QEMU 10.2.0 at kernel d2c3442b and OS aafa52b. Not run: real hardware,
the desktop on more than one CPU, and a clock check on loongarch64 and ppc,
where these sources read no board clock. Nothing is published yet.

Merged 2026-12-27: native windows in the kernel and USB hotplug, module ABI 102
and UAPI 0.22.0, tag `sdk-abi102-uapi0.22` in both components. These are not in
the first alpha.

- Kernel PR #52 (`feat/window-compositor`): the window service with its rules for
  input, grabs, focus and rights. PR #54 (`fix/window-lost-drag`): a drag ends
  when the device that began it is lost.
- OS PR #48 (USB hotplug), PR #50 (`feat/window-compositor`):
  `/bin/window-compositor` puts the kernel's windows on the screen. No image
  starts it yet: the desktop and its programs still use the Wayland compositor
  until steps 4 and 5 of the OS plan `docs/plans/NATIVE_WINDOWS.md`.

Validation: every merged pull request had a green run on its head commit. On the
merged OS tree the window gate and the Wayland desktop's compositor, programs and
workflow passed on x86_64 and the window gate on arm32. Not run: `scripts/test_usb_hotplug_guest.py`
on the merged tree, and the window gate on i386 and mips after the last merge.

Merged 2026-12-27: the start size of the screen and faster drawing. The kernel, the
module ABI (102) and UAPI (0.22.0) are unchanged. The first alpha has the first
of the two, not the second.

- OS PR #51 (`fix/gpu-window-size`): the display driver starts in 1024x768 when
  the host's window reports the 640x480 it opened with.
- OS PR #52 (`feat/desktop-next`): the Wayland desktop repaints only what changed
  and keeps up with input.

Validation: both pull requests had a green run on their head commit, and the
merged tree is the tree tested for PR #52. Not run: the same two tests that the
entry above names.

Released 2026-12-27: ObfuscationOS `v0.1.0-alpha.1`, a pre-release with one zip for
each of the ten architectures, the sources and `SHA256SUMS`, built from kernel
d2c3442b and OS f0884f8 (module ABI 100, UAPI 0.20.0).

Validation: the whole desktop workflow passed on all ten architectures in release
mode, and each package started by its own script in 1024x768. loongarch64 and ppc
were checked without a window. Not tested: macOS, Windows, more than one
processor, real computers. The release notes list the known limits.

Merged 2026-12-27: the OS tests no longer print the caller's whole environment
into their logs (OS#53, tests only). ABI and UAPI are unchanged.

Merged 2026-12-28: the kernel and the system for alpha 2, module ABI 103 and
UAPI 0.23.0, tag `sdk-abi103-uapi0.23` in both components.

- Kernel PR #55 (`feat/next-batch`): window interface version 3 with recovery,
  process jobs, 1,024 processes, descriptors without a limit in poll and epoll,
  lookups under RCU, journal checkpoints as deferred work, `/dev/audio0`, a text
  field bound to a PTY's reader, IPv4 loopback and larger TCP windows. CI has eleven
  hosted shards: eight no longer ended within their hour.
- OS PR #54 (`feat/os-next`): the first start derives its password once and opens the
  desktop directly (the first account is still the administrator; an earlier version of
  this entry wrongly named an ordinary account), sessions as process jobs, questions
  before unsaved work is lost, services that sleep, virtio sound, signed packages, and
  native windows in `lib/gui`, the shell and the input method. The default desktop is still Wayland.

Validation: both pull requests had a green run on their head commit. The desktop
workflow with a second boot passed in QEMU on all ten profiles, and again on x86_64 and
ppc after the last changes. Playback in a guest matched its reference sample by
sample on all ten, and the eight USB hotplug cases passed on x86_64. Not run:
real hardware.

Merged 2026-12-28: the desktop runs on the project's own windows, OS PR #55
(`feat/native-default`), module ABI and UAPI unchanged.

- `sessiond` is the kernel's one window manager. The shell, the input method and the
  user's programs are members of the session's job; a shell or engine that dies comes
  back and the windows stay. An image has exactly one window backend; Wayland stays
  as a build choice for third-party programs with its own CI job, `desktop-guest`,
  beside the new `desktop-native`.
- `pkg` answers in sentences and gives records with `--records`. The package manager's
  and the installer's guest gates run in CI on x86_64.

Validation: a green run on the head commit, and the desktop workflow on native windows
on all ten profiles in QEMU. Not run: real hardware; one tool test module
(`test_native_pipe_inherited_bounds`) only crashed on the development host, whose
processor flips address bits, and passed in CI.

Merged 2026-12-28: Linux gaps that Python needs, kernel PR #56
(`fix/linux-fionbio`), module ABI 104 and UAPI 0.23.0.

- A process has up to 32 threads. The first eight are in the process block, the
  others come in banks of eight. The system has 512 pipes and 512 Unix endpoints,
  and a pipe takes its first page when its slot is first used.
- UDP and Unix `sendmsg` and `recvmsg` with several vectors, supplementary groups,
  `waitid` on every profile, `sendfile`, `sendfile64` and `copy_file_range` between
  regular files, and the errors Linux gives for names with a trailing slash.
- A failed hosted test keeps its nested logs in CI.

Validation: a green run on the head commit; the debug kernel's own tests in QEMU and
the release SDK on all ten profiles; CPython 3.15.3 as a package with 37 checks in
QEMU on all ten profiles. `test_ext4_bounds` failed once in CI in its build step and
passed in the next run; its cause is unknown. Not run: real hardware.

Merged 2026-12-28: Python as a package, OS PR #56 (`feat/python-port`), the OS side of
module ABI 104. The manifest pins both repositories at ABI 104 again.

- `pkg install python` gives unpatched CPython 3.15.3 with every extension module built
  in and the library as one ZIP. It is not part of the image. `docs/PYTHON.md` of the OS
  lists what is missing, such as `ssl`, `sqlite3`, `ctypes` and `pip`.
- `tools/build_python.py` builds it for all ten profiles from two pinned archives.
- `scripts/test_python_package.py` installs it from a signed repository in a guest, runs
  37 checks, cuts the power, verifies and removes it. CI runs it on x86_64.

Validation: a green run on the head commit; the package gate in QEMU with the release
image on all ten profiles; the tool tests against an ABI 104 debug SDK. CPython's own
tests were run in parts on x86_64 only. What failed there led to kernel PR #57 (module
ABI 105). Not run: real hardware.

Merged 2026-12-28: room for larger programs, kernel PR #57 (`feat/descriptor-limit`),
module ABI 105 and UAPI 0.23.0.

- A process has up to 1024 descriptors and 4096 memory areas; both take pages as they
  are used.
- RAM filesystems hold files of any size that memory allows, up to 4096 nodes, and
  directories without a limit of their own. The rescue shell's `cp` and `mv` work on
  whole files.
- Threads have names through `prctl`, and `fstat` answers for sockets, epoll, eventfd,
  timerfd and signalfd.
- The futex bucket model yields while its threads wait. It had passed the hosted
  suite's one hour limit on a slow CI runner.

Validation: a green run on the head commit; the debug kernel's own tests in QEMU and
the Python package gate (42 checks) with the release image on all ten profiles. Not
run: `ext4_mounted_lifetime_tests.cpp`, which no script builds; a test for a fork that
races with changes of the memory map; real hardware.

Merged 2026-12-28: the OS side of module ABI 105, OS PR #57 (`feat/abi105`). The
manifest pins both repositories at ABI 105 again.

- The OS requires module ABI 105, and the Python package gate has 42 checks: many
  descriptors and memory areas, thread names, `fstat` of every kind of descriptor, and
  large files, 700 names and a program on the memory filesystem.
- `posix-check` runs its private file mapping check on the RAM root too.
- The window gate expects the window service's bound of 64 connections per process,
  which a process now reaches before it runs out of descriptors.

Validation: a green run on the head commit; the Python package gate with the release
image, and the debug image's own checks on the RAM root and on ext4, in QEMU on all
ten profiles; the Wayland compositor, window, application and desktop workflow gates
on x86_64 and arm32; the desktop workflow on native windows with a second boot
on all ten profiles (on x86_64 with the product image, and a package installation there).
loongarch64 and ppc have no clock check. Not run: real hardware.

Merged 2026-12-28: an ordinary first account and `admin`, OS PR #58
(`feat/daily-account`), module ABI and UAPI unchanged.

- The first start makes the administrator `root` and an ordinary account with the
  chosen name, with one password, and opens the desktop of the ordinary one. The
  language of that form becomes the system's.
- `admin COMMAND` runs a command as the administrator after the password. The service
  `admind` runs it in a process job, on a terminal that `admin` lends it; no file has a
  set-id bit (`docs/ADMIN.md` of the OS).
- `pkg` and Logs say what needs the administrator, and Settings shows the user's own
  choice of language.

Validation: a green run on the head commit. In QEMU: the native desktop workflow with
a second boot on all ten profiles (mips and the x86_64 product image on the head
commit, the others before the last change of Settings and `pkg`), a package
installation through `admin`, the services gate, the desktop shell gate, and the
Wayland gates on x86_64 and arm32. One local x86_64 Wayland workflow ended with a crash
of QEMU on the development host; CI ran the same gate. loongarch64 and ppc have no
clock check. Not run: real hardware.

Merged 2026-12-29: the third kernel batch for alpha 2, kernel PR #58
(`feat/kernel-batch-3`), module ABI 106 (tag `sdk-abi106-uapi0.23`), and the programs
and services that use it, OS PR #59 (`feat/alpha2-batch-2`).

- Kernel: descriptor directories, pidfd, execveat, timers and credentials for Linux
  programs, named pipes, Unix datagrams, paths of 4095 bytes, RAM files that grow page
  by page, and a benchmark against Linux 6.12.
- Programs: calculator, picture viewer, screenshots, the graphical package manager and
  a sound service. Vim is the editor of the image. An application SDK serves programs
  outside the OS repository.
- Desktop: find and replace, Save As, a lasting clipboard, files opened by content,
  passwords changed from the desktop, crash reports, and the Wayland bridge on demand.

Validation: a green run on both head commits; locally the whole desktop workflow on
x86_64 with two boots each for the native and the Wayland backend. Not run: sound and
store packages in guests, real hardware.

Merged 2026-12-29: the fourth kernel batch, kernel PR #59
(`feat/kernel-batch-4`), module ABI 107 and UAPI 0.24.0 (tag `sdk-abi107-uapi0.24`),
with short system call paths, memory on demand, larger TCP windows and inotify. It is
pinned with the OS side of ABI 107.

Merged 2026-12-30: the OS side of ABI 107, OS PR #60 (`feat/alpha2-batch-3`). Files, the
desktop, the picture viewer and the editor follow changes made by other programs. Both
are pinned together. Validation: a green run on the head commit. Next: kernel batch 5
(module ABI 108) with its OS side.

Merged 2026-12-30: kernel batch 5, kernel PR #61
(`feat/kernel-batch-5`), module ABI 108 and UAPI 0.24.0 (tag `sdk-abi108-uapi0.24`). The
PC boot loader takes kernels of up to 32 MiB and reads only what they need. Validation:
a green run on the head commit, the installer check on x86_64. It is pinned with the OS
side of ABI 108 (`feat/desktop-3`).

Merged 2026-12-30: three kernel changes after batch 5, without a new module ABI: PR #62
(`feat/kernel-batch-6`: 21 more answers as on Linux), PR #63 (`feat/vector-limits`: vector
lists of up to 1024 entries, as Linux takes them) and
PR #64 (`fix/native-mips-sockets`: native Unix stream sockets on mips and mips64, and a
timer interrupt that ppc could lose when the host was busy). The two faults of PR #64 were
found by testing unpacked release archives.

Merged 2026-12-30: the OS side of ABI 108, OS PR #61 (`feat/desktop-3`): programs, drivers,
storage, network and packages of alpha 2, the package format OAP, Vim in the default image,
the i386 image in CI. Pinned with the kernel above. Validation: a green run on the head
commit; release archives unpacked, installed to and driven through the whole desktop
workflow profile by profile (`feat/alpha-2`). Next: the release branch and alpha 2.

Merged 2026-12-30: the release branch of alpha 2, OS PR #62 (`feat/alpha-2`). Validation:
a green run on the head commit; the archives of all ten profiles unpacked, a package
installed over a reboot and the whole desktop workflow; USB sticks exchanged and pulled on
the six profiles with a USB controller. Next: the archives built from main, then the
question to publish them.

Merged 2026-12-30: kernel PR #65 (`fix/bench-paths`). No tracked file names a developer's
own directories any more, and CI checks it; the release tool had refused the source
archive. No kernel code changes.

Merged 2026-12-30: OS PR #63 (`fix/release-sums`). The checksum step of the release tool
accepts a package that some profiles lack. The alpha 2 set was built from the commit
before it, c6a6f255, and passes the repaired check; it waits for the word to publish.

Merged 2026-12-30: kernel PR #66 (`feat/udp-file-calls`). UDP sockets take `read`, `write`,
`readv` and `writev`; `poll` finds devices such as `/dev/null` ready; `statfs` answers for
`/dev`, `/proc` and `/sys`; paths that end in the root, `.` or `..` give Linux's errors.
`tests/linux/udp_files.c` and `file_answers.c` pass on Linux and in the guest on ten profiles.

Merged 2026-12-30: kernel PR #67 (`feat/smaps`). `/proc/PID/smaps` lists what every mapping
keeps in memory and how much of it is shared. `tests/linux/smaps.c` passes on Linux and in
the guest on ten profiles.

Merged 2026-12-30: OS PR #64 (`feat/commands`). BusyBox gains `df`, `killall`, `pstree`,
`lsof`, `fuser`, `nice`, `renice`, `setsid`, `time`, `flock`, `fsync`, `mkfifo`, `mountpoint`,
`xz`, `ed`, `rev`, `ts`, `factor`, `dos2unix`, `nc` and `nslookup`; `less` stays a store
package. A patch to its shell keeps the prompt after `bg`. None of these three is in alpha 2.

Published 2026-12-30: ObfuscationOS v0.1.0-alpha.2, a prerelease on GitHub, from Kernel
a51c2842 and OS c6a6f255: ten archives, the sources and SHA256SUMS. The files were downloaded
again without a login and match the tested set; the x86_64 archive starts and keeps an
installed package over a reboot. The work that waited for this release is open now: the event
queue, the repository split with the application SDK first, liblinux and the GPU driver.

Merged 2026-12-30: kernel PR #68 (`feat/kernel-next`) and OS PR #65 (`feat/pmap`). Lines of
`/proc/PID/maps` end as on Linux, hosted tests no longer share xmake's temporary directory,
and BusyBox has `pmap`.

Merged 2026-12-31: kernel PR #69 and OS PR #66 (both `feat/event-queue`), module ABI 109,
UAPI 0.25.0. The kernel has a completion queue of its own, `/dev/events`: programs submit
waits and transfers in batches and collect the results. PACE 1.3.11 uses it as a native
platform instead of epoll. The application SDK gained what recipes in a separate repository
need: recipes for twelve store packages build outside the OS tree, with files identical to the
tree's on x86_64.

Started 2026-12-31: two new components. ObfuscationPorts holds twelve
third-party packages built with the application SDK of ObfuscationOS (CI green
on x86_64 and arm32). liblinux is an MIT runtime for unmodified Linux drivers.
With it, `virtio_net.c` of Linux 6.18.68 carries traffic in the hosted tests.
The kernel's driver domain that hosts it is merged (Kernel PR 70), off by
default. The recipes in the OS repository stay until a release has been built
from ObfuscationPorts.

Merged 2026-12-31: kernel PR #72 and OS PR #67, no ABI change. The kernel loads the package of
a Linux driver, `/lib/modules/linux-net.okdrv`, from the boot archive and starts it in a driver
domain before the file systems. A domain that ends is started again from the copy it keeps, and
the native driver takes over when the Linux driver does not attach. `scripts/test_net_services.py
--linux-driver` runs the network gates of the OS on unmodified `virtio_net`. `liblinux` gives the
driver room for fast peers and link changes and builds the packages.

Merged 2026-12-31: kernel PRs #73 to #76, OS PRs #68 to #70, and seven branches of liblinux and
ObfuscationPorts, no ABI change. A driver domain can own a PCI function with MSI-X interrupts, a
network and a graphics domain run side by side, and the kernel serves the DRM nodes of a graphics
driver under `/dev/dri`. Unmodified `virtio_net`, `e1000e`, `igb` and `virtio-gpu` of Linux 6.18.68
work in QEMU on x86_64 and aarch64. Mesa renders through `virtio-gpu` on x86_64. No real card has been
tried, and the option stays off by default. The kernel runs dynamically linked programs of an
unmodified glibc, except those linked below 1 GiB. The application SDK can carry a static hosted C++
library, and ObfuscationPorts builds PACE and Mesa with it.

Merged 2026-12-31: kernel PRs #77 and #78, OS PRs #71 to #74, ObfuscationPorts PRs #7 and #8, module
ABI 110. The x86_64 kernel runs at high addresses and programs own 64 KiB to 2 GiB, so ordinary Linux
programs linked at 0x400000 start. glibc 2.44 is an optional store package on x86_64, and all 19 checks
of its gate pass. The desktop runs on the display of Linux's unmodified `virtio_gpu` and survives the
end of that driver (QEMU, x86_64). An image can take BusyBox, Vim and the Wayland libraries as pinned
stages of ObfuscationPorts. PACE is offered on i386, aarch64 and arm32 too.

Merged 2026-12-31: kernel PR #79 and OS PR #75, no ABI change. Linux programs get answers for extended
attributes, rseq and `time`. Eighteen uses of unchanged Ubuntu programs (git, gcc, python3, perl and
others) pass in an x86_64 guest. A release can be built from a pinned set of ObfuscationPorts. An
unpublished x86_64 release was assembled that way and installed in QEMU. The other profiles are next.

Merged 2027-01-01: kernel PRs #80 to #82, OS PRs #76 to #80 and ObfuscationPorts PR #9, no ABI change. The
interface headers in `include/ok/uapi` are MPL-2.0. Journal writes no longer hold up the picture for as long, and
file faults and event descriptors cost less. The desktop gains Music, Clock, a fuller terminal and Text Editor,
better pinyin, emoji and more scripts, and a rewritten guide. Daily limits of alpha 2 are gone: a full disk at account
creation, the login language, hard links and protected logs. Release launchers accept two or four processors on
x86_64, aarch64 and rv64 as an experiment. NetSurf is a store package and talks to our window service directly.
ObfuscationPorts built the whole release set for ten profiles; every difference to the recipes in ObfuscationOS is
explained (receipts of ObfuscationPorts@965cf41).

Merged 2027-01-01, module ABI 111 (tag `sdk-abi111-uapi0.25`): kernel PRs #83 and #84, OS PR #81. Programs linked at
fixed low addresses run on aarch64, i386 and rv64 as on x86_64: the i386 kernel moved high, and aarch64 keeps low
device memory out of process translations. glibc passes its 19 guest checks on those three in debug and release, and
the i386 desktop gate passes on the new map. i386, rv32 and arm32 start secondary processors, and CI boots six profiles
with two. Blocked waits cost less, event queues watch windows, input, audio and children, and shutdown no longer
refuses over closing TCP connections. Guest gates for write stalls and NetSurf are in the OS repository.

## P2: platform and protocols

| Worktree | Component | Size | Depends on |
| --- | --- | --- | --- |
| `feat/smp-bringup` | Kernel | XL | mm-general, irq-wait-time |
| `feat/tty-jobctl` + `feat/getty-login` | Kernel + OS | L | irq-wait-time |
| `feat/net-core` + `feat/net-services` | Kernel + OS | XL | irq-wait-time |
| `feat/storage-durable` + `fix/mkfs-e2fsprogs` | Kernel + OS | XL | mm-general, ext4-layout |
| `feat/module-loader` + `feat/drivers-as-modules` | Kernel + OS | L | mm-general |
| `feat/display-input-uapi` + `feat/display-input-drivers` | Kernel + OS | L | mm-general, module-loader |

## P3: user environment and desktop

| Worktree | Component | Size | Depends on |
| --- | --- | --- | --- |
| `feat/shared-musl-loader` | OS | L | musl-primary, mm-general |
| `feat/compositor` | OS | XL | display-input, shared-musl-loader, tty-jobctl |
| `feat/desktop-apps` | OS | L | compositor |
| `feat/packages-installer` | OS | L | storage-durable, musl-primary |
| `feat/services-complete` | OS | M | net-services, compositor |

## P4

M10 ext4 feature breadth, M11 physical reference machines, M12 release
qualification; per-feature and per-board worktrees.

## Later (ideas, no date)

- **C library.** musl was chosen because it makes porting easy (OS decision
  0001). Consider another libc, or our own, for better performance. First
  measure where musl costs time: memory allocation, string functions, threads,
  standard I/O and its Linux-style system calls. `docs/PERFORMANCE_VS_LINUX.md`
  in the kernel (in progress) gives the first numbers. A change needs all ten
  profiles, C++ (libstdc++) and the existing ports.
- **Event queue.** Merged with PACE as its first user. The desktop and the
  services can move to it next, after measuring where epoll costs them time.
- **Repositories.** ObfuscationPorts and liblinux exist. TinyCC, CPython, PACE,
  Vim, BusyBox and the Wayland libraries still have to move. The system's own
  programs stay in ObfuscationOS until the GUI library is stable.

## Dependency graph

```mermaid
flowchart LR
  P0["P0 baseline"] --> MM["feat/mm-general"]
  P0 --> E4["refactor/ext4-layout"]
  P0 --> RS["refactor/user-runtime-split"]
  MM --> IRQ["feat/irq-wait-time"]
  MM --> MUSL["feat/musl-primary"]
  MM --> SMP["feat/smp-bringup"]
  MM --> STO["feat/storage-durable"]
  MM --> MOD["feat/module-loader"]
  MM --> DI["feat/display-input"]
  IRQ --> SMP
  IRQ --> TTY["feat/tty-jobctl"]
  IRQ --> NET["feat/net-core"]
  E4 --> STO
  MOD --> DI
  MUSL --> SML["feat/shared-musl-loader"]
  MM --> SML
  DI --> COMP["feat/compositor"]
  SML --> COMP
  TTY --> COMP
  COMP --> APPS["feat/desktop-apps"]
  STO --> PKG["feat/packages-installer"]
  MUSL --> PKG
  NET --> SVC["feat/services-complete"]
  COMP --> SVC
  SMP --> P4["P4 M10 / M11 / M12"]
  APPS --> P4
  PKG --> P4
  SVC --> P4
```

Sizes are single-person, full-time rough estimates used only for ordering:
S 1–2 weeks, M 3–5, L 6–10, XL more than 10.
