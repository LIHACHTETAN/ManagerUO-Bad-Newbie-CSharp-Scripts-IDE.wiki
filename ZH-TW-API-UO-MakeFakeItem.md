[Українська](API-UO-MakeFakeItem) · [Русский](RU-API-UO-MakeFakeItem) · [English](EN-API-UO-MakeFakeItem) · [Deutsch](DE-API-UO-MakeFakeItem) · [Français](FR-API-UO-MakeFakeItem) · [Italiano](IT-API-UO-MakeFakeItem) · [Español](ES-API-UO-MakeFakeItem) · [繁體中文](ZH-TW-API-UO-MakeFakeItem) · [日本語](JA-API-UO-MakeFakeItem) · [한국어](KO-API-UO-MakeFakeItem)

# UO.MakeFakeItem

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.MakeFakeItem(object? arg0);
void UO.MakeFakeItem(object? arg0, object? arg1);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

僅建立或修改本機客戶端專案。

## 參數

- `type` - 強制graphic 1..65535；未命名 type 到 ResolveType：此遺留分支使用 Arg/int。
- `serial` - 可選的serial 項目。 0（預設）從0x7FFEFFFF周圍的本地範圍分配一個空閒的ID；顯式項目serial可以匹配已加載的項目並更改其本地模型。
- `count` - 可選數量，預設1。非正數變為1；最大65535。
- `color` - 可選hue，預設0；僅限0..65535。
- `x` — 可選世界座標，預設為self；消極的使用self，然後將自己限制在0..65535。 Z 始終是當前玩家。 Z。
- `y` — 可選世界座標，預設為self；消極的使用self，然後將自己限制在0..65535。 Z 始終是當前玩家。 Z。

## 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- CreateFakeItem 需要玩家且有效 graphic/item serial. GetOrCreateItem 返回本地模型；如果它在容器中，則刪除連接。任命 ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false 和 IsMulti=false.
- Legacy 指令丟棄回傳的 serial。當0顯示錯誤訊息時。伺服器不創建物品：此操作不提供真實物品、戰利品或轉讓權。例如，保留serial=0。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 僅建立或修改本機客戶端專案。

```csharp
UO.MakeFakeItem(0x0E21);
```

### 2。明確選項 - 腳本函數

**參數與執行流程：**

- CreateFakeItem 需要玩家且有效 graphic/item serial. GetOrCreateItem 返回本地模型；如果它在容器中，則刪除連接。任命 ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false 和 IsMulti=false.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MakeFakeItem(0x0E21, 0, 5, 0);
    return null;
}
```

### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- Legacy 指令丟棄回傳的 serial。當0顯示錯誤訊息時。伺服器不創建物品：此操作不提供真實物品、戰利品或轉讓權。例如，保留serial=0。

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
        UO.MakeFakeItem(0x0E21, 0, 1, 0, UO.GetX(), UO.GetY());
        return null;
    }
}
```
