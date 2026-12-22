<a name="uo-singleprocedureperfile"></a>
# UO.SingleProcedurePerFile

[進入點實作](ZH-TW-Runtime-Entry-Points#entry-uo-singleprocedureperfile)

[Українська](UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [English](EN-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [Русский](RU-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [Français](FR-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [Italiano](IT-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [Español](ES-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [日本語](JA-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [한국어](KO-UO-Topic-gameplay-settings#uo-singleprocedureperfile)

<a name="uo-singleprocedureperfile-signatures"></a>
## C# 簽章

```csharp
bool UO.SingleProcedurePerFile();
void UO.SingleProcedurePerFile(bool value);
```

<a name="uo-singleprocedureperfile-purpose"></a>
## 用途

無參數時讀取；一個參數時修改 — 同一檔案程序依序執行.

<a name="uo-singleprocedureperfile-parameters"></a>
## 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `bool` | `true` 啟用此原則，`false` 停用。 |

沒有參數。 → getter.

<a name="uo-singleprocedureperfile-returns"></a>
## 傳回值

`bool` — 傳回目前值；讀取不會啟動操作。設定方法不傳回值。

預設值: `false`.

<a name="uo-singleprocedureperfile-ownership"></a>
## 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

這些 API 選項屬於腳本的執行內容。介面上的三個核取方塊有獨立的 [AutoLoad 啟動規則](ZH-TW-AutoLoad-and-Macros#autoload-launch-rules)。

<a name="uo-singleprocedureperfile-behavior"></a>
## 實際行為

同一檔案的受控程序使用可取消的准入佇列。等待不阻塞遊戲執行緒。一般直接呼叫 C# 方法仍保持原本語意。

`ClassicUOInjectionApiBridge.AcquireProcedureAsync → CSharpProcedureGate`.

<a name="uo-singleprocedureperfile-examples"></a>
## 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
bool current = UO.SingleProcedurePerFile();
UO.Print("SingleProcedurePerFile: " + current);
```

```csharp
UO.SingleProcedurePerFile(true);
bool serialWorkers = UO.SingleProcedurePerFile();
UO.Print("Managed file procedures are serial: " + serialWorkers);
```

<a name="uo-singleprocedureperfile-chat"></a>
## 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,SingleProcedurePerFile
,SingleProcedurePerFile true
```

<a name="uo-singleprocedureperfile-related"></a>
## 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)
