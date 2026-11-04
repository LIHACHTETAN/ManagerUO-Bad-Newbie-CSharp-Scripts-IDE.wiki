[Українська](UO-Topic-gameplay-settings-Part-2) · [English](EN-UO-Topic-gameplay-settings-Part-2) · [Русский](RU-UO-Topic-gameplay-settings-Part-2) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2) · [Français](FR-UO-Topic-gameplay-settings-Part-2) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2) · [Español](ES-UO-Topic-gameplay-settings-Part-2) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2) · [日本語](JA-UO-Topic-gameplay-settings-Part-2) · [한국어](KO-UO-Topic-gameplay-settings-Part-2)

# 執行狀態與遊戲設定 — 2

[Home](ZH-TW-Home) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)

[1](ZH-TW-UO-Topic-gameplay-settings) · [2](ZH-TW-UO-Topic-gameplay-settings-Part-2) · [3](ZH-TW-UO-Topic-gameplay-settings-Part-3)

- [UO.BackNewbieAutoBuyDelay](#uobacknewbieautobuydelay) — 自動購買延遲.
- [UO.BackNewbieAutoBuyEnabled](#uobacknewbieautobuyenabled) — 自動購買.
- [UO.BackNewbieAutoBuyLists](#uobacknewbieautobuylists) — 購買規則清單.
- [UO.BackNewbieAutoBuyRules](#uobacknewbieautobuyrules) — 購買規則.
- [UO.BackNewbieAutoLootBagSerial](#uobacknewbieautolootbagserial) — 戰利品目標背包.
- [UO.BackNewbieAutoLootDelay](#uobacknewbieautolootdelay) — 拾取延遲.
- [UO.BackNewbieAutoLootEnabled](#uobacknewbieautolootenabled) — 自動拾取戰利品.
- [UO.BackNewbieAutoLootFromGround](#uobacknewbieautolootfromground) — 拾取地面物品.
- [UO.BackNewbieAutoLootLists](#uobacknewbieautolootlists) — 戰利品規則清單.
- [UO.BackNewbieAutoLootRange](#uobacknewbieautolootrange) — 拾取半徑.
- [UO.BackNewbieAutoLootRules](#uobacknewbieautolootrules) — 戰利品規則.
- [UO.BackNewbieAutoSellDelay](#uobacknewbieautoselldelay) — 自動出售延遲.
- [UO.BackNewbieAutoSellEnabled](#uobacknewbieautosellenabled) — 自動出售.
- [UO.BackNewbieAutoSellLists](#uobacknewbieautoselllists) — 出售規則清單.
- [UO.BackNewbieAutoSellRules](#uobacknewbieautosellrules) — 出售規則.

---

<a name="uo-backnewbieautobuydelay"></a>
## UO.BackNewbieAutoBuyDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay)

<a name="uo-backnewbieautobuydelay-signatures"></a>
### C# 簽章

```csharp
int UO.BackNewbieAutoBuyDelay();
void UO.BackNewbieAutoBuyDelay(int value);
```

<a name="uo-backnewbieautobuydelay-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 自動購買延遲.

<a name="uo-backnewbieautobuydelay-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `int` | 自動購買延遲. 毫秒. 數值會限制在 0…65535。 |

沒有參數。 → getter.

<a name="uo-backnewbieautobuydelay-returns"></a>
### 傳回值

`int` — 傳回目前值；讀取不會啟動操作。設定方法不傳回值。

預設值: `3`.

<a name="uo-backnewbieautobuydelay-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-backnewbieautobuydelay-behavior"></a>
### 實際行為

控制器處理伺服器實際傳來的商人報價，套用數量／價格限制並傳送購買／出售請求。讀取不會開啟交易。延遲在請求之後排定，不是 Wait，也不重排既有期限。 腳本自動化會在該執行完成或 Stop 時結束。請在所需操作期間保持執行有效；只設定規則後就返回的腳本不會留下背景控制器。

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-backnewbieautobuydelay-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
int current = UO.BackNewbieAutoBuyDelay();
UO.Print("BackNewbieAutoBuyDelay: " + current);
```

```csharp
UO.BackNewbieAutoBuyDelay(70000);
UO.Print("Effective buy delay: " + UO.GetAutoBuyDelay());
```

<a name="uo-backnewbieautobuydelay-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,BackNewbieAutoBuyDelay
,BackNewbieAutoBuyDelay 250
```

<a name="uo-backnewbieautobuydelay-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyRules](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [UO.BackNewbieAutoBuyLists](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists)

---

<a name="uo-backnewbieautobuyenabled"></a>
## UO.BackNewbieAutoBuyEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled)

<a name="uo-backnewbieautobuyenabled-signatures"></a>
### C# 簽章

```csharp
bool UO.BackNewbieAutoBuyEnabled();
void UO.BackNewbieAutoBuyEnabled(bool value);
```

<a name="uo-backnewbieautobuyenabled-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 自動購買.

<a name="uo-backnewbieautobuyenabled-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `bool` | `true` 啟用此原則，`false` 停用。 |

沒有參數。 → getter.

<a name="uo-backnewbieautobuyenabled-returns"></a>
### 傳回值

`bool` — 傳回目前值；讀取不會啟動操作。設定方法不傳回值。

預設值: `false`.

<a name="uo-backnewbieautobuyenabled-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-backnewbieautobuyenabled-behavior"></a>
### 實際行為

控制器處理伺服器實際傳來的商人報價，套用數量／價格限制並傳送購買／出售請求。讀取不會開啟交易。延遲在請求之後排定，不是 Wait，也不重排既有期限。 腳本自動化會在該執行完成或 Stop 時結束。請在所需操作期間保持執行有效；只設定規則後就返回的腳本不會留下背景控制器。

`YokoGameplayContexts → BackNewbieAutomationManager.TryAutoBuy`.

<a name="uo-backnewbieautobuyenabled-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
bool current = UO.BackNewbieAutoBuyEnabled();
UO.Print("BackNewbieAutoBuyEnabled: " + current);
```

```csharp
UO.BackNewbieAutoBuyRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10, MaxPrice = 4 } });
UO.BackNewbieAutoBuyEnabled(true);
UO.Print("Buy automation is active for this run.");
UO.Wait(5000);
```

<a name="uo-backnewbieautobuyenabled-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,BackNewbieAutoBuyEnabled
,BackNewbieAutoBuyEnabled true
```

<a name="uo-backnewbieautobuyenabled-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyDelay](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [UO.BackNewbieAutoBuyLists](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists)

---

<a name="uo-backnewbieautobuylists"></a>
## UO.BackNewbieAutoBuyLists

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists)

<a name="uo-backnewbieautobuylists-signatures"></a>
### C# 簽章

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.BackNewbieAutoBuyLists();
void UO.BackNewbieAutoBuyLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-backnewbieautobuylists-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 購買規則清單.

<a name="uo-backnewbieautobuylists-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# 使用具型別陣列：讀取傳回獨立副本，設定則取代整個陣列。僅修改傳回的物件不會改變自動化行為。聊天使用欄位名稱為 snake_case 的 JSON。 |

沒有參數。 → getter.

<a name="uo-backnewbieautobuylists-returns"></a>
### 傳回值

`GameplayRuleList[]` — C# 使用具型別陣列：讀取傳回獨立副本，設定則取代整個陣列。僅修改傳回的物件不會改變自動化行為。聊天使用欄位名稱為 snake_case 的 JSON。

預設值: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-backnewbieautobuylists-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-backnewbieautobuylists-behavior"></a>
### 實際行為

控制器處理伺服器實際傳來的商人報價，套用數量／價格限制並傳送購買／出售請求。讀取不會開啟交易。延遲在請求之後排定，不是 Wait，也不重排既有期限。 腳本自動化會在該執行完成或 Stop 時結束。請在所需操作期間保持執行有效；只設定規則後就返回的腳本不會留下背景控制器。

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

所有已啟用清單（`Enabled=true`）的規則都會執行，不受 GUI 編輯器目前顯示哪個清單影響。`default` 清單會保留；失去目標的清單參照會恢復成停用清單。

<a name="uo-backnewbieautobuylists-fields"></a>
### 元素欄位

| C# / JSON | 型別 | 含義 |
| --- | --- | --- |
| `Id` / `id` | `string` | 清單 ID；初始為 default。 |
| `Name` / `name` | `string` | 顯示標籤，不是名稱篩選條件。 |
| `Enabled` / `enabled` | `bool` | `true` 啟用此原則，`false` 停用。 |


<a name="uo-backnewbieautobuylists-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
foreach (var list in UO.BackNewbieAutoBuyLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.BackNewbieAutoBuyLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.BackNewbieAutoBuyLists().Length);
```

<a name="uo-backnewbieautobuylists-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,BackNewbieAutoBuyLists
,BackNewbieAutoBuyLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-backnewbieautobuylists-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)

---

<a name="uo-backnewbieautobuyrules"></a>
## UO.BackNewbieAutoBuyRules

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)

<a name="uo-backnewbieautobuyrules-signatures"></a>
### C# 簽章

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.BackNewbieAutoBuyRules();
void UO.BackNewbieAutoBuyRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-backnewbieautobuyrules-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 購買規則.

<a name="uo-backnewbieautobuyrules-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# 使用具型別陣列：讀取傳回獨立副本，設定則取代整個陣列。僅修改傳回的物件不會改變自動化行為。聊天使用欄位名稱為 snake_case 的 JSON。 |

沒有參數。 → getter.

<a name="uo-backnewbieautobuyrules-returns"></a>
### 傳回值

`GameplayItemRule[]` — C# 使用具型別陣列：讀取傳回獨立副本，設定則取代整個陣列。僅修改傳回的物件不會改變自動化行為。聊天使用欄位名稱為 snake_case 的 JSON。

預設值: `[]`.

<a name="uo-backnewbieautobuyrules-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-backnewbieautobuyrules-behavior"></a>
### 實際行為

控制器處理伺服器實際傳來的商人報價，套用數量／價格限制並傳送購買／出售請求。讀取不會開啟交易。延遲在請求之後排定，不是 Wait，也不重排既有期限。 腳本自動化會在該執行完成或 Stop 時結束。請在所需操作期間保持執行有效；只設定規則後就返回的腳本不會留下背景控制器。

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

所有已啟用清單（`Enabled=true`）的規則都會執行，不受 GUI 編輯器目前顯示哪個清單影響。`default` 清單會保留；失去目標的清單參照會恢復成停用清單。

<a name="uo-backnewbieautobuyrules-fields"></a>
### 元素欄位

| C# / JSON | 型別 | 含義 |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | 清單 ID；初始為 default。 |
| `Name` / `name` | `string` | 顯示標籤，不是名稱篩選條件。 |
| `Graphic` / `graphic` | `ushort` | 精確物品 graphic/type，0…65535，不是 serial。 |
| `Hue` / `hue` | `ushort` | AnyHue=false 時使用的精確顏色，0…65535。 |
| `AnyHue` / `any_hue` | `bool` | true 接受任何顏色。 |
| `Amount` / `amount` | `ushort` | 0 表示整個可用堆疊；其他值限制數量。商人限制會合計同一報價內此規則符合的各列。 |
| `MaxPrice` / `max_price` | `uint` | 商人報價的最高單價；0 表示不限。拾取戰利品不使用此欄位。 |
| `MatchName` / `match_name` | `string` | 可選的不分大小寫名稱片段；空字串接受任何名稱。 |
| `Enabled` / `enabled` | `bool` | 只有此值為 true 且所屬清單 Enabled=true 時才套用。 |


<a name="uo-backnewbieautobuyrules-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.BackNewbieAutoBuyRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.BackNewbieAutoBuyRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10, MaxPrice = 4 }
});
UO.Print("Rules: " + UO.BackNewbieAutoBuyRules().Length);
```

<a name="uo-backnewbieautobuyrules-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,BackNewbieAutoBuyRules
,BackNewbieAutoBuyRules '[{"list_id":"default","name":"Bandages","graphic":3617,"hue":0,"any_hue":true,"amount":10,"max_price":4,"match_name":"","enabled":true}]'
```

<a name="uo-backnewbieautobuyrules-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyLists](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists)

---

<a name="uo-backnewbieautolootbagserial"></a>
## UO.BackNewbieAutoLootBagSerial

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial)

<a name="uo-backnewbieautolootbagserial-signatures"></a>
### C# 簽章

```csharp
uint UO.BackNewbieAutoLootBagSerial();
void UO.BackNewbieAutoLootBagSerial(uint value);
```

<a name="uo-backnewbieautolootbagserial-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 戰利品目標背包.

<a name="uo-backnewbieautolootbagserial-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `uint` | 已載入容器的 serial；`0` 代表目前背包。設定未知或不適用的背包不會使其變成可存取。 |

沒有參數。 → getter.

<a name="uo-backnewbieautolootbagserial-returns"></a>
### 傳回值

`uint` — 傳回目前值；讀取不會啟動操作。設定方法不傳回值。

預設值: `0`.

<a name="uo-backnewbieautolootbagserial-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-backnewbieautolootbagserial-behavior"></a>
### 實際行為

獨立的工作階段控制器檢查已載入物品與已啟用規則。需要可存取的容器／屍體，或允許拾取地面物品，以及適用的背包。讀取不會載入隱藏內容，移動結果由伺服器確認。 腳本自動化會在該執行完成或 Stop 時結束。請在所需操作期間保持執行有效；只設定規則後就返回的腳本不會留下背景控制器。

`BackNewbieAutomationManager.ResolveLootBag → script pickup/drop request`.

<a name="uo-backnewbieautolootbagserial-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
uint current = UO.BackNewbieAutoLootBagSerial();
UO.Print("BackNewbieAutoLootBagSerial: " + current);
```

```csharp
UO.BackNewbieAutoLootBagSerial(0u);
uint configuredBag = UO.BackNewbieAutoLootBagSerial();
UO.Print(configuredBag == 0 ? "Destination: current backpack" : "Bag: 0x" + configuredBag.ToString("X8"));
```

<a name="uo-backnewbieautolootbagserial-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,BackNewbieAutoLootBagSerial
,BackNewbieAutoLootBagSerial 0u
```

<a name="uo-backnewbieautolootbagserial-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootDelay](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootRules](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules)

---

<a name="uo-backnewbieautolootdelay"></a>
## UO.BackNewbieAutoLootDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay)

<a name="uo-backnewbieautolootdelay-signatures"></a>
### C# 簽章

```csharp
int UO.BackNewbieAutoLootDelay();
void UO.BackNewbieAutoLootDelay(int value);
```

<a name="uo-backnewbieautolootdelay-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 拾取延遲.

<a name="uo-backnewbieautolootdelay-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `int` | 拾取延遲. 毫秒. 數值會限制在 0…10000。 |

沒有參數。 → getter.

<a name="uo-backnewbieautolootdelay-returns"></a>
### 傳回值

`int` — 傳回目前值；讀取不會啟動操作。設定方法不傳回值。

預設值: `600`.

<a name="uo-backnewbieautolootdelay-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-backnewbieautolootdelay-behavior"></a>
### 實際行為

獨立的工作階段控制器檢查已載入物品與已啟用規則。需要可存取的容器／屍體，或允許拾取地面物品，以及適用的背包。讀取不會載入隱藏內容，移動結果由伺服器確認。 腳本自動化會在該執行完成或 Stop 時結束。請在所需操作期間保持執行有效；只設定規則後就返回的腳本不會留下背景控制器。

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-backnewbieautolootdelay-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
int current = UO.BackNewbieAutoLootDelay();
UO.Print("BackNewbieAutoLootDelay: " + current);
```

```csharp
UO.BackNewbieAutoLootDelay(750);
UO.Print("Applied: " + UO.BackNewbieAutoLootDelay());
```

<a name="uo-backnewbieautolootdelay-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,BackNewbieAutoLootDelay
,BackNewbieAutoLootDelay 750
```

<a name="uo-backnewbieautolootdelay-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootRules](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [UO.BackNewbieAutoLootLists](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists)

---

<a name="uo-backnewbieautolootenabled"></a>
## UO.BackNewbieAutoLootEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled)

<a name="uo-backnewbieautolootenabled-signatures"></a>
### C# 簽章

```csharp
bool UO.BackNewbieAutoLootEnabled();
void UO.BackNewbieAutoLootEnabled(bool value);
```

<a name="uo-backnewbieautolootenabled-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 自動拾取戰利品.

<a name="uo-backnewbieautolootenabled-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `bool` | `true` 啟用此原則，`false` 停用。 |

沒有參數。 → getter.

<a name="uo-backnewbieautolootenabled-returns"></a>
### 傳回值

`bool` — 傳回目前值；讀取不會啟動操作。設定方法不傳回值。

預設值: `false`.

<a name="uo-backnewbieautolootenabled-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-backnewbieautolootenabled-behavior"></a>
### 實際行為

獨立的工作階段控制器檢查已載入物品與已啟用規則。需要可存取的容器／屍體，或允許拾取地面物品，以及適用的背包。讀取不會載入隱藏內容，移動結果由伺服器確認。 腳本自動化會在該執行完成或 Stop 時結束。請在所需操作期間保持執行有效；只設定規則後就返回的腳本不會留下背景控制器。

`YokoGameplayContexts → BackNewbieAutomationManager.Update`.

<a name="uo-backnewbieautolootenabled-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
bool current = UO.BackNewbieAutoLootEnabled();
UO.Print("BackNewbieAutoLootEnabled: " + current);
```

```csharp
UO.BackNewbieAutoLootRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Gold", Graphic = 0x0EED, AnyHue = true, Amount = 0 } });
UO.BackNewbieAutoLootEnabled(true);
UO.Print("Loot automation is active for this run.");
UO.Wait(5000);
```

<a name="uo-backnewbieautolootenabled-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,BackNewbieAutoLootEnabled
,BackNewbieAutoLootEnabled true
```

<a name="uo-backnewbieautolootenabled-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootDelay](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootRules](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [UO.BackNewbieAutoLootLists](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists)

---

<a name="uo-backnewbieautolootfromground"></a>
## UO.BackNewbieAutoLootFromGround

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground)

<a name="uo-backnewbieautolootfromground-signatures"></a>
### C# 簽章

```csharp
bool UO.BackNewbieAutoLootFromGround();
void UO.BackNewbieAutoLootFromGround(bool value);
```

<a name="uo-backnewbieautolootfromground-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 拾取地面物品.

<a name="uo-backnewbieautolootfromground-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `bool` | `true` 啟用此原則，`false` 停用。 |

沒有參數。 → getter.

<a name="uo-backnewbieautolootfromground-returns"></a>
### 傳回值

`bool` — 傳回目前值；讀取不會啟動操作。設定方法不傳回值。

預設值: `false`.

<a name="uo-backnewbieautolootfromground-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-backnewbieautolootfromground-behavior"></a>
### 實際行為

獨立的工作階段控制器檢查已載入物品與已啟用規則。需要可存取的容器／屍體，或允許拾取地面物品，以及適用的背包。讀取不會載入隱藏內容，移動結果由伺服器確認。 腳本自動化會在該執行完成或 Stop 時結束。請在所需操作期間保持執行有效；只設定規則後就返回的腳本不會留下背景控制器。

`BackNewbieAutomationManager.IsLootSourceAllowed`.

<a name="uo-backnewbieautolootfromground-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
bool current = UO.BackNewbieAutoLootFromGround();
UO.Print("BackNewbieAutoLootFromGround: " + current);
```

```csharp
UO.BackNewbieAutoLootFromGround(true);
UO.BackNewbieAutoLootRange(2);
UO.Print("Ground sources: " + UO.BackNewbieAutoLootFromGround());
```

<a name="uo-backnewbieautolootfromground-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,BackNewbieAutoLootFromGround
,BackNewbieAutoLootFromGround true
```

<a name="uo-backnewbieautolootfromground-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootDelay](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootRules](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules)

---

<a name="uo-backnewbieautolootlists"></a>
## UO.BackNewbieAutoLootLists

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists)

<a name="uo-backnewbieautolootlists-signatures"></a>
### C# 簽章

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.BackNewbieAutoLootLists();
void UO.BackNewbieAutoLootLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-backnewbieautolootlists-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 戰利品規則清單.

<a name="uo-backnewbieautolootlists-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# 使用具型別陣列：讀取傳回獨立副本，設定則取代整個陣列。僅修改傳回的物件不會改變自動化行為。聊天使用欄位名稱為 snake_case 的 JSON。 |

沒有參數。 → getter.

<a name="uo-backnewbieautolootlists-returns"></a>
### 傳回值

`GameplayRuleList[]` — C# 使用具型別陣列：讀取傳回獨立副本，設定則取代整個陣列。僅修改傳回的物件不會改變自動化行為。聊天使用欄位名稱為 snake_case 的 JSON。

預設值: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-backnewbieautolootlists-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-backnewbieautolootlists-behavior"></a>
### 實際行為

獨立的工作階段控制器檢查已載入物品與已啟用規則。需要可存取的容器／屍體，或允許拾取地面物品，以及適用的背包。讀取不會載入隱藏內容，移動結果由伺服器確認。 腳本自動化會在該執行完成或 Stop 時結束。請在所需操作期間保持執行有效；只設定規則後就返回的腳本不會留下背景控制器。

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

所有已啟用清單（`Enabled=true`）的規則都會執行，不受 GUI 編輯器目前顯示哪個清單影響。`default` 清單會保留；失去目標的清單參照會恢復成停用清單。

<a name="uo-backnewbieautolootlists-fields"></a>
### 元素欄位

| C# / JSON | 型別 | 含義 |
| --- | --- | --- |
| `Id` / `id` | `string` | 清單 ID；初始為 default。 |
| `Name` / `name` | `string` | 顯示標籤，不是名稱篩選條件。 |
| `Enabled` / `enabled` | `bool` | `true` 啟用此原則，`false` 停用。 |


<a name="uo-backnewbieautolootlists-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
foreach (var list in UO.BackNewbieAutoLootLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.BackNewbieAutoLootLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.BackNewbieAutoLootLists().Length);
```

<a name="uo-backnewbieautolootlists-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,BackNewbieAutoLootLists
,BackNewbieAutoLootLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-backnewbieautolootlists-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootDelay](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootRules](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules)

---

<a name="uo-backnewbieautolootrange"></a>
## UO.BackNewbieAutoLootRange

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange)

<a name="uo-backnewbieautolootrange-signatures"></a>
### C# 簽章

```csharp
int UO.BackNewbieAutoLootRange();
void UO.BackNewbieAutoLootRange(int value);
```

<a name="uo-backnewbieautolootrange-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 拾取半徑.

<a name="uo-backnewbieautolootrange-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `int` | 拾取半徑. 世界格數. 數值會限制在 0…30。 |

沒有參數。 → getter.

<a name="uo-backnewbieautolootrange-returns"></a>
### 傳回值

`int` — 傳回目前值；讀取不會啟動操作。設定方法不傳回值。

預設值: `2`.

<a name="uo-backnewbieautolootrange-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-backnewbieautolootrange-behavior"></a>
### 實際行為

獨立的工作階段控制器檢查已載入物品與已啟用規則。需要可存取的容器／屍體，或允許拾取地面物品，以及適用的背包。讀取不會載入隱藏內容，移動結果由伺服器確認。 腳本自動化會在該執行完成或 Stop 時結束。請在所需操作期間保持執行有效；只設定規則後就返回的腳本不會留下背景控制器。

`BackNewbieAutomationManager.IsLootSourceAllowed`.

<a name="uo-backnewbieautolootrange-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
int current = UO.BackNewbieAutoLootRange();
UO.Print("BackNewbieAutoLootRange: " + current);
```

```csharp
UO.BackNewbieAutoLootRange(3);
UO.Print("Applied: " + UO.BackNewbieAutoLootRange());
```

<a name="uo-backnewbieautolootrange-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,BackNewbieAutoLootRange
,BackNewbieAutoLootRange 3
```

<a name="uo-backnewbieautolootrange-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootDelay](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootRules](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules)

---

<a name="uo-backnewbieautolootrules"></a>
## UO.BackNewbieAutoLootRules

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules)

<a name="uo-backnewbieautolootrules-signatures"></a>
### C# 簽章

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.BackNewbieAutoLootRules();
void UO.BackNewbieAutoLootRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-backnewbieautolootrules-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 戰利品規則.

<a name="uo-backnewbieautolootrules-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# 使用具型別陣列：讀取傳回獨立副本，設定則取代整個陣列。僅修改傳回的物件不會改變自動化行為。聊天使用欄位名稱為 snake_case 的 JSON。 |

沒有參數。 → getter.

<a name="uo-backnewbieautolootrules-returns"></a>
### 傳回值

`GameplayItemRule[]` — C# 使用具型別陣列：讀取傳回獨立副本，設定則取代整個陣列。僅修改傳回的物件不會改變自動化行為。聊天使用欄位名稱為 snake_case 的 JSON。

預設值: `[]`.

<a name="uo-backnewbieautolootrules-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-backnewbieautolootrules-behavior"></a>
### 實際行為

獨立的工作階段控制器檢查已載入物品與已啟用規則。需要可存取的容器／屍體，或允許拾取地面物品，以及適用的背包。讀取不會載入隱藏內容，移動結果由伺服器確認。 腳本自動化會在該執行完成或 Stop 時結束。請在所需操作期間保持執行有效；只設定規則後就返回的腳本不會留下背景控制器。

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

所有已啟用清單（`Enabled=true`）的規則都會執行，不受 GUI 編輯器目前顯示哪個清單影響。`default` 清單會保留；失去目標的清單參照會恢復成停用清單。

<a name="uo-backnewbieautolootrules-fields"></a>
### 元素欄位

| C# / JSON | 型別 | 含義 |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | 清單 ID；初始為 default。 |
| `Name` / `name` | `string` | 顯示標籤，不是名稱篩選條件。 |
| `Graphic` / `graphic` | `ushort` | 精確物品 graphic/type，0…65535，不是 serial。 |
| `Hue` / `hue` | `ushort` | AnyHue=false 時使用的精確顏色，0…65535。 |
| `AnyHue` / `any_hue` | `bool` | true 接受任何顏色。 |
| `Amount` / `amount` | `ushort` | 0 表示整個可用堆疊；其他值限制數量。商人限制會合計同一報價內此規則符合的各列。 |
| `MaxPrice` / `max_price` | `uint` | 商人報價的最高單價；0 表示不限。拾取戰利品不使用此欄位。 |
| `MatchName` / `match_name` | `string` | 可選的不分大小寫名稱片段；空字串接受任何名稱。 |
| `Enabled` / `enabled` | `bool` | 只有此值為 true 且所屬清單 Enabled=true 時才套用。 |


<a name="uo-backnewbieautolootrules-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.BackNewbieAutoLootRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.BackNewbieAutoLootRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Gold", Graphic = 0x0EED, AnyHue = true, Amount = 0 }
});
UO.Print("Rules: " + UO.BackNewbieAutoLootRules().Length);
```

<a name="uo-backnewbieautolootrules-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,BackNewbieAutoLootRules
,BackNewbieAutoLootRules '[{"list_id":"default","name":"Gold","graphic":3821,"hue":0,"any_hue":true,"amount":0,"max_price":0,"match_name":"","enabled":true}]'
```

<a name="uo-backnewbieautolootrules-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootDelay](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootLists](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists)

---

<a name="uo-backnewbieautoselldelay"></a>
## UO.BackNewbieAutoSellDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay)

<a name="uo-backnewbieautoselldelay-signatures"></a>
### C# 簽章

```csharp
int UO.BackNewbieAutoSellDelay();
void UO.BackNewbieAutoSellDelay(int value);
```

<a name="uo-backnewbieautoselldelay-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 自動出售延遲.

<a name="uo-backnewbieautoselldelay-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `int` | 自動出售延遲. 毫秒. 數值會限制在 0…65535。 |

沒有參數。 → getter.

<a name="uo-backnewbieautoselldelay-returns"></a>
### 傳回值

`int` — 傳回目前值；讀取不會啟動操作。設定方法不傳回值。

預設值: `3`.

<a name="uo-backnewbieautoselldelay-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-backnewbieautoselldelay-behavior"></a>
### 實際行為

控制器處理伺服器實際傳來的商人報價，套用數量／價格限制並傳送購買／出售請求。讀取不會開啟交易。延遲在請求之後排定，不是 Wait，也不重排既有期限。 腳本自動化會在該執行完成或 Stop 時結束。請在所需操作期間保持執行有效；只設定規則後就返回的腳本不會留下背景控制器。

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-backnewbieautoselldelay-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
int current = UO.BackNewbieAutoSellDelay();
UO.Print("BackNewbieAutoSellDelay: " + current);
```

```csharp
UO.BackNewbieAutoSellDelay(0);
UO.Print("No additional sell delay: " + UO.GetAutoSellDelay());
```

<a name="uo-backnewbieautoselldelay-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,BackNewbieAutoSellDelay
,BackNewbieAutoSellDelay 250
```

<a name="uo-backnewbieautoselldelay-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)

---

<a name="uo-backnewbieautosellenabled"></a>
## UO.BackNewbieAutoSellEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled)

<a name="uo-backnewbieautosellenabled-signatures"></a>
### C# 簽章

```csharp
bool UO.BackNewbieAutoSellEnabled();
void UO.BackNewbieAutoSellEnabled(bool value);
```

<a name="uo-backnewbieautosellenabled-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 自動出售.

<a name="uo-backnewbieautosellenabled-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `bool` | `true` 啟用此原則，`false` 停用。 |

沒有參數。 → getter.

<a name="uo-backnewbieautosellenabled-returns"></a>
### 傳回值

`bool` — 傳回目前值；讀取不會啟動操作。設定方法不傳回值。

預設值: `false`.

<a name="uo-backnewbieautosellenabled-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-backnewbieautosellenabled-behavior"></a>
### 實際行為

控制器處理伺服器實際傳來的商人報價，套用數量／價格限制並傳送購買／出售請求。讀取不會開啟交易。延遲在請求之後排定，不是 Wait，也不重排既有期限。 腳本自動化會在該執行完成或 Stop 時結束。請在所需操作期間保持執行有效；只設定規則後就返回的腳本不會留下背景控制器。

`YokoGameplayContexts → BackNewbieAutomationManager.TryAutoSell`.

<a name="uo-backnewbieautosellenabled-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
bool current = UO.BackNewbieAutoSellEnabled();
UO.Print("BackNewbieAutoSellEnabled: " + current);
```

```csharp
UO.BackNewbieAutoSellRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10 } });
UO.BackNewbieAutoSellEnabled(true);
UO.Print("Sell automation is active for this run.");
UO.Wait(5000);
```

<a name="uo-backnewbieautosellenabled-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,BackNewbieAutoSellEnabled
,BackNewbieAutoSellEnabled true
```

<a name="uo-backnewbieautosellenabled-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)

---

<a name="uo-backnewbieautoselllists"></a>
## UO.BackNewbieAutoSellLists

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists)

<a name="uo-backnewbieautoselllists-signatures"></a>
### C# 簽章

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.BackNewbieAutoSellLists();
void UO.BackNewbieAutoSellLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-backnewbieautoselllists-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 出售規則清單.

<a name="uo-backnewbieautoselllists-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# 使用具型別陣列：讀取傳回獨立副本，設定則取代整個陣列。僅修改傳回的物件不會改變自動化行為。聊天使用欄位名稱為 snake_case 的 JSON。 |

沒有參數。 → getter.

<a name="uo-backnewbieautoselllists-returns"></a>
### 傳回值

`GameplayRuleList[]` — C# 使用具型別陣列：讀取傳回獨立副本，設定則取代整個陣列。僅修改傳回的物件不會改變自動化行為。聊天使用欄位名稱為 snake_case 的 JSON。

預設值: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-backnewbieautoselllists-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-backnewbieautoselllists-behavior"></a>
### 實際行為

控制器處理伺服器實際傳來的商人報價，套用數量／價格限制並傳送購買／出售請求。讀取不會開啟交易。延遲在請求之後排定，不是 Wait，也不重排既有期限。 腳本自動化會在該執行完成或 Stop 時結束。請在所需操作期間保持執行有效；只設定規則後就返回的腳本不會留下背景控制器。

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

所有已啟用清單（`Enabled=true`）的規則都會執行，不受 GUI 編輯器目前顯示哪個清單影響。`default` 清單會保留；失去目標的清單參照會恢復成停用清單。

<a name="uo-backnewbieautoselllists-fields"></a>
### 元素欄位

| C# / JSON | 型別 | 含義 |
| --- | --- | --- |
| `Id` / `id` | `string` | 清單 ID；初始為 default。 |
| `Name` / `name` | `string` | 顯示標籤，不是名稱篩選條件。 |
| `Enabled` / `enabled` | `bool` | `true` 啟用此原則，`false` 停用。 |


<a name="uo-backnewbieautoselllists-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
foreach (var list in UO.BackNewbieAutoSellLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.BackNewbieAutoSellLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.BackNewbieAutoSellLists().Length);
```

<a name="uo-backnewbieautoselllists-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,BackNewbieAutoSellLists
,BackNewbieAutoSellLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-backnewbieautoselllists-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)

---

<a name="uo-backnewbieautosellrules"></a>
## UO.BackNewbieAutoSellRules

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules)

<a name="uo-backnewbieautosellrules-signatures"></a>
### C# 簽章

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.BackNewbieAutoSellRules();
void UO.BackNewbieAutoSellRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-backnewbieautosellrules-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 出售規則.

<a name="uo-backnewbieautosellrules-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# 使用具型別陣列：讀取傳回獨立副本，設定則取代整個陣列。僅修改傳回的物件不會改變自動化行為。聊天使用欄位名稱為 snake_case 的 JSON。 |

沒有參數。 → getter.

<a name="uo-backnewbieautosellrules-returns"></a>
### 傳回值

`GameplayItemRule[]` — C# 使用具型別陣列：讀取傳回獨立副本，設定則取代整個陣列。僅修改傳回的物件不會改變自動化行為。聊天使用欄位名稱為 snake_case 的 JSON。

預設值: `[]`.

<a name="uo-backnewbieautosellrules-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-backnewbieautosellrules-behavior"></a>
### 實際行為

控制器處理伺服器實際傳來的商人報價，套用數量／價格限制並傳送購買／出售請求。讀取不會開啟交易。延遲在請求之後排定，不是 Wait，也不重排既有期限。 腳本自動化會在該執行完成或 Stop 時結束。請在所需操作期間保持執行有效；只設定規則後就返回的腳本不會留下背景控制器。

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

所有已啟用清單（`Enabled=true`）的規則都會執行，不受 GUI 編輯器目前顯示哪個清單影響。`default` 清單會保留；失去目標的清單參照會恢復成停用清單。

<a name="uo-backnewbieautosellrules-fields"></a>
### 元素欄位

| C# / JSON | 型別 | 含義 |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | 清單 ID；初始為 default。 |
| `Name` / `name` | `string` | 顯示標籤，不是名稱篩選條件。 |
| `Graphic` / `graphic` | `ushort` | 精確物品 graphic/type，0…65535，不是 serial。 |
| `Hue` / `hue` | `ushort` | AnyHue=false 時使用的精確顏色，0…65535。 |
| `AnyHue` / `any_hue` | `bool` | true 接受任何顏色。 |
| `Amount` / `amount` | `ushort` | 0 表示整個可用堆疊；其他值限制數量。商人限制會合計同一報價內此規則符合的各列。 |
| `MaxPrice` / `max_price` | `uint` | 商人報價的最高單價；0 表示不限。拾取戰利品不使用此欄位。 |
| `MatchName` / `match_name` | `string` | 可選的不分大小寫名稱片段；空字串接受任何名稱。 |
| `Enabled` / `enabled` | `bool` | 只有此值為 true 且所屬清單 Enabled=true 時才套用。 |


<a name="uo-backnewbieautosellrules-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.BackNewbieAutoSellRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.BackNewbieAutoSellRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10 }
});
UO.Print("Rules: " + UO.BackNewbieAutoSellRules().Length);
```

<a name="uo-backnewbieautosellrules-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,BackNewbieAutoSellRules
,BackNewbieAutoSellRules '[{"list_id":"default","name":"Bandages","graphic":3617,"hue":0,"any_hue":true,"amount":10,"max_price":0,"match_name":"","enabled":true}]'
```

<a name="uo-backnewbieautosellrules-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)
