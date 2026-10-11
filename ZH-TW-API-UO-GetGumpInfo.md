[Українська](API-UO-GetGumpInfo) · [Русский](RU-API-UO-GetGumpInfo) · [English](EN-API-UO-GetGumpInfo) · [Deutsch](DE-API-UO-GetGumpInfo) · [Français](FR-API-UO-GetGumpInfo) · [Italiano](IT-API-UO-GetGumpInfo) · [Español](ES-API-UO-GetGumpInfo) · [繁體中文](ZH-TW-API-UO-GetGumpInfo) · [日本語](JA-API-UO-GetGumpInfo) · [한국어](KO-API-UO-GetGumpInfo)

# UO.GetGumpInfo

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.GetGumpInfo(object? arg0);
```

傳回單一伺服器口令的識別碼和元素的一致快照。

## 參數

- `GumpIndex` — 強制 int — 活動伺服器口令的索引，從 0 到 GetGumpsCount()-1。這不是 GumpID/serial。負數和列表外的索引無效。開啟、關閉和重新排序視窗可以更改索引；行動前檢查GetGumpID/GetGumpSerial。

## 傳回值

陣列 - 正好五個元素： [0] int serial; [1] int GumpID; [2] Array<string> 非空文本； [3] Array<string> 常規按鈕的描述； [4] Array<string> 所有生命元素的描述，包括嵌套的元素。此腳本無效/關閉或忽略的 Gump 會產生一個空數組 []. ID 最高有效位元表示為負數 int。空文本數組本身並不意味著沒有視窗。

## 行為

- 與活動伺服器 Gump 一起使用。背包、地圖、設定等本地視窗不包含在此列表中。一次呼叫讀取遊戲執行緒中的資料；不同的呼叫可能會看到列表的不同狀態。
- 整個快照在一個遊戲執行緒請求中複製。返回後更改/關閉視窗不會更改已儲存的陣列。
- 控制描述指示類型、頁碼、ID、X/Y、尺寸。按鈕還包含 ButtonID、action、toPage 和 graphic；開關 - ID，選中，非活動/活動。文字可以包含空格和=；字串不能無條件地被空格解析。
- AddGumpIgnoreByID/AddGumpIgnoreBySerial隱藏目前腳本中僅此一次讀取的結果； ClearGumpsIgnore 刪除這些過濾器。 GetGumpsCount不減少。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。閱讀ID - 直接腳本

**參數與執行流程：**

- GumpIndex=0 — 第一台伺服器阿甘。長度檢查可保護對缺失視窗欄位的存取。
- 訊息[0] — serial，訊息[1] — GumpID；兩者屬於同一錄音。

```csharp
var info = UO.GetGumpInfo(0);
if (Truth(ArrayLength(info) == 5))
{
    UO.Print("Serial=" + Hex(info[0]));
    UO.Print("GumpID=" + Hex(info[1]));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。列出真實的 ButtonID - 腳本函數

**參數與執行流程：**

- info[3] — 按鈕描述陣列；該行中的 ButtonID 欄位指定回應的 ID。 i 只是行索引，而不是 ButtonID。
- 單選按鈕是單選按鈕，出現在 info[4] 中，而不是出現在常規按鈕清單中。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var info = UO.GetGumpInfo(0);
    if (Truth(ArrayLength(info) == 5))
    {
        var buttons = info[3];
        var i = 0;
        while (Truth(i < ArrayLength(buttons)))
        {
            UO.Print(buttons[i]);
            i = i + 1;
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。儲存文字直到關閉 - 腳本類

**參數與執行流程：**

- info[2] - 文字副本。僅允許關閉非抑制視窗NoClose。
- 關閉不會清除已儲存的文字；對於現有視窗來說，空白文字陣列也是可以接受的。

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            var texts = info[2];
            UO.CloseSimpleGump(0);
            if (Truth(ArrayLength(texts) > 0))
            {
                UO.Print(texts[0]);
            }
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
