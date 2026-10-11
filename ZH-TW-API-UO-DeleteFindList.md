[Українська](API-UO-DeleteFindList) · [Русский](RU-API-UO-DeleteFindList) · [English](EN-API-UO-DeleteFindList) · [Deutsch](DE-API-UO-DeleteFindList) · [Français](FR-API-UO-DeleteFindList) · [Italiano](IT-API-UO-DeleteFindList) · [Español](ES-API-UO-DeleteFindList) · [繁體中文](ZH-TW-API-UO-DeleteFindList) · [日本語](JA-API-UO-DeleteFindList) · [한국어](KO-API-UO-DeleteFindList)

# UO.DeleteFindList

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.DeleteFindList(object? arg0);
void UO.DeleteFindList(object? arg0, object? arg1);
void UO.DeleteFindList(object? arg0, object? arg1, object? arg2);
```

刪除與指定清單、list/type或list/type/color前綴相符的所有定義。允許您刪除一種類型的項目或特定的hue，同時保留其餘的設定規則。

## 參數

- `list` — 規則集的名稱，例如「loot」。傳遞不帶 | 的字串：此字元用作記錄內的分隔符號。該名稱不區分大小寫。這不是 serial 容器或找到的項目數組。
- `type` - 某項目或 body mobile 的圖形/type，而非其 serial。通常為int0..65535，包括0x0EED； -1或0xFFFF表示搜尋時任意type。為每個條目提供一個值。透過單獨的呼叫添加多種類型。刪除時，比較欄位文字；跳過會刪除所有名稱條目。
- `color` — 物體/物體的色調，而非 RGB。 int0..65535; 0 - 常規 hue 0、-1 或 0xFFFF - 任意。在AddFindList中，搜尋時跳過顏色意味著任意hue。對於刪除，這是一個文字字段，而不是通配符：-1 僅刪除明確儲存的 -1 的條目。忽略顏色會刪除所有清單/type 條目，無論hue 為何。

## 傳回值

void：無回傳值。不要將呼叫分配給變量，也不要在 true/1 上測試它。定義的狀態可以推斷UO.InfoFindList()；搜尋本身是透過UO.FindList()單獨啟動的。

## 行為

- 定义处于给定脚本运行时的状态。獨立的其他運行時有自己的一套；關閉IDE視窗不會清除這些規則。這不是設定檔或全域遊戲物件列表。
- AddFindList 將條目追加到最後；重複的內容不會被刪除。若要重新配置您的套件，請先呼叫 ClearFindList(“name”)。更改定義不會清除已收到的FindItem/FindCount/GetFoundItems。
- 此記錄儲存文字欄位。數位文字0x0EED儲存為“3821”，字串“0x0EED”儲存為“0x0EED”。搜尋將兩個選項轉換為數字，DeleteFindList 比較儲存的文字。新增和刪除時使用相同的形式。
- FindList 中的未知名稱不是空的註冊集：引擎嘗試將其解析為數字類型清單。非數字名稱會導致轉換錯誤。刪除最後一個條目後，在搜尋該名稱之前建立新集。
- DeleteFindList(list,type,-1) 不會刪除二參數記錄 AddFindList(list,type)：它沒有第三個欄位。匹配的重複項全部刪除；不存在的匹配不會改變任何事情。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。排除同一類型的所有顏色 - 直接腳本

**參數與執行流程：**

- 兩個參數刪除兩個黃金條目：任何hue和hue0x0044。

```csharp
UO.ClearFindList("loot");
UO.AddFindList("loot", 0x0EED, -1);
UO.AddFindList("loot", 0x0EED, 0x0044);
UO.AddFindList("loot", 0x0F7A);
UO.DeleteFindList("loot", 0x0EED);
var found = UO.FindList("loot", "backpack");
if (Truth(found != ""))
{
    UO.AddObject("remaining_supply", found);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。只刪除一個hue - 腳本函數

**參數與執行流程：**

- 三個參數：顏色、graphic金色、特定hue。剩下的就是hue0。在其他集合中，這個graphic不會被刪除。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearFindList("colors");
    UO.AddFindList("colors", 0x0EED, 0);
    UO.AddFindList("colors", 0x0EED, 0x0044);
    UO.DeleteFindList("colors", 0x0EED, 0x0044);
    UO.InfoFindList();
    return null;
}
```

### 3。刪除整個集並建立替換 - 腳本類

**參數與執行流程：**

- 一個參數會刪除所有舊條目。如果規則是由「0x0190」行指定的，則刪除同一行的規則或按名稱刪除該群組。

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
        UO.AddFindList("old", 0x0190);
        UO.AddFindList("old", 0x0191);
        UO.DeleteFindList("OLD");
        UO.AddFindList("new_watch", 0x0190, -1);
        UO.AddFindList("new_watch", 0x0191, -1);
        UO.InfoFindList();
        return null;
    }
}
```
