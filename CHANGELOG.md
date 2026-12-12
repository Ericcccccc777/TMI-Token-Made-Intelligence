# TMI v0.1.5 · 公开测试版 · Public beta

## 中文

- **邮箱账号。** 可以用邮箱注册、登录 TMI 账号，换台电脑也能接着用。验证码邮件由 TMI（support@tokenforest.com.au）发出，这台电脑给同一个邮箱每小时最多发 2 次。登录后同步总量、余额、小屋和每位角色的成长；打开「记住聊过的事」时，每位角色还会同步最多 8 条精选笔记摘要，聊天原文留在本机。账号默认不上榜，加入排行榜要另外确认；在「设置 → 账号与榜单」里可以退出或删除账号。
- **两台电脑。** 一个账号可以同时登录两台电脑，Mac 和 Windows 都行；在「账号与榜单」里可以给设备改名、移除或退出登录。同一台电脑上换邮箱账号时，聊天、记忆、墨尼记录和小屋各自分开保存。永久删除账号要重新验证邮箱，再撕开纸封确认。
- **排行榜。** 排行榜改为按账号计：登录、设好昵称并选择「加入排行榜」后才会上榜，一个账号的几台电脑合并成一个名次，可以选一位角色当榜单主角、展示她的 ∞ 阶段。以前用游客身份上过榜的记录照旧显示，登录后会并进账号。没登录也能浏览排行榜。
- **赠款。** 官方赠送的代币只发给登录的账号，登录后自动到账，在小屋余额明细里单独显示；游客不发赠款。赠款只增加可用余额，排行榜只统计实际用量。
- **成长与零花钱。** 三位角色各有九个成长阶段，从「初见」到「无垠」，第六阶「星轨」起有新的光效。在「成长」里点阶段名，能看到升阶条件和当前进度；第 3 阶起的念头和里程碑、第 4 阶起的阅读笔记，要在设置里打开「她自己的时间」才会产生。登录后可以给角色零花钱：每笔 10 万 token，每位每天最多三笔，会增加一点亲密度，她们会用自己的存款买喜欢的东西。零花钱只扣可用余额，不影响排行榜。
- **墨尼画室。** 说一句、点画笔或从菜单打开，用本机 Codex 和你自己的 ChatGPT 额度生成、修改图片。最多加三张参考图；可以整张修改，也可以圈出一块只改局部，选区外保持原样。最多留八个版本，能比较、从旧版接着改，画图时文字问答照常进行。
- **墨尼待办。** 墨尼头像外圈新增待办进度环，每张清单最多 36 项，可以逐项勾选。墨尼会把待办清单存在本机，删除前一直保留。问到待办时，清单会随这一问交给你选的 Claude 或 Codex，它可以照你说的改，改动显示在回答里，关掉 TMI 前可以撤销。墨尼的授权说明为此更新了，同意过旧版的人下次用墨尼时会再确认一次。
- **导出与结果卡。** 墨尼的回答可以导出：图片存成 PNG、JPEG 或 PDF，表格存成 Excel 或 CSV，日历事件选好时长后导出。算术、百分比和汇率直接给出结果卡；天气支持逐小时和逐日预报，以及雷暴、大风、暴雨等提醒，澳洲城市附气象局链接。
- **Claude Code 提醒。** Claude 停下来等你批准或回答时，她头顶会提醒你。这要在 Claude Code 的设置里加一条通知钩子（macOS、Linux），App 先用一张卡问你一次，点「加上」才加；以后在设置 → 通用 →「Claude Code 提醒」里能移除或加上。0.1.4 里关掉过的不会被悄悄加回去。装了 `claude` 命令行时，双击气泡里的 Claude 额度由 App 用你的命令行读，每次约 600 token：你双击气泡时读；回答过这张卡（「加上」「不用」都算）以后，平时也会在后台读。Windows 上不弹这张卡，0.1.4 里钩子本来就开着的也不弹，这两种情况只在你双击气泡时读。「5 小时额度」「每周额度」都不勾就不读。
- **更多提醒和小账单。** Claude Code 写好计划、Codex 停下来问你或等你批准时，她也会提醒你。双击她会弹出一张小账单，列出新增用量，Claude 和 Codex 的额度画成检票券。
- **找到 Codex。** 能自动找到 ChatGPT 或 Codex 桌面版自带的 Codex，Windows 商店版和 macOS 的应用程序目录都认。所选型号用不了时，会自动换同一家的其他型号再试，最多四次；登录或连接失败时，墨尼保留草稿和截图。
- **试衣间和换装。** 换衣服时，她们会起身走进试衣间，关门换好再回座位，几位可以同时换。每天按电脑时间 21:00 换睡衣、07:00 换回工作日或周末的衣服，睡眠唤醒、跨日和改时间后会自动校准。写字、敲键盘、吃饭的手部动作更顺，衣袖和鞋尖也更好点中。
- **小动效。** 勾选、盖章、复制、撕纸这些操作加上了手绘漫画风格的小动效；系统设置了减少动态效果时不播放。
- **Windows。** 她会保持在任务栏和其他窗口前面，不抢焦点；有全屏程序时自动让开。
- **小屋。** 大肥鱼不再住进小屋，斗地主、四川麻将和小游戏照样请她。小屋保留小公寓和大一居两档；换电脑时会提示恢复已买的房子，游戏说明和提示也改得更清楚了。
- **设置。** 设置的「她们」页会随窗口宽度调整角色卡片和绘画缩略图。即使当天有五张画，也能完整看到右侧的模型选项和开关。
- **隐私与网络。** 登录账号后，用量、余额、小屋和角色成长会同步到新加坡的服务器，验证码邮件经 Resend 发出；打开「记住聊过的事」时，每位角色还会同步最多 8 条筛过的笔记摘要，退出登录的设备不再分享。Claude Code 通知钩子要你在卡片上点「加上」才会加。看过这张卡后，装了 `claude` 命令行时 App 会偶尔用最省的型号读一次你的 Claude 额度，在「用量气泡」设置里把「5 小时额度」「每周额度」都取消勾选就不读。问到待办时，墨尼会把清单交给你选的模型；墨尼的授权说明因此更新，同意过旧版的人会再确认一次。详情见[隐私说明](https://www.tokenforest.com.au/tmi/zh/privacy/)。

## English

- **Email account.** You can sign up and sign in to a TMI account by email and pick up where you left off on another computer. Verification emails come from TMI (support@tokenforest.com.au), and this computer sends at most 2 an hour to the same address. Signing in syncs totals, balance, homes and each companion's growth; with Remember our chats on, up to eight selected note summaries per companion sync too, while raw chats stay on this computer. Accounts stay off the leaderboard until you confirm joining, and you can sign out or delete the account under Settings → Account & rank.
- **Two computers.** One account can be signed in on two computers at once, Mac or Windows. Rename, remove or sign out devices under Account & rank. Switching email accounts on one computer keeps chats, memories, Moni history and the house separate. Permanently deleting an account takes a new email code and tearing open a paper seal.
- **Leaderboard.** The leaderboard now counts accounts. Sign in, set a display name and choose Join the leaderboard to appear; all of an account's computers share one rank, and you can show one companion with her ∞ stage. Entries from earlier guest versions still show and move into your account when you sign in. Anyone can browse the leaderboard.
- **Gifted tokens.** Gifted tokens go to signed-in accounts only and arrive automatically, listed separately in the house balance. Guests don't receive gifts. Gifts only add to what you can spend; your rank counts actual usage.
- **Growth and pocket money.** Each companion grows through nine stages, from First Light to Infinity, with new effects from Orbit (stage 6) on. Tap a stage name in Growth to see what it needs and how far along you are; thoughts and milestones from stage 3 and reading notes from stage 4 only appear with Her own time turned on in Settings. Signed in, you can give each companion Pocket money: 100,000 tokens at a time, up to three a day each. It adds a little affinity, and she spends her own savings on things she likes. It only comes out of your spendable balance, not your rank.
- **Moni Studio.** Moni gets a studio. Open it by asking, with the brush button or from the menu, and generate or edit images with your local Codex and your own ChatGPT quota. Add up to three reference images, then edit the whole picture or only a lassoed area, leaving the rest as it was. Up to eight versions are kept to compare or continue from, and text questions keep working while it draws.
- **Moni checklists.** Moni's avatar now has a ring that tracks checklists of up to 36 items, ticked off one by one. Moni keeps your checklists on this computer until you delete them. When you ask about them, the lists go with that question to the Claude or Codex you picked, which can change them as you ask; changes show in the answer and can be undone until you quit TMI. Moni's consent notice was updated for this, so if you agreed to the earlier one you'll be asked to confirm again the next time you use Moni.
- **Exports and result cards.** Moni can export answers: images as PNG, JPEG or PDF, tables as Excel or CSV, and calendar events with a duration you choose. Arithmetic, percentages and exchange rates come back as result cards. Weather adds hourly and daily forecasts with alerts for thunderstorms, strong wind, heavy rain and more, plus Bureau of Meteorology links for Australian cities.
- **Claude Code reminders.** She lets you know when Claude stops to wait for your approval or an answer. This needs a notification hook in Claude Code's settings (macOS and Linux), so the app asks you once on a card and adds it only if you press Add; you can remove or add it later under Settings → General → Claude Code reminders. If you turned it off in 0.1.4, it is not quietly added back. With the `claude` CLI installed, the app reads your Claude limits for the double-click bubble through your CLI, about 600 tokens each time: when you double-click, and in the background once you have answered that card (Add and No thanks both count). On Windows, and if your hook was already on from 0.1.4, there is no card, so the limits are read only when you double-click. Untick both “5-hour quota” and “Weekly quota” to stop it.
- **More reminders and a receipt.** She also lets you know when Claude Code has a plan ready, or when Codex stops to ask you something or to wait for approval. Double-click her for a small receipt of new usage, with Claude and Codex quotas drawn as punched tickets.
- **Finding Codex.** TMI finds the Codex bundled with the ChatGPT or Codex desktop app, including Microsoft Store installs and macOS Applications folders. If the chosen model is refused, it tries other models from the same provider, up to four attempts. Moni keeps your draft and screenshot when sign-in or the connection fails.
- **Fitting room and outfits.** To change clothes, they stand up, step into a fitting room, change behind the door and return to their seats, several at once if needed. At 21:00 local time they change into pyjamas and at 07:00 back into weekday or weekend clothes, re-checking after sleep, a new day or a clock change. Writing, typing and eating look smoother, and sleeves and shoe tips are easier to click.
- **Small effects.** Checking items, stamping, copying, tearing and similar actions get small hand-drawn comic effects. They're skipped when your system is set to reduce motion.
- **Windows.** She stays in front of the taskbar and other windows without taking focus, and steps aside for full-screen programs.
- **The house.** BlueGiantFish no longer lives in the house, but she still joins Dou Dizhu, Sichuan mahjong and the mini games. The house keeps the Studio and One-bedroom apartment; on a new computer it offers to restore homes you've bought, and game rules and hints are clearer.
- **Settings.** In Settings → Cast, character cards and drawing thumbnails adapt to the window width, keeping model options and switches in view even on days with five drawings.
- **Privacy and network.** When you sign in, usage, balance, homes and companion growth sync to a server in Singapore, and verification emails are sent through Resend. With Remember our chats on, each companion also syncs up to eight filtered note summaries; a signed-out device stops sharing them. The Claude Code notification hook is added only after you press Add on a card. After that card, if the `claude` CLI is installed, the app occasionally reads your Claude quota with the cheapest model; untick both 5-hour quota and Weekly quota in the Usage bubble settings to stop it. When you ask about checklists, Moni sends them to the model you chose, so its consent text changed and earlier users confirm it once more. See the [Privacy Notice](https://www.tokenforest.com.au/tmi/en/privacy/) for details.

## 日本語

- **メールアカウント。** メールで TMI アカウントに登録・ログインでき、別のパソコンでも続きから使えます。確認メールは TMI（support@tokenforest.com.au）から届き、このパソコンから同じアドレスに送れるのは 1 時間に 2 回までです。ログインすると合計、残高、家、仲間の成長を同期します。「会話を覚える」がオンのときは、キャラごとに選んだメモの要約も最大 8 件同期し、会話の原文はこのパソコンに残ります。アカウントは最初はランキングに載らず、参加するには別に確認が必要です。「設定 → アカウント・順位」でログアウトやアカウント削除ができます。
- **2 台のパソコン。** 1 つのアカウントで 2 台のパソコンに同時にログインできます。Mac でも Windows でも使えます。「アカウント・順位」で端末の名前の変更、削除、ログアウトができます。同じパソコンで別のメールアカウントに切り替えると、チャット、記憶、モニの履歴、おうちは別々に保存されます。アカウントを完全に削除するには、メールで確認し直してから紙の封を破ります。
- **ランキング。** ランキングはアカウント単位になりました。ログインして表示名を決め、「ランキングに参加」を選ぶと載ります。同じアカウントのパソコンはまとめて 1 つの順位になり、キャラを 1 人選んで ∞ の段階を表示できます。以前ゲストとして載った記録はそのまま表示され、ログインするとアカウントにまとめられます。ログインしなくてもランキングは見られます。
- **ギフト。** 公式のギフトトークンはログインしたアカウントにだけ自動で入金され、家の残高明細に別に表示されます。ゲストには配りません。ギフトは使える残高を増やすだけで、ランキングは実際の使用量だけを数えます。
- **成長とおこづかい。** 3 人のキャラはそれぞれ「出会い」から「無限」まで 9 つの段階で成長し、6 段目の「星の軌道」から新しい光の効果が加わります。「成長」で段階名をタップすると、条件と今の進み具合が見られます。3 段目からの考えごとや節目、4 段目からの読書メモは、設定で「自由時間」をオンにしたときだけ生まれます。ログインすると、キャラに「おこづかい」をあげられます。1 回 10 万トークン、1 人につき 1 日 3 回までです。親密度が少し上がり、キャラは自分の貯金で好きなものを買います。使える残高から引かれるだけで、ランキングには影響しません。
- **モニのアトリエ。** モニにアトリエが加わりました。話しかける、筆ボタン、メニューのどれからでも開け、ローカルの Codex とご自身の ChatGPT の利用枠で画像を作ったり直したりします。参考画像は 3 枚までです。画像全体を直すことも、囲んだ部分だけを直すこともでき、囲んだ外はそのまま残ります。版は 8 つまで残り、比べたり前の版から続けたりできます。描いている間もテキストの質問はそのまま使えます。
- **モニのやること。** モニのアイコンの周りに、やることの進み具合を示す輪が付きました。1 つのリストは 36 項目まで、1 つずつチェックできます。モニはやることリストをこのパソコンに保存し、削除するまで残します。やることについて質問すると、リストもその質問と一緒に選んだ Claude または Codex に渡り、指示どおりに変更できます。変更は回答に表示され、TMI を終了するまで元に戻せます。これに合わせてモニの説明を更新したため、以前の説明に同意していても、次にモニを使うときにもう一度確認します。
- **書き出しと結果カード。** モニの回答を書き出せます。画像は PNG・JPEG・PDF、表は Excel・CSV で保存でき、予定は長さを選んでカレンダー用に書き出せます。計算、パーセント、為替は結果カードで表示します。天気は時間ごと・日ごとの予報と、雷雨、強風、大雨などの注意に対応し、オーストラリアの都市には気象局のリンクが付きます。
- **Claude Code の通知。** Claude が承認や回答を待って止まると、頭の上でお知らせします。そのために Claude Code の設定に通知フックを追加します（macOS・Linux）。追加する前に一度カードで確認し、「追加する」を押したときだけ追加します。あとから「設定 → 一般 → Claude Code の通知」で削除・追加できます。0.1.4 でオフにした場合、勝手に戻ることはありません。`claude` コマンドラインがあると、ダブルクリックの吹き出しに出す Claude の利用枠をアプリがコマンドラインで読み取ります（1 回あたり約 600 トークン）。ダブルクリックしたときに読み取り、カードに答えた後（「追加する」「追加しない」のどちらでも）はバックグラウンドでも読み取ります。Windows と、0.1.4 でフックがオンのままだった場合はカードが出ないため、ダブルクリックしたときだけ読み取ります。「5 時間の利用枠」「週の利用枠」のチェックを両方外すと読み取りません。
- **ほかの通知と明細。** Claude Code が計画をまとめたときや、Codex が質問や承認待ちで止まったときもお知らせします。ダブルクリックすると増えた使用量の小さな明細が開き、Claude と Codex の利用枠は改札ばさみの入った切符の形で表示されます。
- **Codex の検出。** ChatGPT や Codex のデスクトップ版に入っている Codex を自動で見つけます。Windows のストア版や macOS のアプリケーションフォルダーにも対応しています。選んだモデルが使えないときは、同じ提供元の別のモデルで最大 4 回まで試します。ログインや接続に失敗しても、モニは下書きとスクリーンショットを残します。
- **試着室と着替え。** 着替えるときは立ち上がって試着室に入り、扉を閉めて着替えてから席に戻ります。何人か同時でも大丈夫です。パソコンの時刻で 21:00 にパジャマ、07:00 に平日または週末の服に着替え、スリープからの復帰や日付の変わり目、時刻の変更のあとも合わせ直します。書く、タイピング、食事の手の動きが滑らかになり、袖や靴先もクリックしやすくなりました。
- **小さな動き。** チェック、スタンプ、コピー、紙を破る操作などに、手描きマンガ風の小さな動きが付きました。システムで動きを減らす設定にしているときは再生しません。
- **Windows。** フォーカスを奪わずにタスクバーやほかのウィンドウより手前に表示され、全画面のアプリがあるときは自動でよけます。
- **おうち。** 青いおデブ魚はおうちに住まなくなりましたが、闘地主、四川麻雀、ミニゲームには今までどおり参加します。おうちは「小さなおうち」と「広い1LDK」の 2 つです。新しいパソコンでは買ったおうちの復元を案内し、ゲームの説明やヒントも分かりやすくしました。
- **設定。** 設定の「キャラ」では、カードと絵のサムネイルがウィンドウ幅に合わせて調整されます。絵が5枚ある日も右側のモデル設定やスイッチが見切れません。
- **プライバシーと通信。** ログインすると、使用量、残高、おうち、キャラの成長がシンガポールのサーバーに同期され、確認メールは Resend から送られます。「会話を覚える」をオンにすると、キャラごとに選別したメモの要約も最大 8 件同期し、ログアウトした端末は共有をやめます。Claude Code の通知フックは、カードで「追加する」を押したときだけ追加します。カードを見たあと、`claude` コマンドラインがあれば、アプリはときどき一番安いモデルで Claude の利用枠を読み込みます。「使用量の吹き出し」の設定で「5 時間の利用枠」「週の利用枠」の両方のチェックを外すと読み込みません。やることについて質問すると、モニはリストを選んだモデルに渡します。そのためモニの同意文が変わり、以前同意した方にももう一度確認をお願いします。詳しくは[プライバシーに関する説明](https://www.tokenforest.com.au/tmi/en/privacy/)をご覧ください。

## 한국어

- **이메일 계정.** 이메일로 TMI 계정에 가입하고 로그인하면 다른 컴퓨터에서도 이어서 쓸 수 있어요. 인증 메일은 TMI(support@tokenforest.com.au)에서 보내고, 이 컴퓨터에서 같은 주소로는 한 시간에 2번까지 보낼 수 있어요. 로그인하면 총량, 잔액, 집, 캐릭터별 성장을 동기화해요. ‘대화 기억하기’를 켜 두면 캐릭터마다 고른 메모 요약도 최대 8개까지 동기화하고, 대화 원문은 이 컴퓨터에 남아요. 계정은 처음엔 순위표에 오르지 않고, 참여하려면 따로 확인해야 해요. 설정 → 계정과 순위에서 로그아웃하거나 계정을 삭제할 수 있어요.
- **컴퓨터 두 대.** 계정 하나로 컴퓨터 두 대에 동시에 로그인할 수 있어요. Mac과 Windows 모두 돼요. ‘계정과 순위’에서 기기 이름을 바꾸거나 제거하고 로그아웃할 수 있어요. 한 컴퓨터에서 다른 이메일 계정으로 바꾸면 채팅, 기억, 모니 기록, 집이 따로 저장돼요. 계정을 영구 삭제하려면 이메일을 다시 인증한 뒤 종이 봉인을 뜯어요.
- **리더보드.** 리더보드가 계정 단위로 바뀌었어요. 로그인해서 이름을 정하고 ‘리더보드 참여’를 고르면 올라가요. 한 계정의 여러 컴퓨터는 하나의 순위로 합쳐지고, 캐릭터 한 명을 골라 ∞ 단계를 보여 줄 수 있어요. 예전에 게스트로 오른 기록은 그대로 표시되고, 로그인하면 계정으로 합쳐져요. 로그인하지 않아도 리더보드는 볼 수 있어요.
- **선물 토큰.** 공식 선물 토큰은 로그인한 계정에만 자동으로 들어오고, 집 잔액 내역에 따로 표시돼요. 게스트에게는 주지 않아요. 선물은 쓸 수 있는 잔액만 늘리고, 순위에는 실제 사용량만 반영돼요.
- **성장과 용돈.** 세 캐릭터는 각자 ‘첫 만남’부터 ‘무한’까지 아홉 단계로 성장하고, 6단계 ‘별의 궤도’부터 새로운 빛 효과가 생겨요. ‘성장’에서 단계 이름을 누르면 조건과 지금 진행 상황을 볼 수 있어요. 3단계부터의 생각과 이정표, 4단계부터의 독서 노트는 설정에서 ‘그녀만의 시간’을 켜야 생겨요. 로그인하면 캐릭터에게 ‘용돈’을 줄 수 있어요. 한 번에 10만 토큰, 한 명당 하루 세 번까지예요. 친밀도가 조금 오르고, 캐릭터는 자기 저금으로 좋아하는 물건을 사요. 쓸 수 있는 잔액에서만 빠지고 리더보드에는 영향이 없어요.
- **모니 스튜디오.** 모니에 스튜디오가 생겼어요. 말로 부탁하거나 붓 버튼, 메뉴에서 열고, 이 기기의 Codex와 내 ChatGPT 사용량으로 그림을 만들거나 고쳐요. 참고 이미지는 세 장까지 넣을 수 있어요. 그림 전체를 고칠 수도, 둘러싼 부분만 고칠 수도 있고, 나머지는 그대로 남아요. 버전은 여덟 개까지 남아 비교하거나 예전 버전에서 이어서 고칠 수 있고, 그리는 동안에도 글로 묻는 건 계속돼요.
- **모니 할 일.** 모니 아이콘 둘레에 할 일 진행을 보여 주는 고리가 생겼어요. 목록 하나에 36개까지 넣고 하나씩 체크할 수 있어요. 모니가 할 일 목록을 이 컴퓨터에 저장하고, 지울 때까지 보관해요. 할 일에 대해 물으면 목록도 그 질문과 함께 고른 Claude나 Codex에 보내고, 요청한 대로 고칠 수 있어요. 바뀐 내용은 답변에 표시되고 TMI를 닫기 전까지 되돌릴 수 있어요. 이에 맞춰 모니 안내를 고쳤기 때문에, 이전 안내에 동의했더라도 다음에 모니를 쓸 때 한 번 더 확인해요.
- **내보내기와 결과 카드.** 모니 답변을 내보낼 수 있어요. 그림은 PNG·JPEG·PDF로, 표는 Excel·CSV로 저장하고, 일정은 길이를 골라 캘린더용으로 내보내요. 계산, 퍼센트, 환율은 결과 카드로 바로 보여 줘요. 날씨는 시간별·일별 예보와 뇌우, 강풍, 폭우 같은 알림을 지원하고, 호주 도시는 기상청 링크가 붙어요.
- **Claude Code 알림.** Claude가 승인이나 답을 기다리며 멈추면 머리 위에 알려 줘요. 이를 위해 Claude Code 설정에 알림 훅을 추가하는데(macOS·Linux), 앱이 먼저 카드로 한 번 물어보고 ‘추가하기’를 눌렀을 때만 추가해요. 나중에 설정 → 일반 → Claude Code 알림에서 제거하거나 추가할 수 있어요. 0.1.4에서 꺼 두었다면 몰래 다시 추가하지 않아요. `claude` 명령줄이 설치돼 있으면 더블클릭 말풍선의 Claude 한도를 앱이 명령줄로 읽어요(한 번에 약 600토큰). 더블클릭할 때 읽고, 카드에 답한 뒤에는(‘추가하기’, ‘괜찮아요’ 모두) 백그라운드에서도 읽어요. Windows와 0.1.4에서 훅이 켜져 있던 경우에는 카드가 나오지 않아서 더블클릭할 때만 읽어요. ‘5시간 한도’와 ‘주간 한도’를 모두 끄면 읽지 않아요.
- **다른 알림과 영수증.** Claude Code가 계획을 다 쓰거나 Codex가 질문이나 승인을 기다리며 멈출 때도 알려 줘요. 더블클릭하면 새로 쓴 사용량을 적은 작은 영수증이 뜨고, Claude와 Codex 사용량은 개찰 구멍이 뚫린 표 모양으로 보여 줘요.
- **Codex 찾기.** ChatGPT나 Codex 데스크톱 앱에 들어 있는 Codex를 자동으로 찾아요. Windows 스토어 설치와 macOS 응용 프로그램 폴더도 알아봐요. 고른 모델을 쓸 수 없으면 같은 회사의 다른 모델로 최대 네 번까지 다시 시도해요. 로그인이나 연결에 실패해도 모니는 초안과 스크린샷을 남겨 둬요.
- **탈의실과 옷 갈아입기.** 옷을 갈아입을 때 일어나서 탈의실에 들어가 문을 닫고 갈아입은 뒤 자리로 돌아와요. 여럿이 동시에 갈아입을 수도 있어요. 컴퓨터 시간으로 21:00에 잠옷으로, 07:00에 평일이나 주말 옷으로 갈아입고, 잠자기에서 깨거나 날짜가 바뀌거나 시간을 바꾼 뒤에도 다시 맞춰요. 글쓰기, 타자, 식사 손동작이 더 부드러워졌고, 소매나 신발 끝도 더 잘 눌려요.
- **작은 효과.** 체크, 도장, 복사, 종이 찢기 같은 동작에 손그림 만화 느낌의 작은 효과가 붙었어요. 시스템에서 동작 줄이기를 켜 두면 재생하지 않아요.
- **Windows.** 포커스를 빼앗지 않고 작업 표시줄과 다른 창보다 앞에 있고, 전체 화면 프로그램이 있으면 알아서 비켜 줘요.
- **집.** 파란 뚱보 물고기는 이제 집에 살지 않지만, 더우디주, 쓰촨 마작, 미니게임에는 그대로 함께해요. 집은 ‘작은 아파트’와 ‘침실 하나인 아파트’ 두 가지예요. 새 컴퓨터에서는 산 집을 되찾도록 안내하고, 게임 설명과 힌트도 더 알기 쉽게 바꿨어요.
- **설정.** 설정의 ‘캐릭터’ 탭에서 카드와 그림 미리보기가 창 너비에 맞춰져요. 그림이 다섯 장인 날에도 오른쪽 모델 옵션과 스위치가 모두 보여요.
- **개인정보와 네트워크.** 로그인하면 사용량, 잔액, 집, 캐릭터 성장이 싱가포르 서버에 동기화되고, 인증 메일은 Resend로 보내요. ‘대화 기억하기’를 켜면 캐릭터마다 걸러 낸 메모 요약도 최대 8개까지 동기화하고, 로그아웃한 기기는 공유를 멈춰요. Claude Code 알림 훅은 카드에서 ‘추가하기’를 눌렀을 때만 추가해요. 카드를 본 뒤 `claude` 명령줄이 설치돼 있으면, 앱이 가끔 가장 저렴한 모델로 Claude 사용량을 읽어요. ‘사용량 말풍선’ 설정에서 ‘5시간 한도’와 ‘주간 한도’를 모두 끄면 읽지 않아요. 할 일에 대해 물으면 모니가 목록을 고른 모델에 보내요. 그래서 모니 동의 문구가 바뀌었고, 예전에 동의한 분도 한 번 더 확인해요. 자세한 내용은 [개인정보 안내](https://www.tokenforest.com.au/tmi/en/privacy/)를 봐 주세요.

## 安装与校验 · Installation

macOS 12 及以上用户选择 `TokenForest-macos.dmg`，支持 Apple 芯片和 Intel。Windows x64 用户完整解压 `TokenForest-windows.zip` 后运行 `TMI.exe`，并与 `_internal` 文件夹放在一起。已开启自动检查更新的 0.1.4 用户会在下次检查时收到提示，也可以手动检查更新。公开测试包沿用 macOS ad-hoc 签名与 Windows 无 Authenticode 签名，系统可能提示发布者未经验证。TMI 的自动更新另行校验签名和哈希。

On macOS 12 or later, use the universal DMG. On Windows x64, extract the whole ZIP and keep TMI.exe beside _internal. Version 0.1.4 with automatic update checks on will offer this update at its next check, or you can check manually. This public beta uses ad-hoc signing on macOS and an unsigned Windows executable. The OS may show a publisher warning. The in-app updater verifies the signed manifest and package hashes.

---

# TMI v0.1.4 · 公开测试版 · Public beta

## 中文

- **首次使用与升级。** 首次安装会检查本机已登录的模型，升级用户也会看到一次引导。墨尼和聊天遇到连接问题时，可以直接打开设置。
- **墨尼。** 墨尼可查询带日期的天气并显示数据卡。
- **小屋余额。** 小屋自动合并外部 CLI 用量与 TMI 内已有的模型用量，购房页可查看明细。
- **排行榜。** 经新版引导同意、加入新版排行榜后，外部 AI、角色聊天和墨尼的用量一起计分；小屋收入、支出与余额会私密同步。

## English

- **First launch and upgrades.** First launch checks local model connections. Existing users see the guide once after upgrading. Moni and chat offer setup where a connection fails.
- **Moni.** Moni can show dated forecasts and data cards.
- **House credit.** House credit includes existing in-app model receipts, with a breakdown at purchase time.
- **Leaderboard.** After you agree in the new guide and join the updated leaderboard, usage from external AI tools, companion chat and Moni counts together, and house earnings, spending and balance sync privately.

## 日本語

- **初回起動と更新。** 初回起動時にローカルのモデル接続を確認します。更新時にも一度だけ案内が表示されます。モニやチャットの接続エラーから設定を開けます。
- **モニ。** モニは日付付きの天気予報とデータカードに対応しました。
- **おうちの残高。** おうちの残高にはアプリ内の過去の使用量も反映され、購入画面で内訳を確認できます。
- **ランキング。** 新しいランキングでは3種類の利用を合算し、おうちの収支と残高も非公開で同期します。

## 한국어

- **첫 실행과 업데이트.** 처음 실행하면 기기의 모델 연결을 확인해요. 기존 사용자는 업데이트 후 안내를 한 번 봐요. 모니나 채팅에서 연결 오류가 나면 그 자리에서 설정을 열 수 있어요.
- **모니.** 모니는 날짜별 예보와 데이터 카드를 표시해요.
- **집 잔액.** 집 잔액에 기존 앱 내 모델 사용량도 반영되며 구매 화면에서 내역을 확인할 수 있어요.
- **리더보드.** 새 리더보드에 참여하면 세 사용량을 합산하고 집의 수입·지출·잔액을 비공개로 동기화해요.

## 安装与校验 · Installation

macOS 12 及以上用户选择 `TokenForest-macos.dmg`，支持 Apple 芯片和 Intel。Windows x64 用户完整解压 `TokenForest-windows.zip` 后运行 `TMI.exe`，并与 `_internal` 文件夹放在一起。公开测试包沿用 macOS ad-hoc 签名与 Windows 无 Authenticode 签名，系统可能提示发布者未经验证。TMI 的自动更新另行校验签名和哈希。

On macOS 12 or later, use the universal DMG. On Windows x64, extract the whole ZIP and keep TMI.exe beside _internal. This public beta uses ad-hoc signing on macOS and an unsigned Windows executable. The OS may show a publisher warning. The in-app updater verifies the signed manifest and package hashes.

---

# TMI v0.1.3 · 公开测试版 · Public beta

## 中文

- **四川麻将。** 大一居的「血战到底」改为六番封顶，新增门清、天胡、地胡、断幺九、全带幺九、将对和末张加番。四面牌墙轮流发牌，三位牌友各有六种漫画反应。牌声与语音可单独开关。座位显示实时积分，终局亮出四手牌，点「计分明细」可查番型和每笔收付。
- **麻将和斗地主。** 三位牌友各有打法。cLAudE 敢开杠，CodeX 看活张、会防点炮，大肥鱼偏爱七对。斗地主可以把鼠标停在对手名字上看风格，结算漫画可展开加倍和得分明细。
- **小屋和语言。** 小公寓和大一居的菜单、游戏和字幕跟随中、英、日、韩四种界面语言。对局或观影结束后再切换。修复读取部分 M4A 歌曲信息时卡住的问题。
- **桌面伙伴与墨尼。** 工作日、周末和夜间服装补上起身、落座、走路、写字和递接物品的动作。从鞋尖拖动、多人点选与屏幕底边的右键响应更准确。macOS 切换全屏空间后墨尼会恢复悬停反馈。Claude Code 或 Codex 需要重新登录时，墨尼会给出相应命令。屏幕权限重试后，墨尼会在原显示器继续圈选。
- **成长与画画。** 在「成长 → 目标 → 研究手记」按记录回看八个研究阶段。cLAudE 有寓言书，CodeX 有赛博手记，大肥鱼有蓝印花布。画画会轮换题材、视角与画法，参考自己近两周的画记，减少重复。
- **Windows。** 桌宠和小屋同时调用模型时，用量账本可完整记录每笔调用。英文设置页的六个页签也能完整显示。
- **安装与更新。** 安装版右键菜单收起了开发用的「演示」。小屋、麻将、成长和记忆环随包提供编译后的离线资源，保留已有记忆、购房记录和积分。v0.1.1 或 v0.1.2 可从「设置 → 关于」更新。

## English

- **Sichuan Mahjong.** The one-bedroom table now scores up to six fan. Closed hands, opening wins, terminal patterns, 2–5–8 pongs and last-tile wins have their own scoring. Watch tiles move from the four walls to the racks, see six illustrated reactions per companion, and toggle tile sounds and voices separately. All four hands are revealed at the end. Select the score breakdown to trace each payment.
- **Mahjong and Dou Dizhu.** cLAudE takes kong opportunities, CodeX weighs live tiles and late-game risk, and BlueGiantFish often aims for seven pairs. In Dou Dizhu, hover over a name to see the opponent’s style and open the comic result panel to inspect doubles and points.
- **At home.** Both apartments follow the app’s Chinese, English, Japanese or Korean language setting for menus, games and subtitles. A match or film can finish before the language changes. Fixed a stall when reading tags in some M4A music files.
- **On the desktop.** Weekday, weekend and night outfits gain transitions for standing, sitting, walking, writing and passing objects. Dragging from a shoe and right-clicking a companion near the Dock or taskbar are more reliable. Moni recovers hover feedback after switching macOS Spaces and shows the login command when Claude Code or Codex needs it. Moni can retry a selection on the original display after a screen permission prompt.
- **Growth and art.** Revisit eight research stages in each companion’s illustrated journal, from cLAudE’s book of fables to CodeX’s circuit journal and BlueGiantFish’s indigo cloth. Daily artwork rotates subjects, viewpoints and media, taking the last two weeks of drawings into account.
- **Windows.** Model calls from the desktop and the home now record their usage reliably when they run at the same time. All six English settings tabs fit in the window.
- **Distribution.** The installer omits the developer Demo menu. The home, table, Growth and memory ring use compiled offline resources. Purchases, memories and scores carry forward. Update from v0.1.1 or v0.1.2 in Settings → About.

## 日本語

- **四川麻雀。** 大きいワンベッドルームの卓は六翻が上限です。門清・天胡・地胡・全帯么九・将対・最後の牌などの役に対応しました。四面の牌山から配牌し、3人がそれぞれ6種類の表情を見せます。牌音と音声は個別に切り替えられます。終局時に全員の手牌を開き、精算の内訳で役と点の受け渡しを確認できます。
- **対戦相手と部屋。** 麻雀と闘地主では3人の打ち方が異なります。闘地主は相手の名前にポインターを置くと傾向が分かり、結果画面で倍付けの内訳も見られます。2つの部屋のメニュー、ゲーム、字幕は中国語、英語、日本語、韓国語に対応しました。一部の M4A の曲情報を読む際に止まる問題も修正しました。
- **デスクトップとモニ。** 3種類の衣装で立ち座りや歩行、筆記、物の受け渡しが滑らかになりました。足元からのドラッグや右クリックの判定を改善しました。macOS のフルスクリーンから戻るとモニのホバー表示が復帰します。CLI の再ログインが必要なときはコマンドを表示します。画面の権限を再確認した後も、元のディスプレイで範囲選択を続けられます。
- **成長と絵。** 寓話の本、サイバー手帳、藍染めの布を開いて、各キャラクターの研究を8段階で振り返れます。日々の絵は最近2週間の記録を参考に、主題や構図、画材を変えます。
- **Windows。** デスクトップと部屋で同時にモデルを使った場合も、各呼び出しの使用量が記録されます。英語設定の6つのタブがすべて収まるようになりました。
- **配布版。** 右クリックの開発用デモを整理し、部屋・麻雀・成長・記憶リングをコンパイル済みのオフライン素材で配布します。購入履歴、記憶、点数を引き継ぎます。v0.1.1 と v0.1.2 は「設定 → 情報」から更新できます。

## 한국어

- **쓰촨 마작.** 넓은 원베드룸의 마작판에서 최대 6판까지 계산합니다. 멘젠, 천화, 지화, 2·5·8 또이또이, 마지막 패로 나는 경우 등을 반영합니다. 네 면의 패산에서 패가 돌고 세 친구가 각자 여섯 가지 표정을 보여 줍니다. 패 소리와 음성을 따로 조절하고, 끝나면 네 사람의 손패와 점수가 누구에게서 누구에게 갔는지 확인할 수 있습니다.
- **카드 친구와 집.** 마작과 더우디주에서 세 친구가 서로 다른 전략을 씁니다. 더우디주 상대 이름에 마우스를 올리면 성향을 볼 수 있고, 결과 만화에서 배수와 점수 내역을 펼칠 수 있습니다. 두 집의 메뉴, 게임, 자막은 중국어·영어·일본어·한국어를 지원합니다. 일부 M4A 곡 정보를 읽다가 멈추는 문제를 고쳤습니다.
- **데스크톱과 모니.** 평일·주말·밤 의상에 일어서기, 앉기, 걷기, 글쓰기와 물건 건네기 동작을 더했습니다. 발끝에서 끌기와 화면 아래쪽 우클릭을 개선했습니다. macOS 전체 화면에서 돌아오면 모니가 다시 마우스에 반응하고, CLI 로그인이 필요할 때는 해당 명령을 알려 줍니다. 화면 권한을 다시 확인한 뒤에도 처음 선택한 모니터에서 영역을 지정할 수 있습니다.
- **성장과 그림.** 우화집, 회로 일지, 쪽빛 무늬 천에서 각 친구의 연구 과정을 여덟 단계로 되짚어 볼 수 있습니다. 그림을 그릴 때 최근 2주 기록을 참고해 소재, 시점과 화법을 바꿉니다.
- **Windows.** 데스크톱과 집에서 모델을 동시에 호출해도 각 호출의 사용량이 기록됩니다. 영어 설정의 탭 여섯 개가 한 창에 모두 표시됩니다.
- **설치판.** 우클릭 메뉴에서 개발용 데모를 정리했습니다. 집, 마작, 성장, 기억의 고리는 컴파일된 오프라인 리소스를 사용합니다. 기존 기억과 집, 점수가 이어집니다. v0.1.1 또는 v0.1.2는 설정 → 정보에서 업데이트할 수 있습니다.

## 安装与校验 · Installation

macOS 12 及以上下载 `TokenForest-macos.dmg`，支持 Apple 芯片和 Intel。Windows x64 请完整解压 `TokenForest-windows.zip`，在同一目录保留 `TMI.exe` 和 `_internal`。本公开测试版沿用 macOS ad-hoc 签名和 Windows 无 Authenticode 发布者签名的分发方式。手动下载可对照同一 Release 的 `SHA256SUMS`。App 内更新使用 TMI 的 Ed25519 签名清单。

For macOS 12 or later, choose the universal DMG. On Windows x64 extract the entire ZIP before opening TMI.exe. This public beta uses an ad-hoc macOS signature without Apple notarization and has no Windows Authenticode publisher signature. Compare manual downloads with SHA256SUMS. The in-app updater verifies the separate TMI Ed25519 signature.

---

# TMI v0.1.2 测试版 · Beta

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
