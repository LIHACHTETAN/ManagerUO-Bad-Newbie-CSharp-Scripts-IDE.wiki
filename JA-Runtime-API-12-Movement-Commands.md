[Українська](Runtime-API-12-Movement-Commands) · [Русский](RU-Runtime-API-12-Movement-Commands) · [English](EN-Runtime-API-12-Movement-Commands) · [Deutsch](DE-Runtime-API-12-Movement-Commands) · [Français](FR-Runtime-API-12-Movement-Commands) · [Italiano](IT-Runtime-API-12-Movement-Commands) · [Español](ES-Runtime-API-12-Movement-Commands) · [繁體中文](ZH-TW-Runtime-API-12-Movement-Commands) · [日本語](JA-Runtime-API-12-Movement-Commands) · [한국어](KO-Runtime-API-12-Movement-Commands)

# ランタイム API — 移動コマンド

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-addstep"></a>
### [UO.AddStep](JA-UO-Topic-movement#uo-addstep)

[移動](JA-UO-Topic-movement)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-cancelmove"></a>
### [UO.CancelMove](JA-UO-Topic-movement#uo-cancelmove)

[移動](JA-UO-Topic-movement)

MoveOff を介したスクリプトによるさらなる移動の許可を無効にします。


<a id="api-uo-fixwalk"></a>
### [UO.FixWalk](JA-UO-Topic-movement#uo-fixwalk)

[移動](JA-UO-Topic-movement)

従来のネイティブ クライアント パッチ FixWalk が ClassicUO に必要ないという通知を出力します。


<a id="api-uo-getdirection"></a>
### [UO.GetDirection](JA-UO-Topic-movement#uo-getdirection)

[移動](JA-UO-Topic-movement)

クライアントモデルからキャラクターの方向を読み取ります。


<a id="api-uo-getnextstepz"></a>
### [UO.GetNextStepZ](JA-UO-Topic-world-geometry#uo-getnextstepz)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

指定された方向の次のステップの推定高さを計算します。


<a id="api-uo-getwalkmounttimer"></a>
### [UO.GetWalkMountTimer](JA-UO-Topic-movement#uo-getwalkmounttimer)

[移動](JA-UO-Topic-movement)

馬に乗って歩く 1 歩の設定された間隔をミリ秒単位で表示します。モードを確認したり、タイミングを予測したり、一時的に減速する前に設定を保存したりするのに役立ちます。


<a id="api-uo-getwalkunmounttimer"></a>
### [UO.GetWalkUnmountTimer](JA-UO-Topic-movement#uo-getwalkunmounttimer)

[移動](JA-UO-Topic-movement)

設定された 1 歩行ステップの間隔をミリ秒単位で表示します。モードを確認したり、タイミングを予測したり、一時的に減速する前に設定を保存したりするのに役立ちます。


<a id="api-uo-laststepquseddoor"></a>
### [UO.LastStepQUsedDoor](JA-UO-Topic-movement#uo-laststepquseddoor)

[移動](JA-UO-Topic-movement)

最後の StepQ コマンドのドア開放試行フラグを読み取るか、手動で変更します。


<a id="api-uo-massmove"></a>
### [UO.MassMove](JA-UO-Topic-items#uo-massmove)

[アイテム](JA-UO-Topic-items)

選択したタイプのアイテムの 1 回限りの一括転送を有効にします。 MassMove をアクティブ化した後、マウスで適切な項目を 1 つドラッグします。そこからソース コンテナが決定されます。同じソースからのこのタイプの他の項目が自動的に続きます。 3 番目のパラメータは、アイテムの ID ではなく、TYPE/Graphic です。すべてのフォームには、最初の手動転送の待機が含まれます。明示的な宛先は、送信先を指定します。


<a id="api-uo-masspricemove"></a>
### [UO.MassPriceMove](JA-UO-Topic-shops-vendors#uo-masspricemove)

[ショップ＆ベンダー](JA-UO-Topic-shops-vendors)

ベンダーの在庫で自動価格設定を使用して、1 つの TYPE のアイテムを一括転送できます。ソースは最初の手動転送によって決定されます。各スタックは完全に転送され、1 つのアイテムとみなされます。価格要求の後、クライアントは応答し、それから初めてキューを続行します。


<a id="api-uo-move"></a>
### [UO.Move](JA-UO-Topic-movement#uo-move)

[移動](JA-UO-Topic-movement)

まだ完了していない自動ルートまたはキャラクターステップがあるかどうかを読み取ります。


<a id="api-uo-movebetweentwocorners"></a>
### [UO.moveBetweenTwoCorners](JA-UO-Topic-movement-Part-2#uo-movebetweentwocorners)

[移動](JA-UO-Topic-movement)

2 辺の正方形がブロックされた対角解像度。


<a id="api-uo-moveboat"></a>
### [UO.MoveBoat](JA-UO-Topic-boats#uo-moveboat)

[ボート](JA-UO-Topic-boats)

ボートの方向と速度を要求します。


<a id="api-uo-moveexitondisconnect"></a>
### [UO.moveExitOnDisconnect](JA-UO-Topic-movement-Part-2#uo-moveexitondisconnect)

[移動](JA-UO-Topic-movement)

接続が切断されたときに動作を停止/拒否します。


<a id="api-uo-moveheuristicmult"></a>
### [UO.moveHeuristicMult](JA-UO-Topic-movement-Part-2#uo-moveheuristicmult)

[移動](JA-UO-Topic-movement)

パスファインダーのヒューリスティック乗数 (パーセンテージ)。


<a id="api-uo-moveitem"></a>
### [UO.MoveItem](JA-UO-Topic-items-Part-2#uo-moveitem)

[アイテム](JA-UO-Topic-items)

serial によって特定のアイテム/スタックを 1 つ輸送します。捕獲してコンテナまたは地面に落とします。


<a id="api-uo-moveitems"></a>
### [UO.MoveItems](JA-UO-Topic-items-Part-2#uo-moveitems)

[アイテム](JA-UO-Topic-items)

すべての適切なアイテムをあるコンテナから別のコンテナまたは地面に直接移します。アイテムはgraphicとhueによって選択されます。各スタックは完全に転送されます。これは物を運ぶことであり、キャラクターの歩行や MassMove のインタラクティブな起動ではありません。


<a id="api-uo-moveoff"></a>
### [UO.MoveOff](JA-UO-Topic-movement#uo-moveoff)

[移動](JA-UO-Topic-movement)

互換性のある PMove キー ステップを無効にします。


<a id="api-uo-moveon"></a>
### [UO.MoveOn](JA-UO-Topic-movement#uo-moveon)

[移動](JA-UO-Topic-movement)

互換性のある PMove キー ステップを有効にします。


<a id="api-uo-moverstop"></a>
### [UO.MoverStop](JA-UO-Topic-movement#uo-moverstop)

[移動](JA-UO-Topic-movement)

パスファインダーの自動ルートを停止します。


<a id="api-uo-moveturncost"></a>
### [UO.moveTurnCost](JA-UO-Topic-movement-Part-2#uo-moveturncost)

[移動](JA-UO-Topic-movement)

パスを見つけるときに方向を変更すると追加コストがかかります。


<a id="api-uo-movexy"></a>
### [UO.MoveXY](JA-UO-Topic-movement#uo-movexy)

[移動](JA-UO-Topic-movement)

5 つの必須パラメーターを使用してキャラクターを X/Y に移動し、結果を待ちます。


<a id="api-uo-movexyz"></a>
### [UO.MoveXYZ](JA-UO-Topic-movement#uo-movexyz)

[移動](JA-UO-Topic-movement)

別々の水平許容値と垂直許容値を使用して、キャラクターをワールド内の点に移動します。


<a id="api-uo-pmove"></a>
### [UO.PMove](JA-UO-Topic-movement-Part-2#uo-pmove)

[移動](JA-UO-Topic-movement)

30 秒の制限付きで、個別のキーステップを介した X/Y への互換性のある移動コマンド。


<a id="api-uo-predicteddirection"></a>
### [UO.PredictedDirection](JA-UO-Topic-movement-Part-2#uo-predicteddirection)

[移動](JA-UO-Topic-movement)

キャラクターがすでにキューに入れられたステップの後に、予測された方向側を読み取ります。


<a id="api-uo-removeearrings"></a>
### [UO.RemoveEarrings](JA-UO-Topic-character-Part-4#uo-removeearrings)

[キャラクター](JA-UO-Topic-character)

Ear レイヤーからのアイテムの削除を要求します。


<a id="api-uo-removefigure"></a>
### [UO.RemoveFigure](JA-UO-Topic-client-ui#uo-removefigure)

[Client UI](JA-UO-Topic-client-ui)

ローカルマップ図をIDで削除します。


<a id="api-uo-removefromparty"></a>
### [UO.RemoveFromParty](JA-UO-Topic-party#uo-removefromparty)

[パーティー](JA-UO-Topic-party)

serial までにグループメンバーの削除をリクエストします。


<a id="api-uo-removehat"></a>
### [UO.RemoveHat](JA-UO-Topic-character-Part-4#uo-removehat)

[キャラクター](JA-UO-Topic-character)

Hat レイヤーからの項目の削除を要求します。


<a id="api-uo-removeneckless"></a>
### [UO.RemoveNeckless](JA-UO-Topic-character-Part-4#uo-removeneckless)

[キャラクター](JA-UO-Topic-character)

ネックレイヤーからアイテムを削除するようリクエストします。


<a id="api-uo-removering"></a>
### [UO.RemoveRing](JA-UO-Topic-character-Part-4#uo-removering)

[キャラクター](JA-UO-Topic-character)

リングレイヤーからの項目の削除を要求します。


<a id="api-uo-removeuserstatic"></a>
### [UO.RemoveUserStatic](JA-UO-Topic-world-geometry-Part-2#uo-removeuserstatic)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

カスタム静的エントリを削除します。 ID.


<a id="api-uo-specmove"></a>
### [UO.Specmove](JA-UO-Topic-combat#uo-specmove)

[戦闘](JA-UO-Topic-combat)

1 つのステップ要求をブリッジに直接送信します。


<a id="api-uo-step"></a>
### [UO.Step](JA-UO-Topic-movement-Part-2#uo-step)

[移動](JA-UO-Topic-movement)

単一のステップ/ローテーションを要求し、ステップが送信された場合はサーバーの確認を待ちます。


<a id="api-uo-stepq"></a>
### [UO.StepQ](JA-UO-Topic-movement-Part-2#uo-stepq)

[移動](JA-UO-Topic-movement)

リクエストはキューを 1 ステップ通過します。追加のフォームは、キューが空いて確認されるまで待機する場合があります。


<a id="api-uo-stopboat"></a>
### [UO.StopBoat](JA-UO-Topic-boats#uo-stopboat)

[ボート](JA-UO-Topic-boats)

ボートに動きを止めるよう要求します。

[UO.LimitMove](JA-API-UO-LimitMove) — 移動距離の上限. UO.LimitMove は目的地の距離を制限します。初期値 2000、0 は無制限です。4096 ステップ／ノード、10000 ノードの隠れた上限はありません。処理は分割され停止できます。GetPathArray は moveThroughNPC のスタミナ閾値と moveOpenDoor を使います。
