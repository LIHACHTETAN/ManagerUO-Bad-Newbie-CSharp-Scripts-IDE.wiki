[Українська](Runtime-API-35-Trade-and-Vendors) · [Русский](RU-Runtime-API-35-Trade-and-Vendors) · [English](EN-Runtime-API-35-Trade-and-Vendors) · [Deutsch](DE-Runtime-API-35-Trade-and-Vendors) · [Français](FR-Runtime-API-35-Trade-and-Vendors) · [Italiano](IT-Runtime-API-35-Trade-and-Vendors) · [Español](ES-Runtime-API-35-Trade-and-Vendors) · [繁體中文](ZH-TW-Runtime-API-35-Trade-and-Vendors) · [日本語](JA-Runtime-API-35-Trade-and-Vendors) · [한국어](KO-Runtime-API-35-Trade-and-Vendors)

# 런타임 API - 거래 및 공급업체

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

각 팀은 C# 서명, 매개변수 및 몇 가지 독립적인 예시가 포함된 카드를 엽니다.

<a id="api-uo-canceltrade"></a>
### [UO.CancelTrade](KO-UO-Topic-trade#uo-canceltrade)

[거래](KO-UO-Topic-trade)

활성화된 거래소 목록에서 TradeNum 인덱스가 있는 거래소 창을 취소합니다.

<a id="api-uo-clearshoplist"></a>
### [UO.ClearShopList](KO-UO-Topic-shops-vendors#uo-clearshoplist)

[상점 및 상인](KO-UO-Topic-shops-vendors)

판매자의 제품 목록에 저장된 내용을 지웁니다.

<a id="api-uo-confirmtrade"></a>
### [UO.ConfirmTrade](KO-UO-Topic-trade#uo-confirmtrade)

[거래](KO-UO-Topic-trade)

활성화된 거래소 목록에서 TradeNum 지수가 있는 거래소에 대한 확인 체크박스를 체크하여 거래소를 확정합니다.

<a id="api-uo-getshoplist"></a>
### [UO.GetShopList](KO-UO-Topic-shops-vendors#uo-getshoplist)

[상점 및 상인](KO-UO-Topic-shops-vendors)

공급업체의 최신 제품 목록 내용을 문자열 배열로 반환합니다.

<a id="api-uo-gettradecontainer"></a>
### [UO.GetTradeContainer](KO-UO-Topic-trade#uo-gettradecontainer)

[거래](KO-UO-Topic-trade)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-gettradeopponent"></a>
### [UO.GetTradeOpponent](KO-UO-Topic-trade#uo-gettradeopponent)

[거래](KO-UO-Topic-trade)

지정된 보안교환창에서 상대방의 일련번호(ID)를 반환합니다.

<a id="api-uo-gettradeopponentname"></a>
### [UO.GetTradeOpponentName](KO-UO-Topic-trade#uo-gettradeopponentname)

[거래](KO-UO-Topic-trade)

지정된 보안 교환 창에 있는 상대의 이름을 반환합니다.

<a id="api-uo-istrade"></a>
### [UO.IsTrade](KO-UO-Topic-trade#uo-istrade)

[거래](KO-UO-Topic-trade)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-sendshopreply"></a>
### [UO.SendShopReply](KO-UO-Topic-shops-vendors#uo-sendshopreply)

[상점 및 상인](KO-UO-Topic-shops-vendors)

마지막으로 열린 저장소 창에 응답 문자열을 전달합니다. 상점창이 없으면 오류를 보고합니다. 문자열은 현재 창의 계약 SendYokoShopReply와 일치해야 합니다. 이것은 평범한 NPC 복제품이 아닙니다.

<a id="api-uo-shop"></a>
### [UO.Shop](KO-UO-Topic-shops-vendors#uo-shop)

[상점 및 상인](KO-UO-Topic-shops-vendors)

구매 및 판매 목록 편집기 메뉴를 엽니다.

<a id="api-uo-tradecheck"></a>
### [UO.TradeCheck](KO-UO-Topic-trade#uo-tradecheck)

[거래](KO-UO-Topic-trade)

안전거래 창에서 참가자의 "확인"(수락) 상태를 반환합니다.

<a id="api-uo-tradecontainer"></a>
### [UO.TradeContainer](KO-UO-Topic-trade#uo-tradecontainer)

[거래](KO-UO-Topic-trade)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-tradecount"></a>
### [UO.TradeCount](KO-UO-Topic-trade#uo-tradecount)

[거래](KO-UO-Topic-trade)

활성 안전 거래 창 수를 반환합니다.

<a id="api-uo-tradename"></a>
### [UO.TradeName](KO-UO-Topic-trade#uo-tradename)

[거래](KO-UO-Topic-trade)

0의 창 인덱스에서 활성화된 교환 창의 상대방 이름을 반환합니다. 월드 내 캐릭터 검색이 아닌 클라이언트 창 데이터입니다.

<a id="api-uo-tradeopponent"></a>
### [UO.TradeOpponent](KO-UO-Topic-trade#uo-tradeopponent)

[거래](KO-UO-Topic-trade)

활성화된 교환 창 반대편의 serial를 16진수 문자열로 반환합니다. 인수는 0의 활성 창 인덱스입니다.

<a id="api-uo-vendormenu"></a>
### [UO.VendorMenu](KO-UO-Topic-shops-vendors#uo-vendormenu)

[상점 및 상인](KO-UO-Topic-shops-vendors)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.
