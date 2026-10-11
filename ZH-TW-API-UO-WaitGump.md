[Українська](API-UO-WaitGump) · [Русский](RU-API-UO-WaitGump) · [English](EN-API-UO-WaitGump) · [Deutsch](DE-API-UO-WaitGump) · [Français](FR-API-UO-WaitGump) · [Italiano](IT-API-UO-WaitGump) · [Español](ES-API-UO-WaitGump) · [繁體中文](ZH-TW-API-UO-WaitGump) · [日本語](JA-API-UO-WaitGump) · [한국어](KO-API-UO-WaitGump)

# UO.WaitGump

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.WaitGump(object? arg0);
void UO.WaitGump(object? arg0, object? arg1);
void UO.WaitGump(object? arg0, object? arg1, object? arg2);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15);
```

註冊對按鈕的一系列一次性回應。腳本立即繼續運作；沒有視窗不會導致 30 秒延遲。

## 參數

- `triggerId` - int 按鈕 ID 或數字 string。一行可以包含通過 | 的序列或逗號。帶有 2..16 參數的表單採用一個序列；它們也允許數組和嵌套序列。所有ID均在報名前整理好。空序列、超過 256 的待處理客戶端按鈕或嵌套超過 32 等級將導致錯誤，而無需部分註冊。
- `Value` — 序列元素：int ButtonID、數字 string、帶有 |/逗號的字串或此類元素的陣列。順序是從左到右。一般邊界和規則triggerId適用。 Value 是 object? 形式的唯一參數的名稱，它也接受一個陣列。
- `trigger1` — 序列元素：int ButtonID、數字 string、帶有 |/逗號的字串或此類元素的陣列。順序是從左到右。一般邊界和規則triggerId適用。 Value 是 object? 形式的唯一參數的名稱，它也接受一個陣列。
- `trigger2` — 序列元素：int ButtonID、數字 string、帶有 |/逗號的字串或此類元素的陣列。順序是從左到右。一般邊界和規則triggerId適用。 Value 是 object? 形式的唯一參數的名稱，它也接受一個陣列。
- `trigger3` — 序列元素：int ButtonID、數字 string、帶有 |/逗號的字串或此類元素的陣列。順序是從左到右。一般邊界和規則triggerId適用。 Value 是 object? 形式的唯一參數的名稱，它也接受一個陣列。
- `trigger4` — 序列元素：int ButtonID、數字 string、帶有 |/逗號的字串或此類元素的陣列。順序是從左到右。一般邊界和規則triggerId適用。 Value 是 object? 形式的唯一參數的名稱，它也接受一個陣列。
- `trigger5` — 序列元素：int ButtonID、數字 string、帶有 |/逗號的字串或此類元素的陣列。順序是從左到右。一般邊界和規則triggerId適用。 Value 是 object? 形式的唯一參數的名稱，它也接受一個陣列。
- `trigger6` — 序列元素：int ButtonID、數字 string、帶有 |/逗號的字串或此類元素的陣列。順序是從左到右。一般邊界和規則triggerId適用。 Value 是 object? 形式的唯一參數的名稱，它也接受一個陣列。
- `trigger7` — 序列元素：int ButtonID、數字 string、帶有 |/逗號的字串或此類元素的陣列。順序是從左到右。一般邊界和規則triggerId適用。 Value 是 object? 形式的唯一參數的名稱，它也接受一個陣列。
- `trigger8` — 序列元素：int ButtonID、數字 string、帶有 |/逗號的字串或此類元素的陣列。順序是從左到右。一般邊界和規則triggerId適用。 Value 是 object? 形式的唯一參數的名稱，它也接受一個陣列。
- `trigger9` — 序列元素：int ButtonID、數字 string、帶有 |/逗號的字串或此類元素的陣列。順序是從左到右。一般邊界和規則triggerId適用。 Value 是 object? 形式的唯一參數的名稱，它也接受一個陣列。
- `trigger10` — 序列元素：int ButtonID、數字 string、帶有 |/逗號的字串或此類元素的陣列。順序是從左到右。一般邊界和規則triggerId適用。 Value 是 object? 形式的唯一參數的名稱，它也接受一個陣列。
- `trigger11` — 序列元素：int ButtonID、數字 string、帶有 |/逗號的字串或此類元素的陣列。順序是從左到右。一般邊界和規則triggerId適用。 Value 是 object? 形式的唯一參數的名稱，它也接受一個陣列。
- `trigger12` — 序列元素：int ButtonID、數字 string、帶有 |/逗號的字串或此類元素的陣列。順序是從左到右。一般邊界和規則triggerId適用。 Value 是 object? 形式的唯一參數的名稱，它也接受一個陣列。
- `trigger13` — 序列元素：int ButtonID、數字 string、帶有 |/逗號的字串或此類元素的陣列。順序是從左到右。一般邊界和規則triggerId適用。 Value 是 object? 形式的唯一參數的名稱，它也接受一個陣列。
- `trigger14` — 序列元素：int ButtonID、數字 string、帶有 |/逗號的字串或此類元素的陣列。順序是從左到右。一般邊界和規則triggerId適用。 Value 是 object? 形式的唯一參數的名稱，它也接受一個陣列。
- `trigger15` — 序列元素：int ButtonID、數字 string、帶有 |/逗號的字串或此類元素的陣列。順序是從左到右。一般邊界和規則triggerId適用。 Value 是 object? 形式的唯一參數的名稱，它也接受一個陣列。
- `trigger16` — 序列元素：int ButtonID、數字 string、帶有 |/逗號的字串或此類元素的陣列。順序是從左到右。一般邊界和規則triggerId適用。 Value 是 object? 形式的唯一參數的名稱，它也接受一個陣列。

## 傳回值

void - 不回傳任何內容：既不成功，也不回傳新值，也不回傳伺服器確認。

## 行為

- 尋找具有所需 ButtonID 的真實啟動按鈕；沒有所需按鈕的用於切換頁面和視窗的按鈕將被跳過。後續的ID不會繞過第一個等待的。對於一次加價交付 - 一個視窗中不超過一個回應。更新的標記可以使用相同的視窗物件。
- 同一腳本的下一個 WaitGump 完成其待處理序列。搜尋不限於GumpID：使用NumGumpButton或SendGumpSelect進行精確選擇。 ButtonID=0 僅當存在具有 ID 0 的現有啟動按鈕時才有效；這不是一個通用的閉包。
- 正常完成過程可節省等待時間。用他的名字取消所有者或 Terminate可以消除他的等待；TerminateAll 刪除所有內容，包括完成程序後剩餘的內容。改變世界可以清除佇列。期望不會儲存到設定檔中。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。答案只有一个——直接脚本

**參數與執行流程：**

- 100 — 回應的 ButtonID。 WaitGump先於UseObject註冊；進一步執行並不表示伺服器已經接受了回應。

```csharp
UO.WaitGump(100);
UO.UseObject("0x40001234");
```

### 2。多個步驟 - 腳本函數

**參數與執行流程：**

- 7、22和1是順序表單的ButtonID。這些ID是按順序檢查的。參數數量不指定延遲；呼叫記錄整個序列。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitGump(7, 22, 1);
    UO.UseObject("0x40001234");
    return null;
}
```

### 3。取消期望 - 脚本类

**參數與執行流程：**

- 7|22|1 行指定了相同的序列。 TerminateAll然後清除所有待處理的gump並停止所有程序；這是一項全球行動。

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
        UO.WaitGump("7|22|1");
        UO.TerminateAll();
        return null;
    }
}
```
