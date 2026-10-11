[Українська](Runtime-API-35-Trade-and-Vendors) · [Русский](RU-Runtime-API-35-Trade-and-Vendors) · [English](EN-Runtime-API-35-Trade-and-Vendors) · [Deutsch](DE-Runtime-API-35-Trade-and-Vendors) · [Français](FR-Runtime-API-35-Trade-and-Vendors) · [Italiano](IT-Runtime-API-35-Trade-and-Vendors) · [Español](ES-Runtime-API-35-Trade-and-Vendors) · [繁體中文](ZH-TW-Runtime-API-35-Trade-and-Vendors) · [日本語](JA-Runtime-API-35-Trade-and-Vendors) · [한국어](KO-Runtime-API-35-Trade-and-Vendors)

# ランタイム API - 貿易とベンダー

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-canceltrade"></a>
### [UO.CancelTrade](JA-UO-Topic-trade#uo-canceltrade)

[トレード](JA-UO-Topic-trade)

アクティブな取引所のリストからインデックス TradeNum を持つ取引所ウィンドウをキャンセルします。

<a id="api-uo-clearshoplist"></a>
### [UO.ClearShopList](JA-UO-Topic-shops-vendors#uo-clearshoplist)

[ショップ＆ベンダー](JA-UO-Topic-shops-vendors)

ベンダーの製品リストの保存内容をクリアします。

<a id="api-uo-confirmtrade"></a>
### [UO.ConfirmTrade](JA-UO-Topic-trade#uo-confirmtrade)

[トレード](JA-UO-Topic-trade)

アクティブな取引所のリストでインデックス TradeNum を持つ取引所の確認チェックボックスをオンにして、取引所を確認します。

<a id="api-uo-getshoplist"></a>
### [UO.GetShopList](JA-UO-Topic-shops-vendors#uo-getshoplist)

[ショップ＆ベンダー](JA-UO-Topic-shops-vendors)

ベンダーの最新の製品リストの内容を文字列の配列として返します。

<a id="api-uo-gettradecontainer"></a>
### [UO.GetTradeContainer](JA-UO-Topic-trade#uo-gettradecontainer)

[トレード](JA-UO-Topic-trade)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-gettradeopponent"></a>
### [UO.GetTradeOpponent](JA-UO-Topic-trade#uo-gettradeopponent)

[トレード](JA-UO-Topic-trade)

指定された安全な交換ウィンドウ内の相手のシリアル番号 (ID) を返します。

<a id="api-uo-gettradeopponentname"></a>
### [UO.GetTradeOpponentName](JA-UO-Topic-trade#uo-gettradeopponentname)

[トレード](JA-UO-Topic-trade)

指定された安全な交換ウィンドウ内の対戦相手の名前を返します。

<a id="api-uo-istrade"></a>
### [UO.IsTrade](JA-UO-Topic-trade#uo-istrade)

[トレード](JA-UO-Topic-trade)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-sendshopreply"></a>
### [UO.SendShopReply](JA-UO-Topic-shops-vendors#uo-sendshopreply)

[ショップ＆ベンダー](JA-UO-Topic-shops-vendors)

応答文字列を最後に開いたストア ウィンドウに渡します。ストアウィンドウがない場合は、エラーが報告されます。文字列は現在のウィンドウのコントラクト SendYokoShopReply と一致する必要があります。これは普通のNPC レプリカではありません。

<a id="api-uo-shop"></a>
### [UO.Shop](JA-UO-Topic-shops-vendors#uo-shop)

[ショップ＆ベンダー](JA-UO-Topic-shops-vendors)

売買リスト編集メニューを開きます。

<a id="api-uo-tradecheck"></a>
### [UO.TradeCheck](JA-UO-Topic-trade#uo-tradecheck)

[トレード](JA-UO-Topic-trade)

安全な取引ウィンドウにおける参加者の「チェック」(受け入れ) 状態を返します。

<a id="api-uo-tradecontainer"></a>
### [UO.TradeContainer](JA-UO-Topic-trade#uo-tradecontainer)

[トレード](JA-UO-Topic-trade)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-tradecount"></a>
### [UO.TradeCount](JA-UO-Topic-trade#uo-tradecount)

[トレード](JA-UO-Topic-trade)

アクティブな安全な取引ウィンドウの数を返します。

<a id="api-uo-tradename"></a>
### [UO.TradeName](JA-UO-Topic-trade#uo-tradename)

[トレード](JA-UO-Topic-trade)

0 からのウィンドウ インデックスでアクティブな交換ウィンドウから相手の名前を返します。これはクライアント ウィンドウ データであり、ワールド内のキャラクターを検索するものではありません。

<a id="api-uo-tradeopponent"></a>
### [UO.TradeOpponent](JA-UO-Topic-trade#uo-tradeopponent)

[トレード](JA-UO-Topic-trade)

アクティブな交換ウィンドウの反対側の serial を 16 進文字列として返します。引数は、0 からのアクティブ ウィンドウのインデックスです。

<a id="api-uo-vendormenu"></a>
### [UO.VendorMenu](JA-UO-Topic-shops-vendors#uo-vendormenu)

[ショップ＆ベンダー](JA-UO-Topic-shops-vendors)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.
