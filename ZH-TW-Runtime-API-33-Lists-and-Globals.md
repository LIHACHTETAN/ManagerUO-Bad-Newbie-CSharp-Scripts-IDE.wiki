[Українська](Runtime-API-33-Lists-and-Globals) · [Русский](RU-Runtime-API-33-Lists-and-Globals) · [English](EN-Runtime-API-33-Lists-and-Globals) · [Deutsch](DE-Runtime-API-33-Lists-and-Globals) · [Français](FR-Runtime-API-33-Lists-and-Globals) · [Italiano](IT-Runtime-API-33-Lists-and-Globals) · [Español](ES-Runtime-API-33-Lists-and-Globals) · [繁體中文](ZH-TW-Runtime-API-33-Lists-and-Globals) · [日本語](JA-Runtime-API-33-Lists-and-Globals) · [한국어](KO-Runtime-API-33-Lists-and-Globals)

# 運行時 API — 列表和全域變量

## 共用持久全域變數


`UO.SetGlobal` 與 `UO.GetGlobal` 的兩種形式都使用同一個跨程序持久儲存區。所有 Manager、Full_Client 與 Client 設定檔中的指令碼、C# 巨集和聊天命令都會看到相同值。

Manager 儲存在 `Manager/Game Manager/CSharp/globals.json`。獨立客戶端會在存在時使用相鄰的 `Manager` 資料夾，否則使用 `<客戶端資料夾>/Game Manager/CSharp/globals.json`。寫入具原子性，每次讀取都取得最新資料。

索引鍵區分大小寫。短形式與 `(globalRegion, varName)` 在同一儲存區中仍是不同索引鍵。不存在的索引鍵在任一形式中都會回傳 `"N/A"`；checkpoint 不會回復其他設定檔較新的值。


[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-clearbadlocationlist"></a>
### [UO.ClearBadLocationList](ZH-TW-UO-Topic-search#uo-clearbadlocationlist)

[搜尋](ZH-TW-UO-Topic-search)

刪除SetBadLocation保存的所有對。


<a id="api-uo-clearbadobjectlist"></a>
### [UO.ClearBadObjectList](ZH-TW-UO-Topic-search#uo-clearbadobjectlist)

[搜尋](ZH-TW-UO-Topic-search)

刪除目前運行時由SetBadObject新增的所有type/hue/半徑規則。


<a id="api-uo-getglobal"></a>
### [UO.GetGlobal](ZH-TW-UO-Topic-profiles-configuration#uo-getglobal)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

從指定的 GlobalRegion 傳回全域變數 VarName 的值。

<a id="api-uo-glistclear"></a>
### [UO.GListClear](ZH-TW-UO-Topic-profiles-configuration#uo-glistclear)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

在執行一系列新操作之前清除整個臨時清單。


<a id="api-uo-glistget"></a>
### [UO.GListGet](ZH-TW-UO-Topic-profiles-configuration#uo-glistget)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

按規則或計數器名稱從臨時清單中讀取值。


<a id="api-uo-glistposname"></a>
### [UO.GListPosName](ZH-TW-UO-Topic-profiles-configuration#uo-glistposname)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

按位置讀取記錄名稱以枚舉規則。


<a id="api-uo-glistposvalue"></a>
### [UO.GListPosValue](ZH-TW-UO-Topic-profiles-configuration#uo-glistposvalue)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

從預先填入的清單中按位置讀取條目的值，例如 graphic。


<a id="api-uo-glistset"></a>
### [UO.GListSet](ZH-TW-UO-Topic-profiles-configuration#uo-glistset)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

將命名值寫入臨時清單：例如，graphic 戰利品規則或已處理物品計數器。


<a id="api-uo-glistsize"></a>
### [UO.GListSize](ZH-TW-UO-Topic-profiles-configuration#uo-glistsize)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

計算臨時清單中的命名條目以檢查是否為空或限制暴力。


<a id="api-uo-partymemberslist"></a>
### [UO.PartyMembersList](ZH-TW-UO-Topic-party#uo-partymemberslist)

[隊伍](ZH-TW-UO-Topic-party)

Bridge 過濾掉非空 Party.Members 條目並按列表順序儲存它們 serial。


<a id="api-uo-setglobal"></a>
### [UO.SetGlobal](ZH-TW-UO-Topic-profiles-configuration#uo-setglobal)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

在指定範圍內設定全域變數的值。


[UO.SetGlobalShared](ZH-TW-API-UO-SetGlobalShared)


[UO.GetGlobalShared](ZH-TW-API-UO-GetGlobalShared)
