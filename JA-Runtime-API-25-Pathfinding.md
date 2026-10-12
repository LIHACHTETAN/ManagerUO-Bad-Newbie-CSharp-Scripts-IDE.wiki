[Українська](Runtime-API-25-Pathfinding) · [Русский](RU-Runtime-API-25-Pathfinding) · [English](EN-Runtime-API-25-Pathfinding) · [Deutsch](DE-Runtime-API-25-Pathfinding) · [Français](FR-Runtime-API-25-Pathfinding) · [Italiano](IT-Runtime-API-25-Pathfinding) · [Español](ES-Runtime-API-25-Pathfinding) · [繁體中文](ZH-TW-Runtime-API-25-Pathfinding) · [日本語](JA-Runtime-API-25-Pathfinding) · [한국어](KO-Runtime-API-25-Pathfinding)

# ランタイム API — ルート検索

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-getscriptpath"></a>
### [UO.GetScriptPath](JA-UO-Topic-scripts-runtime#uo-getscriptpath)

[スクリプトとランタイム](JA-UO-Topic-scripts-runtime)

インデックス ScriptIndex を持つスクリプト ファイルへの完全パスを返します。

<a id="api-uo-newmovexy"></a>
### [UO.NewMoveXY](JA-UO-Topic-movement-Part-2#uo-newmovexy)

[移動](JA-UO-Topic-movement)

MoveXY と同じ A* 検索を使用し、指定された許容範囲内の点に到達した場合にのみ 1 を返します。オプションの StepCallback - プロシージャ/関数の名前を含む文字列、または 0;座標が実際に変更された後に呼び出され、0 を返すと動作が停止します。追加パラメータ: ミリ秒単位のタイムアウト、maxSteps、maxDistance (0 - 追加制限なし)、AccuracyZ (デフォルト 255)、avoidMobiles および openDoors (省略した場合、ランタイム設定が適用されます)、stopOnStuck (デフォルト 0)。公差 XY は、0 – 20、Z – 0 – 255 に制限されます。

<a id="api-uo-setmulpath"></a>
### [UO.SetMulPath](JA-UO-Topic-profiles-configuration#uo-setmulpath)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

文字列 mulPath をこの実行時状態に保存します。このフィールドはゲーム データの切り替えには使用されません。コマンドは MUL をリロードしたり、settings.json を変更したりしません。クライアント構成を通じてゲームへのパスを構成します。

<a id="api-uo-shardpath"></a>
### [UO.ShardPath](JA-UO-Topic-client-connection#uo-shardpath)

[クライアントと接続](JA-UO-Topic-client-connection)

シャードのアプリケーション データ ディレクトリへのファイル システム パスを返します。

<a id="api-uo-stealthpath"></a>
### [UO.ClientPath](JA-UO-Topic-profiles-configuration#uo-clientpath)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

現在の ClassicUO クライアントのインストール パスの互換名 (bridge.ClientPath)。パスは現在のクライアントから読み取られます。

<a id="api-uo-stealthprofilepath"></a>
### [UO.ClientProfilePath](JA-UO-Topic-profiles-configuration#uo-clientprofilepath)

[プロファイルと構成](JA-UO-Topic-profiles-configuration)

現在の ClassicUO プロファイルのディレクトリの互換名 (bridge.CurrentProfilePath)。パスはアクティブな ClassicUO プロファイルを参照します。

<a id="api-uo-track"></a>
### [UO.Track](JA-UO-Topic-skills#uo-track)

[スキル](JA-UO-Topic-skills)

クライアントの指定された座標にクエスト アローを含めます。
