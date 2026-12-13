# Eva — an offline voice assistant built for cars that were never meant to run it

> **No documentation. No SDK. No source code. Nothing to Google.**
> Just a closed Android head unit, a decompiler, a car in the parking lot — and the goal of making it
> obey a driver who speaks Russian or Azerbaijani, fully offline.
>
> *Case study. The code is private (a commercial product). This page is the story of how it was built.*

**Role:** project lead and main engineer — reverse engineering, Android system app, speech pipeline,
model evaluation, build & release tooling, update server

**Timeline:** June 2026 → now

**Stack:** Java · Android system app & accessibility service · sherpa-onnx (streaming zipformer) · Whisper (fine-tuned) ·
rubert-tiny classifier · ONNX Runtime · apktool / smali · Python · Bash

| | |
|---|---|
| 🚗 Car models | **4 in production**, 2 more in progress, plus a port to a second automaker |
| 🗣 Languages | **Russian + Azerbaijani** (Turkish prototyped) — on-device, no cloud |
| 🧩 Commands | catalogue of **149 car commands**, mapped per model (111–132 per car) |
| 🏷 Brands | **2 white-label brands** from one source tree — 8 signed APKs per release |
| 🎙 Voice | **500+ pre-rendered phrases**; on-device TTS benchmarked and rejected |
| 📡 Network | fully offline; **~1 KB/hour** of traffic when idle |
| ✅ Tests | **39 suites, 6 338 gate checks**, 482 installer cases — on every build |

---

## Why this was hard

Building for a phone, you have docs, an emulator and a million answers online.
Here there was none of that — it's closer to embedded work than to app development:

- **A black box.** The head unit runs a vendor's closed Android build. No SDK, no API reference,
  no headers — the only "documentation" is the factory apps' bytecode.
- **Every car is different.** Four models, four firmware versions, four ways to open the same window.
  What works on one car silently does nothing on the next.
- **Shared hardware.** The microphone, the steering-wheel button, the audio DSP and the on-screen character
  all belong to the factory software. Eva has to borrow them without breaking anything.
- **Tight resources.** The speech models run on the head unit's CPU next to navigation and media.
  Memory, load time and latency are budgets, not nice-to-haves.
- **Safety.** A misheard command can open a door at speed. "I'm not sure, did you mean…?" is always
  better than a confident wrong action.
- **The only test bench is a real car.** Every hypothesis ends with walking to the parking lot,
  saying a phrase and reading the logs.

## How it works

```mermaid
flowchart TD
    A[Wheel button / wake word] --> B[Streaming ASR on the head unit<br/>sherpa-onnx + contextual biasing]
    B -- second language --> W[Fine-tuned Whisper<br/>decodes the command in background]
    B --> C[Deterministic command core]
    W --> C
    C -- unsure --> D[Tiny BERT classifier<br/>asks the driver back]
    D --> C
    C --> E[Vehicle bridge<br/>reverse-engineered factory services]
    E --> F[(Windows · climate · seats · doors<br/>media · navigation)]
    C --> G[Pre-rendered voice clips]
```

## 1 · Reverse engineering a car with no documentation

**The toolbox.** Decompilers and apktool/smali to read and patch factory APKs; `adb`, `logcat`, `dumpsys`
and `screenrecord` on a live car; and — because grepping gigabytes of decompiled firmware took minutes —
**my own search index over every decompiled APK of every firmware version**, which answers *"which
class shows this string on screen?"* or *"who calls this method?"* in a fraction of a second.

**Decompile what already works.** The factory settings, climate and assistant apps *do* open windows and
set temperatures — so I read their bytecode and traced which internal system services they call, with
which arguments and in which order. Every command Eva supports is a call I found, reproduced and
confirmed on a real car.

**Ask the car itself.** Guessing doesn't scale to four models, so Eva probes the car on start-up: on one
model it walks **2 502 function IDs** and finds that 1 901 are available and 591 are dead ends. That table,
not my memory, decides what Eva offers on that car.

**Don't trust the vendor's constants.** "Turn off the climate" only switched off the front row. The
factory code had two named constants for the rear row — both dead. The working one was a third,
undocumented zone bit, found by trying values on a live car. Now "turn off the climate" switches off both
rows, and "rear" / "front" address their own row.

**Borrow, don't fight.** The steering-wheel button, the microphone and the animated on-screen character
belong to the factory assistant. Eva intercepts the button and decides whether a press means *start
listening*, *stop talking* or *close*; shares the microphone and hands it back during calls; and drives
the factory character — patched so that "Listening…" and Eva's answers appear in the driver's language,
in the car's own UI.

## 2 · Teaching it to listen

**Russian: steer a model instead of training one.** A streaming zipformer runs on the head unit, and a
hand-built list of **378 domain words** biases it toward car vocabulary — so *"driver's seat"* wins over
everyday words that sound alike. Hotword weights and beam size were tuned by hand for
short, noisy in-car commands.

**Azerbaijani: there was no model.** No streaming Azerbaijani speech model exists — not in sherpa, not on
Hugging Face. So we built a hybrid:

- the fast Russian streaming model keeps catching the wake word and the end of the phrase — instantly;
- the audio after "Eva" goes to a **Whisper model fine-tuned on our command set**, decoded in the
  background on the head unit;
- the text goes through a stem dictionary (**1 190 stems, all 111 commands** of that model) into the
  same command core as Russian.

We benchmarked every option before shipping:

| Option | Accuracy | Latency after speech |
|---|---|---|
| Whisper on the whole utterance | 39/64 verbatim, WER 18.8% | ≈ 1.8 s, up to 2.5 s |
| Turkish model + dictionary | 7/64 | instant |
| **Hybrid — shipped** | wake word **64/64**, commands WER 17% | wake word instant, command ≈ 1.5 s |

On the head unit itself the Whisper model loads in 1.2–1.4 s, peaks at ~360 MB and decodes a phrase in
0.55–0.85 s.

**Train on real speech, measure on held-out speech.** We collected **666 real-world phrasings** for 41
commands plus a "not a command" class, trained the rules on 80% and kept 20% hidden. On the hidden part
accuracy went from **68% → 87%**, and false triggers from **44% → 5%**.

**Synthetic benchmarks lie.** A smaller fine-tuned Whisper was 7× faster (48 vs 340 ms) but looked 3× worse
on synthetic test audio — so it was rejected. Then we tested on the car's real microphone: the tiny
model got **7/8** commands right, the "better" one **5/8**. Since then, no model is chosen without real
cabin recordings.

**The driver was 50× quieter than Eva.** Recordings from one model showed the driver's speech peaking at
0.0006–0.0012 while Eva's own voice hit 0.058. An absolute silence threshold cut phrases in half;
switching to a threshold relative to cabin noise fixed it.

**Bugs that taught me humility.**
- *"Set the volume to thirty"* used a word missing from the dictionary. The unknown word was silently
  dropped, leaving *"thirty… set"* — and Eva set the **temperature to 30**. Now unknown objects are never
  dropped silently.
- *"Close the rear monitor"* was heard as *"close the seat"*, and Eva turned off the seat heating.
  Rule since then: an object without a clear action is **not a command**.
- Eva heard her own answers through the microphone and obeyed them. Fixed with an echo window around
  her own playback.

## 3 · Living on someone else's hardware

- **A car that rebooted at night.** One model restarted after long sleep. The cause was Eva: holding the
  microphone with the screen off kept the **audio DSP awake**, and the system eventually rebooted. Eva
  now goes dormant 1.5 s after the screen turns off.
- **Files the app couldn't see.** Model files pushed next to the app got the wrong **SELinux label** and
  were invisible to it. The fix that removed a whole class of install bugs: ship the model inside the APK.
- **Never block the main thread.** Waiting for the car's services or the network on start-up caused ANRs,
  and three ANRs put the app into safe mode. All waiting moved to background threads — the main thread
  never waits for the car or the network.
- **A race measured in milliseconds.** The on-screen character got stuck on the edge of the screen.
  Frame-by-frame screen recording showed that "show bubble" and "show text" arrived in the same
  millisecond. A 150 ms gap fixed it.
- **Talking back without the cloud.** We benchmarked on-device TTS on the head unit: the larger model
  needed 1.4 GB and 70–100 s to load, and kept 2–4 cores busy while speaking. Instead, Eva plays
  **500+ pre-rendered clips** — instant and identical every time.

## 4 · One codebase, many cars

By October there were four diverging copies of the code, one per car model. I merged them into one source
tree with per-model blocks and a single CLI — `setup · build · verify · test · install · release`.

- **One command builds 2 brands × 4 models.** A gate checks package, signature, model and version and
  refuses to ship if anything is off.
- **The installer detects the car model itself** — 482 installer test cases.
- **Over-the-air updates** per model and brand, with a safe mode if a new version starts crashing.
- **Licences tied to the vehicle**, so reinstalling the app never loses them.

## What I'd do differently

- Treat the per-model "service map" as data from day one, not as code in each fork.
- Record real in-car audio for every language **before** choosing a model.
- Never clear the device log during a live test — I once wiped the exact log the driver was about to send me.

---

**The code is private, but I'm happy to walk through the architecture, the reverse-engineering process
and the speech pipeline on a call.**
[Telegram](https://t.me/dexnot) · [email](mailto:danilkuz79@gmail.com)
