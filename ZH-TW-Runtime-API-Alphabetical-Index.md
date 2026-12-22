[Українська](Runtime-API-Alphabetical-Index) · [Русский](RU-Runtime-API-Alphabetical-Index) · [English](EN-Runtime-API-Alphabetical-Index) · [Deutsch](DE-Runtime-API-Alphabetical-Index) · [Français](FR-Runtime-API-Alphabetical-Index) · [Italiano](IT-Runtime-API-Alphabetical-Index) · [Español](ES-Runtime-API-Alphabetical-Index) · [繁體中文](ZH-TW-Runtime-API-Alphabetical-Index) · [日本語](JA-Runtime-API-Alphabetical-Index) · [한국어](KO-Runtime-API-Alphabetical-Index)

# 遊戲APIUO：字母索引

[遊戲客戶端事件](ZH-TW-CSharp-Events#uo-client-events)



[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

已全部註冊 C#-名字出現在單獨的卡片上。姓名註冊於 C# 重要的;卡中給出了簽名和可接受的值。

[何時使用 UO 命令](ZH-TW-API-When-to-Use)

<!-- UO-ALPHABET-NAV -->
<!-- UO-PURPOSE-SUMMARIES -->

[A](ZH-TW-Runtime-API-Alphabetical-Index#uo-letter-a) · [B](ZH-TW-Runtime-API-Alphabetical-Index#uo-letter-b) · [C](ZH-TW-Runtime-API-Alphabetical-Index#uo-letter-c) · [D](ZH-TW-Runtime-API-Alphabetical-Index#uo-letter-d) · [E](ZH-TW-Runtime-API-Alphabetical-Index#uo-letter-e) · [F](ZH-TW-Runtime-API-Alphabetical-Index#uo-letter-f) · [G](ZH-TW-Runtime-API-Alphabetical-Index#uo-letter-g) · [H](ZH-TW-Runtime-API-Alphabetical-Index#uo-letter-h) · [I](ZH-TW-Runtime-API-Alphabetical-Index#uo-letter-i) · [J](ZH-TW-Runtime-API-Alphabetical-Index#uo-letter-j) · [K](ZH-TW-Runtime-API-Alphabetical-Index#uo-letter-k) · [L](ZH-TW-Runtime-API-Alphabetical-Index#uo-letter-l) · [M](ZH-TW-Runtime-API-Alphabetical-Index#uo-letter-m) · [N](ZH-TW-Runtime-API-Alphabetical-Index#uo-letter-n) · [O](ZH-TW-Runtime-API-Alphabetical-Index#uo-letter-o) · [P](ZH-TW-Runtime-API-Alphabetical-Index#uo-letter-p) · [Q](ZH-TW-Runtime-API-Alphabetical-Index#uo-letter-q) · [R](ZH-TW-Runtime-API-Alphabetical-Index#uo-letter-r) · [S](ZH-TW-Runtime-API-Alphabetical-Index#uo-letter-s) · [T](ZH-TW-Runtime-API-Alphabetical-Index#uo-letter-t) · [U](ZH-TW-Runtime-API-Alphabetical-Index#uo-letter-u) · [V](ZH-TW-Runtime-API-Alphabetical-Index#uo-letter-v) · [W](ZH-TW-Runtime-API-Alphabetical-Index#uo-letter-w) · [X](ZH-TW-Runtime-API-Alphabetical-Index#uo-letter-x) · [Y](ZH-TW-Runtime-API-Alphabetical-Index#uo-letter-y) · [Z](ZH-TW-Runtime-API-Alphabetical-Index#uo-letter-z)

<a name="uo-letter-a"></a>

## A

- [UO.ActivateHandle](ZH-TW-UO-Commands-01#entry-api-uo-activatehandle) — 請求 Windows/SDL 將目前用戶端視窗置於最前面。沒有爭論或結果。這是一個視窗命令，而不是一個專案、技能或目標應用程式；實際焦點取決於視窗系統。
- [UO.AddChatUserIgnore](ZH-TW-UO-Commands-01#entry-api-uo-addchatuserignore) — 將寄件者姓名新增至本機日誌訊息過濾清單。過濾器在此客戶端上運行，不會向伺服器發送請求。
- [UO.AddDir](ZH-TW-UO-Commands-01#entry-api-uo-adddir) — 該值被加入到目前運行時狀態的清單`AddDir`中。呼叫本身不傳遞運動資料包，不移動角色，也沒有用於讀取此列表的已記錄的公共 getter。
- [UO.AddFigure](ZH-TW-UO-Commands-01#entry-api-uo-addfigure) — 將本地人物新增至 ClassicUO 世界地圖並返回其 ID。該數字儲存在客戶端，不會通知遊戲伺服器。
- [UO.AddFindList](ZH-TW-UO-Commands-01#entry-api-uo-addfindlist) — 將規則 type/hue 加入 UO.FindList 的命名集。此集合可讓您重複搜尋多種類型的物件或手機，並按新增順序設定類型的優先順序。
- [UO.AddGate](ZH-TW-UO-Commands-01#entry-api-uo-addgate) — 該值被加入到目前運行時狀態的清單`AddGate`中。在 ClassicUO 中，此相容性清單不會觸發遊戲操作，並且沒有記錄的公共 getter 可供讀取。
- [UO.AddGumpIgnoreByID](ZH-TW-UO-Commands-01#entry-api-uo-addgumpignorebyid) — 將數字 ID gigp 加入 `UO.GetGumpInfo` 使用的本地異常清單。
- [UO.AddGumpIgnoreBySerial](ZH-TW-UO-Commands-01#entry-api-uo-addgumpignorebyserial) — 將 serial gutp 加入 `UO.GetGumpInfo` 使用的本地異常清單中。
- [UO.AddIgnoreList](ZH-TW-UO-Commands-01#entry-api-uo-addignorelist) — 準備一組在搜尋時應跳過的命名事物：例如，不要選擇金色或不要選擇某種顏色的事物。此規則由type和hue指定，因此它適用於所有合適的對象，包括後來出現的對象。設定完成後，透過SelectIgnoreList啟用撥號。
- [UO.AddJournalIgnore](ZH-TW-UO-Commands-01#entry-api-uo-addjournalignore) — 為 ClassicUO 遊戲日誌條目新增本機文字篩選器。
- [UO.AddObject](ZH-TW-UO-Commands-01#entry-api-uo-addobject) — 儲存命名的 serial 物件以供腳本稍後使用。雙參數形式立即指定物件；單參數觸發遊標對物件的選擇。
- [UO.AddRecall](ZH-TW-UO-Commands-01#entry-api-uo-addrecall) — 該值被加入到目前運行時狀態的清單`AddRecall`中。在 ClassicUO 中，此相容性清單本身不會發送遊戲命令，並且沒有記錄的公共 getter 可供讀取。
- [UO.AddStep](ZH-TW-UO-Commands-01#entry-api-uo-addstep) — 每次呼叫都會將參數的字串表示形式加入到目前運行時狀態的清單 `AddStep` 中。此遺留條目不發送運動命令，並且在當前實作中沒有公共 getter。
- [UO.AddToJournal](ZH-TW-UO-Commands-01#entry-api-uo-addtojournal) — 顯示有​​關腳本進度或停止條件的本機訊息。你可以看到它，而不是其他玩家。
- [UO.AddToSystemJournal](ZH-TW-UO-Commands-01#entry-api-uo-addtosystemjournal) — 顯示有​​關腳本進度或停止條件的本機訊息。你可以看到它，而不是其他玩家。
- [UO.AddToSystemJournalEx](ZH-TW-UO-Commands-01#entry-api-uo-addtosystemjournalex) — 將本機行輸出到遊戲視窗並記錄指定設計的近似顯示。對於可區分的腳本診斷訊息很有用。
- [UO.AddType](ZH-TW-UO-Commands-01#entry-api-uo-addtype) — 儲存項目或正文圖形類型mobile的友善名稱。例如，在UO.AddType("bandage", 0x0E21)之後，您可以透過名稱「bandage」搜尋或使用繃帶，而無需在每行重複數字type。這是設定一個名稱→圖形映射，而不是建立一個專案或記住一個特定的ID。
- [UO.AddUserStatic](ZH-TW-UO-Commands-01#entry-api-uo-adduserstatic) — 將自訂靜態條目新增至本機腳本狀態。數字graphic用於探路器進行局部障礙物檢查；該物件不是在伺服器上建立的。使用未編號文字的雙參數呼叫會保留舊值，並且不會在路徑查找器中新增靜態。
- [UO.Alarm](ZH-TW-UO-Commands-01#entry-api-uo-alarm) — 將單字 Alarm 列印到本地 ClassicUO 系統日誌。用作腳本中條件發生情況的註解。
- [UO.Alive](ZH-TW-UO-Commands-01#entry-api-uo-alive) — 檢查是否有沒有死亡跡象的物體。
- [UO.AllPrice](ZH-TW-UO-Commands-01#entry-api-uo-allprice) — 將商品放入供應商的庫存後啟用自動價格輸入。团队本身不携带物品。首先打开模式，然后拖动项目。价格仅在相应的服务器请求后发送。第二个参数过滤项目的TYPE。
- [UO.AlwaysRun](ZH-TW-UO-Commands-01#entry-api-uo-alwaysrun) — 本次執行的持續跑步原則.
- [UO.ApiNameExists](ZH-TW-UO-Commands-01#entry-api-uo-apinameexists) — 檢查正在呼叫的本機函數名稱的註冊。
- [UO.ApiParameterExists](ZH-TW-UO-Commands-01#entry-api-uo-apiparameterexists) — 檢查運行時值或命名物件是否已註冊。
- [UO.ApiSignatureExists](ZH-TW-UO-Commands-01#entry-api-uo-apisignatureexists) — 使用給定數量的參數測試名稱的註冊。
- [UO.Arm](ZH-TW-UO-Commands-01#entry-api-uo-arm) — 恢復先前保存的一組命名的武器和盾牌。
- [UO.Armor](ZH-TW-UO-Commands-01#entry-api-uo-armor) — 讀取目前角色的抵抗力場：物理護甲/抵抗力。
- [UO.Attack](ZH-TW-UO-Commands-01#entry-api-uo-attack) — 將攻擊請求定向到特定的serial。適合當目標已被使用者選擇或被其他團隊找到時；這裡沒有按服裝/距離進行獨立搜尋。
- [UO.AttackNearest](ZH-TW-UO-Commands-01#entry-api-uo-attacknearest) — 選擇一個合適的戰鬥目標並將其傳遞給攻擊處理程序。過濾器限制可接受的字元；自訂classMask設定設備和類別優先級，最近的-類別內的選擇。
- [UO.AutoBuy](ZH-TW-UO-Commands-01#entry-api-uo-autobuy) — 建立、更新或移除此執行之 default 清單的規則。新規則會啟用，但不會自動啟用已停用的清單。圖形設定檔不會改變。
- [UO.AutoBuyDelay](ZH-TW-UO-Commands-01#entry-api-uo-autobuydelay) — 無參數時讀取；一個參數時修改 — 自動購買延遲.
- [UO.AutoBuyEnabled](ZH-TW-UO-Commands-02#entry-api-uo-autobuyenabled) — 無參數時讀取；一個參數時修改 — 自動購買.
- [UO.AutoBuyEx](ZH-TW-UO-Commands-02#entry-api-uo-autobuyex) — 建立、更新或移除此執行之 default 清單的規則。新規則會啟用，但不會自動啟用已停用的清單。圖形設定檔不會改變。
- [UO.AutoBuyLists](ZH-TW-UO-Commands-02#entry-api-uo-autobuylists) — 無參數時讀取；一個參數時修改 — 購買規則清單.
- [UO.AutoBuyRules](ZH-TW-UO-Commands-02#entry-api-uo-autobuyrules) — 無參數時讀取；一個參數時修改 — 購買規則.
- [UO.AutoCloseDoorDelayMs](ZH-TW-UO-Commands-02#entry-api-uo-autoclosedoordelayms) — 無參數時讀取；一個參數時修改 — 關門延遲.
- [UO.AutoCloseDoors](ZH-TW-UO-Commands-02#entry-api-uo-autoclosedoors) — 無參數時讀取；一個參數時修改 — 通過後自動關門.
- [UO.AutoloadFile](ZH-TW-UO-Commands-02#entry-api-uo-autoloadfile) — 無參數時讀取；一個參數時修改 — 啟動檔選擇.
- [UO.AutoLootBagSerial](ZH-TW-UO-Commands-02#entry-api-uo-autolootbagserial) — 無參數時讀取；一個參數時修改 — 戰利品目標背包.
- [UO.AutoLootDelay](ZH-TW-UO-Commands-02#entry-api-uo-autolootdelay) — 無參數時讀取；一個參數時修改 — 拾取延遲.
- [UO.AutoLootEnabled](ZH-TW-UO-Commands-02#entry-api-uo-autolootenabled) — 無參數時讀取；一個參數時修改 — 自動拾取戰利品.
- [UO.AutoLootFromGround](ZH-TW-UO-Commands-02#entry-api-uo-autolootfromground) — 無參數時讀取；一個參數時修改 — 拾取地面物品.
- [UO.AutoLootLists](ZH-TW-UO-Commands-02#entry-api-uo-autolootlists) — 無參數時讀取；一個參數時修改 — 戰利品規則清單.
- [UO.AutoLootRange](ZH-TW-UO-Commands-02#entry-api-uo-autolootrange) — 無參數時讀取；一個參數時修改 — 拾取半徑.
- [UO.AutoLootRules](ZH-TW-UO-Commands-02#entry-api-uo-autolootrules) — 無參數時讀取；一個參數時修改 — 戰利品規則.
- [UO.AutoMenu](ZH-TW-UO-Commands-02#entry-api-uo-automenu) — 更新時，用戶端會尋找標題包含 `prompt` 的已開啟選單及文字包含 `choice` 的項目，且不區分大小寫。擁有者有效期間，規則可持續回應，直到明確取消。
- [UO.AutoNavigateAroundObstacles](ZH-TW-UO-Commands-02#entry-api-uo-autonavigatearoundobstacles) — 無參數時讀取；一個參數時修改 — Step 指令的避障.
- [UO.AutoSell](ZH-TW-UO-Commands-02#entry-api-uo-autosell) — 建立、更新或移除此執行之 default 清單的規則。新規則會啟用，但不會自動啟用已停用的清單。圖形設定檔不會改變。
- [UO.AutoSellDelay](ZH-TW-UO-Commands-02#entry-api-uo-autoselldelay) — 無參數時讀取；一個參數時修改 — 自動出售延遲.
- [UO.AutoSellEnabled](ZH-TW-UO-Commands-02#entry-api-uo-autosellenabled) — 無參數時讀取；一個參數時修改 — 自動出售.
- [UO.AutoSellLists](ZH-TW-UO-Commands-02#entry-api-uo-autoselllists) — 無參數時讀取；一個參數時修改 — 出售規則清單.
- [UO.AutoSellRules](ZH-TW-UO-Commands-02#entry-api-uo-autosellrules) — 無參數時讀取；一個參數時修改 — 出售規則.

<a name="uo-letter-b"></a>

## B

- [UO.Backpack](ZH-TW-UO-Commands-02#entry-api-uo-backpack) — 返回目前角色裝備背包的ID。
- [UO.BandageSelf](ZH-TW-UO-Commands-02#entry-api-uo-bandageself) — 將角色放置為UO.Wait目標並使用從背包中選擇的`0x0E21`類型繃帶。該操作由客戶端發送並由伺服器非同步執行。
- [UO.BookClearText](ZH-TW-UO-Commands-02#entry-api-uo-bookcleartext) — 從打開的可編輯書籍的所有頁面中刪除文本，保留標題和作者。
- [UO.BookGetPageText](ZH-TW-UO-Commands-02#entry-api-uo-bookgetpagetext) — 閱讀最後打開的一本書的一頁文字。
- [UO.BookSetHeader](ZH-TW-UO-Commands-02#entry-api-uo-booksetheader) — 指定開啟的可編輯書籍的標題和作者。
- [UO.BookSetPageText](ZH-TW-UO-Commands-02#entry-api-uo-booksetpagetext) — 替換已開啟的可編輯書籍的一頁文字。
- [UO.BookSetText](ZH-TW-UO-Commands-02#entry-api-uo-booksettext) — 從打開的可編輯書籍的第一頁寫入文字。
- [UO.Bow](ZH-TW-UO-Commands-02#entry-api-uo-bow) — 透過發送弓角色的動作 GameActions.EmoteAction.
- [UO.Buy](ZH-TW-UO-Commands-02#entry-api-uo-buy) — 建立、更新或移除此執行之 default 清單的規則。新規則會啟用，但不會自動啟用已停用的清單。圖形設定檔不會改變。

<a name="uo-letter-c"></a>

## C

- [UO.CalcDir](ZH-TW-UO-Commands-02#entry-api-uo-calcdir) — 計算從一個世界點到另一個世界點的方向。角色不動。
- [UO.CallSub](ZH-TW-UO-Commands-02#entry-api-uo-callsub) — 啟動前透過 RegisterRoutine(name, handler) 在目前執行中註冊的 C# 委託。呼叫在助手完成之前返回控制權；一項已註冊的任務不能強加給自己。
- [UO.CancelAllMenuHooks](ZH-TW-UO-Commands-02#entry-api-uo-cancelallmenuhooks) — 從舊客戶端伺服器選單中刪除所有已註冊的自動掛鉤。
- [UO.CancelGump](ZH-TW-API-UO-CancelGump) — 透過相容的解析器CloseSimpleGump關閉選定的伺服器口令。
- [UO.CancelMenu](ZH-TW-API-UO-CancelMenu) — 從舊客戶端伺服器選單中刪除所有已註冊的自動掛鉤。
- [UO.CancelMove](ZH-TW-UO-Commands-02#entry-api-uo-cancelmove) — 禁止腳本透過 MoveOff 進一步移動。
- [UO.CancelTarget](ZH-TW-API-UO-CancelTarget) — 取消活動遊標並清除準備好的十字線響應。
- [UO.CancelTrade](ZH-TW-UO-Commands-02#entry-api-uo-canceltrade) — 取消選定的交換並關閉其視窗。
- [UO.CancelWaitTarget](ZH-TW-UO-Commands-02#entry-api-uo-cancelwaittarget) — 清除準備好的十字準線響應。
- [UO.CanChangeName](ZH-TW-UO-Commands-02#entry-api-uo-canchangename) — 檢查客戶端能夠重新命名 mobile 的已知標誌。
- [UO.Cast](ZH-TW-UO-Commands-02#entry-api-uo-cast) — 請求使用名字咒語。恰好一個參數：spellName，例如UO.Cast("Heal")。單獨選擇目標：使用滑鼠使用出現的十字線或經過WaitTargetObject之前的Cast。接受請求並不確認效果成功。
- [UO.CastAbility](ZH-TW-UO-Commands-02#entry-api-uo-castability) — 透過切換當前武器的選定能力 UseAbility：再次呼叫已選擇的能力會刪除選擇。
- [UO.CastToObject](ZH-TW-UO-Commands-03#entry-api-uo-casttoobject) — 放置一個等待的物體目標並按名稱或數字ID發送咒語。
- [UO.ChangeJournalLength](ZH-TW-UO-Commands-03#entry-api-uo-changejournallength) — 變更保留的客戶端日誌歷史記錄限制。
- [UO.ChangeProfile](ZH-TW-UO-Commands-03#entry-api-uo-changeprofile) — 會話斷開連線時變更下一個自客戶端連線的選定設定檔。
- [UO.CharacterTitle](ZH-TW-UO-Commands-03#entry-api-uo-charactertitle) — 讀取已經接收到的本地資料。該請求不會開啟狀態，也不會強制伺服器發送更新。死亡、地圖轉換或物件刪除後，兩次呼叫之間的值可能會改變。
- [UO.CharName](ZH-TW-UO-Commands-03#entry-api-uo-charname) — 讀取已經接收到的本地資料。該請求不會開啟狀態，也不會強制伺服器發送更新。死亡、地圖轉換或物件刪除後，兩次呼叫之間的值可能會改變。
- [UO.CharPrint](ZH-TW-UO-Commands-03#entry-api-uo-charprint) — 在載入的物件上方建立只有您可見的銘文：例如，所選目標的標記或角色上方的警告。這不是角色的講話或遊戲視窗底部的消息。
- [UO.CharTitle](ZH-TW-UO-Commands-03#entry-api-uo-chartitle) — 讀取已經接收到的本地資料。該請求不會開啟狀態，也不會強制伺服器發送更新。死亡、地圖轉換或物件刪除後，兩次呼叫之間的值可能會改變。
- [UO.CheckLag](ZH-TW-UO-Commands-03#entry-api-uo-checklag) — 檢查是否在指定時間內收到來自遊戲伺服器的新回應。在網路延遲後繼續腳本之前很方便。
- [UO.CheckLOS](ZH-TW-UO-Commands-03#entry-api-uo-checklos) — 透過 CheckPortableLineOfSight 檢查兩個地圖點之間的線路的局部通過性。
- [UO.CircleTrans](ZH-TW-UO-Commands-03#entry-api-uo-circletrans) — 讀取或更改活動設定檔的透明度圓設定。
- [UO.ClearBadLocationList](ZH-TW-UO-Commands-03#entry-api-uo-clearbadlocationlist) — 刪除SetBadLocation保存的所有對。
- [UO.ClearBadObjectList](ZH-TW-UO-Commands-03#entry-api-uo-clearbadobjectlist) — 刪除目前運行時由SetBadObject新增的所有type/hue/半徑規則。
- [UO.ClearChatUserIgnore](ZH-TW-UO-Commands-03#entry-api-uo-clearchatuserignore) — 刪除所有不區分大小寫的寄件者姓名過濾器JournalManager。
- [UO.ClearClassMask](ZH-TW-UO-Commands-03#entry-api-uo-clearclassmask) — 刪除目前腳本運行時的一項自訂裝置規則或所有規則。在重新配置集或停用臨時優先權之前很有用。
- [UO.ClearContextMenu](ZH-TW-UO-Commands-03#entry-api-uo-clearcontextmenu) — 刪除目前的本機上下文選單模型。
- [UO.ClearFigures](ZH-TW-UO-Commands-03#entry-api-uo-clearfigures) — 刪除所有自訂地圖形狀及其運行時條目。
- [UO.ClearFindList](ZH-TW-UO-Commands-03#entry-api-uo-clearfindlist) — 刪除目前運行時的一個命名搜尋集或所有集AddFindList的定義。在重新配置過濾器之前使用，以防止規則堆積。
- [UO.ClearGumpsIgnore](ZH-TW-UO-Commands-03#entry-api-uo-cleargumpsignore) — 清除兩組被忽略的gump ID 和gump serial 運行時間。
- [UO.ClearIgnoreList](ZH-TW-UO-Commands-03#entry-api-uo-clearignorelist) — 重置搜尋例外。有名字 - 只有一套type/hue。無參數 - 所有命名集和所有透過 Ignore 新增的 serial。使用乾淨的規則開始新的排序很有用。
- [UO.ClearInfoWindow](ZH-TW-UO-Commands-03#entry-api-uo-clearinfowindow) — 清除客戶端文字視窗的行。
- [UO.ClearJournal](ZH-TW-UO-Commands-03#entry-api-uo-clearjournal) — 從共用本機日誌中刪除行。
- [UO.ClearJournalIgnore](ZH-TW-UO-Commands-03#entry-api-uo-clearjournalignore) — 刪除所有文字過濾器JournalManager。
- [UO.ClearShopList](ZH-TW-UO-Commands-03#entry-api-uo-clearshoplist) — 清除此擁有者的購買／出售規則並停用兩項自動化。清單定義及戰利品規則保留，已傳送的伺服器請求不會撤銷。
- [UO.ClearSystemJournal](ZH-TW-UO-Commands-03#entry-api-uo-clearsystemjournal) — 刪除帶有作者姓名 System 的行。
- [UO.ClearUserStatics](ZH-TW-UO-Commands-03#entry-api-uo-clearuserstatics) — 刪除所有使用者靜態運行時條目和本機靜態管理器物件。
- [UO.Click](ZH-TW-UO-Commands-03#entry-api-uo-click) — 透過 GameActions.SingleClick 發送物件的點選。
- [UO.ClickOnObject](ZH-TW-UO-Commands-03#entry-api-uo-clickonobject) — 透過 GameActions.SingleClick 發送物件的點選。
- [UO.ClientHide](ZH-TW-UO-Commands-03#entry-api-uo-clienthide) — 僅在ClassicUO顯示中隱藏serial已裝載的物品或其他角色，包括容器、紙娃娃和裝備的物品。
- [UO.ClientInfo](ZH-TW-UO-Commands-03#entry-api-uo-clientinfo) — 讀取有關正在運行的客戶端的簡要資訊。
- [UO.ClientMarkChar](ZH-TW-UO-Commands-03#entry-api-uo-clientmarkchar) — 更新客戶端標籤LastTarget和/或LastAttack。
- [UO.ClientPath](ZH-TW-UO-Commands-03#entry-api-uo-clientpath) — 返回客戶端安裝/可執行目錄。
- [UO.ClientPrint](ZH-TW-UO-Commands-03#entry-api-uo-clientprint) — 顯示有​​關腳本進度或停止條件的本機訊息。你可以看到它，而不是其他玩家。
- [UO.ClientPrintEx](ZH-TW-UO-Commands-03#entry-api-uo-clientprintex) — 在載入的物件上方建立只有您可見的銘文：例如，所選目標的標記或角色上方的警告。這不是角色的講話或遊戲視窗底部的消息。
- [UO.ClientProfilePath](ZH-TW-UO-Commands-03#entry-api-uo-clientprofilepath) — 傳回目前客戶端設定檔目錄。
- [UO.ClientRequestObjectTarget](ZH-TW-UO-Commands-03#entry-api-uo-clientrequestobjecttarget) — 開啟本地十字準線以手動選擇項目或角色。
- [UO.ClientRequestTileTarget](ZH-TW-UO-Commands-03#entry-api-uo-clientrequesttiletarget) — 開啟本地十字線以手動選擇點/圖塊或物件。
- [UO.ClientTargetResponse](ZH-TW-UO-Commands-03#entry-api-uo-clienttargetresponse) — 將最後一個本地ClientRequest*的結果複製到陣列中。
- [UO.ClientTargetResponsePresent](ZH-TW-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) — 檢查是否收到對最後一個本地選擇請求的回應。
- [UO.CloseClientGump](ZH-TW-UO-Commands-04#entry-api-uo-closeclientgump) — 刪除 ServerSerial 與傳遞的 ID 相符的本機伺服器口令。
- [UO.CloseClientUIWindow](ZH-TW-UO-Commands-04#entry-api-uo-closeclientuiwindow) — 關閉特定物件的指定類型的本機用戶端視窗。例如，您可以刪除角色的紙娃娃、他的狀態或背包視窗。該命令不會關閉遊戲用戶端，也不會回應伺服器的 Gump 按鈕。
- [UO.CloseHandle](ZH-TW-UO-Commands-04#entry-api-uo-closehandle) — 透過 Client.Game.Exit 請求當前客戶端應用程式退出。
- [UO.CloseMenu](ZH-TW-UO-Commands-04#entry-api-uo-closemenu) — 透過CancelForBadNewbie取消所有活動的舊伺服器選單。
- [UO.CloseSimpleGump](ZH-TW-UO-Commands-04#entry-api-uo-closesimplegump) — 本地關閉允許透過嚴格索引關閉的伺服器口令。
- [UO.CloseUO](ZH-TW-UO-Commands-04#entry-api-uo-closeuo) — 透過 Client.Game.Exit 請求當前客戶端應用程式退出。
- [UO.ColdResist](ZH-TW-UO-Commands-04#entry-api-uo-coldresist) — 讀取目前角色的抵抗力場：冷。
- [UO.ColorPrint](ZH-TW-UO-Commands-04#entry-api-uo-colorprint) — 顯示有​​關腳本進度或停止條件的本機訊息。你可以看到它，而不是其他玩家。
- [UO.CommandPrefix](ZH-TW-UO-Commands-04#entry-api-uo-commandprefix) — 無參數時讀取；一個參數時修改 — 聊天指令前綴.
- [UO.ConColor](ZH-TW-UO-Commands-04#entry-api-uo-concolor) — 為該腳本運行時的後續系統訊息設定 UO hue。
- [UO.ConfirmTrade](ZH-TW-UO-Commands-04#entry-api-uo-confirmtrade) — 在選定的交易所上設定自訂同意標誌。
- [UO.Connect](ZH-TW-API-UO-Connect) — 請求連線或重新連線目前客戶端會話。
- [UO.Connected](ZH-TW-API-UO-Connected) — 檢查當前會話是否在遊戲世界中以及其遊戲連線是否開啟。在角色動作之前或等待輸入時使用。
- [UO.ConnectedTime](ZH-TW-UO-Commands-04#entry-api-uo-connectedtime) — 返回角色最後一次成功進入世界的日曆標記。協助您了解在繼續執行相同任務之前等待或暫停期間連線是否已變更。
- [UO.ConsoleEntryReply](ZH-TW-UO-Commands-04#entry-api-uo-consoleentryreply) — 透過 MessageManager.SendServerPromptResponse 以文字回覆活動伺服器提示。
- [UO.ConsoleEntryUnicodeReply](ZH-TW-UO-Commands-04#entry-api-uo-consoleentryunicodereply) — 透過 MessageManager.SendServerPromptResponse 以文字回覆活動伺服器提示。
- [UO.ConsolePrint](ZH-TW-UO-Commands-04#entry-api-uo-consoleprint) — 顯示有​​關腳本進度或停止條件的本機訊息。你可以看到它，而不是其他玩家。
- [UO.ContainerOf](ZH-TW-UO-Commands-04#entry-api-uo-containerof) — 讀取該項目的直接父項。
- [UO.ContainerOff](ZH-TW-UO-Commands-04#entry-api-uo-containeroff) — 重設指定的接收運行時容器。
- [UO.ConvertIntegerToFlags](ZH-TW-UO-Commands-04#entry-api-uo-convertintegertoflags) — 將圖塊標誌的數字遮罩解析為枚舉名稱TileFlag的陣列。
- [UO.Count](ZH-TW-UO-Commands-04#entry-api-uo-count) — 執行搜尋並彙總找到的項目的單位。
- [UO.CountEx](ZH-TW-API-UO-CountEx) — 計算容器直接內容的物品數量，不搜尋巢狀袋子。地面搜尋也會計入符合條件的角色/NPC，每個算一個。FindDistance、FindVertical 與 Ignore 仍然有效。不會改變 FindItem、FindCount、FindFullQuantity 或 GetFoundItems。
- [UO.CountGround](ZH-TW-UO-Commands-04#entry-api-uo-countground) — 執行搜尋並彙總找到的項目的單位。

<a name="uo-letter-d"></a>

## D

- [UO.Date](ZH-TW-UO-Commands-04#entry-api-uo-date) — 讀取編號為YYMMDD的電腦本地日曆日期。對於命名一系列日常活動或偵測日期變更很有用。
- [UO.Dead](ZH-TW-UO-Commands-04#entry-api-uo-dead) — 讀取本機模型：不開啟目標、不要求狀態、不更改標誌、不發送資料包。即使在從字典中刪除條目之前，被破壞的物件也被視為遺失。
- [UO.DeleteFindList](ZH-TW-UO-Commands-04#entry-api-uo-deletefindlist) — 刪除與指定清單、list/type或list/type/color前綴相符的所有定義。允許您刪除一種類型的項目或特定的hue，同時保留其餘的設定規則。
- [UO.DeleteIgnoreList](ZH-TW-UO-Commands-04#entry-api-uo-deleteignorelist) — 刪除整個命名過濾器或其中選定的規則。當需要允許特定的 type 或 hue 返回搜尋時使用，保留其他例外。
- [UO.DeleteJournal](ZH-TW-UO-Commands-04#entry-api-uo-deletejournal) — 從共用本機日誌中刪除行。
- [UO.DeleteObject](ZH-TW-UO-Commands-04#entry-api-uo-deleteobject) — 從運行時表中刪除儲存的物件名稱。
- [UO.Dex](ZH-TW-UO-Commands-04#entry-api-uo-dex) — 讀取角色目前的敏捷度（Dexterity，DEX）。
- [UO.Dexterity](ZH-TW-UO-Commands-04#entry-api-uo-dexterity) — 讀取角色目前的敏捷度（Dexterity，DEX）。
- [UO.Dir](ZH-TW-UO-Commands-04#entry-api-uo-dir) — 從客戶端模型讀取字元方向。
- [UO.Direction](ZH-TW-UO-Commands-04#entry-api-uo-direction) — 從客戶端模型讀取字元方向。
- [UO.Disarm](ZH-TW-UO-Commands-04#entry-api-uo-disarm) — 移除手中的武器和盾牌：層1和2。不影響衣物。
- [UO.Disconnect](ZH-TW-API-UO-Disconnect) — 中斷目前或已安裝的用戶端傳輸並準備重新連線的腳本。
- [UO.DisconnectedTime](ZH-TW-API-UO-DisconnectedTime) — 返回上次遊戲連線遺失的日曆標記。需要診斷中斷並估計完成連線的持續時間，而不是確定登入嘗試的次數。
- [UO.Dismount](ZH-TW-API-UO-Dismount) — Mount 與 Dismount 直接傳送使用物件請求，不需要手動雙擊，也不會套用戰鬥模式攻擊行為。int 是 Mount 層目前物品的 serial，並非成功旗標。伺服器回覆是非同步的：Mount 可能仍回傳 0，Dismount 可能回傳移除前的 serial。請在回覆後檢查 ObjAtLayer("Mount")。
- [UO.Dist](ZH-TW-UO-Commands-04#entry-api-uo-dist) — 計算兩個世界點之間的像元距離：X 和 Y 之間的最大絕對差。
- [UO.Drag](ZH-TW-UO-Commands-05#entry-api-uo-drag) — 將特定項目提升到遊標處；一個單獨的四參數形式在 Windows 視窗中拖曳滑鼠。
- [UO.DragItem](ZH-TW-UO-Commands-05#entry-api-uo-dragitem) — 拾取特定項目並在運行時記住 DropItem。
- [UO.Dress](ZH-TW-UO-Commands-05#entry-api-uo-dress) — 恢復先前儲存的命名服裝套裝。
- [UO.DressSavedSet](ZH-TW-UO-Commands-05#entry-api-uo-dresssavedset) — 恢復不帶名字叫UO.SetDress()保存的一套衣服。
- [UO.DressSpeed](ZH-TW-UO-Commands-05#entry-api-uo-dressspeed) — 讀取或設定目前運轉時間中穿衣/脫衣操作之間的暫停。有助于避免针对服务器规则过快地发送一系列操作。
- [UO.Drop](ZH-TW-UO-Commands-05#entry-api-uo-drop) — 執行指定物品的完整傳送，預設傳送到角色下方的地面。
- [UO.DropCheckCoord](ZH-TW-UO-Commands-05#entry-api-uo-dropcheckcoord) — 將物品掉落在地面上時讀取或更改座標範圍檢查。
- [UO.DropDelay](ZH-TW-UO-Commands-05#entry-api-uo-dropdelay) — 讀取或更改專案傳輸使用的GrabDelay運行時延遲。
- [UO.DropHere](ZH-TW-UO-Commands-05#entry-api-uo-drophere) — 將整個指定的物品/堆疊轉移到角色目前位置的地面上。
- [UO.DropItem](ZH-TW-UO-Commands-05#entry-api-uo-dropitem) — 重置之前在同一運行時間內透過 Drag/DragItem 成功拾取的項目。
- [UO.Dump](ZH-TW-UO-Commands-05#entry-api-uo-dump) — 列印客戶端已知的物件的診斷快照。
- [UO.Dye](ZH-TW-UO-Commands-05#entry-api-uo-dye) — 使用轉移的著色項；第二個參數預設物件UO.Wait-target。

<a name="uo-letter-e"></a>

## E

- [UO.EasyObject](ZH-TW-UO-Commands-05#entry-api-uo-easyobject) — 儲存物件名稱，無需互動式目標查詢。
- [UO.EmoteAction](ZH-TW-UO-Commands-05#entry-api-uo-emoteaction) — 將角色動作/動畫字串名稱傳送到GameActions.EmoteAction。
- [UO.EmptyContainer](ZH-TW-UO-Commands-05#entry-api-uo-emptycontainer) — 將箱子、袋子或屍體的所有直接內容物轉移到指定的容器中。第一個參數始終是延遲（以毫秒為單位）。如果未指定來源，則會出現本機範圍：選擇來源容器。預設目的地是當前角色的背包。
- [UO.EnergyResist](ZH-TW-UO-Commands-05#entry-api-uo-energyresist) — 讀取目前角色的阻力場：能量。
- [UO.Equip](ZH-TW-UO-Commands-05#entry-api-uo-equip) — 將所選項目裝備到角色的指定層。
- [UO.EquipDressSet](ZH-TW-UO-Commands-05#entry-api-uo-equipdressset) — 備用名稱DressSavedSet：恢復同一套未命名的衣服。
- [UO.EquipItems](ZH-TW-UO-Commands-05#entry-api-uo-equipitems) — 裝備一個物品或一組物品。每個物品的層數由其可穿戴數據決定，因此該物品可以從背包中攜帶。
- [UO.EquipLastWeapon](ZH-TW-UO-Commands-05#entry-api-uo-equiplastweapon) — 請求重新裝備上次保存的右手和左手物品。
- [UO.EquipT](ZH-TW-UO-Commands-05#entry-api-uo-equipt) — 依圖像類型搜尋背包物品，並要求裝備到指定層。
- [UO.Equipt](ZH-TW-UO-Commands-05#entry-api-uo-equipt-integer) — 依數字裝備層和圖像類型要求裝備物品，並回報用戶端是否接受要求。
- [UO.EUO2ID](ZH-TW-UO-Commands-05#entry-api-uo-euo2id) — 以 A=0 解碼基數 26 中的 EasyUO 文字表示法。
- [UO.EUO2Inj](ZH-TW-UO-Commands-05#entry-api-uo-euo2inj) — 以 A=0 解碼基數 26 中的 EasyUO 文字表示法。
- [UO.EUO2Type](ZH-TW-UO-Commands-05#entry-api-uo-euo2type) — 以 A=0 解碼基數 26 中的 EasyUO 文字表示法。
- [UO.Exec](ZH-TW-UO-Commands-05#entry-api-uo-exec) — 執行文字遊戲指令或執行註冊的 C# 委託或載入的 C# 檔案。
- [UO.Exists](ZH-TW-UO-Commands-05#entry-api-uo-exists) — 檢查客戶端本地世界中是否存在未刪除的物件。
- [UO.ExtChangeProfile](ZH-TW-UO-Commands-05#entry-api-uo-extchangeprofile) — 會話斷開連線時變更下一個自客戶端連線的選定設定檔。
- [UO.ExtendedInfo](ZH-TW-UO-Commands-05#entry-api-uo-extendedinfo) — 傳回目前客戶端連線配置的四個欄位。

<a name="uo-letter-f"></a>

## F

- [UO.FillInfoWindow](ZH-TW-UO-Commands-05#entry-api-uo-fillinfowindow) — 向文字視窗新增一行並顯示它。
- [UO.FillNewWindow](ZH-TW-UO-Commands-06#entry-api-uo-fillnewwindow) — 以傳入的文字取代用戶端文字視窗中的內容，並顯示視窗。
- [UO.FilterSpeech](ZH-TW-UO-Commands-06#entry-api-uo-filterspeech) — 啟用或停用客戶端語音過濾器。
- [UO.FilterWeather](ZH-TW-UO-Commands-06#entry-api-uo-filterweather) — 啟用或停用客戶端天氣過濾器。
- [UO.FindAnyType](ZH-TW-UO-Commands-06#entry-api-uo-findanytype) — 尋找與給定 graphic 實體之一最接近的載入 mobile。用於搜尋特定類型的生物。團隊不會尋找箱子中或地面上的物品：他們需要FindType/FindList。
- [UO.FindAtCoord](ZH-TW-UO-Commands-06#entry-api-uo-findatcoord) — 在目前地圖的一個精確的 X/Y 圖塊上搜尋載入的世界物件。
- [UO.FindByNotoriety](ZH-TW-UO-Commands-06#entry-api-uo-findbynotoriety) — 尋找具有指定惡名狀態之一的最接近的其他角色/NPC。當您需要先選擇敵人、盟友或觀察目標，然後再分別決定是攻擊還是跟隨它時，這很有用。
- [UO.FindCount](ZH-TW-UO-Commands-06#entry-api-uo-findcount) — 如果傳遞 ID，則讀取指定堆疊中 1 的數量。不帶參數的形式保留單獨的意義：上次搜尋的物件數。
- [UO.FindDistance](ZH-TW-UO-Commands-06#entry-api-uo-finddistance) — 讀取或修改預設水平搜尋半徑。
- [UO.FindFullQuantity](ZH-TW-UO-Commands-06#entry-api-uo-findfullquantity) — 讀取上次搜尋快照中的單元總數。
- [UO.FindItem](ZH-TW-UO-Commands-06#entry-api-uo-finditem) — 讀取上次常規搜尋的第一個結果的serial。
- [UO.FindList](ZH-TW-UO-Commands-07#entry-api-uo-findlist) — 跨多個type/hue搜尋下載的項目或手機。以字串形式傳回第一個 serial 並儲存 FindItem、FindCount 和 GetFoundItems 的整個排序結果。
- [UO.FindMan](ZH-TW-UO-Commands-07#entry-api-uo-findman) — 根據知名度、距離、身高、身材和 hue 找一個 serial。用於預先選擇目標而不自動攻擊。
- [UO.FindMobile](ZH-TW-UO-Commands-07#entry-api-uo-findmobile) — 使用聯合字串過濾器尋找一個最接近的載入角色/生物。球員本人被排除在外。
- [UO.FindNotoriety](ZH-TW-UO-Commands-07#entry-api-uo-findnotoriety) — 尋找另一個mobile一一body/type和允許的惡名。適合當你需要某種性格和正確態度的時候；高級形狀允許您約束半徑、高度和 hue。這只是一個物件選擇，而不是攻擊。
- [UO.FindQuantity](ZH-TW-UO-Commands-07#entry-api-uo-findquantity) — 讀取第一個搜尋結果中的目前數量。
- [UO.FindType](ZH-TW-UO-Commands-07#entry-api-uo-findtype) — 在客戶端已下載的項目和字元中搜尋。您可以按類型、顏色、容器、距離和其他濾鏡進行搜尋。結果是所選物件的十六進位字串serial；空字串表示不符。此命令本身不會打開容器，不會拾取物品，也不會攻擊發現的目標。
- [UO.FindTypeEx](ZH-TW-UO-Commands-07#entry-api-uo-findtypeex) — 在容器或地面上搜尋一種圖形和顏色並返回找到的一個 ID。
- [UO.FindTypesArrayEx](ZH-TW-UO-Commands-07#entry-api-uo-findtypesarrayex) — 在一次遍歷中，它會搜尋不同的圖形、顏色和容器，並返回找到的 ID。完整清單可透過GetFoundItems閱讀。
- [UO.FindVertical](ZH-TW-UO-Commands-07#entry-api-uo-findvertical) — 讀取或修改預設搜尋中允許的高度差。
- [UO.FireResist](ZH-TW-UO-Commands-07#entry-api-uo-fireresist) — 讀取目前角色的抵抗力場：火。
- [UO.Flying](ZH-TW-UO-Commands-07#entry-api-uo-flying) — 檢查角色當前是否正在飛行。 Gargoyle 通常需要這樣做：例如，在開始航線之前或要求啟用航班之前。回答「我的角色現在在飛嗎？」的問題沒有爭論。此命令僅讀取狀態：它不會啟用角色飛行、著陸或移動。
- [UO.Follow](ZH-TW-API-UO-Follow) — 啟用已載入角色的背景追蹤/NPC 或移動到 X、Y、Z 點。移動時，客戶端檢查傳輸的停止條件；腳本在呼叫後立即繼續執行。
- [UO.FollowAccuracyZ](ZH-TW-API-UO-FollowAccuracyZ) — 讀取或設定 `Follow` 依角色或 NPC ID 跟隨時所允許的最大 Z 高度差。
- [UO.Followers](ZH-TW-UO-Commands-07#entry-api-uo-followers) — 幫助提前決定角色是否有足夠的空間容納下一個馴服或召喚的生物。 Followers 顯示佔用的控制槽位，FollowersMax 是其總限制。這不是附近動物的數量或移動命令Follow。
- [UO.FollowersMax](ZH-TW-UO-Commands-07#entry-api-uo-followersmax) — 幫助提前決定角色是否有足夠的空間容納下一個馴服或召喚的生物。 Followers 顯示佔用的控制槽位，FollowersMax 是其總限制。這不是附近動物的數量或移動命令Follow。
- [UO.FollowState](ZH-TW-API-UO-FollowState) — 讀取目前這次腳本執行所擁有的 Follow 路線狀態。這是唯讀查詢。
- [UO.FontColor](ZH-TW-UO-Commands-07#entry-api-uo-fontcolor) — 將 hue 設定為此腳本的後續本地 UO.UOAMessage。不改變角色的語音顏色、正常UO.Print、InfoFindList或IDE主題。
- [UO.Forget](ZH-TW-UO-Commands-07#entry-api-uo-forget) — 如果沒有訊息，則從運行時物件中刪除儲存的名稱。
- [UO.FoundedParamId](ZH-TW-UO-Commands-07#entry-api-uo-foundedparamid) — 傳回符合的搜尋模式替代項的編號。
- [UO.Frozen](ZH-TW-UO-Commands-07#entry-api-uo-frozen) — 檢查客戶端已知的角色麻痺標誌。
- [UO.FunRunning](ZH-TW-UO-Commands-07#entry-api-uo-funrunning) — 檢查是否執行已註冊的指定名稱的C#回呼。結果1啟用手動暫停；完成或取消的任務給出0。

<a name="uo-letter-g"></a>

## G

- [UO.GameServerIPString](ZH-TW-UO-Commands-08#entry-api-uo-gameserveripstring) — 從客戶端的全域設定讀取配置的伺服器位址。
- [UO.GetAbilityID](ZH-TW-UO-Commands-08#entry-api-uo-getabilityid) — 解析ID客戶端目錄中的武器能力名稱或數字字串。
- [UO.GetAbilityName](ZH-TW-UO-Commands-08#entry-api-uo-getabilityname) — 從 ID 目錄中返回武器能力的名稱。
- [UO.GetActiveAbility](ZH-TW-UO-Commands-08#entry-api-uo-getactiveability) — 讀取你的角色所啟動的戰鬥能力的名稱。
- [UO.GetAlive](ZH-TW-UO-Commands-08#entry-api-uo-getalive) — 檢查是否有沒有死亡跡象的物體。
- [UO.GetAltName](ZH-TW-UO-Commands-08#entry-api-uo-getaltname) — 讀取客戶已知的角色頭銜：例如姓名後的職業或簽名。
- [UO.GetArmor](ZH-TW-UO-Commands-08#entry-api-uo-getarmor) — 讀取目前角色的抵抗力場：物理護甲/抵抗力。
- [UO.GetArrayLength](ZH-TW-UO-Commands-08#entry-api-uo-getarraylength) — 對直接數組單元進行計數以進行有限迭代和安全索引讀取。
- [UO.GetARStatus](ZH-TW-UO-Commands-08#entry-api-uo-getarstatus) — 讀取目前管理器會話或全域用戶端自動重新連線的標誌。
- [UO.GetAutoBuyDelay](ZH-TW-UO-Commands-08#entry-api-uo-getautobuydelay) — `owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.
- [UO.GetAutoSellDelay](ZH-TW-UO-Commands-08#entry-api-uo-getautoselldelay) — `owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.
- [UO.GetBuffBarInfo](ZH-TW-UO-Commands-08#entry-api-uo-getbuffbarinfo) — 傳回目前角色的增益圖示的快照。
- [UO.GetCharsListForShard](ZH-TW-UO-Commands-08#entry-api-uo-getcharslistforshard) — 傳回客戶端已知的目前分片的角色名稱。
- [UO.GetCliloc](ZH-TW-UO-Commands-08#entry-api-uo-getcliloc) — 從OPL讀取完成的物件屬性文字。 GetTooltip 和 GetCliloc 是同義詞。
- [UO.GetClilocByID](ZH-TW-UO-Commands-08#entry-api-uo-getclilocbyid) — 從遊戲檔案翻譯 cliloc 模板並替換傳遞的參數。
- [UO.GetColdResist](ZH-TW-UO-Commands-08#entry-api-uo-getcoldresist) — 讀取目前角色的抵抗力場：冷。
- [UO.GetColor](ZH-TW-UO-Commands-08#entry-api-uo-getcolor) — 讀取 hue 物件並將其格式化為十六進位字串。
- [UO.GetContent](ZH-TW-UO-Commands-08#entry-api-uo-getcontent) — 直接讀取地面上貨櫃或裝載物品的內容。
- [UO.GetContextMenu](ZH-TW-UO-Commands-08#entry-api-uo-getcontextmenu) — 讀取目前上下文選單模型的項目字串。
- [UO.GetDead](ZH-TW-UO-Commands-08#entry-api-uo-getdead) — 讀取本機模型：不開啟目標、不要求狀態、不更改標誌、不發送資料包。即使在從字典中刪除條目之前，被破壞的物件也被視為遺失。
- [UO.GetDex](ZH-TW-UO-Commands-08#entry-api-uo-getdex) — 讀取角色目前的敏捷度（Dexterity，DEX）。
- [UO.GetDexterity](ZH-TW-UO-Commands-08#entry-api-uo-getdexterity) — 讀取角色目前的敏捷度（Dexterity，DEX）。
- [UO.GetDir](ZH-TW-UO-Commands-08#entry-api-uo-getdir) — 從客戶端模型讀取字元方向。
- [UO.GetDirection](ZH-TW-UO-Commands-08#entry-api-uo-getdirection) — 從客戶端模型讀取字元方向。
- [UO.GetDistance](ZH-TW-UO-Commands-08#entry-api-uo-getdistance) — 根據最大 X/Y 差異測量單元格中的距離。這是沒有尋路的幾何估計。
- [UO.GetEasyUO](ZH-TW-UO-Commands-08#entry-api-uo-geteasyuo) — 從使用者的 Windows 登錄檔 EasyUO 讀取字串。
- [UO.GetEnergyResist](ZH-TW-UO-Commands-08#entry-api-uo-getenergyresist) — 讀取目前角色的阻力場：能量。
- [UO.GetEquipment](ZH-TW-UO-Commands-08#entry-api-uo-getequipment) — 讀取非零物件層上的設備清單。
- [UO.GetFindedList](ZH-TW-UO-Commands-08#entry-api-uo-getfindedlist) — 建立上次正常搜尋的清單ID的副本。
- [UO.GetFireResist](ZH-TW-UO-Commands-08#entry-api-uo-getfireresist) — 讀取目前角色的抵抗力場：火。
- [UO.GetFlags](ZH-TW-UO-Commands-09#entry-api-uo-getflags) — 從本地已知物件讀取 Entity.Flags 位元遮罩。
- [UO.GetFlying](ZH-TW-UO-Commands-09#entry-api-uo-getflying) — 檢查角色當前是否正在飛行。 Gargoyle 通常需要這樣做：例如，在開始航線之前或要求啟用航班之前。回答「我的角色現在在飛嗎？」的問題沒有爭論。此命令僅讀取狀態：它不會啟用角色飛行、著陸或移動。
- [UO.GetFollowers](ZH-TW-UO-Commands-09#entry-api-uo-getfollowers) — 幫助提前決定角色是否有足夠的空間容納下一個馴服或召喚的生物。 Followers 顯示佔用的控制槽位，FollowersMax 是其總限制。這不是附近動物的數量或移動命令Follow。
- [UO.GetFollowersMax](ZH-TW-UO-Commands-09#entry-api-uo-getfollowersmax) — 幫助提前決定角色是否有足夠的空間容納下一個馴服或召喚的生物。 Followers 顯示佔用的控制槽位，FollowersMax 是其總限制。這不是附近動物的數量或移動命令Follow。
- [UO.GetFoundedText](ZH-TW-UO-Commands-09#entry-api-uo-getfoundedtext) — 傳回所選日誌條目的文字。
- [UO.GetFoundedTextColor](ZH-TW-UO-Commands-09#entry-api-uo-getfoundedtextcolor) — 傳回所選日誌條目的顏色。
- [UO.GetFoundedTextID](ZH-TW-UO-Commands-09#entry-api-uo-getfoundedtextid) — 傳回符合的搜尋模式替代項的編號。
- [UO.GetFoundedTextIndex](ZH-TW-UO-Commands-09#entry-api-uo-getfoundedtextindex) — 如果所選條目仍儲存在日誌中，則傳回該條目的目前索引。
- [UO.GetFoundedTextSerial](ZH-TW-UO-Commands-09#entry-api-uo-getfoundedtextserial) — 返回所選日記條目的作者serial。
- [UO.GetFoundedTextTimer](ZH-TW-UO-Commands-09#entry-api-uo-getfoundedtexttimer) — 傳回所選日誌條目的毫秒時間戳記。
- [UO.GetFoundItems](ZH-TW-UO-Commands-09#entry-api-uo-getfounditems) — 建立上次正常搜尋的清單ID的副本。
- [UO.GetFrozen](ZH-TW-UO-Commands-09#entry-api-uo-getfrozen) — 檢查客戶端已知的角色麻痺標誌。
- [UO.GetGlobal](ZH-TW-API-UO-GetGlobal) — 依鍵讀取由指令碼和設定檔共用的文字值。
- [UO.GetGlobalShared](ZH-TW-API-UO-GetGlobalShared) — 依鍵讀取由指令碼和設定檔共用的文字值。
- [UO.GetGold](ZH-TW-UO-Commands-09#entry-api-uo-getgold) — 從目前角色的狀態讀取金幣數量。
- [UO.GetGraphic](ZH-TW-UO-Commands-09#entry-api-uo-getgraphic) — 讀取項目的 graphic 或字元的 body 並以十六進位文字傳回。
- [UO.GetGump](ZH-TW-API-UO-GetGump) — 讀取所選伺服器口令的一個欄位。允許您明確設定視窗選擇器。
- [UO.GetGumpButtonsDescription](ZH-TW-UO-Commands-09#entry-api-uo-getgumpbuttonsdescription) — 傳回常規伺服器 Gump 按鈕的描述。
- [UO.GetGumpCount](ZH-TW-UO-Commands-09#entry-api-uo-getgumpcount) — 簡短版本GetGumpsCount：活動伺服器數量。
- [UO.GetGumpFullLines](ZH-TW-UO-Commands-09#entry-api-uo-getgumpfulllines) — 傳回所有活動元素的描述，包括嵌套的伺服器口令。
- [UO.GetGumpID](ZH-TW-UO-Commands-09#entry-api-uo-getgumpid) — 從伺服器 Gump 索引中讀取 GumpID 視窗類型 ID。
- [UO.GetGumpInfo](ZH-TW-API-UO-GetGumpInfo) — 傳回單一伺服器口令的識別碼和元素的一致快照。
- [UO.GetGumpsCount](ZH-TW-UO-Commands-09#entry-api-uo-getgumpscount) — 傳回活動伺服器群組的數量。
- [UO.GetGumpSerial](ZH-TW-UO-Commands-09#entry-api-uo-getgumpserial) — 透過伺服器 Gump 索引讀取 serial 實例/視窗擁有者。
- [UO.GetGumpShortLines](ZH-TW-UO-Commands-09#entry-api-uo-getgumpshortlines) — 傳回伺服器命令的文字元素和按鈕的描述。
- [UO.GetGumpTextLines](ZH-TW-UO-Commands-09#entry-api-uo-getgumptextlines) — 傳回標籤、HTML、輸入欄位和伺服器口訣開關標籤的非空文字。
- [UO.GetHidden](ZH-TW-UO-Commands-09#entry-api-uo-gethidden) — 讀取本機模型：不開啟目標、不要求狀態、不更改標誌、不發送資料包。即使在從字典中刪除條目之前，被破壞的物件也被視為遺失。
- [UO.GetHP](ZH-TW-UO-Commands-09#entry-api-uo-gethp) — 從本機模型讀取目前的運行狀況。
- [UO.GetIgnoreList](ZH-TW-UO-Commands-09#entry-api-uo-getignorelist) — 顯示透過 Ignore 新增至 serial 過濾器的特定 ID。幫助檢查哪些項目已被處理並排除在重新搜尋之外。 AddIgnoreList 中的命名規則 type/hue 不包含在此陣列中。
- [UO.GetInfo](ZH-TW-UO-Commands-09#entry-api-uo-getinfo) — 僅傳回確切字元選擇器的字元名稱。
- [UO.GetInt](ZH-TW-UO-Commands-09#entry-api-uo-getint) — 讀取角色當前智力（Intelligence，INT）。
- [UO.GetIntelligence](ZH-TW-UO-Commands-09#entry-api-uo-getintelligence) — 讀取角色當前智力（Intelligence，INT）。
- [UO.GetJournal](ZH-TW-UO-Commands-09#entry-api-uo-getjournal) — 讀取目前索引處的行文本，並為 GetFoundedText/Line* 選擇該條目。
- [UO.GetJournalColor](ZH-TW-UO-Commands-09#entry-api-uo-getjournalcolor) — 讀取目前索引處行的 hue 字段，而不更改所選條目。
- [UO.GetJournalSerial](ZH-TW-UO-Commands-09#entry-api-uo-getjournalserial) — 讀取目前索引處行的 serial 字段，而不更改所選條目。
- [UO.GetLandscapeTile](ZH-TW-UO-Commands-10#entry-api-uo-getlandscapetile) — 讀取目前卡的一格的土地。
- [UO.GetLandTileAt](ZH-TW-UO-Commands-09#entry-api-uo-getlandtileat) — 傳回所選單元格的擴充土地記錄。
- [UO.GetLandTileData](ZH-TW-UO-Commands-10#entry-api-uo-getlandtiledata) — 從tiledata讀取擴展的土地參考記錄。
- [UO.GetLandTilesArray](ZH-TW-UO-Commands-10#entry-api-uo-getlandtilesarray) — 在長方形中搜尋graphic/type處的土地圖塊。
- [UO.GetLandTilesArrayEx](ZH-TW-UO-Commands-10#entry-api-uo-getlandtilesarrayex) — 在長方形中搜尋graphic/type處的土地圖塊。
- [UO.GetLastMenuItems](ZH-TW-UO-Commands-10#entry-api-uo-getlastmenuitems) — 讀取已開啟的舊伺服器選單的項目。
- [UO.GetLayer](ZH-TW-UO-Commands-10#entry-api-uo-getlayer) — 讀取物品所占的裝備層名稱。
- [UO.GetLayerCount](ZH-TW-UO-Commands-10#entry-api-uo-getlayercount) — 計算一個單元格中的非地球幾何記錄。
- [UO.GetLife](ZH-TW-UO-Commands-10#entry-api-uo-getlife) — 從本機模型讀取目前的運行狀況。
- [UO.GetLocked](ZH-TW-UO-Commands-10#entry-api-uo-getlocked) — 檢查mobile麻痺。
- [UO.GetLuck](ZH-TW-UO-Commands-10#entry-api-uo-getluck) — 讀取角色的狀態計數器：運氣點。
- [UO.GetMana](ZH-TW-UO-Commands-10#entry-api-uo-getmana) — 從本地模型讀取目前的法力值。
- [UO.GetMapCell](ZH-TW-UO-Commands-10#entry-api-uo-getmapcell) — 在一個地圖方塊中讀取graphic、高度和土地標誌。
- [UO.GetMaxHP](ZH-TW-UO-Commands-10#entry-api-uo-getmaxhp) — 從本地模型讀取最大健康狀況。
- [UO.GetMaxLife](ZH-TW-UO-Commands-10#entry-api-uo-getmaxlife) — 從本地模型讀取最大健康狀況。
- [UO.GetMaxMana](ZH-TW-UO-Commands-10#entry-api-uo-getmaxmana) — 從本地模型讀取最大法力值。
- [UO.GetMaxStam](ZH-TW-UO-Commands-10#entry-api-uo-getmaxstam) — 從本地模型讀取最大耐久性。
- [UO.GetMaxStamina](ZH-TW-UO-Commands-10#entry-api-uo-getmaxstamina) — 從本地模型讀取最大耐久性。
- [UO.GetMaxWeight](ZH-TW-UO-Commands-10#entry-api-uo-getmaxweight) — 讀取角色的狀態計數器：最大重量（以石頭為單位）。
- [UO.GetMenuItems](ZH-TW-UO-Commands-10#entry-api-uo-getmenuitems) — 讀取已開啟的舊伺服器選單的項目。
- [UO.GetMenuItemsEx](ZH-TW-UO-Commands-10#entry-api-uo-getmenuitemsex) — 讀取已開啟的舊伺服器選單的項目。
- [UO.GetMobile](ZH-TW-UO-Commands-10#entry-api-uo-getmobile) — 一一收集屬性的緊湊記錄ID。
- [UO.GetMobiles](ZH-TW-UO-Commands-10#entry-api-uo-getmobiles) — 取得匹配載入字元/NPC的陣列ID。當腳本需要檢查多個目標、選擇自己的目標、計算環境或在操作之前新增自己的條件時，需要使用它。
- [UO.GetMultiAllParts](ZH-TW-UO-Commands-10#entry-api-uo-getmultiallparts) — 讀取一棟房屋的某個組成部分的記錄。
- [UO.GetMultiPartsAtPosition](ZH-TW-UO-Commands-10#entry-api-uo-getmultipartsatposition) — 讀取指定世界單位中房屋的組成部分。
- [UO.GetMultis](ZH-TW-UO-Commands-10#entry-api-uo-getmultis) — 客戶端識別為 home/multi 的已載入物件清單。
- [UO.GetName](ZH-TW-UO-Commands-10#entry-api-uo-getname) — 讀取客戶已知的物品或角色的名稱。
- [UO.GetNextStepZ](ZH-TW-UO-Commands-10#entry-api-uo-getnextstepz) — 計算指定方向下一步的估計高度。
- [UO.GetNotoriety](ZH-TW-UO-Commands-10#entry-api-uo-getnotoriety) — 從客戶端模型中讀取角色的聲譽。
- [UO.GetParalisa](ZH-TW-UO-Commands-11#entry-api-uo-getparalisa) — 檢查客戶端已知的角色麻痺標誌。
- [UO.GetParalysed](ZH-TW-UO-Commands-11#entry-api-uo-getparalysed) — 檢查客戶端已知的角色麻痺標誌。
- [UO.GetParalyzed](ZH-TW-UO-Commands-11#entry-api-uo-getparalyzed) — 檢查客戶端已知的角色麻痺標誌。
- [UO.GetParent](ZH-TW-UO-Commands-11#entry-api-uo-getparent) — 讀取該項目的直接父項。
- [UO.GetPathArray](ZH-TW-UO-Commands-11#entry-api-uo-getpatharray) — 返回從角色目前位置到 X/Y 的路徑，而不執行移動。
- [UO.GetPathArray3D](ZH-TW-UO-Commands-11#entry-api-uo-getpatharray3d) — 使用高度控制和附加濾波器計算世界上兩點之間的完整路徑的陣列。
- [UO.GetPauseScriptOnDisconnectStatus](ZH-TW-UO-Commands-11#entry-api-uo-getpausescriptondisconnectstatus) — 讀取目前 C# 執行擁有者的斷線暫停原則。
- [UO.GetPetsCurrent](ZH-TW-UO-Commands-11#entry-api-uo-getpetscurrent) — 幫助提前決定角色是否有足夠的空間容納下一個馴服或召喚的生物。 Followers 顯示佔用的控制槽位，FollowersMax 是其總限制。這不是附近動物的數量或移動命令Follow。
- [UO.GetPetsMax](ZH-TW-UO-Commands-11#entry-api-uo-getpetsmax) — 幫助提前決定角色是否有足夠的空間容納下一個馴服或召喚的生物。 Followers 顯示佔用的控制槽位，FollowersMax 是其總限制。這不是附近動物的數量或移動命令Follow。
- [UO.GetPhysicalResist](ZH-TW-UO-Commands-11#entry-api-uo-getphysicalresist) — 讀取目前角色的抵抗力場：物理護甲/抵抗力。
- [UO.GetPing](ZH-TW-UO-Commands-11#entry-api-uo-getping) — 讀取遊戲伺服器回應延遲。不帶參數，使用最後一個維度；逾時請求新的回應。
- [UO.GetPlayerStatusText](ZH-TW-UO-Commands-11#entry-api-uo-getplayerstatustext) — 產生物件名稱和健康狀況的簡短文字。
- [UO.GetPoisoned](ZH-TW-UO-Commands-11#entry-api-uo-getpoisoned) — 讀取本機模型：不開啟目標、不要求狀態、不更改標誌、不發送資料包。即使在從字典中刪除條目之前，被破壞的物件也被視為遺失。
- [UO.GetPoisonResist](ZH-TW-UO-Commands-11#entry-api-uo-getpoisonresist) — 讀取目前角色的抗性場：毒。
- [UO.GetPrice](ZH-TW-UO-Commands-11#entry-api-uo-getprice) — 讀取客戶端已知的 serial 商品的 Item.Price。
- [UO.GetProfile](ZH-TW-UO-Commands-11#entry-api-uo-getprofile) — 讀取伺服器為設定檔視窗發送的公共字元描述。對於閱讀註釋或搜尋所選字元的描述中的文字很有用。這些不是經理設定檔設定。
- [UO.GetQuantity](ZH-TW-UO-Commands-11#entry-api-uo-getquantity) — 讀取一個項目堆疊中的單位數量。
- [UO.GetQuestArrow](ZH-TW-UO-Commands-11#entry-api-uo-getquestarrow) — 讀取伺服器任務箭頭的位置。允許腳本知道從伺服器接收的箭頭指向哪裡；它不讀取命令Track。
- [UO.GetRace](ZH-TW-UO-Commands-11#entry-api-uo-getrace) — 從客戶端模型讀取角色的種族。
- [UO.GetResist](ZH-TW-UO-Commands-11#entry-api-uo-getresist) — 使用數字或字串選擇器讀取角色的阻力之一。
- [UO.GetResistCold](ZH-TW-UO-Commands-11#entry-api-uo-getresistcold) — 讀取目前角色的抵抗力場：冷。
- [UO.GetResistEnergy](ZH-TW-UO-Commands-11#entry-api-uo-getresistenergy) — 讀取目前角色的阻力場：能量。
- [UO.GetResistFire](ZH-TW-UO-Commands-11#entry-api-uo-getresistfire) — 讀取目前角色的抵抗力場：火。
- [UO.GetResistPhysical](ZH-TW-UO-Commands-11#entry-api-uo-getresistphysical) — 讀取目前角色的抵抗力場：物理護甲/抵抗力。
- [UO.GetResistPoison](ZH-TW-UO-Commands-11#entry-api-uo-getresistpoison) — 讀取目前角色的抗性場：毒。
- [UO.GetRun](ZH-TW-UO-Commands-11#entry-api-uo-getrun) — 檢查最後已知方向 mobile 上的運行標誌。
- [UO.GetRunMountTimer](ZH-TW-UO-Commands-12#entry-api-uo-getrunmounttimer) — 顯示一匹馬跑步的配置間隔（以毫秒為單位）。對於在暫時放慢速度之前檢查模式、估計時間和保存設定很有用。
- [UO.GetRunUnMountTimer](ZH-TW-UO-Commands-12#entry-api-uo-getrununmounttimer) — 顯示配置的一步步行間隔（以毫秒為單位）。對於在暫時放慢速度之前檢查模式、估計時間和保存設定很有用。
- [UO.GetScriptName](ZH-TW-UO-Commands-12#entry-api-uo-getscriptname) — 讀取活動運行的顯示名稱。
- [UO.GetScriptPath](ZH-TW-UO-Commands-12#entry-api-uo-getscriptpath) — 讀取活動啟動來源檔案路徑。
- [UO.GetScriptsCount](ZH-TW-UO-Commands-12#entry-api-uo-getscriptscount) — 計算此客戶端中的活動運行。
- [UO.GetScriptsList](ZH-TW-UO-Commands-12#entry-api-uo-getscriptslist) — 傳回目前數字腳本索引。
- [UO.GetScriptState](ZH-TW-UO-Commands-12#entry-api-uo-getscriptstate) — 透過索引讀取執行狀態。
- [UO.GetSerial](ZH-TW-UO-Commands-12#entry-api-uo-getserial) — 將物件名稱解析為其 serial 並將 serial 格式化為十六進位字串。
- [UO.GetSex](ZH-TW-UO-Commands-12#entry-api-uo-getsex) — 從客戶端模型中讀取性別和種族代碼。
- [UO.GetShopList](ZH-TW-UO-Commands-12#entry-api-uo-getshoplist) — 讀取NPC賣家最後有效報價的商品。讓您在購買或出售之前檢查類型、數量和價格。
- [UO.GetSkillCap](ZH-TW-UO-Commands-12#entry-api-uo-getskillcap) — 讀取從伺服器收到的技能限制。
- [UO.GetSkillCurrentValue](ZH-TW-UO-Commands-12#entry-api-uo-getskillcurrentvalue) — 讀取帶有修飾符的技能的有效值。
- [UO.GetSkillLockState](ZH-TW-UO-Commands-12#entry-api-uo-getskilllockstate) — 讀取本地技能變更模式。
- [UO.GetSkillValue](ZH-TW-UO-Commands-12#entry-api-uo-getskillvalue) — 讀取沒有修飾符的技能的基礎值。
- [UO.GetStam](ZH-TW-UO-Commands-12#entry-api-uo-getstam) — 從本地模型讀取目前的耐力。
- [UO.GetStamina](ZH-TW-UO-Commands-12#entry-api-uo-getstamina) — 從本地模型讀取目前的耐力。
- [UO.GetStaticArt](ZH-TW-UO-Commands-12#entry-api-uo-getstaticart) — 從已安裝的 Ultima Online 圖形檔案中取得單一圖形影像，並將其以 BMP 格式返回記憶體。對於檢查遊戲資源、圖示大小、讀取像素顏色以及比較項目的彩色版本非常有用。該命令本身不會打開視窗、儲存檔案或搜尋世界中的項目。
- [UO.GetStaticTileAt](ZH-TW-UO-Commands-12#entry-api-uo-getstatictileat) — 傳回所選儲存格上方一筆記錄的擴充記錄。
- [UO.GetStaticTileData](ZH-TW-UO-Commands-12#entry-api-uo-getstatictiledata) — 從tiledata讀取靜態擴充引用條目graphic。
- [UO.GetStaticTiles](ZH-TW-UO-Commands-12#entry-api-uo-getstatictiles) — 讀取目前地圖的一個儲存格中地面以上的條目。
- [UO.GetStaticTilesArray](ZH-TW-UO-Commands-12#entry-api-uo-getstatictilesarray) — 在長方形中按 graphic/type 搜尋靜態/多/項目條目。
- [UO.GetStaticTilesArrayEx](ZH-TW-UO-Commands-12#entry-api-uo-getstatictilesarrayex) — 在長方形中按 graphic/type 搜尋靜態/多/項目條目。
- [UO.GetStatLockState](ZH-TW-UO-Commands-12#entry-api-uo-getstatlockstate) — 讀取局部特徵變化模式。
- [UO.GetStatus](ZH-TW-UO-Commands-12#entry-api-uo-getstatus) — 傳送指定 mobile 狀態的伺服器請求。
- [UO.GetStr](ZH-TW-UO-Commands-12#entry-api-uo-getstr) — 讀取角色目前功率（Strength、Str）。
- [UO.GetStrength](ZH-TW-UO-Commands-12#entry-api-uo-getstrength) — 讀取角色目前功率（Strength、Str）。
- [UO.GetSurfaceZ](ZH-TW-UO-Commands-12#entry-api-uo-getsurfacez) — 讀取單元格中地面的平均高度。
- [UO.GetTileFlags](ZH-TW-UO-Commands-12#entry-api-uo-gettileflags) — 從tiledata條目中讀取屬性位元遮罩graphic。
- [UO.GetTileHeight](ZH-TW-UO-Commands-12#entry-api-uo-gettileheight) — 從tiledata條目中讀取高度graphic。
- [UO.GetTileLayer](ZH-TW-UO-Commands-13#entry-api-uo-gettilelayer) — 從tiledata條目中讀取設備層編號。
- [UO.GetTileName](ZH-TW-UO-Commands-13#entry-api-uo-gettilename) — 從tiledata條目中讀取名稱graphic。
- [UO.GetTileXYM](ZH-TW-UO-Commands-13#entry-api-uo-gettilexym) — 從目前載入的遊戲卡的單元格的物件鏈中讀取符合的graphicID。
- [UO.GetTitle](ZH-TW-UO-Commands-13#entry-api-uo-gettitle) — 讀取客戶已知的角色頭銜：例如姓名後的職業或簽名。
- [UO.GetTooltip](ZH-TW-UO-Commands-13#entry-api-uo-gettooltip) — 從OPL讀取完成的物件屬性文字。 GetTooltip 和 GetCliloc 是同義詞。
- [UO.GetTooltipRec](ZH-TW-UO-Commands-13#entry-api-uo-gettooltiprec) — 讀取結構化屬性：cliloc ID 和每個條目的參數OPL。
- [UO.GetTradeContainer](ZH-TW-UO-Commands-13#entry-api-uo-gettradecontainer) — 傳回兩個交換容器之一的數字 serial。
- [UO.GetTradeOpponent](ZH-TW-UO-Commands-13#entry-api-uo-gettradeopponent) — 傳回夥伴角色的數字 serial。
- [UO.GetTradeOpponentName](ZH-TW-UO-Commands-13#entry-api-uo-gettradeopponentname) — 傳回隨交換視窗一起收到的合作夥伴名稱。
- [UO.GetType](ZH-TW-UO-Commands-13#entry-api-uo-gettype) — 讀取項目的數字 graphic 或字元的 body。
- [UO.GetUserCodepage](ZH-TW-UO-Commands-13#entry-api-uo-getusercodepage) — 返回 Encoding.Default.CodePage 而不讀取設定檔設定。
- [UO.GetUserStatic](ZH-TW-UO-Commands-13#entry-api-uo-getuserstatic) — 讀取已儲存的使用者靜態記錄。
- [UO.GetUserStatics](ZH-TW-UO-Commands-13#entry-api-uo-getuserstatics) — 讀取狀態。 UserStatics。
- [UO.GetWalkMountTimer](ZH-TW-UO-Commands-13#entry-api-uo-getwalkmounttimer) — 顯示配置的騎馬一步的間隔（以毫秒為單位）。對於在暫時放慢速度之前檢查模式、估計時間和保存設定很有用。
- [UO.GetWalkUnmountTimer](ZH-TW-UO-Commands-13#entry-api-uo-getwalkunmounttimer) — 顯示配置的一步步行間隔（以毫秒為單位）。對於在暫時放慢速度之前檢查模式、估計時間和保存設定很有用。
- [UO.GetWeaponAbilities](ZH-TW-UO-Commands-13#entry-api-uo-getweaponabilities) — Bridge 讀取 Player.Abilities，應用 ((byte)value & 0x7F)，以原始順序儲存正值 ID。
- [UO.GetWeight](ZH-TW-UO-Commands-13#entry-api-uo-getweight) — 讀取角色的狀態計數器：目前的石頭重量。
- [UO.GetWord](ZH-TW-UO-Commands-13#entry-api-uo-getword) — 從文字中取得單字或欄位。對於解析座標、優先列表或已儲存的腳本設定很有用。
- [UO.GetWordCount](ZH-TW-UO-Commands-13#entry-api-uo-getwordcount) — 計算非空白文字欄位的數量。允许您在解析之前检查坐标数并确定列表枚举的边界。
- [UO.GetWorldCell](ZH-TW-UO-Commands-13#entry-api-uo-getworldcell) — 讀取所選區域中的擴展地面記錄、地面記錄和載入的世界項目。
- [UO.GetWorldItems](ZH-TW-UO-Commands-13#entry-api-uo-getworlditems) — 返回世界專案或選定容器的陣列ID。
- [UO.GetWorldNum](ZH-TW-UO-Commands-13#entry-api-uo-getworldnum) — 從客戶端型號讀取目前卡號。
- [UO.GetWorldTilesArray](ZH-TW-UO-Commands-13#entry-api-uo-getworldtilesarray) — 讀取所選區域中的擴展地面記錄、地面記錄和載入的世界項目。
- [UO.GetX](ZH-TW-UO-Commands-13#entry-api-uo-getx) — 讀取已載入物件或目前字元的 X 欄位。
- [UO.GetY](ZH-TW-UO-Commands-13#entry-api-uo-gety) — 讀取已載入物件或目前字元的 Y 欄位。
- [UO.GetYellowBar](ZH-TW-UO-Commands-13#entry-api-uo-getyellowbar) — 檢查黃色生命條標誌 mobile。
- [UO.GetZ](ZH-TW-UO-Commands-13#entry-api-uo-getz) — 讀取已載入物件或目前字元的 Z 欄位。
- [UO.GListClear](ZH-TW-UO-Commands-07#entry-api-uo-glistclear) — 在執行一系列新操作之前清除整個臨時清單。
- [UO.GListGet](ZH-TW-UO-Commands-07#entry-api-uo-glistget) — 按規則或計數器名稱從臨時清單中讀取值。
- [UO.GListPosName](ZH-TW-UO-Commands-07#entry-api-uo-glistposname) — 按位置讀取記錄名稱以枚舉規則。
- [UO.GListPosValue](ZH-TW-UO-Commands-08#entry-api-uo-glistposvalue) — 從預先填入的清單中按位置讀取條目的值，例如 graphic。
- [UO.GListSet](ZH-TW-UO-Commands-08#entry-api-uo-glistset) — 將命名值寫入臨時清單：例如，graphic 戰利品規則或已處理物品計數器。
- [UO.GListSize](ZH-TW-UO-Commands-08#entry-api-uo-glistsize) — 計算臨時清單中的命名條目以檢查是否為空或限制暴力。
- [UO.GlobalChatActiveChannel](ZH-TW-UO-Commands-13#entry-api-uo-globalchatactivechannel) — 讀取ChatManager.CurrentChannelName。
- [UO.GlobalChatChannelsList](ZH-TW-UO-Commands-13#entry-api-uo-globalchatchannelslist) — Bridge 回傳ChatManager.Channels.Keys.OrderBy(name => name)。
- [UO.GlobalChatJoinChannel](ZH-TW-UO-Commands-13#entry-api-uo-globalchatjoinchannel) — 請求進入全球聊天頻道。
- [UO.GlobalChatLeaveChannel](ZH-TW-UO-Commands-13#entry-api-uo-globalchatleavechannel) — 請求離開全球聊天頻道。
- [UO.GlobalChatSendMsg](ZH-TW-UO-Commands-14#entry-api-uo-globalchatsendmsg) — 發送帶有傳輸文字的 Send_ChatMessageCommand。通道使用客戶端/伺服器聊天狀態；團隊本身不選擇頻道。
- [UO.Gold](ZH-TW-UO-Commands-14#entry-api-uo-gold) — 從目前角色的狀態讀取金幣數量。
- [UO.Grab](ZH-TW-UO-Commands-14#entry-api-uo-grab) — 將項目傳輸到指定/接收容器，或開啟項目選擇。
- [UO.Ground](ZH-TW-UO-Commands-14#entry-api-uo-ground) — 傳回搜尋容器參數或傳送目的地的特殊土地指示符。
- [UO.GumpAutoCheckBox](ZH-TW-UO-Commands-14#entry-api-uo-gumpautocheckbox) — 在第一個合適的伺服器群組中設定元素的值一次；如果該元素尚不存在，則節省等待。
- [UO.GumpAutoRadiobutton](ZH-TW-UO-Commands-14#entry-api-uo-gumpautoradiobutton) — 在第一個合適的伺服器群組中設定元素的值一次；如果該元素尚不存在，則節省等待。
- [UO.GumpAutoTextEntry](ZH-TW-UO-Commands-14#entry-api-uo-gumpautotextentry) — 在第一個合適的伺服器群組中設定元素的值一次；如果該元素尚不存在，則節省等待。
- [UO.GumpExists](ZH-TW-UO-Commands-14#entry-api-uo-gumpexists) — 使用一個選擇器或精確的一對 serial/GumpID 檢查伺服器 Gump 是否存在。
- [UO.GumpObject](ZH-TW-UO-Commands-14#entry-api-uo-gumpobject) — 選擇現有的伺服器口令以供後續呼叫。

<a name="uo-letter-h"></a>

## H

- [UO.Help](ZH-TW-UO-Commands-14#entry-api-uo-help) — 顯示 C# Scripts IDE 的本機提示。
- [UO.HelpRequest](ZH-TW-UO-Commands-14#entry-api-uo-helprequest) — ExecuteClientApiCompatibility 呼叫 HelpRequest，後者透過 Invoke 發送 GameActions.RequestHelp。菜單的內容由伺服器決定。
- [UO.Hex2Int](ZH-TW-UO-Commands-14#entry-api-uo-hex2int) — 將數值或數字文字轉換為 int。
- [UO.Hidden](ZH-TW-UO-Commands-14#entry-api-uo-hidden) — 讀取本機模型：不開啟目標、不要求狀態、不更改標誌、不發送資料包。即使在從字典中刪除條目之前，被破壞的物件也被視為遺失。
- [UO.Hide](ZH-TW-API-UO-Hide) — Hide 只在本機隱藏已載入物件，不使用 Hiding 技能。Resend/Resync 清除這種隱藏並還原原先的繪製狀態，重複 Hide 後亦然。物件資料和伺服器 Hidden 旗標不會改變。
- [UO.HighJournal](ZH-TW-UO-Commands-14#entry-api-uo-highjournal) — 傳回最大可用日誌索引。
- [UO.HP](ZH-TW-UO-Commands-14#entry-api-uo-hp) — 從本機模型讀取目前的運行狀況。
- [UO.HTTP_Body](ZH-TW-UO-Commands-14#entry-api-uo-http_body) — 讀取該腳本最後一個HTTP回應的文字。例如，在 HTTP_Get 之後，您可以使用設定解析 JSON 或將服務的回應與預期字串進行比較。閱讀本身不去網路。
- [UO.HTTP_Get](ZH-TW-UO-Commands-14#entry-api-uo-http_get) — 在 HTTP/HTTPS 上載入資料。適合從您的服務讀取設定或接收檔案；不管理遊戲連線或執行下載的程式碼。
- [UO.HTTP_Header](ZH-TW-UO-Commands-14#entry-api-uo-http_header) — 讀取該腳本最後一個HTTP回應的標頭：例如Content-Type，以找出宣告的資料格式。這不是回應正文、請求標頭或數字代碼HTTP。
- [UO.HTTP_Post](ZH-TW-UO-Commands-14#entry-api-uo-http_post) — 使用 POST 方法將文字傳送至其 HTTP 服務並回傳回應文字。例如，腳本可以報告路線停靠點。這不是現成的 Telegram/Discord 命令：它們的協定、授權和請求格式需要單獨的支援。

<a name="uo-letter-i"></a>

## I

- [UO.Ignore](ZH-TW-UO-Commands-14#entry-api-uo-ignore) — 從正常搜尋忽略清單中新增或刪除serial。
- [UO.IgnoreDistanceCheck](ZH-TW-UO-Commands-14#entry-api-uo-ignoredistancecheck) — 無參數時讀取；一個參數時修改 — 略過本機距離檢查.
- [UO.IgnoreOff](ZH-TW-UO-Commands-14#entry-api-uo-ignoreoff) — 從正常忽略清單中刪除一個serial。
- [UO.IgnoreReset](ZH-TW-UO-Commands-14#entry-api-uo-ignorereset) — 清除忽略的serial的正常清單。
- [UO.IgnoreStaminaCheck](ZH-TW-UO-Commands-14#entry-api-uo-ignorestaminacheck) — 無參數時讀取；一個參數時修改 — 略過本機體力門檻.
- [UO.Info](ZH-TW-API-UO-Info) — 查看已載入物品或生物的資料。指令碼會收到文字報告。
- [UO.InfoColor](ZH-TW-API-UO-InfoColor) — 查看物品或角色的色調。無參數時，聊天會要求選取目標，指令碼會讀取上一個目標。
- [UO.InfoFindList](ZH-TW-API-UO-InfoFindList) — 顯示已儲存的搜尋清單項目及數量。
- [UO.InfoGump](ZH-TW-API-UO-InfoGump) — 依 ID 或索引檢視已開啟的遊戲視窗。未提供參數時選取最後一個。
- [UO.InfoGumps](ZH-TW-API-UO-InfoGumps) — 列出已開啟的遊戲視窗。
- [UO.InfoTile](ZH-TW-API-UO-InfoTile) — 查看地圖格資料。指令碼未指定參數時會讀取角色腳下的地圖格。
- [UO.Inj2EUO](ZH-TW-UO-Commands-14#entry-api-uo-inj2euo) — 對於 EasyUO，使用字母 A..Z 編碼32位數serial。
- [UO.InJournal](ZH-TW-UO-Commands-14#entry-api-uo-injournal) — 在本機日誌中搜尋訊息並儲存找到的記錄及其欄位。
- [UO.InJournalBetweenTimes](ZH-TW-UO-Commands-14#entry-api-uo-injournalbetweentimes) — 搜尋兩個執行時間戳之間的字串並儲存最新的匹配條目。
- [UO.InParty](ZH-TW-UO-Commands-14#entry-api-uo-inparty) — 根據客戶端的聚會狀態檢查目前群組是否存在。
- [UO.Int](ZH-TW-UO-Commands-14#entry-api-uo-int) — 讀取角色當前智力（Intelligence，INT）。
- [UO.Int2Hex](ZH-TW-UO-Commands-14#entry-api-uo-int2hex) — 將 int 格式化為十六進位 serial 字串。
- [UO.Intelligence](ZH-TW-UO-Commands-14#entry-api-uo-intelligence) — 讀取角色當前智力（Intelligence，INT）。
- [UO.InviteToParty](ZH-TW-UO-Commands-15#entry-api-uo-invitetoparty) — 請求角色加入群組的邀請。
- [UO.IsActiveSpellAbility](ZH-TW-UO-Commands-15#entry-api-uo-isactivespellability) — 检查服务器是否已报告所选能力/法术的活动状态。在重新激活引導能力之前很有用。它不会打开任何东西，不会施放或选择目标。
- [UO.IsAlive](ZH-TW-UO-Commands-15#entry-api-uo-isalive) — 檢查是否有沒有死亡跡象的物體。
- [UO.IsContainer](ZH-TW-UO-Commands-15#entry-api-uo-iscontainer) — 檢查已載入項目的圖形類型的tiledata中的Container標誌。
- [UO.IsDead](ZH-TW-UO-Commands-15#entry-api-uo-isdead) — 讀取本機模型：不開啟目標、不要求狀態、不更改標誌、不發送資料包。即使在從字典中刪除條目之前，被破壞的物件也被視為遺失。
- [UO.IsFemale](ZH-TW-UO-Commands-15#entry-api-uo-isfemale) — 檢查女性性別屬性mobile。
- [UO.IsFlying](ZH-TW-UO-Commands-15#entry-api-uo-isflying) — 檢查角色當前是否正在飛行。 Gargoyle 通常需要這樣做：例如，在開始航線之前或要求啟用航班之前。回答「我的角色現在在飛嗎？」的問題沒有爭論。此命令僅讀取狀態：它不會啟用角色飛行、著陸或移動。
- [UO.IsFrozen](ZH-TW-UO-Commands-15#entry-api-uo-isfrozen) — 檢查客戶端已知的角色麻痺標誌。
- [UO.IsGump](ZH-TW-UO-Commands-15#entry-api-uo-isgump) — 檢查是否至少有一台活動伺服器 Gump。
- [UO.IsGumpCanBeClosed](ZH-TW-UO-Commands-15#entry-api-uo-isgumpcanbeclosed) — 檢查是否允許本機右鍵關閉伺服器gump。
- [UO.IsHidden](ZH-TW-UO-Commands-15#entry-api-uo-ishidden) — 讀取本機模型：不開啟目標、不要求狀態、不更改標誌、不發送資料包。即使在從字典中刪除條目之前，被破壞的物件也被視為遺失。
- [UO.IsHouse](ZH-TW-UO-Commands-15#entry-api-uo-ishouse) — 檢查加載物的多重標誌：房屋、船或其他多重結構。
- [UO.IsMineTile](ZH-TW-UO-Commands-15#entry-api-uo-isminetile) — 根據本地地圖資料檢查單元格的特徵。
- [UO.IsMovable](ZH-TW-UO-Commands-15#entry-api-uo-ismovable) — 使用經典 UO 選擇規則檢查已知項目的可移植性的本地跡象。
- [UO.IsMoving](ZH-TW-UO-Commands-15#entry-api-uo-ismoving) — 讀取角色在用戶端地圖上的目前移動狀態。
- [UO.IsNPC](ZH-TW-UO-Commands-15#entry-api-uo-isnpc-explicit) — 檢查指定的 ID 是否屬於已載入的生物或玩家。
- [UO.IsNpc](ZH-TW-UO-Commands-15#entry-api-uo-isnpc) — 檢查生物或玩家是否已載入。未提供參數時檢查自己的角色。
- [UO.IsObjectExists](ZH-TW-UO-Commands-15#entry-api-uo-isobjectexists) — 檢查客戶端本地世界中是否存在未刪除的物件。
- [UO.IsOnline](ZH-TW-UO-Commands-15#entry-api-uo-isonline) — 檢查當前會話是否在遊戲世界中以及其遊戲連線是否開啟。在角色動作之前或等待輸入時使用。
- [UO.IsParalysed](ZH-TW-UO-Commands-15#entry-api-uo-isparalysed) — 檢查客戶端已知的角色麻痺標誌。
- [UO.IsParalyzed](ZH-TW-UO-Commands-15#entry-api-uo-isparalyzed) — 檢查客戶端已知的角色麻痺標誌。
- [UO.IsPoisoned](ZH-TW-UO-Commands-15#entry-api-uo-ispoisoned) — 讀取本機模型：不開啟目標、不要求狀態、不更改標誌、不發送資料包。即使在從字典中刪除條目之前，被破壞的物件也被視為遺失。
- [UO.IsRunning](ZH-TW-UO-Commands-15#entry-api-uo-isrunning) — 檢查最後已知方向 mobile 上的運行標誌。
- [UO.IsTrade](ZH-TW-UO-Commands-15#entry-api-uo-istrade) — 檢查是否有開放的安全交換窗口。
- [UO.IsTreeTile](ZH-TW-UO-Commands-15#entry-api-uo-istreetile) — 根據本地地圖資料檢查單元格的特徵。
- [UO.IsWaitTargetActive](ZH-TW-UO-Commands-15#entry-api-uo-iswaittargetactive) — 檢查準備好的回應是否保留在目標佇列中。
- [UO.IsWarMode](ZH-TW-UO-Commands-15#entry-api-uo-iswarmode) — 檢查戰鬥姿態mobile。
- [UO.IsWaterTile](ZH-TW-UO-Commands-15#entry-api-uo-iswatertile) — 根據本地地圖資料檢查單元格的特徵。
- [UO.IsWorldCellPassable](ZH-TW-UO-Commands-15#entry-api-uo-isworldcellpassable) — 檢查到相鄰世界單元的一個轉換並返回可通過的標誌以及高度。
- [UO.IsYellowHits](ZH-TW-UO-Commands-15#entry-api-uo-isyellowhits) — 檢查黃色生命條標誌 mobile。

<a name="uo-letter-j"></a>

## J

- [UO.Journal](ZH-TW-UO-Commands-16#entry-api-uo-journal) — 讀取目前索引處的行文本，並為 GetFoundedText/Line* 選擇該條目。
- [UO.JournalColor](ZH-TW-UO-Commands-16#entry-api-uo-journalcolor) — 讀取目前索引處行的 hue 字段，而不更改所選條目。
- [UO.JournalSerial](ZH-TW-UO-Commands-16#entry-api-uo-journalserial) — 讀取目前索引處行的 serial 字段，而不更改所選條目。
- [UO.JournalTimer](ZH-TW-UO-Commands-16#entry-api-uo-journaltimer) — 讀取目前索引處的行的時間戳字段，而不更改所選條目。

<a name="uo-letter-k"></a>

## K

- [UO.KeepGumpOpen](ZH-TW-UO-Commands-16#entry-api-uo-keepgumpopen) — 保持遊戲視窗開啟.
- [UO.KeyPress](ZH-TW-UO-Commands-16#entry-api-uo-keypress) — 合成一次或多次虛擬按鍵操作。

<a name="uo-letter-l"></a>

## L

- [UO.LastAttack](ZH-TW-API-UO-LastAttack) — 讀取最後攻擊目標的serial。
- [UO.LastContainer](ZH-TW-API-UO-LastContainer) — 讀取最後一個容器的serial。
- [UO.LastGump](ZH-TW-UO-Commands-16#entry-api-uo-lastgump) — 讀取所選伺服器口令的一個欄位。使用此腳本選擇的視窗或目前清單的最後一個元素。
- [UO.LastJournalMessage](ZH-TW-UO-Commands-16#entry-api-uo-lastjournalmessage) — 讀取最新本機日誌條目的文字。
- [UO.LastMessage](ZH-TW-UO-Commands-16#entry-api-uo-lastmessage) — 讀取最新本機日誌條目的文字。
- [UO.LastObject](ZH-TW-API-UO-LastObject) — 讀取上次使用的物件的serial。
- [UO.LastStatus](ZH-TW-UO-Commands-16#entry-api-uo-laststatus) — 傳回客戶端接受狀態的最後一個物件的serial。
- [UO.LastStatusX](ZH-TW-UO-Commands-16#entry-api-uo-laststatusx) — 傳回最後接受的狀態物件的儲存 X 座標。
- [UO.LastStatusY](ZH-TW-UO-Commands-16#entry-api-uo-laststatusy) — 傳回最後接受的狀態物件的儲存 Y 座標。
- [UO.LastStepQUsedDoor](ZH-TW-UO-Commands-16#entry-api-uo-laststepquseddoor) — 讀取或手動更改最後一個 StepQ 指令的開門嘗試標誌。
- [UO.LastTarget](ZH-TW-UO-Commands-16#entry-api-uo-lasttarget) — 讀取最後儲存的目標物件的serial。
- [UO.LastTargetX](ZH-TW-UO-Commands-16#entry-api-uo-lasttargetx) — 讀取選擇最後一個目標時儲存的 X 座標。
- [UO.LastTargetY](ZH-TW-UO-Commands-16#entry-api-uo-lasttargety) — 讀取選擇最後一個目標時儲存的 Y 座標。
- [UO.LastTile](ZH-TW-UO-Commands-16#entry-api-uo-lasttile) — 讀取最後儲存的圖塊目標。
- [UO.Launch](ZH-TW-UO-Commands-16#entry-api-uo-launch) — 在 Windows 啟動外部程式或開啟文件。
- [UO.LClick](ZH-TW-UO-Commands-16#entry-api-uo-lclick) — 合成一次滑鼠點選：左鍵。
- [UO.LDblClick](ZH-TW-UO-Commands-16#entry-api-uo-ldblclick) — Bridge 呼叫 WarpMouse(x,y)，更新 Mouse.Position 和 SDL_WarpMouseInWindow，然後MouseButton 向下/向上兩次。雙擊之間沒有停頓。
- [UO.Life](ZH-TW-UO-Commands-16#entry-api-uo-life) — 從本機模型讀取目前的運行狀況。
- [UO.Light](ZH-TW-UO-Commands-16#entry-api-uo-light) — 局部設定客戶端的整體照明。
- [UO.LimitMove](ZH-TW-API-UO-LimitMove) — UO.LimitMove() 傳回到目的地的最大格數。UO.LimitMove(distance) 設定並傳回新值，初始值為 2000。0 表示不限制距離；負數會引發錯誤並保留原值。
- [UO.LineCount](ZH-TW-UO-Commands-16#entry-api-uo-linecount) — 讀取上次搜尋中符合的行數。
- [UO.LineID](ZH-TW-UO-Commands-16#entry-api-uo-lineid) — 返回所選日記條目作者的數字 serial。
- [UO.LineIndex](ZH-TW-UO-Commands-16#entry-api-uo-lineindex) — 如果所選條目仍儲存在日誌中，則傳回該條目的目前索引。
- [UO.LineMsgType](ZH-TW-UO-Commands-16#entry-api-uo-linemsgtype) — 傳回所選日誌條目的網路訊息類型。
- [UO.LineName](ZH-TW-UO-Commands-16#entry-api-uo-linename) — 返回所選日記條目的作者姓名。
- [UO.LineTextColor](ZH-TW-UO-Commands-16#entry-api-uo-linetextcolor) — 傳回所選日誌條目的數字顏色。
- [UO.LineTextFont](ZH-TW-UO-Commands-16#entry-api-uo-linetextfont) — 傳回所選日誌條目的字型。
- [UO.LineTime](ZH-TW-UO-Commands-16#entry-api-uo-linetime) — 傳回所選日誌條目的日曆時間戳記。
- [UO.LineType](ZH-TW-UO-Commands-16#entry-api-uo-linetype) — 傳回所選日誌條目的文字類別。
- [UO.LoadHotkeys](ZH-TW-UO-Commands-16#entry-api-uo-loadhotkeys) — 載入已儲存的巨集和熱鍵。
- [UO.LOSOptions](ZH-TW-UO-Commands-16#entry-api-uo-losoptions) — 讀取或保存本機選項掩碼 LOS runtime.
- [UO.LowJournal](ZH-TW-UO-Commands-16#entry-api-uo-lowjournal) — 傳回最小可用日誌索引。
- [UO.Luck](ZH-TW-UO-Commands-16#entry-api-uo-luck) — 讀取角色的狀態計數器：運氣點。

<a name="uo-letter-m"></a>

## M

- [UO.MakeFakeItem](ZH-TW-UO-Commands-17#entry-api-uo-makefakeitem) — 僅建立或修改本機客戶端專案。
- [UO.Mana](ZH-TW-UO-Commands-17#entry-api-uo-mana) — 從本地模型讀取目前的法力值。
- [UO.MassMove](ZH-TW-UO-Commands-17#entry-api-uo-massmove) — 啟用所選類型的項目的一次性批次傳輸。啟動MassMove後，用滑鼠拖曳一個適當的項目：來源容器由此確定。來自同一來源的此類其他項目將自動跟隨。第三個參數是TYPE/Graphic，而不是專案的ID。所有表格均包含等待首次人工轉帳；明確的目的地指定了它將前往的地方。
- [UO.MassPriceMove](ZH-TW-UO-Commands-17#entry-api-uo-masspricemove) — 允許批量轉移一個 TYPE 的商品，並在供應商的庫存中自動定價。來源由第一次手動傳輸決定。每個堆疊都被完全轉移並被視為一個項目；在提出價格請求後，客戶做出回應，然後才繼續排隊。
- [UO.MaxHP](ZH-TW-UO-Commands-17#entry-api-uo-maxhp) — 從本地模型讀取最大健康狀況。
- [UO.MaxLife](ZH-TW-UO-Commands-17#entry-api-uo-maxlife) — 從本地模型讀取最大健康狀況。
- [UO.MaxMana](ZH-TW-UO-Commands-17#entry-api-uo-maxmana) — 從本地模型讀取最大法力值。
- [UO.MaxStam](ZH-TW-UO-Commands-17#entry-api-uo-maxstam) — 從本地模型讀取最大耐久性。
- [UO.MaxStamina](ZH-TW-UO-Commands-17#entry-api-uo-maxstamina) — 從本地模型讀取最大耐久性。
- [UO.MaxWeight](ZH-TW-UO-Commands-17#entry-api-uo-maxweight) — 讀取角色的狀態計數器：最大重量（以石頭為單位）。
- [UO.MenuHookPresent](ZH-TW-UO-Commands-17#entry-api-uo-menuhookpresent) — `UO.MenuHookPresent()` 會移除已失效的註冊；本用戶端只要仍有任何擁有者的有效規則就回傳 `1`，否則回傳 `0`。
- [UO.MenuPresent](ZH-TW-UO-Commands-17#entry-api-uo-menupresent) — MenuPresent直接呼叫WaitingMenu。
- [UO.Messenger](ZH-TW-UO-Commands-17#entry-api-uo-messenger) — 建立用於文字通知和接收 Telegram、Discord 或 Viber 訊息的物件。例如，腳本可以發出資源收集結束的訊號或檢查來自預先指定使用者的停止請求。創建物件尚未連接機器人，也不會發送任何內容。
- [UO.MFGI](ZH-TW-UO-Commands-16#entry-api-uo-mfgi) — 列印目前搜尋結果清單。
- [UO.MobileCanBeRenamed](ZH-TW-UO-Commands-17#entry-api-uo-mobilecanberenamed) — 檢查客戶端能夠重新命名 mobile 的已知標誌。
- [UO.Morph](ZH-TW-UO-Commands-17#entry-api-uo-morph) — 本地更改目前角色的graphic。
- [UO.Mount](ZH-TW-API-UO-Mount) — Mount 與 Dismount 直接傳送使用物件請求，不需要手動雙擊，也不會套用戰鬥模式攻擊行為。int 是 Mount 層目前物品的 serial，並非成功旗標。伺服器回覆是非同步的：Mount 可能仍回傳 0，Dismount 可能回傳移除前的 serial。請在回覆後檢查 ObjAtLayer("Mount")。
- [UO.Move](ZH-TW-API-UO-Move) — 讀取角色在用戶端地圖上的目前移動狀態。
- [UO.moveBetweenTwoCorners](ZH-TW-UO-Commands-24#entry-api-uo-movebetweentwocorners) — 兩側方塊被遮蔽的對角線解析度。
- [UO.MoveBoat](ZH-TW-UO-Commands-17#entry-api-uo-moveboat) — 橋接。 MoveBoat呼叫BoatMovingManager。 MoveRequest((Direction)(方向&7),钳位(速度,0,255))。目前的船隻和控制權由客戶端/伺服器決定。
- [UO.moveCheckStamina](ZH-TW-UO-Commands-24#entry-api-uo-movecheckstamina) — 本次執行的最低移動體力.
- [UO.moveExitOnDisconnect](ZH-TW-API-UO-moveExitOnDisconnect) — 連線中斷時停止/拒絕移動。
- [UO.moveHeuristicMult](ZH-TW-UO-Commands-24#entry-api-uo-moveheuristicmult) — 探路者啟發式乘數以百分比表示。
- [UO.moveHiddenObstacleRadius](ZH-TW-API-UO-moveHiddenObstacleRadius) — 讀取或設定目前執行個體的隱形障礙繞行半徑。起始值為 10 格。
- [UO.MoveItem](ZH-TW-UO-Commands-17#entry-api-uo-moveitem) — 透過serial運送一件特定的物品/堆疊：捕獲並丟進容器或地面上。
- [UO.MoveItems](ZH-TW-UO-Commands-17#entry-api-uo-moveitems) — 將所有合適的物品直接從一個容器轉移到另一個容器或轉移到地面。透過graphic和hue選擇項目；每個堆疊都被完全傳輸。這是攜帶東西，而不是角色行走或MassMove的交互激活。
- [UO.MoveOff](ZH-TW-UO-Commands-17#entry-api-uo-moveoff) — 更改運行時狀態中的MoveEnabled標誌。這不是通用字元鎖定：MoveXYZ、Step 和滑鼠不受此標誌控制。
- [UO.MoveOn](ZH-TW-UO-Commands-17#entry-api-uo-moveon) — 更改運行時狀態中的MoveEnabled標誌。這不是通用字元鎖定：MoveXYZ、Step 和滑鼠不受此標誌控制。
- [UO.moveOpenDoor](ZH-TW-UO-Commands-24#entry-api-uo-moveopendoor) — 嘗試打開行進方向的門。
- [UO.MoverStop](ZH-TW-UO-Commands-17#entry-api-uo-moverstop) — 停止探路者的自動路線。
- [UO.moveThroughCorner](ZH-TW-UO-Commands-24#entry-api-uo-movethroughcorner) — 一側單元被阻擋時單元間對角線的解析度。
- [UO.moveThroughNPC](ZH-TW-UO-Commands-24#entry-api-uo-movethroughnpc) — 此設定儲存在運行時狀態中，並在啟動時由相應命令使用；變更不會自動覆蓋已建置的路徑。
- [UO.moveTurnCost](ZH-TW-UO-Commands-24#entry-api-uo-moveturncost) — 尋找路徑時改變方向的額外成本。
- [UO.MoveXY](ZH-TW-API-UO-MoveXY) — 使用五個必需參數將字元移到 X/Y 並等待結果。 五個必要引數之後，可依照所示順序傳入最多八個選用引數。
- [UO.MoveXYZ](ZH-TW-API-UO-MoveXYZ) — 將角色移動到世界上具有單獨水平和垂直容差的點。
- [UO.Moving](ZH-TW-UO-Commands-17#entry-api-uo-moving) — 讀取角色在用戶端地圖上的目前移動狀態。
- [UO.Msg](ZH-TW-UO-Commands-17#entry-api-uo-msg) — 顯示有​​關腳本進度或停止條件的本機訊息。你可以看到它，而不是其他玩家。

<a name="uo-letter-n"></a>

## N

- [UO.Name](ZH-TW-UO-Commands-17#entry-api-uo-name) — 讀取已經接收到的本地資料。該請求不會開啟狀態，也不會強制伺服器發送更新。死亡、地圖轉換或物件刪除後，兩次呼叫之間的值可能會改變。
- [UO.Notoriety](ZH-TW-UO-Commands-17#entry-api-uo-notoriety) — 從客戶端模型中讀取角色的聲譽。
- [UO.NumGumpButton](ZH-TW-UO-Commands-17#entry-api-uo-numgumpbutton) — 根據嚴格的視窗索引和確切的 ButtonID 啟動現有的伺服器 Gump 按鈕。
- [UO.NumGumpCheckBox](ZH-TW-UO-Commands-18#entry-api-uo-numgumpcheckbox) — 依索引設定伺服器 Gump 中標誌的狀態。
- [UO.NumGumpRadiobutton](ZH-TW-UO-Commands-18#entry-api-uo-numgumpradiobutton) — 依索引設定伺服器 Gump 中單選按鈕的狀態。
- [UO.NumGumpTextEntry](ZH-TW-UO-Commands-18#entry-api-uo-numgumptextentry) — 依索引設定伺服器 Gump 中輸入欄位的文字。

<a name="uo-letter-o"></a>

## O

- [UO.ObjAtLayer](ZH-TW-UO-Commands-18#entry-api-uo-objatlayer) — 尋找您自己角色裝備的指定層上的物品。
- [UO.ObjAtLayerEx](ZH-TW-UO-Commands-18#entry-api-uo-objatlayerex) — 讀取指定層中指定載入角色的項目/容器。
- [UO.ObstacleLookAhead](ZH-TW-UO-Commands-18#entry-api-uo-obstaclelookahead) — 無參數時讀取；一個參數時修改 — 路線前方檢查.
- [UO.ObstacleScanDistance](ZH-TW-UO-Commands-18#entry-api-uo-obstaclescandistance) — 無參數時讀取；一個參數時修改 — 側向繞行範圍.
- [UO.Online](ZH-TW-UO-Commands-18#entry-api-uo-online) — 檢查當前會話是否在遊戲世界中以及其遊戲連線是否開啟。在角色動作之前或等待輸入時使用。
- [UO.OpenContainer](ZH-TW-API-UO-OpenContainer) — Bridge.OpenContainer 呼叫UseObject(id)，然後僅當逾時>0 時才呼叫UO.Wait(timeout)。停頓是固定的；不檢查容器的存在/內容。
- [UO.OpenDoor](ZH-TW-UO-Commands-18#entry-api-uo-opendoor) — OpenDoor 透過 Invoke 呼叫 GameActions.OpenDoor。不接受串列閘門；搜尋和發現規則屬於GameActions/server。
- [UO.OpenIDE](ZH-TW-API-UO-OpenIDE) — Bridge.OpenIDE 準備要求的路徑，然後呼叫 Invoke BadNewbieScriptEditorGump.Open(_world,請求)。文件中的腳本不是由 OpenIDE 指令執行。

<a name="uo-letter-p"></a>

## P

- [UO.Paralyzed](ZH-TW-UO-Commands-18#entry-api-uo-paralyzed) — 檢查客戶端已知的角色麻痺標誌。
- [UO.PartyAcceptInvite](ZH-TW-UO-Commands-18#entry-api-uo-partyacceptinvite) — 接受已儲存的群組邀請。
- [UO.PartyCanLootMe](ZH-TW-UO-Commands-18#entry-api-uo-partycanlootme) — 更改是否允許隊伍成員從屍體上移除物品。
- [UO.PartyDeclineInvite](ZH-TW-UO-Commands-18#entry-api-uo-partydeclineinvite) — 拒絕已儲存的群組邀請。
- [UO.PartyLeave](ZH-TW-UO-Commands-18#entry-api-uo-partyleave) — 請求當前角色離開隊伍。
- [UO.PartyMembersList](ZH-TW-UO-Commands-18#entry-api-uo-partymemberslist) — Bridge 過濾掉非空 Party.Members 條目並按列表順序儲存它們 serial。
- [UO.PartyPrivateMessageTo](ZH-TW-UO-Commands-18#entry-api-uo-partyprivatemessageto) — 向群組成員發送私人訊息。
- [UO.PartySay](ZH-TW-UO-Commands-18#entry-api-uo-partysay) — 呼叫 GameActions.SayParty（文本，0）。空serial表示群組訊息；群組的組成和傳遞由伺服器決定。
- [UO.PauseResumeScript](ZH-TW-API-UO-PauseResumeScript) — 手動暫停一項活動運行。用於暫時停止採礦或其他過程，而不丟失當前進度。
- [UO.PauseScriptsOnDisconnect](ZH-TW-API-UO-PauseScriptsOnDisconnect) — 無參數時讀取；一個參數時修改 — 斷線後暫停.
- [UO.PetsCurrent](ZH-TW-UO-Commands-18#entry-api-uo-petscurrent) — 幫助提前決定角色是否有足夠的空間容納下一個馴服或召喚的生物。 Followers 顯示佔用的控制槽位，FollowersMax 是其總限制。這不是附近動物的數量或移動命令Follow。
- [UO.PetsMax](ZH-TW-UO-Commands-18#entry-api-uo-petsmax) — 幫助提前決定角色是否有足夠的空間容納下一個馴服或召喚的生物。 Followers 顯示佔用的控制槽位，FollowersMax 是其總限制。這不是附近動物的數量或移動命令Follow。
- [UO.PhysicalResist](ZH-TW-UO-Commands-18#entry-api-uo-physicalresist) — 讀取目前角色的抵抗力場：物理護甲/抵抗力。
- [UO.Picking](ZH-TW-UO-Commands-18#entry-api-uo-picking) — 檢查客戶端的遊標是否被拾取的項目佔據。
- [UO.PlayWav](ZH-TW-UO-Commands-18#entry-api-uo-playwav) — Bridge 開啟檔案進行讀取，解碼SoundEffect.FromStream，將接收到的聲音儲存在有限的 _sounds 清單中，並在達到限制時刪除/處置舊的聲音。
- [UO.Poison](ZH-TW-UO-Commands-18#entry-api-uo-poison) — 如有必要，對給定目標使用中毒技能。
- [UO.Poisoned](ZH-TW-UO-Commands-18#entry-api-uo-poisoned) — 讀取本機模型：不開啟目標、不要求狀態、不更改標誌、不發送資料包。即使在從字典中刪除條目之前，被破壞的物件也被視為遺失。
- [UO.PoisonResist](ZH-TW-UO-Commands-18#entry-api-uo-poisonresist) — 讀取目前角色的抗性場：毒。
- [UO.PredictedDirection](ZH-TW-UO-Commands-18#entry-api-uo-predicteddirection) — 在角色已排隊的步驟之後讀取預測方向側。
- [UO.PredictedX](ZH-TW-UO-Commands-18#entry-api-uo-predictedx) — 在角色已排隊的步驟之後讀取預測的 X 座標。
- [UO.PredictedY](ZH-TW-UO-Commands-18#entry-api-uo-predictedy) — 在角色已排隊的步驟之後讀取預測的 Y 座標。
- [UO.PredictedZ](ZH-TW-UO-Commands-18#entry-api-uo-predictedz) — 在角色已經排隊的步驟之後讀取預測的 Z 高度。
- [UO.Press](ZH-TW-UO-Commands-18#entry-api-uo-press) — 合成一次或多次虛擬按鍵操作。
- [UO.Print](ZH-TW-UO-Commands-18#entry-api-uo-print) — 顯示有​​關腳本進度或停止條件的本機訊息。你可以看到它，而不是其他玩家。
- [UO.PrivateGetTile](ZH-TW-UO-Commands-18#entry-api-uo-privategettile) — 在本地單元格的給定範圍內搜尋第一個 graphic。
- [UO.ProfileName](ZH-TW-API-UO-ProfileName) — 讀取目前設定檔的名稱。
- [UO.ProfileShardName](ZH-TW-API-UO-ProfileShardName) — ExecuteClientApiCompatibility 返回網橋。 ShardName 不更改設定檔或伺服器選擇。
- [UO.ProxyIP](ZH-TW-UO-Commands-18#entry-api-uo-proxyip) — 讀取目前設定檔的代理位址以在連接之前驗證所選路由。
- [UO.ProxyPort](ZH-TW-UO-Commands-18#entry-api-uo-proxyport) — 讀取目前設定檔的代理埠以檢查位址/連接埠對。

<a name="uo-letter-q"></a>

## Q

- [UO.QuestRequest](ZH-TW-UO-Commands-19#entry-api-uo-questrequest) — QuestRequest 將 GameActions.RequestQuestMenu(_world) 傳遞到遊戲串流。團隊不讀取或建立任務。

<a name="uo-letter-r"></a>

## R

- [UO.Race](ZH-TW-UO-Commands-19#entry-api-uo-race) — 從客戶端模型讀取角色的種族。
- [UO.Random](ZH-TW-UO-Commands-19#entry-api-uo-random) — 傳回一個隨機整數。新形式 UO.Random(min, max) 選擇從最小值到最大值（含）的數字。保留之前的形式UO.Random(max)：它從0到max−1進行選擇。結果可以儲存在變數中並用作延遲、座標、索引或條件。
- [UO.RClick](ZH-TW-UO-Commands-19#entry-api-uo-rclick) — 合成一次滑鼠點選：右鍵。
- [UO.RDblClick](ZH-TW-UO-Commands-19#entry-api-uo-rdblclick) — Bridge 呼叫 WarpMouse(x,y)，更新 Mouse.Position 和 SDL_WarpMouseInWindow，然後MouseButton 向下/向上兩次。雙擊之間沒有停頓。
- [UO.ReadStaticsXY](ZH-TW-UO-Commands-19#entry-api-uo-readstaticsxy) — 讀取單元中目前卡片的平面靜態記錄。
- [UO.ReceiveObjectName](ZH-TW-UO-Commands-19#entry-api-uo-receiveobjectname) — 透過點選請求來請求物件的名稱。
- [UO.RemoveEarrings](ZH-TW-UO-Commands-19#entry-api-uo-removeearrings) — 請求從 Ear 層移除一個項目。
- [UO.RemoveFigure](ZH-TW-UO-Commands-19#entry-api-uo-removefigure) — 按其刪除本機地圖圖形 ID.
- [UO.RemoveFromParty](ZH-TW-UO-Commands-19#entry-api-uo-removefromparty) — 請求透過serial刪除群組成員。
- [UO.RemoveHat](ZH-TW-UO-Commands-19#entry-api-uo-removehat) — 請求從 Hat 層移除項目。
- [UO.RemoveNeckless](ZH-TW-UO-Commands-19#entry-api-uo-removeneckless) — 請求從 Neck 層移除一個項目。
- [UO.RemoveRing](ZH-TW-UO-Commands-19#entry-api-uo-removering) — 請求從 Ring 層移除一個項目。
- [UO.RemoveUserStatic](ZH-TW-UO-Commands-19#entry-api-uo-removeuserstatic) — 刪除ID處的用戶靜態記錄。
- [UO.Rename](ZH-TW-UO-Commands-19#entry-api-uo-rename) — 請求更改角色/寵物名稱。
- [UO.RenameMobile](ZH-TW-UO-Commands-19#entry-api-uo-renamemobile) — 請求更改角色/寵物名稱。
- [UO.ReqProfile](ZH-TW-UO-Commands-19#entry-api-uo-reqprofile) — 列印角色的已知個人資料文字。
- [UO.RequestContextMenu](ZH-TW-UO-Commands-19#entry-api-uo-requestcontextmenu) — 請求物件的上下文選單。
- [UO.RequestStats](ZH-TW-UO-Commands-19#entry-api-uo-requeststats) — 透過serial請求角色狀態。
- [UO.ReqVirtuesGump](ZH-TW-UO-Commands-19#entry-api-uo-reqvirtuesgump) — RequestVirtuesGump，若有玩家，則用gumpID=0x1CD，按鈕=1和serial字元呼叫ReplyGump。沒有玩家就沒有請求。
- [UO.Resend](ZH-TW-API-UO-Resend) — 發送重新同步世界的請求。
- [UO.ResetProfile](ZH-TW-UO-Commands-19#entry-api-uo-resetprofile) — 將活動設定檔重設為預設值。
- [UO.ResistCold](ZH-TW-UO-Commands-19#entry-api-uo-resistcold) — 讀取目前角色的抵抗力場：冷。
- [UO.ResistEnergy](ZH-TW-UO-Commands-19#entry-api-uo-resistenergy) — 讀取目前角色的阻力場：能量。
- [UO.ResistFire](ZH-TW-UO-Commands-19#entry-api-uo-resistfire) — 讀取目前角色的抵抗力場：火。
- [UO.ResistPhysical](ZH-TW-UO-Commands-19#entry-api-uo-resistphysical) — 讀取目前角色的抵抗力場：物理護甲/抵抗力。
- [UO.ResistPoison](ZH-TW-UO-Commands-19#entry-api-uo-resistpoison) — 讀取目前角色的抗性場：毒。

<a name="uo-letter-s"></a>

## S

- [UO.Salute](ZH-TW-UO-Commands-19#entry-api-uo-salute) — Salute 透過 Invoke 呼叫 GameActions.EmoteAction("salute")。這是一個角色動作，而不是UO.Say文本。
- [UO.SaveConfig](ZH-TW-UO-Commands-19#entry-api-uo-saveconfig) — 儲存目前的 ClassicUO 設定檔。
- [UO.SaveHotkeys](ZH-TW-UO-Commands-19#entry-api-uo-savehotkeys) — SaveHotkeys 透過 Invoke 呼叫 _world.Macros.Save。儲存目前設定檔的本機巨集表。
- [UO.Say](ZH-TW-UO-Commands-19#entry-api-uo-say) — 將角色的正常語音傳送到伺服器：例如，向銀行家發送地址或向寵物發送命令。
- [UO.SayU](ZH-TW-UO-Commands-19#entry-api-uo-sayu) — 將角色的正常語音傳送到伺服器：例如，向銀行家發送地址或向寵物發送命令。
- [UO.ScanInt](ZH-TW-UO-Commands-19#entry-api-uo-scanint) — 尋找字串中第一個帶符號的double/十六進位數字，從位置開始。
- [UO.SelectGump](ZH-TW-UO-Commands-19#entry-api-uo-selectgump) — 選擇現有的伺服器口令以供後續呼叫。
- [UO.SelectIgnoreList](ZH-TW-UO-Commands-19#entry-api-uo-selectignorelist) — 切換活動的命名搜尋過濾器。在不刪除已儲存的規則的情況下更改挖掘、排序和定位之間的例外集非常有用。該命令本身不執行搜尋。
- [UO.Self](ZH-TW-UO-Commands-19#entry-api-uo-self) — 沒有參數。通过游戏流上的Invoke读取本地数据；取消脚本会中断对该线程的等待。不发送包裹，不打开容器/目标，也不转移物品。
- [UO.Sell](ZH-TW-UO-Commands-19#entry-api-uo-sell) — 建立、更新或移除此執行之 default 清單的規則。新規則會啟用，但不會自動啟用已停用的清單。圖形設定檔不會改變。
- [UO.SendGumpSelect](ZH-TW-UO-Commands-20#entry-api-uo-sendgumpselect) — 發送所選伺服器口令的 ButtonID。
- [UO.SendShopReply](ZH-TW-UO-Commands-20#entry-api-uo-sendshopreply) — 將產品選擇發送到NPC賣家的最後一個有效報價。交易方向由報價決定：從NPC買進或賣給他。
- [UO.ServerPrint](ZH-TW-UO-Commands-20#entry-api-uo-serverprint) — 顯示有​​關腳本進度或停止條件的本機訊息。你可以看到它，而不是其他玩家。
- [UO.Set](ZH-TW-UO-Commands-20#entry-api-uo-set) — finddistance調用bridge。 SetFindDistance，grabdelay呼叫bridge。 SetGrabDelay，equipfordress分配狀態。 UseEquipForDress。這是三個獨立的設定；對於任意屬性，沒有通用的設定器。
- [UO.SetARExtParams](ZH-TW-UO-Commands-20#entry-api-uo-setarextparams) — 指定分片清單中的伺服器和用於後續登入的字元。當腳本需要由同一帳戶的某個角色重新連結時很有用。
- [UO.SetArm](ZH-TW-UO-Commands-20#entry-api-uo-setarm) — 記得命名集中當前的武器和盾牌。
- [UO.SetARStatus](ZH-TW-UO-Commands-20#entry-api-uo-setarstatus) — 啟用或停用自動重新連線。
- [UO.SetAutoBuyDelay](ZH-TW-UO-Commands-20#entry-api-uo-setautobuydelay) — `owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.
- [UO.SetAutoSellDelay](ZH-TW-UO-Commands-20#entry-api-uo-setautoselldelay) — `owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.
- [UO.SetBadLocation](ZH-TW-UO-Commands-20#entry-api-uo-setbadlocation) — 將 X/Y 加入以下路線 MoveXY、MoveXYZ 和請求 GetPathArray/GetPathArray3D 的禁止單元格清單中。
- [UO.SetBadObject](ZH-TW-UO-Commands-20#entry-api-uo-setbadobject) — 從以下路徑中排除並查詢由graphic和hue所選的載入世界物件周圍的單元格路徑。
- [UO.SetCatchBag](ZH-TW-UO-Commands-20#entry-api-uo-setcatchbag) — 選取 `Grab` 搬移物品時使用的目標容器。
- [UO.SetClassMask](ZH-TW-UO-Commands-20#entry-api-uo-setclassmask) — 建立 classMask 的自訂裝置類別或將其替換為 UO.AttackNearest。你選擇一個名字和graphic/type東西；不需要內建職位名稱。
- [UO.SetContextMenuHook](ZH-TW-UO-Commands-20#entry-api-uo-setcontextmenuhook) — 註冊上下文選單項目的一次性選擇。
- [UO.SetDefault](ZH-TW-UO-Commands-20#entry-api-uo-setdefault) — 在運行時狀態儲存命名別名serial。
- [UO.SetDress](ZH-TW-UO-Commands-20#entry-api-uo-setdress) — 記住目前穿著的衣服和盔甲以供後續修復。
- [UO.SetDressSpeed](ZH-TW-UO-Commands-20#entry-api-uo-setdressspeed) — 在換衣服請求之間設定暫停。
- [UO.SetEasyUO](ZH-TW-UO-Commands-20#entry-api-uo-seteasyuo) — 將字串值寫入 Windows 登錄檔 EasyUO。
- [UO.SetEvent](ZH-TW-UO-Commands-20#entry-api-uo-setevent) — 啟用或停用對角色狀態變化的監控，並允許您選擇一次性或重複反應。例如，您可以在死亡後取消一次剩餘目標，或收到有關耐力不足的警告。處理程序與條件分開指定；主腳本應該繼續執行UO.Wait。
- [UO.SetEventProc](ZH-TW-UO-Commands-20#entry-api-uo-seteventproc) — 指定當觀察到的狀態改變時客戶端將運作的過程：例如，當生命值遺失、法力變化或出現新的mobile時。讓您將反應與主循環分開。註冊本身不運行任何東西：主腳本必須保持活動狀態； C#-控制點，WaitAsync和UO.Wait處理事件。
- [UO.SetGlobal](ZH-TW-API-UO-SetGlobal) — 依鍵儲存由指令碼和設定檔共用的文字值。
- [UO.SetGlobalShared](ZH-TW-API-UO-SetGlobalShared) — 依鍵儲存由指令碼和設定檔共用的文字值。
- [UO.SetGump](ZH-TW-UO-Commands-20#entry-api-uo-setgump) — 更改現有伺服器口令的欄位。
- [UO.SetJournalLine](ZH-TW-UO-Commands-20#entry-api-uo-setjournalline) — 更改一行文字；一種單獨的單一參數形式指定搜尋的下限。
- [UO.SetMulPath](ZH-TW-UO-Commands-20#entry-api-uo-setmulpath) — 在運行時保存路徑字串mulPath。
- [UO.SetPauseScriptOnDisconnectStatus](ZH-TW-UO-Commands-20#entry-api-uo-setpausescriptondisconnectstatus) — 變更目前 C# 執行擁有者的斷線暫停原則。
- [UO.SetRec](ZH-TW-UO-Commands-20#entry-api-uo-setrec) — 準備記錄下一個舊命令UO。
- [UO.SetReceivingContainer](ZH-TW-UO-Commands-20#entry-api-uo-setreceivingcontainer) — 設定未來 Grab 的接收容器。
- [UO.SetRunMountTimer](ZH-TW-UO-Commands-20#entry-api-uo-setrunmounttimer) — 設定騎馬跑步的步數間隔。用於故意減慢或恢復到標準速度。您無法使用此命令將移動速度加快到超出標準速度。
- [UO.SetRunUnmountTimer](ZH-TW-UO-Commands-20#entry-api-uo-setrununmounttimer) — 設定步行步幅間隔。用於故意減慢或恢復到標準速度。您無法使用此命令將移動速度加快到超出標準速度。
- [UO.SetScriptName](ZH-TW-UO-Commands-21#entry-api-uo-setscriptname) — 變更一項活動運行的顯示名稱。幫助區分清單中和通過GetScriptName正在運行的任務。
- [UO.SetSeason](ZH-TW-UO-Commands-21#entry-api-uo-setseason) — Bridge.SetSeason 呼叫 _world.ChangeSeason((Season)clamp(season,0,4), -1)。這是客戶端世界的展示，而不是更改伺服器季節的請求。
- [UO.SetShowZ](ZH-TW-UO-Commands-21#entry-api-uo-setshowz) — 更改本地標誌showZ運行時。
- [UO.SetSilentMode](ZH-TW-UO-Commands-21#entry-api-uo-setsilentmode) — 更改本地標誌SilentMode運行時。
- [UO.SetSkillLockState](ZH-TW-UO-Commands-21#entry-api-uo-setskilllockstate) — 有效請求透過GameActions發送一個資料包並立即更改本地模式。伺服器可以應用自己的限制；不能保證技能或統計資料的提高。如果沒有包，未知的技能、無效的索引/模式和遺失的字元將被忽略。
- [UO.SetStatLockState](ZH-TW-UO-Commands-21#entry-api-uo-setstatlockstate) — 有效請求透過GameActions發送一個資料包並立即更改本地模式。伺服器可以應用自己的限制；不能保證技能或統計資料的提高。如果沒有包，未知的技能、無效的索引/模式和遺失的字元將被忽略。
- [UO.SetStatState](ZH-TW-UO-Commands-21#entry-api-uo-setstatstate) — 有效請求透過GameActions發送一個資料包並立即更改本地模式。伺服器可以應用自己的限制；不能保證技能或統計資料的提高。如果沒有包，未知的技能、無效的索引/模式和遺失的字元將被忽略。
- [UO.SetWalkMountTimer](ZH-TW-UO-Commands-21#entry-api-uo-setwalkmounttimer) — 設定騎馬行走的步數間隔。用於故意減慢或恢復到標準速度。您無法使用此命令將移動速度加快到超出標準速度。
- [UO.SetWalkUnmountTimer](ZH-TW-UO-Commands-21#entry-api-uo-setwalkunmounttimer) — 設定行走步數間隔。用於故意減慢或恢復到標準速度。您無法使用此命令將移動速度加快到超出標準速度。
- [UO.SetWarMode](ZH-TW-UO-Commands-21#entry-api-uo-setwarmode) — 請求角色的戰鬥或和平模式。
- [UO.Sex](ZH-TW-UO-Commands-21#entry-api-uo-sex) — 從客戶端模型中讀取性別和種族代碼。
- [UO.ShardName](ZH-TW-API-UO-ShardName) — ExecuteClientApiCompatibility 返回網橋。 ShardName 不更改設定檔或伺服器選擇。
- [UO.ShardPath](ZH-TW-API-UO-ShardPath) — 讀取目前設定檔的路徑。
- [UO.Shop](ZH-TW-UO-Commands-21#entry-api-uo-shop) — 列印本地貿易線路清單。
- [UO.ShowJournal](ZH-TW-UO-Commands-21#entry-api-uo-showjournal) — 開啟本機客戶端日誌視窗。
- [UO.ShutdownWindows](ZH-TW-UO-Commands-21#entry-api-uo-shutdownwindows) — 始終拒絕透過腳本關閉 Windows 的嘗試。
- [UO.SingleProcedureExecution](ZH-TW-API-UO-SingleProcedureExecution) — 無參數時讀取；一個參數時修改 — 單一程序准入.
- [UO.SingleProcedurePerFile](ZH-TW-API-UO-SingleProcedurePerFile) — 無參數時讀取；一個參數時修改 — 同一檔案程序依序執行.
- [UO.SkillLockState](ZH-TW-UO-Commands-21#entry-api-uo-skilllockstate) — 有效請求透過GameActions發送一個資料包並立即更改本地模式。伺服器可以應用自己的限制；不能保證技能或統計資料的提高。如果沒有包，未知的技能、無效的索引/模式和遺失的字元將被忽略。
- [UO.SkillVal](ZH-TW-UO-Commands-21#entry-api-uo-skillval) — 讀取技能或其模式/成長的遺留價值。
- [UO.Snap](ZH-TW-UO-Commands-21#entry-api-uo-snap) — 儲存客戶端圖形視窗的快照。
- [UO.Snoop](ZH-TW-UO-Commands-21#entry-api-uo-snoop) — 使用容器/對象，通常請求將其開啟。
- [UO.Sound](ZH-TW-UO-Commands-21#entry-api-uo-sound) — 從客戶端資源在 ID 上播放聲音。
- [UO.Specmove](ZH-TW-UO-Commands-21#entry-api-uo-specmove) — 直接向網橋發送一步請求。
- [UO.Stam](ZH-TW-UO-Commands-21#entry-api-uo-stam) — 從本地模型讀取目前的耐力。
- [UO.Stamina](ZH-TW-UO-Commands-21#entry-api-uo-stamina) — 從本地模型讀取目前的耐力。
- [UO.StartScript](ZH-TW-UO-Commands-21#entry-api-uo-startscript) — 依路徑啟動 C# 指令碼，傳回執行個數或錯誤代碼。
- [UO.StealthCnt](ZH-TW-UO-Commands-21#entry-api-uo-stealthcnt) — 讀取角色的本機隱形偏移計數器。
- [UO.Step](ZH-TW-UO-Commands-21#entry-api-uo-step) — 請求單步/旋轉，如果發送了一步，則等待伺服器確認。
- [UO.StepQ](ZH-TW-UO-Commands-21#entry-api-uo-stepq) — 請求通過隊列一步；附加表格可以等待隊列空閒並確認。
- [UO.StopAllScripts](ZH-TW-UO-Commands-21#entry-api-uo-stopallscripts) — 僅適用於目前會話的運行。未執行的開啟選項卡不是主動啟動。停止不會刪除原始檔案或斷開與伺服器的連線。
- [UO.StopBoat](ZH-TW-UO-Commands-21#entry-api-uo-stopboat) — StopBoat 使用 Player.Direction（或沒有玩家的北向）呼叫 BoatMovingManager.MoveRequest，速度=0。該請求不會返回船隻的伺服器位置。
- [UO.StopScript](ZH-TW-UO-Commands-21#entry-api-uo-stopscript) — 請求取消一項活動啟動，包括一項已暫停的啟動。當需要完成此運行而不是稍後繼續運行時使用。
- [UO.Str](ZH-TW-API-UO-Str) — 讀取角色目前的力量值（Strength）。
- [UO.Strength](ZH-TW-UO-Commands-21#entry-api-uo-strength) — 讀取角色目前功率（Strength、Str）。
- [UO.SubExists](ZH-TW-UO-Commands-21#entry-api-uo-subexists) — 檢查具有指定名稱的C#委託是否已在目前執行中註冊。這是給定會話的回調函數的註冊表，不會透過反射自動搜尋任意方法；明確載入的檔案輸入也可以透過按鍵存取。

<a name="uo-letter-t"></a>

## T

- [UO.Target](ZH-TW-UO-Commands-21#entry-api-uo-target) — 取消/設定預期目標或發送明確的目標資料包。
- [UO.TargetByResource](ZH-TW-UO-Commands-22#entry-api-uo-targetbyresource) — 在 graphic 搜尋項目，準備給定目標並使用找到的項目。
- [UO.TargetID](ZH-TW-UO-Commands-22#entry-api-uo-targetid) — 讀取目前目標遊標的ID。
- [UO.Targeting](ZH-TW-UO-Commands-22#entry-api-uo-targeting) — 檢查客戶端是否有活動的目標選擇遊標。
- [UO.TargetPresent](ZH-TW-API-UO-TargetPresent) — 檢查客戶端是否有活動的目標選擇遊標。
- [UO.TargetToObject](ZH-TW-API-UO-TargetToObject) — 立即回應已經活動的伺服器目標serial物件。
- [UO.TargetToTile](ZH-TW-API-UO-TargetToTile) — 立即使用圖塊座標回應已活動的伺服器目標。
- [UO.TargetToXYZ](ZH-TW-UO-Commands-22#entry-api-uo-targettoxyz) — 立即使用圖塊座標回應已活動的伺服器目標。
- [UO.Terminate](ZH-TW-UO-Commands-22#entry-api-uo-terminate) — 要求停止指定的、最後啟動的或所有執行項目。
- [UO.TerminateAll](ZH-TW-UO-Commands-22#entry-api-uo-terminateall) — 要求停止工作階段內所有目前的執行項目。
- [UO.TextClear](ZH-TW-UO-Commands-22#entry-api-uo-textclear) — 清除本機文字視窗的緩衝區。
- [UO.TextClose](ZH-TW-UO-Commands-22#entry-api-uo-textclose) — 關閉本機文字窗口，儲存緩衝區。
- [UO.TextOpen](ZH-TW-UO-Commands-22#entry-api-uo-textopen) — 儲存 _textWindowOpen=true 並調用 BadNewbieTextWindowGump.用當前_textWindow顯示。緩衝區沒有被清除；重新開啟會顯示累積的行數。
- [UO.TextPrint](ZH-TW-UO-Commands-22#entry-api-uo-textprint) — 將一行新增至本機文字視窗並將其開啟。
- [UO.TicksAnim](ZH-TW-API-UO-TicksAnim) — 讀取保存的標記TicksAnim。
- [UO.TicksDead](ZH-TW-UO-Commands-22#entry-api-uo-ticksdead) — 第一次讀取或標記注意到的死亡。
- [UO.TicksSkill](ZH-TW-API-UO-TicksSkill) — 讀取保存的標記TicksSkill。
- [UO.TicksSpell](ZH-TW-API-UO-TicksSpell) — 讀取保存的標記TicksSpell。
- [UO.TicksTarget](ZH-TW-UO-Commands-22#entry-api-uo-tickstarget) — 透過 WaitTargetObject/WaitTargetTile 及其呼叫 shell 讀取目標的上次設定時間戳。
- [UO.TicksUse](ZH-TW-API-UO-TicksUse) — 讀取保存的標記TicksUse。
- [UO.Time](ZH-TW-UO-Commands-22#entry-api-uo-time) — 使用數字 HHMMSS 讀取計算機的本地時間。方便選擇允許的操作時間，而不是測量持續時間。
- [UO.Timer](ZH-TW-UO-Commands-22#entry-api-uo-timer) — 讀取目前運轉時的運轉時間（以十分之一秒為單位）。適合您自己的延遲和動作標記。
- [UO.ToggleFly](ZH-TW-UO-Commands-22#entry-api-uo-togglefly) — 請求切換您自己的石像鬼的飛行：從地面到飛行，從飛行到地面。這是一個動作，UO.Flying()只檢查狀態。該命令在需要某種模式的路由之前很有用。
- [UO.Track](ZH-TW-UO-Commands-22#entry-api-uo-track) — 建立或刪除指向座標的局部箭頭。幫助標記返回地點。不觸發追蹤技能，不搜尋生物，也不移動角色。
- [UO.TradeCheck](ZH-TW-UO-Commands-22#entry-api-uo-tradecheck) — 讀取同意標誌；三參數形式也修改自己的複選框。
- [UO.TradeContainer](ZH-TW-UO-Commands-22#entry-api-uo-tradecontainer) — 以十六進位字串形式傳回其交換容器的serial。
- [UO.TradeCount](ZH-TW-UO-Commands-22#entry-api-uo-tradecount) — 傳回開啟的交換視窗的數量。
- [UO.TradeName](ZH-TW-UO-Commands-22#entry-api-uo-tradename) — 透過從零開始的索引從交換視窗傳回合作夥伴的名稱。
- [UO.TradeOpponent](ZH-TW-UO-Commands-22#entry-api-uo-tradeopponent) — 以十六進位字串形式傳回夥伴容器的serial；這不是 ID 角色。

<a name="uo-letter-u"></a>

## U

- [UO.Undress](ZH-TW-UO-Commands-22#entry-api-uo-undress) — 從3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24層移除衣服和盔甲。手、頭髮、鬍鬚、背包、坐騎和銀行不受影響。
- [UO.Unequip](ZH-TW-UO-Commands-22#entry-api-uo-unequip) — 將他的物品從指定層移除到他自己的背包中。
- [UO.UnequipItems](ZH-TW-UO-Commands-22#entry-api-uo-unequipitems) — 將列出的個人物品放入背包中。別人的物品的ID不會從同一層中刪除你的物品。
- [UO.UnsetArm](ZH-TW-UO-Commands-22#entry-api-uo-unsetarm) — 刪除指定武器組的條目而不解除角色的武裝。
- [UO.UnsetCatchBag](ZH-TW-UO-Commands-22#entry-api-uo-unsetcatchbag) — 清理 Grab 的接收容器。
- [UO.UnsetDress](ZH-TW-UO-Commands-22#entry-api-uo-unsetdress) — 刪除一組指定衣服的條目而不刪除該項目。
- [UO.UnsetReceivingContainer](ZH-TW-UO-Commands-22#entry-api-uo-unsetreceivingcontainer) — UnsetReceivingContainer 賦值ReceivingContainer=0。隨後的 Grab 使用了一個沒有明確用途的背包。物品不會轉移。
- [UO.UOAMessage](ZH-TW-UO-Commands-22#entry-api-uo-uoamessage) — 在 ClassicUO 處列印本地訊息，並將 hue 設定為 UO.FontColor。適用於庫存、路線狀態或階段完成情況的腳本通知。
- [UO.UOSay](ZH-TW-UO-Commands-22#entry-api-uo-uosay) — 將角色的正常語音傳送到伺服器：例如，向銀行家發送地址或向寵物發送命令。
- [UO.UOSayColor](ZH-TW-UO-Commands-22#entry-api-uo-uosaycolor) — 將角色的正常語音傳送到伺服器：例如，向銀行家發送地址或向寵物發送命令。
- [UO.UpdateFigure](ZH-TW-UO-Commands-22#entry-api-uo-updatefigure) — 取代現有本地地圖圖形的描述。
- [UO.UpdateObject](ZH-TW-UO-Commands-22#entry-api-uo-updateobject) — 請求更新已載入的物件。
- [UO.UseAbility](ZH-TW-UO-Commands-23#entry-api-uo-useability) — 請求當前武器可用的能力。
- [UO.UseFromGround](ZH-TW-UO-Commands-23#entry-api-uo-usefromground) — 在地面/世界中搜尋給定graphic的物件並立即呼叫其應用程式。通常用於附近的物體，例如打開背包。此運行時的一個重要特點：搜尋是基於FindType，也可以找到具有相同body的mobile；這並不是嚴格意義上的僅項目選擇。對於具有明確半徑和最接近選擇的項目，請使用 UseType(..., ground, ...)。
- [UO.UseItemOnMobile](ZH-TW-UO-Commands-23#entry-api-uo-useitemonmobile) — 準備角色的目標並使用該物品。
- [UO.UseObject](ZH-TW-UO-Commands-23#entry-api-uo-useobject) — 請求serial使用物件。橋接呼叫GameActions.DoubleClick；未搜尋該項目type。
- [UO.UseOtherPaperdollScroll](ZH-TW-UO-Commands-23#entry-api-uo-useotherpaperdollscroll) — 透過橋使用指定的serial。 UseObject，通常會打開角色的紙娃娃。
- [UO.UsePrimaryAbility](ZH-TW-UO-Commands-23#entry-api-uo-useprimaryability) — UsePrimaryAbility透過Invoke傳輸GameActions.UsePrimaryAbility(_world)。未返回驗收簽收；主動能力單獨檢查。
- [UO.UseProxy](ZH-TW-UO-Commands-23#entry-api-uo-useproxy) — 檢查此會話是否配置為透過代理連線。
- [UO.UseRec](ZH-TW-UO-Commands-23#entry-api-uo-userec) — 重複保存的舊命令UO。
- [UO.UserObject](ZH-TW-UO-Commands-23#entry-api-uo-userobject) — 啟用serialOrName到GetObject並呼叫UseObject。字串名稱是物件別名，而不是名稱graphic/type。
- [UO.UserStaticExists](ZH-TW-UO-Commands-23#entry-api-uo-userstaticexists) — 檢查使用者靜態記錄中是否存在ID。
- [UO.UseSecondaryAbility](ZH-TW-UO-Commands-23#entry-api-uo-usesecondaryability) — UseSecondaryAbility透過Invoke傳輸GameActions.UseSecondaryAbility(_world)。未返回驗收簽收；主動能力單獨檢查。
- [UO.UseSelfPaperdollScroll](ZH-TW-UO-Commands-23#entry-api-uo-useselfpaperdollscroll) — 使用當前角色，通常會打開紙娃娃。
- [UO.UseSkill](ZH-TW-UO-Commands-23#entry-api-uo-useskill) — 要求伺服器按名稱使用該技能。僅有一個參數：skillName。 UO.UseSkill("Hiding")試圖隱藏自己的性格。如果技能需要目標，請透過遊戲瞄準器選擇它，或提前使用單獨的命令WaitTargetObject選擇它。
- [UO.UseType](ZH-TW-UO-Commands-23#entry-api-uo-usetype) — 找到所需的graphic/type中的一項並應用它。例如，喝背包中的藥水、打開附近的背包或使用選定容器中的物品。該指令不會搜尋或移動角色。如果某個項目需要範圍，則必須單獨準備目標。
- [UO.UseVirtue](ZH-TW-UO-Commands-23#entry-api-uo-usevirtue) — 名字匹配 ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8。此函數的數字解析使用 int.TryParse，不是 0x 轉換。
- [UO.UseWorldObject](ZH-TW-UO-Commands-23#entry-api-uo-useworldobject) — 啟用serialOrName到GetObject並呼叫UseObject。字串名稱是物件別名，而不是名稱graphic/type。

<a name="uo-letter-v"></a>

## V

- [UO.VendorMenu](ZH-TW-UO-Commands-23#entry-api-uo-vendormenu) — 使用賣家或註冊永久選單掛鉤。
- [UO.Version](ZH-TW-UO-Commands-23#entry-api-uo-version) — 列印產品的名稱和運行時版本。
- [UO.ViewRange](ZH-TW-UO-Commands-23#entry-api-uo-viewrange) — 無參數時讀取；一個參數時修改 — 請求的可視距離.

<a name="uo-letter-w"></a>

## W

- [UO.Wait](ZH-TW-API-UO-Wait) — 將目前腳本暫停指定的毫秒數。在重複狀態檢查之間很有用，可防止腳本連續循環運行。
- [UO.WaitForClientTargetResponse](ZH-TW-UO-Commands-23#entry-api-uo-waitforclienttargetresponse) — 等待本地選擇ClientRequestObjectTarget/ClientRequestTileTarget完成。
- [UO.WaitForTarget](ZH-TW-API-UO-WaitForTarget) — 等待活動目標遊標在超時時間內出現。
- [UO.WaitGump](ZH-TW-API-UO-WaitGump) — 註冊對按鈕的一系列一次性回應。腳本立即繼續運作；沒有視窗不會導致 30 秒延遲。
- [UO.WaitGumpCheck](ZH-TW-UO-Commands-23#entry-api-uo-waitgumpcheck) — 更改目前命令的最多三個複選框字段。
- [UO.WaitGumpEntry](ZH-TW-UO-Commands-23#entry-api-uo-waitgumpentry) — 更改目前命令的最多三個文字輸入欄位。
- [UO.Waiting](ZH-TW-UO-Commands-24#entry-api-uo-waiting) — 檢查準備好的回應是否保留在目標佇列中。
- [UO.WaitingForJournalText](ZH-TW-API-UO-WaitingForJournalText) — 需要附加比較模式和可選技能/項目啟動的文字。
- [UO.WaitingForMenu](ZH-TW-API-UO-WaitingForMenu) — 所需的伺服器選單出現次數是有限的。
- [UO.WaitingMenu](ZH-TW-UO-Commands-24#entry-api-uo-waitingmenu) — 讀取 _world.ServerMenus.Snapshot().Length != 0。
- [UO.WaitJournalLine](ZH-TW-UO-Commands-23#entry-api-uo-waitjournalline) — 等待本地日誌中的合適訊息。
- [UO.WaitJournalLineSystem](ZH-TW-UO-Commands-23#entry-api-uo-waitjournallinesystem) — 等待帶有作者係統名稱的合適訊息。
- [UO.WaitMenu](ZH-TW-UO-Commands-23#entry-api-uo-waitmenu) — 每組標題／項目新增一條單次規則；2／4／6 個參數分別建立 1／2／3 條規則。
- [UO.WaitTarget](ZH-TW-UO-Commands-23#entry-api-uo-waittarget) — 將serial放入下一個目標請求的佇列中，或使用過濾器選擇目標。
- [UO.WaitTargetGround](ZH-TW-UO-Commands-23#entry-api-uo-waittargetground) — 在 graphic/hue 搜尋項目並將其放入下一個目標的隊列中。
- [UO.WaitTargetLast](ZH-TW-UO-Commands-23#entry-api-uo-waittargetlast) — 透過別名 lasttarget 準備對下一個伺服器目標的回應。
- [UO.WaitTargetObject](ZH-TW-UO-Commands-23#entry-api-uo-waittargetobject) — 準備一個或兩個連續的 serial 對伺服器目標的回應。
- [UO.WaitTargetObjectType](ZH-TW-UO-Commands-24#entry-api-uo-waittargetobjecttype) — 準備兩個連續的目標：一個給定的物件和一個在地面上找到的物件。
- [UO.WaitTargetSelf](ZH-TW-UO-Commands-24#entry-api-uo-waittargetself) — 透過別名 self 準備對下一個伺服器目標的回應。
- [UO.WaitTargetTile](ZH-TW-UO-Commands-24#entry-api-uo-waittargettile) — 準備帶有可選圖塊圖形的座標目標。
- [UO.WaitTargetType](ZH-TW-UO-Commands-24#entry-api-uo-waittargettype) — 在 graphic/hue 搜尋項目並將其放入下一個目標的隊列中。
- [UO.WaitTargetXYZ](ZH-TW-UO-Commands-24#entry-api-uo-waittargetxyz) — 為下一個伺服器視線準備一個座標目標graphic=0。
- [UO.WaitTextEntry](ZH-TW-UO-Commands-24#entry-api-uo-waittextentry) — 嘗試將文字寫入目前命令的文字條目。
- [UO.WarMode](ZH-TW-UO-Commands-24#entry-api-uo-warmode) — 讀取或查詢角色的戰鬥模式。
- [UO.WarTargetID](ZH-TW-API-UO-WarTargetID) — 讀取最後攻擊目標的serial。
- [UO.WearItem](ZH-TW-UO-Commands-24#entry-api-uo-wearitem) — 將所選項目裝備到角色的編號圖層。
- [UO.Weight](ZH-TW-UO-Commands-24#entry-api-uo-weight) — 讀取角色的狀態計數器：目前的石頭重量。
- [UO.WorldNum](ZH-TW-UO-Commands-24#entry-api-uo-worldnum) — 從客戶端型號讀取目前卡號。

<a name="uo-letter-x"></a>

## X

- [UO.X](ZH-TW-UO-Commands-24#entry-api-uo-x) — 從客戶端模型讀取 X 座標。

<a name="uo-letter-y"></a>

## Y

- [UO.Y](ZH-TW-UO-Commands-24#entry-api-uo-y) — 從客戶端模型讀取 Y 座標。

<a name="uo-letter-z"></a>

## Z

- [UO.Z](ZH-TW-UO-Commands-24#entry-api-uo-z) — 從客戶端模型讀取 Z 高度。

<!-- GAMEPLAY-API -->

## 執行狀態與遊戲設定

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)
