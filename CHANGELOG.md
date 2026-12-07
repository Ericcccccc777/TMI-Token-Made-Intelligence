# TMI v0.1.2 测试版 · Beta

> v0.1.2 为待发布的测试版。当前可下载的版本见 [Releases](https://github.com/Ericcccccc777/TMI-Token-Made-Intelligence/releases/latest)。
> v0.1.2 is a release candidate. The latest available downloads are on the [Releases page](https://github.com/Ericcccccc777/TMI-Token-Made-Intelligence/releases/latest).

## 中文

- **墨尼与首次使用。** 新安装默认在屏幕右上角显示墨尼。三步欢迎指引介绍桌面伙伴、圈选与提问。点墨尼可以直接问，也可以用系统快捷键圈选文字或图片。首次圈选会征求同意，检查附图、编辑问题后再发送给已登录的 Claude Code 或 Codex。既有用户的开关继续生效。
- **四川麻将「血战到底」。** 进入大一居的牌桌，可以选斗地主或四川麻将。四人开局，换三张、定缺，胡牌后其余人继续。可查每局四家的净分和累计积分。规则与积分记录在本机；牌桌里主动问 CodeX 时才会把问题和公开桌面动作交给模型。
- **桌面与小屋。** 伙伴新增沿屏幕底边走动、贴边和拖放动作，并随工作日、周末和夜间换装。小屋开放 54 ㎡ 小公寓和 120 ㎡ 大一居；斗地主补充角色表现，小屋音乐增加歌曲信息与歌词。
- **用量。** 数据面板识别 Codex 压缩归档并去重，改进项目、Git 工作树、模型和 Windows 长路径的归属。本 App 的 DeepSeek 调用量单独列出。
- **可选的当日线索。** 可以按角色选择是否参考前台应用活动或自己的 CLI 对话线索。功能在设置中开启。
- **平台适配。** Windows 支持墨尼快捷键、系统语音输入和中日韩欢迎页字体回退；macOS 使用系统听写。原有记忆、房屋购买记录和积分沿用。v0.1.1 可从「设置 → 关于」检查更新。

## English

- **Meet Moni.** New installations show Moni in the upper-right corner. The three-step welcome guide introduces the companion, screen selection and asking a question. Click to ask directly, or use the shortcut to select text or an image. Review the attachment before sending it to your signed-in Claude Code or Codex. Existing preferences are respected.
- **Sichuan Mahjong.** Choose Mahjong or Dou Dizhu at the table in the one-bedroom apartment. Four seats exchange three tiles, declare a missing suit and continue after a player wins. The scorebook keeps each seat’s net points per hand and running total on your computer. Only an explicit question to CodeX sends your message and recent public table actions to the model.
- **Desktop and home.** Companions walk along the screen edge, react to dragging and change outfits by weekday, weekend and night. The 54 m² studio and 120 m² one-bedroom are available. Card games gain character reactions, and the music player shows more track details and lyrics.
- **Usage and daily context.** The dashboard deduplicates compressed Codex archives, improves project and worktree attribution, and separates in-app DeepSeek usage. You can opt individual characters into foreground-app activity or your own CLI conversation context.
- **Platform support.** Windows gains native shortcut labels, speech typing and CJK font fallback. macOS uses system dictation. Memories, home purchases and scores carry over. Users on v0.1.1 can check for updates from Settings → About.

## 日本語

- 新規インストールでは、右上の墨尼から直接質問できます。初回の3ステップでデスクトップの仲間、画面の範囲選択、送信を案内します。添付画像を確認してから、ログイン済みの Claude Code または Codex に送信できます。
- 120 ㎡の住まいの卓で四川麻雀「血戦到底」を選べます。4人で3枚交換して欠ける色を決め、誰かが和了した後も残りの人が続けます。各局の4人の得点と累計は端末内に保存されます。
- 仲間の歩行、ドラッグ時の反応、曜日と時間帯による着替えを追加しました。利用状況画面で Codex の圧縮履歴を重複なく集計し、プロジェクトと作業ツリーの分類を改善しました。アプリの利用状況と CLI 会話の手がかりはキャラクターごとに選べます。
- Windows のショートカット、音声入力、初回画面のフォントを改善しました。v0.1.1 からは設定の「情報」で更新を確認できます。

## 한국어

- 처음 설치하면 오른쪽 위에 모니가 나타납니다. 세 단계 안내에서 데스크톱 동료, 화면 영역 선택, 질문 보내기를 살펴볼 수 있습니다. 첨부 이미지를 확인한 뒤 로그인된 Claude Code 또는 Codex로 보냅니다.
- 120㎡ 아파트의 테이블에서 쓰촨 마작을 선택할 수 있습니다. 네 명이 패 세 장을 교환하고 한 가지 무늬를 정리하며, 누군가 먼저 나도 나머지 사람이 계속합니다. 각 판의 네 자리 점수와 누계는 내 컴퓨터에 기록됩니다.
- 동료는 화면 아래쪽을 걷고 드래그에 반응하며 요일과 시간에 따라 옷을 바꿉니다. 사용량 화면은 압축된 Codex 기록을 중복 없이 계산하고 프로젝트와 작업 트리 구분을 개선했습니다. 앱 사용 활동과 본인의 CLI 대화 단서는 캐릭터별로 켤 수 있습니다.
- Windows의 단축키, 음성 입력, 첫 화면 글꼴을 개선했습니다. v0.1.1에서는 설정의 정보 화면에서 업데이트를 확인할 수 있습니다.

## 安装与校验 · Installation

macOS 12 及以上使用 `TokenForest-macos.dmg`。Windows x64 请完整解压 `TokenForest-windows.zip`，将 `TMI.exe` 与 `_internal` 保存在一起，再启动 TMI。校验和在同一 Release 的 `SHA256SUMS` 中。此测试版沿用既有的系统签名状态。macOS 包使用 ad-hoc 签名，未经过 Apple 公证。Windows 包没有 Authenticode 发布者签名。自动更新另用 TMI 的 Ed25519 签名校验安装包。

For macOS 12 or later, use the DMG. On Windows x64, extract the whole ZIP and keep TMI.exe beside its _internal folder. SHA256SUMS lists the download hashes. This beta uses ad-hoc signing on macOS and has no Apple notarization or Windows Authenticode publisher signature. The in-app updater verifies TMI’s separate Ed25519 signature.
