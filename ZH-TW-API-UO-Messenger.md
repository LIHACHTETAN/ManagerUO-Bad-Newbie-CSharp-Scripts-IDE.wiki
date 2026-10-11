[Українська](API-UO-Messenger) · [Русский](RU-API-UO-Messenger) · [English](EN-API-UO-Messenger) · [Deutsch](DE-API-UO-Messenger) · [Français](FR-API-UO-Messenger) · [Italiano](IT-API-UO-Messenger) · [Español](ES-API-UO-Messenger) · [繁體中文](ZH-TW-API-UO-Messenger) · [日本語](JA-API-UO-Messenger) · [한국어](KO-API-UO-Messenger)

# UO.Messenger

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.Messenger(object? arg0);
```

建立用於文字通知和接收 Telegram、Discord 或 Viber 訊息的物件。例如，腳本可以發出資源收集結束的訊號或檢查來自預先指定使用者的停止請求。創建物件尚未連接機器人，也不會發送任何內容。

## 參數

- `provider` - string：「電報」、「不和諧」或「viber」；情況並不重要。其他值會導致錯誤。

## 傳回值

對象Messenger。這不是bool，也不是ID。该对象中的ID消息、发件人和聊天始终为string：将它们与字符串进行比较，不要通过Convert.ToInt32/Convert.ToDouble进行转换。

## 行為

- `Provider() → string`； `Connected() → 1/0` (true/false)：供應商和上次授權檢查的結果。 Connected 不保證此時的網路可用性。
- `Connect(token) → null`：檢查機器人令牌； `ConnectFromFile(path) → null`：從文件中讀取 UTF-8 令牌，最多 1024 位元組。相對路徑是根據目前的腳本資料夾計算。重新連接需要Disconnect。錯誤可以透過 Try/Catch 捕獲。
- `Disconnect() → null`：停止本地接收，清除token和遊標；可以再次連接該物件。 `Dispose() → null`：完全關閉物件。
- `SendMessage(text, recipient) → string`：ID收到訊息。參數 - 文字和字串聊天 ID Telegram、頻道 ID Discord 或 ID Viber 訂閱者。長度限制：分別為4096/2000/7000；還有 Viber JSON ≤30000 位元組。禁止使用空白文字。 Discord 不會提及每個人/角色。
- `WatchChannel(channelId) → null`：Discord，记住当前的最后一条消息并只读取后续消息。 `WatchChannel(channelId, afterMessageId) → null`：在给定字符串ID之后开始； “0”包含历史。每個物件最多 32 個通道。
- `Receive(timeoutSeconds) → Array`；`Receive()`：0超時。範圍0..20秒；空數組意味著沒有可用的簡訊。 Telegram 使用 long 輪詢，Discord 輪詢選定的頻道，Viber 讀取 webhook 隊列。網路請求最多可能需要 30 秒。
- 每個MessengerMessage：`Id()`、`SenderId()`、`SenderName()`、`ChatId()`、`Text()` → string。來自某個頻道的 Telegram 貼文可能沒有 SenderId。來自機器人的附件、非文字事件和 Discord 訊息將不會被傳回。
- `RetryAfter() → int`：限制服務後等待多少秒。在此期限到期之前，不會執行新的HTTP請求。失敗後不會自動重複發送：伺服器可能已經收到訊息。
- `StartReceiver(localPort, publicHttpsUrl) → int`：僅限 Viber；port 1..65535，返回繁忙的本地端口。公共HTTPS地址必須以/viber/結尾，並提前將POST轉發到127.0.0.1:port/viber/，並附帶原始正文和簽名標頭。此方法向 Viber 註冊一個 webhook。
- 您需要機器人令牌，而不是個人帳戶密碼。具有現有 Webhook 的 Telegram 將被拒絕而不將其刪除。 Discord 需要頻道讀取/傳送權限和 MESSAGE_CONTENT 才能存取文字； Viber 傳送給訂閱使用者。
- Receive 僅在解析整個堆疊後才保存遊標。 Telegram/Discord 每個請求最多回傳 100 個條目；再次呼叫 Receive 來接收後續資料包。沒有第二個參數的 Discord WatchChannel 會跳過舊故事。
- Viber 檢查來源內文的 HMAC-SHA256。佇列 - 儲存100訊息，重複的ID用於最後一次2048交付；溢出給出HTTP503供服務重試。您需要一個具有 Content-Length 的 HTTPS 代理；本地輸入的分塊請求被拒絕。
- 此令牌不會記錄在 Connect 設定檔、錯誤文字或參數歷史記錄中。使用 ConnectFromFile 以避免將其儲存在偵錯器可見的腳本變數中。不要發布令牌文件。
- 在過程中建立一個物件。同時不超過32；使用/處置可以更早釋放它。當腳本完成、失敗或停止時，其所有信使物件都將關閉。關閉 Viber 接收器不會從服務中刪除 Webhook。
- 這是一個文字介面：它不會將接收到的文字作為程式碼執行，也不連接遊戲帳戶。信任寄件者的條件由腳本本身設定。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。 Telegram：工作完成後的通知 - 直接腳本

**參數與執行流程：**

- 將 telegram-token.txt 放在腳本旁邊，將 12345678 替換為您的聊天記錄 ID。此範例發送通知並傳回字串 ID；接收伺服器回應並不確認人類閱讀。
- 您需要自己的機器人設定。範例使用本地測試答案進行測試；它們沒有發送給真正的用戶。

```csharp
var bot = UO.Messenger("telegram");
using (var resource = bot)
{
    bot.ConnectFromFile("telegram-token.txt");
    var messageId = bot.SendMessage("Harvest finished", "12345678");
    return messageId;
}
```

### 2。 Discord：停止來自選定使用者的請求 - 腳本函數

**參數與執行流程：**

- 輸入您的頻道和ID允許的寄件者。 true表示這張支票收到了他發來的短信stop；這個例子本身並沒有阻止運動。此結果可用於您自己的佔空比條件。
- 您需要自己的機器人設定。範例使用本地測試答案進行測試；它們沒有發送給真正的用戶。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bot = UO.Messenger("discord");
    using (var resource = bot)
    {
        bot.ConnectFromFile("discord-token.txt");
        bot.WatchChannel("123456789012345678");
        var messages = bot.Receive(5);
        foreach (var message in messages)
        {
            if (Truth(message.SenderId() == "987654321098765432") && Truth(Convert.ToString(TrimText(message.Text())) == "stop"))
            {
                return true;
            }
        }

        return false;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

### 3。從JSON檔案載入接收器設定 - 腳本類

**參數與執行流程：**

- System.Text.Json 讀取本機埠/publicUrl。令牌儲存在單獨的本機檔案中；此範例不執行實際調度。檢查受信任的SenderId，而不是任意傳入的文字。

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
        var settingsDocument = System.Text.Json.JsonDocument.Parse(System.IO.File.ReadAllText("viber-settings.json"));
        using (settingsDocument)
        {
            var settings = settingsDocument.RootElement;
            var bot = UO.Messenger("viber");
            using (var resource = bot)
            {
                bot.ConnectFromFile("viber-token.txt");
                bot.StartReceiver(settings.GetProperty("port").GetInt32(), settings.GetProperty("publicUrl").GetString());
                var messages = bot.Receive(5);
                foreach (var message in messages)
                {
                    if (Truth(message.SenderId() == "trusted-subscriber-id"))
                    {
                        return message.Text();
                    }
                }

                return "";
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
