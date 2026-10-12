[Українська](Runtime-API-38-Character-Stats) · [Русский](RU-Runtime-API-38-Character-Stats) · [English](EN-Runtime-API-38-Character-Stats) · [Deutsch](DE-Runtime-API-38-Character-Stats) · [Français](FR-Runtime-API-38-Character-Stats) · [Italiano](IT-Runtime-API-38-Character-Stats) · [Español](ES-Runtime-API-38-Character-Stats) · [繁體中文](ZH-TW-Runtime-API-38-Character-Stats) · [日本語](JA-Runtime-API-38-Character-Stats) · [한국어](KO-Runtime-API-38-Character-Stats)

# ランタイム API - キャラクター統計

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-armor"></a>
### [UO.Armor](JA-UO-Topic-character#uo-armor)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-charprint"></a>
### [UO.CharPrint](JA-UO-Topic-client-ui#uo-charprint)

[Client UI](JA-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-clientmarkchar"></a>
### [UO.ClientMarkChar](JA-UO-Topic-client-ui#uo-clientmarkchar)

[Client UI](JA-UO-Topic-client-ui)

クライアントに保存されたターゲットを更新します: actionIndex=1 - LastTarget、2 - LastAttack、3 - 両方。他の値はエラーを報告します。ラベルの更新自体は、サーバー ターゲットを攻撃したり、サーバー ターゲットに応答したりすることはありません。

<a id="api-uo-dex"></a>
### [UO.Dex](JA-UO-Topic-character#uo-dex)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-dexterity"></a>
### [UO.Dexterity](JA-UO-Topic-character#uo-dexterity)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarmor"></a>
### [UO.GetArmor](JA-UO-Topic-character#uo-getarmor)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarstatus"></a>
### [UO.GetARStatus](JA-UO-Topic-character#uo-getarstatus)

[キャラクター](JA-UO-Topic-character)

現在のキャラクターの自動再接続ステータスを返します: true - 有効、false - 無効。

<a id="api-uo-getcharslistforshard"></a>
### [UO.GetCharsListForShard](JA-UO-Topic-client-connection#uo-getcharslistforshard)

[クライアントと接続](JA-UO-Topic-client-connection)

Returns the **actual character names received from the server's character-selection packet** for the current account/shard. ClassicUO caches that list in memory so the API can still return it after entering the world. If no cached list exists, the active `LoginScene.Characters` list is used; while already in game, the current player's name is the final fallback.

<a id="api-uo-getdexterity"></a>
### [UO.GetDexterity](JA-UO-Topic-character#uo-getdexterity)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-gethp"></a>
### [UO.GetHP](JA-UO-Topic-character-Part-2#uo-gethp)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getintelligence"></a>
### [UO.GetIntelligence](JA-UO-Topic-character-Part-2#uo-getintelligence)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getlife"></a>
### [UO.GetLife](JA-UO-Topic-character-Part-2#uo-getlife)

[キャラクター](JA-UO-Topic-character)

現在のキャラクター/クライアントの状態またはランタイムの登録値を読み取ります。タイプは署名で指定されます。書き込むには、適切な Set メソッドが登録されている場合はそれを使用します。

<a id="api-uo-getluck"></a>
### [UO.GetLuck](JA-UO-Topic-character-Part-2#uo-getluck)

[キャラクター](JA-UO-Topic-character)

現在のキャラクター/クライアントの状態またはランタイムの登録値を読み取ります。タイプは署名で指定されます。書き込むには、適切な Set メソッドが登録されている場合はそれを使用します。

<a id="api-uo-getmana"></a>
### [UO.GetMana](JA-UO-Topic-character-Part-2#uo-getmana)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxhp"></a>
### [UO.GetMaxHP](JA-UO-Topic-character-Part-2#uo-getmaxhp)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxlife"></a>
### [UO.GetMaxLife](JA-UO-Topic-character-Part-2#uo-getmaxlife)

[キャラクター](JA-UO-Topic-character)

現在のキャラクター/クライアントの状態またはランタイムの登録値を読み取ります。タイプは署名で指定されます。書き込むには、適切な Set メソッドが登録されている場合はそれを使用します。

<a id="api-uo-getmaxmana"></a>
### [UO.GetMaxMana](JA-UO-Topic-character-Part-2#uo-getmaxmana)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstam"></a>
### [UO.GetMaxStam](JA-UO-Topic-character-Part-2#uo-getmaxstam)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstamina"></a>
### [UO.GetMaxStamina](JA-UO-Topic-character-Part-2#uo-getmaxstamina)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxweight"></a>
### [UO.GetMaxWeight](JA-UO-Topic-character-Part-2#uo-getmaxweight)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getpausescriptondisconnectstatus"></a>
### [UO.GetPauseScriptOnDisconnectStatus](JA-UO-Topic-scripts-runtime#uo-getpausescriptondisconnectstatus)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getstam"></a>
### [UO.GetStam](JA-UO-Topic-character-Part-3#uo-getstam)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstamina"></a>
### [UO.GetStamina](JA-UO-Topic-character-Part-3#uo-getstamina)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstatus"></a>
### [UO.GetStatus](JA-UO-Topic-character-Part-3#uo-getstatus)

[キャラクター](JA-UO-Topic-character)

p>クリーチャーの状態に関するリクエストを送信します。

<a id="api-uo-getstrength"></a>
### [UO.GetStrength](JA-UO-Topic-character-Part-3#uo-getstrength)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getweight"></a>
### [UO.GetWeight](JA-UO-Topic-character-Part-3#uo-getweight)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-hp"></a>
### [UO.HP](JA-UO-Topic-character-Part-3#uo-hp)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-intelligence"></a>
### [UO.Intelligence](JA-UO-Topic-character-Part-3#uo-intelligence)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-isnpc"></a>
### [UO.IsNpc](JA-UO-Topic-mobiles#uo-isnpc)

[キャラクターと生物](JA-UO-Topic-mobiles)

指定されたオブジェクトがモバイル (NPC またはプレイヤーキャラクター) の場合は true を返し、それ以外の場合は false を返します。

<a id="api-uo-laststatusx"></a>
### [UO.LastStatusX](JA-UO-Topic-character-Part-3#uo-laststatusx)

[キャラクター](JA-UO-Topic-character)

LastStatus として保存されているオブジェクトのゲーム X 座標を返します。これは画面上のステータス ウィンドウの座標ではありません。

<a id="api-uo-laststatusy"></a>
### [UO.LastStatusY](JA-UO-Topic-character-Part-3#uo-laststatusy)

[キャラクター](JA-UO-Topic-character)

オブジェクト LastStatus のゲーム Y 座標を返します。ステータスウィンドウの位置ではありません。

<a id="api-uo-life"></a>
### [UO.Life](JA-UO-Topic-character-Part-3#uo-life)

[キャラクター](JA-UO-Topic-character)

これは実際には、Self パラメーターを使用した GetHP の呼び出しです。

<a id="api-uo-luck"></a>
### [UO.Luck](JA-UO-Topic-character-Part-3#uo-luck)

[キャラクター](JA-UO-Topic-character)

キャラクターの現在の幸運値 (Luck) を返します (拡張ステータス情報から)。

<a id="api-uo-mana"></a>
### [UO.Mana](JA-UO-Topic-character-Part-3#uo-mana)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxhp"></a>
### [UO.MaxHP](JA-UO-Topic-character-Part-3#uo-maxhp)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxlife"></a>
### [UO.MaxLife](JA-UO-Topic-character-Part-3#uo-maxlife)

[キャラクター](JA-UO-Topic-character)

携帯電話の場合は、 GetMaxHP を使用してください。

<a id="api-uo-maxmana"></a>
### [UO.MaxMana](JA-UO-Topic-character-Part-3#uo-maxmana)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstam"></a>
### [UO.MaxStam](JA-UO-Topic-character-Part-3#uo-maxstam)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstamina"></a>
### [UO.MaxStamina](JA-UO-Topic-character-Part-4#uo-maxstamina)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxweight"></a>
### [UO.MaxWeight](JA-UO-Topic-character-Part-4#uo-maxweight)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-setarstatus"></a>
### [UO.SetARStatus](JA-UO-Topic-character-Part-4#uo-setarstatus)

[キャラクター](JA-UO-Topic-character)

現在のキャラクターの自動再接続を有効または無効にします。

<a id="api-uo-setpausescriptondisconnectstatus"></a>
### [UO.SetPauseScriptOnDisconnectStatus](JA-UO-Topic-scripts-runtime#uo-setpausescriptondisconnectstatus)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stam"></a>
### [UO.Stam](JA-UO-Topic-character-Part-4#uo-stam)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-stamina"></a>
### [UO.Stamina](JA-UO-Topic-character-Part-4#uo-stamina)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-strength"></a>
### [UO.Strength](JA-UO-Topic-character-Part-4#uo-strength)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-weight"></a>
### [UO.Weight](JA-UO-Topic-character-Part-5#uo-weight)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.
