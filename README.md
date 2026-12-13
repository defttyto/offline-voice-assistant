# Eva — an offline voice assistant for EV head units

> Case study. The code is private (a commercial product), so this page tells the story instead:
> what the problem was, what I had to take apart to solve it, and what broke along the way.

**What I did:** reverse engineering, the Android app, the speech pipeline, the build system, the update server

**Timeline:** June 2026 → now

**Stack:** Java · Android (system app, accessibility service) · sherpa-onnx · Whisper · Vosk (v1) · tiny BERT classifier · Python (server) · Bash build tooling

| | |
|---|---|
| Car models | **4 in production**, 2 more in progress, plus a port to a second automaker |
| Languages | Russian, Azerbaijani (Turkish prototyped) |
| Brands | **2 white-label brands** from one source tree — 8 APK variants per release |
| Voice | **500+ pre-rendered phrases**, no cloud TTS at runtime |
| Network | works fully offline; **~1 KB/hour** of traffic when idle |
| Tests | **39 test suites** on every build, a phrase bench per language |

---

## The problem

The cars came with a factory voice assistant that understood only Chinese and depended on a cloud
that doesn't work outside China. Drivers had a voice button on the steering wheel that did nothing useful.

The goal: say *"open the driver's window"*, *"set 21 degrees"*, *"heat the rear seats"* in Russian —
and have the car do it. Offline, instantly, on stock head units we don't have source code for.

## How it works

```mermaid
flowchart TD
    A[Wheel button / wake word] --> B[Offline ASR<br/>sherpa-onnx + hotwords]
    B --> C[Rule-based NLU core]
    C -- unsure --> D[Tiny BERT classifier<br/>asks the driver back]
    D --> C
    C --> E[Vehicle bridge<br/>factory services]
    E --> F[(Windows · climate · seats<br/>doors · media · navigation)]
    C --> G[Pre-rendered voice clips]
```

- **Speech** runs on the head unit: sherpa-onnx with a hot-word list of ~380 domain words,
  so "Eva" and car vocabulary win over similar-sounding everyday words.
- **Understanding** is a deterministic rule core first. A small transformer classifier is only a fallback —
  and when it's not sure, Eva asks instead of guessing. A wrong window opening at 100 km/h is worse than a question.
- **Actions** go through the car's own internal services, found by reverse engineering (below).
- **Voice** is a pack of pre-rendered clips, so answers are instant and sound the same with no network.
- **Updates and licences** come from a small server of my own: over-the-air feeds per car model and brand.

## What I had to take apart

**The car's internal services.** There is no public API for "open the window". I decompiled the factory
apps that *do* open windows — settings, climate, the original assistant — and traced which system
services they call and with what arguments. Every command Eva supports is a call I found, reproduced and
checked on a real car. Each car model does it slightly differently, so each model got its own map.

**The steering-wheel button.** The button belongs to the factory assistant. Eva has to catch it first,
decide whether this press means *start listening*, *stop talking* or *close*, and never fight the factory
app for it.

**The microphone.** The factory assistant keeps the microphone for itself. Eva has to share it, give it back
when a call or the factory app needs it, and take it again without the driver noticing.

**The on-screen character.** The factory assistant has an animated character on the screen. Instead of
drawing my own window on top, Eva drives the factory character — it shows "Listening…" and Eva's answers,
in the driver's language.

## Things that broke (and what they taught me)

- **Eva heard herself.** Her own answer came back through the microphone and was taken as a new command.
  Fixed with an echo window around playback — and a test that plays answers into the recogniser.
- **"Eva" sometimes works only on the third try.** The wake word competes with the factory one for the same
  microphone. Still being tuned: hot-word boosting and a rework of how the microphone is re-armed after each turn.
- **A character stuck on the edge of the screen.** Found only by screen-recording frame by frame:
  Eva sent "show bubble" and "show text" in the same millisecond, and the animation lost the race.
  A 150 ms gap fixed it.
- **A language with no good model.** For Azerbaijani there was no small offline model good enough, so I
  benchmarked Whisper sizes on a real car microphone, not on synthetic audio. The smallest model was
  7× faster and more accurate *in the car* than a bigger one that won on paper.
  One build heard *"close the rear monitor"* as *"close the seat"* and turned the seat heating off —
  after that, any phrase about seats without a clear function became "not a command".
- **One app, many forks.** By October there were four diverging copies of the code, one per car model.
  I merged them into one source tree with per-model blocks and a single CLI
  (`setup · build · verify · test · install · release`) that builds every model and brand and refuses
  to ship if any check fails.

## Shipping it

- **Builds:** one command builds 2 brands × 4 models; a gate checks package, signature, model and version
  before an APK is allowed out.
- **Installs:** an installer that detects the car model itself — 482 installer test cases.
- **Updates:** over-the-air feeds per model and brand, with a safe mode if a new version starts crashing.
- **Licences:** tied to the vehicle, so reinstalling or renaming the app doesn't lose them.

## What I'd do differently

- Build the per-model "service map" as data from day one instead of discovering it per fork.
- Record real in-car audio for every language before choosing a model — synthetic benchmarks lied twice.
- Never clear the device log during a live test: I once wiped the exact log the driver was about to send me.

---

The code is private. I'm happy to walk through the architecture and the reverse-engineering process on a call —
[Telegram](https://t.me/dexnot) · [email](mailto:danilkuz79@gmail.com).
