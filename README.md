<div align="center">

![Genesis Aeon](genesis-aeon.png)

# Genesis AIOS

**A voice-first Linux desktop that learns from everyday use.**

[Watch the demos](#watch-the-demos) · [How it works](#how-it-works) · [All 138 stages](CHANGELOG.md) · [Get involved](#get-involved)

</div>

I started Genesis with a question. Could I ask my computer why it keeps showing the same warning at startup, then wake up to a tested suggestion for fixing it?

Genesis runs on physical hardware and combines Arch Linux, a Rust init process and a Qt 6 desktop on Wayland. Voice is the main way I use it, and the keyboard and mouse still work offline.

**Aeon · Stage 137** · This public development journal follows the working system and its experiments. The source tree is private and there’s no public installer yet.

## Watch the demos

| [![How Genesis investigates problems overnight](https://i.ytimg.com/vi/0dZub8MHIAg/hqdefault.jpg)](https://www.youtube.com/watch?v=0dZub8MHIAg&list=PLGhTJ0cqV_HE) | [![Introducing Genesis Aeon](https://i.ytimg.com/vi/Q9iJG_kbf_Y/hqdefault.jpg)](https://www.youtube.com/watch?v=Q9iJG_kbf_Y&list=PLGhTJ0cqV_HE) |
| :--- | :--- |
| [How Genesis investigates problems overnight](https://www.youtube.com/watch?v=0dZub8MHIAg&list=PLGhTJ0cqV_HE) · 10:12 | [Introducing Genesis Aeon](https://www.youtube.com/watch?v=Q9iJG_kbf_Y&list=PLGhTJ0cqV_HE) · 10:53 |

**More videos** · [29 December development update](https://www.youtube.com/watch?v=GYHx6qNooYU&list=PLGhTJ0cqV_HE) · 12:24 · [28 December development update](https://www.youtube.com/watch?v=IwbBGImbvEU&list=PLGhTJ0cqV_HE) · 19:42 · [Genesis AI overview](https://www.youtube.com/watch?v=tegU3QWtF-Y&list=PLGhTJ0cqV_HE) · 5:15

[**Watch the full Genesis playlist on YouTube ↗**](https://www.youtube.com/playlist?list=PLGhTJ0cqV_HE)

## What happens overnight?

When the same warning keeps appearing, Nyx can compare recent boots with earlier ones. If the evidence still warrants it, Nyx can ask GPT a follow-up question about how to test a proposed fix.

With overnight testing enabled, Genesis ranks supported experiments, merges duplicates and runs **at most two attempts a day, one at a time**. Each experiment runs offline in a disposable QEMU virtual machine. Genesis keeps the measurements and discards the temporary disk changes.

In the morning, **Nyx Intelligence → Experiments** shows the investigation, the before-and-after measurements and a recommendation. I can approve a proposal for further work, defer it or reject it. Installing a change takes a separate decision.

## Messaging while I sleep

Say **“I’m going to bed”** and Genesis can switch linked messaging services into sleep mode for up to eight hours. The opening reply identifies Genesis as an AI. Local rules handle a few follow-up questions without sending the conversation to a cloud model.

| Service | Who gets a reply | Limit per sleep window |
| --- | --- | --- |
| WhatsApp | Individual chats only | Four replies per person |
| Telegram | One selected group, starting with a mention or direct reply | Three replies in the same conversation |

**“I’m awake”** ends the window. The computer needs to stay online. These integrations are experimental. The WhatsApp client is unofficial.

## How it works

| Component | What it does |
| --- | --- |
| **Voice** | Uses ChatGPT for conversation and reasoning. The user controls microphone activation. |
| **Neural Pathway** | Connects requests to local tools and checks which actions are permitted. |
| **Guardian** | Monitors startup and desktop health, records faults and runs bounded recovery steps. |
| **Nyx** | Uses a local language model to review recurring problems and suggest improvements in the background. |
| **Adaptive Brain** | Keeps local records searchable so earlier observations can inform later decisions. |

## The feedback loop

```mermaid
flowchart TD
    A[Guardian records a recurring warning] --> B[Adaptive Brain stores the evidence]
    B --> C[Nyx compares recent and earlier boots]
    C --> D[GPT suggests a supported test]
    D --> E[Genesis ranks eligible experiments]
    E --> F[QEMU compares both approaches offline]
    F --> G[Nyx reports the measurements]
    G --> H[You approve, defer or reject the proposal]
    G -->|Results inform future reviews| B
```

## Development diary

[Browse the full changelog from Stage 000 to Stage 137](CHANGELOG.md)


### 30 December 2026 · Can a damaged file pass a size check?

I changed one byte in 16 of 32 blocks without changing their size. In four paired QEMU trials, a size check missed all 16 damaged blocks every time. A SHA-256 checksum caught all 16.

That was a controlled test with a simulated schedule and GPT response. The new Experiments view is now installed on physical hardware. The next milestone is to see how it handles an unattended night, including nights when nothing qualifies for testing.

### 30 December 2026 · A house you can control by voice

Genesis Home is an optional browser-based simulation with 20 virtual devices. I can ask Genesis to turn off the lounge TV, simulate rain or speed up time to see how automations respond. The whole demonstration runs without connecting to real household devices.

### 29 December 2026 · Sleep mode on real hardware

The offline test suite replayed synthetic conversations, including duplicate messages, restarts and uncertain deliveries. The WhatsApp bridge then authenticated on the physical machine. One finding from the desktop test was especially useful. A worker could report success and disappear when the command that launched it finished.

A successful sign-in proves only part of the workflow. I also check whether replies arrive and whether they stop when I wake up.

### Earlier experiments · Making voice reliable

The microphone sometimes worked on the second click but missed the first. Testing uncovered two separate clues. Briefly warming up the audio device helped startup, and reseating a detachable headset microphone restored the input level. Both hardware and software now figure in the test plan.

## Get involved

What would you trust a voice-first desktop to do on its own, and what should always need your permission?

[Open an issue](https://github.com/Brokenm4n/Genesis-AIOS/issues/new) with a use case or question. Please leave out private conversations, credentials and personal logs. Star the repository to bookmark it, or watch it for updates.
