# Luminol Live Photo（LUMIX DC-S5 机内实况照片插件 `liveph.s5p`）

面向 **[Luminol](https://github.com/LumiMod/Luminol)** 插件生态的 **Panasonic LUMIX DC-S5（一代 / `MC801` / 官方 V2.90 基线）** 机内实况照片插件。

本仓库 fork 自 [shejicat/Luminol-FormatFactory](https://github.com/shejicat/Luminol-FormatFactory)。原版 `fmtfac.s5p` 的 **HSP → HEIF**、**RW2 → S5M2** 等格式转换原样保留，实况照片（Live Photo）一条流程重写为 **`liveph.s5p`**：

- 按住红色录制键录 3 秒后 **不需要回放、不需要按「保存帧画面」**：用相机自己的视频硬件解码接口直接解出**视频第 0 帧**，压成 2880×1920 JPEG 封面；
- **苹果 / 安卓的照片格式可以分别选择** HEIC 或 JPG（默认 苹果 HEIC、安卓 JPG）；
- **拍完自动合成**，或先攒着 **稍后批量合成**；
- 合成中继续拍照 / 再录一条实况 / 关掉实况录普通视频都行：当前合成自动让路（清掉半成品并重排），录完再重试；
- 双平台合成从约 80 秒降到约 42–48 秒。

> **致谢**：底座、Hook 引擎、16 MiB 托管动态堆、`dir_list` 与 OpenVG UI 框架来自 [LumiMod/Luminol](https://github.com/LumiMod/Luminol)；格式转换与实况照片的最早实现来自 [shejicat](https://github.com/shejicat/Luminol-FormatFactory)。

---

## ⚠️ 兼容性与安全须知

1. **仅限 Panasonic LUMIX DC-S5（一代，`MC801`）** + 基于官方 **V2.90** 的 Luminol 运行时。
2. **不改原片**：不修改、不删除 `DCIM\` 中的 `.HSP` / `.RW2` / `.MOV` / `.JPG`，转换结果写到 SD 卡根目录的 `LIVE\`、`HEIC\`、`S5M2\`（中间文件在 `LTMP\`）。
3. **可逆**：从卡槽 1 SD 卡的 `MODS\LIST.TXT` 去掉 `liveph.s5p` 一行（或删除文件）即可回到原厂行为。
4. 本项目以 **GPL-3.0** 开源，与 Panasonic 无任何官方关联。

---

## 一、核心功能

### 1. 机内实况照片（3 秒 → Apple Live Photo / Android Motion Photo）

- **3 秒限录**：`Luminol → 格式工厂 → 功能开关 → 实况3秒模式`（也可在取景界面短按 Fn1 开关，本次开机有效）打开后，按红色录制键自动录 3 秒停止（沿用原版对 0x068263CE 的 hook）。
- **首帧封面（headless）**：录完自动调用相机自身的视频硬件解码链路（异步 `0x065C6316`，视频 FBDC `0x8AB1` → 10-bit `0x0A31` 8+2 split-plane），正确 10→8 bit 取整后由插件内嵌的纯整数 baseline JPEG 编码器（`plugins/liveph_inc/jpeg_sw_impl.h`，无堆、无浮点）压成 2880×1920 JPEG。**不再回放存帧**，也不需要模拟按键。
  - `实况工坊 → 自动取第一帧做封面` 可关；关掉后回到老流程：手动「选择视频 + 对应封面JPG → 开始合成实况」。
- **平台与格式**（均为菜单项，可持久化）：
  - **目标设备格式**：苹果 iOS / 安卓通用 / iOS+安卓双输出（默认双输出）。
  - **苹果照片格式**：`HEIC`（默认；把视频首帧的 HEVC IDR 无损重封装进 HEIF，2880×1920 10-bit）/ `JPG`（用上面解出的封面 + 配对 MOV）。
  - **安卓照片格式**：`JPG`（默认，`MVIMG_xxxx.MP.JPG`）/ `HEIC`（`MVIMG_xxxx.MP.HEIC`，同样用视频首帧 HEVC）。部分手机相册（如小米）只认 JPG，按需选。
  - 输出在 `LIVE\`：iOS 为 `Lxxxxxxx.HEIC|JPG` + `Lxxxxxxx.MOV` 配对（ContentIdentifier 一致）；安卓为单文件 Motion Photo（GCamera XMP / ColorOS 兼容）。
- **合成时机**（需「自动取第一帧做封面」开启后才可改）：`拍完自动合成`（默认）或 `稍后批量合成`。
  - 稍后：录完先把 6.14 MB 的 10-bit 首帧帧存到 `LTMP\<stem>.FR1` 并把任务记到插件 KV（跨重启），之后在 `实况工坊 → 批量合成实况` 一次处理。
- **合成中继续拍**：合成期间按快门拍照、按红键再录一条实况、或关掉实况直接录普通视频都可以。录像/拍照的 DCIM 写入一打开，当前合成会立刻中止 → 删除半成品 → 同一任务重新排队（不计失败）；录像结束后自动从头重试。不会产生坏的 MVIMG，也不会报「实况失败」。
- **合成速度**：直接写 `LIVE\`（省掉一次整拷）、源视频读一次进内存（DRAM）供两个平台共用、192 KB 大块拷贝；双平台合成约 42–48 秒（原约 80 秒）。

### 2. Format Factory 原有转换（保留）

- **HLG 照片 `.HSP` → 标准 10-bit HEIF**（`.HIF` / `.HEIC`）：O(1) 流式无损 HEVC 重封装，保留 BT.2020 / HLG。
- **DC-S5 `.RW2` → DC-S5M2 `.RW2`**：2-Pass 流式转码（不占整帧内存），移植 EXIF / MakerNote；RAW+JPG 时复用相机 JPG 做预览。
- **图片工坊 → 补转全部未转图片**：一次把卡上未转的 `.HSP` / `.RW2` 批量转完。

### 3. 菜单（Luminol → 格式工厂）

- **功能开关**：HSP 自动转 HEIF、HEIF 输出后缀、RW2 自动转 S5M2、S5M2 预览策略、实况3秒模式（本次开机）、暂停后台队列
- **实况工坊**：选择视频文件、对应封面JPG、目标设备格式、开始合成实况、自动取第一帧做封面、苹果照片格式、安卓照片格式、合成时机、批量合成实况、清空队列与缓存
- **图片工坊** / **运行状态** 同原版

---

## 二、快速安装

1. 确保相机卡槽 1 的 SD 卡已安装 **[LumiMod/Luminol](https://github.com/LumiMod/Luminol)**（`S5_DK.BIN`）。
2. 下载本仓库 [`release/liveph.s5p`](release/liveph.s5p)（可对照 [`release/SHA256SUMS.txt`](release/SHA256SUMS.txt)），复制到 SD 卡 `\MODS\liveph.s5p`。
3. 在 `\MODS\LIST.TXT` 里新增一行 `liveph.s5p`。
4. 插回相机开机 → **菜单 → 扳手 → 其他 → Luminol →「格式工厂」**。

---

## 三、机内快速上手

**拍实况（自动首帧）**
1. `Luminol → 格式工厂 → 功能开关`，打开 **「实况3秒模式」**（或者取景界面短按 Fn1）。
2. 按相机**红色录制键**：开始录，3 秒自动停。之后无需操作，后台自动合成并写入 `\LIVE\`（`实况工坊` 里能看到统计与最近结果）。
3. 想攒着一起做：把 `实况工坊 → 合成时机` 改 **「稍后批量合成」**，拍完随时去 `实况工坊 → 批量合成实况`。

**给已有视频补做实况**
- `实况工坊 → 选择视频文件` 选好视频 →「开始合成实况」。
- 自动首帧关闭时还需要先指定 `对应封面JPG`。

---

## 四、从源码自行编译

1. 克隆 [LumiMod/Luminol](https://github.com/LumiMod/Luminol) 并准备 ARM GCC 工具链。
2. 把本仓库的 `plugins/liveph.c`、`plugins/liveph_inc/`（`jpeg_sw_impl.h`、`mp_pack_impl.h`）与 `plugins/fmtfac_shell.h` 复制到 `Luminol/plugins/`。
3. 在 Luminol 根目录：
   ```bash
   python3 tools/build_devkit.py --mod-only
   ```
   产物在 `Luminol/out/mods/liveph.s5p`（Gate 3 审计：`Zero-FPU=OK`、`Zero-ARM-BLX=OK`、`max_stack 752 B`）。

---

## 五、开源协议

GPL-3.0，详见 [`LICENSE`](LICENSE)。任何基于本项目的衍生作品需同样以 GPL-3.0 开源并保留原作者署名。
