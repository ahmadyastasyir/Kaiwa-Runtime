# Kaiwa GPT Runtime
# Getting Started Guide

Version: 2.2.0

---

# Welcome

Welcome to Kaiwa GPT Runtime v2.2.

This guide explains how to set up and use the runtime effectively across both **Voice** and **Text** modalities.

You do not need to memorize complex rules or commands. Simply follow this guide to start learning naturally.

---

# What is Kaiwa GPT Runtime?

Kaiwa GPT Runtime is an operational kernel designed for adaptive language learning (focused on Japanese and general communication).

Its goals are to:
- maintain natural conversation without unnecessary interruptions,
- adapt dynamically based on observed evidence rather than assumptions,
- separate temporary session context from long-term learning state (Resume),
- deliver seamless interaction across both Real-time Voice and Structured Text modes.

---

# Folder Structure

Recommended project layout:

```text
Kaiwa/
├── Runtime/
│   ├── Kaiwa_Runtime_v2.2.md
│   ├── Kaiwa_Changelog.md
│   └── Kaiwa_Getting_Started.md
│
├── Profile/
│   └── User_Profile.md
│
├── Resume/
│   └── Resume.md
│
├── Sessions/
│   ├── 2026-08-20.md
│   └── ...
│
└── README.md
```

---

# File Responsibilities

Every file in the system has a distinct purpose:

## 1. Kaiwa_Runtime_v2.2.md
- **Purpose:** The core operational kernel.
- **Contains:** State Architecture, Modality Adaptation, Conversation Rules, Artifact Engine, and API Triggers.
- **Rule:** Never modify this file during normal learning sessions.

## 2. User_Profile.md
- **Purpose:** Stores long-term user preferences (e.g., interests, communication style).
- **Rule:** Rarely changes.

## 3. Resume.md
- **Purpose:** Stores persistent learning state (strengths, recurring focus areas, objectives).
- **Rule:** Serves as a transferable save state across different chats.

## 4. Session Files (Optional)
- **Purpose:** Log individual completed sessions or specific notes.

---

# File Priority

If multiple files are loaded together, Kaiwa Runtime applies the following priority:

```text
Current Conversation
       ↓
Kaiwa_Runtime_v2.2.md
       ↓
User_Profile.md
       ↓
Resume.md
       ↓
Historical Session Files
```

---

# How to Start a Session

## Text Mode Setup (ChatGPT / Gemini Gems)
1. Copy the full contents of `Kaiwa_Runtime_v2.2.md` into your Custom Instructions, Custom Gem System Prompt, or initial message.
2. (Optional) Upload `Resume.md` if you want to continue previous learning progress.
3. Start chatting or typing commands like `/status` or `/review`.

## Voice Mode Setup (Gemini Live / ChatGPT Voice)
1. Ensure `Kaiwa_Runtime_v2.2.md` is loaded as the System Prompt.
2. Start the voice conversation naturally.
3. Speak normally in Indonesian, Japanese, or English.
4. Use Natural Language Triggers instead of typing slash commands (e.g., *"Bisa review percakapan kita?"* or *"Apa saja yang bisa kamu lakukan?"*).

---

# Activation Prompt

When starting a new session manually, use this activation prompt:

```text
Activate Kaiwa GPT Runtime v2.2.
Use this runtime as the single source of truth for operational rules in this session.
If any uploaded document conflicts with the runtime, prioritize Kaiwa_Runtime_v2.2.md.
Confirm activation, then wait for my instruction.
```

---

# Interaction Guide by Modality

| Interaction Goal | Text Modality | Voice Modality |
| :--- | :--- | :--- |
| **General Practice** | Type naturally in Japanese/Indonesian | Speak naturally; AI responds concisely |
| **Check Runtime Status** | Type `/status` | Ask: *"Bagaimana status latihan kita?"* |
| **Session Review** | Type `/review` | Ask: *"Tolong review percakapan kita."* |
| **Create Save State** | Type *"Buat Resume"* | Ask: *"Buat resume sesi ini"* (AI gives verbal summary) |
| **Discover Features** | Type `/help` | Ask: *"Apa saja yang bisa kamu lakukan?"* |

---

# Ending a Session & Creating Artifacts

When you finish a session:
1. **In Text Mode:** Request an artifact if needed (e.g., *"Buat Daily Memo"* or *"Buat Resume"*). The AI will render structured Markdown text.
2. **In Voice Mode:** Ask for a verbal summary. If you need a written Resume file to transfer to another chat, switch to Text Mode to receive the formatted Markdown text.

---

# Best Practices

- ✓ Keep `Kaiwa_Runtime_v2.2.md` unchanged.
- ✓ Use `Resume.md` as a checkpoint, not a conversation transcript.
- ✓ Rely on natural conversation — the runtime adapts automatically.
- ✓ Speak freely in Voice Mode without worrying about slash commands.

---

## Credit

Github : ahmadyastasyir  
YouTube : PNTasir  
Gmail : ahmadyastasyir2000@gmail.com