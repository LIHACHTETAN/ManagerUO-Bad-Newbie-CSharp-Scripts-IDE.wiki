# 購買與出售：規則擁有者與商人報價

[Українська](Shop-Lists) · [English](EN-Shop-Lists) · [Русский](RU-Shop-Lists) · [Deutsch](DE-Shop-Lists) · [Français](FR-Shop-Lists) · [Italiano](IT-Shop-Lists) · [Español](ES-Shop-Lists) · [繁體中文](ZH-TW-Shop-Lists) · [日本語](JA-Shop-Lists) · [한국어](KO-Shop-Lists)

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

所有已啟用清單（`Enabled=true`）的規則都會執行，不受 GUI 編輯器目前顯示哪個清單影響。`default` 清單會保留；失去目標的清單參照會恢復成停用清單。

控制器處理伺服器實際傳來的商人報價，套用數量／價格限制並傳送購買／出售請求。讀取不會開啟交易。延遲在請求之後排定，不是 Wait，也不重排既有期限。 腳本自動化會在該執行完成或 Stop 時結束。請在所需操作期間保持執行有效；只設定規則後就返回的腳本不會留下背景控制器。

腳本自動化僅在此執行仍有效時運作；完成或 Stop 會移除其控制器。範例的 5000 是等待毫秒數，請在此期間手動開啟所需 NPC 的報價。設定規則不會開啟交易，也不代表交易成功。

建立、更新或移除此執行之 default 清單的規則。新規則會啟用，但不會自動啟用已停用的清單。圖形設定檔不會改變。

-1 或65535表示任何顏色；0表示未染色。精確顏色請用0…65534。

每次報價的正數單位上限，最多65535。0或負值會刪除規則，與具型別 DTO 的 Amount=0不同。這不是背包目標存量。

清除此擁有者的購買／出售規則並停用兩項自動化。清單定義及戰利品規則保留，已傳送的伺服器請求不會撤銷。

預設值: Buy/Sell `color=-1`, `quantity=1`; Buy `maxPrice=0`, `name=""`.

C# 使用具型別陣列：讀取傳回獨立副本，設定則取代整個陣列。僅修改傳回的物件不會改變自動化行為。聊天使用欄位名稱為 snake_case 的 JSON。

另請參閱[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)。

## 獨立範例

執行前請將範例 serial 或名稱替換成自己的值。每個區塊都是完整且獨立的 `.csx`，沒有隱藏包裝。

### 購買規則

```csharp
UO.BackNewbieAutoBuyRules(Array.Empty<global::ClassicUO.CSharp.GameplayItemRule>());
UO.BackNewbieAutoBuyLists(new[] { new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true } });
UO.Buy(0x0E21, -1, 10, 4, "");
UO.Wait(5000);
```

### 出售規則

```csharp
UO.BackNewbieAutoSellRules(Array.Empty<global::ClassicUO.CSharp.GameplayItemRule>());
UO.BackNewbieAutoSellLists(new[] { new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true } });
UO.Sell(0x0F51, -1, 3);
UO.Wait(5000);
```

### UO.GetShopList

```csharp
foreach (string row in UO.GetShopList())
    UO.Print(row);
```

[UO.AutoBuy](ZH-TW-UO-Topic-shops-vendors#uoautobuy) · [UO.AutoBuyEx](ZH-TW-UO-Topic-shops-vendors#uoautobuyex) · [UO.AutoSell](ZH-TW-UO-Topic-shops-vendors#uoautosell) · [UO.Buy](ZH-TW-UO-Topic-shops-vendors#uobuy) · [UO.Sell](ZH-TW-UO-Topic-shops-vendors#uosell) · [UO.ClearShopList](ZH-TW-UO-Topic-shops-vendors#uoclearshoplist) · [UO.GetShopList](ZH-TW-UO-Topic-shops-vendors#uogetshoplist) · [UO.SendShopReply](ZH-TW-UO-Topic-shops-vendors#uosendshopreply)
