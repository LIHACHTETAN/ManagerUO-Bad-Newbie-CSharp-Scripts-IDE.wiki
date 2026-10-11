[Українська](API-UO-IsNpc) · [Русский](RU-API-UO-IsNpc) · [English](EN-API-UO-IsNpc) · [Deutsch](DE-API-UO-IsNpc) · [Français](FR-API-UO-IsNpc) · [Italiano](IT-API-UO-IsNpc) · [Español](ES-API-UO-IsNpc) · [繁體中文](ZH-TW-API-UO-IsNpc) · [日本語](JA-API-UO-IsNpc) · [한국어](KO-API-UO-IsNpc)

# UO.IsNpc

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.IsNpc();
int UO.IsNpc(object? arg0);
```

## 參數

- `id` - 必需的 serial/ID 具體對象： int、十六進位字串或別名 self, backpack, lasttarget, lastobject, lastcontainer、laststatus、finitem、lastcorpse 或名稱 AddObject。這不是 graphic/type。未指定的名稱被解析為 0;該指令不會開啟任何新目標。僅在 IsNpc 也沒有參數的註冊形式：使用 self.
- `ObjID` - 必需的 serial/ID 具體對象： int、十六進位字串或別名 self, backpack, lasttarget, lastobject, lastcontainer、laststatus、finitem、lastcorpse 或名稱 AddObject。這不是 graphic/type。未指定的名稱被解析為 0;該指令不會開啟任何新目標。僅在 IsNpc 也沒有參數的註冊形式：使用 self.

## 傳回值

int 1 - 已加載，未刪除 mobile。 int 0 - 未知物件serial 或遠端物件。 IsNPC這個名字並不意味著「僅限非玩家角色」：你自己的角色和其他玩家也會給出1。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

## 行為

- 讀取本機用戶端模型；無需向伺服器發出請求，無需等待或移動。
- 結果指的是閱讀的那一刻。在UO.Wait或其他操作之後，物件及其標誌可能會發生變化。
- 遊戲管理器將IsNpc和IsNPC視為同名變體；在C#源代碼中，使用公共形式的精確拼字。這個結果無法可靠地區分玩家和NPC；這種區分的規則取決於伺服器。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。測試你自己的性格—直接腳本

**參數與執行流程：**

- 無參形式選擇self。結果1/0不是serial，無法將NPC與玩家區分開來。

```csharp
int mobile = UO.IsNpc();
if (mobile != 0) UO.Print("Self is a loaded mobile");
```

### 2。區分mobile、物件和未知目標是腳本的功能

**參數與執行流程：**

- 預選lasttarget。首先，檢查物件的載入情況； mobile 分類並不能定義他的敵意。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    string target = UO.GetSerial("lasttarget");
    if (UO.Exists(target) == 0)
        UO.Print("Target is not loaded");
    else
        UO.Print(UO.IsNpc(target) != 0 ? "Mobile: NPC or player" : "Loaded item");
    return null;
}
```

### 3。僅從 mobile - 腳本類別讀取客戶端已知的命中

**參數與執行流程：**

- 其他人的點擊量可以被伺服器標準化。該支票不要求提供完整的狀態。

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
        string target = UO.GetSerial("lasttarget");
        if (UO.IsNpc(target) != 0)
            UO.Print($"Known hits: {UO.GetHP(target)}/{UO.GetMaxHP(target)}");
        return null;
    }
}
```
