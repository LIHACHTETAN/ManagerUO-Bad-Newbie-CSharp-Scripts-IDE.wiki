[Українська](UO-Topic-mouse-keyboard) · [Русский](RU-UO-Topic-mouse-keyboard) · [English](EN-UO-Topic-mouse-keyboard) · [Deutsch](DE-UO-Topic-mouse-keyboard) · [Français](FR-UO-Topic-mouse-keyboard) · [Italiano](IT-UO-Topic-mouse-keyboard) · [Español](ES-UO-Topic-mouse-keyboard) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard) · [日本語](JA-UO-Topic-mouse-keyboard) · [한국어](KO-UO-Topic-mouse-keyboard)

# 滑鼠和鍵盤

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

滑鼠和鍵盤輸入。螢幕座標、世界單元和口令內的座標有不同的意義。

## 部分

|主題 |命令與解釋 |
| --- | --- |
| Click | [UO.Click](ZH-TW-UO-Topic-mouse-keyboard#uo-click) |
| LClick | [UO.LClick](ZH-TW-UO-Topic-mouse-keyboard#uo-lclick) |
| RClick | [UO.RClick](ZH-TW-UO-Topic-mouse-keyboard#uo-rclick) |
| DoubleClick | [UO.LDblClick](ZH-TW-UO-Topic-mouse-keyboard#uo-ldblclick) · [UO.RDblClick](ZH-TW-UO-Topic-mouse-keyboard#uo-rdblclick) |
| KeyPress | [UO.KeyPress](ZH-TW-UO-Topic-mouse-keyboard#uo-keypress) |
| Press | [UO.Press](ZH-TW-UO-Topic-mouse-keyboard#uo-press) |

<a id="все-команды-темы"></a>
## 所有主題命令

### 輸入

[UO.Click](ZH-TW-UO-Topic-mouse-keyboard#uo-click) · [UO.LClick](ZH-TW-UO-Topic-mouse-keyboard#uo-lclick) · [UO.RClick](ZH-TW-UO-Topic-mouse-keyboard#uo-rclick) · [UO.LDblClick](ZH-TW-UO-Topic-mouse-keyboard#uo-ldblclick) · [UO.RDblClick](ZH-TW-UO-Topic-mouse-keyboard#uo-rdblclick) · [UO.KeyPress](ZH-TW-UO-Topic-mouse-keyboard#uo-keypress) · [UO.Press](ZH-TW-UO-Topic-mouse-keyboard#uo-press)

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.LClick

[參數、結果及所有場景](ZH-TW-UO-Topic-mouse-keyboard#uo-lclick)

```csharp
UO.LClick(100, 100);
```

### UO.KeyPress

[參數、結果及所有場景](ZH-TW-UO-Topic-mouse-keyboard#uo-keypress)

```csharp
UO.KeyPress(0x70);
```

## 完整指令說明

---

<a name="uo-click"></a>
## UO.Click

[Українська](UO-Topic-mouse-keyboard#uo-click) · [Русский](RU-UO-Topic-mouse-keyboard#uo-click) · [English](EN-UO-Topic-mouse-keyboard#uo-click) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-click) · [Français](FR-UO-Topic-mouse-keyboard#uo-click) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-click) · [Español](ES-UO-Topic-mouse-keyboard#uo-click) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-click) · [日本語](JA-UO-Topic-mouse-keyboard#uo-click) · [한국어](KO-UO-Topic-mouse-keyboard#uo-click)

<a name="uo-click-c-簽章"></a>
### C# 簽章

```csharp
void UO.Click(object? arg0);
```

透過 GameActions.SingleClick 發送物件的點選。

<a name="uo-click-參數"></a>
### 參數

- `name` — 物件的序號或支援的 self/backpack/lasttarget/saved 物件名稱；數字字串和 0x 字串由執行時間解析。

<a name="uo-click-傳回值"></a>
### 傳回值

void - 無回傳值。

<a name="uo-click-行為"></a>
### 行為

- Click透過ObjectChecked解析連結。 ClickOnObject 首先使用serial 的Arg 并调用Click(int)。這是對物品簽名/資訊的請求，而不是 DoubleClick 或物品的使用。伺服器響應是異步的。

<a name="uo-click-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-click-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.Click");
UO.Click("self");
```

<a name="uo-click-1點擊人物-直接腳本"></a>
#### 1。點擊人物-直接腳本

**參數與執行流程：**

- 點選一下就會傳送到self。

```csharp
UO.Click("self");
```

<a name="uo-click-2點擊最後一個目標-腳本功能"></a>
#### 2。點擊最後一個目標-腳本功能

**參數與執行流程：**

- 在發送之前，會檢查目標的本地存在性。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.Click(target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-click-3他們會點擊背包-腳本類"></a>
#### 3。他們會點擊背包-腳本類

**參數與執行流程：**

- 點擊背包不會像雙擊那樣打開它。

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
        var bag = UO.Backpack();
        if (Truth(bag != 0))
        {
            UO.Click(bag);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-keypress"></a>
## UO.KeyPress

[Українська](UO-Topic-mouse-keyboard#uo-keypress) · [Русский](RU-UO-Topic-mouse-keyboard#uo-keypress) · [English](EN-UO-Topic-mouse-keyboard#uo-keypress) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-keypress) · [Français](FR-UO-Topic-mouse-keyboard#uo-keypress) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-keypress) · [Español](ES-UO-Topic-mouse-keyboard#uo-keypress) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-keypress) · [日本語](JA-UO-Topic-mouse-keyboard#uo-keypress) · [한국어](KO-UO-Topic-mouse-keyboard#uo-keypress)

<a name="uo-keypress-c-簽章"></a>
### C# 簽章

```csharp
void UO.KeyPress(object? arg0);
void UO.KeyPress(object? arg0, object? arg1);
void UO.KeyPress(object? arg0, object? arg1, object? arg2);
```

合成一次或多次虛擬按鍵操作。

<a name="uo-keypress-參數"></a>
### 參數

- `key` - int 虛擬鍵 Windows，簡化為 byte。它不是字串，也不是ID目標。
- `count` — 可選重複次數，預設為1。 0/負 - 無需按下或等待。
- `delay` - 每次按下（包括最後一次按下）後可選的毫秒暫停；預設為105。透過網橋傳輸。 Wait，不受此功能進一步限制。

<a name="uo-keypress-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-keypress-行為"></a>
### 行為

- Press 將所有表格轉寄至KeyPress。 KeyPress執行迴圈計數>0:bridge.KeyPress(key),bridge.Wait(delay),count--。橋發送 user32 keybd_event down/up。
- 需要開啟具有輸入焦點的 Graphics ClassicUO；否則 RequireGameInput 會拋出錯誤。按一下處理目前介面/宏，不傳回伺服器指令的結果。

<a name="uo-keypress-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-keypress-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.KeyPress");
UO.KeyPress(0x70);
```

<a name="uo-keypress-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 合成一次或多次虛擬按鍵操作。

```csharp
UO.KeyPress(0x70);
```

<a name="uo-keypress-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- Press 將所有表格轉寄至KeyPress。 KeyPress執行迴圈計數>0:bridge.KeyPress(key),bridge.Wait(delay),count--。橋發送 user32 keybd_event down/up。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.KeyPress(0x70, 2, 250);
    return null;
}
```

<a name="uo-keypress-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 需要開啟具有輸入焦點的 Graphics ClassicUO；否則 RequireGameInput 會拋出錯誤。按一下處理目前介面/宏，不傳回伺服器指令的結果。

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
        UO.KeyPress(0x70, 0);
        UO.Print("Zero count sends no key");
        return null;
    }
}
```

---

<a name="uo-lclick"></a>
## UO.LClick

[Українська](UO-Topic-mouse-keyboard#uo-lclick) · [Русский](RU-UO-Topic-mouse-keyboard#uo-lclick) · [English](EN-UO-Topic-mouse-keyboard#uo-lclick) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-lclick) · [Français](FR-UO-Topic-mouse-keyboard#uo-lclick) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-lclick) · [Español](ES-UO-Topic-mouse-keyboard#uo-lclick) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-lclick) · [日本語](JA-UO-Topic-mouse-keyboard#uo-lclick) · [한국어](KO-UO-Topic-mouse-keyboard#uo-lclick)

<a name="uo-lclick-c-簽章"></a>
### C# 簽章

```csharp
void UO.LClick(object? arg0, object? arg1);
```

合成一次滑鼠點選：左鍵。

<a name="uo-lclick-參數"></a>
### 參數

- `x` — ClassicUO 視窗像素中的 int X，而非世界座標。
- `y` — ClassicUO 視窗像素中的 int Y，而非世界座標。

<a name="uo-lclick-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-lclick-行為"></a>
### 行為

- Bridge 呼叫 WarpMouse(x,y)，更新 Mouse.Position 和 SDL_WarpMouseInWindow，然後MouseButton 向下/向上一次。雙擊之間沒有停頓。
- 需要開啟輸入焦點的 ClassicUO 圖形視窗；否則RequireGameInput拋出InvalidOperationException。 user32 mouse_event 在 Windows 上可用。點下的按鈕/物件取決於目前介面。

<a name="uo-lclick-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-lclick-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.LClick");
UO.LClick(100, 100);
```

<a name="uo-lclick-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 合成一次滑鼠點選：左鍵。

```csharp
UO.LClick(100, 100);
```

<a name="uo-lclick-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- Bridge 呼叫 WarpMouse(x,y)，更新 Mouse.Position 和 SDL_WarpMouseInWindow，然後MouseButton 向下/向上一次。雙擊之間沒有停頓。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = 120;
    var y = 140;
    UO.LClick(x, y);
    return null;
}
```

<a name="uo-lclick-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 需要開啟輸入焦點的 ClassicUO 圖形視窗；否則RequireGameInput拋出InvalidOperationException。 user32 mouse_event 在 Windows 上可用。點下的按鈕/物件取決於目前介面。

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.LClick(x, y);
    }
}
```

---

<a name="uo-ldblclick"></a>
## UO.LDblClick

[Українська](UO-Topic-mouse-keyboard#uo-ldblclick) · [Русский](RU-UO-Topic-mouse-keyboard#uo-ldblclick) · [English](EN-UO-Topic-mouse-keyboard#uo-ldblclick) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-ldblclick) · [Français](FR-UO-Topic-mouse-keyboard#uo-ldblclick) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-ldblclick) · [Español](ES-UO-Topic-mouse-keyboard#uo-ldblclick) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-ldblclick) · [日本語](JA-UO-Topic-mouse-keyboard#uo-ldblclick) · [한국어](KO-UO-Topic-mouse-keyboard#uo-ldblclick)

<a name="uo-ldblclick-c-簽章"></a>
### C# 簽章

```csharp
void UO.LDblClick(object? arg0, object? arg1);
```

合成雙擊滑鼠：左鍵。

<a name="uo-ldblclick-參數"></a>
### 參數

- `x` — ClassicUO 視窗像素中的 int X，而非世界座標。
- `y` — ClassicUO 視窗像素中的 int Y，而非世界座標。

<a name="uo-ldblclick-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-ldblclick-行為"></a>
### 行為

- Bridge 呼叫 WarpMouse(x,y)，更新 Mouse.Position 和 SDL_WarpMouseInWindow，然後MouseButton 向下/向上兩次。雙擊之間沒有停頓。
- 需要開啟輸入焦點的 ClassicUO 圖形視窗；否則RequireGameInput拋出InvalidOperationException。 user32 mouse_event 在 Windows 上可用。點下的按鈕/物件取決於目前介面。

<a name="uo-ldblclick-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-ldblclick-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.LDblClick");
UO.LDblClick(100, 100);
```

<a name="uo-ldblclick-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 合成雙擊滑鼠：左鍵。

```csharp
UO.LDblClick(100, 100);
```

<a name="uo-ldblclick-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- Bridge 呼叫 WarpMouse(x,y)，更新 Mouse.Position 和 SDL_WarpMouseInWindow，然後MouseButton 向下/向上兩次。雙擊之間沒有停頓。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = 120;
    var y = 140;
    UO.LDblClick(x, y);
    return null;
}
```

<a name="uo-ldblclick-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 需要開啟輸入焦點的 ClassicUO 圖形視窗；否則RequireGameInput拋出InvalidOperationException。 user32 mouse_event 在 Windows 上可用。點下的按鈕/物件取決於目前介面。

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.LDblClick(x, y);
    }
}
```

---

<a name="uo-press"></a>
## UO.Press

[Українська](UO-Topic-mouse-keyboard#uo-press) · [Русский](RU-UO-Topic-mouse-keyboard#uo-press) · [English](EN-UO-Topic-mouse-keyboard#uo-press) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-press) · [Français](FR-UO-Topic-mouse-keyboard#uo-press) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-press) · [Español](ES-UO-Topic-mouse-keyboard#uo-press) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-press) · [日本語](JA-UO-Topic-mouse-keyboard#uo-press) · [한국어](KO-UO-Topic-mouse-keyboard#uo-press)

<a name="uo-press-c-簽章"></a>
### C# 簽章

```csharp
void UO.Press(object? arg0);
void UO.Press(object? arg0, object? arg1);
void UO.Press(object? arg0, object? arg1, object? arg2);
```

合成一次或多次虛擬按鍵操作。

<a name="uo-press-參數"></a>
### 參數

- `key` - int 虛擬鍵 Windows，簡化為 byte。它不是字串，也不是ID目標。
- `count` — 可選重複次數，預設為1。 0/負 - 無需按下或等待。
- `delay` - 每次按下（包括最後一次按下）後可選的毫秒暫停；預設為105。透過網橋傳輸。 Wait，不受此功能進一步限制。

<a name="uo-press-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-press-行為"></a>
### 行為

- Press 將所有表格轉寄至KeyPress。 KeyPress執行迴圈計數>0:bridge.KeyPress(key),bridge.Wait(delay),count--。橋發送 user32 keybd_event down/up。
- 需要開啟具有輸入焦點的 Graphics ClassicUO；否則 RequireGameInput 會拋出錯誤。按一下處理目前介面/宏，不傳回伺服器指令的結果。

<a name="uo-press-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-press-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.Press");
UO.Press(0x70);
```

<a name="uo-press-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 合成一次或多次虛擬按鍵操作。

```csharp
UO.Press(0x70);
```

<a name="uo-press-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- Press 將所有表格轉寄至KeyPress。 KeyPress執行迴圈計數>0:bridge.KeyPress(key),bridge.Wait(delay),count--。橋發送 user32 keybd_event down/up。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Press(0x70, 2, 250);
    return null;
}
```

<a name="uo-press-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 需要開啟具有輸入焦點的 Graphics ClassicUO；否則 RequireGameInput 會拋出錯誤。按一下處理目前介面/宏，不傳回伺服器指令的結果。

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
        UO.Press(0x70, 0);
        UO.Print("Zero count sends no key");
        return null;
    }
}
```

---

<a name="uo-rclick"></a>
## UO.RClick

[Українська](UO-Topic-mouse-keyboard#uo-rclick) · [Русский](RU-UO-Topic-mouse-keyboard#uo-rclick) · [English](EN-UO-Topic-mouse-keyboard#uo-rclick) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-rclick) · [Français](FR-UO-Topic-mouse-keyboard#uo-rclick) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-rclick) · [Español](ES-UO-Topic-mouse-keyboard#uo-rclick) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-rclick) · [日本語](JA-UO-Topic-mouse-keyboard#uo-rclick) · [한국어](KO-UO-Topic-mouse-keyboard#uo-rclick)

<a name="uo-rclick-c-簽章"></a>
### C# 簽章

```csharp
void UO.RClick(object? arg0, object? arg1);
```

合成一次滑鼠點選：右鍵。

<a name="uo-rclick-參數"></a>
### 參數

- `x` — ClassicUO 視窗像素中的 int X，而非世界座標。
- `y` — ClassicUO 視窗像素中的 int Y，而非世界座標。

<a name="uo-rclick-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-rclick-行為"></a>
### 行為

- Bridge 呼叫 WarpMouse(x,y)，更新 Mouse.Position 和 SDL_WarpMouseInWindow，然後MouseButton 向下/向上一次。雙擊之間沒有停頓。
- 需要開啟輸入焦點的 ClassicUO 圖形視窗；否則RequireGameInput拋出InvalidOperationException。 user32 mouse_event 在 Windows 上可用。點下的按鈕/物件取決於目前介面。

<a name="uo-rclick-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-rclick-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.RClick");
UO.RClick(100, 100);
```

<a name="uo-rclick-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 合成一次滑鼠點選：右鍵。

```csharp
UO.RClick(100, 100);
```

<a name="uo-rclick-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- Bridge 呼叫 WarpMouse(x,y)，更新 Mouse.Position 和 SDL_WarpMouseInWindow，然後MouseButton 向下/向上一次。雙擊之間沒有停頓。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = 120;
    var y = 140;
    UO.RClick(x, y);
    return null;
}
```

<a name="uo-rclick-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 需要開啟輸入焦點的 ClassicUO 圖形視窗；否則RequireGameInput拋出InvalidOperationException。 user32 mouse_event 在 Windows 上可用。點下的按鈕/物件取決於目前介面。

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.RClick(x, y);
    }
}
```

---

<a name="uo-rdblclick"></a>
## UO.RDblClick

[Українська](UO-Topic-mouse-keyboard#uo-rdblclick) · [Русский](RU-UO-Topic-mouse-keyboard#uo-rdblclick) · [English](EN-UO-Topic-mouse-keyboard#uo-rdblclick) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-rdblclick) · [Français](FR-UO-Topic-mouse-keyboard#uo-rdblclick) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-rdblclick) · [Español](ES-UO-Topic-mouse-keyboard#uo-rdblclick) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-rdblclick) · [日本語](JA-UO-Topic-mouse-keyboard#uo-rdblclick) · [한국어](KO-UO-Topic-mouse-keyboard#uo-rdblclick)

<a name="uo-rdblclick-c-簽章"></a>
### C# 簽章

```csharp
void UO.RDblClick(object? arg0, object? arg1);
```

合成雙擊滑鼠：右鍵。

<a name="uo-rdblclick-參數"></a>
### 參數

- `x` — ClassicUO 視窗像素中的 int X，而非世界座標。
- `y` — ClassicUO 視窗像素中的 int Y，而非世界座標。

<a name="uo-rdblclick-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-rdblclick-行為"></a>
### 行為

- Bridge 呼叫 WarpMouse(x,y)，更新 Mouse.Position 和 SDL_WarpMouseInWindow，然後MouseButton 向下/向上兩次。雙擊之間沒有停頓。
- 需要開啟輸入焦點的 ClassicUO 圖形視窗；否則RequireGameInput拋出InvalidOperationException。 user32 mouse_event 在 Windows 上可用。點下的按鈕/物件取決於目前介面。

<a name="uo-rdblclick-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-rdblclick-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.RDblClick");
UO.RDblClick(100, 100);
```

<a name="uo-rdblclick-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 合成雙擊滑鼠：右鍵。

```csharp
UO.RDblClick(100, 100);
```

<a name="uo-rdblclick-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- Bridge 呼叫 WarpMouse(x,y)，更新 Mouse.Position 和 SDL_WarpMouseInWindow，然後MouseButton 向下/向上兩次。雙擊之間沒有停頓。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = 120;
    var y = 140;
    UO.RDblClick(x, y);
    return null;
}
```

<a name="uo-rdblclick-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 需要開啟輸入焦點的 ClassicUO 圖形視窗；否則RequireGameInput拋出InvalidOperationException。 user32 mouse_event 在 Windows 上可用。點下的按鈕/物件取決於目前介面。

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.RDblClick(x, y);
    }
}
```
