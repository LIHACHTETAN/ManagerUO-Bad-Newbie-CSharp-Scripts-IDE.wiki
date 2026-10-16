[Українська](Runtime-API-33-Lists-and-Globals) · [Русский](RU-Runtime-API-33-Lists-and-Globals) · [English](EN-Runtime-API-33-Lists-and-Globals) · [Deutsch](DE-Runtime-API-33-Lists-and-Globals) · [Français](FR-Runtime-API-33-Lists-and-Globals) · [Italiano](IT-Runtime-API-33-Lists-and-Globals) · [Español](ES-Runtime-API-33-Lists-and-Globals) · [繁體中文](ZH-TW-Runtime-API-33-Lists-and-Globals) · [日本語](JA-Runtime-API-33-Lists-and-Globals) · [한국어](KO-Runtime-API-33-Lists-and-Globals)

# ランタイム API — リストとグローバル

## 共有される永続グローバル値


`UO.SetGlobal` と `UO.GetGlobal` の両方の形式は、同じプロセス間の永続ストアを使用します。すべての Manager、Full_Client、Client プロファイルのスクリプト、C# マクロ、チャットコマンドから同じ値を参照できます。

Manager は `Manager/Game Manager/CSharp/globals.json` に保存します。単体クライアントは隣接する `Manager` フォルダーがあればそれを使い、なければ `<クライアントフォルダー>/Game Manager/CSharp/globals.json` を使います。書き込みはアトミックで、読み取りは常に最新データです。

キーは大文字小文字を区別します。短い形式と `(globalRegion, varName)` は同じストア内でも別のキーです。存在しないキーはどちらの形式でも `"N/A"` を返し、checkpoint は別プロファイルの新しい値を巻き戻しません。


[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-clearbadlocationlist"></a>
### [UO.ClearBadLocationList](JA-UO-Topic-search#uo-clearbadlocationlist)

[検索](JA-UO-Topic-search)

SetBadLocation によって保存されたすべてのペアを削除します。


<a id="api-uo-clearbadobjectlist"></a>
### [UO.ClearBadObjectList](JA-UO-Topic-search#uo-clearbadobjectlist)

[検索](JA-UO-Topic-search)

現在のランタイムで SetBadObject によって追加されたすべての type/hue/radius ルールを削除します。


<a id="api-uo-getglobal"></a>
### [UO.GetGlobal](JA-UO-Topic-profiles-configuration#uo-getglobal)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

指定された GlobalRegion からグローバル変数 VarName の値を返します。

<a id="api-uo-glistclear"></a>
### [UO.GListClear](JA-UO-Topic-profiles-configuration#uo-glistclear)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

新しい一連のアクションの前に、一時リスト全体をクリアします。


<a id="api-uo-glistget"></a>
### [UO.GListGet](JA-UO-Topic-profiles-configuration#uo-glistget)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

ルールまたはカウンター名によって一時リストから値を読み取ります。


<a id="api-uo-glistposname"></a>
### [UO.GListPosName](JA-UO-Topic-profiles-configuration#uo-glistposname)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

レコード名をその位置で読み取り、ルールを列挙します。


<a id="api-uo-glistposvalue"></a>
### [UO.GListPosValue](JA-UO-Topic-profiles-configuration#uo-glistposvalue)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

事前に設定されたリストから、graphic などの位置に基づいてエントリの値を読み取ります。


<a id="api-uo-glistset"></a>
### [UO.GListSet](JA-UO-Topic-profiles-configuration#uo-glistset)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

名前付きの値を一時リストに書き込みます: 例: graphic 戦利品ルールやアイテム処理カウンター。


<a id="api-uo-glistsize"></a>
### [UO.GListSize](JA-UO-Topic-profiles-configuration#uo-glistsize)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

一時リスト内の名前付きエントリをカウントして、空かどうかを確認したり、ブルート フォースを制限したりします。


<a id="api-uo-partymemberslist"></a>
### [UO.PartyMembersList](JA-UO-Topic-party#uo-partymemberslist)

[パーティー](JA-UO-Topic-party)

Bridge は空ではない Party.Members エントリをフィルタリングして除外し、リスト順に serial を保存します。


<a id="api-uo-setglobal"></a>
### [UO.SetGlobal](JA-UO-Topic-profiles-configuration#uo-setglobal)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

指定されたスコープ内のグローバル変数の値を設定します。


[UO.SetGlobalShared](JA-API-UO-SetGlobalShared)


[UO.GetGlobalShared](JA-API-UO-GetGlobalShared)
