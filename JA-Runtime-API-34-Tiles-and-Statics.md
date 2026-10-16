[Українська](Runtime-API-34-Tiles-and-Statics) · [Русский](RU-Runtime-API-34-Tiles-and-Statics) · [English](EN-Runtime-API-34-Tiles-and-Statics) · [Deutsch](DE-Runtime-API-34-Tiles-and-Statics) · [Français](FR-Runtime-API-34-Tiles-and-Statics) · [Italiano](IT-Runtime-API-34-Tiles-and-Statics) · [Español](ES-Runtime-API-34-Tiles-and-Statics) · [繁體中文](ZH-TW-Runtime-API-34-Tiles-and-Statics) · [日本語](JA-Runtime-API-34-Tiles-and-Statics) · [한국어](KO-Runtime-API-34-Tiles-and-Statics)

# ランタイム API — サイレントかつ静的

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-adduserstatic"></a>
### [UO.AddUserStatic](JA-UO-Topic-world-geometry#uo-adduserstatic)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

カスタム静的エントリをローカル スクリプト状態に追加します。数値 graphic は、パスファインダーによるローカル障害物チェックに使用されます。オブジェクトはサーバー上に作成されません。番号なしのテキストを使用した 2 つの引数の呼び出しでは、従来の値が保持され、パスファインダーに静的値が追加されません。


<a id="api-uo-clearuserstatics"></a>
### [UO.ClearUserStatics](JA-UO-Topic-world-geometry#uo-clearuserstatics)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

すべてのユーザー静的ランタイム エントリとローカル静的マネージャー オブジェクトを削除します。


<a id="api-uo-getlandscapetile"></a>
### [UO.GetLandscapeTile](JA-UO-Topic-world-geometry#uo-getlandscapetile)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

現在のカードの 1 つのセルのランドを読み取ります。


<a id="api-uo-getlandtileat"></a>
### [UO.GetLandTileAt](JA-UO-Topic-world-geometry#uo-getlandtileat)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

選択したセルの拡張土地レコードを返します。


<a id="api-uo-getlandtiledata"></a>
### [UO.GetLandTileData](JA-UO-Topic-world-geometry#uo-getlandtiledata)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

タイルデータから拡張土地参照​​レコードを読み取ります。


<a id="api-uo-getstaticart"></a>
### [UO.GetStaticArt](JA-UO-Topic-world-geometry#uo-getstaticart)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

インストールされている Ultima Online グラフィック ファイルから 1 つのグラフィック イメージを取得し、それを BMP 形式でメモリに返します。ゲーム リソース、アイコン サイズの確認、ピクセル カラーの読み取り、アイテムのカラー バージョンの比較に役立ちます。コマンド自体は、ウィンドウを開いたり、ファイルを保存したり、ワールド内のアイテムを検索したりしません。


<a id="api-uo-getstatictileat"></a>
### [UO.GetStaticTileAt](JA-UO-Topic-world-geometry#uo-getstatictileat)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

選択したセルの地上 1 レコードの拡張レコードを返します。


<a id="api-uo-getstatictiledata"></a>
### [UO.GetStaticTileData](JA-UO-Topic-world-geometry#uo-getstatictiledata)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

タイルデータから静的拡張参照エントリ graphic を読み取ります。


<a id="api-uo-getstatictiles"></a>
### [UO.GetStaticTiles](JA-UO-Topic-world-geometry#uo-getstatictiles)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

現在のマップの 1 つのセルの地上のエントリを読み取ります。


<a id="api-uo-gettileflags"></a>
### [UO.GetTileFlags](JA-UO-Topic-world-geometry#uo-gettileflags)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

プロパティ ビットマスク graphic をタイルデータ エントリから読み取ります。


<a id="api-uo-gettileheight"></a>
### [UO.GetTileHeight](JA-UO-Topic-world-geometry#uo-gettileheight)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

tiledata エントリから高さ graphic を読み取ります。


<a id="api-uo-gettilename"></a>
### [UO.GetTileName](JA-UO-Topic-world-geometry#uo-gettilename)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

tiledata エントリから名前 graphic を読み取ります。


<a id="api-uo-gettilexym"></a>
### [UO.GetTileXYM](JA-UO-Topic-world-geometry#uo-gettilexym)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

現在ロードされているゲーム カードのセルのオブジェクト チェーンから、一致する graphic ID を読み取ります。


<a id="api-uo-getuserstatic"></a>
### [UO.GetUserStatic](JA-UO-Topic-world-geometry#uo-getuserstatic)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

保存されたユーザー静的レコードを読み取ります。


<a id="api-uo-getuserstatics"></a>
### [UO.GetUserStatics](JA-UO-Topic-world-geometry#uo-getuserstatics)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

状態を読み取ります。UserStatics。


<a id="api-uo-infotile"></a>
### [UO.InfoTile](JA-UO-Topic-diagnostics-introspection#uo-infotile)

[診断と内観](JA-UO-Topic-diagnostics-introspection)

引数を指定しないと、土地または静的タイルの選択が可能になり、選択されたタイルに関する情報が表示されます。アイテムやキャラクターはそのようなタイルとは見なされません。座標を含むフォームには、ログ内の現在のマップのセルに関する情報が表示されます。インタラクティブな選択を行わない場合は、キャラクターの座標が使用されます。

<a id="api-uo-isminetile"></a>
### [UO.IsMineTile](JA-UO-Topic-world-geometry-Part-2#uo-isminetile)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

セルの特性をローカル マップ データと照合してチェックします。


<a id="api-uo-istreetile"></a>
### [UO.IsTreeTile](JA-UO-Topic-world-geometry-Part-2#uo-istreetile)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

セルの特性をローカル マップ データと照合してチェックします。


<a id="api-uo-iswatertile"></a>
### [UO.IsWaterTile](JA-UO-Topic-world-geometry-Part-2#uo-iswatertile)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

セルの特性をローカル マップ データと照合してチェックします。


<a id="api-uo-lasttile"></a>
### [UO.LastTile](JA-UO-Topic-targeting#uo-lasttile)

[Targeting](JA-UO-Topic-targeting)

最後に保存されたタイル ターゲットを読み取ります。


<a id="api-uo-privategettile"></a>
### [UO.PrivateGetTile](JA-UO-Topic-world-geometry-Part-2#uo-privategettile)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

ローカル セル内の指定された範囲で最初の graphic を検索します。


<a id="api-uo-readstaticsxy"></a>
### [UO.ReadStaticsXY](JA-UO-Topic-world-geometry-Part-2#uo-readstaticsxy)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

セル内の現在のカードのフラット静的レコードを読み取ります。


<a id="api-uo-userstaticexists"></a>
### [UO.UserStaticExists](JA-UO-Topic-world-geometry-Part-2#uo-userstaticexists)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

ユーザーの静的レコードに ID が存在するかどうかを確認します。
