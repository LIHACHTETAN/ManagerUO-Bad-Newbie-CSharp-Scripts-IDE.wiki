# UO.MoveXYZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

別々の水平許容値と垂直許容値を使用して、キャラクターをワールド内の点に移動します。

## 正確な構文

```text
UO.MoveXYZ(x:Any, y:Any, z:Any, accuracyXY:Any, accuracyZ:Any, running:Any) -> Integer
UO.MoveXYZ(x:Any, y:Any, z:Any, accuracyXY:Any, accuracyZ:Any, running:Any, timeout:Any) -> Integer
UO.MoveXYZ(x:Any, y:Any, z:Any, accuracyXY:Any, accuracyZ:Any, running:Any, timeout:Any, maxSteps:Any) -> Integer
UO.MoveXYZ(x:Any, y:Any, z:Any, accuracyXY:Any, accuracyZ:Any, running:Any, timeout:Any, maxSteps:Any, avoidMobiles:Any) -> Integer
UO.MoveXYZ(x:Any, y:Any, z:Any, accuracyXY:Any, accuracyZ:Any, running:Any, timeout:Any, maxSteps:Any, avoidMobiles:Any, openDoors:Any) -> Integer
```

## パラメーター

- `x` — 必須 Integer: 現在のマップ上の目的地のワールド座標 X、0..65535。ガンプコーデではありません。
- `y` — 必須 Integer: 現在のマップ上の目的地のワールド座標 Y、0..65535。
- `z` — 必須 Integer: ターゲット ワールドの高さ -128..127。これは階数ではなく表面の高さです。
- `accuracyXY` — 必須 Integer。セル内の X および Y の許容値: 両方の偏差がその範囲内に収まる必要があります。値は 0..20 の範囲に制限されます。 0 には正確な X/Y が必要です。
- `accuracyZ` — 必須 Integer。高さの許容差: abs (実際の Z - 必須 Z)、0..255 によって制限されます。ゼロには正確な高度が必要です。 255 は、実質的に Z の制限を無効にします。
- `running` — 必須のブール値フラグ。 TRUE/1 - リクエストの実行、FALSE/0 - ステップ。サーバー動作の遅延は継続します。速度倍率ではありません。
- `timeout` — オプションのタイムアウト制限 (ミリ秒単位)。引数 0 が欠落しており、負の値は、この追加制限がないことを示します。カウントダウンは、ルートの実行が受け入れられた後に始まります。これは、ルートの準備に伴う通話全体の継続時間に対する厳密な制限ではありません。
- `maxSteps` — ネットワーク パケットではなく、観測された位置の変化に対するオプションの制限。 0/ネガティブ/不在 - この制限なし。ポーリング間にいくつかのステップが存在する可能性があるため、これは正確なセルカウンターではありません。
- `avoidMobiles` — オプションのフラグ: TRUE は、カウントされた文字の通過を禁止します。 FALSE は試行を許可します。引数を指定しないと、moveThroughNPC が使用されます。サーバーは依然としてアクセスを拒否する可能性があります。
- `openDoors` — 途中でドアを開けるためのオプションのフラグ。引数を指定しないと、moveOpenDoor が使用されます。 TRUE では、ロックされたドアへのアクセスは提供されません。

## 戻り値

Integer 1 - チェックの最後に、キャラクターはチャレンジ前にすでにそこにいたときを含め、指定された許容範囲 X/Y/Z 内にあります。 Integer 0 - 無効な座標、起動失敗、未到達ポイント、またはトリガーされた停止条件。これはステップ数や serial ではありません。緊急キャンセルの場合は、通常の0を返さずに手続きを中止します。

論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

## 動作

- 動作方法、ステップ 1: 座標、設定された接続および耐久条件を確認します。キャラクターがすでに accuracyXY および accuracyZ 内にある場合は、新しいルートなしですぐに 1 を返します。
- ステップ 2: 路面の高さ、障害物、および選択された通過条件を考慮して、現在の地図上にルートを構築します。 Optimized モードは、ここのコマンド内で有効になっています。このようなパラメータを MoveXYZ に渡す必要はありません。
- ステップ 3: ルートに沿ってウォーキングまたはランニングを開始し、現在の手順の結果を待ちます。呼び出しの後の行は、呼び出しが完了した後に実行されます。クライアント インターフェイスは引き続き動作します。
- ステップ 4: ステップが失敗するか、新しい障害物が発生した場合、クライアントは現在の位置からルートを再計算できます。試みには限界があります。タイムアウトが発生した場合、またはターゲット外での移動が観察される限界に達した場合、移動は 0 で停止します。
- ステップ 5: 動作終了後、実際の動作と比較します。 X/Y/Z 目的を持ったクライアント。同時に必要 abs(X-x)<=accuracyXY, abs(Y-y)<=accuracyXY そして abs(Z-z)<=accuracyZ。たとえば、次のような目的のために 1279/540/20 公差あり 1 そして 2 フィット X=1278..1280, Y=539..541, Z=18..22.
- 最小形式には 6 つの引数: UO.MoveXYZ(1279,540,20,1,2,TRUE) が含まれます。追加の引数は、timeout、maxSteps、avoidMobiles、openDoors の順序で右側に追加されます。 openDoors を指定するには、以前のポジションも転送する必要があります。カンマ間の空白はサポートされていません。
- NewMoveXY との違い: MoveXYZ は 3 番目の引数としてターゲットの高さを受け取ります。 NewMoveXY には Optimized の 3 番目の引数があります。そこで高度を移動することはできません。このruntimeではMoveXYZからCallbackが抜けています。
- ルートは、それを開始したプロシージャに属します。その緊急停止により、残りの自動パスがキャンセルされます。別の実行またはユーザーがすでにルートを置き換えている場合、前の所有者をキャンセルしても新しいルートには影響しません。すでに送信されたステップは呼び出されません。
- SetBadLocation および SetBadObject は、ルートの開始時に現在の runtime の禁止事項のスナップショットとして適用されます。これらは内部の再計算中に保存されます。リストを変更またはクリアすると、すでに進行中のルートが上書きされるのではなく、次のルートに影響します。
- リクエストを受け入れた後、呼び出しはスクリプト スレッドで待機します。初期検索と再計算は、ゲーム ストリーム上で部分的に実行されます。最大 32 ノード拡張と部分あたり約 1 ミリ秒のソフト バジェットです。 1 回の複雑な細胞チェックやカード読み取りでは、この予算を超える場合があります。部分の間では、クライアントは更新を続けます。完全な検索制限は 10000 ノードのままです。
- timeout はリクエストが受け入れられた後にカウントされ、その後の検索と再計算の部分が含まれます。 stopOnStuck は、動作中の検索をスタック文字とはみなしません。計画が完了すると、位置の変更は再度考慮されません。最後の 1/0 は、パスの準備状況だけでなく、実際の座標をチェックします。
- 結果にはクライアントのローカル位置が考慮されます。その後のサーバー修正はまだ可能です。異なるルーチンから競合する移動コマンドを実行すると、キャラクターの全体的なルートが変更されます。
- moveCheckStamina、moveExitOnDisconnect、moveOpenDoor、moveThroughCorner、moveThroughNPC、moveHeuristicMult、moveTurnCost、moveBetweenTwoCorners の設定はパフォーマンスに影響します。明示的な avoidMobiles/openDoors は、この呼び出しに対応する値をオーバーライドします。
- 結果 0 は正確な原因を示していません。座標、接続、スタミナ、ログを確認します。 WAIT と試行回数の制限なしで、動きを際限なく繰り返さないでください。
- 実際の bridge は要求番号、プレイヤー／Pathfinder／マップのインスタンスとマップ番号を保存します。新しい要求、コンテキスト変更、最終的な失敗では 0 を返し、座標読み取りと最後の callback 後にも確認します。Timeout、maxSteps、callback=0 は保存した要求だけを停止し、別の新しい経路は取り消しません。復旧が続く一時的な Blocked は所有を保って待機します。IApiMovementOwnershipBridge のない外部 legacy bridge は互換機構を維持します。
- 共通 Pathfinder は、現在の要求の移動歩行が拒否された場合だけ、有向 X/Y/Z 辺の一時除外を最大 8 件、2000 ミリ秒保存します。回転、不明な sequence、再同期、古い要求や別の要求からは作りません。新たな外部要求やマップ／プレイヤーのコンテキスト無効化で消去します。読み込まれた地形から迂回を探しますが、サーバーの全障害を把握するものではありません。プレイヤーの X/Y/Z に進展がなければ内部再計算は最大 8 回、間隔は最低 40 ミリ秒です。完全な経路がない場合や上限で経路が終了し、送信済み歩行の処理後に座標タスクも終了します。mobile Follow は待機後に再試行できます。

### 内部関数: 呼び出しから結果まで

以下は実際のクライアント チェーンです。これは内部 C# 関数の説明であり、追加の BASIC コマンドの説明ではありません。 GoToPoint および AfterStep を含むトリガー関数の例は、「例」セクションで完全に宣言されています。

#### 1. CompactMoveXYZ

明示的なターゲット Z を使用して 6..10 引数を解析します。内部にはOptimizedが含まれています。このフォームには文字列 callback がありません。

準備した値をMoveToCanonicalに転送します。これは内部 C# メソッドです。その名前は、UO コマンドとして呼び出すことはできません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactMoveXYZ`.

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

### 同じ高さにある隣接セル

```vb
# 同じ高さにある隣接セル
#
# 別々の水平許容値と垂直許容値を使用して、キャラクターをワールド内の点に移動します。
#
# Integer 1 - チェックの終了時に、文字は指定された許容値 X/Y/Z 内にあります。
# 電話をかける前にすでにそこにいました。 Integer 0 - 無効な座標、起動失敗、未到達点
# またはトリガーされた停止条件。これはステップ数や serial ではありません。緊急キャンセルの場合
# 通常は 0 を返す代わりに、プロシージャが中止されます。

SUB Main()
    # x/y/z - ターゲットポイント。 accuracyXY=0 および accuracyZ=0 には正確な位置が必要です。
    # running=FALSE - 歩いています。隣接するサーフェスの高さが異なる場合、結果は 0 になる可能性があります。

    VAR ok = UO.MoveXYZ(UO.GetX() + 1, UO.GetY(), UO.GetZ(), 0, 0, FALSE)
    UO.Print(STR(ok))
END SUB
```

**パラメーターと実行の説明:**

- x/y/z - ターゲットポイント。 accuracyXY=0 および accuracyZ=0 には正確な位置が必要です。
- running=FALSE - 歩いています。隣接するサーフェスの高さが異なる場合、結果は 0 になる可能性があります。

### 希望の高さのポイントにアプローチし、結果を確認します

```vb
# 希望の高さのポイントにアプローチし、結果を確認します
#
# 別々の水平許容値と垂直許容値を使用して、キャラクターをワールド内の点に移動します。
#
# Integer 1 - チェックの終了時に、文字は指定された許容値 X/Y/Z 内にあります。
# 電話をかける前にすでにそこにいました。 Integer 0 - 無効な座標、起動失敗、未到達点
# またはトリガーされた停止条件。これはステップ数や serial ではありません。緊急キャンセルの場合
# 通常は 0 を返す代わりに、プロシージャが中止されます。

SUB Main()
    # 準備: キャラクターがゲーム内に存在し、ポイントが現在のマップ上に存在する必要があります。
    # 1279/540/20 - トレーニング座標: 実際の高度を含む、アクセス可能なポイントに置き換えます。
    # 表面。
    # 1。 destinationX=1279 — 最初の引数、ターゲットのワールド座標 X。
    # 2。 destinationY=540 — 2 番目の引数、ターゲットのワールド座標 Y。
    # 3。 destinationZ=20 - 3 番目の引数、高さ。チームは通路または階段を見つけなければなりません。
    # 値 20 自体はフロアに転送されません。
    # 4。 accuracyXY=1 を使用すると、各水平方向に沿って 1 つのセル内で終了できます。
    # コーディネート。斜めに隣接するセルも適しています。
    # 5。 accuracyZ=2 では、18 から 22 までの高さを許可します。別のフロアで X/Y と一致します
    # 成功するには十分ではありません。
    # 6。 running=TRUE リクエストが実行中です。歩行の場合は、TRUE を FALSE に置き換えます。
    # 7。 timeout=8000 は、ルート開始後の待機時間を 8 秒に制限します。後
    # この間、移動はまだ進行中ですが、コマンドは移動を停止し、0 を返します。
    # 8。 maxSteps=100 は、通知される位置変更の数を制限します。これは正確な数字ではありません
    # セルが渡された: ポーリングの間にいくつかのステップを実行できます。
    # 9。 avoidMobiles=TRUE は、ルート計算時に考慮される文字の通過を禁止します。
    # 10。 openDoors=TRUE は、途中でドアを開ける試みを許可します。施錠されたドアや制限
    # このフラグはサーバーをバイパスしません。
    # reached は、通話終了後に Integer 1 または 0 を受信します。 IF reached = 1 は分岐を実行します
    # 成功; ELSE は、コマンドを際限なく繰り返すことなく、ターゲットに到達できなかった場合に処理します。
    # 最後の行では、確認のために現在の X/Y/Z を出力します。緊急に手続きを中止した場合
    # この出力を含むそれ以降の行は実行されません。

    VAR destinationX = 1279
    VAR destinationY = 540
    VAR destinationZ = 20
    VAR accuracyXY = 1
    VAR accuracyZ = 2
    VAR running = TRUE
    VAR timeout = 8000
    VAR maxSteps = 100
    VAR avoidMobiles = TRUE
    VAR openDoors = TRUE
    VAR reached = UO.MoveXYZ(destinationX, destinationY, destinationZ, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors)
    IF reached = 1 THEN
        UO.Print('Destination reached')
    ELSE
        UO.Print('Destination not reached; check the path and limits')
    END IF
    UO.Print('Position: ' + STR(UO.GetX()) + ',' + STR(UO.GetY()) + ',' + STR(UO.GetZ()))
END SUB
```

**パラメーターと実行の説明:**

- 準備: キャラクターがゲーム内に存在し、ポイントが現在のマップ上に存在する必要があります。 1279/540/20 - トレーニング座標: サーフェスの実際の高さを含む、アクセス可能なポイントに置き換えます。
- 1。 destinationX=1279 — 最初の引数、ターゲットのワールド座標 X。
- 2。 destinationY=540 — 2 番目の引数、ターゲットのワールド座標 Y。
- 3。 destinationZ=20 - 3 番目の引数、高さ。チームは通路または階段を見つけなければなりません。値 20 自体はフロアに転送されません。
- 4。 accuracyXY=1 を使用すると、各水平座標に沿って 1 つのセル内で終了できます。斜めに隣接するセルも適しています。
- 5。 accuracyZ=2 では、18 から 22 までの高さを許可します。別のフロアでの X/Y マッチだけでは成功には十分ではありません。
- 6。 running=TRUE リクエストが実行中です。歩行の場合は、TRUE を FALSE に置き換えます。
- 7。 timeout=8000 は、ルート開始後の待機時間を 8 秒に制限します。この時間が経過すると、まだ移動が進行中ですが、コマンドは移動を停止し、0 を返します。
- 8。 maxSteps=100 は、通知される位置変更の数を制限します。これは、通過した正方形の正確な数ではありません。ポーリングの間に複数のステップが発生する場合があります。
- 9。 avoidMobiles=TRUE は、ルート計算時に考慮される文字の通過を禁止します。
- 10。 openDoors=TRUE は、途中でドアを開ける試みを許可します。このフラグは、ロックされたドアやサーバーの制限を回避しません。
- 通話終了後、reached は Integer 1 または 0 を受信します。 IF reached = 1 は成功分岐を実行します。 ELSE は、コマンドを際限なく繰り返すことなく、目標の失敗を処理します。
- 最後の行では、確認のために現在の X/Y/Z を出力します。プロシージャが中止されると、この出力を含むそれ以降の行は実行されません。

### 制限付きでの走行とドア開放の禁止

```vb
# 制限付きでの走行とドア開放の禁止
#
# 別々の水平許容値と垂直許容値を使用して、キャラクターをワールド内の点に移動します。
#
# Integer 1 - チェックの終了時に、文字は指定された許容値 X/Y/Z 内にあります。
# 電話をかける前にすでにそこにいました。 Integer 0 - 無効な座標、起動失敗、未到達点
# またはトリガーされた停止条件。これはステップ数や serial ではありません。緊急キャンセルの場合
# 通常は 0 を返す代わりに、プロシージャが中止されます。

SUB Main()
    # x/y/z=1445/1690/0; accuracyXY=1, accuracyZ=3; running=TRUE.
    # timeout=5000、maxSteps=60 観測変位、avoidMobiles=TRUE、openDoors=FALSE。

    VAR ok = UO.MoveXYZ(1445, 1690, 0, 1, 3, TRUE, 5000, 60, TRUE, FALSE)
    UO.Print('Result: ' + STR(ok))
END SUB
```

**パラメーターと実行の説明:**

- x/y/z=1445/1690/0; accuracyXY=1, accuracyZ=3; running=TRUE.
- timeout=5000、maxSteps=60 観測変位、avoidMobiles=TRUE、openDoors=FALSE。

### スクリプト内にコメントを含む既製の関数

```vb
# GoToPoint は補助機能であり、別個のコマンド API ではありません。
# 例全体を 1 つの .sc ファイルにコピーし、Main を実行します。
# キャラクターの現在のマップ上の利用可能な座標を置き換えます。
#
# x、y - 目的地の世界座標。
# z - 階数ではなく、表面の高さ。
# accuracyXY は、セル内の X および Y の許容偏差です。
# accuracyZ - 許容される高さの偏差。
# running - TRUE: 実行中。 FALSE: 歩いています。
# 戻り値: Integer 1 = TRUE - 目標達成、0 = FALSE - 未達成。
# 緊急停止では、0 を返す代わりに手順が中止されます。
FUNCTION GoToPoint(x, y, z, accuracyXY, accuracyZ, running)
    # この特定の例には追加の制限があります。
    # timeout - ルートを受け入れた後に待機するミリ秒。
    VAR timeout = 8000
    # maxSteps — パケットではなく、観測された位置変化の制限。
    VAR maxSteps = 100
    # TRUE - カウントされた文字を通過する道を開きません。
    VAR avoidMobiles = TRUE
    # TRUE - 途中でドアを開ける試みを許可します。
    VAR openDoors = TRUE

    # MoveXYZ 内で、クライアントはルートを計算して実行します。
    # 新たな障害により、再集計が制限される可能性があります。
    # 呼び出しは移動の終了を待ってから、X/Y および Z をチェックします。
    VAR reached = UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors)

    # 結果を呼び出し元のプロシージャ Main に返します。
    RETURN reached
END FUNCTION

SUB Main()
    # ターゲット X=1279、Y=540、Z=20;あなたのポイントに置き換えてください。
    # 公差: 1 ケージは X/Y に準拠、2 ユニットは Z に準拠。 TRUE - 実行中。
    VAR reached = GoToPoint(1279, 540, 20, 1, 2, TRUE)

    # 成功した場合にのみ、ターゲットに対するアクションを続行できます。
    # = TRUE は = 1 と同等です。 = FALSE は = 0 と同等です。
    IF reached = TRUE THEN
        UO.Print('Destination reached')
    ELSE
        # 繰り返しをループするのではなく、パスと制限をチェックします。
        UO.Print('Destination not reached')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- # の行は Basic コメントです。コピー中に保存され、実行されません。この例には、関数 GoToPoint と実行プロシージャ Main の両方の必要な部分が含まれています。
- GoToPoint の 6 つのパラメータはすべて、変更せずに MoveXYZ に渡されます。関数内で 4 つの追加パラメーター (8000 ミリ秒、100 観察された位置変更、バイパス文字、およびドアの開き) が指定されます。
- 目的のために 1279/540/20 公差あり 1/2 フィット X=1278..1280, Y=539..541, Z=18..22。外側の異なる高度にある地点 18..22 は達成されたとはみなされません。
- これは実際のコマンドのラッパーであり、スクリプト内のパスファインディングの 2 番目の実装ではありません。追加の GetPathArray を呼び出したり、無限の再試行をトリガーしたりすることはありません。達成されない場合、呼び出し側プロシージャは 0 を受け取り、独自のさらなるアクションを選択します。

## 標準の移動速度

1 歩の最小間隔：徒歩時は歩行 400 ms、走行 200 ms。騎乗時は歩行 200 ms、走行 100 ms。

これはクライアントの標準制限であり、シャードの設定を自動検出した値ではありません。サーバーの速度モードと飛行は別途考慮されます。スクリプトのタイマーは移動を遅くできますが、この制限を下回ることはできません。

単歩、経路、Follow、マウス／キーボード、地図はキャラクターの移動キューを共有します。経路変更、方向転換、サーバーの位置補正でも、移動要求後に残っている待機時間は消えません。フレームが遅れても高速な連続送信で埋め合わせません。確認待ち、障害物、接続不良で移動が遅くなることがあります。

---

[ru](API-UO-MoveXYZ) · [en](API-UO-MoveXYZ-en) · [uk](API-UO-MoveXYZ-uk) · [de](API-UO-MoveXYZ-de) · [fr](API-UO-MoveXYZ-fr) · [it](API-UO-MoveXYZ-it) · [es](API-UO-MoveXYZ-es) · [zh-tw](API-UO-MoveXYZ-zh-tw) · [ja](API-UO-MoveXYZ-ja) · [ko](API-UO-MoveXYZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
