[Українська](Runtime-API-38-Character-Stats) · [Русский](RU-Runtime-API-38-Character-Stats) · [English](EN-Runtime-API-38-Character-Stats) · [Deutsch](DE-Runtime-API-38-Character-Stats) · [Français](FR-Runtime-API-38-Character-Stats) · [Italiano](IT-Runtime-API-38-Character-Stats) · [Español](ES-Runtime-API-38-Character-Stats) · [繁體中文](ZH-TW-Runtime-API-38-Character-Stats) · [日本語](JA-Runtime-API-38-Character-Stats) · [한국어](KO-Runtime-API-38-Character-Stats)

# ランタイム API - キャラクター統計

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-armor"></a>
### [UO.Armor](JA-API-UO-Armor)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-charprint"></a>
### [UO.CharPrint](JA-API-UO-CharPrint)

[Client UI](JA-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-clientmarkchar"></a>
### [UO.ClientMarkChar](JA-API-UO-ClientMarkChar)

[Client UI](JA-UO-Topic-client-ui)

クライアントに保存されたターゲットを更新します: actionIndex=1 - LastTarget、2 - LastAttack、3 - 両方。他の値はエラーを報告します。ラベルの更新自体は、サーバー ターゲットを攻撃したり、サーバー ターゲットに応答したりすることはありません。

<a id="api-uo-dex"></a>
### [UO.Dex](JA-API-UO-Dex)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-dexterity"></a>
### [UO.Dexterity](JA-API-UO-Dexterity)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarmor"></a>
### [UO.GetArmor](JA-API-UO-GetArmor)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarstatus"></a>
### [UO.GetARStatus](JA-API-UO-GetARStatus)

[キャラクター](JA-UO-Topic-character)

現在のキャラクターの自動再接続ステータスを返します: true - 有効、false - 無効。

<a id="api-uo-getcharslistforshard"></a>
### [UO.GetCharsListForShard](JA-API-UO-GetCharsListForShard)

[クライアントと接続](JA-UO-Topic-client-connection)

Returns the **actual character names received from the server's character-selection packet** for the current account/shard. ClassicUO caches that list in memory so the API can still return it after entering the world. If no cached list exists, the active `LoginScene.Characters` list is used; while already in game, the current player's name is the final fallback.

<a id="api-uo-getdexterity"></a>
### [UO.GetDexterity](JA-API-UO-GetDexterity)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-gethp"></a>
### [UO.GetHP](JA-API-UO-GetHP)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getintelligence"></a>
### [UO.GetIntelligence](JA-API-UO-GetIntelligence)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getlife"></a>
### [UO.GetLife](JA-API-UO-GetLife)

[キャラクター](JA-UO-Topic-character)

現在のキャラクター/クライアントの状態またはランタイムの登録値を読み取ります。タイプは署名で指定されます。書き込むには、適切な Set メソッドが登録されている場合はそれを使用します。

<a id="api-uo-getluck"></a>
### [UO.GetLuck](JA-API-UO-GetLuck)

[キャラクター](JA-UO-Topic-character)

現在のキャラクター/クライアントの状態またはランタイムの登録値を読み取ります。タイプは署名で指定されます。書き込むには、適切な Set メソッドが登録されている場合はそれを使用します。

<a id="api-uo-getmana"></a>
### [UO.GetMana](JA-API-UO-GetMana)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxhp"></a>
### [UO.GetMaxHP](JA-API-UO-GetMaxHP)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxlife"></a>
### [UO.GetMaxLife](JA-API-UO-GetMaxLife)

[キャラクター](JA-UO-Topic-character)

現在のキャラクター/クライアントの状態またはランタイムの登録値を読み取ります。タイプは署名で指定されます。書き込むには、適切な Set メソッドが登録されている場合はそれを使用します。

<a id="api-uo-getmaxmana"></a>
### [UO.GetMaxMana](JA-API-UO-GetMaxMana)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstam"></a>
### [UO.GetMaxStam](JA-API-UO-GetMaxStam)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstamina"></a>
### [UO.GetMaxStamina](JA-API-UO-GetMaxStamina)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxweight"></a>
### [UO.GetMaxWeight](JA-API-UO-GetMaxWeight)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getpausescriptondisconnectstatus"></a>
### [UO.GetPauseScriptOnDisconnectStatus](JA-API-UO-GetPauseScriptOnDisconnectStatus)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getstam"></a>
### [UO.GetStam](JA-API-UO-GetStam)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstamina"></a>
### [UO.GetStamina](JA-API-UO-GetStamina)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstatus"></a>
### [UO.GetStatus](JA-API-UO-GetStatus)

[キャラクター](JA-UO-Topic-character)

p>クリーチャーの状態に関するリクエストを送信します。

<a id="api-uo-getstrength"></a>
### [UO.GetStrength](JA-API-UO-GetStrength)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getweight"></a>
### [UO.GetWeight](JA-API-UO-GetWeight)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-hp"></a>
### [UO.HP](JA-API-UO-HP)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-intelligence"></a>
### [UO.Intelligence](JA-API-UO-Intelligence)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-isnpc"></a>
### [UO.IsNpc](JA-API-UO-IsNpc)

[キャラクターと生物](JA-UO-Topic-mobiles)

指定されたオブジェクトがモバイル (NPC またはプレイヤーキャラクター) の場合は true を返し、それ以外の場合は false を返します。

<a id="api-uo-laststatusx"></a>
### [UO.LastStatusX](JA-API-UO-LastStatusX)

[キャラクター](JA-UO-Topic-character)

LastStatus として保存されているオブジェクトのゲーム X 座標を返します。これは画面上のステータス ウィンドウの座標ではありません。

<a id="api-uo-laststatusy"></a>
### [UO.LastStatusY](JA-API-UO-LastStatusY)

[キャラクター](JA-UO-Topic-character)

オブジェクト LastStatus のゲーム Y 座標を返します。ステータスウィンドウの位置ではありません。

<a id="api-uo-life"></a>
### [UO.Life](JA-API-UO-Life)

[キャラクター](JA-UO-Topic-character)

これは実際には、Self パラメーターを使用した GetHP の呼び出しです。

<a id="api-uo-luck"></a>
### [UO.Luck](JA-API-UO-Luck)

[キャラクター](JA-UO-Topic-character)

キャラクターの現在の幸運値 (Luck) を返します (拡張ステータス情報から)。

<a id="api-uo-mana"></a>
### [UO.Mana](JA-API-UO-Mana)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxhp"></a>
### [UO.MaxHP](JA-API-UO-MaxHP)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxlife"></a>
### [UO.MaxLife](JA-API-UO-MaxLife)

[キャラクター](JA-UO-Topic-character)

携帯電話の場合は、 GetMaxHP を使用してください。

<a id="api-uo-maxmana"></a>
### [UO.MaxMana](JA-API-UO-MaxMana)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstam"></a>
### [UO.MaxStam](JA-API-UO-MaxStam)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstamina"></a>
### [UO.MaxStamina](JA-API-UO-MaxStamina)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxweight"></a>
### [UO.MaxWeight](JA-API-UO-MaxWeight)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-setarstatus"></a>
### [UO.SetARStatus](JA-API-UO-SetARStatus)

[キャラクター](JA-UO-Topic-character)

現在のキャラクターの自動再接続を有効または無効にします。

<a id="api-uo-setpausescriptondisconnectstatus"></a>
### [UO.SetPauseScriptOnDisconnectStatus](JA-API-UO-SetPauseScriptOnDisconnectStatus)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stam"></a>
### [UO.Stam](JA-API-UO-Stam)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-stamina"></a>
### [UO.Stamina](JA-API-UO-Stamina)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-strength"></a>
### [UO.Strength](JA-API-UO-Strength)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-weight"></a>
### [UO.Weight](JA-API-UO-Weight)

[キャラクター](JA-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.
