[Українська](Runtime-API-14-Coordinates) · [Русский](RU-Runtime-API-14-Coordinates) · [English](EN-Runtime-API-14-Coordinates) · [Deutsch](DE-Runtime-API-14-Coordinates) · [Français](FR-Runtime-API-14-Coordinates) · [Italiano](IT-Runtime-API-14-Coordinates) · [Español](ES-Runtime-API-14-Coordinates) · [繁體中文](ZH-TW-Runtime-API-14-Coordinates) · [日本語](JA-Runtime-API-14-Coordinates) · [한국어](KO-Runtime-API-14-Coordinates)

# ランタイム API — 座標

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-getx"></a>
### [UO.GetX](JA-UO-Topic-world-geometry#uo-getx)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

指定された ObjID を持つオブジェクトまたはモバイルの X 座標を返します。

<a id="api-uo-gety"></a>
### [UO.GetY](JA-UO-Topic-world-geometry#uo-gety)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

指定された ObjID を持つオブジェクトまたはモバイルの Y 座標を返します。

<a id="api-uo-getyellowbar"></a>
### [UO.GetYellowBar](JA-UO-Topic-character-Part-3#uo-getyellowbar)

[キャラクター](JA-UO-Topic-character)

ロードされたキャラクターに黄色のヘルスバーフラグが設定されている場合 (IsYellowHits) は 1 を返し、それ以外の場合は 0 を返します。これはクライアントのフラグであり、サーバーの無脆弱性を独立して証明するものではありません。

<a id="api-uo-getz"></a>
### [UO.GetZ](JA-UO-Topic-world-geometry-Part-2#uo-getz)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

指定された ObjID を持つオブジェクトまたはモバイルの Z 座標 (高さ) を返します。

<a id="api-uo-lasttargetx"></a>
### [UO.LastTargetX](JA-UO-Topic-targeting#uo-lasttargetx)

[Targeting](JA-UO-Topic-targeting)

ロードされたオブジェクトLastTargetのゲーム座標Xを返します。

<a id="api-uo-lasttargety"></a>
### [UO.LastTargetY](JA-UO-Topic-targeting#uo-lasttargety)

[Targeting](JA-UO-Topic-targeting)

ロードされたオブジェクトLastTargetのゲーム座標Yを返します。

<a id="api-uo-waittargetxyz"></a>
### [UO.WaitTargetXYZ](JA-UO-Topic-targeting#uo-waittargetxyz)

[Targeting](JA-UO-Topic-targeting)

graphic/type=0 を使用して、x、y、z 座標をサーバーサイトへの応答キューに配置します。画面ピクセルではなく、ゲーム マップ座標が使用されます。
