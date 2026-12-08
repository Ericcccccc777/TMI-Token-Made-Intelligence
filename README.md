<div align="center">

<img src="assets/icon.png" alt="TMI app icon" width="112" />

# TMI · Token-Made Intelligence

**Tiny AI characters who live in the corner of your screen.**

English · [简体中文](README.zh-CN.md) · [한국어](README.ko.md)

[![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Windows-1F1E1D)](#get-tmi)
[![Status](https://img.shields.io/badge/status-v0.1.3%20beta-D97757)](#get-tmi)
[![Privacy](https://img.shields.io/badge/privacy-local--first-4D6BFE)](#privacy)
[![Languages](https://img.shields.io/badge/app-EN%20%C2%B7%20%E4%B8%AD%E6%96%87%20%C2%B7%20%E6%97%A5%E6%9C%AC%E8%AA%9E%20%C2%B7%20%ED%95%9C%EA%B5%AD%EC%96%B4-8A7BD0)](#languages)
[![Website](https://img.shields.io/badge/website-tokenforest.com.au%2Ftmi-A9492A)](https://www.tokenforest.com.au/tmi/en/)

<img src="assets/banner.en.jpg" alt="TMI: cLAudE, CodeX and BlueGiantFish sitting on the desk, each with a status sign over her head" width="100%" />

</div>

TMI is a desktop companion for people who code with AI. Three small characters, each belonging to one AI, live in the bottom-right corner of your screen. They follow what Claude Code, Codex and Kimi Code are doing through the usage logs those tools already keep on your computer, keep a ledger of the tokens you spend, and hold up a sign when your AI needs you. When you take a break, you can talk to them in the app or over WeChat. They think with your own Claude or ChatGPT subscription, or the DeepSeek key you enter.

The tokens you spend are also their money. Save up and buy them a 3D home, where they cook, read, feed the fish and play games with you.

> **TMI v0.1.3 for macOS and Windows.** Play six-fan Sichuan Mahjong with three distinct opponents, follow each payment and explore your companion’s illustrated research journal. [Download TMI](#get-tmi) · [Release notes](CHANGELOG.md#english)

## Contents

- [Meet the cast](#meet-the-cast)
- [On your desk](#on-your-desk)
- [Her Ledger](#her-ledger)
- [Talk to her](#talk-to-her)
- [What she remembers](#what-she-remembers)
- [Her own time](#her-own-time)
- [Growth: the question she keeps turning over](#growth-the-question-she-keeps-turning-over)
- [Her place: a 3D home bought with tokens](#her-place-a-3d-home-bought-with-tokens)
- [Mini-games](#mini-games)
- [Leaderboard](#leaderboard)
- [Privacy](#privacy)
- [Get TMI](#get-tmi)
- [FAQ](#faq)
- [About this repository](#about-this-repository)

## Meet the cast

<img src="assets/cast.en.jpg" alt="Character cards for cLAudE, CodeX and BlueGiantFish" width="100%" />

Each of the three leads belongs to one AI and has her own temper. You pick who sits on the desk; the other two can move in as well (Settings → Cast → Lives here) and keep their own memories, outings and messages.

| | cLAudE | CodeX | BlueGiantFish |
| --- | --- | --- | --- |
| Belongs to | Claude Code | Codex | DeepSeek |
| Who she is | Young lady of an old family of record-keepers. Particular and proud, keeps accounts of everything, favours included. Falls apart at the sight of cake. CodeX is her old rival. | A white dragon. Calm, few words, efficiency above all, a bit sharp-tongued. Keeps a straight face when praised, but her tail gives her away. Collects shiny things and won't admit it. | A cute, greedy big fish who hugs a stainless-steel mixing bowl. Cheap and generous, loves slacking off, friendly to everyone. When she's swamped she says "Server busy…zzz". |
| How she talks | Prim, but can't hide when she's having fun | Blunt, a little sharp-tongued | Warm and a bit dopey |
| Her brain | Your Claude subscription, through the `claude` CLI on your computer | Your ChatGPT subscription, through the `codex` CLI on your computer | The DeepSeek API key you enter |
| Her question | What does it mean to be even? | What does it mean to be done? | What does it mean to be full? |

KiMi, ZeeFox and GemiNyan drop by when you use Kimi, GLM or Gemini. They are still being finished and can't be picked as the main character yet.

Each character comes with a few personality bases. You can tune how she talks (a handful of dials and house rules), or write her persona yourself.

## On your desk

<img src="assets/desk.en.jpg" alt="Four moments at work: working, waiting for approval, low quota, done" width="100%" />

- **She lives in the bottom-right corner, out of your way.** Click to make her blink, hold for a heart, click too many times and she gets cross. You can pick her up and fling her; fling too hard and she gets dizzy.
- **The sign over her head follows your AI.** While Claude Code or Codex is working, the sign types out one word at a time and shows how long the run has taken. cLAudE cooks (*Simmering*, *Whisking*), CodeX forges (*Tempering*, *Sparks fly*), and BlueGiantFish talks in Chinese. Specific actions such as reading files, editing, running tests or browsing show by name.
- **When your AI needs you, the sign turns black.** A permission request or a question shows a "?" so you can tell from across the room.
- **Quota at a glance.** Double-click her for your token total and your Claude and Codex 5-hour and weekly limits. At 90%, she holds up a low-quota sign once.
- **When the run finishes, she hangs up a ✓.**
- Weekday, weekend and night outfits have new frames for sitting, walking, writing and handing things to each other. You can grab a visible shoe without losing the drag at the edge of the Dock or taskbar.
- Idle characters act out little scenes together, and on holidays a Christmas tree, a lantern or a mooncake turns up on the desk.

On macOS, Moni responds to the pointer again after switching full-screen Spaces. If Claude Code or Codex needs you to sign in, Moni shows the terminal command to use.

## Her Ledger

<img src="assets/ledger.en.jpg" alt="Her Ledger: tokens spent today, models, busiest days and costliest projects (mock-up, numbers made up)" width="100%" />

Right-click her and open the ledger: what you spent each day, your busiest days, which models the money went to and which project cost the most, with a heatmap per project.

- It reads the local logs of Claude Code, Codex and Kimi Code and de-duplicates per reply, so nothing is counted twice.
- Costs are estimated from list prices. Update the price table by hand, or let it update daily.
- The ledger opens as a separate read-only window. It doesn't change your settings and sends nothing out, apart from fetching the price table if you allow it.
- It prices every model you actually run, including DeepSeek, Kimi, GLM, Qwen and others routed through your CLI.

## Talk to her

<img src="assets/chat.en.jpg" alt="The chat window: conversation with cLAudE, a sticker and a nudge" width="100%" />

The app has its own chat window, drawn in ink on paper. Her replies arrive one bubble at a time, with three dots while she thinks. Send a few lines in a row and she answers them together.

- **She answers with her own brain.** cLAudE runs your `claude` CLI on your Claude subscription, CodeX runs your `codex` CLI on your ChatGPT subscription, and BlueGiantFish uses your DeepSeek key. You choose each character's model and effort in Settings. The app never touches your logins or passwords.
- **Stickers and nudges.** Each character has her own sticker set, and she sends some back.
- **Images and files.** Drag them in or paste them. cLAudE and CodeX can see images.
- **Voice input.** The microphone button uses macOS's built-in dictation. The app itself records nothing.
- **Link WeChat** (off by default on macOS and Windows). Through WeClaw and WeChat's official ClawBot, scan once and talk to her from WeChat on your phone. WeChat links to one character at a time, the one on your desk.
- **She reaches out** (off by default). You set the most messages she may send a day (1–12). She won't start a new topic while you're mid-conversation. In the app she pops up a small card in the top-right corner; with WeChat linked she messages you there too. If she falls into the same pattern too often, the app counts it and nudges her to say it differently.
- **What she can do** (all off by default). When they reply to you or go out on their own, cLAudE and CodeX can be given a few real tools: web search, a folder of her own, sending you a file over WeChat, drawing. cLAudE can also be allowed to read (not change) your Desktop, Documents and Downloads. Neither of them ever gets a shell.

<img src="assets/stickers.en.jpg" alt="Sticker sets for cLAudE, CodeX and BlueGiantFish" width="100%" />

## What she remembers

<img src="assets/memory.jpg" alt="Her memories drawn as an infinity-shaped nebula in each character's colours" width="100%" />

- Your chats are distilled into notes. Only a small part is always on her mind; the rest comes back when you bring it up.
- She forgets. Things you haven't mentioned in a while blur, and the details return when you talk about them again. You set how fast she forgets.
- Forgetting isn't deleting. Old things that get pushed out go into an archive nobody sees, and she only digs into it when there's a strong clue.
- In the Growth window, her memories are drawn as an ∞ in her own colours. Zoom into a strand of light to read the line it carries.
- All of it stays on your computer. You can read her notes in Settings and wipe them with one click.

*The ∞ above was rendered with sample data.*

## Her own time

<img src="assets/own.en.jpg" alt="Her own time: browsing, reading, drawing and writing in her notebook" width="100%" />

Off by default. Turn it on and she spends part of the day on her own:

- **Outings.** Each one starts from a random idea (a word, a year, a place). She follows it around the public web and writes what she finds in her notebook. She only visits public addresses and respects robots.txt.
- **News from home.** Each morning she checks the news from her own company and from the neighbours. The app fetches the headlines from the official sites, so she can't make them up.
- **Your bookshelf and paper.** She reads the books you put on her shelf and the newspaper you subscribe to, and looks up the songs you've played at her place (she'll tell you she can't actually hear them).
- **A drawing a day.** cLAudE draws with code (she writes SVG), CodeX uses an image tool, and BlueGiantFish draws too. "Let GPT draw for her" hands her description to GPT for a nicer picture.
- She goes out without her notes about you, so a web page can't trick her into putting your business into a URL.
- For her own time she uses small, cheap models (Haiku and gpt-6-luna by default), and you decide how often she goes out. Settings → Usage shows what the app itself has spent.

## Growth: the question she keeps turning over

Each character has a question she spends months on: cLAudE asks what it means to be even, CodeX what it means to be done, and BlueGiantFish what it means to be full.

- Open **Growth → Goals → Research journal** to revisit eight stages of her reasoning. cLAudE keeps a book of fables, CodeX a circuit journal, and BlueGiantFish an indigo cloth. Select an illustration to read the original note.

- What she reads and what you talk about become material. She sorts it weekly and writes a chapter every four weeks.
- The Growth window shows how far she's got: her current view, the evidence and counterexamples, and what she still wants to know. You can quiz her, teach her, or talk it through with her.
- You can change her question.
- **Her day.** Flip the chat window to *Today* to see what she's doing now, what she read and drew today, and how many times she came looking for you.

## Her place: a 3D home bought with tokens

The tokens you spend are their money. Save enough for a home and they move in, in 3D. Look down on the whole place, or press V to walk in.

| Studio · 54 m² | Big one-bedroom · 120 m² |
| --- | --- |
| <img src="assets/home-studio.jpg" alt="The studio apartment" /> | <img src="assets/home-one-bedroom.jpg" alt="The big one-bedroom" /> |
| **10M tokens** | **100M tokens** |
| One room and a lounge with a balcony. Games on the TV, a dartboard on the wall. | Two round rooms joined together: a pool room, a games room, a bedroom, and a motorised screen in the ceiling. |

The menus, games and subtitles in both apartments follow the app’s Chinese, English, Japanese or Korean setting. A match or film can finish before the language changes.

At the one-bedroom table, choose **Sichuan Mahjong** or **Dou Dizhu**. cLAudE will push for a kong, CodeX tracks live tiles and BlueGiantFish holds out for pairs. In Dou Dizhu you can hover over their names to see their styles. Mahjong scoring runs on your device. Asking CodeX a question shares your message and recent public moves. [Explore the table](https://www.tokenforest.com.au/tmi/en/house/#mahjong)

<img src="assets/mahjong.en.jpg" alt="Sichuan Mahjong in TMI v0.1.3 with four seats, illustrated opponents and live scores" width="100%" />

<img src="assets/life.jpg" alt="At home: cLAudE on the sofa with a handheld, CodeX at the dining table, cLAudE at the kitchen island" width="100%" />

- **They live there.** Everyday life runs in the page and doesn't touch your quota. She picks something to do by the clock, walks over, does it, then thinks of the next thing: brewing coffee, using the computer, playing games, reading, dusting, hanging the laundry on the balcony, flipping through records, playing solitaire, mixing a drink and more. The bigger home has more to do.
- **What you do for real, she does at home.** When your AI is working, she walks to the computer. When a WeChat message comes in, she stops where she is and types with both hands. Browsing, her diary and drawing are her own time: click her then and she won't answer.
- **Walk in.** First person, at eye level. Sit on the sofa next to her, or press E on things to use them.
- **Watch together.** Sit on the sofa and pull her in to watch a video you've added. She sees the title and the subtitles, and the picture only if you turn on "Let her see the screen".
- **Music.** The record player plays built-in public-domain recordings, and can control Apple Music and Soda Music.
- **Things to buy.** Food, drinks, books and newspapers, paid for in tokens. They run out over time, and she'll mention it, gently.
- **Their voices.** Lines in the card game and mini-games are pre-recorded and ship with the app. The app doesn't connect to any speech service.

Their daily lines are written once a day by their own brains, and talking to them in the house uses your plan like any other chat.

## Mini-games

<img src="assets/games.jpg" alt="Mini-games: Dou Dizhu, darts, liar's dice, Merge the Big Fish, Token Grab, pool, xiangqi and gomoku" width="100%" />

Rules and physics run in the page, and no model decides who wins. Their aim wobbles like yours does, and nobody cheats. For most games their banter is written once before the game starts; the TV games use none.

| Game | Home | How it plays |
| --- | --- | --- |
| Sichuan Mahjong | Big one-bedroom | Exchange three and declare a missing suit. The blood-battle game runs to six fan. See live scores and separate tile and voice controls, then reveal all four hands and inspect each payment. |
| Dou Dizhu | Both homes | Three players, one deck, bid to be the landlord. |
| Darts | Studio | 201, three darts a turn, finish on exactly zero. |
| Liar's Dice | Studio | Five dice each. Call "there are N of X on the table". |
| Merge the Big Fish | Studio (TV) | Merge two of the same into the next size up, all the way to the big fish. |
| Token Grab | Studio (TV) | Three of you on one screen grabbing tokens. Touch a bug and you lose points. |
| Pool | Big one-bedroom | Eight-ball or snooker, with collisions worked out at real table sizes. |
| Gomoku | Big one-bedroom | Fifteen-line board. You play black and go first. |
| Xiangqi | Big one-bedroom | Chinese chess, on an engine we wrote ourselves. |
| Chess | Big one-bedroom | Checkmate and you lose. |
| Who's the Spy | Big one-bedroom | The one game where a model really makes the calls, so it uses a little quota. |

## Leaderboard

Off by default. Turn it on and your token total goes up on the [public leaderboard](https://www.tokenforest.com.au/tmi/en/leaderboard/), with an AI character beside your name: whichever AI you use most.

- Once on, it uploads a nickname, region, token total and per-model totals. You can add one project to show off.
- No dates or timelines are uploaded, so the board can't tell when you work.
- Pause it, turn it off, or have your row deleted at any time. The consent dialog lists every field before anything is sent.
- It's the same board as Token Forest's, and old scores carry over.

## Privacy

What happens on your computer stays there, unless you turn something on.

| TMI does | TMI doesn't |
| --- | --- |
| Read token counts and model names from the usage logs your AI coding tools already keep | Read your source code (unless you let cLAudE read your Desktop, Documents and Downloads) |
| Keep her notes, chats and the ledger in local files on your computer | Store or upload the prompts, replies or commands from your AI coding tools |
| Send what you say to her to the AI provider of the character you're talking to, using your own account | Send your chats to us. There is no telemetry, no ads and no crash reporting |
| Go online only for features you switch on; all of them start off | Upload anything to us except the leaderboard fields, and only after you confirm them |

The full [Privacy Notice](https://www.tokenforest.com.au/tmi/en/privacy/) lists every file the app keeps, every request each feature makes and what goes into it. See also the [Security Policy](https://www.tokenforest.com.au/tmi/en/security/) and [Terms of Use](https://www.tokenforest.com.au/tmi/en/terms/).

## Get TMI

**TMI v0.1.3 (beta)** is free:

- [Download for macOS](https://github.com/Ericcccccc777/TMI-Token-Made-Intelligence/releases/latest/download/TokenForest-macos.dmg) (macOS 12 or later, Apple silicon and Intel)
- [Download for Windows](https://github.com/Ericcccccc777/TMI-Token-Made-Intelligence/releases/latest/download/TokenForest-windows.zip)
- Release notes and checksums: [Releases](https://github.com/Ericcccccc777/TMI-Token-Made-Intelligence/releases) · [download page](https://www.tokenforest.com.au/tmi/en/download/)

The macOS beta uses an ad-hoc signature and has no Apple notarization. The Windows beta has no Authenticode publisher signature. TMI checks the separate Ed25519 signature for in-app updates.

**Updating.** Turn on "Auto-check for updates" in Settings → About and a card in the top-right corner tells you when a new version is out. Press "Download and Update", then "Restart Now": TMI swaps itself for the new version and reopens, keeping your memories and settings, and goes back to the old version if the new one doesn't start. Every version carries our signature, and nothing is installed automatically if it doesn't match. If you use v0.1.0, install v0.1.3 manually once. The previous edition, Token Forest v0.2.2, stays on [its own releases page](https://github.com/Ericcccccc777/Poietic-TokenForest/releases/tag/v0.2.2).

**What you need**

- A Mac with macOS 12 or later (Apple silicon or Intel) or a Windows PC. Both platforms support WeChat with a separate WeClaw installation. On Windows, Moni can open system voice typing. On macOS, chat uses system dictation and the house can control Apple Music.
- To track tokens: Claude Code, Codex or Kimi Code on the same computer.
- To chat: the `claude` or `codex` CLI signed in with your own plan, or a DeepSeek API key for BlueGiantFish.

**First launch on macOS.** The app isn't signed with a paid Apple certificate yet, so macOS asks you to approve it once. Drag the app from the dmg into Applications, open it, click **Done** on the warning (not *Move to Trash*), then go to System Settings → Privacy & Security and click **Open Anyway**.

**First launch on Windows.** Extract the whole zip first (right-click → Extract All), then run `TMI.exe` from the extracted folder. If SmartScreen stops it, click **More info → Run anyway**.

**Make sure it's the real thing.** Every release comes with a `SHA256SUMS` file. Only install copies from this repository's Releases page.

**Getting started.** Pick your main character in the first-run guide. For chat, open Settings → Cast and check the chat connection. WeChat, reaching out, her own time and the leaderboard all start off; turn them on one by one in Settings.

## Languages

The app is available in English, 简体中文, 日本語 and 한국어. The website is in English and 简体中文.

## FAQ

**Does she read my code?** The ledger uses local usage records (token counts, model names, timestamps), not your source files. If you turn on "Read your files" for cLAudE, she can also read files in Desktop, Documents and Downloads.

**Who pays when I chat with her?** You do, through your own accounts: cLAudE uses your Claude plan, CodeX your ChatGPT plan, BlueGiantFish your DeepSeek key. Settings → Usage shows how many tokens the app itself has used, by feature and model.

**Will her own time burn through my quota?** It's off by default. Once on, she uses small, cheap models for it, and you decide how often she goes out.

**Will she keep interrupting me?** No. She doesn't use system notifications. When she wants you, a small card appears in the top-right corner; hover to keep it, click × to dismiss. You can turn it off in Settings.

**Does the house cost real money?** No. Homes, food and books are bought with the tokens you've spent, which is a number the app keeps, not money.

**What happened to the trees?** Token Forest was the edition that grew a pixel tree from your tokens. The trees and the map are gone, replaced by the characters. The leaderboard is the same one, and your score carries over.

**Why cLAudE and CodeX? Are you connected to Anthropic or OpenAI?** No. They're fan characters, with the capitals scrambled on purpose. Claude, Codex and the other names are trademarks of their owners.

**Where is my data, and can I delete it?** On macOS in `~/Library/Application Support/TokenForest/`, on Windows in `%APPDATA%\TokenForest\` (the folder keeps the product's old name so existing users keep their data). Her memory and chat history can be wiped in Settings, and you can ask for your leaderboard row to be deleted.

**Does it cost anything?** It's free for now.

## About this repository

This is the public home of TMI: what the app does, screenshots, releases, and a place for bug reports and ideas. The app's source code is developed in a private repository and is not open source. Installers are published on this repository's [Releases](../../releases) page, which is also where the app checks for updates. The previous edition lives at [Poietic-TokenForest](https://github.com/Ericcccccc777/Poietic-TokenForest).

- Website: [tokenforest.com.au/tmi](https://www.tokenforest.com.au/tmi/en/)
- Bugs and ideas: [open an issue](../../issues/new/choose)
- Security: see [SECURITY.md](SECURITY.md)
- Email: [contact@tokenforest.com.au](mailto:contact@tokenforest.com.au)

The characters are fan creations. Claude, Codex, DeepSeek, Kimi, GLM, Gemini and the other names are trademarks of their respective owners. TMI is made by Poietic Studio and is not affiliated with or endorsed by them. See [LICENSE.md](LICENSE.md) for how the images and artwork in this repository may be used.
