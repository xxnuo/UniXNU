# Jetson AGX Orin 64G 适配 UniXNU 可行性与工程参考

## 1. 可行性总结与架构边界 (`UniXNU` vs `xnulinux`)

- **总体结论**：**可行**。Jetson AGX Orin 64G 满足 UniXNU 运行 `arm64e`（`macos-27.3-26C5035r` 与 `ipados-27.0.1-24A446`）的核心硬件门槛，且其原厂标准 EDK2 UEFI 架构比高通手机/平板更容易实现**零破坏双系统引导**。
- **架构本质差异**：
  - `xnulinux`（`/home/xxnuo/projects/xnulinux`）为 **Hosted 内核模块模式**：L4T Linux 驻留并接管硬件，XNU 以 `xnu.ko` + `fki.ko` 运行，借用 Linux 的 NVMe、网络及 NVIDIA 闭源 Linux Vulkan + `virglrenderer` GPU 栈。
  - `UniXNU` 为 **Bare-Metal UEFI 原生启动模式**：NVIDIA EDK2 UEFI -> `UniXNU.efi` -> `DarwinBoot.efi` -> `ExitBootServices` -> 裸金属运行打补丁并预链接原版 Apple kext 的 `XNU 12377.121.6` 内核。

| 子系统 | 可行性评级 | 关键说明 |
| --- | --- | --- |
| UEFI 双系统无损引导 | 极高 | 原厂 64 位 EDK2 UEFI + `loader = "payload"` + `efibootmgr -n` `BootNext` 单次引导自动回退 |
| CPU / SMP / arm64e PAC / GICv3 / Timer | 高 | 硬件具备 `FEAT_PAuth`（`paca` + `pacg`），标准 GICv3 + PSCI SMC；需补齐 EL2->EL1 降权与 2 个已验证的 Cortex-A78AE 补丁 |
| 显示与早期控制台 | 高 | UEFI GOP DisplayPort 帧缓冲直通 `DarwinBoot` / `vc-text=1` / `GopFramebuffer`；串口需为 XNU `pe_serial` 补约 20 行的 Tegra TCU HSP 邮箱 TX 驱动 |
| 存储、USB 输入与网络 | 中高 | 初期可用 64GB RAM 的 `RamBlock` 或 USB 大容量存储；持久化双系统可基于 UEFI 已训练好的 PCIe `nvme0n1` BAR0 编写精简 `IOBlockStorageDevice` NVMe 驱动，或通过 Tegra xHCI 接入原版预链接 `AppleUSBXHCI` + `IOUSBHostHIDDevice` / `IOUSBMassStorageDriver` / USB 网卡；板载 `RTL8125` 2.5GbE 可后续补 `IOEthernetController` |
| GPU / Metal 加速 | 已实机验证 | 从零编写跨 Jetson 裸金属 NVIDIA GPU 内核驱动 `UniXNU-nvidia-gpu`（`GA10B` `0x17b` `SM87`，可扩展至 Thor `GB10B` `HalGspRm`）与 `NativeMetal` `jetson-nvidia` 后端（`AIR -> NIR -> NAK` 原生 `SM87` 编译），实机 `0` `AIR->NAK` 回退，完整渲染 `1920x1080` Aqua 桌面（Boot #44 `1,701,578` 点亮像素；Boot #45 `8,465+` 次零故障提交、`0` `SPI-STUB`、`0` MMU 故障、`0` 超时） |

## 2. 目标设备实机硬件清单 (`ssh gpu` / `lzc-aipod-juyizt`)

### 系统、固件与板型
- **系统与固件**：L4T `R39.2.1` (`GCID: 46758480`)，Linux `6.8.12-1021-tegra`，64-bit EDK2 UEFI (`/sys/firmware/efi/fw_platform_size = 64`)。
- **板型与设备树**：`/boot/twbsp/tegra234-p3737-0000+p3701-0005-nv.dtb` + `/boot/twbsp/tegra234-p3737-0000-twboard-config.dtbo`（Tegra234，AGX Orin 64GB SOM `p3701-0005`）。

### CPU 拓扑与特性
- 12x ARM Cortex-A78AE `r0p1`（`MIDR_EL1 = 0x00000000410fd421`），同构单逻辑簇，物理 3 个 DSU cluster（每簇 4 核）：
  - Cluster 0 (`Aff2=0`): `0x000000`, `0x000100`, `0x000200`, `0x000300`
  - Cluster 1 (`Aff2=1`): `0x010000`, `0x010100`, `0x010200`, `0x010300`
  - Cluster 2 (`Aff2=2`): `0x020000`, `0x020100`, `0x020200`, `0x020300`
- UniXNU 现有 `patches/xnu-12377/arm64-aff2-mpidr-and-16cpus.patch` 已支持 `Aff0..Aff2` 掩码及 `MAX_CPUS = 16`。
- `/proc/cpuinfo` Features：`fp asimd evtstrm aes pmull sha1 sha2 crc32 atomics fphp asimdhp cpuid asimdrdm lrcpc dcpop asimddp uscat ilrcpc flagm paca pacg`。
- 具备硬件 PAC（`paca` + `pacg`，QARMA5 `ID_AA64ISAR1_EL1.APA/GPA`）；缺失 `FEAT_SHA3`（`EOR3`/`BCAX`/`RAX1`/`XAR`）、`FEAT_JSCVT`（`FJCVTZS`）、`FEAT_FRINTTS`（`FRINT32/64Z/X`）。

### 中断、定时器与 PSCI
- **GICv3**（`arm,gic-v3`, `/bus@0/interrupt-controller@f400000`）：
  - `GICD = 0x0f400000`（size `0x10000`）
  - `GICR = 0x0f440000`（size `0x200000`，覆盖 12 核 `12 * 0x20000 = 0x180000`）
- **ARM Generic Timer**：`CNTFRQ_EL0 = 31250000`（`31.25 MHz`, `BogoMIPS = 62.50`）。
- **PSCI**：`method = "smc"`（TF-A EL3 固件处理；主核 UEFI 与从核 `PSCI CPU_ON` 入口均处于 **EL2**）。

### 物理内存布局（`iomem` 实测）
- `0x80000000 - 0xfffdffff`：低地址 ~2 GiB System RAM（`0xffbe0000 - 0xffffffff` 保留）。
- `0x100000000 - 0x87fffffff`：主高地址 30 GiB System RAM（其中 `0x100000000 - 0x83308bfff` 约 **28.8 GiB 连续可用**，`0x83308c000 - 0x87fffffff` 为固件/carveout 保留）。
- `0x10015d0000 - 0x1009acffff` 及更高段：第二段 DRAM / 保留区（首次运行 `DarwinBoot` 时从 UEFI `GetMemoryMap()` 导出精确描述符表核实全部 64 GiB 分布）。
- `drivers/DarwinBoot/DarwinBootPkg/Driver/WindowSize.h` 当前允许 `256 MiB .. 16 GiB`（`0x400000000`），可直接从 `0x100000000+` 分配 8–16 GiB 连续窗口。

### 串口、HSP 与显示
- **Debug 控制台**：`console=ttyTCU0,115200`，设备树 `/serial`（`nvidia,tegra234-tcu,nvidia,tegra194-tcu`），关联 `hsp@c150000`（`0x0c150000 - 0x0c1dffff`）共享邮箱与 SPE 固件通信。
- **其他硬件 UART**：`serial@3100000`, `serial@3110000`, `serial@3140000`, `serial@31d0000`（`nvidia,tegra194-hsuart`, `/dev/ttyTHS1/2/4`）及 `/dev/ttyAMA0`。
- **显示**：`display@13800000`（UEFI 初始化 GOP 帧缓冲，内核命令行带 `video=efifb:off` 说明 UEFI GOP 原本存在）。

### SMMU 与总线外设（`lspci -nn` 与 DT）
- **SMMU**（3 个 `nvidia,tegra234-smmu,nvidia,smmu-500`）：
  - `iommu@8000000`（`smmu_iso`）
  - `iommu@10000000`（`smmu_niso1`）
  - `iommu@12000000`（`smmu_niso0`）
- **PCIe `0001:01:00.0`**（`pcie@14100000`, config `0x30000000`, MMIO `0x2080000000+`）：Realtek `RTL8125` 2.5GbE `[10ec:8125]`。
- **PCIe `0004:01:00.0`**（`pcie@14160000`, config `0x36000000`, MMIO `0x2140000000+`）：WD Blue SN580 500GB NVMe SSD `[15b7:5041]`，**NVMe BAR0 = `0x2428000000 - 0x2428003fff`**。
- **PCIe `0005:01:00.0`**（`pcie@141a0000`, config `0x3a000000`, MMIO `0x2800000000+`）：Realtek `RTL8852BE` Wi-Fi 6 `[10ec:b852]`。
- **USB**：`usb@3610000`（xHCI Host）与 `usb@3550000`（UDC Device）。
- **eMMC**：`mmc@3460000`（`mmcblk0`, 64GB SanDisk DG4064，未挂载，内置备份系统）。

### 当前存储分区与 UEFI 启动项（`lsblk` 与 `efibootmgr -v`）
- `nvme0n1p10`：63MB FAT32 ESP，挂载于 `/boot/efi`（目前仅有 `/boot/efi/EFI/BOOT/BOOTAA64.efi`，占用 114KB，余 62.9MB）。
- `nvme0n1p1`：32GB ext4，挂载于 `/boot` 与 `/factory`（已用 9.9GB，余 19.7GB），`/boot/extlinux/extlinux.conf` 默认项为 `DEFAULT lzc-orin-runtime`。
- `nvme0n1p16`：LVM2 `ssd_vg-ssd_lv`，426GB ext4 挂载于 `/`（已用 250GB，余 154.1GB）。
- `efibootmgr`：`BootOrder: 0001,0006,...`（`Boot0001` 为 NVMe，`Boot0006` 为 eMMC，`Boot000B` 为 `BootManagerMenuApp`，`Boot000C` 为 `UEFI Shell`）。

## 3. 核心技术阻塞点与精确改造方案

### 阻塞点 1：EL2 -> EL1 降权（主核 `DarwinBoot` + 从核 `PSCI CPU_ON`）
- **代码位置**：
  - `drivers/DarwinBoot/DarwinBootPkg/Driver/DarwinBoot.c:1034`（当前硬性检查 `DarwinCurrentEl() != 4`）
  - `drivers/DarwinBoot/DarwinBootPkg/Driver/Entry.S:84-93`
  - XNU 从核入口 `osfmk/arm64/start.s`（`LowResetVectorBase`）
- **原因**：Orin UEFI 运行在 EL2（`CurrentEL == 8`），且 TF-A `PSCI CPU_ON` 唤醒的从核也从 EL2 进入。
- **改造方案**：
  - `DarwinBoot` 接受 `CurrentEL == 4` 或 `8`；若在 EL2，`Entry.S` 在关缓存后配置：
    - `HCR_EL2 = (1 << 31) | (1 << 40) | (1 << 41)`（`RW | APK | API`，防止 EL1/EL0 PAC 陷入 EL2）
    - `CNTHCTL_EL2 = 3`、`CNTVOFF_EL2 = 0`
    - `CPTR_EL2` 放行 FP/SIMD
    - `VPIDR_EL2 = MIDR_EL1`、`VMPIDR_EL2 = MPIDR_EL1`
    - 开启 `ICC_SRE_EL2`（`SRE | Enable`）
    - 设置 `SCTLR_EL1` 初始态后 `eret` 至 EL1h 跳转到内核入口。
  - XNU `start.s`（`LowResetVectorBase`）增加相同的 `mrs x9, CurrentEL; cmp x9, #8` 分支：若从核由 `PSCI CPU_ON` 以 EL2 进入，原地完成上述 EL2 寄存器初始化并 `eret` 到紧随其后的 EL1 标签继续执行。

### 阻塞点 2：Cortex-A78AE 的 `commpage` PAC 能力识别（`APA` vs `API`）
- **代码位置**：XNU `osfmk/arm/commpage/commpage.c`（当前 UniXNU `patches/xnu-12377/` 已修 `ISAR0` 加密扩展，但尚未包含 `APA`/`APA3` PAC 检测）。
- **改造方案**：直接从 `/home/xxnuo/projects/xnulinux/xnu-patches/0030-linux64-pointer-authentication-by-any-algorithm.patch` 移植，取 `ID_AA64ISAR1_EL1.API`、`APA` 与 `ID_AA64ISAR2_EL1.APA3` 最大值设置 `gARM_FEAT_PAuth`、`gARM_FEAT_PAuth2`、`gARM_FEAT_FPAC`、`gARM_FEAT_FPACCOMBINE` 与 `kHasFeatPAuth`。

### 阻塞点 3：Cortex-A78AE 缺失指令陷入模拟（`SHA3` / `FJCVTZS` / `FRINTTS`）
- **代码位置**：XNU `osfmk/arm64/sleh.c`（`handle_uncategorized`）。
- **改造方案**：直接从 `/home/xxnuo/projects/xnulinux/xnu-patches/0021-linux64-emulate-sha3.patch` 移植纯标量模拟（去掉 `linux64_hook` 与 `linux64_el0_fpu_flush/invalidate`，直接读写当前线程 `thread->machine.uNeon` 与 `arm_saved_state_t`），覆盖 `EOR3`/`BCAX`/`RAX1`/`XAR`、`FJCVTZS` 和 `FRINT32/64Z/X`。

### 阻塞点 4：XNU 裸金属串口输出（`Tegra TCU HSP Mailbox`）
- **代码位置**：XNU `pexpert/arm/pe_serial.c`（放入 SoC 补丁序列）。
- **改造方案**：映射 `hsp@c150000` 的 TCU TX 共享邮箱寄存器，轮询 `bit 31` 空闲后写入 `(1U << 31) | (1U << 24) | ch` 向 SPE 固件发送单字节日志，配合 `vc-text=1` 帧缓冲文本控制台实现双路早启动可观测性。

### 阻塞点 5：根卷与 Data 存储方案 + SMMU 策略
- **Bring-up 初期**：先用小体积测试 ramdisk / `mockfs` / `RamBlock` 验证阶段 1–5（UEFI -> `UniXNU` -> `DarwinBoot` -> XNU -> `ArmDTPlatform` + 12 核 `ArmCpu` SMP + Timer/IPI）。
- **完整系统根卷挂载（两条可选路线）**：
  - **路线 A（外置 USB 3.2 高速 U 盘/移动 SSD，最安全零分区改动）**：首先可在 UEFI 阶段将大体积 `payload`（内核 + `data.dbr`）放于该盘的 FAT32 ESP 分区（突破内置 `/boot/efi` 63MB 限制）；XNU 内核侧适配 Tegra XUSB（`usb@3610000`）平台胶水层对接预链接 `AppleUSBXHCI` + `IOUSBMassStorageDriver`，或配合原生 NVMe 驱动。
  - **路线 B（内置 NVMe 独立分区）**：在线缩容 `ssd_vg-ssd_lv` 腾出 64–100GB 建立独立 GPT 分区存放 `UniXNU` userdata（绝不触碰 `nvme0n1p1` `/boot`、`nvme0n1p10` 原有 `BOOTAA64.efi` 和 `mmcblk0`），并在 XNU 中实现针对 UEFI 已初始化好的 `nvme@2428000000` 的精简 `IOBlockStorageDevice` 驱动（并利用 `kits/ArmSmmu4K` 处理或旁路 `iommu@12000000` stage-1 映射）。

## 4. 无损双系统引导设计（绝不破坏内置 Ubuntu）

- **固件层零刷写**：不修改 QSPI 固件、不替换 `/boot/efi/EFI/BOOT/BOOTAA64.efi`、不修改 `/boot/extlinux/extlinux.conf`、不触碰 `mmcblk0` eMMC。
- **独立目录/外置介质存放**：
  - `UniXNU.efi` 与 `DarwinBoot.efi` 采用 `board.toml` `[payload] loader = "payload"` 模式。
  - 若使用内置 ESP 仅放引导器（<5MB）：放入 `/boot/efi/EFI/UniXNU/UniXNU.efi`；因 `kernel.macho`（~137MB）+ `trustcache` + `data.dbr` 超过 `nvme0n1p10` 的 63MB 容量，**推荐准备一块外置 USB 盘（或从 NVMe 尾部划出独立 FAT32 payload 分区 + userdata 分区）** 存放完整 UniXNU FAT 负载卷与 macOS/iPadOS 镜像窗口，`UniXNU.efi` 启动后会自动扫描所有 `SimpleFileSystem` 卷定位 `\EFI\UniXNU\unixnu.toml`。
- **单次安全触发（`BootNext`）**：
  - 在 Ubuntu 中使用 `sudo efibootmgr -c ...` 创建 `UniXNU` 启动项（**不改变**默认 `BootOrder` 首位的 `Boot0001`），测试时仅执行 `sudo efibootmgr -n <BootNum> && sudo reboot`。
  - 无论 XNU 正常重启、panic 还是硬断电复位，下一次开机必然自动回到 `Boot0001` 原有 Ubuntu（`ssh gpu` 自动恢复）。

## 5. 构建环境与当前硬件连接检查记录

- **远程构建机（`ssh tm`）**：
  - Apple Silicon Mac，macOS `27.2.1 (26B131)`，Xcode `27.2 (27B52)`，`/Volumes/MacData` 剩余 **2.7 TiB**。
  - `/opt/homebrew/bin` 已有 `brew`、`cmake`、`ninja`、`dtc`；开始构建前需安装：
    `brew install llvm@22 lld@22 mtools blacktop/tap/ipsw`
  - `~/projects/xnulinux-resources` 中已有此前构建软件 Metal（`XnuCpuMetal.bundle`）等参考资产。
- **本机（`wa`）Debug 接口状态（需用户确认）**：
  - 当前本机 `lsusb` 仅见键鼠、蓝牙与 `ASM246X`，**未枚举到 `/dev/ttyUSB*` 或 `/dev/ttyACM*`**；同时 `ssh gpu` 上 `/sys/class/udc/3550000.usb/state` 为 `default`（`UNKNOWN`）。
  - 此前 `xnulinux` 调试记录（`/home/xxnuo/projects/xnulinux/docs/macos-image-slimming-and-compression.md:164`）使用的是本机 `/dev/ttyUSB0`（`115200 8N1`）。进入实机重启测试前需先排查线缆/接口并确认串口可读。

## 6. 分阶段实施路线图（Bring-up Roadmap）

- **Phase 0**：确认本机 Debug 串口出字 + 确定负载存放介质（外置 USB SSD/U 盘 vs NVMe 缩容独立分区）与首发目标系统（推荐 `macos-27.3-26C5035r`）。
- **Phase 1（UEFI & UniXNU Menu）**：编译 `UniXNU.efi` + `HelloPayload.efi` + 支持 EL2->EL1 的 `DarwinBoot.efi`，在 QEMU（`smoke.sh` EL2 `virtualization=on`）验证后，通过 `BootNext` 在 Orin 实机验证 UEFI 菜单、串口输出、GOP 分辨率与 64GB UEFI 内存映射导出。
- **Phase 2（Kernel Entry & Platform/SMP）**：建立 `UniXNU-tegra234-common` 与 `UniXNU-orin`（本地模块），合入 EL2->EL1 从核入口、TCU 串口、PAuth `APA` 与 `SHA3/FJCVTZS/FRINTTS` 模拟补丁，在 `ssh tm` 编译内核，验证阶段 4–5（`DARWINBOOT` -> XNU 入口 -> `ArmDTPlatform` -> 12 核 `ArmCpu` SMP、GICv3 定时器与 IPI）。
- **Phase 3（Storage & Root Mount）**：实现 NVMe（或 XHCI USB 存储）块驱动 + `ArmSmmu4K` 验证，接入 `VerifiedRoot` + `RamBlock` Data seed，挂载 `OS`/`SystemOS`/`App` 启动到 `launchd` 与 SSH/控制台 shell。
- **Phase 4（Desktop, Input & Network）**：接入 `GopFramebuffer`、xHCI USB 键鼠/网卡（或 `RTL8125`）及 12 核 `llvmpipe` 软件 Metal bundle，进入完整 macOS 27.3 桌面。

## 7. 实机分区、BootNext 引导与 Phase 1 硬件遥测记录（已验证）

### NVMe 缩容与双系统分区布局（`/dev/nvme0n1`，512B 扇区）
- 在线/恢复模式缩容 `ssd_vg-ssd_lv`（`e2fsck -fy` 修复中断位图 -> `resize2fs 300G` -> `e2fsck -fy` `RC=0` -> `lvreduce -l 77890` -> `resize2fs` 填满 -> `pvresize` -> `sgdisk` -> `partprobe` -> `mkfs.vfat -F 32 -n UNIXNU` -> 最终 `pvresize` -> `e2fsck -fn` 零错误）。
- `p16` (`DATA_PV`, `8E00`, LVM2): `70240832..708337663`（`<304.27 GiB`，`PFree 8.00 MiB`，`PARTUUID = 68159113-9b60-49ce-b3e2-8743ef7b4336`）。
- `p17` (`unixnu-boot`, `0700`, FAT32 `LABEL=UNIXNU`, `UUID=06D5-BE05`): `708337664..710434815`（`1.0 GiB`，`PARTUUID = c4abde0c-893c-4042-9289-3bf619195f8e`）。
- `p18` (`unixnu`, `0700`, raw): `710434816..976773119`（`127.0 GiB`，`PARTUUID = 8a68aa56-2ea2-419a-b4be-a6eb77f737d9`）。
- 未触碰 `nvme0n1p1`（`/boot/extlinux/extlinux.conf`，`DEFAULT lzc-orin-runtime`，sha256 `dd273a83ef60329996c69d3381c2429fe8167d90e1599bd8b2f03ce4a1a8236b`）、`nvme0n1p10`（`/boot/efi/EFI/BOOT/BOOTAA64.efi`，114688B，sha256 `a848c03d3990b9d79c17e0d125e2f5eb149e85c1045388b37161baf05a603c7e`）、`mmcblk0` 与 `ASM246X` Ventoy（`Boot000D`）。

### UEFI 启动项与无损回退
- 注册项：`Boot000E* UniXNU` -> `HD(17,GPT,c4abde0c-893c-4042-9289-3bf619195f8e,0x2a386000,0x200000)/File(\EFI\UniXNU\UniXNU.efi)`。
- `BootOrder`：`0001,000D,0006,0003,0002,0005,0000,0004,0007,0008,0009,000A,000B,000C,000E`（`Boot0001` NVMe Ubuntu 保持首位，无需回退到 `p10`）。
- `p17` 部署文件：`/EFI/UniXNU/UniXNU.efi`、`unixnu.toml`（`timeout = 2`, `fallback_timeout = 3`, `default = "orin-probe"`）、`Payloads/{DarwinBoot.efi,HelloPayload.efi,orin-probe.macho,orin-probe.macho.adt}`。

### `DarwinBoot` 与 `ORIN-PROBE` 实机串口遥测（`.tmp/orin-phase1-boot.log`）
- **异常级别与控制寄存器**：`CurrentEL = 2`（EL2）、`SCTLR_EL1 = 0x30D00800`、`TCR_EL1 = 0x0`、`HCR_EL2 = 0x88000000`、`SCTLR_EL2 = 0x30C5183D`。
- **架构特性寄存器**：
  - `ID_AA64MMFR0_EL1 = 0x101125`：`PARange = 5`（48-bit PA）、`TGran4 = 0`（支持 4 KiB）、`TGran16 = 1`（原生支持 16 KiB）。
  - `ID_AA64PFR0_EL1 = 0x1100000011111112`（GIC 系统寄存器接口可用，FP/AdvSIMD 支持 FP16）。
  - `ID_AA64ISAR0_EL1 = 0x10100010211120`（`SHA3 = 0` 确认缺失；`AES=2`, `SHA1=1`, `SHA2=1`, `CRC32=1`, `Atomic=2`, `RDM=1`, `TS=1`, `DP=1`）。
  - `ID_AA64ISAR1_EL1 = 0x1200031`（`APA = 3`、`GPA = 1`、`API = 0`、`GPI = 0`、`JSCVT = 0`、`FRINTTS = 0`）。
  - `ID_AA64ISAR2_EL1 = 0x0`（`APA3 = 0`、`GPA3 = 0`）。
- **UEFI `GetMemoryMap()` 合并连续 `conv-ram`**：
  - `0x91004000 + 0x6EFDC000`（约 1.73 GiB，紧接 `0x81004000..0x91004000` 的 256 MiB 探针窗口之后）
  - `0x100000000 + 0xF14E4F000`（约 60.33 GiB 连续高地址 DRAM，远高于 Linux `iomem` 剔除 carveout 后的 28.8 GiB）
- **GOP 显示状态**：`GOP unsupported format=3 1920x1080 ppsl=2048 base=0x0 size=0x0`（无外接 DP 时 UEFI 暴露 `PixelBltOnly` 虚拟 GOP，无线性帧缓冲；`DarwinBoot` 已更新为打印 GOP 字段、支持 `RGBX32` 并对 `PixelBltOnly` 回退为 headless：`video base=0x0 display=0 row=0 width=0 height=0 depth=0`）。
- **Phase 1 探针结果**：`ORIN-PROBE: PASS EL1 MMU-OFF PAC-OK TIMER-OK TCU-OK -> PSCI_RESET`。
- **自动回退验证**：`PSCI_RESET` 触发固件重启（`Shutdown state requested 1`），`BootNext` 消费后自动回到 `Boot0001`（`Ubuntu 24.04.4 LTS lzc-aipod-juyizt ttyTCU0` login + `ssh gpu` 恢复，`BootCurrent: 0001`，总耗时 `74.6s`）。

## 8. Phase 2A 裸金属 16K XNU 实机推进与 Phase 3 根因修复记录

### Phase 2A 实机推进历程（`.tmp/orin-phase2-xnu-boot.log`）
- **第 1 次尝试（16 GiB 窗口）**：EL2->EL1、16K MMU、`tegra-tcu=1`、`pmap_startup()` 与 `vm_page_bootstrap: 1035808 free pages, 12768 wired pages` 首启即通；因 `0006` 立即触发 `PSCI SYSTEM_RESET` 导致 TCU 邮箱未排空截断在 `VM b`。补 `3s` 排空延迟与 `2000000U` TX 轮询上限（`UniXNU-tegra234-common` `9ef68e5`）后捕获完整 panic：`kmem_range_init: vm_map_store_lookup_hole() failing for claim compressor, hole 0x2e8b44000 < size 0x540228000 @vm_kern.c:3241`。
- **第 2 次尝试（6 GiB 窗口 `0x180000000` + `window-auto=0`）**：穿过 `kmem_range_init`、`zone_init`、`VM bootstrap done`、`Firehose`、`OSLog`、`mig_table`、`Serial requested`，触发 `pe_init.c:362 Assertion failed: *delta >= 0`（因 `PixelBltOnly` 导致 `v_height = 0`）。追加 `-noprogress`（`UniXNU-orin` `ef19cb9`）后通过。
- **第 3 次尝试（`-noprogress`）**：捕获 `Kernel data abort` 于 `OSMetaClass::postModLoad+0x2a4`（`far = 0xfffffff006ae52e0` = 硬编码的旧 iPadOS 17 `IOAESAccelerator::gMetaClass`），同时实测 EL1 硬件 PAC 生效（`lr = 0x8df22b700bfa93cc`）。切换为 `26C5035r` 真实 22 个符号并拆分为 `original-targets.S` + `original-stubs.S`（21 个 `bti c; b` 桩全部经 `fileset_layout.py` 重定位，`UniXNU-orin` `eaccc02`）。
- **第 4 次尝试（`eaccc02`）**：依次穿过 `IONVRAM`（8192 B）、`AppleImage4 7.0.0`、`AMFI`（`Mac17,11`）、`Sandbox`、`Quarantine`、`EndpointSecurity`、`vnguard`、3 个外部 `trustcache`、`AppleCredentialManager`（`KE[1] SIM=YES SIMT=YES`）、`TegraSourceStorage`（`orin-autoreset=90 s`）、`MAC Framework`，并实读 `SMMU-500 0x12000000`（`IDR0=0x7c013e80 sCR0=0x200001 GFSR=0x0 action=0`，全局 bypass 且 `EXIDS=0`），随后在 `TegraNvmeController::initController()+0x88` 触发 TF-A `Unhandled Exception in EL3`（`esr_el3=0xbe000011` 异步 SError，`elr_el3=0xfffffff00c15be14`），CPU 停在 EL3。

### 关键硬件根因与修复方案
- **PCIe C4 `ExitBootServices` 掉电根因**：`NVIDIA/edk2-nvidia` `uefi-202608.0` 的 `PcieDWControllerDxe` 在 `OnExitBootServices -> UninitializeController` 中关闭 LTSSM、切断 REFCLK 并置位 BPMP `CoreReset`/`CoreAPBReset`（PCIe C4 `0x14160000`），导致 `ExitBootServices` 后访问 `0x2428000000` 触发 EL3 异步 SError。
  - `DarwinBoot.c` 修复：遍历 `gEfiPciIoProtocolGuid` 匹配 NVMe（`0108`/`15b7`），启用 `MEMORY | BUS_MASTER`，定位父级 `NvidiaPciRootBridgeCfgIoGuid`（校验 `'PCIE'` 签名、`CtrlHandle`、`ApplSpace` `0x14100000` 掩码、`size=0x20000`）并关闭 `ExitBootServicesEvent`；同时从 `GetBarAttributes(0)` / 原始 BAR0 计算真实 CPU `BAR0` 回填 ADT（`/arm-io/nvme` `reg` 及 `/chosen/tegra-nvme-bar0`）。
  - `TegraNvme.cpp` 协同：增加 `APPL`（`0x14160000`）复位门控与动态 `BAR0` 查找，拒绝在 `LTSSM_EN`/`PEX_RST` 未置位时访问 `DBI`/`BAR0`。
- **PCIe C4 SMMU 实测映射（`ssh gpu`）**：`iommu-map = <0x0 0x4 0x13 0x1000>`，`iommu-map-mask = <0x0>`，`0004:00:00.0` 与 `0004:01:00.0`（WD Blue SN580）共用单一 StreamID `0x13`；`smmu_niso0` 为 128 组 stream matching、48-bit VA/IPA/PA。
- **FDT `/chosen/framebuffer` 帧缓冲回退**：实机 DP 已连接（`card2-DP-1: connected`, `1920x1080`），`/chosen/framebuffer`（`simple-framebuffer`）指向 `/reserved-memory/framebuffer@10,35E00000`（`0x1035e00000`, size `0x870000`, stride `8192`, `x8r8g8b8`）。`DarwinBoot.c` 的 `ReadBootVideo()` 已在 GOP 为 `PixelBltOnly` 时安全解析 `gFdtTableGuid` 回退发布该帧缓冲。
- **`unique_chip_id`**：`sha256("1422624327649")` 前 16 位十六进制 = `a428214f47572b52`。

### Phase 3 离线就绪状态
- CH340 DTR/RTS 2s 脉冲测试：`orig=0x6, rx=0`，未连接到 Orin 硬件复位脚，实机仍停在 EL3 等待物理复位/断电重启。
- 已备妥一键部署脚本 `.tmp/deploy-phase3.sh`（严格校验 `BOOTAA64.efi`/`extlinux.conf` sha256、`p17`/`p18` `PARTUUID`、`p18` 未挂载与容量、`BootOrder[0] == 0001` 且默认不执行 `efibootmgr -o`；按用户要求跳过慢速 SSH 拉取 `userdata-root.img[.zst]`，改由次日外置盘拷入后执行 `--jetson-userdata /path/on/jetson/userdata-root.img[.zst]` 本地高速写入 `p18`，同时保留 `--local-userdata` 与 `--skip-userdata` 模式，并在 `p17` 配置含 `data-reset=1` 的 `xnu-init` 与持久化 `xnu` 启动项）。
- 100 GiB `data.dbr`（`21,491,872` B packed，sha256 `8297b08324b8a2a2ec970421cf402060ce134c91d292332e8643fb4e69c093d0`，UUID `D47A2340-6400-4A78-9E00-0EA710640001`）首启需配合 `--init-data`（`data-reset=1`）与 `tegra-data-persist=2`。

## 9. Phase 3 实机全链路验证（Boot #1–#7，持久化 macOS 27.3 多用户启动）

### 9.1 `nvme0n1p18` 根镜像刷写
- `userdata-root.img.zst`（`13G`，sha256 `1f2dbd97e5dc921e757288236b016f37075f121c09a67c293dcf201a55f1ff65`）经外置 USB SSD 拷入 Jetson `/home/nvidia/unixnu-cache/`（`103.6 MB/s`，校验通过）并解压写入 `/dev/nvme0n1p18`（解压后 `17,603,493,888` B，sha256 `35b1c581c7074c626b4b3750af93901a988425e42671f1aaeafd7fd6e13de199`，`dd` 写盘约 `560–634 MB/s`）。

### 9.2 实机启动演进与根因修复
| 轮次 | 日志文件 | 关键变更 / 提交 | 实测结果 |
|---|---|---|---|
| Boot #1 | `.tmp/orin-phase3-boot1.log` | `DarwinBoot` `b06d017`（`ReadFdtSimpleFramebuffer` + `ExitBootServicesEvent` 关闭） | `DarwinBoot` 通过（`FDT framebuffer 0x1035E00000`、`BAR0=0x2428000000`）；`TegraSourceStorage` 报 `postModLoad failed (rc=-603963381)`，TF-A 报 `RAS Uncorrectable Error in IOB/ACI`（从核启动 `_cpu_ttep` 未刷 PoC） |
| Boot #2 | `.tmp/orin-phase3-boot2-smp1.log` | `DarwinBoot` `d221e85`（`CC.EN=0` 静默）、`UniXNU-tegra234-nvme` `0362563`（`g_kernel_kmod_info.name`）、`UniXNU-tegra234-common` `5d874d3`（`0010` `cpu_start` PoC 刷写） | `nvme-cc-off=1 csts=0x0`、`postModLoad` 与 RAS 错误归零；无锁 TCU 输出与 `cpu 1` `panic` 交织（`73.1s` 自动回退 Ubuntu） |
| Boot #2B | `.tmp/orin-phase3-boot2b-smp0.log` | `smp=0` 单核定位 | 精确捕获：`Undefined kernel instruction: pc=0xfffffff00a2f21b0 instr=ce0148d7 @sleh.c:1656`（`FairPlayIOKit` EL1 `eor3.16b`，Orin `FEAT_SHA3=0`） |
| Boot #3 | `.tmp/orin-phase3-boot3.log` | `UniXNU-tegra234-common` `d24999c`（`0003` EL1 SHA3 仿真 + `0004` `tegra_tcu_tx_lock`） | `66.6s` 回退；`TegraNvme`（`WD Blue SN580 500GB`、`GPT 'unixnu'` `LBA 710434816..976773119`、`SHNGROOT v2`）、`VerifiedRoot OK`（`OS`/`SystemOS`/`App`）、`apfs_module_start`、`NativeRamBlock started`、`ACM ready=YES`、`AMFI`、`mbinit`、`dlil_init` 全通；触发 `machine_routines.c:3685 Assertion failed: _unsafe_kernel_text_initialized` |
| Boot #4 | `.tmp/orin-phase3-boot4.log` | `UniXNU-orin` `aaaed3f`（ADT `/chosen/kernel-ctrr-to-be-enabled = 0`），仅重编 ADT | `102.9s` 回退；挂载全部 4 个 APFS 卷（`Macintosh HD` `disk6s1`、`SystemOS` `disk7s1`、100 GiB `Data` `disk4s1` `D47A2340-6400-4A78-9E00-0EA710640001`、`AppCryptex` `disk5s1`），`18 firmlinks`、`materialize-library-apple`（334 dirs）、映射 dev dyld 缓存并进入 `/sbin/launchd`（PID 1），`fsck_apfs` clean；`mount-phase-1`（`apfs_boot_util`）尝试在只读 `disk6s1` 建 VM 卷失败触发 `SIGABRT` |
| Boot #5 | `.tmp/orin-phase3-boot5.log` | `UniXNU-orin` `8069ce6`（`apfs-boot-shim=1`）、`kernel.macho.gpuaddon`（`bootshim/apfs_boot_util` `1232` B）、4 模块 `trustcache`、`GpuAddon` ADT、`exec-log=1` | `72.7s` 回退；`apfs_boot_util` phase 1/2 均 `status 0`、`cc_fips_test`（含 ML-KEM/ML-DSA，40 ms）全通、`Early boot complete. Continuing system boot.`，多核确认（`panic(cpu 8 ...)`）；随后 PID 1 `launchd` 因缺失 `security.mac.lockdown_mode_state_public` sysctl 触发 `SIGABRT`（`2/0x6`） |
| Boot #6 | `.tmp/orin-phase3-boot6.log` | `UniXNU-tegra234-common` `934e69c`（`0011` `lockdown_mode_state_public` + `SYSCTL_DECL(_kern_prng)`/`user_reseed_count`）、`UniXNU-orin` `4a7c81a`（`AppleKeyStoreState`、`exec-log=1`、`kern.maxvnodes=99328`、`sleep-disabled=1`）、`UniXNU-tegra234-nvme` `8c28fda`（`AppleKeyStore` 回调与启动）；`orin-autoreset=120`、`data-reset=1` | `77.2s` 回退；`AppleKeyStore started (aks=1 refkey=0)`（`failed to find AppleKeyStore service` 归零）、无 panic、无 PID 1 `SIGABRT`、启动 172 次非 `xpcproxy` 守护进程（155 个唯一进程，含 `logd`/`configd`/`opendirectoryd`/`watchdogd`/`WindowServer`/`coreservicesd`/`DriverKit IOUserDockChannelSerial`/`cloudd`/`sysextd`），`disk4` 提交至 `xid 68`（`pid 180` 后提前出现 `Shutdown state requested 1`） |
| Boot #7 | `.tmp/orin-phase3-boot7-persist.log`（及 `.tmp/orin-phase3-root-boot.log`） | 切换 `default = "xnu"`（移除 `data-reset=1`，验证持久化 `Data`） | **`194.8s` 完整跑满 `orin-autoreset=120` 后干净重启回 Ubuntu**；持久化 `disk4` 直接从 `largest xid 88, best xid 88 @ 161` 挂载并提交至 `xid 228`（7 次 `tx_flush` / `# 140` 事务）；`Early boot complete`、380 次非 `xpcproxy` `exec`（最大 PID `433`），`panic=`/`RAS`/`Unhandled Exception`/`Undefined kernel`/`failed to find AppleKeyStore` 均为 `0`，最终 `TegraSourceStorage: orin-autoreset (120 s) firing restart` -> `ASP: shutting down, drained` -> `Shutdown state requested 1` |

### 9.3 最终已校验部署产物（`.tmp/phase3-efi/`，本机与 `nvme0n1p17` `SHA256SUMS` 8/8 `OK`）
| 文件 | SHA-256 |
|---|---|
| `UniXNU.efi` | `3ba573e2005999e3fd623a48663859a00ef3c97b6ae6b35165f109bd78b1e64d` |
| `DarwinBoot.efi` | `98da78ddf211ab449d33148b882d11a08ef7bac46d35c0d7cc717d857da94a03` |
| `kernel.macho` | `b9bc81809441dcd83e17ae4fa10faa4057f5f61c1e155454a20185e22c669b8e` |
| `kernel.macho.adt` | `2e29756fb1e5546f4bcb0cd93b835683e67c5fe48fb4b9c81153b8f8b203b14b` |
| `kernel.macho.trustcache` | `119df1c30b4950de3c791fc53f2cab3e6eeba101bccda6f7bf8ad982a6f91f06` |
| `kernel.macho.vroot` | `f6c7e465bb0cd07e9e6914288fb3c532dbbc5499c4312eb4d2da335b652f7e47` |
| `kernel.macho.gpuaddon` | `6168a54356ef5cb9048e38471202e58b94dce9cb1e0538c79aff8a21f23aece5` |
| `scratch-data.img` | `8297b08324b8a2a2ec970421cf402060ce134c91d292332e8643fb4e69c093d0` |

### 9.4 最终 Ubuntu 与 UEFI 完整性核验
- `BootCurrent: 0001`，`BootOrder: 0001,0006,0003,0002,0005,0000,0004,0007,0008,0009,000A,000B,000C,000E`（`Boot0001` 首项未变）。
- `/boot/efi/EFI/BOOT/BOOTAA64.efi`：`a848c03d3990b9d79c17e0d125e2f5eb149e85c1045388b37161baf05a603c7e`（未改）。
- `/boot/extlinux/extlinux.conf`：`dd273a83ef60329996c69d3381c2429fe8167d90e1599bd8b2f03ce4a1a8236b`（未改）。
- `nvme0n1p16` (`ssd_vg-ssd_lv`, `<304.26g`, `-wi-ao----`) 挂载 `/` 正常；`nvme0n1p17` `unixnu.toml` 已持久化设为 `default = "xnu"`（不含 `data-reset=1`，`orin-autoreset=120`）。

### 9.5 遗留非阻塞项
- `prng_seedctl` 仍日志 `kern.prng.user_reseed_count: (-1) (2) No such file or directory`（需后续确认注册时机/节点）。
- `loginwindow` 在无 GPU/显示驱动下反复 `status 0x4 reason 2:4`（`SIGILL`，Boot #7 共 12 次），`WindowServer` 保持运行；`OrinDisplayProbe` 需补 `26C5035r` 的 `OriginalLegacyFramebufferABI.h`。
- `contextstored` 日志 `IOUC AppleKeyStoreUserClient failed MACF`（Boot #7 共 15 次）。
- Boot #6 在 `pid 180` 后 `77.2s` 提前触发 `Shutdown state requested 1`（无 `panic(` 或 `orin-autoreset` 文本），Boot #7 未复现且完整跑满 `120s`。
- `DarwinBoot.c` 的 `AdtPatchNvmeBar0Node` 可补充 `(CpuBar0 - *ArmIoParent) + 0x4000 <= *ArmIoSpan` 边界校验。

## 10. 裸金属 `GA10B` (`SM87`) GPU 驱动与 `NativeMetal` 全桌面定版（Boot #44–#45）

### 10.1 跨 Jetson 裸金属 GPU 与用户态 Metal 架构
- **内核驱动（`/home/xxnuo/projects/UniXNU-nvidia-gpu`，`libNvidiaGpu.a`，`12` 个目标文件，`0` 弱符号依赖）**：
  - `HalGa10b`（`0x17b`，`SM87`）：Tegra234 BPMP 电源与时钟使能（`1300.5 MHz` `sys`/`gpc0`/`gpc1`）-> GSP RISC-V ACR（WPR1）-> LS-PMU NVRISCV PTCB 握手 -> `FECS`/`GPCCS` `NETC` Golden GR Context -> `LCE2`（`0xC7B5`）与 `GR0`（`0xC797`/`0xC7C0`）运行表与通道管理。
  - `NvidiaGmmu` / `NvidiaMemory`：5 级 `ver2` GMMU（`16 KiB` XNU 页拆为 `4x4 KiB` GPU PTE，支持 `4K`/`64K`/`2M`），`NNV_MAX_BOS`/`NNV_MAX_MAPPINGS=4096`，自动 VA 尾部追加 `4x4 KiB` 只读零值保护页（`NNV_AUTO_VA_GUARD_BYTES`），`GmmuFaultInfo` 解码 `clientType` 位（`0=GPC`, `1=HUB`）。
  - `BAR2 VM`：为全部 `64` 个通道映射 `eng_method_buffer` 并映射 `GA10B_BAR2_FAULT_BUF_VA=0x300000`（`16384` B）硬件故障缓冲区；通道销毁执行 `CHRAM_UPDATE_DISABLE` -> `RUNLIST_PREEMPT` -> `CHRAM_UPDATE_CLEAR` 与轮询分配防止 PBDMA 状态残留。
  - `HalGspRm`（跨 Jetson 扩展）：面向 Jetson AGX Thor `GB10B`（`tegra264`, PCIe `10de:2b00`, `SM100`/`SM120`, `0xCD97`/`0xCE97`, `6` 级 `ver3` 页表 kind `[11:8]`）预留 GSP-RM `Radix3`、`WPR Meta` 与 `msgq` RPC 抽象接口（当前通过主机单测验证）。
- **用户态 Metal（`/home/xxnuo/projects/UniXNU/drivers/NativeMetal`，`jetson-nvidia` 分支，`NativeNvidiaMetal.bundle`，`arm64e` 16 KiB 页，ad-hoc 签名）**：
  - `AIR -> NIR -> NAK` 原生编译链（`air-to-nak-v12`），`QuartzCore` `240/240`、`SkyLight` `33/33`、`Portrait relightFullsizeInput` 与 `smoke_b29` 全通，实机 `0` `AIR->NAK` 回退。
  - `4096` B 无冲突 `CB0` 布局（`32` 缓冲 `0..511`、`num_wg` `512`、`128` 纹理槽 `528..2575`、`8` FB-fetch 槽 `2576..2703`、`wg_size` `2704`、`16` 采样器 `2720..2783`、`imageblock` `2784..2799`）及 UBO/SSBO 越界钳制与 `256 KiB` `_scratchZeroBo`。
  - 根治 `cli=17 ("gcc")` 边界预取缺页：着色器 `codeBo` 追加 `+8 KiB` 清零保护字节（向 `SET_PIPELINE_PROGRAM_PREFETCH` 传入精确 `sph + sass` 长度），`_pbBo`/`_uploadBo` 追加 `+64 KiB` 环形保护区，Compute `qmd`/`cb0` 改为从 `_uploadBo` 子分配，并补齐 `NNVHeap` `protectionOptions` 等属性消除全部 `SPI-STUB`。
- **显示适配（`UniXNU-orin` 私有封装，共享子模块 `GopFramebuffer` `7b745fb` 与 `DarwinBoot` `9850786` 保持洁净）**：
  - `scripts/build-gop-legacy-display-27.py` 与 `package/OrinLegacyDisplayProbe.cpp` 启用 `legacy-gop-wc=1` 写合并 `1920x1080` GOP 帧缓冲呈现。

### 10.2 Boot #44 与 Boot #45 实机门控验证结果
| 门控 | Boot #44 (`.tmp/orin-phased-desktop-boot44.log`) | Boot #45 (`.tmp/orin-phased-desktop-boot45.log`) |
|---|---|---|
| 硬件自检 | `stage1 PASS` / `stage2 GR0 PASS` / `stage2b GR0 CROP PASS (pixel0=0xff407fbf cbc_max=0x80000200)` | 同左 PASS |
| `G1` 稳定性 | `0` panic、`0` MMU fault（`fault_st=0`, `fault_put=0`）、`0` `vm_page_find_contiguous` | 同左 PASS |
| `G2` 运行时洁净 | `UNRECOGNIZED=0`, `NSException=0`, `SIGSEGV=0`, `SIGTRAP=0`, `CRASH=0`, `AGX MACF=0`（1 条良性 `SPI-STUB -[NNVHeap protectionOptions]`） | **`SPI-STUB=0`**、其余全 `0` PASS |
| `G3` 显示与编译 | `verify_swap failed=0`, `swap rejected=0`, `AIR->NAK=0` | 同左 PASS |
| `G4` 硬件提交 | `sem TIMEOUT=0`, `usr_to=0`, `intr0=0`, `useGr=1 ok=1: 83 / ok=0: 0`, `useGr=0 ok=1: 11 / ok=0: 0`, `WindowServer` `submit #1200` | `sem TIMEOUT=0`, `usr_to=0`, `intr0=0`, `useGr=1 ok=1: 289 / ok=0: 0`, `useGr=0 ok=1: 35 / ok=0: 0`, `waitOk=1: 56 / 0: 0`, 跨 7 客户端 `8,465+` 次提交 PASS |
| `G5` 点亮像素 | `L4547`: `orin-fb: frame 64 (present 97) kind 3: 1701578 lit pixels in (0,8)-(1919,1079)`（82.1% 覆盖） | `L3243`: `orin-fb: frame 57 (present 58) kind 3: 84 lit pixels in (9,8)-(19,25)`（180s 窗口内 `frame 64` 未达打印点） |
| `G6` 桌面守护进程 | 8/9 桌面进程 + Spotlight 0 崩溃退出 | **9/9**（`WindowServer`/`loginwindow`/`Dock`/`Finder`/`SystemUIServer`/`ControlCenter`/`WallpaperAgent`/`NotificationCenter`/`corespotlightd`）+ Spotlight 存活 0 崩溃退出 |
| `G7` 持久化 APFS | `disk6` `xid 5862 -> 6182` RW | `disk6` `xid 6190 -> 6410` RW |
| `G8` 安全回退 | 自动复位回 Ubuntu 24.04（`BootCurrent: 0001`, 哈希一致, `0` D-state `nvgpu`, `p17`/`p18` 未挂载） | 同左 PASS（`orin-autoreset (180 s) firing restart`） |

### 10.3 最终生产部署 `nvme0n1p17` `SHA256SUMS`（无 `orin-autoreset`）
| 文件 | 字节数 | SHA-256 |
|---|---|---|
| `UniXNU.efi` | `108032` | `3ba573e2005999e3fd623a48663859a00ef3c97b6ae6b35165f109bd78b1e64d` |
| `DarwinBoot.efi` | `57856` | `7ef667d449bbbeecea2d5366365e7d666ec2fbb747367d0e32bb12c8b17117e1` |
| `kernel.macho` | `142671872` | `9bff8314f3d883a4243459ad1359866228ece6a7b1b9e75ed5b285196b9d3d6b` |
| `kernel.macho.adt` | `20800` | `5cb3dc4415d4dbc50150e080119b6bf956e8b638a050f7bc701f5a47592a13e2` |
| `kernel.macho.trustcache` | `451340` | `0823c993b07987ee553ec84a875c777d97e92fcee28062199a832f9805400f76` |
| `kernel.macho.vroot` | `1712` | `f6c7e465bb0cd07e9e6914288fb3c532dbbc5499c4312eb4d2da335b652f7e47` |
| `kernel.macho.gpuaddon` | `3357696` | `baeb2346bafda99e3db562e966e86bcb8f3ee8dcf17f062a1a176bf3018546dd` |
| `scratch-data.img` | `21491872` | `8297b08324b8a2a2ec970421cf402060ce134c91d292332e8643fb4e69c093d0` |

- 安全双系统启动命令（在 Ubuntu `ssh gpu` 上执行，不改动 `BootOrder[0] == 0001`）：
  ```bash
  sudo efibootmgr -n 000E && sudo reboot
  ```
- 开源参考对齐：NVIDIA `nv-tegra`（`linux-nvgpu` 与 `open-gpu-doc`）、Mesa `NVK` + `NAK`、Linux 主线 `nova-core` / NVIDIA `open-gpu-kernel-modules`（后续 Thor `GB10B` `HalGspRm` 参考）、`DXMT` `airconv`（AIR 语义互逆校验）。
- 已知环境保持项：`ssh gpu` 默认仍处于 Ubuntu 24.04（`BootCurrent: 0001`，无 `BootNext`），`BOOTAA64.efi`（`a848c03d...`）与 `extlinux.conf`（`dd273a83...`）未修改，`p17`/`p18` 未挂载，UEFI BIOS 保持 DeviceTree 模式。

## 11. 全机桌面外设、60 GiB UMA 与性能演进基线（Boot #46–#119）

在 Boot #45 桌面首通之后，完成了全机硬件适配、60 GiB 统一内存解锁与首轮图形/存储/CPU 性能优化：

- **全机硬件外设**：
  - USB xHCI 键鼠 HID（`OrinUsbXhci.cpp` + `DarwinBoot` XHCI keep-alive + `ArmDTPlatform` USB 电源树，缓存 `RTSOFF`/`MaxIntrs`）。
  - 网络：RTL8125B 2.5GbE（`ethernet=1`）+ RTL8852BE Wi-Fi 6 / BT 5.2（`wifi=2` + `DarwinBoot` PCIe C5 keep-alive）。
  - 音频与视频：Tegra234 HDA HDMI/DP 音频（`audio=1 audio-force-pin=1` + macOS HAL）及 `UniXNU-tegra234-video` Host1x/NVDEC/NVENC VideoToolbox 桥接（`orin-video=1`）。
  - 平台/安全：BPMP 线程安全 IVC 握手、MAXN 3 簇 CPU 睿频 + PWM3 风扇温控、BPMP GPU 温度导出、确定性序列号/FairPlay 身份与 `AppleKeyStoreState` `2051df32`（macOS 27.3 keybag）。
- **内存、CPU 与存储优化**：
  - 启用 `memory-outside=1` 与 60 GiB RAM 压缩器调优，解锁全机 60 GiB UMA（GPU 统一显存 48 GiB / Metal 堆 32 GiB）。
  - 恢复 XNU `-O2` 优化、通用 `umulh` 0-trap `timebase-user=1`、`armcpu-self-ipi=1`、3x4 簇拓扑、`serial=2`、`spotlight-off`、`native-rodata-segment`。
  - `RamBlock` `kStagePool` 提至 32（QD32）；`UniXNU-tegra234-nvme` 加固小 DMA 与并发窗口（`tegra-nvme-queues=1` 实测 `0 EIO`、`2089 MB/s` 顺序写）。
- **GPU 与显示进展及当前已知限制**：
  - `UniXNU-nvidia-gpu`（`5c02aa4`）：64K 大页、`GmmuPtSlabPool`、零拷贝流式导入、nonstall-IRQ 等待、合并 L2/GMMU 刷新、硬件 PMU 空闲计数器利用率及 `AGXAccelerator PerformanceStatistics`。
  - `NativeMetal`（`23ecd50`）：并行着色器编译、持久化 `.nmnak` 缓存、SM87 Ampere Tensor Core HMMA、16-SM `uint4` compute blit、GR draw batching 及未刷批次 BO/TIC 生命周期保护、50us 0-trap 自旋等待。
  - 显示守护基线：因 `fb-gpu=1`（GA10B CE 写 UEFI GOP `0x1035e00000`）仍致物理 HDMI 黑屏/冻结，生产默认保持 `fb-gpu=0` + `legacy-gop-wc=1` + `vsync-fixed=1`；DCE R5 Stage2 零拷贝翻页（`NVC67E`）与硬件光标（`NVC67A`）保持 opt-in。
- **已同步基线提交**：
  - `UniXNU` (`jetson`): `faf4e9c` | `NativeMetal` (`jetson`): `23ecd50` | `GopFramebuffer` (`jetson`): `5a41d58` | `DarwinBoot` (`jetson`): `7514949` | `RamBlock` (`jetson`): `916b997`
  - `UniXNU-orin`: `c607d41` | `UniXNU-nvidia-gpu`: `5c02aa4` | `UniXNU-tegra234-common`: `ff23fec` | `UniXNU-tegra234-nvme`: `e40c6d9` | `UniXNU-tegra234-video`: `56a4a98`
