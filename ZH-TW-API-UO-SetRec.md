[Українська](API-UO-SetRec) · [Русский](RU-API-UO-SetRec) · [English](EN-API-UO-SetRec) · [Deutsch](DE-API-UO-SetRec) · [Français](FR-API-UO-SetRec) · [Italiano](IT-API-UO-SetRec) · [Español](ES-API-UO-SetRec) · [繁體中文](ZH-TW-API-UO-SetRec) · [日本語](JA-API-UO-SetRec) · [한국어](KO-API-UO-SetRec)

# UO.SetRec

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.SetRec();
```

準備記錄下一個舊命令UO。

## 參數

沒有參數。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- ExecuteLegacyManualAlias 清除狀態。 RecordedAction 並設定 recordNextLegacyAction=true。下次呼叫同一個遺留排程器（SetRec/UseRec 除外）時，會在執行指令之前先序列化名稱和參數，然後清除標誌。
- 這不會記錄所有滑鼠操作、任何 UO getter 或伺服器事件。僅重複來自支援的舊版調度程序的一個命令。舊的保存會立即被刪除。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。
- 此條目保留參數類型 int、double、string、recursive Array 和 void。其他物件寫為文字ToString；重複時，活動物件/句柄不會恢復。
- RecordedAction是設定檔的一般狀態，recordNextLegacyAction/replayingLegacyAction是這個InjectionApiUO的私有欄位。只有此實例記錄其下一個舊呼叫。另一個腳本可以清除或重做共享寫入，但不會消耗該實例的寫入等待標誌。
- 只有 SetRec() 被註冊，嚴格不帶參數。它立即清除RecordedAction，因此在該實例寫入後續遺留操作之前，remain() 會傳回0；啟用寫入等待本身不會建立已儲存的操作。 keep() 只讀取並且不消耗等待標誌。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 準備記錄下一個舊命令UO。

```csharp
UO.SetRec();
UO.Light(15);
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ExecuteLegacyManualAlias 清除狀態。 RecordedAction 並設定 recordNextLegacyAction=true。下次呼叫同一個遺留排程器（SetRec/UseRec 除外）時，會在執行指令之前先序列化名稱和參數，然後清除標誌。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetRec();
    UO.Sound(0x0040);
    UO.UseRec();
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 這不會記錄所有滑鼠操作、任何 UO getter 或伺服器事件。僅重複來自支援的舊版調度程序的一個命令。舊的保存會立即被刪除。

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
        UO.SetRec();
        UO.TextPrint("This is not a legacy recording route");
        UO.Light(15);
        UO.UseRec();
        return null;
    }
}
```
