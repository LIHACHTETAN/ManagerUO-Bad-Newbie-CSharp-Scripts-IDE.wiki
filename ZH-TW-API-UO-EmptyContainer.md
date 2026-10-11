[Українська](API-UO-EmptyContainer) · [Русский](RU-API-UO-EmptyContainer) · [English](EN-API-UO-EmptyContainer) · [Deutsch](DE-API-UO-EmptyContainer) · [Français](FR-API-UO-EmptyContainer) · [Italiano](IT-API-UO-EmptyContainer) · [Español](ES-API-UO-EmptyContainer) · [繁體中文](ZH-TW-API-UO-EmptyContainer) · [日本語](JA-API-UO-EmptyContainer) · [한국어](KO-API-UO-EmptyContainer)

# UO.EmptyContainer

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.EmptyContainer(object? arg0);
int UO.EmptyContainer(object? arg0, object? arg1);
int UO.EmptyContainer(object? arg0, object? arg1, object? arg2);
```

將箱子、袋子或屍體的所有直接內容物轉移到指定的容器中。第一個參數始終是延遲（以毫秒為單位）。如果未指定來源，則會出現本機範圍：選擇來源容器。預設目的地是當前角色的背包。

## 參數

- `delay` — 第一個必需參數：傳輸之間的延遲，以毫秒為單位。例如 350 - 0,35 秒。使用整數值；負的則減少為0。 GrabDelay 沒有單獨加入此延遲。儲存最後的暫停，以便下一行不會超過最後的請求。
- `source` — 第二個可選參數：來源容器的serial，數字/十六進位字串或已儲存的物件名稱。支援lastobject、lastcontainer、lasttarget、lastcorpse、backpack/my。如果參數缺失或等於0，則會出現十字準線。選擇容器物品或屍體； Esc 取消操作。
- `destination` - 第三個可選參數是serial或目標容器的保存名稱。 backpack/self/my選擇角色的背包。 receiving/catchbag 選擇已安裝的SetCatchBag容器（如果未安裝則選擇背包）。如果 lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus 解析為可存取容器，則它們有效。未知或未設定的別名會產生錯誤。如果不指定該參數，則使用背包； receiving 容器設定不會變更此選擇。目標必須存在並且與來源不同。 Ground/0 在這裡不是有效的目標容器。

## 傳回值

int：1，如果來源非空且可為每個選取的直接項目傳送傳輸要求； 0 當來源為空、範圍取消、目標不正確、下載逾時或部分/完整傳送失敗時。這是客戶端請求的結果，不保證伺服器確認清空。

## 行為

- 精確形式：EmptyContainer（延遲），EmptyContainer（延遲，來源），EmptyContainer（延遲，來源，目的地）。在遊戲聊天中使用標準前綴： ,emptycontainer 350；來自腳本：UO.EmptyContainer(350)。
- 瞄準時，命令等待選擇、取消或緊急停止。客戶端持續更新鏡像和網路。 Esc不發送任何進位，不使用舊對象，並返回0。如果另一個瞄準器取代了此選擇，則該操作也會被取消。
- 如果內容尚未下載，客戶端開啟來源並等待3000毫秒伺服器回應。如果不取得伺服器數據，則無法傳輸對客戶端隱藏的內容。無法訪問/太遠的箱子或伺服器禁令將導致失敗，而不是選擇另一個容器。
- 收到資料後，將建立直接項目清單。每個堆疊都會完整遷移，一次有一個捕獲和重置請求。所附包完全攜帶；不單獨搜尋其內容。稍後新增的新項目不包含在目前清單中。
- 在每次請求之前，都會重新檢查該項目是否仍在原始容器中。您不能將容器嵌套在其本身或其子容器中。如果遊標被其他項目佔據，則該指令不會代表您重置它。
- 遺失的目的地容器不會被背包取代。 1的結果並不表示伺服器已接受所有操作：如有必要，請在更新伺服器後檢查內容。緊急停止會中斷等待；已發送的操作不會回滾。
- 未知的儲存名稱或無效的參數格式會導致 API 錯誤，而不是 0 回傳。將此與有效的 serial 缺失物件區分開來：為此操作傳回 0。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。用瞄準器選擇一個箱子或屍體並將其轉移到背包中 - 直接腳本

**參數與執行流程：**

- 唯一的參數delay=350指定間隔350毫秒。源遺失，因此出現十字準線。
- 目的地也遺失了：內容物進入角色的背包。選擇容器/屍體本身，而不僅僅是其中的一件物品。
- 發送接收1或0。 0的意思結合了取消、空虛和失敗；另請參閱雜誌以了解詳細資訊。

```csharp
UO.Print("Select a chest or corpse");
var sent = UO.EmptyContainer(350);
if (Truth(sent == 0))
{
    UO.Print("Cancelled, empty, unavailable, or a transfer failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。從著名的寶箱到沒有瞄準鏡的背包——腳本功能

**參數與執行流程：**

- 延遲=350；來源是寶箱的真實serial，用你的替換近似的ID。景象沒有出現。
- 第三個參數沒有指定，所以destination=backpack。所有類型的直接物品和整堆物品都包含在結轉中。
- Print 顯示客戶端的提交結果，而不是項目數或伺服器的確認。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var source = "0x40001234";
    var sent = UO.EmptyContainer(350, source);
    UO.Print("Client request result: " + Convert.ToString(sent));
    return null;
}
```

### 3。兩個選定容器之間 - 腳本類

**參數與執行流程：**

- AddObject 帶一個參數提示您選擇一個物件並儲存其名稱。這兩個選擇是按順序進行的。
- U EmptyContainer delay=350;來源=來源包；目的地=目的地包。第三個參數指定特定的包而不是背包。
- 這些名稱必須引用不同的容器。取消的AddObject去掉了它名字之前的含義，所以舊包包並不是意外使用的。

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
        UO.Print("Select source");
        UO.AddObject("source_bag");
        UO.Print("Select destination");
        UO.AddObject("destination_bag");
        var sent = UO.EmptyContainer(350, "source_bag", "destination_bag");
        UO.Print("Client request result: " + Convert.ToString(sent));
        return null;
    }
}
```

### 4。從最後打開的容器到給定的箱子 - 直接腳本

**參數與執行流程：**

- 延遲=500 — 半秒間隔。 source=lastcontainer - 伺服器在此客戶端中開啟的最後一個容器。
- 目的地 - 明確的ID你的胸部；替換範例。 lastcontainer 和 lastobject 有不同的意義：最後打開的容器和最後使用的物件。
- 在開始之前，請確保您打開的最後一個來源是您需要的來源。攜帶不會遞歸地打開其嵌套的袋子。

```csharp
var destination = "0x40005678";
UO.EmptyContainer(500, "lastcontainer", destination);
```

### 5。目視選擇來源，提前指定目的地－腳本功能

**參數與執行流程：**

- 延遲 =350；source=0專門呼叫作用域，同時保留傳遞第三個參數的能力。
- 目的地=存放指向以前保存的箱子。選擇來源後，內容就會傳輸到那裡。
- Esc 返回已發送=0，不換行。如果儲存空間未知或不存在，則不會自動選擇另一個容器。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddObject("storage", "0x40005678");
    var sent = UO.EmptyContainer(350, 0, "storage");
    return null;
}
```
