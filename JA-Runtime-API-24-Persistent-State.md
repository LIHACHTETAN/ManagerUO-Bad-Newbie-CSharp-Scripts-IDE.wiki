[Українська](Runtime-API-24-Persistent-State) · [Русский](RU-Runtime-API-24-Persistent-State) · [English](EN-Runtime-API-24-Persistent-State) · [Deutsch](DE-Runtime-API-24-Persistent-State) · [Français](FR-Runtime-API-24-Persistent-State) · [Italiano](IT-Runtime-API-24-Persistent-State) · [Español](ES-Runtime-API-24-Persistent-State) · [繁體中文](ZH-TW-Runtime-API-24-Persistent-State) · [日本語](JA-Runtime-API-24-Persistent-State) · [한국어](KO-Runtime-API-24-Persistent-State)

# ランタイム API — 永続状態

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-adddir"></a>
### [UO.AddDir](JA-UO-Topic-movement#uo-adddir)

[移動](JA-UO-Topic-movement)

渡された値を、現在のランタイムの同じ名前の互換性リストに追加します。要素は |; によってシリアル化されます。これはローカル リストへの変更であり、独立したゲーム アクションではありません。

<a id="api-uo-addfigure"></a>
### [UO.AddFigure](JA-UO-Topic-client-ui#uo-addfigure)

[Client UI](JA-UO-Topic-client-ui)

Creates a persistent client-side overlay entry used by the actual ClassicUO `WorldMapGump`. The map renders line, ellipse, rectangle, direction-arrow and text figure kinds. World-coordinate figures follow the current map transform/zoom; screen-coordinate figures are relative to the map gump. The returned ID is used by `UpdateFigure` and `RemoveFigure`.

<a id="api-uo-addgate"></a>
### [UO.AddGate](JA-UO-Topic-magic#uo-addgate)

[魔法](JA-UO-Topic-magic)

このコマンドは、標準のオブジェクト Runbook にゲート チャージを追加するために使用されます。

<a id="api-uo-alarm"></a>
### [UO.Alarm](JA-UO-Topic-sound-visual-environment#uo-alarm)

[Sound & Visual Environment](JA-UO-Topic-sound-visual-environment)

「Alarm」という単語をローカルの ClassicUO syslog に出力します。スクリプト内の条件の発生に関するメモとして使用します。

<a id="api-uo-alwaysrun"></a>
### [UO.AlwaysRun](JA-UO-Topic-movement#uo-alwaysrun)

[移動](JA-UO-Topic-movement)

[常に実行する] クライアント オプションのチェックボックスの状態を変更します (クライアントがこのオプションをサポートしている場合)。

<a id="api-uo-apinameexists"></a>
### [UO.ApiNameExists](JA-UO-Topic-diagnostics-introspection#uo-apinameexists)

[診断と内観](JA-UO-Topic-diagnostics-introspection)

指定されたコマンド名が実行時に登録されている場合は 1 を返し、それ以外の場合は 0 を返します。引数の数を確認するには ApiSignatureExists を使用し、呼び出しのない値には ApiParameterExists を使用します。

<a id="api-uo-apiparameterexists"></a>
### [UO.ApiParameterExists](JA-UO-Topic-diagnostics-introspection#uo-apiparameterexists)

[診断と内観](JA-UO-Topic-diagnostics-introspection)

登録されたランタイム値または名前付きオブジェクトを確認します。 1 または 0 を返します。名前が空の場合は 0 になります。 UO が付いたオプションがチェックされます。しかも接頭辞なしで。

<a id="api-uo-apisignatureexists"></a>
### [UO.ApiSignatureExists](JA-UO-Topic-diagnostics-introspection#uo-apisignatureexists)

[診断と内観](JA-UO-Topic-diagnostics-introspection)

指定された数の引数を持つ指定された名前の登録がある場合、1 を返します。これは名前とアリティのチェックであり、値のタイプやゲーム オブジェクトの可用性を確認するものではありません。

<a id="api-uo-arm"></a>
### [UO.Arm](JA-UO-Topic-character#uo-arm)

[キャラクター](JA-UO-Topic-character)

すべての武器を取り外し、コマンド SetArm によって以前に記憶された my_name セットで武装します。

<a id="api-uo-autobuy"></a>
### [UO.AutoBuy](JA-UO-Topic-shops-vendors#uo-autobuy)

[ショップ＆ベンダー](JA-UO-Topic-shops-vendors)

ベンダーから購入するための自動フックをインストールします。

<a id="api-uo-autobuyex"></a>
### [UO.AutoBuyEx](JA-UO-Topic-shops-vendors#uo-autobuyex)

[ショップ＆ベンダー](JA-UO-Topic-shops-vendors)

AutoBuy の拡張バージョンで、価格と商品名によるフィルタリングが追加されました。

<a id="api-uo-autosell"></a>
### [UO.AutoSell](JA-UO-Topic-shops-vendors#uo-autosell)

[ショップ＆ベンダー](JA-UO-Topic-shops-vendors)

ベンダーに販売するための自動フックを設定します。

<a id="api-uo-bandageself"></a>
### [UO.BandageSelf](JA-UO-Topic-combat#uo-bandageself)

[戦闘](JA-UO-Topic-combat)

現在のキャラクターに包帯を使用しようとします。

<a id="api-uo-booksetheader"></a>
### [UO.BookSetHeader](JA-UO-Topic-books#uo-booksetheader)

[書籍](JA-UO-Topic-books)

Finds the currently open `ModernBookGump`, verifies that it is editable, updates the visible title/author controls and sends `Send_BookHeaderChanged` (or the old-protocol header packet when required by the client version).

<a id="api-uo-bow"></a>
### [UO.Bow](JA-UO-Topic-speech-chat#uo-bow)

[スピーチ＆チャット](JA-UO-Topic-speech-chat)

「お辞儀」ジェスチャを実行します - キャラクターがお辞儀をします。

<a id="api-uo-boxhack"></a>
### [UO.BoxHack](JA-UO-Topic-conversion-compatibility#uo-boxhack)

[変換と互換性](JA-UO-Topic-conversion-compatibility)

別のネイティブ クライアントを修正するための古いコマンド。 ClassicUO では、そのようなパッチは必要ないというメッセージのみが出力されます。動き、音声、コンテナは変更されません。

<a id="api-uo-buy"></a>
### [UO.Buy](JA-UO-Topic-shops-vendors#uo-buy)

[ショップ＆ベンダー](JA-UO-Topic-shops-vendors)

ベンダーの名前に、injection.ini ファイルの購入キーワード (通常は buy) を追加し、このフレーズを発音します。その後、ベンダーが表示する購入メニューのリストに従って物を購入します。

<a id="api-uo-canchangename"></a>
### [UO.CanChangeName](JA-UO-Topic-mobiles#uo-canchangename)

[キャラクターと生物](JA-UO-Topic-mobiles)

指定されたキャラクターの名前を変更する機能へのポインターを返します。

<a id="api-uo-checklag"></a>
### [UO.CheckLag](JA-UO-Topic-client-connection#uo-checklag)

[クライアントと接続](JA-UO-Topic-client-connection)

Sends a tokenized 0x73 ping packet and waits for the matching server echo up to timeoutMS. It does not substitute IsOnline() for a network round trip.

<a id="api-uo-checklos"></a>
### [UO.CheckLOS](JA-UO-Topic-world-geometry#uo-checklos)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

肯定的な結果を得るには、終点に到達する必要があります。トラバース制限を超えたり、無効な座標を指定した場合は、成功とみなされません。

<a id="api-uo-circletrans"></a>
### [UO.CircleTrans](JA-UO-Topic-client-ui#uo-circletrans)

[Client UI](JA-UO-Topic-client-ui)

透明サークルクライアントオプションのチェックボックスの状態を変更します。

<a id="api-uo-clearfigures"></a>
### [UO.ClearFigures](JA-UO-Topic-client-ui#uo-clearfigures)

[Client UI](JA-UO-Topic-client-ui)

Clears every client-side map figure created through the C# `AddFigure` API. Normal World Map marker files/user markers are not affected.

<a id="api-uo-clearinfowindow"></a>
### [UO.ClearInfoWindow](JA-UO-Topic-client-ui#uo-clearinfowindow)

[Client UI](JA-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-closeuo"></a>
### [UO.CloseUO](JA-UO-Topic-client-connection#uo-closeuo)

[クライアントと接続](JA-UO-Topic-client-connection)

Ultima Online クライアント ウィンドウを閉じます。

<a id="api-uo-concolor"></a>
### [UO.ConColor](JA-UO-Topic-client-ui#uo-concolor)

[Client UI](JA-UO-Topic-client-ui)

Injection がコンソールに書き込むテキストの色を変更します。

<a id="api-uo-connect"></a>
### [UO.Connect](JA-UO-Topic-client-connection#uo-connect)

[クライアントと接続](JA-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-consoleentryreply"></a>
### [UO.ConsoleEntryReply](JA-UO-Topic-menus-context-menus#uo-consoleentryreply)

[メニューとコンテキストメニュー](JA-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-consoleentryunicodereply"></a>
### [UO.ConsoleEntryUnicodeReply](JA-UO-Topic-menus-context-menus#uo-consoleentryunicodereply)

[メニューとコンテキストメニュー](JA-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-convertintegertoflags"></a>
### [UO.ConvertIntegerToFlags](JA-UO-Topic-world-geometry#uo-convertintegertoflags)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-disarm"></a>
### [UO.Disarm](JA-UO-Topic-character#uo-disarm)

[キャラクター](JA-UO-Topic-character)

両手（右手と左手）からアイテムをキャラクターのバックパックに取り出します。

<a id="api-uo-disconnect"></a>
### [UO.Disconnect](JA-UO-Topic-client-connection#uo-disconnect)

[クライアントと接続](JA-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-dismount"></a>
### [UO.Dismount](JA-UO-Topic-character#uo-dismount)

[キャラクター](JA-UO-Topic-character)

馬から降りて、バックパックに「鞍」を入れます。これは馬に関連した物です。

<a id="api-uo-dist"></a>
### [UO.Dist](JA-UO-Topic-world-geometry#uo-dist)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

2 つの点 (X1、Y1) と (X2、Y2) の間の距離をタイル単位で返します。

<a id="api-uo-drag"></a>
### [UO.Drag](JA-UO-Topic-items#uo-drag)

[アイテム](JA-UO-Topic-items)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dump"></a>
### [UO.Dump](JA-UO-Topic-diagnostics-introspection#uo-dump)

[診断と内観](JA-UO-Topic-diagnostics-introspection)

世界中で知られているすべてのことをログ ファイルに書き込み、主なパラメータを示します。

<a id="api-uo-dye"></a>
### [UO.Dye](JA-UO-Topic-items#uo-dye)

[アイテム](JA-UO-Topic-items)

互換性のために古いコマンドが維持されています。

<a id="api-uo-emoteaction"></a>
### [UO.EmoteAction](JA-UO-Topic-speech-chat#uo-emoteaction)

[スピーチ＆チャット](JA-UO-Topic-speech-chat)

アニメーション/アクションの文字列名を GameActions.EmoteAction に渡します。これは文字のアクションであり、通常のテキストをジャーナルに出力するものではありません。

<a id="api-uo-euo2id"></a>
### [UO.EUO2ID](JA-UO-Topic-conversion-compatibility#uo-euo2id)

[変換と互換性](JA-UO-Topic-conversion-compatibility)

文字エントリ EasyUO を数値識別子にデコードします。どちらのコマンドも DecodeEasyUoId を使用します。結果は int であり、16 進文字列ではありません。

<a id="api-uo-euo2inj"></a>
### [UO.EUO2Inj](JA-UO-Topic-conversion-compatibility#uo-euo2inj)

[変換と互換性](JA-UO-Topic-conversion-compatibility)

リテラル表記 serial EasyUO (基数 26、A=0) を 16 進文字列インジェクションに変換します。文字は大文字と小文字が区別されません。文字以外の文字はスキップされます。逆関数はInj2EUOです。

<a id="api-uo-exists"></a>
### [UO.Exists](JA-UO-Topic-items#uo-exists)

[アイテム](JA-UO-Topic-items)

ロードされたクライアント ワールドに serial が存在するかどうかを確認します: 1 - オブジェクトが見つかりました、0 - 見つかりません。文字列オーバーロードは、最初にオブジェクト名を解決します。クライアント世界から存在しないことは、サーバー上での削除を証明するものではありません。

<a id="api-uo-extendedinfo"></a>
### [UO.ExtendedInfo](JA-UO-Topic-diagnostics-introspection#uo-extendedinfo)

[診断と内観](JA-UO-Topic-diagnostics-introspection)

文字に関する拡張情報を TExtendedInfo エントリとして返します。

<a id="api-uo-fillinfowindow"></a>
### [UO.FillInfoWindow](JA-UO-Topic-client-ui#uo-fillinfowindow)

[Client UI](JA-UO-Topic-client-ui)

Writes to the Info Window through the client text-information route. It does not merely emit a normal in-game/system chat message.

<a id="api-uo-fillnewwindow"></a>
### [UO.FillNewWindow](JA-UO-Topic-client-ui#uo-fillnewwindow)

[Client UI](JA-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-filterspeech"></a>
### [UO.FilterSpeech](JA-UO-Topic-speech-chat#uo-filterspeech)

[スピーチ＆チャット](JA-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-filterweather"></a>
### [UO.FilterWeather](JA-UO-Topic-sound-visual-environment#uo-filterweather)

[Sound & Visual Environment](JA-UO-Topic-sound-visual-environment)

天気を変更する許可を有効または無効にします。

<a id="api-uo-fixtalk"></a>
### [UO.FixTalk](JA-UO-Topic-speech-chat#uo-fixtalk)

[スピーチ＆チャット](JA-UO-Topic-speech-chat)

別のネイティブ クライアントを修正するための古いコマンド。 ClassicUO では、そのようなパッチは必要ないというメッセージのみが出力されます。動き、音声、コンテナは変更されません。

<a id="api-uo-flying"></a>
### [UO.Flying](JA-UO-Topic-character#uo-flying)

[キャラクター](JA-UO-Topic-character)

現在のキャラクター/クライアントの状態またはランタイムの登録値を読み取ります。タイプは署名で指定されます。書き込むには、適切な Set メソッドが登録されている場合はそれを使用します。

<a id="api-uo-fontcolor"></a>
### [UO.FontColor](JA-UO-Topic-client-ui#uo-fontcolor)

[Client UI](JA-UO-Topic-client-ui)

キャラクターの音声の色を設定します。

<a id="api-uo-forget"></a>
### [UO.Forget](JA-UO-Topic-items#uo-forget)

[アイテム](JA-UO-Topic-items)

インジェクションメモリからオブジェクトを削除します。

<a id="api-uo-foundedparamid"></a>
### [UO.FoundedParamId](JA-UO-Topic-journal#uo-foundedparamid)

[Journal](JA-UO-Topic-journal)

Compatibility alias for the pattern-selection state used by journal searches. For `'first|second|third'`, matching `second` sets `FoundedParamId()` to `1`. It no longer exposes the internal ClassicUO journal text/message type.

<a id="api-uo-frozen"></a>
### [UO.Frozen](JA-UO-Topic-character#uo-frozen)

[キャラクター](JA-UO-Topic-character)

現在のキャラクター/クライアントの状態またはランタイムの登録値を読み取ります。タイプは署名で指定されます。書き込むには、適切な Set メソッドが登録されている場合はそれを使用します。

<a id="api-uo-funrunning"></a>
### [UO.FunRunning](JA-UO-Topic-scripts-runtime#uo-funrunning)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

プロシージャがマネージャー C# によって検出され、現在実行中の場合は 1 を返し、それ以外の場合は 0 を返します。引数はプロシージャの名前です。

<a id="api-uo-gameserveripstring"></a>
### [UO.GameServerIPString](JA-UO-Topic-client-connection#uo-gameserveripstring)

[クライアントと接続](JA-UO-Topic-client-connection)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getaltname"></a>
### [UO.GetAltName](JA-UO-Topic-items#uo-getaltname)

[アイテム](JA-UO-Topic-items)

ObjID を持つオブジェクトの「代替名」を返します。

<a id="api-uo-getautobuydelay"></a>
### [UO.GetAutoBuyDelay](JA-UO-Topic-shops-vendors#uo-getautobuydelay)

[ショップ＆ベンダー](JA-UO-Topic-shops-vendors)

AutoBuy または AutoBuyEx を介して各自動購入操作の後に適用される遅延 (ミリ秒単位) を返します。

<a id="api-uo-getautoselldelay"></a>
### [UO.GetAutoSellDelay](JA-UO-Topic-shops-vendors#uo-getautoselldelay)

[ショップ＆ベンダー](JA-UO-Topic-shops-vendors)

AutoSell を介して各自動販売操作の後に適用される遅延 (ミリ秒単位) を返します。

<a id="api-uo-getbuffbarinfo"></a>
### [UO.GetBuffBarInfo](JA-UO-Topic-buffs-effects#uo-getbuffbarinfo)

[バフと効果](JA-UO-Topic-buffs-effects)

キャラクターのアクティブなバフとデバフのリストを返します。

<a id="api-uo-getcliloc"></a>
### [UO.GetCliloc](JA-UO-Topic-localization#uo-getcliloc)

[ローカリゼーション](JA-UO-Topic-localization)

ObjID を既製の文字列として持つオブジェクトのツールチップのテキストを返します。

<a id="api-uo-getclilocbyid"></a>
### [UO.GetClilocByID](JA-UO-Topic-localization#uo-getclilocbyid)

[ローカリゼーション](JA-UO-Topic-localization)

指定された ClilocID でローカライズされた cliloc 文字列を返します。

<a id="api-uo-getcolor"></a>
### [UO.GetColor](JA-UO-Topic-items#uo-getcolor)

[アイテム](JA-UO-Topic-items)

ObjID を持つオブジェクトの色 (hue) を返します。

<a id="api-uo-getcontent"></a>
### [UO.GetContent](JA-UO-Topic-containers#uo-getcontent)

[コンテナ](JA-UO-Topic-containers)

ID を含むコンテナの内容を TContentItemData エントリの配列として返します。

<a id="api-uo-getdex"></a>
### [UO.GetDex](JA-UO-Topic-character#uo-getdex)

[キャラクター](JA-UO-Topic-character)

Reads Dexterity from `PlayerMobile`. `UO.GetDex()` is equivalent to reading the active player's value. `UO.GetDex(self)` reads the same value.

<a id="api-uo-getdir"></a>
### [UO.GetDir](JA-UO-Topic-movement#uo-getdir)

[移動](JA-UO-Topic-movement)

オブジェクトパラメータ (デフォルトではプレイヤーキャラクター) - 0 から 7 までの方向を返します。

<a id="api-uo-geteasyuo"></a>
### [UO.GetEasyUO](JA-UO-Topic-profiles-configuration#uo-geteasyuo)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

EasyUO グローバル変数の値をインデックス num で返します。

<a id="api-uo-getflags"></a>
### [UO.GetFlags](JA-UO-Topic-items#uo-getflags)

[アイテム](JA-UO-Topic-items)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getflying"></a>
### [UO.GetFlying](JA-UO-Topic-character-Part-2#uo-getflying)

[キャラクター](JA-UO-Topic-character)

現在のキャラクター/クライアントの状態またはランタイムの登録値を読み取ります。タイプは署名で指定されます。書き込むには、適切な Set メソッドが登録されている場合はそれを使用します。

<a id="api-uo-getfrozen"></a>
### [UO.GetFrozen](JA-UO-Topic-character-Part-2#uo-getfrozen)

[キャラクター](JA-UO-Topic-character)

現在のキャラクター/クライアントの状態またはランタイムの登録値を読み取ります。タイプは署名で指定されます。書き込むには、適切な Set メソッドが登録されている場合はそれを使用します。

<a id="api-uo-getgraphic"></a>
### [UO.GetGraphic](JA-UO-Topic-items#uo-getgraphic)

[アイテム](JA-UO-Topic-items)

オブジェクトパラメータ (デフォルトではプレイヤーキャラクター) - オブジェクトタイプを返します。

<a id="api-uo-getinfo"></a>
### [UO.GetInfo](JA-UO-Topic-diagnostics-introspection#uo-getinfo)

[診断と内観](JA-UO-Topic-diagnostics-introspection)

現在の実装では、正確な文字列「character」を受け取り、その文字の名前を返します。その他の値の場合は、文字列「UNKNOWN」を返します。これは、Info ウィンドウ コマンドでも、汎用の任意のプロパティ クエリでもありません。

<a id="api-uo-getint"></a>
### [UO.GetInt](JA-UO-Topic-character-Part-2#uo-getint)

[キャラクター](JA-UO-Topic-character)

Reads Intelligence from `PlayerMobile`. `UO.GetInt()` is equivalent to reading the active player's value. `UO.GetInt(self)` reads the same value.

<a id="api-uo-getlocked"></a>
### [UO.GetLocked](JA-UO-Topic-items#uo-getlocked)

[アイテム](JA-UO-Topic-items)

ロードされたキャラクターの麻痺フラグを読み取ります: 1 - IsParalyzed が設定されており、それ以外の場合は 0 です。チェストやドアのロックはチェックしません。

<a id="api-uo-getmapcell"></a>
### [UO.GetMapCell](JA-UO-Topic-world-geometry#uo-getmapcell)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-getmobile"></a>
### [UO.GetMobile](JA-UO-Topic-mobiles#uo-getmobile)

[キャラクターと生物](JA-UO-Topic-mobiles)

ID からのモバイルに関する詳細データを TMobileData レコードとして返します。

<a id="api-uo-getmobiles"></a>
### [UO.GetMobiles](JA-UO-Topic-mobiles#uo-getmobiles)

[キャラクターと生物](JA-UO-Topic-mobiles)

ロードされた World.Mobile のみを列挙します。通常のItemオブジェクトは除外されます。オプションのフィルターと最も近い順序は、共有検索コアによって適用されます。

<a id="api-uo-getname"></a>
### [UO.GetName](JA-UO-Topic-items#uo-getname)

[アイテム](JA-UO-Topic-items)

ObjID を持つオブジェクトの名前を返します。

<a id="api-uo-getparalisa"></a>
### [UO.GetParalisa](JA-UO-Topic-character-Part-2#uo-getparalisa)

[キャラクター](JA-UO-Topic-character)

現在のキャラクター/クライアントの状態またはランタイムの登録値を読み取ります。タイプは署名で指定されます。書き込むには、適切な Set メソッドが登録されている場合はそれを使用します。

<a id="api-uo-getparalysed"></a>
### [UO.GetParalysed](JA-UO-Topic-character-Part-2#uo-getparalysed)

[キャラクター](JA-UO-Topic-character)

現在のキャラクター/クライアントの状態またはランタイムの登録値を読み取ります。タイプは署名で指定されます。書き込むには、適切な Set メソッドが登録されている場合はそれを使用します。

<a id="api-uo-getparalyzed"></a>
### [UO.GetParalyzed](JA-UO-Topic-character-Part-2#uo-getparalyzed)

[キャラクター](JA-UO-Topic-character)

現在のキャラクター/クライアントの状態またはランタイムの登録値を読み取ります。タイプは署名で指定されます。書き込むには、適切な Set メソッドが登録されている場合はそれを使用します。

<a id="api-uo-getparent"></a>
### [UO.GetParent](JA-UO-Topic-containers#uo-getparent)

[コンテナ](JA-UO-Topic-containers)

ObjID を持つオブジェクトの親コンテナの ID を返します。

<a id="api-uo-getprice"></a>
### [UO.GetPrice](JA-UO-Topic-shops-vendors#uo-getprice)

[ショップ＆ベンダー](JA-UO-Topic-shops-vendors)

ObjID を持つオブジェクトの価格を返します。

<a id="api-uo-getquantity"></a>
### [UO.GetQuantity](JA-UO-Topic-items#uo-getquantity)

[アイテム](JA-UO-Topic-items)

ObjID を持つオブジェクトのスタック サイズ (カウント) を返します。

<a id="api-uo-getquestarrow"></a>
### [UO.GetQuestArrow](JA-UO-Topic-quests-virtues#uo-getquestarrow)

[クエストと美徳](JA-UO-Topic-quests-virtues)

Returns the quest-arrow state directly as [exists, x, y]. This is the C# adaptation of the historical Pascal var/out point.

<a id="api-uo-getresist"></a>
### [UO.GetResist](JA-UO-Topic-character-Part-2#uo-getresist)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getrun"></a>
### [UO.GetRun](JA-UO-Topic-movement#uo-getrun)

[移動](JA-UO-Topic-movement)

オブジェクト (デフォルトではプレイヤー キャラクター) のパラメーター (オブジェクトが実行されているかどうか) を返します。

<a id="api-uo-getstatlockstate"></a>
### [UO.GetStatLockState](JA-UO-Topic-character-Part-3#uo-getstatlockstate)

[キャラクター](JA-UO-Topic-character)

指定された特性のロック状態を返します。

<a id="api-uo-getstr"></a>
### [UO.GetStr](JA-UO-Topic-character-Part-3#uo-getstr)

[キャラクター](JA-UO-Topic-character)

Reads Strength from `PlayerMobile`. `UO.GetStr()` is equivalent to reading the active player's value. `UO.GetStr(self)` reads the same value.

<a id="api-uo-getsurfacez"></a>
### [UO.GetSurfaceZ](JA-UO-Topic-world-geometry#uo-getsurfacez)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

指定されたマップ ポイントにおけるランドスケープ タイルの平均表面高さ (Z) を返します。

<a id="api-uo-gettitle"></a>
### [UO.GetTitle](JA-UO-Topic-character-Part-3#uo-gettitle)

[キャラクター](JA-UO-Topic-character)

指定された ObjID を持つオブジェクトまたはモバイルのタイトル (サフィックス) を返します。

<a id="api-uo-gettooltip"></a>
### [UO.GetTooltip](JA-UO-Topic-items#uo-gettooltip)

[アイテム](JA-UO-Topic-items)

Reads the current Object Property List. If the OPL is not cached yet, C# requests it from the shard and waits up to approximately **200 ms**, polling without blocking the ClassicUO UI thread. If data arrives, the object name and property text are combined into one string.

<a id="api-uo-gettooltiprec"></a>
### [UO.GetTooltipRec](JA-UO-Topic-items#uo-gettooltiprec)

[アイテム](JA-UO-Topic-items)

If structured OPL data is not cached, requests it and waits up to approximately **120 ms** without blocking the UI thread.

<a id="api-uo-getusercodepage"></a>
### [UO.GetUserCodepage](JA-UO-Topic-localization#uo-getusercodepage)

[ローカリゼーション](JA-UO-Topic-localization)

現在の .NET ランタイムの CodePage Encoding.Default エンコーディングを返します。これはクライアントの言語切り替えや Windows ANSI エンコーディングの約束ではありません。 modern .NET は通常、UTF-8 (65001) を返します。

<a id="api-uo-getword"></a>
### [UO.GetWord](JA-UO-Topic-files-json-data#uo-getword)

[ファイル / JSON / データ](JA-UO-Topic-files-json-data)

文字列を単語に分割し、ゼロからのインデックスを持つ単語を返します。区切り文字を使用しない場合、空白文字が使用され、空の部分は削除されます。到達できないインデックスは空の文字列を返します。

<a id="api-uo-ground"></a>
### [UO.Ground](JA-UO-Topic-containers#uo-ground)

[コンテナ](JA-UO-Topic-containers)

アイテム処理および検索メソッドのターゲットまたは目的地として地面を示す特別な値を返します。

<a id="api-uo-help"></a>
### [UO.Help](JA-UO-Topic-diagnostics-introspection#uo-help)

[診断と内観](JA-UO-Topic-diagnostics-introspection)

UO.* の使用に関するヒントと、C# 設定の手動へのパスを出力します。これは簡単なヒントであり、インターネットからダウンロードするヘルプではありません。

<a id="api-uo-helprequest"></a>
### [UO.HelpRequest](JA-UO-Topic-client-ui#uo-helprequest)

[Client UI](JA-UO-Topic-client-ui)

ヘルプ ウィンドウを表示するリクエストをサーバーに送信します (ゲーム クライアントで「Help」ボタンを押すのと同様)。

<a id="api-uo-hex2int"></a>
### [UO.Hex2Int](JA-UO-Topic-conversion-compatibility#uo-hex2int)

[変換と互換性](JA-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-http-body"></a>
### [UO.HTTP_Body](JA-UO-Topic-http#uo-http_body)

[HTTP](JA-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-http-get"></a>
### [UO.HTTP_Get](JA-UO-Topic-http#uo-http_get)

[HTTP](JA-UO-Topic-http)

Performs an HTTP GET. The one-argument form returns/uses the registered text semantics; the LStream overload writes raw response bytes to a supported C# MemoryStream/File target.

<a id="api-uo-http-header"></a>
### [UO.HTTP_Header](JA-UO-Topic-http#uo-http_header)

[HTTP](JA-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-http-post"></a>
### [UO.HTTP_Post](JA-UO-Topic-http#uo-http_post)

[HTTP](JA-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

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

32 ビット serial を基数 26 (A=0) のリテラル表記に変換します。 Serial=0 は「A」になります。逆関数はEUO2Injです。

<a id="api-uo-inparty"></a>
### [UO.InParty](JA-UO-Topic-party#uo-inparty)

[パーティー](JA-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-int"></a>
### [UO.Int](JA-UO-Topic-character-Part-3#uo-int)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-int2hex"></a>
### [UO.Int2Hex](JA-UO-Topic-conversion-compatibility#uo-int2hex)

[変換と互換性](JA-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-invitetoparty"></a>
### [UO.InviteToParty](JA-UO-Topic-party#uo-invitetoparty)

[パーティー](JA-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-isfemale"></a>
### [UO.IsFemale](JA-UO-Topic-character-Part-3#uo-isfemale)

[キャラクター](JA-UO-Topic-character)

true 選択したキャラクターまたはクリーチャーに女性の性別フラグが設定されている場合。それ以外の場合は、false。

<a id="api-uo-isflying"></a>
### [UO.IsFlying](JA-UO-Topic-character-Part-3#uo-isflying)

[キャラクター](JA-UO-Topic-character)

現在のキャラクター/クライアントの状態またはランタイムの登録値を読み取ります。タイプは署名で指定されます。書き込むには、適切な Set メソッドが登録されている場合はそれを使用します。

<a id="api-uo-isfrozen"></a>
### [UO.IsFrozen](JA-UO-Topic-character-Part-3#uo-isfrozen)

[キャラクター](JA-UO-Topic-character)

現在のキャラクター/クライアントの状態またはランタイムの登録値を読み取ります。タイプは署名で指定されます。書き込むには、適切な Set メソッドが登録されている場合はそれを使用します。

<a id="api-uo-ishouse"></a>
### [UO.IsHouse](JA-UO-Topic-multis-houses#uo-ishouse)

[マルチ＆ハウス](JA-UO-Topic-multis-houses)

指定されたオブジェクトがマルチオブジェクト (家、船、またはその他のマルチタイル構造) の場合は true を返し、それ以外の場合は false を返します。

<a id="api-uo-ismovable"></a>
### [UO.IsMovable](JA-UO-Topic-items#uo-ismovable)

[アイテム](JA-UO-Topic-items)

指定されたオブジェクトが移動可能な場合は true を返し、そうでない場合は false を返します。

<a id="api-uo-isparalysed"></a>
### [UO.IsParalysed](JA-UO-Topic-character-Part-3#uo-isparalysed)

[キャラクター](JA-UO-Topic-character)

現在のキャラクター/クライアントの状態またはランタイムの登録値を読み取ります。タイプは署名で指定されます。書き込むには、適切な Set メソッドが登録されている場合はそれを使用します。

<a id="api-uo-isparalyzed"></a>
### [UO.IsParalyzed](JA-UO-Topic-character-Part-3#uo-isparalyzed)

[キャラクター](JA-UO-Topic-character)

true、選択したキャラクターまたはクリーチャーが麻痺（凍結）している場合。それ以外の場合は、false。

<a id="api-uo-isrunning"></a>
### [UO.IsRunning](JA-UO-Topic-movement#uo-isrunning)

[移動](JA-UO-Topic-movement)

true 選択したキャラクターまたはクリーチャーが現在実行中の場合。それ以外の場合は、false。

<a id="api-uo-isyellowhits"></a>
### [UO.IsYellowHits](JA-UO-Topic-character-Part-3#uo-isyellowhits)

[キャラクター](JA-UO-Topic-character)

指定されたモバイルに黄色のヘルスバー (無敵または特別なステータスを示す) がある場合は true を返し、それ以外の場合は false を返します。

<a id="api-uo-keypress"></a>
### [UO.KeyPress](JA-UO-Topic-mouse-keyboard#uo-keypress)

[マウスとキーボード](JA-UO-Topic-mouse-keyboard)

Windows 仮想キー コードを使用してキーストロークをエミュレートします。オプションのカウントと遅延では、繰り返しの回数と各押し後の遅延を指定します: デフォルトでは 1 および 105 ミリ秒です。 Press は KeyPress の別名です。入力はアクティブな OS ウィンドウによって受信されます。コマンド自体はクライアントをアクティブ化しません。

<a id="api-uo-launch"></a>
### [UO.Launch](JA-UO-Topic-scripts-runtime#uo-launch)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

パラメータパラメータを指定して外部プログラムのファイル名を実行します

<a id="api-uo-light"></a>
### [UO.Light](JA-UO-Topic-sound-visual-environment#uo-light)

[Sound & Visual Environment](JA-UO-Topic-sound-visual-environment)

ゲーム内の照明を変更します。

<a id="api-uo-lineid"></a>
### [UO.LineID](JA-UO-Topic-journal#uo-lineid)

[Journal](JA-UO-Topic-journal)

見つかった最後のログエントリからスピーカーのシリアル番号 (ID) を返します。

<a id="api-uo-lineindex"></a>
### [UO.LineIndex](JA-UO-Topic-journal#uo-lineindex)

[Journal](JA-UO-Topic-journal)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-linename"></a>
### [UO.LineName](JA-UO-Topic-journal#uo-linename)

[Journal](JA-UO-Topic-journal)

最後に見つかったログ エントリからスピーカー名を返します。

<a id="api-uo-losoptions"></a>
### [UO.LOSOptions](JA-UO-Topic-world-geometry-Part-2#uo-losoptions)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

`LOSOptions` is no longer a state-only setting. `UO.CheckLOS(...)` consumes the current value on every check. The C# implementation evaluates the currently loaded ClassicUO map, land, static, multi and world-item tile data. Walls and impassable tiles block LOS; RunUO mode also respects `NoShoot`; POL can opt into `NoShoot` and window-through behavior with the flags above.

<a id="api-uo-mfgi"></a>
### [UO.MFGI](JA-UO-Topic-search-Part-2#uo-mfgi)

[検索](JA-UO-Topic-search)

| を介して、見つかった serial の現在のリストを表示します。 0xXXXXXXXX の形式で。新しい検索は開始しません。

<a id="api-uo-mobilecanberenamed"></a>
### [UO.MobileCanBeRenamed](JA-UO-Topic-mobiles#uo-mobilecanberenamed)

[キャラクターと生物](JA-UO-Topic-mobiles)

指定されたモバイルの名前を変更できる場合 (ペットやフォロワーなど) は true を返し、それ以外の場合は false を返します。

<a id="api-uo-morph"></a>
### [UO.Morph](JA-UO-Topic-client-ui#uo-morph)

[Client UI](JA-UO-Topic-client-ui)

キャラクターのボディを指定されたタイプに変更します。

<a id="api-uo-msg"></a>
### [UO.Msg](JA-UO-Topic-speech-chat#uo-msg)

[スピーチ＆チャット](JA-UO-Topic-speech-chat)

テキストをサーバーに出力します。

<a id="api-uo-opendoor"></a>
### [UO.OpenDoor](JA-UO-Topic-movement-Part-2#uo-opendoor)

[移動](JA-UO-Topic-movement)

キャラクターのドアを開けるリクエストをサーバーに送信します。

<a id="api-uo-paralyzed"></a>
### [UO.Paralyzed](JA-UO-Topic-character-Part-4#uo-paralyzed)

[キャラクター](JA-UO-Topic-character)

自分のキャラクターが現在麻痺（凍結）している場合は true を返し、それ以外の場合は false を返します。

<a id="api-uo-partyacceptinvite"></a>
### [UO.PartyAcceptInvite](JA-UO-Topic-party#uo-partyacceptinvite)

[パーティー](JA-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partycanlootme"></a>
### [UO.PartyCanLootMe](JA-UO-Topic-party#uo-partycanlootme)

[パーティー](JA-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partydeclineinvite"></a>
### [UO.PartyDeclineInvite](JA-UO-Topic-party#uo-partydeclineinvite)

[パーティー](JA-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partyleave"></a>
### [UO.PartyLeave](JA-UO-Topic-party#uo-partyleave)

[パーティー](JA-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-picking"></a>
### [UO.Picking](JA-UO-Topic-items-Part-2#uo-picking)

[アイテム](JA-UO-Topic-items)

クライアントのカーソルが選択された項目を保持している場合は 1 を返し、それ以外の場合は 0 を返します。これは転送操作の状態であり、ターゲットの状態ではありません。

<a id="api-uo-playwav"></a>
### [UO.PlayWav](JA-UO-Topic-sound-visual-environment#uo-playwav)

[Sound & Visual Environment](JA-UO-Topic-sound-visual-environment)

WAV ファイルを非同期的に再生します。

<a id="api-uo-predictedx"></a>
### [UO.PredictedX](JA-UO-Topic-movement-Part-2#uo-predictedx)

[移動](JA-UO-Topic-movement)

現在のモーション パスに基づいて、文字の予測された X 座標を返します。

<a id="api-uo-predictedy"></a>
### [UO.PredictedY](JA-UO-Topic-movement-Part-2#uo-predictedy)

[移動](JA-UO-Topic-movement)

現在のモーション パスに基づいて、文字の予測された Y 座標を返します。

<a id="api-uo-predictedz"></a>
### [UO.PredictedZ](JA-UO-Topic-movement-Part-2#uo-predictedz)

[移動](JA-UO-Topic-movement)

現在のモーション パスに基づいて、キャラクターの予測された Z 座標 (高さ) を返します。

<a id="api-uo-press"></a>
### [UO.Press](JA-UO-Topic-mouse-keyboard#uo-press)

[マウスとキーボード](JA-UO-Topic-mouse-keyboard)

Windows 仮想キー コードを使用してキーストロークをエミュレートします。オプションのカウントと遅延では、繰り返しの回数と各押し後の遅延を指定します: デフォルトでは 1 および 105 ミリ秒です。 Press は KeyPress の別名です。入力はアクティブな OS ウィンドウによって受信されます。コマンド自体はクライアントをアクティブ化しません。

<a id="api-uo-proxyip"></a>
### [UO.ProxyIP](JA-UO-Topic-proxy#uo-proxyip)

[プロキシ](JA-UO-Topic-proxy)

Reports proxy state only. It deliberately does **not** return the game-server IP as a fake proxy address.

<a id="api-uo-proxyport"></a>
### [UO.ProxyPort](JA-UO-Topic-proxy#uo-proxyport)

[プロキシ](JA-UO-Topic-proxy)

Reports proxy state only and does not mirror the game-server port.

<a id="api-uo-questrequest"></a>
### [UO.QuestRequest](JA-UO-Topic-quests-virtues#uo-questrequest)

[クエストと美徳](JA-UO-Topic-quests-virtues)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-random"></a>
### [UO.Random](JA-UO-Topic-files-json-data#uo-random)

[ファイル / JSON / データ](JA-UO-Topic-files-json-data)

0..maxnumber の範囲のランダムな整数を返します。

<a id="api-uo-rename"></a>
### [UO.Rename](JA-UO-Topic-mobiles#uo-rename)

[キャラクターと生物](JA-UO-Topic-mobiles)

キャラクター mobile を newName に名前変更するリクエストを送信します。サーバーは名前の変更が許可されるかどうかを決定します。コマンドは何も返しません。

<a id="api-uo-renamemobile"></a>
### [UO.RenameMobile](JA-UO-Topic-mobiles#uo-renamemobile)

[キャラクターと生物](JA-UO-Topic-mobiles)

指定されたモバイルの名前を変更するリクエストをサーバーに送信します。

<a id="api-uo-requeststats"></a>
### [UO.RequestStats](JA-UO-Topic-character-Part-4#uo-requeststats)

[キャラクター](JA-UO-Topic-character)

指定されたモバイルのサーバーにステータス要求パケットを送信します。

<a id="api-uo-resend"></a>
### [UO.Resend](JA-UO-Topic-client-connection#uo-resend)

[クライアントと接続](JA-UO-Topic-client-connection)

少なくともキャラクターの正確な座標を更新し、多くのシャードでは周囲のオブジェクトも更新します。

<a id="api-uo-salute"></a>
### [UO.Salute](JA-UO-Topic-speech-chat#uo-salute)

[スピーチ＆チャット](JA-UO-Topic-speech-chat)

キャラクターに花火のアニメーション（エモーション）を実行します。

<a id="api-uo-scanint"></a>
### [UO.ScanInt](JA-UO-Topic-conversion-compatibility#uo-scanint)

[変換と互換性](JA-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-set"></a>
### [UO.Set](JA-UO-Topic-profiles-configuration#uo-set)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

この実装では、find distance (検索距離)、grablay (ミリ秒単位のキャリー遅延)、equipfordress (Dress での装備モード) の 3 つの名前付き設定のみが変更されます。名前は大文字と小文字を区別せずに比較されます。数値オーバーロードと文字列オーバーロードは同じパスを使用します。文字列は 0x/0X をサポートし、無効な数値は 0 になります。不明な名前は設定を変更せず、エラーも引き起こしません。これは、すべての 310 ランタイム値の汎用セッターではありません。

<a id="api-uo-setarextparams"></a>
### [UO.SetARExtParams](JA-UO-Topic-character-Part-4#uo-setarextparams)

[キャラクター](JA-UO-Topic-character)

The values are no longer stored as inert runtime-only strings. C# passes them into the actual ClassicUO reconnect selection pipeline:

<a id="api-uo-setarm"></a>
### [UO.SetArm](JA-UO-Topic-character-Part-4#uo-setarm)

[キャラクター](JA-UO-Topic-character)

キャラクターに装備されている武器をセット名Nameで記憶します。

<a id="api-uo-setautobuydelay"></a>
### [UO.SetAutoBuyDelay](JA-UO-Topic-shops-vendors#uo-setautobuydelay)

[ショップ＆ベンダー](JA-UO-Topic-shops-vendors)

AutoBuy / AutoBuyEx によってトリガーされる自動購入間の遅延 (ミリ秒単位) を設定します。

<a id="api-uo-setautoselldelay"></a>
### [UO.SetAutoSellDelay](JA-UO-Topic-shops-vendors#uo-setautoselldelay)

[ショップ＆ベンダー](JA-UO-Topic-shops-vendors)

AutoSell によってトリガーされる自動販売間の遅延 (ミリ秒単位) を設定します。

<a id="api-uo-setbadlocation"></a>
### [UO.SetBadLocation](JA-UO-Topic-search-Part-2#uo-setbadlocation)

[検索](JA-UO-Topic-search)

地図タイルを経路探索システムの通行不能としてマークします。

<a id="api-uo-setcatchbag"></a>
### [UO.SetCatchBag](JA-UO-Topic-containers#uo-setcatchbag)

[コンテナ](JA-UO-Topic-containers)

コンテナを「キャッチバッグ」として指定します。キャラクターが受け取ったすべてのアイテム（戦利品、交換品など）は、自動的にこのコンテナに移動されます。

<a id="api-uo-setdefault"></a>
### [UO.SetDefault](JA-UO-Topic-profiles-configuration#uo-setdefault)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

このコマンドは、標準 Runbook にデフォルトのルーンを設定するために使用されます。

<a id="api-uo-seteasyuo"></a>
### [UO.SetEasyUO](JA-UO-Topic-profiles-configuration#uo-seteasyuo)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

値を EasyUO 一般レジストリに書き込みます (Windows のみ)。

<a id="api-uo-setevent"></a>
### [UO.SetEvent](JA-UO-Topic-scripts-runtime#uo-setevent)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

Registers or removes a legacy C# event handler. Registration captures the current state and does **not** execute the handler immediately. Supported live events are `SeeNewPlayer`, `Death`, `ChangeHitPoints`, `ChangeMana`, and `ChangeStamina`; they are evaluated while the script yields through `UO.Wait`. `repeat=false/0` is one-shot and is automatically disabled after the first matching transition; `repeat=true/1` remains armed. For historical compatibility, a non-numeric third argument such as `'exec OnChange'` is treated as the handler name and enables repeating mode.

<a id="api-uo-seteventproc"></a>
### [UO.SetEventProc](JA-UO-Topic-scripts-runtime#uo-seteventproc)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

Registers a repeating handler through the same live-state event engine as `UO.SetEvent`. `Procname=''` unregisters the event. Registration does not execute the handler immediately; the handler is evaluated on subsequent `UO.Wait` yields when the documented event transition occurs.

<a id="api-uo-setrec"></a>
### [UO.SetRec](JA-UO-Topic-record-playback#uo-setrec)

[録音/再生](JA-UO-Topic-record-playback)

`UO.SetRec()` is the one-shot recorder. It clears the previous recording, arms capture, then lets the next compatible legacy `UO.*` command execute normally while storing the command name together with its typed arguments. The recorder disarms immediately after that one capture; `UO.UseRec()` replays the saved action.

<a id="api-uo-setseason"></a>
### [UO.SetSeason](JA-UO-Topic-sound-visual-environment#uo-setseason)

[Sound & Visual Environment](JA-UO-Topic-sound-visual-environment)

season_num に従って季節を設定します。 0 - デフォルト (現在) 1 - 春 2 - 夏 3 - 秋 4 - 冬 5 - 荒廃 (干ばつ)

<a id="api-uo-setshowz"></a>
### [UO.SetShowZ](JA-UO-Topic-client-ui#uo-setshowz)

[Client UI](JA-UO-Topic-client-ui)

ローカルフラグshowZ(0/1)を保存します。このフラグはレンダリングとは関係ありません。コマンド自体には高さの表示が含まれていません。アクティブ スイッチ UI として説明しないでください。

<a id="api-uo-setsilentmode"></a>
### [UO.SetSilentMode](JA-UO-Topic-client-ui#uo-setsilentmode)

[Client UI](JA-UO-Topic-client-ui)

Controls automatic diagnostic output to the Info Window. When silent mode is disabled (`false`), Gump description/query helpers may both return their data and mirror the lines into the Info Window. When silent mode is enabled (`true`), those helpers return data without automatic Info Window output.

<a id="api-uo-setstatlockstate"></a>
### [UO.SetStatLockState](JA-UO-Topic-character-Part-4#uo-setstatlockstate)

[キャラクター](JA-UO-Topic-character)

キャラクターの特性のロック状態を変更するリクエストをサーバーに送信します。

<a id="api-uo-setstatstate"></a>
### [UO.SetStatState](JA-UO-Topic-character-Part-4#uo-setstatstate)

[キャラクター](JA-UO-Topic-character)

SetStatLockState の別名。

<a id="api-uo-shardname"></a>
### [UO.ShardName](JA-UO-Topic-client-connection#uo-shardname)

[クライアントと接続](JA-UO-Topic-client-connection)

キャラクターが現在接続している (または最後に接続していた) シャードの名前を返します。

<a id="api-uo-shutdownwindows"></a>
### [UO.ShutdownWindows](JA-UO-Topic-conversion-compatibility#uo-shutdownwindows)

[変換と互換性](JA-UO-Topic-conversion-compatibility)

ClassicUO での実行が明示的に禁止されている登録済み互換名: NativeSubrutineException がスローされます。 Windows がシャットダウンしません。稼働中のシステムのシャットダウン コマンドとしては使用しないでください。

<a id="api-uo-snap"></a>
### [UO.Snap](JA-UO-Topic-client-ui#uo-snap)

[Client UI](JA-UO-Topic-client-ui)

TakeScreenshot 経由でクライアントのスナップショットを保存します。引数がない場合、標準名、quality=100 および includeUi=1 が選択されます。品質は1–100に制限されます。 includeUi はインターフェースが有効かどうかを決定します。クライアントの保存操作の結果を返します。

<a id="api-uo-snoop"></a>
### [UO.Snoop](JA-UO-Topic-skills#uo-snoop)

[スキル](JA-UO-Topic-skills)

オブジェクトと同様の空のコンテナを開きます。パラメータが指定されていない場合は十字線で表示されます。

<a id="api-uo-sound"></a>
### [UO.Sound](JA-UO-Topic-sound-visual-environment#uo-sound)

[Sound & Visual Environment](JA-UO-Topic-sound-visual-environment)

sndnumberに応じてゲームサウンドを再生します。

<a id="api-uo-stealthcnt"></a>
### [UO.StealthCnt](JA-UO-Topic-skills#uo-stealthcnt)

[スキル](JA-UO-Topic-skills)

キャラクターがステルス モードで歩いた歩数を返します。

<a id="api-uo-stealthinfo"></a>
### [UO.ClientInfo](JA-UO-Topic-diagnostics-introspection#uo-clientinfo)

[診断と内観](JA-UO-Topic-diagnostics-introspection)

Returns information about the actual product version and embedded ClassicUO / BadNewbie / C# IDE runtime as `[productName, productVersion, clientPath]`. The version is sourced from the current C# IDE product version instead of the old hard-coded compatibility value `1.0`.

<a id="api-uo-Convert.ToString"></a>
### UO.Str

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-ticksanim"></a>
### [UO.TicksAnim](JA-UO-Topic-sound-visual-environment#uo-ticksanim)

[Sound & Visual Environment](JA-UO-Topic-sound-visual-environment)

保存されているラベル Timer を 10 分の 1 秒単位で返します。この実装では、特にテスト Move() が成功したときに更新されます。これは別個のアニメーション フレーム カウンターではありません。

<a id="api-uo-ticksuse"></a>
### [UO.TicksUse](JA-UO-Topic-items-Part-2#uo-ticksuse)

[アイテム](JA-UO-Topic-items)

オブジェクトを適用するために保存されているラベル UO.Timer を返します。単位は10分の1秒です。

<a id="api-uo-togglefly"></a>
### [UO.ToggleFly](JA-UO-Topic-character-Part-4#uo-togglefly)

[キャラクター](JA-UO-Topic-character)

Gargoyle キャラクターの飛行モードを切り替えます。

<a id="api-uo-unsetarm"></a>
### [UO.UnsetArm](JA-UO-Topic-character-Part-5#uo-unsetarm)

[キャラクター](JA-UO-Topic-character)

保存されている武器セット Name をメモリから削除します。

<a id="api-uo-unsetcatchbag"></a>
### [UO.UnsetCatchBag](JA-UO-Topic-containers#uo-unsetcatchbag)

[コンテナ](JA-UO-Topic-containers)

現在の「キャッチバッグ」をリセットします。

<a id="api-uo-usefromground"></a>
### [UO.UseFromGround](JA-UO-Topic-items-Part-2#uo-usefromground)

[アイテム](JA-UO-Topic-items)

地面上で指定されたタイプと色のオブジェクトを探し、それを使用します (double-クリック)。

<a id="api-uo-useotherpaperdollscroll"></a>
### [UO.UseOtherPaperdollScroll](JA-UO-Topic-character-Part-5#uo-useotherpaperdollscroll)

[キャラクター](JA-UO-Topic-character)

指定されたモバイルのキャラクター ステータス スクロール (ペーパードール ウィンドウからのキャラクター ステータス) を開きます。

<a id="api-uo-useproxy"></a>
### [UO.UseProxy](JA-UO-Topic-proxy#uo-useproxy)

[プロキシ](JA-UO-Topic-proxy)

Compatibility query for proxy mode. The current ClassicUO/C# embedded runtime does not expose a separate proxy transport, so this returns `0` rather than pretending the normal game connection is a proxy.

<a id="api-uo-userec"></a>
### [UO.UseRec](JA-UO-Topic-record-playback#uo-userec)

[録音/再生](JA-UO-Topic-record-playback)

Replays the command and typed arguments stored by the `UO.SetRec()` recorder through the same legacy compatibility dispatcher. Replay does not consume the recording, so the same action can be executed repeatedly. If no valid recording exists, `UO.UseRec()` performs no action and reports the missing recording in a connected client.

<a id="api-uo-useselfpaperdollscroll"></a>
### [UO.UseSelfPaperdollScroll](JA-UO-Topic-character-Part-5#uo-useselfpaperdollscroll)

[キャラクター](JA-UO-Topic-character)

現在のキャラクターのキャラクター ステータス スクローラーを (ペーパードール ウィンドウから) 開きます。

<a id="api-uo-usevirtue"></a>
### [UO.UseVirtue](JA-UO-Topic-quests-virtues#uo-usevirtue)

[クエストと美徳](JA-UO-Topic-quests-virtues)

指定された美徳を活性化します。

<a id="api-uo-version"></a>
### [UO.Version](JA-UO-Topic-diagnostics-introspection#uo-version)

[診断と内観](JA-UO-Topic-diagnostics-introspection)

Prints the real C# product version from the active ClassicUO / BadNewbie / C# IDE client. The value is sourced from the live product-version bridge and is not a hard-coded compatibility placeholder.
