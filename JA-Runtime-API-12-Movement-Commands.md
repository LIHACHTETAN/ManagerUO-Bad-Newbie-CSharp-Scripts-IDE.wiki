[Українська](Runtime-API-12-Movement-Commands) · [Русский](RU-Runtime-API-12-Movement-Commands) · [English](EN-Runtime-API-12-Movement-Commands) · [Deutsch](DE-Runtime-API-12-Movement-Commands) · [Français](FR-Runtime-API-12-Movement-Commands) · [Italiano](IT-Runtime-API-12-Movement-Commands) · [Español](ES-Runtime-API-12-Movement-Commands) · [繁體中文](ZH-TW-Runtime-API-12-Movement-Commands) · [日本語](JA-Runtime-API-12-Movement-Commands) · [한국어](KO-Runtime-API-12-Movement-Commands)

# ランタイム API — 移動コマンド

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-addstep"></a>
### [UO.AddStep](JA-API-UO-AddStep)

[移動](JA-UO-Topic-movement)

渡された値を、現在のランタイムの同じ名前の互換性リストに追加します。要素は |; によってシリアル化されます。これはローカル リストへの変更であり、独立したゲーム アクションではありません。

<a id="api-uo-cancelmove"></a>
### [UO.CancelMove](JA-API-UO-CancelMove)

[移動](JA-UO-Topic-movement)

スクリプト マネージャーを介したさらなる移動を防ぎます。 CancelMove は、MoveOff と同じパスを呼び出します。後続の移動コマンドでは、MoveOn() によって解像度を復元できます。

<a id="api-uo-fixwalk"></a>
### [UO.FixWalk](JA-API-UO-FixWalk)

[移動](JA-UO-Topic-movement)

別のネイティブ クライアントを修正するための古いコマンド。 ClassicUO では、そのようなパッチは必要ないというメッセージのみが出力されます。動き、音声、コンテナは変更されません。

<a id="api-uo-getdirection"></a>
### [UO.GetDirection](JA-API-UO-GetDirection)

[移動](JA-UO-Topic-movement)

ObjID を持つモバイルが向いている方向 (0–7) ​​を返します。

<a id="api-uo-getnextstepz"></a>
### [UO.GetNextStepZ](JA-API-UO-GetNextStepZ)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

CurrZ から開始して、ワールド WorldNum の方向 (DestX, DestY) に (CurrX, CurrY) から次のステップの予想される Z レベルを計算します。

<a id="api-uo-getwalkmounttimer"></a>
### [UO.GetWalkMountTimer](JA-API-UO-GetWalkMountTimer)

[移動](JA-UO-Topic-movement)

キャラクターが馬に乗って歩いているときに使用される現在の歩行遅延 (ミリ秒単位) を返します。

<a id="api-uo-getwalkunmounttimer"></a>
### [UO.GetWalkUnmountTimer](JA-API-UO-GetWalkUnmountTimer)

[移動](JA-UO-Topic-movement)

キャラクターが歩いているときに使用される現在の歩行遅延 (ミリ秒単位) を返します。

<a id="api-uo-laststepquseddoor"></a>
### [UO.LastStepQUsedDoor](JA-API-UO-LastStepQUsedDoor)

[移動](JA-UO-Topic-movement)

When `moveOpenDoor` is enabled, `StepQ` now probes the actual ClassicUO door in the step direction and updates this state automatically before queuing the step. If no represented door is found, the normal OpenDoor fallback is still attempted but the automatic recognized-door flag remains `0`.

<a id="api-uo-massmove"></a>
### [UO.MassMove](JA-API-UO-MassMove)

[アイテム](JA-UO-Topic-items)

1 つの参照アイテムの動きを、同じタイプの多数のもので複製できます。

<a id="api-uo-masspricemove"></a>
### [UO.MassPriceMove](JA-API-UO-MassPriceMove)

[ショップ＆ベンダー](JA-UO-Topic-shops-vendors)

アイテムがベンダーのバッグに入れた瞬間にアイテムの価格が設定されるシャード (AoP、Wolfpack など) の場合、MassPriceMove コマンドを使用して、多数の同一アイテムの価格を設定できます。

<a id="api-uo-move"></a>
### [UO.Move](JA-API-UO-Move)

[移動](JA-UO-Topic-movement)

IsMoving を介して現在の移動状態を返します: 1 - キャラクターは移動しています、0 - 移動していません。座標を受け付けず、ルート探索を開始しません。結果がゼロ以外の場合、TicksAnim を更新します。ポイントに移動するには、MoveXY、NewMoveXY、または MoveXYZ を使用します。

<a id="api-uo-movebetweentwocorners"></a>
### [UO.moveBetweenTwoCorners](JA-API-UO-moveBetweenTwoCorners)

[移動](JA-UO-Topic-movement)

The getter returns the current flag; the setter stores true/false. The Pathfinder applies it separately from moveThroughCorner when both orthogonal side cells of a diagonal are blocked.

<a id="api-uo-moveboat"></a>
### [UO.MoveBoat](JA-API-UO-MoveBoat)

[ボート](JA-UO-Topic-boats)

HS バッチ コントロール (公式クライアントのマウス コントロールと同じメカニズム、0xBF バッチ、0x33 サブコマンド) を通じてキャラクターが操縦するボートを制御します。

<a id="api-uo-moveexitondisconnect"></a>
### [UO.moveExitOnDisconnect](JA-API-UO-moveExitOnDisconnect)

[移動](JA-UO-Topic-movement)

The getter returns the current bool state; the setter normalizes to 0/1. When true, the wrapper and Pathfinder abort on disconnect. When false, out-of-game processing pauses without clearing the route, allowing later continuation after reconnection if the surrounding caller remains active.

<a id="api-uo-moveheuristicmult"></a>
### [UO.moveHeuristicMult](JA-API-UO-moveHeuristicMult)

[移動](JA-UO-Topic-movement)

The getter returns the configured non-negative weight; the setter clamps negative input to 0. MoveTo applies max(1,value). Optimized=true uses that weight in the A* remaining-distance cost; Optimized=false forces an effective value of 1 for that request.

<a id="api-uo-moveitem"></a>
### [UO.MoveItem](JA-API-UO-MoveItem)

[アイテム](JA-UO-Topic-items)

アイテムを指定されたコンテナまたは地面に移動します。

<a id="api-uo-moveitems"></a>
### [UO.MoveItems](JA-API-UO-MoveItems)

[アイテム](JA-UO-Topic-items)

指定されたタイプと色のすべてのアイテムをソース コンテナから宛先コンテナに移動します。

<a id="api-uo-moveoff"></a>
### [UO.MoveOff](JA-API-UO-MoveOff)

[移動](JA-UO-Topic-movement)

スクリプト マネージャーを介したさらなる移動を防ぎます。 CancelMove は、MoveOff と同じパスを呼び出します。後続の移動コマンドでは、MoveOn() によって解像度を復元できます。

<a id="api-uo-moveon"></a>
### [UO.MoveOn](JA-API-UO-MoveOn)

[移動](JA-UO-Topic-movement)

クライアント スクリプト マネージャーを介した移動を許可します。ルートを設定せず、キャラクターをポイントに送りません。

<a id="api-uo-moverstop"></a>
### [UO.MoverStop](JA-API-UO-MoverStop)

[移動](JA-UO-Topic-movement)

現在のクライアントの StopMoving を介したパス検索/移動を停止します。新しい目標を設定しません。

<a id="api-uo-moveturncost"></a>
### [UO.moveTurnCost](JA-API-UO-moveTurnCost)

[移動](JA-UO-Topic-movement)

The getter returns the stored non-negative cost; the setter clamps negative input to 0. Scripted A* adds this cost whenever a candidate route changes direction after the first step, preferring straighter routes as the value grows.

<a id="api-uo-movexy"></a>
### [UO.MoveXY](JA-API-UO-MoveXY)

[移動](JA-UO-Topic-movement)

現在の高さと精度許容値でキャラクターを Xdst、Ydst に移動します。最終許容値に達した場合のみ 1 を返し、それ以外の場合は 0 を返します。最適化には、ルートの次の 4 つのセルのチェックが含まれます。それがない場合は、最も近いものがチェックされます。事前に計算された A* は、障害物が変化した場合の再スケジュールに使用されます。精度は0–20 セルに制限され、Running はブール値に変換されます。これは、手動マウス クロール スライダーとは別のメカニズムです。

<a id="api-uo-movexyz"></a>
### [UO.MoveXYZ](JA-API-UO-MoveXYZ)

[移動](JA-UO-Topic-movement)

3D 点 x、y、z に移動します。 accuracyXY — 水平許容値 (0 – 20)、accuracyZ — 垂直許容値 (0 – 255)、実行中 — 実行モード。両方の許容値に達した場合にのみ 1 を返します。拡張形式では、タイムアウトはミリ秒で指定され、maxSteps はステップ数を制限します。 0 は追加の制限がないことを意味します。省略された avoidMobiles/openDoors はランタイムから継承されます。

<a id="api-uo-pmove"></a>
### [UO.PMove](JA-API-UO-PMove)

[移動](JA-UO-Topic-movement)

従来の X、Y への順次移動: 方向を選択し、1 歩進み、75 ミリ秒待機し、ポイントに到達するか、30 秒になるまで繰り返します。フル A* は使用しません。 3 引数形式では z を受け入れますが、現在の実装ではそれを使用しません。高さや障害物を考慮するには、MoveXYZ を使用します。

<a id="api-uo-predicteddirection"></a>
### [UO.PredictedDirection](JA-API-UO-PredictedDirection)

[移動](JA-UO-Topic-movement)

現在のモーション パスに基づいて、キャラクターの予測された方向を返します。

<a id="api-uo-removeearrings"></a>
### [UO.RemoveEarrings](JA-API-UO-RemoveEarrings)

[キャラクター](JA-UO-Topic-character)

イヤリングを外す

<a id="api-uo-removefigure"></a>
### [UO.RemoveFigure](JA-API-UO-RemoveFigure)

[Client UI](JA-UO-Topic-client-ui)

Removes the corresponding client-side overlay from `WorldMapGump` and from C# runtime figure state.

<a id="api-uo-removefromparty"></a>
### [UO.RemoveFromParty](JA-API-UO-RemoveFromParty)

[パーティー](JA-UO-Topic-party)

指定したモバイルをグループ（パーティ）から除外するリクエストを送信します。

<a id="api-uo-removehat"></a>
### [UO.RemoveHat](JA-API-UO-RemoveHat)

[キャラクター](JA-UO-Topic-character)

Unequip を使用して Hat レイヤーからアイテムを削除します。結果は、アイテムの可用性と操作のサーバー権限によって異なります。

<a id="api-uo-removeneckless"></a>
### [UO.RemoveNeckless](JA-API-UO-RemoveNeckless)

[キャラクター](JA-UO-Topic-character)

ネックレスを外す

<a id="api-uo-removering"></a>
### [UO.RemoveRing](JA-API-UO-RemoveRing)

[キャラクター](JA-UO-Topic-character)

Unequip を介してリングレイヤーからアイテムを削除します。

<a id="api-uo-removeuserstatic"></a>
### [UO.RemoveUserStatic](JA-API-UO-RemoveUserStatic)

[ワールドと幾何学](JA-UO-Topic-world-geometry)

ID に基づいてカスタム静的オブジェクトをローカル マップ データから削除します。

<a id="api-uo-specmove"></a>
### [UO.Specmove](JA-API-UO-Specmove)

[戦闘](JA-UO-Topic-combat)

1 つのステップを送信します: AND 7 によって正規化された方向、オプションの実行により実行が可能になります。これは座標へのルートを構築しているわけではありません。

<a id="api-uo-step"></a>
### [UO.Step](JA-API-UO-Step)

[移動](JA-UO-Topic-movement)

Queues the movement request and waits for the ACK/DENY associated with that exact sequence, returning the runtime movement result code.

<a id="api-uo-stepq"></a>
### [UO.StepQ](JA-API-UO-StepQ)

[移動](JA-UO-Topic-movement)

Queues one movement request through PlayerMobile.Walker and returns the real walk sequence/request identifier without waiting for acknowledgement.

<a id="api-uo-stopboat"></a>
### [UO.StopBoat](JA-API-UO-StopBoat)

[ボート](JA-UO-Topic-boats)

キャラクターが運転するボートを停止します。
