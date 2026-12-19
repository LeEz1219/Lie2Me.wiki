# Lie2Me documentation

Play a short round, compare how a sentence sounds on different takes, or follow a recording through the source code. Lie2Me runs on your computer. Its experimental meter tracks changes against a baseline or examples you labeled. It cannot establish whether anyone is telling the truth.

**[Get v0.1.2](https://github.com/LeEz1219/Lie2Me/releases/tag/v0.1.2)** · **[Play the sample](https://github.com/LeEz1219/Lie2Me/wiki/04-User-Guide#try-the-missing-keys)** · **[Explore the app](https://github.com/LeEz1219/Lie2Me/wiki/Overview)** · **[Browse the source](https://github.com/LeEz1219/Lie2Me)**

[![Lie2Me v0.1.2 processing a synthetic recording on Ubuntu, with waveform, caption timestamps and the voice pitch meter.](https://raw.githubusercontent.com/LeEz1219/Lie2Me/main/docs/screenshots/live-captions.png)](https://github.com/LeEz1219/Lie2Me/wiki/04-User-Guide#watch-the-same-sentence-change)

*One sentence, three deliveries.* The speaker repeats “I put my keys on the kitchen table.” Listen for the higher middle take in [The missing keys.wav](https://raw.githubusercontent.com/LeEz1219/Lie2Me/main/docs/demo/The%20missing%20keys.wav). At 23 seconds the only calibrated cue is pitch. Compare the [script](https://github.com/LeEz1219/Lie2Me/blob/main/docs/demo/transcript.txt) with the [captions at the end of the round](https://github.com/LeEz1219/Lie2Me/wiki/04-User-Guide#read-the-sample-summary).

## Start here

| I want to… | Open this page |
| --- | --- |
| Get the app working | [Windows x64](https://github.com/LeEz1219/Lie2Me/wiki/06-Build-and-Compile-Guide#windows) · [Ubuntu 26.04](https://github.com/LeEz1219/Lie2Me/wiki/06-Build-and-Compile-Guide#ubuntu) · [Apple M-series](https://github.com/LeEz1219/Lie2Me/wiki/06-Build-and-Compile-Guide#macos) |
| Play with a friend | [Set up the camera and mic](https://github.com/LeEz1219/Lie2Me/wiki/04-User-Guide#1-play-a-one-minute-round) · [Try the scripted game](https://github.com/LeEz1219/Lie2Me/wiki/04-User-Guide#6-play-the-scripted-comparison-game) |
| Check what is running | [Choose a graphics processor](https://github.com/LeEz1219/Lie2Me/wiki/04-User-Guide#3-choose-a-processor) · [Install and update models](https://github.com/LeEz1219/Lie2Me/wiki/04-User-Guide#install-only-what-you-need) |
| Understand a result | [Read the display](https://github.com/LeEz1219/Lie2Me/wiki/04-User-Guide#5-read-the-session-cards) · [Review the evidence](https://github.com/LeEz1219/Lie2Me/wiki/03-Medical-Point-of-View) · [Save a report](https://github.com/LeEz1219/Lie2Me/wiki/04-User-Guide#8-save-and-protect-your-results) |

**Windows preview.** The [portable ZIP](https://github.com/LeEz1219/Lie2Me/releases/download/v0.1.2/Lie2Me-v0.1.2-windows-x64.zip) is unsigned and untested. Extract the entire folder and open `bin\Lie2Me.exe`. Use **Model setup** for weights. English lip reading is restricted to non-commercial research.

## The six guides

| Guide | A question it answers |
| --- | --- |
| [01 · Source code deep dive](https://github.com/LeEz1219/Lie2Me/wiki/01-Source-Code-Deep-Dive) | What happens between a click on Update and switching to the new model? |
| [02 · Source models](https://github.com/LeEz1219/Lie2Me/wiki/02-Source-Models) | Who made each model, what does it compute, and how much work does it take? |
| [03 · Medical point of view](https://github.com/LeEz1219/Lie2Me/wiki/03-Medical-Point-of-View) | What can a brief facial or voice change tell an observer? |
| [04 · Illustrated user guide](https://github.com/LeEz1219/Lie2Me/wiki/04-User-Guide) | How do I run a session, read the cards and protect my results? |
| [05 · Accuracy and testing](https://github.com/LeEz1219/Lie2Me/wiki/05-Accuracy-and-Testing) | How do we measure an improvement without tuning on the final examples? |
| [06 · Build and compile guide](https://github.com/LeEz1219/Lie2Me/wiki/06-Build-and-Compile-Guide) | What do I need to build and debug the desktop on my computer? |

## Reference library

* **Signals and comparisons** · [Audio](https://github.com/LeEz1219/Lie2Me/wiki/AUDIO) · [Vision](https://github.com/LeEz1219/Lie2Me/wiki/VISION) · [Visual speech](https://github.com/LeEz1219/Lie2Me/wiki/VISUAL-SPEECH) · [Practice profiles](https://github.com/LeEz1219/Lie2Me/wiki/REFERENCE)
* **Models and libraries** · [Model catalog and terms](https://github.com/LeEz1219/Lie2Me/wiki/MODELS) · [Ubuntu dependencies](https://github.com/LeEz1219/Lie2Me/wiki/Native-Dependencies) · [Windows and Mac inference](https://github.com/LeEz1219/Lie2Me/wiki/Native-Inference)
* **Experiments** · [Benchmark commands](https://github.com/LeEz1219/Lie2Me/wiki/BENCHMARK) · [Historical measurements](https://github.com/LeEz1219/Lie2Me/wiki/PERFORMANCE) · [Native build evidence](https://github.com/LeEz1219/Lie2Me/wiki/05-Accuracy-and-Testing#native-build-evidence)
