[Українська](API-UO-ClearBadObjectList) · [Русский](RU-API-UO-ClearBadObjectList) · [English](EN-API-UO-ClearBadObjectList) · [Deutsch](DE-API-UO-ClearBadObjectList) · [Français](FR-API-UO-ClearBadObjectList) · [Italiano](IT-API-UO-ClearBadObjectList) · [Español](ES-API-UO-ClearBadObjectList) · [繁體中文](ZH-TW-API-UO-ClearBadObjectList) · [日本語](JA-API-UO-ClearBadObjectList) · [한국어](KO-API-UO-ClearBadObjectList)

# UO.ClearBadObjectList

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.ClearBadObjectList();
```

刪除目前運行時由SetBadObject新增的所有type/hue/半徑規則。

## 參數

沒有參數。

## 傳回值

void - 無回傳值。使用單獨的線路撥打電話；它不是 true/false 或步數。

## 行為

- 沒有參數。當列表為空時再次呼叫是安全的。
- 不清潔SetBadLocation或移除自然障礙物。新的移動或路徑請求使用已清除的清單；先前啟動的路線會儲存自己的快照。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。重設專案規則 - 直接腳本

**參數與執行流程：**

- 沒有爭論；通話記錄在單獨的線路上。
- 沒有結果true/false，也沒有刪除的規則數。

```csharp
UO.ClearBadObjectList();
```

### 2。替換規則集 - 腳本函數

**參數與執行流程：**

- 清除後，只加入任意顏色的type=0x398C。
- Radius=2 排除下一條路線中適當物品周圍的 5×5 正方形。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, -1, 2);
    return null;
}
```

### 3。完全重置應用程式禁止後重新計算路徑 - 腳本類

**參數與執行流程：**

- 這兩個列表是獨立的：呼叫兩個命令來重置兩者。
- 東邊的三個方塊是目標的一個例子。保留地圖通行性、海拔高度和搜尋限制；空數組仍然是有效結果。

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
        UO.ClearBadObjectList();
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), true, 0);
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
