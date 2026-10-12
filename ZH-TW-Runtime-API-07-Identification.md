[Українська](Runtime-API-07-Identification) · [Русский](RU-Runtime-API-07-Identification) · [English](EN-Runtime-API-07-Identification) · [Deutsch](DE-Runtime-API-07-Identification) · [Français](FR-Runtime-API-07-Identification) · [Italiano](IT-Runtime-API-07-Identification) · [Español](ES-Runtime-API-07-Identification) · [繁體中文](ZH-TW-Runtime-API-07-Identification) · [日本語](JA-Runtime-API-07-Identification) · [한국어](KO-Runtime-API-07-Identification)

# 運行時 API — 識別

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-charactertitle"></a>
### [UO.CharacterTitle](ZH-TW-UO-Topic-character#uo-charactertitle)

[人物](ZH-TW-UO-Topic-character)

讀取目前角色/客戶端狀態或執行階段的註冊值。類型在簽名中指定；要編寫，請使用適當的 Set 方法（如果已註冊）。

<a id="api-uo-charname"></a>
### [UO.CharName](ZH-TW-UO-Topic-character#uo-charname)

[人物](ZH-TW-UO-Topic-character)

傳回目前角色的名稱。

<a id="api-uo-chartitle"></a>
### [UO.CharTitle](ZH-TW-UO-Topic-character#uo-chartitle)

[人物](ZH-TW-UO-Topic-character)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-getrace"></a>
### [UO.GetRace](ZH-TW-UO-Topic-character-Part-2#uo-getrace)

[人物](ZH-TW-UO-Topic-character)

讀取目前角色/客戶端狀態或執行階段的註冊值。類型在簽名中指定；要編寫，請使用適當的 Set 方法（如果已註冊）。

<a id="api-uo-getsex"></a>
### [UO.GetSex](ZH-TW-UO-Topic-character-Part-3#uo-getsex)

[人物](ZH-TW-UO-Topic-character)

讀取目前角色/客戶端狀態或執行階段的註冊值。類型在簽名中指定；要編寫，請使用適當的 Set 方法（如果已註冊）。

<a id="api-uo-info"></a>
### [UO.Info](ZH-TW-UO-Topic-diagnostics-introspection#uo-info)

[診斷與自省](ZH-TW-UO-Topic-diagnostics-introspection)

如果沒有參數，則啟用本地定位以選擇已載入的項目或角色。選擇後，C#物件資訊視窗開啟並顯示日誌中的資訊。 Info(serial) 表單立即在日誌中顯示有關指定物件的文本，且不開啟檢查器。如果互動式選擇不可用，則不帶參數的形式使用lasttarget。對於土地和靜態瓷磚，請使用InfoTile。

<a id="api-uo-infocolor"></a>
### [UO.InfoColor](ZH-TW-UO-Topic-diagnostics-introspection#uo-infocolor)

[診斷與自省](ZH-TW-UO-Topic-diagnostics-introspection)

以十六進位 0xHHHH 記錄物件的顏色。如果沒有參數，則使用lasttarget；沒有傳回值。

<a id="api-uo-race"></a>
### [UO.Race](ZH-TW-UO-Topic-character-Part-4#uo-race)

[人物](ZH-TW-UO-Topic-character)

以數值形式傳回角色的種族（來自擴展狀態資訊）。

<a id="api-uo-sex"></a>
### [UO.Sex](ZH-TW-UO-Topic-character-Part-4#uo-sex)

[人物](ZH-TW-UO-Topic-character)

傳回目前角色的性別。
