[Українська](API-UO-ApiParameterExists) · [Русский](RU-API-UO-ApiParameterExists) · [English](EN-API-UO-ApiParameterExists) · [Deutsch](DE-API-UO-ApiParameterExists) · [Français](FR-API-UO-ApiParameterExists) · [Italiano](IT-API-UO-ApiParameterExists) · [Español](ES-API-UO-ApiParameterExists) · [繁體中文](ZH-TW-API-UO-ApiParameterExists) · [日本語](JA-API-UO-ApiParameterExists) · [한국어](KO-API-UO-ApiParameterExists)

# UO.ApiParameterExists

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.ApiParameterExists(object? arg0);
```

檢查運行時值或命名物件是否已註冊。

## 參數

- `name` - 強制 string：確切的註冊名稱，而不是呼叫表達式。大小寫和邊緣空間並不重要； UO。不會自動新增。空的或未知的名稱給出0。不考慮用戶過程。

## 傳回值

若註冊存在則int1，否則0。與 true/false 或 1/0 的比較是可以接受的。結果並不確認遊戲物件的存在、操作的成功或伺服器的解析。

## 行為

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。 UO.ApiParameterExists - 1 - 直接脚本

**參數與執行流程：**

- 第一個範例使用顯式 UO 測試遊戲名稱。並返回1。正在測試的確切名稱以及需要時的參數數量在呼叫中可見。

```csharp
return UO.ApiParameterExists("UO.GetHP");
```

### 2。 UO.ApiParameterExists — 2 — 腳本函數

**參數與執行流程：**

- 第二個範例測試 C# 或儲存參數選擇器。 Int(value)存在，Int()不存在；backpack是一個選擇器。腳本根據顯示的呼叫傳回1或「1:0」。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var name = "backpack";
    return UO.ApiParameterExists(name);
    return null;
}
```

### 3。 UO.ApiParameterExists - 3 - 場景類

**參數與執行流程：**

- 第三個範例包含完整的輔助函數。它將刪除的簡短形式或不受支援的數量與可用形式進行比較。參數名稱、第一、第二和計數傳遞名稱/計數不變。呼叫檢查的結果是0，值檢查的結果是0:1。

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
        return CompareNames("GetHP", "UO.GetHP");
        return null;
    }

    dynamic CompareNames(dynamic first, dynamic second)
    {
        return Convert.ToString(UO.ApiParameterExists(first)) + ":" + Convert.ToString(UO.ApiParameterExists(second));
    }
}
```
