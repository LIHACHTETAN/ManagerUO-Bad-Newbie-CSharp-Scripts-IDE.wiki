[Українська](Runtime-API-24-Persistent-State) · [Русский](RU-Runtime-API-24-Persistent-State) · [English](EN-Runtime-API-24-Persistent-State) · [Deutsch](DE-Runtime-API-24-Persistent-State) · [Français](FR-Runtime-API-24-Persistent-State) · [Italiano](IT-Runtime-API-24-Persistent-State) · [Español](ES-Runtime-API-24-Persistent-State) · [繁體中文](ZH-TW-Runtime-API-24-Persistent-State) · [日本語](JA-Runtime-API-24-Persistent-State) · [한국어](KO-Runtime-API-24-Persistent-State)

# 運轉時 API — 持久狀態

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-adddir"></a>
### [UO.AddDir](ZH-TW-UO-Topic-movement#uo-adddir)

[運動](ZH-TW-UO-Topic-movement)

將傳遞的值新增至目前執行階段的同名相容性清單。元素透過 | 序列化；這是對本地列表的更改，而不是獨立的遊戲動作。

<a id="api-uo-addfigure"></a>
### [UO.AddFigure](ZH-TW-UO-Topic-client-ui#uo-addfigure)

[Client UI](ZH-TW-UO-Topic-client-ui)

Creates a persistent client-side overlay entry used by the actual ClassicUO `WorldMapGump`. The map renders line, ellipse, rectangle, direction-arrow and text figure kinds. World-coordinate figures follow the current map transform/zoom; screen-coordinate figures are relative to the map gump. The returned ID is used by `UpdateFigure` and `RemoveFigure`.

<a id="api-uo-addgate"></a>
### [UO.AddGate](ZH-TW-UO-Topic-magic#uo-addgate)

[魔法](ZH-TW-UO-Topic-magic)

此命令用於將門電荷添加到標準物件運行手冊中。

<a id="api-uo-alarm"></a>
### [UO.Alarm](ZH-TW-UO-Topic-sound-visual-environment#uo-alarm)

[Sound & Visual Environment](ZH-TW-UO-Topic-sound-visual-environment)

將單字 Alarm 列印到本地 ClassicUO 系統日誌。用作腳本中條件發生情況的註解。

<a id="api-uo-alwaysrun"></a>
### [UO.AlwaysRun](ZH-TW-UO-Topic-movement#uo-alwaysrun)

[運動](ZH-TW-UO-Topic-movement)

變更「始終運行」用戶端選項中複選框的狀態（如果用戶端支援此選項）。

<a id="api-uo-apinameexists"></a>
### [UO.ApiNameExists](ZH-TW-UO-Topic-diagnostics-introspection#uo-apinameexists)

[診斷與自省](ZH-TW-UO-Topic-diagnostics-introspection)

如果指定的命令名稱在運行時註冊，則返回1，否則返回0。若要檢查參數的數量，請使用ApiSignatureExists，對於沒有呼叫的值，請使用ApiParameterExists。

<a id="api-uo-apiparameterexists"></a>
### [UO.ApiParameterExists](ZH-TW-UO-Topic-diagnostics-introspection#uo-apiparameterexists)

[診斷與自省](ZH-TW-UO-Topic-diagnostics-introspection)

檢查已註冊的運行時值或命名物件。返回1或0。空名稱給出0；帶有 UO 的選項被選取。並且沒有前綴。

<a id="api-uo-apisignatureexists"></a>
### [UO.ApiSignatureExists](ZH-TW-UO-Topic-diagnostics-introspection#uo-apisignatureexists)

[診斷與自省](ZH-TW-UO-Topic-diagnostics-introspection)

如果使用給定數量的參數註冊了指定名稱，則傳回1。這是名稱和數量檢查，而不是對值類型或遊戲物件可用性的確認。

<a id="api-uo-arm"></a>
### [UO.Arm](ZH-TW-UO-Topic-character#uo-arm)

[人物](ZH-TW-UO-Topic-character)

移除所有武器，然後用先前通過命令SetArm記憶的 my_name 集武裝自己。

<a id="api-uo-autobuy"></a>
### [UO.AutoBuy](ZH-TW-UO-Topic-shops-vendors#uo-autobuy)

[商店和供應商](ZH-TW-UO-Topic-shops-vendors)

安裝從供應商購買的自動掛鉤。

<a id="api-uo-autobuyex"></a>
### [UO.AutoBuyEx](ZH-TW-UO-Topic-shops-vendors#uo-autobuyex)

[商店和供應商](ZH-TW-UO-Topic-shops-vendors)

AutoBuy 的擴充版本，依價格和商品名稱額外過濾。

<a id="api-uo-autosell"></a>
### [UO.AutoSell](ZH-TW-UO-Topic-shops-vendors#uo-autosell)

[商店和供應商](ZH-TW-UO-Topic-shops-vendors)

設定自動掛鉤以向供應商銷售。

<a id="api-uo-bandageself"></a>
### [UO.BandageSelf](ZH-TW-UO-Topic-combat#uo-bandageself)

[戰鬥](ZH-TW-UO-Topic-combat)

嘗試對目前角色使用繃帶。

<a id="api-uo-booksetheader"></a>
### [UO.BookSetHeader](ZH-TW-UO-Topic-books#uo-booksetheader)

[書籍](ZH-TW-UO-Topic-books)

Finds the currently open `ModernBookGump`, verifies that it is editable, updates the visible title/author controls and sends `Send_BookHeaderChanged` (or the old-protocol header packet when required by the client version).

<a id="api-uo-bow"></a>
### [UO.Bow](ZH-TW-UO-Topic-speech-chat#uo-bow)

[語音聊天](ZH-TW-UO-Topic-speech-chat)

執行「鞠躬」手勢 - 角色鞠躬。

<a id="api-uo-boxhack"></a>
### [UO.BoxHack](ZH-TW-UO-Topic-conversion-compatibility#uo-boxhack)

[轉換與相容性](ZH-TW-UO-Topic-conversion-compatibility)

用於修復另一個本機客戶端的過時命令。在 ClassicUO 中，它僅列印一條訊息，表明不需要此類補丁。不改變動作、言語或容器。

<a id="api-uo-buy"></a>
### [UO.Buy](ZH-TW-UO-Topic-shops-vendors#uo-buy)

[商店和供應商](ZH-TW-UO-Topic-shops-vendors)

在供應商的名稱 name 後面附加來自injection.ini 檔案的購買關鍵字（通常是 buy）並發音該短語，之後他根據供應商將顯示的購買選單中的清單購買東西。

<a id="api-uo-canchangename"></a>
### [UO.CanChangeName](ZH-TW-UO-Topic-mobiles#uo-canchangename)

[角色與生物](ZH-TW-UO-Topic-mobiles)

傳回一個指向更改指定字元名稱的能力的指標。

<a id="api-uo-checklag"></a>
### [UO.CheckLag](ZH-TW-UO-Topic-client-connection#uo-checklag)

[客戶端與連線](ZH-TW-UO-Topic-client-connection)

Sends a tokenized 0x73 ping packet and waits for the matching server echo up to timeoutMS. It does not substitute IsOnline() for a network round trip.

<a id="api-uo-checklos"></a>
### [UO.CheckLOS](ZH-TW-UO-Topic-world-geometry#uo-checklos)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

正面的結果需要達到終點。超出遍歷限制和無效座標均不視為成功。

<a id="api-uo-circletrans"></a>
### [UO.CircleTrans](ZH-TW-UO-Topic-client-ui#uo-circletrans)

[Client UI](ZH-TW-UO-Topic-client-ui)

變更 Transparency Circle 用戶端選項中複選框的狀態。

<a id="api-uo-clearfigures"></a>
### [UO.ClearFigures](ZH-TW-UO-Topic-client-ui#uo-clearfigures)

[Client UI](ZH-TW-UO-Topic-client-ui)

Clears every client-side map figure created through the C# `AddFigure` API. Normal World Map marker files/user markers are not affected.

<a id="api-uo-clearinfowindow"></a>
### [UO.ClearInfoWindow](ZH-TW-UO-Topic-client-ui#uo-clearinfowindow)

[Client UI](ZH-TW-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-closeuo"></a>
### [UO.CloseUO](ZH-TW-UO-Topic-client-connection#uo-closeuo)

[客戶端與連線](ZH-TW-UO-Topic-client-connection)

關閉 Ultima Online 用戶端視窗。

<a id="api-uo-concolor"></a>
### [UO.ConColor](ZH-TW-UO-Topic-client-ui#uo-concolor)

[Client UI](ZH-TW-UO-Topic-client-ui)

變更注入在控制台中寫入的文字的顏色。

<a id="api-uo-connect"></a>
### [UO.Connect](ZH-TW-UO-Topic-client-connection#uo-connect)

[客戶端與連線](ZH-TW-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-consoleentryreply"></a>
### [UO.ConsoleEntryReply](ZH-TW-UO-Topic-menus-context-menus#uo-consoleentryreply)

[選單與上下文選單](ZH-TW-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-consoleentryunicodereply"></a>
### [UO.ConsoleEntryUnicodeReply](ZH-TW-UO-Topic-menus-context-menus#uo-consoleentryunicodereply)

[選單與上下文選單](ZH-TW-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-convertintegertoflags"></a>
### [UO.ConvertIntegerToFlags](ZH-TW-UO-Topic-world-geometry#uo-convertintegertoflags)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-disarm"></a>
### [UO.Disarm](ZH-TW-UO-Topic-character#uo-disarm)

[人物](ZH-TW-UO-Topic-character)

將雙手（左右手）上的物品移至角色的背包中。

<a id="api-uo-disconnect"></a>
### [UO.Disconnect](ZH-TW-UO-Topic-client-connection#uo-disconnect)

[客戶端與連線](ZH-TW-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-dismount"></a>
### [UO.Dismount](ZH-TW-UO-Topic-character#uo-dismount)

[人物](ZH-TW-UO-Topic-character)

下馬，在背包裡放一個「馬鞍」——一個與馬相關的物體，瞧。

<a id="api-uo-dist"></a>
### [UO.Dist](ZH-TW-UO-Topic-world-geometry#uo-dist)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

傳回兩點 (X1, Y1) 和 (X2, Y2) 之間的平鋪距離。

<a id="api-uo-drag"></a>
### [UO.Drag](ZH-TW-UO-Topic-items#uo-drag)

[物品](ZH-TW-UO-Topic-items)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dump"></a>
### [UO.Dump](ZH-TW-UO-Topic-diagnostics-introspection#uo-dump)

[診斷與自省](ZH-TW-UO-Topic-diagnostics-introspection)

將世界上已知的所有事情寫入日誌文件，指示主要參數。

<a id="api-uo-dye"></a>
### [UO.Dye](ZH-TW-UO-Topic-items#uo-dye)

[物品](ZH-TW-UO-Topic-items)

保留舊命令以實現相容性。

<a id="api-uo-emoteaction"></a>
### [UO.EmoteAction](ZH-TW-UO-Topic-speech-chat#uo-emoteaction)

[語音聊天](ZH-TW-UO-Topic-speech-chat)

將動畫/動作的字串名稱傳遞給GameActions.EmoteAction。這是一個角色動作，而不是將常規文字印到日記中。

<a id="api-uo-euo2id"></a>
### [UO.EUO2ID](ZH-TW-UO-Topic-conversion-compatibility#uo-euo2id)

[轉換與相容性](ZH-TW-UO-Topic-conversion-compatibility)

將字母條目 EasyUO 解碼為數字標識符。兩個指令都使用DecodeEasyUoId；結果是 int，而不是十六進位字串。

<a id="api-uo-euo2inj"></a>
### [UO.EUO2Inj](ZH-TW-UO-Topic-conversion-compatibility#uo-euo2inj)

[轉換與相容性](ZH-TW-UO-Topic-conversion-compatibility)

將文字符號serial EasyUO（基數26，A=0）轉換為十六進位字串注入。字母不區分大小寫；非字母字元將被跳過。反函數是Inj2EUO。

<a id="api-uo-exists"></a>
### [UO.Exists](ZH-TW-UO-Topic-items#uo-exists)

[物品](ZH-TW-UO-Topic-items)

檢查載入的客戶端世界中是否存在serial：1 - 找到對象，0 - 不存在。字串重載首先解析物件名稱。不在客戶端世界並不證明伺服器上已刪除。

<a id="api-uo-extendedinfo"></a>
### [UO.ExtendedInfo](ZH-TW-UO-Topic-diagnostics-introspection#uo-extendedinfo)

[診斷與自省](ZH-TW-UO-Topic-diagnostics-introspection)

以 TExtendedInfo 條目的形式傳回有關字元的擴展資訊。

<a id="api-uo-fillinfowindow"></a>
### [UO.FillInfoWindow](ZH-TW-UO-Topic-client-ui#uo-fillinfowindow)

[Client UI](ZH-TW-UO-Topic-client-ui)

Writes to the Info Window through the client text-information route. It does not merely emit a normal in-game/system chat message.

<a id="api-uo-fillnewwindow"></a>
### [UO.FillNewWindow](ZH-TW-UO-Topic-client-ui#uo-fillnewwindow)

[Client UI](ZH-TW-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-filterspeech"></a>
### [UO.FilterSpeech](ZH-TW-UO-Topic-speech-chat#uo-filterspeech)

[語音聊天](ZH-TW-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-filterweather"></a>
### [UO.FilterWeather](ZH-TW-UO-Topic-sound-visual-environment#uo-filterweather)

[Sound & Visual Environment](ZH-TW-UO-Topic-sound-visual-environment)

啟用/停用更改天氣的權限。

<a id="api-uo-fixtalk"></a>
### [UO.FixTalk](ZH-TW-UO-Topic-speech-chat#uo-fixtalk)

[語音聊天](ZH-TW-UO-Topic-speech-chat)

用於修復另一個本機客戶端的過時命令。在 ClassicUO 中，它僅列印一條訊息，表明不需要此類補丁。不改變動作、言語或容器。

<a id="api-uo-flying"></a>
### [UO.Flying](ZH-TW-UO-Topic-character#uo-flying)

[人物](ZH-TW-UO-Topic-character)

讀取目前角色/客戶端狀態或執行階段的註冊值。類型在簽名中指定；要編寫，請使用適當的 Set 方法（如果已註冊）。

<a id="api-uo-fontcolor"></a>
### [UO.FontColor](ZH-TW-UO-Topic-client-ui#uo-fontcolor)

[Client UI](ZH-TW-UO-Topic-client-ui)

設定角色的語音顏色。

<a id="api-uo-forget"></a>
### [UO.Forget](ZH-TW-UO-Topic-items#uo-forget)

[物品](ZH-TW-UO-Topic-items)

從注入記憶體中刪除一個物件。

<a id="api-uo-foundedparamid"></a>
### [UO.FoundedParamId](ZH-TW-UO-Topic-journal#uo-foundedparamid)

[Journal](ZH-TW-UO-Topic-journal)

Compatibility alias for the pattern-selection state used by journal searches. For `'first|second|third'`, matching `second` sets `FoundedParamId()` to `1`. It no longer exposes the internal ClassicUO journal text/message type.

<a id="api-uo-frozen"></a>
### [UO.Frozen](ZH-TW-UO-Topic-character#uo-frozen)

[人物](ZH-TW-UO-Topic-character)

讀取目前角色/客戶端狀態或執行階段的註冊值。類型在簽名中指定；要編寫，請使用適當的 Set 方法（如果已註冊）。

<a id="api-uo-funrunning"></a>
### [UO.FunRunning](ZH-TW-UO-Topic-scripts-runtime#uo-funrunning)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

如果管理器C#發現該過程並且目前正在運行，則返回1，否則返回0。參數是過程的名稱。

<a id="api-uo-gameserveripstring"></a>
### [UO.GameServerIPString](ZH-TW-UO-Topic-client-connection#uo-gameserveripstring)

[客戶端與連線](ZH-TW-UO-Topic-client-connection)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getaltname"></a>
### [UO.GetAltName](ZH-TW-UO-Topic-items#uo-getaltname)

[物品](ZH-TW-UO-Topic-items)

傳回具有 ObjID 的物件的「替代名稱」。

<a id="api-uo-getautobuydelay"></a>
### [UO.GetAutoBuyDelay](ZH-TW-UO-Topic-shops-vendors#uo-getautobuydelay)

[商店和供應商](ZH-TW-UO-Topic-shops-vendors)

返回通過 AutoBuy 或 AutoBuyEx 每次自動購買操作後所應用的延遲（以毫秒為單位）。

<a id="api-uo-getautoselldelay"></a>
### [UO.GetAutoSellDelay](ZH-TW-UO-Topic-shops-vendors#uo-getautoselldelay)

[商店和供應商](ZH-TW-UO-Topic-shops-vendors)

返回通過 AutoSell 每次自動銷售操作後應用的延遲（以毫秒為單位）。

<a id="api-uo-getbuffbarinfo"></a>
### [UO.GetBuffBarInfo](ZH-TW-UO-Topic-buffs-effects#uo-getbuffbarinfo)

[增益與效果](ZH-TW-UO-Topic-buffs-effects)

傳回角色的活躍 buff 和 debuff 清單。

<a id="api-uo-getcliloc"></a>
### [UO.GetCliloc](ZH-TW-UO-Topic-localization#uo-getcliloc)

[本地化](ZH-TW-UO-Topic-localization)

以現成的字串形式傳回具有 ObjID 的物件的工具提示文字。

<a id="api-uo-getclilocbyid"></a>
### [UO.GetClilocByID](ZH-TW-UO-Topic-localization#uo-getclilocbyid)

[本地化](ZH-TW-UO-Topic-localization)

傳回指定 ClilocID 處的本地化 cliloc 字串。

<a id="api-uo-getcolor"></a>
### [UO.GetColor](ZH-TW-UO-Topic-items#uo-getcolor)

[物品](ZH-TW-UO-Topic-items)

傳回具有 ObjID 的物件的顏色 (hue)。

<a id="api-uo-getcontent"></a>
### [UO.GetContent](ZH-TW-UO-Topic-containers#uo-getcontent)

[容器](ZH-TW-UO-Topic-containers)

以 TContentItemData 條目數組的形式傳回帶有 ID 的容器內容。

<a id="api-uo-getdex"></a>
### [UO.GetDex](ZH-TW-UO-Topic-character#uo-getdex)

[人物](ZH-TW-UO-Topic-character)

Reads Dexterity from `PlayerMobile`. `UO.GetDex()` is equivalent to reading the active player's value. `UO.GetDex(self)` reads the same value.

<a id="api-uo-getdir"></a>
### [UO.GetDir](ZH-TW-UO-Topic-movement#uo-getdir)

[運動](ZH-TW-UO-Topic-movement)

傳回一個物件參數（預設為玩家角色）-方向，從0到7

<a id="api-uo-geteasyuo"></a>
### [UO.GetEasyUO](ZH-TW-UO-Topic-profiles-configuration#uo-geteasyuo)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

依索引 num 傳回 EasyUO 全域變數的值。

<a id="api-uo-getflags"></a>
### [UO.GetFlags](ZH-TW-UO-Topic-items#uo-getflags)

[物品](ZH-TW-UO-Topic-items)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getflying"></a>
### [UO.GetFlying](ZH-TW-UO-Topic-character-Part-2#uo-getflying)

[人物](ZH-TW-UO-Topic-character)

讀取目前角色/客戶端狀態或執行階段的註冊值。類型在簽名中指定；要編寫，請使用適當的 Set 方法（如果已註冊）。

<a id="api-uo-getfrozen"></a>
### [UO.GetFrozen](ZH-TW-UO-Topic-character-Part-2#uo-getfrozen)

[人物](ZH-TW-UO-Topic-character)

讀取目前角色/客戶端狀態或執行階段的註冊值。類型在簽名中指定；要編寫，請使用適當的 Set 方法（如果已註冊）。

<a id="api-uo-getgraphic"></a>
### [UO.GetGraphic](ZH-TW-UO-Topic-items#uo-getgraphic)

[物品](ZH-TW-UO-Topic-items)

傳回一個物件參數（預設為玩家角色）-物件類型

<a id="api-uo-getinfo"></a>
### [UO.GetInfo](ZH-TW-UO-Topic-diagnostics-introspection#uo-getinfo)

[診斷與自省](ZH-TW-UO-Topic-diagnostics-introspection)

在目前的實作中，它採用確切的字串“字元”並傳回其字元的名稱。對於任何其他值，返回字串“UNKNOWN”。這不是Info視窗指令，也不是通用的任意屬性查詢。

<a id="api-uo-getint"></a>
### [UO.GetInt](ZH-TW-UO-Topic-character-Part-2#uo-getint)

[人物](ZH-TW-UO-Topic-character)

Reads Intelligence from `PlayerMobile`. `UO.GetInt()` is equivalent to reading the active player's value. `UO.GetInt(self)` reads the same value.

<a id="api-uo-getlocked"></a>
### [UO.GetLocked](ZH-TW-UO-Topic-items#uo-getlocked)

[物品](ZH-TW-UO-Topic-items)

讀取載入角色的麻痺標誌：設定1 - IsParalyzed，否則設定0。不檢查箱子或門鎖。

<a id="api-uo-getmapcell"></a>
### [UO.GetMapCell](ZH-TW-UO-Topic-world-geometry#uo-getmapcell)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-getmobile"></a>
### [UO.GetMobile](ZH-TW-UO-Topic-mobiles#uo-getmobile)

[角色與生物](ZH-TW-UO-Topic-mobiles)

從 ID 傳回有關行動裝置的詳細資料以 TMobileData 記錄。

<a id="api-uo-getmobiles"></a>
### [UO.GetMobiles](ZH-TW-UO-Topic-mobiles#uo-getmobiles)

[角色與生物](ZH-TW-UO-Topic-mobiles)

僅枚舉載入的 World.Mobiles；普通 Item 物件被排除在外。可選過濾器和最近排序由共享搜尋核心應用。

<a id="api-uo-getname"></a>
### [UO.GetName](ZH-TW-UO-Topic-items#uo-getname)

[物品](ZH-TW-UO-Topic-items)

傳回具有 ObjID 的物件的名稱。

<a id="api-uo-getparalisa"></a>
### [UO.GetParalisa](ZH-TW-UO-Topic-character-Part-2#uo-getparalisa)

[人物](ZH-TW-UO-Topic-character)

讀取目前角色/客戶端狀態或執行階段的註冊值。類型在簽名中指定；要編寫，請使用適當的 Set 方法（如果已註冊）。

<a id="api-uo-getparalysed"></a>
### [UO.GetParalysed](ZH-TW-UO-Topic-character-Part-2#uo-getparalysed)

[人物](ZH-TW-UO-Topic-character)

讀取目前角色/客戶端狀態或執行階段的註冊值。類型在簽名中指定；要編寫，請使用適當的 Set 方法（如果已註冊）。

<a id="api-uo-getparalyzed"></a>
### [UO.GetParalyzed](ZH-TW-UO-Topic-character-Part-2#uo-getparalyzed)

[人物](ZH-TW-UO-Topic-character)

讀取目前角色/客戶端狀態或執行階段的註冊值。類型在簽名中指定；要編寫，請使用適當的 Set 方法（如果已註冊）。

<a id="api-uo-getparent"></a>
### [UO.GetParent](ZH-TW-UO-Topic-containers#uo-getparent)

[容器](ZH-TW-UO-Topic-containers)

傳回具有 ObjID 的物件的父容器的 ID 。

<a id="api-uo-getprice"></a>
### [UO.GetPrice](ZH-TW-UO-Topic-shops-vendors#uo-getprice)

[商店和供應商](ZH-TW-UO-Topic-shops-vendors)

傳回具有 ObjID 的物件的價格。

<a id="api-uo-getquantity"></a>
### [UO.GetQuantity](ZH-TW-UO-Topic-items#uo-getquantity)

[物品](ZH-TW-UO-Topic-items)

傳回具有 ObjID 的物件的堆疊大小（計數）。

<a id="api-uo-getquestarrow"></a>
### [UO.GetQuestArrow](ZH-TW-UO-Topic-quests-virtues#uo-getquestarrow)

[任務與美德](ZH-TW-UO-Topic-quests-virtues)

Returns the quest-arrow state directly as [exists, x, y]. This is the C# adaptation of the historical Pascal var/out point.

<a id="api-uo-getresist"></a>
### [UO.GetResist](ZH-TW-UO-Topic-character-Part-2#uo-getresist)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getrun"></a>
### [UO.GetRun](ZH-TW-UO-Topic-movement#uo-getrun)

[運動](ZH-TW-UO-Topic-movement)

傳回物件的參數（預設為 - 玩家角色） - 是否正在運行。

<a id="api-uo-getstatlockstate"></a>
### [UO.GetStatLockState](ZH-TW-UO-Topic-character-Part-3#uo-getstatlockstate)

[人物](ZH-TW-UO-Topic-character)

傳回指定特徵的鎖定狀態。

<a id="api-uo-getstr"></a>
### [UO.GetStr](ZH-TW-UO-Topic-character-Part-3#uo-getstr)

[人物](ZH-TW-UO-Topic-character)

Reads Strength from `PlayerMobile`. `UO.GetStr()` is equivalent to reading the active player's value. `UO.GetStr(self)` reads the same value.

<a id="api-uo-getsurfacez"></a>
### [UO.GetSurfaceZ](ZH-TW-UO-Topic-world-geometry#uo-getsurfacez)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

傳回指定地圖點處景觀圖塊的平均表面高度 (Z)。

<a id="api-uo-gettitle"></a>
### [UO.GetTitle](ZH-TW-UO-Topic-character-Part-3#uo-gettitle)

[人物](ZH-TW-UO-Topic-character)

傳回具有指定 ObjID 的物件或行動裝置的標題（後綴）。

<a id="api-uo-gettooltip"></a>
### [UO.GetTooltip](ZH-TW-UO-Topic-items#uo-gettooltip)

[物品](ZH-TW-UO-Topic-items)

Reads the current Object Property List. If the OPL is not cached yet, C# requests it from the shard and waits up to approximately **200 ms**, polling without blocking the ClassicUO UI thread. If data arrives, the object name and property text are combined into one string.

<a id="api-uo-gettooltiprec"></a>
### [UO.GetTooltipRec](ZH-TW-UO-Topic-items#uo-gettooltiprec)

[物品](ZH-TW-UO-Topic-items)

If structured OPL data is not cached, requests it and waits up to approximately **120 ms** without blocking the UI thread.

<a id="api-uo-getusercodepage"></a>
### [UO.GetUserCodepage](ZH-TW-UO-Topic-localization#uo-getusercodepage)

[本地化](ZH-TW-UO-Topic-localization)

返回 CodePage 編碼。當前 .NET 運行時的預設編碼。這不是客戶端語言切換或 Windows ANSI 編碼承諾；現代 .NET 通常回傳 UTF-8 (65001)。

<a id="api-uo-getword"></a>
### [UO.GetWord](ZH-TW-UO-Topic-files-json-data#uo-getword)

[檔案/JSON/資料](ZH-TW-UO-Topic-files-json-data)

將字串拆分為單字並傳回索引為 FROM ZERO 的單字。如果沒有分隔符，則使用空白字符，並刪除空白部分。無法存取的索引會傳回空字串。

<a id="api-uo-ground"></a>
### [UO.Ground](ZH-TW-UO-Topic-containers#uo-ground)

[容器](ZH-TW-UO-Topic-containers)

傳回一個特殊值，指示地面作為專案處理和搜尋方法中的目標或目的地。

<a id="api-uo-help"></a>
### [UO.Help](ZH-TW-UO-Topic-diagnostics-introspection#uo-help)

[診斷與自省](ZH-TW-UO-Topic-diagnostics-introspection)

列印有關使用 UO.* 的提示以及 C# 設定中的手動路徑。這是一個快速提示，而不是從網路上下載的幫助。

<a id="api-uo-helprequest"></a>
### [UO.HelpRequest](ZH-TW-UO-Topic-client-ui#uo-helprequest)

[Client UI](ZH-TW-UO-Topic-client-ui)

向伺服器發送請求以顯示幫助視窗（類似於按遊戲用戶端中的「Help」按鈕）。

<a id="api-uo-hex2int"></a>
### [UO.Hex2Int](ZH-TW-UO-Topic-conversion-compatibility#uo-hex2int)

[轉換與相容性](ZH-TW-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-http-body"></a>
### [UO.HTTP_Body](ZH-TW-UO-Topic-http#uo-http_body)

[HTTP](ZH-TW-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-http-get"></a>
### [UO.HTTP_Get](ZH-TW-UO-Topic-http#uo-http_get)

[HTTP](ZH-TW-UO-Topic-http)

Performs an HTTP GET. The one-argument form returns/uses the registered text semantics; the LStream overload writes raw response bytes to a supported C# MemoryStream/File target.

<a id="api-uo-http-header"></a>
### [UO.HTTP_Header](ZH-TW-UO-Topic-http#uo-http_header)

[HTTP](ZH-TW-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-http-post"></a>
### [UO.HTTP_Post](ZH-TW-UO-Topic-http#uo-http_post)

[HTTP](ZH-TW-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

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

將 32 位元 serial 轉換為基數 26 (A=0) 的文字表示法。 Serial=0 給出「A」。反函數是EUO2Inj。

<a id="api-uo-inparty"></a>
### [UO.InParty](ZH-TW-UO-Topic-party#uo-inparty)

[隊伍](ZH-TW-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-int"></a>
### [UO.Int](ZH-TW-UO-Topic-character-Part-3#uo-int)

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-int2hex"></a>
### [UO.Int2Hex](ZH-TW-UO-Topic-conversion-compatibility#uo-int2hex)

[轉換與相容性](ZH-TW-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-invitetoparty"></a>
### [UO.InviteToParty](ZH-TW-UO-Topic-party#uo-invitetoparty)

[隊伍](ZH-TW-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-isfemale"></a>
### [UO.IsFemale](ZH-TW-UO-Topic-character-Part-3#uo-isfemale)

[人物](ZH-TW-UO-Topic-character)

true 如果所選角色或生物設定了女性性別標誌；否則false。

<a id="api-uo-isflying"></a>
### [UO.IsFlying](ZH-TW-UO-Topic-character-Part-3#uo-isflying)

[人物](ZH-TW-UO-Topic-character)

讀取目前角色/客戶端狀態或執行階段的註冊值。類型在簽名中指定；要編寫，請使用適當的 Set 方法（如果已註冊）。

<a id="api-uo-isfrozen"></a>
### [UO.IsFrozen](ZH-TW-UO-Topic-character-Part-3#uo-isfrozen)

[人物](ZH-TW-UO-Topic-character)

讀取目前角色/客戶端狀態或執行階段的註冊值。類型在簽名中指定；要編寫，請使用適當的 Set 方法（如果已註冊）。

<a id="api-uo-ishouse"></a>
### [UO.IsHouse](ZH-TW-UO-Topic-multis-houses#uo-ishouse)

[多用途住宅](ZH-TW-UO-Topic-multis-houses)

如果指定的物件是多物件（房屋、船或其他多圖塊結構），則傳回 true，否則傳回 false。

<a id="api-uo-ismovable"></a>
### [UO.IsMovable](ZH-TW-UO-Topic-items#uo-ismovable)

[物品](ZH-TW-UO-Topic-items)

如果指定的物件可移動，則傳回 true ，否則傳回 false 。

<a id="api-uo-isparalysed"></a>
### [UO.IsParalysed](ZH-TW-UO-Topic-character-Part-3#uo-isparalysed)

[人物](ZH-TW-UO-Topic-character)

讀取目前角色/客戶端狀態或執行階段的註冊值。類型在簽名中指定；要編寫，請使用適當的 Set 方法（如果已註冊）。

<a id="api-uo-isparalyzed"></a>
### [UO.IsParalyzed](ZH-TW-UO-Topic-character-Part-3#uo-isparalyzed)

[人物](ZH-TW-UO-Topic-character)

true，如果所選角色或生物麻痺（凍結）；否則false。

<a id="api-uo-isrunning"></a>
### [UO.IsRunning](ZH-TW-UO-Topic-movement#uo-isrunning)

[運動](ZH-TW-UO-Topic-movement)

true 如果所選角色或生物目前正在運作；否則false。

<a id="api-uo-isyellowhits"></a>
### [UO.IsYellowHits](ZH-TW-UO-Topic-character-Part-3#uo-isyellowhits)

[人物](ZH-TW-UO-Topic-character)

如果指定的手機有黃色生命條（表示無敵或特殊狀態），則傳回 true ，否則回傳 false 。

<a id="api-uo-keypress"></a>
### [UO.KeyPress](ZH-TW-UO-Topic-mouse-keyboard#uo-keypress)

[滑鼠與鍵盤](ZH-TW-UO-Topic-mouse-keyboard)

使用 Windows 虛擬鍵碼模擬擊鍵。可選的計數和延遲指定每次按下後的重複次數和延遲：預設為1和105毫秒。 Press 是KeyPress 的別名。輸入由活動作業系統視窗接收；該指令本身不會啟動客戶端。

<a id="api-uo-launch"></a>
### [UO.Launch](ZH-TW-UO-Topic-scripts-runtime#uo-launch)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

運行帶有參數參數的外部程式檔案名

<a id="api-uo-light"></a>
### [UO.Light](ZH-TW-UO-Topic-sound-visual-environment#uo-light)

[Sound & Visual Environment](ZH-TW-UO-Topic-sound-visual-environment)

改變遊戲中的燈光。

<a id="api-uo-lineid"></a>
### [UO.LineID](ZH-TW-UO-Topic-journal#uo-lineid)

[Journal](ZH-TW-UO-Topic-journal)

從找到的最後一個日誌條目中返回揚聲器的序號 (ID)。

<a id="api-uo-lineindex"></a>
### [UO.LineIndex](ZH-TW-UO-Topic-journal#uo-lineindex)

[Journal](ZH-TW-UO-Topic-journal)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-linename"></a>
### [UO.LineName](ZH-TW-UO-Topic-journal#uo-linename)

[Journal](ZH-TW-UO-Topic-journal)

返回找到的最後一個日誌條目中的發言者姓名。

<a id="api-uo-losoptions"></a>
### [UO.LOSOptions](ZH-TW-UO-Topic-world-geometry-Part-2#uo-losoptions)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

`LOSOptions` is no longer a state-only setting. `UO.CheckLOS(...)` consumes the current value on every check. The C# implementation evaluates the currently loaded ClassicUO map, land, static, multi and world-item tile data. Walls and impassable tiles block LOS; RunUO mode also respects `NoShoot`; POL can opt into `NoShoot` and window-through behavior with the flags above.

<a id="api-uo-mfgi"></a>
### [UO.MFGI](ZH-TW-UO-Topic-search-Part-2#uo-mfgi)

[搜尋](ZH-TW-UO-Topic-search)

透過 | 顯示目前找到的 serial 清單格式為 0xXXXXXXXXX。不開始新的搜尋。

<a id="api-uo-mobilecanberenamed"></a>
### [UO.MobileCanBeRenamed](ZH-TW-UO-Topic-mobiles#uo-mobilecanberenamed)

[角色與生物](ZH-TW-UO-Topic-mobiles)

如果指定的行動裝置可以重新命名（例如寵物或追蹤者），則傳回 true ，否則傳回 false 。

<a id="api-uo-morph"></a>
### [UO.Morph](ZH-TW-UO-Topic-client-ui#uo-morph)

[Client UI](ZH-TW-UO-Topic-client-ui)

將角色的身體改為指定類型。

<a id="api-uo-msg"></a>
### [UO.Msg](ZH-TW-UO-Topic-speech-chat#uo-msg)

[語音聊天](ZH-TW-UO-Topic-speech-chat)

向伺服器輸出文字。

<a id="api-uo-opendoor"></a>
### [UO.OpenDoor](ZH-TW-UO-Topic-movement-Part-2#uo-opendoor)

[運動](ZH-TW-UO-Topic-movement)

向伺服器發送請求，為角色開門。

<a id="api-uo-paralyzed"></a>
### [UO.Paralyzed](ZH-TW-UO-Topic-character-Part-4#uo-paralyzed)

[人物](ZH-TW-UO-Topic-character)

如果自己的角色目前處於麻痺狀態（凍結），則回傳true，否則返回false。

<a id="api-uo-partyacceptinvite"></a>
### [UO.PartyAcceptInvite](ZH-TW-UO-Topic-party#uo-partyacceptinvite)

[隊伍](ZH-TW-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partycanlootme"></a>
### [UO.PartyCanLootMe](ZH-TW-UO-Topic-party#uo-partycanlootme)

[隊伍](ZH-TW-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partydeclineinvite"></a>
### [UO.PartyDeclineInvite](ZH-TW-UO-Topic-party#uo-partydeclineinvite)

[隊伍](ZH-TW-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partyleave"></a>
### [UO.PartyLeave](ZH-TW-UO-Topic-party#uo-partyleave)

[隊伍](ZH-TW-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-picking"></a>
### [UO.Picking](ZH-TW-UO-Topic-items-Part-2#uo-picking)

[物品](ZH-TW-UO-Topic-items)

如果用戶端的遊標持有選定的項目，則傳回 1，否則回傳 0。這是傳輸操作的狀態，而不是目標的狀態。

<a id="api-uo-playwav"></a>
### [UO.PlayWav](ZH-TW-UO-Topic-sound-visual-environment#uo-playwav)

[Sound & Visual Environment](ZH-TW-UO-Topic-sound-visual-environment)

非同步播放WAV檔案。

<a id="api-uo-predictedx"></a>
### [UO.PredictedX](ZH-TW-UO-Topic-movement-Part-2#uo-predictedx)

[運動](ZH-TW-UO-Topic-movement)

傳回基於目前運動路徑的角色的預測 X 座標。

<a id="api-uo-predictedy"></a>
### [UO.PredictedY](ZH-TW-UO-Topic-movement-Part-2#uo-predictedy)

[運動](ZH-TW-UO-Topic-movement)

傳回基於目前運動路徑的角色的預測 Y 座標。

<a id="api-uo-predictedz"></a>
### [UO.PredictedZ](ZH-TW-UO-Topic-movement-Part-2#uo-predictedz)

[運動](ZH-TW-UO-Topic-movement)

傳回基於目前運動路徑的角色的預測 Z 座標（高度）。

<a id="api-uo-press"></a>
### [UO.Press](ZH-TW-UO-Topic-mouse-keyboard#uo-press)

[滑鼠與鍵盤](ZH-TW-UO-Topic-mouse-keyboard)

使用 Windows 虛擬鍵碼模擬擊鍵。可選的計數和延遲指定每次按下後的重複次數和延遲：預設為1和105毫秒。 Press 是KeyPress 的別名。輸入由活動作業系統視窗接收；該指令本身不會啟動客戶端。

<a id="api-uo-proxyip"></a>
### [UO.ProxyIP](ZH-TW-UO-Topic-proxy#uo-proxyip)

[代理伺服器](ZH-TW-UO-Topic-proxy)

Reports proxy state only. It deliberately does **not** return the game-server IP as a fake proxy address.

<a id="api-uo-proxyport"></a>
### [UO.ProxyPort](ZH-TW-UO-Topic-proxy#uo-proxyport)

[代理伺服器](ZH-TW-UO-Topic-proxy)

Reports proxy state only and does not mirror the game-server port.

<a id="api-uo-questrequest"></a>
### [UO.QuestRequest](ZH-TW-UO-Topic-quests-virtues#uo-questrequest)

[任務與美德](ZH-TW-UO-Topic-quests-virtues)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-random"></a>
### [UO.Random](ZH-TW-UO-Topic-files-json-data#uo-random)

[檔案/JSON/資料](ZH-TW-UO-Topic-files-json-data)

傳回 0..maxnumber 範圍內的隨機整數

<a id="api-uo-rename"></a>
### [UO.Rename](ZH-TW-UO-Topic-mobiles#uo-rename)

[角色與生物](ZH-TW-UO-Topic-mobiles)

發送將角色 mobile 重新命名為 newName 的請求。伺服器決定是否允許重命名。該命令不回傳任何內容。

<a id="api-uo-renamemobile"></a>
### [UO.RenameMobile](ZH-TW-UO-Topic-mobiles#uo-renamemobile)

[角色與生物](ZH-TW-UO-Topic-mobiles)

向伺服器發送請求以重新命名指定的手機。

<a id="api-uo-requeststats"></a>
### [UO.RequestStats](ZH-TW-UO-Topic-character-Part-4#uo-requeststats)

[人物](ZH-TW-UO-Topic-character)

向指定行動裝置的伺服器傳送狀態請求封包。

<a id="api-uo-resend"></a>
### [UO.Resend](ZH-TW-UO-Topic-client-connection#uo-resend)

[客戶端與連線](ZH-TW-UO-Topic-client-connection)

至少更新角色的精確座標，並且在許多碎片上也更新周圍的物件。

<a id="api-uo-salute"></a>
### [UO.Salute](ZH-TW-UO-Topic-speech-chat#uo-salute)

[語音聊天](ZH-TW-UO-Topic-speech-chat)

為角色表演煙火動畫（情感）。

<a id="api-uo-scanint"></a>
### [UO.ScanInt](ZH-TW-UO-Topic-conversion-compatibility#uo-scanint)

[轉換與相容性](ZH-TW-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-set"></a>
### [UO.Set](ZH-TW-UO-Topic-profiles-configuration#uo-set)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

在此實作中，僅更改了三個命名設定：finddistance（搜尋距離）、grabdelay（以毫秒為單位的進位延遲）、equipfordress（Dress處的裝備模式）。名稱以不區分大小寫的方式進行比較。數字和字串重載使用相同的路徑；字串支援0x/0X，無效數字變成0。未知名稱不會更改設置，也不會導致錯誤。這不是所有 310 運行時值的通用設定器。

<a id="api-uo-setarextparams"></a>
### [UO.SetARExtParams](ZH-TW-UO-Topic-character-Part-4#uo-setarextparams)

[人物](ZH-TW-UO-Topic-character)

The values are no longer stored as inert runtime-only strings. C# passes them into the actual ClassicUO reconnect selection pipeline:

<a id="api-uo-setarm"></a>
### [UO.SetArm](ZH-TW-UO-Topic-character-Part-4#uo-setarm)

[人物](ZH-TW-UO-Topic-character)

記住角色裝備的武器，名稱為Name。

<a id="api-uo-setautobuydelay"></a>
### [UO.SetAutoBuyDelay](ZH-TW-UO-Topic-shops-vendors#uo-setautobuydelay)

[商店和供應商](ZH-TW-UO-Topic-shops-vendors)

設定由 AutoBuy / AutoBuyEx 觸發的自動購買之間的延遲（以毫秒為單位）。

<a id="api-uo-setautoselldelay"></a>
### [UO.SetAutoSellDelay](ZH-TW-UO-Topic-shops-vendors#uo-setautoselldelay)

[商店和供應商](ZH-TW-UO-Topic-shops-vendors)

設定 AutoSell 觸發的自動銷售之間的延遲（以毫秒為單位）。

<a id="api-uo-setbadlocation"></a>
### [UO.SetBadLocation](ZH-TW-UO-Topic-search-Part-2#uo-setbadlocation)

[搜尋](ZH-TW-UO-Topic-search)

將地圖圖塊標記為尋路系統無法通行。

<a id="api-uo-setcatchbag"></a>
### [UO.SetCatchBag](ZH-TW-UO-Topic-containers#uo-setcatchbag)

[容器](ZH-TW-UO-Topic-containers)

將一個容器指定為「捕獲袋」－角色收到的所有物品（戰利品、交換品等）都會自動移至該容器中。

<a id="api-uo-setdefault"></a>
### [UO.SetDefault](ZH-TW-UO-Topic-profiles-configuration#uo-setdefault)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

此指令用於設定標準 Runbook 中的預設符文。

<a id="api-uo-seteasyuo"></a>
### [UO.SetEasyUO](ZH-TW-UO-Topic-profiles-configuration#uo-seteasyuo)

[簡介&配置](ZH-TW-UO-Topic-profiles-configuration)

將值寫入 EasyUO 常規登錄（僅限 Windows）。

<a id="api-uo-setevent"></a>
### [UO.SetEvent](ZH-TW-UO-Topic-scripts-runtime#uo-setevent)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

Registers or removes a legacy C# event handler. Registration captures the current state and does **not** execute the handler immediately. Supported live events are `SeeNewPlayer`, `Death`, `ChangeHitPoints`, `ChangeMana`, and `ChangeStamina`; they are evaluated while the script yields through `UO.Wait`. `repeat=false/0` is one-shot and is automatically disabled after the first matching transition; `repeat=true/1` remains armed. For historical compatibility, a non-numeric third argument such as `'exec OnChange'` is treated as the handler name and enables repeating mode.

<a id="api-uo-seteventproc"></a>
### [UO.SetEventProc](ZH-TW-UO-Topic-scripts-runtime#uo-seteventproc)

[腳本與運行時](ZH-TW-UO-Topic-scripts-runtime)

Registers a repeating handler through the same live-state event engine as `UO.SetEvent`. `Procname=''` unregisters the event. Registration does not execute the handler immediately; the handler is evaluated on subsequent `UO.Wait` yields when the documented event transition occurs.

<a id="api-uo-setrec"></a>
### [UO.SetRec](ZH-TW-UO-Topic-record-playback#uo-setrec)

[錄音/回放](ZH-TW-UO-Topic-record-playback)

`UO.SetRec()` is the one-shot recorder. It clears the previous recording, arms capture, then lets the next compatible legacy `UO.*` command execute normally while storing the command name together with its typed arguments. The recorder disarms immediately after that one capture; `UO.UseRec()` replays the saved action.

<a id="api-uo-setseason"></a>
### [UO.SetSeason](ZH-TW-UO-Topic-sound-visual-environment#uo-setseason)

[Sound & Visual Environment](ZH-TW-UO-Topic-sound-visual-environment)

根據season_num設定季節： 0 - 預設（目前） 1 - 春天 2 - 夏天 3 - 秋天 4 - 冬天 5 - 荒涼（乾旱）

<a id="api-uo-setshowz"></a>
### [UO.SetShowZ](ZH-TW-UO-Topic-client-ui#uo-setshowz)

[Client UI](ZH-TW-UO-Topic-client-ui)

保存本地標誌 showZ (0/1)。此標誌與渲染無關：命令本身不包括高度顯示。它不應該被描述為有源開關UI。

<a id="api-uo-setsilentmode"></a>
### [UO.SetSilentMode](ZH-TW-UO-Topic-client-ui#uo-setsilentmode)

[Client UI](ZH-TW-UO-Topic-client-ui)

Controls automatic diagnostic output to the Info Window. When silent mode is disabled (`false`), Gump description/query helpers may both return their data and mirror the lines into the Info Window. When silent mode is enabled (`true`), those helpers return data without automatic Info Window output.

<a id="api-uo-setstatlockstate"></a>
### [UO.SetStatLockState](ZH-TW-UO-Topic-character-Part-4#uo-setstatlockstate)

[人物](ZH-TW-UO-Topic-character)

向伺服器發送請求以變更角色特徵的鎖定狀態。

<a id="api-uo-setstatstate"></a>
### [UO.SetStatState](ZH-TW-UO-Topic-character-Part-4#uo-setstatstate)

[人物](ZH-TW-UO-Topic-character)

SetStatLockState 的別名。

<a id="api-uo-shardname"></a>
### [UO.ShardName](ZH-TW-UO-Topic-client-connection#uo-shardname)

[客戶端與連線](ZH-TW-UO-Topic-client-connection)

傳回角色目前連線（或上次連線）的分片的名稱。

<a id="api-uo-shutdownwindows"></a>
### [UO.ShutdownWindows](ZH-TW-UO-Topic-conversion-compatibility#uo-shutdownwindows)

[轉換與相容性](ZH-TW-UO-Topic-conversion-compatibility)

明確禁止在 ClassicUO 中執行的註冊相容名稱：拋出 NativeSubrutineException。 Windows 不會關閉。不要用作工作系統關閉命令。

<a id="api-uo-snap"></a>
### [UO.Snap](ZH-TW-UO-Topic-client-ui#uo-snap)

[Client UI](ZH-TW-UO-Topic-client-ui)

透過TakeScreenshot保存客戶端的快照。如果沒有參數，則選擇標準名稱，quality=100 和 includeUi=1。質量僅限於1–100； includeUi 判斷介面是否啟用。傳回客戶端保存操作的結果。

<a id="api-uo-snoop"></a>
### [UO.Snoop](ZH-TW-UO-Topic-skills#uo-snoop)

[技能](ZH-TW-UO-Topic-skills)

開啟一個空容器，類似於對象，或如果未指定參數則由十字線顯示。

<a id="api-uo-sound"></a>
### [UO.Sound](ZH-TW-UO-Topic-sound-visual-environment#uo-sound)

[Sound & Visual Environment](ZH-TW-UO-Topic-sound-visual-environment)

根據sndnumber播放遊戲聲音。

<a id="api-uo-stealthcnt"></a>
### [UO.StealthCnt](ZH-TW-UO-Topic-skills#uo-stealthcnt)

[技能](ZH-TW-UO-Topic-skills)

傳回角色在潛行模式下所走的步數。

<a id="api-uo-stealthinfo"></a>
### [UO.ClientInfo](ZH-TW-UO-Topic-diagnostics-introspection#uo-clientinfo)

[診斷與自省](ZH-TW-UO-Topic-diagnostics-introspection)

Returns information about the actual product version and embedded ClassicUO / BadNewbie / C# IDE runtime as `[productName, productVersion, clientPath]`. The version is sourced from the current C# IDE product version instead of the old hard-coded compatibility value `1.0`.

<a id="api-uo-Convert.ToString"></a>
### UO.Str

[人物](ZH-TW-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-ticksanim"></a>
### [UO.TicksAnim](ZH-TW-UO-Topic-sound-visual-environment#uo-ticksanim)

[Sound & Visual Environment](ZH-TW-UO-Topic-sound-visual-environment)

以十分之一秒的形式傳回儲存的標籤 Timer。在此實作中，特別是當測試 Move() 成功時，它會被更新。這不是一個單獨的動畫幀計數器。

<a id="api-uo-ticksuse"></a>
### [UO.TicksUse](ZH-TW-UO-Topic-items-Part-2#uo-ticksuse)

[物品](ZH-TW-UO-Topic-items)

返回用于应用对象的存储标签UO.Timer。單位是十分之一秒。

<a id="api-uo-togglefly"></a>
### [UO.ToggleFly](ZH-TW-UO-Topic-character-Part-4#uo-togglefly)

[人物](ZH-TW-UO-Topic-character)

切換石像鬼角色的飛行模式。

<a id="api-uo-unsetarm"></a>
### [UO.UnsetArm](ZH-TW-UO-Topic-character-Part-5#uo-unsetarm)

[人物](ZH-TW-UO-Topic-character)

從記憶體中刪除儲存的武器組Name。

<a id="api-uo-unsetcatchbag"></a>
### [UO.UnsetCatchBag](ZH-TW-UO-Topic-containers#uo-unsetcatchbag)

[容器](ZH-TW-UO-Topic-containers)

重置目前的“catch bag”。

<a id="api-uo-usefromground"></a>
### [UO.UseFromGround](ZH-TW-UO-Topic-items-Part-2#uo-usefromground)

[物品](ZH-TW-UO-Topic-items)

在地面上尋找指定類型和顏色的物體，然後使用（double-單擊）它。

<a id="api-uo-useotherpaperdollscroll"></a>
### [UO.UseOtherPaperdollScroll](ZH-TW-UO-Topic-character-Part-5#uo-useotherpaperdollscroll)

[人物](ZH-TW-UO-Topic-character)

開啟指定手機的角色狀態捲動（角色狀態，來自紙娃娃視窗）。

<a id="api-uo-useproxy"></a>
### [UO.UseProxy](ZH-TW-UO-Topic-proxy#uo-useproxy)

[代理伺服器](ZH-TW-UO-Topic-proxy)

Compatibility query for proxy mode. The current ClassicUO/C# embedded runtime does not expose a separate proxy transport, so this returns `0` rather than pretending the normal game connection is a proxy.

<a id="api-uo-userec"></a>
### [UO.UseRec](ZH-TW-UO-Topic-record-playback#uo-userec)

[錄音/回放](ZH-TW-UO-Topic-record-playback)

Replays the command and typed arguments stored by the `UO.SetRec()` recorder through the same legacy compatibility dispatcher. Replay does not consume the recording, so the same action can be executed repeatedly. If no valid recording exists, `UO.UseRec()` performs no action and reports the missing recording in a connected client.

<a id="api-uo-useselfpaperdollscroll"></a>
### [UO.UseSelfPaperdollScroll](ZH-TW-UO-Topic-character-Part-5#uo-useselfpaperdollscroll)

[人物](ZH-TW-UO-Topic-character)

開啟目前角色的角色狀態捲軸（從紙娃娃視窗）。

<a id="api-uo-usevirtue"></a>
### [UO.UseVirtue](ZH-TW-UO-Topic-quests-virtues#uo-usevirtue)

[任務與美德](ZH-TW-UO-Topic-quests-virtues)

啟動指定的美德。

<a id="api-uo-version"></a>
### [UO.Version](ZH-TW-UO-Topic-diagnostics-introspection#uo-version)

[診斷與自省](ZH-TW-UO-Topic-diagnostics-introspection)

Prints the real C# product version from the active ClassicUO / BadNewbie / C# IDE client. The value is sourced from the live product-version bridge and is not a hard-coded compatibility placeholder.
