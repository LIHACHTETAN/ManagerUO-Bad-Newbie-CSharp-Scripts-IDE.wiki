[Українська](Runtime-API-35-Trade-and-Vendors) · [Русский](RU-Runtime-API-35-Trade-and-Vendors) · [English](EN-Runtime-API-35-Trade-and-Vendors) · [Deutsch](DE-Runtime-API-35-Trade-and-Vendors) · [Français](FR-Runtime-API-35-Trade-and-Vendors) · [Italiano](IT-Runtime-API-35-Trade-and-Vendors) · [Español](ES-Runtime-API-35-Trade-and-Vendors) · [繁體中文](ZH-TW-Runtime-API-35-Trade-and-Vendors) · [日本語](JA-Runtime-API-35-Trade-and-Vendors) · [한국어](KO-Runtime-API-35-Trade-and-Vendors)

# Runtime API - Commerce et fournisseurs

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-canceltrade"></a>
### [UO.CancelTrade](FR-UO-Topic-trade#uo-canceltrade)

[Commerce](FR-UO-Topic-trade)

Annule la fenêtre d'échange avec l'index TradeNum de la liste des échanges actifs.

<a id="api-uo-clearshoplist"></a>
### [UO.ClearShopList](FR-UO-Topic-shops-vendors#uo-clearshoplist)

[Magasins et vendeurs](FR-UO-Topic-shops-vendors)

Efface le contenu enregistré de la liste de produits d'un fournisseur.

<a id="api-uo-confirmtrade"></a>
### [UO.ConfirmTrade](FR-UO-Topic-trade#uo-confirmtrade)

[Commerce](FR-UO-Topic-trade)

Confirme un échange en cochant la case de confirmation de l'échange d'index TradeNum dans la liste des échanges actifs.

<a id="api-uo-getshoplist"></a>
### [UO.GetShopList](FR-UO-Topic-shops-vendors#uo-getshoplist)

[Magasins et vendeurs](FR-UO-Topic-shops-vendors)

Renvoie le contenu de la dernière liste de produits du fournisseur sous forme de tableau de chaînes.

<a id="api-uo-gettradecontainer"></a>
### [UO.GetTradeContainer](FR-UO-Topic-trade#uo-gettradecontainer)

[Commerce](FR-UO-Topic-trade)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-gettradeopponent"></a>
### [UO.GetTradeOpponent](FR-UO-Topic-trade#uo-gettradeopponent)

[Commerce](FR-UO-Topic-trade)

Renvoie le numéro de série (ID) de l'adversaire dans la fenêtre d'échange sécurisée spécifiée.

<a id="api-uo-gettradeopponentname"></a>
### [UO.GetTradeOpponentName](FR-UO-Topic-trade#uo-gettradeopponentname)

[Commerce](FR-UO-Topic-trade)

Renvoie le nom de l'adversaire dans la fenêtre d'échange sécurisée spécifiée.

<a id="api-uo-istrade"></a>
### [UO.IsTrade](FR-UO-Topic-trade#uo-istrade)

[Commerce](FR-UO-Topic-trade)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-sendshopreply"></a>
### [UO.SendShopReply](FR-UO-Topic-shops-vendors#uo-sendshopreply)

[Magasins et vendeurs](FR-UO-Topic-shops-vendors)

Transmet la chaîne de réponse à la dernière fenêtre de magasin ouverte. S'il n'y a pas de fenêtre de magasin, une erreur est signalée. La chaîne doit correspondre au contrat SendYokoShopReply de la fenêtre actuelle ; Ce n'est pas une réplique NPC ordinaire.

<a id="api-uo-shop"></a>
### [UO.Shop](FR-UO-Topic-shops-vendors#uo-shop)

[Magasins et vendeurs](FR-UO-Topic-shops-vendors)

Ouvre le menu de l'éditeur de liste d'achat et de vente.

<a id="api-uo-tradecheck"></a>
### [UO.TradeCheck](FR-UO-Topic-trade#uo-tradecheck)

[Commerce](FR-UO-Topic-trade)

Renvoie l'état « vérification » (acceptation) du participant dans la fenêtre de trading sécurisée.

<a id="api-uo-tradecontainer"></a>
### [UO.TradeContainer](FR-UO-Topic-trade#uo-tradecontainer)

[Commerce](FR-UO-Topic-trade)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-tradecount"></a>
### [UO.TradeCount](FR-UO-Topic-trade#uo-tradecount)

[Commerce](FR-UO-Topic-trade)

Renvoie le nombre de fenêtres de trading sécurisées actives.

<a id="api-uo-tradename"></a>
### [UO.TradeName](FR-UO-Topic-trade#uo-tradename)

[Commerce](FR-UO-Topic-trade)

Renvoie le nom de l'autre partie de la fenêtre d'échange active à l'index de la fenêtre de 0. Il s'agit de données de fenêtre client, pas d'une recherche de personnage dans le monde.

<a id="api-uo-tradeopponent"></a>
### [UO.TradeOpponent](FR-UO-Topic-trade#uo-tradeopponent)

[Commerce](FR-UO-Topic-trade)

Renvoie serial de l'autre côté de la fenêtre d'échange active sous forme de chaîne hexadécimale. L'argument est l'index de la fenêtre active de 0.

<a id="api-uo-vendormenu"></a>
### [UO.VendorMenu](FR-UO-Topic-shops-vendors#uo-vendormenu)

[Magasins et vendeurs](FR-UO-Topic-shops-vendors)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.
