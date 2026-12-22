[Українська](API-UO-WaitGump) · [Русский](RU-API-UO-WaitGump) · [English](EN-API-UO-WaitGump) · [Deutsch](DE-API-UO-WaitGump) · [Français](FR-API-UO-WaitGump) · [Italiano](IT-API-UO-WaitGump) · [Español](ES-API-UO-WaitGump) · [繁體中文](ZH-TW-API-UO-WaitGump) · [日本語](JA-API-UO-WaitGump) · [한국어](KO-API-UO-WaitGump)

# UO.WaitGump

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.WaitGump(object? value);
void UO.WaitGump(object? trigger1, object? trigger2);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9, object? trigger10);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9, object? trigger10, object? trigger11);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9, object? trigger10, object? trigger11, object? trigger12);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9, object? trigger10, object? trigger11, object? trigger12, object? trigger13);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9, object? trigger10, object? trigger11, object? trigger12, object? trigger13, object? trigger14);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9, object? trigger10, object? trigger11, object? trigger12, object? trigger13, object? trigger14, object? trigger15);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9, object? trigger10, object? trigger11, object? trigger12, object? trigger13, object? trigger14, object? trigger15, object? trigger16);
```

註冊對按鈕的一系列一次性回應。腳本立即繼續運作；沒有視窗不會導致 30 秒延遲。

## 參數

- `value` — 序列元素：int ButtonID、數字 string、帶有 |/逗號的字串或此類元素的陣列。順序是從左到右。一般邊界和規則triggerId適用。 Value 是 object? 形式的唯一參數的名稱，它也接受一個陣列。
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

### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.WaitGump");
UO.WaitGump(100);
```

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
return  RunScenario();
 object? RunScenario()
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
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.WaitGump("7|22|1");
        UO.TerminateAll();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

### `UO.WaitGump(value)` — `UO.WaitGump(Any)`

**參數:** `value` (Any/Integer/String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-8#helper-867410bb7b937c11).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](ZH-TW-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(arguments)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "waitgump": CompactWaitGump(arguments); return InjectionValue.Unit;
```

### `UO.WaitGump(value)` — `UO.WaitGump(Integer)`

**參數:** `value` (Any/Integer/String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitGump`](ZH-TW-Runtime-Helpers-2#helper-2405752653d8f98a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitGumpSelect`](ZH-TW-Runtime-Helpers-D#helper-d350bc2bf683581e): `bridge.WaitGumpSelect(triggerId, 30_000)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void WaitGump(int triggerId)

        {

            if (bridge is IApiGumpAutomation automation) automation.QueueGumpButtons(new[] { triggerId });

            else bridge.WaitGumpSelect(triggerId, 30_000);

        }
```

### `UO.WaitGump(value)` — `UO.WaitGump(String)`

**參數:** `value` (Any/Integer/String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitGump`](ZH-TW-Runtime-Helpers-D#helper-df4f6aff12c81042).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](ZH-TW-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(chain)`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitGump`](ZH-TW-Runtime-Helpers-2#helper-2405752653d8f98a): `WaitGump(NumberConversions.ToInt(triggerId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(triggerId)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void WaitGump(string triggerId)

        {

            string text = (triggerId ?? string.Empty).Trim();

            if (text.Contains('|') || text.Contains(','))

            {

                InjectionValue[] chain = text.Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)

                    .Select(value => new InjectionValue(value.Trim())).ToArray();

                CompactWaitGump(chain);

                return;

            }

            WaitGump(NumberConversions.ToInt(triggerId));

        }
```

### `UO.WaitGump(trigger1, trigger2)` — `UO.WaitGump(Any,Any)`

**參數:** `trigger1` (Any), `trigger2` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](ZH-TW-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](ZH-TW-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3)` — `UO.WaitGump(Any,Any,Any)`

**參數:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](ZH-TW-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](ZH-TW-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4)` — `UO.WaitGump(Any,Any,Any,Any)`

**參數:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](ZH-TW-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](ZH-TW-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5)` — `UO.WaitGump(Any,Any,Any,Any,Any)`

**參數:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](ZH-TW-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](ZH-TW-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any)`

**參數:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](ZH-TW-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](ZH-TW-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any)`

**參數:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](ZH-TW-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](ZH-TW-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any)`

**參數:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](ZH-TW-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](ZH-TW-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**參數:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](ZH-TW-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](ZH-TW-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9, trigger10)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**參數:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any), `trigger10` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](ZH-TW-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](ZH-TW-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9, trigger10, trigger11)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**參數:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any), `trigger10` (Any), `trigger11` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](ZH-TW-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](ZH-TW-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9, trigger10, trigger11, trigger12)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**參數:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any), `trigger10` (Any), `trigger11` (Any), `trigger12` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](ZH-TW-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](ZH-TW-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9, trigger10, trigger11, trigger12, trigger13)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**參數:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any), `trigger10` (Any), `trigger11` (Any), `trigger12` (Any), `trigger13` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](ZH-TW-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](ZH-TW-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9, trigger10, trigger11, trigger12, trigger13, trigger14)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**參數:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any), `trigger10` (Any), `trigger11` (Any), `trigger12` (Any), `trigger13` (Any), `trigger14` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](ZH-TW-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](ZH-TW-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9, trigger10, trigger11, trigger12, trigger13, trigger14, trigger15)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**參數:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any), `trigger10` (Any), `trigger11` (Any), `trigger12` (Any), `trigger13` (Any), `trigger14` (Any), `trigger15` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](ZH-TW-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](ZH-TW-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9, trigger10, trigger11, trigger12, trigger13, trigger14, trigger15, trigger16)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**參數:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any), `trigger10` (Any), `trigger11` (Any), `trigger12` (Any), `trigger13` (Any), `trigger14` (Any), `trigger15` (Any), `trigger16` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](ZH-TW-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](ZH-TW-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
