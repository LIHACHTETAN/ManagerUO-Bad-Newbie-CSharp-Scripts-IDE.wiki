[Українська](API-UO-MassMove) · [Русский](RU-API-UO-MassMove) · [English](EN-API-UO-MassMove) · [Deutsch](DE-API-UO-MassMove) · [Français](FR-API-UO-MassMove) · [Italiano](IT-API-UO-MassMove) · [Español](ES-API-UO-MassMove) · [繁體中文](ZH-TW-API-UO-MassMove) · [日本語](JA-API-UO-MassMove) · [한국어](KO-API-UO-MassMove)

# UO.MassMove

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.MassMove();
void UO.MassMove(object? arg0);
void UO.MassMove(object? arg0, object? arg1);
void UO.MassMove(object? arg0, object? arg1, object? arg2);
void UO.MassMove(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.MassMove(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

啟用所選類型的項目的一次性批次傳輸。啟動MassMove後，用滑鼠拖曳一個適當的項目：來源容器由此確定。來自同一來源的此類其他項目將自動跟隨。第三個參數是TYPE/Graphic，而不是專案的ID。所有表格均包含等待首次人工轉帳；明確的目的地指定了它將前往的地方。

## 參數

- `delay` — 第一個參數是傳輸請求之間的延遲（以毫秒為單位），是從 0 到 2147483647 的整數。 350 表示0,35 秒。對於0，每個遊戲幀發送的下一個進位不超過一個。 GrabDelay 不新增延遲。負值會停用該模式並清除佇列；對於關閉，最好使用清晰的UO.MassMove()符號。
- `quantity` - 第二個參數是單一物品（items）的TOTAL限制，包括第一次手動傳輸。無論裡面的數量多少，一疊/一疊都被視為一件物品。 50 表示最多50 整個堆疊或50 單一項目。在此限制下堆疊不會分裂。 0 或無參數 - 所有合適的項目。不允許使用負值。
- `type` - 第三個參數是物品類型代碼（Graphic/Type），整數0..65535，例如0x0EED或字串「0x0EED」代表黃金。這不是 serial/ID，也不是名稱 AddObject。 0 或缺席由第一次手動傳輸確定類型。對於顯式類型，拖曳另一個類型不會啟動佇列；該模式繼續等待合適的項目。
- `destination` — 第四個參數是目的。箱子的序號（數字/十六進位字串）或儲存的名稱AddObject選擇容器； X/Y是其視窗內的一個地方。 backpack、self、my 選擇目前角色的背包，以及背包內的座標。 ground 或 0 選擇土地： X/Y/Z - 地圖上的絕對位置，三個參數皆為必填。 lastcontainer — 最後開啟的容器； lastobject、lasttarget、lastcorpse、finitem、laststatus 如果指向可用容器，則它們有效。 receiving和catchbag選擇已安裝的SetCatchBag容器，若未安裝則選擇背包。 self/my這裡指的是背包，雖然GetX(self)讀取角色的位置。名稱以不區分大小寫的方式進行比較；未知或尚未設定的名稱會給出錯誤，而不是將項目扔到地上。如果沒有目的地，則從第一次手動重置時就會記住該位置：您可以將樣品放在容器內或地面上。對地球來說，第一次重置的世界X/Y/Z被記住。
- `x`——第五個參數。對於容器，是容器內部的座標； -1或65535表示自動放置。對於陸地，絕對地圖座標，從0到65535。對於沒有 X/Y/Z 的表單，-1 用於明確容器中。
- `y`——第六個參數。對於容器 - 容器內部的座標，-1/65535用於自動放置；對於地面 - 絕對地圖座標0..65535。對於在明確容器中沒有座標的表單，請使用 -1。
- `z` — 第七個參數是目標高度，整數 -128..127。容器通常含有0；地面上的高度表示實際高度。在簡短的形式中，高度和 X/Y 取自手動傳輸。

## 傳回值

void：沒有價值。啟動MassMove表示開啟手動轉接等待。總行報告已發送請求的單一項目的數量，包括第一個項目。堆疊被視為一項；結果並不確認伺服器是否接受每個請求。

## 行為

- 帶有 0、1、2、3、4 和 7 參數的表單已註冊。 X/Y/Z 僅一起指定。不支援帶有 5、6 或 8 參數的表單。訂單：延誤、數量、type、目的地、x、y、z。
- 啟動 BEFORE 滑鼠捕捉模式。第一次手動傳輸被視為一項：1000 中的堆疊被完全傳輸，並且僅佔用限制 50 中的一個空間。啟用模式採用完整堆疊，無需拆分對話框。如果在包含之前獲取了堆疊的一部分，則傳輸將被拒絕：將部分放回並重新開始。
- 一次啟動是指一次手動轉移。選擇樣本後，選擇模式關閉；剩餘隊列將自動處理。從另一個腳本正常呼叫MoveItem不算手動樣本選擇。
- 比較的是 Graphic 類型。此命令中不過濾顏色。僅處理來源容器的直接內容；封閉的袋子打不開。建立隊列後出現的新項目不會加入其中。如果樣本位於地面上，則考慮捕獲半徑內相同類型的負載物體。
- 數量是請求的上限。該命令不會自動重試伺服器拒絕的傳輸。如果伺服器發生故障、目的地不可用、角色死亡或無法取得下一個物品，則操作將終止。當遊標繁忙時，隊列將等待 5 秒才能空閒。
- UO.MassMove() 關閉模式並取消剩餘隊列。 UO.TerminateAll() 離開角色也會取消它。已發送的請求不會因取消而回滾。命令返回後，隊列由客戶端執行；腳本的下一行並不意味著伺服器已經完成傳輸。
- 若要完全遷移不同類型的內容，請使用EmptyContainer。攜帶一件特定物品 - MoveItem。八個參數源、type、顏色、目的地、x、y、z、延遲指的是MoveItems，而不是MassMove。
- 正確地重複呼叫相同的命令，當模式仍在等待第一次滑鼠拖曳時，關閉等待：Deactivate MassMove/MassPriceMove 直接出現在遊戲視窗中。下一次呼叫將重新開啟該模式。第一次傳輸後，使用無參形式停止剩餘隊列。已經發送的請求不會被回滾。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。啟用滑鼠傳輸不限制數量-直接腳本

**參數與執行流程：**

- 延遲=350：接下來的請求間隔至少350毫秒。數量=0：無用戶上限。
- 不傳輸type、目的地和X/Y/Z。啟動MassMove後，將樣本從袋子拖曳到箱子中：從中取得類型和來源，目的地是從放置位置。
- 如果樣品是黃金，則移動同一原始容器中裝載的金堆。其他類型的物品仍然存在。 Print僅說明後續手動操作。

```csharp
UO.MassMove(350, 0);
UO.Print("Drag one sample item to the destination container");
```

### 2。從 100 傳送 50 整個堆疊 - 腳本函數

**參數與執行流程：**

- 延遲設定350毫秒。總計傳遞給第二個數量參數，並將整個操作 50 限制為單一項目。
- 如果來源包含相同類型的100堆疊，則50整個堆疊將被傳輸：第一個手動堆疊和另一個49。每疊可能包含不同的數量；它不會影響計數器。如果這些是單一項目，則轉移50單一項目。
- 沒有其他選項：呼叫後透過滑鼠選擇第一次捕獲和分配。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var delay = 350;
    var total = 50;
    UO.MassMove(delay, total);
    return null;
}
```

### 3。選擇黃金類型並提前設定寶箱-場景類

**參數與執行流程：**

- goldType - TYPE 金幣，而非 ID 單獨的堆疊。 AddObject將寶箱的serial保存在寶箱中；將 0x40005678 替換為您的 ID。
- 延遲=350毫秒，數量=50單一物品，type=0x0EED，目的地=寶箱。限額包含第一堆且不超過49；整件事情。
- x=-1 和 y=-1 設定自動放置在胸部，z=0。這些都是七個參數。
- 手動拖曳金幣後，隊列就會開始。他原來的包將成為來源。明確的箱子取代了滑鼠重置位置；另一種類型的項目不會啟動隊列。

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
        var goldType = "0x0EED";
        UO.AddObject("chest", "0x40005678");
        UO.MassMove(350, 50, goldType, "chest", -1, -1, 0);
        UO.Print("Now drag one gold stack from the source bag");
        return null;
    }
}
```

### 4。用滑鼠選擇一個樣本，但提前設定地面 - 直接腳本

**參數與執行流程：**

- 延遲=350毫秒，數量=0 — 所有適當的項目。 type=0 取未來手動傳輸的型別。
- 目的地 =0 表示陸地，因此給出了完整的三重 x,y,z。 GetX/GetY/GetZ 此處傳回角色的目前位置。
- 呼叫後，用滑鼠拾起並放下樣品。該命令會將其和其他匹配項傳送到指定的座標，即使滑鼠位於容器上方也是如此。伺服器檢查土地的可用性。

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
UO.MassMove(350, 0, 0, 0, x, y, z);
```

### 5。將最多十個已知類型的物品移入背包 - 腳本功能

**參數與執行流程：**

- 延遲=500 — 半秒；數量=10 - 整個操作的十個單獨的物品/堆疊。
- type=0x0F7A — 項目的圖形類型。請註明您的類型；此處不允許使用 0x40001234 形式的序號。
- 目的地=backpack — 角色的背包。座標不傳輸，所以裡面使用了x=-1，y=-1，z=0。
- 透過先手動傳輸合適的項目來選擇來源。如果來源已經是背包，請選擇不同的來源包以方便攜帶。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MassMove(500, 10, "0x0F7A", "backpack");
    UO.Print("Drag one matching item from the source chest");
    return null;
}
```

### 6。根據已放置的物品選擇箱子內的位置 - 場景類

**參數與執行流程：**

- 首先，手動將物品放置在箱子中的所需位置。第一個AddObject選擇箱子本身並將其存放在箱子中ID。第二個選擇其中的項目並將ID儲存在position_sample中。
- 容器內的項目的 GetX/GetY 傳回其在該容器內的座標。它們不依賴胸部視窗在螢幕上的位置。
- 延遲=350毫秒，數量=50整數物品，type=0由未來手動從來源轉移確定，目的地=寶箱。
- x 和 y 定義箱子內選定的位置，最後一個 z=0。 position_sample物件僅用於讀取座標；遷移的來源和類型由後續手動遷移決定。
- 對於背包，將箱子替換為backpack或self。對於陸地，使用 ground 和地圖座標，例如 UO.GetX()、UO.GetY()、UO.GetZ()，不含角色目前位置參數。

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
        UO.Print("Select the destination chest");
        UO.AddObject("chest");
        UO.Print("Select an item already at the desired position inside that chest");
        UO.AddObject("position_sample");
        var x = UO.GetX("position_sample");
        var y = UO.GetY("position_sample");
        UO.MassMove(350, 50, 0, "chest", x, y, 0);
        UO.Print("Drag one source item to start the transfer");
        return null;
    }
}
```

### 7。從箱子到地面：用滑鼠選擇一個地方－直接腳本

**參數與執行流程：**

- 延遲=350 — 後續請求之間至少有350 毫秒。數量=50 - 最多50單一物品/整個堆疊，包括樣品；這些不是來自同一堆堆疊的 50 單位。
- 啟動MassMove後，拿起打開的箱子中的物品並用滑鼠將其放在地上。其類型和原寶箱是由圖案決定的；世界 X/Y/Z 目的地將被記住在此重置的位置。
- 該箱子中剩餘的相同類型的裝載物品將被發送到地面上的同一點。嵌套袋和其他類型的內容不受影響。對於所有匹配項，將 50 替換為 0。
- MassMove沒有回傳值。模式啟用後流程結束，佇列繼續在客戶端工作。最終訊息計算發送的請求，而不是伺服器確認。若要取消剩餘佇列，請呼叫UO.MassMove()。

```csharp
UO.MassMove(350, 50);
UO.Print("Drag one item from the chest onto the ground");
```
