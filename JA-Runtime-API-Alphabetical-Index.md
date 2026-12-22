[Українська](Runtime-API-Alphabetical-Index) · [Русский](RU-Runtime-API-Alphabetical-Index) · [English](EN-Runtime-API-Alphabetical-Index) · [Deutsch](DE-Runtime-API-Alphabetical-Index) · [Français](FR-Runtime-API-Alphabetical-Index) · [Italiano](IT-Runtime-API-Alphabetical-Index) · [Español](ES-Runtime-API-Alphabetical-Index) · [繁體中文](ZH-TW-Runtime-API-Alphabetical-Index) · [日本語](JA-Runtime-API-Alphabetical-Index) · [한국어](KO-Runtime-API-Alphabetical-Index)

# ゲーム API UO: アルファベット順インデックス

[ゲームクライアントのイベント](JA-CSharp-Events#uo-client-events)



[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

登録されているすべてのC#-名前は別のカードに表示されます。 C# 内の名前の大文字と小文字は重要です。署名と許容可能な値はカードに記載されています。

[UO コマンドの使いどころ](JA-API-When-to-Use)

<!-- UO-ALPHABET-NAV -->
<!-- UO-PURPOSE-SUMMARIES -->

[A](JA-Runtime-API-Alphabetical-Index#uo-letter-a) · [B](JA-Runtime-API-Alphabetical-Index#uo-letter-b) · [C](JA-Runtime-API-Alphabetical-Index#uo-letter-c) · [D](JA-Runtime-API-Alphabetical-Index#uo-letter-d) · [E](JA-Runtime-API-Alphabetical-Index#uo-letter-e) · [F](JA-Runtime-API-Alphabetical-Index#uo-letter-f) · [G](JA-Runtime-API-Alphabetical-Index#uo-letter-g) · [H](JA-Runtime-API-Alphabetical-Index#uo-letter-h) · [I](JA-Runtime-API-Alphabetical-Index#uo-letter-i) · [J](JA-Runtime-API-Alphabetical-Index#uo-letter-j) · [K](JA-Runtime-API-Alphabetical-Index#uo-letter-k) · [L](JA-Runtime-API-Alphabetical-Index#uo-letter-l) · [M](JA-Runtime-API-Alphabetical-Index#uo-letter-m) · [N](JA-Runtime-API-Alphabetical-Index#uo-letter-n) · [O](JA-Runtime-API-Alphabetical-Index#uo-letter-o) · [P](JA-Runtime-API-Alphabetical-Index#uo-letter-p) · [Q](JA-Runtime-API-Alphabetical-Index#uo-letter-q) · [R](JA-Runtime-API-Alphabetical-Index#uo-letter-r) · [S](JA-Runtime-API-Alphabetical-Index#uo-letter-s) · [T](JA-Runtime-API-Alphabetical-Index#uo-letter-t) · [U](JA-Runtime-API-Alphabetical-Index#uo-letter-u) · [V](JA-Runtime-API-Alphabetical-Index#uo-letter-v) · [W](JA-Runtime-API-Alphabetical-Index#uo-letter-w) · [X](JA-Runtime-API-Alphabetical-Index#uo-letter-x) · [Y](JA-Runtime-API-Alphabetical-Index#uo-letter-y) · [Z](JA-Runtime-API-Alphabetical-Index#uo-letter-z)

<a name="uo-letter-a"></a>

## A

- [UO.ActivateHandle](JA-UO-Commands-01#entry-api-uo-activatehandle) — Windows/SDL に現在のクライアント ウィンドウを最前面に表示するよう要求します。引数や結果はありません。これはウィンドウ コマンドであり、アイテム、スキル、ターゲット アプリケーションではありません。実際のフォーカスはウィンドウ システムによって異なります。
- [UO.AddChatUserIgnore](JA-UO-Commands-01#entry-api-uo-addchatuserignore) — 送信者の名前をローカルのログ メッセージ フィルタリング リストに追加します。フィルターはこのクライアント上で動作し、サーバーにリクエストを送信しません。
- [UO.AddDir](JA-UO-Commands-01#entry-api-uo-adddir) — 値は、現在の実行時状態のリスト `AddDir` に追加されます。呼び出し自体はモーション パケットを渡さず、キャラクターを動かしません。また、このリストを読み取るための文書化されたパブリック ゲッターもありません。
- [UO.AddFigure](JA-UO-Commands-01#entry-api-uo-addfigure) — ClassicUO ワールドマップにローカル図を追加し、その ID を返します。数値はクライアント側に保存され、ゲームサーバーには通知されません。
- [UO.AddFindList](JA-UO-Commands-01#entry-api-uo-addfindlist) — ルール type/hue を UO.FindList の名前付きセットに追加します。このセットでは、複数のタイプのオブジェクトまたはモバイルを繰り返し検索し、追加順にタイプの優先順位を設定できます。
- [UO.AddGate](JA-UO-Commands-01#entry-api-uo-addgate) — 値は、現在の実行時状態のリスト `AddGate` に追加されます。 ClassicUO では、この互換性リストはゲーム アクションをトリガーせず、読み取るための文書化されたパブリック ゲッターもありません。
- [UO.AddGumpIgnoreByID](JA-UO-Commands-01#entry-api-uo-addgumpignorebyid) — `UO.GetGumpInfo` によって使用されるローカル例外リストに数値 ID ガンプを追加します。
- [UO.AddGumpIgnoreBySerial](JA-UO-Commands-01#entry-api-uo-addgumpignorebyserial) — `UO.GetGumpInfo` によって使用されるローカル例外リストに serial ガンプを追加します。
- [UO.AddIgnoreList](JA-UO-Commands-01#entry-api-uo-addignorelist) — 検索時にスキップする必要があるものの名​​前付きセットを準備します。たとえば、金を選択しない、または特定の色のものを選択しないでください。ルールは type と hue によって指定されるため、後で出現するオブジェクトを含むすべての適切なオブジェクトに適用されます。設定後、SelectIgnoreList経由でダイヤルできるようにしてください。
- [UO.AddJournalIgnore](JA-UO-Commands-01#entry-api-uo-addjournalignore) — ClassicUO ゲーム ログ エントリ用のローカル テキスト フィルターを追加します。
- [UO.AddObject](JA-UO-Commands-01#entry-api-uo-addobject) — 後でスクリプトで使用できるように、名前付きの serial オブジェクトを保存します。 2 つの引数の形式では、オブジェクトがすぐに指定されます。 1 つの引数は、カーソルによるオブジェクトの選択をトリガーします。
- [UO.AddRecall](JA-UO-Commands-01#entry-api-uo-addrecall) — 値は、現在の実行時状態のリスト `AddRecall` に追加されます。 ClassicUO では、この互換性リスト自体はゲーム コマンドを送信せず、読み取るための文書化されたパブリック ゲッターもありません。
- [UO.AddStep](JA-UO-Commands-01#entry-api-uo-addstep) — 各呼び出しでは、引数の文字列表現が現在の実行状態のリスト `AddStep` に追加されます。このレガシー エントリはモーション コマンドを送信せず、現在の実装にはパブリック ゲッターがありません。
- [UO.AddToJournal](JA-UO-Commands-01#entry-api-uo-addtojournal) — スクリプトの進行状況または停止条件に関するローカル メッセージを表示します。他のプレイヤーではなく、あなたがそれを見ます。
- [UO.AddToSystemJournal](JA-UO-Commands-01#entry-api-uo-addtosystemjournal) — スクリプトの進行状況または停止条件に関するローカル メッセージを表示します。他のプレイヤーではなく、あなたがそれを見ます。
- [UO.AddToSystemJournalEx](JA-UO-Commands-01#entry-api-uo-addtosystemjournalex) — 指定されたデザインのおおよその表示を含むローカル ラインをゲーム ウィンドウとログに出力します。スクリプト診断メッセージを区別できるようにするのに役立ちます。
- [UO.AddType](JA-UO-Commands-01#entry-api-uo-addtype) — アイテムまたは本体グラフィック タイプ mobile のフレンドリ名を保存します。
- [UO.AddUserStatic](JA-UO-Commands-01#entry-api-uo-adduserstatic) — カスタム静的エントリをローカル スクリプト状態に追加します。数値 graphic は、パスファインダーによるローカル障害物チェックに使用されます。オブジェクトはサーバー上に作成されません。番号なしのテキストを使用した 2 つの引数の呼び出しでは、従来の値が保持され、パスファインダーに静的値が追加されません。
- [UO.Alarm](JA-UO-Commands-01#entry-api-uo-alarm) — 「Alarm」という単語をローカルの ClassicUO syslog に出力します。スクリプト内の条件の発生に関するメモとして使用します。
- [UO.Alive](JA-UO-Commands-01#entry-api-uo-alive) — 死の兆候のないオブジェクトの存在を確認します。
- [UO.AllPrice](JA-UO-Commands-01#entry-api-uo-allprice) — 仕入先の在庫に品目を置いた後、自動価格入力を有効にします。チーム自体がアイテムを運ぶわけではありません。まずモードをオンにしてから、項目をドラッグします。価格は、対応するサーバーリクエストの後にのみ送信されます。 2 番目のパラメーターは、項目の TYPE をフィルターします。
- [UO.AlwaysRun](JA-UO-Commands-01#entry-api-uo-alwaysrun) — この実行の常時走行設定.
- [UO.ApiNameExists](JA-UO-Commands-01#entry-api-uo-apinameexists) — 呼び出されるネイティブ関数名の登録を確認します。
- [UO.ApiParameterExists](JA-UO-Commands-01#entry-api-uo-apiparameterexists) — ランタイム値または名前付きオブジェクトが登録されているかどうかを確認します。
- [UO.ApiSignatureExists](JA-UO-Commands-01#entry-api-uo-apisignatureexists) — 指定された数の引数を使用して名前の登録をテストします。
- [UO.Arm](JA-UO-Commands-01#entry-api-uo-arm) — 以前に保存した名前付きの武器と盾のセットを復元します。
- [UO.Armor](JA-UO-Commands-01#entry-api-uo-armor) — 現在のキャラクターの抵抗フィールド (物理的な鎧/抵抗) を読み取ります。
- [UO.Attack](JA-UO-Commands-02#entry-api-uo-attack) — 攻撃リクエストを特定の serial に送信します。ターゲットがユーザーによってすでに選択されているか、別のチームによって見つかっている場合に適しています。ここでは、服装/距離による独立した検索はありません。
- [UO.AttackNearest](JA-UO-Commands-02#entry-api-uo-attacknearest) — 適切な戦闘ターゲットを 1 つ選択し、それを攻撃ハンドラーに渡します。フィルターは受け入れられる文字を制限します。カスタム classMask は、装備とクラスの優先順位、クラス内の最も近い選択肢を設定します。
- [UO.AutoBuy](JA-UO-Commands-02#entry-api-uo-autobuy) — この実行の default リストのルールを作成、更新、削除します。新しいルールは有効ですが、無効なリストを自動で有効にはしません。GUI のプロファイルは変更しません。
- [UO.AutoBuyDelay](JA-UO-Commands-02#entry-api-uo-autobuydelay) — 引数なしで読み取り、引数を1つ指定して変更 — 自動購入の遅延.
- [UO.AutoBuyEnabled](JA-UO-Commands-02#entry-api-uo-autobuyenabled) — 引数なしで読み取り、引数を1つ指定して変更 — 自動購入.
- [UO.AutoBuyEx](JA-UO-Commands-02#entry-api-uo-autobuyex) — この実行の default リストのルールを作成、更新、削除します。新しいルールは有効ですが、無効なリストを自動で有効にはしません。GUI のプロファイルは変更しません。
- [UO.AutoBuyLists](JA-UO-Commands-02#entry-api-uo-autobuylists) — 引数なしで読み取り、引数を1つ指定して変更 — 購入ルールのリスト.
- [UO.AutoBuyRules](JA-UO-Commands-02#entry-api-uo-autobuyrules) — 引数なしで読み取り、引数を1つ指定して変更 — 購入ルール.
- [UO.AutoCloseDoorDelayMs](JA-UO-Commands-02#entry-api-uo-autoclosedoordelayms) — 引数なしで読み取り、引数を1つ指定して変更 — 扉を閉じるまでの遅延.
- [UO.AutoCloseDoors](JA-UO-Commands-02#entry-api-uo-autoclosedoors) — 引数なしで読み取り、引数を1つ指定して変更 — 通過後に扉を閉じる設定.
- [UO.AutoloadFile](JA-UO-Commands-02#entry-api-uo-autoloadfile) — 引数なしで読み取り、引数を1つ指定して変更 — 起動ファイルの選択.
- [UO.AutoLootBagSerial](JA-UO-Commands-02#entry-api-uo-autolootbagserial) — 引数なしで読み取り、引数を1つ指定して変更 — 戦利品の格納バッグ.
- [UO.AutoLootDelay](JA-UO-Commands-02#entry-api-uo-autolootdelay) — 引数なしで読み取り、引数を1つ指定して変更 — 戦利品取得の遅延.
- [UO.AutoLootEnabled](JA-UO-Commands-02#entry-api-uo-autolootenabled) — 引数なしで読み取り、引数を1つ指定して変更 — 戦利品の自動取得.
- [UO.AutoLootFromGround](JA-UO-Commands-02#entry-api-uo-autolootfromground) — 引数なしで読み取り、引数を1つ指定して変更 — 地面からの取得.
- [UO.AutoLootLists](JA-UO-Commands-02#entry-api-uo-autolootlists) — 引数なしで読み取り、引数を1つ指定して変更 — 戦利品ルールのリスト.
- [UO.AutoLootRange](JA-UO-Commands-02#entry-api-uo-autolootrange) — 引数なしで読み取り、引数を1つ指定して変更 — 取得半径.
- [UO.AutoLootRules](JA-UO-Commands-02#entry-api-uo-autolootrules) — 引数なしで読み取り、引数を1つ指定して変更 — 戦利品ルール.
- [UO.AutoMenu](JA-UO-Commands-02#entry-api-uo-automenu) — 更新時に、タイトルが `prompt` を含む開いたメニューと、文字列が `choice` を含む項目を大文字と小文字を区別せずに探します。所有者が有効な間、または明示的な取り消しまで繰り返し応答できます。
- [UO.AutoNavigateAroundObstacles](JA-UO-Commands-02#entry-api-uo-autonavigatearoundobstacles) — 引数なしで読み取り、引数を1つ指定して変更 — Step コマンドの障害物回避.
- [UO.AutoSell](JA-UO-Commands-02#entry-api-uo-autosell) — この実行の default リストのルールを作成、更新、削除します。新しいルールは有効ですが、無効なリストを自動で有効にはしません。GUI のプロファイルは変更しません。
- [UO.AutoSellDelay](JA-UO-Commands-02#entry-api-uo-autoselldelay) — 引数なしで読み取り、引数を1つ指定して変更 — 自動売却の遅延.
- [UO.AutoSellEnabled](JA-UO-Commands-02#entry-api-uo-autosellenabled) — 引数なしで読み取り、引数を1つ指定して変更 — 自動売却.
- [UO.AutoSellLists](JA-UO-Commands-02#entry-api-uo-autoselllists) — 引数なしで読み取り、引数を1つ指定して変更 — 売却ルールのリスト.
- [UO.AutoSellRules](JA-UO-Commands-02#entry-api-uo-autosellrules) — 引数なしで読み取り、引数を1つ指定して変更 — 売却ルール.

<a name="uo-letter-b"></a>

## B

- [UO.Backpack](JA-UO-Commands-02#entry-api-uo-backpack) — 現在のキャラクターが装備しているバックパックの ID を返します。
- [UO.BandageSelf](JA-UO-Commands-02#entry-api-uo-bandageself) — キャラクターをUO.Wait-ターゲットとして配置し、バックパックから選択したタイプ`0x0E21`の包帯を使用します。操作はクライアントによって送信され、サーバーによって非同期に実行されます。
- [UO.BookClearText](JA-UO-Commands-02#entry-api-uo-bookcleartext) — 開いている編集可能なブックのすべてのページからテキストを削除し、タイトルと著者を保持します。
- [UO.BookGetPageText](JA-UO-Commands-02#entry-api-uo-bookgetpagetext) — 最後に開いた本の 1 ページのテキストを読みます。
- [UO.BookSetHeader](JA-UO-Commands-02#entry-api-uo-booksetheader) — 開いている編集可能なブックのタイトルと著者を指定します。
- [UO.BookSetPageText](JA-UO-Commands-02#entry-api-uo-booksetpagetext) — 開いている編集可能なブックの 1 ページのテキストを置き換えます。
- [UO.BookSetText](JA-UO-Commands-03#entry-api-uo-booksettext) — 開いている編集可能なブックの最初のページからテキストを書き込みます。
- [UO.Bow](JA-UO-Commands-03#entry-api-uo-bow) — GameActions.EmoteAction 経由で弓キャラクターのアクションを送信します。
- [UO.Buy](JA-UO-Commands-03#entry-api-uo-buy) — この実行の default リストのルールを作成、更新、削除します。新しいルールは有効ですが、無効なリストを自動で有効にはしません。GUI のプロファイルは変更しません。

<a name="uo-letter-c"></a>

## C

- [UO.CalcDir](JA-UO-Commands-03#entry-api-uo-calcdir) — あるワールドポイントから別のワールドポイントへの方向を計算します。キャラクターは動きません。
- [UO.CallSub](JA-UO-Commands-03#entry-api-uo-callsub) — RegisterRoutine(名前、ハンドラー) を介して、現在の実行に以前に登録された C# デリゲートを起動します。この呼び出しは、ヘルパーが完了する前に制御を返します。登録された 1 つのタスクをそれ自体に課すことはできません。
- [UO.CancelAllMenuHooks](JA-UO-Commands-03#entry-api-uo-cancelallmenuhooks) — 登録されているすべての自動フックを古いクライアント サーバー メニューから削除します。
- [UO.CancelGump](JA-API-UO-CancelGump) — 互換性のあるリゾルバー CloseSimpleGump を介して、選択したサーバーガンプを閉じます。
- [UO.CancelMenu](JA-API-UO-CancelMenu) — 登録されているすべての自動フックを古いクライアント サーバー メニューから削除します。
- [UO.CancelMove](JA-UO-Commands-03#entry-api-uo-cancelmove) — MoveOff を介したスクリプトによるさらなる移動の許可を無効にします。
- [UO.CancelTarget](JA-API-UO-CancelTarget) — アクティブなカーソルをキャンセルし、準備された十字線の応答をクリアします。
- [UO.CancelTrade](JA-UO-Commands-03#entry-api-uo-canceltrade) — 選択した交換をキャンセルし、そのウィンドウを閉じます。
- [UO.CancelWaitTarget](JA-UO-Commands-03#entry-api-uo-cancelwaittarget) — 準備された十字線の応答をクリアします。
- [UO.CanChangeName](JA-UO-Commands-03#entry-api-uo-canchangename) — クライアントが mobile の名前を変更できるという既知の兆候を確認します。
- [UO.Cast](JA-UO-Commands-03#entry-api-uo-cast) — 名前で呪文の使用を要求します。パラメーターは 1 つだけです: spellName (例: UO.Cast("Heal"))。ターゲットは個別に選択されます。マウスで表示された十字線を使用するか、Cast の前に WaitTargetObject を使用します。リクエストを受け入れても、効果が成功したことは確認されません。
- [UO.CastAbility](JA-UO-Commands-03#entry-api-uo-castability) — UseAbility を介して、現在の武器の現在選択されている能力を切り替えます。すでに選択されている能力を再度呼び出すと、その選択が解除されます。
- [UO.CastToObject](JA-UO-Commands-03#entry-api-uo-casttoobject) — 待機オブジェクトのターゲットを配置し、名前または数値 ID で呪文を送信します。
- [UO.ChangeJournalLength](JA-UO-Commands-03#entry-api-uo-changejournallength) — 保持されるクライアント ログ履歴の制限を変更します。
- [UO.ChangeProfile](JA-UO-Commands-03#entry-api-uo-changeprofile) — セッションが切断されたときに、次のセルフクライアント接続用に選択したプロファイルを変更します。
- [UO.CharacterTitle](JA-UO-Commands-03#entry-api-uo-charactertitle) — キャラクターのタイトルを読み上げます。
- [UO.CharName](JA-UO-Commands-03#entry-api-uo-charname) — キャラクターの名前を読み上げます。
- [UO.CharPrint](JA-UO-Commands-03#entry-api-uo-charprint) — ロードされたオブジェクトの上にあなただけに見える碑文を作成します。たとえば、選択したターゲットのマークやキャラクターの上の警告などです。これはキャラクターのスピーチやゲーム ウィンドウの下部に表示されるメッセージではありません。
- [UO.CharTitle](JA-UO-Commands-03#entry-api-uo-chartitle) — キャラクターのタイトルを読み上げます。
- [UO.CheckLag](JA-UO-Commands-03#entry-api-uo-checklag) — 割り当てられた時間内にゲームサーバーから新しい応答を受信したかどうかを確認します。ネットワーク遅延後にスクリプトを続行する前に便利です。
- [UO.CheckLOS](JA-UO-Commands-03#entry-api-uo-checklos) — CheckPortableLineOfSight を介して 2 つのマップポイント間のラインのローカル通過可能性をチェックします。
- [UO.CircleTrans](JA-UO-Commands-03#entry-api-uo-circletrans) — アクティブなプロファイルの透明度サークル設定を読み取るか変更します。
- [UO.ClearBadLocationList](JA-UO-Commands-03#entry-api-uo-clearbadlocationlist) — SetBadLocation によって保存されたすべてのペアを削除します。
- [UO.ClearBadObjectList](JA-UO-Commands-03#entry-api-uo-clearbadobjectlist) — 現在のランタイムで SetBadObject によって追加されたすべての type/hue/radius ルールを削除します。
- [UO.ClearChatUserIgnore](JA-UO-Commands-03#entry-api-uo-clearchatuserignore) — 大文字と小文字を区別しない送信者名フィルター JournalManager をすべて削除します。
- [UO.ClearClassMask](JA-UO-Commands-03#entry-api-uo-clearclassmask) — 現在のスクリプト ランタイムの 1 つのカスタム機器ルールまたはすべてのルールを削除します。セットを再構成する前、または一時的な優先順位を無効にする前に役立ちます。
- [UO.ClearContextMenu](JA-UO-Commands-03#entry-api-uo-clearcontextmenu) — 現在のローカル コンテキスト メニュー モデルを削除します。
- [UO.ClearFigures](JA-UO-Commands-03#entry-api-uo-clearfigures) — すべてのカスタム マップ形状とそのランタイム エントリを削除します。
- [UO.ClearFindList](JA-UO-Commands-04#entry-api-uo-clearfindlist) — 現在のランタイムの 1 つの名前付き検索セット、またはすべてのセット AddFindList の定義を削除します。ルールが蓄積するのを防ぐためにフィルターを再構成する前に使用されます。
- [UO.ClearGumpsIgnore](JA-UO-Commands-04#entry-api-uo-cleargumpsignore) — 無視されたガンプ ID とガンプ serial ランタイムの両方のセットをクリアします。
- [UO.ClearIgnoreList](JA-UO-Commands-04#entry-api-uo-clearignorelist) — 検索例外をリセットします。名前付き - type/hue の 1 セットのみ。引数なし - すべての名前付きセットと、Ignore を通じて追加されたすべての serial。クリーンなルールで新しい並べ替えを開始すると便利です。
- [UO.ClearInfoWindow](JA-UO-Commands-04#entry-api-uo-clearinfowindow) — クライアントのテキストウィンドウの行をクリアします。
- [UO.ClearJournal](JA-UO-Commands-04#entry-api-uo-clearjournal) — 共有ローカルログから行を削除します。
- [UO.ClearJournalIgnore](JA-UO-Commands-04#entry-api-uo-clearjournalignore) — すべてのテキスト フィルター JournalManager を削除します。
- [UO.ClearShopList](JA-UO-Commands-04#entry-api-uo-clearshoplist) — この所有者の購入／売却ルールを空にして両方の自動処理を無効にします。リスト定義と戦利品ルールは残し、送信済みサーバー要求は取り消しません。
- [UO.ClearSystemJournal](JA-UO-Commands-04#entry-api-uo-clearsystemjournal) — 著者名 System の行を削除します。
- [UO.ClearUserStatics](JA-UO-Commands-04#entry-api-uo-clearuserstatics) — すべてのユーザー静的ランタイム エントリとローカル静的マネージャー オブジェクトを削除します。
- [UO.Click](JA-UO-Commands-04#entry-api-uo-click) — GameActions.SingleClick 経由でオブジェクトのシングルクリックを送信します。
- [UO.ClickOnObject](JA-UO-Commands-04#entry-api-uo-clickonobject) — GameActions.SingleClick 経由でオブジェクトのシングルクリックを送信します。
- [UO.ClientHide](JA-UO-Commands-04#entry-api-uo-clienthide) — serial のロード済みアイテムまたはその他のキャラクター (コンテナ、ペーパードール、装備アイテムなど) を ClassicUO 表示のみで非表示にします。
- [UO.ClientInfo](JA-UO-Commands-04#entry-api-uo-clientinfo) — 実行中のクライアントに関する簡単な情報を読み取ります。
- [UO.ClientMarkChar](JA-UO-Commands-04#entry-api-uo-clientmarkchar) — クライアントラベル LastTarget および/または LastAttack を更新します。
- [UO.ClientPath](JA-UO-Commands-04#entry-api-uo-clientpath) — クライアントのインストール/実行可能ディレクトリを返します。
- [UO.ClientPrint](JA-UO-Commands-04#entry-api-uo-clientprint) — スクリプトの進行状況または停止条件に関するローカル メッセージを表示します。他のプレイヤーではなく、あなたがそれを見ます。
- [UO.ClientPrintEx](JA-UO-Commands-04#entry-api-uo-clientprintex) — ロードされたオブジェクトの上にあなただけに見える碑文を作成します。たとえば、選択したターゲットのマークやキャラクターの上の警告などです。これはキャラクターのスピーチやゲーム ウィンドウの下部に表示されるメッセージではありません。
- [UO.ClientProfilePath](JA-UO-Commands-04#entry-api-uo-clientprofilepath) — 現在のクライアント プロファイル ディレクトリを返します。
- [UO.ClientRequestObjectTarget](JA-UO-Commands-04#entry-api-uo-clientrequestobjecttarget) — アイテムまたはキャラクターを手動で選択するためのローカル十字線を開きます。
- [UO.ClientRequestTileTarget](JA-UO-Commands-04#entry-api-uo-clientrequesttiletarget) — ポイント/タイルまたはオブジェクトを手動で選択するためのローカル十字線を開きます。
- [UO.ClientTargetResponse](JA-UO-Commands-04#entry-api-uo-clienttargetresponse) — 最後のローカル ClientRequest* の結果を配列にコピーします。
- [UO.ClientTargetResponsePresent](JA-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) — 最後のローカル選択リクエストに対する応答が受信されたかどうかを確認します。
- [UO.CloseClientGump](JA-UO-Commands-04#entry-api-uo-closeclientgump) — ServerSerial が渡された ID と一致するローカルサーバーのガンプを削除します。
- [UO.CloseClientUIWindow](JA-UO-Commands-04#entry-api-uo-closeclientuiwindow) — 特定のオブジェクトの指定されたタイプのローカル クライアント ウィンドウを閉じます。たとえば、キャラクターの紙人形、ステータス、バックパックのウィンドウを削除できます。このコマンドはゲーム クライアントを閉じず、サーバーのガンプ ボタンにも応答しません。
- [UO.CloseHandle](JA-UO-Commands-04#entry-api-uo-closehandle) — Client.Game.Exit を介して現在のクライアント アプリケーションを終了するように要求します。
- [UO.CloseMenu](JA-UO-Commands-04#entry-api-uo-closemenu) — CancelForBadNewbie を介して、アクティブな古いサーバーのメニューをすべてキャンセルします。
- [UO.CloseSimpleGump](JA-UO-Commands-04#entry-api-uo-closesimplegump) — 厳密なインデックスによって閉じることが許可されているサーバー ガンプをローカルで閉じます。
- [UO.CloseUO](JA-UO-Commands-04#entry-api-uo-closeuo) — Client.Game.Exit を介して現在のクライアント アプリケーションを終了するように要求します。
- [UO.ColdResist](JA-UO-Commands-04#entry-api-uo-coldresist) — 現在のキャラクターの抵抗フィールド「冷気」を読み取ります。
- [UO.ColorPrint](JA-UO-Commands-04#entry-api-uo-colorprint) — スクリプトの進行状況または停止条件に関するローカル メッセージを表示します。他のプレイヤーではなく、あなたがそれを見ます。
- [UO.CommandPrefix](JA-UO-Commands-04#entry-api-uo-commandprefix) — 引数なしで読み取り、引数を1つ指定して変更 — チャットコマンドの接頭辞.
- [UO.ConColor](JA-UO-Commands-05#entry-api-uo-concolor) — このスクリプト ランタイムの後続のシステム メッセージに UO hue を設定します。
- [UO.ConfirmTrade](JA-UO-Commands-05#entry-api-uo-confirmtrade) — 選択した取引所にカスタム同意フラグを設定します。
- [UO.Connect](JA-API-UO-Connect) — 現在のクライアント セッションの接続または再接続を要求します。
- [UO.Connected](JA-API-UO-Connected) — 現在のセッションがゲーム ワールド内にあるかどうか、およびそのゲーム接続が開いているかどうかを確認します。キャラクターの行動前や入力待ちの際に使用します。
- [UO.ConnectedTime](JA-UO-Commands-05#entry-api-uo-connectedtime) — キャラクターがワールドに最後に成功したときのカレンダー スタンプを返します。同じタスクを続行する前に待機中または一時停止中に接続が変更されたかどうかを理解するのに役立ちます。
- [UO.ConsoleEntryReply](JA-UO-Commands-05#entry-api-uo-consoleentryreply) — MessageManager.SendServerPromptResponse を介してアクティブなサーバー プロンプトにテキストで応答します。
- [UO.ConsoleEntryUnicodeReply](JA-UO-Commands-05#entry-api-uo-consoleentryunicodereply) — MessageManager.SendServerPromptResponse を介してアクティブなサーバー プロンプトにテキストで応答します。
- [UO.ConsolePrint](JA-UO-Commands-05#entry-api-uo-consoleprint) — スクリプトの進行状況または停止条件に関するローカル メッセージを表示します。他のプレイヤーではなく、あなたがそれを見ます。
- [UO.ContainerOf](JA-UO-Commands-05#entry-api-uo-containerof) — 項目の直接の親を読み取ります。
- [UO.ContainerOff](JA-UO-Commands-05#entry-api-uo-containeroff) — 指定された受信側ランタイム コンテナーをリセットします。
- [UO.ConvertIntegerToFlags](JA-UO-Commands-05#entry-api-uo-convertintegertoflags) — タイル フラグの数値マスクを解析して列挙名 TileFlag の配列にします。
- [UO.Count](JA-UO-Commands-05#entry-api-uo-count) — 検索を実行し、見つかったアイテムの単位を集計します。
- [UO.CountEx](JA-API-UO-CountEx) — コンテナ直下のアイテム数を数え、入れ子のバッグは検索しません。地面では該当するキャラクター/NPC も各 1 として数えます。FindDistance、FindVertical、Ignore は有効です。FindItem、FindCount、FindFullQuantity、GetFoundItems は変更しません。
- [UO.CountGround](JA-UO-Commands-05#entry-api-uo-countground) — 検索を実行し、見つかったアイテムの単位を集計します。

<a name="uo-letter-d"></a>

## D

- [UO.Date](JA-UO-Commands-05#entry-api-uo-date) — コンピューターのローカルカレンダーの日付をYYMMDDという数値で読み取ります。毎日の一連のアクティビティに名前を付けたり、日付の変更を検出したりするのに役立ちます。
- [UO.Dead](JA-UO-Commands-05#entry-api-uo-dead) — キャラクターの死亡を確認します。
- [UO.DeleteFindList](JA-UO-Commands-05#entry-api-uo-deletefindlist) — 指定されたリスト、list/type、または list/type/color プレフィックスに一致するすべての定義を削除します。残りの設定ルールを維持しながら、1 種類のアイテムまたは特定の hue を削除できます。
- [UO.DeleteIgnoreList](JA-UO-Commands-05#entry-api-uo-deleteignorelist) — 名前付きフィルター全体、またはそのフィルター内で選択されたルールを削除します。他の例外を除いて、特定の type または hue を検索に戻す必要がある場合に使用します。
- [UO.DeleteJournal](JA-UO-Commands-05#entry-api-uo-deletejournal) — 共有ローカルログから行を削除します。
- [UO.DeleteObject](JA-UO-Commands-05#entry-api-uo-deleteobject) — 保存されているオブジェクト名をランタイム テーブルから削除します。
- [UO.Dex](JA-UO-Commands-05#entry-api-uo-dex) — キャラクターの現在の敏捷性（Dexterity、DEX）を読み取ります。
- [UO.Dexterity](JA-UO-Commands-05#entry-api-uo-dexterity) — キャラクターの現在の敏捷性（Dexterity、DEX）を読み取ります。
- [UO.Dir](JA-UO-Commands-05#entry-api-uo-dir) — クライアントモデルからキャラクターの方向を読み取ります。
- [UO.Direction](JA-UO-Commands-05#entry-api-uo-direction) — クライアントモデルからキャラクターの方向を読み取ります。
- [UO.Disarm](JA-UO-Commands-05#entry-api-uo-disarm) — 手から武器と盾を削除します: レイヤー1 と 2。衣服には影響しません。
- [UO.Disconnect](JA-API-UO-Disconnect) — 現在またはインストールされているクライアント トランスポートを切断し、再接続用のスクリプトを準備します。
- [UO.DisconnectedTime](JA-API-UO-DisconnectedTime) — 最後にゲーム接続が失われたときのカレンダー スタンプを返します。これは切断を診断し、接続が完了するまでの時間を見積もるために必要であり、ログイン試行回数を決定するために必要ではありません。
- [UO.Dismount](JA-API-UO-Dismount) — Mount と Dismount は手動ダブルクリックや戦闘モードの攻撃処理を使わず、使用要求を送ります。int は Mount レイヤー上の現在のアイテム serial であり、成功フラグではありません。応答は非同期なので Mount はまだ 0、Dismount は取り外し前の serial を返す場合があります。応答後に ObjAtLayer("Mount") を確認してください。
- [UO.Dist](JA-UO-Commands-05#entry-api-uo-dist) — 2 つのワールド ポイント間のセル単位の距離、つまり X と Y の間の絶対差の最大値を計算します。
- [UO.Drag](JA-UO-Commands-05#entry-api-uo-drag) — 特定の項目をカーソルに移動します。別の 4 つの引数フォームを使用して、Windows ウィンドウ内でマウスをドラッグします。
- [UO.DragItem](JA-UO-Commands-05#entry-api-uo-dragitem) — 特定のアイテムを選択し、それをこのランタイム DropItem のために記憶します。
- [UO.Dress](JA-UO-Commands-05#entry-api-uo-dress) — 以前に保存した名前付き衣類セットを復元します。
- [UO.DressSavedSet](JA-UO-Commands-06#entry-api-uo-dresssavedset) — 名前なしで UO.SetDress() を呼び出して保存した服のセットを復元します。
- [UO.DressSpeed](JA-UO-Commands-06#entry-api-uo-dressspeed) — 現在のランタイムでの着脱操作間の一時停止を読み取るか設定します。一連のアクションの送信がサーバー ルールに対して速すぎることを回避できます。
- [UO.Drop](JA-UO-Commands-06#entry-api-uo-drop) — 指定されたアイテムの完全な転送を実行します。デフォルトでは、キャラクターの下の地面に転送されます。
- [UO.DropCheckCoord](JA-UO-Commands-06#entry-api-uo-dropcheckcoord) — 地面にアイテムをドロップするときの座標範囲チェックを読み取りまたは変更します。
- [UO.DropDelay](JA-UO-Commands-06#entry-api-uo-dropdelay) — アイテム転送で使用されるGrabDelay 実行時遅延を読み取りまたは変更します。
- [UO.DropHere](JA-UO-Commands-06#entry-api-uo-drophere) — 指定されたアイテム/スタック全体をキャラクターの現在のポイントの地面に転送します。
- [UO.DropItem](JA-UO-Commands-06#entry-api-uo-dropitem) — 同じランタイムで Drag/DragItem によって以前に正常に選択されたアイテムをリセットします。
- [UO.Dump](JA-UO-Commands-06#entry-api-uo-dump) — クライアントが認識しているオブジェクトの診断スナップショットを印刷します。
- [UO.Dye](JA-UO-Commands-06#entry-api-uo-dye) — 転写されたカラーリングアイテムを使用します。 2 番目の引数は、オブジェクト UO.Wait-target を事前に設定します。

<a name="uo-letter-e"></a>

## E

- [UO.EasyObject](JA-UO-Commands-06#entry-api-uo-easyobject) — インタラクティブなターゲット クエリを使用せずにオブジェクト名を保存します。
- [UO.EmoteAction](JA-UO-Commands-06#entry-api-uo-emoteaction) — キャラクターアクション/アニメーション文字列名をGameActions.EmoteActionに送信します。
- [UO.EmptyContainer](JA-UO-Commands-06#entry-api-uo-emptycontainer) — チェスト、バッグ、死体の直接の中身をすべて指定されたコンテナに移します。最初のパラメータは常にミリ秒単位の遅延です。ソースが指定されていない場合は、ローカル スコープが表示されます。ソース コンテナを選択します。デフォルトの宛先は現在のキャラクターのバックパックです。
- [UO.EnergyResist](JA-UO-Commands-06#entry-api-uo-energyresist) — 現在のキャラクターの抵抗フィールド、つまりエネルギーを読み取ります。
- [UO.Equip](JA-UO-Commands-06#entry-api-uo-equip) — 選択したアイテムをキャラクターの指定したレイヤーに装備します。
- [UO.EquipDressSet](JA-UO-Commands-06#entry-api-uo-equipdressset) — 代替名 DressSavedSet: 同じ名前のない服のセットを復元します。
- [UO.EquipItems](JA-UO-Commands-06#entry-api-uo-equipitems) — 1 つのアイテムまたは一連のアイテムを装備します。各アイテムのレイヤーはウェアラブルデータによって決定されるため、アイテムはバックパックの上から着用できます。
- [UO.EquipLastWeapon](JA-UO-Commands-06#entry-api-uo-equiplastweapon) — 最後に保存した右手と左手のアイテムの再装備を要求します。
- [UO.EquipT](JA-UO-Commands-06#entry-api-uo-equipt) — バックパックからグラフィックでアイテムを探し、指定レイヤーへの装備を要求します。
- [UO.Equipt](JA-UO-Commands-06#entry-api-uo-equipt-integer) — レイヤー番号とグラフィックで装備を要求し、クライアントが受け付けたかを返します。
- [UO.EUO2ID](JA-UO-Commands-06#entry-api-uo-euo2id) — EasyUO リテラル表記を基数 26 で A=0 でデコードします。
- [UO.EUO2Inj](JA-UO-Commands-06#entry-api-uo-euo2inj) — EasyUO リテラル表記を基数 26 で A=0 でデコードします。
- [UO.EUO2Type](JA-UO-Commands-06#entry-api-uo-euo2type) — EasyUO リテラル表記を基数 26 で A=0 でデコードします。
- [UO.Exec](JA-UO-Commands-06#entry-api-uo-exec) — テキスト ゲーム コマンドを実行するか、登録された C# デリゲートまたはロードされた C# ファイルを実行します。
- [UO.Exists](JA-UO-Commands-06#entry-api-uo-exists) — クライアントのローカル環境に削除されていないオブジェクトが存在するかどうかを確認します。
- [UO.ExtChangeProfile](JA-UO-Commands-07#entry-api-uo-extchangeprofile) — セッションが切断されたときに、次のセルフクライアント接続用に選択したプロファイルを変更します。
- [UO.ExtendedInfo](JA-UO-Commands-07#entry-api-uo-extendedinfo) — 現在のクライアント接続構成の 4 つのフィールドを返します。

<a name="uo-letter-f"></a>

## F

- [UO.FillInfoWindow](JA-UO-Commands-07#entry-api-uo-fillinfowindow) — テキストウィンドウに一行追加して表示します。
- [UO.FillNewWindow](JA-UO-Commands-07#entry-api-uo-fillnewwindow) — クライアントのテキストウィンドウの内容を指定したテキストで置き換え、ウィンドウを表示します。
- [UO.FilterSpeech](JA-UO-Commands-07#entry-api-uo-filterspeech) — クライアント音声フィルタを有効または無効にします。
- [UO.FilterWeather](JA-UO-Commands-07#entry-api-uo-filterweather) — クライアント天気フィルターを有効または無効にします。
- [UO.FindAnyType](JA-UO-Commands-07#entry-api-uo-findanytype) — 指定された graphic ボディの 1 つで最も近いロード済みの mobile を検索します。特定の種類の生き物を検索するために使用されます。このチームはチェストや地面にあるアイテムを探しません。FindType/FindList が必要です。
- [UO.FindAtCoord](JA-UO-Commands-07#entry-api-uo-findatcoord) — 現在のマップの 1 つの正確な X/Y タイル上でロードされたワールド オブジェクトを検索します。
- [UO.FindByNotoriety](JA-UO-Commands-07#entry-api-uo-findbynotoriety) — 指定された悪名ステータスの 1 つを持つ最も近い他のキャラクター/NPC を検索します。最初に敵、味方、または観察対象を選択し、それから攻撃するか追跡するかを個別に決定する必要がある場合に便利です。
- [UO.FindCount](JA-UO-Commands-08#entry-api-uo-findcount) — ID が渡された場合、指定されたスタック内の 1 の数を読み取ります。引数のない形式は、最後の検索のオブジェクトの数という別の意味を保持します。
- [UO.FindDistance](JA-UO-Commands-08#entry-api-uo-finddistance) — デフォルトの水平検索半径を読み取るか変更します。
- [UO.FindFullQuantity](JA-UO-Commands-08#entry-api-uo-findfullquantity) — 最後の検索スナップショット内のユニットの合計数を読み取ります。
- [UO.FindItem](JA-UO-Commands-08#entry-api-uo-finditem) — 最後の通常検索の最初の結果の serial を読み取ります。
- [UO.FindList](JA-UO-Commands-08#entry-api-uo-findlist) — 複数のtype/hueにまたがって、ダウンロードしたアイテムやモバイルを検索します。最初の serial を文字列として返し、FindItem、FindCount、GetFoundItems の順序付けされた結果全体を保存します。
- [UO.FindMan](JA-UO-Commands-08#entry-api-uo-findman) — 知名度、距離、身長、体格、および hue から 1 つの serial を見つけます。自動攻撃を行わずにターゲットを事前に選択するために使用されます。
- [UO.FindMobile](JA-UO-Commands-08#entry-api-uo-findmobile) — ジョイント文字列フィルターを使用して、ロードされた最も近い 1 つのキャラクター/クリーチャーを検索します。プレイヤー本人は対象外となります。
- [UO.FindNotoriety](JA-UO-Commands-08#entry-api-uo-findnotoriety) — 別の mobile を 1 つずつ body/type と許可された悪名を探します。正しい態度を備えた特定の種類のキャラクターが必要な場合に適しています。高度な形状を使用すると、半径、高さ、hue を制限できます。これは単なるオブジェクトの選択であり、攻撃ではありません。
- [UO.FindQuantity](JA-UO-Commands-08#entry-api-uo-findquantity) — 最初の検索結果の現在の数量を読み取ります。
- [UO.FindType](JA-UO-Commands-08#entry-api-uo-findtype) — クライアントが既にダウンロードしたアイテムやキャラクターの中から検索します。タイプ、色、コンテナ、距離、および追加のフィルターによって検索できます。結果は、選択したオブジェクトの 16 進文字列 serial です。空の文字列は一致しないことを意味します。このコマンド自体はコンテナを開けたり、アイテムを拾ったり、見つけたターゲットを攻撃したりしません。
- [UO.FindTypeEx](JA-UO-Commands-08#entry-api-uo-findtypeex) — コンテナまたは地面で 1 つのグラフィックと色を検索し、見つかった 1 つ ID を返します。
- [UO.FindTypesArrayEx](JA-UO-Commands-08#entry-api-uo-findtypesarrayex) — 1 回の走査で、さまざまなグラフィック、色、コンテナを検索し、見つかったもの ID を返します。完全なリストは GetFoundItems を介して読み取られます。
- [UO.FindVertical](JA-UO-Commands-08#entry-api-uo-findvertical) — デフォルトの検索で許可される高低差を読み取るか変更します。
- [UO.FireResist](JA-UO-Commands-08#entry-api-uo-fireresist) — 現在のキャラクターの抵抗フィールド (火) を読み取ります。
- [UO.Flying](JA-UO-Commands-08#entry-api-uo-flying) — キャラクターが現在飛行しているかどうかを確認します。これは通常、Gargoyle で必要です。たとえば、ルートを開始する前、またはフライトの有効化をリクエストする前です。 「私のキャラクターは今飛んでいますか?」という質問に答えます。議論なしで。このコマンドは状態を読み取るだけであり、キャラクターの飛行、着陸、移動を可能にするものではありません。
- [UO.Follow](JA-API-UO-Follow) — ロードされたキャラクター/NPC のバックグラウンド追跡、またはポイント X、Y、Z への移動を有効にします。移動中、クライアントは送信された停止条件をチェックします。スクリプトは呼び出し直後に実行を継続します。
- [UO.FollowAccuracyZ](JA-API-UO-FollowAccuracyZ) — キャラクターや NPC の ID を指定した `Follow` で許容する最大 Z 高度差を取得または設定します。
- [UO.Followers](JA-UO-Commands-09#entry-api-uo-followers) — キャラクターに次の飼い慣らされたクリーチャーまたは召喚されたクリーチャーのための十分なスペースがあるかどうかを事前に判断するのに役立ちます。 Followers は占有されている制御スロットを示し、FollowersMax はその合計制限を示します。これは近くにいる動物の数や移動コマンドFollowではありません。
- [UO.FollowersMax](JA-UO-Commands-09#entry-api-uo-followersmax) — キャラクターに次の飼い慣らされたクリーチャーまたは召喚されたクリーチャーのための十分なスペースがあるかどうかを事前に判断するのに役立ちます。 Followers は占有されている制御スロットを示し、FollowersMax はその合計制限を示します。これは近くにいる動物の数や移動コマンドFollowではありません。
- [UO.FollowState](JA-API-UO-FollowState) — 現在のスクリプト実行が開始した `UO.Follow` の状態を取得します。
- [UO.FontColor](JA-UO-Commands-09#entry-api-uo-fontcolor) — hue をこのスクリプトの後続のローカル UO.UOAMessage に設定します。キャラクターの音声の色、通常のUO.Print、InfoFindList、またはIDEのテーマは変更されません。
- [UO.Forget](JA-UO-Commands-09#entry-api-uo-forget) — メッセージなしで、保存された名前を実行時オブジェクトから削除します。
- [UO.FoundedParamId](JA-UO-Commands-09#entry-api-uo-foundedparamid) — 一致した検索パターンの代替の番号を返します。
- [UO.Frozen](JA-UO-Commands-09#entry-api-uo-frozen) — クライアントが認識しているキャラクターの麻痺フラグを確認します。
- [UO.FunRunning](JA-UO-Commands-09#entry-api-uo-funrunning) — 指定された名前で登録されたC#-コールバックが実行されるかどうかを確認します。結果 1 は手動一時停止を有効にします。完了またはキャンセルされたタスクには 0 が与えられます。

<a name="uo-letter-g"></a>

## G

- [UO.GameServerIPString](JA-UO-Commands-09#entry-api-uo-gameserveripstring) — 構成されたサーバーアドレスをクライアントのグローバル設定から読み取ります。
- [UO.GetAbilityID](JA-UO-Commands-09#entry-api-uo-getabilityid) — ID クライアントディレクトリ内の武器能力名または数値文字列を解決します。
- [UO.GetAbilityName](JA-UO-Commands-09#entry-api-uo-getabilityname) — ID ディレクトリから武器の能力の名前を返します。
- [UO.GetActiveAbility](JA-UO-Commands-09#entry-api-uo-getactiveability) — キャラクターの有効化された戦闘能力の名前を読み取ります。
- [UO.GetAlive](JA-UO-Commands-09#entry-api-uo-getalive) — 死の兆候のないオブジェクトの存在を確認します。
- [UO.GetAltName](JA-UO-Commands-09#entry-api-uo-getaltname) — クライアントが知っているキャラクターのタイトルを読み取ります。たとえば、名前の後の職業や署名などです。
- [UO.GetArmor](JA-UO-Commands-09#entry-api-uo-getarmor) — 現在のキャラクターの抵抗フィールド (物理的な鎧/抵抗) を読み取ります。
- [UO.GetArrayLength](JA-UO-Commands-09#entry-api-uo-getarraylength) — 限られた反復と安全なインデックス読み取りのために、直接の配列セルをカウントします。
- [UO.GetARStatus](JA-UO-Commands-09#entry-api-uo-getarstatus) — 現在のマネージャー セッションまたはグローバル クライアントの自動再接続のフラグを読み取ります。
- [UO.GetAutoBuyDelay](JA-UO-Commands-09#entry-api-uo-getautobuydelay) — `owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.
- [UO.GetAutoSellDelay](JA-UO-Commands-09#entry-api-uo-getautoselldelay) — `owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.
- [UO.GetBuffBarInfo](JA-UO-Commands-09#entry-api-uo-getbuffbarinfo) — 現在のキャラクターのバフアイコンのスナップショットを返します。
- [UO.GetCharsListForShard](JA-UO-Commands-09#entry-api-uo-getcharslistforshard) — クライアントが認識している現在のシャードのキャラクター名を返します。
- [UO.GetCliloc](JA-UO-Commands-09#entry-api-uo-getcliloc) — 完成したオブジェクトのプロパティ テキストを OPL から読み取ります。 GetTooltip と GetCliloc は同義語です。
- [UO.GetClilocByID](JA-UO-Commands-09#entry-api-uo-getclilocbyid) — ゲーム ファイルから cliloc テンプレートを変換し、渡されたパラメータを置き換えます。
- [UO.GetColdResist](JA-UO-Commands-10#entry-api-uo-getcoldresist) — 現在のキャラクターの抵抗フィールド「冷気」を読み取ります。
- [UO.GetColor](JA-UO-Commands-10#entry-api-uo-getcolor) — hue オブジェクトを読み取り、16 進文字列としてフォーマットします。
- [UO.GetContent](JA-UO-Commands-10#entry-api-uo-getcontent) — コンテナまたは地上に積まれているアイテムの内容を直接読み取ります。
- [UO.GetContextMenu](JA-UO-Commands-10#entry-api-uo-getcontextmenu) — 現在のコンテキスト メニュー モデルの項目文字列を読み取ります。
- [UO.GetDead](JA-UO-Commands-10#entry-api-uo-getdead) — キャラクターの死亡を確認します。
- [UO.GetDex](JA-UO-Commands-10#entry-api-uo-getdex) — キャラクターの現在の敏捷性（Dexterity、DEX）を読み取ります。
- [UO.GetDexterity](JA-UO-Commands-10#entry-api-uo-getdexterity) — キャラクターの現在の敏捷性（Dexterity、DEX）を読み取ります。
- [UO.GetDir](JA-UO-Commands-10#entry-api-uo-getdir) — クライアントモデルからキャラクターの方向を読み取ります。
- [UO.GetDirection](JA-UO-Commands-10#entry-api-uo-getdirection) — クライアントモデルからキャラクターの方向を読み取ります。
- [UO.GetDistance](JA-UO-Commands-10#entry-api-uo-getdistance) — 最大の X/Y 差に基づいてセル内の距離を測定します。これは経路探索を行わない幾何学的推定です。
- [UO.GetEasyUO](JA-UO-Commands-10#entry-api-uo-geteasyuo) — ユーザーの Windows レジストリ EasyUO から文字列を読み取ります。
- [UO.GetEnergyResist](JA-UO-Commands-10#entry-api-uo-getenergyresist) — 現在のキャラクターの抵抗フィールド、つまりエネルギーを読み取ります。
- [UO.GetEquipment](JA-UO-Commands-10#entry-api-uo-getequipment) — ゼロ以外のオブジェクト レイヤー上の機器のリストを読み取ります。
- [UO.GetFindedList](JA-UO-Commands-10#entry-api-uo-getfindedlist) — 最後の通常検索のリスト ID のコピーを作成します。
- [UO.GetFireResist](JA-UO-Commands-10#entry-api-uo-getfireresist) — 現在のキャラクターの抵抗フィールド (火) を読み取ります。
- [UO.GetFlags](JA-UO-Commands-10#entry-api-uo-getflags) — ローカルの既知のオブジェクトから Entity.Flags ビットマスクを読み取ります。
- [UO.GetFlying](JA-UO-Commands-10#entry-api-uo-getflying) — キャラクターが現在飛行しているかどうかを確認します。これは通常、Gargoyle で必要です。たとえば、ルートを開始する前、またはフライトの有効化をリクエストする前です。 「私のキャラクターは今飛んでいますか?」という質問に答えます。議論なしで。このコマンドは状態を読み取るだけであり、キャラクターの飛行、着陸、移動を可能にするものではありません。
- [UO.GetFollowers](JA-UO-Commands-10#entry-api-uo-getfollowers) — キャラクターに次の飼い慣らされたクリーチャーまたは召喚されたクリーチャーのための十分なスペースがあるかどうかを事前に判断するのに役立ちます。 Followers は占有されている制御スロットを示し、FollowersMax はその合計制限を示します。これは近くにいる動物の数や移動コマンドFollowではありません。
- [UO.GetFollowersMax](JA-UO-Commands-10#entry-api-uo-getfollowersmax) — キャラクターに次の飼い慣らされたクリーチャーまたは召喚されたクリーチャーのための十分なスペースがあるかどうかを事前に判断するのに役立ちます。 Followers は占有されている制御スロットを示し、FollowersMax はその合計制限を示します。これは近くにいる動物の数や移動コマンドFollowではありません。
- [UO.GetFoundedText](JA-UO-Commands-10#entry-api-uo-getfoundedtext) — 選択したログ エントリのテキストを返します。
- [UO.GetFoundedTextColor](JA-UO-Commands-10#entry-api-uo-getfoundedtextcolor) — 選択したログエントリの色を返します。
- [UO.GetFoundedTextID](JA-UO-Commands-10#entry-api-uo-getfoundedtextid) — 一致した検索パターンの代替の番号を返します。
- [UO.GetFoundedTextIndex](JA-UO-Commands-11#entry-api-uo-getfoundedtextindex) — 選択したエントリがまだログに保存されている場合は、そのエントリの現在のインデックスを返します。
- [UO.GetFoundedTextSerial](JA-UO-Commands-11#entry-api-uo-getfoundedtextserial) — 選択した日記エントリの作成者 serial を返します。
- [UO.GetFoundedTextTimer](JA-UO-Commands-11#entry-api-uo-getfoundedtexttimer) — 選択したログ エントリのミリ秒のタイムスタンプを返します。
- [UO.GetFoundItems](JA-UO-Commands-10#entry-api-uo-getfounditems) — 最後の通常検索のリスト ID のコピーを作成します。
- [UO.GetFrozen](JA-UO-Commands-11#entry-api-uo-getfrozen) — クライアントが認識しているキャラクターの麻痺フラグを確認します。
- [UO.GetGlobal](JA-API-UO-GetGlobal) — スクリプトとプロファイルで共有する文字列をキーで読みます。
- [UO.GetGlobalShared](JA-API-UO-GetGlobalShared) — スクリプトとプロファイルで共有する文字列をキーで読みます。
- [UO.GetGold](JA-UO-Commands-11#entry-api-uo-getgold) — 現在のキャラクターのステータスからゴールドの量を読み取ります。
- [UO.GetGraphic](JA-UO-Commands-11#entry-api-uo-getgraphic) — 項目の graphic または文字の body を読み取り、16 進数のテキストで返します。
- [UO.GetGump](JA-API-UO-GetGump) — 選択したサーバーガンプの 1 つのフィールドを読み取ります。ウィンドウ セレクターを明示的に設定できます。
- [UO.GetGumpButtonsDescription](JA-UO-Commands-11#entry-api-uo-getgumpbuttonsdescription) — 通常のサーバーのガンプ ボタンの説明を返します。
- [UO.GetGumpCount](JA-UO-Commands-11#entry-api-uo-getgumpcount) — 短縮版 GetGumpsCount: アクティブなサーバーガンプの数。
- [UO.GetGumpFullLines](JA-UO-Commands-11#entry-api-uo-getgumpfulllines) — ネストされたサーバーガンプを含む、すべての生きている要素の説明を返します。
- [UO.GetGumpID](JA-UO-Commands-11#entry-api-uo-getgumpid) — サーバーの Gump インデックスから GumpID ウィンドウ タイプ ID を読み取ります。
- [UO.GetGumpInfo](JA-API-UO-GetGumpInfo) — 単一サーバーガンプの識別子と要素の一貫したスナップショットを返します。
- [UO.GetGumpsCount](JA-UO-Commands-11#entry-api-uo-getgumpscount) — アクティブなサーバーのガンプの数を返します。
- [UO.GetGumpSerial](JA-UO-Commands-11#entry-api-uo-getgumpserial) — サーバーガンプインデックスによってserial​​インスタンス/ウィンドウ所有者を読み取ります。
- [UO.GetGumpShortLines](JA-UO-Commands-11#entry-api-uo-getgumpshortlines) — サーバーガンプのテキスト要素とボタンの説明を返します。
- [UO.GetGumpTextLines](JA-UO-Commands-11#entry-api-uo-getgumptextlines) — ラベル、HTML、入力フィールド、およびサーバー ガンプ スイッチのラベル​​の空でないテキストを返します。
- [UO.GetHidden](JA-UO-Commands-11#entry-api-uo-gethidden) — キャラクターのステルス性をテストします。
- [UO.GetHP](JA-UO-Commands-11#entry-api-uo-gethp) — ローカル モデルから現在の健全性を読み取ります。
- [UO.GetIgnoreList](JA-UO-Commands-11#entry-api-uo-getignorelist) — Ignore を介して serial フィルターに追加された特定の ID を表示します。どのアイテムがすでに処理され、再検索から除外されているかを確認するのに役立ちます。 AddIgnoreList の名前付きルール type/hue は、この配列には含まれません。
- [UO.GetInfo](JA-UO-Commands-11#entry-api-uo-getinfo) — 正確な文字セレクターの文字名のみを返します。
- [UO.GetInt](JA-UO-Commands-11#entry-api-uo-getint) — キャラクターの現在の知能 (Intelligence、INT) を読み取ります。
- [UO.GetIntelligence](JA-UO-Commands-11#entry-api-uo-getintelligence) — キャラクターの現在の知能 (Intelligence、INT) を読み取ります。
- [UO.GetJournal](JA-UO-Commands-11#entry-api-uo-getjournal) — 現在のインデックスにある行のテキストを読み取り、GetFoundedText/Line* のそのエントリを選択します。
- [UO.GetJournalColor](JA-UO-Commands-11#entry-api-uo-getjournalcolor) — 選択したエントリを変更せずに、現在のインデックスにある行の hue フィールドを読み取ります。
- [UO.GetJournalSerial](JA-UO-Commands-11#entry-api-uo-getjournalserial) — 選択したエントリを変更せずに、現在のインデックスにある行の serial フィールドを読み取ります。
- [UO.GetLandscapeTile](JA-UO-Commands-12#entry-api-uo-getlandscapetile) — 現在のカードの 1 つのセルのランドを読み取ります。
- [UO.GetLandTileAt](JA-UO-Commands-11#entry-api-uo-getlandtileat) — 選択したセルの拡張土地レコードを返します。
- [UO.GetLandTileData](JA-UO-Commands-11#entry-api-uo-getlandtiledata) — タイルデータから拡張土地参照​​レコードを読み取ります。
- [UO.GetLandTilesArray](JA-UO-Commands-11#entry-api-uo-getlandtilesarray) — 長方形内のgraphic/typeにある土地タイルを検索します。
- [UO.GetLandTilesArrayEx](JA-UO-Commands-12#entry-api-uo-getlandtilesarrayex) — 長方形内のgraphic/typeにある土地タイルを検索します。
- [UO.GetLastMenuItems](JA-UO-Commands-12#entry-api-uo-getlastmenuitems) — すでに開いている古いサーバーメニューの項目を読み取ります。
- [UO.GetLayer](JA-UO-Commands-12#entry-api-uo-getlayer) — アイテムの装備レイヤー名を読みます。
- [UO.GetLayerCount](JA-UO-Commands-12#entry-api-uo-getlayercount) — 1 つのセル内の地球以外のジオメトリ レコードをカウントします。
- [UO.GetLife](JA-UO-Commands-12#entry-api-uo-getlife) — ローカル モデルから現在の健全性を読み取ります。
- [UO.GetLocked](JA-UO-Commands-12#entry-api-uo-getlocked) — mobile 麻痺をチェックします。
- [UO.GetLuck](JA-UO-Commands-12#entry-api-uo-getluck) — キャラクターのステータスカウンター、つまり幸運ポイントを読み取ります。
- [UO.GetMana](JA-UO-Commands-12#entry-api-uo-getmana) — ローカルモデルから現在のマナを読み取ります。
- [UO.GetMapCell](JA-UO-Commands-12#entry-api-uo-getmapcell) — 1 つのマップ スクエア内のgraphic、高さ、および土地フラグを読み取ります。
- [UO.GetMaxHP](JA-UO-Commands-12#entry-api-uo-getmaxhp) — ローカル モデルから最大健全性を読み取ります。
- [UO.GetMaxLife](JA-UO-Commands-12#entry-api-uo-getmaxlife) — ローカル モデルから最大健全性を読み取ります。
- [UO.GetMaxMana](JA-UO-Commands-12#entry-api-uo-getmaxmana) — ローカルモデルから最大マナを読み取ります。
- [UO.GetMaxStam](JA-UO-Commands-12#entry-api-uo-getmaxstam) — ローカル モデルから最大耐久性を読み取ります。
- [UO.GetMaxStamina](JA-UO-Commands-12#entry-api-uo-getmaxstamina) — ローカル モデルから最大耐久性を読み取ります。
- [UO.GetMaxWeight](JA-UO-Commands-12#entry-api-uo-getmaxweight) — キャラクターのステータスカウンター（石の最大重量）を読み取ります。
- [UO.GetMenuItems](JA-UO-Commands-12#entry-api-uo-getmenuitems) — すでに開いている古いサーバーメニューの項目を読み取ります。
- [UO.GetMenuItemsEx](JA-UO-Commands-12#entry-api-uo-getmenuitemsex) — すでに開いている古いサーバーメニューの項目を読み取ります。
- [UO.GetMobile](JA-UO-Commands-12#entry-api-uo-getmobile) — 物件の記録を1件ずつコンパクトにまとめたID。
- [UO.GetMobiles](JA-UO-Commands-12#entry-api-uo-getmobiles) — 一致するロードされた文字/NPC の配列 ID を取得します。これは、スクリプトが複数のターゲットをチェックする必要がある場合、独自のターゲットを選択する場合、環境を計算する場合、またはアクションの前に独自の条件を追加する必要がある場合に必要です。
- [UO.GetMultiAllParts](JA-UO-Commands-12#entry-api-uo-getmultiallparts) — ある家のコンポーネントの記録を読み取ります。
- [UO.GetMultiPartsAtPosition](JA-UO-Commands-12#entry-api-uo-getmultipartsatposition) — 指定されたワールド セル内の家のコンポーネントを読み取ります。
- [UO.GetMultis](JA-UO-Commands-12#entry-api-uo-getmultis) — クライアントによってホーム/マルチとして認識されるロードされたオブジェクトのリスト。
- [UO.GetName](JA-UO-Commands-13#entry-api-uo-getname) — クライアントが知っているアイテムまたはキャラクターの名前を読み取ります。
- [UO.GetNextStepZ](JA-UO-Commands-13#entry-api-uo-getnextstepz) — 指定された方向の次のステップの推定高さを計算します。
- [UO.GetNotoriety](JA-UO-Commands-13#entry-api-uo-getnotoriety) — クライアントモデルからキャラクターの評判を読み取ります。
- [UO.GetParalisa](JA-UO-Commands-13#entry-api-uo-getparalisa) — クライアントが認識しているキャラクターの麻痺フラグを確認します。
- [UO.GetParalysed](JA-UO-Commands-13#entry-api-uo-getparalysed) — クライアントが認識しているキャラクターの麻痺フラグを確認します。
- [UO.GetParalyzed](JA-UO-Commands-13#entry-api-uo-getparalyzed) — クライアントが認識しているキャラクターの麻痺フラグを確認します。
- [UO.GetParent](JA-UO-Commands-13#entry-api-uo-getparent) — 項目の直接の親を読み取ります。
- [UO.GetPathArray](JA-UO-Commands-13#entry-api-uo-getpatharray) — 移動を実行せずに、キャラクターの現在位置から X/Y までのパスを返します。
- [UO.GetPathArray3D](JA-UO-Commands-13#entry-api-uo-getpatharray3d) — 高さ制御と追加のフィルターを使用して、世界の 2 点間の完全なパスの配列を計算します。
- [UO.GetPauseScriptOnDisconnectStatus](JA-UO-Commands-13#entry-api-uo-getpausescriptondisconnectstatus) — 現在の C# 実行所有者の切断時一時停止ポリシーを読み取ります。
- [UO.GetPetsCurrent](JA-UO-Commands-13#entry-api-uo-getpetscurrent) — キャラクターに次の飼い慣らされたクリーチャーまたは召喚されたクリーチャーのための十分なスペースがあるかどうかを事前に判断するのに役立ちます。 Followers は占有されている制御スロットを示し、FollowersMax はその合計制限を示します。これは近くにいる動物の数や移動コマンドFollowではありません。
- [UO.GetPetsMax](JA-UO-Commands-13#entry-api-uo-getpetsmax) — キャラクターに次の飼い慣らされたクリーチャーまたは召喚されたクリーチャーのための十分なスペースがあるかどうかを事前に判断するのに役立ちます。 Followers は占有されている制御スロットを示し、FollowersMax はその合計制限を示します。これは近くにいる動物の数や移動コマンドFollowではありません。
- [UO.GetPhysicalResist](JA-UO-Commands-13#entry-api-uo-getphysicalresist) — 現在のキャラクターの抵抗フィールド (物理的な鎧/抵抗) を読み取ります。
- [UO.GetPing](JA-UO-Commands-13#entry-api-uo-getping) — ゲームサーバーの応答遅延を読み取ります。引数を指定しないと、最後の次元が使用されます。タイムアウトを指定すると、新しい応答が要求されます。
- [UO.GetPlayerStatusText](JA-UO-Commands-13#entry-api-uo-getplayerstatustext) — オブジェクトの名前と状態の短いテキストを生成します。
- [UO.GetPoisoned](JA-UO-Commands-13#entry-api-uo-getpoisoned) — キャラクターの毒状態をチェックします。
- [UO.GetPoisonResist](JA-UO-Commands-13#entry-api-uo-getpoisonresist) — 現在のキャラクターの抵抗フィールド「毒」を読み取ります。
- [UO.GetPrice](JA-UO-Commands-13#entry-api-uo-getprice) — クライアントに知られている serial アイテムの Item.Price を読み取ります。
- [UO.GetProfile](JA-UO-Commands-13#entry-api-uo-getprofile) — サーバーがプロファイル ウィンドウに送信する公開文字の説明を読み取ります。メモを読んだり、選択したキャラクターの説明文を検索したりするのに便利です。これらはマネージャーのプロファイル設定ではありません。
- [UO.GetQuantity](JA-UO-Commands-13#entry-api-uo-getquantity) — 1 つのアイテムスタック内のユニット数を読み取ります。
- [UO.GetQuestArrow](JA-UO-Commands-13#entry-api-uo-getquestarrow) — サーバータスクの矢印の位置を読み取ります。サーバーから受け取った矢印がどこを指しているかをスクリプトが認識できるようにします。コマンド Track は読み取られません。
- [UO.GetRace](JA-UO-Commands-14#entry-api-uo-getrace) — クライアントモデルからキャラクターの種族を読み取ります。
- [UO.GetResist](JA-UO-Commands-14#entry-api-uo-getresist) — 数値または文字列セレクターを使用して、キャラクターの抵抗の 1 つを読み取ります。
- [UO.GetResistCold](JA-UO-Commands-14#entry-api-uo-getresistcold) — 現在のキャラクターの抵抗フィールド「冷気」を読み取ります。
- [UO.GetResistEnergy](JA-UO-Commands-14#entry-api-uo-getresistenergy) — 現在のキャラクターの抵抗フィールド、つまりエネルギーを読み取ります。
- [UO.GetResistFire](JA-UO-Commands-14#entry-api-uo-getresistfire) — 現在のキャラクターの抵抗フィールド (火) を読み取ります。
- [UO.GetResistPhysical](JA-UO-Commands-14#entry-api-uo-getresistphysical) — 現在のキャラクターの抵抗フィールド (物理的な鎧/抵抗) を読み取ります。
- [UO.GetResistPoison](JA-UO-Commands-14#entry-api-uo-getresistpoison) — 現在のキャラクターの抵抗フィールド「毒」を読み取ります。
- [UO.GetRun](JA-UO-Commands-14#entry-api-uo-getrun) — 最後に知られた方向 mobile の実行フラグをチェックします。
- [UO.GetRunMountTimer](JA-UO-Commands-14#entry-api-uo-getrunmounttimer) — 馬の 1 つの走行ステップの設定された間隔をミリ秒単位で表示します。モードを確認したり、タイミングを予測したり、一時的に減速する前に設定を保存したりするのに役立ちます。
- [UO.GetRunUnMountTimer](JA-UO-Commands-14#entry-api-uo-getrununmounttimer) — 設定された 1 歩行ステップの間隔をミリ秒単位で表示します。モードを確認したり、タイミングを予測したり、一時的に減速する前に設定を保存したりするのに役立ちます。
- [UO.GetScriptName](JA-UO-Commands-14#entry-api-uo-getscriptname) — アクティブな実行の表示名を読み取ります。
- [UO.GetScriptPath](JA-UO-Commands-14#entry-api-uo-getscriptpath) — アクティブな起動ソース ファイルのパスを読み取ります。
- [UO.GetScriptsCount](JA-UO-Commands-14#entry-api-uo-getscriptscount) — このクライアントでのアクティブな実行をカウントします。
- [UO.GetScriptsList](JA-UO-Commands-14#entry-api-uo-getscriptslist) — 現在の数値スクリプトインデックスを返します。
- [UO.GetScriptState](JA-UO-Commands-14#entry-api-uo-getscriptstate) — 実行ステータスをインデックスで読み取ります。
- [UO.GetSerial](JA-UO-Commands-14#entry-api-uo-getserial) — オブジェクト名をその serial に解決し、serial を 16 進文字列としてフォーマットします。
- [UO.GetSex](JA-UO-Commands-14#entry-api-uo-getsex) — クライアントモデルから性別と人種のコードを読み取ります。
- [UO.GetShopList](JA-UO-Commands-14#entry-api-uo-getshoplist) — NPC 販売者の最後のアクティブなオファーの製品を読み取ります。購入または販売する前に、種類、数量、価格を確認できます。
- [UO.GetSkillCap](JA-UO-Commands-14#entry-api-uo-getskillcap) — サーバーから受信したスキル制限を読み取ります。
- [UO.GetSkillCurrentValue](JA-UO-Commands-14#entry-api-uo-getskillcurrentvalue) — 修飾子付きのスキルの実効値を読み取ります。
- [UO.GetSkillLockState](JA-UO-Commands-14#entry-api-uo-getskilllockstate) — ローカルスキルチェンジモードを読み込みます。
- [UO.GetSkillValue](JA-UO-Commands-14#entry-api-uo-getskillvalue) — 修飾子なしでスキルの基本値を読み取ります。
- [UO.GetStam](JA-UO-Commands-14#entry-api-uo-getstam) — ローカルモデルから現在のスタミナを読み取ります。
- [UO.GetStamina](JA-UO-Commands-14#entry-api-uo-getstamina) — ローカルモデルから現在のスタミナを読み取ります。
- [UO.GetStaticArt](JA-UO-Commands-15#entry-api-uo-getstaticart) — インストールされている Ultima Online グラフィック ファイルから 1 つのグラフィック イメージを取得し、それを BMP 形式でメモリに返します。ゲーム リソース、アイコン サイズの確認、ピクセル カラーの読み取り、アイテムのカラー バージョンの比較に役立ちます。コマンド自体は、ウィンドウを開いたり、ファイルを保存したり、ワールド内のアイテムを検索したりしません。
- [UO.GetStaticTileAt](JA-UO-Commands-15#entry-api-uo-getstatictileat) — 選択したセルの地上 1 レコードの拡張レコードを返します。
- [UO.GetStaticTileData](JA-UO-Commands-15#entry-api-uo-getstatictiledata) — タイルデータから静的拡張参照エントリ graphic を読み取ります。
- [UO.GetStaticTiles](JA-UO-Commands-15#entry-api-uo-getstatictiles) — 現在のマップの 1 つのセルの地上のエントリを読み取ります。
- [UO.GetStaticTilesArray](JA-UO-Commands-15#entry-api-uo-getstatictilesarray) — 四角形内のgraphic/type によって静的/マルチ/アイテムのエントリを検索します。
- [UO.GetStaticTilesArrayEx](JA-UO-Commands-15#entry-api-uo-getstatictilesarrayex) — 四角形内のgraphic/type によって静的/マルチ/アイテムのエントリを検索します。
- [UO.GetStatLockState](JA-UO-Commands-15#entry-api-uo-getstatlockstate) — ローカル特性変更モードを読み出します。
- [UO.GetStatus](JA-UO-Commands-15#entry-api-uo-getstatus) — 指定されたmobileのステータスに関するサーバーリクエストを送信します。
- [UO.GetStr](JA-UO-Commands-15#entry-api-uo-getstr) — キャラクターの現在のパワー（Strength、Str）を読み取ります。
- [UO.GetStrength](JA-UO-Commands-15#entry-api-uo-getstrength) — キャラクターの現在のパワー（Strength、Str）を読み取ります。
- [UO.GetSurfaceZ](JA-UO-Commands-15#entry-api-uo-getsurfacez) — セル内の地表の平均高さを読み取ります。
- [UO.GetTileFlags](JA-UO-Commands-15#entry-api-uo-gettileflags) — プロパティ ビットマスク graphic をタイルデータ エントリから読み取ります。
- [UO.GetTileHeight](JA-UO-Commands-15#entry-api-uo-gettileheight) — tiledata エントリから高さ graphic を読み取ります。
- [UO.GetTileLayer](JA-UO-Commands-15#entry-api-uo-gettilelayer) — タイルデータエントリから機器レイヤー番号を読み取ります。
- [UO.GetTileName](JA-UO-Commands-15#entry-api-uo-gettilename) — tiledata エントリから名前 graphic を読み取ります。
- [UO.GetTileXYM](JA-UO-Commands-15#entry-api-uo-gettilexym) — 現在ロードされているゲーム カードのセルのオブジェクト チェーンから、一致する graphic ID を読み取ります。
- [UO.GetTitle](JA-UO-Commands-15#entry-api-uo-gettitle) — クライアントが知っているキャラクターのタイトルを読み取ります。たとえば、名前の後の職業や署名などです。
- [UO.GetTooltip](JA-UO-Commands-15#entry-api-uo-gettooltip) — 完成したオブジェクトのプロパティ テキストを OPL から読み取ります。 GetTooltip と GetCliloc は同義語です。
- [UO.GetTooltipRec](JA-UO-Commands-15#entry-api-uo-gettooltiprec) — 構造化プロパティ: cliloc ID および各エントリのパラメータ OPL を読み取ります。
- [UO.GetTradeContainer](JA-UO-Commands-15#entry-api-uo-gettradecontainer) — 2 つの交換コンテナのうちの 1 つの数値 serial を返します。
- [UO.GetTradeOpponent](JA-UO-Commands-15#entry-api-uo-gettradeopponent) — パートナーキャラクターの数値serialを返します。
- [UO.GetTradeOpponentName](JA-UO-Commands-15#entry-api-uo-gettradeopponentname) — 交換ウィンドウとともに受け取ったパートナー名を返します。
- [UO.GetType](JA-UO-Commands-15#entry-api-uo-gettype) — 項目の数値 graphic または文字の body を読み取ります。
- [UO.GetUserCodepage](JA-UO-Commands-15#entry-api-uo-getusercodepage) — プロファイル設定を読み取らずに、Encoding.Default.CodePage を返します。
- [UO.GetUserStatic](JA-UO-Commands-15#entry-api-uo-getuserstatic) — 保存されたユーザー静的レコードを読み取ります。
- [UO.GetUserStatics](JA-UO-Commands-16#entry-api-uo-getuserstatics) — 状態を読み取ります。UserStatics。
- [UO.GetWalkMountTimer](JA-UO-Commands-16#entry-api-uo-getwalkmounttimer) — 馬に乗って歩く 1 歩の設定された間隔をミリ秒単位で表示します。モードを確認したり、タイミングを予測したり、一時的に減速する前に設定を保存したりするのに役立ちます。
- [UO.GetWalkUnmountTimer](JA-UO-Commands-16#entry-api-uo-getwalkunmounttimer) — 設定された 1 歩行ステップの間隔をミリ秒単位で表示します。モードを確認したり、タイミングを予測したり、一時的に減速する前に設定を保存したりするのに役立ちます。
- [UO.GetWeaponAbilities](JA-UO-Commands-16#entry-api-uo-getweaponabilities) — Bridge は Player.Abilities を読み取り、((byte)value & 0x7F) ​​を適用し、正の ID を元の順序で保存します。
- [UO.GetWeight](JA-UO-Commands-16#entry-api-uo-getweight) — キャラクターのステータスカウンター、つまり現在の石の重量を読み取ります。
- [UO.GetWord](JA-UO-Commands-16#entry-api-uo-getword) — テキストから単一の単語またはフィールドを取得します。座標、優先順位のリスト、または保存されたスクリプト設定を解析するのに役立ちます。
- [UO.GetWordCount](JA-UO-Commands-16#entry-api-uo-getwordcount) — 空ではないテキストフィールドをカウントします。解析する前に座標の数を確認し、リストの列挙の境界を決定できます。
- [UO.GetWorldCell](JA-UO-Commands-16#entry-api-uo-getworldcell) — 選択したエリアの拡張地上レコード、地上レコード、およびロードされたワールド アイテムを読み取ります。
- [UO.GetWorldItems](JA-UO-Commands-16#entry-api-uo-getworlditems) — ワールド アイテムまたは選択したコンテナの配列 ID を返します。
- [UO.GetWorldNum](JA-UO-Commands-16#entry-api-uo-getworldnum) — クライアントモデルから現在のカード番号を読み取ります。
- [UO.GetWorldTilesArray](JA-UO-Commands-16#entry-api-uo-getworldtilesarray) — 選択したエリアの拡張地上レコード、地上レコード、およびロードされたワールド アイテムを読み取ります。
- [UO.GetX](JA-UO-Commands-16#entry-api-uo-getx) — ロードされたオブジェクトまたは現在のキャラクターの X フィールドを読み取ります。
- [UO.GetY](JA-UO-Commands-16#entry-api-uo-gety) — ロードされたオブジェクトまたは現在のキャラクターの Y フィールドを読み取ります。
- [UO.GetYellowBar](JA-UO-Commands-16#entry-api-uo-getyellowbar) — 黄色のヘルスバーフラグ mobile を確認します。
- [UO.GetZ](JA-UO-Commands-16#entry-api-uo-getz) — ロードされたオブジェクトまたは現在のキャラクターの Z フィールドを読み取ります。
- [UO.GListClear](JA-UO-Commands-09#entry-api-uo-glistclear) — 新しい一連のアクションの前に、一時リスト全体をクリアします。
- [UO.GListGet](JA-UO-Commands-09#entry-api-uo-glistget) — ルールまたはカウンター名によって一時リストから値を読み取ります。
- [UO.GListPosName](JA-UO-Commands-09#entry-api-uo-glistposname) — レコード名をその位置で読み取り、ルールを列挙します。
- [UO.GListPosValue](JA-UO-Commands-09#entry-api-uo-glistposvalue) — 事前に設定されたリストから、graphic などの位置に基づいてエントリの値を読み取ります。
- [UO.GListSet](JA-UO-Commands-09#entry-api-uo-glistset) — 名前付きの値を一時リストに書き込みます: 例: graphic 戦利品ルールやアイテム処理カウンター。
- [UO.GListSize](JA-UO-Commands-09#entry-api-uo-glistsize) — 一時リスト内の名前付きエントリをカウントして、空かどうかを確認したり、ブルート フォースを制限したりします。
- [UO.GlobalChatActiveChannel](JA-UO-Commands-16#entry-api-uo-globalchatactivechannel) — ChatManager.CurrentChannelName を読み取ります。
- [UO.GlobalChatChannelsList](JA-UO-Commands-16#entry-api-uo-globalchatchannelslist) — Bridge は ChatManager.Channels.Keys.OrderBy(name => name) を返します。
- [UO.GlobalChatJoinChannel](JA-UO-Commands-16#entry-api-uo-globalchatjoinchannel) — グローバル チャット チャネルへの参加を要求します。
- [UO.GlobalChatLeaveChannel](JA-UO-Commands-16#entry-api-uo-globalchatleavechannel) — グローバル チャット チャネルからの退出を要求します。
- [UO.GlobalChatSendMsg](JA-UO-Commands-16#entry-api-uo-globalchatsendmsg) — グローバル チャットにメッセージを送信します。
- [UO.Gold](JA-UO-Commands-16#entry-api-uo-gold) — 現在のキャラクターのステータスからゴールドの量を読み取ります。
- [UO.Grab](JA-UO-Commands-16#entry-api-uo-grab) — アイテムを指定/受信コンテナに転送するか、アイテム選択を開きます。
- [UO.Ground](JA-UO-Commands-16#entry-api-uo-ground) — 検索コンテナパラメータまたは転送先の特別なランド指定子を返します。
- [UO.GumpAutoCheckBox](JA-UO-Commands-16#entry-api-uo-gumpautocheckbox) — 最初の適切なサーバーガンプで要素の値を 1 回設定します。要素がまだ存在しない場合は、待ち時間が節約されます。
- [UO.GumpAutoRadiobutton](JA-UO-Commands-17#entry-api-uo-gumpautoradiobutton) — 最初の適切なサーバーガンプで要素の値を 1 回設定します。要素がまだ存在しない場合は、待ち時間が節約されます。
- [UO.GumpAutoTextEntry](JA-UO-Commands-17#entry-api-uo-gumpautotextentry) — 最初の適切なサーバーガンプで要素の値を 1 回設定します。要素がまだ存在しない場合は、待ち時間が節約されます。
- [UO.GumpExists](JA-UO-Commands-17#entry-api-uo-gumpexists) — 1 つのセレクターまたは正確なペア serial/GumpID を使用して、サーバー Gump の存在を確認します。
- [UO.GumpObject](JA-UO-Commands-17#entry-api-uo-gumpobject) — 後続の呼び出しのために既存のサーバー ガンプを選択します。

<a name="uo-letter-h"></a>

## H

- [UO.Help](JA-UO-Commands-17#entry-api-uo-help) — C# Scripts IDE のローカルヒントを表示します。
- [UO.HelpRequest](JA-UO-Commands-17#entry-api-uo-helprequest) — サーバーのヘルプ メニューを要求します。
- [UO.Hex2Int](JA-UO-Commands-17#entry-api-uo-hex2int) — 数値または数値テキストを int に変換します。
- [UO.Hidden](JA-UO-Commands-17#entry-api-uo-hidden) — キャラクターのステルス性をテストします。
- [UO.Hide](JA-API-UO-Hide) — Hide は読み込み済みの物件をローカルで隠し、Hiding スキルは使いません。Resend/Resync はこの状態を解除し、元の描画状態を戻します。繰り返し Hide した場合も同じです。物件情報やサーバーの Hidden フラグは変わりません。
- [UO.HighJournal](JA-UO-Commands-17#entry-api-uo-highjournal) — 利用可能な最大のログ インデックスを返します。
- [UO.HP](JA-UO-Commands-17#entry-api-uo-hp) — ローカル モデルから現在の健全性を読み取ります。
- [UO.HTTP_Body](JA-UO-Commands-17#entry-api-uo-http_body) — このスクリプトの最後の HTTP 応答のテキストを読み取ります。たとえば、HTTP_Get の後、設定を使用して JSON を解析したり、サービスの応答を予期される文字列と比較したりできます。読み取り自体はネットワークに送信されません。
- [UO.HTTP_Get](JA-UO-Commands-17#entry-api-uo-http_get) — HTTP/HTTPS にデータをロードします。サービスからの設定の読み取りまたはファイルの受信に適しています。ゲーム接続を管理したり、ダウンロードしたコードを実行したりしません。
- [UO.HTTP_Header](JA-UO-Commands-17#entry-api-uo-http_header) — このスクリプトの最後の HTTP 応答のヘッダー (Content-Type など) を読み取り、宣言されたデータ形式を調べます。これは、応答本文、要求ヘッダー、または数値コード HTTP ではありません。
- [UO.HTTP_Post](JA-UO-Commands-17#entry-api-uo-http_post) — POST メソッドを使用してテキストを HTTP サービスに送信し、応答テキストを返します。たとえば、スクリプトでルートの停止を報告できます。これは既成の Telegram/Discord コマンドではありません。プロトコル、認証、およびリクエスト形式は個別のサポートが必要です。

<a name="uo-letter-i"></a>

## I

- [UO.Ignore](JA-UO-Commands-17#entry-api-uo-ignore) — 通常の検索無視リストに serial を追加または削除します。
- [UO.IgnoreDistanceCheck](JA-UO-Commands-17#entry-api-uo-ignoredistancecheck) — 引数なしで読み取り、引数を1つ指定して変更 — ローカル距離確認の省略.
- [UO.IgnoreOff](JA-UO-Commands-17#entry-api-uo-ignoreoff) — 通常の無視リストから 1 つの serial を削除します。
- [UO.IgnoreReset](JA-UO-Commands-17#entry-api-uo-ignorereset) — 無視されたserialの通常リストをクリアします。
- [UO.IgnoreStaminaCheck](JA-UO-Commands-17#entry-api-uo-ignorestaminacheck) — 引数なしで読み取り、引数を1つ指定して変更 — ローカルスタミナ閾値の省略.
- [UO.Info](JA-API-UO-Info) — 読み込み済みのアイテムや生き物の情報を表示します。スクリプトにはテキストを返します。
- [UO.InfoColor](JA-API-UO-InfoColor) — アイテムやキャラクターの色を調べます。引数がなければ、チャットでは対象を選び、スクリプトでは最後の対象を読みます。
- [UO.InfoFindList](JA-API-UO-InfoFindList) — 保存した検索リストの項目と件数を表示します。
- [UO.InfoGump](JA-API-UO-InfoGump) — ID またはインデックスでゲームウィンドウを調べます。引数がなければ最後のウィンドウを選びます。
- [UO.InfoGumps](JA-API-UO-InfoGumps) — 開いているゲームウィンドウを一覧表示します。
- [UO.InfoTile](JA-API-UO-InfoTile) — マップのマスの情報を読みます。引数のないスクリプトでは足元のマスを読みます。
- [UO.Inj2EUO](JA-UO-Commands-17#entry-api-uo-inj2euo) — EasyUO の 32 ビット数値 serial を文字 A..Z でエンコードします。
- [UO.InJournal](JA-UO-Commands-17#entry-api-uo-injournal) — ローカル ログでメッセージを検索し、見つかったレコードをそのフィールドとともに保存します。
- [UO.InJournalBetweenTimes](JA-UO-Commands-17#entry-api-uo-injournalbetweentimes) — 2 つの実行タイムスタンプ間の文字列を検索し、一致する最新のエントリを保存します。
- [UO.InParty](JA-UO-Commands-17#entry-api-uo-inparty) — クライアントのパーティー ステータスに基づいて、現在のグループの存在を確認します。
- [UO.Int](JA-UO-Commands-17#entry-api-uo-int) — キャラクターの現在の知能 (Intelligence、INT) を読み取ります。
- [UO.Int2Hex](JA-UO-Commands-17#entry-api-uo-int2hex) — int を 16 進数の serial 文字列としてフォーマットします。
- [UO.Intelligence](JA-UO-Commands-18#entry-api-uo-intelligence) — キャラクターの現在の知能 (Intelligence、INT) を読み取ります。
- [UO.InviteToParty](JA-UO-Commands-18#entry-api-uo-invitetoparty) — キャラクターをグループに参加させるための招待をリクエストします。
- [UO.IsActiveSpellAbility](JA-UO-Commands-18#entry-api-uo-isactivespellability) — サーバーが選択した能力/呪文のアクティブ状態を報告したかどうかを確認します。チャネリングされたアビリティを再アクティブ化する前に役立ちます。何もオンにせず、ターゲットをキャストしたり選択したりしません。
- [UO.IsAlive](JA-UO-Commands-18#entry-api-uo-isalive) — 死の兆候のないオブジェクトの存在を確認します。
- [UO.IsContainer](JA-UO-Commands-18#entry-api-uo-iscontainer) — ロードされたアイテムのグラフィック タイプのタイルデータ内のコンテナ フラグを確認します。
- [UO.IsDead](JA-UO-Commands-18#entry-api-uo-isdead) — キャラクターの死亡を確認します。
- [UO.IsFemale](JA-UO-Commands-18#entry-api-uo-isfemale) — 女性の性別属性 mobile を確認します。
- [UO.IsFlying](JA-UO-Commands-18#entry-api-uo-isflying) — キャラクターが現在飛行しているかどうかを確認します。これは通常、Gargoyle で必要です。たとえば、ルートを開始する前、またはフライトの有効化をリクエストする前です。 「私のキャラクターは今飛んでいますか?」という質問に答えます。議論なしで。このコマンドは状態を読み取るだけであり、キャラクターの飛行、着陸、移動を可能にするものではありません。
- [UO.IsFrozen](JA-UO-Commands-18#entry-api-uo-isfrozen) — クライアントが認識しているキャラクターの麻痺フラグを確認します。
- [UO.IsGump](JA-UO-Commands-18#entry-api-uo-isgump) — 少なくとも 1 つのアクティブなサーバー ガンプがあるかどうかを確認します。
- [UO.IsGumpCanBeClosed](JA-UO-Commands-18#entry-api-uo-isgumpcanbeclosed) — サーバーガンプをローカルで右クリックして閉じることが許可されているかどうかを確認します。
- [UO.IsHidden](JA-UO-Commands-18#entry-api-uo-ishidden) — キャラクターのステルス性をテストします。
- [UO.IsHouse](JA-UO-Commands-18#entry-api-uo-ishouse) — ロードされたオブジェクト (家、船、または別のマルチタイル構造物) のマルチ フラグを確認します。
- [UO.IsMineTile](JA-UO-Commands-18#entry-api-uo-isminetile) — セルの特性をローカル マップ データと照合してチェックします。
- [UO.IsMovable](JA-UO-Commands-18#entry-api-uo-ismovable) — クラシック UO 選択ルールを使用して、既知のアイテムの移植性のローカルな兆候をチェックします。
- [UO.IsMoving](JA-UO-Commands-18#entry-api-uo-ismoving) — クライアントのマップ上でキャラクターの現在の移動状態を取得します。
- [UO.IsNPC](JA-UO-Commands-18#entry-api-uo-isnpc-explicit) — 指定の ID が読み込み済みの生き物またはプレイヤーかを調べます。
- [UO.IsNpc](JA-UO-Commands-18#entry-api-uo-isnpc) — 生き物やプレイヤーが読み込み済みかを調べます。引数がなければ自分を調べます。
- [UO.IsObjectExists](JA-UO-Commands-18#entry-api-uo-isobjectexists) — クライアントのローカル環境に削除されていないオブジェクトが存在するかどうかを確認します。
- [UO.IsOnline](JA-UO-Commands-18#entry-api-uo-isonline) — 現在のセッションがゲーム ワールド内にあるかどうか、およびそのゲーム接続が開いているかどうかを確認します。キャラクターの行動前や入力待ちの際に使用します。
- [UO.IsParalysed](JA-UO-Commands-18#entry-api-uo-isparalysed) — クライアントが認識しているキャラクターの麻痺フラグを確認します。
- [UO.IsParalyzed](JA-UO-Commands-18#entry-api-uo-isparalyzed) — クライアントが認識しているキャラクターの麻痺フラグを確認します。
- [UO.IsPoisoned](JA-UO-Commands-18#entry-api-uo-ispoisoned) — キャラクターの毒状態をチェックします。
- [UO.IsRunning](JA-UO-Commands-18#entry-api-uo-isrunning) — 最後に知られた方向 mobile の実行フラグをチェックします。
- [UO.IsTrade](JA-UO-Commands-19#entry-api-uo-istrade) — 開いている安全な交換ウィンドウを確認します。
- [UO.IsTreeTile](JA-UO-Commands-19#entry-api-uo-istreetile) — セルの特性をローカル マップ データと照合してチェックします。
- [UO.IsWaitTargetActive](JA-UO-Commands-19#entry-api-uo-iswaittargetactive) — 準備された応答がターゲット キューに残っているかどうかを確認します。
- [UO.IsWarMode](JA-UO-Commands-19#entry-api-uo-iswarmode) — 戦闘態勢mobileを確認します。
- [UO.IsWaterTile](JA-UO-Commands-19#entry-api-uo-iswatertile) — セルの特性をローカル マップ データと照合してチェックします。
- [UO.IsWorldCellPassable](JA-UO-Commands-19#entry-api-uo-isworldcellpassable) — 隣接するワールド セルへの 1 つの遷移をチェックし、高さとともに通過可能フラグを返します。
- [UO.IsYellowHits](JA-UO-Commands-19#entry-api-uo-isyellowhits) — 黄色のヘルスバーフラグ mobile を確認します。

<a name="uo-letter-j"></a>

## J

- [UO.Journal](JA-UO-Commands-19#entry-api-uo-journal) — 現在のインデックスにある行のテキストを読み取り、GetFoundedText/Line* のそのエントリを選択します。
- [UO.JournalColor](JA-UO-Commands-19#entry-api-uo-journalcolor) — 選択したエントリを変更せずに、現在のインデックスにある行の hue フィールドを読み取ります。
- [UO.JournalSerial](JA-UO-Commands-19#entry-api-uo-journalserial) — 選択したエントリを変更せずに、現在のインデックスにある行の serial フィールドを読み取ります。
- [UO.JournalTimer](JA-UO-Commands-19#entry-api-uo-journaltimer) — 選択したエントリを変更せずに、現在のインデックスにある行のタイムスタンプ フィールドを読み取ります。

<a name="uo-letter-k"></a>

## K

- [UO.KeepGumpOpen](JA-UO-Commands-19#entry-api-uo-keepgumpopen) — ゲームウィンドウの表示維持.
- [UO.KeyPress](JA-UO-Commands-19#entry-api-uo-keypress) — 1 つ以上の仮想キーの押下を合成します。

<a name="uo-letter-l"></a>

## L

- [UO.LastAttack](JA-API-UO-LastAttack) — 最後の攻撃ターゲットのserialを読み取ります。
- [UO.LastContainer](JA-API-UO-LastContainer) — 最後のコンテナのserialを読み取ります。
- [UO.LastGump](JA-UO-Commands-19#entry-api-uo-lastgump) — 選択したサーバーガンプの 1 つのフィールドを読み取ります。このスクリプトによって選択されたウィンドウ、または現在のリストの最後の要素を使用します。
- [UO.LastJournalMessage](JA-UO-Commands-19#entry-api-uo-lastjournalmessage) — 最新のローカル ログ エントリのテキストを読み取ります。
- [UO.LastMessage](JA-UO-Commands-19#entry-api-uo-lastmessage) — 最新のローカル ログ エントリのテキストを読み取ります。
- [UO.LastObject](JA-API-UO-LastObject) — 最後に使用されたオブジェクトのserialを読み取ります。
- [UO.LastStatus](JA-UO-Commands-19#entry-api-uo-laststatus) — クライアントがステータスを受け入れた最後のオブジェクトの serial を返します。
- [UO.LastStatusX](JA-UO-Commands-19#entry-api-uo-laststatusx) — 最後に受け入れられたステータス オブジェクトの保存された X 座標を返します。
- [UO.LastStatusY](JA-UO-Commands-19#entry-api-uo-laststatusy) — 最後に受け入れられたステータス オブジェクトの保存された Y 座標を返します。
- [UO.LastStepQUsedDoor](JA-UO-Commands-19#entry-api-uo-laststepquseddoor) — 最後の StepQ コマンドのドア開放試行フラグを読み取るか、手動で変更します。
- [UO.LastTarget](JA-UO-Commands-19#entry-api-uo-lasttarget) — 最後に保存されたターゲットオブジェクトのserialを読み取ります。
- [UO.LastTargetX](JA-UO-Commands-19#entry-api-uo-lasttargetx) — 最後にターゲットを選択したときに保存された X 座標を読み取ります。
- [UO.LastTargetY](JA-UO-Commands-19#entry-api-uo-lasttargety) — 最後にターゲットを選択したときに保存された Y 座標を読み取ります。
- [UO.LastTile](JA-UO-Commands-19#entry-api-uo-lasttile) — 最後に保存されたタイル ターゲットを読み取ります。
- [UO.Launch](JA-UO-Commands-20#entry-api-uo-launch) — Windows で外部プログラムを起動するか、文書を開きます。
- [UO.LClick](JA-UO-Commands-19#entry-api-uo-lclick) — マウスの 1 回のクリック (左ボタン) を合成します。
- [UO.LDblClick](JA-UO-Commands-19#entry-api-uo-ldblclick) — マウスのダブルクリック: 左ボタンを合成します。
- [UO.Life](JA-UO-Commands-20#entry-api-uo-life) — ローカル モデルから現在の健全性を読み取ります。
- [UO.Light](JA-UO-Commands-20#entry-api-uo-light) — クライアントの全体的な照明をローカルに設定します。
- [UO.LimitMove](JA-API-UO-LimitMove) — UO.LimitMove() は目的地までの最大タイル数を返します。UO.LimitMove(distance) は設定を変更して新しい値を返します。初期値は 2000。0 は距離制限なし、負数はエラーとなり設定を変更しません。
- [UO.LineCount](JA-UO-Commands-20#entry-api-uo-linecount) — 最後の検索から一致する行の数を読み取ります。
- [UO.LineID](JA-UO-Commands-20#entry-api-uo-lineid) — 選択した日記エントリの著者の数値 serial を返します。
- [UO.LineIndex](JA-UO-Commands-20#entry-api-uo-lineindex) — 選択したエントリがまだログに保存されている場合は、そのエントリの現在のインデックスを返します。
- [UO.LineMsgType](JA-UO-Commands-20#entry-api-uo-linemsgtype) — 選択したログ エントリのネットワーク メッセージ タイプを返します。
- [UO.LineName](JA-UO-Commands-20#entry-api-uo-linename) — 選択した日記エントリの著者名を返します。
- [UO.LineTextColor](JA-UO-Commands-20#entry-api-uo-linetextcolor) — 選択したログ エントリの数値の色を返します。
- [UO.LineTextFont](JA-UO-Commands-20#entry-api-uo-linetextfont) — 選択したログ エントリのフォントを返します。
- [UO.LineTime](JA-UO-Commands-20#entry-api-uo-linetime) — 選択したログ エントリのカレンダー タイムスタンプを返します。
- [UO.LineType](JA-UO-Commands-20#entry-api-uo-linetype) — 選択したログ エントリのテキスト カテゴリを返します。
- [UO.LoadHotkeys](JA-UO-Commands-20#entry-api-uo-loadhotkeys) — 保存されたマクロとホットキーをロードします。
- [UO.LOSOptions](JA-UO-Commands-19#entry-api-uo-losoptions) — ローカルパラメータマスクLOSランタイムを読み取るか保存します。
- [UO.LowJournal](JA-UO-Commands-20#entry-api-uo-lowjournal) — 利用可能な最小のログ インデックスを返します。
- [UO.Luck](JA-UO-Commands-20#entry-api-uo-luck) — キャラクターのステータスカウンター、つまり幸運ポイントを読み取ります。

<a name="uo-letter-m"></a>

## M

- [UO.MakeFakeItem](JA-UO-Commands-20#entry-api-uo-makefakeitem) — ローカル クライアント アイテムのみを作成または変更します。
- [UO.Mana](JA-UO-Commands-20#entry-api-uo-mana) — ローカルモデルから現在のマナを読み取ります。
- [UO.MassMove](JA-UO-Commands-20#entry-api-uo-massmove) — 選択したタイプのアイテムの 1 回限りの一括転送を有効にします。 MassMove をアクティブ化した後、マウスで適切な項目を 1 つドラッグします。
- [UO.MassPriceMove](JA-UO-Commands-20#entry-api-uo-masspricemove) — ベンダーの在庫で自動価格設定を使用して、1 つの TYPE のアイテムを一括転送できます。ソースは最初の手動転送によって決定されます。各スタックは完全に転送され、1 つのアイテムとみなされます。価格要求の後、クライアントは応答し、それから初めてキューを続行します。
- [UO.MaxHP](JA-UO-Commands-20#entry-api-uo-maxhp) — ローカル モデルから最大健全性を読み取ります。
- [UO.MaxLife](JA-UO-Commands-20#entry-api-uo-maxlife) — ローカル モデルから最大健全性を読み取ります。
- [UO.MaxMana](JA-UO-Commands-21#entry-api-uo-maxmana) — ローカルモデルから最大マナを読み取ります。
- [UO.MaxStam](JA-UO-Commands-21#entry-api-uo-maxstam) — ローカル モデルから最大耐久性を読み取ります。
- [UO.MaxStamina](JA-UO-Commands-21#entry-api-uo-maxstamina) — ローカル モデルから最大耐久性を読み取ります。
- [UO.MaxWeight](JA-UO-Commands-21#entry-api-uo-maxweight) — キャラクターのステータスカウンター（石の最大重量）を読み取ります。
- [UO.MenuHookPresent](JA-UO-Commands-21#entry-api-uo-menuhookpresent) — `UO.MenuHookPresent()` は期限切れの登録を除去し、このクライアントに任意の所有者の有効な規則があれば `1`、なければ `0` を返します。
- [UO.MenuPresent](JA-UO-Commands-21#entry-api-uo-menupresent) — MenuPresent は WaitingMenu を直接呼び出します。
- [UO.Messenger](JA-UO-Commands-21#entry-api-uo-messenger) — テキスト通知と Telegram、Discord、または Viber メッセージの受信用のオブジェクトを作成します。たとえば、スクリプトはリソース収集の終了を通知したり、事前に指定されたユーザーからの停止要求をチェックしたりできます。オブジェクトを作成してもボットにはまだ接続されておらず、何も送信されません。
- [UO.MFGI](JA-UO-Commands-20#entry-api-uo-mfgi) — 現在の検索結果のリストを印刷します。
- [UO.MobileCanBeRenamed](JA-UO-Commands-21#entry-api-uo-mobilecanberenamed) — クライアントが mobile の名前を変更できるという既知の兆候を確認します。
- [UO.Morph](JA-UO-Commands-21#entry-api-uo-morph) — 現在のキャラクターの graphic をローカルに変更します。
- [UO.Mount](JA-API-UO-Mount) — Mount と Dismount は手動ダブルクリックや戦闘モードの攻撃処理を使わず、使用要求を送ります。int は Mount レイヤー上の現在のアイテム serial であり、成功フラグではありません。応答は非同期なので Mount はまだ 0、Dismount は取り外し前の serial を返す場合があります。応答後に ObjAtLayer("Mount") を確認してください。
- [UO.Move](JA-API-UO-Move) — クライアントのマップ上でキャラクターの現在の移動状態を取得します。
- [UO.moveBetweenTwoCorners](JA-UO-Commands-29#entry-api-uo-movebetweentwocorners) — 2 辺の正方形がブロックされた対角解像度。
- [UO.MoveBoat](JA-UO-Commands-21#entry-api-uo-moveboat) — ボートの方向と速度を要求します。
- [UO.moveCheckStamina](JA-UO-Commands-29#entry-api-uo-movecheckstamina) — この実行の移動に必要な最低スタミナ.
- [UO.moveExitOnDisconnect](JA-API-UO-moveExitOnDisconnect) — 接続が切断されたときに動作を停止/拒否します。
- [UO.moveHeuristicMult](JA-UO-Commands-29#entry-api-uo-moveheuristicmult) — パスファインダーのヒューリスティック乗数 (パーセンテージ)。
- [UO.moveHiddenObstacleRadius](JA-API-UO-moveHiddenObstacleRadius) — 現在の実行で見えない障害物を迂回する半径を読み書きします。初期値は 10 マスです。
- [UO.MoveItem](JA-UO-Commands-21#entry-api-uo-moveitem) — serial によって特定のアイテム/スタックを 1 つ輸送します。捕獲してコンテナまたは地面に落とします。
- [UO.MoveItems](JA-UO-Commands-21#entry-api-uo-moveitems) — すべての適切なアイテムをあるコンテナから別のコンテナまたは地面に直接移します。アイテムはgraphicとhueによって選択されます。各スタックは完全に転送されます。これは物を運ぶことであり、キャラクターの歩行や MassMove のインタラクティブな起動ではありません。
- [UO.MoveOff](JA-UO-Commands-21#entry-api-uo-moveoff) — 実行時状態で MoveEnabled フラグを変更します。これはユニバーサル文字ロックではありません。MoveXYZ、Step、マウスはこのフラグによって制御されません。
- [UO.MoveOn](JA-UO-Commands-21#entry-api-uo-moveon) — 実行時状態で MoveEnabled フラグを変更します。これはユニバーサル文字ロックではありません。MoveXYZ、Step、マウスはこのフラグによって制御されません。
- [UO.moveOpenDoor](JA-UO-Commands-29#entry-api-uo-moveopendoor) — 進行方向のドアを開けようとします。
- [UO.MoverStop](JA-UO-Commands-21#entry-api-uo-moverstop) — パスファインダーの自動ルートを停止します。
- [UO.moveThroughCorner](JA-UO-Commands-29#entry-api-uo-movethroughcorner) — 片側のセルがブロックされた場合のセル間の対角線の解像度。
- [UO.moveThroughNPC](JA-UO-Commands-29#entry-api-uo-movethroughnpc) — 文字を通過する試みを許可します。
- [UO.moveTurnCost](JA-UO-Commands-29#entry-api-uo-moveturncost) — パスを見つけるときに方向を変更すると追加コストがかかります。
- [UO.MoveXY](JA-API-UO-MoveXY) — 5 つの必須パラメーターを使用してキャラクターを X/Y に移動し、結果を待ちます。 必須の 5 つの引数に続けて、示された順序で最大 8 つの省略可能な引数を指定できます。
- [UO.MoveXYZ](JA-API-UO-MoveXYZ) — 別々の水平許容値と垂直許容値を使用して、キャラクターをワールド内の点に移動します。
- [UO.Moving](JA-UO-Commands-21#entry-api-uo-moving) — クライアントのマップ上でキャラクターの現在の移動状態を取得します。
- [UO.Msg](JA-UO-Commands-21#entry-api-uo-msg) — スクリプトの進行状況または停止条件に関するローカル メッセージを表示します。他のプレイヤーではなく、あなたがそれを見ます。

<a name="uo-letter-n"></a>

## N

- [UO.Name](JA-UO-Commands-21#entry-api-uo-name) — キャラクターの名前を読み上げます。
- [UO.Notoriety](JA-UO-Commands-21#entry-api-uo-notoriety) — クライアントモデルからキャラクターの評判を読み取ります。
- [UO.NumGumpButton](JA-UO-Commands-21#entry-api-uo-numgumpbutton) — 厳密なウィンドウ インデックスと正確な ButtonID に基づいて、既存のサーバーのガンプ ボタンをアクティブにします。
- [UO.NumGumpCheckBox](JA-UO-Commands-21#entry-api-uo-numgumpcheckbox) — サーバーガンプ内のフラグの状態をインデックスによって設定します。
- [UO.NumGumpRadiobutton](JA-UO-Commands-21#entry-api-uo-numgumpradiobutton) — サーバーガンプのラジオボタンの状態をインデックスによって設定します。
- [UO.NumGumpTextEntry](JA-UO-Commands-21#entry-api-uo-numgumptextentry) — サーバーガンプの入力フィールドのテキストをインデックスによって設定します。

<a name="uo-letter-o"></a>

## O

- [UO.ObjAtLayer](JA-UO-Commands-21#entry-api-uo-objatlayer) — 自分のキャラクターの装備の指定されたレイヤーにあるアイテムを検索します。
- [UO.ObjAtLayerEx](JA-UO-Commands-21#entry-api-uo-objatlayerex) — 指定されたロードされたキャラクターの指定されたレイヤー内のアイテム/コンテナを読み取ります。
- [UO.ObstacleLookAhead](JA-UO-Commands-22#entry-api-uo-obstaclelookahead) — 引数なしで読み取り、引数を1つ指定して変更 — 経路の先読み.
- [UO.ObstacleScanDistance](JA-UO-Commands-22#entry-api-uo-obstaclescandistance) — 引数なしで読み取り、引数を1つ指定して変更 — 横方向の迂回範囲.
- [UO.Online](JA-UO-Commands-22#entry-api-uo-online) — 現在のセッションがゲーム ワールド内にあるかどうか、およびそのゲーム接続が開いているかどうかを確認します。キャラクターの行動前や入力待ちの際に使用します。
- [UO.OpenContainer](JA-API-UO-OpenContainer) — コンテナを開くリクエスト。
- [UO.OpenDoor](JA-UO-Commands-22#entry-api-uo-opendoor) — キャラクターにドアを開けるよう要求します。
- [UO.OpenIDE](JA-API-UO-OpenIDE) — Bridge.OpenIDE は要求されたパスを準備し、Invoke は BadNewbieScriptEditorGump.Open(_world,requested) を呼び出します。ファイルのスクリプトは OpenIDE コマンドでは実行されません。

<a name="uo-letter-p"></a>

## P

- [UO.Paralyzed](JA-UO-Commands-22#entry-api-uo-paralyzed) — クライアントが認識しているキャラクターの麻痺フラグを確認します。
- [UO.PartyAcceptInvite](JA-UO-Commands-22#entry-api-uo-partyacceptinvite) — 保存されたグループへの招待を受け入れます。
- [UO.PartyCanLootMe](JA-UO-Commands-22#entry-api-uo-partycanlootme) — パーティーメンバーが死体からアイテムを削除できるかどうかを変更します。
- [UO.PartyDeclineInvite](JA-UO-Commands-22#entry-api-uo-partydeclineinvite) — 保存されたグループへの招待を拒否します。
- [UO.PartyLeave](JA-UO-Commands-22#entry-api-uo-partyleave) — 現在のキャラクターにグループからの脱退を要求します。
- [UO.PartyMembersList](JA-UO-Commands-22#entry-api-uo-partymemberslist) — Bridge は空ではない Party.Members エントリをフィルタリングして除外し、リスト順に serial を保存します。
- [UO.PartyPrivateMessageTo](JA-UO-Commands-22#entry-api-uo-partyprivatemessageto) — グループメンバーにプライベートメッセージを送信します。
- [UO.PartySay](JA-UO-Commands-22#entry-api-uo-partysay) — グループ全体にメッセージを送信します。
- [UO.PauseResumeScript](JA-API-UO-PauseResumeScript) — 1 つのアクティブな実行の手動一時停止を切り替えます。現在の進行状況を失うことなく、マイニングや別の手順を一時的に停止するために使用します。
- [UO.PauseScriptsOnDisconnect](JA-API-UO-PauseScriptsOnDisconnect) — 引数なしで読み取り、引数を1つ指定して変更 — 切断後の一時停止.
- [UO.PetsCurrent](JA-UO-Commands-22#entry-api-uo-petscurrent) — キャラクターに次の飼い慣らされたクリーチャーまたは召喚されたクリーチャーのための十分なスペースがあるかどうかを事前に判断するのに役立ちます。 Followers は占有されている制御スロットを示し、FollowersMax はその合計制限を示します。これは近くにいる動物の数や移動コマンドFollowではありません。
- [UO.PetsMax](JA-UO-Commands-22#entry-api-uo-petsmax) — キャラクターに次の飼い慣らされたクリーチャーまたは召喚されたクリーチャーのための十分なスペースがあるかどうかを事前に判断するのに役立ちます。 Followers は占有されている制御スロットを示し、FollowersMax はその合計制限を示します。これは近くにいる動物の数や移動コマンドFollowではありません。
- [UO.PhysicalResist](JA-UO-Commands-22#entry-api-uo-physicalresist) — 現在のキャラクターの抵抗フィールド (物理的な鎧/抵抗) を読み取ります。
- [UO.Picking](JA-UO-Commands-22#entry-api-uo-picking) — クライアントのカーソルが選択されたアイテムによって占められているかどうかを確認します。
- [UO.PlayWav](JA-UO-Commands-22#entry-api-uo-playwav) — ローカルオーディオファイルを再生します。
- [UO.Poison](JA-UO-Commands-22#entry-api-uo-poison) — 必要に応じて、特定のターゲットに毒スキルを使用します。
- [UO.Poisoned](JA-UO-Commands-22#entry-api-uo-poisoned) — キャラクターの毒状態をチェックします。
- [UO.PoisonResist](JA-UO-Commands-22#entry-api-uo-poisonresist) — 現在のキャラクターの抵抗フィールド「毒」を読み取ります。
- [UO.PredictedDirection](JA-UO-Commands-22#entry-api-uo-predicteddirection) — キャラクターがすでにキューに入れられたステップの後に、予測された方向側を読み取ります。
- [UO.PredictedX](JA-UO-Commands-22#entry-api-uo-predictedx) — キャラクターがすでにキューに入れられたステップの後に、予測された X 座標を読み取ります。
- [UO.PredictedY](JA-UO-Commands-22#entry-api-uo-predictedy) — キャラクターがすでにキューに入れられたステップの後に、予測された Y 座標を読み取ります。
- [UO.PredictedZ](JA-UO-Commands-22#entry-api-uo-predictedz) — キャラクターがすでにキューに入れられたステップの後に、予測される Z 高さを読み取ります。
- [UO.Press](JA-UO-Commands-22#entry-api-uo-press) — 1 つ以上の仮想キーの押下を合成します。
- [UO.Print](JA-UO-Commands-22#entry-api-uo-print) — スクリプトの進行状況または停止条件に関するローカル メッセージを表示します。他のプレイヤーではなく、あなたがそれを見ます。
- [UO.PrivateGetTile](JA-UO-Commands-22#entry-api-uo-privategettile) — ローカル セル内の指定された範囲で最初の graphic を検索します。
- [UO.ProfileName](JA-API-UO-ProfileName) — 現在のプロファイルの名前を読み取ります。
- [UO.ProfileShardName](JA-API-UO-ProfileShardName) — シャード名を読み取ります。
- [UO.ProxyIP](JA-UO-Commands-22#entry-api-uo-proxyip) — 現在のプロファイルのプロキシ アドレスを読み取り、接続する前に選択されたルートを確認します。
- [UO.ProxyPort](JA-UO-Commands-23#entry-api-uo-proxyport) — 現在のプロファイルのプロキシ ポートを読み取り、アドレスとポートのペアを確認します。

<a name="uo-letter-q"></a>

## Q

- [UO.QuestRequest](JA-UO-Commands-23#entry-api-uo-questrequest) — サーバータスクメニューを要求します。

<a name="uo-letter-r"></a>

## R

- [UO.Race](JA-UO-Commands-23#entry-api-uo-race) — クライアントモデルからキャラクターの種族を読み取ります。
- [UO.Random](JA-UO-Commands-23#entry-api-uo-random) — ランダムな整数を返します。新しい形式 UO.Random(min, max) は、最小値から最大値までの数値を選択します。以前の形式 UO.Random(max) が保持され、0 から max −1 までが選択されます。結果は変数に保存し、遅延、座標、インデックス、または条件として使用できます。
- [UO.RClick](JA-UO-Commands-23#entry-api-uo-rclick) — マウスの 1 回のクリック、つまり右ボタンを合成します。
- [UO.RDblClick](JA-UO-Commands-23#entry-api-uo-rdblclick) — マウスのダブルクリック、つまり右ボタンを合成します。
- [UO.ReadStaticsXY](JA-UO-Commands-23#entry-api-uo-readstaticsxy) — セル内の現在のカードのフラット静的レコードを読み取ります。
- [UO.ReceiveObjectName](JA-UO-Commands-23#entry-api-uo-receiveobjectname) — シングルクリック要求でオブジェクトの名前を要求します。
- [UO.RemoveEarrings](JA-UO-Commands-23#entry-api-uo-removeearrings) — Ear レイヤーからのアイテムの削除を要求します。
- [UO.RemoveFigure](JA-UO-Commands-23#entry-api-uo-removefigure) — ローカルマップ図をIDで削除します。
- [UO.RemoveFromParty](JA-UO-Commands-23#entry-api-uo-removefromparty) — serial までにグループメンバーの削除をリクエストします。
- [UO.RemoveHat](JA-UO-Commands-23#entry-api-uo-removehat) — Hat レイヤーからの項目の削除を要求します。
- [UO.RemoveNeckless](JA-UO-Commands-23#entry-api-uo-removeneckless) — ネックレイヤーからアイテムを削除するようリクエストします。
- [UO.RemoveRing](JA-UO-Commands-23#entry-api-uo-removering) — リングレイヤーからの項目の削除を要求します。
- [UO.RemoveUserStatic](JA-UO-Commands-23#entry-api-uo-removeuserstatic) — カスタム静的エントリを削除します。 ID.
- [UO.Rename](JA-UO-Commands-23#entry-api-uo-rename) — キャラクター/ペットの名前の変更をリクエストします。
- [UO.RenameMobile](JA-UO-Commands-23#entry-api-uo-renamemobile) — キャラクター/ペットの名前の変更をリクエストします。
- [UO.ReqProfile](JA-UO-Commands-23#entry-api-uo-reqprofile) — キャラクターの既知のプロフィールテキストを印刷します。
- [UO.RequestContextMenu](JA-UO-Commands-23#entry-api-uo-requestcontextmenu) — オブジェクトのコンテキスト メニューを要求します。
- [UO.RequestStats](JA-UO-Commands-23#entry-api-uo-requeststats) — serialでキャラクターのステータスをリクエストします。
- [UO.ReqVirtuesGump](JA-UO-Commands-23#entry-api-uo-reqvirtuesgump) — キャラクターの美徳ウィンドウを要求します。
- [UO.Resend](JA-API-UO-Resend) — 世界を再同期するリクエストを送信します。
- [UO.ResetProfile](JA-UO-Commands-23#entry-api-uo-resetprofile) — アクティブなプロファイルをデフォルト値にリセットします。
- [UO.ResistCold](JA-UO-Commands-23#entry-api-uo-resistcold) — 現在のキャラクターの抵抗フィールド「冷気」を読み取ります。
- [UO.ResistEnergy](JA-UO-Commands-23#entry-api-uo-resistenergy) — 現在のキャラクターの抵抗フィールド、つまりエネルギーを読み取ります。
- [UO.ResistFire](JA-UO-Commands-23#entry-api-uo-resistfire) — 現在のキャラクターの抵抗フィールド (火) を読み取ります。
- [UO.ResistPhysical](JA-UO-Commands-23#entry-api-uo-resistphysical) — 現在のキャラクターの抵抗フィールド (物理的な鎧/抵抗) を読み取ります。
- [UO.ResistPoison](JA-UO-Commands-23#entry-api-uo-resistpoison) — 現在のキャラクターの抵抗フィールド「毒」を読み取ります。

<a name="uo-letter-s"></a>

## S

- [UO.Salute](JA-UO-Commands-23#entry-api-uo-salute) — 挨拶アニメーションを要求します。
- [UO.SaveConfig](JA-UO-Commands-23#entry-api-uo-saveconfig) — 現在の ClassicUO プロファイルを保存します。
- [UO.SaveHotkeys](JA-UO-Commands-23#entry-api-uo-savehotkeys) — マクロとホットキーを保存します。
- [UO.Say](JA-UO-Commands-23#entry-api-uo-say) — キャラクターの通常の音声 (銀行家への住所やペットへのコマンドなど) をサーバーに送信します。
- [UO.SayU](JA-UO-Commands-24#entry-api-uo-sayu) — キャラクターの通常の音声 (銀行家への住所やペットへのコマンドなど) をサーバーに送信します。
- [UO.ScanInt](JA-UO-Commands-24#entry-api-uo-scanint) — 位置から始まる文字列内の最初の符号付き double/16 進数を検索します。
- [UO.SelectGump](JA-UO-Commands-24#entry-api-uo-selectgump) — 後続の呼び出しのために既存のサーバー ガンプを選択します。
- [UO.SelectIgnoreList](JA-UO-Commands-24#entry-api-uo-selectignorelist) — アクティブな名前付き検索フィルターを切り替えます。保存されたルールを削除せずに、マイニング、ソート、ターゲティングの間で例外セットを変更すると便利です。このコマンドは検索自体を実行しません。
- [UO.Self](JA-UO-Commands-24#entry-api-uo-self) — 現在の文字のIDを返します。
- [UO.Sell](JA-UO-Commands-24#entry-api-uo-sell) — この実行の default リストのルールを作成、更新、削除します。新しいルールは有効ですが、無効なリストを自動で有効にはしません。GUI のプロファイルは変更しません。
- [UO.SendGumpSelect](JA-UO-Commands-24#entry-api-uo-sendgumpselect) — 選択したサーバー ガンプの ButtonID を送信します。
- [UO.SendShopReply](JA-UO-Commands-24#entry-api-uo-sendshopreply) — NPC 販売者の最後のアクティブなオファーに製品選択を送信します。取引の方向性はオファーによって決まります。NPC から買うか、彼に売るかです。
- [UO.ServerPrint](JA-UO-Commands-24#entry-api-uo-serverprint) — スクリプトの進行状況または停止条件に関するローカル メッセージを表示します。他のプレイヤーではなく、あなたがそれを見ます。
- [UO.Set](JA-UO-Commands-24#entry-api-uo-set) — 3 つの従来の設定の 1 つを変更します。
- [UO.SetARExtParams](JA-UO-Commands-24#entry-api-uo-setarextparams) — シャードのリストからサーバーを指定し、以降のログイン用の文字を指定します。同じアカウントの特定のキャラクターによってスクリプトを再接続する必要がある場合に便利です。
- [UO.SetArm](JA-UO-Commands-24#entry-api-uo-setarm) — 名前付きセット内の現在の武器と盾を記憶します。
- [UO.SetARStatus](JA-UO-Commands-24#entry-api-uo-setarstatus) — 自動再接続を有効または無効にします。
- [UO.SetAutoBuyDelay](JA-UO-Commands-24#entry-api-uo-setautobuydelay) — `owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.
- [UO.SetAutoSellDelay](JA-UO-Commands-24#entry-api-uo-setautoselldelay) — `owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.
- [UO.SetBadLocation](JA-UO-Commands-24#entry-api-uo-setbadlocation) — 次のルート MoveXY、MoveXYZ の禁止セルのリストに X/Y を追加し、GetPathArray/GetPathArray3D を要求します。
- [UO.SetBadObject](JA-UO-Commands-24#entry-api-uo-setbadobject) — 次のルートから除外し、graphic と hue で選択されたロードされたワールド オブジェクトの周囲のセルのパスをクエリします。
- [UO.SetCatchBag](JA-UO-Commands-24#entry-api-uo-setcatchbag) — `Grab` でアイテムを移す先の容器を指定します。
- [UO.SetClassMask](JA-UO-Commands-24#entry-api-uo-setclassmask) — classMask のカスタム機器クラスを作成するか、UO.AttackNearest に置き換えます。 You choose a name and graphic/type things;組み込みの役職は必要ありません。
- [UO.SetContextMenuHook](JA-UO-Commands-24#entry-api-uo-setcontextmenuhook) — コンテキスト メニュー項目の 1 回限りの選択を登録します。
- [UO.SetDefault](JA-UO-Commands-24#entry-api-uo-setdefault) — 名前付きエイリアス serial を実行時状態で保存します。
- [UO.SetDress](JA-UO-Commands-24#entry-api-uo-setdress) — 現在着用している衣服や鎧を後で修復するために記憶します。
- [UO.SetDressSpeed](JA-UO-Commands-24#entry-api-uo-setdressspeed) — 着替えのリクエストの間に一時停止を設定します。
- [UO.SetEasyUO](JA-UO-Commands-24#entry-api-uo-seteasyuo) — 文字列値を Windows レジストリ EasyUO に書き込みます。
- [UO.SetEvent](JA-UO-Commands-25#entry-api-uo-setevent) — キャラクターの状態の変化の監視を有効または無効にし、1 回限りの反応または繰り返しの反応を選択できるようにします。たとえば、死亡後に残りのターゲットを一度キャンセルしたり、スタミナ低下に関する警告を受け取ることができます。ハンドラーは条件とは別に指定されます。メイン スクリプトは UO.Wait を実行し続ける必要があります。
- [UO.SetEventProc](JA-UO-Commands-25#entry-api-uo-seteventproc) — 観察された状態が変化したときにクライアントが実行する手順を指定します。 たとえば、健康が失われたとき、マナが変化したとき、または新しい mobile が現れたときです。
- [UO.SetGlobal](JA-API-UO-SetGlobal) — スクリプトとプロファイルで共有する文字列をキーで保存します。
- [UO.SetGlobalShared](JA-API-UO-SetGlobalShared) — スクリプトとプロファイルで共有する文字列をキーで保存します。
- [UO.SetGump](JA-UO-Commands-25#entry-api-uo-setgump) — 既存のサーバーガンプのフィールドを変更します。
- [UO.SetJournalLine](JA-UO-Commands-25#entry-api-uo-setjournalline) — 行のテキストを変更します。別の 1 引数形式で検索の下限を指定します。
- [UO.SetMulPath](JA-UO-Commands-25#entry-api-uo-setmulpath) — 実行時にパス文字列 mulPath を保存します。
- [UO.SetPauseScriptOnDisconnectStatus](JA-UO-Commands-25#entry-api-uo-setpausescriptondisconnectstatus) — 現在の C# 実行所有者の切断時一時停止ポリシーを変更します。
- [UO.SetRec](JA-UO-Commands-25#entry-api-uo-setrec) — 次のレガシー コマンド UO の記録を準備します。
- [UO.SetReceivingContainer](JA-UO-Commands-25#entry-api-uo-setreceivingcontainer) — 今後の Grab の受信コンテナを設定します。
- [UO.SetRunMountTimer](JA-UO-Commands-25#entry-api-uo-setrunmounttimer) — 馬に乗って走るときのステップ間隔を設定します。意図的に速度を落としたり、標準速度に戻したりする場合に使用します。このコマンドでは、標準テンポを超えて動きを速くすることはできません。
- [UO.SetRunUnmountTimer](JA-UO-Commands-25#entry-api-uo-setrununmounttimer) — 歩く歩幅の間隔を設定します。意図的に速度を落としたり、標準速度に戻したりする場合に使用します。このコマンドでは、標準テンポを超えて動きを速くすることはできません。
- [UO.SetScriptName](JA-UO-Commands-25#entry-api-uo-setscriptname) — 1 つのアクティブな実行の表示名を変更します。リスト内で実行中のタスクと GetScriptName を介して実行中のタスクを区別するのに役立ちます。
- [UO.SetSeason](JA-UO-Commands-25#entry-api-uo-setseason) — 表示される季節をローカルに変更します。
- [UO.SetShowZ](JA-UO-Commands-25#entry-api-uo-setshowz) — ローカルフラグ showZ ランタイムを変更します。
- [UO.SetSilentMode](JA-UO-Commands-25#entry-api-uo-setsilentmode) — ローカルフラグ SilentMode ランタイムを変更します。
- [UO.SetSkillLockState](JA-UO-Commands-25#entry-api-uo-setskilllockstate) — スキルモードへの変更を要求します。
- [UO.SetStatLockState](JA-UO-Commands-25#entry-api-uo-setstatlockstate) — 特性モードへの変更を要求します。
- [UO.SetStatState](JA-UO-Commands-25#entry-api-uo-setstatstate) — 特性モードへの変更を要求します。
- [UO.SetWalkMountTimer](JA-UO-Commands-25#entry-api-uo-setwalkmounttimer) — 馬上で歩くときの歩幅を設定します。意図的に速度を落としたり、標準速度に戻したりする場合に使用します。このコマンドでは、標準テンポを超えて動きを速くすることはできません。
- [UO.SetWalkUnmountTimer](JA-UO-Commands-25#entry-api-uo-setwalkunmounttimer) — 歩行ステップ間隔を設定します。意図的に速度を落としたり、標準速度に戻したりする場合に使用します。このコマンドでは、標準テンポを超えて動きを速くすることはできません。
- [UO.SetWarMode](JA-UO-Commands-25#entry-api-uo-setwarmode) — キャラクターの戦闘モードまたは平和モードを要求します。
- [UO.Sex](JA-UO-Commands-25#entry-api-uo-sex) — クライアントモデルから性別と人種のコードを読み取ります。
- [UO.ShardName](JA-API-UO-ShardName) — シャード名を読み取ります。
- [UO.ShardPath](JA-API-UO-ShardPath) — 現在のプロファイルのパスを読み取ります。
- [UO.Shop](JA-UO-Commands-25#entry-api-uo-shop) — 貿易ラインのローカルリストを出力します。
- [UO.ShowJournal](JA-UO-Commands-25#entry-api-uo-showjournal) — ローカルクライアントのログウィンドウを開きます。
- [UO.ShutdownWindows](JA-UO-Commands-25#entry-api-uo-shutdownwindows) — スクリプトから Windows をシャットダウンしようとする試みを常に拒否します。
- [UO.SingleProcedureExecution](JA-API-UO-SingleProcedureExecution) — 引数なしで読み取り、引数を1つ指定して変更 — 単一プロシージャの受付.
- [UO.SingleProcedurePerFile](JA-API-UO-SingleProcedurePerFile) — 引数なしで読み取り、引数を1つ指定して変更 — 同じファイルのプロシージャの直列実行.
- [UO.SkillLockState](JA-UO-Commands-26#entry-api-uo-skilllockstate) — スキルモードへの変更を要求します。
- [UO.SkillVal](JA-UO-Commands-26#entry-api-uo-skillval) — スキルまたはそのモード/成長のレガシー値を読み取ります。
- [UO.Snap](JA-UO-Commands-26#entry-api-uo-snap) — クライアントのグラフィックス ウィンドウのスナップショットを保存します。
- [UO.Snoop](JA-UO-Commands-26#entry-api-uo-snoop) — コンテナ/オブジェクトを使用し、通常はそれを開くように要求します。
- [UO.Sound](JA-UO-Commands-26#entry-api-uo-sound) — サウンドを再生するのは、 ID クライアントのリソースから。
- [UO.Specmove](JA-UO-Commands-26#entry-api-uo-specmove) — 1 つのステップ要求をブリッジに直接送信します。
- [UO.Stam](JA-UO-Commands-26#entry-api-uo-stam) — ローカルモデルから現在のスタミナを読み取ります。
- [UO.Stamina](JA-UO-Commands-26#entry-api-uo-stamina) — ローカルモデルから現在のスタミナを読み取ります。
- [UO.StartScript](JA-UO-Commands-26#entry-api-uo-startscript) — パスから C# スクリプトを起動し、実行中の件数またはエラーコードを返します。
- [UO.StealthCnt](JA-UO-Commands-26#entry-api-uo-stealthcnt) — キャラクターのローカル ステルス オフセット カウンターを読み取ります。
- [UO.Step](JA-UO-Commands-26#entry-api-uo-step) — 単一のステップ/ローテーションを要求し、ステップが送信された場合はサーバーの確認を待ちます。
- [UO.StepQ](JA-UO-Commands-26#entry-api-uo-stepq) — リクエストはキューを 1 ステップ通過します。追加のフォームは、キューが空いて確認されるまで待機する場合があります。
- [UO.StopAllScripts](JA-UO-Commands-26#entry-api-uo-stopallscripts) — 現在のセッションの実行でのみ機能します。実行せずに開いているタブはアクティブな起動ではありません。停止しても元のファイルは削除されず、サーバーへの接続も切断されません。
- [UO.StopBoat](JA-UO-Commands-26#entry-api-uo-stopboat) — ボートに動きを止めるよう要求します。
- [UO.StopScript](JA-UO-Commands-26#entry-api-uo-stopscript) — 一時停止中のものも含め、1 つのアクティブな起動のキャンセルを要求します。この実行を後で続行するのではなく、完了する必要がある場合に使用します。
- [UO.Str](JA-API-UO-Str) — キャラクターの現在の筋力（Strength）を取得します。
- [UO.Strength](JA-UO-Commands-26#entry-api-uo-strength) — キャラクターの現在のパワー（Strength、Str）を読み取ります。
- [UO.SubExists](JA-UO-Commands-26#entry-api-uo-subexists) — 指定された名前の C# デリゲートが現在の実行に登録されているかどうかを確認します。これは、リフレクションを通じて任意のメソッドを自動的に検索することなく、特定のセッションのコールバック関数のレジストリです。明示的にロードされたファイル入力には、キーによってアクセスすることもできます。

<a name="uo-letter-t"></a>

## T

- [UO.Target](JA-UO-Commands-26#entry-api-uo-target) — 予想されるターゲットをキャンセル/設定するか、明示的なターゲット パケットを送信します。
- [UO.TargetByResource](JA-UO-Commands-26#entry-api-uo-targetbyresource) — graphicでアイテムを検索し、指定されたターゲットを準備し、見つかったアイテムを使用します。
- [UO.TargetID](JA-UO-Commands-26#entry-api-uo-targetid) — 現在のターゲット カーソルの ID を読み取ります。
- [UO.Targeting](JA-UO-Commands-26#entry-api-uo-targeting) — クライアント内のアクティブなターゲット選択カーソルを確認します。
- [UO.TargetPresent](JA-API-UO-TargetPresent) — クライアント内のアクティブなターゲット選択カーソルを確認します。
- [UO.TargetToObject](JA-API-UO-TargetToObject) — すでにアクティブなサーバーターゲット serial オブジェクトに即座に応答します。
- [UO.TargetToTile](JA-API-UO-TargetToTile) — タイル座標を使用して、すでにアクティブなサーバー ターゲットに即座に応答します。
- [UO.TargetToXYZ](JA-UO-Commands-26#entry-api-uo-targettoxyz) — タイル座標を使用して、すでにアクティブなサーバー ターゲットに即座に応答します。
- [UO.Terminate](JA-UO-Commands-26#entry-api-uo-terminate) — 指定した実行、最後に開始した実行、またはすべての実行の停止を要求します。
- [UO.TerminateAll](JA-UO-Commands-26#entry-api-uo-terminateall) — 現在のセッションで動いているすべての実行の停止を要求します。
- [UO.TextClear](JA-UO-Commands-27#entry-api-uo-textclear) — ローカル テキスト ウィンドウのバッファをクリアします。
- [UO.TextClose](JA-UO-Commands-27#entry-api-uo-textclose) — ローカル テキスト ウィンドウを閉じて、バッファを保存します。
- [UO.TextOpen](JA-UO-Commands-27#entry-api-uo-textopen) — ローカルテキストウィンドウを開きます。
- [UO.TextPrint](JA-UO-Commands-27#entry-api-uo-textprint) — ローカル テキスト ウィンドウに行を追加して開きます。
- [UO.TicksAnim](JA-API-UO-TicksAnim) — 保存されたマークTicksAnimを読み取ります。
- [UO.TicksDead](JA-UO-Commands-27#entry-api-uo-ticksdead) — 初めて気づいた死亡を読み取るか、マークを付けます。
- [UO.TicksSkill](JA-API-UO-TicksSkill) — 保存されたマークTicksSkillを読み取ります。
- [UO.TicksSpell](JA-API-UO-TicksSpell) — 保存されたマークTicksSpellを読み取ります。
- [UO.TicksTarget](JA-UO-Commands-27#entry-api-uo-tickstarget) — WaitTargetObject/WaitTargetTile とその呼び出しシェルを介して、ターゲットの最後のプロビジョニング タイムスタンプを読み取ります。
- [UO.TicksUse](JA-API-UO-TicksUse) — 保存されたマークTicksUseを読み取ります。
- [UO.Time](JA-UO-Commands-27#entry-api-uo-time) — 数値 HHMMSS を使用してコンピューターのローカル時刻を読み取ります。持続時間を測定するためではなく、許容動作時間を選択するのに便利です。
- [UO.Timer](JA-UO-Commands-27#entry-api-uo-timer) — 現在のランタイムの実行時間を 10 分の 1 秒単位で読み取ります。独自の遅延やアクションマークに適しています。
- [UO.ToggleFly](JA-UO-Commands-27#entry-api-uo-togglefly) — 自分のガーゴイルの飛行を地上から飛行、飛行から地上に切り替えるよう要求します。これはアクションであり、UO.Flying() はステータスを確認するだけです。このコマンドは、特定のモードを必要とするルートの前に役立ちます。
- [UO.Track](JA-UO-Commands-27#entry-api-uo-track) — 座標へのローカル矢印を作成または削除します。返却場所を示すのに役立ちます。追跡スキルをトリガーせず、クリーチャーを検索せず、キャラクターを動かしません。
- [UO.TradeCheck](JA-UO-Commands-27#entry-api-uo-tradecheck) — 同意フラグを読み取ります。 3 つのパラメータのフォームでは、独自のチェックボックスも変更されます。
- [UO.TradeContainer](JA-UO-Commands-27#entry-api-uo-tradecontainer) — 交換コンテナの serial を 16 進文字列として返します。
- [UO.TradeCount](JA-UO-Commands-27#entry-api-uo-tradecount) — 開いている交換ウィンドウの数を返します。
- [UO.TradeName](JA-UO-Commands-27#entry-api-uo-tradename) — 交換ウィンドウからパートナーの名前をゼロからのインデックスで返します。
- [UO.TradeOpponent](JA-UO-Commands-27#entry-api-uo-tradeopponent) — パートナーコンテナの serial を 16 進文字列として返します。これは ID キャラクターではありません。

<a name="uo-letter-u"></a>

## U

- [UO.Undress](JA-UO-Commands-27#entry-api-uo-undress) — レイヤー3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24から衣服と鎧を削除します。手、髪の毛、ひげ、バックパック、マウント、銀行には影響しません。
- [UO.Unequip](JA-UO-Commands-27#entry-api-uo-unequip) — 指定されたレイヤーから自分のアイテムを自分のバックパックに削除します。
- [UO.UnequipItems](JA-UO-Commands-27#entry-api-uo-unequipitems) — リストされた私物をバックパックに入れます。他の人のアイテムの ID は、同じレイヤーからあなたのアイテムを削除しません。
- [UO.UnsetArm](JA-UO-Commands-27#entry-api-uo-unsetarm) — キャラクターの武装を解除せずに、名前付き武器セットのエントリを削除します。
- [UO.UnsetCatchBag](JA-UO-Commands-27#entry-api-uo-unsetcatchbag) — Grab の受信コンテナをクリアします。
- [UO.UnsetDress](JA-UO-Commands-27#entry-api-uo-unsetdress) — アイテムを削除せずに、名前付きの服のセットのエントリを削除します。
- [UO.UnsetReceivingContainer](JA-UO-Commands-27#entry-api-uo-unsetreceivingcontainer) — 保存されている受信コンテナをクリアします。
- [UO.UOAMessage](JA-UO-Commands-27#entry-api-uo-uoamessage) — hue を UO.FontColor に設定して、ClassicUO でローカル メッセージを印刷します。インベントリ、ルートステータス、ステージ完了に関するスクリプト通知に適しています。
- [UO.UOSay](JA-UO-Commands-27#entry-api-uo-uosay) — キャラクターの通常の音声 (銀行家への住所やペットへのコマンドなど) をサーバーに送信します。
- [UO.UOSayColor](JA-UO-Commands-27#entry-api-uo-uosaycolor) — キャラクターの通常の音声 (銀行家への住所やペットへのコマンドなど) をサーバーに送信します。
- [UO.UpdateFigure](JA-UO-Commands-27#entry-api-uo-updatefigure) — 既存のローカル マップ図の説明を置き換えます。
- [UO.UpdateObject](JA-UO-Commands-27#entry-api-uo-updateobject) — すでにロードされているオブジェクトの更新を要求します。
- [UO.UseAbility](JA-UO-Commands-28#entry-api-uo-useability) — 現在の武器で利用可能な能力をリクエストします。
- [UO.UseFromGround](JA-UO-Commands-28#entry-api-uo-usefromground) — 地上/世界で指定された graphic のオブジェクトを検索し、即座にそのアプリケーションを呼び出します。
- [UO.UseItemOnMobile](JA-UO-Commands-28#entry-api-uo-useitemonmobile) — キャラクターのターゲットを用意し、アイテムを使用します。
- [UO.UseObject](JA-UO-Commands-28#entry-api-uo-useobject) — serial によるオブジェクトの使用を要求します。ブリッジコール GameActions.DoubleClick; type ではアイテムは検索されません。
- [UO.UseOtherPaperdollScroll](JA-UO-Commands-28#entry-api-uo-useotherpaperdollscroll) — ブリッジUseObject を介して指定された serial を使用し、通常はキャラクターのペーパードールを開きます。
- [UO.UsePrimaryAbility](JA-UO-Commands-28#entry-api-uo-useprimaryability) — 武器の主な能力を召喚します。
- [UO.UseProxy](JA-UO-Commands-28#entry-api-uo-useproxy) — このセッションがプロキシ経由で接続するように構成されているかどうかを確認します。
- [UO.UseRec](JA-UO-Commands-28#entry-api-uo-userec) — 保存された従来のコマンド UO を繰り返します。
- [UO.UserObject](JA-UO-Commands-28#entry-api-uo-userobject) — serialOrName から GetObject を有効にし、UseObject を呼び出します。文字列名はオブジェクトのエイリアスであり、名前 graphic/type ではありません。
- [UO.UserStaticExists](JA-UO-Commands-28#entry-api-uo-userstaticexists) — ユーザーの静的レコードに ID が存在するかどうかを確認します。
- [UO.UseSecondaryAbility](JA-UO-Commands-28#entry-api-uo-usesecondaryability) — 追加の武器能力を召喚します。
- [UO.UseSelfPaperdollScroll](JA-UO-Commands-28#entry-api-uo-useselfpaperdollscroll) — 現在のキャラクターを使用し、通常はペーパードールを開きます。
- [UO.UseSkill](JA-UO-Commands-28#entry-api-uo-useskill) — サーバーにスキルを名前で使用するように要求します。パラメーターは 1 つだけです: skillName。 UO.UseSkill("Hiding") は自分の性格を隠そうとします。スキルにターゲットが必要な場合は、ゲームの照準器でターゲットを選択するか、別のコマンド WaitTargetObject で事前に選択します。
- [UO.UseType](JA-UO-Commands-28#entry-api-uo-usetype) — 目的の graphic/type の項目を 1 つ検索し、適用します。たとえば、バックパックからポーションを飲んだり、近くのバックパックを開けたり、選択したコンテナからアイテムを使用したりできます。このコマンドはキャラクターの検索や移動を行いません。アイテムにスコープが必要な場合は、ターゲットを別途用意する必要があります。
- [UO.UseVirtue](JA-UO-Commands-28#entry-api-uo-usevirtue) — 美徳の適用を要求します。
- [UO.UseWorldObject](JA-UO-Commands-28#entry-api-uo-useworldobject) — serialOrName から GetObject を有効にし、UseObject を呼び出します。文字列名はオブジェクトのエイリアスであり、名前 graphic/type ではありません。

<a name="uo-letter-v"></a>

## V

- [UO.VendorMenu](JA-UO-Commands-28#entry-api-uo-vendormenu) — セラーを使用するか、永続的なメニューフックを登録します。
- [UO.Version](JA-UO-Commands-28#entry-api-uo-version) — 製品の名前とランタイム バージョンを出力します。
- [UO.ViewRange](JA-UO-Commands-28#entry-api-uo-viewrange) — 引数なしで読み取り、引数を1つ指定して変更 — 要求する可視距離.

<a name="uo-letter-w"></a>

## W

- [UO.Wait](JA-API-UO-Wait) — 現在のスクリプトを指定されたミリ秒間一時停止します。ステータスチェックを繰り返す間に、スクリプトが連続ループで実行されるのを防ぐのに役立ちます。
- [UO.WaitForClientTargetResponse](JA-UO-Commands-28#entry-api-uo-waitforclienttargetresponse) — ローカル選択 ClientRequestObjectTarget/ClientRequestTileTarget が完了するまで待機します。
- [UO.WaitForTarget](JA-API-UO-WaitForTarget) — アクティブなターゲット カーソルがタイムアウト内に表示されるまで待機します。
- [UO.WaitGump](JA-API-UO-WaitGump) — ボタンに対する一連のワンタイム応答を登録します。スクリプトはすぐに実行を続けます。ウィンドウがない場合でも、30 秒の遅延は発生しません。
- [UO.WaitGumpCheck](JA-UO-Commands-28#entry-api-uo-waitgumpcheck) — 現在のガンプの最大 3 つのチェックボックス フィールドを変更します。
- [UO.WaitGumpEntry](JA-UO-Commands-28#entry-api-uo-waitgumpentry) — 現在のガンプの最大 3 つのテキスト入力フィールドを変更します。
- [UO.Waiting](JA-UO-Commands-29#entry-api-uo-waiting) — 準備された応答がターゲット キューに残っているかどうかを確認します。
- [UO.WaitingForJournalText](JA-API-UO-WaitingForJournalText) — 追加の比較モードとオプションのスキル/アイテムの起動を含むテキストが期待されます。
- [UO.WaitingForMenu](JA-API-UO-WaitingForMenu) — 必要なサーバー メニューの表示数には制限があります。
- [UO.WaitingMenu](JA-UO-Commands-29#entry-api-uo-waitingmenu) — _world.ServerMenus.Snapshot().Length != 0 を読み取ります。
- [UO.WaitJournalLine](JA-UO-Commands-28#entry-api-uo-waitjournalline) — ローカル ログ内の適切なメッセージを待ちます。
- [UO.WaitJournalLineSystem](JA-UO-Commands-28#entry-api-uo-waitjournallinesystem) — 作成者 System の名前を含む適切なメッセージを待ちます。
- [UO.WaitMenu](JA-UO-Commands-28#entry-api-uo-waitmenu) — タイトルと項目の各ペアで単発の規則を 1 つ登録します。2／4／6 引数の形式は、それぞれ 1／2／3 個の規則を作成します。
- [UO.WaitTarget](JA-UO-Commands-29#entry-api-uo-waittarget) — serial を次のターゲット要求のキューに入れるか、フィルターを使用してターゲットを選択します。
- [UO.WaitTargetGround](JA-UO-Commands-29#entry-api-uo-waittargetground) — graphic/hue でアイテムを検索し、次のターゲットのキューに入れます。
- [UO.WaitTargetLast](JA-UO-Commands-29#entry-api-uo-waittargetlast) — エイリアス lasttarget を介して次のサーバー ターゲットへの応答を準備します。
- [UO.WaitTargetObject](JA-UO-Commands-29#entry-api-uo-waittargetobject) — サーバーサイトに対する 1 つまたは 2 つの連続した serial 応答を準備します。
- [UO.WaitTargetObjectType](JA-UO-Commands-29#entry-api-uo-waittargetobjecttype) — 指定されたオブジェクトと地上で見つかったオブジェクトの 2 つの連続したターゲットを準備します。
- [UO.WaitTargetSelf](JA-UO-Commands-29#entry-api-uo-waittargetself) — エイリアス self を介して次のサーバー ターゲットへの応答を準備します。
- [UO.WaitTargetTile](JA-UO-Commands-29#entry-api-uo-waittargettile) — オプションのタイル グラフィックを使用して座標ターゲットを準備します。
- [UO.WaitTargetType](JA-UO-Commands-29#entry-api-uo-waittargettype) — graphic/hue でアイテムを検索し、次のターゲットのキューに入れます。
- [UO.WaitTargetXYZ](JA-UO-Commands-29#entry-api-uo-waittargetxyz) — 次のサーバーサイト用に graphic=0 の座標ターゲットを準備します。
- [UO.WaitTextEntry](JA-UO-Commands-29#entry-api-uo-waittextentry) — 現在のガンプの textentry にテキストを書き込もうとします。
- [UO.WarMode](JA-UO-Commands-29#entry-api-uo-warmode) — キャラクターの戦闘モードを読み取るかクエリします。
- [UO.WarTargetID](JA-API-UO-WarTargetID) — 最後の攻撃ターゲットのserialを読み取ります。
- [UO.WearItem](JA-UO-Commands-29#entry-api-uo-wearitem) — 選択したアイテムをキャラクターのナンバーレイヤーに装備します。
- [UO.Weight](JA-UO-Commands-29#entry-api-uo-weight) — キャラクターのステータスカウンター、つまり現在の石の重量を読み取ります。
- [UO.WorldNum](JA-UO-Commands-29#entry-api-uo-worldnum) — クライアントモデルから現在のカード番号を読み取ります。

<a name="uo-letter-x"></a>

## X

- [UO.X](JA-UO-Commands-29#entry-api-uo-x) — クライアント モデルから X 座標を読み取ります。

<a name="uo-letter-y"></a>

## Y

- [UO.Y](JA-UO-Commands-29#entry-api-uo-y) — クライアント モデルから Y 座標を読み取ります。

<a name="uo-letter-z"></a>

## Z

- [UO.Z](JA-UO-Commands-29#entry-api-uo-z) — クライアント モデルから Z 高さを読み取ります。

<!-- GAMEPLAY-API -->

## 実行状態とゲーム設定

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)
