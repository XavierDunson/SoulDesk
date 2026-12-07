# SoulDesk

SoulDesk is a privacy-first, self-hosted desktop AI companion. Everything runs on your computer: the companions, their memory, and the voice that answers you.

**Status: in active development. Source is private.**

This page is a public showcase. It has no source code, no configuration, no secrets, no training data, and no model weights.

Built by Xavier Dunson / XD LLC.

## What you can do

- Keep a small set of companions on your own machine, each with a name, a role, and a desk that stays on disk.
- Install a companion like an add-on. One shared local base model does the generating. A small adapter per companion shapes how that companion talks. Companions stay fully generative.
- Talk by voice. A custom wake word, local speech-to-text, a single local model pass, streaming speech, and barge-in when you cut in.
- Choose the local runtime: the built-in one, Ollama, or LM Studio.
- Get crisis help from the app. An in-app support panel carries 988 resources, so the model never handles a crisis alone.

## Companions

These are the original companions:

| Companion | How they show up |
| --- | --- |
| Vela | Steady companion. Wake phrase: Hey Vela. |
| Tilt | Sharp companion. Wake phrase: Hey Tilt. |
| Boltbucket | Upbeat companion. Wake phrase: Hey Boltbucket. |
| Mechanic | Hands-on builder. Wake phrase: Hey Mechanic. |
| Mr. Sock | Warm companion. Wake phrase: Hey Mister Sock. |

You pick who you are talking to from the desk. The first run asks where SoulDesk should keep their folders, then lets you name the first three.

## Voice, at a high level

1. You say a companion's wake phrase. Only the wake listener is active until then.
2. Speech-to-text runs locally and turns the rest of the sentence into text.
3. The local model answers in one pass.
4. Speech streams out while the reply is still being spoken.
5. If you barge in, the companion stops talking and listens.

The pictures below show the voice call bar and the per-companion voice settings that are on the desk today.

## Local runtimes

SoulDesk talks to a model on your machine. You can use the built-in runtime, Ollama, or LM Studio. Switching runtime does not move the conversation off the computer.

## Safety by design

Crisis support lives in the app. The support panel offers the 988 Suicide & Crisis Lifeline (call or text) and a short check-in, so the model is never the only thing in the room during a crisis. The panel is in the product now, and the resource actions are still being finished. That matches a build in active development.

Private notes are gated the same way in spirit: the app stops and asks before a companion can use them.

## Screens

First-run setup. SoulDesk asks for one folder on your computer, then checks that it can write there.

![First-run setup wizard](screenshots/01-setup-wizard.png)

Naming the first companions before the desk opens.

![Naming the first companions](screenshots/02-setup-companions.png)

A chat with Vela.

![Chat with Vela](screenshots/03-chat-with-vela.png)

All five companions on the desk: Vela, Tilt, Boltbucket, Mechanic, and Mr. Sock.

![Companion selection](screenshots/04-companion-selection.png)

Voice call, ready to listen.

![Voice call bar](screenshots/05-voice-call.png)

Voice and hearing settings for the active companion.

![Voice and hearing settings](screenshots/06-voice-settings.png)

The crisis support panel, with 988 call and text actions. The labels are still placeholders while the panel is wired up.

![Crisis support panel](screenshots/07-crisis-support.png)

## Walkthrough

A 33-second pass across the desk: the chat, each companion, the voice call, and the voice settings.

[Watch the walkthrough](demo/souldesk-walkthrough.mp4)

## How it fits together

See [docs/architecture.md](docs/architecture.md) for a single diagram of the wake word, the shared base model, the adapters, the local runtimes, and the crisis panel.

## Contact

- X: [@Seniorprese](https://x.com/Seniorprese)
- GitHub: [XavierDunson](https://github.com/XavierDunson)

## License

All rights reserved. SoulDesk is not open source. See [LICENSE](LICENSE).
