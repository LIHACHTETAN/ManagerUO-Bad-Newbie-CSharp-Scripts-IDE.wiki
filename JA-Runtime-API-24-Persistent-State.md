[Українська](Runtime-API-24-Persistent-State) · [Русский](RU-Runtime-API-24-Persistent-State) · [English](EN-Runtime-API-24-Persistent-State) · [Deutsch](DE-Runtime-API-24-Persistent-State) · [Français](FR-Runtime-API-24-Persistent-State) · [Italiano](IT-Runtime-API-24-Persistent-State) · [Español](ES-Runtime-API-24-Persistent-State) · [繁體中文](ZH-TW-Runtime-API-24-Persistent-State) · [日本語](JA-Runtime-API-24-Persistent-State) · [한국어](KO-Runtime-API-24-Persistent-State)

# ランタイム API — 永続状態

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-adddir"></a>
### [UO.AddDir](JA-API-UO-AddDir)

[移動](JA-UO-Topic-movement)

渡された値を、現在のランタイムの同じ名前の互換性リストに追加します。要素は |; によってシリアル化されます。これはローカル リストへの変更であり、独立したゲーム アクションではありません。

<a id="api-uo-addfigure"></a>
### [UO.AddFigure](JA-API-UO-AddFigure)

[Client UI](JA-UO-Topic-client-ui)

Creates a persistent client-side overlay entry used by the actual ClassicUO `WorldMapGump`. The map renders line, ellipse, rectangle, direction-arrow and text figure kinds. World-coordinate figures follow the current map transform/zoom; screen-coordinate figures are relative to the map gump. The returned ID is used by `UpdateFigure` and `RemoveFigure`.

<a id="api-uo-addgate"></a>
### [UO.AddGate](JA-API-UO-AddGate)

[魔法](JA-UO-Topic-magic)

このコマンドは、標準のオブジェクト Runbook にゲート チャージを追加するために使用されます。

<a id="api-uo-alarm"></a>
### [UO.Alarm](JA-API-UO-Alarm)

[Sound & Visual Environment](JA-UO-Topic-sound-visual-environment)

「Alarm」という単語をローカルの ClassicUO syslog に出力します。スクリプト内の条件の発生に関するメモとして使用します。

<a id="api-uo-alwaysrun"></a>
### [UO.AlwaysRun](JA-API-UO-AlwaysRun)

[移動](JA-UO-Topic-movement)

[常に実行する] クライアント オプションのチェックボックスの状態を変更します (クライアントがこのオプションをサポートしている場合)。

<a id="api-uo-apinameexists"></a>
### [UO.ApiNameExists](JA-API-UO-ApiNameExists)

[診断と内観](JA-UO-Topic-diagnostics-introspection)

指定されたコマンド名が実行時に登録されている場合は 1 を返し、それ以外の場合は 0 を返します。引数の数を確認するには ApiSignatureExists を使用し、呼び出しのない値には ApiParameterExists を使用します。

<a id="api-uo-apiparameterexists"></a>
### [UO.ApiParameterExists](JA-API-UO-ApiParameterExists)

[診断と内観](JA-UO-Topic-diagnostics-introspection)

登録されたランタイム値または名前付きオブジェクトを確認します。 1 または 0 を返します。名前が空の場合は 0 になります。 UO が付いたオプションがチェックされます。しかも接頭辞なしで。

<a id="api-uo-apisignatureexists"></a>
### [UO.ApiSignatureExists](JA-API-UO-ApiSignatureExists)

[診断と内観](JA-UO-Topic-diagnostics-introspection)

指定された数の引数を持つ指定された名前の登録がある場合、1 を返します。これは名前とアリティのチェックであり、値のタイプやゲーム オブジェクトの可用性を確認するものではありません。

<a id="api-uo-arm"></a>
### [UO.Arm](JA-API-UO-Arm)

[キャラクター](JA-UO-Topic-character)

すべての武器を取り外し、コマンド SetArm によって以前に記憶された my_name セットで武装します。

<a id="api-uo-autobuy"></a>
### [UO.AutoBuy](JA-API-UO-AutoBuy)

[ショップ＆ベンダー](JA-UO-Topic-shops-vendors)

ベンダーから購入するための自動フックをインストールします。

<a id="api-uo-autobuyex"></a>
### [UO.AutoBuyEx](JA-API-UO-AutoBuyEx)

[ショップ＆ベンダー](JA-UO-Topic-shops-vendors)

AutoBuy の拡張バージョンで、価格と商品名によるフィルタリングが追加されました。

<a id="api-uo-autosell"></a>
### [UO.AutoSell](JA-API-UO-AutoSell)

[ショップ＆ベンダー](JA-UO-Topic-shops-vendors)

ベンダーに販売するための自動フックを設定します。

<a id="api-uo-bandageself"></a>
### [UO.BandageSelf](JA-API-UO-BandageSelf)

[戦闘](JA-UO-Topic-combat)

現在のキャラクターに包帯を使用しようとします。

<a id="api-uo-booksetheader"></a>
### [UO.BookSetHeader](JA-API-UO-BookSetHeader)

[書籍](JA-UO-Topic-books)

Finds the currently open `ModernBookGump`, verifies that it is editable, updates the visible title/author controls and sends `Send_BookHeaderChanged` (or the old-protocol header packet when required by the client version).

<a id="api-uo-bow"></a>
### [UO.Bow](JA-API-UO-Bow)

[スピーチ＆チャット](JA-UO-Topic-speech-chat)

「お辞儀」ジェスチャを実行します - キャラクターがお辞儀をします。

<a id="api-uo-boxhack"></a>
### [UO.BoxHack](JA-API-UO-BoxHack)

[変換と互換性](JA-UO-Topic-conversion-compatibility)

別のネイティブ クライアントを修正するための古いコマンド。 ClassicUO では、そのようなパッチは必要ないというメッセージのみが出力されます。動き、音声、コンテナは変更されません。

<a id="api-uo-buy"></a>
### [UO.Buy](JA-API-UO-Buy)

[ショップ＆ベンダー](JA-UO-Topic-shops-vendors)

ベンダーの名前に、injection.ini ファイルの購入キーワード (通常は buy) を追加し、このフレーズを発音します。その後、ベンダーが表示する購入メニューのリストに従って物を購入します。

<a id="api-uo-canchangename"></a>
### [UO.CanChangeName](JA-API-UO-CanChangeName)

[キャラクターと生物](JA-UO-Topic-mobiles)

指定されたキャラクターの名前を変更する機能へのポインターを返します。

<a id="api-uo-checklag"></a>
### [UO.CheckLag](JA-API-UO-CheckLag)

[クライアントと接続](JA-UO-Topic-client-connection)

Sends a tokenized 0x73 ping packet and waits for the matching server echo up to timeoutMS. It does not substitute IsOnline() for a network round trip.

<a id="api-uo-checklos"></a>
### [UO.CheckLOS](JA-API-UO-CheckLOS)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

肯定的な結果を得るには、終点に到達する必要があります。トラバース制限を超えたり、無効な座標を指定した場合は、成功とみなされません。

<a id="api-uo-circletrans"></a>
### [UO.CircleTrans](JA-API-UO-CircleTrans)

[Client UI](JA-UO-Topic-client-ui)

透明サークルクライアントオプションのチェックボックスの状態を変更します。

<a id="api-uo-clearfigures"></a>
### [UO.ClearFigures](JA-API-UO-ClearFigures)

[Client UI](JA-UO-Topic-client-ui)

Clears every client-side map figure created through the C# `AddFigure` API. Normal World Map marker files/user markers are not affected.

<a id="api-uo-clearinfowindow"></a>
### [UO.ClearInfoWindow](JA-API-UO-ClearInfoWindow)

[Client UI](JA-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-closeuo"></a>
### [UO.CloseUO](JA-API-UO-CloseUO)

[クライアントと接続](JA-UO-Topic-client-connection)

Ultima Online クライアント ウィンドウを閉じます。

<a id="api-uo-concolor"></a>
### [UO.ConColor](JA-API-UO-ConColor)

[Client UI](JA-UO-Topic-client-ui)

Injection がコンソールに書き込むテキストの色を変更します。

<a id="api-uo-connect"></a>
### [UO.Connect](JA-API-UO-Connect)

[クライアントと接続](JA-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-consoleentryreply"></a>
### [UO.ConsoleEntryReply](JA-API-UO-ConsoleEntryReply)

[メニューとコンテキストメニュー](JA-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-consoleentryunicodereply"></a>
### [UO.ConsoleEntryUnicodeReply](JA-API-UO-ConsoleEntryUnicodeReply)

[メニューとコンテキストメニュー](JA-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-convertintegertoflags"></a>
### [UO.ConvertIntegerToFlags](JA-API-UO-ConvertIntegerToFlags)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-disarm"></a>
### [UO.Disarm](JA-API-UO-Disarm)

[キャラクター](JA-UO-Topic-character)

両手（右手と左手）からアイテムをキャラクターのバックパックに取り出します。

<a id="api-uo-disconnect"></a>
### [UO.Disconnect](JA-API-UO-Disconnect)

[クライアントと接続](JA-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-dismount"></a>
### [UO.Dismount](JA-API-UO-Dismount)

[キャラクター](JA-UO-Topic-character)

馬から降りて、バックパックに「鞍」を入れます。これは馬に関連した物です。

<a id="api-uo-dist"></a>
### [UO.Dist](JA-API-UO-Dist)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

2 つの点 (X1、Y1) と (X2、Y2) の間の距離をタイル単位で返します。

<a id="api-uo-drag"></a>
### [UO.Drag](JA-API-UO-Drag)

[アイテム](JA-UO-Topic-items)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dump"></a>
### [UO.Dump](JA-API-UO-Dump)

[診断と内観](JA-UO-Topic-diagnostics-introspection)

世界中で知られているすべてのことをログ ファイルに書き込み、主なパラメータを示します。

<a id="api-uo-dye"></a>
### [UO.Dye](JA-API-UO-Dye)

[アイテム](JA-UO-Topic-items)

互換性のために古いコマンドが維持されています。

<a id="api-uo-emoteaction"></a>
### [UO.EmoteAction](JA-API-UO-EmoteAction)

[スピーチ＆チャット](JA-UO-Topic-speech-chat)

アニメーション/アクションの文字列名を GameActions.EmoteAction に渡します。これは文字のアクションであり、通常のテキストをジャーナルに出力するものではありません。

<a id="api-uo-euo2id"></a>
### [UO.EUO2ID](JA-API-UO-EUO2ID)

[変換と互換性](JA-UO-Topic-conversion-compatibility)

文字エントリ EasyUO を数値識別子にデコードします。どちらのコマンドも DecodeEasyUoId を使用します。結果は int であり、16 進文字列ではありません。

<a id="api-uo-euo2inj"></a>
### [UO.EUO2Inj](JA-API-UO-EUO2Inj)

[変換と互換性](JA-UO-Topic-conversion-compatibility)

リテラル表記 serial EasyUO (基数 26、A=0) を 16 進文字列インジェクションに変換します。文字は大文字と小文字が区別されません。文字以外の文字はスキップされます。逆関数はInj2EUOです。

<a id="api-uo-exists"></a>
### [UO.Exists](JA-API-UO-Exists)

[アイテム](JA-UO-Topic-items)

ロードされたクライアント ワールドに serial が存在するかどうかを確認します: 1 - オブジェクトが見つかりました、0 - 見つかりません。文字列オーバーロードは、最初にオブジェクト名を解決します。クライアント世界から存在しないことは、サーバー上での削除を証明するものではありません。

<a id="api-uo-extendedinfo"></a>
### [UO.ExtendedInfo](JA-API-UO-ExtendedInfo)

[診断と内観](JA-UO-Topic-diagnostics-introspection)

文字に関する拡張情報を TExtendedInfo エントリとして返します。

<a id="api-uo-fillinfowindow"></a>
### [UO.FillInfoWindow](JA-API-UO-FillInfoWindow)

[Client UI](JA-UO-Topic-client-ui)

Writes to the Info Window through the client text-information route. It does not merely emit a normal in-game/system chat message.

<a id="api-uo-fillnewwindow"></a>
### [UO.FillNewWindow](JA-API-UO-FillNewWindow)

[Client UI](JA-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-filterspeech"></a>
### [UO.FilterSpeech](JA-API-UO-FilterSpeech)

[スピーチ＆チャット](JA-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-filterweather"></a>
### [UO.FilterWeather](JA-API-UO-FilterWeather)

[Sound & Visual Environment](JA-UO-Topic-sound-visual-environment)

天気を変更する許可を有効または無効にします。

<a id="api-uo-fixtalk"></a>
### [UO.FixTalk](JA-API-UO-FixTalk)

[スピーチ＆チャット](JA-UO-Topic-speech-chat)

別のネイティブ クライアントを修正するための古いコマンド。 ClassicUO では、そのようなパッチは必要ないというメッセージのみが出力されます。動き、音声、コンテナは変更されません。

<a id="api-uo-flying"></a>
### [UO.Flying](JA-API-UO-Flying)

[キャラクター](JA-UO-Topic-character)

現在のキャラクター/クライアントの状態またはランタイムの登録値を読み取ります。タイプは署名で指定されます。書き込むには、適切な Set メソッドが登録されている場合はそれを使用します。

<a id="api-uo-fontcolor"></a>
### [UO.FontColor](JA-API-UO-FontColor)

[Client UI](JA-UO-Topic-client-ui)

キャラクターの音声の色を設定します。

<a id="api-uo-forget"></a>
### [UO.Forget](JA-API-UO-Forget)

[アイテム](JA-UO-Topic-items)

インジェクションメモリからオブジェクトを削除します。

<a id="api-uo-foundedparamid"></a>
### [UO.FoundedParamId](JA-API-UO-FoundedParamId)

[Journal](JA-UO-Topic-journal)

Compatibility alias for the pattern-selection state used by journal searches. For `'first|second|third'`, matching `second` sets `FoundedParamId()` to `1`. It no longer exposes the internal ClassicUO journal text/message type.

<a id="api-uo-frozen"></a>
### [UO.Frozen](JA-API-UO-Frozen)

[キャラクター](JA-UO-Topic-character)

現在のキャラクター/クライアントの状態またはランタイムの登録値を読み取ります。タイプは署名で指定されます。書き込むには、適切な Set メソッドが登録されている場合はそれを使用します。

<a id="api-uo-funrunning"></a>
### [UO.FunRunning](JA-API-UO-FunRunning)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

プロシージャがマネージャー C# によって検出され、現在実行中の場合は 1 を返し、それ以外の場合は 0 を返します。引数はプロシージャの名前です。

<a id="api-uo-gameserveripstring"></a>
### [UO.GameServerIPString](JA-API-UO-GameServerIPString)

[クライアントと接続](JA-UO-Topic-client-connection)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getaltname"></a>
### [UO.GetAltName](JA-API-UO-GetAltName)

[アイテム](JA-UO-Topic-items)

ObjID を持つオブジェクトの「代替名」を返します。

<a id="api-uo-getautobuydelay"></a>
### [UO.GetAutoBuyDelay](JA-API-UO-GetAutoBuyDelay)

[ショップ＆ベンダー](JA-UO-Topic-shops-vendors)

AutoBuy または AutoBuyEx を介して各自動購入操作の後に適用される遅延 (ミリ秒単位) を返します。

<a id="api-uo-getautoselldelay"></a>
### [UO.GetAutoSellDelay](JA-API-UO-GetAutoSellDelay)

[ショップ＆ベンダー](JA-UO-Topic-shops-vendors)

AutoSell を介して各自動販売操作の後に適用される遅延 (ミリ秒単位) を返します。

<a id="api-uo-getbuffbarinfo"></a>
### [UO.GetBuffBarInfo](JA-API-UO-GetBuffBarInfo)

[バフと効果](JA-UO-Topic-buffs-effects)

キャラクターのアクティブなバフとデバフのリストを返します。

<a id="api-uo-getcliloc"></a>
### [UO.GetCliloc](JA-API-UO-GetCliloc)

[ローカリゼーション](JA-UO-Topic-localization)

ObjID を既製の文字列として持つオブジェクトのツールチップのテキストを返します。

<a id="api-uo-getclilocbyid"></a>
### [UO.GetClilocByID](JA-API-UO-GetClilocByID)

[ローカリゼーション](JA-UO-Topic-localization)

指定された ClilocID でローカライズされた cliloc 文字列を返します。

<a id="api-uo-getcolor"></a>
### [UO.GetColor](JA-API-UO-GetColor)

[アイテム](JA-UO-Topic-items)

ObjID を持つオブジェクトの色 (hue) を返します。

<a id="api-uo-getcontent"></a>
### [UO.GetContent](JA-API-UO-GetContent)

[コンテナ](JA-UO-Topic-containers)

ID を含むコンテナの内容を TContentItemData エントリの配列として返します。

<a id="api-uo-getdex"></a>
### [UO.GetDex](JA-API-UO-GetDex)

[キャラクター](JA-UO-Topic-character)

Reads Dexterity from `PlayerMobile`. `UO.GetDex()` is equivalent to reading the active player's value. `UO.GetDex(self)` reads the same value.

<a id="api-uo-getdir"></a>
### [UO.GetDir](JA-API-UO-GetDir)

[移動](JA-UO-Topic-movement)

オブジェクトパラメータ (デフォルトではプレイヤーキャラクター) - 0 から 7 までの方向を返します。

<a id="api-uo-geteasyuo"></a>
### [UO.GetEasyUO](JA-API-UO-GetEasyUO)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

EasyUO グローバル変数の値をインデックス num で返します。

<a id="api-uo-getflags"></a>
### [UO.GetFlags](JA-API-UO-GetFlags)

[アイテム](JA-UO-Topic-items)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getflying"></a>
### [UO.GetFlying](JA-API-UO-GetFlying)

[キャラクター](JA-UO-Topic-character)

現在のキャラクター/クライアントの状態またはランタイムの登録値を読み取ります。タイプは署名で指定されます。書き込むには、適切な Set メソッドが登録されている場合はそれを使用します。

<a id="api-uo-getfrozen"></a>
### [UO.GetFrozen](JA-API-UO-GetFrozen)

[キャラクター](JA-UO-Topic-character)

現在のキャラクター/クライアントの状態またはランタイムの登録値を読み取ります。タイプは署名で指定されます。書き込むには、適切な Set メソッドが登録されている場合はそれを使用します。

<a id="api-uo-getgraphic"></a>
### [UO.GetGraphic](JA-API-UO-GetGraphic)

[アイテム](JA-UO-Topic-items)

オブジェクトパラメータ (デフォルトではプレイヤーキャラクター) - オブジェクトタイプを返します。

<a id="api-uo-getinfo"></a>
### [UO.GetInfo](JA-API-UO-GetInfo)

[診断と内観](JA-UO-Topic-diagnostics-introspection)

現在の実装では、正確な文字列「character」を受け取り、その文字の名前を返します。その他の値の場合は、文字列「UNKNOWN」を返します。これは、Info ウィンドウ コマンドでも、汎用の任意のプロパティ クエリでもありません。

<a id="api-uo-getint"></a>
### [UO.GetInt](JA-API-UO-GetInt)

[キャラクター](JA-UO-Topic-character)

Reads Intelligence from `PlayerMobile`. `UO.GetInt()` is equivalent to reading the active player's value. `UO.GetInt(self)` reads the same value.

<a id="api-uo-getlocked"></a>
### [UO.GetLocked](JA-API-UO-GetLocked)

[アイテム](JA-UO-Topic-items)

ロードされたキャラクターの麻痺フラグを読み取ります: 1 - IsParalyzed が設定されており、それ以外の場合は 0 です。チェストやドアのロックはチェックしません。

<a id="api-uo-getmapcell"></a>
### [UO.GetMapCell](JA-API-UO-GetMapCell)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-getmobile"></a>
### [UO.GetMobile](JA-API-UO-GetMobile)

[キャラクターと生物](JA-UO-Topic-mobiles)

ID からのモバイルに関する詳細データを TMobileData レコードとして返します。

<a id="api-uo-getmobiles"></a>
### [UO.GetMobiles](JA-API-UO-GetMobiles)

[キャラクターと生物](JA-UO-Topic-mobiles)

ロードされた World.Mobile のみを列挙します。通常のItemオブジェクトは除外されます。オプションのフィルターと最も近い順序は、共有検索コアによって適用されます。

<a id="api-uo-getname"></a>
### [UO.GetName](JA-API-UO-GetName)

[アイテム](JA-UO-Topic-items)

ObjID を持つオブジェクトの名前を返します。

<a id="api-uo-getparalisa"></a>
### [UO.GetParalisa](JA-API-UO-GetParalisa)

[キャラクター](JA-UO-Topic-character)

現在のキャラクター/クライアントの状態またはランタイムの登録値を読み取ります。タイプは署名で指定されます。書き込むには、適切な Set メソッドが登録されている場合はそれを使用します。

<a id="api-uo-getparalysed"></a>
### [UO.GetParalysed](JA-API-UO-GetParalysed)

[キャラクター](JA-UO-Topic-character)

現在のキャラクター/クライアントの状態またはランタイムの登録値を読み取ります。タイプは署名で指定されます。書き込むには、適切な Set メソッドが登録されている場合はそれを使用します。

<a id="api-uo-getparalyzed"></a>
### [UO.GetParalyzed](JA-API-UO-GetParalyzed)

[キャラクター](JA-UO-Topic-character)

現在のキャラクター/クライアントの状態またはランタイムの登録値を読み取ります。タイプは署名で指定されます。書き込むには、適切な Set メソッドが登録されている場合はそれを使用します。

<a id="api-uo-getparent"></a>
### [UO.GetParent](JA-API-UO-GetParent)

[コンテナ](JA-UO-Topic-containers)

ObjID を持つオブジェクトの親コンテナの ID を返します。

<a id="api-uo-getprice"></a>
### [UO.GetPrice](JA-API-UO-GetPrice)

[ショップ＆ベンダー](JA-UO-Topic-shops-vendors)

ObjID を持つオブジェクトの価格を返します。

<a id="api-uo-getquantity"></a>
### [UO.GetQuantity](JA-API-UO-GetQuantity)

[アイテム](JA-UO-Topic-items)

ObjID を持つオブジェクトのスタック サイズ (カウント) を返します。

<a id="api-uo-getquestarrow"></a>
### [UO.GetQuestArrow](JA-API-UO-GetQuestArrow)

[クエストと美徳](JA-UO-Topic-quests-virtues)

Returns the quest-arrow state directly as [exists, x, y]. This is the C# adaptation of the historical Pascal var/out point.

<a id="api-uo-getresist"></a>
### [UO.GetResist](JA-API-UO-GetResist)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getrun"></a>
### [UO.GetRun](JA-API-UO-GetRun)

[移動](JA-UO-Topic-movement)

オブジェクト (デフォルトではプレイヤー キャラクター) のパラメーター (オブジェクトが実行されているかどうか) を返します。

<a id="api-uo-getstatlockstate"></a>
### [UO.GetStatLockState](JA-API-UO-GetStatLockState)

[キャラクター](JA-UO-Topic-character)

指定された特性のロック状態を返します。

<a id="api-uo-getstr"></a>
### [UO.GetStr](JA-API-UO-GetStr)

[キャラクター](JA-UO-Topic-character)

Reads Strength from `PlayerMobile`. `UO.GetStr()` is equivalent to reading the active player's value. `UO.GetStr(self)` reads the same value.

<a id="api-uo-getsurfacez"></a>
### [UO.GetSurfaceZ](JA-API-UO-GetSurfaceZ)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

指定されたマップ ポイントにおけるランドスケープ タイルの平均表面高さ (Z) を返します。

<a id="api-uo-gettitle"></a>
### [UO.GetTitle](JA-API-UO-GetTitle)

[キャラクター](JA-UO-Topic-character)

指定された ObjID を持つオブジェクトまたはモバイルのタイトル (サフィックス) を返します。

<a id="api-uo-gettooltip"></a>
### [UO.GetTooltip](JA-API-UO-GetTooltip)

[アイテム](JA-UO-Topic-items)

Reads the current Object Property List. If the OPL is not cached yet, C# requests it from the shard and waits up to approximately **200 ms**, polling without blocking the ClassicUO UI thread. If data arrives, the object name and property text are combined into one string.

<a id="api-uo-gettooltiprec"></a>
### [UO.GetTooltipRec](JA-API-UO-GetTooltipRec)

[アイテム](JA-UO-Topic-items)

If structured OPL data is not cached, requests it and waits up to approximately **120 ms** without blocking the UI thread.

<a id="api-uo-getusercodepage"></a>
### [UO.GetUserCodepage](JA-API-UO-GetUserCodepage)

[ローカリゼーション](JA-UO-Topic-localization)

現在の .NET ランタイムの CodePage Encoding.Default エンコーディングを返します。これはクライアントの言語切り替えや Windows ANSI エンコーディングの約束ではありません。 modern .NET は通常、UTF-8 (65001) を返します。

<a id="api-uo-getword"></a>
### [UO.GetWord](JA-API-UO-GetWord)

[ファイル / JSON / データ](JA-UO-Topic-files-json-data)

文字列を単語に分割し、ゼロからのインデックスを持つ単語を返します。区切り文字を使用しない場合、空白文字が使用され、空の部分は削除されます。到達できないインデックスは空の文字列を返します。

<a id="api-uo-ground"></a>
### [UO.Ground](JA-API-UO-Ground)

[コンテナ](JA-UO-Topic-containers)

アイテム処理および検索メソッドのターゲットまたは目的地として地面を示す特別な値を返します。

<a id="api-uo-help"></a>
### [UO.Help](JA-API-UO-Help)

[診断と内観](JA-UO-Topic-diagnostics-introspection)

UO.* の使用に関するヒントと、C# 設定の手動へのパスを出力します。これは簡単なヒントであり、インターネットからダウンロードするヘルプではありません。

<a id="api-uo-helprequest"></a>
### [UO.HelpRequest](JA-API-UO-HelpRequest)

[Client UI](JA-UO-Topic-client-ui)

ヘルプ ウィンドウを表示するリクエストをサーバーに送信します (ゲーム クライアントで「Help」ボタンを押すのと同様)。

<a id="api-uo-hex2int"></a>
### [UO.Hex2Int](JA-API-UO-Hex2Int)

[変換と互換性](JA-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-http-body"></a>
### [UO.HTTP_Body](JA-API-UO-HTTP_Body)

[HTTP](JA-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-http-get"></a>
### [UO.HTTP_Get](JA-API-UO-HTTP_Get)

[HTTP](JA-UO-Topic-http)

Performs an HTTP GET. The one-argument form returns/uses the registered text semantics; the LStream overload writes raw response bytes to a supported C# MemoryStream/File target.

<a id="api-uo-http-header"></a>
### [UO.HTTP_Header](JA-API-UO-HTTP_Header)

[HTTP](JA-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-http-post"></a>
### [UO.HTTP_Post](JA-API-UO-HTTP_Post)

[HTTP](JA-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-info"></a>
### [UO.Info](JA-API-UO-Info)

[診断と内観](JA-UO-Topic-diagnostics-introspection)

引数を指定しないと、ロードされたアイテムまたはキャラクターを選択するためのローカル ターゲティングが有効になります。選択後、「C# オブジェクト情報」ウィンドウが開き、ログ内の情報が表示されます。 Info(serial) フォームは、ログ内の指定されたオブジェクトに関するテキストをすぐに表示し、インスペクターを開きません。インタラクティブな選択が利用できない場合、引数のないフォームでは lasttarget が使用されます。土地タイルと固定タイルには InfoTile を使用します。

<a id="api-uo-infocolor"></a>
### [UO.InfoColor](JA-API-UO-InfoColor)

[診断と内観](JA-UO-Topic-diagnostics-introspection)

オブジェクトの色を 16 進数 0xHHHH で記録します。引数を指定しないと、lasttarget が使用されます。戻り値はありません。

<a id="api-uo-inj2euo"></a>
### [UO.Inj2EUO](JA-API-UO-Inj2EUO)

[変換と互換性](JA-UO-Topic-conversion-compatibility)

32 ビット serial を基数 26 (A=0) のリテラル表記に変換します。 Serial=0 は「A」になります。逆関数はEUO2Injです。

<a id="api-uo-inparty"></a>
### [UO.InParty](JA-API-UO-InParty)

[パーティー](JA-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-int"></a>
### [UO.Int](JA-API-UO-Int)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-int2hex"></a>
### [UO.Int2Hex](JA-API-UO-Int2Hex)

[変換と互換性](JA-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-invitetoparty"></a>
### [UO.InviteToParty](JA-API-UO-InviteToParty)

[パーティー](JA-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-isfemale"></a>
### [UO.IsFemale](JA-API-UO-IsFemale)

[キャラクター](JA-UO-Topic-character)

true 選択したキャラクターまたはクリーチャーに女性の性別フラグが設定されている場合。それ以外の場合は、false。

<a id="api-uo-isflying"></a>
### [UO.IsFlying](JA-API-UO-IsFlying)

[キャラクター](JA-UO-Topic-character)

現在のキャラクター/クライアントの状態またはランタイムの登録値を読み取ります。タイプは署名で指定されます。書き込むには、適切な Set メソッドが登録されている場合はそれを使用します。

<a id="api-uo-isfrozen"></a>
### [UO.IsFrozen](JA-API-UO-IsFrozen)

[キャラクター](JA-UO-Topic-character)

現在のキャラクター/クライアントの状態またはランタイムの登録値を読み取ります。タイプは署名で指定されます。書き込むには、適切な Set メソッドが登録されている場合はそれを使用します。

<a id="api-uo-ishouse"></a>
### [UO.IsHouse](JA-API-UO-IsHouse)

[マルチ＆ハウス](JA-UO-Topic-multis-houses)

指定されたオブジェクトがマルチオブジェクト (家、船、またはその他のマルチタイル構造) の場合は true を返し、それ以外の場合は false を返します。

<a id="api-uo-ismovable"></a>
### [UO.IsMovable](JA-API-UO-IsMovable)

[アイテム](JA-UO-Topic-items)

指定されたオブジェクトが移動可能な場合は true を返し、そうでない場合は false を返します。

<a id="api-uo-isparalysed"></a>
### [UO.IsParalysed](JA-API-UO-IsParalysed)

[キャラクター](JA-UO-Topic-character)

現在のキャラクター/クライアントの状態またはランタイムの登録値を読み取ります。タイプは署名で指定されます。書き込むには、適切な Set メソッドが登録されている場合はそれを使用します。

<a id="api-uo-isparalyzed"></a>
### [UO.IsParalyzed](JA-API-UO-IsParalyzed)

[キャラクター](JA-UO-Topic-character)

true、選択したキャラクターまたはクリーチャーが麻痺（凍結）している場合。それ以外の場合は、false。

<a id="api-uo-isrunning"></a>
### [UO.IsRunning](JA-API-UO-IsRunning)

[移動](JA-UO-Topic-movement)

true 選択したキャラクターまたはクリーチャーが現在実行中の場合。それ以外の場合は、false。

<a id="api-uo-isyellowhits"></a>
### [UO.IsYellowHits](JA-API-UO-IsYellowHits)

[キャラクター](JA-UO-Topic-character)

指定されたモバイルに黄色のヘルスバー (無敵または特別なステータスを示す) がある場合は true を返し、それ以外の場合は false を返します。

<a id="api-uo-keypress"></a>
### [UO.KeyPress](JA-API-UO-KeyPress)

[マウスとキーボード](JA-UO-Topic-mouse-keyboard)

Windows 仮想キー コードを使用してキーストロークをエミュレートします。オプションのカウントと遅延では、繰り返しの回数と各押し後の遅延を指定します: デフォルトでは 1 および 105 ミリ秒です。 Press は KeyPress の別名です。入力はアクティブな OS ウィンドウによって受信されます。コマンド自体はクライアントをアクティブ化しません。

<a id="api-uo-launch"></a>
### [UO.Launch](JA-API-UO-Launch)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

パラメータパラメータを指定して外部プログラムのファイル名を実行します

<a id="api-uo-light"></a>
### [UO.Light](JA-API-UO-Light)

[Sound & Visual Environment](JA-UO-Topic-sound-visual-environment)

ゲーム内の照明を変更します。

<a id="api-uo-lineid"></a>
### [UO.LineID](JA-API-UO-LineID)

[Journal](JA-UO-Topic-journal)

見つかった最後のログエントリからスピーカーのシリアル番号 (ID) を返します。

<a id="api-uo-lineindex"></a>
### [UO.LineIndex](JA-API-UO-LineIndex)

[Journal](JA-UO-Topic-journal)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-linename"></a>
### [UO.LineName](JA-API-UO-LineName)

[Journal](JA-UO-Topic-journal)

最後に見つかったログ エントリからスピーカー名を返します。

<a id="api-uo-losoptions"></a>
### [UO.LOSOptions](JA-API-UO-LOSOptions)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

`LOSOptions` is no longer a state-only setting. `UO.CheckLOS(...)` consumes the current value on every check. The C# implementation evaluates the currently loaded ClassicUO map, land, static, multi and world-item tile data. Walls and impassable tiles block LOS; RunUO mode also respects `NoShoot`; POL can opt into `NoShoot` and window-through behavior with the flags above.

<a id="api-uo-mfgi"></a>
### [UO.MFGI](JA-API-UO-MFGI)

[検索](JA-UO-Topic-search)

| を介して、見つかった serial の現在のリストを表示します。 0xXXXXXXXX の形式で。新しい検索は開始しません。

<a id="api-uo-mobilecanberenamed"></a>
### [UO.MobileCanBeRenamed](JA-API-UO-MobileCanBeRenamed)

[キャラクターと生物](JA-UO-Topic-mobiles)

指定されたモバイルの名前を変更できる場合 (ペットやフォロワーなど) は true を返し、それ以外の場合は false を返します。

<a id="api-uo-morph"></a>
### [UO.Morph](JA-API-UO-Morph)

[Client UI](JA-UO-Topic-client-ui)

キャラクターのボディを指定されたタイプに変更します。

<a id="api-uo-msg"></a>
### [UO.Msg](JA-API-UO-Msg)

[スピーチ＆チャット](JA-UO-Topic-speech-chat)

テキストをサーバーに出力します。

<a id="api-uo-opendoor"></a>
### [UO.OpenDoor](JA-API-UO-OpenDoor)

[移動](JA-UO-Topic-movement)

キャラクターのドアを開けるリクエストをサーバーに送信します。

<a id="api-uo-paralyzed"></a>
### [UO.Paralyzed](JA-API-UO-Paralyzed)

[キャラクター](JA-UO-Topic-character)

自分のキャラクターが現在麻痺（凍結）している場合は true を返し、それ以外の場合は false を返します。

<a id="api-uo-partyacceptinvite"></a>
### [UO.PartyAcceptInvite](JA-API-UO-PartyAcceptInvite)

[パーティー](JA-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partycanlootme"></a>
### [UO.PartyCanLootMe](JA-API-UO-PartyCanLootMe)

[パーティー](JA-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partydeclineinvite"></a>
### [UO.PartyDeclineInvite](JA-API-UO-PartyDeclineInvite)

[パーティー](JA-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partyleave"></a>
### [UO.PartyLeave](JA-API-UO-PartyLeave)

[パーティー](JA-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-picking"></a>
### [UO.Picking](JA-API-UO-Picking)

[アイテム](JA-UO-Topic-items)

クライアントのカーソルが選択された項目を保持している場合は 1 を返し、それ以外の場合は 0 を返します。これは転送操作の状態であり、ターゲットの状態ではありません。

<a id="api-uo-playwav"></a>
### [UO.PlayWav](JA-API-UO-PlayWav)

[Sound & Visual Environment](JA-UO-Topic-sound-visual-environment)

WAV ファイルを非同期的に再生します。

<a id="api-uo-predictedx"></a>
### [UO.PredictedX](JA-API-UO-PredictedX)

[移動](JA-UO-Topic-movement)

現在のモーション パスに基づいて、文字の予測された X 座標を返します。

<a id="api-uo-predictedy"></a>
### [UO.PredictedY](JA-API-UO-PredictedY)

[移動](JA-UO-Topic-movement)

現在のモーション パスに基づいて、文字の予測された Y 座標を返します。

<a id="api-uo-predictedz"></a>
### [UO.PredictedZ](JA-API-UO-PredictedZ)

[移動](JA-UO-Topic-movement)

現在のモーション パスに基づいて、キャラクターの予測された Z 座標 (高さ) を返します。

<a id="api-uo-press"></a>
### [UO.Press](JA-API-UO-Press)

[マウスとキーボード](JA-UO-Topic-mouse-keyboard)

Windows 仮想キー コードを使用してキーストロークをエミュレートします。オプションのカウントと遅延では、繰り返しの回数と各押し後の遅延を指定します: デフォルトでは 1 および 105 ミリ秒です。 Press は KeyPress の別名です。入力はアクティブな OS ウィンドウによって受信されます。コマンド自体はクライアントをアクティブ化しません。

<a id="api-uo-proxyip"></a>
### [UO.ProxyIP](JA-API-UO-ProxyIP)

[プロキシ](JA-UO-Topic-proxy)

Reports proxy state only. It deliberately does **not** return the game-server IP as a fake proxy address.

<a id="api-uo-proxyport"></a>
### [UO.ProxyPort](JA-API-UO-ProxyPort)

[プロキシ](JA-UO-Topic-proxy)

Reports proxy state only and does not mirror the game-server port.

<a id="api-uo-questrequest"></a>
### [UO.QuestRequest](JA-API-UO-QuestRequest)

[クエストと美徳](JA-UO-Topic-quests-virtues)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-random"></a>
### [UO.Random](JA-API-UO-Random)

[ファイル / JSON / データ](JA-UO-Topic-files-json-data)

0..maxnumber の範囲のランダムな整数を返します。

<a id="api-uo-rename"></a>
### [UO.Rename](JA-API-UO-Rename)

[キャラクターと生物](JA-UO-Topic-mobiles)

キャラクター mobile を newName に名前変更するリクエストを送信します。サーバーは名前の変更が許可されるかどうかを決定します。コマンドは何も返しません。

<a id="api-uo-renamemobile"></a>
### [UO.RenameMobile](JA-API-UO-RenameMobile)

[キャラクターと生物](JA-UO-Topic-mobiles)

指定されたモバイルの名前を変更するリクエストをサーバーに送信します。

<a id="api-uo-requeststats"></a>
### [UO.RequestStats](JA-API-UO-RequestStats)

[キャラクター](JA-UO-Topic-character)

指定されたモバイルのサーバーにステータス要求パケットを送信します。

<a id="api-uo-resend"></a>
### [UO.Resend](JA-API-UO-Resend)

[クライアントと接続](JA-UO-Topic-client-connection)

少なくともキャラクターの正確な座標を更新し、多くのシャードでは周囲のオブジェクトも更新します。

<a id="api-uo-salute"></a>
### [UO.Salute](JA-API-UO-Salute)

[スピーチ＆チャット](JA-UO-Topic-speech-chat)

キャラクターに花火のアニメーション（エモーション）を実行します。

<a id="api-uo-scanint"></a>
### [UO.ScanInt](JA-API-UO-ScanInt)

[変換と互換性](JA-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-set"></a>
### [UO.Set](JA-API-UO-Set)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

この実装では、find distance (検索距離)、grablay (ミリ秒単位のキャリー遅延)、equipfordress (Dress での装備モード) の 3 つの名前付き設定のみが変更されます。名前は大文字と小文字を区別せずに比較されます。数値オーバーロードと文字列オーバーロードは同じパスを使用します。文字列は 0x/0X をサポートし、無効な数値は 0 になります。不明な名前は設定を変更せず、エラーも引き起こしません。これは、すべての 310 ランタイム値の汎用セッターではありません。

<a id="api-uo-setarextparams"></a>
### [UO.SetARExtParams](JA-API-UO-SetARExtParams)

[キャラクター](JA-UO-Topic-character)

The values are no longer stored as inert runtime-only strings. C# passes them into the actual ClassicUO reconnect selection pipeline:

<a id="api-uo-setarm"></a>
### [UO.SetArm](JA-API-UO-SetArm)

[キャラクター](JA-UO-Topic-character)

キャラクターに装備されている武器をセット名Nameで記憶します。

<a id="api-uo-setautobuydelay"></a>
### [UO.SetAutoBuyDelay](JA-API-UO-SetAutoBuyDelay)

[ショップ＆ベンダー](JA-UO-Topic-shops-vendors)

AutoBuy / AutoBuyEx によってトリガーされる自動購入間の遅延 (ミリ秒単位) を設定します。

<a id="api-uo-setautoselldelay"></a>
### [UO.SetAutoSellDelay](JA-API-UO-SetAutoSellDelay)

[ショップ＆ベンダー](JA-UO-Topic-shops-vendors)

AutoSell によってトリガーされる自動販売間の遅延 (ミリ秒単位) を設定します。

<a id="api-uo-setbadlocation"></a>
### [UO.SetBadLocation](JA-API-UO-SetBadLocation)

[検索](JA-UO-Topic-search)

地図タイルを経路探索システムの通行不能としてマークします。

<a id="api-uo-setcatchbag"></a>
### [UO.SetCatchBag](JA-API-UO-SetCatchBag)

[コンテナ](JA-UO-Topic-containers)

コンテナを「キャッチバッグ」として指定します。キャラクターが受け取ったすべてのアイテム（戦利品、交換品など）は、自動的にこのコンテナに移動されます。

<a id="api-uo-setdefault"></a>
### [UO.SetDefault](JA-API-UO-SetDefault)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

このコマンドは、標準 Runbook にデフォルトのルーンを設定するために使用されます。

<a id="api-uo-seteasyuo"></a>
### [UO.SetEasyUO](JA-API-UO-SetEasyUO)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

値を EasyUO 一般レジストリに書き込みます (Windows のみ)。

<a id="api-uo-setevent"></a>
### [UO.SetEvent](JA-API-UO-SetEvent)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

Registers or removes a legacy C# event handler. Registration captures the current state and does **not** execute the handler immediately. Supported live events are `SeeNewPlayer`, `Death`, `ChangeHitPoints`, `ChangeMana`, and `ChangeStamina`; they are evaluated while the script yields through `UO.Wait`. `repeat=false/0` is one-shot and is automatically disabled after the first matching transition; `repeat=true/1` remains armed. For historical compatibility, a non-numeric third argument such as `'exec OnChange'` is treated as the handler name and enables repeating mode.

<a id="api-uo-seteventproc"></a>
### [UO.SetEventProc](JA-API-UO-SetEventProc)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

Registers a repeating handler through the same live-state event engine as `UO.SetEvent`. `Procname=''` unregisters the event. Registration does not execute the handler immediately; the handler is evaluated on subsequent `UO.Wait` yields when the documented event transition occurs.

<a id="api-uo-setrec"></a>
### [UO.SetRec](JA-API-UO-SetRec)

[録音/再生](JA-UO-Topic-record-playback)

`UO.SetRec()` is the one-shot recorder. It clears the previous recording, arms capture, then lets the next compatible legacy `UO.*` command execute normally while storing the command name together with its typed arguments. The recorder disarms immediately after that one capture; `UO.UseRec()` replays the saved action.

<a id="api-uo-setseason"></a>
### [UO.SetSeason](JA-API-UO-SetSeason)

[Sound & Visual Environment](JA-UO-Topic-sound-visual-environment)

season_num に従って季節を設定します。 0 - デフォルト (現在) 1 - 春 2 - 夏 3 - 秋 4 - 冬 5 - 荒廃 (干ばつ)

<a id="api-uo-setshowz"></a>
### [UO.SetShowZ](JA-API-UO-SetShowZ)

[Client UI](JA-UO-Topic-client-ui)

ローカルフラグshowZ(0/1)を保存します。このフラグはレンダリングとは関係ありません。コマンド自体には高さの表示が含まれていません。アクティブ スイッチ UI として説明しないでください。

<a id="api-uo-setsilentmode"></a>
### [UO.SetSilentMode](JA-API-UO-SetSilentMode)

[Client UI](JA-UO-Topic-client-ui)

Controls automatic diagnostic output to the Info Window. When silent mode is disabled (`false`), Gump description/query helpers may both return their data and mirror the lines into the Info Window. When silent mode is enabled (`true`), those helpers return data without automatic Info Window output.

<a id="api-uo-setstatlockstate"></a>
### [UO.SetStatLockState](JA-API-UO-SetStatLockState)

[キャラクター](JA-UO-Topic-character)

キャラクターの特性のロック状態を変更するリクエストをサーバーに送信します。

<a id="api-uo-setstatstate"></a>
### [UO.SetStatState](JA-API-UO-SetStatState)

[キャラクター](JA-UO-Topic-character)

SetStatLockState の別名。

<a id="api-uo-shardname"></a>
### [UO.ShardName](JA-API-UO-ShardName)

[クライアントと接続](JA-UO-Topic-client-connection)

キャラクターが現在接続している (または最後に接続していた) シャードの名前を返します。

<a id="api-uo-shutdownwindows"></a>
### [UO.ShutdownWindows](JA-API-UO-ShutdownWindows)

[変換と互換性](JA-UO-Topic-conversion-compatibility)

ClassicUO での実行が明示的に禁止されている登録済み互換名: NativeSubrutineException がスローされます。 Windows がシャットダウンしません。稼働中のシステムのシャットダウン コマンドとしては使用しないでください。

<a id="api-uo-snap"></a>
### [UO.Snap](JA-API-UO-Snap)

[Client UI](JA-UO-Topic-client-ui)

TakeScreenshot 経由でクライアントのスナップショットを保存します。引数がない場合、標準名、quality=100 および includeUi=1 が選択されます。品質は1–100に制限されます。 includeUi はインターフェースが有効かどうかを決定します。クライアントの保存操作の結果を返します。

<a id="api-uo-snoop"></a>
### [UO.Snoop](JA-API-UO-Snoop)

[スキル](JA-UO-Topic-skills)

オブジェクトと同様の空のコンテナを開きます。パラメータが指定されていない場合は十字線で表示されます。

<a id="api-uo-sound"></a>
### [UO.Sound](JA-API-UO-Sound)

[Sound & Visual Environment](JA-UO-Topic-sound-visual-environment)

sndnumberに応じてゲームサウンドを再生します。

<a id="api-uo-stealthcnt"></a>
### [UO.StealthCnt](JA-API-UO-StealthCnt)

[スキル](JA-UO-Topic-skills)

キャラクターがステルス モードで歩いた歩数を返します。

<a id="api-uo-stealthinfo"></a>
### [UO.ClientInfo](JA-API-UO-ClientInfo)

[診断と内観](JA-UO-Topic-diagnostics-introspection)

Returns information about the actual product version and embedded ClassicUO / BadNewbie / C# IDE runtime as `[productName, productVersion, clientPath]`. The version is sourced from the current C# IDE product version instead of the old hard-coded compatibility value `1.0`.

<a id="api-uo-Convert.ToString"></a>
### UO.Str

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-ticksanim"></a>
### [UO.TicksAnim](JA-API-UO-TicksAnim)

[Sound & Visual Environment](JA-UO-Topic-sound-visual-environment)

保存されているラベル Timer を 10 分の 1 秒単位で返します。この実装では、特にテスト Move() が成功したときに更新されます。これは別個のアニメーション フレーム カウンターではありません。

<a id="api-uo-ticksuse"></a>
### [UO.TicksUse](JA-API-UO-TicksUse)

[アイテム](JA-UO-Topic-items)

オブジェクトを適用するために保存されているラベル UO.Timer を返します。単位は10分の1秒です。

<a id="api-uo-togglefly"></a>
### [UO.ToggleFly](JA-API-UO-ToggleFly)

[キャラクター](JA-UO-Topic-character)

Gargoyle キャラクターの飛行モードを切り替えます。

<a id="api-uo-unsetarm"></a>
### [UO.UnsetArm](JA-API-UO-UnsetArm)

[キャラクター](JA-UO-Topic-character)

保存されている武器セット Name をメモリから削除します。

<a id="api-uo-unsetcatchbag"></a>
### [UO.UnsetCatchBag](JA-API-UO-UnsetCatchBag)

[コンテナ](JA-UO-Topic-containers)

現在の「キャッチバッグ」をリセットします。

<a id="api-uo-usefromground"></a>
### [UO.UseFromGround](JA-API-UO-UseFromGround)

[アイテム](JA-UO-Topic-items)

地面上で指定されたタイプと色のオブジェクトを探し、それを使用します (double-クリック)。

<a id="api-uo-useotherpaperdollscroll"></a>
### [UO.UseOtherPaperdollScroll](JA-API-UO-UseOtherPaperdollScroll)

[キャラクター](JA-UO-Topic-character)

指定されたモバイルのキャラクター ステータス スクロール (ペーパードール ウィンドウからのキャラクター ステータス) を開きます。

<a id="api-uo-useproxy"></a>
### [UO.UseProxy](JA-API-UO-UseProxy)

[プロキシ](JA-UO-Topic-proxy)

Compatibility query for proxy mode. The current ClassicUO/C# embedded runtime does not expose a separate proxy transport, so this returns `0` rather than pretending the normal game connection is a proxy.

<a id="api-uo-userec"></a>
### [UO.UseRec](JA-API-UO-UseRec)

[録音/再生](JA-UO-Topic-record-playback)

Replays the command and typed arguments stored by the `UO.SetRec()` recorder through the same legacy compatibility dispatcher. Replay does not consume the recording, so the same action can be executed repeatedly. If no valid recording exists, `UO.UseRec()` performs no action and reports the missing recording in a connected client.

<a id="api-uo-useselfpaperdollscroll"></a>
### [UO.UseSelfPaperdollScroll](JA-API-UO-UseSelfPaperdollScroll)

[キャラクター](JA-UO-Topic-character)

現在のキャラクターのキャラクター ステータス スクローラーを (ペーパードール ウィンドウから) 開きます。

<a id="api-uo-usevirtue"></a>
### [UO.UseVirtue](JA-API-UO-UseVirtue)

[クエストと美徳](JA-UO-Topic-quests-virtues)

指定された美徳を活性化します。

<a id="api-uo-version"></a>
### [UO.Version](JA-API-UO-Version)

[診断と内観](JA-UO-Topic-diagnostics-introspection)

Prints the real C# product version from the active ClassicUO / BadNewbie / C# IDE client. The value is sourced from the live product-version bridge and is not a hard-coded compatibility placeholder.
