[Українська](API-UO-SetBadLocation) · [Русский](RU-API-UO-SetBadLocation) · [English](EN-API-UO-SetBadLocation) · [Deutsch](DE-API-UO-SetBadLocation) · [Français](FR-API-UO-SetBadLocation) · [Italiano](IT-API-UO-SetBadLocation) · [Español](ES-API-UO-SetBadLocation) · [繁體中文](ZH-TW-API-UO-SetBadLocation) · [日本語](JA-API-UO-SetBadLocation) · [한국어](KO-API-UO-SetBadLocation)

# UO.SetBadLocation

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.SetBadLocation(object? arg0, object? arg1);
```

將 X/Y 加入以下路線 MoveXY、NewMoveXY、MoveXYZ、PMove 和請求 GetPathArray/GetPathArray3D 的禁止單元格清單中。

## 參數

- `X` — 排除單元格的世界 X。
- `Y` — 排除單元格的世界 Y。

## 傳回值

void - 無回傳值。使用單獨的線路撥打電話；它不是 true/false 或步數。

## 行為

- 鑰匙由X/Y、無卡和Z組成。座標必須是0..65535以內的整數；超出範圍會導致腳本錯誤。
- 禁止適用於呼叫腳本的運行時。新的路由或請求會收到它的快照。已運行的路線會保存其快照，包括內部重新計算。更改清單後，開始新的路線。
- 這不是地圖更改：正常的手動移動和其他運行路線不會受到此禁令。你可以離開原來的方塊，即使它被標記為禁止。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。從計算中排除相鄰單元格 - 直接腳本

**參數與執行流程：**

- X/Y - 角色東邊的儲存格。
- 如果可以遍歷，則返回另一個完整路徑；角色不動。

```csharp
UO.SetBadLocation(UO.GetX() + 1, UO.GetY());
var path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), true, 0);
UO.Print(Convert.ToString(ArrayLength(path)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2。新增兩個單元格 - 腳本函數

**參數與執行流程：**

- 每次呼叫都會新增一對 X/Y。
- 重複一對不會產生第二個單獨的禁令； Z 不是參數。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetBadLocation(1445, 1690);
    UO.SetBadLocation(1445, 1691);
    return null;
}
```

### 3。在相鄰單元格中設置已知障礙 - 場景類

**參數與執行流程：**

- 將座標替換為真正無法通過的單元格。該命令設定本地路線數據，並且不會在世界中創建物件。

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
        int x = UO.GetX() + 1;
        int y = UO.GetY();
        UO.SetBadLocation(x, y);
        UO.Print($"Marked known blocked location: {x},{y}");
        return null;
    }
}
```
