# UO.MoveXYZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將角色移動到世界上具有單獨水平和垂直容差的點。

## 完整語法

```text
UO.MoveXYZ(x:Any, y:Any, z:Any, accuracyXY:Any, accuracyZ:Any, running:Any) -> Integer
UO.MoveXYZ(x:Any, y:Any, z:Any, accuracyXY:Any, accuracyZ:Any, running:Any, timeout:Any) -> Integer
UO.MoveXYZ(x:Any, y:Any, z:Any, accuracyXY:Any, accuracyZ:Any, running:Any, timeout:Any, maxSteps:Any) -> Integer
UO.MoveXYZ(x:Any, y:Any, z:Any, accuracyXY:Any, accuracyZ:Any, running:Any, timeout:Any, maxSteps:Any, avoidMobiles:Any) -> Integer
UO.MoveXYZ(x:Any, y:Any, z:Any, accuracyXY:Any, accuracyZ:Any, running:Any, timeout:Any, maxSteps:Any, avoidMobiles:Any, openDoors:Any) -> Integer
```

## 參數

- `x` — 必填 Integer：目前地圖上的目的地世界座標 X、0..65535。不是阿甘座標。
- `y` — 必填 Integer：目前地圖上的目的地世界座標 Y、0..65535。
- `z` — 強制 Integer：目標世界高度 -128..127。這是表面高度，而不是樓層數。
- `accuracyXY` — 強制 Integer。單元格中 X 和 Y 的公差：兩個偏差都必須在其範圍內。值限制在 0..20範圍內；0 需要精確的 X/Y。
- `accuracyZ` — 強制 Integer。高度公差：abs（實際Z - 要求Z），受0..255限制。零需要精確的高度；255實際上解除了Z的限制。
- `running` — 強制布爾標誌。 TRUE/1 - 運行請求，FALSE/0 - 步驟。伺服器運動延遲仍然存在；這不是速度倍增器。
- `timeout` — 可選的超時限制（以毫秒為單位）；缺少參數 0 和負值表示不存在此附加限制。路線被接受執行後開始倒數計時；這並不是對整個呼叫的持續時間以及路線準備的硬性限制。
- `maxSteps` — 對觀察到的位置變化而不是網路資料包的可選限制。 0/負數/缺席 - 無此限制。輪詢之間可能有幾個步驟，因此這不是準確的細胞計數器。
- `avoidMobiles` — 可選標誌：TRUE 禁止通過計數字元；FALSE 允許嘗試。如果沒有參數，則使用 moveThroughNPC。伺服器可能仍會拒絕存取。
- `openDoors` — 可選旗幟用於沿途開門。如果沒有參數，則使用 moveOpenDoor； TRUE 不提供上鎖門的通道。

## 傳回值

Integer 1 - 在檢查結束時，角色處於給定容差 X/Y/Z 內，包括在挑戰之前他已經在那裡的時間。 Integer 0 - 座標無效、發射失敗、未到達點或觸發停止條件。這不是步數或serial；如果緊急取消，則程式中止，而不是正常返回0。

這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

## 行為

- 它是如何運作的，步驟 1：檢查座標、配置的連接和耐久性條件。如果角色已經在 accuracyXY 和 accuracyZ 內，則立即返回 1，而不需要新的路線。
- 步驟2：在目前地圖上建立路線，考慮表面高度、障礙物和選定的通行條件。此處的命令內部啟用了 Optimized 模式；不需要將這樣的參數傳遞給MoveXYZ。
- 步驟3：在目前程序中開始沿著路線行走或跑步並等待結果。呼叫後的行在完成後執行；客戶端介面繼續工作。
- 步驟4：如果步驟失敗或出現新的障礙物，客戶端可以從目前位置重新計算路線。嘗試是有限的。當發生逾時或達到目標之外觀察到的運動限制時，運動將停止並顯示 0。
- 步 5：運動結束後對比實際 X/Y/Z 有目的的客戶。同時需要 abs(X-x)<=accuracyXY, abs(Y-y)<=accuracyXY 和 abs(Z-z)<=accuracyZ。例如，為了達到以下目的 1279/540/20 有公差 1 和 2 合身 X=1278..1280, Y=539..541, Z=18..22.
- 最小形式包含六個參數：UO.MoveXYZ(1279,540,20,1,2,TRUE)。其他參數依 timeout、maxSteps、avoidMobiles、openDoors 的順序加入右側。指定openDoors時，也必須轉移先前的部位；不支援逗號之間的空格。
- 與 NewMoveXY 的差異：MoveXYZ 接收目標高度作為第三個參數。 NewMoveXY 有第三個參數 Optimized；你不能在那裡轉移高度。在這個runtime中，MoveXYZ缺少Callback。
- 路線屬於啟動它的程序：其緊急停止會取消剩餘的自動路徑。如果另一個跑步或用戶已經替換了該路線，則取消前所有者不會影響新路線。已發送的步驟不會被撤銷。
- 當路線啟動時，SetBadLocation 和 SetBadObject 用作目前 runtime 禁止的快照。它們在內部重新計算期間被保存。更改或清除清單會影響下一條路線，而不是覆蓋已經在進行中的路線。
- 接受請求後，呼叫將在腳本線程上等待。初步搜尋和重新計算按部分對遊戲流執行：最多 32 節點擴展和每部分約 1 毫秒的軟預算。一次複雜的細胞檢查或讀卡可能會超出這項預算。在各部分之間，客戶端不斷更新；完整搜尋限制仍然是 10000 節點。
- timeout 在請求被接受後進行計數，包括搜尋和重新計算的後續部分。 stopOnStuck 不認為工作搜尋是卡住的字元；規劃完成後，不再考慮位置變化。最終的 1/0 檢查實際座標，而不僅僅是路徑的準備。
- 結果考慮了客戶的本地位置；後續伺服器修正仍然是可能的。從不同的例程運行競爭的運動命令會改變角色的整體路線。
- 設定 moveCheckStamina、moveExitOnDisconnect、moveOpenDoor、moveThroughCorner、moveThroughNPC、moveHeuristicMult、moveTurnCost 和 moveBetweenTwoCorners 會影響效能。明確的avoidMobiles/openDoors會覆寫本次呼叫的對應值。
- 結果0並不能顯示確切的原因。檢查座標、連結、體力和日誌；不要在沒有 WAIT 和嘗試次數限制的情況下無休止地重複動作。
- 實際 bridge 保存請求編號、玩家／Pathfinder／地圖實例及地圖索引。新的請求、情境變更或最終失敗回傳 0；讀取座標及最後 callback 後會再次檢查。Timeout、maxSteps、callback=0 僅停止保存的請求，不取消較新的其他路徑。恢復仍在進行時，暫時 Blocked 仍保有擁有權並繼續等待。沒有 IApiMovementOwnershipBridge 的外部 legacy bridge 保留相容機制。
- 共用 Pathfinder 最多保存 8 筆有方向的 X/Y/Z 邊線暫時排除記錄，期限 2000 毫秒，僅由目前請求遭拒的位移步伐建立。轉向、未知 sequence、重新同步及過期或其他請求不建立記錄。新的外部請求或地圖／玩家情境失效會清除記錄。搜尋依已載入幾何嘗試繞行，並不知道全部伺服器障礙。玩家 X/Y/Z 未前進時，最多進行 8 次內部重算，間隔至少 40 毫秒。找不到完整路徑或耗盡次數就結束路徑。已送步伐處理完後，座標任務結束；mobile Follow 可在等待後重試。

### 內部函數：從呼叫到結果

下面是實際的客戶端鏈。這是內部 C# 功能的描述，而不是附加 BASIC 指令的描述。範例觸發函數（包括 GoToPoint 和 AfterStep）在範例部分中完整聲明。

#### 1. CompactMoveXYZ

使用明確目標 Z 解析 6..10 參數。內含Optimized；此形式沒有字串 callback。

將準備好的值傳送到 MoveToCanonical。這是一個內部 C# 方法；它的名稱不能被稱為 UO 指令。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactMoveXYZ`.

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

### 相鄰單元處於同一高度

```vb
# 相鄰單元處於同一高度
#
# 將角色移動到世界上具有單獨水平和垂直容差的點。
#
# Integer 1 - 檢查結束時字元在指定的容差 X/Y/Z 內，包括當
# 在打電話之前就已經在那裡了。 Integer 0 - 座標無效、發射失敗、未到達點
# 或觸發停止條件。這不是步數或serial；緊急取消時
# 過程被中止，而不是正常返回 0。

SUB Main()
    # x/y/z - 目標點。 accuracyXY=0 和 accuracyZ=0 需要精確的位置。
    # running=FALSE - 步行。如果相鄰表面具有不同的高度，則結果可能是 0。

    VAR ok = UO.MoveXYZ(UO.GetX() + 1, UO.GetY(), UO.GetZ(), 0, 0, FALSE)
    UO.Print(STR(ok))
END SUB
```

**參數與執行說明:**

- x/y/z - 目標點。 accuracyXY=0 和 accuracyZ=0 需要精確的位置。
- running=FALSE - 步行。如果相鄰表面具有不同的高度，則結果可能是 0。

### 接近所需高度的點並檢查結果

```vb
# 接近所需高度的點並檢查結果
#
# 將角色移動到世界上具有單獨水平和垂直容差的點。
#
# Integer 1 - 檢查結束時字元在指定的容差 X/Y/Z 內，包括當
# 在打電話之前就已經在那裡了。 Integer 0 - 座標無效、發射失敗、未到達點
# 或觸發停止條件。這不是步數或serial；緊急取消時
# 過程被中止，而不是正常返回 0。

SUB Main()
    # 準備：角色必須在遊戲中，並且該點必須存在於當前地圖上。
    # 1279/540/20 - 訓練座標：將其替換為您可到達的點，包括真實海拔
    # 表面。
    # 1。 destinationX=1279 — 第一個參數，目標的世界座標 X。
    # 2。 destinationY=540 — 第二個參數，目標的世界座標 Y。
    # 3。 destinationZ=20 - 第三個參數，高度。隊伍必須找到通道或樓梯；
    # 值 20 本身不會傳送到樓層。
    # 4。 accuracyXY=1 讓您沿著每一水平線在一個儲存格內完成
    # 座標。對角相鄰的單元格也適用。
    # 5。 accuracyZ=2 允許高度從 18 到 22（含）。在另一層匹配 X/Y
    # 還不足以成功。
    # 6。 running=TRUE 請求正在執行。對於步行，將 TRUE 替換為 FALSE。
    # 7。 timeout=8000 將啟動路線後的等待時間限制為八秒。之後
    # 在此期間，當運動仍在進行時，命令會停止運動並返回 0。
    # 8。 maxSteps=100 限制注意到的部位變化的數量。這不是一個確切的數字
    # 單元格通過：輪詢之間可以執行多個步驟。
    # 9。 avoidMobiles=TRUE 禁止透過計算路線時考慮的字元。
    # 10。 openDoors=TRUE 允許沿途嘗試打開門。鎖著的門或限制
    # 該標誌不會繞過伺服器。
    # 通話結束後，reached 收到 Integer、1 或 0。 IF reached = 1 執行分支
    # 成功; ELSE 處理無法到達目標的情況，而無需無休止地重複命令。
    # 最後一行列印目前的X/Y/Z以供檢查。如果程序緊急停止
    # 其他行（包括此輸出）不會被執行。

    VAR destinationX = 1279
    VAR destinationY = 540
    VAR destinationZ = 20
    VAR accuracyXY = 1
    VAR accuracyZ = 2
    VAR running = TRUE
    VAR timeout = 8000
    VAR maxSteps = 100
    VAR avoidMobiles = TRUE
    VAR openDoors = TRUE
    VAR reached = UO.MoveXYZ(destinationX, destinationY, destinationZ, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors)
    IF reached = 1 THEN
        UO.Print('Destination reached')
    ELSE
        UO.Print('Destination not reached; check the path and limits')
    END IF
    UO.Print('Position: ' + STR(UO.GetX()) + ',' + STR(UO.GetY()) + ',' + STR(UO.GetZ()))
END SUB
```

**參數與執行說明:**

- 準備：角色必須在遊戲中，並且該點必須存在於當前地圖上。 1279/540/20 - 訓練座標：將它們替換為您可訪問的點，包括表面的實際高度。
- 1。 destinationX=1279 — 第一個參數，目標的世界座標 X。
- 2。 destinationY=540 — 第二個參數，目標的世界座標 Y。
- 3。 destinationZ=20 - 第三個參數，高度。隊伍必須找到通道或樓梯；值 20 本身不會轉移到樓層。
- 4。 accuracyXY=1 可讓您在沿著每個水平座標的一個儲存格內完成。對角相鄰的單元格也適用。
- 5。 accuracyZ=2 允許高度從 18 到 22（含）。在另一層進行 X/Y 配對不足以獲得成功。
- 6。 running=TRUE 請求正在執行。對於步行，將 TRUE 替換為 FALSE。
- 7。 timeout=8000 將啟動路線後的等待時間限制為八秒。此後，當運動仍在進行時，命令會停止運動並返回 0。
- 8。 maxSteps=100 限制注意到的部位變化的數量。這並不是經過的確切的方格數；而是經過的方格數。民意調查之間可能會發生多個步驟。
- 9。 avoidMobiles=TRUE 禁止透過計算路線時考慮的字元。
- 10。 openDoors=TRUE 允許沿途嘗試打開門。此標誌不會繞過上鎖的門或伺服器限制。
- 通話結束後，reached 收到 Integer、1 或 0。 IF reached = 1 執行成功分支； ELSE 無需無休止地重複命令即可處理目標失敗。
- 最後一行列印目前的X/Y/Z以供檢查。如果過程中止，則不再執行任何行（包括此輸出）。

### 限制運作並禁止開門

```vb
# 限制運作並禁止開門
#
# 將角色移動到世界上具有單獨水平和垂直容差的點。
#
# Integer 1 - 檢查結束時字元在指定的容差 X/Y/Z 內，包括當
# 在打電話之前就已經在那裡了。 Integer 0 - 座標無效、發射失敗、未到達點
# 或觸發停止條件。這不是步數或serial；緊急取消時
# 過程被中止，而不是正常返回 0。

SUB Main()
    # x/y/z=1445/1690/0; accuracyXY=1, accuracyZ=3; running=TRUE.
    # timeout=5000、maxSteps=60 觀察到的位移、avoidMobiles=TRUE 和 openDoors=FALSE。

    VAR ok = UO.MoveXYZ(1445, 1690, 0, 1, 3, TRUE, 5000, 60, TRUE, FALSE)
    UO.Print('Result: ' + STR(ok))
END SUB
```

**參數與執行說明:**

- x/y/z=1445/1690/0; accuracyXY=1, accuracyZ=3; running=TRUE.
- timeout=5000、maxSteps=60 觀察到的位移、avoidMobiles=TRUE 和 openDoors=FALSE。

### 腳本內有註解的現成函數

```vb
# GoToPoint是我們的輔助函數，不是單獨的指令API。
# 將整個範例複製到一個 .sc 檔案中並執行 Main。
# 取代角色目前地圖上的可用座標。
#
# x、y - 目的地世界座標。
# z - 表面高度，而不是樓層數。
# accuracyXY 是單元中 X 和 Y 的允許偏差。
# accuracyZ－允許高度偏差。
# running - TRUE：運行；FALSE：步行。
# 返回：Integer 1 = TRUE - 目標已實現，0 = FALSE - 未實現。
# 緊急停止會中止該過程而不是返回 0。
FUNCTION GoToPoint(x, y, z, accuracyXY, accuracyZ, running)
    # 此特定範例的附加限制。
    # timeout - 接受路由後等待的毫秒數。
    VAR timeout = 8000
    # maxSteps — 觀察到的位置變化的限制，而不是資料包。
    VAR maxSteps = 100
    # TRUE - 不透過計數字元鋪平道路。
    VAR avoidMobiles = TRUE
    # TRUE - 允許沿途嘗試打開門。
    VAR openDoors = TRUE

    # 在MoveXYZ內部，客戶端計算並執行路線。
    # 新的障礙可能會導致有限的重新計票。
    # 該呼叫等待運動結束，然後檢查 X/Y 和 Z。
    VAR reached = UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors)

    # 我們將結果傳回給呼叫過程 Main。
    RETURN reached
END FUNCTION

SUB Main()
    # 目標X=1279，Y=540，Z=20；替換為你的觀點。
    # 公差：1保持架按X/Y，2單元按Z；TRUE - 運行。
    VAR reached = GoToPoint(1279, 540, 20, 1, 2, TRUE)

    # 只有成功後才能繼續對目標進行操作。
    # = TRUE 相當於 = 1; = FALSE 相當於 = 0。
    IF reached = TRUE THEN
        UO.Print('Destination reached')
    ELSE
        # 我們不循環重複：我們檢查路徑和限制。
        UO.Print('Destination not reached')
    END IF
END SUB
```

**參數與執行說明:**

- 帶#的行是Basic註解：複製時儲存，不執行。此範例包含兩個必要部分：函數 GoToPoint 和運行過程 Main。
- GoToPoint 的所有六個參數均未經修改地傳遞給 MoveXYZ。函數內部指定了四個附加參數：8000 ms、100 觀察到的位置變化、繞過角色和開啟閘。
- 為了目的 1279/540/20 有公差 1/2 合身 X=1278..1280, Y=539..541, Z=18..22。外部不同高度的點 18..22 不被視為已實現。
- 這是真實命令的包裝，而不是腳本中尋路的第二次實現。它不會呼叫額外的 GetPathArray，也不會觸發無休止的重試。如果未實現，則呼叫過程接收 0 並選擇自己的進一步操作。

## 標準移動速度

每步最短間隔：步行角色走路 400 毫秒、跑步 200 毫秒；騎乘時走路 200 毫秒、跑步 100 毫秒。

這是客戶端的標準限制，不是自動偵測到的伺服器設定。伺服器速度模式和飛行另行處理。腳本計時器可以減慢移動，但不能低於這些限制。

單步、路線、Follow、滑鼠／鍵盤和地圖共用角色的移動佇列。更換路線、轉向或收到伺服器位置修正，都不會清除上次步行請求後剩餘的等待時間。畫面延遲後不會加速補送步數。等待確認、障礙物和連線不良可能使移動變慢。

---

[ru](API-UO-MoveXYZ) · [en](API-UO-MoveXYZ-en) · [uk](API-UO-MoveXYZ-uk) · [de](API-UO-MoveXYZ-de) · [fr](API-UO-MoveXYZ-fr) · [it](API-UO-MoveXYZ-it) · [es](API-UO-MoveXYZ-es) · [zh-tw](API-UO-MoveXYZ-zh-tw) · [ja](API-UO-MoveXYZ-ja) · [ko](API-UO-MoveXYZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
