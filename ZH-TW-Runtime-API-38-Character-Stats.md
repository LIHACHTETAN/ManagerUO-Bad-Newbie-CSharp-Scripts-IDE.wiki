[Українська](Runtime-API-38-Character-Stats) · [Русский](RU-Runtime-API-38-Character-Stats) · [English](EN-Runtime-API-38-Character-Stats) · [Deutsch](DE-Runtime-API-38-Character-Stats) · [Français](FR-Runtime-API-38-Character-Stats) · [Italiano](IT-Runtime-API-38-Character-Stats) · [Español](ES-Runtime-API-38-Character-Stats) · [繁體中文](ZH-TW-Runtime-API-38-Character-Stats) · [日本語](JA-Runtime-API-38-Character-Stats) · [한국어](KO-Runtime-API-38-Character-Stats)

# 運行時 API - 角色統計

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-armor"></a>
### [UO.Armor](ZH-TW-UO-Topic-character#uo-armor)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-charprint"></a>
### [UO.CharPrint](ZH-TW-UO-Topic-client-ui#uo-charprint)

[Client UI](ZH-TW-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-clientmarkchar"></a>
### [UO.ClientMarkChar](ZH-TW-UO-Topic-client-ui#uo-clientmarkchar)

[Client UI](ZH-TW-UO-Topic-client-ui)

更新客戶端保存的目標：actionIndex=1 - LastTarget、2 - LastAttack、3 - 兩者。其他值報錯誤。標籤更新本身不會攻擊或回應伺服器目標。

<a id="api-uo-dex"></a>
### [UO.Dex](ZH-TW-UO-Topic-character#uo-dex)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-dexterity"></a>
### [UO.Dexterity](ZH-TW-UO-Topic-character#uo-dexterity)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarmor"></a>
### [UO.GetArmor](ZH-TW-UO-Topic-character#uo-getarmor)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarstatus"></a>
### [UO.GetARStatus](ZH-TW-UO-Topic-character#uo-getarstatus)

[人物](ZH-TW-UO-Topic-character)

傳回目前角色的自動重新連線狀態：true - 啟用，false - 停用。

<a id="api-uo-getcharslistforshard"></a>
### [UO.GetCharsListForShard](ZH-TW-UO-Topic-client-connection#uo-getcharslistforshard)

[客戶端與連線](ZH-TW-UO-Topic-client-connection)

Returns the **actual character names received from the server's character-selection packet** for the current account/shard. ClassicUO caches that list in memory so the API can still return it after entering the world. If no cached list exists, the active `LoginScene.Characters` list is used; while already in game, the current player's name is the final fallback.

<a id="api-uo-getdexterity"></a>
### [UO.GetDexterity](ZH-TW-UO-Topic-character#uo-getdexterity)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-gethp"></a>
### [UO.GetHP](ZH-TW-UO-Topic-character-Part-2#uo-gethp)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getintelligence"></a>
### [UO.GetIntelligence](ZH-TW-UO-Topic-character-Part-2#uo-getintelligence)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getlife"></a>
### [UO.GetLife](ZH-TW-UO-Topic-character-Part-2#uo-getlife)

[人物](ZH-TW-UO-Topic-character)

讀取目前角色/客戶端狀態或執行階段的註冊值。類型在簽名中指定；要編寫，請使用適當的 Set 方法（如果已註冊）。

<a id="api-uo-getluck"></a>
### [UO.GetLuck](ZH-TW-UO-Topic-character-Part-2#uo-getluck)

[人物](ZH-TW-UO-Topic-character)

讀取目前角色/客戶端狀態或執行階段的註冊值。類型在簽名中指定；要編寫，請使用適當的 Set 方法（如果已註冊）。

<a id="api-uo-getmana"></a>
### [UO.GetMana](ZH-TW-UO-Topic-character-Part-2#uo-getmana)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxhp"></a>
### [UO.GetMaxHP](ZH-TW-UO-Topic-character-Part-2#uo-getmaxhp)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxlife"></a>
### [UO.GetMaxLife](ZH-TW-UO-Topic-character-Part-2#uo-getmaxlife)

[人物](ZH-TW-UO-Topic-character)

讀取目前角色/客戶端狀態或執行階段的註冊值。類型在簽名中指定；要編寫，請使用適當的 Set 方法（如果已註冊）。

<a id="api-uo-getmaxmana"></a>
### [UO.GetMaxMana](ZH-TW-UO-Topic-character-Part-2#uo-getmaxmana)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstam"></a>
### [UO.GetMaxStam](ZH-TW-UO-Topic-character-Part-2#uo-getmaxstam)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstamina"></a>
### [UO.GetMaxStamina](ZH-TW-UO-Topic-character-Part-2#uo-getmaxstamina)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxweight"></a>
### [UO.GetMaxWeight](ZH-TW-UO-Topic-character-Part-2#uo-getmaxweight)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getpausescriptondisconnectstatus"></a>
### [UO.GetPauseScriptOnDisconnectStatus](ZH-TW-UO-Topic-scripts-runtime#uo-getpausescriptondisconnectstatus)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getstam"></a>
### [UO.GetStam](ZH-TW-UO-Topic-character-Part-3#uo-getstam)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstamina"></a>
### [UO.GetStamina](ZH-TW-UO-Topic-character-Part-3#uo-getstamina)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstatus"></a>
### [UO.GetStatus](ZH-TW-UO-Topic-character-Part-3#uo-getstatus)

[人物](ZH-TW-UO-Topic-character)

p>發送有關生物狀態的請求。

<a id="api-uo-getstrength"></a>
### [UO.GetStrength](ZH-TW-UO-Topic-character-Part-3#uo-getstrength)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getweight"></a>
### [UO.GetWeight](ZH-TW-UO-Topic-character-Part-3#uo-getweight)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-hp"></a>
### [UO.HP](ZH-TW-UO-Topic-character-Part-3#uo-hp)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-intelligence"></a>
### [UO.Intelligence](ZH-TW-UO-Topic-character-Part-3#uo-intelligence)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-isnpc"></a>
### [UO.IsNpc](ZH-TW-UO-Topic-mobiles#uo-isnpc)

[角色與生物](ZH-TW-UO-Topic-mobiles)

若指定的物件是行動裝置（NPC或玩家角色），則傳回true，否則回傳false。

<a id="api-uo-laststatusx"></a>
### [UO.LastStatusX](ZH-TW-UO-Topic-character-Part-3#uo-laststatusx)

[人物](ZH-TW-UO-Topic-character)

傳回儲存為 LastStatus 的物件的遊戲 X 座標。這不是螢幕上狀態視窗的座標。

<a id="api-uo-laststatusy"></a>
### [UO.LastStatusY](ZH-TW-UO-Topic-character-Part-3#uo-laststatusy)

[人物](ZH-TW-UO-Topic-character)

傳回物件LastStatus的遊戲座標Y；不是狀態視窗的位置。

<a id="api-uo-life"></a>
### [UO.Life](ZH-TW-UO-Topic-character-Part-3#uo-life)

[人物](ZH-TW-UO-Topic-character)

這實際上是使用 Self 參數來呼叫 GetHP。

<a id="api-uo-luck"></a>
### [UO.Luck](ZH-TW-UO-Topic-character-Part-3#uo-luck)

[人物](ZH-TW-UO-Topic-character)

傳回角色目前的幸運值（Luck）（來自擴充狀態資訊）。

<a id="api-uo-mana"></a>
### [UO.Mana](ZH-TW-UO-Topic-character-Part-3#uo-mana)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxhp"></a>
### [UO.MaxHP](ZH-TW-UO-Topic-character-Part-3#uo-maxhp)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxlife"></a>
### [UO.MaxLife](ZH-TW-UO-Topic-character-Part-3#uo-maxlife)

[人物](ZH-TW-UO-Topic-character)

手機，使用GetMaxHP。

<a id="api-uo-maxmana"></a>
### [UO.MaxMana](ZH-TW-UO-Topic-character-Part-3#uo-maxmana)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstam"></a>
### [UO.MaxStam](ZH-TW-UO-Topic-character-Part-3#uo-maxstam)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstamina"></a>
### [UO.MaxStamina](ZH-TW-UO-Topic-character-Part-4#uo-maxstamina)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxweight"></a>
### [UO.MaxWeight](ZH-TW-UO-Topic-character-Part-4#uo-maxweight)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-setarstatus"></a>
### [UO.SetARStatus](ZH-TW-UO-Topic-character-Part-4#uo-setarstatus)

[人物](ZH-TW-UO-Topic-character)

啟用或停用目前角色的自動重新連線。

<a id="api-uo-setpausescriptondisconnectstatus"></a>
### [UO.SetPauseScriptOnDisconnectStatus](ZH-TW-UO-Topic-scripts-runtime#uo-setpausescriptondisconnectstatus)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stam"></a>
### [UO.Stam](ZH-TW-UO-Topic-character-Part-4#uo-stam)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-stamina"></a>
### [UO.Stamina](ZH-TW-UO-Topic-character-Part-4#uo-stamina)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-strength"></a>
### [UO.Strength](ZH-TW-UO-Topic-character-Part-4#uo-strength)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-weight"></a>
### [UO.Weight](ZH-TW-UO-Topic-character-Part-5#uo-weight)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.
