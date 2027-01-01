# ObfuscationProject module board

Generated 2027-01-01T03:06:31+00:00 from ObfuscationOS@bedbf5141d61, ObfuscationKernel@8c54d5f4b1fb, SysToolchain@0fa8b47660e8, ObfuscationProject@faa13d56c6ce, ObfuscationEvidence@efee4a8f0ab6.

State is the declared judgement from the plans; presence counts declared paths found on main; checks are hosted commands (run).

| 计划 (planned) | 脚手架 (scaffold) | 模型 (model) | 有界 (bounded) | 原生 (native) | 稳定 (stable) |
| --- | --- | --- | --- | --- | --- |
| 0 | 1 | 1 | 3 | 35 | 4 |

## 用户会话 · OS · 非特权进程

| Module | Tag | State | Presence | Checks | Plan | Summary |
| --- | --- | --- | --- | --- | --- | --- |
| 窗口合成器 | 新增 | 原生 | 2/2 | — | feat/compositor | 原生窗口合成器为默认；Wayland 合成器是构建选项，供第三方程序使用。两者都是独立进程，一个镜像只带一种 |
| greeter · 桌面外壳 | 新增 | 原生 | 2/2 | — | feat/compositor | 首次建账户、登录、任务栏、启动器、锁屏和通知；崩溃后由会话服务处理，窗口不丢 |
| Terminal · Files · Editor · Settings · Tasks · Logs | 迁移 | 原生 | 6/6 | — | feat/desktop-apps | 六个应用都是独立进程，走自有窗口协议或 Wayland；在十个 profile 上通过桌面流程 |
| 包管理 · 安装器 · 恢复 | 新增 | 原生 | 2/3 | — | feat/packages-installer | 签名软件包、本地与 HTTP 仓库、回滚、安装器、恢复镜像；Python 已作为软件包验证 |

## 系统服务 · OS · PID 1 监督

| Module | Tag | State | Presence | Checks | Plan | Summary |
| --- | --- | --- | --- | --- | --- | --- |
| init / PID 1 + 服务图 | 不变 | 原生 | 3/3 | — | feat/services-complete | 监督、依赖、重启、按序停止；自有接口，不依赖 musl |
| logd · timed · resolved · login | 不变 | 原生 | 4/4 | — | feat/net-services | 日志轮转、对时、域名解析、控制台登录 |
| netd · dhcpc · sntp | 新增 | 原生 | 2/2 | — | feat/net-services | DHCP 租约与续租、路由、域名、对时；拿不到租约时退回静态地址 |
| devd · seatd · sessiond | 新增 | 原生 | 3/3 | — | feat/services-complete | 设备策略、座位租约、会话切换；sessiond 是内核唯一的窗口管理者 |
| 通用关机 | 升级 | 原生 | 3/3 | — | feat/services-complete | 十个 profile 都能关机和重启；关机前停网卡并封好日志 |

## 用户库 · OS

| Module | Tag | State | Presence | Checks | Plan | Summary |
| --- | --- | --- | --- | --- | --- | --- |
| musl 1.2.5 静态 + 共享 + ld.so | 升级 | 原生 | 4/4 | 1/1 pass | feat/musl-primary | 主 libc；静态程序在十个 profile 上运行，共享库与 ld.so 可选装 |
| libstdc++ (hosted) · FreeType · HarfBuzz | 新增 | 有界 | 3/3 | — | feat/shared-musl-loader | FreeType、HarfBuzz 在十个 profile 上使用；hosted libstdc++ 覆盖九个，i386 缺编译器 |
| POSIX sh + BusyBox | 新增 | 原生 | 4/4 | 0/1 pass | feat/musl-primary | BusyBox 1.37.0 作为 /bin（决策 0004）；作业控制可用；测试例外列在 ports/busybox/testsuite-gate.txt |
| okcrt | 收缩 | 原生 | 2/2 | — | docs/decisions/0001 | 仅 init 引导与救援工具 |

## OS 内核态模块 · 真正可加载 · ABI N

| Module | Tag | State | Presence | Checks | Plan | Summary |
| --- | --- | --- | --- | --- | --- | --- |
| virtio-blk · virtio-net · virtio-rng | 升级 | 原生 | 3/3 | — | feat/drivers-as-modules | 磁盘、网卡、随机数和声音都是启动时加载的模块，由中断完成 |
| virtio-gpu · virtio-input · ramfb · PS/2 · USB HID | 迁移 | 原生 | 2/2 | — | feat/display-input-drivers | virtio-gpu、ramfb、virtio-input、PS/2、xHCI 与 USB HID 模块；USB 热插拔只在 x86_64 上验证 |
| linux-driver-compat | 升级 | 模型 | 2/2 | — | P4 | 一个选定 Linux 版本、一个选定驱动的真实后端 |
| boot：OKAR 救援根、挂载策略 | 不变 | 原生 | 3/3 | — | — | 现有 |

## Kernel SDK 边界 · ABI / UAPI / manifest

| Module | Tag | State | Presence | Checks | Plan | Summary |
| --- | --- | --- | --- | --- | --- | --- |
| Kernel SDK 边界 | 升级 | 稳定 | 2/2 | — | chore/sdk75-consumer | 模块 ABI 105 / UAPI 0.23.0；OS 按清单哈希准入，版本不符即拒绝；umbrella manifest 钉五个组件 SHA |

## 系统调用层 · Kernel

| Module | Tag | State | Presence | Checks | Plan | Summary |
| --- | --- | --- | --- | --- | --- | --- |
| Linux personality ×10 | 升级 | 原生 | 2/2 | — | feat/musl-primary | musl 程序的主路径；能运行 BusyBox 和未改动的 CPython 3.15.3；不承诺 Linux 二进制兼容 |
| 原生 UAPI | 收缩 | 原生 | 2/2 | — | docs/decisions/0001 | 1 号进程、登录、设备、座位、会话、管理员服务和救援工具 |
| display / input / seat UAPI | 新增 | 原生 | 2/2 | 1/1 pass | feat/display-input-uapi | 座位租约、显示缓冲、模式切换、vblank、输入队列、播放；窗口接口第 3 版 |
| KernelExtension | 收缩 | 原生 | 1/1 | — | feat/compositor | 仅 boot 挂载钩子；桌面回调移除 |

## 内核服务 · Kernel

| Module | Tag | State | Presence | Checks | Plan | Summary |
| --- | --- | --- | --- | --- | --- | --- |
| sched | 升级 | 原生 | 2/2 | — | feat/smp-bringup | 每 CPU 运行队列、公平调度、CPU 时间统计；SMP 三个 profile |
| process · signals · futex | 不变 | 原生 | 2/2 | 1/1 pass | refactor/user-runtime-split | 1024 个进程、每进程 32 线程和 1024 个描述符；进程作业 |
| TTY | 新增 | 原生 | 2/2 | — | feat/tty-jobctl | termios、N_TTY、作业控制、控制终端、devpts |
| sockets | 升级 | 原生 | 3/3 | — | feat/net-core | UNIX、IPv4、IPv6；poll 与 epoll |
| 模块加载器 | 新增 | 原生 | 1/1 | — | feat/module-loader | 十个 profile 上做 ELF 重定位、导出表、引用计数、拒绝卸载；模块段还没有 W^X |
| 救援 GUI + 诊断 shell | 收缩 | 原生 | 2/2 | — | refactor/user-runtime-split | src/rescue/，仅 kernel_gui 构建 |

## 存储与网络 · Kernel

| Module | Tag | State | Presence | Checks | Plan | Summary |
| --- | --- | --- | --- | --- | --- | --- |
| VFS | 升级 | 原生 | 2/2 | — | feat/storage-durable | 路径、权限、页缓存、文件锁；路径查找有 RCU 快路 |
| ext4 | 升级 | 原生 | 3/3 | 1/1 pass | feat/storage-durable | 默认带日志：JBD2 ordered、重放、校验和、htree、255 字节名字；特性覆盖仍不完整 |
| FAT · OKAR | 不变 | 有界 | 2/2 | — | — | 现有 |
| block | 升级 | 有界 | 2/2 | — | feat/irq-wait-time | 中断完成与回写；virtio 磁盘同时只处理一个请求 |
| net core | 升级 | 原生 | 2/2 | — | feat/net-core | ARP / ND、IPv4 / IPv6、ICMP、UDP、NewReno TCP、路由；每条 TCP 缓冲 16 KiB |

## 平台 · Kernel

| Module | Tag | State | Presence | Checks | Plan | Summary |
| --- | --- | --- | --- | --- | --- | --- |
| mm | 升级 | 原生 | 7/7 | 4/4 pass | feat/mm-general | 真实内存图、运行期帧分配器、slab、VM / COW、配额、回收 |
| irq | 新增 | 原生 | 2/2 | 1/1 pass | feat/irq-wait-time | 十个 profile 的中断控制器，设备由中断完成；PC 空闲时仍有周期时钟 |
| time | 升级 | 原生 | 2/2 | — | feat/irq-wait-time | 校准时钟、POSIX 定时器；PC 上短睡眠精度为 10 ms |
| smp | 新增 | 原生 | 2/2 | — | feat/smp-bringup | x86_64、aarch64、rv64 启动多核并支持热插拔；其余七个如实报告单核 |
| boot | 升级 | 原生 | 2/2 | — | feat/mm-general | E820 与 FDT 内存图、ACPI 与 FDT 电源；只在 QEMU 上验证，没有真机 |
| display / input 机制 | 新增 | 原生 | 2/2 | — | feat/display-input-uapi | 座位租约、显示缓冲、scanout、输入队列，救援组合键收回屏幕 |

## 架构后端 ×10 · 静态分派

| Module | Tag | State | Presence | Checks | Plan | Summary |
| --- | --- | --- | --- | --- | --- | --- |
| i386 · x86_64 · aarch64 · arm32 · rv64 · rv32 · loongarch64 · mips · mips64 · ppc | 不变 | 原生 | 10/10 | — | — | 不变；每个架构新增 irq 控制器、AP 启动（可用者）、signal.hpp 单文件 |

## 工具链与工程

| Module | Tag | State | Presence | Checks | Plan | Summary |
| --- | --- | --- | --- | --- | --- | --- |
| SysToolchain · ObfuscationRepo | 不变 | 稳定 | 1/1 | 1/1 pass | PLAN.md | 不变；v0.1.0 已发布十个目标的预编译包，Kernel/OS 和 CI 默认下载使用 |
| umbrella 仓库 + manifest | 新增 | 稳定 | 3/3 | 1/1 pass | — | 钉五个 SHA；工作区脚本；状态看板 |
| ObfuscationEvidence | 新增 | 稳定 | 2/2 | — | PLAN.md | 证据与鉴定工具按分支@SHA 归档 |
| ledger → 能力矩阵 | 新增 | 脚手架 | 3/3 | — | P0 | 文档与 _POSIX_* 策略由 ledger.json 生成 |
