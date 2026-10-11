[Українська](API-UO-ClearClassMask) · [Русский](RU-API-UO-ClearClassMask) · [English](EN-API-UO-ClearClassMask) · [Deutsch](DE-API-UO-ClearClassMask) · [Français](FR-API-UO-ClearClassMask) · [Italiano](IT-API-UO-ClearClassMask) · [Español](ES-API-UO-ClearClassMask) · [繁體中文](ZH-TW-API-UO-ClearClassMask) · [日本語](JA-API-UO-ClearClassMask) · [한국어](KO-API-UO-ClearClassMask)

# UO.ClearClassMask

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.ClearClassMask();
int UO.ClearClassMask(object? arg0);
```

刪除目前腳本運行時的一項自訂裝置規則或所有規則。在重新配置集或停用臨時優先權之前很有用。

## 參數

- `name` — 傳遞給SetClassMask 的可選名稱。大小寫並不重要。如果沒有參數，則刪除此運行時的所有規則。這不是優先權字串：此處不允許使用“mage|tank”；一次刪除一個或不帶參數呼叫。

## 傳回值

int — 已刪除規則的數量。名字1意味著刪除，0－沒有這樣的規則。如果沒有參數，則傳回 0..N，而不是布林標誌。因此，將整體結果與 > 0 進行比較，而不是與 true 進行比較。

## 行為

- 不取消已發送的攻擊，也不停止腳本。不改变角色装备。
- 一旦刪除，下一個AttackNearest仍然不知道該名稱。也將其從classMask中刪除或重新註冊；未知的名稱會阻止所有選擇。
- 其他人的運行時間和他們的規則不受影響。對於沒有類別的常規搜尋使用 classMask=-1，不是一套空的強製衣服。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。刪除臨時類別並使用剩餘的一個 - 直接腳本

**參數與執行流程：**

- 移除不會切換武器或結束戰鬥。它只會改變進一步的分類。

```csharp
UO.SetClassMask("временный", 0x13B2);
UO.SetClassMask("основной", 0x1415);
UO.ClearClassMask("временный");
var enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "основной", true, true);
if (Truth(enemy != 0))
{
    UO.AddObject("main_enemy", enemy);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。為另一個任務重新建立所有規則 - 腳本函數

**參數與執行流程：**

- 已刪除 — 已刪除規則的數量。在同一運行時建立一個新集，無需重新啟動客戶端。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetClassMask("старый_набор", 0x13B2);
    var removed = UO.ClearClassMask();
    UO.SetClassMask("новый_набор", 0x0F50);
    var enemy = UO.AttackNearest(5, 8, -1, 4, true, -1, "новый_набор", true, true);
    if (Truth(enemy != 0))
    {
        UO.AddObject("new_enemy", enemy);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。重置規則並轉到正常的即時目標 - 場景類

**參數與執行流程：**

- 不要傳遞遠程名稱：結果將是0。 -1 僅禁用衣服；其他過濾器繼續工作。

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
        UO.SetClassMask("по_одежде", 0x13C4);
        UO.ClearClassMask();
        var classes = -1;
        var enemy = UO.AttackNearest(5, 5, -1, 4, true, -1, classes, true, true);
        if (Truth(enemy != 0))
        {
            UO.AddObject("enemy_without_classes", enemy);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
