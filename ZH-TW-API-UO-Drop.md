[Українська](API-UO-Drop) · [Русский](RU-API-UO-Drop) · [English](EN-API-UO-Drop) · [Deutsch](DE-API-UO-Drop) · [Français](FR-API-UO-Drop) · [Italiano](IT-API-UO-Drop) · [Español](ES-API-UO-Drop) · [繁體中文](ZH-TW-API-UO-Drop) · [日本語](JA-API-UO-Drop) · [한국어](KO-API-UO-Drop)

# UO.Drop

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.Drop(object? arg0);
int UO.Drop(object? arg0, object? arg1);
int UO.Drop(object? arg0, object? arg1, object? arg2);
dynamic UO.Drop(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

執行指定物品的完整傳送，預設傳送到角色下方的地面。

## 參數

- `object` — 特定項目/字元的序列：數字、十六進位/十進位字串、 self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus 或已儲存的名稱 AddObject。這不是 type。該物件必須已載入；行動前檢查 Exists.
- `ObjID` — 特定項目/字元的序列：數字、十六進位/十進位字串、 self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus 或已儲存的名稱 AddObject。這不是 type。該物件必須已載入；行動前檢查 Exists.
- `count` — 一堆內的單元數。 0或負值表示整個堆疊；積極的一面受到可用數量的限制。限制MassMove的不是堆疊的數量。沒有計數的簡寫形式是0。
- `Count` — 一堆內的單元數。 0或負值表示整個堆疊；積極的一面受到可用數量的限制。限制MassMove的不是堆疊的數量。沒有計數的簡寫形式是0。
- `destination` - 僅採用具有三個參數的形式：容器的序號或集名稱 AddObject; backpack/self/my 選擇背包， receiving/catchbag — SetCatchBag，沒有它的背包。 lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus 在解析到正確的容器時有效。 ground 或者 0 明確選擇土地； -1 — 相同的背包選擇器。未知或未指定的名稱會在捕獲項目之前導致錯誤。如果沒有目的地參數，則使用背包。
- `X` - 僅採用五個參數形式：世界 X 地球上的目的地。
- `Y` — 五參數形式的 World Y。
- `Z` — 五參數形式的世界高度。

## 傳回值

int 1——客戶端接受全部轉帳請求； 0 - 失敗。五參數相容形式的元資料為object?，但實際上也回傳int1/0。這不是重置之前拍攝的DragItem：使用DropItem。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

## 行為

- 帶有 1、2、3 和 5 參數的表單已註冊。不存在具有四個參數的形式。
- Drop(item) 將整個堆疊轉移到其下方的地面上；Drop(item,count) 指定單位；Drop(item,count,destination) 允許容器。
- Drop(item,count,X,Y,Z) 總是表示土地。對於具有 Gump 座標的容器，請使用 MoveItem。
- 提升、DropCheckCoord 和伺服器檢查限制適用。團隊不會等待單獨的交付確認。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。整個堆疊就在你的腳下 - 直接腳本

**參數與執行流程：**

- object=透過AddObject搶劫，預設情況下count=0。
- 目的地 - 角色目前在地面上的位置。

```csharp
var ok = UO.Drop("loot");
```

### 2。背包中的五個單元 - 腳本函數

**參數與執行流程：**

- count=5 一堆單位；目的地=backpack。
- 這裡的第三個參數是一個容器，而不是 X。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.Drop("loot", 5, "backpack");
    return null;
}
```

### 3。地面上的顯點 - 場景類

**參數與執行流程：**

- 將 ObjID 替換為您的 serial; Count=0 整個堆疊； X/Y/Z=1445/1690/0.
- 對於這種形式，第三個值是X。不需要預備Drag。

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
        var ok = UO.Drop(0x40001234, 0, 1445, 1690, 0);
        return null;
    }
}
```
