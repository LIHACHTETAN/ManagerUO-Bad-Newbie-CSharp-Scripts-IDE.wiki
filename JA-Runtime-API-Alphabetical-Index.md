[Українська](Runtime-API-Alphabetical-Index) · [Русский](RU-Runtime-API-Alphabetical-Index) · [English](EN-Runtime-API-Alphabetical-Index) · [Deutsch](DE-Runtime-API-Alphabetical-Index) · [Français](FR-Runtime-API-Alphabetical-Index) · [Italiano](IT-Runtime-API-Alphabetical-Index) · [Español](ES-Runtime-API-Alphabetical-Index) · [繁體中文](ZH-TW-Runtime-API-Alphabetical-Index) · [日本語](JA-Runtime-API-Alphabetical-Index) · [한국어](KO-Runtime-API-Alphabetical-Index)

# ゲーム API UO: アルファベット順インデックス

[ゲームクライアントのイベント](JA-CSharp-Events#uo-client-events)



[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

登録されているすべてのC#-名前は別のカードに表示されます。 C# 内の名前の大文字と小文字は重要です。署名と許容可能な値はカードに記載されています。

[UO コマンドの使いどころ](JA-API-When-to-Use)

<!-- UO-ALPHABET-NAV -->
<!-- UO-PURPOSE-SUMMARIES -->

[A](#uo-letter-a) · [B](#uo-letter-b) · [C](#uo-letter-c) · [D](#uo-letter-d) · [E](#uo-letter-e) · [F](#uo-letter-f) · [G](#uo-letter-g) · [H](#uo-letter-h) · [I](#uo-letter-i) · [J](#uo-letter-j) · [K](#uo-letter-k) · [L](#uo-letter-l) · [M](#uo-letter-m) · [N](#uo-letter-n) · [O](#uo-letter-o) · [P](#uo-letter-p) · [Q](#uo-letter-q) · [R](#uo-letter-r) · [S](#uo-letter-s) · [T](#uo-letter-t) · [U](#uo-letter-u) · [V](#uo-letter-v) · [W](#uo-letter-w) · [X](#uo-letter-x) · [Y](#uo-letter-y) · [Z](#uo-letter-z)

<a name="uo-letter-a"></a>

## A

- [UO.ActivateHandle](JA-UO-Topic-client-ui#uo-activatehandle) — Windows/SDL に現在のクライアント ウィンドウを最前面に表示するよう要求します。引数や結果はありません。これはウィンドウ コマンドであり、アイテム、スキル、ターゲット アプリケーションではありません。実際のフォーカスはウィンドウ システムによって異なります。
- [UO.AddChatUserIgnore](JA-UO-Topic-speech-chat#uo-addchatuserignore) — 送信者の名前をローカルのログ メッセージ フィルタリング リストに追加します。フィルターはこのクライアント上で動作し、サーバーにリクエストを送信しません。
- [UO.AddDir](JA-UO-Topic-movement#uo-adddir) — 値は、現在の実行時状態のリスト `AddDir` に追加されます。呼び出し自体はモーション パケットを渡さず、キャラクターを動かしません。また、このリストを読み取るための文書化されたパブリック ゲッターもありません。
- [UO.AddFigure](JA-UO-Topic-client-ui#uo-addfigure) — ClassicUO ワールドマップにローカル図を追加し、その ID を返します。数値はクライアント側に保存され、ゲームサーバーには通知されません。
- [UO.AddFindList](JA-UO-Topic-search#uo-addfindlist) — ルール type/hue を UO.FindList の名前付きセットに追加します。このセットでは、複数のタイプのオブジェクトまたはモバイルを繰り返し検索し、追加順にタイプの優先順位を設定できます。
- [UO.AddGate](JA-UO-Topic-magic#uo-addgate) — 値は、現在の実行時状態のリスト `AddGate` に追加されます。 ClassicUO では、この互換性リストはゲーム アクションをトリガーせず、読み取るための文書化されたパブリック ゲッターもありません。
- [UO.AddGumpIgnoreByID](JA-UO-Topic-gumps#uo-addgumpignorebyid) — `UO.GetGumpInfo` によって使用されるローカル例外リストに数値 ID ガンプを追加します。
- [UO.AddGumpIgnoreBySerial](JA-UO-Topic-gumps#uo-addgumpignorebyserial) — `UO.GetGumpInfo` によって使用されるローカル例外リストに serial ガンプを追加します。
- [UO.AddIgnoreList](JA-UO-Topic-search#uo-addignorelist) — 検索時にスキップする必要があるものの名​​前付きセットを準備します。たとえば、金を選択しない、または特定の色のものを選択しないでください。ルールは type と hue によって指定されるため、後で出現するオブジェクトを含むすべての適切なオブジェクトに適用されます。設定後、SelectIgnoreList経由でダイヤルできるようにしてください。
- [UO.AddJournalIgnore](JA-UO-Topic-journal#uo-addjournalignore) — ClassicUO ゲーム ログ エントリ用のローカル テキスト フィルターを追加します。
- [UO.AddObject](JA-UO-Topic-items#uo-addobject) — 後でスクリプトで使用できるように、名前付きの serial オブジェクトを保存します。 2 つの引数の形式では、オブジェクトがすぐに指定されます。 1 つの引数は、カーソルによるオブジェクトの選択をトリガーします。
- [UO.AddRecall](JA-UO-Topic-magic#uo-addrecall) — 値は、現在の実行時状態のリスト `AddRecall` に追加されます。 ClassicUO では、この互換性リスト自体はゲーム コマンドを送信せず、読み取るための文書化されたパブリック ゲッターもありません。
- [UO.AddStep](JA-UO-Topic-movement#uo-addstep) — 各呼び出しでは、引数の文字列表現が現在の実行状態のリスト `AddStep` に追加されます。このレガシー エントリはモーション コマンドを送信せず、現在の実装にはパブリック ゲッターがありません。
- [UO.AddToJournal](JA-UO-Topic-journal#uo-addtojournal) — スクリプトの進行状況または停止条件に関するローカル メッセージを表示します。他のプレイヤーではなく、あなたがそれを見ます。
- [UO.AddToSystemJournal](JA-UO-Topic-journal#uo-addtosystemjournal) — スクリプトの進行状況または停止条件に関するローカル メッセージを表示します。他のプレイヤーではなく、あなたがそれを見ます。
- [UO.AddToSystemJournalEx](JA-UO-Topic-journal#uo-addtosystemjournalex) — 指定されたデザインのおおよその表示を含むローカル ラインをゲーム ウィンドウとログに出力します。スクリプト診断メッセージを区別できるようにするのに役立ちます。
- [UO.AddType](JA-UO-Topic-items#uo-addtype) — アイテムまたは本体グラフィック タイプ mobile のフレンドリ名を保存します。
- [UO.AddUserStatic](JA-UO-Topic-world-geometry#uo-adduserstatic) — カスタム静的エントリをローカル スクリプト状態に追加します。数値 graphic は、パスファインダーによるローカル障害物チェックに使用されます。オブジェクトはサーバー上に作成されません。番号なしのテキストを使用した 2 つの引数の呼び出しでは、従来の値が保持され、パスファインダーに静的値が追加されません。
- [UO.Alarm](JA-UO-Topic-sound-visual-environment#uo-alarm) — 「Alarm」という単語をローカルの ClassicUO syslog に出力します。スクリプト内の条件の発生に関するメモとして使用します。
- [UO.Alive](JA-UO-Topic-character#uo-alive) — 死の兆候のないオブジェクトの存在を確認します。
- [UO.AllPrice](JA-UO-Topic-shops-vendors#uo-allprice) — 仕入先の在庫に品目を置いた後、自動価格入力を有効にします。チーム自体がアイテムを運ぶわけではありません。まずモードをオンにしてから、項目をドラッグします。価格は、対応するサーバーリクエストの後にのみ送信されます。 2 番目のパラメーターは、項目の TYPE をフィルターします。
- [UO.AlwaysRun](JA-UO-Topic-movement#uo-alwaysrun) — この実行の常時走行設定.
- [UO.ApiNameExists](JA-UO-Topic-diagnostics-introspection#uo-apinameexists) — 呼び出されるネイティブ関数名の登録を確認します。
- [UO.ApiParameterExists](JA-UO-Topic-diagnostics-introspection#uo-apiparameterexists) — ランタイム値または名前付きオブジェクトが登録されているかどうかを確認します。
- [UO.ApiSignatureExists](JA-UO-Topic-diagnostics-introspection#uo-apisignatureexists) — 指定された数の引数を使用して名前の登録をテストします。
- [UO.Arm](JA-UO-Topic-character#uo-arm) — 以前に保存した名前付きの武器と盾のセットを復元します。
- [UO.Armor](JA-UO-Topic-character#uo-armor) — 現在のキャラクターの抵抗フィールド (物理的な鎧/抵抗) を読み取ります。
- [UO.Attack](JA-UO-Topic-combat#uo-attack) — 攻撃リクエストを特定の serial に送信します。ターゲットがユーザーによってすでに選択されているか、別のチームによって見つかっている場合に適しています。ここでは、服装/距離による独立した検索はありません。
- [UO.AttackNearest](JA-UO-Topic-combat#uo-attacknearest) — 適切な戦闘ターゲットを 1 つ選択し、それを攻撃ハンドラーに渡します。フィルターは受け入れられる文字を制限します。カスタム classMask は、装備とクラスの優先順位、クラス内の最も近い選択肢を設定します。
- [UO.AutoBuy](JA-UO-Topic-shops-vendors#uo-autobuy) — この実行の default リストのルールを作成、更新、削除します。新しいルールは有効ですが、無効なリストを自動で有効にはしません。GUI のプロファイルは変更しません。
- [UO.AutoBuyDelay](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) — 引数なしで読み取り、引数を1つ指定して変更 — 自動購入の遅延.
- [UO.AutoBuyEnabled](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) — 引数なしで読み取り、引数を1つ指定して変更 — 自動購入.
- [UO.AutoBuyEx](JA-UO-Topic-shops-vendors#uo-autobuyex) — この実行の default リストのルールを作成、更新、削除します。新しいルールは有効ですが、無効なリストを自動で有効にはしません。GUI のプロファイルは変更しません。
- [UO.AutoBuyLists](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) — 引数なしで読み取り、引数を1つ指定して変更 — 購入ルールのリスト.
- [UO.AutoBuyRules](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) — 引数なしで読み取り、引数を1つ指定して変更 — 購入ルール.
- [UO.AutoCloseDoorDelayMs](JA-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) — 引数なしで読み取り、引数を1つ指定して変更 — 扉を閉じるまでの遅延.
- [UO.AutoCloseDoors](JA-UO-Topic-gameplay-settings#uo-autoclosedoors) — 引数なしで読み取り、引数を1つ指定して変更 — 通過後に扉を閉じる設定.
- [UO.AutoloadFile](JA-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) — 引数なしで読み取り、引数を1つ指定して変更 — 起動ファイルの選択.
- [UO.AutoLootBagSerial](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) — 引数なしで読み取り、引数を1つ指定して変更 — 戦利品の格納バッグ.
- [UO.AutoLootDelay](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) — 引数なしで読み取り、引数を1つ指定して変更 — 戦利品取得の遅延.
- [UO.AutoLootEnabled](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) — 引数なしで読み取り、引数を1つ指定して変更 — 戦利品の自動取得.
- [UO.AutoLootFromGround](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) — 引数なしで読み取り、引数を1つ指定して変更 — 地面からの取得.
- [UO.AutoLootLists](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) — 引数なしで読み取り、引数を1つ指定して変更 — 戦利品ルールのリスト.
- [UO.AutoLootRange](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) — 引数なしで読み取り、引数を1つ指定して変更 — 取得半径.
- [UO.AutoLootRules](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) — 引数なしで読み取り、引数を1つ指定して変更 — 戦利品ルール.
- [UO.AutoMenu](JA-UO-Topic-menus-context-menus#uo-automenu) — 更新時に、タイトルが `prompt` を含む開いたメニューと、文字列が `choice` を含む項目を大文字と小文字を区別せずに探します。所有者が有効な間、または明示的な取り消しまで繰り返し応答できます。
- [UO.AutoNavigateAroundObstacles](JA-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) — 引数なしで読み取り、引数を1つ指定して変更 — Step コマンドの障害物回避.
- [UO.AutoSell](JA-UO-Topic-shops-vendors#uo-autosell) — この実行の default リストのルールを作成、更新、削除します。新しいルールは有効ですが、無効なリストを自動で有効にはしません。GUI のプロファイルは変更しません。
- [UO.AutoSellDelay](JA-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) — 引数なしで読み取り、引数を1つ指定して変更 — 自動売却の遅延.
- [UO.AutoSellEnabled](JA-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) — 引数なしで読み取り、引数を1つ指定して変更 — 自動売却.
- [UO.AutoSellLists](JA-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) — 引数なしで読み取り、引数を1つ指定して変更 — 売却ルールのリスト.
- [UO.AutoSellRules](JA-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) — 引数なしで読み取り、引数を1つ指定して変更 — 売却ルール.

<a name="uo-letter-b"></a>

## B

- [UO.Backpack](JA-UO-Topic-containers#uo-backpack) — 現在のキャラクターが装備しているバックパックの ID を返します。
- [UO.BandageSelf](JA-UO-Topic-combat#uo-bandageself) — キャラクターをUO.Wait-ターゲットとして配置し、バックパックから選択したタイプ`0x0E21`の包帯を使用します。操作はクライアントによって送信され、サーバーによって非同期に実行されます。
- [UO.BookClearText](JA-UO-Topic-books#uo-bookcleartext) — 開いている編集可能なブックのすべてのページからテキストを削除し、タイトルと著者を保持します。
- [UO.BookGetPageText](JA-UO-Topic-books#uo-bookgetpagetext) — 最後に開いた本の 1 ページのテキストを読みます。
- [UO.BookSetHeader](JA-UO-Topic-books#uo-booksetheader) — 開いている編集可能なブックのタイトルと著者を指定します。
- [UO.BookSetPageText](JA-UO-Topic-books#uo-booksetpagetext) — 開いている編集可能なブックの 1 ページのテキストを置き換えます。
- [UO.BookSetText](JA-UO-Topic-books#uo-booksettext) — 開いている編集可能なブックの最初のページからテキストを書き込みます。
- [UO.Bow](JA-UO-Topic-speech-chat#uo-bow) — GameActions.EmoteAction 経由で弓キャラクターのアクションを送信します。
- [UO.Buy](JA-UO-Topic-shops-vendors#uo-buy) — この実行の default リストのルールを作成、更新、削除します。新しいルールは有効ですが、無効なリストを自動で有効にはしません。GUI のプロファイルは変更しません。

<a name="uo-letter-c"></a>

## C

- [UO.CalcDir](JA-UO-Topic-movement#uo-calcdir) — あるワールドポイントから別のワールドポイントへの方向を計算します。キャラクターは動きません。
- [UO.CallSub](JA-UO-Topic-scripts-runtime#uo-callsub) — RegisterRoutine(名前、ハンドラー) を介して、現在の実行に以前に登録された C# デリゲートを起動します。この呼び出しは、ヘルパーが完了する前に制御を返します。登録された 1 つのタスクをそれ自体に課すことはできません。
- [UO.CancelAllMenuHooks](JA-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) — 登録されているすべての自動フックを古いクライアント サーバー メニューから削除します。
- [UO.CancelGump](JA-UO-Topic-gumps#uo-cancelgump) — 互換性のあるリゾルバー CloseSimpleGump を介して、選択したサーバーガンプを閉じます。
- [UO.CancelMenu](JA-UO-Topic-menus-context-menus#uo-cancelmenu) — 登録されているすべての自動フックを古いクライアント サーバー メニューから削除します。
- [UO.CancelMove](JA-UO-Topic-movement#uo-cancelmove) — MoveOff を介したスクリプトによるさらなる移動の許可を無効にします。
- [UO.CancelTarget](JA-UO-Topic-targeting#uo-canceltarget) — アクティブなカーソルをキャンセルし、準備された十字線の応答をクリアします。
- [UO.CancelTrade](JA-UO-Topic-trade#uo-canceltrade) — 選択した交換をキャンセルし、そのウィンドウを閉じます。
- [UO.CancelWaitTarget](JA-UO-Topic-targeting#uo-cancelwaittarget) — 準備された十字線の応答をクリアします。
- [UO.CanChangeName](JA-UO-Topic-mobiles#uo-canchangename) — クライアントが mobile の名前を変更できるという既知の兆候を確認します。
- [UO.Cast](JA-UO-Topic-magic#uo-cast) — 名前で呪文の使用を要求します。パラメーターは 1 つだけです: spellName (例: UO.Cast("Heal"))。ターゲットは個別に選択されます。マウスで表示された十字線を使用するか、Cast の前に WaitTargetObject を使用します。リクエストを受け入れても、効果が成功したことは確認されません。
- [UO.CastAbility](JA-UO-Topic-magic#uo-castability) — UseAbility を介して、現在の武器の現在選択されている能力を切り替えます。すでに選択されている能力を再度呼び出すと、その選択が解除されます。
- [UO.CastToObject](JA-UO-Topic-magic#uo-casttoobject) — 待機オブジェクトのターゲットを配置し、名前または数値 ID で呪文を送信します。
- [UO.ChangeJournalLength](JA-UO-Topic-journal#uo-changejournallength) — 保持されるクライアント ログ履歴の制限を変更します。
- [UO.ChangeProfile](JA-UO-Topic-profiles-configuration#uo-changeprofile) — セッションが切断されたときに、次のセルフクライアント接続用に選択したプロファイルを変更します。
- [UO.CharacterTitle](JA-UO-Topic-character#uo-charactertitle) — キャラクターのタイトルを読み上げます。
- [UO.CharName](JA-UO-Topic-character#uo-charname) — キャラクターの名前を読み上げます。
- [UO.CharPrint](JA-UO-Topic-client-ui#uo-charprint) — ロードされたオブジェクトの上にあなただけに見える碑文を作成します。たとえば、選択したターゲットのマークやキャラクターの上の警告などです。これはキャラクターのスピーチやゲーム ウィンドウの下部に表示されるメッセージではありません。
- [UO.CharTitle](JA-UO-Topic-character#uo-chartitle) — キャラクターのタイトルを読み上げます。
- [UO.CheckLag](JA-UO-Topic-client-connection#uo-checklag) — 割り当てられた時間内にゲームサーバーから新しい応答を受信したかどうかを確認します。ネットワーク遅延後にスクリプトを続行する前に便利です。
- [UO.CheckLOS](JA-UO-Topic-world-geometry#uo-checklos) — CheckPortableLineOfSight を介して 2 つのマップポイント間のラインのローカル通過可能性をチェックします。
- [UO.CircleTrans](JA-UO-Topic-client-ui#uo-circletrans) — アクティブなプロファイルの透明度サークル設定を読み取るか変更します。
- [UO.ClearBadLocationList](JA-UO-Topic-search#uo-clearbadlocationlist) — SetBadLocation によって保存されたすべてのペアを削除します。
- [UO.ClearBadObjectList](JA-UO-Topic-search#uo-clearbadobjectlist) — 現在のランタイムで SetBadObject によって追加されたすべての type/hue/radius ルールを削除します。
- [UO.ClearChatUserIgnore](JA-UO-Topic-speech-chat#uo-clearchatuserignore) — 大文字と小文字を区別しない送信者名フィルター JournalManager をすべて削除します。
- [UO.ClearClassMask](JA-UO-Topic-combat#uo-clearclassmask) — 現在のスクリプト ランタイムの 1 つのカスタム機器ルールまたはすべてのルールを削除します。セットを再構成する前、または一時的な優先順位を無効にする前に役立ちます。
- [UO.ClearContextMenu](JA-UO-Topic-menus-context-menus#uo-clearcontextmenu) — 現在のローカル コンテキスト メニュー モデルを削除します。
- [UO.ClearFigures](JA-UO-Topic-client-ui#uo-clearfigures) — すべてのカスタム マップ形状とそのランタイム エントリを削除します。
- [UO.ClearFindList](JA-UO-Topic-search#uo-clearfindlist) — 現在のランタイムの 1 つの名前付き検索セット、またはすべてのセット AddFindList の定義を削除します。ルールが蓄積するのを防ぐためにフィルターを再構成する前に使用されます。
- [UO.ClearGumpsIgnore](JA-UO-Topic-gumps#uo-cleargumpsignore) — 無視されたガンプ ID とガンプ serial ランタイムの両方のセットをクリアします。
- [UO.ClearIgnoreList](JA-UO-Topic-search#uo-clearignorelist) — 検索例外をリセットします。名前付き - type/hue の 1 セットのみ。引数なし - すべての名前付きセットと、Ignore を通じて追加されたすべての serial。クリーンなルールで新しい並べ替えを開始すると便利です。
- [UO.ClearInfoWindow](JA-UO-Topic-client-ui#uo-clearinfowindow) — クライアントのテキストウィンドウの行をクリアします。
- [UO.ClearJournal](JA-UO-Topic-journal#uo-clearjournal) — 共有ローカルログから行を削除します。
- [UO.ClearJournalIgnore](JA-UO-Topic-journal#uo-clearjournalignore) — すべてのテキスト フィルター JournalManager を削除します。
- [UO.ClearShopList](JA-UO-Topic-shops-vendors#uo-clearshoplist) — この所有者の購入／売却ルールを空にして両方の自動処理を無効にします。リスト定義と戦利品ルールは残し、送信済みサーバー要求は取り消しません。
- [UO.ClearSystemJournal](JA-UO-Topic-journal#uo-clearsystemjournal) — 著者名 System の行を削除します。
- [UO.ClearUserStatics](JA-UO-Topic-world-geometry#uo-clearuserstatics) — すべてのユーザー静的ランタイム エントリとローカル静的マネージャー オブジェクトを削除します。
- [UO.Click](JA-UO-Topic-mouse-keyboard#uo-click) — GameActions.SingleClick 経由でオブジェクトのシングルクリックを送信します。
- [UO.ClickOnObject](JA-UO-Topic-items#uo-clickonobject) — GameActions.SingleClick 経由でオブジェクトのシングルクリックを送信します。
- [UO.ClientHide](JA-UO-Topic-client-ui#uo-clienthide) — serial のロード済みアイテムまたはその他のキャラクター (コンテナ、ペーパードール、装備アイテムなど) を ClassicUO 表示のみで非表示にします。
- [UO.ClientInfo](JA-UO-Topic-diagnostics-introspection#uo-clientinfo) — 実行中のクライアントに関する簡単な情報を読み取ります。
- [UO.ClientMarkChar](JA-UO-Topic-client-ui#uo-clientmarkchar) — クライアントラベル LastTarget および/または LastAttack を更新します。
- [UO.ClientPath](JA-UO-Topic-profiles-configuration#uo-clientpath) — クライアントのインストール/実行可能ディレクトリを返します。
- [UO.ClientPrint](JA-UO-Topic-client-ui#uo-clientprint) — スクリプトの進行状況または停止条件に関するローカル メッセージを表示します。他のプレイヤーではなく、あなたがそれを見ます。
- [UO.ClientPrintEx](JA-UO-Topic-client-ui#uo-clientprintex) — ロードされたオブジェクトの上にあなただけに見える碑文を作成します。たとえば、選択したターゲットのマークやキャラクターの上の警告などです。これはキャラクターのスピーチやゲーム ウィンドウの下部に表示されるメッセージではありません。
- [UO.ClientProfilePath](JA-UO-Topic-profiles-configuration#uo-clientprofilepath) — 現在のクライアント プロファイル ディレクトリを返します。
- [UO.ClientRequestObjectTarget](JA-UO-Topic-targeting#uo-clientrequestobjecttarget) — アイテムまたはキャラクターを手動で選択するためのローカル十字線を開きます。
- [UO.ClientRequestTileTarget](JA-UO-Topic-targeting#uo-clientrequesttiletarget) — ポイント/タイルまたはオブジェクトを手動で選択するためのローカル十字線を開きます。
- [UO.ClientTargetResponse](JA-UO-Topic-targeting#uo-clienttargetresponse) — 最後のローカル ClientRequest* の結果を配列にコピーします。
- [UO.ClientTargetResponsePresent](JA-UO-Topic-targeting#uo-clienttargetresponsepresent) — 最後のローカル選択リクエストに対する応答が受信されたかどうかを確認します。
- [UO.CloseClientGump](JA-UO-Topic-gumps#uo-closeclientgump) — ServerSerial が渡された ID と一致するローカルサーバーのガンプを削除します。
- [UO.CloseClientUIWindow](JA-UO-Topic-client-ui#uo-closeclientuiwindow) — 特定のオブジェクトの指定されたタイプのローカル クライアント ウィンドウを閉じます。たとえば、キャラクターの紙人形、ステータス、バックパックのウィンドウを削除できます。このコマンドはゲーム クライアントを閉じず、サーバーのガンプ ボタンにも応答しません。
- [UO.CloseHandle](JA-UO-Topic-client-ui#uo-closehandle) — Client.Game.Exit を介して現在のクライアント アプリケーションを終了するように要求します。
- [UO.CloseMenu](JA-UO-Topic-menus-context-menus#uo-closemenu) — CancelForBadNewbie を介して、アクティブな古いサーバーのメニューをすべてキャンセルします。
- [UO.CloseSimpleGump](JA-UO-Topic-client-ui#uo-closesimplegump) — 厳密なインデックスによって閉じることが許可されているサーバー ガンプをローカルで閉じます。
- [UO.CloseUO](JA-UO-Topic-client-connection#uo-closeuo) — Client.Game.Exit を介して現在のクライアント アプリケーションを終了するように要求します。
- [UO.ColdResist](JA-UO-Topic-character#uo-coldresist) — 現在のキャラクターの抵抗フィールド「冷気」を読み取ります。
- [UO.ColorPrint](JA-UO-Topic-client-ui#uo-colorprint) — スクリプトの進行状況または停止条件に関するローカル メッセージを表示します。他のプレイヤーではなく、あなたがそれを見ます。
- [UO.CommandPrefix](JA-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) — 引数なしで読み取り、引数を1つ指定して変更 — チャットコマンドの接頭辞.
- [UO.ConColor](JA-UO-Topic-client-ui#uo-concolor) — このスクリプト ランタイムの後続のシステム メッセージに UO hue を設定します。
- [UO.ConfirmTrade](JA-UO-Topic-trade#uo-confirmtrade) — 選択した取引所にカスタム同意フラグを設定します。
- [UO.Connect](JA-UO-Topic-client-connection#uo-connect) — 現在のクライアント セッションの接続または再接続を要求します。
- [UO.Connected](JA-UO-Topic-client-connection#uo-connected) — 現在のセッションがゲーム ワールド内にあるかどうか、およびそのゲーム接続が開いているかどうかを確認します。キャラクターの行動前や入力待ちの際に使用します。
- [UO.ConnectedTime](JA-UO-Topic-client-connection#uo-connectedtime) — キャラクターがワールドに最後に成功したときのカレンダー スタンプを返します。同じタスクを続行する前に待機中または一時停止中に接続が変更されたかどうかを理解するのに役立ちます。
- [UO.ConsoleEntryReply](JA-UO-Topic-menus-context-menus#uo-consoleentryreply) — MessageManager.SendServerPromptResponse を介してアクティブなサーバー プロンプトにテキストで応答します。
- [UO.ConsoleEntryUnicodeReply](JA-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) — MessageManager.SendServerPromptResponse を介してアクティブなサーバー プロンプトにテキストで応答します。
- [UO.ConsolePrint](JA-UO-Topic-client-ui#uo-consoleprint) — スクリプトの進行状況または停止条件に関するローカル メッセージを表示します。他のプレイヤーではなく、あなたがそれを見ます。
- [UO.ContainerOf](JA-UO-Topic-containers#uo-containerof) — 項目の直接の親を読み取ります。
- [UO.ContainerOff](JA-UO-Topic-containers#uo-containeroff) — 指定された受信側ランタイム コンテナーをリセットします。
- [UO.ConvertIntegerToFlags](JA-UO-Topic-world-geometry#uo-convertintegertoflags) — タイル フラグの数値マスクを解析して列挙名 TileFlag の配列にします。
- [UO.Count](JA-UO-Topic-search#uo-count) — 検索を実行し、見つかったアイテムの単位を集計します。
- [UO.CountEx](JA-UO-Topic-search#uo-countex) — コンテナ直下のアイテム数を数え、入れ子のバッグは検索しません。地面では該当するキャラクター/NPC も各 1 として数えます。FindDistance、FindVertical、Ignore は有効です。FindItem、FindCount、FindFullQuantity、GetFoundItems は変更しません。
- [UO.CountGround](JA-UO-Topic-search#uo-countground) — 検索を実行し、見つかったアイテムの単位を集計します。

<a name="uo-letter-d"></a>

## D

- [UO.Date](JA-UO-Topic-scripts-runtime#uo-date) — コンピューターのローカルカレンダーの日付をYYMMDDという数値で読み取ります。毎日の一連のアクティビティに名前を付けたり、日付の変更を検出したりするのに役立ちます。
- [UO.Dead](JA-UO-Topic-character#uo-dead) — キャラクターの死亡を確認します。
- [UO.DeleteFindList](JA-UO-Topic-search#uo-deletefindlist) — 指定されたリスト、list/type、または list/type/color プレフィックスに一致するすべての定義を削除します。残りの設定ルールを維持しながら、1 種類のアイテムまたは特定の hue を削除できます。
- [UO.DeleteIgnoreList](JA-UO-Topic-search#uo-deleteignorelist) — 名前付きフィルター全体、またはそのフィルター内で選択されたルールを削除します。他の例外を除いて、特定の type または hue を検索に戻す必要がある場合に使用します。
- [UO.DeleteJournal](JA-UO-Topic-journal#uo-deletejournal) — 共有ローカルログから行を削除します。
- [UO.DeleteObject](JA-UO-Topic-items#uo-deleteobject) — 保存されているオブジェクト名をランタイム テーブルから削除します。
- [UO.Dex](JA-UO-Topic-character#uo-dex) — キャラクターの現在の敏捷性（Dexterity、DEX）を読み取ります。
- [UO.Dexterity](JA-UO-Topic-character#uo-dexterity) — キャラクターの現在の敏捷性（Dexterity、DEX）を読み取ります。
- [UO.Dir](JA-UO-Topic-movement#uo-dir) — クライアントモデルからキャラクターの方向を読み取ります。
- [UO.Direction](JA-UO-Topic-movement#uo-direction) — クライアントモデルからキャラクターの方向を読み取ります。
- [UO.Disarm](JA-UO-Topic-character#uo-disarm) — 手から武器と盾を削除します: レイヤー1 と 2。衣服には影響しません。
- [UO.Disconnect](JA-UO-Topic-client-connection#uo-disconnect) — 現在またはインストールされているクライアント トランスポートを切断し、再接続用のスクリプトを準備します。
- [UO.DisconnectedTime](JA-UO-Topic-client-connection#uo-disconnectedtime) — 最後にゲーム接続が失われたときのカレンダー スタンプを返します。これは切断を診断し、接続が完了するまでの時間を見積もるために必要であり、ログイン試行回数を決定するために必要ではありません。
- [UO.Dismount](JA-UO-Topic-character#uo-dismount) — Mount と Dismount は手動ダブルクリックや戦闘モードの攻撃処理を使わず、使用要求を送ります。int は Mount レイヤー上の現在のアイテム serial であり、成功フラグではありません。応答は非同期なので Mount はまだ 0、Dismount は取り外し前の serial を返す場合があります。応答後に ObjAtLayer("Mount") を確認してください。
- [UO.Dist](JA-UO-Topic-world-geometry#uo-dist) — 2 つのワールド ポイント間のセル単位の距離、つまり X と Y の間の絶対差の最大値を計算します。
- [UO.Drag](JA-UO-Topic-items#uo-drag) — 特定の項目をカーソルに移動します。別の 4 つの引数フォームを使用して、Windows ウィンドウ内でマウスをドラッグします。
- [UO.DragItem](JA-UO-Topic-items#uo-dragitem) — 特定のアイテムを選択し、それをこのランタイム DropItem のために記憶します。
- [UO.Dress](JA-UO-Topic-character#uo-dress) — 以前に保存した名前付き衣類セットを復元します。
- [UO.DressSavedSet](JA-UO-Topic-character#uo-dresssavedset) — 名前なしで UO.SetDress() を呼び出して保存した服のセットを復元します。
- [UO.DressSpeed](JA-UO-Topic-character#uo-dressspeed) — 現在のランタイムでの着脱操作間の一時停止を読み取るか設定します。一連のアクションの送信がサーバー ルールに対して速すぎることを回避できます。
- [UO.Drop](JA-UO-Topic-items#uo-drop) — 指定されたアイテムの完全な転送を実行します。デフォルトでは、キャラクターの下の地面に転送されます。
- [UO.DropCheckCoord](JA-UO-Topic-items#uo-dropcheckcoord) — 地面にアイテムをドロップするときの座標範囲チェックを読み取りまたは変更します。
- [UO.DropDelay](JA-UO-Topic-items#uo-dropdelay) — アイテム転送で使用されるGrabDelay 実行時遅延を読み取りまたは変更します。
- [UO.DropHere](JA-UO-Topic-items#uo-drophere) — 指定されたアイテム/スタック全体をキャラクターの現在のポイントの地面に転送します。
- [UO.DropItem](JA-UO-Topic-items#uo-dropitem) — 同じランタイムで Drag/DragItem によって以前に正常に選択されたアイテムをリセットします。
- [UO.Dump](JA-UO-Topic-diagnostics-introspection#uo-dump) — クライアントが認識しているオブジェクトの診断スナップショットを印刷します。
- [UO.Dye](JA-UO-Topic-items#uo-dye) — 転写されたカラーリングアイテムを使用します。 2 番目の引数は、オブジェクト UO.Wait-target を事前に設定します。

<a name="uo-letter-e"></a>

## E

- [UO.EasyObject](JA-UO-Topic-items#uo-easyobject) — インタラクティブなターゲット クエリを使用せずにオブジェクト名を保存します。
- [UO.EmoteAction](JA-UO-Topic-speech-chat#uo-emoteaction) — キャラクターアクション/アニメーション文字列名をGameActions.EmoteActionに送信します。
- [UO.EmptyContainer](JA-UO-Topic-items#uo-emptycontainer) — チェスト、バッグ、死体の直接の中身をすべて指定されたコンテナに移します。最初のパラメータは常にミリ秒単位の遅延です。ソースが指定されていない場合は、ローカル スコープが表示されます。ソース コンテナを選択します。デフォルトの宛先は現在のキャラクターのバックパックです。
- [UO.EnergyResist](JA-UO-Topic-character#uo-energyresist) — 現在のキャラクターの抵抗フィールド、つまりエネルギーを読み取ります。
- [UO.Equip](JA-UO-Topic-character#uo-equip) — 選択したアイテムをキャラクターの指定したレイヤーに装備します。
- [UO.EquipDressSet](JA-UO-Topic-character#uo-equipdressset) — 代替名 DressSavedSet: 同じ名前のない服のセットを復元します。
- [UO.EquipItems](JA-UO-Topic-character#uo-equipitems) — 1 つのアイテムまたは一連のアイテムを装備します。各アイテムのレイヤーはウェアラブルデータによって決定されるため、アイテムはバックパックの上から着用できます。
- [UO.EquipLastWeapon](JA-UO-Topic-character#uo-equiplastweapon) — 最後に保存した右手と左手のアイテムの再装備を要求します。
- [UO.EquipT](JA-UO-Topic-character#uo-equipt) — バックパックからグラフィックでアイテムを探し、指定レイヤーへの装備を要求します。
- [UO.Equipt](JA-UO-Topic-character#uo-equipt-integer) — レイヤー番号とグラフィックで装備を要求し、クライアントが受け付けたかを返します。
- [UO.EUO2ID](JA-UO-Topic-conversion-compatibility#uo-euo2id) — EasyUO リテラル表記を基数 26 で A=0 でデコードします。
- [UO.EUO2Inj](JA-UO-Topic-conversion-compatibility#uo-euo2inj) — EasyUO リテラル表記を基数 26 で A=0 でデコードします。
- [UO.EUO2Type](JA-UO-Topic-conversion-compatibility#uo-euo2type) — EasyUO リテラル表記を基数 26 で A=0 でデコードします。
- [UO.Exec](JA-UO-Topic-scripts-runtime#uo-exec) — テキスト ゲーム コマンドを実行するか、登録された C# デリゲートまたはロードされた C# ファイルを実行します。
- [UO.Exists](JA-UO-Topic-items#uo-exists) — クライアントのローカル環境に削除されていないオブジェクトが存在するかどうかを確認します。
- [UO.ExtChangeProfile](JA-UO-Topic-profiles-configuration#uo-extchangeprofile) — セッションが切断されたときに、次のセルフクライアント接続用に選択したプロファイルを変更します。
- [UO.ExtendedInfo](JA-UO-Topic-diagnostics-introspection#uo-extendedinfo) — 現在のクライアント接続構成の 4 つのフィールドを返します。

<a name="uo-letter-f"></a>

## F

- [UO.FillInfoWindow](JA-UO-Topic-client-ui#uo-fillinfowindow) — テキストウィンドウに一行追加して表示します。
- [UO.FillNewWindow](JA-UO-Topic-client-ui#uo-fillnewwindow) — クライアントのテキストウィンドウの内容を指定したテキストで置き換え、ウィンドウを表示します。
- [UO.FilterSpeech](JA-UO-Topic-speech-chat#uo-filterspeech) — クライアント音声フィルタを有効または無効にします。
- [UO.FilterWeather](JA-UO-Topic-sound-visual-environment#uo-filterweather) — クライアント天気フィルターを有効または無効にします。
- [UO.FindAnyType](JA-UO-Topic-search#uo-findanytype) — 指定された graphic ボディの 1 つで最も近いロード済みの mobile を検索します。特定の種類の生き物を検索するために使用されます。このチームはチェストや地面にあるアイテムを探しません。FindType/FindList が必要です。
- [UO.FindAtCoord](JA-UO-Topic-search#uo-findatcoord) — 現在のマップの 1 つの正確な X/Y タイル上でロードされたワールド オブジェクトを検索します。
- [UO.FindByNotoriety](JA-UO-Topic-search#uo-findbynotoriety) — 指定された悪名ステータスの 1 つを持つ最も近い他のキャラクター/NPC を検索します。最初に敵、味方、または観察対象を選択し、それから攻撃するか追跡するかを個別に決定する必要がある場合に便利です。
- [UO.FindCount](JA-UO-Topic-search#uo-findcount) — ID が渡された場合、指定されたスタック内の 1 の数を読み取ります。引数のない形式は、最後の検索のオブジェクトの数という別の意味を保持します。
- [UO.FindDistance](JA-UO-Topic-search#uo-finddistance) — デフォルトの水平検索半径を読み取るか変更します。
- [UO.FindFullQuantity](JA-UO-Topic-search#uo-findfullquantity) — 最後の検索スナップショット内のユニットの合計数を読み取ります。
- [UO.FindItem](JA-UO-Topic-search#uo-finditem) — 最後の通常検索の最初の結果の serial を読み取ります。
- [UO.FindList](JA-UO-Topic-search#uo-findlist) — 複数のtype/hueにまたがって、ダウンロードしたアイテムやモバイルを検索します。最初の serial を文字列として返し、FindItem、FindCount、GetFoundItems の順序付けされた結果全体を保存します。
- [UO.FindMan](JA-UO-Topic-search-Part-2#uo-findman) — 知名度、距離、身長、体格、および hue から 1 つの serial を見つけます。自動攻撃を行わずにターゲットを事前に選択するために使用されます。
- [UO.FindMobile](JA-UO-Topic-search-Part-2#uo-findmobile) — ジョイント文字列フィルターを使用して、ロードされた最も近い 1 つのキャラクター/クリーチャーを検索します。プレイヤー本人は対象外となります。
- [UO.FindNotoriety](JA-UO-Topic-search-Part-2#uo-findnotoriety) — 別の mobile を 1 つずつ body/type と許可された悪名を探します。正しい態度を備えた特定の種類のキャラクターが必要な場合に適しています。高度な形状を使用すると、半径、高さ、hue を制限できます。これは単なるオブジェクトの選択であり、攻撃ではありません。
- [UO.FindQuantity](JA-UO-Topic-search-Part-2#uo-findquantity) — 最初の検索結果の現在の数量を読み取ります。
- [UO.FindType](JA-UO-Topic-search-Part-2#uo-findtype) — クライアントが既にダウンロードしたアイテムやキャラクターの中から検索します。タイプ、色、コンテナ、距離、および追加のフィルターによって検索できます。結果は、選択したオブジェクトの 16 進文字列 serial です。空の文字列は一致しないことを意味します。このコマンド自体はコンテナを開けたり、アイテムを拾ったり、見つけたターゲットを攻撃したりしません。
- [UO.FindTypeEx](JA-UO-Topic-search-Part-2#uo-findtypeex) — コンテナまたは地面で 1 つのグラフィックと色を検索し、見つかった 1 つ ID を返します。
- [UO.FindTypesArrayEx](JA-UO-Topic-search-Part-2#uo-findtypesarrayex) — 1 回の走査で、さまざまなグラフィック、色、コンテナを検索し、見つかったもの ID を返します。完全なリストは GetFoundItems を介して読み取られます。
- [UO.FindVertical](JA-UO-Topic-search-Part-2#uo-findvertical) — デフォルトの検索で許可される高低差を読み取るか変更します。
- [UO.FireResist](JA-UO-Topic-character#uo-fireresist) — 現在のキャラクターの抵抗フィールド (火) を読み取ります。
- [UO.Flying](JA-UO-Topic-character#uo-flying) — キャラクターが現在飛行しているかどうかを確認します。これは通常、Gargoyle で必要です。たとえば、ルートを開始する前、またはフライトの有効化をリクエストする前です。 「私のキャラクターは今飛んでいますか?」という質問に答えます。議論なしで。このコマンドは状態を読み取るだけであり、キャラクターの飛行、着陸、移動を可能にするものではありません。
- [UO.Follow](JA-UO-Topic-movement#uo-follow) — ロードされたキャラクター/NPC のバックグラウンド追跡、またはポイント X、Y、Z への移動を有効にします。移動中、クライアントは送信された停止条件をチェックします。スクリプトは呼び出し直後に実行を継続します。
- [UO.FollowAccuracyZ](JA-API-UO-FollowAccuracyZ) — キャラクターや NPC の ID を指定した `Follow` で許容する最大 Z 高度差を取得または設定します。
- [UO.Followers](JA-UO-Topic-mobiles#uo-followers) — キャラクターに次の飼い慣らされたクリーチャーまたは召喚されたクリーチャーのための十分なスペースがあるかどうかを事前に判断するのに役立ちます。 Followers は占有されている制御スロットを示し、FollowersMax はその合計制限を示します。これは近くにいる動物の数や移動コマンドFollowではありません。
- [UO.FollowersMax](JA-UO-Topic-mobiles#uo-followersmax) — キャラクターに次の飼い慣らされたクリーチャーまたは召喚されたクリーチャーのための十分なスペースがあるかどうかを事前に判断するのに役立ちます。 Followers は占有されている制御スロットを示し、FollowersMax はその合計制限を示します。これは近くにいる動物の数や移動コマンドFollowではありません。
- [UO.FollowState](JA-API-UO-FollowState) — 現在のスクリプト実行が開始した `UO.Follow` の状態を取得します。
- [UO.FontColor](JA-UO-Topic-client-ui#uo-fontcolor) — hue をこのスクリプトの後続のローカル UO.UOAMessage に設定します。キャラクターの音声の色、通常のUO.Print、InfoFindList、またはIDEのテーマは変更されません。
- [UO.Forget](JA-UO-Topic-items#uo-forget) — メッセージなしで、保存された名前を実行時オブジェクトから削除します。
- [UO.FoundedParamId](JA-UO-Topic-journal#uo-foundedparamid) — 一致した検索パターンの代替の番号を返します。
- [UO.Frozen](JA-UO-Topic-character#uo-frozen) — クライアントが認識しているキャラクターの麻痺フラグを確認します。
- [UO.FunRunning](JA-UO-Topic-scripts-runtime#uo-funrunning) — 指定された名前で登録されたC#-コールバックが実行されるかどうかを確認します。結果 1 は手動一時停止を有効にします。完了またはキャンセルされたタスクには 0 が与えられます。

<a name="uo-letter-g"></a>

## G

- [UO.GameServerIPString](JA-UO-Topic-client-connection#uo-gameserveripstring) — 構成されたサーバーアドレスをクライアントのグローバル設定から読み取ります。
- [UO.GetAbilityID](JA-UO-Topic-combat#uo-getabilityid) — ID クライアントディレクトリ内の武器能力名または数値文字列を解決します。
- [UO.GetAbilityName](JA-UO-Topic-combat#uo-getabilityname) — ID ディレクトリから武器の能力の名前を返します。
- [UO.GetActiveAbility](JA-UO-Topic-combat#uo-getactiveability) — キャラクターの有効化された戦闘能力の名前を読み取ります。
- [UO.GetAlive](JA-UO-Topic-character#uo-getalive) — 死の兆候のないオブジェクトの存在を確認します。
- [UO.GetAltName](JA-UO-Topic-items#uo-getaltname) — クライアントが知っているキャラクターのタイトルを読み取ります。たとえば、名前の後の職業や署名などです。
- [UO.GetArmor](JA-UO-Topic-character#uo-getarmor) — 現在のキャラクターの抵抗フィールド (物理的な鎧/抵抗) を読み取ります。
- [UO.GetArrayLength](JA-UO-Topic-files-json-data#uo-getarraylength) — 限られた反復と安全なインデックス読み取りのために、直接の配列セルをカウントします。
- [UO.GetARStatus](JA-UO-Topic-character#uo-getarstatus) — 現在のマネージャー セッションまたはグローバル クライアントの自動再接続のフラグを読み取ります。
- [UO.GetAutoBuyDelay](JA-UO-Topic-shops-vendors#uo-getautobuydelay) — `owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.
- [UO.GetAutoSellDelay](JA-UO-Topic-shops-vendors#uo-getautoselldelay) — `owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.
- [UO.GetBuffBarInfo](JA-UO-Topic-buffs-effects#uo-getbuffbarinfo) — 現在のキャラクターのバフアイコンのスナップショットを返します。
- [UO.GetCharsListForShard](JA-UO-Topic-client-connection#uo-getcharslistforshard) — クライアントが認識している現在のシャードのキャラクター名を返します。
- [UO.GetCliloc](JA-UO-Topic-localization#uo-getcliloc) — 完成したオブジェクトのプロパティ テキストを OPL から読み取ります。 GetTooltip と GetCliloc は同義語です。
- [UO.GetClilocByID](JA-UO-Topic-localization#uo-getclilocbyid) — ゲーム ファイルから cliloc テンプレートを変換し、渡されたパラメータを置き換えます。
- [UO.GetColdResist](JA-UO-Topic-character#uo-getcoldresist) — 現在のキャラクターの抵抗フィールド「冷気」を読み取ります。
- [UO.GetColor](JA-UO-Topic-items#uo-getcolor) — hue オブジェクトを読み取り、16 進文字列としてフォーマットします。
- [UO.GetContent](JA-UO-Topic-containers#uo-getcontent) — コンテナまたは地上に積まれているアイテムの内容を直接読み取ります。
- [UO.GetContextMenu](JA-UO-Topic-menus-context-menus#uo-getcontextmenu) — 現在のコンテキスト メニュー モデルの項目文字列を読み取ります。
- [UO.GetDead](JA-UO-Topic-character#uo-getdead) — キャラクターの死亡を確認します。
- [UO.GetDex](JA-UO-Topic-character#uo-getdex) — キャラクターの現在の敏捷性（Dexterity、DEX）を読み取ります。
- [UO.GetDexterity](JA-UO-Topic-character#uo-getdexterity) — キャラクターの現在の敏捷性（Dexterity、DEX）を読み取ります。
- [UO.GetDir](JA-UO-Topic-movement#uo-getdir) — クライアントモデルからキャラクターの方向を読み取ります。
- [UO.GetDirection](JA-UO-Topic-movement#uo-getdirection) — クライアントモデルからキャラクターの方向を読み取ります。
- [UO.GetDistance](JA-UO-Topic-world-geometry#uo-getdistance) — 最大の X/Y 差に基づいてセル内の距離を測定します。これは経路探索を行わない幾何学的推定です。
- [UO.GetEasyUO](JA-UO-Topic-profiles-configuration#uo-geteasyuo) — ユーザーの Windows レジストリ EasyUO から文字列を読み取ります。
- [UO.GetEnergyResist](JA-UO-Topic-character#uo-getenergyresist) — 現在のキャラクターの抵抗フィールド、つまりエネルギーを読み取ります。
- [UO.GetEquipment](JA-UO-Topic-character-Part-2#uo-getequipment) — ゼロ以外のオブジェクト レイヤー上の機器のリストを読み取ります。
- [UO.GetFindedList](JA-UO-Topic-search-Part-2#uo-getfindedlist) — 最後の通常検索のリスト ID のコピーを作成します。
- [UO.GetFireResist](JA-UO-Topic-character-Part-2#uo-getfireresist) — 現在のキャラクターの抵抗フィールド (火) を読み取ります。
- [UO.GetFlags](JA-UO-Topic-items#uo-getflags) — ローカルの既知のオブジェクトから Entity.Flags ビットマスクを読み取ります。
- [UO.GetFlying](JA-UO-Topic-character-Part-2#uo-getflying) — キャラクターが現在飛行しているかどうかを確認します。これは通常、Gargoyle で必要です。たとえば、ルートを開始する前、またはフライトの有効化をリクエストする前です。 「私のキャラクターは今飛んでいますか?」という質問に答えます。議論なしで。このコマンドは状態を読み取るだけであり、キャラクターの飛行、着陸、移動を可能にするものではありません。
- [UO.GetFollowers](JA-UO-Topic-mobiles#uo-getfollowers) — キャラクターに次の飼い慣らされたクリーチャーまたは召喚されたクリーチャーのための十分なスペースがあるかどうかを事前に判断するのに役立ちます。 Followers は占有されている制御スロットを示し、FollowersMax はその合計制限を示します。これは近くにいる動物の数や移動コマンドFollowではありません。
- [UO.GetFollowersMax](JA-UO-Topic-mobiles#uo-getfollowersmax) — キャラクターに次の飼い慣らされたクリーチャーまたは召喚されたクリーチャーのための十分なスペースがあるかどうかを事前に判断するのに役立ちます。 Followers は占有されている制御スロットを示し、FollowersMax はその合計制限を示します。これは近くにいる動物の数や移動コマンドFollowではありません。
- [UO.GetFoundedText](JA-UO-Topic-journal#uo-getfoundedtext) — 選択したログ エントリのテキストを返します。
- [UO.GetFoundedTextColor](JA-UO-Topic-journal#uo-getfoundedtextcolor) — 選択したログエントリの色を返します。
- [UO.GetFoundedTextID](JA-UO-Topic-journal#uo-getfoundedtextid) — 一致した検索パターンの代替の番号を返します。
- [UO.GetFoundedTextIndex](JA-UO-Topic-journal#uo-getfoundedtextindex) — 選択したエントリがまだログに保存されている場合は、そのエントリの現在のインデックスを返します。
- [UO.GetFoundedTextSerial](JA-UO-Topic-journal#uo-getfoundedtextserial) — 選択した日記エントリの作成者 serial を返します。
- [UO.GetFoundedTextTimer](JA-UO-Topic-journal#uo-getfoundedtexttimer) — 選択したログ エントリのミリ秒のタイムスタンプを返します。
- [UO.GetFoundItems](JA-UO-Topic-search-Part-2#uo-getfounditems) — 最後の通常検索のリスト ID のコピーを作成します。
- [UO.GetFrozen](JA-UO-Topic-character-Part-2#uo-getfrozen) — クライアントが認識しているキャラクターの麻痺フラグを確認します。
- [UO.GetGlobal](JA-UO-Topic-profiles-configuration#uo-getglobal) — スクリプトとプロファイルで共有する文字列をキーで読みます。
- [UO.GetGlobalShared](JA-API-UO-GetGlobalShared) — スクリプトとプロファイルで共有する文字列をキーで読みます。
- [UO.GetGold](JA-UO-Topic-character-Part-2#uo-getgold) — 現在のキャラクターのステータスからゴールドの量を読み取ります。
- [UO.GetGraphic](JA-UO-Topic-items#uo-getgraphic) — 項目の graphic または文字の body を読み取り、16 進数のテキストで返します。
- [UO.GetGump](JA-UO-Topic-gumps#uo-getgump) — 選択したサーバーガンプの 1 つのフィールドを読み取ります。ウィンドウ セレクターを明示的に設定できます。
- [UO.GetGumpButtonsDescription](JA-UO-Topic-gumps#uo-getgumpbuttonsdescription) — 通常のサーバーのガンプ ボタンの説明を返します。
- [UO.GetGumpCount](JA-UO-Topic-gumps#uo-getgumpcount) — 短縮版 GetGumpsCount: アクティブなサーバーガンプの数。
- [UO.GetGumpFullLines](JA-UO-Topic-gumps#uo-getgumpfulllines) — ネストされたサーバーガンプを含む、すべての生きている要素の説明を返します。
- [UO.GetGumpID](JA-UO-Topic-gumps#uo-getgumpid) — サーバーの Gump インデックスから GumpID ウィンドウ タイプ ID を読み取ります。
- [UO.GetGumpInfo](JA-UO-Topic-gumps#uo-getgumpinfo) — 単一サーバーガンプの識別子と要素の一貫したスナップショットを返します。
- [UO.GetGumpsCount](JA-UO-Topic-gumps#uo-getgumpscount) — アクティブなサーバーのガンプの数を返します。
- [UO.GetGumpSerial](JA-UO-Topic-gumps#uo-getgumpserial) — サーバーガンプインデックスによってserial​​インスタンス/ウィンドウ所有者を読み取ります。
- [UO.GetGumpShortLines](JA-UO-Topic-gumps#uo-getgumpshortlines) — サーバーガンプのテキスト要素とボタンの説明を返します。
- [UO.GetGumpTextLines](JA-UO-Topic-gumps#uo-getgumptextlines) — ラベル、HTML、入力フィールド、およびサーバー ガンプ スイッチのラベル​​の空でないテキストを返します。
- [UO.GetHidden](JA-UO-Topic-character-Part-2#uo-gethidden) — キャラクターのステルス性をテストします。
- [UO.GetHP](JA-UO-Topic-character-Part-2#uo-gethp) — ローカル モデルから現在の健全性を読み取ります。
- [UO.GetIgnoreList](JA-UO-Topic-search-Part-2#uo-getignorelist) — Ignore を介して serial フィルターに追加された特定の ID を表示します。どのアイテムがすでに処理され、再検索から除外されているかを確認するのに役立ちます。 AddIgnoreList の名前付きルール type/hue は、この配列には含まれません。
- [UO.GetInfo](JA-UO-Topic-diagnostics-introspection#uo-getinfo) — 正確な文字セレクターの文字名のみを返します。
- [UO.GetInt](JA-UO-Topic-character-Part-2#uo-getint) — キャラクターの現在の知能 (Intelligence、INT) を読み取ります。
- [UO.GetIntelligence](JA-UO-Topic-character-Part-2#uo-getintelligence) — キャラクターの現在の知能 (Intelligence、INT) を読み取ります。
- [UO.GetJournal](JA-UO-Topic-journal#uo-getjournal) — 現在のインデックスにある行のテキストを読み取り、GetFoundedText/Line* のそのエントリを選択します。
- [UO.GetJournalColor](JA-UO-Topic-journal#uo-getjournalcolor) — 選択したエントリを変更せずに、現在のインデックスにある行の hue フィールドを読み取ります。
- [UO.GetJournalSerial](JA-UO-Topic-journal#uo-getjournalserial) — 選択したエントリを変更せずに、現在のインデックスにある行の serial フィールドを読み取ります。
- [UO.GetLandscapeTile](JA-UO-Topic-world-geometry#uo-getlandscapetile) — 現在のカードの 1 つのセルのランドを読み取ります。
- [UO.GetLandTileAt](JA-UO-Topic-world-geometry#uo-getlandtileat) — 選択したセルの拡張土地レコードを返します。
- [UO.GetLandTileData](JA-UO-Topic-world-geometry#uo-getlandtiledata) — タイルデータから拡張土地参照​​レコードを読み取ります。
- [UO.GetLandTilesArray](JA-UO-Topic-world-geometry#uo-getlandtilesarray) — 長方形内のgraphic/typeにある土地タイルを検索します。
- [UO.GetLandTilesArrayEx](JA-UO-Topic-world-geometry#uo-getlandtilesarrayex) — 長方形内のgraphic/typeにある土地タイルを検索します。
- [UO.GetLastMenuItems](JA-UO-Topic-menus-context-menus#uo-getlastmenuitems) — すでに開いている古いサーバーメニューの項目を読み取ります。
- [UO.GetLayer](JA-UO-Topic-items#uo-getlayer) — アイテムの装備レイヤー名を読みます。
- [UO.GetLayerCount](JA-UO-Topic-world-geometry#uo-getlayercount) — 1 つのセル内の地球以外のジオメトリ レコードをカウントします。
- [UO.GetLife](JA-UO-Topic-character-Part-2#uo-getlife) — ローカル モデルから現在の健全性を読み取ります。
- [UO.GetLocked](JA-UO-Topic-items#uo-getlocked) — mobile 麻痺をチェックします。
- [UO.GetLuck](JA-UO-Topic-character-Part-2#uo-getluck) — キャラクターのステータスカウンター、つまり幸運ポイントを読み取ります。
- [UO.GetMana](JA-UO-Topic-character-Part-2#uo-getmana) — ローカルモデルから現在のマナを読み取ります。
- [UO.GetMapCell](JA-UO-Topic-world-geometry#uo-getmapcell) — 1 つのマップ スクエア内のgraphic、高さ、および土地フラグを読み取ります。
- [UO.GetMaxHP](JA-UO-Topic-character-Part-2#uo-getmaxhp) — ローカル モデルから最大健全性を読み取ります。
- [UO.GetMaxLife](JA-UO-Topic-character-Part-2#uo-getmaxlife) — ローカル モデルから最大健全性を読み取ります。
- [UO.GetMaxMana](JA-UO-Topic-character-Part-2#uo-getmaxmana) — ローカルモデルから最大マナを読み取ります。
- [UO.GetMaxStam](JA-UO-Topic-character-Part-2#uo-getmaxstam) — ローカル モデルから最大耐久性を読み取ります。
- [UO.GetMaxStamina](JA-UO-Topic-character-Part-2#uo-getmaxstamina) — ローカル モデルから最大耐久性を読み取ります。
- [UO.GetMaxWeight](JA-UO-Topic-character-Part-2#uo-getmaxweight) — キャラクターのステータスカウンター（石の最大重量）を読み取ります。
- [UO.GetMenuItems](JA-UO-Topic-menus-context-menus#uo-getmenuitems) — すでに開いている古いサーバーメニューの項目を読み取ります。
- [UO.GetMenuItemsEx](JA-UO-Topic-menus-context-menus#uo-getmenuitemsex) — すでに開いている古いサーバーメニューの項目を読み取ります。
- [UO.GetMobile](JA-UO-Topic-mobiles#uo-getmobile) — 物件の記録を1件ずつコンパクトにまとめたID。
- [UO.GetMobiles](JA-UO-Topic-mobiles#uo-getmobiles) — 一致するロードされた文字/NPC の配列 ID を取得します。これは、スクリプトが複数のターゲットをチェックする必要がある場合、独自のターゲットを選択する場合、環境を計算する場合、またはアクションの前に独自の条件を追加する必要がある場合に必要です。
- [UO.GetMultiAllParts](JA-UO-Topic-multis-houses#uo-getmultiallparts) — ある家のコンポーネントの記録を読み取ります。
- [UO.GetMultiPartsAtPosition](JA-UO-Topic-multis-houses#uo-getmultipartsatposition) — 指定されたワールド セル内の家のコンポーネントを読み取ります。
- [UO.GetMultis](JA-UO-Topic-multis-houses#uo-getmultis) — クライアントによってホーム/マルチとして認識されるロードされたオブジェクトのリスト。
- [UO.GetName](JA-UO-Topic-items#uo-getname) — クライアントが知っているアイテムまたはキャラクターの名前を読み取ります。
- [UO.GetNextStepZ](JA-UO-Topic-world-geometry#uo-getnextstepz) — 指定された方向の次のステップの推定高さを計算します。
- [UO.GetNotoriety](JA-UO-Topic-mobiles#uo-getnotoriety) — クライアントモデルからキャラクターの評判を読み取ります。
- [UO.GetParalisa](JA-UO-Topic-character-Part-2#uo-getparalisa) — クライアントが認識しているキャラクターの麻痺フラグを確認します。
- [UO.GetParalysed](JA-UO-Topic-character-Part-2#uo-getparalysed) — クライアントが認識しているキャラクターの麻痺フラグを確認します。
- [UO.GetParalyzed](JA-UO-Topic-character-Part-2#uo-getparalyzed) — クライアントが認識しているキャラクターの麻痺フラグを確認します。
- [UO.GetParent](JA-UO-Topic-containers#uo-getparent) — 項目の直接の親を読み取ります。
- [UO.GetPathArray](JA-UO-Topic-movement#uo-getpatharray) — 移動を実行せずに、キャラクターの現在位置から X/Y までのパスを返します。
- [UO.GetPathArray3D](JA-UO-Topic-movement#uo-getpatharray3d) — 高さ制御と追加のフィルターを使用して、世界の 2 点間の完全なパスの配列を計算します。
- [UO.GetPauseScriptOnDisconnectStatus](JA-UO-Topic-scripts-runtime#uo-getpausescriptondisconnectstatus) — 現在の C# 実行所有者の切断時一時停止ポリシーを読み取ります。
- [UO.GetPetsCurrent](JA-UO-Topic-mobiles#uo-getpetscurrent) — キャラクターに次の飼い慣らされたクリーチャーまたは召喚されたクリーチャーのための十分なスペースがあるかどうかを事前に判断するのに役立ちます。 Followers は占有されている制御スロットを示し、FollowersMax はその合計制限を示します。これは近くにいる動物の数や移動コマンドFollowではありません。
- [UO.GetPetsMax](JA-UO-Topic-mobiles#uo-getpetsmax) — キャラクターに次の飼い慣らされたクリーチャーまたは召喚されたクリーチャーのための十分なスペースがあるかどうかを事前に判断するのに役立ちます。 Followers は占有されている制御スロットを示し、FollowersMax はその合計制限を示します。これは近くにいる動物の数や移動コマンドFollowではありません。
- [UO.GetPhysicalResist](JA-UO-Topic-character-Part-2#uo-getphysicalresist) — 現在のキャラクターの抵抗フィールド (物理的な鎧/抵抗) を読み取ります。
- [UO.GetPing](JA-UO-Topic-client-connection#uo-getping) — ゲームサーバーの応答遅延を読み取ります。引数を指定しないと、最後の次元が使用されます。タイムアウトを指定すると、新しい応答が要求されます。
- [UO.GetPlayerStatusText](JA-UO-Topic-character-Part-2#uo-getplayerstatustext) — オブジェクトの名前と状態の短いテキストを生成します。
- [UO.GetPoisoned](JA-UO-Topic-character-Part-2#uo-getpoisoned) — キャラクターの毒状態をチェックします。
- [UO.GetPoisonResist](JA-UO-Topic-character-Part-2#uo-getpoisonresist) — 現在のキャラクターの抵抗フィールド「毒」を読み取ります。
- [UO.GetPrice](JA-UO-Topic-shops-vendors#uo-getprice) — クライアントに知られている serial アイテムの Item.Price を読み取ります。
- [UO.GetProfile](JA-UO-Topic-profiles-configuration#uo-getprofile) — サーバーがプロファイル ウィンドウに送信する公開文字の説明を読み取ります。メモを読んだり、選択したキャラクターの説明文を検索したりするのに便利です。これらはマネージャーのプロファイル設定ではありません。
- [UO.GetQuantity](JA-UO-Topic-items#uo-getquantity) — 1 つのアイテムスタック内のユニット数を読み取ります。
- [UO.GetQuestArrow](JA-UO-Topic-quests-virtues#uo-getquestarrow) — サーバータスクの矢印の位置を読み取ります。サーバーから受け取った矢印がどこを指しているかをスクリプトが認識できるようにします。コマンド Track は読み取られません。
- [UO.GetRace](JA-UO-Topic-character-Part-2#uo-getrace) — クライアントモデルからキャラクターの種族を読み取ります。
- [UO.GetResist](JA-UO-Topic-character-Part-2#uo-getresist) — 数値または文字列セレクターを使用して、キャラクターの抵抗の 1 つを読み取ります。
- [UO.GetResistCold](JA-UO-Topic-character-Part-2#uo-getresistcold) — 現在のキャラクターの抵抗フィールド「冷気」を読み取ります。
- [UO.GetResistEnergy](JA-UO-Topic-character-Part-2#uo-getresistenergy) — 現在のキャラクターの抵抗フィールド、つまりエネルギーを読み取ります。
- [UO.GetResistFire](JA-UO-Topic-character-Part-2#uo-getresistfire) — 現在のキャラクターの抵抗フィールド (火) を読み取ります。
- [UO.GetResistPhysical](JA-UO-Topic-character-Part-2#uo-getresistphysical) — 現在のキャラクターの抵抗フィールド (物理的な鎧/抵抗) を読み取ります。
- [UO.GetResistPoison](JA-UO-Topic-character-Part-2#uo-getresistpoison) — 現在のキャラクターの抵抗フィールド「毒」を読み取ります。
- [UO.GetRun](JA-UO-Topic-movement#uo-getrun) — 最後に知られた方向 mobile の実行フラグをチェックします。
- [UO.GetRunMountTimer](JA-UO-Topic-movement#uo-getrunmounttimer) — 馬の 1 つの走行ステップの設定された間隔をミリ秒単位で表示します。モードを確認したり、タイミングを予測したり、一時的に減速する前に設定を保存したりするのに役立ちます。
- [UO.GetRunUnMountTimer](JA-UO-Topic-movement#uo-getrununmounttimer) — 設定された 1 歩行ステップの間隔をミリ秒単位で表示します。モードを確認したり、タイミングを予測したり、一時的に減速する前に設定を保存したりするのに役立ちます。
- [UO.GetScriptName](JA-UO-Topic-scripts-runtime#uo-getscriptname) — アクティブな実行の表示名を読み取ります。
- [UO.GetScriptPath](JA-UO-Topic-scripts-runtime#uo-getscriptpath) — アクティブな起動ソース ファイルのパスを読み取ります。
- [UO.GetScriptsCount](JA-UO-Topic-scripts-runtime#uo-getscriptscount) — このクライアントでのアクティブな実行をカウントします。
- [UO.GetScriptsList](JA-UO-Topic-scripts-runtime#uo-getscriptslist) — 現在の数値スクリプトインデックスを返します。
- [UO.GetScriptState](JA-UO-Topic-scripts-runtime#uo-getscriptstate) — 実行ステータスをインデックスで読み取ります。
- [UO.GetSerial](JA-UO-Topic-items#uo-getserial) — オブジェクト名をその serial に解決し、serial を 16 進文字列としてフォーマットします。
- [UO.GetSex](JA-UO-Topic-character-Part-3#uo-getsex) — クライアントモデルから性別と人種のコードを読み取ります。
- [UO.GetShopList](JA-UO-Topic-shops-vendors#uo-getshoplist) — NPC 販売者の最後のアクティブなオファーの製品を読み取ります。購入または販売する前に、種類、数量、価格を確認できます。
- [UO.GetSkillCap](JA-UO-Topic-skills#uo-getskillcap) — サーバーから受信したスキル制限を読み取ります。
- [UO.GetSkillCurrentValue](JA-UO-Topic-skills#uo-getskillcurrentvalue) — 修飾子付きのスキルの実効値を読み取ります。
- [UO.GetSkillLockState](JA-UO-Topic-skills#uo-getskilllockstate) — ローカルスキルチェンジモードを読み込みます。
- [UO.GetSkillValue](JA-UO-Topic-skills#uo-getskillvalue) — 修飾子なしでスキルの基本値を読み取ります。
- [UO.GetStam](JA-UO-Topic-character-Part-3#uo-getstam) — ローカルモデルから現在のスタミナを読み取ります。
- [UO.GetStamina](JA-UO-Topic-character-Part-3#uo-getstamina) — ローカルモデルから現在のスタミナを読み取ります。
- [UO.GetStaticArt](JA-UO-Topic-world-geometry#uo-getstaticart) — インストールされている Ultima Online グラフィック ファイルから 1 つのグラフィック イメージを取得し、それを BMP 形式でメモリに返します。ゲーム リソース、アイコン サイズの確認、ピクセル カラーの読み取り、アイテムのカラー バージョンの比較に役立ちます。コマンド自体は、ウィンドウを開いたり、ファイルを保存したり、ワールド内のアイテムを検索したりしません。
- [UO.GetStaticTileAt](JA-UO-Topic-world-geometry#uo-getstatictileat) — 選択したセルの地上 1 レコードの拡張レコードを返します。
- [UO.GetStaticTileData](JA-UO-Topic-world-geometry#uo-getstatictiledata) — タイルデータから静的拡張参照エントリ graphic を読み取ります。
- [UO.GetStaticTiles](JA-UO-Topic-world-geometry#uo-getstatictiles) — 現在のマップの 1 つのセルの地上のエントリを読み取ります。
- [UO.GetStaticTilesArray](JA-UO-Topic-world-geometry#uo-getstatictilesarray) — 四角形内のgraphic/type によって静的/マルチ/アイテムのエントリを検索します。
- [UO.GetStaticTilesArrayEx](JA-UO-Topic-world-geometry#uo-getstatictilesarrayex) — 四角形内のgraphic/type によって静的/マルチ/アイテムのエントリを検索します。
- [UO.GetStatLockState](JA-UO-Topic-character-Part-3#uo-getstatlockstate) — ローカル特性変更モードを読み出します。
- [UO.GetStatus](JA-UO-Topic-character-Part-3#uo-getstatus) — 指定されたmobileのステータスに関するサーバーリクエストを送信します。
- [UO.GetStr](JA-UO-Topic-character-Part-3#uo-getstr) — キャラクターの現在のパワー（Strength、Str）を読み取ります。
- [UO.GetStrength](JA-UO-Topic-character-Part-3#uo-getstrength) — キャラクターの現在のパワー（Strength、Str）を読み取ります。
- [UO.GetSurfaceZ](JA-UO-Topic-world-geometry#uo-getsurfacez) — セル内の地表の平均高さを読み取ります。
- [UO.GetTileFlags](JA-UO-Topic-world-geometry#uo-gettileflags) — プロパティ ビットマスク graphic をタイルデータ エントリから読み取ります。
- [UO.GetTileHeight](JA-UO-Topic-world-geometry#uo-gettileheight) — tiledata エントリから高さ graphic を読み取ります。
- [UO.GetTileLayer](JA-UO-Topic-world-geometry#uo-gettilelayer) — タイルデータエントリから機器レイヤー番号を読み取ります。
- [UO.GetTileName](JA-UO-Topic-world-geometry#uo-gettilename) — tiledata エントリから名前 graphic を読み取ります。
- [UO.GetTileXYM](JA-UO-Topic-world-geometry#uo-gettilexym) — 現在ロードされているゲーム カードのセルのオブジェクト チェーンから、一致する graphic ID を読み取ります。
- [UO.GetTitle](JA-UO-Topic-character-Part-3#uo-gettitle) — クライアントが知っているキャラクターのタイトルを読み取ります。たとえば、名前の後の職業や署名などです。
- [UO.GetTooltip](JA-UO-Topic-items#uo-gettooltip) — 完成したオブジェクトのプロパティ テキストを OPL から読み取ります。 GetTooltip と GetCliloc は同義語です。
- [UO.GetTooltipRec](JA-UO-Topic-items#uo-gettooltiprec) — 構造化プロパティ: cliloc ID および各エントリのパラメータ OPL を読み取ります。
- [UO.GetTradeContainer](JA-UO-Topic-trade#uo-gettradecontainer) — 2 つの交換コンテナのうちの 1 つの数値 serial を返します。
- [UO.GetTradeOpponent](JA-UO-Topic-trade#uo-gettradeopponent) — パートナーキャラクターの数値serialを返します。
- [UO.GetTradeOpponentName](JA-UO-Topic-trade#uo-gettradeopponentname) — 交換ウィンドウとともに受け取ったパートナー名を返します。
- [UO.GetType](JA-UO-Topic-items#uo-gettype) — 項目の数値 graphic または文字の body を読み取ります。
- [UO.GetUserCodepage](JA-UO-Topic-localization#uo-getusercodepage) — プロファイル設定を読み取らずに、Encoding.Default.CodePage を返します。
- [UO.GetUserStatic](JA-UO-Topic-world-geometry#uo-getuserstatic) — 保存されたユーザー静的レコードを読み取ります。
- [UO.GetUserStatics](JA-UO-Topic-world-geometry#uo-getuserstatics) — 状態を読み取ります。UserStatics。
- [UO.GetWalkMountTimer](JA-UO-Topic-movement#uo-getwalkmounttimer) — 馬に乗って歩く 1 歩の設定された間隔をミリ秒単位で表示します。モードを確認したり、タイミングを予測したり、一時的に減速する前に設定を保存したりするのに役立ちます。
- [UO.GetWalkUnmountTimer](JA-UO-Topic-movement#uo-getwalkunmounttimer) — 設定された 1 歩行ステップの間隔をミリ秒単位で表示します。モードを確認したり、タイミングを予測したり、一時的に減速する前に設定を保存したりするのに役立ちます。
- [UO.GetWeaponAbilities](JA-UO-Topic-combat#uo-getweaponabilities) — Bridge は Player.Abilities を読み取り、((byte)value & 0x7F) ​​を適用し、正の ID を元の順序で保存します。
- [UO.GetWeight](JA-UO-Topic-character-Part-3#uo-getweight) — キャラクターのステータスカウンター、つまり現在の石の重量を読み取ります。
- [UO.GetWord](JA-UO-Topic-files-json-data#uo-getword) — テキストから単一の単語またはフィールドを取得します。座標、優先順位のリスト、または保存されたスクリプト設定を解析するのに役立ちます。
- [UO.GetWordCount](JA-UO-Topic-files-json-data#uo-getwordcount) — 空ではないテキストフィールドをカウントします。解析する前に座標の数を確認し、リストの列挙の境界を決定できます。
- [UO.GetWorldCell](JA-UO-Topic-world-geometry#uo-getworldcell) — 選択したエリアの拡張地上レコード、地上レコード、およびロードされたワールド アイテムを読み取ります。
- [UO.GetWorldItems](JA-UO-Topic-search-Part-2#uo-getworlditems) — ワールド アイテムまたは選択したコンテナの配列 ID を返します。
- [UO.GetWorldNum](JA-UO-Topic-world-geometry#uo-getworldnum) — クライアントモデルから現在のカード番号を読み取ります。
- [UO.GetWorldTilesArray](JA-UO-Topic-world-geometry#uo-getworldtilesarray) — 選択したエリアの拡張地上レコード、地上レコード、およびロードされたワールド アイテムを読み取ります。
- [UO.GetX](JA-UO-Topic-world-geometry#uo-getx) — ロードされたオブジェクトまたは現在のキャラクターの X フィールドを読み取ります。
- [UO.GetY](JA-UO-Topic-world-geometry#uo-gety) — ロードされたオブジェクトまたは現在のキャラクターの Y フィールドを読み取ります。
- [UO.GetYellowBar](JA-UO-Topic-character-Part-3#uo-getyellowbar) — 黄色のヘルスバーフラグ mobile を確認します。
- [UO.GetZ](JA-UO-Topic-world-geometry-Part-2#uo-getz) — ロードされたオブジェクトまたは現在のキャラクターの Z フィールドを読み取ります。
- [UO.GListClear](JA-UO-Topic-profiles-configuration#uo-glistclear) — 新しい一連のアクションの前に、一時リスト全体をクリアします。
- [UO.GListGet](JA-UO-Topic-profiles-configuration#uo-glistget) — ルールまたはカウンター名によって一時リストから値を読み取ります。
- [UO.GListPosName](JA-UO-Topic-profiles-configuration#uo-glistposname) — レコード名をその位置で読み取り、ルールを列挙します。
- [UO.GListPosValue](JA-UO-Topic-profiles-configuration#uo-glistposvalue) — 事前に設定されたリストから、graphic などの位置に基づいてエントリの値を読み取ります。
- [UO.GListSet](JA-UO-Topic-profiles-configuration#uo-glistset) — 名前付きの値を一時リストに書き込みます: 例: graphic 戦利品ルールやアイテム処理カウンター。
- [UO.GListSize](JA-UO-Topic-profiles-configuration#uo-glistsize) — 一時リスト内の名前付きエントリをカウントして、空かどうかを確認したり、ブルート フォースを制限したりします。
- [UO.GlobalChatActiveChannel](JA-UO-Topic-speech-chat#uo-globalchatactivechannel) — ChatManager.CurrentChannelName を読み取ります。
- [UO.GlobalChatChannelsList](JA-UO-Topic-speech-chat#uo-globalchatchannelslist) — Bridge は ChatManager.Channels.Keys.OrderBy(name => name) を返します。
- [UO.GlobalChatJoinChannel](JA-UO-Topic-speech-chat#uo-globalchatjoinchannel) — グローバル チャット チャネルへの参加を要求します。
- [UO.GlobalChatLeaveChannel](JA-UO-Topic-speech-chat#uo-globalchatleavechannel) — グローバル チャット チャネルからの退出を要求します。
- [UO.GlobalChatSendMsg](JA-UO-Topic-speech-chat#uo-globalchatsendmsg) — グローバル チャットにメッセージを送信します。
- [UO.Gold](JA-UO-Topic-character-Part-3#uo-gold) — 現在のキャラクターのステータスからゴールドの量を読み取ります。
- [UO.Grab](JA-UO-Topic-items#uo-grab) — アイテムを指定/受信コンテナに転送するか、アイテム選択を開きます。
- [UO.Ground](JA-UO-Topic-containers#uo-ground) — 検索コンテナパラメータまたは転送先の特別なランド指定子を返します。
- [UO.GumpAutoCheckBox](JA-UO-Topic-gumps#uo-gumpautocheckbox) — 最初の適切なサーバーガンプで要素の値を 1 回設定します。要素がまだ存在しない場合は、待ち時間が節約されます。
- [UO.GumpAutoRadiobutton](JA-UO-Topic-gumps#uo-gumpautoradiobutton) — 最初の適切なサーバーガンプで要素の値を 1 回設定します。要素がまだ存在しない場合は、待ち時間が節約されます。
- [UO.GumpAutoTextEntry](JA-UO-Topic-gumps#uo-gumpautotextentry) — 最初の適切なサーバーガンプで要素の値を 1 回設定します。要素がまだ存在しない場合は、待ち時間が節約されます。
- [UO.GumpExists](JA-UO-Topic-gumps#uo-gumpexists) — 1 つのセレクターまたは正確なペア serial/GumpID を使用して、サーバー Gump の存在を確認します。
- [UO.GumpObject](JA-UO-Topic-gumps#uo-gumpobject) — 後続の呼び出しのために既存のサーバー ガンプを選択します。

<a name="uo-letter-h"></a>

## H

- [UO.Help](JA-UO-Topic-diagnostics-introspection#uo-help) — C# Scripts IDE のローカルヒントを表示します。
- [UO.HelpRequest](JA-UO-Topic-client-ui#uo-helprequest) — サーバーのヘルプ メニューを要求します。
- [UO.Hex2Int](JA-UO-Topic-conversion-compatibility#uo-hex2int) — 数値または数値テキストを int に変換します。
- [UO.Hidden](JA-UO-Topic-character-Part-3#uo-hidden) — キャラクターのステルス性をテストします。
- [UO.Hide](JA-UO-Topic-client-ui#uo-hide) — Hide は読み込み済みの物件をローカルで隠し、Hiding スキルは使いません。Resend/Resync はこの状態を解除し、元の描画状態を戻します。繰り返し Hide した場合も同じです。物件情報やサーバーの Hidden フラグは変わりません。
- [UO.HighJournal](JA-UO-Topic-journal#uo-highjournal) — 利用可能な最大のログ インデックスを返します。
- [UO.HP](JA-UO-Topic-character-Part-3#uo-hp) — ローカル モデルから現在の健全性を読み取ります。
- [UO.HTTP_Body](JA-UO-Topic-http#uo-http_body) — このスクリプトの最後の HTTP 応答のテキストを読み取ります。たとえば、HTTP_Get の後、設定を使用して JSON を解析したり、サービスの応答を予期される文字列と比較したりできます。読み取り自体はネットワークに送信されません。
- [UO.HTTP_Get](JA-UO-Topic-http#uo-http_get) — HTTP/HTTPS にデータをロードします。サービスからの設定の読み取りまたはファイルの受信に適しています。ゲーム接続を管理したり、ダウンロードしたコードを実行したりしません。
- [UO.HTTP_Header](JA-UO-Topic-http#uo-http_header) — このスクリプトの最後の HTTP 応答のヘッダー (Content-Type など) を読み取り、宣言されたデータ形式を調べます。これは、応答本文、要求ヘッダー、または数値コード HTTP ではありません。
- [UO.HTTP_Post](JA-UO-Topic-http#uo-http_post) — POST メソッドを使用してテキストを HTTP サービスに送信し、応答テキストを返します。たとえば、スクリプトでルートの停止を報告できます。これは既成の Telegram/Discord コマンドではありません。プロトコル、認証、およびリクエスト形式は個別のサポートが必要です。

<a name="uo-letter-i"></a>

## I

- [UO.Ignore](JA-UO-Topic-search-Part-2#uo-ignore) — 通常の検索無視リストに serial を追加または削除します。
- [UO.IgnoreDistanceCheck](JA-UO-Topic-gameplay-settings#uo-ignoredistancecheck) — 引数なしで読み取り、引数を1つ指定して変更 — ローカル距離確認の省略.
- [UO.IgnoreOff](JA-UO-Topic-search-Part-2#uo-ignoreoff) — 通常の無視リストから 1 つの serial を削除します。
- [UO.IgnoreReset](JA-UO-Topic-search-Part-2#uo-ignorereset) — 無視されたserialの通常リストをクリアします。
- [UO.IgnoreStaminaCheck](JA-UO-Topic-gameplay-settings#uo-ignorestaminacheck) — 引数なしで読み取り、引数を1つ指定して変更 — ローカルスタミナ閾値の省略.
- [UO.Info](JA-UO-Topic-diagnostics-introspection#uo-info) — 読み込み済みのアイテムや生き物の情報を表示します。スクリプトにはテキストを返します。
- [UO.InfoColor](JA-UO-Topic-diagnostics-introspection#uo-infocolor) — アイテムやキャラクターの色を調べます。引数がなければ、チャットでは対象を選び、スクリプトでは最後の対象を読みます。
- [UO.InfoFindList](JA-UO-Topic-search-Part-2#uo-infofindlist) — 保存した検索リストの項目と件数を表示します。
- [UO.InfoGump](JA-UO-Topic-diagnostics-introspection#uo-infogump) — ID またはインデックスでゲームウィンドウを調べます。引数がなければ最後のウィンドウを選びます。
- [UO.InfoGumps](JA-UO-Topic-diagnostics-introspection#uo-infogumps) — 開いているゲームウィンドウを一覧表示します。
- [UO.InfoTile](JA-UO-Topic-diagnostics-introspection#uo-infotile) — マップのマスの情報を読みます。引数のないスクリプトでは足元のマスを読みます。
- [UO.Inj2EUO](JA-UO-Topic-conversion-compatibility#uo-inj2euo) — EasyUO の 32 ビット数値 serial を文字 A..Z でエンコードします。
- [UO.InJournal](JA-UO-Topic-journal#uo-injournal) — ローカル ログでメッセージを検索し、見つかったレコードをそのフィールドとともに保存します。
- [UO.InJournalBetweenTimes](JA-UO-Topic-journal#uo-injournalbetweentimes) — 2 つの実行タイムスタンプ間の文字列を検索し、一致する最新のエントリを保存します。
- [UO.InParty](JA-UO-Topic-party#uo-inparty) — クライアントのパーティー ステータスに基づいて、現在のグループの存在を確認します。
- [UO.Int](JA-UO-Topic-character-Part-3#uo-int) — キャラクターの現在の知能 (Intelligence、INT) を読み取ります。
- [UO.Int2Hex](JA-UO-Topic-conversion-compatibility#uo-int2hex) — int を 16 進数の serial 文字列としてフォーマットします。
- [UO.Intelligence](JA-UO-Topic-character-Part-3#uo-intelligence) — キャラクターの現在の知能 (Intelligence、INT) を読み取ります。
- [UO.InviteToParty](JA-UO-Topic-party#uo-invitetoparty) — キャラクターをグループに参加させるための招待をリクエストします。
- [UO.IsActiveSpellAbility](JA-UO-Topic-magic#uo-isactivespellability) — サーバーが選択した能力/呪文のアクティブ状態を報告したかどうかを確認します。チャネリングされたアビリティを再アクティブ化する前に役立ちます。何もオンにせず、ターゲットをキャストしたり選択したりしません。
- [UO.IsAlive](JA-UO-Topic-character-Part-3#uo-isalive) — 死の兆候のないオブジェクトの存在を確認します。
- [UO.IsContainer](JA-UO-Topic-containers#uo-iscontainer) — ロードされたアイテムのグラフィック タイプのタイルデータ内のコンテナ フラグを確認します。
- [UO.IsDead](JA-UO-Topic-character-Part-3#uo-isdead) — キャラクターの死亡を確認します。
- [UO.IsFemale](JA-UO-Topic-character-Part-3#uo-isfemale) — 女性の性別属性 mobile を確認します。
- [UO.IsFlying](JA-UO-Topic-character-Part-3#uo-isflying) — キャラクターが現在飛行しているかどうかを確認します。これは通常、Gargoyle で必要です。たとえば、ルートを開始する前、またはフライトの有効化をリクエストする前です。 「私のキャラクターは今飛んでいますか?」という質問に答えます。議論なしで。このコマンドは状態を読み取るだけであり、キャラクターの飛行、着陸、移動を可能にするものではありません。
- [UO.IsFrozen](JA-UO-Topic-character-Part-3#uo-isfrozen) — クライアントが認識しているキャラクターの麻痺フラグを確認します。
- [UO.IsGump](JA-UO-Topic-gumps#uo-isgump) — 少なくとも 1 つのアクティブなサーバー ガンプがあるかどうかを確認します。
- [UO.IsGumpCanBeClosed](JA-UO-Topic-gumps#uo-isgumpcanbeclosed) — サーバーガンプをローカルで右クリックして閉じることが許可されているかどうかを確認します。
- [UO.IsHidden](JA-UO-Topic-character-Part-3#uo-ishidden) — キャラクターのステルス性をテストします。
- [UO.IsHouse](JA-UO-Topic-multis-houses#uo-ishouse) — ロードされたオブジェクト (家、船、または別のマルチタイル構造物) のマルチ フラグを確認します。
- [UO.IsMineTile](JA-UO-Topic-world-geometry-Part-2#uo-isminetile) — セルの特性をローカル マップ データと照合してチェックします。
- [UO.IsMovable](JA-UO-Topic-items#uo-ismovable) — クラシック UO 選択ルールを使用して、既知のアイテムの移植性のローカルな兆候をチェックします。
- [UO.IsMoving](JA-UO-Topic-movement#uo-ismoving) — クライアントのマップ上でキャラクターの現在の移動状態を取得します。
- [UO.IsNPC](JA-UO-Topic-mobiles#uo-isnpc-explicit) — 指定の ID が読み込み済みの生き物またはプレイヤーかを調べます。
- [UO.IsNpc](JA-UO-Topic-mobiles#uo-isnpc) — 生き物やプレイヤーが読み込み済みかを調べます。引数がなければ自分を調べます。
- [UO.IsObjectExists](JA-UO-Topic-items#uo-isobjectexists) — クライアントのローカル環境に削除されていないオブジェクトが存在するかどうかを確認します。
- [UO.IsOnline](JA-UO-Topic-client-connection#uo-isonline) — 現在のセッションがゲーム ワールド内にあるかどうか、およびそのゲーム接続が開いているかどうかを確認します。キャラクターの行動前や入力待ちの際に使用します。
- [UO.IsParalysed](JA-UO-Topic-character-Part-3#uo-isparalysed) — クライアントが認識しているキャラクターの麻痺フラグを確認します。
- [UO.IsParalyzed](JA-UO-Topic-character-Part-3#uo-isparalyzed) — クライアントが認識しているキャラクターの麻痺フラグを確認します。
- [UO.IsPoisoned](JA-UO-Topic-character-Part-3#uo-ispoisoned) — キャラクターの毒状態をチェックします。
- [UO.IsRunning](JA-UO-Topic-movement#uo-isrunning) — 最後に知られた方向 mobile の実行フラグをチェックします。
- [UO.IsTrade](JA-UO-Topic-trade#uo-istrade) — 開いている安全な交換ウィンドウを確認します。
- [UO.IsTreeTile](JA-UO-Topic-world-geometry-Part-2#uo-istreetile) — セルの特性をローカル マップ データと照合してチェックします。
- [UO.IsWaitTargetActive](JA-UO-Topic-targeting#uo-iswaittargetactive) — 準備された応答がターゲット キューに残っているかどうかを確認します。
- [UO.IsWarMode](JA-UO-Topic-combat#uo-iswarmode) — 戦闘態勢mobileを確認します。
- [UO.IsWaterTile](JA-UO-Topic-world-geometry-Part-2#uo-iswatertile) — セルの特性をローカル マップ データと照合してチェックします。
- [UO.IsWorldCellPassable](JA-UO-Topic-world-geometry-Part-2#uo-isworldcellpassable) — 隣接するワールド セルへの 1 つの遷移をチェックし、高さとともに通過可能フラグを返します。
- [UO.IsYellowHits](JA-UO-Topic-character-Part-3#uo-isyellowhits) — 黄色のヘルスバーフラグ mobile を確認します。

<a name="uo-letter-j"></a>

## J

- [UO.Journal](JA-UO-Topic-journal#uo-journal) — 現在のインデックスにある行のテキストを読み取り、GetFoundedText/Line* のそのエントリを選択します。
- [UO.JournalColor](JA-UO-Topic-journal#uo-journalcolor) — 選択したエントリを変更せずに、現在のインデックスにある行の hue フィールドを読み取ります。
- [UO.JournalSerial](JA-UO-Topic-journal#uo-journalserial) — 選択したエントリを変更せずに、現在のインデックスにある行の serial フィールドを読み取ります。
- [UO.JournalTimer](JA-UO-Topic-journal#uo-journaltimer) — 選択したエントリを変更せずに、現在のインデックスにある行のタイムスタンプ フィールドを読み取ります。

<a name="uo-letter-k"></a>

## K

- [UO.KeepGumpOpen](JA-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) — ゲームウィンドウの表示維持.
- [UO.KeyPress](JA-UO-Topic-mouse-keyboard#uo-keypress) — 1 つ以上の仮想キーの押下を合成します。

<a name="uo-letter-l"></a>

## L

- [UO.LastAttack](JA-UO-Topic-combat#uo-lastattack) — 最後の攻撃ターゲットのserialを読み取ります。
- [UO.LastContainer](JA-UO-Topic-containers#uo-lastcontainer) — 最後のコンテナのserialを読み取ります。
- [UO.LastGump](JA-UO-Topic-gumps#uo-lastgump) — 選択したサーバーガンプの 1 つのフィールドを読み取ります。このスクリプトによって選択されたウィンドウ、または現在のリストの最後の要素を使用します。
- [UO.LastJournalMessage](JA-UO-Topic-journal#uo-lastjournalmessage) — 最新のローカル ログ エントリのテキストを読み取ります。
- [UO.LastMessage](JA-UO-Topic-journal#uo-lastmessage) — 最新のローカル ログ エントリのテキストを読み取ります。
- [UO.LastObject](JA-UO-Topic-items#uo-lastobject) — 最後に使用されたオブジェクトのserialを読み取ります。
- [UO.LastStatus](JA-UO-Topic-character-Part-3#uo-laststatus) — クライアントがステータスを受け入れた最後のオブジェクトの serial を返します。
- [UO.LastStatusX](JA-UO-Topic-character-Part-3#uo-laststatusx) — 最後に受け入れられたステータス オブジェクトの保存された X 座標を返します。
- [UO.LastStatusY](JA-UO-Topic-character-Part-3#uo-laststatusy) — 最後に受け入れられたステータス オブジェクトの保存された Y 座標を返します。
- [UO.LastStepQUsedDoor](JA-UO-Topic-movement#uo-laststepquseddoor) — 最後の StepQ コマンドのドア開放試行フラグを読み取るか、手動で変更します。
- [UO.LastTarget](JA-UO-Topic-targeting#uo-lasttarget) — 最後に保存されたターゲットオブジェクトのserialを読み取ります。
- [UO.LastTargetX](JA-UO-Topic-targeting#uo-lasttargetx) — 最後にターゲットを選択したときに保存された X 座標を読み取ります。
- [UO.LastTargetY](JA-UO-Topic-targeting#uo-lasttargety) — 最後にターゲットを選択したときに保存された Y 座標を読み取ります。
- [UO.LastTile](JA-UO-Topic-targeting#uo-lasttile) — 最後に保存されたタイル ターゲットを読み取ります。
- [UO.Launch](JA-UO-Topic-scripts-runtime#uo-launch) — Windows で外部プログラムを起動するか、文書を開きます。
- [UO.LClick](JA-UO-Topic-mouse-keyboard#uo-lclick) — マウスの 1 回のクリック (左ボタン) を合成します。
- [UO.LDblClick](JA-UO-Topic-mouse-keyboard#uo-ldblclick) — マウスのダブルクリック: 左ボタンを合成します。
- [UO.Life](JA-UO-Topic-character-Part-3#uo-life) — ローカル モデルから現在の健全性を読み取ります。
- [UO.Light](JA-UO-Topic-sound-visual-environment#uo-light) — クライアントの全体的な照明をローカルに設定します。
- [UO.LimitMove](JA-API-UO-LimitMove) — UO.LimitMove() は目的地までの最大タイル数を返します。UO.LimitMove(distance) は設定を変更して新しい値を返します。初期値は 2000。0 は距離制限なし、負数はエラーとなり設定を変更しません。
- [UO.LineCount](JA-UO-Topic-journal#uo-linecount) — 最後の検索から一致する行の数を読み取ります。
- [UO.LineID](JA-UO-Topic-journal#uo-lineid) — 選択した日記エントリの著者の数値 serial を返します。
- [UO.LineIndex](JA-UO-Topic-journal#uo-lineindex) — 選択したエントリがまだログに保存されている場合は、そのエントリの現在のインデックスを返します。
- [UO.LineMsgType](JA-UO-Topic-journal#uo-linemsgtype) — 選択したログ エントリのネットワーク メッセージ タイプを返します。
- [UO.LineName](JA-UO-Topic-journal#uo-linename) — 選択した日記エントリの著者名を返します。
- [UO.LineTextColor](JA-UO-Topic-journal#uo-linetextcolor) — 選択したログ エントリの数値の色を返します。
- [UO.LineTextFont](JA-UO-Topic-journal#uo-linetextfont) — 選択したログ エントリのフォントを返します。
- [UO.LineTime](JA-UO-Topic-journal#uo-linetime) — 選択したログ エントリのカレンダー タイムスタンプを返します。
- [UO.LineType](JA-UO-Topic-journal#uo-linetype) — 選択したログ エントリのテキスト カテゴリを返します。
- [UO.LoadHotkeys](JA-UO-Topic-profiles-configuration#uo-loadhotkeys) — 保存されたマクロとホットキーをロードします。
- [UO.LOSOptions](JA-UO-Topic-world-geometry-Part-2#uo-losoptions) — ローカルパラメータマスクLOSランタイムを読み取るか保存します。
- [UO.LowJournal](JA-UO-Topic-journal#uo-lowjournal) — 利用可能な最小のログ インデックスを返します。
- [UO.Luck](JA-UO-Topic-character-Part-3#uo-luck) — キャラクターのステータスカウンター、つまり幸運ポイントを読み取ります。

<a name="uo-letter-m"></a>

## M

- [UO.MakeFakeItem](JA-UO-Topic-items#uo-makefakeitem) — ローカル クライアント アイテムのみを作成または変更します。
- [UO.Mana](JA-UO-Topic-character-Part-3#uo-mana) — ローカルモデルから現在のマナを読み取ります。
- [UO.MassMove](JA-UO-Topic-items#uo-massmove) — 選択したタイプのアイテムの 1 回限りの一括転送を有効にします。 MassMove をアクティブ化した後、マウスで適切な項目を 1 つドラッグします。
- [UO.MassPriceMove](JA-UO-Topic-shops-vendors#uo-masspricemove) — ベンダーの在庫で自動価格設定を使用して、1 つの TYPE のアイテムを一括転送できます。ソースは最初の手動転送によって決定されます。各スタックは完全に転送され、1 つのアイテムとみなされます。価格要求の後、クライアントは応答し、それから初めてキューを続行します。
- [UO.MaxHP](JA-UO-Topic-character-Part-3#uo-maxhp) — ローカル モデルから最大健全性を読み取ります。
- [UO.MaxLife](JA-UO-Topic-character-Part-3#uo-maxlife) — ローカル モデルから最大健全性を読み取ります。
- [UO.MaxMana](JA-UO-Topic-character-Part-3#uo-maxmana) — ローカルモデルから最大マナを読み取ります。
- [UO.MaxStam](JA-UO-Topic-character-Part-3#uo-maxstam) — ローカル モデルから最大耐久性を読み取ります。
- [UO.MaxStamina](JA-UO-Topic-character-Part-4#uo-maxstamina) — ローカル モデルから最大耐久性を読み取ります。
- [UO.MaxWeight](JA-UO-Topic-character-Part-4#uo-maxweight) — キャラクターのステータスカウンター（石の最大重量）を読み取ります。
- [UO.MenuHookPresent](JA-UO-Topic-menus-context-menus#uo-menuhookpresent) — `UO.MenuHookPresent()` は期限切れの登録を除去し、このクライアントに任意の所有者の有効な規則があれば `1`、なければ `0` を返します。
- [UO.MenuPresent](JA-UO-Topic-menus-context-menus#uo-menupresent) — MenuPresent は WaitingMenu を直接呼び出します。
- [UO.Messenger](JA-UO-Topic-http#uo-messenger) — テキスト通知と Telegram、Discord、または Viber メッセージの受信用のオブジェクトを作成します。たとえば、スクリプトはリソース収集の終了を通知したり、事前に指定されたユーザーからの停止要求をチェックしたりできます。オブジェクトを作成してもボットにはまだ接続されておらず、何も送信されません。
- [UO.MFGI](JA-UO-Topic-search-Part-2#uo-mfgi) — 現在の検索結果のリストを印刷します。
- [UO.MobileCanBeRenamed](JA-UO-Topic-mobiles#uo-mobilecanberenamed) — クライアントが mobile の名前を変更できるという既知の兆候を確認します。
- [UO.Morph](JA-UO-Topic-client-ui#uo-morph) — 現在のキャラクターの graphic をローカルに変更します。
- [UO.Mount](JA-UO-Topic-character-Part-4#uo-mount) — Mount と Dismount は手動ダブルクリックや戦闘モードの攻撃処理を使わず、使用要求を送ります。int は Mount レイヤー上の現在のアイテム serial であり、成功フラグではありません。応答は非同期なので Mount はまだ 0、Dismount は取り外し前の serial を返す場合があります。応答後に ObjAtLayer("Mount") を確認してください。
- [UO.Move](JA-UO-Topic-movement#uo-move) — クライアントのマップ上でキャラクターの現在の移動状態を取得します。
- [UO.moveBetweenTwoCorners](JA-UO-Topic-movement-Part-2#uo-movebetweentwocorners) — 2 辺の正方形がブロックされた対角解像度。
- [UO.MoveBoat](JA-UO-Topic-boats#uo-moveboat) — ボートの方向と速度を要求します。
- [UO.moveCheckStamina](JA-UO-Topic-movement-Part-2#uo-movecheckstamina) — この実行の移動に必要な最低スタミナ.
- [UO.moveExitOnDisconnect](JA-UO-Topic-movement-Part-2#uo-moveexitondisconnect) — 接続が切断されたときに動作を停止/拒否します。
- [UO.moveHeuristicMult](JA-UO-Topic-movement-Part-2#uo-moveheuristicmult) — パスファインダーのヒューリスティック乗数 (パーセンテージ)。
- [UO.moveHiddenObstacleRadius](JA-API-UO-moveHiddenObstacleRadius) — 現在の実行で見えない障害物を迂回する半径を読み書きします。初期値は 10 マスです。
- [UO.MoveItem](JA-UO-Topic-items-Part-2#uo-moveitem) — serial によって特定のアイテム/スタックを 1 つ輸送します。捕獲してコンテナまたは地面に落とします。
- [UO.MoveItems](JA-UO-Topic-items-Part-2#uo-moveitems) — すべての適切なアイテムをあるコンテナから別のコンテナまたは地面に直接移します。アイテムはgraphicとhueによって選択されます。各スタックは完全に転送されます。これは物を運ぶことであり、キャラクターの歩行や MassMove のインタラクティブな起動ではありません。
- [UO.MoveOff](JA-UO-Topic-movement#uo-moveoff) — 実行時状態で MoveEnabled フラグを変更します。これはユニバーサル文字ロックではありません。MoveXYZ、Step、マウスはこのフラグによって制御されません。
- [UO.MoveOn](JA-UO-Topic-movement#uo-moveon) — 実行時状態で MoveEnabled フラグを変更します。これはユニバーサル文字ロックではありません。MoveXYZ、Step、マウスはこのフラグによって制御されません。
- [UO.moveOpenDoor](JA-UO-Topic-movement-Part-2#uo-moveopendoor) — 進行方向のドアを開けようとします。
- [UO.MoverStop](JA-UO-Topic-movement#uo-moverstop) — パスファインダーの自動ルートを停止します。
- [UO.moveThroughCorner](JA-UO-Topic-movement-Part-2#uo-movethroughcorner) — 片側のセルがブロックされた場合のセル間の対角線の解像度。
- [UO.moveThroughNPC](JA-UO-Topic-movement-Part-2#uo-movethroughnpc) — 文字を通過する試みを許可します。
- [UO.moveTurnCost](JA-UO-Topic-movement-Part-2#uo-moveturncost) — パスを見つけるときに方向を変更すると追加コストがかかります。
- [UO.MoveXY](JA-UO-Topic-movement#uo-movexy) — 5 つの必須パラメーターを使用してキャラクターを X/Y に移動し、結果を待ちます。 必須の 5 つの引数に続けて、示された順序で最大 8 つの省略可能な引数を指定できます。
- [UO.MoveXYZ](JA-UO-Topic-movement#uo-movexyz) — 別々の水平許容値と垂直許容値を使用して、キャラクターをワールド内の点に移動します。
- [UO.Moving](JA-UO-Topic-movement#uo-moving) — クライアントのマップ上でキャラクターの現在の移動状態を取得します。
- [UO.Msg](JA-UO-Topic-speech-chat#uo-msg) — スクリプトの進行状況または停止条件に関するローカル メッセージを表示します。他のプレイヤーではなく、あなたがそれを見ます。

<a name="uo-letter-n"></a>

## N

- [UO.Name](JA-UO-Topic-items-Part-2#uo-name) — キャラクターの名前を読み上げます。
- [UO.Notoriety](JA-UO-Topic-mobiles#uo-notoriety) — クライアントモデルからキャラクターの評判を読み取ります。
- [UO.NumGumpButton](JA-UO-Topic-gumps#uo-numgumpbutton) — 厳密なウィンドウ インデックスと正確な ButtonID に基づいて、既存のサーバーのガンプ ボタンをアクティブにします。
- [UO.NumGumpCheckBox](JA-UO-Topic-gumps#uo-numgumpcheckbox) — サーバーガンプ内のフラグの状態をインデックスによって設定します。
- [UO.NumGumpRadiobutton](JA-UO-Topic-gumps#uo-numgumpradiobutton) — サーバーガンプのラジオボタンの状態をインデックスによって設定します。
- [UO.NumGumpTextEntry](JA-UO-Topic-gumps#uo-numgumptextentry) — サーバーガンプの入力フィールドのテキストをインデックスによって設定します。

<a name="uo-letter-o"></a>

## O

- [UO.ObjAtLayer](JA-UO-Topic-character-Part-4#uo-objatlayer) — 自分のキャラクターの装備の指定されたレイヤーにあるアイテムを検索します。
- [UO.ObjAtLayerEx](JA-UO-Topic-character-Part-4#uo-objatlayerex) — 指定されたロードされたキャラクターの指定されたレイヤー内のアイテム/コンテナを読み取ります。
- [UO.ObstacleLookAhead](JA-UO-Topic-gameplay-settings#uo-obstaclelookahead) — 引数なしで読み取り、引数を1つ指定して変更 — 経路の先読み.
- [UO.ObstacleScanDistance](JA-UO-Topic-gameplay-settings#uo-obstaclescandistance) — 引数なしで読み取り、引数を1つ指定して変更 — 横方向の迂回範囲.
- [UO.Online](JA-UO-Topic-client-connection#uo-online) — 現在のセッションがゲーム ワールド内にあるかどうか、およびそのゲーム接続が開いているかどうかを確認します。キャラクターの行動前や入力待ちの際に使用します。
- [UO.OpenContainer](JA-UO-Topic-containers#uo-opencontainer) — コンテナを開くリクエスト。
- [UO.OpenDoor](JA-UO-Topic-movement-Part-2#uo-opendoor) — キャラクターにドアを開けるよう要求します。
- [UO.OpenIDE](JA-UO-Topic-client-ui#uo-openide) — Bridge.OpenIDE は要求されたパスを準備し、Invoke は BadNewbieScriptEditorGump.Open(_world,requested) を呼び出します。ファイルのスクリプトは OpenIDE コマンドでは実行されません。

<a name="uo-letter-p"></a>

## P

- [UO.Paralyzed](JA-UO-Topic-character-Part-4#uo-paralyzed) — クライアントが認識しているキャラクターの麻痺フラグを確認します。
- [UO.PartyAcceptInvite](JA-UO-Topic-party#uo-partyacceptinvite) — 保存されたグループへの招待を受け入れます。
- [UO.PartyCanLootMe](JA-UO-Topic-party#uo-partycanlootme) — パーティーメンバーが死体からアイテムを削除できるかどうかを変更します。
- [UO.PartyDeclineInvite](JA-UO-Topic-party#uo-partydeclineinvite) — 保存されたグループへの招待を拒否します。
- [UO.PartyLeave](JA-UO-Topic-party#uo-partyleave) — 現在のキャラクターにグループからの脱退を要求します。
- [UO.PartyMembersList](JA-UO-Topic-party#uo-partymemberslist) — Bridge は空ではない Party.Members エントリをフィルタリングして除外し、リスト順に serial を保存します。
- [UO.PartyPrivateMessageTo](JA-UO-Topic-party#uo-partyprivatemessageto) — グループメンバーにプライベートメッセージを送信します。
- [UO.PartySay](JA-UO-Topic-party#uo-partysay) — グループ全体にメッセージを送信します。
- [UO.PauseResumeScript](JA-UO-Topic-scripts-runtime#uo-pauseresumescript) — 1 つのアクティブな実行の手動一時停止を切り替えます。現在の進行状況を失うことなく、マイニングや別の手順を一時的に停止するために使用します。
- [UO.PauseScriptsOnDisconnect](JA-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) — 引数なしで読み取り、引数を1つ指定して変更 — 切断後の一時停止.
- [UO.PetsCurrent](JA-UO-Topic-mobiles#uo-petscurrent) — キャラクターに次の飼い慣らされたクリーチャーまたは召喚されたクリーチャーのための十分なスペースがあるかどうかを事前に判断するのに役立ちます。 Followers は占有されている制御スロットを示し、FollowersMax はその合計制限を示します。これは近くにいる動物の数や移動コマンドFollowではありません。
- [UO.PetsMax](JA-UO-Topic-mobiles#uo-petsmax) — キャラクターに次の飼い慣らされたクリーチャーまたは召喚されたクリーチャーのための十分なスペースがあるかどうかを事前に判断するのに役立ちます。 Followers は占有されている制御スロットを示し、FollowersMax はその合計制限を示します。これは近くにいる動物の数や移動コマンドFollowではありません。
- [UO.PhysicalResist](JA-UO-Topic-character-Part-4#uo-physicalresist) — 現在のキャラクターの抵抗フィールド (物理的な鎧/抵抗) を読み取ります。
- [UO.Picking](JA-UO-Topic-items-Part-2#uo-picking) — クライアントのカーソルが選択されたアイテムによって占められているかどうかを確認します。
- [UO.PlayWav](JA-UO-Topic-sound-visual-environment#uo-playwav) — ローカルオーディオファイルを再生します。
- [UO.Poison](JA-UO-Topic-character-Part-4#uo-poison) — 必要に応じて、特定のターゲットに毒スキルを使用します。
- [UO.Poisoned](JA-UO-Topic-character-Part-4#uo-poisoned) — キャラクターの毒状態をチェックします。
- [UO.PoisonResist](JA-UO-Topic-character-Part-4#uo-poisonresist) — 現在のキャラクターの抵抗フィールド「毒」を読み取ります。
- [UO.PredictedDirection](JA-UO-Topic-movement-Part-2#uo-predicteddirection) — キャラクターがすでにキューに入れられたステップの後に、予測された方向側を読み取ります。
- [UO.PredictedX](JA-UO-Topic-movement-Part-2#uo-predictedx) — キャラクターがすでにキューに入れられたステップの後に、予測された X 座標を読み取ります。
- [UO.PredictedY](JA-UO-Topic-movement-Part-2#uo-predictedy) — キャラクターがすでにキューに入れられたステップの後に、予測された Y 座標を読み取ります。
- [UO.PredictedZ](JA-UO-Topic-movement-Part-2#uo-predictedz) — キャラクターがすでにキューに入れられたステップの後に、予測される Z 高さを読み取ります。
- [UO.Press](JA-UO-Topic-mouse-keyboard#uo-press) — 1 つ以上の仮想キーの押下を合成します。
- [UO.Print](JA-UO-Topic-client-ui#uo-print) — スクリプトの進行状況または停止条件に関するローカル メッセージを表示します。他のプレイヤーではなく、あなたがそれを見ます。
- [UO.PrivateGetTile](JA-UO-Topic-world-geometry-Part-2#uo-privategettile) — ローカル セル内の指定された範囲で最初の graphic を検索します。
- [UO.ProfileName](JA-UO-Topic-profiles-configuration#uo-profilename) — 現在のプロファイルの名前を読み取ります。
- [UO.ProfileShardName](JA-UO-Topic-profiles-configuration#uo-profileshardname) — シャード名を読み取ります。
- [UO.ProxyIP](JA-UO-Topic-proxy#uo-proxyip) — 現在のプロファイルのプロキシ アドレスを読み取り、接続する前に選択されたルートを確認します。
- [UO.ProxyPort](JA-UO-Topic-proxy#uo-proxyport) — 現在のプロファイルのプロキシ ポートを読み取り、アドレスとポートのペアを確認します。

<a name="uo-letter-q"></a>

## Q

- [UO.QuestRequest](JA-UO-Topic-quests-virtues#uo-questrequest) — サーバータスクメニューを要求します。

<a name="uo-letter-r"></a>

## R

- [UO.Race](JA-UO-Topic-character-Part-4#uo-race) — クライアントモデルからキャラクターの種族を読み取ります。
- [UO.Random](JA-UO-Topic-files-json-data#uo-random) — ランダムな整数を返します。新しい形式 UO.Random(min, max) は、最小値から最大値までの数値を選択します。以前の形式 UO.Random(max) が保持され、0 から max −1 までが選択されます。結果は変数に保存し、遅延、座標、インデックス、または条件として使用できます。
- [UO.RClick](JA-UO-Topic-mouse-keyboard#uo-rclick) — マウスの 1 回のクリック、つまり右ボタンを合成します。
- [UO.RDblClick](JA-UO-Topic-mouse-keyboard#uo-rdblclick) — マウスのダブルクリック、つまり右ボタンを合成します。
- [UO.ReadStaticsXY](JA-UO-Topic-world-geometry-Part-2#uo-readstaticsxy) — セル内の現在のカードのフラット静的レコードを読み取ります。
- [UO.ReceiveObjectName](JA-UO-Topic-items-Part-2#uo-receiveobjectname) — シングルクリック要求でオブジェクトの名前を要求します。
- [UO.RemoveEarrings](JA-UO-Topic-character-Part-4#uo-removeearrings) — Ear レイヤーからのアイテムの削除を要求します。
- [UO.RemoveFigure](JA-UO-Topic-client-ui#uo-removefigure) — ローカルマップ図をIDで削除します。
- [UO.RemoveFromParty](JA-UO-Topic-party#uo-removefromparty) — serial までにグループメンバーの削除をリクエストします。
- [UO.RemoveHat](JA-UO-Topic-character-Part-4#uo-removehat) — Hat レイヤーからの項目の削除を要求します。
- [UO.RemoveNeckless](JA-UO-Topic-character-Part-4#uo-removeneckless) — ネックレイヤーからアイテムを削除するようリクエストします。
- [UO.RemoveRing](JA-UO-Topic-character-Part-4#uo-removering) — リングレイヤーからの項目の削除を要求します。
- [UO.RemoveUserStatic](JA-UO-Topic-world-geometry-Part-2#uo-removeuserstatic) — カスタム静的エントリを削除します。 ID.
- [UO.Rename](JA-UO-Topic-mobiles#uo-rename) — キャラクター/ペットの名前の変更をリクエストします。
- [UO.RenameMobile](JA-UO-Topic-mobiles#uo-renamemobile) — キャラクター/ペットの名前の変更をリクエストします。
- [UO.ReqProfile](JA-UO-Topic-profiles-configuration#uo-reqprofile) — キャラクターの既知のプロフィールテキストを印刷します。
- [UO.RequestContextMenu](JA-UO-Topic-menus-context-menus#uo-requestcontextmenu) — オブジェクトのコンテキスト メニューを要求します。
- [UO.RequestStats](JA-UO-Topic-character-Part-4#uo-requeststats) — serialでキャラクターのステータスをリクエストします。
- [UO.ReqVirtuesGump](JA-UO-Topic-quests-virtues#uo-reqvirtuesgump) — キャラクターの美徳ウィンドウを要求します。
- [UO.Resend](JA-UO-Topic-client-connection#uo-resend) — 世界を再同期するリクエストを送信します。
- [UO.ResetProfile](JA-UO-Topic-profiles-configuration#uo-resetprofile) — アクティブなプロファイルをデフォルト値にリセットします。
- [UO.ResistCold](JA-UO-Topic-character-Part-4#uo-resistcold) — 現在のキャラクターの抵抗フィールド「冷気」を読み取ります。
- [UO.ResistEnergy](JA-UO-Topic-character-Part-4#uo-resistenergy) — 現在のキャラクターの抵抗フィールド、つまりエネルギーを読み取ります。
- [UO.ResistFire](JA-UO-Topic-character-Part-4#uo-resistfire) — 現在のキャラクターの抵抗フィールド (火) を読み取ります。
- [UO.ResistPhysical](JA-UO-Topic-character-Part-4#uo-resistphysical) — 現在のキャラクターの抵抗フィールド (物理的な鎧/抵抗) を読み取ります。
- [UO.ResistPoison](JA-UO-Topic-character-Part-4#uo-resistpoison) — 現在のキャラクターの抵抗フィールド「毒」を読み取ります。

<a name="uo-letter-s"></a>

## S

- [UO.Salute](JA-UO-Topic-speech-chat#uo-salute) — 挨拶アニメーションを要求します。
- [UO.SaveConfig](JA-UO-Topic-profiles-configuration#uo-saveconfig) — 現在の ClassicUO プロファイルを保存します。
- [UO.SaveHotkeys](JA-UO-Topic-profiles-configuration#uo-savehotkeys) — マクロとホットキーを保存します。
- [UO.Say](JA-UO-Topic-speech-chat#uo-say) — キャラクターの通常の音声 (銀行家への住所やペットへのコマンドなど) をサーバーに送信します。
- [UO.SayU](JA-UO-Topic-speech-chat#uo-sayu) — キャラクターの通常の音声 (銀行家への住所やペットへのコマンドなど) をサーバーに送信します。
- [UO.ScanInt](JA-UO-Topic-conversion-compatibility#uo-scanint) — 位置から始まる文字列内の最初の符号付き double/16 進数を検索します。
- [UO.SelectGump](JA-UO-Topic-gumps#uo-selectgump) — 後続の呼び出しのために既存のサーバー ガンプを選択します。
- [UO.SelectIgnoreList](JA-UO-Topic-search-Part-2#uo-selectignorelist) — アクティブな名前付き検索フィルターを切り替えます。保存されたルールを削除せずに、マイニング、ソート、ターゲティングの間で例外セットを変更すると便利です。このコマンドは検索自体を実行しません。
- [UO.Self](JA-UO-Topic-character-Part-4#uo-self) — 現在の文字のIDを返します。
- [UO.Sell](JA-UO-Topic-shops-vendors#uo-sell) — この実行の default リストのルールを作成、更新、削除します。新しいルールは有効ですが、無効なリストを自動で有効にはしません。GUI のプロファイルは変更しません。
- [UO.SendGumpSelect](JA-UO-Topic-gumps#uo-sendgumpselect) — 選択したサーバー ガンプの ButtonID を送信します。
- [UO.SendShopReply](JA-UO-Topic-shops-vendors#uo-sendshopreply) — NPC 販売者の最後のアクティブなオファーに製品選択を送信します。取引の方向性はオファーによって決まります。NPC から買うか、彼に売るかです。
- [UO.ServerPrint](JA-UO-Topic-client-ui#uo-serverprint) — スクリプトの進行状況または停止条件に関するローカル メッセージを表示します。他のプレイヤーではなく、あなたがそれを見ます。
- [UO.Set](JA-UO-Topic-profiles-configuration#uo-set) — 3 つの従来の設定の 1 つを変更します。
- [UO.SetARExtParams](JA-UO-Topic-character-Part-4#uo-setarextparams) — シャードのリストからサーバーを指定し、以降のログイン用の文字を指定します。同じアカウントの特定のキャラクターによってスクリプトを再接続する必要がある場合に便利です。
- [UO.SetArm](JA-UO-Topic-character-Part-4#uo-setarm) — 名前付きセット内の現在の武器と盾を記憶します。
- [UO.SetARStatus](JA-UO-Topic-character-Part-4#uo-setarstatus) — 自動再接続を有効または無効にします。
- [UO.SetAutoBuyDelay](JA-UO-Topic-shops-vendors#uo-setautobuydelay) — `owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.
- [UO.SetAutoSellDelay](JA-UO-Topic-shops-vendors#uo-setautoselldelay) — `owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.
- [UO.SetBadLocation](JA-UO-Topic-search-Part-2#uo-setbadlocation) — 次のルート MoveXY、MoveXYZ の禁止セルのリストに X/Y を追加し、GetPathArray/GetPathArray3D を要求します。
- [UO.SetBadObject](JA-UO-Topic-search-Part-2#uo-setbadobject) — 次のルートから除外し、graphic と hue で選択されたロードされたワールド オブジェクトの周囲のセルのパスをクエリします。
- [UO.SetCatchBag](JA-UO-Topic-containers#uo-setcatchbag) — `Grab` でアイテムを移す先の容器を指定します。
- [UO.SetClassMask](JA-UO-Topic-combat#uo-setclassmask) — classMask のカスタム機器クラスを作成するか、UO.AttackNearest に置き換えます。 You choose a name and graphic/type things;組み込みの役職は必要ありません。
- [UO.SetContextMenuHook](JA-UO-Topic-menus-context-menus#uo-setcontextmenuhook) — コンテキスト メニュー項目の 1 回限りの選択を登録します。
- [UO.SetDefault](JA-UO-Topic-profiles-configuration#uo-setdefault) — 名前付きエイリアス serial を実行時状態で保存します。
- [UO.SetDress](JA-UO-Topic-character-Part-4#uo-setdress) — 現在着用している衣服や鎧を後で修復するために記憶します。
- [UO.SetDressSpeed](JA-UO-Topic-character-Part-4#uo-setdressspeed) — 着替えのリクエストの間に一時停止を設定します。
- [UO.SetEasyUO](JA-UO-Topic-profiles-configuration#uo-seteasyuo) — 文字列値を Windows レジストリ EasyUO に書き込みます。
- [UO.SetEvent](JA-UO-Topic-scripts-runtime#uo-setevent) — キャラクターの状態の変化の監視を有効または無効にし、1 回限りの反応または繰り返しの反応を選択できるようにします。たとえば、死亡後に残りのターゲットを一度キャンセルしたり、スタミナ低下に関する警告を受け取ることができます。ハンドラーは条件とは別に指定されます。メイン スクリプトは UO.Wait を実行し続ける必要があります。
- [UO.SetEventProc](JA-UO-Topic-scripts-runtime#uo-seteventproc) — 観察された状態が変化したときにクライアントが実行する手順を指定します。 たとえば、健康が失われたとき、マナが変化したとき、または新しい mobile が現れたときです。
- [UO.SetGlobal](JA-UO-Topic-profiles-configuration#uo-setglobal) — スクリプトとプロファイルで共有する文字列をキーで保存します。
- [UO.SetGlobalShared](JA-API-UO-SetGlobalShared) — スクリプトとプロファイルで共有する文字列をキーで保存します。
- [UO.SetGump](JA-UO-Topic-gumps#uo-setgump) — 既存のサーバーガンプのフィールドを変更します。
- [UO.SetJournalLine](JA-UO-Topic-journal#uo-setjournalline) — 行のテキストを変更します。別の 1 引数形式で検索の下限を指定します。
- [UO.SetMulPath](JA-UO-Topic-profiles-configuration#uo-setmulpath) — 実行時にパス文字列 mulPath を保存します。
- [UO.SetPauseScriptOnDisconnectStatus](JA-UO-Topic-scripts-runtime#uo-setpausescriptondisconnectstatus) — 現在の C# 実行所有者の切断時一時停止ポリシーを変更します。
- [UO.SetRec](JA-UO-Topic-record-playback#uo-setrec) — 次のレガシー コマンド UO の記録を準備します。
- [UO.SetReceivingContainer](JA-UO-Topic-containers#uo-setreceivingcontainer) — 今後の Grab の受信コンテナを設定します。
- [UO.SetRunMountTimer](JA-UO-Topic-movement-Part-2#uo-setrunmounttimer) — 馬に乗って走るときのステップ間隔を設定します。意図的に速度を落としたり、標準速度に戻したりする場合に使用します。このコマンドでは、標準テンポを超えて動きを速くすることはできません。
- [UO.SetRunUnmountTimer](JA-UO-Topic-movement-Part-2#uo-setrununmounttimer) — 歩く歩幅の間隔を設定します。意図的に速度を落としたり、標準速度に戻したりする場合に使用します。このコマンドでは、標準テンポを超えて動きを速くすることはできません。
- [UO.SetScriptName](JA-UO-Topic-scripts-runtime#uo-setscriptname) — 1 つのアクティブな実行の表示名を変更します。リスト内で実行中のタスクと GetScriptName を介して実行中のタスクを区別するのに役立ちます。
- [UO.SetSeason](JA-UO-Topic-sound-visual-environment#uo-setseason) — 表示される季節をローカルに変更します。
- [UO.SetShowZ](JA-UO-Topic-client-ui#uo-setshowz) — ローカルフラグ showZ ランタイムを変更します。
- [UO.SetSilentMode](JA-UO-Topic-client-ui#uo-setsilentmode) — ローカルフラグ SilentMode ランタイムを変更します。
- [UO.SetSkillLockState](JA-UO-Topic-skills#uo-setskilllockstate) — スキルモードへの変更を要求します。
- [UO.SetStatLockState](JA-UO-Topic-character-Part-4#uo-setstatlockstate) — 特性モードへの変更を要求します。
- [UO.SetStatState](JA-UO-Topic-character-Part-4#uo-setstatstate) — 特性モードへの変更を要求します。
- [UO.SetWalkMountTimer](JA-UO-Topic-movement-Part-2#uo-setwalkmounttimer) — 馬上で歩くときの歩幅を設定します。意図的に速度を落としたり、標準速度に戻したりする場合に使用します。このコマンドでは、標準テンポを超えて動きを速くすることはできません。
- [UO.SetWalkUnmountTimer](JA-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) — 歩行ステップ間隔を設定します。意図的に速度を落としたり、標準速度に戻したりする場合に使用します。このコマンドでは、標準テンポを超えて動きを速くすることはできません。
- [UO.SetWarMode](JA-UO-Topic-combat#uo-setwarmode) — キャラクターの戦闘モードまたは平和モードを要求します。
- [UO.Sex](JA-UO-Topic-character-Part-4#uo-sex) — クライアントモデルから性別と人種のコードを読み取ります。
- [UO.ShardName](JA-UO-Topic-client-connection#uo-shardname) — シャード名を読み取ります。
- [UO.ShardPath](JA-UO-Topic-client-connection#uo-shardpath) — 現在のプロファイルのパスを読み取ります。
- [UO.Shop](JA-UO-Topic-shops-vendors#uo-shop) — 貿易ラインのローカルリストを出力します。
- [UO.ShowJournal](JA-UO-Topic-client-ui#uo-showjournal) — ローカルクライアントのログウィンドウを開きます。
- [UO.ShutdownWindows](JA-UO-Topic-conversion-compatibility#uo-shutdownwindows) — スクリプトから Windows をシャットダウンしようとする試みを常に拒否します。
- [UO.SingleProcedureExecution](JA-UO-Topic-gameplay-settings#uo-singleprocedureexecution) — 引数なしで読み取り、引数を1つ指定して変更 — 単一プロシージャの受付.
- [UO.SingleProcedurePerFile](JA-UO-Topic-gameplay-settings#uo-singleprocedureperfile) — 引数なしで読み取り、引数を1つ指定して変更 — 同じファイルのプロシージャの直列実行.
- [UO.SkillLockState](JA-UO-Topic-skills#uo-skilllockstate) — スキルモードへの変更を要求します。
- [UO.SkillVal](JA-UO-Topic-skills#uo-skillval) — スキルまたはそのモード/成長のレガシー値を読み取ります。
- [UO.Snap](JA-UO-Topic-client-ui#uo-snap) — クライアントのグラフィックス ウィンドウのスナップショットを保存します。
- [UO.Snoop](JA-UO-Topic-skills#uo-snoop) — コンテナ/オブジェクトを使用し、通常はそれを開くように要求します。
- [UO.Sound](JA-UO-Topic-sound-visual-environment#uo-sound) — サウンドを再生するのは、 ID クライアントのリソースから。
- [UO.Specmove](JA-UO-Topic-combat#uo-specmove) — 1 つのステップ要求をブリッジに直接送信します。
- [UO.Stam](JA-UO-Topic-character-Part-4#uo-stam) — ローカルモデルから現在のスタミナを読み取ります。
- [UO.Stamina](JA-UO-Topic-character-Part-4#uo-stamina) — ローカルモデルから現在のスタミナを読み取ります。
- [UO.StartScript](JA-UO-Topic-scripts-runtime#uo-startscript) — パスから C# スクリプトを起動し、実行中の件数またはエラーコードを返します。
- [UO.StealthCnt](JA-UO-Topic-skills#uo-stealthcnt) — キャラクターのローカル ステルス オフセット カウンターを読み取ります。
- [UO.Step](JA-UO-Topic-movement-Part-2#uo-step) — 単一のステップ/ローテーションを要求し、ステップが送信された場合はサーバーの確認を待ちます。
- [UO.StepQ](JA-UO-Topic-movement-Part-2#uo-stepq) — リクエストはキューを 1 ステップ通過します。追加のフォームは、キューが空いて確認されるまで待機する場合があります。
- [UO.StopAllScripts](JA-UO-Topic-scripts-runtime#uo-stopallscripts) — 現在のセッションの実行でのみ機能します。実行せずに開いているタブはアクティブな起動ではありません。停止しても元のファイルは削除されず、サーバーへの接続も切断されません。
- [UO.StopBoat](JA-UO-Topic-boats#uo-stopboat) — ボートに動きを止めるよう要求します。
- [UO.StopScript](JA-UO-Topic-scripts-runtime#uo-stopscript) — 一時停止中のものも含め、1 つのアクティブな起動のキャンセルを要求します。この実行を後で続行するのではなく、完了する必要がある場合に使用します。
- [UO.Str](JA-UO-Topic-character-Part-4#uo-str) — キャラクターの現在の筋力（Strength）を取得します。
- [UO.Strength](JA-UO-Topic-character-Part-4#uo-strength) — キャラクターの現在のパワー（Strength、Str）を読み取ります。
- [UO.SubExists](JA-UO-Topic-scripts-runtime#uo-subexists) — 指定された名前の C# デリゲートが現在の実行に登録されているかどうかを確認します。これは、リフレクションを通じて任意のメソッドを自動的に検索することなく、特定のセッションのコールバック関数のレジストリです。明示的にロードされたファイル入力には、キーによってアクセスすることもできます。

<a name="uo-letter-t"></a>

## T

- [UO.Target](JA-UO-Topic-targeting#uo-target) — 予想されるターゲットをキャンセル/設定するか、明示的なターゲット パケットを送信します。
- [UO.TargetByResource](JA-UO-Topic-targeting#uo-targetbyresource) — graphicでアイテムを検索し、指定されたターゲットを準備し、見つかったアイテムを使用します。
- [UO.TargetID](JA-UO-Topic-targeting#uo-targetid) — 現在のターゲット カーソルの ID を読み取ります。
- [UO.Targeting](JA-UO-Topic-targeting#uo-targeting) — クライアント内のアクティブなターゲット選択カーソルを確認します。
- [UO.TargetPresent](JA-UO-Topic-targeting#uo-targetpresent) — クライアント内のアクティブなターゲット選択カーソルを確認します。
- [UO.TargetToObject](JA-UO-Topic-targeting#uo-targettoobject) — すでにアクティブなサーバーターゲット serial オブジェクトに即座に応答します。
- [UO.TargetToTile](JA-UO-Topic-targeting#uo-targettotile) — タイル座標を使用して、すでにアクティブなサーバー ターゲットに即座に応答します。
- [UO.TargetToXYZ](JA-UO-Topic-targeting#uo-targettoxyz) — タイル座標を使用して、すでにアクティブなサーバー ターゲットに即座に応答します。
- [UO.Terminate](JA-UO-Topic-scripts-runtime#uo-terminate) — 指定した実行、最後に開始した実行、またはすべての実行の停止を要求します。
- [UO.TerminateAll](JA-UO-Topic-scripts-runtime#uo-terminateall) — 現在のセッションで動いているすべての実行の停止を要求します。
- [UO.TextClear](JA-UO-Topic-client-ui#uo-textclear) — ローカル テキスト ウィンドウのバッファをクリアします。
- [UO.TextClose](JA-UO-Topic-client-ui#uo-textclose) — ローカル テキスト ウィンドウを閉じて、バッファを保存します。
- [UO.TextOpen](JA-UO-Topic-client-ui#uo-textopen) — ローカルテキストウィンドウを開きます。
- [UO.TextPrint](JA-UO-Topic-client-ui#uo-textprint) — ローカル テキスト ウィンドウに行を追加して開きます。
- [UO.TicksAnim](JA-UO-Topic-sound-visual-environment#uo-ticksanim) — 保存されたマークTicksAnimを読み取ります。
- [UO.TicksDead](JA-UO-Topic-character-Part-4#uo-ticksdead) — 初めて気づいた死亡を読み取るか、マークを付けます。
- [UO.TicksSkill](JA-UO-Topic-skills#uo-ticksskill) — 保存されたマークTicksSkillを読み取ります。
- [UO.TicksSpell](JA-UO-Topic-magic#uo-ticksspell) — 保存されたマークTicksSpellを読み取ります。
- [UO.TicksTarget](JA-UO-Topic-targeting#uo-tickstarget) — WaitTargetObject/WaitTargetTile とその呼び出しシェルを介して、ターゲットの最後のプロビジョニング タイムスタンプを読み取ります。
- [UO.TicksUse](JA-UO-Topic-items-Part-2#uo-ticksuse) — 保存されたマークTicksUseを読み取ります。
- [UO.Time](JA-UO-Topic-scripts-runtime#uo-time) — 数値 HHMMSS を使用してコンピューターのローカル時刻を読み取ります。持続時間を測定するためではなく、許容動作時間を選択するのに便利です。
- [UO.Timer](JA-UO-Topic-scripts-runtime#uo-timer) — 現在のランタイムの実行時間を 10 分の 1 秒単位で読み取ります。独自の遅延やアクションマークに適しています。
- [UO.ToggleFly](JA-UO-Topic-character-Part-4#uo-togglefly) — 自分のガーゴイルの飛行を地上から飛行、飛行から地上に切り替えるよう要求します。これはアクションであり、UO.Flying() はステータスを確認するだけです。このコマンドは、特定のモードを必要とするルートの前に役立ちます。
- [UO.Track](JA-UO-Topic-skills#uo-track) — 座標へのローカル矢印を作成または削除します。返却場所を示すのに役立ちます。追跡スキルをトリガーせず、クリーチャーを検索せず、キャラクターを動かしません。
- [UO.TradeCheck](JA-UO-Topic-trade#uo-tradecheck) — 同意フラグを読み取ります。 3 つのパラメータのフォームでは、独自のチェックボックスも変更されます。
- [UO.TradeContainer](JA-UO-Topic-trade#uo-tradecontainer) — 交換コンテナの serial を 16 進文字列として返します。
- [UO.TradeCount](JA-UO-Topic-trade#uo-tradecount) — 開いている交換ウィンドウの数を返します。
- [UO.TradeName](JA-UO-Topic-trade#uo-tradename) — 交換ウィンドウからパートナーの名前をゼロからのインデックスで返します。
- [UO.TradeOpponent](JA-UO-Topic-trade#uo-tradeopponent) — パートナーコンテナの serial を 16 進文字列として返します。これは ID キャラクターではありません。

<a name="uo-letter-u"></a>

## U

- [UO.Undress](JA-UO-Topic-character-Part-5#uo-undress) — レイヤー3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24から衣服と鎧を削除します。手、髪の毛、ひげ、バックパック、マウント、銀行には影響しません。
- [UO.Unequip](JA-UO-Topic-character-Part-5#uo-unequip) — 指定されたレイヤーから自分のアイテムを自分のバックパックに削除します。
- [UO.UnequipItems](JA-UO-Topic-character-Part-5#uo-unequipitems) — リストされた私物をバックパックに入れます。他の人のアイテムの ID は、同じレイヤーからあなたのアイテムを削除しません。
- [UO.UnsetArm](JA-UO-Topic-character-Part-5#uo-unsetarm) — キャラクターの武装を解除せずに、名前付き武器セットのエントリを削除します。
- [UO.UnsetCatchBag](JA-UO-Topic-containers#uo-unsetcatchbag) — Grab の受信コンテナをクリアします。
- [UO.UnsetDress](JA-UO-Topic-character-Part-5#uo-unsetdress) — アイテムを削除せずに、名前付きの服のセットのエントリを削除します。
- [UO.UnsetReceivingContainer](JA-UO-Topic-containers#uo-unsetreceivingcontainer) — 保存されている受信コンテナをクリアします。
- [UO.UOAMessage](JA-UO-Topic-speech-chat#uo-uoamessage) — hue を UO.FontColor に設定して、ClassicUO でローカル メッセージを印刷します。インベントリ、ルートステータス、ステージ完了に関するスクリプト通知に適しています。
- [UO.UOSay](JA-UO-Topic-speech-chat#uo-uosay) — キャラクターの通常の音声 (銀行家への住所やペットへのコマンドなど) をサーバーに送信します。
- [UO.UOSayColor](JA-UO-Topic-speech-chat#uo-uosaycolor) — キャラクターの通常の音声 (銀行家への住所やペットへのコマンドなど) をサーバーに送信します。
- [UO.UpdateFigure](JA-UO-Topic-client-ui#uo-updatefigure) — 既存のローカル マップ図の説明を置き換えます。
- [UO.UpdateObject](JA-UO-Topic-items-Part-2#uo-updateobject) — すでにロードされているオブジェクトの更新を要求します。
- [UO.UseAbility](JA-UO-Topic-combat#uo-useability) — 現在の武器で利用可能な能力をリクエストします。
- [UO.UseFromGround](JA-UO-Topic-items-Part-2#uo-usefromground) — 地上/世界で指定された graphic のオブジェクトを検索し、即座にそのアプリケーションを呼び出します。
- [UO.UseItemOnMobile](JA-UO-Topic-items-Part-2#uo-useitemonmobile) — キャラクターのターゲットを用意し、アイテムを使用します。
- [UO.UseObject](JA-UO-Topic-items-Part-2#uo-useobject) — serial によるオブジェクトの使用を要求します。ブリッジコール GameActions.DoubleClick; type ではアイテムは検索されません。
- [UO.UseOtherPaperdollScroll](JA-UO-Topic-character-Part-5#uo-useotherpaperdollscroll) — ブリッジUseObject を介して指定された serial を使用し、通常はキャラクターのペーパードールを開きます。
- [UO.UsePrimaryAbility](JA-UO-Topic-combat#uo-useprimaryability) — 武器の主な能力を召喚します。
- [UO.UseProxy](JA-UO-Topic-proxy#uo-useproxy) — このセッションがプロキシ経由で接続するように構成されているかどうかを確認します。
- [UO.UseRec](JA-UO-Topic-record-playback#uo-userec) — 保存された従来のコマンド UO を繰り返します。
- [UO.UserObject](JA-UO-Topic-items-Part-2#uo-userobject) — serialOrName から GetObject を有効にし、UseObject を呼び出します。文字列名はオブジェクトのエイリアスであり、名前 graphic/type ではありません。
- [UO.UserStaticExists](JA-UO-Topic-world-geometry-Part-2#uo-userstaticexists) — ユーザーの静的レコードに ID が存在するかどうかを確認します。
- [UO.UseSecondaryAbility](JA-UO-Topic-combat#uo-usesecondaryability) — 追加の武器能力を召喚します。
- [UO.UseSelfPaperdollScroll](JA-UO-Topic-character-Part-5#uo-useselfpaperdollscroll) — 現在のキャラクターを使用し、通常はペーパードールを開きます。
- [UO.UseSkill](JA-UO-Topic-skills#uo-useskill) — サーバーにスキルを名前で使用するように要求します。パラメーターは 1 つだけです: skillName。 UO.UseSkill("Hiding") は自分の性格を隠そうとします。スキルにターゲットが必要な場合は、ゲームの照準器でターゲットを選択するか、別のコマンド WaitTargetObject で事前に選択します。
- [UO.UseType](JA-UO-Topic-items-Part-2#uo-usetype) — 目的の graphic/type の項目を 1 つ検索し、適用します。たとえば、バックパックからポーションを飲んだり、近くのバックパックを開けたり、選択したコンテナからアイテムを使用したりできます。このコマンドはキャラクターの検索や移動を行いません。アイテムにスコープが必要な場合は、ターゲットを別途用意する必要があります。
- [UO.UseVirtue](JA-UO-Topic-quests-virtues#uo-usevirtue) — 美徳の適用を要求します。
- [UO.UseWorldObject](JA-UO-Topic-items-Part-2#uo-useworldobject) — serialOrName から GetObject を有効にし、UseObject を呼び出します。文字列名はオブジェクトのエイリアスであり、名前 graphic/type ではありません。

<a name="uo-letter-v"></a>

## V

- [UO.VendorMenu](JA-UO-Topic-shops-vendors#uo-vendormenu) — セラーを使用するか、永続的なメニューフックを登録します。
- [UO.Version](JA-UO-Topic-diagnostics-introspection#uo-version) — 製品の名前とランタイム バージョンを出力します。
- [UO.ViewRange](JA-UO-Topic-gameplay-settings#uo-viewrange) — 引数なしで読み取り、引数を1つ指定して変更 — 要求する可視距離.

<a name="uo-letter-w"></a>

## W

- [UO.Wait](JA-UO-Topic-scripts-runtime#uo-wait) — 現在のスクリプトを指定されたミリ秒間一時停止します。ステータスチェックを繰り返す間に、スクリプトが連続ループで実行されるのを防ぐのに役立ちます。
- [UO.WaitForClientTargetResponse](JA-UO-Topic-targeting#uo-waitforclienttargetresponse) — ローカル選択 ClientRequestObjectTarget/ClientRequestTileTarget が完了するまで待機します。
- [UO.WaitForTarget](JA-UO-Topic-targeting#uo-waitfortarget) — アクティブなターゲット カーソルがタイムアウト内に表示されるまで待機します。
- [UO.WaitGump](JA-UO-Topic-gumps#uo-waitgump) — ボタンに対する一連のワンタイム応答を登録します。スクリプトはすぐに実行を続けます。ウィンドウがない場合でも、30 秒の遅延は発生しません。
- [UO.WaitGumpCheck](JA-UO-Topic-gumps#uo-waitgumpcheck) — 現在のガンプの最大 3 つのチェックボックス フィールドを変更します。
- [UO.WaitGumpEntry](JA-UO-Topic-gumps#uo-waitgumpentry) — 現在のガンプの最大 3 つのテキスト入力フィールドを変更します。
- [UO.Waiting](JA-UO-Topic-scripts-runtime#uo-waiting) — 準備された応答がターゲット キューに残っているかどうかを確認します。
- [UO.WaitingForJournalText](JA-UO-Topic-journal-Part-2#uo-waitingforjournaltext) — 追加の比較モードとオプションのスキル/アイテムの起動を含むテキストが期待されます。
- [UO.WaitingForMenu](JA-UO-Topic-menus-context-menus#uo-waitingformenu) — 必要なサーバー メニューの表示数には制限があります。
- [UO.WaitingMenu](JA-UO-Topic-menus-context-menus#uo-waitingmenu) — _world.ServerMenus.Snapshot().Length != 0 を読み取ります。
- [UO.WaitJournalLine](JA-UO-Topic-journal-Part-2#uo-waitjournalline) — ローカル ログ内の適切なメッセージを待ちます。
- [UO.WaitJournalLineSystem](JA-UO-Topic-journal-Part-2#uo-waitjournallinesystem) — 作成者 System の名前を含む適切なメッセージを待ちます。
- [UO.WaitMenu](JA-UO-Topic-menus-context-menus#uo-waitmenu) — タイトルと項目の各ペアで単発の規則を 1 つ登録します。2／4／6 引数の形式は、それぞれ 1／2／3 個の規則を作成します。
- [UO.WaitTarget](JA-UO-Topic-targeting#uo-waittarget) — serial を次のターゲット要求のキューに入れるか、フィルターを使用してターゲットを選択します。
- [UO.WaitTargetGround](JA-UO-Topic-targeting#uo-waittargetground) — graphic/hue でアイテムを検索し、次のターゲットのキューに入れます。
- [UO.WaitTargetLast](JA-UO-Topic-targeting#uo-waittargetlast) — エイリアス lasttarget を介して次のサーバー ターゲットへの応答を準備します。
- [UO.WaitTargetObject](JA-UO-Topic-targeting#uo-waittargetobject) — サーバーサイトに対する 1 つまたは 2 つの連続した serial 応答を準備します。
- [UO.WaitTargetObjectType](JA-UO-Topic-targeting#uo-waittargetobjecttype) — 指定されたオブジェクトと地上で見つかったオブジェクトの 2 つの連続したターゲットを準備します。
- [UO.WaitTargetSelf](JA-UO-Topic-targeting#uo-waittargetself) — エイリアス self を介して次のサーバー ターゲットへの応答を準備します。
- [UO.WaitTargetTile](JA-UO-Topic-targeting#uo-waittargettile) — オプションのタイル グラフィックを使用して座標ターゲットを準備します。
- [UO.WaitTargetType](JA-UO-Topic-targeting#uo-waittargettype) — graphic/hue でアイテムを検索し、次のターゲットのキューに入れます。
- [UO.WaitTargetXYZ](JA-UO-Topic-targeting#uo-waittargetxyz) — 次のサーバーサイト用に graphic=0 の座標ターゲットを準備します。
- [UO.WaitTextEntry](JA-UO-Topic-menus-context-menus#uo-waittextentry) — 現在のガンプの textentry にテキストを書き込もうとします。
- [UO.WarMode](JA-UO-Topic-combat#uo-warmode) — キャラクターの戦闘モードを読み取るかクエリします。
- [UO.WarTargetID](JA-UO-Topic-combat#uo-wartargetid) — 最後の攻撃ターゲットのserialを読み取ります。
- [UO.WearItem](JA-UO-Topic-character-Part-5#uo-wearitem) — 選択したアイテムをキャラクターのナンバーレイヤーに装備します。
- [UO.Weight](JA-UO-Topic-character-Part-5#uo-weight) — キャラクターのステータスカウンター、つまり現在の石の重量を読み取ります。
- [UO.WorldNum](JA-UO-Topic-world-geometry-Part-2#uo-worldnum) — クライアントモデルから現在のカード番号を読み取ります。

<a name="uo-letter-x"></a>

## X

- [UO.X](JA-UO-Topic-world-geometry-Part-2#uo-x) — クライアント モデルから X 座標を読み取ります。

<a name="uo-letter-y"></a>

## Y

- [UO.Y](JA-UO-Topic-world-geometry-Part-2#uo-y) — クライアント モデルから Y 座標を読み取ります。

<a name="uo-letter-z"></a>

## Z

- [UO.Z](JA-UO-Topic-world-geometry-Part-2#uo-z) — クライアント モデルから Z 高さを読み取ります。

<!-- GAMEPLAY-API -->

## 実行状態とゲーム設定

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)
