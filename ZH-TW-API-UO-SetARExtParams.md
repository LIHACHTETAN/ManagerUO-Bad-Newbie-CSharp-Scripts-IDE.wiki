[Українська](API-UO-SetARExtParams) · [Русский](RU-API-UO-SetARExtParams) · [English](EN-API-UO-SetARExtParams) · [Deutsch](DE-API-UO-SetARExtParams) · [Français](FR-API-UO-SetARExtParams) · [Italiano](IT-API-UO-SetARExtParams) · [Español](ES-API-UO-SetARExtParams) · [繁體中文](ZH-TW-API-UO-SetARExtParams) · [日本語](JA-API-UO-SetARExtParams) · [한국어](KO-API-UO-SetARExtParams)

# UO.SetARExtParams

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.SetARExtParams();
void UO.SetARExtParams(object? arg0);
void UO.SetARExtParams(object? arg0, object? arg1);
void UO.SetARExtParams(object? arg0, object? arg1, object? arg2);
```

指定分片清單中的伺服器和用於後續登入的字元。當腳本需要由同一帳戶的某個角色重新連結時很有用。

## 參數

- `ShardName` — 登入清單中伺服器的選用顯示名稱，而非 IP 或連接埠。目前 ShardName 取空值或缺失值。邊緣周圍的空白被刪除。
- `CharName` - 現有帳戶角色的可選名稱。若已知，空值或缺失值的名稱為 self。這是名稱，不是槽號或serial；非空名稱優先於設定檔槽。
- `UseAtEveryConnect` - 可選標誌：預設為false/0 - 一次性選擇；true/1 或其他非零整數 - 儲存選擇以供將來在此會話中登入。

## 傳回值

void - 沒有值。這是設定下一個輸入，而不是確認角色的連接或存在。

## 行為

- 在管理器中，隨機數在失敗的網路嘗試中保存，並且僅在進入世界後才被消耗。下一次連線將返回設定檔設定。持久選擇將持續到新設定或會話擁有者結束為止；管理員設定檔不會被覆蓋。登入時的新設定適用於下次登錄，並且在目前登入完成後不會遺失。
- 在單獨的圖形客戶端中，伺服器儲存為LastServerName，角色儲存為LastCharacterManager。成功登入後，該角色也將成為最後使用的角色：可處置並不意味著自動返回前一個角色。永久覆蓋存在於目前進程中。
- 該命令本身不會啟用自動重新連接，也不會中斷連接。為此，分別使用 SetARStatus、Connect 和 Disconnect。名稱必須出現在伺服器清單中；比較不區分大小寫。如果在管理員中停用自動字元輸入，則仍保留手動選擇。離線時可能無法辨識名稱 self：明確指定名稱。此指令不會改變帳號、密碼、IP、連接埠和加密方式；沒有可用目前名稱的空值不會清除先前設定的選擇。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。 SetARExtParams - 1 - 直接脚本

**參數與執行流程：**

- 第一個範例僅適用於線上。兩個空白行採用目前名稱； true 儲存它們以供重複登錄，SetARStatus(true) 啟用自動重新連接策略。不會立即重新連線。

```csharp
if (!(Truth(UO.Connected())))
{
    return null;
}
UO.SetARExtParams("", "", true);
UO.SetARStatus(true);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。 SetARExtParams — 2 — 腳本函數

**參數與執行流程：**

- 僅當該名稱位於真實的 GetCharsListForShard 中時，第二個範例才選擇範例字元。此數組的索引為0； ToLowerInvariant 以不區分大小寫的方式比較名稱。 false表示一次輸入成功，配置後自動重連，呼叫Disconnect。將名稱替換為您的名稱。如果沒有名稱，則保留連線。自動暫停可能會延遲返回，直到連線恢復。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (!(Truth(UO.Connected())))
    {
        return null;
    }

    var wanted = "Example Character";
    var names = UO.GetCharsListForShard();
    var i = 0;
    while (Truth(i < ArrayLength(names)))
    {
        if (Truth(Convert.ToString(names[i]) == Convert.ToString(wanted)))
        {
            UO.SetARExtParams("", names[i], false);
            UO.SetARStatus(true);
            UO.Disconnect();
            return null;
        }

        i += 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。 SetARExtParams - 3 - 場景類

**參數與執行流程：**

- 第三個範例是從執行的離線腳本啟動的。明確指定範例碎片和範例字元；將其替換為真實姓名。 true 保留選擇，SetARStatus 中的 false 停用自動重試，Connect 要求一個輸入。您需要儲存的帳戶詳細資料。 Connect 不會等待世界準備好；而是會等待世界準備好。自動暫停的腳本在不恢復的情況下不會到達這些行。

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
        if (Truth(UO.Connected()))
        {
            return null;
        }

        UO.SetARExtParams("Example Shard", "Example Character", true);
        UO.SetARStatus(false);
        UO.Connect();
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
