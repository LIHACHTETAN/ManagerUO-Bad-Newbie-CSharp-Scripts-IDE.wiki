# UO.MoveXY

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

使用五個必需參數將字元移到 X/Y 並等待結果。

## 完整語法

```text
UO.MoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any) -> Any
```

## 參數

- `Xdst` — 目的地世界座標 X、0..65535。這不是 serial 也不是阿甘內的位置。
- `x` — 目的地世界座標 X、0..65535。這不是 serial 也不是阿甘內的位置。
- `Ydst` — 目的地世界座標 Y、0..65535。
- `y` — 目的地世界座標 Y、0..65535。
- `Optimized` — TRUE - 搜尋和檢查前進路徑的正常模式；FALSE - 減少啟發式和最近步驟檢查。 FALSE 不會停用避障功能。
- `Accuracy` — 單元格中 X 和 Y 的公差：兩個偏差都必須在其範圍內。值限制在 0..20範圍內；0 需要精確的 X/Y。
- `Running` — TRUE/1 - 運行請求，FALSE/0 - 步驟。伺服器運動延遲仍然存在；這不是速度倍增器。

## 傳回值

Integer 1 - 在檢查結束時，角色處於給定容差 X/Y/Z 內，包括在挑戰之前他已經在那裡的時間。 Integer 0 - 座標無效、發射失敗、未到達點或觸發停止條件。這不是步數或serial；如果緊急取消，則程式中止，而不是正常返回0。

這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

## 行為

- 完整的路線 A* 在第一步之前構建，在客戶端更新之間的一小部分中構建。當Optimized=TRUE時，檢查路徑的以下4單元；在 FALSE - 最近的步驟。這是對已經計算出的路徑的檢查，而不是整個路線的距離，也不是移動滑鼠時的繞行滑塊。
- DenyWalk 伺服器故障或新障礙物在完成步驟佇列後請求從目前位置重新計算。重複次數和重新計算的頻率受到限制；缺少路徑可以用0結束運動。
- 路線屬於啟動它的程序：其緊急停止會取消剩餘的自動路徑。如果另一個跑步或用戶已經替換了該路線，則取消前所有者不會影響新路線。已發送的步驟不會被撤銷。
- 當路線啟動時，SetBadLocation 和 SetBadObject 用作目前 runtime 禁止的快照。它們在內部重新計算期間被保存。更改或清除清單會影響下一條路線，而不是覆蓋已經在進行中的路線。
- 接受請求後，呼叫將在腳本線程上等待。初步搜尋和重新計算按部分對遊戲流執行：最多 32 節點擴展和每部分約 1 毫秒的軟預算。一次複雜的細胞檢查或讀卡可能會超出這項預算。在各部分之間，客戶端不斷更新；完整搜尋限制仍然是 10000 節點。
- timeout 在請求被接受後進行計數，包括搜尋和重新計算的後續部分。 stopOnStuck 不認為工作搜尋是卡住的字元；規劃完成後，不再考慮位置變化。最終的 1/0 檢查實際座標，而不僅僅是路徑的準備。
- 結果考慮了客戶的本地位置；後續伺服器修正仍然是可能的。從不同的例程運行競爭的運動命令會改變角色的整體路線。
- 設定 moveCheckStamina、moveExitOnDisconnect、moveOpenDoor、moveThroughCorner、moveThroughNPC、moveHeuristicMult、moveTurnCost 和 moveBetweenTwoCorners 會影響效能。明確的avoidMobiles/openDoors會覆寫本次呼叫的對應值。
- 結果0並不能顯示確切的原因。檢查座標、連結、體力和日誌；不要在沒有 WAIT 和嘗試次數限制的情況下無休止地重複動作。
- 呼叫時取目標Z，容差Z=255。如需其他限制，請使用 NewMoveXY；選擇高度 - MoveXYZ。
- 實際 bridge 保存請求編號、玩家／Pathfinder／地圖實例及地圖索引。新的請求、情境變更或最終失敗回傳 0；讀取座標及最後 callback 後會再次檢查。Timeout、maxSteps、callback=0 僅停止保存的請求，不取消較新的其他路徑。恢復仍在進行時，暫時 Blocked 仍保有擁有權並繼續等待。沒有 IApiMovementOwnershipBridge 的外部 legacy bridge 保留相容機制。
- 共用 Pathfinder 最多保存 8 筆有方向的 X/Y/Z 邊線暫時排除記錄，期限 2000 毫秒，僅由目前請求遭拒的位移步伐建立。轉向、未知 sequence、重新同步及過期或其他請求不建立記錄。新的外部請求或地圖／玩家情境失效會清除記錄。搜尋依已載入幾何嘗試繞行，並不知道全部伺服器障礙。玩家 X/Y/Z 未前進時，最多進行 8 次內部重算，間隔至少 40 毫秒。找不到完整路徑或耗盡次數就結束路徑。已送步伐處理完後，座標任務結束；mobile Follow 可在等待後重試。

### 內部函數：從呼叫到結果

下面是實際的客戶端鏈。這是內部 C# 功能的描述，而不是附加 BASIC 指令的描述。範例觸發函數（包括 GoToPoint 和 AfterStep）在範例部分中完整聲明。

#### 1. ExecuteClientApiCompatibility

分支 MoveXY 解析五個參數 X/Y/Optimized/Accuracy/Running;局部功能 MoveTo 將他們發送到 MoveToCanonical 從目前 Z 和 accuracyZ=255.

將準備好的值傳送到 MoveToCanonical。這是一個內部 C# 方法；它的名稱不能被稱為 UO 指令。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. MoveToCanonical

MoveTo 接受後，MoveToCanonical 讀取 LastMovementRequestId。IsMovementRequestCurrent 檢查編號與保存情境；恢復中及 Completed 有效，最終 Blocked／Cancelled／Invalidated 無效。StopMovementRequest 在 StopAutoWalkIfRequestGeneration 前檢查編號／情境。已到達的目標不建立新請求。

實際 bridge 保存請求編號、玩家／Pathfinder／地圖實例及地圖索引。新的請求、情境變更或最終失敗回傳 0；讀取座標及最後 callback 後會再次檢查。Timeout、maxSteps、callback=0 僅停止保存的請求，不取消較新的其他路徑。恢復仍在進行時，暫時 Blocked 仍保有擁有權並繼續等待。沒有 IApiMovementOwnershipBridge 的外部 legacy bridge 保留相容機制。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `MoveToCanonical`.

#### 3. MoveTo

透過 Invoke 將參數從腳本線程傳遞到遊戲線程。建立快照SetBadLocation/SetBadObject，呼叫Pathfinder.WalkTo並記住路由產生以供所有者取消。

如果 WalkTo 接受路由，則傳回 1，否則回傳 0。這是一個中間結果：團隊本身仍在等待完成並檢查目標。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `MoveTo`.

#### 4. WalkTo

接受目標、容差、走路/跑步、門/角落/角色規則、成本和禁令。拒絕性格缺失、麻痺、體力不足。停止之前的路線，清除搜索，選擇起點，儲存參數。

來自腳本、介面、追蹤者和伺服器請求的呼叫包括 incremental：BeginPathSearch 準備搜索，AdvancePathSearch 執行第一部分。 true 可能表示已接受的待定檢索；僅在完整行程後才開始運動。保留舊同步模式C#，以相容於原生PluginHost。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `WalkTo`.

#### 5. ResetSearchNodes

沒有爭論。重置已使用的節點、開啟/關閉狀態索引、優先權佇列、空閒槽和路徑長度。

沒有回傳值。已經分配的節點物件被重複使用；這減少了記憶體重新分配，但不會改變吞吐量。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `ResetSearchNodes`.

#### 6. SetSearchStart

沒有爭論。取得 GetEndPosition - 已排隊的步驟之後的位置和目前方向。

儲存出發X/Y/Z/方向和地圖。重新計算ProcessAutoWalk時，首先等待佇列空閒；如果起始位置或地圖在部分之間發生變化，則搜尋會從目前點重新開始。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `SetSearchStart`.

#### 7. FindPath

接受 maxNodes。同步相容包裝器：呼叫 BeginPathSearch，然後呼叫 AdvancePathSearch，直到完成。基本客戶端呼叫透過 ProcessAutoWalk 使用區塊，並且不呼叫此包裝器。

true - 完整路徑已建置； false - 在限制範圍內未找到路徑。這種 C# 模式可以在一次呼叫中佔用整個搜索，並為現有的原生插件合約保存。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `FindPath`.

#### 8. BeginPathSearch

接受通用maxNodes。清除結果標誌，建立X/Y/Z/方向的起始節點，設定分數並儲存目前搜尋位置。

無回傳值：狀態變成pending。如果起始點已在 X/Y/Z 容差範圍內，則立即儲存單點路徑和成功狀態。此處不發送任何運動資料包。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `BeginPathSearch`.

#### 9. AdvancePathSearch

無參數：繼續儲存的搜尋。將節點的最大32擴展到OpenNodes/FindCheapestNode。大約 1 毫秒後，它在擴展之間返回，留下佇列、父節點和當前節點以進行下一次更新。

當檢索目標時，它會恢復沿著 Parent 的完整路徑，包括起點，並標記成功。當佇列或總限制耗盡時，就標誌著失敗。離開 pending 直到完成。時間預算很軟：目前的幾何擴展和讀取首先結束。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `AdvancePathSearch`.

#### 10. OpenNodes

接受目前的 PathNode。透過 CanWalk 嘗試八個方向。如果檢查改變方向而不是請求的方向，則不會添加這樣的鄰居。

對於有效鄰居，呼叫AddNodeToList；true 表示至少有一個新增沒有報告溢位。這並不是實現最終目標的標誌。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `OpenNodes`.

#### 11. CanWalk

透過連結接受方向和 X/Y/Z。 GetNewXY 選擇相鄰單元格； CalculateNewZ 檢查高度和物體，然後考慮對角線角度規則。

返回 bool 通暢並且可以更改方向/座標。因此，OpenNodes和ValidatePathLookahead不僅要檢查true，還要檢查是否與所需的方向和點重合。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CanWalk`.

#### 12. GetNewXY

透過引用接受數位方向、X 和 Y。根據方向表，新增一個儲存格的偏移量。

更改X/Y；不向伺服器發送任何內容，也不檢查高度或障礙物。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `GetNewXY`.

#### 13. CalculateNewZ

透過參考和方向接受目的地 X/Y、來源 Z。考慮到所應用的細胞禁令和角色模式：正常、死亡/GM、飛行或海馬。 CalculateMinMaxZ 計算升力邊界，CreateItemList 收集表面和障礙物。

檢查允許間隙和表面，如果成功，寫入適當的 Z 並返回 true。 false表示不允許本地通行；伺服器可能有額外的規則。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CalculateNewZ`.

#### 14. CalculateMinMaxZ

取得參考高度範圍、座標/高度、方向和運動模式。基於初始單元、表面和橋，它闡明了台階的下邊界和上邊界。

傳回計算出的上限並更新參數 minZ/maxZ；如果沒有源幾何體，則傳回 0。這是輔助幾何計算，而不是樓層數或現成的運動指令。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CalculateMinMaxZ`.

#### 15. CreateItemList

取得可重複使用清單PathObject、儲存格和移動模式。收集地面、靜態和裝載的物品/角色，包括高度和通道、表面、橋樑和對角線旗。

false — 來源儲存格不是從地圖中取得的；true－採集完成，單獨檢查清單內容。過濾器取決於字元標誌、tiledata、通道設定和門開口；函數不會載入整個未知的伺服器世界。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CreateItemList`.

#### 16. NodeKey

接收X/Y/Z和方向。為字典和集合產生狀態鍵。

若轉盤價格非零，則轉盤方向；否則鍵中的方向為 0。這樣，具有不同未來旋轉懲罰的相同座標就不會被錯誤地組合。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `NodeKey`.

#### 17. MovementCost

取得父節點、新的步進方向和邊類型。對於腳本，直接步長是 10，對角線步長是 14。如果方向改變，則加入moveTurnCost，限制在WalkTo到100000內。

返回一邊的成本。這些是內部重量單位，而不是毫秒，不是已經採取的步數，也不是跑步速度。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `MovementCost`.

#### 18. GetGoalDistCost

獲得候選點。 dx=max(0,abs(goalX-X)-accuracy), dy=max(0,abs(goalY-Y)-accuracy）。對於腳本 h=(10*max(dx,dy)+4*min(dx,dy))*multiplier/100 具有整數除法和上限。

當Optimized=TRUE時，取moveHeuristicMult（預設93，最小1）；與FALSE一起使用的是1。選擇目標和通過性時會檢查高度，而不是添加到此啟發式中。如果該數值高於 100，則不再保證最佳成本。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `GetGoalDistCost`.

#### 19. AddNodeToList

取得清單類型、方向、X/Y/Z、父級和邊緣類型。關閉狀態不會重新新增。對於開放狀態，留下成本較低的g；對於新的，分配或重複使用一個插槽。關閉時，將資料傳輸到穩定的關閉節點。

儲存Parent和f=g+h，將優先權加入佇列。如果空間不足，則傳回索引 -1。字典/集取代了 10000 單元格上的線性搜尋。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `AddNodeToList`.

#### 20. FindCheapestNode

從佇列中檢索最小優先權，在槽被貶值或重複使用後跳過陳舊的條目。檢查目前狀態索引。

關閉節點；現在才標誌著目標的實現。傳回封閉節點或 -1 的索引。在鄰居中找到目標不足以選擇最佳路線。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `FindCheapestNode`.

#### 21. ValidatePathLookahead

接受路徑索引和預測位置 X/Y/Z。在 Optimized=TRUE 處檢查下列儲存格中的 4，在 FALSE 處檢查一個儲存格，依序呼叫 CanWalk。

true－所有檢查方向及 X/Y/Z與計畫一致；false - 需要重新計算。這是測試已建置路徑的一部分，而不是限制整個目標的範圍。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `ValidatePathLookahead`.

#### 22. NotifyWalkDenied

在清除佇列前接收保存的 StepInfo。僅目前請求且玩家／地圖相同的遭拒位移步伐，會將有方向的 XYZ 邊線加入最多 8 筆的清單，保存 2000 毫秒。AutoWalking 時設定 _replanRequested；搜尋和送步稍後執行。

```csharp
if (AutoWalking)
    _replanRequested = true;
```

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `NotifyWalkDenied`.

#### 23. RebuildPathFromCurrentPosition

玩家不存在或 X/Y/Z 未前進而已嘗試 8 次時拒絕。保留目標與規則，重設搜尋、更新起點、增加計數，下一次重算至少等 40 毫秒。true 表示接受分批搜尋，並不代表完整路徑；false 表示拒絕重建或同步搜尋失敗。

true 表示接受分批搜尋，並不代表完整路徑；false 表示拒絕重建或同步搜尋失敗。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `RebuildPathFromCurrentPosition`.

#### 24. ProcessAutoWalk

檢查角色的存在、連接/耐力、起點和地圖的相關性；重新計算時，等待隊列末尾和cooldown。執行不完整搜尋的一部分。在路徑準備好之前，不會發送任何步驟。然後它遵循限制 Walker，將索引與 GetEndPosition 對齊並調用 ValidatePathLookahead。

當 openDoors 試圖透過 TryOpenDoor 打開隔壁的門時，Player.Walk 也會這樣做。局部步驟失敗請求重新計算。該過程由客戶端在更新期間調用；它不會引發發送資料包的無限循環。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `ProcessAutoWalk`.

#### 25. StopAutoWalk

停止自動路徑和不完整搜索，更改生成，清除參數、禁止和重新計算標誌。後續更新無法恢復已取消的搜尋。

不調用已傳送到伺服器的步驟。因此，停止請求並不等於立即回滾部位。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `StopAutoWalk`.

#### 26. StopAutoWalkIfGeneration

取得儲存的路由代號。

僅當世代匹配時才停止路徑。取消舊腳本並不會取消其他所有者的新路線。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `StopAutoWalkIfGeneration`.

#### 27. IsMovementRequestCurrent

MoveTo 接受後，MoveToCanonical 讀取 LastMovementRequestId。IsMovementRequestCurrent 檢查編號與保存情境；恢復中及 Completed 有效，最終 Blocked／Cancelled／Invalidated 無效。StopMovementRequest 在 StopAutoWalkIfRequestGeneration 前檢查編號／情境。已到達的目標不建立新請求。

實際 bridge 保存請求編號、玩家／Pathfinder／地圖實例及地圖索引。新的請求、情境變更或最終失敗回傳 0；讀取座標及最後 callback 後會再次檢查。Timeout、maxSteps、callback=0 僅停止保存的請求，不取消較新的其他路徑。恢復仍在進行時，暫時 Blocked 仍保有擁有權並繼續等待。沒有 IApiMovementOwnershipBridge 的外部 legacy bridge 保留相容機制。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `IsMovementRequestCurrent`.

#### 28. StopMovementRequest

MoveTo 接受後，MoveToCanonical 讀取 LastMovementRequestId。IsMovementRequestCurrent 檢查編號與保存情境；恢復中及 Completed 有效，最終 Blocked／Cancelled／Invalidated 無效。StopMovementRequest 在 StopAutoWalkIfRequestGeneration 前檢查編號／情境。已到達的目標不建立新請求。

實際 bridge 保存請求編號、玩家／Pathfinder／地圖實例及地圖索引。新的請求、情境變更或最終失敗回傳 0；讀取座標及最後 callback 後會再次檢查。Timeout、maxSteps、callback=0 僅停止保存的請求，不取消較新的其他路徑。恢復仍在進行時，暫時 Blocked 仍保有擁有權並繼續等待。沒有 IApiMovementOwnershipBridge 的外部 legacy bridge 保留相容機制。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `StopMovementRequest`.

這裡的最佳化有特定的意義：優先權佇列、狀態索引、節點重用、檢查附近的單元、有限的重新計算。它們不會提高伺服器允許的速度。用於手動滑鼠移動的遍歷滑桿是一種不同的機制； Optimized 和 moveHeuristicMult 不會取代這些滑桿。


## 範例

### 步行的精確點

```vb
# 步行的精確點
#
# 使用五個必需參數將字元移到 X/Y 並等待結果。
#
# Integer 1 - 檢查結束時字元在指定的容差 X/Y/Z 內，包括當
# 在打電話之前就已經在那裡了。 Integer 0 - 座標無效、發射失敗、未到達點
# 或觸發停止條件。這不是步數或serial；緊急取消時
# 過程被中止，而不是正常返回 0。

SUB Main()
    # Xdst - 東邊兩個單元；Ydst 不變。
    # Optimized=TRUE，Accuracy=0，Running=FALSE。呼叫完成後傳回結果。

    VAR ok = UO.MoveXY(UO.GetX() + 2, UO.GetY(), TRUE, 0, FALSE)
    UO.Print(STR(ok))
END SUB
```

**參數與執行說明:**

- Xdst - 東邊兩個單元；Ydst 不變。
- Optimized=TRUE，Accuracy=0，Running=FALSE。呼叫完成後傳回結果。

### 接近物體

```vb
# 接近物體
#
# 使用五個必需參數將字元移到 X/Y 並等待結果。
#
# Integer 1 - 檢查結束時字元在指定的容差 X/Y/Z 內，包括當
# 在打電話之前就已經在那裡了。 Integer 0 - 座標無效、發射失敗、未到達點
# 或觸發停止條件。這不是步數或serial；緊急取消時
# 過程被中止，而不是正常返回 0。

SUB Main()
    # Xdst/Ydst 是從所選對象讀取的；它必須是世界的物體，而不是內部的物體
    # 容器。
    # Accuracy=1 允許你站在附近；Running=TRUE。高度不限於此挑戰。

    IF UO.Exists('lasttarget') THEN
        VAR ok = UO.MoveXY(UO.GetX('lasttarget'), UO.GetY('lasttarget'), TRUE, 1, TRUE)
        UO.Print('Approach result: ' + STR(ok))
    END IF
END SUB
```

**參數與執行說明:**

- Xdst/Ydst 是從所選對象讀取的；它必須是世界的一個對象，而不是容器內的對象。
- Accuracy=1 允許你站在附近；Running=TRUE。高度不限於此挑戰。

### 臨時設定最低耐力

```vb
# 臨時設定最低耐力
#
# 使用五個必需參數將字元移到 X/Y 並等待結果。
#
# Integer 1 - 檢查結束時字元在指定的容差 X/Y/Z 內，包括當
# 在打電話之前就已經在那裡了。 Integer 0 - 座標無效、發射失敗、未到達點
# 或觸發停止條件。這不是步數或serial；緊急取消時
# 過程被中止，而不是正常返回 0。

SUB Main()
    # 將目標 1445/1690 替換為您自己的目標。耐力閾值是由單獨的設定設定的，而不是第六個設定
    # 參數MoveXY。
    # 正常返回後，又恢復原來的值。如果發生緊急中斷
    # 不執行更多行。

    VAR previous = UO.moveCheckStamina()
    UO.moveCheckStamina(15)
    VAR ok = UO.MoveXY(1445, 1690, TRUE, 0, FALSE)
    UO.moveCheckStamina(previous)
    UO.Print(STR(ok))
END SUB
```

**參數與執行說明:**

- 將目標 1445/1690 替換為您自己的目標。耐久性閾值是透過單獨設定來設定的，而不是第六個參數MoveXY。
- 正常返回後，又恢復原來的值。如果發生中止，則不再執行任何行。

## 標準移動速度

每步最短間隔：步行角色走路 400 毫秒、跑步 200 毫秒；騎乘時走路 200 毫秒、跑步 100 毫秒。

這是客戶端的標準限制，不是自動偵測到的伺服器設定。伺服器速度模式和飛行另行處理。腳本計時器可以減慢移動，但不能低於這些限制。

單步、路線、Follow、滑鼠／鍵盤和地圖共用角色的移動佇列。更換路線、轉向或收到伺服器位置修正，都不會清除上次步行請求後剩餘的等待時間。畫面延遲後不會加速補送步數。等待確認、障礙物和連線不良可能使移動變慢。

---

[ru](API-UO-MoveXY) · [en](API-UO-MoveXY-en) · [uk](API-UO-MoveXY-uk) · [de](API-UO-MoveXY-de) · [fr](API-UO-MoveXY-fr) · [it](API-UO-MoveXY-it) · [es](API-UO-MoveXY-es) · [zh-tw](API-UO-MoveXY-zh-tw) · [ja](API-UO-MoveXY-ja) · [ko](API-UO-MoveXY-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
