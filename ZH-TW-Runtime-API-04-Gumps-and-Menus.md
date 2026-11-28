[Українська](Runtime-API-04-Gumps-and-Menus) · [Русский](RU-Runtime-API-04-Gumps-and-Menus) · [English](EN-Runtime-API-04-Gumps-and-Menus) · [Deutsch](DE-Runtime-API-04-Gumps-and-Menus) · [Français](FR-Runtime-API-04-Gumps-and-Menus) · [Italiano](IT-Runtime-API-04-Gumps-and-Menus) · [Español](ES-Runtime-API-04-Gumps-and-Menus) · [繁體中文](ZH-TW-Runtime-API-04-Gumps-and-Menus) · [日本語](JA-Runtime-API-04-Gumps-and-Menus) · [한국어](KO-Runtime-API-04-Gumps-and-Menus)

# 運行時 API - 阿甘和菜單

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-automenu"></a>
### [UO.AutoMenu](ZH-TW-UO-Topic-menus-context-menus#uo-automenu)

[選單與上下文選單](ZH-TW-UO-Topic-menus-context-menus)

註冊持久性選單掛鉤：當出現具有適當標題的伺服器選單時，用戶端選擇適當的項目。呼叫不開啟選單，也不同步等待。


<a id="api-uo-cancelallmenuhooks"></a>
### [UO.CancelAllMenuHooks](ZH-TW-UO-Topic-menus-context-menus#uo-cancelallmenuhooks)

[選單與上下文選單](ZH-TW-UO-Topic-menus-context-menus)

從舊客戶端伺服器選單中刪除所有已註冊的自動掛鉤。


<a id="api-uo-cancelgump"></a>
### [UO.CancelGump](ZH-TW-UO-Topic-gumps#uo-cancelgump)

[Gump 視窗](ZH-TW-UO-Topic-gumps)

透過相容的解析器CloseSimpleGump關閉選定的伺服器口令。


<a id="api-uo-cancelmenu"></a>
### [UO.CancelMenu](ZH-TW-UO-Topic-menus-context-menus#uo-cancelmenu)

[選單與上下文選單](ZH-TW-UO-Topic-menus-context-menus)

從舊客戶端伺服器選單中刪除所有已註冊的自動掛鉤。


<a id="api-uo-closeclientgump"></a>
### [UO.CloseClientGump](ZH-TW-UO-Topic-gumps#uo-closeclientgump)

[Gump 視窗](ZH-TW-UO-Topic-gumps)

刪除 ServerSerial 與傳遞的 ID 相符的本機伺服器口令。


<a id="api-uo-closemenu"></a>
### [UO.CloseMenu](ZH-TW-UO-Topic-menus-context-menus#uo-closemenu)

[選單與上下文選單](ZH-TW-UO-Topic-menus-context-menus)

透過CancelForBadNewbie取消所有活動的舊伺服器選單。


<a id="api-uo-closesimplegump"></a>
### [UO.CloseSimpleGump](ZH-TW-UO-Topic-client-ui#uo-closesimplegump)

[Client UI](ZH-TW-UO-Topic-client-ui)

本地關閉允許透過嚴格索引關閉的伺服器口令。


<a id="api-uo-getgump"></a>
### [UO.GetGump](ZH-TW-UO-Topic-gumps#uo-getgump)

[Gump 視窗](ZH-TW-UO-Topic-gumps)

讀取所選伺服器口令的一個欄位。允許您明確設定視窗選擇器。


<a id="api-uo-getgumpbuttonsdescription"></a>
### [UO.GetGumpButtonsDescription](ZH-TW-UO-Topic-gumps#uo-getgumpbuttonsdescription)

[Gump 視窗](ZH-TW-UO-Topic-gumps)

傳回常規伺服器 Gump 按鈕的描述。


<a id="api-uo-getgumpcount"></a>
### [UO.GetGumpCount](ZH-TW-UO-Topic-gumps#uo-getgumpcount)

[Gump 視窗](ZH-TW-UO-Topic-gumps)

簡短版本GetGumpsCount：活動伺服器數量。


<a id="api-uo-getgumpfulllines"></a>
### [UO.GetGumpFullLines](ZH-TW-UO-Topic-gumps#uo-getgumpfulllines)

[Gump 視窗](ZH-TW-UO-Topic-gumps)

傳回所有活動元素的描述，包括嵌套的伺服器口令。


<a id="api-uo-getgumpid"></a>
### [UO.GetGumpID](ZH-TW-UO-Topic-gumps#uo-getgumpid)

[Gump 視窗](ZH-TW-UO-Topic-gumps)

從伺服器 Gump 索引中讀取 GumpID 視窗類型 ID。


<a id="api-uo-getgumpinfo"></a>
### [UO.GetGumpInfo](ZH-TW-UO-Topic-gumps#uo-getgumpinfo)

[Gump 視窗](ZH-TW-UO-Topic-gumps)

傳回單一伺服器口令的識別碼和元素的一致快照。


<a id="api-uo-getgumpscount"></a>
### [UO.GetGumpsCount](ZH-TW-UO-Topic-gumps#uo-getgumpscount)

[Gump 視窗](ZH-TW-UO-Topic-gumps)

傳回活動伺服器群組的數量。


<a id="api-uo-getgumpserial"></a>
### [UO.GetGumpSerial](ZH-TW-UO-Topic-gumps#uo-getgumpserial)

[Gump 視窗](ZH-TW-UO-Topic-gumps)

透過伺服器 Gump 索引讀取 serial 實例/視窗擁有者。


<a id="api-uo-getgumpshortlines"></a>
### [UO.GetGumpShortLines](ZH-TW-UO-Topic-gumps#uo-getgumpshortlines)

[Gump 視窗](ZH-TW-UO-Topic-gumps)

傳回伺服器命令的文字元素和按鈕的描述。


<a id="api-uo-getlastmenuitems"></a>
### [UO.GetLastMenuItems](ZH-TW-UO-Topic-menus-context-menus#uo-getlastmenuitems)

[選單與上下文選單](ZH-TW-UO-Topic-menus-context-menus)

讀取已開啟的舊伺服器選單的項目。


<a id="api-uo-getmenuitems"></a>
### [UO.GetMenuItems](ZH-TW-UO-Topic-menus-context-menus#uo-getmenuitems)

[選單與上下文選單](ZH-TW-UO-Topic-menus-context-menus)

讀取已開啟的舊伺服器選單的項目。


<a id="api-uo-getmenuitemsex"></a>
### [UO.GetMenuItemsEx](ZH-TW-UO-Topic-menus-context-menus#uo-getmenuitemsex)

[選單與上下文選單](ZH-TW-UO-Topic-menus-context-menus)

讀取已開啟的舊伺服器選單的項目。


<a id="api-uo-gumpautocheckbox"></a>
### [UO.GumpAutoCheckBox](ZH-TW-UO-Topic-gumps#uo-gumpautocheckbox)

[Gump 視窗](ZH-TW-UO-Topic-gumps)

在第一個合適的伺服器群組中設定元素的值一次；如果該元素尚不存在，則節省等待。


<a id="api-uo-gumpautoradiobutton"></a>
### [UO.GumpAutoRadiobutton](ZH-TW-UO-Topic-gumps#uo-gumpautoradiobutton)

[Gump 視窗](ZH-TW-UO-Topic-gumps)

在第一個合適的伺服器群組中設定元素的值一次；如果該元素尚不存在，則節省等待。


<a id="api-uo-gumpexists"></a>
### [UO.GumpExists](ZH-TW-UO-Topic-gumps#uo-gumpexists)

[Gump 視窗](ZH-TW-UO-Topic-gumps)

使用一個選擇器或精確的一對 serial/GumpID 檢查伺服器 Gump 是否存在。


<a id="api-uo-gumpobject"></a>
### [UO.GumpObject](ZH-TW-UO-Topic-gumps#uo-gumpobject)

[Gump 視窗](ZH-TW-UO-Topic-gumps)

選擇現有的伺服器口令以供後續呼叫。


<a id="api-uo-infogump"></a>
### [UO.InfoGump](ZH-TW-UO-Topic-diagnostics-introspection#uo-infogump)

[診斷與自省](ZH-TW-UO-Topic-diagnostics-introspection)

開啟伺服器視窗的詳細檢查器：GumpID、序號、位置、尺寸、頁面、按鈕和 ButtonID、文字、輸入欄位和單選按鈕。如果沒有參數，則選擇先前選擇的或最後一個活動的伺服器口令。此參數由 GumpID/serial 解析，然後由列表索引解析。僅-1表示選取/最後一個視窗；其他負數int保留32位ID，例如0x87654321。被檢查的視窗將被選定為 SendGumpSelect(buttonId)。如果沒有合適的窗口，用戶端會報告此情況；該命令不傳回任何內容。

<a id="api-uo-infogumps"></a>
### [UO.InfoGumps](ZH-TW-UO-Topic-diagnostics-introspection#uo-infogumps)

[診斷與自省](ZH-TW-UO-Topic-diagnostics-introspection)

如果沒有參數，則開啟活動伺服器視窗的清單、它們的索引、GumpID、serial 和大小。客戶端內部窗戶不包括在此列表中。 InfoGumps(gump) 形式開啟指定視窗的詳細檢查器，類似 InfoGump(gump)。此列表反映了開啟時的狀態。

<a id="api-uo-isgump"></a>
### [UO.IsGump](ZH-TW-UO-Topic-gumps#uo-isgump)

[Gump 視窗](ZH-TW-UO-Topic-gumps)

檢查是否至少有一台活動伺服器 Gump。


<a id="api-uo-isgumpcanbeclosed"></a>
### [UO.IsGumpCanBeClosed](ZH-TW-UO-Topic-gumps#uo-isgumpcanbeclosed)

[Gump 視窗](ZH-TW-UO-Topic-gumps)

檢查是否允許本機右鍵關閉伺服器gump。


<a id="api-uo-lastgump"></a>
### [UO.LastGump](ZH-TW-UO-Topic-gumps#uo-lastgump)

[Gump 視窗](ZH-TW-UO-Topic-gumps)

讀取所選伺服器口令的一個欄位。使用此腳本選擇的視窗或目前清單的最後一個元素。


<a id="api-uo-menuhookpresent"></a>
### [UO.MenuHookPresent](ZH-TW-UO-Topic-menus-context-menus#uo-menuhookpresent)

[選單與上下文選單](ZH-TW-UO-Topic-menus-context-menus)

讀取已註冊的選單掛鉤的存在。


<a id="api-uo-menupresent"></a>
### [UO.MenuPresent](ZH-TW-UO-Topic-menus-context-menus#uo-menupresent)

[選單與上下文選單](ZH-TW-UO-Topic-menus-context-menus)

MenuPresent直接呼叫WaitingMenu。


<a id="api-uo-numgumpbutton"></a>
### [UO.NumGumpButton](ZH-TW-UO-Topic-gumps#uo-numgumpbutton)

[Gump 視窗](ZH-TW-UO-Topic-gumps)

根據嚴格的視窗索引和確切的 ButtonID 啟動現有的伺服器 Gump 按鈕。


<a id="api-uo-numgumpcheckbox"></a>
### [UO.NumGumpCheckBox](ZH-TW-UO-Topic-gumps#uo-numgumpcheckbox)

[Gump 視窗](ZH-TW-UO-Topic-gumps)

依索引設定伺服器 Gump 中標誌的狀態。


<a id="api-uo-numgumpradiobutton"></a>
### [UO.NumGumpRadiobutton](ZH-TW-UO-Topic-gumps#uo-numgumpradiobutton)

[Gump 視窗](ZH-TW-UO-Topic-gumps)

依索引設定伺服器 Gump 中單選按鈕的狀態。


<a id="api-uo-reqvirtuesgump"></a>
### [UO.ReqVirtuesGump](ZH-TW-UO-Topic-quests-virtues#uo-reqvirtuesgump)

[任務與美德](ZH-TW-UO-Topic-quests-virtues)

請求角色的美德視窗。


<a id="api-uo-selectgump"></a>
### [UO.SelectGump](ZH-TW-UO-Topic-gumps#uo-selectgump)

[Gump 視窗](ZH-TW-UO-Topic-gumps)

選擇現有的伺服器口令以供後續呼叫。


<a id="api-uo-sendgumpselect"></a>
### [UO.SendGumpSelect](ZH-TW-UO-Topic-gumps#uo-sendgumpselect)

[Gump 視窗](ZH-TW-UO-Topic-gumps)

發送所選伺服器口令的 ButtonID。


<a id="api-uo-setgump"></a>
### [UO.SetGump](ZH-TW-UO-Topic-gumps#uo-setgump)

[Gump 視窗](ZH-TW-UO-Topic-gumps)

更改現有伺服器口令的欄位。


<a id="api-uo-waitgump"></a>
### [UO.WaitGump](ZH-TW-UO-Topic-gumps#uo-waitgump)

[Gump 視窗](ZH-TW-UO-Topic-gumps)

註冊對按鈕的一系列一次性回應。腳本立即繼續運作；沒有視窗不會導致 30 秒延遲。


<a id="api-uo-waitgumpcheck"></a>
### [UO.WaitGumpCheck](ZH-TW-UO-Topic-gumps#uo-waitgumpcheck)

[Gump 視窗](ZH-TW-UO-Topic-gumps)

更改目前命令的最多三個複選框字段。


<a id="api-uo-waitgumpentry"></a>
### [UO.WaitGumpEntry](ZH-TW-UO-Topic-gumps#uo-waitgumpentry)

[Gump 視窗](ZH-TW-UO-Topic-gumps)

更改目前命令的最多三個文字輸入欄位。


<a id="api-uo-waitingformenu"></a>
### [UO.WaitingForMenu](ZH-TW-UO-Topic-menus-context-menus#uo-waitingformenu)

[選單與上下文選單](ZH-TW-UO-Topic-menus-context-menus)

所需的伺服器選單出現次數是有限的。


<a id="api-uo-waitingmenu"></a>
### [UO.WaitingMenu](ZH-TW-UO-Topic-menus-context-menus#uo-waitingmenu)

[選單與上下文選單](ZH-TW-UO-Topic-menus-context-menus)

讀取 _world.ServerMenus.Snapshot().Length != 0。


<a id="api-uo-waitmenu"></a>
### [UO.WaitMenu](ZH-TW-UO-Topic-menus-context-menus#uo-waitmenu)

[選單與上下文選單](ZH-TW-UO-Topic-menus-context-menus)

最多註冊三個一次性菜單掛鉤。
