[Українська](Runtime-API-12-Movement-Commands) · [Русский](RU-Runtime-API-12-Movement-Commands) · [English](EN-Runtime-API-12-Movement-Commands) · [Deutsch](DE-Runtime-API-12-Movement-Commands) · [Français](FR-Runtime-API-12-Movement-Commands) · [Italiano](IT-Runtime-API-12-Movement-Commands) · [Español](ES-Runtime-API-12-Movement-Commands) · [繁體中文](ZH-TW-Runtime-API-12-Movement-Commands) · [日本語](JA-Runtime-API-12-Movement-Commands) · [한국어](KO-Runtime-API-12-Movement-Commands)

# 運行時 API — 移動指令

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-addstep"></a>
### [UO.AddStep](ZH-TW-UO-Topic-movement#uo-addstep)

[運動](ZH-TW-UO-Topic-movement)

將傳遞的值新增至目前執行階段的同名相容性清單。元素透過 | 序列化；這是對本地列表的更改，而不是獨立的遊戲動作。

<a id="api-uo-cancelmove"></a>
### [UO.CancelMove](ZH-TW-UO-Topic-movement#uo-cancelmove)

[運動](ZH-TW-UO-Topic-movement)

防止透過腳本管理器進一步移動。 CancelMove 呼叫與MoveOff 相同的路徑。对于后续的移动命令，可以通过MoveOn()恢复分辨率。

<a id="api-uo-fixwalk"></a>
### [UO.FixWalk](ZH-TW-UO-Topic-movement#uo-fixwalk)

[運動](ZH-TW-UO-Topic-movement)

用於修復另一個本機客戶端的過時命令。在 ClassicUO 中，它僅列印一條訊息，表明不需要此類補丁。不改變動作、言語或容器。

<a id="api-uo-getdirection"></a>
### [UO.GetDirection](ZH-TW-UO-Topic-movement#uo-getdirection)

[運動](ZH-TW-UO-Topic-movement)

傳回具有 ObjID 的行動裝置所面向的方向 (0–7)。

<a id="api-uo-getnextstepz"></a>
### [UO.GetNextStepZ](ZH-TW-UO-Topic-world-geometry#uo-getnextstepz)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

從 CurrZ 開始，計算世界 WorldNum 中從 (CurrX, CurrY) 方向 (DestX, DestY) 下一步的預期 Z 水平。

<a id="api-uo-getwalkmounttimer"></a>
### [UO.GetWalkMountTimer](ZH-TW-UO-Topic-movement#uo-getwalkmounttimer)

[運動](ZH-TW-UO-Topic-movement)

返回角色安裝並行走時使用的當前行走延遲（以毫秒為單位）。

<a id="api-uo-getwalkunmounttimer"></a>
### [UO.GetWalkUnmountTimer](ZH-TW-UO-Topic-movement#uo-getwalkunmounttimer)

[運動](ZH-TW-UO-Topic-movement)

返回角色行走時使用的當前行走延遲（以毫秒為單位）。

<a id="api-uo-laststepquseddoor"></a>
### [UO.LastStepQUsedDoor](ZH-TW-UO-Topic-movement#uo-laststepquseddoor)

[運動](ZH-TW-UO-Topic-movement)

When `moveOpenDoor` is enabled, `StepQ` now probes the actual ClassicUO door in the step direction and updates this state automatically before queuing the step. If no represented door is found, the normal OpenDoor fallback is still attempted but the automatic recognized-door flag remains `0`.

<a id="api-uo-massmove"></a>
### [UO.MassMove](ZH-TW-UO-Topic-items#uo-massmove)

[物品](ZH-TW-UO-Topic-items)

允許您用許多相同類型的參考項目複製一個參考項目的移動。

<a id="api-uo-masspricemove"></a>
### [UO.MassPriceMove](ZH-TW-UO-Topic-shops-vendors#uo-masspricemove)

[商店和供應商](ZH-TW-UO-Topic-shops-vendors)

對於在物品放入供應商袋時就設定了物品價格的分片（例如 AoP、Wolfpack），您可以使用 MassPriceMove 指令為大量相同物品設定價格。

<a id="api-uo-move"></a>
### [UO.Move](ZH-TW-UO-Topic-movement#uo-move)

[運動](ZH-TW-UO-Topic-movement)

通过IsMoving返回当前移动状态：1 - 角色正在移动，0 - 不移动。不接受座標並且不開始路徑搜尋。如果結果非零，則更新TicksAnim。若要移動到某個點，請使用 MoveXY、NewMoveXY 或 MoveXYZ。

<a id="api-uo-movebetweentwocorners"></a>
### [UO.moveBetweenTwoCorners](ZH-TW-UO-Topic-movement-Part-2#uo-movebetweentwocorners)

[運動](ZH-TW-UO-Topic-movement)

The getter returns the current flag; the setter stores true/false. The Pathfinder applies it separately from moveThroughCorner when both orthogonal side cells of a diagonal are blocked.

<a id="api-uo-moveboat"></a>
### [UO.MoveBoat](ZH-TW-UO-Topic-boats#uo-moveboat)

[船](ZH-TW-UO-Topic-boats)

透過HS批量控制（與官方客戶端中滑鼠控制的機制相同；0xBF批量、0x33子指令）來控制角色駕駛的船。

<a id="api-uo-moveexitondisconnect"></a>
### [UO.moveExitOnDisconnect](ZH-TW-UO-Topic-movement-Part-2#uo-moveexitondisconnect)

[運動](ZH-TW-UO-Topic-movement)

The getter returns the current bool state; the setter normalizes to 0/1. When true, the wrapper and Pathfinder abort on disconnect. When false, out-of-game processing pauses without clearing the route, allowing later continuation after reconnection if the surrounding caller remains active.

<a id="api-uo-moveheuristicmult"></a>
### [UO.moveHeuristicMult](ZH-TW-UO-Topic-movement-Part-2#uo-moveheuristicmult)

[運動](ZH-TW-UO-Topic-movement)

The getter returns the configured non-negative weight; the setter clamps negative input to 0. MoveTo applies max(1,value). Optimized=true uses that weight in the A* remaining-distance cost; Optimized=false forces an effective value of 1 for that request.

<a id="api-uo-moveitem"></a>
### [UO.MoveItem](ZH-TW-UO-Topic-items-Part-2#uo-moveitem)

[物品](ZH-TW-UO-Topic-items)

將物品移動到指定的容器或地面。

<a id="api-uo-moveitems"></a>
### [UO.MoveItems](ZH-TW-UO-Topic-items-Part-2#uo-moveitems)

[物品](ZH-TW-UO-Topic-items)

將指定類型和顏色的所有項目從來源容器移至目標容器。

<a id="api-uo-moveoff"></a>
### [UO.MoveOff](ZH-TW-UO-Topic-movement#uo-moveoff)

[運動](ZH-TW-UO-Topic-movement)

防止透過腳本管理器進一步移動。 CancelMove 呼叫與MoveOff 相同的路徑。对于后续的移动命令，可以通过MoveOn()恢复分辨率。

<a id="api-uo-moveon"></a>
### [UO.MoveOn](ZH-TW-UO-Topic-movement#uo-moveon)

[運動](ZH-TW-UO-Topic-movement)

允許透過客戶端腳本管理器進行移動。不設定路線，也不將角色傳送到某個點。

<a id="api-uo-moverstop"></a>
### [UO.MoverStop](ZH-TW-UO-Topic-movement#uo-moverstop)

[運動](ZH-TW-UO-Topic-movement)

停止目前客戶端通過StopMoving的尋路/移動。沒有設定新目標。

<a id="api-uo-moveturncost"></a>
### [UO.moveTurnCost](ZH-TW-UO-Topic-movement-Part-2#uo-moveturncost)

[運動](ZH-TW-UO-Topic-movement)

The getter returns the stored non-negative cost; the setter clamps negative input to 0. Scripted A* adds this cost whenever a candidate route changes direction after the first step, preferring straighter routes as the value grows.

<a id="api-uo-movexy"></a>
### [UO.MoveXY](ZH-TW-UO-Topic-movement#uo-movexy)

[運動](ZH-TW-UO-Topic-movement)

使用當前高度和精確度公差將角色移動到 Xdst、Ydst。僅當達到最終公差時才返回1，否則返回0。優化包括檢查路線的接下來的四個單元格；如果沒有它，則會檢查最近的一個。預先計算的 A* 用於在障礙物發生變化時重新安排。精確度僅限於0–20 個單元格，運行將轉換為布林值。這是與手動滑鼠爬行滑桿不同的機制。

<a id="api-uo-movexyz"></a>
### [UO.MoveXYZ](ZH-TW-UO-Topic-movement#uo-movexyz)

[運動](ZH-TW-UO-Topic-movement)

移動到 3D 點 x,y,z。 accuracyXY — 水平公差（0–20），accuracyZ — 垂直公差（0–255），running — 運行模式。僅當達到兩個公差時才返回 1。在擴展形式中，超時以毫秒為單位指定，maxSteps限制步數； 0表示沒有附加限制。省略的avoidMobiles/openDoors是從運行時繼承的。

<a id="api-uo-pmove"></a>
### [UO.PMove](ZH-TW-UO-Topic-movement-Part-2#uo-pmove)

[運動](ZH-TW-UO-Topic-movement)

傳統順序移動到 x,y：選擇方向，踏出一步並等待 75 毫秒，重複直到到達點或 30 秒。不使用完整的 A*。三參數形式接受 z，但目前實作不使用它。要考慮高度和障礙物，請使用 MoveXYZ。

<a id="api-uo-predicteddirection"></a>
### [UO.PredictedDirection](ZH-TW-UO-Topic-movement-Part-2#uo-predicteddirection)

[運動](ZH-TW-UO-Topic-movement)

根據目前運動路徑返回角色的預測方向。

<a id="api-uo-removeearrings"></a>
### [UO.RemoveEarrings](ZH-TW-UO-Topic-character-Part-4#uo-removeearrings)

[人物](ZH-TW-UO-Topic-character)

取下耳環

<a id="api-uo-removefigure"></a>
### [UO.RemoveFigure](ZH-TW-UO-Topic-client-ui#uo-removefigure)

[Client UI](ZH-TW-UO-Topic-client-ui)

Removes the corresponding client-side overlay from `WorldMapGump` and from C# runtime figure state.

<a id="api-uo-removefromparty"></a>
### [UO.RemoveFromParty](ZH-TW-UO-Topic-party#uo-removefromparty)

[隊伍](ZH-TW-UO-Topic-party)

發送請求以從群組（方）中排除指定的行動裝置。

<a id="api-uo-removehat"></a>
### [UO.RemoveHat](ZH-TW-UO-Topic-character-Part-4#uo-removehat)

[人物](ZH-TW-UO-Topic-character)

通过 Unequip 从帽子层移除物品。結果取決於專案的可用性和操作的伺服器權限。

<a id="api-uo-removeneckless"></a>
### [UO.RemoveNeckless](ZH-TW-UO-Topic-character-Part-4#uo-removeneckless)

[人物](ZH-TW-UO-Topic-character)

取下項鍊

<a id="api-uo-removering"></a>
### [UO.RemoveRing](ZH-TW-UO-Topic-character-Part-4#uo-removering)

[人物](ZH-TW-UO-Topic-character)

透過 Unequip 從 Ring 層移除物品。

<a id="api-uo-removeuserstatic"></a>
### [UO.RemoveUserStatic](ZH-TW-UO-Topic-world-geometry-Part-2#uo-removeuserstatic)

[世界與幾何](ZH-TW-UO-Topic-world-geometry)

根據 ID 從本機地圖資料中刪除自訂靜態物件。

<a id="api-uo-specmove"></a>
### [UO.Specmove](ZH-TW-UO-Topic-combat#uo-specmove)

[戰鬥](ZH-TW-UO-Topic-combat)

發送一步：方向由AND7歸一化，可選運行啟用運行。這並不是建立一條到達座標的路線。

<a id="api-uo-step"></a>
### [UO.Step](ZH-TW-UO-Topic-movement-Part-2#uo-step)

[運動](ZH-TW-UO-Topic-movement)

Queues the movement request and waits for the ACK/DENY associated with that exact sequence, returning the runtime movement result code.

<a id="api-uo-stepq"></a>
### [UO.StepQ](ZH-TW-UO-Topic-movement-Part-2#uo-stepq)

[運動](ZH-TW-UO-Topic-movement)

Queues one movement request through PlayerMobile.Walker and returns the real walk sequence/request identifier without waiting for acknowledgement.

<a id="api-uo-stopboat"></a>
### [UO.StopBoat](ZH-TW-UO-Topic-boats#uo-stopboat)

[船](ZH-TW-UO-Topic-boats)

停止角色駕駛的船。
