[Українська](API-UO-Info) · [Русский](RU-API-UO-Info) · [English](EN-API-UO-Info) · [Deutsch](DE-API-UO-Info) · [Français](FR-API-UO-Info) · [Italiano](IT-API-UO-Info) · [Español](ES-API-UO-Info) · [繁體中文](ZH-TW-API-UO-Info) · [日本語](JA-API-UO-Info) · [한국어](KO-API-UO-Info)

# UO.Info

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.Info();
void UO.Info(object? arg0);
```

顯示有​​關載入的項目或角色的資訊：serial、graphic/type、物件的顏色、座標和屬性。

## 參數

- `object` — 特定項目/字元的序列：數字、十六進位/十進位字串、 self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus 或已儲存的名稱 AddObject。這不是 type。該物件必須已載入；行動前檢查 Exists。在無參形式中，正常過程使用 lasttarget;互動式指令提示您使用滑鼠選擇一個物件。

## 傳回值

void - 無回傳值。結果不能指定為serial、graphic/type、數量或true/false。資訊輸出到介面/日誌而不是返回到腳本。

## 行為

- 物件類型決定附加欄位：項目有Container、Layer、Amount；角色具有HP/Mana/Stamina、惡名等狀態。不可訪問的對象給出一條訊息，而不是有關另一個對象的信息。
- Info指的是物體； InfoGump/InfoGumps - 到伺服器窗口，InfoTile - 到地面/靜態。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。來自腳本的有關您自己的資訊 - 直接腳本

**參數與執行流程：**

- object=self - 自己的角色。
- 文字輸出到日誌。 Info 沒有傳回字串。

```csharp
UO.Info("self");
```

### 2。檢查命名物件 - 腳本函數

**參數與執行流程：**

- 箱子必須經由AddObject指定；這是胸部的serial。
- Exists 防止請求有關遺失物件的資訊。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("chest")))
    {
        UO.Info("chest");
    }
    else
    {
        UO.Print("Chest is not loaded");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。最後一個目標和單獨閱讀type - 場景類

**參數與執行流程：**

- 此過程中的Info() 選擇lasttarget。
- GetGraphic 分別回傳數字graphic/type。 Info本身不回傳任何內容。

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
            UO.Info();
            var graphic = UO.GetGraphic("lasttarget");
            UO.Print(UO.Int2Hex(graphic));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
