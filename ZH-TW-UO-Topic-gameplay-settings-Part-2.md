[Українська](UO-Topic-gameplay-settings-Part-2) · [English](EN-UO-Topic-gameplay-settings-Part-2) · [Русский](RU-UO-Topic-gameplay-settings-Part-2) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2) · [Français](FR-UO-Topic-gameplay-settings-Part-2) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2) · [Español](ES-UO-Topic-gameplay-settings-Part-2) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2) · [日本語](JA-UO-Topic-gameplay-settings-Part-2) · [한국어](KO-UO-Topic-gameplay-settings-Part-2)

# 執行狀態與遊戲設定 — 2

[Home](ZH-TW-Home) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)

[1](ZH-TW-UO-Topic-gameplay-settings) · [2](ZH-TW-UO-Topic-gameplay-settings-Part-2) · [3](ZH-TW-UO-Topic-gameplay-settings-Part-3)

- [UO.AutoBuyDelay](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) — 自動購買延遲.
- [UO.AutoBuyEnabled](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) — 自動購買.
- [UO.AutoBuyLists](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) — 購買規則清單.
- [UO.AutoBuyRules](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) — 購買規則.
- [UO.AutoLootBagSerial](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) — 戰利品目標背包.
- [UO.AutoLootDelay](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) — 拾取延遲.
- [UO.AutoLootEnabled](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) — 自動拾取戰利品.
- [UO.AutoLootFromGround](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) — 拾取地面物品.
- [UO.AutoLootLists](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) — 戰利品規則清單.
- [UO.AutoLootRange](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) — 拾取半徑.
- [UO.AutoLootRules](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) — 戰利品規則.
- [UO.AutoSellDelay](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) — 自動出售延遲.
- [UO.AutoSellEnabled](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) — 自動出售.
- [UO.AutoSellLists](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) — 出售規則清單.
- [UO.AutoSellRules](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) — 出售規則.

---

<a name="uo-autobuydelay"></a>
## UO.AutoBuyDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay)

<a name="uo-autobuydelay-signatures"></a>
### C# 簽章

```csharp
int UO.AutoBuyDelay();
void UO.AutoBuyDelay(int value);
```

<a name="uo-autobuydelay-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 自動購買延遲.

<a name="uo-autobuydelay-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `int` | 自動購買延遲. 毫秒. 數值會限制在 0…65535。 |

沒有參數。 → getter.

<a name="uo-autobuydelay-returns"></a>
### 傳回值

`int` — 傳回目前值；讀取不會啟動操作。設定方法不傳回值。

預設值: `3`.

<a name="uo-autobuydelay-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-autobuydelay-behavior"></a>
### 實際行為

控制器處理伺服器實際傳來的商人報價，套用數量／價格限制並傳送購買／出售請求。讀取不會開啟交易。延遲在請求之後排定，不是 Wait，也不重排既有期限。 腳本自動化會在該執行完成或 Stop 時結束。請在所需操作期間保持執行有效；只設定規則後就返回的腳本不會留下背景控制器。

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-autobuydelay-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
int current = UO.AutoBuyDelay();
UO.Print("AutoBuyDelay: " + current);
```

```csharp
UO.AutoBuyDelay(70000);
UO.Print("Effective buy delay: " + UO.GetAutoBuyDelay());
```

<a name="uo-autobuydelay-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,AutoBuyDelay
,AutoBuyDelay 250
```

<a name="uo-autobuydelay-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyRules](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [UO.AutoBuyLists](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuylists)

---

<a name="uo-autobuyenabled"></a>
## UO.AutoBuyEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled)

<a name="uo-autobuyenabled-signatures"></a>
### C# 簽章

```csharp
bool UO.AutoBuyEnabled();
void UO.AutoBuyEnabled(bool value);
```

<a name="uo-autobuyenabled-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 自動購買.

<a name="uo-autobuyenabled-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `bool` | `true` 啟用此原則，`false` 停用。 |

沒有參數。 → getter.

<a name="uo-autobuyenabled-returns"></a>
### 傳回值

`bool` — 傳回目前值；讀取不會啟動操作。設定方法不傳回值。

預設值: `false`.

<a name="uo-autobuyenabled-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-autobuyenabled-behavior"></a>
### 實際行為

控制器處理伺服器實際傳來的商人報價，套用數量／價格限制並傳送購買／出售請求。讀取不會開啟交易。延遲在請求之後排定，不是 Wait，也不重排既有期限。 腳本自動化會在該執行完成或 Stop 時結束。請在所需操作期間保持執行有效；只設定規則後就返回的腳本不會留下背景控制器。

`BadNewbieGameplayContexts → BackNewbieAutomationManager.TryAutoBuy`.

<a name="uo-autobuyenabled-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
bool current = UO.AutoBuyEnabled();
UO.Print("AutoBuyEnabled: " + current);
```

```csharp
UO.AutoBuyRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10, MaxPrice = 4 } });
UO.AutoBuyEnabled(true);
UO.Print("Buy automation is active for this run.");
UO.Wait(5000);
```

<a name="uo-autobuyenabled-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,AutoBuyEnabled
,AutoBuyEnabled true
```

<a name="uo-autobuyenabled-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings) · [UO.AutoBuyDelay](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [UO.AutoBuyLists](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuylists)

---

<a name="uo-autobuylists"></a>
## UO.AutoBuyLists

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuylists)

<a name="uo-autobuylists-signatures"></a>
### C# 簽章

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.AutoBuyLists();
void UO.AutoBuyLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-autobuylists-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 購買規則清單.

<a name="uo-autobuylists-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# 使用具型別陣列：讀取傳回獨立副本，設定則取代整個陣列。僅修改傳回的物件不會改變自動化行為。聊天使用欄位名稱為 snake_case 的 JSON。 |

沒有參數。 → getter.

<a name="uo-autobuylists-returns"></a>
### 傳回值

`GameplayRuleList[]` — C# 使用具型別陣列：讀取傳回獨立副本，設定則取代整個陣列。僅修改傳回的物件不會改變自動化行為。聊天使用欄位名稱為 snake_case 的 JSON。

預設值: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-autobuylists-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-autobuylists-behavior"></a>
### 實際行為

控制器處理伺服器實際傳來的商人報價，套用數量／價格限制並傳送購買／出售請求。讀取不會開啟交易。延遲在請求之後排定，不是 Wait，也不重排既有期限。 腳本自動化會在該執行完成或 Stop 時結束。請在所需操作期間保持執行有效；只設定規則後就返回的腳本不會留下背景控制器。

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

所有已啟用清單（`Enabled=true`）的規則都會執行，不受 GUI 編輯器目前顯示哪個清單影響。`default` 清單會保留；失去目標的清單參照會恢復成停用清單。

<a name="uo-autobuylists-fields"></a>
### 元素欄位

| C# / JSON | 型別 | 含義 |
| --- | --- | --- |
| `Id` / `id` | `string` | 清單 ID；初始為 default。 |
| `Name` / `name` | `string` | 顯示標籤，不是名稱篩選條件。 |
| `Enabled` / `enabled` | `bool` | `true` 啟用此原則，`false` 停用。 |


<a name="uo-autobuylists-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
foreach (var list in UO.AutoBuyLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.AutoBuyLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.AutoBuyLists().Length);
```

<a name="uo-autobuylists-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,AutoBuyLists
,AutoBuyLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-autobuylists-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)

---

<a name="uo-autobuyrules"></a>
## UO.AutoBuyRules

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)

<a name="uo-autobuyrules-signatures"></a>
### C# 簽章

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.AutoBuyRules();
void UO.AutoBuyRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-autobuyrules-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 購買規則.

<a name="uo-autobuyrules-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# 使用具型別陣列：讀取傳回獨立副本，設定則取代整個陣列。僅修改傳回的物件不會改變自動化行為。聊天使用欄位名稱為 snake_case 的 JSON。 |

沒有參數。 → getter.

<a name="uo-autobuyrules-returns"></a>
### 傳回值

`GameplayItemRule[]` — C# 使用具型別陣列：讀取傳回獨立副本，設定則取代整個陣列。僅修改傳回的物件不會改變自動化行為。聊天使用欄位名稱為 snake_case 的 JSON。

預設值: `[]`.

<a name="uo-autobuyrules-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-autobuyrules-behavior"></a>
### 實際行為

控制器處理伺服器實際傳來的商人報價，套用數量／價格限制並傳送購買／出售請求。讀取不會開啟交易。延遲在請求之後排定，不是 Wait，也不重排既有期限。 腳本自動化會在該執行完成或 Stop 時結束。請在所需操作期間保持執行有效；只設定規則後就返回的腳本不會留下背景控制器。

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

所有已啟用清單（`Enabled=true`）的規則都會執行，不受 GUI 編輯器目前顯示哪個清單影響。`default` 清單會保留；失去目標的清單參照會恢復成停用清單。

<a name="uo-autobuyrules-fields"></a>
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


<a name="uo-autobuyrules-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.AutoBuyRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.AutoBuyRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10, MaxPrice = 4 }
});
UO.Print("Rules: " + UO.AutoBuyRules().Length);
```

<a name="uo-autobuyrules-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,AutoBuyRules
,AutoBuyRules '[{"list_id":"default","name":"Bandages","graphic":3617,"hue":0,"any_hue":true,"amount":10,"max_price":4,"match_name":"","enabled":true}]'
```

<a name="uo-autobuyrules-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyLists](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuylists)

---

<a name="uo-autolootbagserial"></a>
## UO.AutoLootBagSerial

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial)

<a name="uo-autolootbagserial-signatures"></a>
### C# 簽章

```csharp
uint UO.AutoLootBagSerial();
void UO.AutoLootBagSerial(uint value);
```

<a name="uo-autolootbagserial-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 戰利品目標背包.

<a name="uo-autolootbagserial-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `uint` | 已載入容器的 serial；`0` 代表目前背包。設定未知或不適用的背包不會使其變成可存取。 |

沒有參數。 → getter.

<a name="uo-autolootbagserial-returns"></a>
### 傳回值

`uint` — 傳回目前值；讀取不會啟動操作。設定方法不傳回值。

預設值: `0`.

<a name="uo-autolootbagserial-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-autolootbagserial-behavior"></a>
### 實際行為

獨立的工作階段控制器檢查已載入物品與已啟用規則。需要可存取的容器／屍體，或允許拾取地面物品，以及適用的背包。讀取不會載入隱藏內容，移動結果由伺服器確認。 腳本自動化會在該執行完成或 Stop 時結束。請在所需操作期間保持執行有效；只設定規則後就返回的腳本不會留下背景控制器。

`BackNewbieAutomationManager.ResolveLootBag → script pickup/drop request`.

<a name="uo-autolootbagserial-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
uint current = UO.AutoLootBagSerial();
UO.Print("AutoLootBagSerial: " + current);
```

```csharp
UO.AutoLootBagSerial(0u);
uint configuredBag = UO.AutoLootBagSerial();
UO.Print(configuredBag == 0 ? "Destination: current backpack" : "Bag: 0x" + configuredBag.ToString("X8"));
```

<a name="uo-autolootbagserial-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,AutoLootBagSerial
,AutoLootBagSerial 0u
```

<a name="uo-autolootbagserial-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings) · [UO.AutoLootEnabled](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)

---

<a name="uo-autolootdelay"></a>
## UO.AutoLootDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay)

<a name="uo-autolootdelay-signatures"></a>
### C# 簽章

```csharp
int UO.AutoLootDelay();
void UO.AutoLootDelay(int value);
```

<a name="uo-autolootdelay-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 拾取延遲.

<a name="uo-autolootdelay-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `int` | 拾取延遲. 毫秒. 數值會限制在 0…10000。 |

沒有參數。 → getter.

<a name="uo-autolootdelay-returns"></a>
### 傳回值

`int` — 傳回目前值；讀取不會啟動操作。設定方法不傳回值。

預設值: `600`.

<a name="uo-autolootdelay-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-autolootdelay-behavior"></a>
### 實際行為

獨立的工作階段控制器檢查已載入物品與已啟用規則。需要可存取的容器／屍體，或允許拾取地面物品，以及適用的背包。讀取不會載入隱藏內容，移動結果由伺服器確認。 腳本自動化會在該執行完成或 Stop 時結束。請在所需操作期間保持執行有效；只設定規則後就返回的腳本不會留下背景控制器。

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-autolootdelay-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
int current = UO.AutoLootDelay();
UO.Print("AutoLootDelay: " + current);
```

```csharp
UO.AutoLootDelay(750);
UO.Print("Applied: " + UO.AutoLootDelay());
```

<a name="uo-autolootdelay-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,AutoLootDelay
,AutoLootDelay 750
```

<a name="uo-autolootdelay-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings) · [UO.AutoLootEnabled](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootRules](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [UO.AutoLootLists](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootlists)

---

<a name="uo-autolootenabled"></a>
## UO.AutoLootEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled)

<a name="uo-autolootenabled-signatures"></a>
### C# 簽章

```csharp
bool UO.AutoLootEnabled();
void UO.AutoLootEnabled(bool value);
```

<a name="uo-autolootenabled-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 自動拾取戰利品.

<a name="uo-autolootenabled-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `bool` | `true` 啟用此原則，`false` 停用。 |

沒有參數。 → getter.

<a name="uo-autolootenabled-returns"></a>
### 傳回值

`bool` — 傳回目前值；讀取不會啟動操作。設定方法不傳回值。

預設值: `false`.

<a name="uo-autolootenabled-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-autolootenabled-behavior"></a>
### 實際行為

獨立的工作階段控制器檢查已載入物品與已啟用規則。需要可存取的容器／屍體，或允許拾取地面物品，以及適用的背包。讀取不會載入隱藏內容，移動結果由伺服器確認。 腳本自動化會在該執行完成或 Stop 時結束。請在所需操作期間保持執行有效；只設定規則後就返回的腳本不會留下背景控制器。

`BadNewbieGameplayContexts → BackNewbieAutomationManager.Update`.

<a name="uo-autolootenabled-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
bool current = UO.AutoLootEnabled();
UO.Print("AutoLootEnabled: " + current);
```

```csharp
UO.AutoLootRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Gold", Graphic = 0x0EED, AnyHue = true, Amount = 0 } });
UO.AutoLootEnabled(true);
UO.Print("Loot automation is active for this run.");
UO.Wait(5000);
```

<a name="uo-autolootenabled-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,AutoLootEnabled
,AutoLootEnabled true
```

<a name="uo-autolootenabled-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings) · [UO.AutoLootDelay](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [UO.AutoLootLists](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootlists)

---

<a name="uo-autolootfromground"></a>
## UO.AutoLootFromGround

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground)

<a name="uo-autolootfromground-signatures"></a>
### C# 簽章

```csharp
bool UO.AutoLootFromGround();
void UO.AutoLootFromGround(bool value);
```

<a name="uo-autolootfromground-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 拾取地面物品.

<a name="uo-autolootfromground-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `bool` | `true` 啟用此原則，`false` 停用。 |

沒有參數。 → getter.

<a name="uo-autolootfromground-returns"></a>
### 傳回值

`bool` — 傳回目前值；讀取不會啟動操作。設定方法不傳回值。

預設值: `false`.

<a name="uo-autolootfromground-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-autolootfromground-behavior"></a>
### 實際行為

獨立的工作階段控制器檢查已載入物品與已啟用規則。需要可存取的容器／屍體，或允許拾取地面物品，以及適用的背包。讀取不會載入隱藏內容，移動結果由伺服器確認。 腳本自動化會在該執行完成或 Stop 時結束。請在所需操作期間保持執行有效；只設定規則後就返回的腳本不會留下背景控制器。

`BackNewbieAutomationManager.IsLootSourceAllowed`.

<a name="uo-autolootfromground-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
bool current = UO.AutoLootFromGround();
UO.Print("AutoLootFromGround: " + current);
```

```csharp
UO.AutoLootFromGround(true);
UO.AutoLootRange(2);
UO.Print("Ground sources: " + UO.AutoLootFromGround());
```

<a name="uo-autolootfromground-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,AutoLootFromGround
,AutoLootFromGround true
```

<a name="uo-autolootfromground-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings) · [UO.AutoLootEnabled](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)

---

<a name="uo-autolootlists"></a>
## UO.AutoLootLists

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootlists)

<a name="uo-autolootlists-signatures"></a>
### C# 簽章

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.AutoLootLists();
void UO.AutoLootLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-autolootlists-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 戰利品規則清單.

<a name="uo-autolootlists-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# 使用具型別陣列：讀取傳回獨立副本，設定則取代整個陣列。僅修改傳回的物件不會改變自動化行為。聊天使用欄位名稱為 snake_case 的 JSON。 |

沒有參數。 → getter.

<a name="uo-autolootlists-returns"></a>
### 傳回值

`GameplayRuleList[]` — C# 使用具型別陣列：讀取傳回獨立副本，設定則取代整個陣列。僅修改傳回的物件不會改變自動化行為。聊天使用欄位名稱為 snake_case 的 JSON。

預設值: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-autolootlists-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-autolootlists-behavior"></a>
### 實際行為

獨立的工作階段控制器檢查已載入物品與已啟用規則。需要可存取的容器／屍體，或允許拾取地面物品，以及適用的背包。讀取不會載入隱藏內容，移動結果由伺服器確認。 腳本自動化會在該執行完成或 Stop 時結束。請在所需操作期間保持執行有效；只設定規則後就返回的腳本不會留下背景控制器。

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

所有已啟用清單（`Enabled=true`）的規則都會執行，不受 GUI 編輯器目前顯示哪個清單影響。`default` 清單會保留；失去目標的清單參照會恢復成停用清單。

<a name="uo-autolootlists-fields"></a>
### 元素欄位

| C# / JSON | 型別 | 含義 |
| --- | --- | --- |
| `Id` / `id` | `string` | 清單 ID；初始為 default。 |
| `Name` / `name` | `string` | 顯示標籤，不是名稱篩選條件。 |
| `Enabled` / `enabled` | `bool` | `true` 啟用此原則，`false` 停用。 |


<a name="uo-autolootlists-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
foreach (var list in UO.AutoLootLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.AutoLootLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.AutoLootLists().Length);
```

<a name="uo-autolootlists-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,AutoLootLists
,AutoLootLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-autolootlists-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings) · [UO.AutoLootEnabled](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)

---

<a name="uo-autolootrange"></a>
## UO.AutoLootRange

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootrange)

<a name="uo-autolootrange-signatures"></a>
### C# 簽章

```csharp
int UO.AutoLootRange();
void UO.AutoLootRange(int value);
```

<a name="uo-autolootrange-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 拾取半徑.

<a name="uo-autolootrange-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `int` | 拾取半徑. 世界格數. 數值會限制在 0…30。 |

沒有參數。 → getter.

<a name="uo-autolootrange-returns"></a>
### 傳回值

`int` — 傳回目前值；讀取不會啟動操作。設定方法不傳回值。

預設值: `2`.

<a name="uo-autolootrange-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-autolootrange-behavior"></a>
### 實際行為

獨立的工作階段控制器檢查已載入物品與已啟用規則。需要可存取的容器／屍體，或允許拾取地面物品，以及適用的背包。讀取不會載入隱藏內容，移動結果由伺服器確認。 腳本自動化會在該執行完成或 Stop 時結束。請在所需操作期間保持執行有效；只設定規則後就返回的腳本不會留下背景控制器。

`BackNewbieAutomationManager.IsLootSourceAllowed`.

<a name="uo-autolootrange-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
int current = UO.AutoLootRange();
UO.Print("AutoLootRange: " + current);
```

```csharp
UO.AutoLootRange(3);
UO.Print("Applied: " + UO.AutoLootRange());
```

<a name="uo-autolootrange-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,AutoLootRange
,AutoLootRange 3
```

<a name="uo-autolootrange-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings) · [UO.AutoLootEnabled](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)

---

<a name="uo-autolootrules"></a>
## UO.AutoLootRules

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)

<a name="uo-autolootrules-signatures"></a>
### C# 簽章

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.AutoLootRules();
void UO.AutoLootRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-autolootrules-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 戰利品規則.

<a name="uo-autolootrules-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# 使用具型別陣列：讀取傳回獨立副本，設定則取代整個陣列。僅修改傳回的物件不會改變自動化行為。聊天使用欄位名稱為 snake_case 的 JSON。 |

沒有參數。 → getter.

<a name="uo-autolootrules-returns"></a>
### 傳回值

`GameplayItemRule[]` — C# 使用具型別陣列：讀取傳回獨立副本，設定則取代整個陣列。僅修改傳回的物件不會改變自動化行為。聊天使用欄位名稱為 snake_case 的 JSON。

預設值: `[]`.

<a name="uo-autolootrules-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-autolootrules-behavior"></a>
### 實際行為

獨立的工作階段控制器檢查已載入物品與已啟用規則。需要可存取的容器／屍體，或允許拾取地面物品，以及適用的背包。讀取不會載入隱藏內容，移動結果由伺服器確認。 腳本自動化會在該執行完成或 Stop 時結束。請在所需操作期間保持執行有效；只設定規則後就返回的腳本不會留下背景控制器。

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

所有已啟用清單（`Enabled=true`）的規則都會執行，不受 GUI 編輯器目前顯示哪個清單影響。`default` 清單會保留；失去目標的清單參照會恢復成停用清單。

<a name="uo-autolootrules-fields"></a>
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


<a name="uo-autolootrules-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.AutoLootRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.AutoLootRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Gold", Graphic = 0x0EED, AnyHue = true, Amount = 0 }
});
UO.Print("Rules: " + UO.AutoLootRules().Length);
```

<a name="uo-autolootrules-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,AutoLootRules
,AutoLootRules '[{"list_id":"default","name":"Gold","graphic":3821,"hue":0,"any_hue":true,"amount":0,"max_price":0,"match_name":"","enabled":true}]'
```

<a name="uo-autolootrules-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings) · [UO.AutoLootEnabled](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootLists](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootlists)

---

<a name="uo-autoselldelay"></a>
## UO.AutoSellDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay)

<a name="uo-autoselldelay-signatures"></a>
### C# 簽章

```csharp
int UO.AutoSellDelay();
void UO.AutoSellDelay(int value);
```

<a name="uo-autoselldelay-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 自動出售延遲.

<a name="uo-autoselldelay-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `int` | 自動出售延遲. 毫秒. 數值會限制在 0…65535。 |

沒有參數。 → getter.

<a name="uo-autoselldelay-returns"></a>
### 傳回值

`int` — 傳回目前值；讀取不會啟動操作。設定方法不傳回值。

預設值: `3`.

<a name="uo-autoselldelay-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-autoselldelay-behavior"></a>
### 實際行為

控制器處理伺服器實際傳來的商人報價，套用數量／價格限制並傳送購買／出售請求。讀取不會開啟交易。延遲在請求之後排定，不是 Wait，也不重排既有期限。 腳本自動化會在該執行完成或 Stop 時結束。請在所需操作期間保持執行有效；只設定規則後就返回的腳本不會留下背景控制器。

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-autoselldelay-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
int current = UO.AutoSellDelay();
UO.Print("AutoSellDelay: " + current);
```

```csharp
UO.AutoSellDelay(0);
UO.Print("No additional sell delay: " + UO.GetAutoSellDelay());
```

<a name="uo-autoselldelay-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,AutoSellDelay
,AutoSellDelay 250
```

<a name="uo-autoselldelay-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)

---

<a name="uo-autosellenabled"></a>
## UO.AutoSellEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled)

<a name="uo-autosellenabled-signatures"></a>
### C# 簽章

```csharp
bool UO.AutoSellEnabled();
void UO.AutoSellEnabled(bool value);
```

<a name="uo-autosellenabled-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 自動出售.

<a name="uo-autosellenabled-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `bool` | `true` 啟用此原則，`false` 停用。 |

沒有參數。 → getter.

<a name="uo-autosellenabled-returns"></a>
### 傳回值

`bool` — 傳回目前值；讀取不會啟動操作。設定方法不傳回值。

預設值: `false`.

<a name="uo-autosellenabled-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-autosellenabled-behavior"></a>
### 實際行為

控制器處理伺服器實際傳來的商人報價，套用數量／價格限制並傳送購買／出售請求。讀取不會開啟交易。延遲在請求之後排定，不是 Wait，也不重排既有期限。 腳本自動化會在該執行完成或 Stop 時結束。請在所需操作期間保持執行有效；只設定規則後就返回的腳本不會留下背景控制器。

`BadNewbieGameplayContexts → BackNewbieAutomationManager.TryAutoSell`.

<a name="uo-autosellenabled-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
bool current = UO.AutoSellEnabled();
UO.Print("AutoSellEnabled: " + current);
```

```csharp
UO.AutoSellRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10 } });
UO.AutoSellEnabled(true);
UO.Print("Sell automation is active for this run.");
UO.Wait(5000);
```

<a name="uo-autosellenabled-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,AutoSellEnabled
,AutoSellEnabled true
```

<a name="uo-autosellenabled-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)

---

<a name="uo-autoselllists"></a>
## UO.AutoSellLists

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autoselllists)

<a name="uo-autoselllists-signatures"></a>
### C# 簽章

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.AutoSellLists();
void UO.AutoSellLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-autoselllists-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 出售規則清單.

<a name="uo-autoselllists-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# 使用具型別陣列：讀取傳回獨立副本，設定則取代整個陣列。僅修改傳回的物件不會改變自動化行為。聊天使用欄位名稱為 snake_case 的 JSON。 |

沒有參數。 → getter.

<a name="uo-autoselllists-returns"></a>
### 傳回值

`GameplayRuleList[]` — C# 使用具型別陣列：讀取傳回獨立副本，設定則取代整個陣列。僅修改傳回的物件不會改變自動化行為。聊天使用欄位名稱為 snake_case 的 JSON。

預設值: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-autoselllists-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-autoselllists-behavior"></a>
### 實際行為

控制器處理伺服器實際傳來的商人報價，套用數量／價格限制並傳送購買／出售請求。讀取不會開啟交易。延遲在請求之後排定，不是 Wait，也不重排既有期限。 腳本自動化會在該執行完成或 Stop 時結束。請在所需操作期間保持執行有效；只設定規則後就返回的腳本不會留下背景控制器。

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

所有已啟用清單（`Enabled=true`）的規則都會執行，不受 GUI 編輯器目前顯示哪個清單影響。`default` 清單會保留；失去目標的清單參照會恢復成停用清單。

<a name="uo-autoselllists-fields"></a>
### 元素欄位

| C# / JSON | 型別 | 含義 |
| --- | --- | --- |
| `Id` / `id` | `string` | 清單 ID；初始為 default。 |
| `Name` / `name` | `string` | 顯示標籤，不是名稱篩選條件。 |
| `Enabled` / `enabled` | `bool` | `true` 啟用此原則，`false` 停用。 |


<a name="uo-autoselllists-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
foreach (var list in UO.AutoSellLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.AutoSellLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.AutoSellLists().Length);
```

<a name="uo-autoselllists-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,AutoSellLists
,AutoSellLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-autoselllists-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)

---

<a name="uo-autosellrules"></a>
## UO.AutoSellRules

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autosellrules)

<a name="uo-autosellrules-signatures"></a>
### C# 簽章

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.AutoSellRules();
void UO.AutoSellRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-autosellrules-purpose"></a>
### 用途

無參數時讀取；一個參數時修改 — 出售規則.

<a name="uo-autosellrules-parameters"></a>
### 參數

| 參數 | 型別 | 含義 |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# 使用具型別陣列：讀取傳回獨立副本，設定則取代整個陣列。僅修改傳回的物件不會改變自動化行為。聊天使用欄位名稱為 snake_case 的 JSON。 |

沒有參數。 → getter.

<a name="uo-autosellrules-returns"></a>
### 傳回值

`GameplayItemRule[]` — C# 使用具型別陣列：讀取傳回獨立副本，設定則取代整個陣列。僅修改傳回的物件不會改變自動化行為。聊天使用欄位名稱為 snake_case 的 JSON。

預設值: `[]`.

<a name="uo-autosellrules-ownership"></a>
### 作用範圍

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

<a name="uo-autosellrules-behavior"></a>
### 實際行為

控制器處理伺服器實際傳來的商人報價，套用數量／價格限制並傳送購買／出售請求。讀取不會開啟交易。延遲在請求之後排定，不是 Wait，也不重排既有期限。 腳本自動化會在該執行完成或 Stop 時結束。請在所需操作期間保持執行有效；只設定規則後就返回的腳本不會留下背景控制器。

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

所有已啟用清單（`Enabled=true`）的規則都會執行，不受 GUI 編輯器目前顯示哪個清單影響。`default` 清單會保留；失去目標的清單參照會恢復成停用清單。

<a name="uo-autosellrules-fields"></a>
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


<a name="uo-autosellrules-examples"></a>
### 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.AutoSellRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.AutoSellRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10 }
});
UO.Print("Rules: " + UO.AutoSellRules().Length);
```

<a name="uo-autosellrules-chat"></a>
### 透過聊天

使用目前的聊天前綴，初始值為 `,`。參數以空格分隔。讀取會輸出目前值，設定不輸出結果。Bool 接受 `true`／`false` 或 `1`／`0`。含空格的字串及完整 JSON 參數必須加引號。C# 與聊天使用同一個原生指令登錄。

```text
,AutoSellRules
,AutoSellRules '[{"list_id":"default","name":"Bandages","graphic":3617,"hue":0,"any_hue":true,"amount":10,"max_price":0,"match_name":"","enabled":true}]'
```

<a name="uo-autosellrules-related"></a>
### 相關指令

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)
