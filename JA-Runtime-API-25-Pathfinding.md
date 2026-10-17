[Українська](Runtime-API-25-Pathfinding) · [Русский](RU-Runtime-API-25-Pathfinding) · [English](EN-Runtime-API-25-Pathfinding) · [Deutsch](DE-Runtime-API-25-Pathfinding) · [Français](FR-Runtime-API-25-Pathfinding) · [Italiano](IT-Runtime-API-25-Pathfinding) · [Español](ES-Runtime-API-25-Pathfinding) · [繁體中文](ZH-TW-Runtime-API-25-Pathfinding) · [日本語](JA-Runtime-API-25-Pathfinding) · [한국어](KO-Runtime-API-25-Pathfinding)

# ランタイム API — ルート検索

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-getscriptpath"></a>
### [UO.GetScriptPath](JA-UO-Topic-scripts-runtime#uo-getscriptpath)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

アクティブな起動ソース ファイルのパスを読み取ります。


<a id="api-uo-newmovexy"></a>
### [UO.NewMoveXY](JA-UO-Topic-movement-Part-2#uo-newmovexy)

[移動](JA-UO-Topic-movement)

キャラクターを X/Y に移動し、終了を待って目標の達成を確認します。追加の制限とコールバックをサポートします。


<a id="api-uo-setmulpath"></a>
### [UO.SetMulPath](JA-UO-Topic-profiles-configuration#uo-setmulpath)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

実行時にパス文字列 mulPath を保存します。


<a id="api-uo-shardpath"></a>
### [UO.ShardPath](JA-UO-Topic-client-connection#uo-shardpath)

[クライアントと接続](JA-UO-Topic-client-connection)

現在のプロファイルのパスを読み取ります。


<a id="api-uo-stealthpath"></a>
### [UO.ClientPath](JA-UO-Topic-profiles-configuration#uo-clientpath)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

クライアントのインストール/実行可能ディレクトリを返します。


<a id="api-uo-stealthprofilepath"></a>
### [UO.ClientProfilePath](JA-UO-Topic-profiles-configuration#uo-clientprofilepath)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

現在のクライアント プロファイル ディレクトリを返します。


<a id="api-uo-track"></a>
### [UO.Track](JA-UO-Topic-skills#uo-track)

[スキル](JA-UO-Topic-skills)

座標へのローカル矢印を作成または削除します。返却場所を示すのに役立ちます。追跡スキルをトリガーせず、クリーチャーを検索せず、キャラクターを動かしません。

[UO.LimitMove](JA-API-UO-LimitMove) — 移動距離の上限. UO.LimitMove は目的地の距離を制限します。初期値 2000、0 は無制限です。4096 ステップ／ノード、10000 ノードの隠れた上限はありません。処理は分割され停止できます。GetPathArray は moveThroughNPC のスタミナ閾値と moveOpenDoor を使います。
