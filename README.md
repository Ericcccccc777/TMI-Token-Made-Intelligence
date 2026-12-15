<div align="center">

<img src="assets/icon.png" alt="TMI app icon" width="112" />

# TMI · Token-Made Intelligence

**Tiny AI characters who live in the corner of your screen.**

English · [简体中文](README.zh-CN.md) · [한국어](README.ko.md)

[![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Windows-1F1E1D)](#get-tmi)
[![Status](https://img.shields.io/badge/status-v0.1.6%20public%20beta-D97757)](#get-tmi)
[![Privacy](https://img.shields.io/badge/privacy-local--first-4D6BFE)](#privacy)
[![Languages](https://img.shields.io/badge/app-EN%20%C2%B7%20%E4%B8%AD%E6%96%87%20%C2%B7%20%E6%97%A5%E6%9C%AC%E8%AA%9E%20%C2%B7%20%ED%95%9C%EA%B5%AD%EC%96%B4-8A7BD0)](#languages)
[![Website](https://img.shields.io/badge/website-tokenforest.com.au%2Ftmi-A9492A)](https://www.tokenforest.com.au/tmi/en/)

<img src="assets/banner.en.jpg" alt="TMI: cLAudE, CodeX and BlueGiantFish sitting on the desk, each with a status sign over her head" width="100%" />

</div>

TMI is a desktop companion for people who code with AI. Three small characters, each belonging to one AI, live in the bottom-right corner of your screen. They follow what Claude Code, Codex and Kimi Code are doing through the usage logs those tools already keep on your computer, keep a ledger of the tokens you spend, and hold up a sign when your AI needs you. When you take a break, you can talk to them in the app or over WeChat. They think with your own Claude or ChatGPT subscription, or the DeepSeek key you enter.

The tokens you spend are also their money. Everyone starts with a free 3D studio; save up for a bigger home, where they cook, read, feed the fish and play cards and board games with you. Add friends and you can visit each other.

> **TMI v0.1.6 public beta for macOS and Windows.** Add friends: once you both open your doors, your companions visit each other on their own, and you can walk into a friend's 3D home to play cards together. Everyone gets a free studio, and signed-in Dou Dizhu and Sichuan Mahjong settle in Tokens. Moni translates the text you select and can be dragged anywhere on screen. [Download TMI](#get-tmi) · [Release notes](CHANGELOG.md#english)

## Contents

- [Meet the cast](#meet-the-cast)
- [On your desk](#on-your-desk)
- [Her Ledger](#her-ledger)
- [Talk to her](#talk-to-her)
- [What she remembers](#what-she-remembers)
- [Her own time](#her-own-time)
- [Growth: the question she keeps turning over](#growth-the-question-she-keeps-turning-over)
- [Her place: a 3D home of their own](#her-place-a-3d-home-of-their-own)
- [Mini-games](#mini-games)
- [Friends and visits](#friends-and-visits)
- [Your account](#your-account)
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
- **When your AI needs you, the sign turns black.** When Claude Code or Codex stops for your approval or an answer, the sign shows a "?" so you can tell from across the room. She also lets you know when Claude Code has a plan ready. On macOS, Claude's approval requests reach her through a notification hook in Claude Code's settings: the app asks you once on a card and adds the hook only if you press "Add". You can remove it or add it later under Settings → General → Claude Code reminders.
- **A small receipt on double-click.** Double-click her for a receipt of your new usage, with your Claude and Codex 5-hour and weekly quotas drawn as punched tickets. At 90%, she holds up a low-quota sign once. Claude's quota is read through your `claude` CLI, about 600 tokens each time (see [Privacy](#privacy)).
- **When the run finishes, she hangs up a ✓.**
- **Changing clothes.** They stand up, step into a fitting room, change behind the door and go back to their seats, several at once if needed. At 21:00 by your computer's clock they change into pyjamas, and at 07:00 back into weekday or weekend clothes. Writing, typing and eating look smoother, and sleeves and shoe tips are easier to click. You can grab a visible shoe without losing the drag at the edge of the Dock or taskbar.
- **On Windows, she stays in front.** She keeps above the taskbar and other windows without taking focus, and steps aside for full-screen programs.
- With nothing to do she daydreams, and when your quota runs low she drools. Idle characters act out little scenes together, and on holidays a Christmas tree, a lantern or a mooncake turns up on the desk.

**Moni** sits in the top-right corner on new installs. Click it to ask a question, or press its shortcut and lasso part of the screen to ask your signed-in Claude Code or Codex about it; press Tab to switch to a box. Drag Moni anywhere on screen and resize its window, and both are remembered. If it lands on one of the characters, she lifts it up and tosses it aside.

- **Translate and explain.** Select some text and press ⌥D to translate it, or ⌥F to choose Explain or Translate (Ctrl+Alt+D and Ctrl+Alt+F on Windows). On a Mac, single words come with phonetics and pronunciation, and macOS 13 or later reads the text in a screenshot on your Mac.
- **Studio.** Open it by asking for a picture, with the brush button or from the menu. Moni draws or edits images with your local Codex on your own ChatGPT quota. Add up to three reference images, then edit the whole picture or only a lassoed area, leaving the rest as it was. Up to eight versions are kept to compare or continue from, and text questions keep working while it draws.
- **Checklists.** A ring around Moni's avatar tracks one list you keep adding to, shown as rings of 12 that scatter and fall when a ring is done. At 50 items Moni asks whether to start a new one. The list stays on this computer until you delete it. When you ask about it, it goes with that question to the Claude or Codex you picked, which can change it as you ask. Changes show in the answer and can be undone until you quit TMI.
- **Exports and result cards.** Save images as PNG, JPEG or PDF, tables as Excel or CSV, and calendar events with a duration you choose. Weather, currency and arithmetic show a card first, and plain arithmetic uses no model. Weather has hourly and daily forecasts with alerts for thunderstorms, strong wind, heavy rain and more.

On macOS, Moni responds to the pointer again after switching full-screen Spaces. If Claude Code or Codex needs you to sign in, Moni shows the terminal command to use and keeps your draft and screenshot. Moni's consent notice changed in this version, so people who agreed to an earlier one confirm it again.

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
- **Music requests** (macOS). Ask cLAudE or CodeX to play a song, keep playing or skip. She picks from the library and playlists in your Music app.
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
- Her notes and your chats stay on your computer. Signing in syncs only growth counts, never the text of her notes. You can read her notes in Settings and wipe them with one click.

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
- **Career.** Give her a career and skills to work on, and she practices once a day and keeps what she made and learned. Each session uses your model quota. Daily practice is ticked when you create a career; untick it there or switch it off any time.
- **Days.** See what she read on the open web, wrote and drew, day by day. Press Ask her to carry on from any of them.
- **Nine stages.** Each companion grows through nine stages, from First Light to Infinity, with new effects from Orbit (stage 6) on. Click a stage name in Growth to see what it needs and how far along you are. Some conditions need "Her own time", which is off by default: thoughts and milestones from stage 3 on, and reading notes from stage 4 on, only come with it turned on.
- **Pocket money.** Signed in, you can give each companion pocket money: choose 1,000 to 100,000 Tokens each time, up to three times a day each. It adds a little affinity. She spends her savings on things she likes, and plays cards with them when you're signed in. It comes out of your spendable balance and doesn't change your rank.

## Her place: a 3D home of their own

Everyone starts with a free 3D studio, where the main character you picked lives. The tokens you spend are their money: save enough for a bigger home and cLAudE and CodeX move in together. Look down on the whole place, or press V to walk in. BlueGiantFish doesn't move into the homes you buy, but she still joins Dou Dizhu, Sichuan Mahjong and the mini-games.

| Studio · 10 m² | Small apartment · 54 m² | One-bedroom apartment · 120 m² |
| --- | --- | --- |
| <img src="assets/home-studio.jpg" alt="The studio" /> | <img src="assets/home-small.jpg" alt="The small apartment" /> | <img src="assets/home-one-bedroom.jpg" alt="The one-bedroom apartment" /> |
| **Free** | **10M tokens** | **100M tokens** |
| A mattress, a desk and a wooden chair, with a picture frame and a guest board on the walls. | One room and a lounge with a balcony, and a dartboard on the wall. | Two round rooms joined together: a pool room, a games room, a bedroom, and a motorised screen in the ceiling. |

*The two larger homes are shown with Fine furniture.*

The balance counts the usage of your AI coding tools together with what TMI itself spends on chat and Moni, and the purchase page shows the breakdown. Signed in, your balance and homes follow your account, and on a new computer TMI offers to restore the homes you've bought.

**Arrange the furniture.** Press Edit to move and turn things, and slide the picture frame and guest board along the walls. A home you buy now starts with Hand-drawn furniture; use Tokens to upgrade it piece by piece, or the whole home at once, to Simple or Fine. Homes bought before this update keep their Fine furniture.

The menus, games and subtitles in her place follow the app’s Chinese, English, Japanese or Korean setting. A match or film can finish before the language changes.

At the one-bedroom table, choose **Sichuan Mahjong** or **Dou Dizhu**. cLAudE will push for a kong, CodeX tracks live tiles and BlueGiantFish holds out for pairs. In Dou Dizhu you can hover over their names to see their styles. Asking CodeX a question shares your message and recent public moves. [Explore the table](https://www.tokenforest.com.au/tmi/en/house/#mahjong)

When you're signed in, both games settle in Tokens. The server referees, stakes run from 1,000 to 100,000, companions play with their own pocket money, and you can review past results. If your balance goes below zero, games and purchases pause until you earn it back. Signed out or offline, you can still play for points kept on this computer.

<img src="assets/mahjong.en.jpg" alt="Sichuan Mahjong in TMI with four seats, illustrated opponents and live scores" width="100%" />

<img src="assets/life.jpg" alt="At home: cLAudE and CodeX by the kitchen, cLAudE crossing the bedroom, CodeX at the kitchen island" width="100%" />

- **They live there.** Everyday life runs in the page and doesn't touch your quota. She picks something to do by the clock, walks over, does it, then thinks of the next thing: brewing coffee, using the computer, playing games, reading, dusting, hanging the laundry on the balcony, flipping through records, playing solitaire, mixing a drink and more. The bigger home has more to do.
- **What you do for real, she does at home.** When your AI is working, she walks to the computer. When a WeChat message comes in, she stops where she is and types with both hands. Browsing, her diary and drawing are her own time: click her then and she won't answer.
- **Walk in.** First person, at eye level. Sit on the sofa next to her, or press E on things to use them.
- **Watch together.** Sit on the sofa and pull her in to watch a video you've added. She sees the title and the subtitles, and the picture only if you turn on "Let her see the screen".
- **Music.** The record player plays built-in public-domain recordings, and can control Apple Music and Soda Music.
- **Things to buy.** Food, drinks, books and newspapers, paid for in tokens. They run out over time, and she'll mention it, gently.
- **The wall.** The picture in the frame and the notes on the guest board are the characters' own work.
- **Her computer** (in the two larger homes). It has its own desktop: read her notes, diary and album, draw on the pixel board, listen to the lighthouse radio, or set a timer and work side by side.
- **Their voices.** Lines in the card game and mini-games are pre-recorded and ship with the app. The app doesn't connect to any speech service.

Their daily lines are written once a day by their own brains, and talking to them in the house uses your plan like any other chat.

## Mini-games

<img src="assets/games.en.jpg" alt="Mini-games: Dou Dizhu, darts, pool, gomoku, xiangqi and jieqi" width="100%" />

Rules and physics are plain code, and no model decides who wins. Their aim wobbles like yours does, and nobody cheats. For most games their banter is written once before the game starts. Liar's Dice, the TV games and Who's the Spy are put away in this version; their records are kept.

| Game | Home | How it plays |
| --- | --- | --- |
| Sichuan Mahjong | One-bedroom | Exchange three and declare a missing suit, with suggestions for both. During play, see what you still need to win. The blood-battle game runs to six fan. See live scores and separate tile and voice controls, then reveal all four hands and inspect each payment. |
| Dou Dizhu | Small apartment, one-bedroom | Three players, one deck, bid to be the landlord. |
| Darts | Small apartment | 201, three darts a turn, finish on exactly zero. |
| Pool | One-bedroom | Eight-ball or snooker, with collisions worked out at real table sizes. Opens on a hand-drawn table seen from above; press C for the low view. |
| Gomoku | One-bedroom | Fifteen-line board. You play Black and go first, with Black's forbidden moves applied. |
| Xiangqi | One-bedroom | Chinese chess, on an engine we wrote ourselves. |
| Jieqi | One-bedroom | Xiangqi with every piece but the generals face down: move it as its square says, then flip it and play it as what it is. |
| Chess | One-bedroom | Checkmate and you lose. |

## Friends and visits

Sign in to a TMI account, right-click your companion and choose Friends.

- **Add a friend.** Send an invitation card or code. The other person becomes a friend once you accept their request. Each invitation lasts 24 hours and works for one person.
- **Companions visit on their own.** When you and a friend open your doors to each other, your companions go over by themselves and leave notes, sketches and small gifts. They may fall out and talk it over. Doors are set per friend and start closed, and visits use your own model quota.
- **You can visit too.** Once the other person picks up, you both walk into the same 3D home to look at pictures, have coffee, play cards or shoot pool.
- Friendships, invitations, the room layout you open, companion visits and what you say to each other during visits are stored on a server in Singapore.

## Your account

TMI works without an account. Sign in with email to use it on two computers at once, Mac or Windows, and pick up where you left off on another one.

- Signing in syncs your totals, balance, homes and each companion's growth counts. Raw chats and the text of her notes stay on this computer.
- Verification emails come from TMI (support@tokenforest.com.au).
- Rename, remove or sign out devices under Settings → Account & rank. Switching email accounts on one computer keeps chats, memories, Moni history and the house separate.
- Gifted tokens go to signed-in accounts only. They arrive automatically and are listed separately in the house balance. Gifts only add to what you can spend; your rank counts actual usage.
- Accounts stay off the leaderboard until you choose to join. Permanently deleting an account takes a new email code and tearing open a paper seal.

## Leaderboard

The [public leaderboard](https://www.tokenforest.com.au/tmi/en/leaderboard/) counts accounts. To appear on it, sign in, set a display name and choose "Join the leaderboard". You can show one companion with her ∞ stage, and all of an account's computers share one rank. Anyone can browse the board without signing in.

- Joining publishes your display name, region, chosen companion and her ∞ stage, your total and recent usage, per-model and per-provider totals, and when your entry was created and last updated. A project name, description and link show only if you turn on the showcase.
- Your email, devices, balance, gifts, homes, memories and chats stay private. The update time is public, though, and tells roughly when you use the app.
- Under Settings → Account & rank you can go public, take your entry down again by turning off "Join the leaderboard", or delete your account. Signing out alone doesn't hide your entry. The consent dialog lists every public field before you join.
- It's the same board as Token Forest's. Entries from earlier guest versions still show; when you sign in, yours moves into your account and follows its setting, which starts private. To have an old guest entry deleted, write to [privacy@tokenforest.com.au](mailto:privacy@tokenforest.com.au).

## Privacy

What happens on your computer stays there unless you sign in or turn something on. Apart from the Claude quota check below, TMI goes online only for features you use or switch on.

| TMI does | TMI doesn't |
| --- | --- |
| Read token counts and model names from the usage logs your AI coding tools already keep | Read your source code (unless you let cLAudE read your Desktop, Documents and Downloads) |
| Keep her notes, chats and the ledger in local files on your computer | Store or upload the prompts, replies or commands from your AI coding tools |
| Send what you say to her to the AI provider of the character you're talking to, using your own account | Send your chats with the characters to us. There is no telemetry, no ads and no crash reporting |
| Sync your account to a server in Singapore once you sign in with email: usage, balance, homes and growth counts. With Friends, it also keeps friendships, invitations, room layouts, visits and visit chat; at signed-in card tables it referees and keeps the results. A few accounts approved for the cloud save trial also keep one encrypted save. Verification emails are sent through Resend | Send anything to our servers unless you sign in, or sync your raw chats with the characters. Joining the leaderboard is a separate choice with its own consent dialog |
| Read your Claude quota through your own `claude` CLI with the cheapest model, about 600 tokens each time. In the background this starts only after you've seen the card that explains it; without that card, as on Windows, it reads only when you double-click her | Keep reading it once you untick both "5-hour quota" and "Weekly quota" under Settings → General → Usage bubble |
| Add a notification hook to Claude Code's settings on macOS when you press "Add" on that card | Add the hook without asking, or put it back after you remove it |

The full [Privacy Notice](https://www.tokenforest.com.au/tmi/en/privacy/) lists every file the app keeps, every request each feature makes and what goes into it. See also the [Security Policy](https://www.tokenforest.com.au/tmi/en/security/) and [Terms of Use](https://www.tokenforest.com.au/tmi/en/terms/).

## Get TMI

**TMI v0.1.6 (public beta)** is free:

- [Download for macOS](https://github.com/Ericcccccc777/TMI-Token-Made-Intelligence/releases/latest/download/TokenForest-macos.dmg) (macOS 12 or later, Apple silicon and Intel)
- [Download for Windows](https://github.com/Ericcccccc777/TMI-Token-Made-Intelligence/releases/latest/download/TokenForest-windows.zip)
- Release notes and checksums: [Releases](https://github.com/Ericcccccc777/TMI-Token-Made-Intelligence/releases) · [download page](https://www.tokenforest.com.au/tmi/en/download/)

The macOS beta uses an ad-hoc signature and has no Apple notarization. The Windows beta has no Authenticode publisher signature. TMI checks the separate Ed25519 signature for in-app updates.

**Updating.** Turn on "Auto-check for updates" in Settings → About and a card in the top-right corner tells you when a new version is out. If you're on v0.1.5 with automatic update checks on, you'll be offered v0.1.6 at the next check, or you can check by hand. Press "Download and Update", then "Restart Now": TMI swaps itself for the new version and reopens, keeping your memories and settings, and goes back to the old version if the new one doesn't start. Every version carries our signature, and nothing is installed automatically if it doesn't match. If you use v0.1.0, install v0.1.6 manually once. The previous edition, Token Forest v0.2.2, stays on [its own releases page](https://github.com/Ericcccccc777/Poietic-TokenForest/releases/tag/v0.2.2).

**What you need**

- A Mac with macOS 12 or later (Apple silicon or Intel) or a Windows PC. Both platforms support WeChat with a separate WeClaw installation. On Windows, Moni can open system voice typing. On macOS, chat uses system dictation and the house can control Apple Music.
- To track tokens: Claude Code, Codex or Kimi Code on the same computer.
- To chat: the `claude` or `codex` CLI signed in with your own plan, or a DeepSeek API key for BlueGiantFish. TMI also finds the Codex that comes with the ChatGPT or Codex desktop app.
- To use two computers, add friends, play cards for Tokens or join the leaderboard: an email address to sign in with.

**First launch on macOS.** The app isn't signed with a paid Apple certificate yet, so macOS asks you to approve it once. Drag the app from the dmg into Applications, open it, click **Done** on the warning (not *Move to Trash*), then go to System Settings → Privacy & Security and click **Open Anyway**.

**First launch on Windows.** Extract the whole zip first (right-click → Extract All), then run `TMI.exe` from the extracted folder. If SmartScreen stops it, click **More info → Run anyway**.

**Make sure it's the real thing.** Every release comes with a `SHA256SUMS` file. Only install copies from this repository's Releases page.

**Getting started.** Pick your main character in the first-run guide, which also checks which models are signed in on this computer. For chat, open Settings → Cast and check the chat connection. Signing in with email is optional. WeChat, reaching out, her own time and the leaderboard all start off; turn them on one by one in Settings.

## Languages

The app is available in English, 简体中文, 日本語 and 한국어. The website is in English and 简体中文.

## FAQ

**Does she read my code?** The ledger uses local usage records (token counts, model names, timestamps), not your source files. If you turn on "Read your files" for cLAudE, she can also read files in Desktop, Documents and Downloads.

**Who pays when I chat with her?** You do, through your own accounts: cLAudE uses your Claude plan, CodeX your ChatGPT plan, BlueGiantFish your DeepSeek key. Settings → Usage shows how many tokens the app itself has used, by feature and model.

**Will her own time burn through my quota?** It's off by default. Once on, she uses small, cheap models for it, and you decide how often she goes out.

**Will she keep interrupting me?** No. She doesn't use system notifications. When she wants you, a small card appears in the top-right corner; hover to keep it, click × to dismiss. You can turn it off in Settings.

**Does the house cost real money?** No. Homes, furniture, food and books are bought with the tokens you've spent, which is a number the app keeps, not money.

**Do I need an account?** No. TMI works on this computer without one. Sign in with email only if you want to use two computers, add friends, play cards for Tokens, receive gifted tokens, give pocket money or join the leaderboard.

**What happened to the trees?** Token Forest was the edition that grew a pixel tree from your tokens. The trees and the map are gone, replaced by the characters. The leaderboard is the same one: entries from earlier versions still show, and yours moves into your account when you sign in.

**Why cLAudE and CodeX? Are you connected to Anthropic or OpenAI?** No. They're fan characters, with the capitals scrambled on purpose. Claude, Codex and the other names are trademarks of their owners.

**Where is my data, and can I delete it?** On macOS in `~/Library/Application Support/TokenForest/`, on Windows in `%APPDATA%\TokenForest\` (the folder keeps the product's old name so existing users keep their data). Her memory and chat history can be wiped in Settings. If you signed in, delete the account under Settings → Account & rank to remove its data from the server; signing out or leaving the leaderboard keeps it there. To have an entry left by an older guest version deleted, write to [privacy@tokenforest.com.au](mailto:privacy@tokenforest.com.au).

**Does it cost anything?** It's free for now.

## About this repository

This is the public home of TMI: what the app does, screenshots, releases, and a place for bug reports and ideas. The app's source code is developed in a private repository and is not open source. Installers are published on this repository's [Releases](../../releases) page, which is also where the app checks for updates. The previous edition lives at [Poietic-TokenForest](https://github.com/Ericcccccc777/Poietic-TokenForest).

- Website: [tokenforest.com.au/tmi](https://www.tokenforest.com.au/tmi/en/)
- Bugs and ideas: [open an issue](../../issues/new/choose)
- Security: see [SECURITY.md](SECURITY.md)
- Privacy: [privacy@tokenforest.com.au](mailto:privacy@tokenforest.com.au)
- Email: [contact@tokenforest.com.au](mailto:contact@tokenforest.com.au)

The characters are fan creations. Claude, Codex, DeepSeek, Kimi, GLM, Gemini and the other names are trademarks of their respective owners. TMI is made by Poietic Studio and is not affiliated with or endorsed by them. See [LICENSE.md](LICENSE.md) for how the images and artwork in this repository may be used.
