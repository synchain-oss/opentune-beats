[中文说明](README.zh-CN.md)

# OpenTune Beats

> Give it a backing track and it finds the beats, the first beat of each bar and the tempo of each section, and prints them as JSON.

<p align="center"><img src="docs/images/readme/beat-grid-en.png" alt="Output of opentune-beats for a test track: the waveform with 97 beats and 25 downbeats, two tempo sections of 100.00 and 120.05 BPM, a close-up of the tempo change, and the tempoChanges part of the JSON." width="820"></p>
<p align="center"><sub>Real output of opentune-beats 0.1.0 on the project's synthetic test track: two tempo sections, 100 and 120 BPM. The errors show too: after the change the first beat is late and the second is missing, and two extra beats are reported at the end.</sub></p>

When a song changes tempo, a single BPM number does not describe it. OpenTune Beats is a small command-line tool
that analyses the backing track and gives each section its own tempo, so the timing of a vocal can be corrected
section by section. The `beat-grid` skill of
[OpenTune MCP Server](https://github.com/synchain-oss/opentune-mcp-server) uses it, and there an AI assistant runs it
for you. Scripts and other tools can run it directly.

[Website](https://www.synchain.ca/) · [Releases](https://github.com/synchain-oss/opentune-beats/releases) · [Quick start](#quick-start) · [Output format](docs/output.md)

**State:** early release, version 0.1.0. The programs for Windows x64 and macOS and the model files are on
[Releases](https://github.com/synchain-oss/opentune-beats/releases).

OpenTune Beats is made by [Synchain](https://www.synchain.ca/). It is not an official OpenTune project; OpenTune is a
project of DAYA STUDIO.

## Why OpenTune Beats

- **It follows tempo changes.** Each section of the song gets its own BPM. On the project's test track, which goes
  from 100 to 120 BPM, it reported 100.00 and 120.05.
- **One program, nothing else to install.** It runs without Python, PyTorch or system libraries. The model files are a
  separate download.
- **It works offline.** It downloads nothing when it runs, and it checks each model file against a known checksum
  before it loads it.
- **It is easy to use from a script.** The result is JSON on standard output and the logs go to standard error. The
  JSON names the input file without its folder.

**Known limits:** it only measures. It does not correct the timing and does not set a project tempo. It needs the
backing track or the full mix, because beat tracking on a vocal alone is unreliable. Right after a tempo change
beats can come late or be missed, and a short section next to a change can be measured wrong. The input has to be a WAV file. More
under [Limitations](#limitations).

## Quick start

If you use the Claude Code plugin of [OpenTune MCP Server](https://github.com/synchain-oss/opentune-mcp-server), you
can skip this: its `beat-grid` skill downloads this tool after you agree (about 85 to 90 MB with the default model)
and runs it for you. To run it yourself:

1. Download from [Releases](https://github.com/synchain-oss/opentune-beats/releases): the archive for your system,
   `mel_spectrogram.onnx`, and `beat_this_final.onnx` or `beat_this_small.onnx`.
2. Unpack the archive and put the model files in a folder named `models` next to the program.
3. Run it on a WAV file of the backing track or the full mix (in PowerShell write `.\opentune-beats`, on macOS
   `./opentune-beats`):

```text
opentune-beats analyze song.wav --pretty
```

This uses the `final` model. If you downloaded only `beat_this_small.onnx`, add `--model small`.

It prints one JSON object. This is a shortened excerpt of the real output for the test track in the picture; `// …`
marks what is left out:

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
    // … 96 more beats
  ],
  // … "segments": the two tempo sections in full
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

The picture and this excerpt come from `opentune-beats analyze tempo-map.wav --pretty` with the default model. To make
the same track yourself, run `node bench/gen.mjs --map bench/tempo-map.json --out tempo-map.wav` in a clone of this
repository. Every field is explained in [docs/output.md](docs/output.md).

## What it does

- **Input:** a WAV file of the backing track or the full mix. Not an isolated vocal: beat
  trackers are unreliable on a vocal alone. If you only have a dry vocal, give the tempo
  yourself (a BPM, a click track or a MIDI file).
- **Output:** JSON on stdout:
  - every beat and downbeat time, with a confidence value;
  - a tempo map: constant-tempo segments with their start, end, BPM, time-signature
    candidates and confidence, with half-time and double-time readings reconciled;
  - beat times refined to the millisecond against the onset envelope of the audio;
  - the tool version, the model name and its SHA-256, and the processing parameters.
- **Models:** `--model final` (the default, about 80 MB, best accuracy) or `--model small`
  (about 10 MB).

OpenTune projects have a single tempo. The per-section tempo map is for correcting vocal
timing; setting the project tempo stays a separate choice for the user.

## How it works

Beat and downbeat activations come from
[Beat This!](https://github.com/CPJKU/beat_this) (CPJKU, ISMIR 2024) through
[beat-this-rs](https://github.com/danigb/beat-this-rs), a pure-Rust port. The tempo segmentation,
the half-time and double-time reconciliation and the millisecond refinement are our own code,
written from published descriptions.

## Accuracy

Measured on accompaniments rendered from MIDI or generated from parameters with known tempo
maps, including tempo changes, breakdowns and off-beat vocal-like onsets. Targets: median
absolute beat error under 5 ms and 95th percentile under 15 ms; the F-measure at ±70 ms is
reported as well. The same synthetic material gates the tempo map itself: one segment for a
steady track, a segment count within one of the truth for a multi-tempo track, every segment's
BPM within 1 % of the truth, a confidence of at least 0.8 on steady material, and a refinement
that does not widen the inter-beat interval spread. The beat F-measure of the multi-tempo
material is reported but not gated, because the model carries the old tempo for a while after a
change (see the limitations in [docs/output.md](docs/output.md)). The repository holds only the
annotations and the generation scripts, never audio.

## Limitations

- A tempo change is followed with a delay: the model keeps the previous tempo for a while, so the
  beats around a change can come late or be missed.
- One or two extra beats can be reported after the music ends.
- A short section next to a tempo change can be measured wrong. In our tests with synthetic tracks, a
  section of about 6 bars was unreliable, the `small` model did worse than `final`, and a wrong reading
  did not always come with a warning.
- A breakdown is not invented: `beats` keeps only the beats the model reported. A gap between two
  segments is described by `segments[].gapAfterSec`, and a caller that needs the beat times inside
  it derives them from `bpm`.
- The refinement is only applied when it clearly improves a segment; when it would not, the
  segment keeps the model's times and reports `refinement: "skipped"`.
- The confidence is a fit quality, not a probability that the tempo is right.
- Only WAV is promised; inputs are limited to 2 GiB, one hour and a sample rate of 8 000 to
  384 000 Hz, and RF64/BW64 is refused.

## Platforms

Windows x64 and macOS (universal2, for Apple silicon and Intel); CI builds both. There is no Linux
binary. A release holds the two archives, the three model files and `SHA256SUMS`;
[docs/RELEASE.md](docs/RELEASE.md) describes how a release is built.

## License

MIT; see [LICENSE](LICENSE). The Beat This! code and model weights are MIT licensed. Part of
the data the models were trained on is copyrighted or under restricted Creative Commons
licenses; see [NOTICE](NOTICE).

## More from Synchain

[Synchain](https://www.synchain.ca/) is a collaboration platform for music and audio production that runs in the
browser. Related: [OpenTune MCP Server](https://github.com/synchain-oss/opentune-mcp-server), which lets an AI agent
operate OpenTune and uses this tool for its beat grid.
