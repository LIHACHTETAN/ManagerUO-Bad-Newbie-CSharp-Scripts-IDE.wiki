[Українська](API-UO-ClientProfilePath) · [Русский](RU-API-UO-ClientProfilePath) · [English](EN-API-UO-ClientProfilePath) · [Deutsch](DE-API-UO-ClientProfilePath) · [Français](FR-API-UO-ClientProfilePath) · [Italiano](IT-API-UO-ClientProfilePath) · [Español](ES-API-UO-ClientProfilePath) · [繁體中文](ZH-TW-API-UO-ClientProfilePath) · [日本語](JA-API-UO-ClientProfilePath) · [한국어](KO-API-UO-ClientProfilePath)

# UO.ClientProfilePath

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
string UO.ClientProfilePath();
```

傳回目前客戶端設定檔目錄。

## 參數

沒有參數。

## 傳回值

string — 目錄路徑。它不是bool，不是數組，也不是ID。空路徑表示該值不可用；不要將其用作預設的當前工作資料夾。

## 行為

- 讀取ProfileManager.ProfilePath；如果尚未選擇配置文件，則返回空字串。通話本身不會建立設定文件，也不會傳輸設定。
- 此命令僅讀取路徑，不開啟、建立或儲存任何內容。不應假定尾部分隔符號；如果需要，幫助器範例會新增它。
- 名稱是遊戲/客戶端名稱API，拼寫為UO。 ClientPath 返回客戶端目錄，ClientProfilePath 返回活動設定檔目錄。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。讀取路徑-直接腳本

**參數與執行流程：**

- 沒有爭論。資料夾 - 字串；空值單獨處理。

```csharp
var folder = UO.ClientProfilePath();
if (Truth(folder == ""))
{
    UO.Print("Folder is not available");
    return null;
}
UO.Print(folder);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。將客戶端資料夾與設定檔資料夾進行比較 - 腳本功能

**參數與執行流程：**

- 這些資料夾有不同的用途。該腳本輸出這兩行，而不更改配置或設定檔。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var client = UO.ClientPath();
    var profile = UO.ClientProfilePath();
    UO.Print("Client: " + client);
    if (Truth(profile == ""))
    {
        UO.Print("No current profile");
    }
    else
    {
        UO.Print("Profile: " + profile);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。用於建立檔案路徑的完整功能 - 腳本類

**參數與執行流程：**

- ChildPath 完整顯示：folder 是結果目錄，leaf 是檔案名稱。這是給定名稱的字串連接，而不是通用路徑規範化器。
- 檔案未被建立或讀取；首先，您可以檢查結果字串。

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
        var folder = UO.ClientProfilePath();
        var filePath = ChildPath(folder, "sample.json");
        if (Truth(filePath != ""))
        {
            UO.Print("Example path: " + filePath);
        }

        return null;
    }

    dynamic ChildPath(dynamic folder, dynamic leaf)
    {
        if (Truth(folder == ""))
        {
            return "";
        }

        var last = Right(folder, 1);
        if (Truth(last == "/") || Truth(last == "\\"))
        {
            return folder + leaf;
        }

        return folder + "/" + leaf;
    }

    string Right(object? value, int count)
    {
        string text = Convert.ToString(value) ?? "";
        return text[Math.Max(0, text.Length - count)..];
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
