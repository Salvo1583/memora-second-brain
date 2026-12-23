<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=180&section=header&text=Memora&fontSize=40&fontColor=ffffff&fontAlignY=36&desc=Un%20second%20brain%20che%20ricorda%20cosa%20hai%20visto%2C%20e%20dove&descSize=18&descAlignY=58" alt="Memora" width="100%" />
</p>

<p align="center"><a href="README.md">🇬🇧 English</a> · <b>🇮🇹 Italiano</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/codice-privato-555555?style=for-the-badge&logo=github" alt="Codice privato" />
  <img src="https://img.shields.io/badge/vetrina-progetto-36BCF7?style=for-the-badge" alt="Vetrina del progetto" />
</p>

> [!NOTE]
> Questo repository è una **vetrina del progetto**: il codice sorgente è privato. Una demo è disponibile su richiesta.

## 🧭 Panoramica

**Memora** è un archivio personale per tutto quello che incontri online. Condividi un Reel dal telefono, un PDF dal computer o un articolo dal browser: Memora lo legge, ne estrae le idee chiave e le collega a quello che sai già.

Giorni dopo chiedi *«dove avevo visto quel grafico sul costo delle batterie?»* e ottieni una risposta **con le citazioni della fonte originale**.

## ✨ Funzionalità principali

- 📲 **Salvi da ovunque**: app mobile con il menu Condividi, estensione Chrome, web app, Telegram ed email
- 🎬 **Capisce ogni formato**: Reel, TikTok, YouTube, caroselli, articoli, PDF, scansioni, screenshot, audio e note. Nei video coglie sia il parlato sia quello che appare a schermo
- 🧠 **Concetti chiave, non ritagli**: ogni fonte diventa un titolo, una sintesi e pochi concetti autonomi. Un concetto resta solo se la sua citazione si trova davvero nel testo
- 🔗 **Memoria collegata**: un'idea ripetuta diventa una prova in più invece di un doppione, mentre aggiornamenti e cifre discordanti vengono segnalati per la revisione
- 💬 **Chat con citazioni verificate**: quello che viene dal tuo archivio resta separato da quello che aggiunge il modello
- 🔎 **Ricerca per significato**, con grafo della conoscenza, cronologia e riepilogo periodico delle novità
- 🔌 **Server MCP**: assistenti AI come Claude Code consultano l'archivio in sola lettura, con una chiave revocabile per ogni dispositivo
- 🔀 **Modelli a scelta**: uno diverso per ogni compito, oppure una modalità locale senza modelli AI

## 🏗️ Come funziona

```mermaid
flowchart TD
    A[Telefono · browser · Telegram · email] --> Q[Coda persistente<br/>+ deduplicazione]
    Q --> R[Lettura<br/>testo · OCR · audio · video]
    R --> C[Estrazione dei concetti<br/>con citazioni letterali]
    C --> G[(Archivio<br/>fonti · concetti · relazioni)]
    G --> S[Ricerca semantica e testuale]
    S --> CH[Chat con citazioni]
    S --> M[MCP per assistenti AI]
    G --> V[Grafo · cronologia · revisione]
```

## 🧰 Tecnologie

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

## 📬 Contatti

Realizzato da **Salvatore Cutaia**, ingegnere informatico specializzato in agenti AI e automazioni.

[![GitHub](https://img.shields.io/badge/GitHub-Salvo1583-181717?style=flat&logo=github)](https://github.com/Salvo1583)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Salvatore_Cutaia-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/salvatore-cutaia-6047b0155/)
[![Website](https://img.shields.io/badge/Website-neuralform.it-111111?style=flat&logo=googlechrome&logoColor=white)](https://neuralform.it/)
