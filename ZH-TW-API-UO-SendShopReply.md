[Українська](API-UO-SendShopReply) · [Русский](RU-API-UO-SendShopReply) · [English](EN-API-UO-SendShopReply) · [Deutsch](DE-API-UO-SendShopReply) · [Français](FR-API-UO-SendShopReply) · [Italiano](IT-API-UO-SendShopReply) · [Español](ES-API-UO-SendShopReply) · [繁體中文](ZH-TW-API-UO-SendShopReply) · [日本語](JA-API-UO-SendShopReply) · [한국어](KO-API-UO-SendShopReply)

# UO.SendShopReply

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.SendShopReply(object? arg0);
```

將產品選擇發送到NPC賣家的最後一個有效報價。交易方向由報價決定：從NPC買進或賣給他。

## 參數

- `reply` — 字串：「serial：數量」；多個位置之間以 |, 分隔；或逗號。而不是 : 讓我們說=。序號 - 來自 GetShopList 的ID 頭寸，小數或 0x，不是 graphic 也不是 ID 賣家。數量是正整數個數，而不是堆疊數；如果沒有它，則取1。 「accept」不區分大小寫或「1」確認草稿視窗；空白行會取消交易並傳回空白回應。

## 傳回值

void - 沒有回傳值：既沒有true/false，也沒有金額，也沒有購買確認。伺服器決定交易是否有效。提交後，檢查是否有更新的物品、金幣或伺服器訊息。

## 行為

- 首先，作為正常的遊戲操作，從所需的NPC打開買入或賣出並等待伺服器報價。這些團隊本身不尋找賣家，不開放交易，不為個人賣家定價，也不在箱子之間轉移物品。賣家的ID不作為參數傳遞：如果有多個報價，則使用最後一個。
- 在管理器中，報價儲存在遊戲會話中。關閉圖形用戶端會儲存提案和草稿，開啟它會恢復視窗。關閉商店本身、回應、關閉伺服器或斷開連接都會刪除優惠。自動買入/自動賣出Bad Newbie可以在腳本之前處理。
- 讀取不會向伺服器發送請求。這是已收到供應的快照，並非NPC當前庫存的保證。數量欄位反映單位，而不是行/堆疊的數量。 ArrayLength(行) 計算位置。這裡的價格為GetShopList；SendShopReply不接受這個價格。
- 明確的清單會替換草稿，並且不會添加到草稿中。重複一次serial將數量相加；總數受到報價中商品總數的限制。未知的serial、不正確或非正數會在提交之前拒絕整個回應，並保存報價。如果沒有句子，SendShopReply報錯。 「0」行不是撤銷指令；使用 」」。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。最多选择第一个位置的三个单元 - 直接脚本

**參數與執行流程：**

- 最多選擇3個第一位置單元；serial臉皮不硬。對於購買報價，它是購買，對於銷售報價，它是銷售。檢查您已開啟哪個報價。

```csharp
var rows = UO.GetShopList();
if (Truth(ArrayLength(rows) == 0))
{
    return null;
}
var amount = Convert.ToInt32(ReadField(rows[0], 3, "|"));
if (Truth(amount > 3))
{
    amount = 3;
}
if (Truth(amount > 0))
{
    UO.SendShopReply(ReadField(rows[0], 0, "|") + ":" + Convert.ToString(amount));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string ReadField(object? row, int index, string separator) { string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None); return index >= 0 && index < fields.Length ? fields[index] : ""; }
```

### 2。在預算內一次選擇一項 - 腳本功能

**參數與執行流程：**

- 僅適用於購買報價：預算30，類型0x0E21。如果價格為正且在剩餘預算範圍內，則從每個符合資格的商品中選擇一個單位。該字串使用 | 連接；一個SendShopReply發送整個選擇。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    double budget = 30;
    var reply = "";
    var rows = UO.GetShopList();
    for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
    {
        var row = rows[i];
        if (Truth(ReadField(row, 1, "|") == "0x0E21"))
        {
            var price = Convert.ToDouble(ReadField(row, 4, "|"));
            var amount = Convert.ToInt32(ReadField(row, 3, "|"));
            if (Truth(price > 0) && Truth(price <= budget) && Truth(amount > 0))
            {
                if (Truth(reply != ""))
                {
                    reply = reply + "|";
                }

                reply = reply + ReadField(row, 0, "|") + ":1";
                budget = budget - price;
            }
        }
    }

    if (Truth(reply != ""))
    {
        UO.SendShopReply(reply);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string ReadField(object? row, int index, string separator)
{
    string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
    return index >= 0 && index < fields.Length ? fields[index] : "";
}
```

### 3。確認視窗草稿 - 腳本類

**參數與執行流程：**

- 在商店櫥窗中預先選擇數量。 「接受」準確地發送此草稿；關閉遊戲視窗後，它被儲存。如果未選擇任何內容，將發送空回應。 「1」是確認的同義詞，不是serial主詞。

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
        UO.SendShopReply("accept");
        return null;
    }
}
```

### 4。取消報價 - 直接腳本

**參數與執行流程：**

- 空行發送空響應並關閉活動報價。 GetShopList檢查避免了無貨時被調用，但它不區分空句和缺席。

## Shop 列表 / 買賣列表

[Shop列表/買賣列表](ZH-TW-Shop-Lists)

```csharp
if (Truth(ArrayLength(UO.GetShopList()) > 0))
{
    UO.SendShopReply("");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
