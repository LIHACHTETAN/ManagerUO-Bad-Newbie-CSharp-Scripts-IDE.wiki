[Українська](UO-Topic-gameplay-settings-Part-3) · [English](EN-UO-Topic-gameplay-settings-Part-3) · [Русский](RU-UO-Topic-gameplay-settings-Part-3) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3) · [Français](FR-UO-Topic-gameplay-settings-Part-3) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3) · [Español](ES-UO-Topic-gameplay-settings-Part-3) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3) · [日本語](JA-UO-Topic-gameplay-settings-Part-3) · [한국어](KO-UO-Topic-gameplay-settings-Part-3)

# 執行狀態與遊戲設定 — 3

[Home](ZH-TW-Home) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)

[1](ZH-TW-UO-Topic-gameplay-settings) · [2](ZH-TW-UO-Topic-gameplay-settings-Part-2) · [3](ZH-TW-UO-Topic-gameplay-settings-Part-3)

- [UO.AutoloadFile](#uoautoloadfile) — 啟動檔選擇.
- [UO.KeepGumpOpen](#uokeepgumpopen) — 保持遊戲視窗開啟.
- [UO.YokoAutoloadFile](#uoyokoautoloadfile) — 啟動檔選擇.
- [UO.YokoCommandPrefix](#uoyokocommandprefix) — 聊天指令前綴.

---

<a name="uo-autoloadfile"></a>
## UO.AutoloadFile

[Українська](UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [English](EN-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uoautoloadfile)

<a name="uo-autoloadfile-signatures"></a>
### C# 簽章

```csharp
string UO.AutoloadFile();
void UO.AutoloadFile(string path);
```

<a name="uo-autoloadfile-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 啟動檔選擇.

<a name="uo-autoloadfile-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `path` | `string` | 目前工作階段 Autoload 目錄中已存在且受支援的檔名。驗證與儲存使用管理器既有的選擇功能；選擇不會執行或重新啟動檔案。 |

沒有參數。 → getter.

<a name="uo-autoloadfile-returns"></a>
### 傳回值

`string` — 傳回目前值；讀取不會啟動操作。設定方法不傳回值。

預設值: `"autoload.csx"`.

<a name="uo-autoloadfile-ownership"></a>
### 作用範圍

這是目前角色／工作階段共用的主程式設定，是執行個體設定的明確例外。指令碼與聊天會修改同一份已驗證的主程式組態。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-autoloadfile-behavior"></a>
### 實際行為

支援管理器 Autoload 命名空間內已存在的 `.csx`、`.cs`、`.csproj`、`.cse`、`.dll`、`.exe`。選擇會儲存啟動設定，但不重新啟動現有執行。檔案不存在會產生錯誤。

`YokoInjectionManager.SelectAutoloadFileName → SetSelectedAutoloadFile`.

<a name="uo-autoloadfile-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
string selected = UO.AutoloadFile();
UO.Print(string.IsNullOrEmpty(selected) ? "No available startup file is selected." : selected);
```

```csharp
string existing = UO.AutoloadFile();
if (!string.IsNullOrEmpty(existing))
{
    UO.AutoloadFile(existing);
    UO.Print("Selection saved without running: " + UO.AutoloadFile());
}
```

<a name="uo-autoloadfile-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,AutoloadFile
,AutoloadFile "Autoload.csx"
```

<a name="uo-autoloadfile-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings) · [UO.YokoAutoloadFile](ZH-TW-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile)

---

<a name="uo-keepgumpopen"></a>
## UO.KeepGumpOpen

[Українська](UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [English](EN-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen)

<a name="uo-keepgumpopen-signatures"></a>
### C# 簽章

```csharp
void UO.KeepGumpOpen();
void UO.KeepGumpOpen(object selector);
void UO.KeepGumpOpen(object selector, bool enabled);
```

<a name="uo-keepgumpopen-purpose"></a>
### 用途

保持遊戲視窗開啟.

<a name="uo-keepgumpopen-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `selector` | `object` | `"last"` 選取最後一個伺服器 gump；若沒有，則選取最後的邏輯容器。`"all"` 涵蓋所有對應視窗；非零數值指定 gump ID 或容器 serial。找不到視窗時會產生錯誤。 |
| `enabled` | `bool` | `true` 只停用本機依距離自動關閉的機制；`false` 恢復機制。省略此參數時採用 `true`。 |

`KeepGumpOpen()` = `KeepGumpOpen("last", true)`.

<a name="uo-keepgumpopen-returns"></a>
### 傳回值

`void`.

<a name="uo-keepgumpopen-ownership"></a>
### 作用範圍

此原則屬於遊戲工作階段及特定伺服器視窗，而非圖形介面的 Profile。指令碼結束或 UI 分離後仍然有效；對應指令、視窗關閉或世界重設會移除它。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-keepgumpopen-behavior"></a>
### 實際行為

工作階段的邏輯視窗原則控制實際本機距離關閉檢查。`all` 也適用於之後開啟的相符視窗；個別視窗的 false 可作為 all 的例外。

`GumpRetentionPolicy → PlayerMobile.CloseRangedGumps / SessionContainers / SessionServerGumps`.

伺服器關閉、物件刪除及使用者明確關閉仍然有效。保留視窗不會提供超出伺服器規則的操作權限或最新內容。

<a name="uo-keepgumpopen-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
UO.KeepGumpOpen("last", true);
UO.Print("The last server window is protected from local distance auto-close.");
```

```csharp
UO.KeepGumpOpen("all", true);
UO.Wait(2000);
UO.KeepGumpOpen("all", false);
UO.Print("Normal local distance auto-close is restored.");
```

<a name="uo-keepgumpopen-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,KeepGumpOpen last true
,KeepGumpOpen all false
,KeepGumpOpen 0x40001234 true
```

<a name="uo-keepgumpopen-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)

---

<a name="uo-yokoautoloadfile"></a>
## UO.YokoAutoloadFile

[Українська](UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [English](EN-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile)

<a name="uo-yokoautoloadfile-signatures"></a>
### C# 簽章

```csharp
string UO.YokoAutoloadFile();
void UO.YokoAutoloadFile(string path);
```

<a name="uo-yokoautoloadfile-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 啟動檔選擇.

<a name="uo-yokoautoloadfile-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `path` | `string` | 目前工作階段 Autoload 目錄中已存在且受支援的檔名。驗證與儲存使用管理器既有的選擇功能；選擇不會執行或重新啟動檔案。 |

沒有參數。 → getter.

<a name="uo-yokoautoloadfile-returns"></a>
### 傳回值

`string` — 傳回目前值；讀取不會啟動操作。設定方法不傳回值。

預設值: `"autoload.csx"`.

<a name="uo-yokoautoloadfile-ownership"></a>
### 作用範圍

這是目前角色／工作階段共用的主程式設定，是執行個體設定的明確例外。指令碼與聊天會修改同一份已驗證的主程式組態。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-yokoautoloadfile-behavior"></a>
### 實際行為

支援管理器 Autoload 命名空間內已存在的 `.csx`、`.cs`、`.csproj`、`.cse`、`.dll`、`.exe`。選擇會儲存啟動設定，但不重新啟動現有執行。檔案不存在會產生錯誤。

`YokoInjectionManager.SelectAutoloadFileName → SetSelectedAutoloadFile`.

<a name="uo-yokoautoloadfile-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
string selected = UO.YokoAutoloadFile();
UO.Print(string.IsNullOrEmpty(selected) ? "No available startup file is selected." : selected);
```

```csharp
string existing = UO.YokoAutoloadFile();
if (!string.IsNullOrEmpty(existing))
{
    UO.YokoAutoloadFile(existing);
    UO.Print("Selection saved without running: " + UO.YokoAutoloadFile());
}
```

<a name="uo-yokoautoloadfile-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,YokoAutoloadFile
,YokoAutoloadFile "Autoload.csx"
```

<a name="uo-yokoautoloadfile-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings) · [UO.AutoloadFile](ZH-TW-UO-Topic-gameplay-settings-Part-3#uoautoloadfile)

---

<a name="uo-yokocommandprefix"></a>
## UO.YokoCommandPrefix

[Українська](UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [English](EN-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix)

<a name="uo-yokocommandprefix-signatures"></a>
### C# 簽章

```csharp
string UO.YokoCommandPrefix();
void UO.YokoCommandPrefix(string value);
```

<a name="uo-yokocommandprefix-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 聊天指令前綴.

<a name="uo-yokocommandprefix-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `string` | 1–8 個字元，不能全為空白，且不可含 CR／LF／TAB。新前綴會套用到下一次聊天輸入。 |

沒有參數。 → getter.

<a name="uo-yokocommandprefix-returns"></a>
### 傳回值

`string` — 傳回目前值；讀取不會啟動操作。設定方法不傳回值。

預設值: `","`.

<a name="uo-yokocommandprefix-ownership"></a>
### 作用範圍

這是目前角色／工作階段共用的主程式設定，是執行個體設定的明確例外。指令碼與聊天會修改同一份已驗證的主程式組態。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-yokocommandprefix-behavior"></a>
### 實際行為

前綴選取既有的聊天指令剖析器。變更不會向遊戲伺服器傳送發言，也不會把一般文字當成 C# 程式碼。

`Profile.YokoCommandPrefix → YokoInjectionManager.TryGetPrefixedCommand / ParseChatCommand`.

<a name="uo-yokocommandprefix-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
string prefix = UO.YokoCommandPrefix();
UO.Print("Current chat prefix: " + prefix);
```

```csharp
string previous = UO.YokoCommandPrefix();
try
{
    UO.YokoCommandPrefix("!");
    UO.Print("Temporary host prefix: " + UO.YokoCommandPrefix());
}
finally
{
    UO.YokoCommandPrefix(previous);
}
```

<a name="uo-yokocommandprefix-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,YokoCommandPrefix
,YokoCommandPrefix "!"
```

<a name="uo-yokocommandprefix-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)
