[Українська](Runtime-API-24-Persistent-State) · [Русский](RU-Runtime-API-24-Persistent-State) · [English](EN-Runtime-API-24-Persistent-State) · [Deutsch](DE-Runtime-API-24-Persistent-State) · [Français](FR-Runtime-API-24-Persistent-State) · [Italiano](IT-Runtime-API-24-Persistent-State) · [Español](ES-Runtime-API-24-Persistent-State) · [繁體中文](ZH-TW-Runtime-API-24-Persistent-State) · [日本語](JA-Runtime-API-24-Persistent-State) · [한국어](KO-Runtime-API-24-Persistent-State)

# 運轉時 API — 持久狀態

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-adddir"></a>
### [UO.AddDir](ZH-TW-UO-Topic-movement#uo-adddir)

[運動](ZH-TW-UO-Topic-movement)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-addfigure"></a>
### [UO.AddFigure](ZH-TW-UO-Topic-client-ui#uo-addfigure)

[Client UI](ZH-TW-UO-Topic-client-ui)

將本地人物新增至 ClassicUO 世界地圖並返回其 ID。該數字儲存在客戶端，不會通知遊戲伺服器。


<a id="api-uo-addgate"></a>
### [UO.AddGate](ZH-TW-UO-Topic-magic#uo-addgate)

[魔法](ZH-TW-UO-Topic-magic)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-alarm"></a>
### [UO.Alarm](ZH-TW-UO-Topic-sound-visual-environment#uo-alarm)

[Sound & Visual Environment](ZH-TW-UO-Topic-sound-visual-environment)

將單字 Alarm 列印到本地 ClassicUO 系統日誌。用作腳本中條件發生情況的註解。

<a id="api-uo-alwaysrun"></a>
### [UO.AlwaysRun](ZH-TW-UO-Topic-movement#uo-alwaysrun)

[運動](ZH-TW-UO-Topic-movement)

讀取或變更目前 ClassicUO 設定檔的持續運作設定。


<a id="api-uo-apinameexists"></a>
### [UO.ApiNameExists](ZH-TW-UO-Topic-diagnostics-introspection#uo-apinameexists)

[診斷與自省](ZH-TW-UO-Topic-diagnostics-introspection)

檢查正在呼叫的本機函數名稱的註冊。


<a id="api-uo-apiparameterexists"></a>
### [UO.ApiParameterExists](ZH-TW-UO-Topic-diagnostics-introspection#uo-apiparameterexists)

[診斷與自省](ZH-TW-UO-Topic-diagnostics-introspection)

檢查運行時值或命名物件是否已註冊。


<a id="api-uo-apisignatureexists"></a>
### [UO.ApiSignatureExists](ZH-TW-UO-Topic-diagnostics-introspection#uo-apisignatureexists)

[診斷與自省](ZH-TW-UO-Topic-diagnostics-introspection)

使用給定數量的參數測試名稱的註冊。


<a id="api-uo-arm"></a>
### [UO.Arm](ZH-TW-UO-Topic-character#uo-arm)

[人物](ZH-TW-UO-Topic-character)

恢復先前保存的一組命名的武器和盾牌。


<a id="api-uo-autobuy"></a>
### [UO.AutoBuy](ZH-TW-UO-Topic-shops-vendors#uo-autobuy)

[商店和供應商](ZH-TW-UO-Topic-shops-vendors)

在目前設定檔Bad Newbie的主預設清單中建立、更新或刪除自動購買規則。團隊配置NPC-賣家報價的未來處理；不說買/賣，不開店，也不確認交易。完整程序：[商店列表](ZH-TW-Shop-Lists)。


<a id="api-uo-autobuyex"></a>
### [UO.AutoBuyEx](ZH-TW-UO-Topic-shops-vendors#uo-autobuyex)

[商店和供應商](ZH-TW-UO-Topic-shops-vendors)

在目前設定檔Bad Newbie的主預設清單中建立、更新或刪除自動購買規則。團隊配置NPC-賣家報價的未來處理；不說買/賣，不開店，也不確認交易。完整程序：[商店列表](ZH-TW-Shop-Lists)。


<a id="api-uo-autosell"></a>
### [UO.AutoSell](ZH-TW-UO-Topic-shops-vendors#uo-autosell)

[商店和供應商](ZH-TW-UO-Topic-shops-vendors)

在目前設定檔Bad Newbie的主預設清單中建立、更新或刪除自動銷售規則。團隊配置NPC-賣家報價的未來處理；不說買/賣，不開店，也不確認交易。完整程序：[商店列表](ZH-TW-Shop-Lists)。


<a id="api-uo-bandageself"></a>
### [UO.BandageSelf](ZH-TW-UO-Topic-combat#uo-bandageself)

[戰鬥](ZH-TW-UO-Topic-combat)

將角色放置為UO.Wait目標並使用從背包中選擇的`0x0E21`類型繃帶。該操作由客戶端發送並由伺服器非同步執行。


<a id="api-uo-booksetheader"></a>
### [UO.BookSetHeader](ZH-TW-UO-Topic-books#uo-booksetheader)

[書籍](ZH-TW-UO-Topic-books)

指定開啟的可編輯書籍的標題和作者。


<a id="api-uo-bow"></a>
### [UO.Bow](ZH-TW-UO-Topic-speech-chat#uo-bow)

[語音聊天](ZH-TW-UO-Topic-speech-chat)

透過發送弓角色的動作 GameActions.EmoteAction.


<a id="api-uo-boxhack"></a>
### [UO.BoxHack](ZH-TW-UO-Topic-conversion-compatibility#uo-boxhack)

[轉換與相容性](ZH-TW-UO-Topic-conversion-compatibility)

列印通知，表示 ClassicUO 不需要舊版機用戶端補丁 BoxHack。


<a id="api-uo-buy"></a>
### [UO.Buy](ZH-TW-UO-Topic-shops-vendors#uo-buy)

[商店和供應商](ZH-TW-UO-Topic-shops-vendors)

在目前設定檔Bad Newbie的主預設清單中建立、更新或刪除自動購買規則。團隊配置NPC-賣家報價的未來處理；不說買/賣，不開店，也不確認交易。完整程序：[商店列表](ZH-TW-Shop-Lists)。


<a id="api-uo-canchangename"></a>
### [UO.CanChangeName](ZH-TW-UO-Topic-mobiles#uo-canchangename)

[角色與生物](ZH-TW-UO-Topic-mobiles)

檢查客戶端能夠重新命名 mobile 的已知標誌。


<a id="api-uo-checklag"></a>
### [UO.CheckLag](ZH-TW-UO-Topic-client-connection#uo-checklag)

[客戶端與連線](ZH-TW-UO-Topic-client-connection)

檢查是否在指定時間內收到來自遊戲伺服器的新回應。在網路延遲後繼續腳本之前很方便。


<a id="api-uo-checklos"></a>
### [UO.CheckLOS](ZH-TW-UO-Topic-world-geometry#uo-checklos)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

透過 CheckPortableLineOfSight 檢查兩個地圖點之間的線路的局部通過性。


<a id="api-uo-circletrans"></a>
### [UO.CircleTrans](ZH-TW-UO-Topic-client-ui#uo-circletrans)

[Client UI](ZH-TW-UO-Topic-client-ui)

讀取或更改活動設定檔的透明度圓設定。


<a id="api-uo-clearfigures"></a>
### [UO.ClearFigures](ZH-TW-UO-Topic-client-ui#uo-clearfigures)

[Client UI](ZH-TW-UO-Topic-client-ui)

刪除所有自訂地圖形狀及其運行時條目。


<a id="api-uo-clearinfowindow"></a>
### [UO.ClearInfoWindow](ZH-TW-UO-Topic-client-ui#uo-clearinfowindow)

[Client UI](ZH-TW-UO-Topic-client-ui)

清除客戶端文字視窗的行。


<a id="api-uo-closeuo"></a>
### [UO.CloseUO](ZH-TW-UO-Topic-client-connection#uo-closeuo)

[客戶端與連線](ZH-TW-UO-Topic-client-connection)

透過 Client.Game.Exit 請求當前客戶端應用程式退出。


<a id="api-uo-concolor"></a>
### [UO.ConColor](ZH-TW-UO-Topic-client-ui#uo-concolor)

[Client UI](ZH-TW-UO-Topic-client-ui)

為該腳本運行時的後續系統訊息設定 UO hue。


<a id="api-uo-connect"></a>
### [UO.Connect](ZH-TW-UO-Topic-client-connection#uo-connect)

[客戶端與連線](ZH-TW-UO-Topic-client-connection)

請求連線或重新連線目前客戶端會話。


<a id="api-uo-consoleentryreply"></a>
### [UO.ConsoleEntryReply](ZH-TW-UO-Topic-menus-context-menus#uo-consoleentryreply)

[選單與上下文選單](ZH-TW-UO-Topic-menus-context-menus)

透過 MessageManager.SendServerPromptResponse 以文字回覆活動伺服器提示。


<a id="api-uo-consoleentryunicodereply"></a>
### [UO.ConsoleEntryUnicodeReply](ZH-TW-UO-Topic-menus-context-menus#uo-consoleentryunicodereply)

[選單與上下文選單](ZH-TW-UO-Topic-menus-context-menus)

透過 MessageManager.SendServerPromptResponse 以文字回覆活動伺服器提示。


<a id="api-uo-convertintegertoflags"></a>
### [UO.ConvertIntegerToFlags](ZH-TW-UO-Topic-world-geometry#uo-convertintegertoflags)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

將圖塊標誌的數字遮罩解析為枚舉名稱TileFlag的陣列。


<a id="api-uo-disarm"></a>
### [UO.Disarm](ZH-TW-UO-Topic-character#uo-disarm)

[人物](ZH-TW-UO-Topic-character)

移除手中的武器和盾牌：層1和2。不影響衣物。


<a id="api-uo-disconnect"></a>
### [UO.Disconnect](ZH-TW-UO-Topic-client-connection#uo-disconnect)

[客戶端與連線](ZH-TW-UO-Topic-client-connection)

中斷目前或已安裝的用戶端傳輸並準備重新連線的腳本。


<a id="api-uo-dismount"></a>
### [UO.Dismount](ZH-TW-UO-Topic-character#uo-dismount)

[人物](ZH-TW-UO-Topic-character)

下馬，在背包裡放一個「馬鞍」——一個與馬相關的物體，瞧。

<a id="api-uo-dist"></a>
### [UO.Dist](ZH-TW-UO-Topic-world-geometry#uo-dist)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

計算兩個世界點之間的像元距離：X 和 Y 之間的最大絕對差。


<a id="api-uo-drag"></a>
### [UO.Drag](ZH-TW-UO-Topic-items#uo-drag)

[物品](ZH-TW-UO-Topic-items)

將特定項目提升到遊標處；一個單獨的四參數形式在 Windows 視窗中拖曳滑鼠。


<a id="api-uo-dump"></a>
### [UO.Dump](ZH-TW-UO-Topic-diagnostics-introspection#uo-dump)

[診斷與自省](ZH-TW-UO-Topic-diagnostics-introspection)

列印客戶端已知的物件的診斷快照。


<a id="api-uo-dye"></a>
### [UO.Dye](ZH-TW-UO-Topic-items#uo-dye)

[物品](ZH-TW-UO-Topic-items)

使用轉移的著色項；第二個參數預設物件UO.Wait-target。


<a id="api-uo-emoteaction"></a>
### [UO.EmoteAction](ZH-TW-UO-Topic-speech-chat#uo-emoteaction)

[語音聊天](ZH-TW-UO-Topic-speech-chat)

將角色動作/動畫字串名稱傳送到GameActions.EmoteAction。


<a id="api-uo-euo2id"></a>
### [UO.EUO2ID](ZH-TW-UO-Topic-conversion-compatibility#uo-euo2id)

[轉換與相容性](ZH-TW-UO-Topic-conversion-compatibility)

以 A=0 解碼基數 26 中的 EasyUO 文字表示法。


<a id="api-uo-euo2inj"></a>
### [UO.EUO2Inj](ZH-TW-UO-Topic-conversion-compatibility#uo-euo2inj)

[轉換與相容性](ZH-TW-UO-Topic-conversion-compatibility)

以 A=0 解碼基數 26 中的 EasyUO 文字表示法。


<a id="api-uo-exists"></a>
### [UO.Exists](ZH-TW-UO-Topic-items#uo-exists)

[物品](ZH-TW-UO-Topic-items)

檢查客戶端本地世界中是否存在未刪除的物件。


<a id="api-uo-extendedinfo"></a>
### [UO.ExtendedInfo](ZH-TW-UO-Topic-diagnostics-introspection#uo-extendedinfo)

[診斷與自省](ZH-TW-UO-Topic-diagnostics-introspection)

傳回目前客戶端連線配置的四個欄位。


<a id="api-uo-fillinfowindow"></a>
### [UO.FillInfoWindow](ZH-TW-UO-Topic-client-ui#uo-fillinfowindow)

[Client UI](ZH-TW-UO-Topic-client-ui)

向文字視窗新增一行並顯示它。


<a id="api-uo-fillnewwindow"></a>
### [UO.FillNewWindow](ZH-TW-UO-Topic-client-ui#uo-fillnewwindow)

[Client UI](ZH-TW-UO-Topic-client-ui)

清除文字窗口，添加一行並顯示它。


<a id="api-uo-filterspeech"></a>
### [UO.FilterSpeech](ZH-TW-UO-Topic-speech-chat#uo-filterspeech)

[語音聊天](ZH-TW-UO-Topic-speech-chat)

啟用或停用客戶端語音過濾器。


<a id="api-uo-filterweather"></a>
### [UO.FilterWeather](ZH-TW-UO-Topic-sound-visual-environment#uo-filterweather)

[Sound & Visual Environment](ZH-TW-UO-Topic-sound-visual-environment)

啟用或停用客戶端天氣過濾器。


<a id="api-uo-fixtalk"></a>
### [UO.FixTalk](ZH-TW-UO-Topic-speech-chat#uo-fixtalk)

[語音聊天](ZH-TW-UO-Topic-speech-chat)

列印通知，表示 ClassicUO 不需要舊版機用戶端補丁 FixTalk。


<a id="api-uo-flying"></a>
### [UO.Flying](ZH-TW-UO-Topic-character#uo-flying)

[人物](ZH-TW-UO-Topic-character)

檢查角色當前是否正在飛行。 Gargoyle 通常需要這樣做：例如，在開始航線之前或要求啟用航班之前。回答「我的角色現在在飛嗎？」的問題沒有爭論。此命令僅讀取狀態：它不會啟用角色飛行、著陸或移動。


<a id="api-uo-fontcolor"></a>
### [UO.FontColor](ZH-TW-UO-Topic-client-ui#uo-fontcolor)

[Client UI](ZH-TW-UO-Topic-client-ui)

將 hue 設定為此腳本的後續本地 UO.UOAMessage。不改變角色的語音顏色、正常UO.Print、InfoFindList或IDE主題。


<a id="api-uo-forget"></a>
### [UO.Forget](ZH-TW-UO-Topic-items#uo-forget)

[物品](ZH-TW-UO-Topic-items)

如果沒有訊息，則從運行時物件中刪除儲存的名稱。


<a id="api-uo-foundedparamid"></a>
### [UO.FoundedParamId](ZH-TW-UO-Topic-journal#uo-foundedparamid)

[Journal](ZH-TW-UO-Topic-journal)

傳回符合的搜尋模式替代項的編號。


<a id="api-uo-frozen"></a>
### [UO.Frozen](ZH-TW-UO-Topic-character#uo-frozen)

[人物](ZH-TW-UO-Topic-character)

檢查客戶端已知的角色麻痺標誌。


<a id="api-uo-funrunning"></a>
### [UO.FunRunning](ZH-TW-UO-Topic-scripts-runtime#uo-funrunning)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

檢查是否執行已註冊的指定名稱的C#回呼。結果1啟用手動暫停；完成或取消的任務給出0。


<a id="api-uo-gameserveripstring"></a>
### [UO.GameServerIPString](ZH-TW-UO-Topic-client-connection#uo-gameserveripstring)

[客戶端與連線](ZH-TW-UO-Topic-client-connection)

從客戶端的全域設定讀取配置的伺服器位址。


<a id="api-uo-getaltname"></a>
### [UO.GetAltName](ZH-TW-UO-Topic-items#uo-getaltname)

[物品](ZH-TW-UO-Topic-items)

讀取客戶已知的角色頭銜：例如姓名後的職業或簽名。


<a id="api-uo-getautobuydelay"></a>
### [UO.GetAutoBuyDelay](ZH-TW-UO-Topic-shops-vendors#uo-getautobuydelay)

[商店和供應商](ZH-TW-UO-Topic-shops-vendors)

從客戶檔案中讀取當前的自動購買延遲。


<a id="api-uo-getautoselldelay"></a>
### [UO.GetAutoSellDelay](ZH-TW-UO-Topic-shops-vendors#uo-getautoselldelay)

[商店和供應商](ZH-TW-UO-Topic-shops-vendors)

從客戶檔案中讀取當前的自動銷售延遲。


<a id="api-uo-getbuffbarinfo"></a>
### [UO.GetBuffBarInfo](ZH-TW-UO-Topic-buffs-effects#uo-getbuffbarinfo)

[增益與效果](ZH-TW-UO-Topic-buffs-effects)

傳回目前角色的增益圖示的快照。


<a id="api-uo-getcliloc"></a>
### [UO.GetCliloc](ZH-TW-UO-Topic-localization#uo-getcliloc)

[本地化](ZH-TW-UO-Topic-localization)

從OPL讀取完成的物件屬性文字。 GetTooltip 和 GetCliloc 是同義詞。


<a id="api-uo-getclilocbyid"></a>
### [UO.GetClilocByID](ZH-TW-UO-Topic-localization#uo-getclilocbyid)

[本地化](ZH-TW-UO-Topic-localization)

從遊戲檔案翻譯 cliloc 模板並替換傳遞的參數。


<a id="api-uo-getcolor"></a>
### [UO.GetColor](ZH-TW-UO-Topic-items#uo-getcolor)

[物品](ZH-TW-UO-Topic-items)

讀取 hue 物件並將其格式化為十六進位字串。


<a id="api-uo-getcontent"></a>
### [UO.GetContent](ZH-TW-UO-Topic-containers#uo-getcontent)

[容器](ZH-TW-UO-Topic-containers)

直接讀取地面上貨櫃或裝載物品的內容。


<a id="api-uo-getdex"></a>
### [UO.GetDex](ZH-TW-UO-Topic-character#uo-getdex)

[人物](ZH-TW-UO-Topic-character)

讀取角色目前的敏捷度（Dexterity，DEX）。


<a id="api-uo-getdir"></a>
### [UO.GetDir](ZH-TW-UO-Topic-movement#uo-getdir)

[運動](ZH-TW-UO-Topic-movement)

從客戶端模型讀取字元方向。


<a id="api-uo-geteasyuo"></a>
### [UO.GetEasyUO](ZH-TW-UO-Topic-profiles-configuration#uo-geteasyuo)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

從使用者的 Windows 登錄檔 EasyUO 讀取字串。


<a id="api-uo-getflags"></a>
### [UO.GetFlags](ZH-TW-UO-Topic-items#uo-getflags)

[物品](ZH-TW-UO-Topic-items)

從本地已知物件讀取 Entity.Flags 位元遮罩。


<a id="api-uo-getflying"></a>
### [UO.GetFlying](ZH-TW-UO-Topic-character-Part-2#uo-getflying)

[人物](ZH-TW-UO-Topic-character)

檢查角色當前是否正在飛行。 Gargoyle 通常需要這樣做：例如，在開始航線之前或要求啟用航班之前。回答「我的角色現在在飛嗎？」的問題沒有爭論。此命令僅讀取狀態：它不會啟用角色飛行、著陸或移動。


<a id="api-uo-getfrozen"></a>
### [UO.GetFrozen](ZH-TW-UO-Topic-character-Part-2#uo-getfrozen)

[人物](ZH-TW-UO-Topic-character)

檢查客戶端已知的角色麻痺標誌。


<a id="api-uo-getgraphic"></a>
### [UO.GetGraphic](ZH-TW-UO-Topic-items#uo-getgraphic)

[物品](ZH-TW-UO-Topic-items)

讀取項目的 graphic 或字元的 body 並以十六進位文字傳回。


<a id="api-uo-getinfo"></a>
### [UO.GetInfo](ZH-TW-UO-Topic-diagnostics-introspection#uo-getinfo)

[診斷與自省](ZH-TW-UO-Topic-diagnostics-introspection)

僅傳回確切字元選擇器的字元名稱。


<a id="api-uo-getint"></a>
### [UO.GetInt](ZH-TW-UO-Topic-character-Part-2#uo-getint)

[人物](ZH-TW-UO-Topic-character)

讀取角色當前智力（Intelligence，INT）。


<a id="api-uo-getlocked"></a>
### [UO.GetLocked](ZH-TW-UO-Topic-items#uo-getlocked)

[物品](ZH-TW-UO-Topic-items)

檢查mobile麻痺。


<a id="api-uo-getmapcell"></a>
### [UO.GetMapCell](ZH-TW-UO-Topic-world-geometry#uo-getmapcell)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

在一個地圖方塊中讀取graphic、高度和土地標誌。


<a id="api-uo-getmobile"></a>
### [UO.GetMobile](ZH-TW-UO-Topic-mobiles#uo-getmobile)

[角色與生物](ZH-TW-UO-Topic-mobiles)

一一收集屬性的緊湊記錄ID。


<a id="api-uo-getmobiles"></a>
### [UO.GetMobiles](ZH-TW-UO-Topic-mobiles#uo-getmobiles)

[角色與生物](ZH-TW-UO-Topic-mobiles)

取得匹配載入字元/NPC的陣列ID。當腳本需要檢查多個目標、選擇自己的目標、計算環境或在操作之前新增自己的條件時，需要使用它。


<a id="api-uo-getname"></a>
### [UO.GetName](ZH-TW-UO-Topic-items#uo-getname)

[物品](ZH-TW-UO-Topic-items)

讀取客戶已知的物品或角色的名稱。


<a id="api-uo-getparalisa"></a>
### [UO.GetParalisa](ZH-TW-UO-Topic-character-Part-2#uo-getparalisa)

[人物](ZH-TW-UO-Topic-character)

檢查客戶端已知的角色麻痺標誌。


<a id="api-uo-getparalysed"></a>
### [UO.GetParalysed](ZH-TW-UO-Topic-character-Part-2#uo-getparalysed)

[人物](ZH-TW-UO-Topic-character)

檢查客戶端已知的角色麻痺標誌。


<a id="api-uo-getparalyzed"></a>
### [UO.GetParalyzed](ZH-TW-UO-Topic-character-Part-2#uo-getparalyzed)

[人物](ZH-TW-UO-Topic-character)

檢查客戶端已知的角色麻痺標誌。


<a id="api-uo-getparent"></a>
### [UO.GetParent](ZH-TW-UO-Topic-containers#uo-getparent)

[容器](ZH-TW-UO-Topic-containers)

讀取該項目的直接父項。


<a id="api-uo-getprice"></a>
### [UO.GetPrice](ZH-TW-UO-Topic-shops-vendors#uo-getprice)

[商店和供應商](ZH-TW-UO-Topic-shops-vendors)

讀取客戶端已知的 serial 商品的 Item.Price。


<a id="api-uo-getquantity"></a>
### [UO.GetQuantity](ZH-TW-UO-Topic-items#uo-getquantity)

[物品](ZH-TW-UO-Topic-items)

讀取一個項目堆疊中的單位數量。


<a id="api-uo-getquestarrow"></a>
### [UO.GetQuestArrow](ZH-TW-UO-Topic-quests-virtues#uo-getquestarrow)

[任務與美德](ZH-TW-UO-Topic-quests-virtues)

讀取伺服器任務箭頭的位置。允許腳本知道從伺服器接收的箭頭指向哪裡；它不讀取命令Track。


<a id="api-uo-getresist"></a>
### [UO.GetResist](ZH-TW-UO-Topic-character-Part-2#uo-getresist)

[人物](ZH-TW-UO-Topic-character)

使用數字或字串選擇器讀取角色的阻力之一。


<a id="api-uo-getrun"></a>
### [UO.GetRun](ZH-TW-UO-Topic-movement#uo-getrun)

[運動](ZH-TW-UO-Topic-movement)

檢查最後已知方向 mobile 上的運行標誌。


<a id="api-uo-getstatlockstate"></a>
### [UO.GetStatLockState](ZH-TW-UO-Topic-character-Part-3#uo-getstatlockstate)

[人物](ZH-TW-UO-Topic-character)

讀取局部特徵變化模式。


<a id="api-uo-getstr"></a>
### [UO.GetStr](ZH-TW-UO-Topic-character-Part-3#uo-getstr)

[人物](ZH-TW-UO-Topic-character)

讀取角色目前功率（Strength、Str）。


<a id="api-uo-getsurfacez"></a>
### [UO.GetSurfaceZ](ZH-TW-UO-Topic-world-geometry#uo-getsurfacez)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

讀取單元格中地面的平均高度。


<a id="api-uo-gettitle"></a>
### [UO.GetTitle](ZH-TW-UO-Topic-character-Part-3#uo-gettitle)

[人物](ZH-TW-UO-Topic-character)

讀取客戶已知的角色頭銜：例如姓名後的職業或簽名。


<a id="api-uo-gettooltip"></a>
### [UO.GetTooltip](ZH-TW-UO-Topic-items#uo-gettooltip)

[物品](ZH-TW-UO-Topic-items)

從OPL讀取完成的物件屬性文字。 GetTooltip 和 GetCliloc 是同義詞。


<a id="api-uo-gettooltiprec"></a>
### [UO.GetTooltipRec](ZH-TW-UO-Topic-items#uo-gettooltiprec)

[物品](ZH-TW-UO-Topic-items)

讀取結構化屬性：cliloc ID 和每個條目的參數OPL。


<a id="api-uo-getusercodepage"></a>
### [UO.GetUserCodepage](ZH-TW-UO-Topic-localization#uo-getusercodepage)

[本地化](ZH-TW-UO-Topic-localization)

返回 Encoding.Default.CodePage 而不讀取設定檔設定。


<a id="api-uo-getword"></a>
### [UO.GetWord](ZH-TW-UO-Topic-files-json-data#uo-getword)

[檔案/JSON/資料](ZH-TW-UO-Topic-files-json-data)

從文字中取得單字或欄位。對於解析座標、優先列表或已儲存的腳本設定很有用。


<a id="api-uo-ground"></a>
### [UO.Ground](ZH-TW-UO-Topic-containers#uo-ground)

[容器](ZH-TW-UO-Topic-containers)

傳回搜尋容器參數或傳送目的地的特殊土地指示符。


<a id="api-uo-help"></a>
### [UO.Help](ZH-TW-UO-Topic-diagnostics-introspection#uo-help)

[診斷與自省](ZH-TW-UO-Topic-diagnostics-introspection)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-helprequest"></a>
### [UO.HelpRequest](ZH-TW-UO-Topic-client-ui#uo-helprequest)

[Client UI](ZH-TW-UO-Topic-client-ui)

請求伺服器幫助選單。


<a id="api-uo-hex2int"></a>
### [UO.Hex2Int](ZH-TW-UO-Topic-conversion-compatibility#uo-hex2int)

[轉換與相容性](ZH-TW-UO-Topic-conversion-compatibility)

將數值或數字文字轉換為 int。


<a id="api-uo-http-body"></a>
### [UO.HTTP_Body](ZH-TW-UO-Topic-http#uo-http_body)

[HTTP](ZH-TW-UO-Topic-http)

讀取該腳本最後一個HTTP回應的文字。例如，在 HTTP_Get 之後，您可以使用設定解析 JSON 或將服務的回應與預期字串進行比較。閱讀本身不去網路。


<a id="api-uo-http-get"></a>
### [UO.HTTP_Get](ZH-TW-UO-Topic-http#uo-http_get)

[HTTP](ZH-TW-UO-Topic-http)

在 HTTP/HTTPS 上載入資料。適合從您的服務讀取設定或接收檔案；不管理遊戲連線或執行下載的程式碼。


<a id="api-uo-http-header"></a>
### [UO.HTTP_Header](ZH-TW-UO-Topic-http#uo-http_header)

[HTTP](ZH-TW-UO-Topic-http)

讀取該腳本最後一個HTTP回應的標頭：例如Content-Type，以找出宣告的資料格式。這不是回應正文、請求標頭或數字代碼HTTP。


<a id="api-uo-http-post"></a>
### [UO.HTTP_Post](ZH-TW-UO-Topic-http#uo-http_post)

[HTTP](ZH-TW-UO-Topic-http)

使用 POST 方法將文字傳送至其 HTTP 服務並回傳回應文字。例如，腳本可以報告路線停靠點。這不是現成的 Telegram/Discord 命令：它們的協定、授權和請求格式需要單獨的支援。


<a id="api-uo-info"></a>
### [UO.Info](ZH-TW-UO-Topic-diagnostics-introspection#uo-info)

[診斷與自省](ZH-TW-UO-Topic-diagnostics-introspection)

如果沒有參數，則啟用本地定位以選擇已載入的項目或角色。選擇後，C#物件資訊視窗開啟並顯示日誌中的資訊。 Info(serial) 表單立即在日誌中顯示有關指定物件的文本，且不開啟檢查器。如果互動式選擇不可用，則不帶參數的形式使用lasttarget。對於土地和靜態瓷磚，請使用InfoTile。

<a id="api-uo-infocolor"></a>
### [UO.InfoColor](ZH-TW-UO-Topic-diagnostics-introspection#uo-infocolor)

[診斷與自省](ZH-TW-UO-Topic-diagnostics-introspection)

以十六進位 0xHHHH 記錄物件的顏色。如果沒有參數，則使用lasttarget；沒有傳回值。

<a id="api-uo-inj2euo"></a>
### [UO.Inj2EUO](ZH-TW-UO-Topic-conversion-compatibility#uo-inj2euo)

[轉換與相容性](ZH-TW-UO-Topic-conversion-compatibility)

對於 EasyUO，使用字母 A..Z 編碼32位數serial。


<a id="api-uo-inparty"></a>
### [UO.InParty](ZH-TW-UO-Topic-party#uo-inparty)

[隊伍](ZH-TW-UO-Topic-party)

根據客戶端的聚會狀態檢查目前群組是否存在。


<a id="api-uo-int"></a>
### [UO.Int](ZH-TW-UO-Topic-character-Part-3#uo-int)

[人物](ZH-TW-UO-Topic-character)

讀取角色當前智力（Intelligence，INT）。


<a id="api-uo-int2hex"></a>
### [UO.Int2Hex](ZH-TW-UO-Topic-conversion-compatibility#uo-int2hex)

[轉換與相容性](ZH-TW-UO-Topic-conversion-compatibility)

將 int 格式化為十六進位 serial 字串。


<a id="api-uo-invitetoparty"></a>
### [UO.InviteToParty](ZH-TW-UO-Topic-party#uo-invitetoparty)

[隊伍](ZH-TW-UO-Topic-party)

請求角色加入群組的邀請。


<a id="api-uo-isfemale"></a>
### [UO.IsFemale](ZH-TW-UO-Topic-character-Part-3#uo-isfemale)

[人物](ZH-TW-UO-Topic-character)

檢查女性性別屬性mobile。


<a id="api-uo-isflying"></a>
### [UO.IsFlying](ZH-TW-UO-Topic-character-Part-3#uo-isflying)

[人物](ZH-TW-UO-Topic-character)

檢查角色當前是否正在飛行。 Gargoyle 通常需要這樣做：例如，在開始航線之前或要求啟用航班之前。回答「我的角色現在在飛嗎？」的問題沒有爭論。此命令僅讀取狀態：它不會啟用角色飛行、著陸或移動。


<a id="api-uo-isfrozen"></a>
### [UO.IsFrozen](ZH-TW-UO-Topic-character-Part-3#uo-isfrozen)

[人物](ZH-TW-UO-Topic-character)

檢查客戶端已知的角色麻痺標誌。


<a id="api-uo-ishouse"></a>
### [UO.IsHouse](ZH-TW-UO-Topic-multis-houses#uo-ishouse)

[多用途住宅](ZH-TW-UO-Topic-multis-houses)

檢查加載物的多重標誌：房屋、船或其他多重結構。


<a id="api-uo-ismovable"></a>
### [UO.IsMovable](ZH-TW-UO-Topic-items#uo-ismovable)

[物品](ZH-TW-UO-Topic-items)

使用經典 UO 選擇規則檢查已知項目的可移植性的本地跡象。


<a id="api-uo-isparalysed"></a>
### [UO.IsParalysed](ZH-TW-UO-Topic-character-Part-3#uo-isparalysed)

[人物](ZH-TW-UO-Topic-character)

檢查客戶端已知的角色麻痺標誌。


<a id="api-uo-isparalyzed"></a>
### [UO.IsParalyzed](ZH-TW-UO-Topic-character-Part-3#uo-isparalyzed)

[人物](ZH-TW-UO-Topic-character)

檢查客戶端已知的角色麻痺標誌。


<a id="api-uo-isrunning"></a>
### [UO.IsRunning](ZH-TW-UO-Topic-movement#uo-isrunning)

[運動](ZH-TW-UO-Topic-movement)

檢查最後已知方向 mobile 上的運行標誌。


<a id="api-uo-isyellowhits"></a>
### [UO.IsYellowHits](ZH-TW-UO-Topic-character-Part-3#uo-isyellowhits)

[人物](ZH-TW-UO-Topic-character)

檢查黃色生命條標誌 mobile。


<a id="api-uo-keypress"></a>
### [UO.KeyPress](ZH-TW-UO-Topic-mouse-keyboard#uo-keypress)

[滑鼠與鍵盤](ZH-TW-UO-Topic-mouse-keyboard)

合成一次或多次虛擬按鍵操作。


<a id="api-uo-launch"></a>
### [UO.Launch](ZH-TW-UO-Topic-scripts-runtime#uo-launch)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-light"></a>
### [UO.Light](ZH-TW-UO-Topic-sound-visual-environment#uo-light)

[Sound & Visual Environment](ZH-TW-UO-Topic-sound-visual-environment)

局部設定客戶端的整體照明。


<a id="api-uo-lineid"></a>
### [UO.LineID](ZH-TW-UO-Topic-journal#uo-lineid)

[Journal](ZH-TW-UO-Topic-journal)

返回所選日記條目作者的數字 serial。


<a id="api-uo-lineindex"></a>
### [UO.LineIndex](ZH-TW-UO-Topic-journal#uo-lineindex)

[Journal](ZH-TW-UO-Topic-journal)

如果所選條目仍儲存在日誌中，則傳回該條目的目前索引。


<a id="api-uo-linename"></a>
### [UO.LineName](ZH-TW-UO-Topic-journal#uo-linename)

[Journal](ZH-TW-UO-Topic-journal)

返回所選日記條目的作者姓名。


<a id="api-uo-losoptions"></a>
### [UO.LOSOptions](ZH-TW-UO-Topic-world-geometry-Part-2#uo-losoptions)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

讀取或保存本機選項掩碼 LOS runtime.


<a id="api-uo-mfgi"></a>
### [UO.MFGI](ZH-TW-UO-Topic-search-Part-2#uo-mfgi)

[搜尋](ZH-TW-UO-Topic-search)

列印目前搜尋結果清單。


<a id="api-uo-mobilecanberenamed"></a>
### [UO.MobileCanBeRenamed](ZH-TW-UO-Topic-mobiles#uo-mobilecanberenamed)

[角色與生物](ZH-TW-UO-Topic-mobiles)

檢查客戶端能夠重新命名 mobile 的已知標誌。


<a id="api-uo-morph"></a>
### [UO.Morph](ZH-TW-UO-Topic-client-ui#uo-morph)

[Client UI](ZH-TW-UO-Topic-client-ui)

本地更改目前角色的graphic。


<a id="api-uo-msg"></a>
### [UO.Msg](ZH-TW-UO-Topic-speech-chat#uo-msg)

[語音聊天](ZH-TW-UO-Topic-speech-chat)

顯示有​​關腳本進度或停止條件的本機訊息。你可以看到它，而不是其他玩家。


<a id="api-uo-opendoor"></a>
### [UO.OpenDoor](ZH-TW-UO-Topic-movement-Part-2#uo-opendoor)

[運動](ZH-TW-UO-Topic-movement)

請求為角色打開門。


<a id="api-uo-paralyzed"></a>
### [UO.Paralyzed](ZH-TW-UO-Topic-character-Part-4#uo-paralyzed)

[人物](ZH-TW-UO-Topic-character)

檢查客戶端已知的角色麻痺標誌。


<a id="api-uo-partyacceptinvite"></a>
### [UO.PartyAcceptInvite](ZH-TW-UO-Topic-party#uo-partyacceptinvite)

[隊伍](ZH-TW-UO-Topic-party)

接受已儲存的群組邀請。


<a id="api-uo-partycanlootme"></a>
### [UO.PartyCanLootMe](ZH-TW-UO-Topic-party#uo-partycanlootme)

[隊伍](ZH-TW-UO-Topic-party)

更改是否允許隊伍成員從屍體上移除物品。


<a id="api-uo-partydeclineinvite"></a>
### [UO.PartyDeclineInvite](ZH-TW-UO-Topic-party#uo-partydeclineinvite)

[隊伍](ZH-TW-UO-Topic-party)

拒絕已儲存的群組邀請。


<a id="api-uo-partyleave"></a>
### [UO.PartyLeave](ZH-TW-UO-Topic-party#uo-partyleave)

[隊伍](ZH-TW-UO-Topic-party)

請求當前角色離開隊伍。


<a id="api-uo-picking"></a>
### [UO.Picking](ZH-TW-UO-Topic-items-Part-2#uo-picking)

[物品](ZH-TW-UO-Topic-items)

檢查客戶端的遊標是否被拾取的項目佔據。


<a id="api-uo-playwav"></a>
### [UO.PlayWav](ZH-TW-UO-Topic-sound-visual-environment#uo-playwav)

[Sound & Visual Environment](ZH-TW-UO-Topic-sound-visual-environment)

播放本地音訊檔案。


<a id="api-uo-predictedx"></a>
### [UO.PredictedX](ZH-TW-UO-Topic-movement-Part-2#uo-predictedx)

[運動](ZH-TW-UO-Topic-movement)

在角色已排隊的步驟之後讀取預測的 X 座標。


<a id="api-uo-predictedy"></a>
### [UO.PredictedY](ZH-TW-UO-Topic-movement-Part-2#uo-predictedy)

[運動](ZH-TW-UO-Topic-movement)

在角色已排隊的步驟之後讀取預測的 Y 座標。


<a id="api-uo-predictedz"></a>
### [UO.PredictedZ](ZH-TW-UO-Topic-movement-Part-2#uo-predictedz)

[運動](ZH-TW-UO-Topic-movement)

在角色已經排隊的步驟之後讀取預測的 Z 高度。


<a id="api-uo-press"></a>
### [UO.Press](ZH-TW-UO-Topic-mouse-keyboard#uo-press)

[滑鼠與鍵盤](ZH-TW-UO-Topic-mouse-keyboard)

合成一次或多次虛擬按鍵操作。


<a id="api-uo-proxyip"></a>
### [UO.ProxyIP](ZH-TW-UO-Topic-proxy#uo-proxyip)

[代理伺服器](ZH-TW-UO-Topic-proxy)

讀取目前設定檔的代理位址以在連接之前驗證所選路由。


<a id="api-uo-proxyport"></a>
### [UO.ProxyPort](ZH-TW-UO-Topic-proxy#uo-proxyport)

[代理伺服器](ZH-TW-UO-Topic-proxy)

讀取目前設定檔的代理埠以檢查位址/連接埠對。


<a id="api-uo-questrequest"></a>
### [UO.QuestRequest](ZH-TW-UO-Topic-quests-virtues#uo-questrequest)

[任務與美德](ZH-TW-UO-Topic-quests-virtues)

請求伺服器任務選單。


<a id="api-uo-random"></a>
### [UO.Random](ZH-TW-UO-Topic-files-json-data#uo-random)

[檔案/JSON/資料](ZH-TW-UO-Topic-files-json-data)

傳回一個隨機整數。新形式 UO.Random(min, max) 選擇從最小值到最大值（含）的數字。保留之前的形式UO.Random(max)：它從0到max−1進行選擇。結果可以儲存在變數中並用作延遲、座標、索引或條件。


<a id="api-uo-rename"></a>
### [UO.Rename](ZH-TW-UO-Topic-mobiles#uo-rename)

[角色與生物](ZH-TW-UO-Topic-mobiles)

請求更改角色/寵物名稱。


<a id="api-uo-renamemobile"></a>
### [UO.RenameMobile](ZH-TW-UO-Topic-mobiles#uo-renamemobile)

[角色與生物](ZH-TW-UO-Topic-mobiles)

請求更改角色/寵物名稱。


<a id="api-uo-requeststats"></a>
### [UO.RequestStats](ZH-TW-UO-Topic-character-Part-4#uo-requeststats)

[人物](ZH-TW-UO-Topic-character)

透過serial請求角色狀態。


<a id="api-uo-resend"></a>
### [UO.Resend](ZH-TW-UO-Topic-client-connection#uo-resend)

[客戶端與連線](ZH-TW-UO-Topic-client-connection)

發送重新同步世界的請求。


<a id="api-uo-salute"></a>
### [UO.Salute](ZH-TW-UO-Topic-speech-chat#uo-salute)

[語音聊天](ZH-TW-UO-Topic-speech-chat)

請求問候動畫。


<a id="api-uo-scanint"></a>
### [UO.ScanInt](ZH-TW-UO-Topic-conversion-compatibility#uo-scanint)

[轉換與相容性](ZH-TW-UO-Topic-conversion-compatibility)

尋找字串中第一個帶符號的double/十六進位數字，從位置開始。


<a id="api-uo-set"></a>
### [UO.Set](ZH-TW-UO-Topic-profiles-configuration#uo-set)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

更改三個舊設定之一。


<a id="api-uo-setarextparams"></a>
### [UO.SetARExtParams](ZH-TW-UO-Topic-character-Part-4#uo-setarextparams)

[人物](ZH-TW-UO-Topic-character)

指定分片清單中的伺服器和用於後續登入的字元。當腳本需要由同一帳戶的某個角色重新連結時很有用。


<a id="api-uo-setarm"></a>
### [UO.SetArm](ZH-TW-UO-Topic-character-Part-4#uo-setarm)

[人物](ZH-TW-UO-Topic-character)

記得命名集中當前的武器和盾牌。


<a id="api-uo-setautobuydelay"></a>
### [UO.SetAutoBuyDelay](ZH-TW-UO-Topic-shops-vendors#uo-setautobuydelay)

[商店和供應商](ZH-TW-UO-Topic-shops-vendors)

設定自動購買延遲並儲存目前設定檔。


<a id="api-uo-setautoselldelay"></a>
### [UO.SetAutoSellDelay](ZH-TW-UO-Topic-shops-vendors#uo-setautoselldelay)

[商店和供應商](ZH-TW-UO-Topic-shops-vendors)

設定自動銷售延遲並儲存目前設定檔。


<a id="api-uo-setbadlocation"></a>
### [UO.SetBadLocation](ZH-TW-UO-Topic-search-Part-2#uo-setbadlocation)

[搜尋](ZH-TW-UO-Topic-search)

將 X/Y 加入以下路線 MoveXY、NewMoveXY、MoveXYZ、PMove 和請求 GetPathArray/GetPathArray3D 的禁止單元格清單中。


<a id="api-uo-setcatchbag"></a>
### [UO.SetCatchBag](ZH-TW-UO-Topic-containers#uo-setcatchbag)

[容器](ZH-TW-UO-Topic-containers)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-setdefault"></a>
### [UO.SetDefault](ZH-TW-UO-Topic-profiles-configuration#uo-setdefault)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

在運行時狀態儲存命名別名serial。


<a id="api-uo-seteasyuo"></a>
### [UO.SetEasyUO](ZH-TW-UO-Topic-profiles-configuration#uo-seteasyuo)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

將字串值寫入 Windows 登錄檔 EasyUO。


<a id="api-uo-setevent"></a>
### [UO.SetEvent](ZH-TW-UO-Topic-scripts-runtime#uo-setevent)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

啟用或停用對角色狀態變化的監控，並允許您選擇一次性或重複反應。例如，您可以在死亡後取消一次剩餘目標，或收到有關耐力不足的警告。處理程序與條件分開指定；主腳本應該繼續執行UO.Wait。


<a id="api-uo-seteventproc"></a>
### [UO.SetEventProc](ZH-TW-UO-Topic-scripts-runtime#uo-seteventproc)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

指定當觀察到的狀態改變時客戶端將運作的過程：例如，當生命值遺失、法力變化或出現新的mobile時。讓您將反應與主循環分開。註冊本身不運行任何東西：主腳本必須保持活動狀態； C#-控制點，WaitAsync和UO.Wait處理事件。


<a id="api-uo-setrec"></a>
### [UO.SetRec](ZH-TW-UO-Topic-record-playback#uo-setrec)

[錄音/回放](ZH-TW-UO-Topic-record-playback)

準備記錄下一個舊命令UO。


<a id="api-uo-setseason"></a>
### [UO.SetSeason](ZH-TW-UO-Topic-sound-visual-environment#uo-setseason)

[Sound & Visual Environment](ZH-TW-UO-Topic-sound-visual-environment)

局部更改顯示的季節。


<a id="api-uo-setshowz"></a>
### [UO.SetShowZ](ZH-TW-UO-Topic-client-ui#uo-setshowz)

[Client UI](ZH-TW-UO-Topic-client-ui)

更改本地標誌showZ運行時。


<a id="api-uo-setsilentmode"></a>
### [UO.SetSilentMode](ZH-TW-UO-Topic-client-ui#uo-setsilentmode)

[Client UI](ZH-TW-UO-Topic-client-ui)

更改本地標誌SilentMode運行時。


<a id="api-uo-setstatlockstate"></a>
### [UO.SetStatLockState](ZH-TW-UO-Topic-character-Part-4#uo-setstatlockstate)

[人物](ZH-TW-UO-Topic-character)

請求更改特徵模式。


<a id="api-uo-setstatstate"></a>
### [UO.SetStatState](ZH-TW-UO-Topic-character-Part-4#uo-setstatstate)

[人物](ZH-TW-UO-Topic-character)

請求更改特徵模式。


<a id="api-uo-shardname"></a>
### [UO.ShardName](ZH-TW-UO-Topic-client-connection#uo-shardname)

[客戶端與連線](ZH-TW-UO-Topic-client-connection)

讀取分片名稱。


<a id="api-uo-shutdownwindows"></a>
### [UO.ShutdownWindows](ZH-TW-UO-Topic-conversion-compatibility#uo-shutdownwindows)

[轉換與相容性](ZH-TW-UO-Topic-conversion-compatibility)

始終拒絕透過腳本關閉 Windows 的嘗試。


<a id="api-uo-snap"></a>
### [UO.Snap](ZH-TW-UO-Topic-client-ui#uo-snap)

[Client UI](ZH-TW-UO-Topic-client-ui)

儲存客戶端圖形視窗的快照。


<a id="api-uo-snoop"></a>
### [UO.Snoop](ZH-TW-UO-Topic-skills#uo-snoop)

[技能](ZH-TW-UO-Topic-skills)

使用容器/對象，通常請求將其開啟。


<a id="api-uo-sound"></a>
### [UO.Sound](ZH-TW-UO-Topic-sound-visual-environment#uo-sound)

[Sound & Visual Environment](ZH-TW-UO-Topic-sound-visual-environment)

從客戶端資源在 ID 上播放聲音。


<a id="api-uo-stealthcnt"></a>
### [UO.StealthCnt](ZH-TW-UO-Topic-skills#uo-stealthcnt)

[技能](ZH-TW-UO-Topic-skills)

讀取角色的本機隱形偏移計數器。


<a id="api-uo-stealthinfo"></a>
### [UO.ClientInfo](ZH-TW-UO-Topic-diagnostics-introspection#uo-clientinfo)

[診斷與自省](ZH-TW-UO-Topic-diagnostics-introspection)

讀取有關正在運行的客戶端的簡要資訊。


<a id="api-uo-Convert.ToString"></a>
### UO.Str

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-ticksanim"></a>
### [UO.TicksAnim](ZH-TW-UO-Topic-sound-visual-environment#uo-ticksanim)

[Sound & Visual Environment](ZH-TW-UO-Topic-sound-visual-environment)

讀取保存的標記TicksAnim。


<a id="api-uo-ticksuse"></a>
### [UO.TicksUse](ZH-TW-UO-Topic-items-Part-2#uo-ticksuse)

[物品](ZH-TW-UO-Topic-items)

讀取保存的標記TicksUse。


<a id="api-uo-togglefly"></a>
### [UO.ToggleFly](ZH-TW-UO-Topic-character-Part-4#uo-togglefly)

[人物](ZH-TW-UO-Topic-character)

請求切換您自己的石像鬼的飛行：從地面到飛行，從飛行到地面。這是一個動作，UO.Flying()只檢查狀態。該命令在需要某種模式的路由之前很有用。


<a id="api-uo-unsetarm"></a>
### [UO.UnsetArm](ZH-TW-UO-Topic-character-Part-5#uo-unsetarm)

[人物](ZH-TW-UO-Topic-character)

刪除指定武器組的條目而不解除角色的武裝。


<a id="api-uo-unsetcatchbag"></a>
### [UO.UnsetCatchBag](ZH-TW-UO-Topic-containers#uo-unsetcatchbag)

[容器](ZH-TW-UO-Topic-containers)

清理 Grab 的接收容器。


<a id="api-uo-usefromground"></a>
### [UO.UseFromGround](ZH-TW-UO-Topic-items-Part-2#uo-usefromground)

[物品](ZH-TW-UO-Topic-items)

在地面/世界中搜尋給定graphic的物件並立即呼叫其應用程式。通常用於附近的物體，例如打開背包。此運行時的一個重要特點：搜尋是基於FindType，也可以找到具有相同body的mobile；這並不是嚴格意義上的僅項目選擇。對於具有明確半徑和最接近選擇的項目，請使用 UseType(..., ground, ...)。


<a id="api-uo-useotherpaperdollscroll"></a>
### [UO.UseOtherPaperdollScroll](ZH-TW-UO-Topic-character-Part-5#uo-useotherpaperdollscroll)

[人物](ZH-TW-UO-Topic-character)

透過橋使用指定的serial。 UseObject，通常會打開角色的紙娃娃。


<a id="api-uo-useproxy"></a>
### [UO.UseProxy](ZH-TW-UO-Topic-proxy#uo-useproxy)

[代理伺服器](ZH-TW-UO-Topic-proxy)

檢查此會話是否配置為透過代理連線。


<a id="api-uo-userec"></a>
### [UO.UseRec](ZH-TW-UO-Topic-record-playback#uo-userec)

[錄音/回放](ZH-TW-UO-Topic-record-playback)

重複保存的舊命令UO。


<a id="api-uo-useselfpaperdollscroll"></a>
### [UO.UseSelfPaperdollScroll](ZH-TW-UO-Topic-character-Part-5#uo-useselfpaperdollscroll)

[人物](ZH-TW-UO-Topic-character)

使用當前角色，通常會打開紙娃娃。


<a id="api-uo-usevirtue"></a>
### [UO.UseVirtue](ZH-TW-UO-Topic-quests-virtues#uo-usevirtue)

[任務與美德](ZH-TW-UO-Topic-quests-virtues)

要求運用美德。


<a id="api-uo-version"></a>
### [UO.Version](ZH-TW-UO-Topic-diagnostics-introspection#uo-version)

[診斷與自省](ZH-TW-UO-Topic-diagnostics-introspection)

列印產品的名稱和運行時版本。
