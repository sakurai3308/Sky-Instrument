# Sky-Instrument
光遇乐器音源插件

### 光遇十五键采样音源 & 谱面工坊

> 一个原生 VST3 插件：在 DAW 里把 MIDI / 编曲轨道变成光遇 15 键图谱，在线编辑、用真实 Sky 乐器采样试听，并导出 Sky Studio 可打开的 TXT、3:4 竖版十五键图 PDF/PNG 与数字简谱。

> 项目名为 **Sky Instrument**；插件二进制、安装目录与 CMake 目标沿用 `Sky Instruments.vst3` / `SkyInstruments_VST3`，下方安装与构建命令中的文件名均以实际产物为准。

![15-Key Chart Editor](docs/screenshots/chart.png)

<p align="center">
  <img src="docs/screenshots/sampler.png" width="100%" alt="Sky Instruments Sampler 与 8 音乐器 1/2/5/6 映射">
</p>

---

## 功能特性

### 🎹 采样音源（Sampler）
- 支持 **29 套 Sky Instruments 乐器采样**（Piano、Flute、Harp、Guitar、Violin、Xylophone、Disc、Bell、Drum 等）。
- 15 键映射：默认 **Major Scale (15 keys)**，按键位 `Y U I O P / H J K L ; / N M , . /` 对应十五键音阶；另提供 **Chromatic (15 keys)** 半音排列。
- **8 音自动识别**：只有 8 个有效采样的乐器（Bell O/T、Disc O/T、Drum O/P）自动映射为  
  **前四个采样 → 低音 1、2、5、6；后四个采样 → 中音 1、2、5、6**，按 1/2/5/6 即为原速采样，不再错位变调。
- 可调 **Root Note / Key Layout / Pitch Stretch / Loop Samples / Volume / Attack / Decay / Sustain / Release / Reverb**。
- 采样目录可在界面内选择（`Samples Folder...`），并随 DAW 工程状态一起保存。

### 🎼 十五键图谱编辑器（15-Key Chart）
- **导入 MIDI**：`Import .mid → 15-Key Chart`，也可直接把 `.mid` 文件拖进窗口；自动检测调式、BPM、拍号并转换为 15 键图谱。
- **读取 DAW 当前轨道（实验性功能，目前仍不完善）**：点击 `● Read DAW Track` 后让宿主实时播放一遍编曲轨道，播放结束后自动把捕获到的 MIDI 转成图谱（VST3 无法直接读取宿主静态 MIDI 片段）。该功能目前存在**长休止可能提前结束、变速/变拍号不支持、循环回绕与调式误判**等问题，结果需要人工核对，详见 [Read DAW Track 的已知问题](#read-daw-track-的已知问题功能尚不完善)；要精确结果请优先使用 `Import MIDI (.mid)`。
- **可视化编辑**：
  - 鼠标左键工具可切换：**Select（选择）/ Draw（书写）/ Erase（擦除）**
  - 鼠标右键固定为选择模式，**长按音符可拖动**到其它格子/音高
  - 支持框选、追加选择、单音试听、整曲播放、`> Chord` 当前格和弦试听
- **自选试听音色**：`Sound:` 下拉框可选择任意 Sky Instruments 乐器作为编辑器试听音色（加载完成前自动用正弦波兜底）。
- 每个格子保留原始 MIDI 的全部音符，不限制每格音数（最多 15 键）。

### 📤 导出
- **Sky Studio TXT**：UTF-16 LE BOM 的 Sky Studio JSON 格式（`songNotes[{time, key: "1Key0..1Key14"}]`），可直接导入 Sky Studio。
- **十五键图 PDF / PNG**：**3:4 竖版 1800×2400**，极简黑白纯方格谱面，4×8 格/页，适合手机查看。
- **数字简谱 PDF / PNG**：**3:4 竖版**，数字 1–7、高低音点、调号 `1 = X`、BPM、小节线与声部分行。

示例产物：[十五键图谱例 PDF](docs/example-chart.pdf) · [数字简谱例 PDF](docs/example-jianpu.pdf)

### ⌨️ 常用快捷键

| 快捷键 | 功能 |
|---|---|
| `Ctrl + A` | 全选 |
| `Ctrl + C` / `Ctrl + X` / `Ctrl + V` | 复制 / 剪切 / 粘贴（粘贴自动扩格） |
| `Ctrl + Z` / `Ctrl + Shift + Z` / `Ctrl + Y` | 撤销 / 重做 |
| `Delete` / `Backspace` | 删除选中音符 |
| `Esc` | 取消选择 |
| `←` / `→` | 切换选中格 |
| `Space` | 播放 / 停止 |
| `V` / `B` / `E` | 切换 选择 / 书写 / 擦除 工具 |
| `Y U I O P` `H J K L ;` `N M , . /` | 在选中格中输入对应键位音符 |
