[Українська](Runtime-API-24-Persistent-State) · [Русский](RU-Runtime-API-24-Persistent-State) · [English](EN-Runtime-API-24-Persistent-State) · [Deutsch](DE-Runtime-API-24-Persistent-State) · [Français](FR-Runtime-API-24-Persistent-State) · [Italiano](IT-Runtime-API-24-Persistent-State) · [Español](ES-Runtime-API-24-Persistent-State) · [繁體中文](ZH-TW-Runtime-API-24-Persistent-State) · [日本語](JA-Runtime-API-24-Persistent-State) · [한국어](KO-Runtime-API-24-Persistent-State)

# ランタイム API — 永続状態

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-adddir"></a>
### [UO.AddDir](JA-UO-Topic-movement#uo-adddir)

[移動](JA-UO-Topic-movement)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-addfigure"></a>
### [UO.AddFigure](JA-UO-Topic-client-ui#uo-addfigure)

[Client UI](JA-UO-Topic-client-ui)

ClassicUO ワールドマップにローカル図を追加し、その ID を返します。数値はクライアント側に保存され、ゲームサーバーには通知されません。


<a id="api-uo-addgate"></a>
### [UO.AddGate](JA-UO-Topic-magic#uo-addgate)

[魔法](JA-UO-Topic-magic)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-alarm"></a>
### [UO.Alarm](JA-UO-Topic-sound-visual-environment#uo-alarm)

[Sound & Visual Environment](JA-UO-Topic-sound-visual-environment)

「Alarm」という単語をローカルの ClassicUO syslog に出力します。スクリプト内の条件の発生に関するメモとして使用します。

<a id="api-uo-alwaysrun"></a>
### [UO.AlwaysRun](JA-UO-Topic-movement#uo-alwaysrun)

[移動](JA-UO-Topic-movement)

現在の ClassicUO プロファイルの常時実行設定を読み取るか変更します。


<a id="api-uo-apinameexists"></a>
### [UO.ApiNameExists](JA-UO-Topic-diagnostics-introspection#uo-apinameexists)

[診断と内観](JA-UO-Topic-diagnostics-introspection)

呼び出されるネイティブ関数名の登録を確認します。


<a id="api-uo-apiparameterexists"></a>
### [UO.ApiParameterExists](JA-UO-Topic-diagnostics-introspection#uo-apiparameterexists)

[診断と内観](JA-UO-Topic-diagnostics-introspection)

ランタイム値または名前付きオブジェクトが登録されているかどうかを確認します。


<a id="api-uo-apisignatureexists"></a>
### [UO.ApiSignatureExists](JA-UO-Topic-diagnostics-introspection#uo-apisignatureexists)

[診断と内観](JA-UO-Topic-diagnostics-introspection)

指定された数の引数を使用して名前の登録をテストします。


<a id="api-uo-arm"></a>
### [UO.Arm](JA-UO-Topic-character#uo-arm)

[キャラクター](JA-UO-Topic-character)

以前に保存した名前付きの武器と盾のセットを復元します。


<a id="api-uo-autobuy"></a>
### [UO.AutoBuy](JA-UO-Topic-shops-vendors#uo-autobuy)

[ショップ＆ベンダー](JA-UO-Topic-shops-vendors)

現在の BadNewbie プロファイルのメインのデフォルト リストで自動購入ルールを作成、更新、または削除します。このコマンドは、NPC 販売者のオファーの今後の処理を構成します。売買を指示せず、店舗を開設せず、取引を確認しません。完全な手順: [ストアの掲載情報](JA-Shop-Lists)。


<a id="api-uo-autobuyex"></a>
### [UO.AutoBuyEx](JA-UO-Topic-shops-vendors#uo-autobuyex)

[ショップ＆ベンダー](JA-UO-Topic-shops-vendors)

現在の BadNewbie プロファイルのメインのデフォルト リストで自動購入ルールを作成、更新、または削除します。このコマンドは、NPC 販売者のオファーの今後の処理を構成します。売買を指示せず、店舗を開設せず、取引を確認しません。完全な手順: [ストアの掲載情報](JA-Shop-Lists)。


<a id="api-uo-autosell"></a>
### [UO.AutoSell](JA-UO-Topic-shops-vendors#uo-autosell)

[ショップ＆ベンダー](JA-UO-Topic-shops-vendors)

現在の BadNewbie プロファイルのメインのデフォルト リストで自動販売ルールを作成、更新、または削除します。このコマンドは、NPC 販売者のオファーの今後の処理を構成します。売買を指示せず、店舗を開設せず、取引を確認しません。完全な手順: [ストアの掲載情報](JA-Shop-Lists)。


<a id="api-uo-bandageself"></a>
### [UO.BandageSelf](JA-UO-Topic-combat#uo-bandageself)

[戦闘](JA-UO-Topic-combat)

キャラクターをUO.Wait-ターゲットとして配置し、バックパックから選択したタイプ`0x0E21`の包帯を使用します。操作はクライアントによって送信され、サーバーによって非同期に実行されます。


<a id="api-uo-booksetheader"></a>
### [UO.BookSetHeader](JA-UO-Topic-books#uo-booksetheader)

[書籍](JA-UO-Topic-books)

開いている編集可能なブックのタイトルと著者を指定します。


<a id="api-uo-bow"></a>
### [UO.Bow](JA-UO-Topic-speech-chat#uo-bow)

[スピーチ＆チャット](JA-UO-Topic-speech-chat)

GameActions.EmoteAction 経由で弓キャラクターのアクションを送信します。


<a id="api-uo-buy"></a>
### [UO.Buy](JA-UO-Topic-shops-vendors#uo-buy)

[ショップ＆ベンダー](JA-UO-Topic-shops-vendors)

現在の BadNewbie プロファイルのメインのデフォルト リストで自動購入ルールを作成、更新、または削除します。このコマンドは、NPC 販売者のオファーの今後の処理を構成します。売買を指示せず、店舗を開設せず、取引を確認しません。完全な手順: [ストアの掲載情報](JA-Shop-Lists)。


<a id="api-uo-canchangename"></a>
### [UO.CanChangeName](JA-UO-Topic-mobiles#uo-canchangename)

[キャラクターと生物](JA-UO-Topic-mobiles)

クライアントが mobile の名前を変更できるという既知の兆候を確認します。


<a id="api-uo-checklag"></a>
### [UO.CheckLag](JA-UO-Topic-client-connection#uo-checklag)

[クライアントと接続](JA-UO-Topic-client-connection)

割り当てられた時間内にゲームサーバーから新しい応答を受信したかどうかを確認します。ネットワーク遅延後にスクリプトを続行する前に便利です。


<a id="api-uo-checklos"></a>
### [UO.CheckLOS](JA-UO-Topic-world-geometry#uo-checklos)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

CheckPortableLineOfSight を介して 2 つのマップポイント間のラインのローカル通過可能性をチェックします。


<a id="api-uo-circletrans"></a>
### [UO.CircleTrans](JA-UO-Topic-client-ui#uo-circletrans)

[Client UI](JA-UO-Topic-client-ui)

アクティブなプロファイルの透明度サークル設定を読み取るか変更します。


<a id="api-uo-clearfigures"></a>
### [UO.ClearFigures](JA-UO-Topic-client-ui#uo-clearfigures)

[Client UI](JA-UO-Topic-client-ui)

すべてのカスタム マップ形状とそのランタイム エントリを削除します。


<a id="api-uo-clearinfowindow"></a>
### [UO.ClearInfoWindow](JA-UO-Topic-client-ui#uo-clearinfowindow)

[Client UI](JA-UO-Topic-client-ui)

クライアントのテキストウィンドウの行をクリアします。


<a id="api-uo-closeuo"></a>
### [UO.CloseUO](JA-UO-Topic-client-connection#uo-closeuo)

[クライアントと接続](JA-UO-Topic-client-connection)

Client.Game.Exit を介して現在のクライアント アプリケーションを終了するように要求します。


<a id="api-uo-concolor"></a>
### [UO.ConColor](JA-UO-Topic-client-ui#uo-concolor)

[Client UI](JA-UO-Topic-client-ui)

このスクリプト ランタイムの後続のシステム メッセージに UO hue を設定します。


<a id="api-uo-connect"></a>
### [UO.Connect](JA-UO-Topic-client-connection#uo-connect)

[クライアントと接続](JA-UO-Topic-client-connection)

現在のクライアント セッションの接続または再接続を要求します。


<a id="api-uo-consoleentryreply"></a>
### [UO.ConsoleEntryReply](JA-UO-Topic-menus-context-menus#uo-consoleentryreply)

[メニューとコンテキストメニュー](JA-UO-Topic-menus-context-menus)

MessageManager.SendServerPromptResponse を介してアクティブなサーバー プロンプトにテキストで応答します。


<a id="api-uo-consoleentryunicodereply"></a>
### [UO.ConsoleEntryUnicodeReply](JA-UO-Topic-menus-context-menus#uo-consoleentryunicodereply)

[メニューとコンテキストメニュー](JA-UO-Topic-menus-context-menus)

MessageManager.SendServerPromptResponse を介してアクティブなサーバー プロンプトにテキストで応答します。


<a id="api-uo-convertintegertoflags"></a>
### [UO.ConvertIntegerToFlags](JA-UO-Topic-world-geometry#uo-convertintegertoflags)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

タイル フラグの数値マスクを解析して列挙名 TileFlag の配列にします。


<a id="api-uo-disarm"></a>
### [UO.Disarm](JA-UO-Topic-character#uo-disarm)

[キャラクター](JA-UO-Topic-character)

手から武器と盾を削除します: レイヤー1 と 2。衣服には影響しません。


<a id="api-uo-disconnect"></a>
### [UO.Disconnect](JA-UO-Topic-client-connection#uo-disconnect)

[クライアントと接続](JA-UO-Topic-client-connection)

現在またはインストールされているクライアント トランスポートを切断し、再接続用のスクリプトを準備します。


<a id="api-uo-dismount"></a>
### [UO.Dismount](JA-UO-Topic-character#uo-dismount)

[キャラクター](JA-UO-Topic-character)

馬から降りて、バックパックに「鞍」を入れます。これは馬に関連した物です。

<a id="api-uo-dist"></a>
### [UO.Dist](JA-UO-Topic-world-geometry#uo-dist)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

2 つのワールド ポイント間のセル単位の距離、つまり X と Y の間の絶対差の最大値を計算します。


<a id="api-uo-drag"></a>
### [UO.Drag](JA-UO-Topic-items#uo-drag)

[アイテム](JA-UO-Topic-items)

特定の項目をカーソルに移動します。別の 4 つの引数フォームを使用して、Windows ウィンドウ内でマウスをドラッグします。


<a id="api-uo-dump"></a>
### [UO.Dump](JA-UO-Topic-diagnostics-introspection#uo-dump)

[診断と内観](JA-UO-Topic-diagnostics-introspection)

クライアントが認識しているオブジェクトの診断スナップショットを印刷します。


<a id="api-uo-dye"></a>
### [UO.Dye](JA-UO-Topic-items#uo-dye)

[アイテム](JA-UO-Topic-items)

転写されたカラーリングアイテムを使用します。 2 番目の引数は、オブジェクト UO.Wait-target を事前に設定します。


<a id="api-uo-emoteaction"></a>
### [UO.EmoteAction](JA-UO-Topic-speech-chat#uo-emoteaction)

[スピーチ＆チャット](JA-UO-Topic-speech-chat)

キャラクターアクション/アニメーション文字列名をGameActions.EmoteActionに送信します。


<a id="api-uo-euo2id"></a>
### [UO.EUO2ID](JA-UO-Topic-conversion-compatibility#uo-euo2id)

[変換と互換性](JA-UO-Topic-conversion-compatibility)

EasyUO リテラル表記を基数 26 で A=0 でデコードします。


<a id="api-uo-euo2inj"></a>
### [UO.EUO2Inj](JA-UO-Topic-conversion-compatibility#uo-euo2inj)

[変換と互換性](JA-UO-Topic-conversion-compatibility)

EasyUO リテラル表記を基数 26 で A=0 でデコードします。


<a id="api-uo-exists"></a>
### [UO.Exists](JA-UO-Topic-items#uo-exists)

[アイテム](JA-UO-Topic-items)

クライアントのローカル環境に削除されていないオブジェクトが存在するかどうかを確認します。


<a id="api-uo-extendedinfo"></a>
### [UO.ExtendedInfo](JA-UO-Topic-diagnostics-introspection#uo-extendedinfo)

[診断と内観](JA-UO-Topic-diagnostics-introspection)

現在のクライアント接続構成の 4 つのフィールドを返します。


<a id="api-uo-fillinfowindow"></a>
### [UO.FillInfoWindow](JA-UO-Topic-client-ui#uo-fillinfowindow)

[Client UI](JA-UO-Topic-client-ui)

テキストウィンドウに一行追加して表示します。


<a id="api-uo-fillnewwindow"></a>
### [UO.FillNewWindow](JA-UO-Topic-client-ui#uo-fillnewwindow)

[Client UI](JA-UO-Topic-client-ui)

テキスト ウィンドウをクリアし、1 行追加して表示します。


<a id="api-uo-filterspeech"></a>
### [UO.FilterSpeech](JA-UO-Topic-speech-chat#uo-filterspeech)

[スピーチ＆チャット](JA-UO-Topic-speech-chat)

クライアント音声フィルタを有効または無効にします。


<a id="api-uo-filterweather"></a>
### [UO.FilterWeather](JA-UO-Topic-sound-visual-environment#uo-filterweather)

[Sound & Visual Environment](JA-UO-Topic-sound-visual-environment)

クライアント天気フィルターを有効または無効にします。


<a id="api-uo-flying"></a>
### [UO.Flying](JA-UO-Topic-character#uo-flying)

[キャラクター](JA-UO-Topic-character)

キャラクターが現在飛行しているかどうかを確認します。これは通常、Gargoyle で必要です。たとえば、ルートを開始する前、またはフライトの有効化をリクエストする前です。 「私のキャラクターは今飛んでいますか?」という質問に答えます。議論なしで。このコマンドは状態を読み取るだけであり、キャラクターの飛行、着陸、移動を可能にするものではありません。


<a id="api-uo-fontcolor"></a>
### [UO.FontColor](JA-UO-Topic-client-ui#uo-fontcolor)

[Client UI](JA-UO-Topic-client-ui)

hue をこのスクリプトの後続のローカル UO.UOAMessage に設定します。キャラクターの音声の色、通常のUO.Print、InfoFindList、またはIDEのテーマは変更されません。


<a id="api-uo-forget"></a>
### [UO.Forget](JA-UO-Topic-items#uo-forget)

[アイテム](JA-UO-Topic-items)

メッセージなしで、保存された名前を実行時オブジェクトから削除します。


<a id="api-uo-foundedparamid"></a>
### [UO.FoundedParamId](JA-UO-Topic-journal#uo-foundedparamid)

[Journal](JA-UO-Topic-journal)

一致した検索パターンの代替の番号を返します。


<a id="api-uo-frozen"></a>
### [UO.Frozen](JA-UO-Topic-character#uo-frozen)

[キャラクター](JA-UO-Topic-character)

クライアントが認識しているキャラクターの麻痺フラグを確認します。


<a id="api-uo-funrunning"></a>
### [UO.FunRunning](JA-UO-Topic-scripts-runtime#uo-funrunning)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

指定された名前で登録されたC#-コールバックが実行されるかどうかを確認します。結果 1 は手動一時停止を有効にします。完了またはキャンセルされたタスクには 0 が与えられます。


<a id="api-uo-gameserveripstring"></a>
### [UO.GameServerIPString](JA-UO-Topic-client-connection#uo-gameserveripstring)

[クライアントと接続](JA-UO-Topic-client-connection)

構成されたサーバーアドレスをクライアントのグローバル設定から読み取ります。


<a id="api-uo-getaltname"></a>
### [UO.GetAltName](JA-UO-Topic-items#uo-getaltname)

[アイテム](JA-UO-Topic-items)

クライアントが知っているキャラクターのタイトルを読み取ります。たとえば、名前の後の職業や署名などです。


<a id="api-uo-getautobuydelay"></a>
### [UO.GetAutoBuyDelay](JA-UO-Topic-shops-vendors#uo-getautobuydelay)

[ショップ＆ベンダー](JA-UO-Topic-shops-vendors)

顧客プロファイルから現在の自動購入の遅延を読み取ります。


<a id="api-uo-getautoselldelay"></a>
### [UO.GetAutoSellDelay](JA-UO-Topic-shops-vendors#uo-getautoselldelay)

[ショップ＆ベンダー](JA-UO-Topic-shops-vendors)

顧客プロファイルから現在の自動販売遅延を読み取ります。


<a id="api-uo-getbuffbarinfo"></a>
### [UO.GetBuffBarInfo](JA-UO-Topic-buffs-effects#uo-getbuffbarinfo)

[バフと効果](JA-UO-Topic-buffs-effects)

現在のキャラクターのバフアイコンのスナップショットを返します。


<a id="api-uo-getcliloc"></a>
### [UO.GetCliloc](JA-UO-Topic-localization#uo-getcliloc)

[ローカリゼーション](JA-UO-Topic-localization)

完成したオブジェクトのプロパティ テキストを OPL から読み取ります。 GetTooltip と GetCliloc は同義語です。


<a id="api-uo-getclilocbyid"></a>
### [UO.GetClilocByID](JA-UO-Topic-localization#uo-getclilocbyid)

[ローカリゼーション](JA-UO-Topic-localization)

ゲーム ファイルから cliloc テンプレートを変換し、渡されたパラメータを置き換えます。


<a id="api-uo-getcolor"></a>
### [UO.GetColor](JA-UO-Topic-items#uo-getcolor)

[アイテム](JA-UO-Topic-items)

hue オブジェクトを読み取り、16 進文字列としてフォーマットします。


<a id="api-uo-getcontent"></a>
### [UO.GetContent](JA-UO-Topic-containers#uo-getcontent)

[コンテナ](JA-UO-Topic-containers)

コンテナまたは地上に積まれているアイテムの内容を直接読み取ります。


<a id="api-uo-getdex"></a>
### [UO.GetDex](JA-UO-Topic-character#uo-getdex)

[キャラクター](JA-UO-Topic-character)

キャラクターの現在の敏捷性（Dexterity、DEX）を読み取ります。


<a id="api-uo-getdir"></a>
### [UO.GetDir](JA-UO-Topic-movement#uo-getdir)

[移動](JA-UO-Topic-movement)

クライアントモデルからキャラクターの方向を読み取ります。


<a id="api-uo-geteasyuo"></a>
### [UO.GetEasyUO](JA-UO-Topic-profiles-configuration#uo-geteasyuo)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

ユーザーの Windows レジストリ EasyUO から文字列を読み取ります。


<a id="api-uo-getflags"></a>
### [UO.GetFlags](JA-UO-Topic-items#uo-getflags)

[アイテム](JA-UO-Topic-items)

ローカルの既知のオブジェクトから Entity.Flags ビットマスクを読み取ります。


<a id="api-uo-getflying"></a>
### [UO.GetFlying](JA-UO-Topic-character-Part-2#uo-getflying)

[キャラクター](JA-UO-Topic-character)

キャラクターが現在飛行しているかどうかを確認します。これは通常、Gargoyle で必要です。たとえば、ルートを開始する前、またはフライトの有効化をリクエストする前です。 「私のキャラクターは今飛んでいますか?」という質問に答えます。議論なしで。このコマンドは状態を読み取るだけであり、キャラクターの飛行、着陸、移動を可能にするものではありません。


<a id="api-uo-getfrozen"></a>
### [UO.GetFrozen](JA-UO-Topic-character-Part-2#uo-getfrozen)

[キャラクター](JA-UO-Topic-character)

クライアントが認識しているキャラクターの麻痺フラグを確認します。


<a id="api-uo-getgraphic"></a>
### [UO.GetGraphic](JA-UO-Topic-items#uo-getgraphic)

[アイテム](JA-UO-Topic-items)

項目の graphic または文字の body を読み取り、16 進数のテキストで返します。


<a id="api-uo-getinfo"></a>
### [UO.GetInfo](JA-UO-Topic-diagnostics-introspection#uo-getinfo)

[診断と内観](JA-UO-Topic-diagnostics-introspection)

正確な文字セレクターの文字名のみを返します。


<a id="api-uo-getint"></a>
### [UO.GetInt](JA-UO-Topic-character-Part-2#uo-getint)

[キャラクター](JA-UO-Topic-character)

キャラクターの現在の知能 (Intelligence、INT) を読み取ります。


<a id="api-uo-getlocked"></a>
### [UO.GetLocked](JA-UO-Topic-items#uo-getlocked)

[アイテム](JA-UO-Topic-items)

mobile 麻痺をチェックします。


<a id="api-uo-getmapcell"></a>
### [UO.GetMapCell](JA-UO-Topic-world-geometry#uo-getmapcell)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

1 つのマップ スクエア内のgraphic、高さ、および土地フラグを読み取ります。


<a id="api-uo-getmobile"></a>
### [UO.GetMobile](JA-UO-Topic-mobiles#uo-getmobile)

[キャラクターと生物](JA-UO-Topic-mobiles)

物件の記録を1件ずつコンパクトにまとめたID。


<a id="api-uo-getmobiles"></a>
### [UO.GetMobiles](JA-UO-Topic-mobiles#uo-getmobiles)

[キャラクターと生物](JA-UO-Topic-mobiles)

一致するロードされた文字/NPC の配列 ID を取得します。これは、スクリプトが複数のターゲットをチェックする必要がある場合、独自のターゲットを選択する場合、環境を計算する場合、またはアクションの前に独自の条件を追加する必要がある場合に必要です。


<a id="api-uo-getname"></a>
### [UO.GetName](JA-UO-Topic-items#uo-getname)

[アイテム](JA-UO-Topic-items)

クライアントが知っているアイテムまたはキャラクターの名前を読み取ります。


<a id="api-uo-getparalisa"></a>
### [UO.GetParalisa](JA-UO-Topic-character-Part-2#uo-getparalisa)

[キャラクター](JA-UO-Topic-character)

クライアントが認識しているキャラクターの麻痺フラグを確認します。


<a id="api-uo-getparalysed"></a>
### [UO.GetParalysed](JA-UO-Topic-character-Part-2#uo-getparalysed)

[キャラクター](JA-UO-Topic-character)

クライアントが認識しているキャラクターの麻痺フラグを確認します。


<a id="api-uo-getparalyzed"></a>
### [UO.GetParalyzed](JA-UO-Topic-character-Part-2#uo-getparalyzed)

[キャラクター](JA-UO-Topic-character)

クライアントが認識しているキャラクターの麻痺フラグを確認します。


<a id="api-uo-getparent"></a>
### [UO.GetParent](JA-UO-Topic-containers#uo-getparent)

[コンテナ](JA-UO-Topic-containers)

項目の直接の親を読み取ります。


<a id="api-uo-getprice"></a>
### [UO.GetPrice](JA-UO-Topic-shops-vendors#uo-getprice)

[ショップ＆ベンダー](JA-UO-Topic-shops-vendors)

クライアントに知られている serial アイテムの Item.Price を読み取ります。


<a id="api-uo-getquantity"></a>
### [UO.GetQuantity](JA-UO-Topic-items#uo-getquantity)

[アイテム](JA-UO-Topic-items)

1 つのアイテムスタック内のユニット数を読み取ります。


<a id="api-uo-getquestarrow"></a>
### [UO.GetQuestArrow](JA-UO-Topic-quests-virtues#uo-getquestarrow)

[クエストと美徳](JA-UO-Topic-quests-virtues)

サーバータスクの矢印の位置を読み取ります。サーバーから受け取った矢印がどこを指しているかをスクリプトが認識できるようにします。コマンド Track は読み取られません。


<a id="api-uo-getresist"></a>
### [UO.GetResist](JA-UO-Topic-character-Part-2#uo-getresist)

[キャラクター](JA-UO-Topic-character)

数値または文字列セレクターを使用して、キャラクターの抵抗の 1 つを読み取ります。


<a id="api-uo-getrun"></a>
### [UO.GetRun](JA-UO-Topic-movement#uo-getrun)

[移動](JA-UO-Topic-movement)

最後に知られた方向 mobile の実行フラグをチェックします。


<a id="api-uo-getstatlockstate"></a>
### [UO.GetStatLockState](JA-UO-Topic-character-Part-3#uo-getstatlockstate)

[キャラクター](JA-UO-Topic-character)

ローカル特性変更モードを読み出します。


<a id="api-uo-getstr"></a>
### [UO.GetStr](JA-UO-Topic-character-Part-3#uo-getstr)

[キャラクター](JA-UO-Topic-character)

キャラクターの現在のパワー（Strength、Str）を読み取ります。


<a id="api-uo-getsurfacez"></a>
### [UO.GetSurfaceZ](JA-UO-Topic-world-geometry#uo-getsurfacez)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

セル内の地表の平均高さを読み取ります。


<a id="api-uo-gettitle"></a>
### [UO.GetTitle](JA-UO-Topic-character-Part-3#uo-gettitle)

[キャラクター](JA-UO-Topic-character)

クライアントが知っているキャラクターのタイトルを読み取ります。たとえば、名前の後の職業や署名などです。


<a id="api-uo-gettooltip"></a>
### [UO.GetTooltip](JA-UO-Topic-items#uo-gettooltip)

[アイテム](JA-UO-Topic-items)

完成したオブジェクトのプロパティ テキストを OPL から読み取ります。 GetTooltip と GetCliloc は同義語です。


<a id="api-uo-gettooltiprec"></a>
### [UO.GetTooltipRec](JA-UO-Topic-items#uo-gettooltiprec)

[アイテム](JA-UO-Topic-items)

構造化プロパティ: cliloc ID および各エントリのパラメータ OPL を読み取ります。


<a id="api-uo-getusercodepage"></a>
### [UO.GetUserCodepage](JA-UO-Topic-localization#uo-getusercodepage)

[ローカリゼーション](JA-UO-Topic-localization)

プロファイル設定を読み取らずに、Encoding.Default.CodePage を返します。


<a id="api-uo-getword"></a>
### [UO.GetWord](JA-UO-Topic-files-json-data#uo-getword)

[ファイル / JSON / データ](JA-UO-Topic-files-json-data)

テキストから単一の単語またはフィールドを取得します。座標、優先順位のリスト、または保存されたスクリプト設定を解析するのに役立ちます。


<a id="api-uo-ground"></a>
### [UO.Ground](JA-UO-Topic-containers#uo-ground)

[コンテナ](JA-UO-Topic-containers)

検索コンテナパラメータまたは転送先の特別なランド指定子を返します。


<a id="api-uo-help"></a>
### [UO.Help](JA-UO-Topic-diagnostics-introspection#uo-help)

[診断と内観](JA-UO-Topic-diagnostics-introspection)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-helprequest"></a>
### [UO.HelpRequest](JA-UO-Topic-client-ui#uo-helprequest)

[Client UI](JA-UO-Topic-client-ui)

サーバーのヘルプ メニューを要求します。


<a id="api-uo-hex2int"></a>
### [UO.Hex2Int](JA-UO-Topic-conversion-compatibility#uo-hex2int)

[変換と互換性](JA-UO-Topic-conversion-compatibility)

数値または数値テキストを int に変換します。


<a id="api-uo-http-body"></a>
### [UO.HTTP_Body](JA-UO-Topic-http#uo-http_body)

[HTTP](JA-UO-Topic-http)

このスクリプトの最後の HTTP 応答のテキストを読み取ります。たとえば、HTTP_Get の後、設定を使用して JSON を解析したり、サービスの応答を予期される文字列と比較したりできます。読み取り自体はネットワークに送信されません。


<a id="api-uo-http-get"></a>
### [UO.HTTP_Get](JA-UO-Topic-http#uo-http_get)

[HTTP](JA-UO-Topic-http)

HTTP/HTTPS にデータをロードします。サービスからの設定の読み取りまたはファイルの受信に適しています。ゲーム接続を管理したり、ダウンロードしたコードを実行したりしません。


<a id="api-uo-http-header"></a>
### [UO.HTTP_Header](JA-UO-Topic-http#uo-http_header)

[HTTP](JA-UO-Topic-http)

このスクリプトの最後の HTTP 応答のヘッダー (Content-Type など) を読み取り、宣言されたデータ形式を調べます。これは、応答本文、要求ヘッダー、または数値コード HTTP ではありません。


<a id="api-uo-http-post"></a>
### [UO.HTTP_Post](JA-UO-Topic-http#uo-http_post)

[HTTP](JA-UO-Topic-http)

POST メソッドを使用してテキストを HTTP サービスに送信し、応答テキストを返します。たとえば、スクリプトでルートの停止を報告できます。これは既成の Telegram/Discord コマンドではありません。プロトコル、認証、およびリクエスト形式は個別のサポートが必要です。


<a id="api-uo-info"></a>
### [UO.Info](JA-UO-Topic-diagnostics-introspection#uo-info)

[診断と内観](JA-UO-Topic-diagnostics-introspection)

引数を指定しないと、ロードされたアイテムまたはキャラクターを選択するためのローカル ターゲティングが有効になります。選択後、「C# オブジェクト情報」ウィンドウが開き、ログ内の情報が表示されます。 Info(serial) フォームは、ログ内の指定されたオブジェクトに関するテキストをすぐに表示し、インスペクターを開きません。インタラクティブな選択が利用できない場合、引数のないフォームでは lasttarget が使用されます。土地タイルと固定タイルには InfoTile を使用します。

<a id="api-uo-infocolor"></a>
### [UO.InfoColor](JA-UO-Topic-diagnostics-introspection#uo-infocolor)

[診断と内観](JA-UO-Topic-diagnostics-introspection)

オブジェクトの色を 16 進数 0xHHHH で記録します。引数を指定しないと、lasttarget が使用されます。戻り値はありません。

<a id="api-uo-inj2euo"></a>
### [UO.Inj2EUO](JA-UO-Topic-conversion-compatibility#uo-inj2euo)

[変換と互換性](JA-UO-Topic-conversion-compatibility)

EasyUO の 32 ビット数値 serial を文字 A..Z でエンコードします。


<a id="api-uo-inparty"></a>
### [UO.InParty](JA-UO-Topic-party#uo-inparty)

[パーティー](JA-UO-Topic-party)

クライアントのパーティー ステータスに基づいて、現在のグループの存在を確認します。


<a id="api-uo-int"></a>
### [UO.Int](JA-UO-Topic-character-Part-3#uo-int)

[キャラクター](JA-UO-Topic-character)

キャラクターの現在の知能 (Intelligence、INT) を読み取ります。


<a id="api-uo-int2hex"></a>
### [UO.Int2Hex](JA-UO-Topic-conversion-compatibility#uo-int2hex)

[変換と互換性](JA-UO-Topic-conversion-compatibility)

int を 16 進数の serial 文字列としてフォーマットします。


<a id="api-uo-invitetoparty"></a>
### [UO.InviteToParty](JA-UO-Topic-party#uo-invitetoparty)

[パーティー](JA-UO-Topic-party)

キャラクターをグループに参加させるための招待をリクエストします。


<a id="api-uo-isfemale"></a>
### [UO.IsFemale](JA-UO-Topic-character-Part-3#uo-isfemale)

[キャラクター](JA-UO-Topic-character)

女性の性別属性 mobile を確認します。


<a id="api-uo-isflying"></a>
### [UO.IsFlying](JA-UO-Topic-character-Part-3#uo-isflying)

[キャラクター](JA-UO-Topic-character)

キャラクターが現在飛行しているかどうかを確認します。これは通常、Gargoyle で必要です。たとえば、ルートを開始する前、またはフライトの有効化をリクエストする前です。 「私のキャラクターは今飛んでいますか?」という質問に答えます。議論なしで。このコマンドは状態を読み取るだけであり、キャラクターの飛行、着陸、移動を可能にするものではありません。


<a id="api-uo-isfrozen"></a>
### [UO.IsFrozen](JA-UO-Topic-character-Part-3#uo-isfrozen)

[キャラクター](JA-UO-Topic-character)

クライアントが認識しているキャラクターの麻痺フラグを確認します。


<a id="api-uo-ishouse"></a>
### [UO.IsHouse](JA-UO-Topic-multis-houses#uo-ishouse)

[マルチ＆ハウス](JA-UO-Topic-multis-houses)

ロードされたオブジェクト (家、船、または別のマルチタイル構造物) のマルチ フラグを確認します。


<a id="api-uo-ismovable"></a>
### [UO.IsMovable](JA-UO-Topic-items#uo-ismovable)

[アイテム](JA-UO-Topic-items)

クラシック UO 選択ルールを使用して、既知のアイテムの移植性のローカルな兆候をチェックします。


<a id="api-uo-isparalysed"></a>
### [UO.IsParalysed](JA-UO-Topic-character-Part-3#uo-isparalysed)

[キャラクター](JA-UO-Topic-character)

クライアントが認識しているキャラクターの麻痺フラグを確認します。


<a id="api-uo-isparalyzed"></a>
### [UO.IsParalyzed](JA-UO-Topic-character-Part-3#uo-isparalyzed)

[キャラクター](JA-UO-Topic-character)

クライアントが認識しているキャラクターの麻痺フラグを確認します。


<a id="api-uo-isrunning"></a>
### [UO.IsRunning](JA-UO-Topic-movement#uo-isrunning)

[移動](JA-UO-Topic-movement)

最後に知られた方向 mobile の実行フラグをチェックします。


<a id="api-uo-isyellowhits"></a>
### [UO.IsYellowHits](JA-UO-Topic-character-Part-3#uo-isyellowhits)

[キャラクター](JA-UO-Topic-character)

黄色のヘルスバーフラグ mobile を確認します。


<a id="api-uo-keypress"></a>
### [UO.KeyPress](JA-UO-Topic-mouse-keyboard#uo-keypress)

[マウスとキーボード](JA-UO-Topic-mouse-keyboard)

1 つ以上の仮想キーの押下を合成します。


<a id="api-uo-launch"></a>
### [UO.Launch](JA-UO-Topic-scripts-runtime#uo-launch)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-light"></a>
### [UO.Light](JA-UO-Topic-sound-visual-environment#uo-light)

[Sound & Visual Environment](JA-UO-Topic-sound-visual-environment)

クライアントの全体的な照明をローカルに設定します。


<a id="api-uo-lineid"></a>
### [UO.LineID](JA-UO-Topic-journal#uo-lineid)

[Journal](JA-UO-Topic-journal)

選択した日記エントリの著者の数値 serial を返します。


<a id="api-uo-lineindex"></a>
### [UO.LineIndex](JA-UO-Topic-journal#uo-lineindex)

[Journal](JA-UO-Topic-journal)

選択したエントリがまだログに保存されている場合は、そのエントリの現在のインデックスを返します。


<a id="api-uo-linename"></a>
### [UO.LineName](JA-UO-Topic-journal#uo-linename)

[Journal](JA-UO-Topic-journal)

選択した日記エントリの著者名を返します。


<a id="api-uo-losoptions"></a>
### [UO.LOSOptions](JA-UO-Topic-world-geometry-Part-2#uo-losoptions)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

ローカルパラメータマスクLOSランタイムを読み取るか保存します。


<a id="api-uo-mfgi"></a>
### [UO.MFGI](JA-UO-Topic-search-Part-2#uo-mfgi)

[検索](JA-UO-Topic-search)

現在の検索結果のリストを印刷します。


<a id="api-uo-mobilecanberenamed"></a>
### [UO.MobileCanBeRenamed](JA-UO-Topic-mobiles#uo-mobilecanberenamed)

[キャラクターと生物](JA-UO-Topic-mobiles)

クライアントが mobile の名前を変更できるという既知の兆候を確認します。


<a id="api-uo-morph"></a>
### [UO.Morph](JA-UO-Topic-client-ui#uo-morph)

[Client UI](JA-UO-Topic-client-ui)

現在のキャラクターの graphic をローカルに変更します。


<a id="api-uo-msg"></a>
### [UO.Msg](JA-UO-Topic-speech-chat#uo-msg)

[スピーチ＆チャット](JA-UO-Topic-speech-chat)

スクリプトの進行状況または停止条件に関するローカル メッセージを表示します。他のプレイヤーではなく、あなたがそれを見ます。


<a id="api-uo-opendoor"></a>
### [UO.OpenDoor](JA-UO-Topic-movement-Part-2#uo-opendoor)

[移動](JA-UO-Topic-movement)

キャラクターにドアを開けるよう要求します。


<a id="api-uo-paralyzed"></a>
### [UO.Paralyzed](JA-UO-Topic-character-Part-4#uo-paralyzed)

[キャラクター](JA-UO-Topic-character)

クライアントが認識しているキャラクターの麻痺フラグを確認します。


<a id="api-uo-partyacceptinvite"></a>
### [UO.PartyAcceptInvite](JA-UO-Topic-party#uo-partyacceptinvite)

[パーティー](JA-UO-Topic-party)

保存されたグループへの招待を受け入れます。


<a id="api-uo-partycanlootme"></a>
### [UO.PartyCanLootMe](JA-UO-Topic-party#uo-partycanlootme)

[パーティー](JA-UO-Topic-party)

パーティーメンバーが死体からアイテムを削除できるかどうかを変更します。


<a id="api-uo-partydeclineinvite"></a>
### [UO.PartyDeclineInvite](JA-UO-Topic-party#uo-partydeclineinvite)

[パーティー](JA-UO-Topic-party)

保存されたグループへの招待を拒否します。


<a id="api-uo-partyleave"></a>
### [UO.PartyLeave](JA-UO-Topic-party#uo-partyleave)

[パーティー](JA-UO-Topic-party)

現在のキャラクターにグループからの脱退を要求します。


<a id="api-uo-picking"></a>
### [UO.Picking](JA-UO-Topic-items-Part-2#uo-picking)

[アイテム](JA-UO-Topic-items)

クライアントのカーソルが選択されたアイテムによって占められているかどうかを確認します。


<a id="api-uo-playwav"></a>
### [UO.PlayWav](JA-UO-Topic-sound-visual-environment#uo-playwav)

[Sound & Visual Environment](JA-UO-Topic-sound-visual-environment)

ローカルオーディオファイルを再生します。


<a id="api-uo-predictedx"></a>
### [UO.PredictedX](JA-UO-Topic-movement-Part-2#uo-predictedx)

[移動](JA-UO-Topic-movement)

キャラクターがすでにキューに入れられたステップの後に、予測された X 座標を読み取ります。


<a id="api-uo-predictedy"></a>
### [UO.PredictedY](JA-UO-Topic-movement-Part-2#uo-predictedy)

[移動](JA-UO-Topic-movement)

キャラクターがすでにキューに入れられたステップの後に、予測された Y 座標を読み取ります。


<a id="api-uo-predictedz"></a>
### [UO.PredictedZ](JA-UO-Topic-movement-Part-2#uo-predictedz)

[移動](JA-UO-Topic-movement)

キャラクターがすでにキューに入れられたステップの後に、予測される Z 高さを読み取ります。


<a id="api-uo-press"></a>
### [UO.Press](JA-UO-Topic-mouse-keyboard#uo-press)

[マウスとキーボード](JA-UO-Topic-mouse-keyboard)

1 つ以上の仮想キーの押下を合成します。


<a id="api-uo-proxyip"></a>
### [UO.ProxyIP](JA-UO-Topic-proxy#uo-proxyip)

[プロキシ](JA-UO-Topic-proxy)

現在のプロファイルのプロキシ アドレスを読み取り、接続する前に選択されたルートを確認します。


<a id="api-uo-proxyport"></a>
### [UO.ProxyPort](JA-UO-Topic-proxy#uo-proxyport)

[プロキシ](JA-UO-Topic-proxy)

現在のプロファイルのプロキシ ポートを読み取り、アドレスとポートのペアを確認します。


<a id="api-uo-questrequest"></a>
### [UO.QuestRequest](JA-UO-Topic-quests-virtues#uo-questrequest)

[クエストと美徳](JA-UO-Topic-quests-virtues)

サーバータスクメニューを要求します。


<a id="api-uo-random"></a>
### [UO.Random](JA-UO-Topic-files-json-data#uo-random)

[ファイル / JSON / データ](JA-UO-Topic-files-json-data)

ランダムな整数を返します。新しい形式 UO.Random(min, max) は、最小値から最大値までの数値を選択します。以前の形式 UO.Random(max) が保持され、0 から max −1 までが選択されます。結果は変数に保存し、遅延、座標、インデックス、または条件として使用できます。


<a id="api-uo-rename"></a>
### [UO.Rename](JA-UO-Topic-mobiles#uo-rename)

[キャラクターと生物](JA-UO-Topic-mobiles)

キャラクター/ペットの名前の変更をリクエストします。


<a id="api-uo-renamemobile"></a>
### [UO.RenameMobile](JA-UO-Topic-mobiles#uo-renamemobile)

[キャラクターと生物](JA-UO-Topic-mobiles)

キャラクター/ペットの名前の変更をリクエストします。


<a id="api-uo-requeststats"></a>
### [UO.RequestStats](JA-UO-Topic-character-Part-4#uo-requeststats)

[キャラクター](JA-UO-Topic-character)

serialでキャラクターのステータスをリクエストします。


<a id="api-uo-resend"></a>
### [UO.Resend](JA-UO-Topic-client-connection#uo-resend)

[クライアントと接続](JA-UO-Topic-client-connection)

世界を再同期するリクエストを送信します。


<a id="api-uo-salute"></a>
### [UO.Salute](JA-UO-Topic-speech-chat#uo-salute)

[スピーチ＆チャット](JA-UO-Topic-speech-chat)

挨拶アニメーションを要求します。


<a id="api-uo-scanint"></a>
### [UO.ScanInt](JA-UO-Topic-conversion-compatibility#uo-scanint)

[変換と互換性](JA-UO-Topic-conversion-compatibility)

位置から始まる文字列内の最初の符号付き double/16 進数を検索します。


<a id="api-uo-set"></a>
### [UO.Set](JA-UO-Topic-profiles-configuration#uo-set)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

3 つの従来の設定の 1 つを変更します。


<a id="api-uo-setarextparams"></a>
### [UO.SetARExtParams](JA-UO-Topic-character-Part-4#uo-setarextparams)

[キャラクター](JA-UO-Topic-character)

シャードのリストからサーバーを指定し、以降のログイン用の文字を指定します。同じアカウントの特定のキャラクターによってスクリプトを再接続する必要がある場合に便利です。


<a id="api-uo-setarm"></a>
### [UO.SetArm](JA-UO-Topic-character-Part-4#uo-setarm)

[キャラクター](JA-UO-Topic-character)

名前付きセット内の現在の武器と盾を記憶します。


<a id="api-uo-setautobuydelay"></a>
### [UO.SetAutoBuyDelay](JA-UO-Topic-shops-vendors#uo-setautobuydelay)

[ショップ＆ベンダー](JA-UO-Topic-shops-vendors)

自動購入の遅延を設定し、現在のプロファイルを保存します。


<a id="api-uo-setautoselldelay"></a>
### [UO.SetAutoSellDelay](JA-UO-Topic-shops-vendors#uo-setautoselldelay)

[ショップ＆ベンダー](JA-UO-Topic-shops-vendors)

自動販売遅延を設定し、現在のプロファイルを保存します。


<a id="api-uo-setbadlocation"></a>
### [UO.SetBadLocation](JA-UO-Topic-search-Part-2#uo-setbadlocation)

[検索](JA-UO-Topic-search)

次のルート MoveXY、MoveXYZ の禁止セルのリストに X/Y を追加し、GetPathArray/GetPathArray3D を要求します。


<a id="api-uo-setcatchbag"></a>
### [UO.SetCatchBag](JA-UO-Topic-containers#uo-setcatchbag)

[コンテナ](JA-UO-Topic-containers)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-setdefault"></a>
### [UO.SetDefault](JA-UO-Topic-profiles-configuration#uo-setdefault)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

名前付きエイリアス serial を実行時状態で保存します。


<a id="api-uo-seteasyuo"></a>
### [UO.SetEasyUO](JA-UO-Topic-profiles-configuration#uo-seteasyuo)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

文字列値を Windows レジストリ EasyUO に書き込みます。


<a id="api-uo-setevent"></a>
### [UO.SetEvent](JA-UO-Topic-scripts-runtime#uo-setevent)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

キャラクターの状態の変化の監視を有効または無効にし、1 回限りの反応または繰り返しの反応を選択できるようにします。たとえば、死亡後に残りのターゲットを一度キャンセルしたり、スタミナ低下に関する警告を受け取ることができます。ハンドラーは条件とは別に指定されます。メイン スクリプトは UO.Wait を実行し続ける必要があります。


<a id="api-uo-seteventproc"></a>
### [UO.SetEventProc](JA-UO-Topic-scripts-runtime#uo-seteventproc)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

観察された状態が変化したときにクライアントが実行する手順を指定します。たとえば、健康が失われたとき、マナが変化したとき、または新しい mobile が現れたときです。反応をメインサイクルから分離できます。登録自体は何も実行しません。メイン スクリプトはアクティブなままにしておく必要があります。 C# - コントロール ポイント、WaitAsync および UO.Wait はイベントを処理します。


<a id="api-uo-setrec"></a>
### [UO.SetRec](JA-UO-Topic-record-playback#uo-setrec)

[録音/再生](JA-UO-Topic-record-playback)

次のレガシー コマンド UO の記録を準備します。


<a id="api-uo-setseason"></a>
### [UO.SetSeason](JA-UO-Topic-sound-visual-environment#uo-setseason)

[Sound & Visual Environment](JA-UO-Topic-sound-visual-environment)

表示される季節をローカルに変更します。


<a id="api-uo-setshowz"></a>
### [UO.SetShowZ](JA-UO-Topic-client-ui#uo-setshowz)

[Client UI](JA-UO-Topic-client-ui)

ローカルフラグ showZ ランタイムを変更します。


<a id="api-uo-setsilentmode"></a>
### [UO.SetSilentMode](JA-UO-Topic-client-ui#uo-setsilentmode)

[Client UI](JA-UO-Topic-client-ui)

ローカルフラグ SilentMode ランタイムを変更します。


<a id="api-uo-setstatlockstate"></a>
### [UO.SetStatLockState](JA-UO-Topic-character-Part-4#uo-setstatlockstate)

[キャラクター](JA-UO-Topic-character)

特性モードへの変更を要求します。


<a id="api-uo-setstatstate"></a>
### [UO.SetStatState](JA-UO-Topic-character-Part-4#uo-setstatstate)

[キャラクター](JA-UO-Topic-character)

特性モードへの変更を要求します。


<a id="api-uo-shardname"></a>
### [UO.ShardName](JA-UO-Topic-client-connection#uo-shardname)

[クライアントと接続](JA-UO-Topic-client-connection)

シャード名を読み取ります。


<a id="api-uo-shutdownwindows"></a>
### [UO.ShutdownWindows](JA-UO-Topic-conversion-compatibility#uo-shutdownwindows)

[変換と互換性](JA-UO-Topic-conversion-compatibility)

スクリプトから Windows をシャットダウンしようとする試みを常に拒否します。


<a id="api-uo-snap"></a>
### [UO.Snap](JA-UO-Topic-client-ui#uo-snap)

[Client UI](JA-UO-Topic-client-ui)

クライアントのグラフィックス ウィンドウのスナップショットを保存します。


<a id="api-uo-snoop"></a>
### [UO.Snoop](JA-UO-Topic-skills#uo-snoop)

[スキル](JA-UO-Topic-skills)

コンテナ/オブジェクトを使用し、通常はそれを開くように要求します。


<a id="api-uo-sound"></a>
### [UO.Sound](JA-UO-Topic-sound-visual-environment#uo-sound)

[Sound & Visual Environment](JA-UO-Topic-sound-visual-environment)

サウンドを再生するのは、 ID クライアントのリソースから。


<a id="api-uo-stealthcnt"></a>
### [UO.StealthCnt](JA-UO-Topic-skills#uo-stealthcnt)

[スキル](JA-UO-Topic-skills)

キャラクターのローカル ステルス オフセット カウンターを読み取ります。


<a id="api-uo-stealthinfo"></a>
### [UO.ClientInfo](JA-UO-Topic-diagnostics-introspection#uo-clientinfo)

[診断と内観](JA-UO-Topic-diagnostics-introspection)

実行中のクライアントに関する簡単な情報を読み取ります。


<a id="api-uo-Convert.ToString"></a>
### UO.Str

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-ticksanim"></a>
### [UO.TicksAnim](JA-UO-Topic-sound-visual-environment#uo-ticksanim)

[Sound & Visual Environment](JA-UO-Topic-sound-visual-environment)

保存されたマークTicksAnimを読み取ります。


<a id="api-uo-ticksuse"></a>
### [UO.TicksUse](JA-UO-Topic-items-Part-2#uo-ticksuse)

[アイテム](JA-UO-Topic-items)

保存されたマークTicksUseを読み取ります。


<a id="api-uo-togglefly"></a>
### [UO.ToggleFly](JA-UO-Topic-character-Part-4#uo-togglefly)

[キャラクター](JA-UO-Topic-character)

自分のガーゴイルの飛行を地上から飛行、飛行から地上に切り替えるよう要求します。これはアクションであり、UO.Flying() はステータスを確認するだけです。このコマンドは、特定のモードを必要とするルートの前に役立ちます。


<a id="api-uo-unsetarm"></a>
### [UO.UnsetArm](JA-UO-Topic-character-Part-5#uo-unsetarm)

[キャラクター](JA-UO-Topic-character)

キャラクターの武装を解除せずに、名前付き武器セットのエントリを削除します。


<a id="api-uo-unsetcatchbag"></a>
### [UO.UnsetCatchBag](JA-UO-Topic-containers#uo-unsetcatchbag)

[コンテナ](JA-UO-Topic-containers)

Grab の受信コンテナをクリアします。


<a id="api-uo-usefromground"></a>
### [UO.UseFromGround](JA-UO-Topic-items-Part-2#uo-usefromground)

[アイテム](JA-UO-Topic-items)

地上/世界で指定された graphic のオブジェクトを検索し、即座にそのアプリケーションを呼び出します。通常、バックパックを開けるなど、近くにある物体に使用されます。このランタイムの重要な機能: 検索は FindType に基づいており、同じ body で mobile も見つけることができます。これは厳密には項目のみの選択ではありません。明示的な半径と最も近い選択範囲を持つ項目の場合は、UseType(..., ground, ...) を使用します。


<a id="api-uo-useotherpaperdollscroll"></a>
### [UO.UseOtherPaperdollScroll](JA-UO-Topic-character-Part-5#uo-useotherpaperdollscroll)

[キャラクター](JA-UO-Topic-character)

ブリッジUseObject を介して指定された serial を使用し、通常はキャラクターのペーパードールを開きます。


<a id="api-uo-useproxy"></a>
### [UO.UseProxy](JA-UO-Topic-proxy#uo-useproxy)

[プロキシ](JA-UO-Topic-proxy)

このセッションがプロキシ経由で接続するように構成されているかどうかを確認します。


<a id="api-uo-userec"></a>
### [UO.UseRec](JA-UO-Topic-record-playback#uo-userec)

[録音/再生](JA-UO-Topic-record-playback)

保存された従来のコマンド UO を繰り返します。


<a id="api-uo-useselfpaperdollscroll"></a>
### [UO.UseSelfPaperdollScroll](JA-UO-Topic-character-Part-5#uo-useselfpaperdollscroll)

[キャラクター](JA-UO-Topic-character)

現在のキャラクターを使用し、通常はペーパードールを開きます。


<a id="api-uo-usevirtue"></a>
### [UO.UseVirtue](JA-UO-Topic-quests-virtues#uo-usevirtue)

[クエストと美徳](JA-UO-Topic-quests-virtues)

美徳の適用を要求します。


<a id="api-uo-version"></a>
### [UO.Version](JA-UO-Topic-diagnostics-introspection#uo-version)

[診断と内観](JA-UO-Topic-diagnostics-introspection)

製品の名前とランタイム バージョンを出力します。
<!-- EXECUTION-OWNERSHIP -->

## 実行状態とゲーム設定

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

GUI の C# IDE チェックボックスはエディターを制御し、エンジン実行は制御しません。Manager による明示的なセッションモジュール許可は別の制御です。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)
