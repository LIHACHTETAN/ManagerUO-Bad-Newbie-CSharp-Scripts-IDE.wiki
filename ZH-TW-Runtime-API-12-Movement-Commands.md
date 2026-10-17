[Українська](Runtime-API-12-Movement-Commands) · [Русский](RU-Runtime-API-12-Movement-Commands) · [English](EN-Runtime-API-12-Movement-Commands) · [Deutsch](DE-Runtime-API-12-Movement-Commands) · [Français](FR-Runtime-API-12-Movement-Commands) · [Italiano](IT-Runtime-API-12-Movement-Commands) · [Español](ES-Runtime-API-12-Movement-Commands) · [繁體中文](ZH-TW-Runtime-API-12-Movement-Commands) · [日本語](JA-Runtime-API-12-Movement-Commands) · [한국어](KO-Runtime-API-12-Movement-Commands)

# 運行時 API — 移動指令

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-addstep"></a>
### [UO.AddStep](ZH-TW-UO-Topic-movement#uo-addstep)

[運動](ZH-TW-UO-Topic-movement)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-cancelmove"></a>
### [UO.CancelMove](ZH-TW-UO-Topic-movement#uo-cancelmove)

[運動](ZH-TW-UO-Topic-movement)

禁止腳本透過 MoveOff 進一步移動。


<a id="api-uo-fixwalk"></a>
### [UO.FixWalk](ZH-TW-UO-Topic-movement#uo-fixwalk)

[運動](ZH-TW-UO-Topic-movement)

列印通知，表示 ClassicUO 不需要舊版機用戶端補丁 FixWalk。


<a id="api-uo-getdirection"></a>
### [UO.GetDirection](ZH-TW-UO-Topic-movement#uo-getdirection)

[運動](ZH-TW-UO-Topic-movement)

從客戶端模型讀取字元方向。


<a id="api-uo-getnextstepz"></a>
### [UO.GetNextStepZ](ZH-TW-UO-Topic-world-geometry#uo-getnextstepz)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

計算指定方向下一步的估計高度。


<a id="api-uo-getwalkmounttimer"></a>
### [UO.GetWalkMountTimer](ZH-TW-UO-Topic-movement#uo-getwalkmounttimer)

[運動](ZH-TW-UO-Topic-movement)

顯示配置的騎馬一步的間隔（以毫秒為單位）。對於在暫時放慢速度之前檢查模式、估計時間和保存設定很有用。


<a id="api-uo-getwalkunmounttimer"></a>
### [UO.GetWalkUnmountTimer](ZH-TW-UO-Topic-movement#uo-getwalkunmounttimer)

[運動](ZH-TW-UO-Topic-movement)

顯示配置的一步步行間隔（以毫秒為單位）。對於在暫時放慢速度之前檢查模式、估計時間和保存設定很有用。


<a id="api-uo-laststepquseddoor"></a>
### [UO.LastStepQUsedDoor](ZH-TW-UO-Topic-movement#uo-laststepquseddoor)

[運動](ZH-TW-UO-Topic-movement)

讀取或手動更改最後一個 StepQ 指令的開門嘗試標誌。


<a id="api-uo-massmove"></a>
### [UO.MassMove](ZH-TW-UO-Topic-items#uo-massmove)

[物品](ZH-TW-UO-Topic-items)

啟用所選類型的項目的一次性批次傳輸。啟動MassMove後，用滑鼠拖曳一個適當的項目：來源容器由此確定。來自同一來源的此類其他項目將自動跟隨。第三個參數是TYPE/Graphic，而不是專案的ID。所有表格均包含等待首次人工轉帳；明確的目的地指定了它將前往的地方。


<a id="api-uo-masspricemove"></a>
### [UO.MassPriceMove](ZH-TW-UO-Topic-shops-vendors#uo-masspricemove)

[商店和供應商](ZH-TW-UO-Topic-shops-vendors)

允許批量轉移一個 TYPE 的商品，並在供應商的庫存中自動定價。來源由第一次手動傳輸決定。每個堆疊都被完全轉移並被視為一個項目；在提出價格請求後，客戶做出回應，然後才繼續排隊。


<a id="api-uo-move"></a>
### [UO.Move](ZH-TW-UO-Topic-movement#uo-move)

[運動](ZH-TW-UO-Topic-movement)

讀取是否有尚未完成的自動路線或角色步驟。


<a id="api-uo-movebetweentwocorners"></a>
### [UO.moveBetweenTwoCorners](ZH-TW-UO-Topic-movement-Part-2#uo-movebetweentwocorners)

[運動](ZH-TW-UO-Topic-movement)

兩側方塊被遮蔽的對角線解析度。


<a id="api-uo-moveboat"></a>
### [UO.MoveBoat](ZH-TW-UO-Topic-boats#uo-moveboat)

[船](ZH-TW-UO-Topic-boats)

詢問船的方向和速度。


<a id="api-uo-moveexitondisconnect"></a>
### [UO.moveExitOnDisconnect](ZH-TW-UO-Topic-movement-Part-2#uo-moveexitondisconnect)

[運動](ZH-TW-UO-Topic-movement)

連線中斷時停止/拒絕移動。


<a id="api-uo-moveheuristicmult"></a>
### [UO.moveHeuristicMult](ZH-TW-UO-Topic-movement-Part-2#uo-moveheuristicmult)

[運動](ZH-TW-UO-Topic-movement)

探路者啟發式乘數以百分比表示。


<a id="api-uo-moveitem"></a>
### [UO.MoveItem](ZH-TW-UO-Topic-items-Part-2#uo-moveitem)

[物品](ZH-TW-UO-Topic-items)

透過serial運送一件特定的物品/堆疊：捕獲並丟進容器或地面上。


<a id="api-uo-moveitems"></a>
### [UO.MoveItems](ZH-TW-UO-Topic-items-Part-2#uo-moveitems)

[物品](ZH-TW-UO-Topic-items)

將所有合適的物品直接從一個容器轉移到另一個容器或轉移到地面。透過graphic和hue選擇項目；每個堆疊都被完全傳輸。這是攜帶東西，而不是角色行走或MassMove的交互激活。


<a id="api-uo-moveoff"></a>
### [UO.MoveOff](ZH-TW-UO-Topic-movement#uo-moveoff)

[運動](ZH-TW-UO-Topic-movement)

停用相容的 PMove 關鍵步驟。


<a id="api-uo-moveon"></a>
### [UO.MoveOn](ZH-TW-UO-Topic-movement#uo-moveon)

[運動](ZH-TW-UO-Topic-movement)

啟用相容的 PMove 關鍵步驟。


<a id="api-uo-moverstop"></a>
### [UO.MoverStop](ZH-TW-UO-Topic-movement#uo-moverstop)

[運動](ZH-TW-UO-Topic-movement)

停止探路者的自動路線。


<a id="api-uo-moveturncost"></a>
### [UO.moveTurnCost](ZH-TW-UO-Topic-movement-Part-2#uo-moveturncost)

[運動](ZH-TW-UO-Topic-movement)

尋找路徑時改變方向的額外成本。


<a id="api-uo-movexy"></a>
### [UO.MoveXY](ZH-TW-UO-Topic-movement#uo-movexy)

[運動](ZH-TW-UO-Topic-movement)

使用五個必需參數將字元移到 X/Y 並等待結果。


<a id="api-uo-movexyz"></a>
### [UO.MoveXYZ](ZH-TW-UO-Topic-movement#uo-movexyz)

[運動](ZH-TW-UO-Topic-movement)

將角色移動到世界上具有單獨水平和垂直容差的點。


<a id="api-uo-pmove"></a>
### [UO.PMove](ZH-TW-UO-Topic-movement-Part-2#uo-pmove)

[運動](ZH-TW-UO-Topic-movement)

透過單獨的關鍵步驟相容於 X/Y 移動命令，限制為 30 秒。


<a id="api-uo-predicteddirection"></a>
### [UO.PredictedDirection](ZH-TW-UO-Topic-movement-Part-2#uo-predicteddirection)

[運動](ZH-TW-UO-Topic-movement)

在角色已排隊的步驟之後讀取預測方向側。


<a id="api-uo-removeearrings"></a>
### [UO.RemoveEarrings](ZH-TW-UO-Topic-character-Part-4#uo-removeearrings)

[人物](ZH-TW-UO-Topic-character)

請求從 Ear 層移除一個項目。


<a id="api-uo-removefigure"></a>
### [UO.RemoveFigure](ZH-TW-UO-Topic-client-ui#uo-removefigure)

[Client UI](ZH-TW-UO-Topic-client-ui)

按其刪除本機地圖圖形 ID.


<a id="api-uo-removefromparty"></a>
### [UO.RemoveFromParty](ZH-TW-UO-Topic-party#uo-removefromparty)

[隊伍](ZH-TW-UO-Topic-party)

請求透過serial刪除群組成員。


<a id="api-uo-removehat"></a>
### [UO.RemoveHat](ZH-TW-UO-Topic-character-Part-4#uo-removehat)

[人物](ZH-TW-UO-Topic-character)

請求從 Hat 層移除項目。


<a id="api-uo-removeneckless"></a>
### [UO.RemoveNeckless](ZH-TW-UO-Topic-character-Part-4#uo-removeneckless)

[人物](ZH-TW-UO-Topic-character)

請求從 Neck 層移除一個項目。


<a id="api-uo-removering"></a>
### [UO.RemoveRing](ZH-TW-UO-Topic-character-Part-4#uo-removering)

[人物](ZH-TW-UO-Topic-character)

請求從 Ring 層移除一個項目。


<a id="api-uo-removeuserstatic"></a>
### [UO.RemoveUserStatic](ZH-TW-UO-Topic-world-geometry-Part-2#uo-removeuserstatic)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

刪除ID處的用戶靜態記錄。


<a id="api-uo-specmove"></a>
### [UO.Specmove](ZH-TW-UO-Topic-combat#uo-specmove)

[戰鬥](ZH-TW-UO-Topic-combat)

直接向網橋發送一步請求。


<a id="api-uo-step"></a>
### [UO.Step](ZH-TW-UO-Topic-movement-Part-2#uo-step)

[運動](ZH-TW-UO-Topic-movement)

請求單步/旋轉，如果發送了一步，則等待伺服器確認。


<a id="api-uo-stepq"></a>
### [UO.StepQ](ZH-TW-UO-Topic-movement-Part-2#uo-stepq)

[運動](ZH-TW-UO-Topic-movement)

請求通過隊列一步；附加表格可以等待隊列空閒並確認。


<a id="api-uo-stopboat"></a>
### [UO.StopBoat](ZH-TW-UO-Topic-boats#uo-stopboat)

[船](ZH-TW-UO-Topic-boats)

要求船停止行駛。

[UO.LimitMove](ZH-TW-API-UO-LimitMove) — 移動距離上限. UO.LimitMove 控制目的地距離：預設 2000，0 無限制。沒有隱藏的 4096 步／節點或 10000 節點上限。工作分批執行並可停止。GetPathArray 會套用 moveThroughNPC 的體力門檻與 moveOpenDoor。
