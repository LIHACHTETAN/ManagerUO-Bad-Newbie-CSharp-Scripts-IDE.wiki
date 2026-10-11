[Українська](Runtime-API-33-Lists-and-Globals) · [Русский](RU-Runtime-API-33-Lists-and-Globals) · [English](EN-Runtime-API-33-Lists-and-Globals) · [Deutsch](DE-Runtime-API-33-Lists-and-Globals) · [Français](FR-Runtime-API-33-Lists-and-Globals) · [Italiano](IT-Runtime-API-33-Lists-and-Globals) · [Español](ES-Runtime-API-33-Lists-and-Globals) · [繁體中文](ZH-TW-Runtime-API-33-Lists-and-Globals) · [日本語](JA-Runtime-API-33-Lists-and-Globals) · [한국어](KO-Runtime-API-33-Lists-and-Globals)

# ランタイム API — リストとグローバル

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-clearbadlocationlist"></a>
### [UO.ClearBadLocationList](JA-API-UO-ClearBadLocationList)

[検索](JA-UO-Topic-search)

パスファインダーで使用される通行不可能なポイントのリストをクリアします。

<a id="api-uo-clearbadobjectlist"></a>
### [UO.ClearBadObjectList](JA-API-UO-ClearBadObjectList)

[検索](JA-UO-Topic-search)

パスファインダーによって使用される通行不可能なオブジェクトのリストをクリアします。

<a id="api-uo-getglobal"></a>
### [UO.GetGlobal](JA-API-UO-GetGlobal)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

指定された GlobalRegion からグローバル変数 VarName の値を返します。

<a id="api-uo-glistclear"></a>
### [UO.GListClear](JA-API-UO-GListClear)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

指定されたランタイムの名前と値のペアのローカル リストをクリアします。ゲームコンテナや他のプロセスのグローバル変数はクリアされません。

<a id="api-uo-glistget"></a>
### [UO.GListGet](JA-API-UO-GListGet)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

大文字と小文字を区別しない方法で名前を比較し、ローカル GList から名前による値を返します。名前がない場合は、0 を返します。

<a id="api-uo-glistposname"></a>
### [UO.GListPosName](JA-API-UO-GListPosName)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

0 のインデックスにある GList 要素の名前を返します。到達できないインデックスは空の文字列を返します。

<a id="api-uo-glistposvalue"></a>
### [UO.GListPosValue](JA-API-UO-GListPosValue)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

0 のインデックスにある GList 要素の値を返します。到達できないインデックスは 0 を返します。

<a id="api-uo-glistset"></a>
### [UO.GListSet](JA-API-UO-GListSet)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

名前と値のペアをローカル GList に追加するか、既存の名前の値を置き換えます。名前の比較では大文字と小文字が区別されません。

<a id="api-uo-glistsize"></a>
### [UO.GListSize](JA-API-UO-GListSize)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

ローカル GList 内の名前と値のペアの数を返します。

<a id="api-uo-partymemberslist"></a>
### [UO.PartyMembersList](JA-API-UO-PartyMembersList)

[パーティー](JA-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-setglobal"></a>
### [UO.SetGlobal](JA-API-UO-SetGlobal)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

指定されたスコープ内のグローバル変数の値を設定します。
