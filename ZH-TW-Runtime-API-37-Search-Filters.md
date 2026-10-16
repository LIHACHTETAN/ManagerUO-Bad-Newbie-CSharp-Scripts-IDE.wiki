[Українська](Runtime-API-37-Search-Filters) · [Русский](RU-Runtime-API-37-Search-Filters) · [English](EN-Runtime-API-37-Search-Filters) · [Deutsch](DE-Runtime-API-37-Search-Filters) · [Français](FR-Runtime-API-37-Search-Filters) · [Italiano](IT-Runtime-API-37-Search-Filters) · [Español](ES-Runtime-API-37-Search-Filters) · [繁體中文](ZH-TW-Runtime-API-37-Search-Filters) · [日本語](JA-Runtime-API-37-Search-Filters) · [한국어](KO-Runtime-API-37-Search-Filters)

# 運行時 API — 搜尋過濾器

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-addchatuserignore"></a>
### [UO.AddChatUserIgnore](ZH-TW-UO-Topic-speech-chat#uo-addchatuserignore)

[語音聊天](ZH-TW-UO-Topic-speech-chat)

將寄件者姓名新增至本機日誌訊息過濾清單。過濾器在此客戶端上運行，不會向伺服器發送請求。


<a id="api-uo-addgumpignorebyid"></a>
### [UO.AddGumpIgnoreByID](ZH-TW-UO-Topic-gumps#uo-addgumpignorebyid)

[Gump 視窗](ZH-TW-UO-Topic-gumps)

將數字 ID gigp 加入 `UO.GetGumpInfo` 使用的本地異常清單。


<a id="api-uo-addgumpignorebyserial"></a>
### [UO.AddGumpIgnoreBySerial](ZH-TW-UO-Topic-gumps#uo-addgumpignorebyserial)

[Gump 視窗](ZH-TW-UO-Topic-gumps)

將 serial gutp 加入 `UO.GetGumpInfo` 使用的本地異常清單中。


<a id="api-uo-addignorelist"></a>
### [UO.AddIgnoreList](ZH-TW-UO-Topic-search#uo-addignorelist)

[搜尋](ZH-TW-UO-Topic-search)

準備一組在搜尋時應跳過的命名事物：例如，不要選擇金色或不要選擇某種顏色的事物。此規則由type和hue指定，因此它適用於所有合適的對象，包括後來出現的對象。設定完成後，透過SelectIgnoreList啟用撥號。


<a id="api-uo-addjournalignore"></a>
### [UO.AddJournalIgnore](ZH-TW-UO-Topic-journal#uo-addjournalignore)

[Journal](ZH-TW-UO-Topic-journal)

為 ClassicUO 遊戲日誌條目新增本機文字篩選器。


<a id="api-uo-clearchatuserignore"></a>
### [UO.ClearChatUserIgnore](ZH-TW-UO-Topic-speech-chat#uo-clearchatuserignore)

[語音聊天](ZH-TW-UO-Topic-speech-chat)

刪除所有不區分大小寫的寄件者姓名過濾器JournalManager。


<a id="api-uo-cleargumpsignore"></a>
### [UO.ClearGumpsIgnore](ZH-TW-UO-Topic-gumps#uo-cleargumpsignore)

[Gump 視窗](ZH-TW-UO-Topic-gumps)

清除兩組被忽略的gump ID 和gump serial 運行時間。


<a id="api-uo-clearignorelist"></a>
### [UO.ClearIgnoreList](ZH-TW-UO-Topic-search#uo-clearignorelist)

[搜尋](ZH-TW-UO-Topic-search)

重置搜尋例外。有名字 - 只有一套type/hue。無參數 - 所有命名集和所有透過 Ignore 新增的 serial。使用乾淨的規則開始新的排序很有用。


<a id="api-uo-clearjournalignore"></a>
### [UO.ClearJournalIgnore](ZH-TW-UO-Topic-journal#uo-clearjournalignore)

[Journal](ZH-TW-UO-Topic-journal)

刪除所有文字過濾器JournalManager。


<a id="api-uo-deleteignorelist"></a>
### [UO.DeleteIgnoreList](ZH-TW-UO-Topic-search#uo-deleteignorelist)

[搜尋](ZH-TW-UO-Topic-search)

刪除整個命名過濾器或其中選定的規則。當需要允許特定的 type 或 hue 返回搜尋時使用，保留其他例外。


<a id="api-uo-getignorelist"></a>
### [UO.GetIgnoreList](ZH-TW-UO-Topic-search-Part-2#uo-getignorelist)

[搜尋](ZH-TW-UO-Topic-search)

顯示透過 Ignore 新增至 serial 過濾器的特定 ID。幫助檢查哪些項目已被處理並排除在重新搜尋之外。 AddIgnoreList 中的命名規則 type/hue 不包含在此陣列中。


<a id="api-uo-ignore"></a>
### [UO.Ignore](ZH-TW-UO-Topic-search-Part-2#uo-ignore)

[搜尋](ZH-TW-UO-Topic-search)

從正常搜尋忽略清單中新增或刪除serial。


<a id="api-uo-ignoreoff"></a>
### [UO.IgnoreOff](ZH-TW-UO-Topic-search-Part-2#uo-ignoreoff)

[搜尋](ZH-TW-UO-Topic-search)

從正常忽略清單中刪除一個serial。


<a id="api-uo-ignorereset"></a>
### [UO.IgnoreReset](ZH-TW-UO-Topic-search-Part-2#uo-ignorereset)

[搜尋](ZH-TW-UO-Topic-search)

清除忽略的serial的正常清單。


<a id="api-uo-selectignorelist"></a>
### [UO.SelectIgnoreList](ZH-TW-UO-Topic-search-Part-2#uo-selectignorelist)

[搜尋](ZH-TW-UO-Topic-search)

切換活動的命名搜尋過濾器。在不刪除已儲存的規則的情況下更改挖掘、排序和定位之間的例外集非常有用。該命令本身不執行搜尋。
