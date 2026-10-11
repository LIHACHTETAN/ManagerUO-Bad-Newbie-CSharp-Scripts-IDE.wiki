[Українська](API-UO-UseRec) · [Русский](RU-API-UO-UseRec) · [English](EN-API-UO-UseRec) · [Deutsch](DE-API-UO-UseRec) · [Français](FR-API-UO-UseRec) · [Italiano](IT-API-UO-UseRec) · [Español](ES-API-UO-UseRec) · [繁體中文](ZH-TW-API-UO-UseRec) · [日本語](JA-API-UO-UseRec) · [한국어](KO-API-UO-UseRec)

# UO.UseRec

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.UseRec();
```

重複保存的舊命令UO。

## 參數

沒有參數。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- TryDeserializeRecordedLegacyAction 檢查 YOKOREC1 前綴和鍵入的參數。無/無效條目 - 本機訊息，無操作。有效的條目使用已儲存的名稱和參數呼叫ExecuteLegacyManualAlias。
- replayingLegacyAction 標誌可保護重播不被寫入自身，並被清除 `finally`，即使出現錯誤也是如此。重複後條目不被刪除：UseRec可以再次呼叫。名稱/serial根據保存的類型和當前世界解析。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。
- 此條目保留參數類型 int、double、string、recursive Array 和 void。其他物件寫為文字ToString；重複時，活動物件/句柄不會恢復。
- RecordedAction是設定檔的一般狀態，recordNextLegacyAction/replayingLegacyAction是這個InjectionApiUO的私有欄位。只有此實例記錄其下一個舊呼叫。另一個腳本可以清除或重做共享寫入，但不會消耗該實例的寫入等待標誌。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 重複保存的舊命令UO。

```csharp
UO.SetRec();
UO.Light(15);
UO.UseRec();
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- TryDeserializeRecordedLegacyAction 檢查 YOKOREC1 前綴和鍵入的參數。無/無效條目 - 本機訊息，無操作。有效的條目使用已儲存的名稱和參數呼叫ExecuteLegacyManualAlias。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetRec();
    UO.Sound(0x0040);
    UO.Wait(250);
    UO.UseRec();
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- replayingLegacyAction 標誌可保護重播不被寫入自身，並被清除 `finally`，即使出現錯誤也是如此。重複後條目不被刪除：UseRec可以再次呼叫。名稱/serial根據保存的類型和當前世界解析。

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
        UO.Light(15);
        UO.UseRec();
        UO.Wait(250);
        UO.UseRec();
        return null;
    }
}
```
