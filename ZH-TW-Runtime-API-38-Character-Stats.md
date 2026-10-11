[Українська](Runtime-API-38-Character-Stats) · [Русский](RU-Runtime-API-38-Character-Stats) · [English](EN-Runtime-API-38-Character-Stats) · [Deutsch](DE-Runtime-API-38-Character-Stats) · [Français](FR-Runtime-API-38-Character-Stats) · [Italiano](IT-Runtime-API-38-Character-Stats) · [Español](ES-Runtime-API-38-Character-Stats) · [繁體中文](ZH-TW-Runtime-API-38-Character-Stats) · [日本語](JA-Runtime-API-38-Character-Stats) · [한국어](KO-Runtime-API-38-Character-Stats)

# 運行時 API - 角色統計

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-armor"></a>
### [UO.Armor](ZH-TW-API-UO-Armor)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-charprint"></a>
### [UO.CharPrint](ZH-TW-API-UO-CharPrint)

[Client UI](ZH-TW-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-clientmarkchar"></a>
### [UO.ClientMarkChar](ZH-TW-API-UO-ClientMarkChar)

[Client UI](ZH-TW-UO-Topic-client-ui)

更新客戶端保存的目標：actionIndex=1 - LastTarget、2 - LastAttack、3 - 兩者。其他值報錯誤。標籤更新本身不會攻擊或回應伺服器目標。

<a id="api-uo-dex"></a>
### [UO.Dex](ZH-TW-API-UO-Dex)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-dexterity"></a>
### [UO.Dexterity](ZH-TW-API-UO-Dexterity)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarmor"></a>
### [UO.GetArmor](ZH-TW-API-UO-GetArmor)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarstatus"></a>
### [UO.GetARStatus](ZH-TW-API-UO-GetARStatus)

[人物](ZH-TW-UO-Topic-character)

傳回目前角色的自動重新連線狀態：true - 啟用，false - 停用。

<a id="api-uo-getcharslistforshard"></a>
### [UO.GetCharsListForShard](ZH-TW-API-UO-GetCharsListForShard)

[客戶端與連線](ZH-TW-UO-Topic-client-connection)

Returns the **actual character names received from the server's character-selection packet** for the current account/shard. ClassicUO caches that list in memory so the API can still return it after entering the world. If no cached list exists, the active `LoginScene.Characters` list is used; while already in game, the current player's name is the final fallback.

<a id="api-uo-getdexterity"></a>
### [UO.GetDexterity](ZH-TW-API-UO-GetDexterity)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-gethp"></a>
### [UO.GetHP](ZH-TW-API-UO-GetHP)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getintelligence"></a>
### [UO.GetIntelligence](ZH-TW-API-UO-GetIntelligence)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getlife"></a>
### [UO.GetLife](ZH-TW-API-UO-GetLife)

[人物](ZH-TW-UO-Topic-character)

讀取目前角色/客戶端狀態或執行階段的註冊值。類型在簽名中指定；要編寫，請使用適當的 Set 方法（如果已註冊）。

<a id="api-uo-getluck"></a>
### [UO.GetLuck](ZH-TW-API-UO-GetLuck)

[人物](ZH-TW-UO-Topic-character)

讀取目前角色/客戶端狀態或執行階段的註冊值。類型在簽名中指定；要編寫，請使用適當的 Set 方法（如果已註冊）。

<a id="api-uo-getmana"></a>
### [UO.GetMana](ZH-TW-API-UO-GetMana)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxhp"></a>
### [UO.GetMaxHP](ZH-TW-API-UO-GetMaxHP)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxlife"></a>
### [UO.GetMaxLife](ZH-TW-API-UO-GetMaxLife)

[人物](ZH-TW-UO-Topic-character)

讀取目前角色/客戶端狀態或執行階段的註冊值。類型在簽名中指定；要編寫，請使用適當的 Set 方法（如果已註冊）。

<a id="api-uo-getmaxmana"></a>
### [UO.GetMaxMana](ZH-TW-API-UO-GetMaxMana)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstam"></a>
### [UO.GetMaxStam](ZH-TW-API-UO-GetMaxStam)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstamina"></a>
### [UO.GetMaxStamina](ZH-TW-API-UO-GetMaxStamina)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxweight"></a>
### [UO.GetMaxWeight](ZH-TW-API-UO-GetMaxWeight)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getpausescriptondisconnectstatus"></a>
### [UO.GetPauseScriptOnDisconnectStatus](ZH-TW-API-UO-GetPauseScriptOnDisconnectStatus)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getstam"></a>
### [UO.GetStam](ZH-TW-API-UO-GetStam)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstamina"></a>
### [UO.GetStamina](ZH-TW-API-UO-GetStamina)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstatus"></a>
### [UO.GetStatus](ZH-TW-API-UO-GetStatus)

[人物](ZH-TW-UO-Topic-character)

p>發送有關生物狀態的請求。

<a id="api-uo-getstrength"></a>
### [UO.GetStrength](ZH-TW-API-UO-GetStrength)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getweight"></a>
### [UO.GetWeight](ZH-TW-API-UO-GetWeight)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-hp"></a>
### [UO.HP](ZH-TW-API-UO-HP)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-intelligence"></a>
### [UO.Intelligence](ZH-TW-API-UO-Intelligence)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-isnpc"></a>
### [UO.IsNpc](ZH-TW-API-UO-IsNpc)

[角色與生物](ZH-TW-UO-Topic-mobiles)

若指定的物件是行動裝置（NPC或玩家角色），則傳回true，否則回傳false。

<a id="api-uo-laststatusx"></a>
### [UO.LastStatusX](ZH-TW-API-UO-LastStatusX)

[人物](ZH-TW-UO-Topic-character)

傳回儲存為 LastStatus 的物件的遊戲 X 座標。這不是螢幕上狀態視窗的座標。

<a id="api-uo-laststatusy"></a>
### [UO.LastStatusY](ZH-TW-API-UO-LastStatusY)

[人物](ZH-TW-UO-Topic-character)

傳回物件LastStatus的遊戲座標Y；不是狀態視窗的位置。

<a id="api-uo-life"></a>
### [UO.Life](ZH-TW-API-UO-Life)

[人物](ZH-TW-UO-Topic-character)

這實際上是使用 Self 參數來呼叫 GetHP。

<a id="api-uo-luck"></a>
### [UO.Luck](ZH-TW-API-UO-Luck)

[人物](ZH-TW-UO-Topic-character)

傳回角色目前的幸運值（Luck）（來自擴充狀態資訊）。

<a id="api-uo-mana"></a>
### [UO.Mana](ZH-TW-API-UO-Mana)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxhp"></a>
### [UO.MaxHP](ZH-TW-API-UO-MaxHP)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxlife"></a>
### [UO.MaxLife](ZH-TW-API-UO-MaxLife)

[人物](ZH-TW-UO-Topic-character)

手機，使用GetMaxHP。

<a id="api-uo-maxmana"></a>
### [UO.MaxMana](ZH-TW-API-UO-MaxMana)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstam"></a>
### [UO.MaxStam](ZH-TW-API-UO-MaxStam)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstamina"></a>
### [UO.MaxStamina](ZH-TW-API-UO-MaxStamina)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxweight"></a>
### [UO.MaxWeight](ZH-TW-API-UO-MaxWeight)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-setarstatus"></a>
### [UO.SetARStatus](ZH-TW-API-UO-SetARStatus)

[人物](ZH-TW-UO-Topic-character)

啟用或停用目前角色的自動重新連線。

<a id="api-uo-setpausescriptondisconnectstatus"></a>
### [UO.SetPauseScriptOnDisconnectStatus](ZH-TW-API-UO-SetPauseScriptOnDisconnectStatus)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stam"></a>
### [UO.Stam](ZH-TW-API-UO-Stam)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-stamina"></a>
### [UO.Stamina](ZH-TW-API-UO-Stamina)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-strength"></a>
### [UO.Strength](ZH-TW-API-UO-Strength)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-weight"></a>
### [UO.Weight](ZH-TW-API-UO-Weight)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.
