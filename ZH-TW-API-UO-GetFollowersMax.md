[Українська](API-UO-GetFollowersMax) · [Русский](RU-API-UO-GetFollowersMax) · [English](EN-API-UO-GetFollowersMax) · [Deutsch](DE-API-UO-GetFollowersMax) · [Français](FR-API-UO-GetFollowersMax) · [Italiano](IT-API-UO-GetFollowersMax) · [Español](ES-API-UO-GetFollowersMax) · [繁體中文](ZH-TW-API-UO-GetFollowersMax) · [日本語](JA-API-UO-GetFollowersMax) · [한국어](KO-API-UO-GetFollowersMax)

# UO.GetFollowersMax

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.GetFollowersMax();
```

幫助提前決定角色是否有足夠的空間容納下一個馴服或召喚的生物。 Followers 顯示佔用的控制槽位，FollowersMax 是其總限制。這不是附近動物的數量或移動命令Follow。
讀取角色的狀態計數器：最大寵物控制插槽。

## 參數

沒有參數。

## 傳回值

int - 最大寵物控制槽位，客戶端模型中的0..255。 0 可以是真實值、無資料或遺失/損壞的播放器。這是一個數量，不是bool、ID或type：1表示一個單位，而不是成功。該指令不會迭代對象，也不傳回數組。

## 行為

- 例如，5 中的3 已被佔用 - 時隙 2 空閒。值4可以表示一個槽位有四個生物，一個槽位有四個生物，或其他一些組合。對於 2 的生物，「忙碌 < 最大值」檢查槽是不夠的：您需要最大值 - 目前 >= 2。特定生物的成本和限制由伺服器決定；不要用常數 5 取代 FollowersMax。
- 0並不能證明寵物遺失、死亡或釋放：可能為空或狀態尚未更新。計數器的增加只是控制權改變的附加標誌；它並不能決定哪個生物被馴服。也要檢查來自伺服器和寵物本身的訊息。這些位置並不等於馬厩中的位置。
- 此指令不帶參數。使用上面的確切簽名。
- 如果目前Player存在且尚未被銷毀，則在遊戲執行緒上讀取需要Player.FollowersMax；否則0。設備不排序，獎金不重新計算，狀態不要求，並且沒有等待更新。存在的鬼魂不等於被摧毀的玩家。
- PetsMax/FollowersMax 從狀態type >= 3 報告伺服器允許的總插槽限制，而非空閒插槽。佔用的槽位可能多於限制。將可用容量視為最大電流，以 0 取代負結果。團隊不釋放任何東西，不馴服或調用任何東西。
- CharacterStatus 在更新之前檢查所需的主體。 Weight 可用其自己的擴展狀態，插槽 - 與 type 3, Luck - 和 type 4, 伺服器 WeightMax - 和 type 5。沒有可選計數器的緊湊/舊包會留下其先前的快取。新玩家從頭開始；該通話並未證明收到新狀態。
- RegisterCharacterGetterAliases 新增了缺少的無參數函數和欄位的內聯名稱。現有的相容性分支讀取相同的橋接字段。名稱的大小寫並不重要；如果沒有被變數覆蓋，則再次讀取不帶括號的內在函數。
- 每次呼叫都會重新讀取本地資料。變數儲存快照；各個讀取可能會收到不同的伺服器更新。非零結果不會測試連線。零可以是一個值，也可以沒有資料。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。退出前計算可用插槽 - 直接腳本

**參數與執行流程：**

- 目前 - 忙碌，最大 - 限制，freeSlots - 差異。如果存在未知/零限製或不一致的數據，則該範例將終止，但不會斷言空間可用。此命令僅讀取最新狀態，不要求新的更新。

```csharp
var current = UO.Followers();
var maximum = UO.GetFollowersMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。馴服動物前檢查容量 - 腳本功能

**參數與執行流程：**

- 先選擇所需的動物，使其ID位於lasttarget中。 requiredSlots=2 - 範例設置，將其替換為伺服器上該生物的實際成本。如果沒有足夠的空間，則不會設定目標並且不會呼叫技能。否則，目標的隊列在單一參數UseSkill（“Animal Taming”）之前準備好。開始嘗試並不能保證成功：技能、範圍、可馴服性和伺服器回應都很重要。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var requiredSlots = 2;
    var current = UO.Followers();
    var maximum = UO.GetFollowersMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。對不同成本的生物進行重複檢查 - 場景類別

**參數與執行流程：**

- CanAddFollower 是一個完全宣告的使用者幫助器，而不是新的 UO 指令。如果有足夠的快取限制，則回傳1/true，否則回傳0/false。 extraSlots參數是添加生物的成本，而不是其type/ID。 2 - 範例；此功能不馴服或召喚。應在行動前立即重複檢查。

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.PetsCurrent();
        var maximum = UO.GetFollowersMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
