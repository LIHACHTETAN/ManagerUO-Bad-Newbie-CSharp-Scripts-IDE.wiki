[Українська](API-UO-GetShopList) · [Русский](RU-API-UO-GetShopList) · [English](EN-API-UO-GetShopList) · [Deutsch](DE-API-UO-GetShopList) · [Français](FR-API-UO-GetShopList) · [Italiano](IT-API-UO-GetShopList) · [Español](ES-API-UO-GetShopList) · [繁體中文](ZH-TW-API-UO-GetShopList) · [日本語](JA-API-UO-GetShopList) · [한국어](KO-API-UO-GetShopList)

# UO.GetShopList

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.GetShopList();
```

讀取NPC賣家最後有效報價的商品。讓您在購買或出售之前檢查類型、數量和價格。

## 參數

沒有參數。

## 傳回值

string 數組 — 字串數組，來自 0 的索引。每行：serial|graphic|hue|金額|價格|名稱。序號 - ID 具體位置，graphic - 類型，hue - 顏色；前三個欄位以 0x 格式寫入。金額 — 可用單位減去視窗中的草稿，價格 — 一個單位的價格，名稱 — 姓名。這不是 serial 列表，也不是 bool 列表。如果沒有報價，則數組為空。名稱可以包含|：前五個分隔符號定義字段，其餘為名稱。

## 行為

- 首先，作為正常的遊戲操作，從所需的NPC打開買入或賣出並等待伺服器報價。這些團隊本身不尋找賣家，不開放交易，不為個人賣家定價，也不在箱子之間轉移物品。賣家的ID不作為參數傳遞：如果有多個報價，則使用最後一個。
- 在管理器中，報價儲存在遊戲會話中。關閉圖形用戶端會儲存提案和草稿，開啟它會恢復視窗。關閉商店本身、回應、關閉伺服器或斷開連接都會刪除優惠。自動買入/自動賣出Bad Newbie可以在腳本之前處理。
- 讀取不會向伺服器發送請求。這是已收到供應的快照，並非NPC當前庫存的保證。數量欄位反映單位，而不是行/堆疊的數量。 ArrayLength(行) 計算位置。這裡的價格為GetShopList；SendShopReply不接受這個價格。
- 明確的清單會替換草稿，並且不會添加到草稿中。重複一次serial將數量相加；總數受到報價中商品總數的限制。未知的serial、不正確或非正數會在提交之前拒絕整個回應，並保存報價。如果沒有句子，SendShopReply報錯。 「0」行不是撤銷指令；使用 」」。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。解析第一個位置 - 直接腳本

**參數與執行流程：**

- GetWord 使用索引來自 0: 0 — serial, 1 — graphic, 2 — hue, 3 - 數量， 4 - 價格。行前[0] 檢查數組的長度。

```csharp
var rows = UO.GetShopList();
if (Truth(ArrayLength(rows) == 0))
{
    return null;
}
var serial = ReadField(rows[0], 0, "|");
var itemType = ReadField(rows[0], 1, "|");
var amount = Convert.ToInt32(ReadField(rows[0], 3, "|"));
var price = Convert.ToDouble(ReadField(rows[0], 4, "|"));
UO.Print(serial + " / " + itemType + " / " + Convert.ToString(amount) + " / " + Convert.ToString(price));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string ReadField(object? row, int index, string separator) { string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None); return index >= 0 && index < fields.Length ? fields[index] : ""; }
```

### 2。限價購買最多十條繃帶 - 腳本功能

**參數與執行流程：**

- 僅適用於開盤前買入報價。 0x0E21 — 繃帶，5 — 最高單價，10 — 所需數量。採取第一個適當的位置；從句子中讀取精確的serial。該代碼本身不會啟動購買。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var rows = UO.GetShopList();
    for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
    {
        var row = rows[i];
        if (Truth(ReadField(row, 1, "|") == "0x0E21"))
        {
            var price = Convert.ToDouble(ReadField(row, 4, "|"));
            var amount = Convert.ToInt32(ReadField(row, 3, "|"));
            if (Truth(price > 0) && Truth(price <= 5) && Truth(amount > 0))
            {
                if (Truth(amount > 10))
                {
                    amount = 10;
                }

                UO.SendShopReply(ReadField(row, 0, "|") + ":" + Convert.ToString(amount));
                return null;
            }
        }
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

### 3。計算所選類型的可用庫存 - 場景類

**參數與執行流程：**

- 輔助函數已完整給出：它將指定類型的所有部位的 amount 欄位相加。如果子句為空，則傳回0；這是可用單位的數量，而不是角色上的動物或物品的數量。

## Shop 列表 / 買賣列表

[Shop列表/買賣列表](ZH-TW-Shop-Lists)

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
        var available = CountOfferedType("0x0E21");
        if (Truth(available < 10))
        {
            UO.Print("Bandage stock below 10: " + Convert.ToString(available));
        }

        return null;
    }

    dynamic CountOfferedType(dynamic itemType)
    {
        var total = 0;
        var rows = UO.GetShopList();
        for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
        {
            if (Truth(ReadField(rows[i], 1, "|") == itemType))
            {
                total = total + Convert.ToInt32(ReadField(rows[i], 3, "|"));
            }
        }

        return total;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    string ReadField(object? row, int index, string separator)
    {
        string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
        return index >= 0 && index < fields.Length ? fields[index] : "";
    }
}
```
