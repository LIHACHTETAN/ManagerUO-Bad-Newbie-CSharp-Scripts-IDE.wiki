# UO.Follow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

啟用載入角色/NPC 的背景追蹤或移動到點 X、Y、Z。駕駛時，客戶端檢查傳輸的停車條件；腳本在呼叫後立即繼續執行。

## 完整語法

```text
UO.Follow() -> Integer
UO.Follow(target:Any) -> Integer
UO.Follow(target:Any, distance:Any) -> Integer
UO.Follow(target:Any, distance:Any, running:Any) -> Integer
UO.Follow(target:Any, distance:Any, running:Any, stopConditions:Any) -> Integer
UO.Follow(x:Any, y:Any, z:Any, distance:Any, running:Any) -> Integer
UO.Follow(x:Any, y:Any, z:Any, distance:Any, running:Any, stopConditions:Any) -> Integer
```

## 參數

- `target` — Serial 字元/NPC：Integer、hex/十進位字串、lasttarget 或先前透過 AddObject 儲存的名稱。這些不是 graphic/type 也不是座標。你無法跟隨自己或物體。 0 停止跟隨。如果沒有參數，Follow()也會停止它；景象沒有出現。
- `distance` — 單元格中 X/Y 的容差：最大|dx|和|dy|。對於字元Integer 1..18，預設1；Z 與 16 的差異是可以接受的。對於點 Integer 0..18，參數是必需的： 0 需要精確的 X/Y，2 允許在兩個單元格內停止；Z 應完全匹配。無效值不會取代先前的行為。
- `running` — Boolean相容值：true/1-跑步，false/0-步行；預設true。伺服器速度限制、耐力、癱瘓和障礙仍然存在。該標誌不會加快伺服器步驟。
- `stopConditions` — 可選的停止條件數組：第四個參數代表字符，第六個參數代表座標。每個元素都是恰好包含三個值的陣列[field，comparison，threshold]。 field 和 comparison - 線路，threshold - Integer/Decimal; true/false (1/0) 適用於標誌。 ANY 條件的觸發由 Follow (OR) 終止。空數組不新增條件。元素數量不受固定3/5/10項限制，但受記憶體限制；大型列表會分塊檢查。下面列出了允許的欄位和單位；在取代先前的 Follow 之前，未知欄位、運算子或無效陣列形式會導致錯誤。
- `x` — 僅附有 5/6 參數的表單：目前地圖上的整數世界座標、0..65535 以及載入的地圖邊界內。這些不是視窗座標/gump，也不是serial。沒有轉帳到另一張卡。
- `y` — 僅附有 5/6 參數的表單：目前地圖上的整數世界座標、0..65535 以及載入的地圖邊界內。這些不是視窗座標/gump，也不是serial。沒有轉帳到另一張卡。
- `z` — 僅具有 5/6 參數的形式：整數世界高度 -128..127。完成時需要此高度，因此請指定所需地板的可用表面 Z。沒有單獨的值“任何 Z”或自動高度選擇。

## 傳回值

Integer 1 (true) — 以下模式已被客戶端接受，或停止要求已完成；Integer 0 (false) - 沒有載入適當的角色，玩家不可用/死亡，目標在視線之外，距離不正確，或客戶端不支援團隊。這不是到達的結果，不是serial，也不是步數。允許 IF result = 1 和 IF result = true。類型錯誤/未知的物件名稱可能會導致腳本錯誤。對於座標，0 也表示無效的 X/Y/Z 或公差。 1表示只接受後台任務；抵達和未來入住尚未確定。

## 行為

- 每個客戶端只有一種 Follow 模式：字元或座標。成功的呼叫會再次取代目標和參數。挑戰不成功並不會取消先前的目標。要關注某個角色，他必須已位於 ClientViewRange 內的載入清單 Mobiles 中；座標點可能比視圖更遠。
- 當到達角色附近的 distance 時，行走會停止，但該模式保持啟用狀態，並在目標移開時恢復移動。在座標點附近，如果滿足公差 X/Y 和精確公差 Z，則任務完全完成。此命令在啟動時不會報告路由的保證可達性。
- Follow()、Follow(0)、MoverStop()、手動滑鼠/箭頭移動、新腳本路線或標準客戶端跟隨將停止此模式。 TerminateAll/Terminate("all")也阻止了他。取消仍在運行的擁有者腳本會停止它 Follow。
- 當地圖或角色發生變化、玩家死亡或連線中斷時，兩種模式都會結束。當目標從記憶/視圖中消失時，跟隨角色也會停止。稍後出現目標不會自動觸發該模式：需要新的 Follow。
- 關閉 IDE 不會停止該模式。運行腳本正常完成後，Follow 將啟用。腳本暫停本身並不是該客戶端模式的暫停；而是暫停。暫停前，需要停止運動時，使用Follow(0)。
- Pathfinder 在遊戲執行緒分批搜尋路徑；尚未完成的搜尋不會重新啟動。一般 mobile 路徑更新至少間隔 500 毫秒。遭拒或路徑結束而未接近目標後，前三次重試各等待 1000 毫秒，之後為 2000、4000，最多 5000 毫秒。玩家或目標的 X/Y/Z 變更會重設失敗計數；目標移動可將等待縮短至 500 毫秒。有效 mobile 目標沒有總重試次數上限：模式可能持續啟用卻沒有移動，請使用 elapsed 或明確停止。座標任務在路徑最終失敗後結束。
- Follow 不會發起對失蹤目標的搜索，不會自行傳送或打開門。已傳送到伺服器的步驟可能會在停止命令後結束。在沒有 Basic IDE 的 Classic 選項中，腳本指令不可用。
- 距離/時間字段： distance — 到儲存格中目標的目前距離 max(abs(dx),abs(dy)); height - 絕對差異 Z 以世界單位表示； elapsed - 接受此訊息後的毫秒數 Follow. distance > 12 進一步移動時停止 12 細胞, elapsed >= 30000 - 後 30 秒 重複成功 Follow 再次開始計數。
- 你的角色狀態：self.hp / self.mana / self.stam - 目前值；self.hppercent / self.manapercent / self.stampercent - 0..100 相對於對應最大值的百分比。未知最大值（<=0）表示未知值：此特性的條件不起作用，且不接收虛構的0。
- 你的角色的邏輯欄位：self.poisoned（中毒），self.paralyzed（癱瘓），self.hidden（隱藏）。值 1/0。例如，self.paralyzed = true 麻痺時停止跟隨。
- 目標欄位：target.dead - 死mobile，target.hidden - 隱藏，target.visible - 對客戶端可見（不是CheckLOS），target.hp / target.hppercent - 載入HP/興趣。如果 HP max 未知，則不會觸發 HP 條件。伺服器可以傳送別人角色的相對比例HP，所以hppercent對她來說比較方便。
- 額外的球門區域： target.notoriety - 地位 0..7 (0 未知， 1 Innocent, 2 Ally, 3 Gray, 4 Criminal, 5 Enemy, 6 Murderer, 7 Invulnerable); target.body - 數字 graphic 屍體。這不是 type 衣服。例如 target.notoriety <> 2 失去地位後終止支持 Ally.
- 運算子："="、"<>"、"<"、"<="、">"、">="。等式是精確的；對於利息，您通常需要 <= 或 >= 的門檻。這些欄位不區分大小寫。條件是數據，不能由 BASIC 行執行：不會呼叫 field 中的任意指令或函數名稱。
- 呼叫時會捕獲條件的副本，包括數字閾值。更改來源數組/變數不會更新模式；使用新數組重複 Follow。當條件不再滿足時，取消的模式本身就不會恢復。
- 在移動期間和角色已經站在目標附近時都會檢查條件。在一個遊戲幀中檢查最多 64 元素的常規列表，下一次檢查不早於 250 毫秒之後。較大的清單每幀包含 64 元素，然後暫停 250 毫秒。 elapsed 欄位可能會晚於檢查/幀持續時間的閾值停止：它不是準確的計時器。
- 在完成整個清單的第一次檢查之前，不會開始新的路線。如果條件已經滿足，Follow 將為接受的請求傳回 1，然後停止更新，不再執行第一步。先前運動的步驟資料包可能已經發送。
- 新條件不會停用強制停止原因：目標/玩家/卡片/連線遺失、玩家死亡、擁有者取消、Terminate all 和手動/其他移動。腳本程式碼不在遊戲執行緒上執行；僅檢查列出的本地值。
- 坐標形式： Follow(x,y,z,distance,running） 和 Follow(x,y,z,distance,running,stopConditions）。前五個參數是必需的。 Follow(x,y,z) 不是座標的簡寫符號：三個參數仍然意味著 target,distance,running.
- 在座標模式下，條件中的distance表示沿著X/Y到該點的剩餘距離，height為其與其Z的絕對差；elapsed 和所有 self.* 照常工作。 target.* 欄位無效：該點沒有 HP、正文或狀態。嘗試傳遞它們會導致腳本錯誤，直到替換舊模式。
- 在第一條路線之前、計算期間以及角色移動時都會檢查條件。觸發任何條件都會刪除任務並取消屬於它的路徑。大型清單的頻率和處理與追蹤字元相同；已傳送至伺服器的步驟可能會完成。
- 當到達該點或搜尋和移動失敗/未到達該點就結束時，座標任務結束。不會觸發無法到達的點的無限重試。遇到障礙時 Pathfinder 的通常內部重新計算被保留。完成後，離開該位置不會恢復任務。
- 如果 Pathfinder 已經發送了最後的步驟並完成了路徑，但這些步驟仍在執行/等待確認，則任務繼續檢查條件。發送步驟的佇列本身不會被刪除：它必須由正常的伺服器移動和確認機制來處理。
- 此清單可以透過 List.Add 組裝成 DO...LOOP 或 FOR，然後作為適當形式的最後一個參數傳遞給 checks.ToArray() 一次。無需在每次迭代中再次呼叫 Follow：這會取代模式並重置 elapsed。行數不限於少量，但支援的field的集合僅限於上面列出的欄位。
- 對於您自己的計算和 AND/OR 組合，請使用常用的 BASIC 循環：LOOP UNTIL（條件 1）OrElse（條件 2），以及同時執行 - AndAlso 和括號。 LOOP 僅終止循環，因此在明確呼叫 UO.Follow(0) 後，最好在 Finally 上。此循環及其檢查在腳本執行時存在；即使在腳本正常完成後，客戶端本身也會檢查 stopConditions 陣列。
- 玩家的 X/Y/Z 在 2000 毫秒內未變更時，mobile Follow 可向未移動的目標重新請求路徑。僅在下一次嘗試到期、沒有搜尋進行、Player.Steps 和 Walker 佇列都處理完畢，且步伐時序允許時檢查。慢速移動與待確認步伐仍受到尊重；已送出的步伐不會刪除。座標 Follow 不啟動此外層無限重試，路徑恢復由有上限的 Pathfinder 處理。
- 共用 Pathfinder 最多保存 8 筆有方向的 X/Y/Z 邊線暫時排除記錄，期限 2000 毫秒，僅由目前請求遭拒的位移步伐建立。轉向、未知 sequence、重新同步及過期或其他請求不建立記錄。新的外部請求或地圖／玩家情境失效會清除記錄。搜尋依已載入幾何嘗試繞行，並不知道全部伺服器障礙。玩家 X/Y/Z 未前進時，最多進行 8 次內部重算，間隔至少 40 毫秒。找不到完整路徑或耗盡次數就結束路徑。已送步伐處理完後，座標任務結束；mobile Follow 可在等待後重試。
- 控制器比較自己所擁有的移動請求編號，而不僅是 AutoWalking；路徑自然結束不視為其他命令。StopOwnedPath 將保存的編號傳給 StopAutoWalkIfRequestGeneration。新的外部請求會結束舊 Follow；停止舊請求不會取消較新的其他路徑。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. InjectionApiUO

构造函数注册了 UO.Follow 的七种形式：0..4 参数表示字符/停止点，5/6 表示点。在 4/6 形式中，檢查一系列條件。

透過IApiFollowBridge / IApiConditionalFollowBridge / IApiCoordinateFollowBridge向客戶端發送請求並返回Integer 1 / 0。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `InjectionApiUO`.

#### 2. Follow

在遊戲執行緒上，它檢查 Basic 的可用性並啟動控制器。

接受新目標後禁用先前的預設跟隨。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Follow`.

#### 3. Start

檢查目標和距離，記住卡片、玩家和所有者。

驗證成功後才替換之前的模式。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `Start`.

#### 4. Update

Pathfinder 在遊戲執行緒分批搜尋路徑；尚未完成的搜尋不會重新啟動。一般 mobile 路徑更新至少間隔 500 毫秒。遭拒或路徑結束而未接近目標後，前三次重試各等待 1000 毫秒，之後為 2000、4000，最多 5000 毫秒。玩家或目標的 X/Y/Z 變更會重設失敗計數；目標移動可將等待縮短至 500 毫秒。有效 mobile 目標沒有總重試次數上限：模式可能持續啟用卻沒有移動，請使用 elapsed 或明確停止。座標任務在路徑最終失敗後結束。

玩家的 X/Y/Z 在 2000 毫秒內未變更時，mobile Follow 可向未移動的目標重新請求路徑。僅在下一次嘗試到期、沒有搜尋進行、Player.Steps 和 Walker 佇列都處理完畢，且步伐時序允許時檢查。慢速移動與待確認步伐仍受到尊重；已送出的步伐不會刪除。座標 Follow 不啟動此外層無限重試，路徑恢復由有上限的 Pathfinder 處理。

在目标附近，它会停止路径并等待下一个动作，从而维持该模式。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `Update`.

#### 5. Stop

召喚 StopOwnedPath 並淨化目標/所有者。

控制器比較自己所擁有的移動請求編號，而不僅是 AutoWalking；路徑自然結束不視為其他命令。StopOwnedPath 將保存的編號傳給 StopAutoWalkIfRequestGeneration。新的外部請求會結束舊 Follow；停止舊請求不會取消較新的其他路徑。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `Stop`.

#### 6. Parse

在腳本執行緒上，它檢查字串陣列、欄位名稱、運算符和數字閾值。

創造不可改變的條件；該錯誤不會取代先前的模式。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/FollowStopCondition.cs`; функция `Parse`.

#### 7. CheckStopConditions

在計劃運動之前，它每幀檢查不超過 64 的條件；完整通過後，等待 250 毫秒。

第一場比賽叫 Stop；大型清單不會完全在一幀中處理。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `CheckStopConditions`.

#### 8. StartAt

檢查座標、公差、玩家狀況以及條件的兼容性；保存目前地圖上的一個點。

返回接受任務的標誌；現在還沒有到這個地步。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `StartAt`.

#### 9. Update

在計劃之前和主動旅行期間檢查狀況。傳輸 Pathfinder 精確的 Z 和公差 X/Y。

當到達、停止或失敗時，它會清除任務；軌道編號保護新機芯。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `Update`.

#### 10. DelayRetry

將 _failedPlans 增加至最多 32；這是計數器範圍，不是重試次數限制。前三次失敗各為 1000 毫秒，之後為 2000、4000、5000 毫秒。寫入 _nextPlan = now + delay，本身不搜尋路徑或送出步伐。

```csharp
_nextPlan = now + delay;
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `DelayRetry`.

#### 11. NotifyWalkDenied

在清除佇列前接收保存的 StepInfo。僅目前請求且玩家／地圖相同的遭拒位移步伐，會將有方向的 XYZ 邊線加入最多 8 筆的清單，保存 2000 毫秒。AutoWalking 時設定 _replanRequested；搜尋和送步稍後執行。

```csharp
if (AutoWalking)
    _replanRequested = true;
```

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `NotifyWalkDenied`.

#### 12. RebuildPathFromCurrentPosition

玩家不存在或 X/Y/Z 未前進而已嘗試 8 次時拒絕。保留目標與規則，重設搜尋、更新起點、增加計數，下一次重算至少等 40 毫秒。true 表示接受分批搜尋，並不代表完整路徑；false 表示拒絕重建或同步搜尋失敗。

true 表示接受分批搜尋，並不代表完整路徑；false 表示拒絕重建或同步搜尋失敗。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `RebuildPathFromCurrentPosition`.

不會為每個 Follow 建立新執行緒或等待迴圈。无论打开的 IDE 窗口如何，控制器都会与脚本管理器一起更新。


## 範例

### 追趕最後一個目標

```vb
SUB Main()
    # 首先，選擇具有正常遊戲目標的角色/NPC。
    VAR leader = UO.GetSerial("lasttarget")
    # 僅target：distance=1，running=true。
    VAR accepted = UO.Follow(leader)
    IF accepted = true THEN
        UO.Print("Following is enabled; script continues")
    ELSE
        UO.Print("Select a loaded nearby character")
    END IF
END SUB
```

**參數與執行說明:**

- leader - 最後一個目標的 serial。該單位確認接受該制度，而不是到達。在 END SUB 之後，該模式繼續工作，直到目標停止/丟失。

### 步行三個方格，然後停下來

```vb
SUB Main()
    VAR leader = UO.GetSerial("lasttarget")
    # target=leader，distance=3 細胞，running=false。
    IF UO.Follow(leader, 3, false) = 1 THEN
        # 該腳本可以自由地做其他工作。這裡我們等待10秒。
        WAIT(10000)
        UO.Follow(0)
        UO.Print("Following stopped")
    END IF
END SUB
```

**參數與執行說明:**

- WAIT 以毫秒為單位。 Follow(0)關閉普通跟隨模式；目標的後續移動不再導致移動。

### 限制行程時間並保證關閉

```vb
SUB Main()
    # 名稱 leader 先前透過 AddObject 儲存。
    VAR leader = UO.GetSerial("leader")
    IF UO.Follow(leader, 2, true) = 0 THEN
        UO.Print("Cannot start following")
        RETURN
    END IF
    TRY
        VAR attempts = 0
        WHILE attempts < 20 AND UO.Exists(leader)
            # 我們不會在一個週期中重新發布 Follow - 該模式已經在觀察目標。
            WAIT(500)
            attempts = attempts + 1
        WEND
    FINALLY
        # 沒有爭論-停止。這並不是選擇一個新的目標。
        UO.Follow()
    END TRY
END SUB
```

**參數與執行說明:**

- distance=2，running=true; 500 毫秒的最大 20 期望。 Exists 檢查物件是否存在，但不檢查路徑的可及性。 FINALLY 在正常退出/錯誤時停止模式；緊急業主取消由客戶額外處理。

### 按距離、您的 HP 或時間停止

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # 自訂函數：建立單一條件行。
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    VAR leader = UO.GetSerial("lasttarget")
    DIM conditions[2] # 三個條件：索引 0、1、2。
    conditions[0] = StopWhen("distance", ">", 12)
    conditions[1] = StopWhen("self.hppercent", "<=", 40)
    conditions[2] = StopWhen("elapsed", ">=", 30000)
    # distance=2 這裡是追蹤距離，並不是限制12更高。
    VAR accepted = UO.Follow(leader, 2, true, conditions)
    IF accepted = 0 THEN
        UO.Print("Cannot follow this target")
    END IF
    # 腳本結束，客戶端繼續支援和檢查。
END SUB
```

**參數與執行說明:**

- 因任何條件而停止：目標距離 12 單元更遠，或者我們的 HP 不超過 40% 或 30 秒已經過去。這不是AND。 StopWhen已完整給出，可移至Include。一意味著接受，而不是到達。

### 透過沒有預先定義大小的清單新增條件

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # 自訂函數：建立單一條件行。
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    VAR checks = List()
    checks.Add(StopWhen("target.hidden", "=", true))
    checks.Add(StopWhen("target.dead", "=", true))
    checks.Add(StopWhen("target.notoriety", "<>", 2))
    checks.Add(StopWhen("self.stam", "<=", 5))
    checks.Add(StopWhen("height", ">", 16))
    # 您可以為其他條件/閾值新增 checks.Add(...)。
    VAR leader = UO.GetSerial("lasttarget")
    VAR conditions = checks.ToArray()
    UO.Follow(leader, 2, false, conditions)
END SUB
```

**參數與執行說明:**

- 如果目標消失/死亡/不再是Ally，剩餘體力不超過5，或是Z的差異超過16，我們就會停止。 false的意思是步行。 ToArray 傳遞條件行清單；尺寸未事先指定。如果目標不再是 Ally，則移動將不會開始。

### 跟隨直至接近，然後完全關閉模式

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # 自訂函數：建立單一條件行。
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    DIM conditions[1]
    conditions[0] = StopWhen("distance", "<=", 3)
    conditions[1] = StopWhen("elapsed", ">=", 15000)
    # 目標附近的常規 Follow 仍然活躍。條件 distance<=3
    # 完全關閉該模式：我們不再跟隨目標的進一步離開。
    UO.Follow(UO.GetSerial("lasttarget"), 1, true, conditions)
END SUB
```

**參數與執行說明:**

- 保持距離1，停止條件<=3；每 250 毫秒檢查一次可能會發現延遲的成就。 15000 毫秒超時不允許無限期支援。返回Follow仍然表示接受，沒有達到三格。

### 收集DO ... LOOP中的條件：停止在狀態5或6

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # 自訂函數：建立單一條件行。
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    # 編輯清單：這裡有兩種狀態，但您可以新增其他狀態。
    VAR statuses = List()
    statuses.Add(5) # Enemy.
    statuses.Add(6) # Murderer.
    VAR checks = List()
    VAR index = 0
    DO WHILE index < statuses.Count()
        checks.Add(StopWhen("target.notoriety", "=", statuses[index]))
        index += 1
    LOOP
    # 我們將另一種類型的條件加入到建構的清單中。
    checks.Add(StopWhen("self.hppercent", "<=", 40))
    checks.Add(StopWhen("elapsed", ">=", 30000))
    # 一次調用即可設定整個列表，而不僅僅是最後一行。
    VAR accepted = UO.Follow(UO.GetSerial("lasttarget"), 2, true, checks.ToArray())
    IF accepted = 0 THEN
        UO.Print("Select a loaded nearby character")
    END IF
END SUB
```

**參數與執行說明:**

- DO WHILE 收集 statuses 的每個元素的單獨條件。在 5 或 6 狀態、自己的 HP <=40% 或 30000 毫秒後停止。空的 statuses 將跳過循環，但接下來的兩個條件將保留。新增一行至Follow；對 List 的後續變更不會變更已安裝的副本。對於 background 檢查，不需要重複循環體。

### LOOP UNTIL 中自己的表達式和 Finally 中的強制停止

```vb
FUNCTION StopEscort(leader, startedAt)
    # 腳本函數，而不是字段字串 stopConditions。
    # 這裡的 HP 是健康單位，而不是百分比。
    RETURN (UO.GetDistance(leader) > 12) OrElse (UO.GetHP("self") <= 30) OrElse (Now() - startedAt >= 30000)
END FUNCTION

SUB Main()
    VAR leader = UO.GetSerial("lasttarget")
    VAR startedAt = Now() # 毫秒；不是 UO.Timer()。
    # 我們還在第一步/等待之前進行檢查。
    # GetSerial 傳回 hex 字串，因此我們將其與字串零進行比較。
    IF leader = "0x00000000" OrElse StopEscort(leader, startedAt) THEN
        RETURN
    END IF
    IF UO.Follow(leader, 2, true) = 0 THEN
        RETURN
    END IF
    TRY
        DO
            UO.Wait(250) # 我們不會在不等待的情況下連續輪詢遊戲。
        LOOP UNTIL StopEscort(leader, startedAt)
    FINALLY
        # 退出 LOOP 本身並不會關閉後台跟隨。
        UO.Follow(0)
    END TRY
END SUB
```

**參數與執行說明:**

- StopEscort(leader, startedAt) 返回 Boolean-相容的 1/0: 目標更遠 12 細胞或你的 HP <=30 或透過 30 秒添加 OrElse （另一個條件）；對於兩個檢查的強制組合，請使用 (conditionA AndAlso 條件 B).未知 HP 可以讀作 0;然後該範例拒絕啟動。當腳本運行時，它大約每隔一段時間檢查一次表達式 250 毫秒；暫停腳本會暫停這些檢查。 Finally 正常退出/錯誤時發送停止；客戶也會追蹤所有者取消的情況。如果目標消失且用戶端已經停止 Follow，本次循環將根據其條件結束，最晚不晚於超時檢查。之後的工作 END SUB 如前面的範例所示，使用第四個參數。

### 運行到精確的X、Y、Z

```vb
SUB Main()
    # 將座標和 Z 替換為地圖上的可存取點。
    # distance=0：精確為X/Y; running=true：運行。
    VAR accepted = UO.Follow(1445, 1690, 0, 0, true)
    IF accepted = 0 THEN
        UO.Print("Coordinate task was not accepted")
    END IF
END SUB
```

**參數與執行說明:**

- 五個參數：X=1445、Y=1690、Z=0、公差X/Y=0，運行。 1退回表示已接受且未完成到貨。一旦到達那裡，任務將完全關閉。如需手動提前停止，請致電 UO.Follow(0)。

### 到了根據你的HP、麻痺或時間停止的地步

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # 自訂函數：建立單一條件行。
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    VAR checks = List()
    checks.Add(StopWhen("self.hppercent", "<=", 40))
    checks.Add(StopWhen("self.paralyzed", "=", true))
    checks.Add(StopWhen("elapsed", ">=", 30000))
    # 挑戰之一：點、接納兩個單元格、運行、整個條件數組。
    UO.Follow(1445, 1690, 0, 2, true, checks.ToArray())
    # END SUB 不會在旅行期間停用客戶端檢查。
END SUB
```

**參數與執行說明:**

- 在HP <=40％、瘫痪或30秒后，客户端停止当前路径。否则，任务将在距 (1445,1690) 的两个单元格 X/Y 内结束，严格来说是 Z=0。在寻路和移动过程中都会继续进行检查；这不是开始前的一次性检查。 target.* 此處不適用。

### 进入正题，但结束前面三个单元的护送

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # 自訂函數：建立單一條件行。
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    VAR checks = List()
    checks.Add(StopWhen("distance", "<=", 3))
    checks.Add(StopWhen("height", ">", 16))
    checks.Add(StopWhen("elapsed", ">=", 20000))
    # 该点位于当前位置以东十个单元格处。
    VAR x = UO.GetX("self") + 10
    VAR y = UO.GetY("self")
    VAR z = UO.GetZ("self")
    UO.Follow(x, y, z, 0, false, checks.ToArray())
END SUB
```

**參數與執行說明:**

- 呼叫中的 distance=0 指定精確到達，但當下一次檢查注意到這樣的距離時，條件 distance<=3 會提前終止任務。 false的意思是步行。 Z>16 或 20000 ms 的差异也会停止任务。方向并不保证通行；将偏移量替换为您的路线点。

## 標準移動速度

每步最短間隔：步行角色走路 400 毫秒、跑步 200 毫秒；騎乘時走路 200 毫秒、跑步 100 毫秒。

這是客戶端的標準限制，不是自動偵測到的伺服器設定。伺服器速度模式和飛行另行處理。腳本計時器可以減慢移動，但不能低於這些限制。

單步、路線、Follow、滑鼠／鍵盤和地圖共用角色的移動佇列。更換路線、轉向或收到伺服器位置修正，都不會清除上次步行請求後剩餘的等待時間。畫面延遲後不會加速補送步數。等待確認、障礙物和連線不良可能使移動變慢。

---

[ru](API-UO-Follow) · [en](API-UO-Follow-en) · [uk](API-UO-Follow-uk) · [de](API-UO-Follow-de) · [fr](API-UO-Follow-fr) · [it](API-UO-Follow-it) · [es](API-UO-Follow-es) · [zh-tw](API-UO-Follow-zh-tw) · [ja](API-UO-Follow-ja) · [ko](API-UO-Follow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
