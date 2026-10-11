[Українська](API-UO-Launch) · [Русский](RU-API-UO-Launch) · [English](EN-API-UO-Launch) · [Deutsch](DE-API-UO-Launch) · [Français](FR-API-UO-Launch) · [Italiano](IT-API-UO-Launch) · [Español](ES-API-UO-Launch) · [繁體中文](ZH-TW-API-UO-Launch) · [日本語](JA-API-UO-Launch) · [한국어](KO-API-UO-Launch)

# UO.Launch

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.Launch(object? arg0);
int UO.Launch(object? arg0, object? arg1);
int UO.Launch(object? arg0, object? arg1, object? arg2);
int UO.Launch(object? arg0, object? arg1, object? arg2, object? arg3);
```

## 參數

- `file` — 程式或文件的強制路徑/名稱；轉換為文本，外部空格被刪除。空值給出 0 和錯誤訊息。若要選擇確切的程序，請使用完整路徑；無需向檔案本身添加外部引號。
- `workingDirectory` — 進程的可選工作資料夾。如果有遺漏或空行，則取目前腳本的資料夾。如果執行時沒有這樣的資料夾，bridge 將使用客戶端的目前工作資料夾。這並不總是遊戲資料夾或EXE客戶端資料夾。
- `hidden` — 可选布尔值，默认false。 true 停用透過 OS shell 開啟並請求在沒有控制台視窗的情況下啟動；你需要一個可執行檔。 false 允许文档关联。 GUI-程式本身仍可顯示其視窗。

## 傳回值

int: 1 (true) 若 Process.Start 回傳一個進程物件；否則0（false）。在C#中檢查結果==1或結果！ =0；int 不能直接與true 比較。這不是 PID、退出程式碼或工作完成確認。如果發生異常，則輸出錯誤並回傳0。當透過已經執行的程式開啟文件時，作業系統有時不會回傳新進程：在這種情況下0並不能證明文件沒有被開啟。

## 行為

- 僅允許以指定順序重載一到四個參數。若要指定隱藏並保留預設工作資料夾，請傳遞空字串作為第三個參數。檔案/參數/workingDirectory 到文字的轉換不會事先檢查檔案是否存在。
- 預設資料夾由目前正在執行的腳本決定。當hidden=true時，先根據workingDirectory檢查相對程式路徑。部分作業系統名稱查找和關聯是特定於系統的；完整路徑消除了歧義。如果工作資料夾或程式不可用，啟動可能會失敗。
- 外部進程獨立運作。 Launch 不等待它完成，不讀取 stdout/stderr，並且在腳本停止時不會終止它。 true 隱藏是對啟動方法的請求，並不能保證任何視窗不可見。 Process物件在請求後被釋放；正在運行的程式本身繼續運作。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。打開現成的挖礦報告-直接腳本

**參數與執行流程：**

- 將現有的 loot-report.txt 放在劇本旁邊。作業系統使用分配給 .txt 的應用程式來開啟它。 Main 回傳Launch 請求的結果，而不是報告的內容，也不確認其已被讀取。

```csharp
var started = UO.Launch("loot-report.txt");
return started;
```

### 2。將帶有空格的路徑傳遞給編輯器 - 腳本函數

**參數與執行流程：**

- 資料夾和報告必須存在；用你自己的替換它們。 Chr(34) ​​在參數內用雙引號將報告的完整路徑括起來。 notepad.exe 必須可供系統存取。 false 啟用普通編輯器視窗。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var report = "C:\\UO Scripts\\loot report.txt";
    var arguments = Chr(34) + report + Chr(34);
    return UO.Launch("notepad.exe", arguments, "C:\\UO Scripts", false);
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

### 3。準備沒有控制台視窗的本機日誌清單 - 腳本類

**參數與執行流程：**

- Windows 範例執行內建的 cmd.exe。在腳本資料夾中，將建立或覆寫包含 *.logs 清單的 log-files.txt。空的第三個參數保存腳本資料夾，true隱藏控制台。 Main 中的true 表示僅啟動：文件可能尚未準備好，並且缺少 *.log 或實用程式錯誤不會更改已獲得的結果Launch。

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
        var started = UO.Launch("cmd.exe", "/d /c dir /b *.log > log-files.txt", "", true);
        if (Truth(started == 0))
        {
            return false;
        }

        return true;
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
