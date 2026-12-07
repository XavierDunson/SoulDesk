# How SoulDesk is put together

SoulDesk is a desktop app that stays on your computer. Companions, voice, and the model run locally. Nothing in this page is source code. It is the shape of the product.

## One picture

```mermaid
flowchart TB
  you[You]
  desk[SoulDesk on your computer]
  you --> desk

  desk --> wake[Custom wake word]
  wake --> hear[Local speech to text]
  hear --> think[One local model pass]
  think --> speak[Streaming speech]
  speak --> you
  speak -. barge-in .-> wake

  desk --> base[One shared local base model]
  base --> addons[A small adapter for each companion]
  addons --> roster[Vela, Tilt, Boltbucket, Mechanic, Mr. Sock]

  desk --> runtimes[Built-in, Ollama, or LM Studio]
  runtimes --> base

  desk --> safety[Crisis support panel]
  safety --> line[988 resources]
```

## Companions

One base model lives on the machine. Each companion is a small adapter you install like an add-on. The adapter gives that companion a voice and a way of talking. The base model still generates the reply, so a companion is not a playlist of fixed lines.

The original companions are Vela, Tilt, Boltbucket, Mechanic, and Mr. Sock. Each one can be called with its own wake phrase.

## Voice

A spoken turn is one short path:

1. A custom wake word calls the companion you named. Until then, the rest of the voice stack stays quiet.
2. Local speech-to-text hears what you said.
3. A single pass through the local model writes the reply.
4. Speech streams back as the reply is ready.
5. Barge-in lets you talk over the companion. It stops speaking and listens.

You can also open a voice call from the chat and use the built-in speech tools before the local voice engines are installed.

## Where the model runs

The same local conversation can use the runtime you already have:

- The built-in runtime that SoulDesk starts for you
- Ollama
- LM Studio

Screens and notes stay on this computer. A companion does not need a cloud model to talk.

## Safety

Crisis support is a panel in the app, not a job for the model. The panel offers 988 Suicide & Crisis Lifeline resources so a companion is never left to handle a crisis alone. Private information is separate as well: the app stops and asks before a companion can use it.
