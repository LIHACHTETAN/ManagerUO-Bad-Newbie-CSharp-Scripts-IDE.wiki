# UO.MoveXY

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

5 つの必須パラメータを指定してキャラクターを X/Y に移動し、結果を待ちます。

## 正確な構文

```text
UO.MoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any) -> Any
```

## パラメーター

- `Xdst` — 目的地のワールド座標 X、0..65535。これは serial ではなく、ガンプ内のポジションでもありません。
- `x` — 目的地のワールド座標 X、0..65535。これは serial ではなく、ガンプ内のポジションでもありません。
- `Ydst` — 目的地のワールド座標 Y、0..65535。
- `y` — 目的地のワールド座標 Y、0..65535。
- `Optimized` — TRUE - 転送パスを検索および確認する通常モード。 FALSE - ヒューリスティックと最近接ステップのチェックを削減します。 FALSE は障害物回避を無効にしません。
- `Accuracy` — セル内の X および Y の許容値: 両方の偏差がその範囲内に収まる必要があります。値は 0..20 の範囲に制限されます。 0 には正確な X/Y が必要です。
- `Running` — TRUE/1 - リクエストの実行、FALSE/0 - ステップ。サーバー動作の遅延は継続します。速度倍率ではありません。

## 戻り値

Integer 1 - チェックの最後に、キャラクターはチャレンジ前にすでにそこにいたときを含め、指定された許容範囲 X/Y/Z 内にあります。 Integer 0 - 無効な座標、起動失敗、未到達ポイント、またはトリガーされた停止条件。これはステップ数や serial ではありません。緊急キャンセルの場合は、通常の0を返さずに手続きを中止します。

論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

## 動作

- 完全なルート A* は、最初のステップの前、クライアント更新間の短い部分で構築されます。 Optimized=TRUE の場合、パスの次の 4 セルがチェックされます。 FALSE - 最寄りのステップ。これはすでに計算された経路のチェックであり、ルート全体の距離やマウスを動かしたときの迂回スライダーではありません。
- DenyWalk サーバーの障害または新しい障害物により、ステップのキューが完了した後に現在の位置からの再計算が要求されます。繰り返しの数と再計算の頻度は制限されています。パスがない場合は、0 で移動を終了することができます。
- ルートは、それを開始したプロシージャに属します。その緊急停止により、残りの自動パスがキャンセルされます。別の実行またはユーザーがすでにルートを置き換えている場合、前の所有者をキャンセルしても新しいルートには影響しません。すでに送信されたステップは呼び出されません。
- SetBadLocation および SetBadObject は、ルートの開始時に現在の runtime の禁止事項のスナップショットとして適用されます。これらは内部の再計算中に保存されます。リストを変更またはクリアすると、すでに進行中のルートが上書きされるのではなく、次のルートに影響します。
- リクエストを受け入れた後、呼び出しはスクリプト スレッドで待機します。初期検索と再計算は、ゲーム ストリーム上で部分的に実行されます。最大 32 ノード拡張と部分あたり約 1 ミリ秒のソフト バジェットです。 1 回の複雑な細胞チェックやカード読み取りでは、この予算を超える場合があります。部分の間では、クライアントは更新を続けます。完全な検索制限は 10000 ノードのままです。
- timeout はリクエストが受け入れられた後にカウントされ、その後の検索と再計算の部分が含まれます。 stopOnStuck は、動作中の検索をスタック文字とはみなしません。計画が完了すると、位置の変更は再度考慮されません。最後の 1/0 は、パスの準備状況だけでなく、実際の座標をチェックします。
- 結果にはクライアントのローカル位置が考慮されます。その後のサーバー修正はまだ可能です。異なるルーチンから競合する移動コマンドを実行すると、キャラクターの全体的なルートが変更されます。
- moveCheckStamina、moveExitOnDisconnect、moveOpenDoor、moveThroughCorner、moveThroughNPC、moveHeuristicMult、moveTurnCost、moveBetweenTwoCorners の設定はパフォーマンスに影響します。明示的な avoidMobiles/openDoors は、この呼び出しに対応する値をオーバーライドします。
- 結果 0 は正確な原因を示していません。座標、接続、スタミナ、ログを確認します。 WAIT と試行回数の制限なしで、動きを際限なく繰り返さないでください。
- ターゲット Z は呼び出し時に取得され、許容誤差 Z=255。追加の制限については、NewMoveXY を使用します。高さを選択します - MoveXYZ。
- 実際の bridge は要求番号、プレイヤー／Pathfinder／マップのインスタンスとマップ番号を保存します。新しい要求、コンテキスト変更、最終的な失敗では 0 を返し、座標読み取りと最後の callback 後にも確認します。Timeout、maxSteps、callback=0 は保存した要求だけを停止し、別の新しい経路は取り消しません。復旧が続く一時的な Blocked は所有を保って待機します。IApiMovementOwnershipBridge のない外部 legacy bridge は互換機構を維持します。
- 共通 Pathfinder は、現在の要求の移動歩行が拒否された場合だけ、有向 X/Y/Z 辺の一時除外を最大 8 件、2000 ミリ秒保存します。回転、不明な sequence、再同期、古い要求や別の要求からは作りません。新たな外部要求やマップ／プレイヤーのコンテキスト無効化で消去します。読み込まれた地形から迂回を探しますが、サーバーの全障害を把握するものではありません。プレイヤーの X/Y/Z に進展がなければ内部再計算は最大 8 回、間隔は最低 40 ミリ秒です。完全な経路がない場合や上限で経路が終了し、送信済み歩行の処理後に座標タスクも終了します。mobile Follow は待機後に再試行できます。

### 内部関数: 呼び出しから結果まで

以下は実際のクライアント チェーンです。これは内部 C# 関数の説明であり、追加の BASIC コマンドの説明ではありません。 GoToPoint および AfterStep を含むトリガー関数の例は、「例」セクションで完全に宣言されています。

#### 1. ExecuteClientApiCompatibility

MoveXY ブランチは、5 つの引数 X/Y/Optimized/Accuracy/Running を解析します。ローカル関数 MoveTo は、現在の Z および accuracyZ=255 を持つ MoveToCanonical にそれらを指示します。

準備した値をMoveToCanonicalに転送します。これは内部 C# メソッドです。その名前は、UO コマンドとして呼び出すことはできません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. MoveToCanonical

MoveTo の受け付け後、MoveToCanonical が LastMovementRequestId を読みます。IsMovementRequestCurrent は番号と保存したコンテキストを確認し、復旧中と Completed は有効、最終 Blocked／Cancelled／Invalidated は無効です。StopMovementRequest は StopAutoWalkIfRequestGeneration の前に番号とコンテキストを確認します。既に到達していれば新要求は作りません。

実際の bridge は要求番号、プレイヤー／Pathfinder／マップのインスタンスとマップ番号を保存します。新しい要求、コンテキスト変更、最終的な失敗では 0 を返し、座標読み取りと最後の callback 後にも確認します。Timeout、maxSteps、callback=0 は保存した要求だけを停止し、別の新しい経路は取り消しません。復旧が続く一時的な Blocked は所有を保って待機します。IApiMovementOwnershipBridge のない外部 legacy bridge は互換機構を維持します。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `MoveToCanonical`.

#### 3. MoveTo

Invoke 経由でスクリプト スレッドからゲーム スレッドにパラメータを渡します。スナップショット SetBadLocation/SetBadObject を作成し、Pathfinder.WalkTo を呼び出し、所有者キャンセルのためのルート生成を記憶します。

WalkTo がルートを受け入れた場合は 1 を返し、それ以外の場合は 0 を返します。これは中間結果です。チーム自体はまだ完成を待っており、目標を確認しています。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `MoveTo`.

#### 4. WalkTo

ターゲット、許容範囲、歩く/走る、ドア/コーナー/キャラクターのルール、コスト、禁止事項を受け入れます。欠落、麻痺、スタミナ不足を拒否します。前のルートを停止し、検索をクリアし、開始を選択し、パラメータを保存します。

スクリプト、インターフェイス、フォロワー、サーバー リクエストからの呼び出しには incremental が含まれます。BeginPathSearch は検索を準備し、AdvancePathSearch は最初の部分を実行します。 true は、受け入れられた保留中の検索を示す場合があります。移動は完全な旅の後にのみ始まります。古い同期モード C# は、ネイティブ PluginHost との互換性のために残されています。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `WalkTo`.

#### 5. ResetSearchNodes

議論はありません。使用されているノード、オープン/クローズ状態インデックス、優先キュー、空きスロット、パス長をリセットします。

戻り値はありません。すでに割り当てられているノード オブジェクトは再利用されます。これによりメモリの再割り当てが減少しますが、スループットは変わりません。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `ResetSearchNodes`.

#### 6. SetSearchStart

議論はありません。 GetEndPosition - すでにキューに入れられているステップ後の位置と現在の方向を取得します。

開始 X/Y/Z/方向と地図を保存します。 ProcessAutoWalk を再計算するときは、まずキューが空くまで待機します。部分間で開始位置や地図が変更された場合は、現在の位置から再検索が開始されます。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `SetSearchStart`.

#### 7. FindPath

maxNodes を受け入れます。同期互換ラッパー: BeginPathSearch を呼び出し、完了するまで AdvancePathSearch を呼び出します。基本的なクライアント呼び出しは、ProcessAutoWalk を通じてチャンクを使用し、このラッパーを呼び出しません。

true - フルパスが構築されます。 false - パスが制限内に見つかりません。この C# モードは、1 回の呼び出しで検索全体を実行でき、既存のネイティブ プラグイン コントラクト用に保存されます。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `FindPath`.

#### 8. BeginPathSearch

一般的なmaxNodesを受け入れます。結果フラグをクリアし、X/Y/Z/方向で開始ノードを作成し、スコアを設定して、現在の検索位置を保存します。

戻り値はありません。ステータスはpendingになります。開始点がすでに X/Y/Z 許容範囲内にある場合は、1 ポイント パスと成功状態がすぐに保存されます。ここではモーション パケットは送信されません。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `BeginPathSearch`.

#### 9. AdvancePathSearch

引数なし: 保存された検索を続行します。ノードの最大値 32 から OpenNodes/FindCheapestNode まで拡張します。約 1 ミリ秒後、展開の間に戻り、次の更新のためにキュー、親、および現在のノードを残します。

ターゲットを取得するときは、先頭を含む Parent に沿ったフル パスが復元され、成功とマークされます。キューまたは合計制限がなくなると、失敗としてマークされます。完了するまで pending を残します。時間配分は緩やかです。ジオメトリの現在の拡張と読み取りが最初に終了します。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `AdvancePathSearch`.

#### 10. OpenNodes

現在の PathNode を受け入れます。 CanWalk を通じて 8 方向を試します。チェックによって、要求された方向ではなく方向が変更された場合、そのような近隣ノードは追加されません。

有効なネイバーの場合は、AddNodeToList を呼び出します。 true は、少なくとも 1 つの追加でオーバーフローが報告されなかったことを意味します。これは最終目標を達成する兆候ではありません。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `OpenNodes`.

#### 11. CanWalk

リンク経由で方向と X/Y/Z を受け入れます。 GetNewXY は隣接するセルを選択します。 CalculateNewZ は高さとオブジェクトをチェックし、対角線の角度ルールを考慮します。

bool 開存性を返し、方向/座標を変更できます。したがって、OpenNodes と ValidatePathLookahead は、true だけでなく、必要な方向と点との一致もチェックします。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CanWalk`.

#### 12. GetNewXY

数値方向、X および Y を参照により受け入れます。方向テーブルに従い、1セル分のオフセットを加算します。

X/Y を変更します。サーバーには何も送信せず、高さや障害物もチェックしません。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `GetNewXY`.

#### 13. CalculateNewZ

参照および方向によって宛先 X/Y、ソース Z を受け入れます。適用されたセル禁止とキャラクター モード (ノーマル、デッド/GM、フライング、またはタツノオトシゴ) を考慮します。 CalculateMinMaxZ はリフト境界を計算し、CreateItemList は表面と障害物を収集します。

許容クリアランスと表面をチェックし、成功した場合は、適切な Z を書き込み、true を返します。 false は、ローカル パスが許可されていないことを意味します。サーバーには追加のルールがある場合があります。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CalculateNewZ`.

#### 14. CalculateMinMaxZ

基準の高さの境界、座標/高さ、方向、および動作モードを取得します。初期セル、サーフェス、ブリッジに基づいて、ステップの下限と上限を明確にします。

計算された上限を返し、引数 minZ/maxZ を更新します。ソース ジオメトリがない場合は、0 を返します。これは補助的なジオメトリ計算であり、階数や既製のモーション コマンドではありません。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CalculateMinMaxZ`.

#### 15. CreateItemList

再利用可能なリスト PathObject、セルおよび移動モードを取得します。地面、静的および積載されたアイテム/キャラクターを、高さと通路、表面、橋梁、および斜めのフラグとともに収集します。

false — ソース セルがマップから取得されませんでした。 true - 収集が完了し、リストの内容が個別にチェックされます。フィルターはキャラクター フラグ、tiledata、通路の設定、ドアの開口部によって異なります。この関数は、未知のサーバー世界全体をロードするわけではありません。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CreateItemList`.

#### 16. NodeKey

X/Y/Zと方向を受信します。辞書とセットの状態キーを生成します。

ターン価格がゼロ以外の場合、方向をオンにします。それ以外の場合、キーの方向は 0 です。このようにして、将来の回転ペナルティが異なる同一の座標が誤って結合されることはありません。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `NodeKey`.

#### 17. MovementCost

親ノード、新しいステップ方向、およびエッジ タイプを取得します。スクリプトの場合、直接ステップは 10、対角ステップは 14 です。方向が変わった場合は、WalkToから100000内に限定してmoveTurnCostを追加します。

1 つのエッジのコストを返します。これらは内部の重量単位であり、ミリ秒、すでに歩いた歩数、走行速度ではありません。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `MovementCost`.

#### 18. GetGoalDistCost

候補点を取得します。 dx=max(0,abs(goalX-X)-accuracy)、dy=max(0,abs(goalY-Y)-accuracy)。整数除算と上限を含むスクリプト h=(10*max(dx,dy)+4*min(dx,dy))*multiplier/100 の場合。

Optimized=TRUE の場合、moveHeuristicMult が使用されます (デフォルトは 93、最小値は 1)。 FALSEでは1が使用されます。高さは、このヒューリスティックに追加されるのではなく、ターゲットと通過可能性を選択するときにチェックされます。値が 100 より大きい場合、最適コストは保証されなくなります。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `GetGoalDistCost`.

#### 19. AddNodeToList

リストのタイプ、方向、X/Y/Z、親、およびエッジのタイプを取得します。閉じた状態は再追加されません。オープン状態の場合、低コストの g のままになります。新しいスロットの場合は、スロットを割り当てるか再利用します。閉じられると、データを安定した閉じられたノードに転送します。

Parent および f=g+h を保存し、キューに優先度を追加します。十分なスペースがない場合は、インデックス -1 を返します。辞書/セットは、10000 セルに対する線形検索を置き換えます。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `AddNodeToList`.

#### 20. FindCheapestNode

スロットの値が切り下げられるか再利用された後に古いエントリをスキップして、キューから最小優先順位を取得します。現在のステータスインデックスを確認します。

ノードを閉じます。目標が達成されたことを示すのは今だけです。閉じたノードまたは -1 のインデックスを返します。近隣の中からターゲットを見つけるだけでは、最適なルートを選択するのに十分ではありません。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `FindCheapestNode`.

#### 21. ValidatePathLookahead

パス インデックスと予測位置 X/Y/Z を受け入れます。 Optimized=TRUE で次のセルの 4 までをチェックし、FALSE で 1 つずつ CanWalk を順番に呼び出します。

true - チェックされたすべての方向と X/Y/Z は計画と一致しました。 false - 再計算が必要です。これは、ターゲット全体の範囲を制限するのではなく、すでに構築されたパスの一部をテストします。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `ValidatePathLookahead`.

#### 22. NotifyWalkDenied

キューを消去する前に保存した StepInfo を受け取ります。現在の要求、同じプレイヤー／マップの拒否された移動歩行だけが、有向 XYZ 辺を最大 8 件の一覧に 2000 ミリ秒追加します。AutoWalking の場合に _replanRequested を設定し、探索や歩行送信は後で行います。

```csharp
if (AutoWalking)
    _replanRequested = true;
```

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `NotifyWalkDenied`.

#### 23. RebuildPathFromCurrentPosition

プレイヤー不在、または X/Y/Z の進展なしに 8 回試行した場合は拒否します。目標と規則を維持して探索をリセットし、始点を更新、カウンターを増加し、次の再計算を最低 40 ミリ秒遅らせます。true は分割探索の受け付けで完全経路ではなく、false は再構築や同期探索の失敗です。

true は分割探索の受け付けで完全経路ではなく、false は再構築や同期探索の失敗です。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `RebuildPathFromCurrentPosition`.

#### 24. ProcessAutoWalk

キャラクターの存在、接続/スタミナ、スタートとマップの関連性を確認します。再計算するときは、キューの終わりと cooldown を待ちます。不完全な検索の一部を実行します。パスの準備ができるまで、ステップは送信されません。次に、制限 Walker を尊重し、インデックスを GetEndPosition に合わせて、ValidatePathLookahead を呼び出します。

openDoors が TryOpenDoor を介して次のドアを開けようとすると、Player.Walk が実行されます。ローカル ステップの失敗により、再計算が要求されます。このプロシージャは、更新中にクライアントによって呼び出されます。パケット送信の無限ループが発生することはありません。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `ProcessAutoWalk`.

#### 25. StopAutoWalk

自動パス、不完全探索の停止、世代変更、パラメータ、禁止、再計算フラグのクリアを行います。それ以降の更新では、キャンセルされた検索を再開することはできません。

すでにサーバーに送信されたステップはリコールされません。したがって、リクエストの停止はポジションの即時ロールバックにはなりません。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `StopAutoWalk`.

#### 26. StopAutoWalkIfGeneration

保存されているルート世代番号を取得します。

世代が一致する場合のみパスを停止します。古いスクリプトをキャンセルしても、他の所有者の新しいルートはキャンセルされません。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `StopAutoWalkIfGeneration`.

#### 27. IsMovementRequestCurrent

MoveTo の受け付け後、MoveToCanonical が LastMovementRequestId を読みます。IsMovementRequestCurrent は番号と保存したコンテキストを確認し、復旧中と Completed は有効、最終 Blocked／Cancelled／Invalidated は無効です。StopMovementRequest は StopAutoWalkIfRequestGeneration の前に番号とコンテキストを確認します。既に到達していれば新要求は作りません。

実際の bridge は要求番号、プレイヤー／Pathfinder／マップのインスタンスとマップ番号を保存します。新しい要求、コンテキスト変更、最終的な失敗では 0 を返し、座標読み取りと最後の callback 後にも確認します。Timeout、maxSteps、callback=0 は保存した要求だけを停止し、別の新しい経路は取り消しません。復旧が続く一時的な Blocked は所有を保って待機します。IApiMovementOwnershipBridge のない外部 legacy bridge は互換機構を維持します。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `IsMovementRequestCurrent`.

#### 28. StopMovementRequest

MoveTo の受け付け後、MoveToCanonical が LastMovementRequestId を読みます。IsMovementRequestCurrent は番号と保存したコンテキストを確認し、復旧中と Completed は有効、最終 Blocked／Cancelled／Invalidated は無効です。StopMovementRequest は StopAutoWalkIfRequestGeneration の前に番号とコンテキストを確認します。既に到達していれば新要求は作りません。

実際の bridge は要求番号、プレイヤー／Pathfinder／マップのインスタンスとマップ番号を保存します。新しい要求、コンテキスト変更、最終的な失敗では 0 を返し、座標読み取りと最後の callback 後にも確認します。Timeout、maxSteps、callback=0 は保存した要求だけを停止し、別の新しい経路は取り消しません。復旧が続く一時的な Blocked は所有を保って待機します。IApiMovementOwnershipBridge のない外部 legacy bridge は互換機構を維持します。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `StopMovementRequest`.

ここでの最適化には、優先キュー、状態インデックス、ノードの再利用、近くのセルのチェック、限定的な再計算など、特定の意味があります。サーバーが許可する速度は向上しません。手動でマウスを動かすためのトラバーサル スライダーは、別のメカニズムです。 Optimized および moveHeuristicMult は、これらのスライダーを置き換えません。


## 使用例

### 徒歩の正確な地点

```vb
# 徒歩の正確な地点
#
# 5 つの必須パラメータを指定してキャラクターを X/Y に移動し、結果を待ちます。
#
# Integer 1 - チェックの終了時に、文字は指定された許容値 X/Y/Z 内にあります。
# 電話をかける前にすでにそこにいました。 Integer 0 - 無効な座標、起動失敗、未到達点
# またはトリガーされた停止条件。これはステップ数や serial ではありません。緊急キャンセルの場合
# 通常は 0 を返す代わりに、プロシージャが中止されます。

SUB Main()
    # Xdst - 東に 2 つのセル。 Ydstは変化しません。
    # Optimized=TRUE、Accuracy=0、Running=FALSE。呼び出しは完了すると結果を返します。

    VAR ok = UO.MoveXY(UO.GetX() + 2, UO.GetY(), TRUE, 0, FALSE)
    UO.Print(STR(ok))
END SUB
```

**パラメーターと実行の説明:**

- Xdst - 東に 2 つのセル。 Ydstは変化しません。
- Optimized=TRUE、Accuracy=0、Running=FALSE。呼び出しは完了すると結果を返します。

### 対象物に近づく

```vb
# 対象物に近づく
#
# 5 つの必須パラメータを指定してキャラクターを X/Y に移動し、結果を待ちます。
#
# Integer 1 - チェックの終了時に、文字は指定された許容値 X/Y/Z 内にあります。
# 電話をかける前にすでにそこにいました。 Integer 0 - 無効な座標、起動失敗、未到達点
# またはトリガーされた停止条件。これはステップ数や serial ではありません。緊急キャンセルの場合
# 通常は 0 を返す代わりに、プロシージャが中止されます。

SUB Main()
    # Xdst/Ydst は選択したオブジェクトから読み取られます。それは世界のオブジェクトでなければならず、内部のオブジェクトではありません
    # コンテナ。
    # Accuracy=1 を指定すると、近くに立つことができます。 Running=TRUE。高さはこの課題に限定されません。

    IF UO.Exists('lasttarget') THEN
        VAR ok = UO.MoveXY(UO.GetX('lasttarget'), UO.GetY('lasttarget'), TRUE, 1, TRUE)
        UO.Print('Approach result: ' + STR(ok))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- Xdst/Ydst は選択したオブジェクトから読み取られます。それはコンテナ内のオブジェクトではなく、ワールドのオブジェクトである必要があります。
- Accuracy=1 を指定すると、近くに立つことができます。 Running=TRUE。高さはこの課題に限定されません。

### 最小耐久力を一時的に設定

```vb
# 最小耐久力を一時的に設定
#
# 5 つの必須パラメータを指定してキャラクターを X/Y に移動し、結果を待ちます。
#
# Integer 1 - チェックの終了時に、文字は指定された許容値 X/Y/Z 内にあります。
# 電話をかける前にすでにそこにいました。 Integer 0 - 無効な座標、起動失敗、未到達点
# またはトリガーされた停止条件。これはステップ数や serial ではありません。緊急キャンセルの場合
# 通常は 0 を返す代わりに、プロシージャが中止されます。

SUB Main()
    # ターゲットの 1445/1690 を独自のものに置き換えます。耐久性のしきい値は 6 番目の設定ではなく、別の設定によって設定されます。
    # パラメータ MoveXY。
    # 正常復帰後は元の値に戻ります。緊急中断の場合
    # それ以降の行は実行されません。

    VAR previous = UO.moveCheckStamina()
    UO.moveCheckStamina(15)
    VAR ok = UO.MoveXY(1445, 1690, TRUE, 0, FALSE)
    UO.moveCheckStamina(previous)
    UO.Print(STR(ok))
END SUB
```

**パラメーターと実行の説明:**

- ターゲットの 1445/1690 を独自のものに置き換えます。耐久性のしきい値は、6 番目のパラメーター MoveXY ではなく、別の設定によって設定されます。
- 正常復帰後は元の値に戻ります。アボートが発生した場合、それ以降の行は実行されません。

## 標準の移動速度

1 歩の最小間隔：徒歩時は歩行 400 ms、走行 200 ms。騎乗時は歩行 200 ms、走行 100 ms。

これはクライアントの標準制限であり、シャードの設定を自動検出した値ではありません。サーバーの速度モードと飛行は別途考慮されます。スクリプトのタイマーは移動を遅くできますが、この制限を下回ることはできません。

単歩、経路、Follow、マウス／キーボード、地図はキャラクターの移動キューを共有します。経路変更、方向転換、サーバーの位置補正でも、移動要求後に残っている待機時間は消えません。フレームが遅れても高速な連続送信で埋め合わせません。確認待ち、障害物、接続不良で移動が遅くなることがあります。

---

[ru](API-UO-MoveXY) · [en](API-UO-MoveXY-en) · [uk](API-UO-MoveXY-uk) · [de](API-UO-MoveXY-de) · [fr](API-UO-MoveXY-fr) · [it](API-UO-MoveXY-it) · [es](API-UO-MoveXY-es) · [zh-tw](API-UO-MoveXY-zh-tw) · [ja](API-UO-MoveXY-ja) · [ko](API-UO-MoveXY-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
