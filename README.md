# Luminol Format Factory（LUMIX DC-S5 机内格式工厂插件 `fmtfac.s5p`）

面向 **[Luminol](https://github.com/LumiMod/Luminol)** 插件生态的 **Panasonic LUMIX DC-S5（一代 / `MC801` / 官方 V2.90 基线）** 机内流式格式转换与实况照片插件。

无需电脑转码，全部转换均以 **O(1) 常数内存流式读写** 运行在相机后台线程，完整保留原厂 `DCIM/` 文件不覆盖，转换结果独立输出到 SD 卡根目录的 `HEIC/`、`S5M2/` 与 `LIVE/` 文件夹，拔卡即 100% 恢复原厂状态。

> **致谢与上游项目**
> - 插件底座、Hook 引擎、16 MiB 托管动态堆、原生目录枚举 `dir_list` 与 OpenVG UI 框架：[LumiMod/Luminol](https://github.com/LumiMod/Luminol)
> - 感谢 Luminol 维护团队在底层架构与多核并发方面的评审建议与持续演进。

---

## ⚠️ 兼容性与安全须知

1. **适用机型与固件**：仅限 **Panasonic LUMIX DC-S5（一代，型号代码 `MC801`）**，且已刷入基于官方 **V2.90** 的 Luminol 运行时（建议 `LumiMod/Luminol` `191accc` 或更新版本，以完整支持 `api->dir_list` 与 `api->heap_alloc`）。**严禁**用于 S5II / S5IIX 或其他固件版本。
2. **零破坏原片**：插件不会修改或删除相机 `DCIM/` 中的原始 `.HSP` / `.RW2` / `.MOV` / `.MP4` / `.JPG`，所有生成文件均写入独立的 `\HEIC\`、`\S5M2\`、`\LIVE\` 目录。
3. **可逆卸载**：从卡槽 1 SD 卡的 `\MODS\LIST.TXT` 移除 `fmtfac.s5p` 或删除 `\MODS\fmtfac.s5p` 即可完全恢复原厂行为。

---

## 一、核心功能一览

### 1. HLG 照片 `.HSP` → 标准 10-bit HEIF（`.HIF` / `.HEIC`）
- **O(1) 流式 Annex-B HEVC 无损重封装**，零重编码、零画质损失。
- 完整保留 **BT.2020 / HLG `nclx` 色彩信息**、SPS / `hvcC` 与自包含 EXIF。
- 默认输出 `.HIF`（FAT32 / exFAT 全兼容），支持在菜单切换为 `.HEIC`（exFAT 自动生效，FAT32 自动回退 `.HIF`）。

### 2. DC-S5 `.RW2` → DC-S5M2 `.RW2`（RawFormat 6 → 8）
- **2-Pass O(1) 流式转码**（仅占 2 行 Bayer 缓冲，无需 48 MB 整帧内存），让 Lightroom / 手机修图软件直接按 S5M2 色彩配置识别 S5 RAW。
- 完整移植拍摄 EXIF / IFD0 与 MakerNote，RAW+JPG 拍摄时自动复用相机直出的高清 `.JPG` 作为 `PREVIEW_FULL` 预览图。
- 自动检测 HLG / HSP 格调并弹窗提示曝光差异。

### 3. 机内实况照片（Live Photo / Motion Photo，零视频重编码）
- **多平台格式支持**（菜单可选）：
  - **苹果 iOS Live Photo**：输出配对 `.JPG` + `.MOV`（原视频零位移追加小 `mdat` + UUID + `still-image-time` 元数据，隔空投送 / 导入 iPhone 相册直接识别播放）。
  - **安卓通用 / 小红书 Motion Photo**：单文件 `.JPG`（标准 Google Motion Photo v2 + 小红书 + **OPPO / 一加 ColorOS 16** `oplus_8388608` + 剥离 `udta` 伪 `FF D9` + FastStart `ftyp→moov(lpex)→mdat` 重排 + `stco/co64` 偏移校准，实测索尼、OPPO、一加、小米手机均可原生识别动态照片）。
  - **iOS + 安卓双输出**：一次合成同时生成双平台文件。
- **3 秒智能限录**：开启实况模式后按红色录制键立即开录，原生限制 3 秒自动停止（Hook `0x068263CE`，与 `v_patch.s5p` 零冲突）。
- **多段连拍 + EXIF 时间戳唯一锁定配对**：
  - 支持连续拍摄最多 **8 段** 实况视频不丢失；
  - 合成期间继续按红键拍下一段时，后台 SD I/O 自动在字节偏移处暂停让路，录完 3 秒后原地无损续传，绝不中断或失败；
  - 在回放界面点「保存帧画面」时，自动读取该 `.JPG` 的 EXIF `DateTimeOriginal` 与待选视频精确比对（`≤ 4 秒` 唯一锁定）：**绝不张冠李戴**，旧视频保存帧自动安全忽略不串台。
- **三阶段简洁左边缘引导 & 紧凑进度条**：
  - 拍完待选帧时左边缘依次提示：`请按回放键` → `请按播放键` → `选帧后保存`（误切到非待选视频时橙色提示 `切回待选段`）；
  - 左侧竖向紧凑进度条（`y=138..410`）完全避开左下角麦克风与底部曝光参数条：**黄色 = 处理中**、**绿色 = 完成**（区分「转换完成」与「扫描完成」）、**红色 = 失败**。

### 4. 「实况工坊」与「图片工坊」
- **实况工坊**：
  - 开机进入即通过原生 `api->dir_list()` 自动扫描 SD 卡视频与照片，无需先回放或手动点扫描；
  - 切换视频时自动按时间戳锁定带出**该视频专属的对应封面**（保存多张可在其中切换；无封面时提示「无封面(请回放存帧)」，点击直接关闭菜单跳转回放）；
  - 菜单下方空白区提供 **并排 208×136 双大图彩色预览**（左侧视频预览、右侧封面预览；无封面显示灰色占位提示），切换选项卡 0ms 即时消失无残留。
- **图片工坊**：
  - 支持一键 **「补转全部未转图片」**（自动扫描 `DCIM\###_PANA` 中所有 `.HSP` 与 `.RW2`，跳过 `HEIC/` 与 `S5M2/` 中已存在输出的文件，批量后台转码）；
  - 同时支持单独补转最新一张 HSP / RW2。

---

## 二、快速安装（普通用户）

1. 确保相机卡槽 1 的 SD 卡已安装最新版 **[LumiMod/Luminol](https://github.com/LumiMod/Luminol)** 运行时（`S5_DK.BIN` 建议基于 `191accc` 或更新版本）。
2. 下载本仓库 [`release/fmtfac.s5p`](release/fmtfac.s5p)（可对照 [`release/SHA256SUMS.txt`](release/SHA256SUMS.txt) 校验完整性），复制到 SD 卡的 `\MODS\fmtfac.s5p`（严格保持 8.3 文件名）。
3. 用纯文本编辑器打开 SD 卡的 `\MODS\LIST.TXT`，新增一行：
   ```text
   fmtfac.s5p
   ```
4. 安全弹出 SD 卡，插回相机 **卡槽 1** 开机，进入 **菜单 → 扳手(设置) → 其他 → Luminol →「格式工厂」** 即可使用。

> **关于「实况工坊」菜单内 208×136 双大图预览**：
> 当前 Luminol 主线默认在打开菜单面板时隐藏插件 HUD（上游团队正在规划官方的分层菜单 HUD ABI）。
> - 使用上游原版 `S5_DK.BIN` 时，本插件的**全部转码、自动扫描、EXIF 锁定实况合成、回放选帧引导与取景器进度条均 100% 正常工作**，仅「实况工坊」菜单内的并排双预览卡片不会显示。
> - 如果希望立刻在菜单内看到并排 208×136 双大图预览，编译 Luminol 时对主线应用本仓附带的 2 行补丁 [`patches/s5_ui_render_menu_hud.patch`](patches/s5_ui_render_menu_hud.patch) 即可。

---

## 三、机内快速上手

### 拍实况照片（推荐流程）
1. 进入 **Luminol → 格式工厂 → 功能开关**，开启 **「实况照片模式」**（按 `Q` 保存配置）。
2. 在取景界面直接按相机**红色录制键**，自动录制 3 秒后停止；左侧显示蓝色 **`请按回放键`**。
3. 按相机 **回放键** → 左侧提示 **`请按播放键`** → 按上键/触屏播放并暂停在想要的瞬间 → 左侧绿色提示 **`选帧后保存`** → 点「保存帧画面」。
4. 后台立即以黄色进度条自动合成实况照片并输出到 `\LIVE\`；合成期间可直接继续按红键拍下一段，前一段会自动让路续传不中断！

### 给之前拍过的视频补做实况
1. 进入 **Luminol → 格式工厂 → 实况工坊**，插件会自动扫描卡上最新 16 段视频与对应封面。
2. 拨盘选择目标视频：
   - 若右侧已显示对应封面预览，直接点 **「开始合成实况」**；
   - 若右侧显示灰色「暂无封面」，选中「对应封面JPG」按 `MENU/SET` 即可一键跳转回放保存帧画面。

### 批量补转未转换的 HSP / RW2
- 进入 **Luminol → 格式工厂 → 图片工坊**，点击 **「补转全部未转图片」**，自动跳过已转文件，一次性将全部未转换的 `.HSP` 和 `.RW2` 后台转换到 `\HEIC\` 与 `\S5M2\`。

---

## 四、从源码自行编译（开发者）

1. 克隆上游 [LumiMod/Luminol](https://github.com/LumiMod/Luminol) 仓库并配置 ARM GCC 工具链（详见 Luminol 文档）。
2. 将本仓库的 [`plugins/fmtfac.c`](plugins/fmtfac.c) 与 [`plugins/fmtfac_shell.h`](plugins/fmtfac_shell.h) 复制到 `Luminol/plugins/` 目录。
3. *(可选，启用菜单内 208×136 双大图预览)* 在 `Luminol` 根目录应用补丁：
   ```bash
   git apply /path/to/Luminol-FormatFactory/patches/s5_ui_render_menu_hud.patch
   ```
4. 在 `Luminol` 根目录执行编译与安全审计：
   ```bash
   python3 tools/build_devkit.py --mod-only
   ```
   编译产物位于 `Luminol/out/mods/fmtfac.s5p`（Gate 3 审计确认 `Zero-FPU=OK`、`Zero-ARM-BLX=OK`、`max_stack <= 1024 B`）。

---

## 五、开源协议

本项目基于 **GNU General Public License v3.0（GPL-3.0）** 开源，详见 [`LICENSE`](LICENSE)。

- 你可以自由使用、研究、修改和再分发本项目，任何基于本项目的衍生作品需同样以 GPL-3.0 协议开源并保留原作者署名。
- 本项目与 Panasonic Corporation 无任何官方关联，请自行承担刷机及使用第三方插件的风险。
