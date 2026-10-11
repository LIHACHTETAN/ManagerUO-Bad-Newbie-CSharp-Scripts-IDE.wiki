[Українська](API-UO-IsHouse) · [Русский](RU-API-UO-IsHouse) · [English](EN-API-UO-IsHouse) · [Deutsch](DE-API-UO-IsHouse) · [Français](FR-API-UO-IsHouse) · [Italiano](IT-API-UO-IsHouse) · [Español](ES-API-UO-IsHouse) · [繁體中文](ZH-TW-API-UO-IsHouse) · [日本語](JA-API-UO-IsHouse) · [한국어](KO-API-UO-IsHouse)

# UO.IsHouse

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.IsHouse(object? arg0);
```

檢查加載物的多重標誌：房屋、船或其他多重結構。

## 參數

- `ObjID` — 特定对象的强制 serial/ID：int，十六进制字符串或别名 self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse或名稱AddObject。這不是graphic/type。未指定的名稱解析為0；該指令不會開啟任何新目標。

## 傳回值

int 1 - 具有 IsMulti 屬性的項目。 int 0 - 普通對象，mobile，未知或遠程對象。該名稱並不將結果限制為房屋：船也可以給出1。球隊不歸還房主、地區或面積。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

## 行為

- 讀取本機用戶端模型；無需向伺服器發出請求，無需等待或移動。
- 結果指的是閱讀的那一刻。在UO.Wait或其他操作之後，物件及其標誌可能會發生變化。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。檢查所選設計 - 直接腳本

**參數與執行流程：**

- 目標應包含多物件的serial，而不是單一牆壁的graphic。
- 1表示多類；這並不能證明該結構是住宅大樓。

```csharp
var target = UO.GetSerial("lasttarget");
if (Truth(UO.IsHouse(target)))
{
    UO.Print("Loaded multi structure");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。將多項目與常規項目分開 - 腳本功能

**參數與執行流程：**

- 首先，檢查存在性，然後消除mobile。
- 沒有 Exists 的零可能意味著沒有對象，而不是普通對象。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(target)))
    {
        if (Truth(UO.IsNPC(target) == 0))
        {
            if (Truth(UO.IsHouse(target)))
            {
                UO.Print("Multi");
            }
            else
            {
                UO.Print("Ordinary item");
            }
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。不要將角色的位置與房屋物件混淆 - 場景類

**參數與執行流程：**

- self 是mobile，所以即使在屋內，第一個結果也是0。
- 要測試一個構造，請傳遞它自己的 serial；團隊並不是在角色周圍尋找房子。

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
        var selfIsMulti = UO.IsHouse("self");
        var selectedIsMulti = UO.IsHouse("lasttarget");
        UO.Print("Self: " + Convert.ToString(selfIsMulti));
        UO.Print("Selected object: " + Convert.ToString(selectedIsMulti));
        return null;
    }
}
```
