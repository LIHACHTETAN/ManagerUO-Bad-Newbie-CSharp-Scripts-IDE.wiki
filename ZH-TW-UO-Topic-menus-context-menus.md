[Українська](UO-Topic-menus-context-menus) · [Русский](RU-UO-Topic-menus-context-menus) · [English](EN-UO-Topic-menus-context-menus) · [Deutsch](DE-UO-Topic-menus-context-menus) · [Français](FR-UO-Topic-menus-context-menus) · [Italiano](IT-UO-Topic-menus-context-menus) · [Español](ES-UO-Topic-menus-context-menus) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus) · [日本語](JA-UO-Topic-menus-context-menus) · [한국어](KO-UO-Topic-menus-context-menus)

# 選單和上下文選單

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

舊選單、上下文選單和文字輸入。這些是獨立的機制；從所需選單的答案中取得項目編號。

## 部分

|主題 |命令與解釋 |
| --- | --- |
| AutoMenu | [UO.AutoMenu](ZH-TW-UO-Topic-menus-context-menus#uoautomenu) |
| WaitMenu | [UO.WaitMenu](ZH-TW-UO-Topic-menus-context-menus#uowaitmenu-1) |
| Menu Hooks | [UO.MenuHookPresent](ZH-TW-UO-Topic-menus-context-menus#uomenuhookpresent) · [UO.CancelAllMenuHooks](ZH-TW-UO-Topic-menus-context-menus#uocancelallmenuhooks) |
| 選單項目 | [UO.GetMenuItems](ZH-TW-UO-Topic-menus-context-menus#uogetmenuitems) · [UO.GetMenuItemsEx](ZH-TW-UO-Topic-menus-context-menus#uogetmenuitemsex) · [UO.GetLastMenuItems](ZH-TW-UO-Topic-menus-context-menus#uogetlastmenuitems) |
| CancelMenu | [UO.CancelMenu](ZH-TW-UO-Topic-menus-context-menus#uocancelmenu) |
| Context Menu | [UO.GetContextMenu](ZH-TW-UO-Topic-menus-context-menus#uogetcontextmenu) · [UO.ClearContextMenu](ZH-TW-UO-Topic-menus-context-menus#uoclearcontextmenu) |
| RequestContextMenu | [UO.RequestContextMenu](ZH-TW-UO-Topic-menus-context-menus#uorequestcontextmenu-1) |
| Context Menu Hooks | [UO.SetContextMenuHook](ZH-TW-UO-Topic-menus-context-menus#uosetcontextmenuhook) |

<a id="все-команды-темы"></a>
## 所有主題命令

### 選單

[UO.AutoMenu](ZH-TW-UO-Topic-menus-context-menus#uoautomenu) · [UO.WaitMenu](ZH-TW-UO-Topic-menus-context-menus#uowaitmenu-1) · [UO.GetMenuItems](ZH-TW-UO-Topic-menus-context-menus#uogetmenuitems) · [UO.GetMenuItemsEx](ZH-TW-UO-Topic-menus-context-menus#uogetmenuitemsex) · [UO.GetLastMenuItems](ZH-TW-UO-Topic-menus-context-menus#uogetlastmenuitems) · [UO.MenuHookPresent](ZH-TW-UO-Topic-menus-context-menus#uomenuhookpresent) · [UO.MenuPresent](ZH-TW-UO-Topic-menus-context-menus#uomenupresent) · [UO.CancelAllMenuHooks](ZH-TW-UO-Topic-menus-context-menus#uocancelallmenuhooks) · [UO.CancelMenu](ZH-TW-UO-Topic-menus-context-menus#uocancelmenu) · [UO.CloseMenu](ZH-TW-UO-Topic-menus-context-menus#uoclosemenu) · [UO.WaitingForMenu](ZH-TW-UO-Topic-menus-context-menus#uowaitingformenu) · [UO.WaitingMenu](ZH-TW-UO-Topic-menus-context-menus#uowaitingmenu)

### 內容選單

[UO.GetContextMenu](ZH-TW-UO-Topic-menus-context-menus#uogetcontextmenu) · [UO.RequestContextMenu](ZH-TW-UO-Topic-menus-context-menus#uorequestcontextmenu-1) · [UO.SetContextMenuHook](ZH-TW-UO-Topic-menus-context-menus#uosetcontextmenuhook) · [UO.ClearContextMenu](ZH-TW-UO-Topic-menus-context-menus#uoclearcontextmenu)

### 文字輸入

[UO.WaitTextEntry](ZH-TW-UO-Topic-menus-context-menus#uowaittextentry) · [UO.ConsoleEntryReply](ZH-TW-UO-Topic-menus-context-menus#uoconsoleentryreply) · [UO.ConsoleEntryUnicodeReply](ZH-TW-UO-Topic-menus-context-menus#uoconsoleentryunicodereply)

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.RequestContextMenu

[參數、結果及所有場景](ZH-TW-UO-Topic-menus-context-menus#uorequestcontextmenu-1)

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RequestContextMenu(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.WaitMenu

[參數、結果及所有場景](ZH-TW-UO-Topic-menus-context-menus#uowaitmenu-1)

```csharp
UO.WaitMenu("Craft", "Tools");
```

## 完整指令說明

---

<a name="uo-automenu"></a>
## UO.AutoMenu

[Українська](UO-Topic-menus-context-menus#uoautomenu) · [Русский](RU-UO-Topic-menus-context-menus#uoautomenu) · [English](EN-UO-Topic-menus-context-menus#uoautomenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uoautomenu) · [Français](FR-UO-Topic-menus-context-menus#uoautomenu) · [Italiano](IT-UO-Topic-menus-context-menus#uoautomenu) · [Español](ES-UO-Topic-menus-context-menus#uoautomenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uoautomenu) · [日本語](JA-UO-Topic-menus-context-menus#uoautomenu) · [한국어](KO-UO-Topic-menus-context-menus#uoautomenu)

<a name="uo-automenu-c-簽章"></a>
### C# 簽章

```csharp
void UO.AutoMenu(object? prompt, object? choice);
```

註冊持久性選單掛鉤：當出現具有適當標題的伺服器選單時，用戶端選擇適當的項目。呼叫不開啟選單，也不同步等待。

<a name="uo-automenu-參數"></a>
### 參數

- `prompt` — 伺服器選單標題的子字串。
- `choice` — 選單項目簽署的子字串。

<a name="uo-automenu-傳回值"></a>
### 傳回值

`void`。該呼叫僅註冊一個鉤子，不會報告是否找到選單或是否成功選擇該項目。

<a name="uo-automenu-行為"></a>
### 行為

- 每次更新客戶端時，該鉤子都會尋找尚未關閉且標題包含`prompt`的伺服器選單。如果找到簽名包含`choice`的項目，則客戶端選擇它。該鉤子在選擇後仍保持註冊狀態，因此它將在後續匹配的選單中起作用。您可以使用`UO.CancelMenu()`刪除鉤子。

<a name="uo-automenu-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-automenu-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.AutoMenu");
UO.AutoMenu("Choose material", "Copper");
```

<a name="uo-automenu-1等待標題為選擇材料的選單然後選擇帶有文字銅的項目---直接腳本"></a>
#### 1。等待標題為“選擇材料”的選單，然後選擇帶有文字“銅”的項目。 - 直接腳本

**參數與執行流程：**

- 等待標題為“選擇材料”的選單，然後選擇帶有文字“銅”的項目。

```csharp
UO.AutoMenu("Choose material", "Copper");
```

<a name="uo-automenu-2子字串的比較不區分大小寫-hook-也會影響後續符合的選單---腳本功能"></a>
#### 2。子字串的比較不區分大小寫； hook 也會影響後續符合的選單。 - 腳本功能

**參數與執行流程：**

- 子字串的比較不區分大小寫； hook 也會影響後續符合的選單。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var menuCaption = "choose color";
    var itemCaption = "blue";
    UO.AutoMenu(menuCaption, itemCaption);
    return null;
}
```

<a name="uo-automenu-3在此任務期間註冊一個掛鉤然後刪除該客戶端的所有掛鉤---腳本類"></a>
#### 3。在此任務期間註冊一個掛鉤，然後刪除該客戶端的所有掛鉤。 - 腳本類

**參數與執行流程：**

- 在此任務期間註冊一個掛鉤，然後刪除該客戶端的所有掛鉤。
- 在選單出現之前可以執行其他腳本操作。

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
        UO.AutoMenu("Choose material", "Iron");
        UO.CancelMenu();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-automenu-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-automenu-uoautomenuprompt-choice--uoautomenuanyany"></a>
#### `UO.AutoMenu(prompt, choice)` — `UO.AutoMenu(Any,Any)`

**參數:** `prompt` (Any), `choice` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](ZH-TW-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgeaddmenuhook): `bridge.AddMenuHook(arguments[0].ToString(), arguments[1].ToString(), true)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `arguments[0].ToString()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "automenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(arguments[0].ToString(), arguments[1].ToString(), true);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-cancelallmenuhooks"></a>
## UO.CancelAllMenuHooks

[Українська](UO-Topic-menus-context-menus#uocancelallmenuhooks) · [Русский](RU-UO-Topic-menus-context-menus#uocancelallmenuhooks) · [English](EN-UO-Topic-menus-context-menus#uocancelallmenuhooks) · [Deutsch](DE-UO-Topic-menus-context-menus#uocancelallmenuhooks) · [Français](FR-UO-Topic-menus-context-menus#uocancelallmenuhooks) · [Italiano](IT-UO-Topic-menus-context-menus#uocancelallmenuhooks) · [Español](ES-UO-Topic-menus-context-menus#uocancelallmenuhooks) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uocancelallmenuhooks) · [日本語](JA-UO-Topic-menus-context-menus#uocancelallmenuhooks) · [한국어](KO-UO-Topic-menus-context-menus#uocancelallmenuhooks)

<a name="uo-cancelallmenuhooks-c-簽章"></a>
### C# 簽章

```csharp
void UO.CancelAllMenuHooks();
```

從舊客戶端伺服器選單中刪除所有已註冊的自動掛鉤。

<a name="uo-cancelallmenuhooks-參數"></a>
### 參數

沒有參數。

<a name="uo-cancelallmenuhooks-傳回值"></a>
### 傳回值

void - 無回傳值。

<a name="uo-cancelallmenuhooks-行為"></a>
### 行為

- 呼叫ClearMenuHooks經理。刪除了單一和持久選擇規則，包括AutoMenu和WaitMenu。此指令不會關閉已開啟的選單； CloseMenu 用於此目的。

<a name="uo-cancelallmenuhooks-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-cancelallmenuhooks-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.CancelAllMenuHooks");
UO.CancelAllMenuHooks();
```

<a name="uo-cancelallmenuhooks-1刪除所有鉤子---直接腳本"></a>
#### 1。刪除所有鉤子 - 直接腳本

**參數與執行流程：**

- 刪除適用於整套客戶端選單掛鉤。

```csharp
UO.CancelAllMenuHooks();
```

<a name="uo-cancelallmenuhooks-2限制動作automenu---腳本函數"></a>
#### 2。限制動作AutoMenu - 腳本函數

**參數與執行流程：**

- 立即將鉤子取下；不再自動選擇未來匹配的選單。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AutoMenu("Choose material", "Iron");
    UO.CancelAllMenuHooks();
    return null;
}
```

<a name="uo-cancelallmenuhooks-3停止自動選擇並關閉選單-腳本類"></a>
#### 3。停止自動選擇並關閉選單-腳本類

**參數與執行流程：**

- 第一個指令刪除鉤子；第二個單獨取消開啟舊選單。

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
        UO.CancelAllMenuHooks();
        UO.CloseMenu();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-cancelallmenuhooks-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-cancelallmenuhooks-uocancelallmenuhooks--uocancelallmenuhooks"></a>
#### `UO.CancelAllMenuHooks()` — `UO.CancelAllMenuHooks()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMenuHooks`](ZH-TW-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeclearmenuhooks): `bridge.ClearMenuHooks()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "cancelallmenuhooks": bridge.ClearMenuHooks(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-cancelmenu"></a>
## UO.CancelMenu

[Українська](UO-Topic-menus-context-menus#uocancelmenu) · [Русский](RU-UO-Topic-menus-context-menus#uocancelmenu) · [English](EN-UO-Topic-menus-context-menus#uocancelmenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uocancelmenu) · [Français](FR-UO-Topic-menus-context-menus#uocancelmenu) · [Italiano](IT-UO-Topic-menus-context-menus#uocancelmenu) · [Español](ES-UO-Topic-menus-context-menus#uocancelmenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uocancelmenu) · [日本語](JA-UO-Topic-menus-context-menus#uocancelmenu) · [한국어](KO-UO-Topic-menus-context-menus#uocancelmenu)

<a name="uo-cancelmenu-c-簽章"></a>
### C# 簽章

```csharp
void UO.CancelMenu();
```

從舊客戶端伺服器選單中刪除所有已註冊的自動掛鉤。

<a name="uo-cancelmenu-參數"></a>
### 參數

沒有參數。

<a name="uo-cancelmenu-傳回值"></a>
### 傳回值

void - 無回傳值。

<a name="uo-cancelmenu-行為"></a>
### 行為

- 呼叫ClearMenuHooks經理。刪除了單一和持久選擇規則，包括AutoMenu和WaitMenu。此指令不會關閉已開啟的選單； CloseMenu 用於此目的。

<a name="uo-cancelmenu-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-cancelmenu-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.CancelMenu");
UO.CancelMenu();
```

<a name="uo-cancelmenu-1刪除所有鉤子---直接腳本"></a>
#### 1。刪除所有鉤子 - 直接腳本

**參數與執行流程：**

- 刪除適用於整套客戶端選單掛鉤。

```csharp
UO.CancelMenu();
```

<a name="uo-cancelmenu-2限制動作automenu---腳本函數"></a>
#### 2。限制動作AutoMenu - 腳本函數

**參數與執行流程：**

- 立即將鉤子取下；不再自動選擇未來匹配的選單。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AutoMenu("Choose material", "Iron");
    UO.CancelMenu();
    return null;
}
```

<a name="uo-cancelmenu-3停止自動選擇並關閉選單-腳本類"></a>
#### 3。停止自動選擇並關閉選單-腳本類

**參數與執行流程：**

- 第一個指令刪除鉤子；第二個單獨取消開啟舊選單。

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
        UO.CancelMenu();
        UO.CloseMenu();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-cancelmenu-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-cancelmenu-uocancelmenu--uocancelmenu"></a>
#### `UO.CancelMenu()` — `UO.CancelMenu()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMenuHooks`](ZH-TW-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeclearmenuhooks): `bridge.ClearMenuHooks()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "cancelmenu": bridge.ClearMenuHooks(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clearcontextmenu"></a>
## UO.ClearContextMenu

[Українська](UO-Topic-menus-context-menus#uoclearcontextmenu) · [Русский](RU-UO-Topic-menus-context-menus#uoclearcontextmenu) · [English](EN-UO-Topic-menus-context-menus#uoclearcontextmenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uoclearcontextmenu) · [Français](FR-UO-Topic-menus-context-menus#uoclearcontextmenu) · [Italiano](IT-UO-Topic-menus-context-menus#uoclearcontextmenu) · [Español](ES-UO-Topic-menus-context-menus#uoclearcontextmenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uoclearcontextmenu) · [日本語](JA-UO-Topic-menus-context-menus#uoclearcontextmenu) · [한국어](KO-UO-Topic-menus-context-menus#uoclearcontextmenu)

<a name="uo-clearcontextmenu-c-簽章"></a>
### C# 簽章

```csharp
void UO.ClearContextMenu();
```

刪除目前的本機上下文選單模型。

<a name="uo-clearcontextmenu-參數"></a>
### 參數

沒有參數。

<a name="uo-clearcontextmenu-傳回值"></a>
### 傳回值

void - 無回傳值。

<a name="uo-clearcontextmenu-行為"></a>
### 行為

- 如果存在模型，則呼叫 ServerMenus.Context 上的 Dispose；下一個請求後可能會出現新的伺服器選單。這不是CloseMenu。

<a name="uo-clearcontextmenu-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-clearcontextmenu-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ClearContextMenu");
UO.ClearContextMenu();
```

<a name="uo-clearcontextmenu-1清除狀態-直接腳本"></a>
#### 1。清除狀態-直接腳本

**參數與執行流程：**

- 刪除目前的本機上下文選單模型。

```csharp
UO.ClearContextMenu();
```

<a name="uo-clearcontextmenu-2設定後清除-腳本功能"></a>
#### 2。設定後清除-腳本功能

**參數與執行流程：**

- 讀取快照後刪除本機上下文選單。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var entries = UO.GetContextMenu();
    UO.ClearContextMenu();
    return null;
}
```

<a name="uo-clearcontextmenu-3重新清除---腳本類"></a>
#### 3。重新清除 - 腳本類

**參數與執行流程：**

- 清除空集是可以接受的，並且不會建立新設定。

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
        UO.ClearContextMenu();
        UO.ClearContextMenu();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clearcontextmenu-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-clearcontextmenu-uoclearcontextmenu--uoclearcontextmenu"></a>
#### `UO.ClearContextMenu()` — `UO.ClearContextMenu()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearContextMenu`](ZH-TW-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgeclearcontextmenu): `bridge.ClearContextMenu()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "clearcontextmenu": bridge.ClearContextMenu(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-closemenu"></a>
## UO.CloseMenu

[Українська](UO-Topic-menus-context-menus#uoclosemenu) · [Русский](RU-UO-Topic-menus-context-menus#uoclosemenu) · [English](EN-UO-Topic-menus-context-menus#uoclosemenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uoclosemenu) · [Français](FR-UO-Topic-menus-context-menus#uoclosemenu) · [Italiano](IT-UO-Topic-menus-context-menus#uoclosemenu) · [Español](ES-UO-Topic-menus-context-menus#uoclosemenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uoclosemenu) · [日本語](JA-UO-Topic-menus-context-menus#uoclosemenu) · [한국어](KO-UO-Topic-menus-context-menus#uoclosemenu)

<a name="uo-closemenu-c-簽章"></a>
### C# 簽章

```csharp
void UO.CloseMenu();
```

透過CancelForYoko取消所有活動的舊伺服器選單。

<a name="uo-closemenu-參數"></a>
### 參數

沒有參數。

<a name="uo-closemenu-傳回值"></a>
### 傳回值

void - 無回傳值。

<a name="uo-closemenu-行為"></a>
### 行為

- 迭代快照ServerMenus並丟棄每個模型。不刪除自動選單掛鉤，也不關閉任意指令/介面視窗。

<a name="uo-closemenu-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-closemenu-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.CloseMenu");
UO.CloseMenu();
```

<a name="uo-closemenu-1取消開啟選單-直接腳本"></a>
#### 1。取消開啟選單-直接腳本

**參數與執行流程：**

- 取消適用於舊的MenuGump/伺服器選單。

```csharp
UO.CloseMenu();
```

<a name="uo-closemenu-2移除掛鉤並取消選單-腳本功能"></a>
#### 2。移除掛鉤並取消選單-腳本功能

**參數與執行流程：**

- 自動選擇和開啟選單由單獨的命令處理。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CancelAllMenuHooks();
    UO.CloseMenu();
    return null;
}
```

<a name="uo-closemenu-3查看後取消---腳本類"></a>
#### 3。查看後取消 - 腳本類

**參數與執行流程：**

- 即使取消選單後，清單的快照也會儲存在項目中。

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
        var items = UO.GetLastMenuItems();
        UO.Print(Convert.ToString(ArrayLength(items)));
        UO.CloseMenu();
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-closemenu-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-closemenu-uoclosemenu--uoclosemenu"></a>
#### `UO.CloseMenu()` — `UO.CloseMenu()`

**參數:** 沒有參數。

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseMenu`](ZH-TW-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeclosemenu): `bridge.CloseMenu()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "closemenu": bridge.CloseMenu(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-consoleentryreply"></a>
## UO.ConsoleEntryReply

[Українська](UO-Topic-menus-context-menus#uoconsoleentryreply) · [Русский](RU-UO-Topic-menus-context-menus#uoconsoleentryreply) · [English](EN-UO-Topic-menus-context-menus#uoconsoleentryreply) · [Deutsch](DE-UO-Topic-menus-context-menus#uoconsoleentryreply) · [Français](FR-UO-Topic-menus-context-menus#uoconsoleentryreply) · [Italiano](IT-UO-Topic-menus-context-menus#uoconsoleentryreply) · [Español](ES-UO-Topic-menus-context-menus#uoconsoleentryreply) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uoconsoleentryreply) · [日本語](JA-UO-Topic-menus-context-menus#uoconsoleentryreply) · [한국어](KO-UO-Topic-menus-context-menus#uoconsoleentryreply)

<a name="uo-consoleentryreply-c-簽章"></a>
### C# 簽章

```csharp
void UO.ConsoleEntryReply(object? text);
```

透過 MessageManager.SendServerPromptResponse 以文字回覆活動伺服器提示。

<a name="uo-consoleentryreply-參數"></a>
### 參數

- `text` — 要轉換為字串的值。空字串作為空響應發送。

<a name="uo-consoleentryreply-傳回值"></a>
### 傳回值

void - 無回傳值。

<a name="uo-consoleentryreply-行為"></a>
### 行為

- 兩隊前往ReplyServerPrompt。根據已儲存的伺服器提示狀態選擇套件類型ASCII/Unicode；命令名稱不強制進行單獨的編碼。如果沒有活動提示，經理不會發送回應。

<a name="uo-consoleentryreply-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-consoleentryreply-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ConsoleEntryReply");
UO.ConsoleEntryReply("reply");
```

<a name="uo-consoleentryreply-1回答提示---直接腳本"></a>
#### 1。回答提示 - 直接腳本

**參數與執行流程：**

- 發送是指當前伺服器輸入的請求。

```csharp
UO.ConsoleEntryReply("reply");
```

<a name="uo-consoleentryreply-2空響應---腳本函數"></a>
#### 2。空響應 - 腳本函數

**參數與執行流程：**

- 空文本將作為空響應發送給經理。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ConsoleEntryReply("");
    return null;
}
```

<a name="uo-consoleentryreply-3變數的回應---腳本類"></a>
#### 3。變數的回應 - 腳本類

**參數與執行流程：**

- 變數名稱不會影響所選的伺服器提示格式。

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
        var reply = "New item name";
        UO.ConsoleEntryReply(reply);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-consoleentryreply-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-consoleentryreply-uoconsoleentryreplytext--uoconsoleentryreplyany"></a>
#### `UO.ConsoleEntryReply(text)` — `UO.ConsoleEntryReply(Any)`

**參數:** `text` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReplyServerPrompt`](ZH-TW-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgereplyserverprompt): `bridge.ReplyServerPrompt(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "consoleentryreply":

                case "consoleentryunicodereply": bridge.ReplyServerPrompt(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-consoleentryunicodereply"></a>
## UO.ConsoleEntryUnicodeReply

[Українська](UO-Topic-menus-context-menus#uoconsoleentryunicodereply) · [Русский](RU-UO-Topic-menus-context-menus#uoconsoleentryunicodereply) · [English](EN-UO-Topic-menus-context-menus#uoconsoleentryunicodereply) · [Deutsch](DE-UO-Topic-menus-context-menus#uoconsoleentryunicodereply) · [Français](FR-UO-Topic-menus-context-menus#uoconsoleentryunicodereply) · [Italiano](IT-UO-Topic-menus-context-menus#uoconsoleentryunicodereply) · [Español](ES-UO-Topic-menus-context-menus#uoconsoleentryunicodereply) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uoconsoleentryunicodereply) · [日本語](JA-UO-Topic-menus-context-menus#uoconsoleentryunicodereply) · [한국어](KO-UO-Topic-menus-context-menus#uoconsoleentryunicodereply)

<a name="uo-consoleentryunicodereply-c-簽章"></a>
### C# 簽章

```csharp
void UO.ConsoleEntryUnicodeReply(object? text);
```

透過 MessageManager.SendServerPromptResponse 以文字回覆活動伺服器提示。

<a name="uo-consoleentryunicodereply-參數"></a>
### 參數

- `text` — 要轉換為字串的值。空字串作為空響應發送。

<a name="uo-consoleentryunicodereply-傳回值"></a>
### 傳回值

void - 無回傳值。

<a name="uo-consoleentryunicodereply-行為"></a>
### 行為

- 兩隊前往ReplyServerPrompt。根據已儲存的伺服器提示狀態選擇套件類型ASCII/Unicode；命令名稱不強制進行單獨的編碼。如果沒有活動提示，經理不會發送回應。

<a name="uo-consoleentryunicodereply-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-consoleentryunicodereply-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.ConsoleEntryUnicodeReply");
UO.ConsoleEntryUnicodeReply("reply");
```

<a name="uo-consoleentryunicodereply-1回答提示---直接腳本"></a>
#### 1。回答提示 - 直接腳本

**參數與執行流程：**

- 發送是指當前伺服器輸入的請求。

```csharp
UO.ConsoleEntryUnicodeReply("reply");
```

<a name="uo-consoleentryunicodereply-2空響應---腳本函數"></a>
#### 2。空響應 - 腳本函數

**參數與執行流程：**

- 空文本將作為空響應發送給經理。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ConsoleEntryUnicodeReply("");
    return null;
}
```

<a name="uo-consoleentryunicodereply-3變數的回應---腳本類"></a>
#### 3。變數的回應 - 腳本類

**參數與執行流程：**

- 變數名稱不會影響所選的伺服器提示格式。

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
        var reply = "New item name";
        UO.ConsoleEntryUnicodeReply(reply);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-consoleentryunicodereply-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-consoleentryunicodereply-uoconsoleentryunicodereplytext--uoconsoleentryunicodereplyany"></a>
#### `UO.ConsoleEntryUnicodeReply(text)` — `UO.ConsoleEntryUnicodeReply(Any)`

**參數:** `text` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReplyServerPrompt`](ZH-TW-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgereplyserverprompt): `bridge.ReplyServerPrompt(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "consoleentryreply":

                case "consoleentryunicodereply": bridge.ReplyServerPrompt(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getcontextmenu"></a>
## UO.GetContextMenu

[Українська](UO-Topic-menus-context-menus#uogetcontextmenu) · [Русский](RU-UO-Topic-menus-context-menus#uogetcontextmenu) · [English](EN-UO-Topic-menus-context-menus#uogetcontextmenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uogetcontextmenu) · [Français](FR-UO-Topic-menus-context-menus#uogetcontextmenu) · [Italiano](IT-UO-Topic-menus-context-menus#uogetcontextmenu) · [Español](ES-UO-Topic-menus-context-menus#uogetcontextmenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uogetcontextmenu) · [日本語](JA-UO-Topic-menus-context-menus#uogetcontextmenu) · [한국어](KO-UO-Topic-menus-context-menus#uogetcontextmenu)

<a name="uo-getcontextmenu-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.GetContextMenu();
```

讀取目前上下文選單模型的項目字串。

<a name="uo-getcontextmenu-參數"></a>
### 參數

沒有參數。

<a name="uo-getcontextmenu-傳回值"></a>
### 傳回值

來自 ServerMenus.Context.GetYokoItems() 的字串陣列；如果沒有模型，則為空數組。

<a name="uo-getcontextmenu-行為"></a>
### 行為

- 不發送RequestContextMenu，也不等待伺服器回應。要獲得新選單，請先單獨請求並等待模型出現。 ClearContextMenu 讀取後刪除模型。

<a name="uo-getcontextmenu-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getcontextmenu-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.GetContextMenu();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getcontextmenu-1讀取目前選單---直接腳本"></a>
#### 1。讀取目前選單 - 直接腳本

**參數與執行流程：**

- 讀取現有模型。

```csharp
var entries = UO.GetContextMenu();
for (int i = (int)(0); i <= ArrayLength(entries)-1; i += (int)(1))
{
    UO.Print(entries[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getcontextmenu-2請求並稍後閱讀---腳本函數"></a>
#### 2。請求並稍後閱讀 - 腳本函數

**參數與執行流程：**

- 500 ms - 範例暫停，不保證伺服器回應；空數組是可以接受的。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.RequestContextMenu(UO.Self());
    await Delay(500);
    var entries = UO.GetContextMenu();
    UO.Print(Convert.ToString(ArrayLength(entries)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getcontextmenu-3清理前的快照---腳本類"></a>
#### 3。清理前的快照 - 腳本類

**參數與執行流程：**

- 清除選單模型後儲存的陣列不會消失。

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
        var entries = UO.GetContextMenu();
        UO.ClearContextMenu();
        UO.Print(Convert.ToString(ArrayLength(entries)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getcontextmenu-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-getcontextmenu-uogetcontextmenu--uogetcontextmenu"></a>
#### `UO.GetContextMenu()` — `UO.GetContextMenu()`

**參數:** 沒有參數。

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-8).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](ZH-TW-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuostringarray): `StringArray(bridge.GetContextMenu())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContextMenu`](ZH-TW-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgegetcontextmenu): `bridge.GetContextMenu()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "getcontextmenu": return StringArray(bridge.GetContextMenu());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getlastmenuitems"></a>
## UO.GetLastMenuItems

[Українська](UO-Topic-menus-context-menus#uogetlastmenuitems) · [Русский](RU-UO-Topic-menus-context-menus#uogetlastmenuitems) · [English](EN-UO-Topic-menus-context-menus#uogetlastmenuitems) · [Deutsch](DE-UO-Topic-menus-context-menus#uogetlastmenuitems) · [Français](FR-UO-Topic-menus-context-menus#uogetlastmenuitems) · [Italiano](IT-UO-Topic-menus-context-menus#uogetlastmenuitems) · [Español](ES-UO-Topic-menus-context-menus#uogetlastmenuitems) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uogetlastmenuitems) · [日本語](JA-UO-Topic-menus-context-menus#uogetlastmenuitems) · [한국어](KO-UO-Topic-menus-context-menus#uogetlastmenuitems)

<a name="uo-getlastmenuitems-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.GetLastMenuItems();
```

讀取已開啟的舊伺服器選單的項目。

<a name="uo-getlastmenuitems-參數"></a>
### 參數

沒有參數。

<a name="uo-getlastmenuitems-傳回值"></a>
### 傳回值

字串數組。項目名稱/描述行GetYokoItems。缺少合适的菜单会导致空数组。

<a name="uo-getlastmenuitems-行為"></a>
### 行為

- 選擇最後一張照片選單ServerMenus。該命令不會打開選單，不會放置掛鉤，也不會選擇項目。這不是上下文選單或常規伺服器命令。
- 此順序對應於模型的點。此清單是一個快照；後續選單變更不會更新已儲存的陣列。

<a name="uo-getlastmenuitems-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getlastmenuitems-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.GetLastMenuItems();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getlastmenuitems-1顯示所有項目---直接腳本"></a>
#### 1。顯示所有項目 - 直接腳本

**參數與執行流程：**

- 空數組是循環安全的。

```csharp
var items = UO.GetLastMenuItems();
for (int i = (int)(0); i <= ArrayLength(items)-1; i += (int)(1))
{
    UO.Print(items[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getlastmenuitems-2第一點是腳本函數"></a>
#### 2。第一點是腳本函數

**參數與執行流程：**

- 索引0在檢查大小後只讀。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetLastMenuItems();
    if (Truth(ArrayLength(items) > 0))
    {
        UO.Print(items[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlastmenuitems-3關閉前儲存快照---腳本類"></a>
#### 3。關閉前儲存快照 - 腳本類

**參數與執行流程：**

- 取消伺服器選單後，陣列仍然可用。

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
        var items = UO.GetLastMenuItems();
        UO.CloseMenu();
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getlastmenuitems-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-getlastmenuitems-uogetlastmenuitems--uogetlastmenuitems"></a>
#### `UO.GetLastMenuItems()` — `UO.GetLastMenuItems()`

**參數:** 沒有參數。

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-6).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](ZH-TW-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuostringarray): `StringArray(bridge.GetLastMenuItems())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuItems`](ZH-TW-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgegetlastmenuitems): `bridge.GetLastMenuItems()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "getlastmenuitems": return StringArray(bridge.GetLastMenuItems());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getmenuitems"></a>
## UO.GetMenuItems

[Українська](UO-Topic-menus-context-menus#uogetmenuitems) · [Русский](RU-UO-Topic-menus-context-menus#uogetmenuitems) · [English](EN-UO-Topic-menus-context-menus#uogetmenuitems) · [Deutsch](DE-UO-Topic-menus-context-menus#uogetmenuitems) · [Français](FR-UO-Topic-menus-context-menus#uogetmenuitems) · [Italiano](IT-UO-Topic-menus-context-menus#uogetmenuitems) · [Español](ES-UO-Topic-menus-context-menus#uogetmenuitems) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uogetmenuitems) · [日本語](JA-UO-Topic-menus-context-menus#uogetmenuitems) · [한국어](KO-UO-Topic-menus-context-menus#uogetmenuitems)

<a name="uo-getmenuitems-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.GetMenuItems(object? caption);
```

讀取已開啟的舊伺服器選單的項目。

<a name="uo-getmenuitems-參數"></a>
### 參數

- `caption` — 舊伺服器選單標題的子字串；搜尋OrdinalIgnoreCase。空白行匹配任何標題。

<a name="uo-getmenuitems-傳回值"></a>
### 傳回值

字串數組。項目名稱/描述行GetYokoItems。缺少合适的菜单会导致空数组。

<a name="uo-getmenuitems-行為"></a>
### 行為

- 選擇具有匹配標題子字串的最後一個非已配置選單。該命令不會打開選單，不會放置掛鉤，也不會選擇項目。這不是上下文選單或常規伺服器命令。
- 此順序對應於模型的點。此清單是一個快照；後續選單變更不會更新已儲存的陣列。

<a name="uo-getmenuitems-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getmenuitems-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.GetMenuItems("");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getmenuitems-1顯示所有項目---直接腳本"></a>
#### 1。顯示所有項目 - 直接腳本

**參數與執行流程：**

- 空數組是循環安全的。

```csharp
var items = UO.GetMenuItems("");
for (int i = (int)(0); i <= ArrayLength(items)-1; i += (int)(1))
{
    UO.Print(items[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getmenuitems-2第一點是腳本函數"></a>
#### 2。第一點是腳本函數

**參數與執行流程：**

- 索引0在檢查大小後只讀。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetMenuItems("");
    if (Truth(ArrayLength(items) > 0))
    {
        UO.Print(items[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmenuitems-3關閉前儲存快照---腳本類"></a>
#### 3。關閉前儲存快照 - 腳本類

**參數與執行流程：**

- 取消伺服器選單後，陣列仍然可用。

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
        var items = UO.GetMenuItems("");
        UO.CloseMenu();
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmenuitems-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-getmenuitems-uogetmenuitemscaption--uogetmenuitemsany"></a>
#### `UO.GetMenuItems(caption)` — `UO.GetMenuItems(Any)`

**參數:** `caption` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-9).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](ZH-TW-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuostringarray): `StringArray(bridge.GetMenuItems(Text(0), false))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMenuItems`](ZH-TW-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgegetmenuitems): `bridge.GetMenuItems(Text(0), false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "getmenuitems": return StringArray(bridge.GetMenuItems(Text(0), false));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getmenuitemsex"></a>
## UO.GetMenuItemsEx

[Українська](UO-Topic-menus-context-menus#uogetmenuitemsex) · [Русский](RU-UO-Topic-menus-context-menus#uogetmenuitemsex) · [English](EN-UO-Topic-menus-context-menus#uogetmenuitemsex) · [Deutsch](DE-UO-Topic-menus-context-menus#uogetmenuitemsex) · [Français](FR-UO-Topic-menus-context-menus#uogetmenuitemsex) · [Italiano](IT-UO-Topic-menus-context-menus#uogetmenuitemsex) · [Español](ES-UO-Topic-menus-context-menus#uogetmenuitemsex) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uogetmenuitemsex) · [日本語](JA-UO-Topic-menus-context-menus#uogetmenuitemsex) · [한국어](KO-UO-Topic-menus-context-menus#uogetmenuitemsex)

<a name="uo-getmenuitemsex-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.GetMenuItemsEx(object? caption);
```

讀取已開啟的舊伺服器選單的項目。

<a name="uo-getmenuitemsex-參數"></a>
### 參數

- `caption` — 舊伺服器選單標題的子字串；搜尋OrdinalIgnoreCase。空白行匹配任何標題。

<a name="uo-getmenuitemsex-傳回值"></a>
### 傳回值

字串數組。字串graphicHex|hueHex|索引|名稱，例如0x0001|0x0000|1|選擇。缺少合適的選單會導致空數組。

<a name="uo-getmenuitemsex-行為"></a>
### 行為

- 選擇具有匹配標題子字串的最後一個非已配置選單。該命令不會打開選單，不會放置掛鉤，也不會選擇項目。這不是上下文選單或常規伺服器命令。
- 此順序對應於模型的點。此清單是一個快照；後續選單變更不會更新已儲存的陣列。

<a name="uo-getmenuitemsex-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-getmenuitemsex-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.GetMenuItemsEx("");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getmenuitemsex-1顯示所有項目---直接腳本"></a>
#### 1。顯示所有項目 - 直接腳本

**參數與執行流程：**

- 空數組是循環安全的。

```csharp
var items = UO.GetMenuItemsEx("");
for (int i = (int)(0); i <= ArrayLength(items)-1; i += (int)(1))
{
    UO.Print(items[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getmenuitemsex-2第一點是腳本函數"></a>
#### 2。第一點是腳本函數

**參數與執行流程：**

- 索引0在檢查大小後只讀。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetMenuItemsEx("");
    if (Truth(ArrayLength(items) > 0))
    {
        UO.Print(items[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmenuitemsex-3關閉前儲存快照---腳本類"></a>
#### 3。關閉前儲存快照 - 腳本類

**參數與執行流程：**

- 取消伺服器選單後，陣列仍然可用。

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
        var items = UO.GetMenuItemsEx("");
        UO.CloseMenu();
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmenuitemsex-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-getmenuitemsex-uogetmenuitemsexcaption--uogetmenuitemsexany"></a>
#### `UO.GetMenuItemsEx(caption)` — `UO.GetMenuItemsEx(Any)`

**參數:** `caption` (Any)

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-8).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](ZH-TW-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuostringarray): `StringArray(bridge.GetMenuItems(Text(0), true))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMenuItems`](ZH-TW-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgegetmenuitems): `bridge.GetMenuItems(Text(0), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "getmenuitemsex": return StringArray(bridge.GetMenuItems(Text(0), true));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-menuhookpresent"></a>
## UO.MenuHookPresent

[Українська](UO-Topic-menus-context-menus#uomenuhookpresent) · [Русский](RU-UO-Topic-menus-context-menus#uomenuhookpresent) · [English](EN-UO-Topic-menus-context-menus#uomenuhookpresent) · [Deutsch](DE-UO-Topic-menus-context-menus#uomenuhookpresent) · [Français](FR-UO-Topic-menus-context-menus#uomenuhookpresent) · [Italiano](IT-UO-Topic-menus-context-menus#uomenuhookpresent) · [Español](ES-UO-Topic-menus-context-menus#uomenuhookpresent) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uomenuhookpresent) · [日本語](JA-UO-Topic-menus-context-menus#uomenuhookpresent) · [한국어](KO-UO-Topic-menus-context-menus#uomenuhookpresent)

<a name="uo-menuhookpresent-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.MenuHookPresent();
```

讀取已註冊的選單掛鉤的存在。

<a name="uo-menuhookpresent-參數"></a>
### 參數

沒有參數。

<a name="uo-menuhookpresent-傳回值"></a>
### 傳回值

數字標誌 int：1 - _manager。 HasMenuHooks、0 - 無鉤子。菜單本身可能仍然丟失。

<a name="uo-menuhookpresent-行為"></a>
### 行為

- 讀取已註冊的選單掛鉤的存在。不等待選單，不檢查伺服器口令，也不消耗鉤子。
- 讀取目前本地狀態。沒有軟體包、目標或自動更新；個別讀取可能會看到不同的狀態。

<a name="uo-menuhookpresent-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-menuhookpresent-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.MenuHookPresent();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-menuhookpresent-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 讀取已註冊的選單掛鉤的存在。

```csharp
UO.Print(UO.MenuHookPresent());
```

<a name="uo-menuhookpresent-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 讀取已註冊的選單掛鉤的存在。不等待選單，不檢查伺服器口令，也不消耗鉤子。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitMenu("Craft", "Tools");
    UO.Print(UO.MenuHookPresent());
    return null;
}
```

<a name="uo-menuhookpresent-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 讀取目前本地狀態。沒有軟體包、目標或自動更新；個別讀取可能會看到不同的狀態。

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
        var before = UO.MenuHookPresent();
        UO.Wait(500);
        var after = UO.MenuHookPresent();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-menuhookpresent-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-menuhookpresent-uomenuhookpresent--uomenuhookpresent"></a>
#### `UO.MenuHookPresent()` — `UO.MenuHookPresent()`

**參數:** 沒有參數。

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-21).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MenuHookPresent`](ZH-TW-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgemenuhookpresent): `bridge.MenuHookPresent()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "menuhookpresent": return new InjectionValue(bridge.MenuHookPresent());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-menupresent"></a>
## UO.MenuPresent

[Українська](UO-Topic-menus-context-menus#uomenupresent) · [Русский](RU-UO-Topic-menus-context-menus#uomenupresent) · [English](EN-UO-Topic-menus-context-menus#uomenupresent) · [Deutsch](DE-UO-Topic-menus-context-menus#uomenupresent) · [Français](FR-UO-Topic-menus-context-menus#uomenupresent) · [Italiano](IT-UO-Topic-menus-context-menus#uomenupresent) · [Español](ES-UO-Topic-menus-context-menus#uomenupresent) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uomenupresent) · [日本語](JA-UO-Topic-menus-context-menus#uomenupresent) · [한국어](KO-UO-Topic-menus-context-menus#uomenupresent)

<a name="uo-menupresent-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.MenuPresent();
```

MenuPresent直接呼叫WaitingMenu。

<a name="uo-menupresent-參數"></a>
### 參數

沒有參數。

<a name="uo-menupresent-傳回值"></a>
### 傳回值

數字標誌int：1 - 有伺服器選單，0 - 沒有。

<a name="uo-menupresent-行為"></a>
### 行為

- MenuPresent直接呼叫WaitingMenu。不檢查 GetGumpsCount、上下文選單或註冊的掛鉤。
- 讀取目前本地狀態。沒有軟體包、目標或自動更新；個別讀取可能會看到不同的狀態。

<a name="uo-menupresent-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-menupresent-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.MenuPresent();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-menupresent-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- MenuPresent直接呼叫WaitingMenu。

```csharp
UO.Print(UO.MenuPresent());
```

<a name="uo-menupresent-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- MenuPresent直接呼叫WaitingMenu。不檢查 GetGumpsCount、上下文選單或註冊的掛鉤。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.MenuPresent()))
    {
        UO.Print(UO.GetLastMenuItems());
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-menupresent-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 讀取目前本地狀態。沒有軟體包、目標或自動更新；個別讀取可能會看到不同的狀態。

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
        var before = UO.MenuPresent();
        UO.Wait(500);
        var after = UO.MenuPresent();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-menupresent-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-menupresent-uomenupresent--uomenupresent"></a>
#### `UO.MenuPresent()` — `UO.MenuPresent()`

**參數:** 沒有參數。

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-11).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MenuPresent`](ZH-TW-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgemenupresent): `bridge.MenuPresent()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "menupresent": return new InjectionValue(bridge.MenuPresent());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-requestcontextmenu"></a>
## UO.RequestContextMenu

[Українська](UO-Topic-menus-context-menus#uorequestcontextmenu-1) · [Русский](RU-UO-Topic-menus-context-menus#uorequestcontextmenu-1) · [English](EN-UO-Topic-menus-context-menus#uorequestcontextmenu-1) · [Deutsch](DE-UO-Topic-menus-context-menus#uorequestcontextmenu-1) · [Français](FR-UO-Topic-menus-context-menus#uorequestcontextmenu-1) · [Italiano](IT-UO-Topic-menus-context-menus#uorequestcontextmenu-1) · [Español](ES-UO-Topic-menus-context-menus#uorequestcontextmenu-1) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uorequestcontextmenu-1) · [日本語](JA-UO-Topic-menus-context-menus#uorequestcontextmenu-1) · [한국어](KO-UO-Topic-menus-context-menus#uorequestcontextmenu-1)

<a name="uo-requestcontextmenu-c-簽章"></a>
### C# 簽章

```csharp
void UO.RequestContextMenu(object? objID);
```

請求物件的上下文選單。

<a name="uo-requestcontextmenu-參數"></a>
### 參數

- `objID` — 序列/ID 物件：int，數字/十六進位字串或已建立的別名，例如「lasttarget」。這不是graphic/type。在採取行動之前檢查裝載的物體。

<a name="uo-requestcontextmenu-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-requestcontextmenu-行為"></a>
### 行為

- 腳本的明確請求不需要 Shift，也不受 GUI 的 HoldShiftForContext 偏好影響。請另以 GetContextMenu 讀取回覆；本指令不選取項目。一般 GUI 點擊仍保留 Shift 檢查。
- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

<a name="uo-requestcontextmenu-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-requestcontextmenu-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.RequestContextMenu");
UO.RequestContextMenu(UO.GetSerial("lasttarget"));
```

<a name="uo-requestcontextmenu-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 請求物件的上下文選單。

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RequestContextMenu(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-requestcontextmenu-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 腳本的明確請求不需要 Shift，也不受 GUI 的 HoldShiftForContext 偏好影響。請另以 GetContextMenu 讀取回覆；本指令不選取項目。一般 GUI 點擊仍保留 Shift 檢查。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.RequestContextMenu(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-requestcontextmenu-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.RequestContextMenu(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-requestcontextmenu-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-requestcontextmenu-uorequestcontextmenuobjid--uorequestcontextmenuany"></a>
#### `UO.RequestContextMenu(objID)` — `UO.RequestContextMenu(Any)`

**參數:** `objID` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-14).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestContextMenu`](ZH-TW-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgerequestcontextmenu): `bridge.RequestContextMenu(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "requestcontextmenu": bridge.RequestContextMenu(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setcontextmenuhook"></a>
## UO.SetContextMenuHook

[Українська](UO-Topic-menus-context-menus#uosetcontextmenuhook) · [Русский](RU-UO-Topic-menus-context-menus#uosetcontextmenuhook) · [English](EN-UO-Topic-menus-context-menus#uosetcontextmenuhook) · [Deutsch](DE-UO-Topic-menus-context-menus#uosetcontextmenuhook) · [Français](FR-UO-Topic-menus-context-menus#uosetcontextmenuhook) · [Italiano](IT-UO-Topic-menus-context-menus#uosetcontextmenuhook) · [Español](ES-UO-Topic-menus-context-menus#uosetcontextmenuhook) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uosetcontextmenuhook) · [日本語](JA-UO-Topic-menus-context-menus#uosetcontextmenuhook) · [한국어](KO-UO-Topic-menus-context-menus#uosetcontextmenuhook)

<a name="uo-setcontextmenuhook-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetContextMenuHook(object? menuID, object? entryNumber);
```

註冊上下文選單項目的一次性選擇。

<a name="uo-setcontextmenuhook-參數"></a>
### 參數

- `menuID` — 選單物件的序列，簡化為uint； 0 適合任何 serial。這不是伺服器阿甘ID。
- `entryNumber`－零點索引；負值將停用掛起的上下文掛鉤。 0..GetArrayLength(UO.GetContextMenu())-1。

<a name="uo-setcontextmenuhook-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-setcontextmenuhook-行為"></a>
### 行為

- Bridge將資料傳遞到_manager.SetContextMenuHook，其中儲存_contextMenuSerial/_contextMenuEntry。 ProcessMenuHooks 處理程序等待現有的符合上下文選單。
- 如果SelectYokoItem成功，則字段被清除為0/-1。此設定器不需要選單：單獨使用RequestContextMenu。呼叫本身不會阻止或確認伺服器操作。

<a name="uo-setcontextmenuhook-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-setcontextmenuhook-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetContextMenuHook");
UO.SetContextMenuHook(0, 0);
```

<a name="uo-setcontextmenuhook-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 註冊上下文選單項目的一次性選擇。

```csharp
UO.SetContextMenuHook(0, 0);
```

<a name="uo-setcontextmenuhook-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- Bridge將資料傳遞到_manager.SetContextMenuHook，其中儲存_contextMenuSerial/_contextMenuEntry。 ProcessMenuHooks 處理程序等待現有的符合上下文選單。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("lasttarget");
    UO.SetContextMenuHook(UO.Hex2Int(id), 0);
    UO.RequestContextMenu(id);
    return null;
}
```

<a name="uo-setcontextmenuhook-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 如果SelectYokoItem成功，則字段被清除為0/-1。此設定器不需要選單：單獨使用RequestContextMenu。呼叫本身不會阻止或確認伺服器操作。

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
        UO.SetContextMenuHook(0, -1);
        UO.Print(UO.GetContextMenu());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setcontextmenuhook-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-setcontextmenuhook-uosetcontextmenuhookmenuid-entrynumber--uosetcontextmenuhookanyany"></a>
#### `UO.SetContextMenuHook(menuID, entryNumber)` — `UO.SetContextMenuHook(Any,Any)`

**參數:** `menuID` (Any), `entryNumber` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-19).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetContextMenuHook`](ZH-TW-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgesetcontextmenuhook): `bridge.SetContextMenuHook(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "setcontextmenuhook": bridge.SetContextMenuHook(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waitmenu"></a>
## UO.WaitMenu

[Українська](UO-Topic-menus-context-menus#uowaitmenu-1) · [Русский](RU-UO-Topic-menus-context-menus#uowaitmenu-1) · [English](EN-UO-Topic-menus-context-menus#uowaitmenu-1) · [Deutsch](DE-UO-Topic-menus-context-menus#uowaitmenu-1) · [Français](FR-UO-Topic-menus-context-menus#uowaitmenu-1) · [Italiano](IT-UO-Topic-menus-context-menus#uowaitmenu-1) · [Español](ES-UO-Topic-menus-context-menus#uowaitmenu-1) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uowaitmenu-1) · [日本語](JA-UO-Topic-menus-context-menus#uowaitmenu-1) · [한국어](KO-UO-Topic-menus-context-menus#uowaitmenu-1)

<a name="uo-waitmenu-c-簽章"></a>
### C# 簽章

```csharp
void UO.WaitMenu(object? menuCaption, object? elementCaption);
void UO.WaitMenu(object? prompt1, object? choice1, object? prompt2, object? choice2);
void UO.WaitMenu(object? prompt1, object? choice1, object? prompt2, object? choice2, object? prompt3, object? choice3);
```

最多註冊三個一次性菜單掛鉤。

<a name="uo-waitmenu-參數"></a>
### 參數

- `menuCaption / prompt1 / prompt2 / prompt3` — 伺服器選單標題範本字串。對在訂單頭、元素中傳遞。
- `menuCaption` — 伺服器選單標題範本字串。對在訂單頭、元素中傳遞。
- `prompt1` — 伺服器選單標題範本字串。對在訂單頭、元素中傳遞。
- `prompt2` — 伺服器選單標題範本字串。對在訂單頭、元素中傳遞。
- `prompt3` — 伺服器選單標題範本字串。對在訂單頭、元素中傳遞。
- `elementCaption / choice1 / choice2 / choice3` — 用於為對應標題選擇元素的行。不是 ID 常規阿甘按鈕。
- `elementCaption` — 用於為對應標題選擇元素的行。不是 ID 常規阿甘按鈕。
- `choice1` — 用於為對應標題選擇元素的行。不是 ID 常規阿甘按鈕。
- `choice2` — 用於為對應標題選擇元素的行。不是 ID 常規阿甘按鈕。
- `choice3` — 用於為對應標題選擇元素的行。不是 ID 常規阿甘按鈕。

<a name="uo-waitmenu-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-waitmenu-行為"></a>
### 行為

- 每對都傳遞給 _manager.AddMenuHook（提示，選擇，false）。註冊形式為2/4/6參數。 false表示一次性掛鉤；AutoMenu/雙參數VendorMenu 使用常數鉤子。
- 在選單出現之前不會阻止腳本。當選單合適時，Hook被管理者消費；伺服器執行的結果不回傳。對於選單使用 WaitingMenu，對於掛鉤 - MenuHookPresent。
- 對於選單/選擇形式，管理者選擇第一個標題包含提示的選單，不區分大小寫； SessionMenu 選擇名稱中包含 choice 的第一個項目，也不區分大小寫。空白文字適合任何人；數位文字是名稱的片段，而不是索引。成功選擇會發送回應並關閉本地選單。一次性鉤子選擇成功後才會刪除；留下永久的鉤子。

<a name="uo-waitmenu-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-waitmenu-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.WaitMenu");
UO.WaitMenu("Craft", "Tools");
```

<a name="uo-waitmenu-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 最多註冊三個一次性菜單掛鉤。

```csharp
UO.WaitMenu("Craft", "Tools");
```

<a name="uo-waitmenu-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 每對都傳遞給 _manager.AddMenuHook（提示，選擇，false）。註冊形式為2/4/6參數。 false表示一次性掛鉤；AutoMenu/雙參數VendorMenu 使用常數鉤子。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitMenu("Craft", "Tools", "Tools", "Shovel");
    return null;
}
```

<a name="uo-waitmenu-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 在選單出現之前不會阻止腳本。當選單合適時，Hook被管理者消費；伺服器執行的結果不回傳。對於選單使用 WaitingMenu，對於掛鉤 - MenuHookPresent。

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
        UO.WaitMenu("Craft", "Tools", "Tools", "Shovel", "Amount", "One");
        UO.Print(UO.MenuHookPresent());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waitmenu-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-waitmenu-uowaitmenumenucaption-elementcaption--uowaitmenuanyany"></a>
#### `UO.WaitMenu(menuCaption, elementCaption)` — `UO.WaitMenu(Any,Any)`

**參數:** `menuCaption` (Any/String), `elementCaption` (Any/String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-19).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitMenu`](ZH-TW-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgewaitmenu): `bridge.WaitMenu(arguments.Select(value => value.ToString()).ToArray())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `value.ToString()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "waitmenu": bridge.WaitMenu(arguments.Select(value => value.ToString()).ToArray()); return InjectionValue.Unit;
```

<a name="uo-waitmenu-uowaitmenumenucaption-elementcaption--uowaitmenustringstring"></a>
#### `UO.WaitMenu(menuCaption, elementCaption)` — `UO.WaitMenu(String,String)`

**參數:** `menuCaption` (Any/String), `elementCaption` (Any/String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitMenu`](ZH-TW-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuowaitmenu).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt, string choice)

            => bridge.WaitMenu(prompt, choice);
```

<a name="uo-waitmenu-uowaitmenuprompt1-choice1-prompt2-choice2--uowaitmenustringstringstringstring"></a>
#### `UO.WaitMenu(prompt1, choice1, prompt2, choice2)` — `UO.WaitMenu(String,String,String,String)`

**參數:** `prompt1` (String), `choice1` (String), `prompt2` (String), `choice2` (String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitMenu`](ZH-TW-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuowaitmenu).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt1, string choice1, string prompt2, string choice2)

            => bridge.WaitMenu(prompt1, choice1, prompt2, choice2);
```

<a name="uo-waitmenu-uowaitmenuprompt1-choice1-prompt2-choice2-prompt3-choice3--uowaitmenustringstringstringstringstringstring"></a>
#### `UO.WaitMenu(prompt1, choice1, prompt2, choice2, prompt3, choice3)` — `UO.WaitMenu(String,String,String,String,String,String)`

**參數:** `prompt1` (String), `choice1` (String), `prompt2` (String), `choice2` (String), `prompt3` (String), `choice3` (String)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitMenu`](ZH-TW-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuowaitmenu).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt1, string choice1, string prompt2, string choice2, string prompt3, string choice3)

            => bridge.WaitMenu(prompt1, choice1, prompt2, choice2, prompt3, choice3);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waittextentry"></a>
## UO.WaitTextEntry

[Українська](UO-Topic-menus-context-menus#uowaittextentry) · [Русский](RU-UO-Topic-menus-context-menus#uowaittextentry) · [English](EN-UO-Topic-menus-context-menus#uowaittextentry) · [Deutsch](DE-UO-Topic-menus-context-menus#uowaittextentry) · [Français](FR-UO-Topic-menus-context-menus#uowaittextentry) · [Italiano](IT-UO-Topic-menus-context-menus#uowaittextentry) · [Español](ES-UO-Topic-menus-context-menus#uowaittextentry) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uowaittextentry) · [日本語](JA-UO-Topic-menus-context-menus#uowaittextentry) · [한국어](KO-UO-Topic-menus-context-menus#uowaittextentry)

<a name="uo-waittextentry-c-簽章"></a>
### C# 簽章

```csharp
void UO.WaitTextEntry(object? value);
```

嘗試將文字寫入目前命令的文字條目。

<a name="uo-waittextentry-參數"></a>
### 參數

- `value` — 透過 ToString 發送文字；儲存為已傳送。

<a name="uo-waittextentry-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

<a name="uo-waittextentry-行為"></a>
### 行為

- ExecuteClientApiCompatibility 呼叫 SetGumpValue(-1, "textentry", -1, Text(0))。 key=-1 不是普通的空索引：只有在現有欄位對應到 Gump 實作中的這類 ID 時才可以寫入。
- 不等待未來的 Gump，不打開提示，也不註冊鉤子。如果沒有符合字段，SetGumpValue 將顯示一則訊息。對於已知字段，將 SetGump 與顯式 ID/索引結合使用。

<a name="uo-waittextentry-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-waittextentry-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.WaitTextEntry");
UO.WaitTextEntry("Example");
```

<a name="uo-waittextentry-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 嘗試將文字寫入目前命令的文字條目。

```csharp
UO.WaitTextEntry("Example");
```

<a name="uo-waittextentry-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- ExecuteClientApiCompatibility 呼叫 SetGumpValue(-1, "textentry", -1, Text(0))。 key=-1 不是普通的空索引：只有在現有欄位對應到 Gump 實作中的這類 ID 時才可以寫入。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.WaitTextEntry("Example");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waittextentry-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 不等待未來的 Gump，不打開提示，也不註冊鉤子。如果沒有符合字段，SetGumpValue 將顯示一則訊息。對於已知字段，將 SetGump 與顯式 ID/索引結合使用。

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
        UO.WaitTextEntry("Example");
        UO.Print("Check the target field in the current gump");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waittextentry-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-waittextentry-uowaittextentryvalue--uowaittextentryany"></a>
#### `UO.WaitTextEntry(value)` — `UO.WaitTextEntry(Any)`

**參數:** `value` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-17).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](ZH-TW-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgesetgumpvalue): `bridge.SetGumpValue(-1, "textentry", -1, Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "waittextentry": bridge.SetGumpValue(-1, "textentry", -1, Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waitingformenu"></a>
## UO.WaitingForMenu

[Українська](UO-Topic-menus-context-menus#uowaitingformenu) · [Русский](RU-UO-Topic-menus-context-menus#uowaitingformenu) · [English](EN-UO-Topic-menus-context-menus#uowaitingformenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uowaitingformenu) · [Français](FR-UO-Topic-menus-context-menus#uowaitingformenu) · [Italiano](IT-UO-Topic-menus-context-menus#uowaitingformenu) · [Español](ES-UO-Topic-menus-context-menus#uowaitingformenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uowaitingformenu) · [日本語](JA-UO-Topic-menus-context-menus#uowaitingformenu) · [한국어](KO-UO-Topic-menus-context-menus#uowaitingformenu)

<a name="uo-waitingformenu-c-簽章"></a>
### C# 簽章

```csharp
int UO.WaitingForMenu(object? delay);
int UO.WaitingForMenu(object? delay, object? menuCount);
int UO.WaitingForMenu(object? delay, object? menuCount, object? blockMenu);
int UO.WaitingForMenu(object? delay, object? menuCount, object? blockMenu, object? menuName);
int UO.WaitingForMenu(object? delayValue, object? menuCountValue, object? blockMenuValue, object? menuNameValue, object? skillOrSerial);
```

所需的伺服器選單出現次數是有限的。

<a name="uo-waitingformenu-參數"></a>
### 參數

- `delay` — int 超時（以毫秒為單位），負數變為 0。即使使用0，也會執行一項檢查。
- `delayValue` — int 超時（以毫秒為單位），負數變為 0。即使使用0，也會執行一項檢查。
- `menuCount` — 可選出現次數，最少1；預設為1。這不是菜單項目的數量。
- `menuCountValue` — 可選出現次數，最少1；預設為1。這不是菜單項目的數量。
- `blockMenu` — 可選的非零數字，當滿足條件時關閉選單； 0離開了他。
- `blockMenuValue` — 可選的非零數字，當滿足條件時關閉選單； 0離開了他。
- `menuName` - 可選的精確標題，區分大小寫；空允許任何人。
- `menuNameValue` - 可選的精確標題，區分大小寫；空允許任何人。
- `skillOrSerial` - 可選的最後一個參數：TriggerWaitAction可以先使用名為serial的技能或物件。預設情況下，0 不執行任何操作。

<a name="uo-waitingformenu-傳回值"></a>
### 傳回值

數字標誌int：1 - 至少注意到menuCount不同的出現，並且最後一個具有所需的標題； 0 - 超時。現有的菜單可以立即統計。

<a name="uo-waitingformenu-行為"></a>
### 行為

- TriggerWaitAction讀取GetLastMenuIdentity後；新身分增加了計數器。空標識會重置前一個選單的內存，因此在關閉/重新開啟後可以再次計數相同的選單。
- 僅使用新身分檢查計數邊界。如果 和 匹配，blockMenu 關閉選單。檢查之間 UO.Wait 到 25 ms；標頭由序數而不是子字串檢查。

<a name="uo-waitingformenu-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-waitingformenu-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.WaitingForMenu(3000);
UO.Print("WaitingForMenu: " + Convert.ToString(result));
```

<a name="uo-waitingformenu-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 所需的伺服器選單出現次數是有限的。

```csharp
UO.Print(UO.WaitingForMenu(3000));
```

<a name="uo-waitingformenu-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- TriggerWaitAction讀取GetLastMenuIdentity後；新身分增加了計數器。空標識會重置前一個選單的內存，因此在關閉/重新開啟後可以再次計數相同的選單。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.WaitingForMenu(3000, 1, 1, "Craft"));
    return null;
}
```

<a name="uo-waitingformenu-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 僅使用新身分檢查計數邊界。如果 和 匹配，blockMenu 關閉選單。檢查之間 UO.Wait 到 25 ms；標頭由序數而不是子字串檢查。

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
        var found = UO.WaitingForMenu(3000, 1, 0, "Craft", "lasttarget");
        if (Truth(found))
        {
            UO.Print(UO.GetLastMenuItems());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waitingformenu-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-waitingformenu-uowaitingformenudelay--uowaitingformenuany"></a>
#### `UO.WaitingForMenu(delay)` — `UO.WaitingForMenu(Any)`

**參數:** `delay` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](ZH-TW-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuowaitingformenu).
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuowaitingformenu): `WaitingForMenu(delay, InjectionValue.Zero, InjectionValue.Zero, new InjectionValue(string.Empty), InjectionValue.Zero)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay) => WaitingForMenu(delay, InjectionValue.Zero, InjectionValue.Zero, new InjectionValue(string.Empty), InjectionValue.Zero);
```

<a name="uo-waitingformenu-uowaitingformenudelay-menucount--uowaitingformenuanyany"></a>
#### `UO.WaitingForMenu(delay, menuCount)` — `UO.WaitingForMenu(Any,Any)`

**參數:** `delay` (Any), `menuCount` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](ZH-TW-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuowaitingformenu).
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuowaitingformenu): `WaitingForMenu(delay, menuCount, InjectionValue.Zero, new InjectionValue(string.Empty), InjectionValue.Zero)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount) => WaitingForMenu(delay, menuCount, InjectionValue.Zero, new InjectionValue(string.Empty), InjectionValue.Zero);
```

<a name="uo-waitingformenu-uowaitingformenudelay-menucount-blockmenu--uowaitingformenuanyanyany"></a>
#### `UO.WaitingForMenu(delay, menuCount, blockMenu)` — `UO.WaitingForMenu(Any,Any,Any)`

**參數:** `delay` (Any), `menuCount` (Any), `blockMenu` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](ZH-TW-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuowaitingformenu).
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuowaitingformenu): `WaitingForMenu(delay, menuCount, blockMenu, new InjectionValue(string.Empty), InjectionValue.Zero)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount, InjectionValue blockMenu) => WaitingForMenu(delay, menuCount, blockMenu, new InjectionValue(string.Empty), InjectionValue.Zero);
```

<a name="uo-waitingformenu-uowaitingformenudelay-menucount-blockmenu-menuname--uowaitingformenuanyanyanyany"></a>
#### `UO.WaitingForMenu(delay, menuCount, blockMenu, menuName)` — `UO.WaitingForMenu(Any,Any,Any,Any)`

**參數:** `delay` (Any), `menuCount` (Any), `blockMenu` (Any), `menuName` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](ZH-TW-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuowaitingformenu-1).
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuowaitingformenu): `WaitingForMenu(delay, menuCount, blockMenu, menuName, InjectionValue.Zero)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount, InjectionValue blockMenu, InjectionValue menuName) => WaitingForMenu(delay, menuCount, blockMenu, menuName, InjectionValue.Zero);
```

<a name="uo-waitingformenu-uowaitingformenudelayvalue-menucountvalue-blockmenuvalue-menunamevalue-skillorserial--uowaitingformenuanyanyanyanyany"></a>
#### `UO.WaitingForMenu(delayValue, menuCountValue, blockMenuValue, menuNameValue, skillOrSerial)` — `UO.WaitingForMenu(Any,Any,Any,Any,Any)`

**參數:** `delayValue` (Any), `menuCountValue` (Any), `blockMenuValue` (Any), `menuNameValue` (Any), `skillOrSerial` (Any)

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuowaitingformenu).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(delayValue)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `menuNameValue.ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.TriggerWaitAction`](ZH-TW-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuotriggerwaitaction): `TriggerWaitAction(skillOrSerial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuIdentity`](ZH-TW-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgegetlastmenuidentity): `bridge.GetLastMenuIdentity()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuCaption`](ZH-TW-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgegetlastmenucaption): `bridge.GetLastMenuCaption()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseMenu`](ZH-TW-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeclosemenu): `bridge.CloseMenu()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](ZH-TW-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgewait): `bridge.Wait(Math.Min(25, Math.Max(1, delay)))`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delayValue, InjectionValue menuCountValue, InjectionValue blockMenuValue, InjectionValue menuNameValue, InjectionValue skillOrSerial)

        {

            int delay = Math.Max(0, NumberConversions.ToInt(delayValue));

            int requiredMenuCount = Math.Max(1, NumberConversions.ToInt(menuCountValue));

            bool blockMenu = NumberConversions.ToInt(blockMenuValue) != 0;

            string expectedName = menuNameValue.ToString() ?? string.Empty;

            DateTime deadline = timeSource.Now.AddMilliseconds(delay);

            string previousIdentity = string.Empty;

            int observedMenuCount = 0;



            TriggerWaitAction(skillOrSerial);



            do

            {

                string identity = bridge.GetLastMenuIdentity() ?? string.Empty;

                if (identity.Length == 0)

                {

                    // Reset between server menus so an identical menu opened again

                    // still counts as a new appearance.

                    previousIdentity = string.Empty;

                }

                else if (!identity.Equals(previousIdentity, StringComparison.Ordinal))

                {

                    previousIdentity = identity;

                    observedMenuCount++;

                    string caption = bridge.GetLastMenuCaption() ?? string.Empty;

                    bool nameMatches = expectedName.Length == 0

                        || caption.Equals(expectedName, StringComparison.Ordinal);

                    if (observedMenuCount >= requiredMenuCount && nameMatches)

                    {

                        if (blockMenu)

                            bridge.CloseMenu();

                        return 1;

                    }

                }



                if (timeSource.Now >= deadline)

                    break;

                bridge.Wait(Math.Min(25, Math.Max(1, delay)));

            }

            while (true);



            return 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waitingmenu"></a>
## UO.WaitingMenu

[Українська](UO-Topic-menus-context-menus#uowaitingmenu) · [Русский](RU-UO-Topic-menus-context-menus#uowaitingmenu) · [English](EN-UO-Topic-menus-context-menus#uowaitingmenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uowaitingmenu) · [Français](FR-UO-Topic-menus-context-menus#uowaitingmenu) · [Italiano](IT-UO-Topic-menus-context-menus#uowaitingmenu) · [Español](ES-UO-Topic-menus-context-menus#uowaitingmenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uowaitingmenu) · [日本語](JA-UO-Topic-menus-context-menus#uowaitingmenu) · [한국어](KO-UO-Topic-menus-context-menus#uowaitingmenu)

<a name="uo-waitingmenu-c-簽章"></a>
### C# 簽章

```csharp
int UO.WaitingMenu();
```

讀取 _world.ServerMenus.Snapshot().Length != 0。

<a name="uo-waitingmenu-參數"></a>
### 參數

沒有參數。

<a name="uo-waitingmenu-傳回值"></a>
### 傳回值

數字標誌int：1 - ServerMenus 至少有一個選單，0 - 沒有。這是有一個選單，而不是等待腳本。

<a name="uo-waitingmenu-行為"></a>
### 行為

- 讀取 _world.ServerMenus.Snapshot().Length != 0。舊版伺服器選單與常規伺服器命令和上下文選單是分開的。
- 讀取目前本地狀態。沒有軟體包、目標或自動更新；個別讀取可能會看到不同的狀態。

<a name="uo-waitingmenu-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-waitingmenu-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.WaitingMenu();
UO.Print("WaitingMenu: " + Convert.ToString(result));
```

<a name="uo-waitingmenu-1直接呼叫-直接腳本"></a>
#### 1。直接呼叫-直接腳本

**參數與執行流程：**

- 讀取 _world.ServerMenus.Snapshot().Length != 0。

```csharp
UO.Print(UO.WaitingMenu());
```

<a name="uo-waitingmenu-2明確選項---腳本函數"></a>
#### 2。明確選項 - 腳本函數

**參數與執行流程：**

- 讀取 _world.ServerMenus.Snapshot().Length != 0。舊版伺服器選單與常規伺服器命令和上下文選單是分開的。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.WaitingMenu()))
    {
        UO.Print(UO.GetLastMenuItems());
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitingmenu-3完整的輔助函數---腳本類"></a>
#### 3。完整的輔助函數 - 腳本類

**參數與執行流程：**

- 讀取目前本地狀態。沒有軟體包、目標或自動更新；個別讀取可能會看到不同的狀態。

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
        var before = UO.WaitingMenu();
        UO.Wait(500);
        var after = UO.WaitingMenu();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waitingmenu-命令實作"></a>
### 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

<a name="uo-waitingmenu-uowaitingmenu--uowaitingmenu"></a>
#### `UO.WaitingMenu()` — `UO.WaitingMenu()`

**參數:** 沒有參數。

**結果:** `int` / `Integer`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingMenu`](ZH-TW-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuowaitingmenu).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitingMenu`](ZH-TW-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgewaitingmenu): `bridge.WaitingMenu()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int WaitingMenu() => bridge.WaitingMenu();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
