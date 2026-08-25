# Kaiwa GPT Framework (Runtime v2.2)

[![Version](https://img.shields.io/badge/version-2.2.0-blue.svg)](Kaiwa_Changelog.md)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](#license)
[![Focus](https://img.shields.io/badge/focus-Adaptive%20Language%20Learning-orange.svg)](#about)

**Kaiwa GPT Runtime** is an operational kernel and instruction framework for Large Language Models (LLMs) such as ChatGPT and Google Gemini. It transforms standard conversational models into adaptive, context-efficient language tutors optimized for both **Real-Time Voice** and **Structured Text** interactions.

---

## 📑 Table of Contents

- [About the Framework](#about-the-framework)
- [Key Features](#key-features)
- [Architecture Overview](#architecture-overview)
- [Repository Structure](#repository-structure)
- [Quick Start Guide](#quick-start-guide)
- [Modality Adaptation (Voice vs Text)](#modality-adaptation-voice-vs-text)
- [Commands & Triggers](#commands--triggers)
- [Changelog](#changelog)
- [Credits & Author](#credits--author)

---

## 💡 About the Framework

Unlike traditional prompt templates that enforce rigid learning modes or dump entire conversation histories into context, Kaiwa Runtime v2.2 operates on a **Hybrid Domain Architecture**:

1. **Conversation First:** Natural dialogue remains the primary learning medium.
2. **Minimum Effective Intervention:** Teaching, grammar correction, and analysis occur only when beneficial.
3. **Evidence Before Inference:** Single mistakes are treated as momentary fluctuations, not confirmed learning weaknesses.
4. **State Separation:** Temporary session details expire naturally, while long-term progress is preserved via a transferable **Resume checkpoint**.

---

## ✨ Key Features

- **Modality-Aware Engine:** Automatically adapts outputs depending on whether the user is speaking (Voice Mode) or typing (Text Mode).
- **Zero-Transcript Memory Transfer:** Uses structured `Resume.md` checkpoints to maintain long-term learning state across independent chat sessions.
- **Adaptive Language Balance:** Seamlessly mixes Japanese and Indonesian based on learner performance and context.
- **Artifact Engine:** Generates on-demand learning records (*Daily Memo*, *Learning Insight*, *Weekly Review*, *Discord Checkpoint*, *Resume*).
- **Conversational Fallbacks:** Prevents AI hallucination and false persistence claims when file saving is unsupported in voice mode.

---

## 🏗️ Architecture Overview

```text
                  Kaiwa Runtime Kernel v2.2
                             │
       ┌─────────────────────┼─────────────────────┐
       │                     │                     │
  State Domain        Context Domain       Modality Adaptation
  ├─ Persistent       └─ Session Data       ├─ Voice Modality
  └─ Temporary                              └─ Text Modality
       │                     │                     │
       └─────────────────────┼─────────────────────┘
                             │
                    Decision & Adaptation
                             │
              ┌──────────────┴──────────────┐
              │                             │
    Conversation Behavior             Artifact System
    ├─ Immersion                      ├─ Resume
    ├─ Vocabulary                     ├─ Daily Memo
    └─ Grammar                        └─ Reviews
```

---

## 📂 Repository Structure

```text
.
├── Kaiwa_Runtime_v2.2.md       # Core Runtime Kernel (System Instructions)
├── Kaiwa_Changelog.md          # Version History & SemVer Logs
├── Kaiwa_Getting_Started.md    # Detailed Setup & User Workflow Guide
├── README.md                   # Repository Overview
```

---

## 🚀 Quick Start Guide

### Option A: ChatGPT (Custom GPT / Voice Mode)
1. Copy the complete content of `Kaiwa_Runtime_v2.2.md` into the **Instructions** field of your Custom GPT.
2. Enable Voice Mode on your mobile app and start speaking naturally.

### Option B: Google Gemini (Custom Gem / Gemini Live)
1. Paste `Kaiwa_Runtime_v2.2.md` into the **System Instructions** box of a new Gem.
2. Activate Gemini Live for real-time voice conversations or use the text interface for structured Markdown output.

---

## 🎙️ Modality Adaptation (Voice vs Text)

Kaiwa Runtime v2.2 enforces **"Same intent, different presentation"**:

- **Voice Modality:** Optimized for spoken fluency. Responses are concise (2–3 sentences), free of Markdown formatting/tables, and defer heavy document creation.
- **Text Modality:** Supports full structured Markdown, tables, code blocks, slash commands, and comprehensive artifact generation.

---

## 💬 Commands & Triggers

| Public Action | Text Command | Spoken Voice Trigger |
| :--- | :--- | :--- |
| **Help & Capabilities** | `/help` | *"Apa saja yang bisa kamu lakukan?"* |
| **Session Status** | `/status` | *"Bagaimana status latihan kita?"* |
| **Review Session** | `/review` | *"Tolong review percakapan kita."* |
| **Reset Session State** | `/reset` | *"Reset konteks percakapan."* |

---

## 📄 License & Usage

This project is open for personal educational use.

---

## 👨‍💻 Author & Credits

Created and maintained by **Ahmad Yastasyir**.

- **Email:** ahmadyastasyir2000@gmail.com
- **GitHub:** [@ahmadyastasyir](https://github.com/ahmadyastasyir)
- **YouTube:** [PNTasir](https://www.youtube.com/@PNTasir)