[Українська](UO-Topic-boats) · [Русский](RU-UO-Topic-boats) · [English](EN-UO-Topic-boats) · [Deutsch](DE-UO-Topic-boats) · [Français](FR-UO-Topic-boats) · [Italiano](IT-UO-Topic-boats) · [Español](ES-UO-Topic-boats) · [繁體中文](ZH-TW-UO-Topic-boats) · [日本語](JA-UO-Topic-boats) · [한국어](KO-UO-Topic-boats)

# 船

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

控制船隻的移動和停止；團隊可用性由當前船隻和伺服器決定。

## 部分

|主題 |命令與解釋 |
| --- | --- |
| MoveBoat | [UO.MoveBoat](ZH-TW-UO-Topic-boats#uomoveboat-1) |
| StopBoat | [UO.StopBoat](ZH-TW-UO-Topic-boats#uostopboat-1) |

<a id="все-команды-темы"></a>
## 所有主題命令

### 船舶管制

[UO.MoveBoat](ZH-TW-UO-Topic-boats#uomoveboat-1) · [UO.StopBoat](ZH-TW-UO-Topic-boats#uostopboat-1)

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.MoveBoat

[參數、結果及所有場景](ZH-TW-UO-Topic-boats#uomoveboat-1)

```csharp
UO.MoveBoat(0, 1);
```

### UO.StopBoat

[參數、結果及所有場景](ZH-TW-UO-Topic-boats#uostopboat-1)

```csharp
UO.StopBoat();
```

## 完整指令說明

---

<a name="uo-moveboat"></a>
## UO.MoveBoat

[Українська](UO-Topic-boats#uomoveboat-1) · [Русский](RU-UO-Topic-boats#uomoveboat-1) · [English](EN-UO-Topic-boats#uomoveboat-1) · [Deutsch](DE-UO-Topic-boats#uomoveboat-1) · [Français](FR-UO-Topic-boats#uomoveboat-1) · [Italiano](IT-UO-Topic-boats#uomoveboat-1) · [Español](ES-UO-Topic-boats#uomoveboat-1) · [繁體中文](ZH-TW-UO-Topic-boats#uomoveboat-1) · [日本語](JA-UO-Topic-boats#uomoveboat-1) · [한국어](KO-UO-Topic-boats#uomoveboat-1)

<a name="uo-moveboat-c-簽章"></a>
### C# 簽章

```csharp
void UO.MoveBoat(object? direction, object? speed);
```

詢問船的方向和速度。

<a name="uo-moveboat-參數"></a>
### 參數

- `direction` —int，初級 3 位元設定方向 0..7: N,NE,E,SE,S,SW,W,NW.
- `speed` - int，僅限於0..255並減少為byte； 0——停止請求。協定代碼，而不是單元/秒的速度。

<a name="uo-moveboat-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-moveboat-行為"></a>
### 行為

- 橋接。 MoveBoat呼叫BoatMovingManager。 MoveRequest((Direction)(方向&7),钳位(速度,0,255))。目前的船隻和控制權由客戶端/伺服器決定。
- 不透過探路者移動角色，不等待步驟，也不回到船座標。伺服器可能會拒絕該請求。

<a name="uo-moveboat-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-moveboat-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.MoveBoat");
UO.MoveBoat(0, 1);
```

<a name="uo-moveboat-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 詢問船的方向和速度。

```csharp
UO.MoveBoat(0, 1);
```

<a name="uo-moveboat-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 橋接。 MoveBoat呼叫BoatMovingManager。 MoveRequest((Direction)(方向&7),钳位(速度,0,255))。目前的船隻和控制權由客戶端/伺服器決定。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.MoveBoat(2, 1);
    UO.Wait(500);
    UO.StopBoat();
    return null;
}
```

<a name="uo-moveboat-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 不透過探路者移動角色，不等待步驟，也不回到船座標。伺服器可能會拒絕該請求。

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
        UO.MoveBoat(0, 0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-moveboat-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-moveboat-uomoveboatdirection-speed--uomoveboatanyany"></a>
#### `UO.MoveBoat(direction, speed)` — `UO.MoveBoat(Any,Any)`

**參數:** `direction` (Any), `speed` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-7#helper-7779ba0956bfcc20).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveBoat`](ZH-TW-Runtime-Helpers-3#helper-325b0fc7a7004202): `bridge.MoveBoat(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "moveboat": bridge.MoveBoat(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-stopboat"></a>
## UO.StopBoat

[Українська](UO-Topic-boats#uostopboat-1) · [Русский](RU-UO-Topic-boats#uostopboat-1) · [English](EN-UO-Topic-boats#uostopboat-1) · [Deutsch](DE-UO-Topic-boats#uostopboat-1) · [Français](FR-UO-Topic-boats#uostopboat-1) · [Italiano](IT-UO-Topic-boats#uostopboat-1) · [Español](ES-UO-Topic-boats#uostopboat-1) · [繁體中文](ZH-TW-UO-Topic-boats#uostopboat-1) · [日本語](JA-UO-Topic-boats#uostopboat-1) · [한국어](KO-UO-Topic-boats#uostopboat-1)

<a name="uo-stopboat-c-簽章"></a>
### C# 簽章

```csharp
void UO.StopBoat();
```

要求船停止行駛。

<a name="uo-stopboat-參數"></a>
### 參數

沒有參數。

<a name="uo-stopboat-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-stopboat-行為"></a>
### 行為

- StopBoat 使用 Player.Direction（或沒有玩家的北向）呼叫 BoatMovingManager.MoveRequest，速度=0。該請求不會返回船隻的伺服器位置。
- 在範例中，UO.Wait僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

<a name="uo-stopboat-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-stopboat-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.StopBoat");
UO.StopBoat();
```

<a name="uo-stopboat-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 要求船停止行駛。

```csharp
UO.StopBoat();
```

<a name="uo-stopboat-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- StopBoat 使用 Player.Direction（或沒有玩家的北向）呼叫 BoatMovingManager.MoveRequest，速度=0。該請求不會返回船隻的伺服器位置。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.StopBoat();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-stopboat-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 在範例中，UO.Wait僅指定腳本暫停；暫停的結束並不能證明伺服器已經完成了請求。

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
        UO.StopBoat();
        UO.Wait(250);
        UO.Print(UO.GetX());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-stopboat-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-stopboat-uostopboat--uostopboat"></a>
#### `UO.StopBoat()` — `UO.StopBoat()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-E#helper-e460f47bf939d01c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopBoat`](ZH-TW-Runtime-Helpers-3#helper-37051420ade6521c): `bridge.StopBoat()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "stopboat": bridge.StopBoat(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
