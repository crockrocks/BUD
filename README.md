# BUD - Your AI Companion

![Bud Image](https://github.com/crockrocks/BUD/blob/main/assets/images/bud_home.png)

## Introduction

Welcome to BUD, your AI companion that's always there for you! Whether you need assistance, information, or just want to have some fun, BUD has got you covered.

## Key Features

### Chat With Your Favorite Characters

- <img src="https://github.com/crockrocks/BUD/blob/main/assets/images/Deadpool.png" alt="Deadpool Image" width="100" style="border-radius: 50%;"> 
  - The Merc with a Mouth is here to add a touch of humor and wit to your interactions.

- <img src="https://github.com/crockrocks/BUD/blob/main/assets/images/cluffy.png" alt="Luffy Image" width="100" style="border-radius: 50%;">
  - Join Luffy on his adventure and let his infectious enthusiasm brighten your day.

- <img src="https://github.com/crockrocks/BUD/blob/main/assets/images/bud.png" alt="Bud Image" width="100" style="border-radius: 50%;">
  - Of course, our very own BUD is here as your trusty AI companion, ready to assist you at any moment.


## Architecture

```mermaid
flowchart TB
  APP["Flutter app<br/>Bud, Deadpool and Luffy chats"]
  subgraph GAE["Google App Engine"]
    CHAR["Character service<br/>Flask"]
    EMO["Emotion service<br/>Flask"]
  end
  EX[("Example dialogues<br/>one file per character")]
  PALM["Vertex AI<br/>PaLM 2 chat-bison"]
  TEST["Streamlit test page"]

  APP -->|"POST /send-message"| CHAR
  TEST --> EMO
  CHAR --> EX
  CHAR --> PALM
  EMO --> PALM

  WEB["Web app<br/>React"]
  AUTH["Firebase Auth"]
  API["API on Azure<br/>not in this repo"]
  WEB -->|sign in| AUTH
  WEB -->|"chat and personality, with ID token"| API
```

A character is a system context plus a handful of example exchanges, passed to the model with each message. Google has since retired `chat-bison`, so the hosted backends are kept as a record of how it worked.

## Getting Started
To get started with BUD, simply [download](https://drive.google.com/file/d/1wfNMa46LAt0QKpzMUpB5grspRBdPck3v/view?usp=sharing) and install the application. Follow the on-screen instructions to set up your preferences and start interacting with your favorite characters.

Currently research is being pursued on emotional LLMs to make it better.

## What's in this repo

| Folder | What it is |
|---|---|
| `lib/` | The Flutter app (Android, iOS, desktop) |
| `backend/character_model/` | Flask service that role-plays each character from example dialogues (Google App Engine) |
| `backend/emotional_model/` | Flask service for the emotion-aware companion |
| `website/` | React web version with Firebase sign-in and a personality questionnaire (see [website/README.md](website/README.md)) |

BUD was my first project: a Flutter app and two Python backends, later followed by a web version.
