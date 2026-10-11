[Українська](API-UO-ContainerOf) · [Русский](RU-API-UO-ContainerOf) · [English](EN-API-UO-ContainerOf) · [Deutsch](DE-API-UO-ContainerOf) · [Français](FR-API-UO-ContainerOf) · [Italiano](IT-API-UO-ContainerOf) · [Español](ES-API-UO-ContainerOf) · [繁體中文](ZH-TW-API-UO-ContainerOf) · [日本語](JA-API-UO-ContainerOf) · [한국어](KO-API-UO-ContainerOf)

# UO.ContainerOf

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
string UO.ContainerOf(object? arg0);
```

讀取該項目的直接父項。

## 參數

- `name` — 特定对象的串行/ID：int、十进制/十六进制字符串或设置别名self、backpack、lasttarget、lastobject 或名称AddObject。這不是graphic/type。

## 傳回值

「0x40001234」形式的string - 容器/角色擁有者的serial。對於地面上的物品，它是“0x00000000”或“0xFFFFFFFF”。對於未知名稱/物件或手機 - “0x00000000”。它不是容器的graphic，不是專案本身的ID，也不是嵌套包的根擁有者。

## 行為

- 讀取本地item的Container字段，無需遞歸遍歷和呼叫伺服器。在解釋空結果之前檢查Exists。 Ground 使用兩種有效的表示形式。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。找出物品的容器 - 直接腳本

**參數與執行流程：**

- 專案是找到的堆疊的serial。 type=0x0EED 僅由FindType 傳輸。
- Parent 表示實際的背包，而不是包含背包的角色。

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    var parent = UO.ContainerOf(item);
    UO.Print(Convert.ToString(parent));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。找出背包的主人——腳本函數

**參數與執行流程：**

- 爭論的焦點是背包本身。
- 裝備背包的父級將是角色的serial。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bag = UO.GetSerial("backpack");
    if (Truth(UO.Exists(bag)))
    {
        UO.Print(Convert.ToString(UO.ContainerOf(bag)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。檢查地面物品 - 腳本類

**參數與執行流程：**

- GetContent("ground") 給出容器外的 ID 物品。
- 土地的兩種表述都是有效的。沒有 Exists 的空父級不足以推斷項目的位置。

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
        var items = UO.GetContent("ground");
        if (Truth(ArrayLength(items) > 0))
        {
            var item = items[0];
            if (Truth(UO.Exists(item)))
            {
                UO.Print(Convert.ToString(UO.ContainerOf(item)));
            }
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
