# UO.Follow

[內部函式與原始程式碼](ZH-TW-Runtime-Movement-Internals#follow-request)

Follow 套用 UO.LimitMove、moveCheckStamina、moveOpenDoor、moveThroughCorner、moveThroughNPC、moveHeuristicMult、moveTurnCost、moveExitOnDisconnect、moveBetweenTwoCorners，以及 SetBadLocation/SetBadObject 快照。角色的接近距離也允許為 0，這與 UO.LimitMove 的目的地距離不同。

[Українська](UO-Topic-movement#uo-follow) · [Русский](RU-UO-Topic-movement#uo-follow) · [English](EN-UO-Topic-movement#uo-follow) · [Deutsch](DE-UO-Topic-movement#uo-follow) · [Français](FR-UO-Topic-movement#uo-follow) · [Italiano](IT-UO-Topic-movement#uo-follow) · [Español](ES-UO-Topic-movement#uo-follow) · [繁體中文](ZH-TW-UO-Topic-movement#uo-follow) · [日本語](JA-UO-Topic-movement#uo-follow) · [한국어](KO-UO-Topic-movement#uo-follow)

<a name="uo-follow-c-簽章"></a>
## C# 簽章

```csharp
int UO.Follow();
int UO.Follow(object? target);
int UO.Follow(object? target, object? distance);
int UO.Follow(object? target, object? distance, object? running);
int UO.Follow(object? target, object? distance, object? running, object? stopConditions);
int UO.Follow(object? x, object? y, object? z, object? distance, object? running);
int UO.Follow(object? x, object? y, object? z, object? distance, object? running, object? stopConditions);
```

啟用已載入角色的背景追蹤/NPC 或移動到 X、Y、Z 點。移動時，客戶端檢查傳輸的停止條件；腳本在呼叫後立即繼續執行。

<a name="uo-follow-參數"></a>
## 參數

- `target` — 字元序列/NPC：int，十六進位/十進位字串，lasttarget 或先前透過AddObject 儲存的名稱。這些不是 graphic/type 或座標。你無法跟隨自己或物體。 0 停止跟隨。如果沒有參數，Follow()也會停止它；景象沒有出現。
- `distance` — 公差根據 X/Y 在單元格中：最大 |dx| 和 |dy|。對於性格 int 0..18， 預設情況下 1;Z 高度差由 [UO.FollowAccuracyZ](ZH-TW-API-UO-FollowAccuracyZ) 設定，預設值為 16。為了一點 int 0..18，參數是必需的： 0 需要精確的 X/Y, 2 允許在兩個單元格內停止； Z 應該完全匹配。無效值不會取代先前的行為。
- `running` - bool 相容值：true/1 - 跑步，false/0 - 步行；預設為true。伺服器速度限制、耐力、癱瘓和障礙仍然存在。該標誌不會加快伺服器步驟。
- `stopConditions` — 可選的停止條件數組：第四個參數代表字符，第六個參數代表座標。每個元素都是一個恰好包含三個值的陣列[字段、比較、閾值]。字段和比較都是字串，閾值是int/double；對於標誌 true/false (1/0) 是適當的。觸發任何條件都會終止Follow (OR)。空數組不新增條件。元素數量不限於固定的3/5/10項，而是受記憶體限制；大型列表會分塊檢查。下面列出了允許的欄位和單位；在取代前一個Follow之前，未知欄位、運算子或無效陣列形式會導致錯誤。
- `x` - 僅有 5/6 參數的表單：目前地圖上的整數世界座標，0..65535 以及載入的地圖邊界內。這些不是窗口/甘蔗座標或serial。沒有轉帳到另一張卡。
- `y` - 僅有 5/6 參數的表單：目前地圖上的整數世界座標，0..65535 以及載入的地圖邊界內。這些不是窗口/甘蔗座標或serial。沒有轉帳到另一張卡。
- `z` — 將 `"all"` 傳給 `z`，路徑搜尋便會接受 X 與 Y 指定距離內任何可到達的高度。若要指定目標高度，請使用數值 Z。`height` 容許範圍僅適用於數值 Z。

<a name="uo-follow-傳回值"></a>
## 傳回值

int 1 (true) — 以下模式已被客戶端接受，或停止請求已完成； int 0 (false) - 沒有適當的角色、玩家不可用/死亡、目標在視線之外、不支援團隊。這不是到達的結果，不是serial，也不是步數。在 C# 中使用 if (result != 0) 或 if (result == 1);結果的型別為int，而非bool。類型錯誤/未知的物件名稱可能會導致腳本錯誤。對於座標，0也意味著無效的X/Y/Z或容差。 1表示只接受後台任務；抵達和未來入住尚未確定。

<a name="uo-follow-行為"></a>
## 行為

- 每個客戶端只有一種模式Follow：字元或座標。成功的呼叫會再次取代目標和參數。挑戰不成功並不會取消先前的目標。要關注某個角色，他必須已位於ClientViewRange內已載入的手機清單中；座標點可能比視圖更遠。
- 當到達角色附近的距離時，行走會停止，但該模式保持開啟狀態，並在目標移開時恢復移動。在基準點附近，如果滿足 X/Y 公差和精確的 Z 值，則任務完成。該命令在啟動時不會報告路由的保證可達性。
- 呼叫一次 `UO.Follow()` 或 `UO.Follow(0)` 即可停止目前的任務。路線啟動時會擷取障礙物資料。已送到伺服器的步伐仍可能執行完畢。
- Follow()、Follow(0)、MoverStop()、手動滑鼠/箭頭移動、新的腳本路線或標準客戶端跟隨將停止此模式。 TerminateAll/Terminate("all") 也会停止它。取消仍在運行的所有者腳本會停止它Follow。
- 切換地圖或角色，或玩家死亡，都會結束兩種模式。連線中斷時，腳本啟動的 `Follow` 會暫停。如果腳本仍在執行、同一個存活角色回到同一張地圖，且移動控制權仍屬於原任務，就可能繼續。重新登入後，用戶端約每 250 毫秒按 ID 尋找尚未載入的目標，最長 5 秒。載入後，目標必須在視野範圍內。連線期間若目標消失，請再次呼叫 `Follow`。
- 腳本正常結束或遭取消時，由它啟動的 `Follow` 會停止。關閉 IDE 或暫停腳本時，移動仍可能繼續。若要在暫停前停止移動，請呼叫 `UO.Follow(0)`。
- Pathfinder 在遊戲流上以區塊的形式計算路徑；不完整的搜尋不會重新開始。對於mobile，正常路由更新僅限於500 毫秒。在未進場的航路失敗或終止後，前三次重試延遲為 1000 毫秒，然後是 2000、4000 以及最多 5000 毫秒。當X/Y/Z玩家或目標發生變化時，反彈計數器會重設；更改目標可以將等待時間減少最多 500 毫秒。對於可用的mobile目標，重複次數沒有一般限制：該模式可以保持活動狀態而不移動，因此將其設定為已過去或明確停止它。當路徑完全失效時，座標任務結束。
- 距離/時間字段：距離 — 到單元格中目標的當前距離 max(abs(dx),abs(dy))；高度 — 世界單位的絕對差 Z；elapsed - 自接受此 Follow 以來的毫秒數。距離 > 12 當移動超過 12 個單元格時停止，經過 >= 30000 - 30 秒後。重複成功Follow再次開始倒數計時。
- 你的角色狀態：self.hp / self.mana / self.stam - 目前值； self.hppercent / self.manapercent / self.stampercent - 相對於對應最大值的百分比 0..100。未知最大值（<=0）表示未知值：此特性的條件未觸發，而非接收虛構的0。
- 您角色的逻辑字段：self.poisoned（中毒）、self.paralyzed（瘫痪）、self.hidden（隐藏）。值1/0。在条件数组Follow中，字段“self.paralyzed”的规则（带有运算符“=”和值true）在瘫痪时停止遵循。这是规则字段的字符串名称，而不是C#变量self。
- 目標欄位：target.dead - 死亡mobile，target.hidden - 隱藏，target.visible - 對客戶端可見（不是CheckLOS），target.hp / target.hppercent - 載入HP/百分比。若HP max 未知，則HP 條件失敗。伺服器可以傳送別人角色的相對比例HP，所以hppercent 比較方便。
- 其他目標欄位：target.notoriety - 狀態 0..7 (0 未知， 1 Innocent, 2 Ally, 3 Gray, 4 Criminal, 5 Enemy, 6 Murderer, 7 Invulnerable); target.body - 數字 graphic 屍體。這不是 type 衣服。例如 target.notoriety != 2 失去盟友身分後終止支援。
- 呼叫時會捕獲條件的副本，包括數字閾值。更改來源數組/變數不會更新模式；使用新數組重複Follow。當條件不再滿足時，取消的模式本身就不會恢復。
- 在移動期間和角色已經站在目標附近時都會檢查條件。在一個遊戲幀中檢查最多64個元素的常規列表，下一次檢查不早於250毫秒之後。更大的清單 - 每幀 64 元素，然後暫停 250 毫秒。經過的字段可能會晚於檢查/幀持續時間的閾值停止：它不是一個準確的計時器。
- 在完成整個清單的第一次檢查之前，不會開始新的路線。如果條件已經滿足，Follow 會為接受的請求回傳1，然後停止更新，不再執行第一步。先前運動的步驟資料包可能已經發送。
- 新條件不會停用強制停止原因：目標/玩家/地圖遺失、玩家死亡、擁有者取消、Terminate所有和手動/其他移動。腳本程式碼不在遊戲執行緒上執行；僅檢查列出的本地值。
- 座標形式：Follow(x,y,z,distance,running)和Follow(x,y,z,distance,running,stopConditions)。前五個參數是必需的。 Follow(x,y,z) 不是座標的簡寫符號：三個參數仍表示目標、距離、跑步。
- 在座標模式下，條件中的距離是指沿X/Y到該點的剩餘距離，高度是與其Z的絕對差；時間過去了，所有 self.* 都照常工作。 target.* 字段无效：该点没有 HP、正文或状态。尝试传递它们会导致脚本错误，直到替换旧模式为止。
- 在第一條路線之前、計算期間以及角色移動時都會檢查條件。觸發任何條件都會刪除任務並取消屬於它的路徑。大型清單的頻率和處理與追蹤字元相同；已傳送至伺服器的步驟可能會完成。
- 當到達該點或搜尋和移動失敗/未到達該點就結束時，座標任務結束。不會觸發無法到達的點的無限重試。探路者對障礙物的正常內部重新計算被保留。完成後，離開該位置不會恢復任務。
- 如果 Pathfinder 已發送最後的步驟並完成路徑，但這些步驟仍在執行/等待確認，則任務將繼續檢查條件。發送步驟的佇列本身不會被刪除：它必須由正常的伺服器移動和確認機制來處理。
- 可以透過 List.Add 在 DO ... 循環結束或 FOR 組裝列表，然後將其傳遞給checks.ToArray() 作為適當形式的最後一個參數。無需在每次迭代時再次呼叫 Follow：這會取代模式並重置已過的時間。行數不限於少量，但支援的欄位集僅限於上面列出的欄位。
- 在2000毫秒後，在不改變X/Y/Z的情況下，玩家mobile-Follow可以重新請求到固定目標的路徑。僅當下一個截止時間出現時、在搜尋之外、在 Player.Steps 和 Walker 佇列被釋放之後以及允許下一步時執行檢查。緩慢行動並等待確認沒有任何成本；發送的步驟不會被刪除。座標Follow不會發起這樣的外部無限重複：其路徑的恢復由有限探路者處理。
- 前往角色或 X/Y/Z 座標點的路線仍有步伐、且尚未抵達目的地時，用戶端會計算可送出下一步的時間。如果持續 2 秒都可以送出下一步，卻沒有任何步伐進入傳送佇列，用戶端會從目前位置重新規劃前往同一目的地的路線。只有移動節奏允許送出下一步、且沒有暫停、重新同步、路徑搜尋、等待確認的移動請求或步伐動畫時，才會計時。伺服器拒絕步伐的情況由用戶端另行處理。
- 僅當相應活動請求被拒絕時，通用探路者最多可儲存 8 2000 毫秒的暫時 X/Y/Z 方向禁止。輪換、未知順序、重新同步和舊/外來請求不會產生此類禁止。新的外部請求和地圖/玩家上下文的遺失會清除它們。載入的幾何搜尋嘗試繞過過渡；它不知道所有伺服器障礙。在不更改玩家 X/Y/Z 的情況下，允許最多 8 內部重新計算，並暫停至少 40 毫秒。沒有完整的路徑或預算已用完 - 路線結束。處理完提交的步驟後，協調任務完成； mobile-Follow 可能會因延遲而重試。
- 控制器比較自己的運動請求的數量，而不是事實AutoWalking：路徑的自然結束不被視為外部命令。 StopOwnedPath 將儲存的號碼傳送至StopAutoWalkIfRequestGeneration。新的外部請求終止舊的Follow；停止它並不會取消其他人的新路線。

<a name="uo-follow-獨立的-c-腳本"></a>
## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-follow-簡單範例"></a>
### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.Follow();
UO.Print("Follow: " + Convert.ToString(result));
```

<a name="uo-follow-1在最後一個目標之後運行---直接腳本"></a>
### 1。在最後一個目標之後運行 - 直接腳本

**參數與執行流程：**

- 領導者 — 最後一個目標的serial。該單位確認接受該制度，而不是到達。方法結束後，該模式繼續工作，直到目標停止/丟失。

```csharp
var leader = UO.GetSerial("lasttarget");
var accepted = UO.Follow(leader);
if (Truth(Truth(accepted) == true))
{
    UO.Print("Following is enabled; script continues");
}
else
{
    UO.Print("Select a loaded nearby character");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-2走三個方塊然後停止---腳本函數"></a>
### 2。走三個方塊，然後停止 - 腳本函數

**參數與執行流程：**

- UO.Wait 以毫秒為單位。 Follow(0) ​​關閉普通跟隨模式；目標的後續移動不再導致移動。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var leader = UO.GetSerial("lasttarget");
    if (Truth(UO.Follow(leader, 3, false) == 1))
    {
        await Delay(10000);
        UO.Follow(0);
        UO.Print("Following stopped");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-3限制出行時間並保證關閉場景類"></a>
### 3。限制出行時間並保證關閉－場景類

**參數與執行流程：**

- 距離=2，跑步=true；超過 500 毫秒的最大20 期望。 Exists 檢查物件是否存在，但不檢查路徑的可及性。 `finally` 正常退出/錯誤時停止模式；緊急業主取消由客戶額外處理。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var leader = UO.GetSerial("leader");
        if (Truth(UO.Follow(leader, 2, true) == 0))
        {
            UO.Print("Cannot start following");
            return null;
        }

        try
        {
            var attempts = 0;
            while (Truth(attempts < 20) && Truth(UO.Exists(leader)))
            {
                await Delay(500);
                attempts = attempts + 1;
            }
        }
        finally
        {
            UO.Follow();
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-follow-4按距離您的-hp-或時間停止---直接腳本"></a>
### 4。按距離、您的 HP 或時間停止 - 直接腳本

**參數與執行流程：**

- 因任何條件而停止：目標距離12個單元格或我們的HP不超過40%或30秒已經過去。這不是AND。 StopWhen 已完整給出，可以包含在 Include 中。一意味著接受，而不是到達。

```csharp
var leader = UO.GetSerial("lasttarget");
dynamic[] conditions = new dynamic[checked((int)(2) + 1)];
conditions[0] = StopWhen("distance", ">", 12);
conditions[1] = StopWhen("self.hppercent", "<=", 40);
conditions[2] = StopWhen("elapsed", ">=", 30000);
var accepted = UO.Follow(leader, 2, true, conditions);
if (Truth(accepted == 0))
{
    UO.Print("Cannot follow this target");
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-5透過沒有預先定義大小的清單新增條件---腳本功能"></a>
### 5。透過沒有預先定義大小的清單新增條件 - 腳本功能

**參數與執行流程：**

- 如果目標消失/死亡/不再是盟友，剩餘耐力不超過5，或Z的差異超過16，我們就會停止。 false 是步行的意思。 ToArray 傳遞條件行列表；尺寸未事先指定。如果目標不再是盟友，移動就不會開始。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var checks = new List<object?>();
    checks.Add(StopWhen("target.hidden", "=", true));
    checks.Add(StopWhen("target.dead", "=", true));
    checks.Add(StopWhen("target.notoriety", "<>", 2));
    checks.Add(StopWhen("self.stam", "<=", 5));
    checks.Add(StopWhen("height", ">", 16));
    var leader = UO.GetSerial("lasttarget");
    var conditions = checks.ToArray();
    UO.Follow(leader, 2, false, conditions);
    return null;
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}
```

<a name="uo-follow-6跟隨直至接近然後完全關閉模式---場景類"></a>
### 6。跟隨直至接近，然後完全關閉模式 - 場景類

**參數與執行流程：**

- 保持距離1，停止條件<=3；每250毫秒檢查一次可能會發現延遲的成就。 15000 毫秒超時不允許無限期追蹤。返回Follow仍表示接受，未達三格。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        dynamic[] conditions = new dynamic[checked((int)(1) + 1)];
        conditions[0] = StopWhen("distance", "<=", 3);
        conditions[1] = StopWhen("elapsed", ">=", 15000);
        UO.Follow(UO.GetSerial("lasttarget"), 1, true, conditions);
        return null;
    }

    dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
    {
        dynamic[] rule = new dynamic[checked((int)(2) + 1)];
        rule[0] = field;
        rule[1] = comparison;
        rule[2] = threshold;
        return rule;
    }
}
```

<a name="uo-follow-7收集do中的條件循環結束停止在狀態5或6---直接腳本"></a>
### 7。收集DO中的條件...循環結束：停止在狀態5或6 - 直接腳本

**參數與執行流程：**

- while 為每個狀態元素收集單獨的條件。在狀態5或6停止，擁有HP<=40%或30000毫秒後。空狀態將跳過循環，但接下來的兩個條件將保留。新增行直至Follow；對清單的後續變更不會更改已安裝的副本。對於背景檢查，不需要重複循環體。

```csharp
var statuses = new List<object?>();
statuses.Add(5);
statuses.Add(6);
var checks = new List<object?>();
var index = 0;
while (index < statuses.Count)
{
checks.Add(StopWhen("target.notoriety", "=", statuses[index]));
index += 1;
}
checks.Add(StopWhen("self.hppercent", "<=", 40));
checks.Add(StopWhen("elapsed", ">=", 30000));
var accepted = UO.Follow(UO.GetSerial("lasttarget"), 2, true, checks.ToArray());
if (Truth(accepted == 0))
{
    UO.Print("Select a loaded nearby character");
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-8循環末尾的自己的表達式until以及在finally處強制停止---腳本函數"></a>
### 8。循環末尾的自己的表達式UNTIL以及在Finally處強制停止 - 腳本函數

**參數與執行流程：**

- StopEscort(leader, startedAt) 返回 bool-相容的 1/0: 目標更遠 12 細胞或你的 HP <=30 或透過 30 秒添加 || （另一個條件）；對於兩個檢查的強制組合，請使用 (conditionA && conditionB)。未知 HP 可以讀作 0;然後該範例拒絕啟動。當腳本運行時，它大約每隔一段時間檢查一次表達式 250 多發性硬化症;暫停腳本會暫停這些檢查。最後在正常退出/錯誤時調度停止；客戶也會追蹤所有者取消的情況。如果目標消失且用戶端已經停止 Follow，本次循環將根據其條件結束，最晚不晚於超時檢查。要在方法結束後工作，請使用第四個參數，如前面的範例所示。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var leader = UO.GetSerial("lasttarget");
    var startedAt = Now();
    if (Truth(leader == "0x00000000") || Truth(StopEscort(leader, startedAt)))
    {
        return null;
    }

    if (Truth(UO.Follow(leader, 2, true) == 0))
    {
        return null;
    }

    try
    {
        do
        {
            UO.Wait(250);
        }
        while (!StopEscort(leader, startedAt));
    }
    finally
    {
        UO.Follow(0);
    }

    return null;
}

dynamic StopEscort(dynamic leader, dynamic startedAt)
{
    return (UO.GetDistance(leader) > 12) || (UO.GetHP("self") <= 30) || (Now() - startedAt >= 30000);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-9運行到精確的-xyz---腳本類"></a>
### 9。運行到精確的 X、Y、Z - 腳本類

**參數與執行流程：**

- 五個參數：X=1445，Y=1690，Z=0，公差 X/Y=0，運行。退貨1表示已接受，而非已完成到貨。一旦到達那裡，任務將完全關閉。若要手動提前停止，請致電UO.Follow(0)。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var accepted = UO.Follow(1445, 1690, 0, 0, true);
        if (Truth(accepted == 0))
        {
            UO.Print("Coordinate task was not accepted");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-follow-10根據您的-hp麻痺或時間到達某個停止點---直接腳本"></a>
### 10。根據您的 HP、麻痺或時間到達某個停止點 - 直接腳本

**參數與執行流程：**

- 在HP<=40%，癱瘓，或在30秒後，客戶端停止其當前路徑。否則，任務將在 (1445,1690) 的兩個 X/Y 單元格內結束，嚴格在 Z=0 處。在尋路和移動過程中都會繼續進行檢查；這不是開始前的一次性檢查。 target.* 不適用於此處。

```csharp
var checks = new List<object?>();
checks.Add(StopWhen("self.hppercent", "<=", 40));
checks.Add(StopWhen("self.paralyzed", "=", true));
checks.Add(StopWhen("elapsed", ">=", 30000));
UO.Follow(1445, 1690, 0, 2, true, checks.ToArray());

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}
```

<a name="uo-follow-11進入正題但在它之前結束護送三個單元格是腳本的功能"></a>
### 11。進入正題，但在它之前結束護送三個單元格是腳本的功能

**參數與執行流程：**

- 呼叫中的 distance=0 指定精確到達，但當下一次檢查注意到這樣的距離時，距離 <=3 條件會提前終止任務。 false 表示步行。 Z>16 或 20000 ms 的差異也會停止任務。方向並不保證通行；將偏移量替換為您的路線點。

<a name="uo-follow-標準行駛速度"></a>
## 標準行駛速度

最小步數間隔：步行-步行400毫秒，跑步200毫秒；騎乘-步行200毫秒，跑步100毫秒。

這些是標準客戶端限制，而不是為您的分片自動定義的設定。伺服器速度和飛行模式是分開計算的。腳本計時器可以減慢移動速度，但不會減少這些限制。

步骤、路线、Follow、鼠标/按键控制和地图使用角色的共享队列。伺服器替換路線、轉彎或調整位置不會取消步驟請求後剩餘的暫停。延遲之後，沒有快速突發來補償遺失的幀。等待確認、障礙和溝通不良可能會減慢行動速度。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var checks = new List<object?>();
    checks.Add(StopWhen("distance", "<=", 3));
    checks.Add(StopWhen("height", ">", 16));
    checks.Add(StopWhen("elapsed", ">=", 20000));
    var x = UO.GetX("self") + 10;
    var y = UO.GetY("self");
    var z = UO.GetZ("self");
    UO.Follow(x, y, z, 0, false, checks.ToArray());
    return null;
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-follow-命令實作"></a>
## 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-follow-uofollow--uofollow"></a>
### `UO.Follow()` — `UO.Follow()`

**參數:** 沒有參數。

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](ZH-TW-Runtime-Helpers-7#helper-7919b7b812b312c4).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ZH-TW-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a name="uo-follow-uofollowtarget--uofollowany"></a>
### `UO.Follow(target)` — `UO.Follow(Any)`

**參數:** `target` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](ZH-TW-Runtime-Helpers-7#helper-7919b7b812b312c4).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ZH-TW-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a name="uo-follow-uofollowtarget-distance--uofollowanyany"></a>
### `UO.Follow(target, distance)` — `UO.Follow(Any,Any)`

**參數:** `target` (Any), `distance` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](ZH-TW-Runtime-Helpers-7#helper-7919b7b812b312c4).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ZH-TW-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a name="uo-follow-uofollowtarget-distance-running--uofollowanyanyany"></a>
### `UO.Follow(target, distance, running)` — `UO.Follow(Any,Any,Any)`

**參數:** `target` (Any), `distance` (Any), `running` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](ZH-TW-Runtime-Helpers-7#helper-7919b7b812b312c4).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ZH-TW-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a name="uo-follow-uofollowtarget-distance-running-stopconditions--uofollowanyanyanyany"></a>
### `UO.Follow(target, distance, running, stopConditions)` — `UO.Follow(Any,Any,Any,Any)`

**參數:** `target` (Any), `distance` (Any), `running` (Any), `stopConditions` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](ZH-TW-Runtime-Helpers-F#helper-ffb51c852a49da33).
- [`InjectionScript.Runtime.FollowStopCondition.Parse`](ZH-TW-Runtime-Helpers-8#helper-80b4cf5425c285da): `FollowStopCondition.Parse(values[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ZH-TW-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](ZH-TW-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[2])`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values =>

                {

                    FollowStopCondition[] conditions = FollowStopCondition.Parse(values[3]);

                    return new InjectionValue(bridge is IApiConditionalFollowBridge follow

                        ? follow.Follow(GetObject(values[0]), NumberConversions.ToInt(values[1]), ToBoolean(values[2]), conditions) : 0);

                }
```

<a name="uo-follow-uofollowx-y-z-distance-running--uofollowanyanyanyanyany"></a>
### `UO.Follow(x, y, z, distance, running)` — `UO.Follow(Any,Any,Any,Any,Any)`

**參數:** `x` (Any), `y` (Any), `z` (Any), `distance` (Any), `running` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](ZH-TW-Runtime-Helpers-E#helper-eca321d6e19568f7).
- [`InjectionScript.Runtime.FollowStopCondition.Parse`](ZH-TW-Runtime-Helpers-8#helper-80b4cf5425c285da): `FollowStopCondition.Parse(values[5], coordinateGoal: true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](ZH-TW-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[4])`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        FollowStopCondition[] conditions = count == 6

                            ? FollowStopCondition.Parse(values[5], coordinateGoal: true) : Array.Empty<FollowStopCondition>();

                        return new InjectionValue(bridge is IApiCoordinateFollowBridge follow

                            ? follow.FollowPoint(NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]),

                                NumberConversions.ToInt(values[2]), NumberConversions.ToInt(values[3]), ToBoolean(values[4]), conditions) : 0);

                    }
```

<a name="uo-follow-uofollowx-y-z-distance-running-stopconditions--uofollowanyanyanyanyanyany"></a>
### `UO.Follow(x, y, z, distance, running, stopConditions)` — `UO.Follow(Any,Any,Any,Any,Any,Any)`

**參數:** `x` (Any), `y` (Any), `z` (Any), `distance` (Any), `running` (Any), `stopConditions` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](ZH-TW-Runtime-Helpers-E#helper-eca321d6e19568f7).
- [`InjectionScript.Runtime.FollowStopCondition.Parse`](ZH-TW-Runtime-Helpers-8#helper-80b4cf5425c285da): `FollowStopCondition.Parse(values[5], coordinateGoal: true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](ZH-TW-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[4])`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        FollowStopCondition[] conditions = count == 6

                            ? FollowStopCondition.Parse(values[5], coordinateGoal: true) : Array.Empty<FollowStopCondition>();

                        return new InjectionValue(bridge is IApiCoordinateFollowBridge follow

                            ? follow.FollowPoint(NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]),

                                NumberConversions.ToInt(values[2]), NumberConversions.ToInt(values[3]), ToBoolean(values[4]), conditions) : 0);

                    }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getdir"></a>

## 自動選擇高度

將 `"all"` 傳給 `z`，路徑搜尋便會接受 X 與 Y 指定距離內任何可到達的高度。若要指定目標高度，請使用數值 Z。`height` 容許範圍僅適用於數值 Z。

```csharp
var accepted = UO.Follow(1430, 1660, "all", 0, true);
```
