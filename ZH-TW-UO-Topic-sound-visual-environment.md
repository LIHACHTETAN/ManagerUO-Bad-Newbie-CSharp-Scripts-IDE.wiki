[Українська](UO-Topic-sound-visual-environment) · [Русский](RU-UO-Topic-sound-visual-environment) · [English](EN-UO-Topic-sound-visual-environment) · [Deutsch](DE-UO-Topic-sound-visual-environment) · [Français](FR-UO-Topic-sound-visual-environment) · [Italiano](IT-UO-Topic-sound-visual-environment) · [Español](ES-UO-Topic-sound-visual-environment) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment) · [日本語](JA-UO-Topic-sound-visual-environment) · [한국어](KO-UO-Topic-sound-visual-environment)

# Sound & 視覺環境

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

聲音、燈光、季節和客戶天氣效果。

## 部分

|主題 |命令與解釋 |
| --- | --- |
| Sound | [UO.Sound](ZH-TW-UO-Topic-sound-visual-environment#uo-sound) |
| PlayWav | [UO.PlayWav](ZH-TW-UO-Topic-sound-visual-environment#uo-playwav) |
| Light | [UO.Light](ZH-TW-UO-Topic-sound-visual-environment#uo-light) |
| Season | [UO.SetSeason](ZH-TW-UO-Topic-sound-visual-environment#uo-setseason) |
| Weather Filter | [UO.FilterWeather](ZH-TW-UO-Topic-sound-visual-environment#uo-filterweather) |

<a id="все-команды-темы"></a>
## 所有主題命令

### 環境

[UO.Sound](ZH-TW-UO-Topic-sound-visual-environment#uo-sound) · [UO.PlayWav](ZH-TW-UO-Topic-sound-visual-environment#uo-playwav) · [UO.Alarm](ZH-TW-UO-Topic-sound-visual-environment#uo-alarm) · [UO.Light](ZH-TW-UO-Topic-sound-visual-environment#uo-light) · [UO.SetSeason](ZH-TW-UO-Topic-sound-visual-environment#uo-setseason) · [UO.FilterWeather](ZH-TW-UO-Topic-sound-visual-environment#uo-filterweather) · [UO.TicksAnim](ZH-TW-UO-Topic-sound-visual-environment#uo-ticksanim)

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.PlayWav

[參數、結果及所有場景](ZH-TW-UO-Topic-sound-visual-environment#uo-playwav)

```csharp
UO.Print(UO.PlayWav("alert.wav"));
```

### UO.Light

[參數、結果及所有場景](ZH-TW-UO-Topic-sound-visual-environment#uo-light)

```csharp
UO.Light();
```

## 完整指令說明

---

<a name="uo-alarm"></a>
## UO.Alarm

[Українська](UO-Topic-sound-visual-environment#uo-alarm) · [Русский](RU-UO-Topic-sound-visual-environment#uo-alarm) · [English](EN-UO-Topic-sound-visual-environment#uo-alarm) · [Deutsch](DE-UO-Topic-sound-visual-environment#uo-alarm) · [Français](FR-UO-Topic-sound-visual-environment#uo-alarm) · [Italiano](IT-UO-Topic-sound-visual-environment#uo-alarm) · [Español](ES-UO-Topic-sound-visual-environment#uo-alarm) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uo-alarm) · [日本語](JA-UO-Topic-sound-visual-environment#uo-alarm) · [한국어](KO-UO-Topic-sound-visual-environment#uo-alarm)

<a name="uo-alarm-c-簽章"></a>
### C# 簽章

```csharp
void UO.Alarm();
```

將單字 Alarm 列印到本地 ClassicUO 系統日誌。用作腳本中條件發生情況的註解。

<a name="uo-alarm-參數"></a>
### 參數

沒有參數。

<a name="uo-alarm-傳回值"></a>
### 傳回值

void - 無值。在單獨的行上執行。這不是 bool 或確認用戶已看到該訊息。

<a name="uo-alarm-行為"></a>
### 行為

- 僅註冊不帶參數的UO.Alarm()形式。對於您自己的文本，請使用 UO.Print(text)。
- 此指令不會播放聲音、閃爍圖示或啟動視窗。該訊息保留在本地：不會發送到遊戲聊天室。

<a name="uo-alarm-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-alarm-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.Alarm");
UO.Alarm();
```

<a name="uo-alarm-1標記日記-直接腳本"></a>
#### 1。標記日記-直接腳本

**參數與執行流程：**

- 沒有參數；系統日誌中出現Alarm字樣。

```csharp
UO.Alarm();
```

<a name="uo-alarm-2生命值低時發出警告---腳本功能"></a>
#### 2。生命值低時發出警告 - 腳本功能

**參數與執行流程：**

- Alarm沒有文字選項。 Life 回傳數字HP； Print加入了清晰的原因描述。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Life() < 30))
    {
        UO.Alarm();
        UO.Print("Health is below 30");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-alarm-3標記搜尋結果---腳本類"></a>
#### 3。標記搜尋結果 - 腳本類

**參數與執行流程：**

- 0x0EED - 金色型，-1 - 任何顏色，backpack - 背包。僅當找到serial時才呼叫Alarm；不要立即將此類呼叫放入循環中。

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            UO.Alarm();
            UO.Print("Gold stack found: " + Convert.ToString(item));
        }
        else
        {
            UO.Print("No gold stack in the loaded backpack");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-filterweather"></a>
## UO.FilterWeather

[Українська](UO-Topic-sound-visual-environment#uo-filterweather) · [Русский](RU-UO-Topic-sound-visual-environment#uo-filterweather) · [English](EN-UO-Topic-sound-visual-environment#uo-filterweather) · [Deutsch](DE-UO-Topic-sound-visual-environment#uo-filterweather) · [Français](FR-UO-Topic-sound-visual-environment#uo-filterweather) · [Italiano](IT-UO-Topic-sound-visual-environment#uo-filterweather) · [Español](ES-UO-Topic-sound-visual-environment#uo-filterweather) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uo-filterweather) · [日本語](JA-UO-Topic-sound-visual-environment#uo-filterweather) · [한국어](KO-UO-Topic-sound-visual-environment#uo-filterweather)

<a name="uo-filterweather-c-簽章"></a>
### C# 簽章

```csharp
void UO.FilterWeather();
void UO.FilterWeather(object? arg0);
```

啟用或停用客戶端天氣過濾器。

<a name="uo-filterweather-參數"></a>
### 參數

- `enabled` — 選用值：不含參數，過濾器開啟； 0 關閉，非零 int 開啟。

<a name="uo-filterweather-傳回值"></a>
### 傳回值

void - 無回傳值。

<a name="uo-filterweather-行為"></a>
### 行為

- 將規範化標誌寫入運行時狀態並將其傳遞給管理器。過濾器影響客戶端的處理；伺服器事件和其他日誌設定保持獨立。

<a name="uo-filterweather-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-filterweather-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.FilterWeather");
UO.FilterWeather();
```

<a name="uo-filterweather-1不含參數啟用---直接腳本"></a>
#### 1。不含參數啟用 - 直接腳本

**參數與執行流程：**

- 零個參數意味著包含，而不是讀取。

```csharp
UO.FilterWeather();
```

<a name="uo-filterweather-2關閉-腳本功能"></a>
#### 2。關閉-腳本功能

**參數與執行流程：**

- 顯式的 0 會關閉客戶端過濾器。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.FilterWeather(0);
    return null;
}
```

<a name="uo-filterweather-3開啟然後關閉---腳本類"></a>
#### 3。開啟然後關閉 - 腳本類

**參數與執行流程：**

- 過濾器開啟並明顯返回到關閉狀態。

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
        UO.FilterWeather(1);
        UO.FilterWeather(0);
        return null;
    }
}
```

---

<a name="uo-light"></a>
## UO.Light

[Українська](UO-Topic-sound-visual-environment#uo-light) · [Русский](RU-UO-Topic-sound-visual-environment#uo-light) · [English](EN-UO-Topic-sound-visual-environment#uo-light) · [Deutsch](DE-UO-Topic-sound-visual-environment#uo-light) · [Français](FR-UO-Topic-sound-visual-environment#uo-light) · [Italiano](IT-UO-Topic-sound-visual-environment#uo-light) · [Español](ES-UO-Topic-sound-visual-environment#uo-light) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uo-light) · [日本語](JA-UO-Topic-sound-visual-environment#uo-light) · [한국어](KO-UO-Topic-sound-visual-environment#uo-light)

<a name="uo-light-c-簽章"></a>
### C# 簽章

```csharp
void UO.Light();
void UO.Light(object? arg0);
```

局部設定客戶端的整體照明。

<a name="uo-light-參數"></a>
### 參數

- `value` — 可選整數：0..30，僅限於此範圍。無參形式使用0；這是寫，不是讀。

<a name="uo-light-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-light-行為"></a>
### 行為

- ExecuteLegacyManualAlias 傳遞 Arg(0)，其中缺少的參數是 0。 SetLight 分配Light.Overall 和Light.RealOverall byte 的限定值。
- 不會改變其他玩家的光照，也不會向伺服器請求。以下照明伺服器包可以替代該值。

<a name="uo-light-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-light-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.Light");
UO.Light();
```

<a name="uo-light-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 局部設定客戶端的整體照明。

```csharp
UO.Light();
```

<a name="uo-light-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ExecuteLegacyManualAlias 傳遞 Arg(0)，其中缺少的參數是 0。 SetLight 分配Light.Overall 和Light.RealOverall byte 的限定值。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Light(15);
    return null;
}
```

<a name="uo-light-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 不會改變其他玩家的光照，也不會向伺服器請求。以下照明伺服器包可以替代該值。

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
        UO.Light(99);
        UO.Print("Light clamped to 30");
        return null;
    }
}
```

---

<a name="uo-playwav"></a>
## UO.PlayWav

[Українська](UO-Topic-sound-visual-environment#uo-playwav) · [Русский](RU-UO-Topic-sound-visual-environment#uo-playwav) · [English](EN-UO-Topic-sound-visual-environment#uo-playwav) · [Deutsch](DE-UO-Topic-sound-visual-environment#uo-playwav) · [Français](FR-UO-Topic-sound-visual-environment#uo-playwav) · [Italiano](IT-UO-Topic-sound-visual-environment#uo-playwav) · [Español](ES-UO-Topic-sound-visual-environment#uo-playwav) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uo-playwav) · [日本語](JA-UO-Topic-sound-visual-environment#uo-playwav) · [한국어](KO-UO-Topic-sound-visual-environment#uo-playwav)

<a name="uo-playwav-c-簽章"></a>
### C# 簽章

```csharp
int UO.PlayWav(object? arg0);
```

播放本地音訊檔案。

<a name="uo-playwav-參數"></a>
### 參數

- `file` — 音訊檔案的路徑。絕對路徑被保留，相對路徑從CUOEnviroment.ExecutablePath解析。副檔名本身不被檢查：檔案讀取SoundEffect.FromStream。
- `FileName` — 音訊檔案的路徑。絕對路徑被保留，相對路徑從CUOEnviroment.ExecutablePath解析。副檔名本身不被檢查：檔案讀取SoundEffect.FromStream。

<a name="uo-playwav-傳回值"></a>
### 傳回值

數位標誌 int：1 - sound.Play() 已接受，0 - 無檔案、播放失敗或捕獲錯誤。這不是播放結束。

<a name="uo-playwav-行為"></a>
### 行為

- Bridge 開啟檔案進行讀取，解碼SoundEffect.FromStream，將接收到的聲音儲存在有限的 _sounds 清單中，並在達到限制時刪除/處置舊的聲音。
- 如果檔案/錯誤不存在，則會顯示一則訊息，結果為0。該命令不會等待聲音結束，也不會將檔案傳輸到伺服器。

<a name="uo-playwav-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-playwav-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.PlayWav("alert.wav");
UO.Print("PlayWav: " + Convert.ToString(result));
```

<a name="uo-playwav-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 播放本地音訊檔案。

```csharp
UO.Print(UO.PlayWav("alert.wav"));
```

<a name="uo-playwav-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- Bridge 開啟檔案進行讀取，解碼SoundEffect.FromStream，將接收到的聲音儲存在有限的 _sounds 清單中，並在達到限制時刪除/處置舊的聲音。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.PlayWav("C:\\UO Sounds\\alert.wav"));
    return null;
}
```

<a name="uo-playwav-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 如果檔案/錯誤不存在，則會顯示一則訊息，結果為0。該命令不會等待聲音結束，也不會將檔案傳輸到伺服器。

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
        var accepted = UO.PlayWav("alert.wav");
        if (Truth(accepted == 0))
        {
            UO.Print("Audio file could not be played");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-setseason"></a>
## UO.SetSeason

[Українська](UO-Topic-sound-visual-environment#uo-setseason) · [Русский](RU-UO-Topic-sound-visual-environment#uo-setseason) · [English](EN-UO-Topic-sound-visual-environment#uo-setseason) · [Deutsch](DE-UO-Topic-sound-visual-environment#uo-setseason) · [Français](FR-UO-Topic-sound-visual-environment#uo-setseason) · [Italiano](IT-UO-Topic-sound-visual-environment#uo-setseason) · [Español](ES-UO-Topic-sound-visual-environment#uo-setseason) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uo-setseason) · [日本語](JA-UO-Topic-sound-visual-environment#uo-setseason) · [한국어](KO-UO-Topic-sound-visual-environment#uo-setseason)

<a name="uo-setseason-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetSeason(object? arg0);
```

局部更改顯示的季節。

<a name="uo-setseason-參數"></a>
### 參數

- `season` - int: 0..4; 0以下/4以上的值僅限於最近的邊界。該數字對應於客戶端的枚舉 Season。

<a name="uo-setseason-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-setseason-行為"></a>
### 行為

- Bridge.SetSeason 呼叫 _world.ChangeSeason((Season)clamp(season,0,4), -1)。這是客戶端世界的展示，而不是更改伺服器季節的請求。
- 伺服器資料稍後可能會再次改變季節。該命令不會更改地圖、伺服器天氣或日曆日期。

<a name="uo-setseason-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-setseason-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetSeason");
UO.SetSeason(0);
```

<a name="uo-setseason-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 局部更改顯示的季節。

```csharp
UO.SetSeason(0);
```

<a name="uo-setseason-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- Bridge.SetSeason 呼叫 _world.ChangeSeason((Season)clamp(season,0,4), -1)。這是客戶端世界的展示，而不是更改伺服器季節的請求。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetSeason(4);
    return null;
}
```

<a name="uo-setseason-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 伺服器資料稍後可能會再次改變季節。該命令不會更改地圖、伺服器天氣或日曆日期。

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
        UO.SetSeason(99);
        UO.Print("Season clamped to 4");
        return null;
    }
}
```

---

<a name="uo-sound"></a>
## UO.Sound

[Українська](UO-Topic-sound-visual-environment#uo-sound) · [Русский](RU-UO-Topic-sound-visual-environment#uo-sound) · [English](EN-UO-Topic-sound-visual-environment#uo-sound) · [Deutsch](DE-UO-Topic-sound-visual-environment#uo-sound) · [Français](FR-UO-Topic-sound-visual-environment#uo-sound) · [Italiano](IT-UO-Topic-sound-visual-environment#uo-sound) · [Español](ES-UO-Topic-sound-visual-environment#uo-sound) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uo-sound) · [日本語](JA-UO-Topic-sound-visual-environment#uo-sound) · [한국어](KO-UO-Topic-sound-visual-environment#uo-sound)

<a name="uo-sound-c-簽章"></a>
### C# 簽章

```csharp
void UO.Sound(object? arg0);
```

從客戶端資源在 ID 上播放聲音。

<a name="uo-sound-參數"></a>
### 參數

- `soundId` - int ID 資源聲音UO；不是通往WAV的路徑，也不是持續時間。

<a name="uo-sound-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-sound-行為"></a>
### 行為

- ExecuteLegacyManualAlias 呼叫bridge.PlaySound，其中RequireGameView("PlaySound").Audio.PlaySound(sound) 在遊戲執行緒上執行。
- 需要一個有音訊的開啟圖形視窗。遺失錯誤GUI可能會終止呼叫；該void指令不回傳播放結果。對於本機文件，請使用PlayWav。

<a name="uo-sound-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-sound-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.Sound");
UO.Sound(0x0040);
```

<a name="uo-sound-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 從客戶端資源在 ID 上播放聲音。

```csharp
UO.Sound(0x0040);
```

<a name="uo-sound-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ExecuteLegacyManualAlias 呼叫bridge.PlaySound，其中RequireGameView("PlaySound").Audio.PlaySound(sound) 在遊戲執行緒上執行。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var soundId = 0x0040;
    UO.Sound(soundId);
    return null;
}
```

<a name="uo-sound-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 需要一個有音訊的開啟圖形視窗。遺失錯誤GUI可能會終止呼叫；該Unit指令不回傳播放結果。對於本機文件，請使用PlayWav。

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
        UO.Sound(0x0040);
        UO.Wait(250);
        UO.Print("Sound request made");
        return null;
    }
}
```

---

<a name="uo-ticksanim"></a>
## UO.TicksAnim

[Українська](UO-Topic-sound-visual-environment#uo-ticksanim) · [Русский](RU-UO-Topic-sound-visual-environment#uo-ticksanim) · [English](EN-UO-Topic-sound-visual-environment#uo-ticksanim) · [Deutsch](DE-UO-Topic-sound-visual-environment#uo-ticksanim) · [Français](FR-UO-Topic-sound-visual-environment#uo-ticksanim) · [Italiano](IT-UO-Topic-sound-visual-environment#uo-ticksanim) · [Español](ES-UO-Topic-sound-visual-environment#uo-ticksanim) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uo-ticksanim) · [日本語](JA-UO-Topic-sound-visual-environment#uo-ticksanim) · [한국어](KO-UO-Topic-sound-visual-environment#uo-ticksanim)

<a name="uo-ticksanim-c-簽章"></a>
### C# 簽章

```csharp
int UO.TicksAnim();
```

讀取保存的標記TicksAnim。

<a name="uo-ticksanim-參數"></a>
### 參數

沒有參數。

<a name="uo-ticksanim-傳回值"></a>
### 傳回值

int — 標記 UO.Timer 從運行時開始算起十分之一秒。 0 — 標記尚未設定或事件發生在前十分之一秒內；它不是毫秒或日曆時間。

<a name="uo-ticksanim-行為"></a>
### 行為

- 返回字段ticksAnim。它由 Morph 或非零 Move 結果更新；它不是自動觀察所有手動/伺服器活動。命令本身不會更改標記。
- UO.Timer() - 此標記以十分之一秒為單位計算年齡。不比較不同運行時間之間的分數。

<a name="uo-ticksanim-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-ticksanim-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.TicksAnim();
UO.Print("TicksAnim: " + Convert.ToString(result));
```

<a name="uo-ticksanim-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 讀取保存的標記TicksAnim。

```csharp
var stamp = UO.TicksAnim();
UO.Print(stamp);
```

<a name="uo-ticksanim-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 返回字段ticksAnim。它由 Morph 或非零 Move 結果更新；它不是自動觀察所有手動/伺服器活動。命令本身不會更改標記。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var stamp = UO.TicksAnim();
    var ageTenths = UO.Timer() - stamp;
    UO.Print(ageTenths);
    return null;
}
```

<a name="uo-ticksanim-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- UO.Timer() - 此標記以十分之一秒為單位計算年齡。不比較不同運行時間之間的分數。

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
        var before = UO.TicksAnim();
        UO.Wait(250);
        var after = UO.TicksAnim();
        UO.Print(before = after);
        return null;
    }
}
```
