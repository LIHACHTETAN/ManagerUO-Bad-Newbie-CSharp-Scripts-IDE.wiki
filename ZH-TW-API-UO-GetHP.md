[Українська](API-UO-GetHP) · [Русский](RU-API-UO-GetHP) · [English](EN-API-UO-GetHP) · [Deutsch](DE-API-UO-GetHP) · [Français](FR-API-UO-GetHP) · [Italiano](IT-API-UO-GetHP) · [Español](ES-API-UO-GetHP) · [繁體中文](ZH-TW-API-UO-GetHP) · [日本語](JA-API-UO-GetHP) · [한국어](KO-API-UO-GetHP)

# UO.GetHP

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.GetHP();
int UO.GetHP(object? arg0);
```

從本機模型讀取目前的運行狀況。

## 參數

- `ObjID` — 所示形式的可選物件：serial 由數字/十六進位字串、self、lasttarget 或註冊名稱 AddObject。這不是type。没有争论，请阅读self。某些形式的未知文字會導致轉換錯誤；打電話前檢查名字。
- `id` — 所示形式的可選物件：serial 由數字/十六進位字串、self、lasttarget 或註冊名稱 AddObject。這不是type。没有争论，请阅读self。某些形式的未知文字會導致轉換錯誤；打電話前檢查名字。

## 傳回值

int 是「Hits」欄位的值，不是百分比，也不是bool。 0 可以是實值或缺失資料的指示。零最大值不能用作除數。對別人的mobile來說，其意義可能是未知的。 HP/HitsMax 可能包含相對伺服器比例而不是精確點。 HP=0並不能證明死亡；為此有Dead/IsDead。

## 行為

- 該命令不會開啟狀態，也不會請求伺服器更新。客户端只读取已经加载的数据。不改变特性，也不发送数据包。
- 結果是單獨閱讀。从Exists到下一个挑战，世界可能会发生变化；多个查询不形成原子快照。
- 讀取物件時，World.Get 會拒絕缺少的或 IsDestroyed 並產生 0。 HP/HitsMax從實體中讀取，包括具有這些欄位的項目； Mana/Stamina - 僅適用於行動裝置。沒有爭論，請閱讀self。不帶參數的同名變體不一定有ID的變體：請參閱簽名。
- 對於遺失或損壞的 Player，不帶參數的讀取也會回傳 0。這適用於直接 Mana/Stamina 及其最大值，而不僅僅是透過 World.Get 的表格。存在的死亡角色可以保留價值。

## 範例.csx

```csharp
int hp = UO.GetHP();
UO.Print($"HP = {hp}");
```

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。列印你的角色的值 - 直接腳本

**參數與執行流程：**

- 不帶參數的呼叫讀取為self。 value 儲存一個數字，Convert.ToString 僅將其轉換為訊息。

```csharp
var value = UO.GetHP();
UO.Print("GetHP: " + Convert.ToString(value));
```

### 2。在檢查或計算中應用值 - 腳本函數

**參數與執行流程：**

- 顯示該欄位應用的閾值或計算。條件中的數字是範例設置，而不是伺服器限制。在除以最大值之前，檢查其正值。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetHP();
    var maximum = UO.GetMaxHP();
    if (Truth(maximum > 0) && Truth(value * 100 / maximum < 50))
    {
        UO.Print("Health below half of the known maximum");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完整的輔助函數ReadValue - 腳本類

**參數與執行流程：**

- lasttarget — 先前選擇的物件； Exists 檢查可用性。 obj 是ReadValue 的唯一參數。此函數傳回命令編號不變，並且是完整給出的。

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var value = ReadValue("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadValue(dynamic obj)
    {
        return UO.GetHP(obj);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
