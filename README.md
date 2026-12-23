<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=180&section=header&text=Memora&fontSize=40&fontColor=ffffff&fontAlignY=36&desc=A%20second%20brain%20that%20remembers%20what%20you%20saw%2C%20and%20where&descSize=18&descAlignY=58" alt="Memora" width="100%" />
</p>

<p align="center"><b>🇬🇧 English</b> · <a href="README.it.md">🇮🇹 Italiano</a></p>

<p align="center">
  <img src="https://img.shields.io/badge/source-private-555555?style=for-the-badge&logo=github" alt="Source private" />
  <img src="https://img.shields.io/badge/project-showcase-36BCF7?style=for-the-badge" alt="Project showcase" />
</p>

> [!NOTE]
> This repository is a **project showcase**: the source code is private. A demo is available on request.

## 🧭 Overview

**Memora** is a personal archive for everything you come across online. Share a Reel from your phone, a PDF from your computer or an article from the browser: Memora reads it, extracts the key ideas and links them to what you already know.

Days later you ask *"where did I see that chart about battery costs?"* and get an answer **with citations to the original source**.

## ✨ Key features

- 📲 **Save from anywhere**: mobile app with the share menu, Chrome extension, web app, Telegram and email
- 🎬 **Understands every format**: Reels, TikTok, YouTube, carousels, articles, PDFs, scans, screenshots, audio and notes. In videos it captures both what is said and what appears on screen
- 🧠 **Key concepts, not clippings**: each source becomes a title, a summary and a few self-contained concepts. A concept is kept only if its quote is really found in the text
- 🔗 **Connected memory**: repeated ideas become extra evidence instead of duplicates, while updates and conflicting figures are flagged for review
- 💬 **Chat with verified citations**: what comes from your archive stays separate from what the model adds
- 🔎 **Search by meaning**, plus knowledge graph, timeline and periodic digest of what is new
- 🔌 **MCP server**: AI assistants such as Claude Code can consult the archive, read-only, with a revocable key per device
- 🔀 **Model-agnostic**: a different model for each task, or a local mode with no AI model at all

## 🏗️ How it works

```mermaid
flowchart TD
    A[Phone · browser · Telegram · email] --> Q[Persistent queue<br/>+ deduplication]
    Q --> R[Reading<br/>text · OCR · audio · video]
    R --> C[Concept extraction<br/>with literal quotes]
    C --> G[(Archive<br/>sources · concepts · relations)]
    G --> S[Semantic + keyword search]
    S --> CH[Chat with citations]
    S --> M[MCP for AI assistants]
    G --> V[Graph · timeline · review]
```

## 🧰 Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)
![Expo](https://img.shields.io/badge/Expo-000020?style=flat&logo=expo&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![OpenRouter](https://img.shields.io/badge/OpenRouter-6566F1?style=flat&logo=openrouter&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat&logo=claude&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-555555?style=flat&logo=modelcontextprotocol&logoColor=white)
![Railway](https://img.shields.io/badge/Railway-0B0D0E?style=flat&logo=railway&logoColor=white)

## 📬 Contact

Built by **Salvatore Cutaia**, Computer Engineer specialized in AI agents & automations.

[![GitHub](https://img.shields.io/badge/GitHub-Salvo1583-181717?style=flat&logo=github)](https://github.com/Salvo1583)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Salvatore_Cutaia-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/salvatore-cutaia-6047b0155/)
[![Website](https://img.shields.io/badge/Website-neuralform.it-111111?style=flat&logo=googlechrome&logoColor=white)](https://neuralform.it/)
