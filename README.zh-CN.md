[English](README.md)

# OpenTune Beats

> 给它一条伴奏，它会找出拍点、小节首拍和每一段的速度，结果是一份 JSON。

<p align="center"><img src="docs/images/readme/beat-grid-zh.png" alt="opentune-beats 对一条测试音轨的输出：波形上标出 97 拍和 25 个小节首拍，100.00 与 120.05 BPM 两个速度段，变速处的放大图，以及 JSON 里的 tempoChanges 片段。" width="820"></p>
<p align="center"><sub>opentune-beats 0.1.0 对项目自带合成测试曲的真实输出：识别出 100 与 120 BPM 两段。图里也看得到误差：变速后第一拍偏晚，第二拍漏了，结尾多报两拍。</sub></p>

一首歌中途变速时，一个 BPM 数字描述不了它。OpenTune Beats 是一个小巧的命令行工具，它分析伴奏，给每一段测出各自的速度，
人声的节奏就可以一段一段地修。[OpenTune MCP Server](https://github.com/synchain-oss/opentune-mcp-server)
的 `beat-grid` skill 用的是它，在那里由 AI 助手替你运行。脚本和别的工具也可以直接调用它。

[官网](https://www.synchain.cn/zh) · [Releases](https://github.com/synchain-oss/opentune-beats/releases) · [快速开始](#快速开始) · [输出格式](docs/output.md)

**状态：** 早期版本 0.1.0。Windows x64 和 macOS 的程序以及模型文件都在
[Releases](https://github.com/synchain-oss/opentune-beats/releases) 页面。

OpenTune Beats 由 [Synchain](https://www.synchain.cn/zh) 制作，不是 OpenTune 官方项目；OpenTune 是 DAYA STUDIO 的项目。

## 为什么用 OpenTune Beats

- **跟得上变速。** 歌里每一段都有自己的 BPM。项目自带的测试曲从 100 BPM 变到 120 BPM，它报出的是 100.00 和 120.05。
- **一个程序，不用再装别的。** 不需要 Python、PyTorch 或任何系统库。模型文件要另外下载。
- **离线可用。** 运行时不下载任何东西；加载模型前，会先用已知的校验值核对每个模型文件。
- **方便脚本调用。** 结果是打印到标准输出的 JSON，日志走标准错误。JSON 里只写输入文件的名字，不带所在的文件夹。

**已知局限：** 它只负责测量，不修节奏，也不设置工程速度。请给它伴奏或原曲混音，因为纯人声上的节拍跟踪不可靠。
变速后的头几拍可能偏晚或漏掉，紧挨着变速点的短段落可能测错。输入必须是 WAV 文件。详见[局限](#局限)。

## 快速开始

如果你用的是 [OpenTune MCP Server](https://github.com/synchain-oss/opentune-mcp-server) 的 Claude Code 插件，
这一节可以跳过：它的 `beat-grid` skill 会在你同意后下载本工具（默认模型约 85 到 90 MB），并替你运行。想自己运行的话：

1. 从 [Releases](https://github.com/synchain-oss/opentune-beats/releases) 下载：对应你系统的压缩包、
   `mel_spectrogram.onnx`，以及 `beat_this_final.onnx` 或 `beat_this_small.onnx`。
2. 解压压缩包，把模型文件放进程序旁边一个名为 `models` 的文件夹。
3. 对伴奏或原曲混音的 WAV 文件运行（PowerShell 里写 `.\opentune-beats`，macOS 上写 `./opentune-beats`）：

```text
opentune-beats analyze song.wav --pretty
```

这条命令用的是 `final` 模型。如果只下载了 `beat_this_small.onnx`，请加上 `--model small`。

它会打印一个 JSON 对象。下面是图中那条测试曲真实输出的节选，`// …` 表示省略的部分：

```jsonc
{
  // …
  "beats": [
    {
      "index": 0,
      "timeSec": 0.5000,
      "rawTimeSec": 0.5000,
      "confidence": 1.0000,
      "isDownbeat": true,
      "bar": 1,
      "beatInBar": 1,
      "segment": 0
    },
    // … 其余 96 拍
  ],
  // … "segments"：两个速度段的完整信息
  "tempoChanges": [
    {
      "atSec": 28.9899,
      "fromBpm": 100.000,
      "toBpm": 120.049,
      "kind": "step"
    }
  ],
  // … "refinement"
  "summary": {
    "beats": 97,
    "downbeats": 25,
    "segments": 2,
    "dominantBpm": 120.049,
    "lowConfidenceSegments": []
  },
  "warnings": []
}
```

图和这段节选都来自 `opentune-beats analyze tempo-map.wav --pretty`，用的是默认模型。想自己生成同一条测试曲，在本仓库的克隆里运行
`node bench/gen.mjs --map bench/tempo-map.json --out tempo-map.wav`。每个字段的含义见 [docs/output.md](docs/output.md)。

## 功能

- **输入：** 伴奏或原曲混音的 WAV 文件。不要用分离出来的人声：节拍跟踪在纯人声上不可靠。
  只有干声时，请自己提供速度（BPM、click 音轨或 MIDI 文件）。
- **输出：** 打印到 stdout 的 JSON：
  - 每一拍和每个小节首拍的时间，带置信度；
  - tempo map：恒速段的起止、BPM、拍号候选与置信度，并统一半速 / 倍速的读法；
  - 对照音频的起音包络，把拍点精修到毫秒级；
  - 工具版本、模型名与 SHA-256、处理参数。
- **模型：** `--model final`（默认，约 80 MB，最准）或 `--model small`（约 10 MB）。

OpenTune 工程只有一个速度。分段的 tempo map 用来修正人声节奏；要不要设工程速度、用哪一段，
由用户另外决定。

## 原理

节拍与小节首拍的激活值来自 [Beat This!](https://github.com/CPJKU/beat_this)（CPJKU，ISMIR 2024），
经纯 Rust 移植 [beat-this-rs](https://github.com/danigb/beat-this-rs) 运行。恒速段切分、半速 / 倍速统一和毫秒级精修是我们自己的代码，按公开的论文与描述编写。

## 精度

用已知 tempo map 的 MIDI 渲染或按参数生成的伴奏来测，覆盖变速、无拍空白与不在拍上的人声式起音。
目标：拍点绝对误差的中位数小于 5 ms，95 分位小于 15 ms；另报 ±70 ms 容差下的 F 值。同一批合成素材
还给 tempo map 本身设门槛：稳定素材必须只有 1 段、变速素材的分段数与真值相差不超过 1、每段 BPM 与
真值相差不超过 1%、稳定素材置信度不低于 0.8，且精修不得让拍间隔离散度变大。多段变速素材的拍点 F 值
照报但不设门槛，因为模型在变速后会沿用旧速度一段时间（见 [docs/output.md](docs/output.md) 的局限）。
仓库里只放标注与生成脚本，不放任何音频。

## 局限

- 变速会被滞后跟随：模型在变速后会沿用旧速度一段时间，变速点附近的拍点可能偏晚，也可能漏掉。
- 音乐结束后可能多报一两拍。
- 紧挨着变速点的短段落可能测错。我们用合成音轨测试时，6 小节左右的段落不可靠，`small` 模型比 `final` 更差，
  而且测错时不一定带有警告。
- 空白不会被补出来：`beats` 只保留模型报出的拍点。两段之间的空白由 `segments[].gapAfterSec` 描述，
  需要空白内拍点的调用方按 `bpm` 推导。
- 精修只在明确更好时才采用；否则该段保留模型的原始拍点并标 `refinement: "skipped"`。
- 置信度是拟合质量，不是「速度正确的概率」。
- 只承诺 WAV；输入上限 2 GiB、一小时，采样率须在 8 000 至 384 000 Hz；RF64/BW64 直接给出清楚的错误。

## 平台

Windows x64 与 macOS（universal2，同时支持 Apple 芯片和 Intel），两种二进制都由 CI 构建。没有 Linux 版。
每次发布包含两个压缩包、三个模型文件与 `SHA256SUMS`；发版流程见 [docs/RELEASE.md](docs/RELEASE.md)。

## 许可

MIT，见 [LICENSE](LICENSE)。Beat This! 的代码与模型权重都是 MIT 许可。模型的部分训练数据受版权保护
或采用受限的知识共享许可，见 [NOTICE](NOTICE)。

## Synchain 的其他项目

[Synchain](https://www.synchain.cn/zh) 是在浏览器里运行的音乐与音频制作协作平台。相关仓库：
[OpenTune MCP Server](https://github.com/synchain-oss/opentune-mcp-server)，它让 AI agent 操作 OpenTune，并用本工具测节拍网格。
