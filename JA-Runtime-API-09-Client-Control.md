[Українська](Runtime-API-09-Client-Control) · [Русский](RU-Runtime-API-09-Client-Control) · [English](EN-Runtime-API-09-Client-Control) · [Deutsch](DE-Runtime-API-09-Client-Control) · [Français](FR-Runtime-API-09-Client-Control) · [Italiano](IT-Runtime-API-09-Client-Control) · [Español](ES-Runtime-API-09-Client-Control) · [繁體中文](ZH-TW-Runtime-API-09-Client-Control) · [日本語](JA-Runtime-API-09-Client-Control) · [한국어](KO-Runtime-API-09-Client-Control)

# ランタイム API - クライアント管理

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-click"></a>
### [UO.Click](JA-API-UO-Click)

[マウスとキーボード](JA-UO-Topic-mouse-keyboard)

オブジェクトを 1 回クリックすると (十字線の​​使用と混同しないでください)、通常はオブジェクトの名前が表示されます。

<a id="api-uo-clickonobject"></a>
### [UO.ClickOnObject](JA-API-UO-ClickOnObject)

[アイテム](JA-UO-Topic-items)

指定された ObjID を持つオブジェクトをシングルクリックして送信します。

<a id="api-uo-clienthide"></a>
### [UO.ClientHide](JA-API-UO-ClientHide)

[Client UI](JA-UO-Topic-client-ui)

指定された serial がクライアント ブリッジ経由でローカルに非表示になります。呼び出し後に 1 が返されるため、この結果はオブジェクトが存在したこと、またはオブジェクトが非表示であったことを証明するものではありません。インタラクティブに選択するには、Hide() を使用します。

<a id="api-uo-hide"></a>
### [UO.Hide](JA-API-UO-Hide)

[Client UI](JA-UO-Topic-client-ui)

引数を指定しないと、十字線で項目または文字をローカルに非表示にすることができます。 Hide(serial) は、クライアント側で指定されたロードされたオブジェクトを非表示にします。自分自身を隠すことはできません。サーバー オブジェクトは削除されず、非表示スキルも適用されません。サーバーの更新により、オブジェクトが再び表示される可能性があります。

<a id="api-uo-lclick"></a>
### [UO.LClick](JA-API-UO-LClick)

[マウスとキーボード](JA-UO-Topic-mouse-keyboard)

ポインタを x、y に移動し、コマンド名に従って左/右のシングル/ダブル クリックをエミュレートします。座標は、ゲーム世界のセルではなく、クライアント ウィンドウを参照します。

<a id="api-uo-ldblclick"></a>
### [UO.LDblClick](JA-API-UO-LDblClick)

[マウスとキーボード](JA-UO-Topic-mouse-keyboard)

ポインタを x、y に移動し、コマンド名に従って左/右のシングル/ダブル クリックをエミュレートします。座標は、ゲーム世界のセルではなく、クライアント ウィンドウを参照します。

<a id="api-uo-rclick"></a>
### [UO.RClick](JA-API-UO-RClick)

[マウスとキーボード](JA-UO-Topic-mouse-keyboard)

ポインタを x、y に移動し、コマンド名に従って左/右のシングル/ダブル クリックをエミュレートします。座標は、ゲーム世界のセルではなく、クライアント ウィンドウを参照します。

<a id="api-uo-rdblclick"></a>
### [UO.RDblClick](JA-API-UO-RDblClick)

[マウスとキーボード](JA-UO-Topic-mouse-keyboard)

ポインタを x、y に移動し、コマンド名に従って左/右のシングル/ダブル クリックをエミュレートします。座標は、ゲーム世界のセルではなく、クライアント ウィンドウを参照します。
