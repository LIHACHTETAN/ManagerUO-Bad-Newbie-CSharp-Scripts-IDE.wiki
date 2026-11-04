[Українська](UO-Topic-gameplay-settings) · [English](EN-UO-Topic-gameplay-settings) · [Русский](RU-UO-Topic-gameplay-settings) · [Deutsch](DE-UO-Topic-gameplay-settings) · [Français](FR-UO-Topic-gameplay-settings) · [Italiano](IT-UO-Topic-gameplay-settings) · [Español](ES-UO-Topic-gameplay-settings) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings) · [日本語](JA-UO-Topic-gameplay-settings) · [한국어](KO-UO-Topic-gameplay-settings)

# 執行狀態與遊戲設定 — 1

[Home](ZH-TW-Home) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)

[1](ZH-TW-UO-Topic-gameplay-settings) · [2](ZH-TW-UO-Topic-gameplay-settings-Part-2) · [3](ZH-TW-UO-Topic-gameplay-settings-Part-3)

- [UO.BackNewbieAutoCloseDoorDelayMs](#uobacknewbieautoclosedoordelayms) — 關門延遲.
- [UO.BackNewbieAutoCloseDoors](#uobacknewbieautoclosedoors) — 通過後自動關門.
- [UO.BackNewbieAutoNavigateAroundObstacles](#uobacknewbieautonavigatearoundobstacles) — Step 指令的避障.
- [UO.BackNewbieObstacleLookAhead](#uobacknewbieobstaclelookahead) — 路線前方檢查.
- [UO.BackNewbieObstacleScanDistance](#uobacknewbieobstaclescandistance) — 側向繞行範圍.
- [UO.BackNewbieViewRange](#uobacknewbieviewrange) — 請求的可視距離.
- [UO.IgnoreDistanceCheck](#uoignoredistancecheck) — 略過本機距離檢查.
- [UO.IgnoreStaminaCheck](#uoignorestaminacheck) — 略過本機體力門檻.
- [UO.YokoPauseScriptsOnDisconnect](#uoyokopausescriptsondisconnect) — 斷線後暫停.
- [UO.YokoSingleProcedureExecution](#uoyokosingleprocedureexecution) — 單一程序准入.
- [UO.YokoSingleProcedurePerFile](#uoyokosingleprocedureperfile) — 同一檔案程序依序執行.

---

<a name="uo-backnewbieautoclosedoordelayms"></a>
## UO.BackNewbieAutoCloseDoorDelayMs

[Українська](UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [English](EN-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [Русский](RU-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [Deutsch](DE-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [Français](FR-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [Italiano](IT-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [Español](ES-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [日本語](JA-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms) · [한국어](KO-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms)

<a name="uo-backnewbieautoclosedoordelayms-signatures"></a>
### C# 簽章

```csharp
int UO.BackNewbieAutoCloseDoorDelayMs();
void UO.BackNewbieAutoCloseDoorDelayMs(int value);
```

<a name="uo-backnewbieautoclosedoordelayms-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 關門延遲.

<a name="uo-backnewbieautoclosedoordelayms-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `int` | 關門延遲. 毫秒. 數值會限制在 0…5000。 |

沒有參數。 → getter.

<a name="uo-backnewbieautoclosedoordelayms-returns"></a>
### 傳回值

`int` — 傳回目前值；讀取不會啟動操作。設定方法不傳回值。

預設值: `0`.

<a name="uo-backnewbieautoclosedoordelayms-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-backnewbieautoclosedoordelayms-behavior"></a>
### 實際行為

控制器記錄通過的門與擁有者設定。只會從可達位置關閉已觀察為開啟的門。Stop 取消待處理動作；延遲不會改變伺服器規則。

`InjectionRuntimeState.AutoCloseDoorDelayMs → PendingAutoCloseDoor owner → PlayerMobile.TryCloseTrackedDoor`.

<a name="uo-backnewbieautoclosedoordelayms-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
int current = UO.BackNewbieAutoCloseDoorDelayMs();
UO.Print("BackNewbieAutoCloseDoorDelayMs: " + current);
```

```csharp
UO.BackNewbieAutoCloseDoorDelayMs(7000);
int applied = UO.BackNewbieAutoCloseDoorDelayMs();
UO.Print("Clamped delay: " + applied);
```

<a name="uo-backnewbieautoclosedoordelayms-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,BackNewbieAutoCloseDoorDelayMs
,BackNewbieAutoCloseDoorDelayMs 250
```

<a name="uo-backnewbieautoclosedoordelayms-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings) · [UO.BackNewbieAutoCloseDoors](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors)

---

<a name="uo-backnewbieautoclosedoors"></a>
## UO.BackNewbieAutoCloseDoors

[Українська](UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [English](EN-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [Русский](RU-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [Deutsch](DE-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [Français](FR-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [Italiano](IT-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [Español](ES-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [日本語](JA-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors) · [한국어](KO-UO-Topic-gameplay-settings#uobacknewbieautoclosedoors)

<a name="uo-backnewbieautoclosedoors-signatures"></a>
### C# 簽章

```csharp
bool UO.BackNewbieAutoCloseDoors();
void UO.BackNewbieAutoCloseDoors(bool value);
```

<a name="uo-backnewbieautoclosedoors-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 通過後自動關門.

<a name="uo-backnewbieautoclosedoors-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `bool` | `true` 啟用此原則，`false` 停用。 |

沒有參數。 → getter.

<a name="uo-backnewbieautoclosedoors-returns"></a>
### 傳回值

`bool` — 傳回目前值；讀取不會啟動操作。設定方法不傳回值。

預設值: `false`.

<a name="uo-backnewbieautoclosedoors-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-backnewbieautoclosedoors-behavior"></a>
### 實際行為

控制器記錄通過的門與擁有者設定。只會從可達位置關閉已觀察為開啟的門。Stop 取消待處理動作；延遲不會改變伺服器規則。

`PlayerMobile.TrackDoorForAutoClose / UpdateTrackedDoorMovement / TryCloseTrackedDoor`.

<a name="uo-backnewbieautoclosedoors-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
bool current = UO.BackNewbieAutoCloseDoors();
UO.Print("BackNewbieAutoCloseDoors: " + current);
```

```csharp
UO.BackNewbieAutoCloseDoors(true);
UO.BackNewbieAutoCloseDoorDelayMs(250);
UO.Print("Doors close behind this script after " + UO.BackNewbieAutoCloseDoorDelayMs() + " ms.");
```

<a name="uo-backnewbieautoclosedoors-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,BackNewbieAutoCloseDoors
,BackNewbieAutoCloseDoors true
```

<a name="uo-backnewbieautoclosedoors-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings) · [UO.BackNewbieAutoCloseDoorDelayMs](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieautoclosedoordelayms)

---

<a name="uo-backnewbieautonavigatearoundobstacles"></a>
## UO.BackNewbieAutoNavigateAroundObstacles

[Українська](UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [English](EN-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [Русский](RU-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [Deutsch](DE-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [Français](FR-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [Italiano](IT-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [Español](ES-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [日本語](JA-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [한국어](KO-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles)

<a name="uo-backnewbieautonavigatearoundobstacles-signatures"></a>
### C# 簽章

```csharp
bool UO.BackNewbieAutoNavigateAroundObstacles();
void UO.BackNewbieAutoNavigateAroundObstacles(bool value);
```

<a name="uo-backnewbieautonavigatearoundobstacles-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — Step 指令的避障.

<a name="uo-backnewbieautonavigatearoundobstacles-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `bool` | `true` 啟用此原則，`false` 停用。 |

沒有參數。 → getter.

<a name="uo-backnewbieautonavigatearoundobstacles-returns"></a>
### 傳回值

`bool` — 傳回目前值；讀取不會啟動操作。設定方法不傳回值。

預設值: `false`.

<a name="uo-backnewbieautonavigatearoundobstacles-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-backnewbieautonavigatearoundobstacles-behavior"></a>
### 實際行為

Step 使用本次執行的有限避障規劃器。搜尋分小段執行；預算 0 不搜尋繞路。前方檢查為 0 時仍會驗證下一格。MoveTo 路線有自己的明確參數。

`ClassicUOInjectionApiBridge.SelectScriptStep → BackNewbieObstaclePlanner.BeginAhead / Advance`.

<a name="uo-backnewbieautonavigatearoundobstacles-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
bool current = UO.BackNewbieAutoNavigateAroundObstacles();
UO.Print("BackNewbieAutoNavigateAroundObstacles: " + current);
```

```csharp
UO.BackNewbieAutoNavigateAroundObstacles(true);
UO.BackNewbieObstacleScanDistance(3);
UO.BackNewbieObstacleLookAhead(4);
UO.Print("Step result: " + UO.Step(0, false));
```

<a name="uo-backnewbieautonavigatearoundobstacles-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,BackNewbieAutoNavigateAroundObstacles
,BackNewbieAutoNavigateAroundObstacles true
```

<a name="uo-backnewbieautonavigatearoundobstacles-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings) · [UO.BackNewbieObstacleScanDistance](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [UO.BackNewbieObstacleLookAhead](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead)

---

<a name="uo-backnewbieobstaclelookahead"></a>
## UO.BackNewbieObstacleLookAhead

[Українська](UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [English](EN-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [Русский](RU-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [Deutsch](DE-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [Français](FR-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [Italiano](IT-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [Español](ES-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [日本語](JA-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead) · [한국어](KO-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead)

<a name="uo-backnewbieobstaclelookahead-signatures"></a>
### C# 簽章

```csharp
int UO.BackNewbieObstacleLookAhead();
void UO.BackNewbieObstacleLookAhead(int value);
```

<a name="uo-backnewbieobstaclelookahead-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 路線前方檢查.

<a name="uo-backnewbieobstaclelookahead-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `int` | 路線前方檢查. 世界格數. 數值會限制在 0…5。 |

沒有參數。 → getter.

<a name="uo-backnewbieobstaclelookahead-returns"></a>
### 傳回值

`int` — 傳回目前值；讀取不會啟動操作。設定方法不傳回值。

預設值: `3`.

<a name="uo-backnewbieobstaclelookahead-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-backnewbieobstaclelookahead-behavior"></a>
### 實際行為

Step 使用本次執行的有限避障規劃器。搜尋分小段執行；預算 0 不搜尋繞路。前方檢查為 0 時仍會驗證下一格。MoveTo 路線有自己的明確參數。

`InjectionRuntimeState.ObstacleLookAhead → BackNewbieNavigationRoute.IsClearAhead`.

<a name="uo-backnewbieobstaclelookahead-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
int current = UO.BackNewbieObstacleLookAhead();
UO.Print("BackNewbieObstacleLookAhead: " + current);
```

```csharp
UO.BackNewbieAutoNavigateAroundObstacles(true);
UO.BackNewbieObstacleLookAhead(5);
UO.Print("Look-ahead: " + UO.BackNewbieObstacleLookAhead());
UO.Print("Step result: " + UO.Step(2, false));
```

<a name="uo-backnewbieobstaclelookahead-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,BackNewbieObstacleLookAhead
,BackNewbieObstacleLookAhead 5
```

<a name="uo-backnewbieobstaclelookahead-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings) · [UO.BackNewbieAutoNavigateAroundObstacles](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [UO.BackNewbieObstacleScanDistance](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance)

---

<a name="uo-backnewbieobstaclescandistance"></a>
## UO.BackNewbieObstacleScanDistance

[Українська](UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [English](EN-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [Русский](RU-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [Deutsch](DE-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [Français](FR-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [Italiano](IT-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [Español](ES-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [日本語](JA-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance) · [한국어](KO-UO-Topic-gameplay-settings#uobacknewbieobstaclescandistance)

<a name="uo-backnewbieobstaclescandistance-signatures"></a>
### C# 簽章

```csharp
int UO.BackNewbieObstacleScanDistance();
void UO.BackNewbieObstacleScanDistance(int value);
```

<a name="uo-backnewbieobstaclescandistance-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 側向繞行範圍.

<a name="uo-backnewbieobstaclescandistance-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `int` | 側向繞行範圍. 世界格數. 數值會限制在 0…5。 |

沒有參數。 → getter.

<a name="uo-backnewbieobstaclescandistance-returns"></a>
### 傳回值

`int` — 傳回目前值；讀取不會啟動操作。設定方法不傳回值。

預設值: `2`.

<a name="uo-backnewbieobstaclescandistance-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-backnewbieobstaclescandistance-behavior"></a>
### 實際行為

Step 使用本次執行的有限避障規劃器。搜尋分小段執行；預算 0 不搜尋繞路。前方檢查為 0 時仍會驗證下一格。MoveTo 路線有自己的明確參數。

`InjectionRuntimeState.ObstacleScanDistance → bounded Step detour planner`.

<a name="uo-backnewbieobstaclescandistance-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
int current = UO.BackNewbieObstacleScanDistance();
UO.Print("BackNewbieObstacleScanDistance: " + current);
```

```csharp
UO.BackNewbieAutoNavigateAroundObstacles(true);
UO.BackNewbieObstacleScanDistance(0);
UO.Print("No detour search: " + UO.BackNewbieObstacleScanDistance());
UO.BackNewbieObstacleScanDistance(3);
UO.Print("Lateral budget: " + UO.BackNewbieObstacleScanDistance());
```

<a name="uo-backnewbieobstaclescandistance-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,BackNewbieObstacleScanDistance
,BackNewbieObstacleScanDistance 3
```

<a name="uo-backnewbieobstaclescandistance-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings) · [UO.BackNewbieAutoNavigateAroundObstacles](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieautonavigatearoundobstacles) · [UO.BackNewbieObstacleLookAhead](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieobstaclelookahead)

---

<a name="uo-backnewbieviewrange"></a>
## UO.BackNewbieViewRange

[Українська](UO-Topic-gameplay-settings#uobacknewbieviewrange) · [English](EN-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [Русский](RU-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [Deutsch](DE-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [Français](FR-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [Italiano](IT-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [Español](ES-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [日本語](JA-UO-Topic-gameplay-settings#uobacknewbieviewrange) · [한국어](KO-UO-Topic-gameplay-settings#uobacknewbieviewrange)

<a name="uo-backnewbieviewrange-signatures"></a>
### C# 簽章

```csharp
int UO.BackNewbieViewRange();
void UO.BackNewbieViewRange(int value);
```

<a name="uo-backnewbieviewrange-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 請求的可視距離.

<a name="uo-backnewbieviewrange-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `int` | 請求的可視距離. 世界格數. 數值會限制在 5…24。 |

沒有參數。 → getter.

<a name="uo-backnewbieviewrange-returns"></a>
### 傳回值

`int` — 傳回目前值；讀取不會啟動操作。設定方法不傳回值。

預設值: `18`.

<a name="uo-backnewbieviewrange-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-backnewbieviewrange-behavior"></a>
### 實際行為

客戶端傳送 `0xC8` 距離請求，取 GUI、執行中指令碼及明確聊天設定的最大值。擁有者結束時會釋放自己的請求。伺服器回覆限制物件保留範圍，但不改寫 GUI／指令碼請求。`FindDistance` 為獨立設定。

`YokoGameplayContexts.RefreshSessionViewRange → Send_ClientViewRange (0xC8) → World.EffectiveObjectViewRange`.

<a name="uo-backnewbieviewrange-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
int current = UO.BackNewbieViewRange();
UO.Print("BackNewbieViewRange: " + current);
```

```csharp
UO.FindDistance(7);
UO.BackNewbieViewRange(22);
UO.Print("Visibility: " + UO.BackNewbieViewRange());
UO.Print("Find distance is separate: " + UO.FindDistance());
UO.Wait(2500);
```

<a name="uo-backnewbieviewrange-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,BackNewbieViewRange
,BackNewbieViewRange 22
```

<a name="uo-backnewbieviewrange-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)

---

<a name="uo-ignoredistancecheck"></a>
## UO.IgnoreDistanceCheck

[Українська](UO-Topic-gameplay-settings#uoignoredistancecheck) · [English](EN-UO-Topic-gameplay-settings#uoignoredistancecheck) · [Русский](RU-UO-Topic-gameplay-settings#uoignoredistancecheck) · [Deutsch](DE-UO-Topic-gameplay-settings#uoignoredistancecheck) · [Français](FR-UO-Topic-gameplay-settings#uoignoredistancecheck) · [Italiano](IT-UO-Topic-gameplay-settings#uoignoredistancecheck) · [Español](ES-UO-Topic-gameplay-settings#uoignoredistancecheck) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoignoredistancecheck) · [日本語](JA-UO-Topic-gameplay-settings#uoignoredistancecheck) · [한국어](KO-UO-Topic-gameplay-settings#uoignoredistancecheck)

<a name="uo-ignoredistancecheck-signatures"></a>
### C# 簽章

```csharp
bool UO.IgnoreDistanceCheck();
void UO.IgnoreDistanceCheck(bool value);
```

<a name="uo-ignoredistancecheck-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 略過本機距離檢查.

<a name="uo-ignoredistancecheck-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `bool` | `true` 啟用此原則，`false` 停用。 |

沒有參數。 → getter.

<a name="uo-ignoredistancecheck-returns"></a>
### 傳回值

`bool` — 傳回目前值；讀取不會啟動操作。設定方法不傳回值。

預設值: `false`.

<a name="uo-ignoredistancecheck-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-ignoredistancecheck-behavior"></a>
### 實際行為

此旗標略過拾取／拖曳及 Follow 對應的本機距離檢查。不會載入未知物件；獨立的 `DropCheckCoord` 與伺服器檢查仍然有效。

`InjectionRuntimeState.IgnoreDistanceCheck → GameActions.PickUp / NativeFollowController`.

<a name="uo-ignoredistancecheck-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
bool current = UO.IgnoreDistanceCheck();
UO.Print("IgnoreDistanceCheck: " + current);
```

```csharp
bool previous = UO.IgnoreDistanceCheck();
UO.IgnoreDistanceCheck(true);
UO.Print("Local distance override: " + UO.IgnoreDistanceCheck());
UO.IgnoreDistanceCheck(previous);
```

<a name="uo-ignoredistancecheck-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,IgnoreDistanceCheck
,IgnoreDistanceCheck true
```

<a name="uo-ignoredistancecheck-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)

---

<a name="uo-ignorestaminacheck"></a>
## UO.IgnoreStaminaCheck

[Українська](UO-Topic-gameplay-settings#uoignorestaminacheck) · [English](EN-UO-Topic-gameplay-settings#uoignorestaminacheck) · [Русский](RU-UO-Topic-gameplay-settings#uoignorestaminacheck) · [Deutsch](DE-UO-Topic-gameplay-settings#uoignorestaminacheck) · [Français](FR-UO-Topic-gameplay-settings#uoignorestaminacheck) · [Italiano](IT-UO-Topic-gameplay-settings#uoignorestaminacheck) · [Español](ES-UO-Topic-gameplay-settings#uoignorestaminacheck) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoignorestaminacheck) · [日本語](JA-UO-Topic-gameplay-settings#uoignorestaminacheck) · [한국어](KO-UO-Topic-gameplay-settings#uoignorestaminacheck)

<a name="uo-ignorestaminacheck-signatures"></a>
### C# 簽章

```csharp
bool UO.IgnoreStaminaCheck();
void UO.IgnoreStaminaCheck(bool value);
```

<a name="uo-ignorestaminacheck-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 略過本機體力門檻.

<a name="uo-ignorestaminacheck-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `bool` | `true` 啟用此原則，`false` 停用。 |

沒有參數。 → getter.

<a name="uo-ignorestaminacheck-returns"></a>
### 傳回值

`bool` — 傳回目前值；讀取不會啟動操作。設定方法不傳回值。

預設值: `true`.

<a name="uo-ignorestaminacheck-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-ignorestaminacheck-behavior"></a>
### 實際行為

本次執行的 true 設定 `moveCheckStamina=0`，false 設定為 1。穿越角色使用獨立的 `moveThroughNPC` 門檻，GUI IgnoreStamina 不會取代明確值。伺服器仍可拒絕移動。

`InjectionRuntimeState.MoveCheckStamina → ScriptGameActionContext → PlayerMobile.Walk / Pathfinder`.

<a name="uo-ignorestaminacheck-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
bool current = UO.IgnoreStaminaCheck();
UO.Print("IgnoreStaminaCheck: " + current);
```

```csharp
UO.IgnoreStaminaCheck(true);
UO.moveThroughNPC(1000);
UO.Print("Ignore stamina: " + UO.IgnoreStaminaCheck());
UO.Print("NPC threshold: " + UO.moveThroughNPC());
```

<a name="uo-ignorestaminacheck-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,IgnoreStaminaCheck
,IgnoreStaminaCheck false
```

<a name="uo-ignorestaminacheck-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)

---

<a name="uo-yokopausescriptsondisconnect"></a>
## UO.YokoPauseScriptsOnDisconnect

[Українська](UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [English](EN-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [Русский](RU-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [Deutsch](DE-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [Français](FR-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [Italiano](IT-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [Español](ES-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [日本語](JA-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) · [한국어](KO-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect)

<a name="uo-yokopausescriptsondisconnect-signatures"></a>
### C# 簽章

```csharp
bool UO.YokoPauseScriptsOnDisconnect();
void UO.YokoPauseScriptsOnDisconnect(bool value);
```

<a name="uo-yokopausescriptsondisconnect-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 斷線後暫停.

<a name="uo-yokopausescriptsondisconnect-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `bool` | `true` 啟用此原則，`false` 停用。 |

沒有參數。 → getter.

<a name="uo-yokopausescriptsondisconnect-returns"></a>
### 傳回值

`bool` — 傳回目前值；讀取不會啟動操作。設定方法不傳回值。

預設值: `false`.

<a name="uo-yokopausescriptsondisconnect-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-yokopausescriptsondisconnect-behavior"></a>
### 實際行為

連線中斷後，檢查點只在 true 時暫停此執行。預設 false 允許獨立連線指令。明確呼叫 Disconnect 的擁有者仍能執行後續 Connect。

`YokoRunningScript.ExecutionState → ApplyDisconnectPauseState → cooperative checkpoints`.

<a name="uo-yokopausescriptsondisconnect-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
bool current = UO.YokoPauseScriptsOnDisconnect();
UO.Print("YokoPauseScriptsOnDisconnect: " + current);
```

```csharp
UO.YokoPauseScriptsOnDisconnect(false);
UO.Print("This run may issue connection commands while offline.");
UO.Print("Pause policy: " + UO.YokoPauseScriptsOnDisconnect());
```

<a name="uo-yokopausescriptsondisconnect-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,YokoPauseScriptsOnDisconnect
,YokoPauseScriptsOnDisconnect false
```

<a name="uo-yokopausescriptsondisconnect-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)

---

<a name="uo-yokosingleprocedureexecution"></a>
## UO.YokoSingleProcedureExecution

[Українська](UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [English](EN-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [Русский](RU-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [Deutsch](DE-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [Français](FR-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [Italiano](IT-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [Español](ES-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [日本語](JA-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) · [한국어](KO-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution)

<a name="uo-yokosingleprocedureexecution-signatures"></a>
### C# 簽章

```csharp
bool UO.YokoSingleProcedureExecution();
void UO.YokoSingleProcedureExecution(bool value);
```

<a name="uo-yokosingleprocedureexecution-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 單一程序准入.

<a name="uo-yokosingleprocedureexecution-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `bool` | `true` 啟用此原則，`false` 停用。 |

沒有參數。 → getter.

<a name="uo-yokosingleprocedureexecution-returns"></a>
### 傳回值

`bool` — 傳回目前值；讀取不會啟動操作。設定方法不傳回值。

預設值: `false`.

<a name="uo-yokosingleprocedureexecution-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-yokosingleprocedureexecution-behavior"></a>
### 實際行為

管理器檢查新的程序啟動請求。true 會在其他程序執行、暫停或停止中時拒絕准入，不會結束已存在的執行。

`ProcedureLaunchRequest.ExecutionState → RejectOverlappingProcedure / TryAddRunning`.

<a name="uo-yokosingleprocedureexecution-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
bool current = UO.YokoSingleProcedureExecution();
UO.Print("YokoSingleProcedureExecution: " + current);
```

```csharp
UO.YokoSingleProcedureExecution(true);
int Square(int value) => value * value;
UO.Print("Ordinary C# call: " + Square(7));
UO.Print("Launch policy: " + UO.YokoSingleProcedureExecution());
```

<a name="uo-yokosingleprocedureexecution-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,YokoSingleProcedureExecution
,YokoSingleProcedureExecution true
```

<a name="uo-yokosingleprocedureexecution-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)

---

<a name="uo-yokosingleprocedureperfile"></a>
## UO.YokoSingleProcedurePerFile

[Українська](UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [English](EN-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [Русский](RU-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [Deutsch](DE-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [Français](FR-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [Italiano](IT-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [Español](ES-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [日本語](JA-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) · [한국어](KO-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile)

<a name="uo-yokosingleprocedureperfile-signatures"></a>
### C# 簽章

```csharp
bool UO.YokoSingleProcedurePerFile();
void UO.YokoSingleProcedurePerFile(bool value);
```

<a name="uo-yokosingleprocedureperfile-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 同一檔案程序依序執行.

<a name="uo-yokosingleprocedureperfile-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `bool` | `true` 啟用此原則，`false` 停用。 |

沒有參數。 → getter.

<a name="uo-yokosingleprocedureperfile-returns"></a>
### 傳回值

`bool` — 傳回目前值；讀取不會啟動操作。設定方法不傳回值。

預設值: `false`.

<a name="uo-yokosingleprocedureperfile-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-yokosingleprocedureperfile-behavior"></a>
### 實際行為

同一檔案的受控程序使用可取消的准入佇列。等待不阻塞遊戲執行緒。一般直接呼叫 C# 方法仍保持原本語意。

`ClassicUOInjectionApiBridge.AcquireProcedureAsync → CSharpProcedureGate`.

<a name="uo-yokosingleprocedureperfile-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
bool current = UO.YokoSingleProcedurePerFile();
UO.Print("YokoSingleProcedurePerFile: " + current);
```

```csharp
UO.YokoSingleProcedurePerFile(true);
bool serialWorkers = UO.YokoSingleProcedurePerFile();
UO.Print("Managed file procedures are serial: " + serialWorkers);
```

<a name="uo-yokosingleprocedureperfile-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,YokoSingleProcedurePerFile
,YokoSingleProcedurePerFile true
```

<a name="uo-yokosingleprocedureperfile-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)
