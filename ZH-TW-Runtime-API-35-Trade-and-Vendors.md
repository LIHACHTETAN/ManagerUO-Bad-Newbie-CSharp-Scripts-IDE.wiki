[Українська](Runtime-API-35-Trade-and-Vendors) · [Русский](RU-Runtime-API-35-Trade-and-Vendors) · [English](EN-Runtime-API-35-Trade-and-Vendors) · [Deutsch](DE-Runtime-API-35-Trade-and-Vendors) · [Français](FR-Runtime-API-35-Trade-and-Vendors) · [Italiano](IT-Runtime-API-35-Trade-and-Vendors) · [Español](ES-Runtime-API-35-Trade-and-Vendors) · [繁體中文](ZH-TW-Runtime-API-35-Trade-and-Vendors) · [日本語](JA-Runtime-API-35-Trade-and-Vendors) · [한국어](KO-Runtime-API-35-Trade-and-Vendors)

# 運行時 API — 交易和賣家

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

每個團隊打開一張帶有C#簽名、參數和幾個獨立範例的卡片。

<a id="api-uo-canceltrade"></a>
### [UO.CancelTrade](ZH-TW-API-UO-CancelTrade)

[交易](ZH-TW-UO-Topic-trade)

從活躍交易所清單取消索引為TradeNum的交易視窗。

<a id="api-uo-clearshoplist"></a>
### [UO.ClearShopList](ZH-TW-API-UO-ClearShopList)

[商店和供應商](ZH-TW-UO-Topic-shops-vendors)

清除供應商產品清單的保存內容。

<a id="api-uo-confirmtrade"></a>
### [UO.ConfirmTrade](ZH-TW-API-UO-ConfirmTrade)

[交易](ZH-TW-UO-Topic-trade)

透過選取活動交易所清單中索引為TradeNum的交易所的確認複選框來確認交易所。

<a id="api-uo-getshoplist"></a>
### [UO.GetShopList](ZH-TW-API-UO-GetShopList)

[商店和供應商](ZH-TW-UO-Topic-shops-vendors)

以字串陣列形式傳回供應商最新產品清單的內容。

<a id="api-uo-gettradecontainer"></a>
### [UO.GetTradeContainer](ZH-TW-API-UO-GetTradeContainer)

[交易](ZH-TW-UO-Topic-trade)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-gettradeopponent"></a>
### [UO.GetTradeOpponent](ZH-TW-API-UO-GetTradeOpponent)

[交易](ZH-TW-UO-Topic-trade)

傳回指定安全交換視窗內對手的序號（ID）。

<a id="api-uo-gettradeopponentname"></a>
### [UO.GetTradeOpponentName](ZH-TW-API-UO-GetTradeOpponentName)

[交易](ZH-TW-UO-Topic-trade)

傳回指定安全交換視窗中對手的名稱。

<a id="api-uo-istrade"></a>
### [UO.IsTrade](ZH-TW-API-UO-IsTrade)

[交易](ZH-TW-UO-Topic-trade)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-sendshopreply"></a>
### [UO.SendShopReply](ZH-TW-API-UO-SendShopReply)

[商店和供應商](ZH-TW-UO-Topic-shops-vendors)

將回應字串傳遞到最後開啟的商店視窗。如果沒有商店窗口，則報告錯誤。該字串必須與目前視窗的合約SendYokoShopReply相符；這不是普通的NPC複製品。

<a id="api-uo-shop"></a>
### [UO.Shop](ZH-TW-API-UO-Shop)

[商店和供應商](ZH-TW-UO-Topic-shops-vendors)

開啟買賣清單編輯器選單。

<a id="api-uo-tradecheck"></a>
### [UO.TradeCheck](ZH-TW-API-UO-TradeCheck)

[交易](ZH-TW-UO-Topic-trade)

傳回安全交易視窗中參與者的「檢查」（接受）狀態。

<a id="api-uo-tradecontainer"></a>
### [UO.TradeContainer](ZH-TW-API-UO-TradeContainer)

[交易](ZH-TW-UO-Topic-trade)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-tradecount"></a>
### [UO.TradeCount](ZH-TW-API-UO-TradeCount)

[交易](ZH-TW-UO-Topic-trade)

傳回活動安全交易視窗的數量。

<a id="api-uo-tradename"></a>
### [UO.TradeName](ZH-TW-API-UO-TradeName)

[交易](ZH-TW-UO-Topic-trade)

從0的視窗索引處返回活動交換視窗中對方的名稱。這是客戶端視窗數據，而不是在世界中搜尋角色。

<a id="api-uo-tradeopponent"></a>
### [UO.TradeOpponent](ZH-TW-API-UO-TradeOpponent)

[交易](ZH-TW-UO-Topic-trade)

以十六進位字串形式傳回活動交換視窗另一側的serial。參數是來自0的活動視窗的索引。

<a id="api-uo-vendormenu"></a>
### [UO.VendorMenu](ZH-TW-API-UO-VendorMenu)

[商店和供應商](ZH-TW-UO-Topic-shops-vendors)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.
