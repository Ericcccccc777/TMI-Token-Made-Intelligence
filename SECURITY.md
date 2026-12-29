# Security Policy

[English](#english) · [简体中文](#简体中文) · [한국어](#한국어)

## English

**Last updated 2026-12-28 · Publisher: Poietic Studio**

TMI is a proprietary desktop app whose core features run on your computer. The full [Security Policy](https://www.tokenforest.com.au/tmi/en/security/) and [Privacy Notice](https://www.tokenforest.com.au/tmi/en/privacy/) are on the website. This file explains how to report a problem.

### Reporting a vulnerability

Please report suspected vulnerabilities **privately**, not in a public issue:

1. **Preferred:** this repository's *Security* tab → *Report a vulnerability*.
2. Email [security@tokenforest.com.au](mailto:security@tokenforest.com.au) with a subject line starting with `[SECURITY]`.

Don't include your AI tools' logs, prompts or chat content, source code, API keys or access tokens, or other people's data. If we need more, we'll arrange a private way to share it.

Helpful details: the app version and download file name (and its SHA-256 if you can), your OS and architecture, whether you were signed in, which optional features were on, the impact, and steps to reproduce.

### In scope

We especially want to hear about:

- anything leaving your computer that the Privacy Notice doesn't describe, such as usage logs, prompts, chats or code files;
- a network request that none of the features you turned on can account for. The one documented exception is the Claude quota check: with the `claude` CLI installed, once you have answered the Claude Code reminders card (or pressed "Add" or "Remove" in Settings), TMI reads your Claude quota in the background through that CLI. That check running while both quota lines are unticked, running in the background before you have answered the card, or sending anything beyond its fixed test sentence is in scope;
- the Claude Code notification hook (macOS and Linux): writing to `~/.claude/settings.json` before you press "Add", adding the hook back after you removed it, or changing anything in that file besides its one `hooks.Notification` entry (and putting back the status-line command an older version installed);
- her tools reaching further than you allowed: reading your files with "Read your files" off, writing outside her own folder, or running shell commands;
- Automatic model tests while disabled, more than one automated test per signed-in CLI in 24 hours, or a test that includes personal content. Please also report a queued WeChat reply sent after disconnecting.
- Access to your Google credentials, messages sent to Gemini outside the stated scope, or a private memory shared with a friend without your approval.
- the app's local servers (her place, the local chat endpoint) answering without their token, or on anything other than `127.0.0.1`;
- keys or tokens leaving the system keychain, or account or leaderboard tokens being exposed;
- email accounts: account takeover, a removed device that can still reach the account, another account's private data becoming visible, a hidden account still showing on the leaderboard, or duplicate credits;
- friends and visits: becoming friends without the request being accepted, companions visiting when both doors aren't open, a visitor reaching the host's computer, files or private chats, or one friend seeing another friend's history;
- card tables that settle in Tokens: starting a hand without both people agreeing, moving in someone else's seat, seeing hidden cards before the hand ends, forged or duplicate payouts, or playing on while in debt;
- Moni's text selection shortcuts: reading text when you haven't pressed the shortcut, reading more than the selection, or not putting your clipboard back;
- leaderboard authentication or row-level-security bypass;
- unsafe update or installer handling, or tampering with official downloads and checksums.

Please use only your own accounts and test data, and stop once the issue is demonstrated.

### Usually out of scope

UI and layout bugs, feature requests, token-count differences explained by the documented definitions, warnings that the app isn't signed by Apple or Microsoft, issues that need full prior control of your OS account, scanner output without demonstrated impact, and social engineering. We may still act on such a report if it shows real risk to users.

Please give us reasonable time to ship a fix before disclosing publicly. Tell us how you'd like to be credited, or whether you'd rather stay anonymous.

## 简体中文

**最后更新：2026-12-28 · 发布者：Poietic Studio**

TMI 是一款专有的桌面应用，核心功能在你的电脑上运行。完整的[安全政策](https://www.tokenforest.com.au/tmi/zh/security/)和[隐私说明](https://www.tokenforest.com.au/tmi/zh/privacy/)在官网上。这份文件说明怎么报告问题。

### 报告漏洞

疑似漏洞请**私下**报告，不要开公开 issue：

1. **首选：** 本仓库的 *Security* 标签页 → *Report a vulnerability*。
2. 发邮件到 [security@tokenforest.com.au](mailto:security@tokenforest.com.au)，标题以 `[SECURITY]` 开头。

请不要附上你的 AI 工具日志、提示词或聊天内容、源代码、API key 或访问令牌，也不要附上别人的数据。需要更多材料时，我们会另找私下的方式。

最好写清：App 版本和下载的文件名（能附上 SHA-256 更好）、操作系统和架构、当时是否登录了账号、打开了哪些可选功能、影响，以及复现步骤。

### 在范围内

我们特别想知道：

- 隐私说明里没写的东西离开了你的电脑，比如用量日志、提示词、聊天或代码文件；
- 你打开的功能都解释不了的网络请求。唯一写明的例外是读 Claude 额度：装了 `claude` 命令行，又回答过 Claude Code 提醒那张卡（或在设置里点过「加上」「移除」）以后，TMI 会在后台用这个命令行读你的 Claude 额度。两项额度都不勾时还在读、回答那张卡之前就在后台读，或者带了固定测试句以外的东西，都属于受理范围；
- Claude Code 通知钩子（macOS 和 Linux）：你点「加上」之前就写 `~/.claude/settings.json`；你移除以后又加回去；除了我们那一条 `hooks.Notification`（以及换回旧版装的状态栏命令），还改了那个文件里别的东西；
- 她的工具越过了你允许的范围：「看你的文件」关着却读了你的文件、往她自己的文件夹以外写东西、执行命令行；
- 关闭自动查型号后仍发起新一轮检查、同一命令行在 24 小时内自动试了多个型号、测试带入个人内容，或者断开微信后仍发出排队的微信补回。
- 读取你的 Google 凭据、向 Gemini 发送说明范围以外的内容，或未经确认就把私人记忆分享给好友。
- App 的本机服务（小屋、本机聊天接口）不验口令就响应，或者监听在 `127.0.0.1` 以外；
- key 或令牌离开了系统钥匙串，或者账号、排行榜的令牌泄露；
- 邮箱账号：账号被接管、移除的设备仍能访问账号、能看到别的账号的私密资料、取消公开的账号仍出现在排行榜上、重复入账；
- 好友和串门：没经同意就成了好友、没有双方开门角色就去串门、访客碰到了主人的电脑、文件或私人聊天、一位好友看到另一位好友的往来；
- 用 Tokens 结算的牌局：没经双方同意就开局、替别人的座位出牌、终局前看到别人的暗牌、伪造或重复结算、欠款时还能继续玩；
- 墨尼的划词快捷键：没按快捷键就读选中的文字、读了选区以外的内容、读完没有恢复剪贴板；
- 绕过排行榜的身份验证或行级权限；
- 更新、安装包处理不安全，或者官方下载和校验值被篡改。

请只用你自己的账号和测试数据，问题一旦能证明就停下。

### 通常不在范围内

界面和排版问题、功能建议、按已公布的口径能解释的 token 数差异、App 没有苹果或微软签名的提示、需要事先完全控制你系统账号的问题、没有实际影响的扫描器结果、社会工程。如果这类报告确实暴露了用户风险，我们仍然会处理。

公开披露之前，请给我们留出合理的修复时间。也请告诉我们你希望怎么署名，或者想保持匿名。

## 한국어

**최종 수정 2026-12-28 · 게시자: Poietic Studio**

TMI는 핵심 기능이 당신의 컴퓨터에서 실행되는 독점 데스크톱 앱입니다. 전체 [보안 정책](https://www.tokenforest.com.au/tmi/en/security/)과 [개인정보 처리방침](https://www.tokenforest.com.au/tmi/en/privacy/)은 웹사이트에 있습니다(영어·중국어). 이 파일은 문제를 제보하는 방법을 설명합니다.

### 취약점 제보

취약점으로 보이는 문제는 공개 이슈가 아니라 **비공개로** 제보해 주세요.

1. **권장:** 이 저장소의 *Security* 탭 → *Report a vulnerability*.
2. 제목을 `[SECURITY]`로 시작해 [security@tokenforest.com.au](mailto:security@tokenforest.com.au)로 이메일.

AI 도구의 기록, 프롬프트나 대화 내용, 소스 코드, API 키나 액세스 토큰, 다른 사람의 데이터는 첨부하지 마세요. 더 필요한 자료가 있으면 비공개로 받을 방법을 따로 마련하겠습니다.

앱 버전과 받은 파일 이름(가능하면 SHA-256도), 운영체제와 아키텍처, 로그인 여부, 당시 켜 둔 선택 기능, 영향, 재현 단계를 적어 주시면 도움이 됩니다.

### 대상 범위

특히 다음을 알려 주세요.

- 개인정보 처리방침에 없는 데이터가 컴퓨터 밖으로 나가는 경우(사용 기록, 프롬프트, 대화, 코드 파일 등)
- 켜 둔 어떤 기능으로도 설명되지 않는 네트워크 요청. 문서에 적힌 유일한 예외는 Claude 한도 읽기입니다. `claude` CLI가 설치되어 있고 Claude Code 알림 카드에 답했거나 설정에서 "추가하기"나 "제거하기"를 누른 뒤에는, TMI가 그 CLI로 백그라운드에서 Claude 한도를 읽습니다. 두 한도 항목을 모두 끈 상태에서 읽거나, 카드에 답하기 전에 백그라운드에서 읽거나, 고정된 테스트 문장 외의 내용을 보내는 경우는 대상 범위입니다
- Claude Code 알림 훅(macOS·Linux): "추가하기"를 누르기 전에 `~/.claude/settings.json`에 쓰는 경우, 제거한 뒤 다시 추가하는 경우, 그 파일에서 TMI의 `hooks.Notification` 항목 하나(와 이전 버전이 설치한 상태 표시줄 명령을 되돌리는 것) 외의 내용을 바꾸는 경우
- 그녀의 도구가 허용한 범위를 넘는 경우: "당신의 파일 보기"가 꺼져 있는데 파일을 읽거나, 자기 폴더 밖에 쓰거나, 셸 명령을 실행하는 경우
- 자동 모델 확인을 껐는데 새 검사가 시작되거나, 같은 CLI를 24시간 안에 두 번 이상 자동으로 테스트하거나, 테스트에 개인 내용이 포함된 경우. 위챗 연결을 끊은 뒤 대기 중이던 답장을 보낸 경우도 알려 주세요.
- Google 로그인 정보를 읽거나 안내 범위를 벗어난 내용을 Gemini에 보내거나 허락 없이 개인적인 기억을 친구에게 공유한 경우
- 앱의 로컬 서버(그녀의 집, 로컬 채팅 엔드포인트)가 토큰 없이 응답하거나 `127.0.0.1` 이외의 주소에서 응답하는 경우
- 키나 토큰이 시스템 키체인 밖으로 나가거나 계정·리더보드 토큰이 노출되는 경우
- 이메일 계정: 계정 탈취, 제거한 기기가 계속 계정에 접근하는 경우, 다른 계정의 비공개 정보가 보이는 경우, 공개를 취소한 계정이 리더보드에 계속 보이는 경우, 중복 입금
- 친구와 방문: 신청을 수락하지 않았는데 친구가 되는 경우, 양쪽 문이 열리지 않았는데 캐릭터가 방문하는 경우, 방문자가 주인의 컴퓨터·파일·개인 대화에 접근하는 경우, 한 친구가 다른 친구와의 기록을 보는 경우
- Tokens로 정산하는 카드 대국: 양쪽 동의 없이 시작되는 경우, 남의 자리에서 패를 내는 경우, 끝나기 전에 상대의 패가 보이는 경우, 위조되거나 중복된 정산, 잔액이 음수인데 계속 놀 수 있는 경우
- 모니의 글 선택 단축키: 단축키를 누르지 않았는데 선택한 글을 읽는 경우, 선택 밖의 내용을 읽는 경우, 읽은 뒤 클립보드를 되돌리지 않는 경우
- 리더보드 인증이나 행 단위 권한(RLS)을 우회하는 경우
- 업데이트나 설치 파일을 안전하지 않게 처리하거나, 공식 다운로드와 체크섬이 변조되는 경우

본인 계정과 테스트 데이터만 사용하고, 문제가 입증되면 거기서 멈춰 주세요.

### 대개 범위 밖

UI·레이아웃 버그, 기능 제안, 공개된 정의로 설명되는 토큰 수 차이, Apple이나 Microsoft 서명이 없다는 경고, 운영체제 계정을 이미 완전히 장악해야 하는 문제, 실제 영향이 없는 스캐너 결과, 사회공학. 다만 사용자에게 실제 위험이 드러나면 처리할 수 있습니다.

공개하기 전에 수정할 시간을 충분히 주세요. 이름을 어떻게 밝히고 싶은지, 또는 익명을 원하는지도 알려 주세요.
