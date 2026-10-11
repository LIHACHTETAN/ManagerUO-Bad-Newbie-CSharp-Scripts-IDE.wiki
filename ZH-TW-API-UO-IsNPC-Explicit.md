[Українська](API-UO-IsNPC-Explicit) · [Русский](RU-API-UO-IsNPC-Explicit) · [English](EN-API-UO-IsNPC-Explicit) · [Deutsch](DE-API-UO-IsNPC-Explicit) · [Français](FR-API-UO-IsNPC-Explicit) · [Italiano](IT-API-UO-IsNPC-Explicit) · [Español](ES-API-UO-IsNPC-Explicit) · [繁體中文](ZH-TW-API-UO-IsNPC-Explicit) · [日本語](JA-API-UO-IsNPC-Explicit) · [한국어](KO-API-UO-IsNPC-Explicit)

# UO.IsNPC

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.IsNPC(object? arg0);
```

根據顯式傳遞的 serial 檢查載入的 mobile。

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

在 C# 中，名稱字元區分大小寫：UO.IsNPC 需要一個參數；不帶參數的形式 UO.IsNpc() 選擇 self。這兩個名稱都會檢查mobile，包括玩家，而不是專門檢查NPC。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。檢查自己角色的serial - 直接腳本

**參數與執行流程：**

- 這個 C# 形式需要一個參數。自己的角色也給出1；這是對mobile的測試，而不僅僅是NPC的測試。

```csharp
int mobile = UO.IsNPC(UO.Self());
UO.Print($"Self is a loaded mobile: {mobile != 0}");
```

### 2。在讀取座標之前選擇已載入的目標 - 腳本功能

**參數與執行流程：**

- 序號取自lasttarget。只有當客戶端已知 mobile 時，座標才是唯讀的。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    string target = UO.GetSerial("lasttarget");
    if (UO.IsNPC(target) == 0)
        return false;
    UO.Print($"Mobile coordinates: {UO.GetX(target)}, {UO.GetY(target)}, {UO.GetZ(target)}");
    return true;
    return null;
}
```

### 3。比較角色和背包 - 場景類

**參數與執行流程：**

- 進入世界的角色是mobile，背包是一個物品。結果指的是本地閱讀的時刻。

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
        int character = UO.IsNPC(UO.Self());
        int bag = UO.IsNPC(UO.Backpack());
        UO.Print($"Character mobile flag: {character}; backpack mobile flag: {bag}");
        return null;
    }
}
```
