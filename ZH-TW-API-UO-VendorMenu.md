[Українська](API-UO-VendorMenu) · [Русский](RU-API-UO-VendorMenu) · [English](EN-API-UO-VendorMenu) · [Deutsch](DE-API-UO-VendorMenu) · [Français](FR-API-UO-VendorMenu) · [Italiano](IT-API-UO-VendorMenu) · [Español](ES-API-UO-VendorMenu) · [繁體中文](ZH-TW-API-UO-VendorMenu) · [日本語](JA-API-UO-VendorMenu) · [한국어](KO-API-UO-VendorMenu)

# UO.VendorMenu

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.VendorMenu(object? arg0);
void UO.VendorMenu(object? arg0, object? arg1);
```

使用賣家或註冊永久選單掛鉤。

## 參數

- `vendor` — 具有一個參數的表單：serial/賣家物件的別名。
- `menu` — 具有兩個參數的表單：標題和選單元素，都是文字。這是一個不同的操作；第一個參數不是serial。
- `choice` — 具有兩個參數的表單：標題和選單元素，都是文字。這是一個不同的操作；第一個參數不是serial。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 一個參數稱為橋。 UseObject。這兩個參數呼叫bridge.AddMenuHook(menu,choice,true)，其中true表示可重複的鉤子。
- 不會自動買進或賣出。選單的開啟和選擇由伺服器決定；註冊的鉤子作用於下一個符合的選單，直到被取消。
- 對於選單/選擇形式，管理者選擇第一個標題包含提示的選單，不區分大小寫； SessionMenu 選擇名稱中包含 choice 的第一個項目，也不區分大小寫。空白文字適合任何人；數位文字是名稱的片段，而不是索引。成功選擇會發送回應並關閉本地選單。一次性鉤子選擇成功後才會刪除；留下永久的鉤子。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 使用賣家或註冊永久選單掛鉤。

```csharp
if (Truth(UO.Exists("lasttarget")))
{
    UO.VendorMenu("lasttarget");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 一個參數稱為橋。 UseObject。這兩個參數呼叫bridge.AddMenuHook(menu,choice,true)，其中true表示可重複的鉤子。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.VendorMenu("Vendor", "Buy");
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 不會自動買進或賣出。選單的開啟和選擇由伺服器決定；註冊的鉤子作用於下一個符合的選單，直到被取消。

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
        UO.VendorMenu("Vendor", "Buy");
        UO.Print(UO.MenuHookPresent());
        UO.CancelMenu();
        return null;
    }
}
```
