[Українська](API-UO-TargetToObject) · [Русский](RU-API-UO-TargetToObject) · [English](EN-API-UO-TargetToObject) · [Deutsch](DE-API-UO-TargetToObject) · [Français](FR-API-UO-TargetToObject) · [Italiano](IT-API-UO-TargetToObject) · [Español](ES-API-UO-TargetToObject) · [繁體中文](ZH-TW-API-UO-TargetToObject) · [日本語](JA-API-UO-TargetToObject) · [한국어](KO-API-UO-TargetToObject)

# UO.TargetToObject

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.TargetToObject(object? objID);
```

立即回應已經活動的伺服器目標serial物件。

## 參數

- `objID` — Serial/ID 項目或字元、數字或十六進位/十進位字串， self/backpack/lasttarget/lastobject 或已儲存的名稱 AddObject。這不是 type。在對命名物件進行操作之前，請檢查 Exists;未解析的別名給出 serial 0.

## 傳回值

void - 無回傳值。使用單獨的線路撥打電話；請勿用作 true/false、serial 或 type。元資料object？對於相容的形式不會改變實際結果void。

## 行為

- 如果沒有活動伺服器遊標，它不會執行任何操作，也不會建立延遲回應。初步準備，請使用WaitTargetObject/WaitTargetTile/WaitTargetXYZ。
- 本地ClientRequest*和其他回調瞄準點不由此指令處理。
- 伺服器判斷目標是否有效。對於記憶體不足的 serial，發送 ID 時圖形/座標欄位為零。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.TargetToObject");
UO.TargetToObject("self");
```

### 1。回覆開眼界-直接腳本

**參數與執行流程：**

- 參數定義角色本身。
- 沒有任何內容添加到未來範圍隊列中。

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToObject("self");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。首先等待視線-腳本功能

**參數與執行流程：**

- 3000 — 最長等待時間（以毫秒為單位）；請求視線的動作必須事先執行。
- 僅在視線出現後才呼叫命令；遊戲操作可能會因伺服器故障而結束。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.WaitForTarget(3000)))
    {
        UO.TargetToObject("self");
    }
    else
    {
        UO.Print("Target timeout");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。檢查延遲回應 - 腳本類

**參數與執行流程：**

- CancelTarget 關閉舊的視線並清理隊列。
- 如果沒有新的範圍，挑戰就不會產生預期。隊列輸出保持0，除非另一個腳本已更改它。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.CancelTarget();
        UO.TargetToObject("self");
        UO.Print("Queued: " + Convert.ToString(UO.IsWaitTargetActive()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

### `UO.TargetToObject(objID)` — `UO.TargetToObject(Any)`

**參數:** `objID` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-A#helper-a5d9c9fbd6ef904b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetToObject`](ZH-TW-Runtime-Helpers-A#helper-a85a2a8befb4e862): `bridge.TargetToObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "targettoobject": bridge.TargetToObject(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
