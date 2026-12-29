<div align="center">

<img src="assets/icon.png" alt="TMI app icon" width="112" />

# TMI · Token-Made Intelligence

**Tiny AI characters who live in the corner of your screen.**

English · [简体中文](README.zh-CN.md) · [한국어](README.ko.md)

[![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Windows-1F1E1D)](#get-tmi)
[![Status](https://img.shields.io/badge/status-v0.1.7%20public%20beta-D97757)](#get-tmi)
[![Privacy](https://img.shields.io/badge/privacy-local--first-4D6BFE)](#privacy)
[![Languages](https://img.shields.io/badge/app-EN%20%C2%B7%20%E4%B8%AD%E6%96%87%20%C2%B7%20%E6%97%A5%E6%9C%AC%E8%AA%9E%20%C2%B7%20%ED%95%9C%EA%B5%AD%EC%96%B4-8A7BD0)](#languages)
[![Website](https://img.shields.io/badge/website-tokenforest.com.au%2Ftmi-A9492A)](https://www.tokenforest.com.au/tmi/en/)

<img src="assets/banner.en.jpg" alt="TMI: Claudy, Codexy and BlueGiantFish sitting on the desk, each with a status sign over her head" width="100%" />

</div>

TMI puts a face to the work happening in your terminal. Claudy holds up a question mark when Claude Code needs your approval. Codexy shows a checkmark when Codex finishes. Double-click a companion to see your token usage.

TMI reads usage logs that Claude Code, Codex and Kimi Code save on this computer. The tokens you use also furnish a little 3D home. Start in the free studio, where the desk doubles as a Sichuan mahjong table.

> **TMI v0.1.7 public beta**　Meet Hajimi, see how much of your quota goes to app chat and WeChat replies, and choose who lives in each of the three homes.
>
> [Get TMI for macOS or Windows](#get-tmi) · [Update from 0.1.6](#update-from-016) · [Full changelog](CHANGELOG.md#english)

## Your first few minutes

You can skip email sign-in. Right-click a companion and choose **How to use TMI** to see what you’ve tried so far.

| I want to… | Where to start |
| --- | --- |
| Check today’s tokens | Double-click a companion. Click outside the bubble to close it. For the AI calls TMI makes, open Settings → TMI usage. |
| Chat with Hajimi | Open Settings → Cast → Connections, choose Hajimi and sign in to Antigravity. This uses your Gemini quota. |
| Play without connecting an AI account | From How to use TMI, open the free studio and pick Dou Dizhu or Sichuan mahjong at the desk. |
| Give a presentation or play a game | Turn on Game Mode in the tray. Companions and alerts hide while TMI keeps counting tokens. |

## Contents

- [Meet the cast](#meet-the-cast)
- [On your desk](#on-your-desk)
- [Her Ledger](#her-ledger)
- [Talk to her](#talk-to-her)
- [What she remembers](#what-she-remembers)
- [Her own time](#her-own-time)
- [Growth and ongoing work](#growth-and-ongoing-work)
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

<img src="assets/cast.en.jpg" alt="Character cards for Claudy, Codexy and BlueGiantFish" width="100%" />

*Some illustrations show earlier versions. Claudy and Codexy now use these names in all four languages. Your own nicknames stay as they are.*

You can pick any of these three to sit on your desktop and answer WeChat.

| | Claudy | Codexy | BlueGiantFish |
| --- | --- | --- | --- |
| Belongs to | Claude Code | Codex | DeepSeek |
| Who she is | Young lady of an old family of record-keepers. Particular and proud, keeps accounts of everything, favours included. Falls apart at the sight of cake. Codexy is her old rival. | A white dragon. Calm, few words, efficiency above all, a bit sharp-tongued. Keeps a straight face when praised, but her tail gives her away. Collects shiny things and won't admit it. | A cute, greedy big fish who hugs a stainless-steel mixing bowl. Cheap and generous, loves slacking off, friendly to everyone. When she's swamped she says "Server busy…zzz". |
| How she talks | Prim, but can't hide when she's having fun | Blunt, a little sharp-tongued | Warm and a bit dopey |
| Her brain | Your Claude subscription, through the `claude` CLI on your computer | Your ChatGPT subscription, through the `codex` CLI on your computer | The DeepSeek API key you enter |

**Hajimi is your Gemini companion.** She visits when TMI detects a task in the local activity records of the Gemini App or Antigravity. Ordinary Gemini App chats leave no such record. To chat with her in TMI or at home, sign in separately to the Antigravity CLI (`agy`), even if it came with the Gemini App. She can move in, receive pocket money and appear on the leaderboard. She doesn’t answer WeChat or have an ∞ stage yet.

Each companion has her own personality. Want her to stop reminding you to go to bed? Tell her in chat. You can review and remove individual agreements, up to 12 in all.

## On your desk

<img src="assets/desk.en.jpg" alt="Four moments at work: working, waiting for approval, low quota, done" width="100%" />

- **She lives in the bottom-right corner, out of your way.** Click to make her blink, hold for a heart, click too many times and she gets cross. You can pick her up and fling her; fling too hard and she gets dizzy.
- **The sign over her head follows your AI.** While Claude Code or Codex is working, the sign types out one word at a time and shows how long the run has taken. Claudy cooks (*Simmering*, *Whisking*), Codexy forges (*Tempering*, *Sparks fly*), and BlueGiantFish talks in Chinese. Specific actions such as reading files, editing, running tests or browsing show by name.
- **When your AI needs you, the sign turns black.** When Claude Code or Codex stops for your approval or an answer, the sign shows a "?" so you can tell from across the room. She also lets you know when Claude Code has a plan ready. On macOS, Claude's approval requests reach her through a notification hook in Claude Code's settings: the app asks you once on a card and adds the hook only if you press "Add". You can remove it or add it later under Settings → General → Claude Code reminders.
- Double-click to see your usage, then click outside the bill to dismiss it. Game Mode hides companions and alerts in full screen while usage tracking continues. You can also toggle it from the tray.
- **When the run finishes, she hangs up a ✓.**
- **Changing clothes.** They stand up, step into a fitting room, change behind the door and go back to their seats, several at once if needed. At 21:00 by your computer's clock they change into pyjamas, and at 07:00 back into weekday or weekend clothes. Writing, typing and eating look smoother, and sleeves and shoe tips are easier to click. You can grab a visible shoe without losing the drag at the edge of the Dock or taskbar.
- **How to use TMI** opens from the context menu, the tray or the question mark at home.
- The Christmas tree, lantern and mooncake follow her by default. Drag one along the bottom edge to leave it there for the day. Drag it back to her feet to follow again. Speech bubbles also make room for nearby companions.

**Moni** sits in the top-right corner on new installs. Click it to ask a question, or press its shortcut and lasso part of the screen to ask your signed-in Claude Code or Codex about it; press Tab to switch to a box. Drag Moni anywhere on screen and resize its window, and both are remembered. If it lands on one of the characters, she lifts it up and tosses it aside.

- **Translate and explain.** Select some text and press ⌥D to translate it, or ⌥F to choose Explain or Translate (Ctrl+Alt+D and Ctrl+Alt+F on Windows). On a Mac, single words come with phonetics and pronunciation, and macOS 13 or later reads the text in a screenshot on your Mac.
- **Studio.** Open it by asking for a picture, with the brush button or from the menu. Moni draws or edits images with your local Codex on your own ChatGPT quota. Add up to three reference images, then edit the whole picture or only a lassoed area, leaving the rest as it was. Up to eight versions are kept to compare or continue from, and text questions keep working while it draws.
- **Checklists.** A ring around Moni's avatar tracks one list you keep adding to, shown as rings of 12 that scatter and fall when a ring is done. At 50 items Moni asks whether to start a new one. The list stays on this computer until you delete it. When you ask about it, it goes with that question to the Claude or Codex you picked, which can change it as you ask. Changes show in the answer and can be undone until you quit TMI.
- **Exports and result cards.** Save images as PNG, JPEG or PDF, tables as Excel or CSV, and calendar events with a duration you choose. Weather, currency and arithmetic show a card first, and plain arithmetic uses no model. Weather has hourly and daily forecasts with alerts for thunderstorms, strong wind, heavy rain and more.

On a Mac using TMI in Chinese, Moni’s microphone defaults to on-device Mandarin dictation. Right-click it to use system dictation. Windows uses system voice typing.

## Her Ledger

<img src="assets/ledger.en.jpg" alt="Her Ledger: tokens spent today, models, busiest days and costliest projects (mock-up, numbers made up)" width="100%" />

Right-click your companion and open **Dashboard** for usage and estimated costs by day, model or project. Open a project for its heatmap.

- It reads the local logs of Claude Code, Codex and Kimi Code and de-duplicates per reply, so nothing is counted twice.
- Costs are estimated from list prices. Update the price table by hand, or let it update daily.
- The ledger opens as a separate read-only window. It doesn't change your settings and sends nothing out, apart from fetching the price table if you allow it.
- It prices every model you actually run, including DeepSeek, Kimi, GLM, Qwen and others routed through your CLI.
- **Settings → TMI usage** separates in-app chat, WeChat replies and automatic model checks. Older chats with an unknown source appear together.

## Talk to her

<img src="assets/chat.en.jpg" alt="The chat window: conversation with Claudy, a sticker and a nudge" width="100%" />

The app has its own chat window, drawn in ink on paper. Her replies arrive one bubble at a time, with three dots while she thinks. Send a few lines in a row and she answers them together.

- **Models and quota.** Each companion replies through the service you connect. Your messages and pictures to Hajimi go to Google. When she reviews a chat, writes notes, starts a conversation or prepares lines for the house, relevant chats, notes or ground rules may also go to Google and use your Gemini quota. To turn off daily desktop lines, open her menu in Settings → Cast → Connections and turn off New lines every day.
- **Stickers and nudges.** Each character has her own sticker set, and she sends some back.
- **Images and files.** Drag or paste them into chat. Claudy, Codexy and Hajimi can see pictures.
- **Voice input.** Use system dictation in chat on a Mac.
- **Music requests** (macOS). Ask Claudy or Codexy to play a song, keep playing or skip. She picks from the library and playlists in your Music app.
- **Link WeChat** (available on macOS, off by default). Through WeClaw and WeChat's official ClawBot, scan once and talk to her from WeChat on your phone. WeChat connects to your main character. Giving Hajimi the desktop seat leaves that connection unchanged.
- **When she messages first.** Choose Quiet, Normal or Lively. She pauses after three unanswered messages. Reminders you requested still arrive on time. Disconnecting WeChat cancels pending retries for WeChat replies.
- **Tools.** You can let Claudy and Codexy search or draw. You can also give Claudy read access to Desktop, Documents and Downloads. BlueGiantFish and Hajimi have no such chat tools.

<img src="assets/stickers.en.jpg" alt="Sticker sets for Claudy, Codexy and BlueGiantFish" width="100%" />

## What she remembers

<img src="assets/memory.jpg" alt="Her memories drawn as an infinity-shaped nebula in each character's colours" width="100%" />

- Your chats are distilled into notes. Only a small part is always on her mind; the rest comes back when you bring it up.
- Old memories fade over time. Talking about them again brings back the details.
- Forgetting isn't deleting. Old things that get pushed out go into an archive nobody sees, and she only digs into it when there's a strong clue.
- In the Growth window, her memories are drawn as an ∞ in her own colours. Zoom into a strand of light to read the line it carries.
- Regular growth sync sends counts. For approved accounts with chat memory on, the encrypted save pilot also syncs selected summaries and related data. Review or clear memories in Settings.

*The ∞ above was rendered with sample data.*

## Her own time

<img src="assets/own.en.jpg" alt="Her own time: browsing, reading, drawing and writing in her notebook" width="100%" />

Going online is off by default. Once enabled, each eligible companion can go out once a day. Hajimi stays home for now.

- **Outings.** Each one starts from a random idea (a word, a year, a place). She follows it around the public web and writes what she finds in her notebook. She only visits public addresses and respects robots.txt.
- **News from home.** Each morning she checks the news from her own company and from the neighbours. The app fetches the headlines from the official sites, so she can't make them up.
- **Your bookshelf and paper.** She reads the books you put on her shelf and the newspaper you subscribe to, and looks up the songs you've played at her place (she'll tell you she can't actually hear them).
- **Illustrations.** If you allow drawing to use your quota, she can turn an outing into a picture, at most one per trip.
- She goes out without her notes about you, so a web page can't trick her into putting your business into a URL.
- Check **Settings → TMI usage** to see how much she used.

## Growth and ongoing work

Open Growth to explore memories, see what she’s working on and revisit a particular day.

- **Working on.** Ask her to research something or draw. She handles one task at a time and brings back the result. She keeps what she learned from earlier career practice. Her old notebooks stay in her folder as text.

- **Her day.** Flip the chat window to *Today* to see what she's doing now, what she read and drew today, and how many times she came looking for you.

- **Her days.** Browse her reading, journal entries and drawings by day. Pick one to start a conversation about it.
- **Nine stages.** Claudy, Codexy and BlueGiantFish each have nine growth stages. Select a stage for its requirements and your progress.
- **Pocket money.** Signed in, you can give each companion pocket money: choose 1,000 to 100,000 Tokens each time, up to three times a day each. It adds a little affinity. She spends her savings on things she likes, and plays cards with them when you're signed in. It comes out of your spendable balance and doesn't change your rank.

## Her place: a 3D home of their own

The free studio has room for one companion, the small apartment for two and the one-bedroom for three. Use **⇄** to change residents and try on weekday, weekend and nighttime outfits. Press **V** to walk in. The three views take you from the fish market and pier to a tree-lined street and the lakeshore.

| Studio · 10 m² | Small apartment · 54 m² | One-bedroom apartment · 120 m² |
| --- | --- | --- |
| <img src="assets/home-studio.jpg" alt="The studio" /> | <img src="assets/home-small.jpg" alt="The small apartment" /> | <img src="assets/home-one-bedroom.jpg" alt="The one-bedroom apartment" /> |
| **Free** | **10M tokens** | **100M tokens** |
| A mattress, a desk and a wooden chair, with a picture frame and a guest board on the walls. | One room and a lounge with a balcony, and a dartboard on the wall. | Two round rooms joined together: a pool room, a games room, a bedroom, and a motorised screen in the ceiling. |

*The two larger homes are shown with Fine furniture.*

The balance counts the usage of your AI coding tools together with what TMI itself spends on chat and Moni, and the purchase page shows the breakdown. Signed in, your balance and homes follow your account, and on a new computer TMI offers to restore the homes you've bought.

**Arrange the furniture.** Press Edit to move and turn things, and slide the picture frame and guest board along the walls. A home you buy now starts with Hand-drawn furniture; use Tokens to upgrade it piece by piece, or the whole home at once, to Simple or Fine. Homes bought before this update keep their Fine furniture.

The menus, games and subtitles in her place follow the app’s Chinese, English, Japanese or Korean setting. A match or film can finish before the language changes.

Play **Sichuan Mahjong** or **Dou Dizhu** in all three homes. In the studio, start at the desk. [Visit the mahjong table](https://www.tokenforest.com.au/tmi/en/house/#mahjong)

At home, guests and offline players keep local points. Signed-in players can also choose Points only. Online Token games have a server referee and a base stake of 1,000 to 100,000 Tokens. Companions use their own pocket money.

<img src="assets/mahjong.en.jpg" alt="Sichuan Mahjong in TMI with four seats, illustrated opponents and live scores" width="100%" />

<img src="assets/life.jpg" alt="At home: Claudy and Codexy by the kitchen, Claudy crossing the bedroom, Codexy at the kitchen island" width="100%" />

- **They live there.** Everyday life runs in the page and doesn't touch your quota. She picks something to do by the clock, walks over, does it, then thinks of the next thing: brewing coffee, using the computer, playing games, reading, dusting, hanging the laundry on the balcony, flipping through records, playing solitaire, mixing a drink and more. The bigger home has more to do.
- **What you do for real, she does at home.** When your AI is working, she walks to the computer. When a WeChat message comes in, she stops where she is and types with both hands. Browsing, her diary and drawing are her own time: click her then and she won't answer.
- **Walk in.** First person, at eye level. Sit on the sofa next to her, or press E on things to use them.
- **Watch together.** Sit on the sofa and pull her in to watch a video you've added. She sees the title and the subtitles, and the picture only if you turn on "Let her see the screen".
- **Music.** The record player plays built-in public-domain recordings, and can control Apple Music and Soda Music.
- **Things to buy.** Food, drinks, books and newspapers, paid for in tokens. They run out over time, and she'll mention it, gently.
- **The wall.** The picture in the frame and the notes on the guest board are the characters' own work.
- **Her computer** (in the two larger homes). It has its own desktop: read her notes, diary and album, draw on the pixel board, listen to the lighthouse radio, or set a timer and work side by side.
- **Their voices.** Lines in the card game and mini-games are pre-recorded and ship with the app. The app doesn't connect to any speech service.

Chatting face to face and generating new lines at home can use your model allowance.

## Mini-games

<img src="assets/games.en.jpg" alt="Mini-games: Dou Dizhu, darts, pool, gomoku, xiangqi and jieqi" width="100%" />

Start a game from **Her place** or **How to use TMI**. The rules decide the outcome. You can play without a connected chat model.

| Game | Home | How it plays |
| --- | --- | --- |
| Sichuan Mahjong | All three homes | Exchange three and declare a missing suit, with suggestions for both. During play, see what you still need to win. The blood-battle game runs to six fan. See live scores and separate tile and voice controls, then reveal all four hands and inspect each payment. |
| Dou Dizhu | All three homes | Three players, one deck, bid to be the landlord. |
| Darts | Small apartment | 201, three darts a turn, finish on exactly zero. |
| Pool | One-bedroom | Eight-ball or snooker, with collisions worked out at real table sizes. Opens on a hand-drawn table seen from above; press C for the low view. |
| Gomoku | One-bedroom | Fifteen-line board. You play Black and go first, with Black's forbidden moves applied. |
| Xiangqi | One-bedroom | Chinese chess, on an engine we wrote ourselves. |
| Jieqi | One-bedroom | Xiangqi with every piece but the generals face down: move it as its square says, then flip it and play it as what it is. |
| Chess | One-bedroom | Checkmate and you lose. |

## Friends and visits

Sign in to a TMI account, right-click your companion and choose Friends.

- **Add a friend.** Drop an invitation card on your companion or paste it in Add friend. Each invitation is good for one person for 24 hours. The sender confirms the request.
- **Companions visit on their own.** When you and a friend open your doors to each other, your companions go over by themselves and leave notes, sketches and small gifts. They may fall out and talk it over. Doors are set per friend and start closed, and visits use your own model quota.
- Before visiting a friend, she drafts three things she could share. You choose what she can say. Companions can also arrange a friendly match by letter or take turns finishing a drawing.
- **You can visit too.** Once the other person picks up, you both walk into the same 3D home to look at pictures, have coffee, play cards or shoot pool.
- Friendships, invitations, the room layout you open, companion visits and what you say to each other during visits are stored on a server in Singapore.

## Your account

TMI works without an account. Sign in with email to use it on two computers at once, Mac or Windows, and pick up where you left off on another one.

- Accounts sync usage totals, balances, homes and growth counts. See the [privacy notice](https://www.tokenforest.com.au/tmi/en/privacy/) for details of the encrypted save pilot.
- Verification emails come from TMI (support@tokenforest.com.au).
- Rename, remove or sign out devices under Settings → Account & rank. Switching email accounts on one computer keeps chats, memories, Moni history and the house separate.
- Gifted tokens go to signed-in accounts only. They arrive automatically and are listed separately in the house balance. Gifts only add to what you can spend; your rank counts actual usage.
- Accounts stay off the leaderboard until you choose to join. Permanently deleting an account takes a new email code and tearing open a paper seal.

## Leaderboard

The [public leaderboard](https://www.tokenforest.com.au/tmi/en/leaderboard/) combines usage across your computers. Sign in, set a display name, pick one of four companions in Account & rank and confirm “Join the leaderboard”. Hajimi has no ∞ stage yet. Anyone can browse the board.

- Joining publishes your display name, region, chosen companion and her ∞ stage if available, your total and recent usage, per-model and per-provider totals, and when your entry was created and last updated. A project name, description and link show only if you turn on the showcase.
- Your email, devices, balance, gifts, homes, memories and chats stay private. The update time is public, though, and tells roughly when you use the app.
- Under Settings → Account & rank you can go public, take your entry down again by turning off "Join the leaderboard", or delete your account. Signing out alone doesn't hide your entry. The consent dialog lists every public field before you join.
- It's the same board as Token Forest's. Entries from earlier guest versions still show; when you sign in, yours moves into your account and follows its setting, which starts private. To have an old guest entry deleted, write to [privacy@tokenforest.com.au](mailto:privacy@tokenforest.com.au).
- **GitHub badge.** Use Account & rank → Badge setup… to copy a line of Markdown into your GitHub profile README. The image URL includes your public ID. After a change, our cache can take ten minutes to refresh and GitHub may keep the previous image longer.

## Privacy

What happens on your computer stays there unless you sign in or turn something on. Apart from the Claude quota check below, TMI goes online only for features you use or switch on.

| TMI does | TMI doesn't |
| --- | --- |
| Read token counts and model names from the usage logs your AI coding tools already keep | Read your source code (unless you let Claudy read your Desktop, Documents and Downloads) |
| Keep her notes, chats and the ledger in local files on your computer | Store or upload the prompts, replies or commands from your AI coding tools |
| Send what you say to her to the AI provider of the character you're talking to, using your own account | Send your chats with the characters to us. There is no telemetry, no ads and no crash reporting |
| After sign-in, sync usage, balance, homes and growth counts to Singapore. Friendships, invitations, shared layouts, visitor chat and online Token games are stored there too. Approved accounts with chat memory on also sync selected summaries through encrypted saves. Verification emails go through Resend. | Make your account public by default or sync raw conversations with companions. Joining the leaderboard requires separate consent. |
| Read your Claude quota through your own `claude` CLI with the cheapest model, about 600 tokens each time. In the background this starts only after you've seen the card that explains it; without that card, as on Windows, it reads only when you double-click her | Keep reading it once you untick both "5-hour quota" and "Weekly quota" under Settings → General → Usage bubble |
| Add a notification hook to Claude Code's settings on macOS when you press "Add" on that card | Add the hook without asking, or put it back after you remove it |

Automatic model checks are off by default. If enabled, TMI checks at most once every 24 hours. It sends one test message each to Claude Code and Codex if signed in locally, using your subscription quota and prioritizing your selected model. It fetches DeepSeek’s model list only with a saved key. You can still check a provider’s models manually.

The full [Privacy Notice](https://www.tokenforest.com.au/tmi/en/privacy/) lists every file the app keeps, every request each feature makes and what goes into it. See also the [Security Policy](https://www.tokenforest.com.au/tmi/en/security/) and [Terms of Use](https://www.tokenforest.com.au/tmi/en/terms/).

## Get TMI

**TMI v0.1.7 is a free public beta.**

- [Download for macOS](https://github.com/Ericcccccc777/TMI-Token-Made-Intelligence/releases/latest/download/TokenForest-macos.dmg) (macOS 12 or later, Apple silicon and Intel)
- [Download for Windows x64](https://github.com/Ericcccccc777/TMI-Token-Made-Intelligence/releases/latest/download/TokenForest-windows.zip)
- [Release notes and checksums](https://github.com/Ericcccccc777/TMI-Token-Made-Intelligence/releases/tag/v0.1.7) · [Download page](https://www.tokenforest.com.au/tmi/en/download/)

The macOS beta uses an ad-hoc signature and has no Apple notarization. The Windows beta has no Authenticode publisher signature. TMI checks the separate Ed25519 signature for in-app updates.

### Update from 0.1.6

Open Settings → About → Check for updates. Make sure the offer says **0.1.7**, choose Download update and follow the prompts to restart. Your nicknames stay in place. Older chat usage with no identifiable source appears under Chat (legacy).

Starting with 0.1.7, you can close the progress window while a future update downloads. Reopen it from the right-click menu, the tray or Settings → About and restart when you’re ready. If you’re still using 0.1.0, install manually once.

### What you need

- A Mac with macOS 12 or later (Apple silicon or Intel) or a Windows x64 PC. On macOS, the optional WeChat link requires a separate WeClaw installation. On Windows, Moni can open system voice typing. On macOS, chat uses system dictation and the house can control Apple Music.
- To track tokens: Claude Code, Codex or Kimi Code on the same computer.
- For chat, sign in to Claude Code or Codex, or enter a DeepSeek API key for BlueGiantFish. Hajimi uses Gemini. The Antigravity CLI included with the Gemini App requires its own sign-in.
- To use two computers, add friends, play cards for Tokens or join the leaderboard: an email address to sign in with.

### Manual installation and verification

**Check the file first.** Get the installer and `SHA256SUMS` from the same [v0.1.7 release](https://github.com/Ericcccccc777/TMI-Token-Made-Intelligence/releases/tag/v0.1.7). The files keep the TokenForest name for compatibility. The app opens as TMI. In your download folder, run the command for your system and compare all 64 hexadecimal digits with the line for your file. Capitalization doesn’t matter. Stop if the values differ.

| Platform | Check the download’s SHA-256 |
| --- | --- |
| macOS Terminal | `shasum -a 256 TokenForest-macos.dmg` |
| Windows PowerShell | `Get-FileHash -Algorithm SHA256 .\TokenForest-windows.zip` |

**macOS**　Open the disk image, drag `TMI.app` to Applications and open it from there.

**Windows x64**　Right-click the ZIP, choose Extract All and keep `TMI.exe` beside the `_internal` folder. Run it from the extracted folder. If the house reports a missing WebView2 runtime, follow the guidance in that window.

**Getting started.** Setup looks for Claude and Codex on your computer. You can skip email sign-in. For chat, open Settings → Cast → Connections. Right-click your companion and choose How to use TMI for a tour.

## Languages

The app is available in English, 简体中文, 日本語 and 한국어. The website is in English and 简体中文.

## FAQ

**Does she read my code?** The ledger uses local usage records (token counts, model names, timestamps), not your source files. If you turn on "Read your files" for Claudy, she can also read files in Desktop, Documents and Downloads.

**Whose quota does chat use?** Yours. Claudy uses Claude, Codexy uses ChatGPT, BlueGiantFish uses your DeepSeek key and Hajimi uses Gemini. You can turn off New lines every day under Settings → Cast → Connections.

**Can I turn browsing off?** Yes. Browsing starts off. When you enable it, each eligible companion goes out at most once a day.

**Will she keep interrupting me?** No. She doesn't use system notifications. When she wants you, a small card appears in the top-right corner; hover to keep it, click × to dismiss. You can turn it off in Settings.

**Does the house cost real money?** No. Homes, furniture, food and books are bought with the tokens you've spent, which is a number the app keeps, not money.

**Do I need an account?** No. TMI works on this computer without one. Sign in with email only if you want to use two computers, add friends, play cards for Tokens, receive gifted tokens, give pocket money or join the leaderboard.

**What happened to the trees?** Token Forest was the edition that grew a pixel tree from your tokens. The trees and the map are gone, replaced by the characters. The leaderboard is the same one: entries from earlier versions still show, and yours moves into your account when you sign in.

**Are these official mascots?** The characters are fan creations. The AI providers have no affiliation with TMI.

**Where is my data, and can I delete it?** On macOS in `~/Library/Application Support/TokenForest/`, on Windows in `%APPDATA%\TokenForest\` (the folder keeps the product's old name so existing users keep their data). Her memory and chat history can be wiped in Settings. If you signed in, delete the account under Settings → Account & rank to remove its data from the server; signing out or leaving the leaderboard keeps it there. To have an entry left by an older guest version deleted, write to [privacy@tokenforest.com.au](mailto:privacy@tokenforest.com.au).

**Does it cost anything?** It's free for now.

## About this repository

This is the public home of TMI: what the app does, screenshots, releases, and a place for bug reports and ideas. The app's source code is developed in a private repository and is not open source. Installers are published on this repository's [Releases](https://github.com/Ericcccccc777/TMI-Token-Made-Intelligence/releases) page, which is also where the app checks for updates. The previous edition lives at [Poietic-TokenForest](https://github.com/Ericcccccc777/Poietic-TokenForest).

- Website: [tokenforest.com.au/tmi](https://www.tokenforest.com.au/tmi/en/)
- Bugs and ideas: [open an issue](https://github.com/Ericcccccc777/TMI-Token-Made-Intelligence/issues/new/choose)
- Security: see [SECURITY.md](SECURITY.md)
- Privacy: [privacy@tokenforest.com.au](mailto:privacy@tokenforest.com.au)
- Email: [contact@tokenforest.com.au](mailto:contact@tokenforest.com.au)

The characters are fan creations. Claude, Codex, DeepSeek, Kimi, GLM, Gemini and the other names are trademarks of their respective owners. TMI is made by Poietic Studio and is not affiliated with or endorsed by them. See [LICENSE.md](LICENSE.md) for how the images and artwork in this repository may be used.
