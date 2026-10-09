# UO.Follow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

Enables background following of the loaded character/NPC or movement to the point X, Y, Z.運転中、クライアントは送信された停止条件を確認します。 the script continues execution immediately after the call.

## 正確な構文

```text
UO.Follow() -> Integer
UO.Follow(target:Any) -> Integer
UO.Follow(target:Any, distance:Any) -> Integer
UO.Follow(target:Any, distance:Any, running:Any) -> Integer
UO.Follow(target:Any, distance:Any, running:Any, stopConditions:Any) -> Integer
UO.Follow(x:Any, y:Any, z:Any, distance:Any, running:Any) -> Integer
UO.Follow(x:Any, y:Any, z:Any, distance:Any, running:Any, stopConditions:Any) -> Integer
```

## パラメーター

- `target` — Serial character/NPC: Integer, hex/decimal string, lasttarget or a name previously saved via AddObject. These are not graphic/type and not coordinates.自分自身やオブジェクトをフォローすることはできません。 0 はフォローを停止します。引数がない場合、Follow() も停止します。光景は現れない。
- `distance` — Tolerance for X/Y in cells: maximum |dx|および |dy|。 For character Integer 1..18, default 1; the difference Z to 16 is acceptable.ポイント Integer 0..18 の場合、引数が必要です。0 は正確な X/Y を必要とし、2 は 2 セル以内で停止できます。 Z は正確に一致する必要があります。 An invalid value does not replace the previous behavior.
- `running` — Boolean-compatible value: true/1 - running, false/0 - walking;デフォルトはtrue。 Server speed limits, stamina, paralysis and obstacles remain.このフラグはサーバーのステップを高速化しません。
- `stopConditions` — Optional array of stopping conditions: fourth argument for character, sixth for coordinates.各要素は、正確に 3 つの値 [field、comparison、threshold] の配列です。 field and comparison - lines, threshold - Integer/Decimal; true/false(1/0)はフラッグに適しています。 Triggering of ANY condition is terminated by Follow (OR).空の配列は条件を追加しません。 The number of elements is not limited by fixed 3/5/10 items, but is limited by memory;大きなリストはまとめてチェックされます。許可されるフィールドと単位は以下にリストされています。不明なフィールド、演算子、または無効な配列形式があると、以前の Follow を置き換える前にエラーが発生します。
- `x` — Only forms with 5/6 arguments: integer world coordinates on the current map, 0..65535 and inside loaded map boundaries. These are not window coordinates/gump and not serial.他のカードへの移行はございません。
- `y` — Only forms with 5/6 arguments: integer world coordinates on the current map, 0..65535 and inside loaded map boundaries. These are not window coordinates/gump and not serial.他のカードへの移行はございません。
- `z` — Only forms with 5/6 arguments: integer world height -128..127.この高さは完成に必要なため、希望の床の利用可能な表面の Z を指定します。 「任意の Z」という個別の値や自動高さ選択はありません。

## 戻り値

Integer 1 (true) — the following mode has been accepted by the client, or a stop request has been completed; Integer 0 (false) - 適切なキャラクターがロードされていない、プレイヤーが利用できない/死亡している、ターゲットが見えない、距離が間違っている、またはクライアントがチームをサポートしていません。 This is not the result of arrival, not serial, and not the number of steps. Allowed IF result = 1 and IF result = true. Type errors/unknown object name can cause a script error. For coordinates, 0 also means invalid X/Y/Z or tolerance. 1 means only accepting the background task;到着と今後の占有はまだ確認されていません。

## 動作

- クライアントごとに 1 つの Follow モード (文字または座標)。呼び出しが成功すると、ターゲットとパラメータが再び置き換えられます。チャレンジが失敗しても、前の目標はキャンセルされません。 To follow a character, he must already be in the loaded list Mobiles within ClientViewRange;座標点はビューよりも遠い場合があります。
- When reaching distance near the character, walking stops, but the mode remains enabled and resumes movement when the target moves away.座標点の近くで、許容値 X/Y と正確な許容値 Z が満たされていれば、タスクは完全に完了します。 The command does not report guaranteed reachability of the route at startup.
- Follow()、Follow(0)、MoverStop()、手動のマウス/矢印の移動、新しいスクリプト ルート、または標準クライアントのフォローにより、このモードが停止します。 TerminateAll/Terminate("all")も彼を止めます。まだ実行中の所有者スクリプトをキャンセルすると、Follow が停止します。
- どちらのモードも、マップまたはキャラクターが変更されるか、プレイヤーが死亡するか、接続が切断されると終了します。ターゲットがメモリ/ビューから消えると、キャラクターの追跡も停止します。後でターゲットが出現してもモードは自動的にトリガーされません。新しい Follow が必要です。
- IDE を閉じてもモードは停止しません。実行中のスクリプトが正常に完了すると、Follow は有効なままになります。スクリプトの一時停止自体は、そのクライアント モードの一時停止ではありません。一時停止する前に、動きを停止する必要がある場合は、Follow(0) を使用します。
- Pathfinder はゲームスレッドで分割して経路を探索し、未完了の探索をやり直しません。通常の mobile 経路更新は 500 ミリ秒以上の間隔で行います。拒否、または接近せずに経路が終了した場合、最初の 3 回の待機は各 1000 ミリ秒、その後は 2000、4000、最大 5000 ミリ秒です。プレイヤーか目標の X/Y/Z の変化で失敗カウンターがリセットされ、目標の移動で待機が 500 ミリ秒まで短縮される場合があります。有効な mobile 目標の総再試行回数に上限はなく、動かずに有効なままになる場合があります。elapsed または明示的な停止を使ってください。座標タスクは経路の最終的な失敗で終了します。
- Follow は、行方不明のターゲットの検索を開始したり、テレポートしたり、ドアを開けたりしません。すでにサーバーに送信されているステップは、停止コマンドの後に終了する場合があります。 Basic IDE のない Classic オプションでは、スクリプト コマンドは使用できません。
- 距離/時間フィールド: distance — セル内のターゲットまでの現在の距離 max(abs(dx),abs(dy)); height はワールド単位での絶対差 Z です。 elapsed - この Follow の採用からミリ秒。 distance > 12 は、12 セル、elapsed >= 30000 - 30 秒後に移動すると停止します。 Follow が繰り返し成功すると、再びカウントが開始されます。
- キャラクターの状態: self.hp / self.mana / self.stam — 現在の値。 self.hppercent / self.manapercent / self.stampercent - 興味 0..100 対応する最大値から。不明な最大値 (<=0) は不明な値を意味します。この特性の条件は機能せず、架空の値は受け取りません。 0.
- キャラクターの論理フィールド: self.poisoned (毒)、self.paralyzed (麻痺)、self.hidden (非表示)。値は1/0。たとえば、self.paralyzed = true は麻痺するとフォローを停止します。
- ターゲットフィールド: target.dead - デッド mobile、target.hidden - 非表示、target.visible - クライアントに表示 (CheckLOS ではない)、target.hp / target.hppercent - ロード済み HP/interest。 HP max が不明な場合、HP 条件は発生しません。サーバーは他の人のキャラクターの相対スケール HP を送信できるため、彼女にとっては hppercent の方が便利です。
- 追加のターゲットフィールド: target.notoriety - ステータス 0..7 (0 不明、1 Innocent、2 Ally、3 Gray、4 Criminal、5) Enemy、6 Murderer、7 Invulnerable); target.body — 本体の数値 graphic。これはtypeの服ではありません。たとえば、target.notoriety <> 2 は、Ally ステータスが失われるとサポートを停止します。
- 演算子: "="、"<>"、"<"、"<="、">"、">="。等価性は正確です。関心を得るには、通常、<= または >= のしきい値が必要です。フィールドでは大文字と小文字が区別されません。条件はデータであり、BASIC 行では実行できません。field 内の任意のコマンドまたは関数名は呼び出されません。
- 呼び出されると、数値しきい値を含む条件のコピーがキャプチャされます。ソース配列/変数を変更してもモードは更新されません。新しい配列で Follow を繰り返します。キャンセルされたモードは、条件が満たされなくなっても再開されません。
- 条件は、移動中と、キャラクターがターゲットの近くに立っているときの両方でチェックされます。最大 64 要素の通常のリストが 1 ゲーム フレームでチェックされ、次のチェックは 250 ミリ秒後以降に行われます。大きいリストにはフレームごとに 64 要素が含まれ、その後 250 ミリ秒の一時停止が含まれます。 elapsed フィールドは、チェック/フレームの持続時間のしきい値よりも遅く停止する場合があります。これは正確なタイマーではありません。
- リスト全体の最初のチェックが完了するまで、新しいルートは開始されません。条件がすでに満たされている場合、Follow は受け入れられたリクエストに対して 1 を返し、最初のステップを行わずに更新を停止します。前の動作からのステップのパケットがすでに送信されている可能性があります。
- 新しい条件では、ターゲット/プレイヤー/カード/接続の喪失、プレイヤーの死亡、オーナーのキャンセル、Terminate all、および手動/その他の移動などの強制的な停止理由は無効になりません。スクリプト コードはゲーム スレッドでは実行されません。リストされたローカル値のみがチェックされます。
- 座標形式: Follow(x,y,z,distance,running) および Follow(x,y,z,distance,running,stopConditions)。最初の 5 つの引数は必須です。 Follow(x,y,z) は省略座標表記ではありません。3 つの引数は依然として target、distance、running を意味します。
- 座標モードでは、条件内の distance は、X/Y に沿った点までの残りの距離を意味し、height はその Z との絶対差です。 elapsed とすべての self.* は通常どおりに動作します。 target.* フィールドは無効です。ポイントには HP、ボディ、またはステータスがありません。これらを渡そうとすると、古いモードが置き換えられるまでスクリプト エラーが発生します。
- 条件は、最初のルートの前、計算中、およびキャラクターの移動中にチェックされます。何らかの条件がトリガーされると、タスクが削除され、それに属するパスがキャンセルされます。大きなリストの頻度と処理は、文字を追跡する場合と同じです。すでにサーバーに送信されたステップは完了する可能性があります。
- 座標タスクは、その点に到達するか、検索と移動が失敗するか、その点に到達せずに終了すると終了します。到達不可能なポイントへの無限の再試行はトリガーされません。障害物の場合の Pathfinder の通常の内部再計算は保持されます。完了後にその場所を離れても、タスクは再開されません。
- Pathfinder がすでに最後のステップを送信してパスを完了しているが、これらのステップがまだ実行中または確認を待機している場合、タスクは条件のチェックを続けます。送信されたステップのキュー自体は消去されません。通常のサーバーの移動および確認メカニズムによって処理される必要があります。
- リストは、List.Add を介して DO...LOOP または FOR に組み立てられ、適切な形式の最後の引数として checks.ToArray() に一度渡されます。反復ごとに Follow を再度呼び出す必要はありません。これによりモードが置き換えられ、elapsed がリセットされます。行数は少数に限定されませんが、サポートされる field のセットは上記のフィールドに限定されます。
- 独自の計算と AND/OR の組み合わせの場合は、通常の BASIC ループ: LOOP UNTIL (条件 1) OrElse (条件 2) を使用し、同時実行の場合は AndAlso と括弧を使用します。 LOOP はループを終了するだけなので、その後、できれば Finally で UO.Follow(0) を明示的に呼び出します。このループとそのチェックは、スクリプトの実行中に存在します。 stopConditions 配列は、スクリプトが正常に完了した後でもクライアント自体によってチェックされます。
- プレイヤーの X/Y/Z が 2000 ミリ秒変化しない場合、mobile Follow は動いていない目標へ新しい経路を要求できます。次の試行時刻になり、探索中でなく、Player.Steps と Walker のキューが解消し、次の歩行が許可される場合に限り確認します。遅い移動や未確認の歩行を尊重し、送信済みの歩行は消しません。座標 Follow はこの無制限の外側再試行を行わず、上限のある Pathfinder が復旧します。
- 共通 Pathfinder は、現在の要求の移動歩行が拒否された場合だけ、有向 X/Y/Z 辺の一時除外を最大 8 件、2000 ミリ秒保存します。回転、不明な sequence、再同期、古い要求や別の要求からは作りません。新たな外部要求やマップ／プレイヤーのコンテキスト無効化で消去します。読み込まれた地形から迂回を探しますが、サーバーの全障害を把握するものではありません。プレイヤーの X/Y/Z に進展がなければ内部再計算は最大 8 回、間隔は最低 40 ミリ秒です。完全な経路がない場合や上限で経路が終了し、送信済み歩行の処理後に座標タスクも終了します。mobile Follow は待機後に再試行できます。
- コントローラーは AutoWalking だけでなく、自分の移動要求の識別番号を比較します。経路の自然な終了を別の命令とは扱いません。StopOwnedPath は保存した番号を StopAutoWalkIfRequestGeneration に渡します。新しい外部要求は古い Follow を終了させますが、その停止で別の新しい経路は取り消しません。

### 内部関数: 実行シーケンス

このエンジンの実装については以下で説明します。内部メソッド名は追加の BASIC コマンドではありません。

#### 1. InjectionApiUO

コンストラクターは、UO.Follow の 7 つの形式を登録します。文字/ストップの場合は 0..4 引数、ポイントの場合は 5/6 です。 4/6 フォームでは、条件の配列をチェックします。

IApiFollowBridge / IApiConditionalFollowBridge / IApiCoordinateFollowBridge を通じてクライアントにリクエストを送信し、Integer 1 / 0 を返します。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `InjectionApiUO`.

#### 2. Follow

ゲーム スレッドで、Basic が利用可能かどうかを確認し、コントローラーを起動します。

新しい目標を受け入れた後、以前のデフォルトのフォローを無効にします。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Follow`.

#### 3. Start

ターゲットと距離を確認し、カード、プレーヤー、所有者を記憶します。

検証が成功した場合にのみ、以前のモードを置き換えます。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `Start`.

#### 4. Update

Pathfinder はゲームスレッドで分割して経路を探索し、未完了の探索をやり直しません。通常の mobile 経路更新は 500 ミリ秒以上の間隔で行います。拒否、または接近せずに経路が終了した場合、最初の 3 回の待機は各 1000 ミリ秒、その後は 2000、4000、最大 5000 ミリ秒です。プレイヤーか目標の X/Y/Z の変化で失敗カウンターがリセットされ、目標の移動で待機が 500 ミリ秒まで短縮される場合があります。有効な mobile 目標の総再試行回数に上限はなく、動かずに有効なままになる場合があります。elapsed または明示的な停止を使ってください。座標タスクは経路の最終的な失敗で終了します。

プレイヤーの X/Y/Z が 2000 ミリ秒変化しない場合、mobile Follow は動いていない目標へ新しい経路を要求できます。次の試行時刻になり、探索中でなく、Player.Steps と Walker のキューが解消し、次の歩行が許可される場合に限り確認します。遅い移動や未確認の歩行を尊重し、送信済みの歩行は消しません。座標 Follow はこの無制限の外側再試行を行わず、上限のある Pathfinder が復旧します。

ターゲットの近くでパスを停止し、モードを維持して次の動作を待ちます。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `Update`.

#### 5. Stop

StopOwnedPathを召喚し、ターゲット/オーナーを浄化します。

コントローラーは AutoWalking だけでなく、自分の移動要求の識別番号を比較します。経路の自然な終了を別の命令とは扱いません。StopOwnedPath は保存した番号を StopAutoWalkIfRequestGeneration に渡します。新しい外部要求は古い Follow を終了させますが、その停止で別の新しい経路は取り消しません。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `Stop`.

#### 6. Parse

スクリプト スレッド上で、文字列、フィールド名、演算子、および数値しきい値の配列をチェックします。

変えられない状況を作り出す。このエラーは以前のモードを置き換えるものではありません。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/FollowStopCondition.cs`; функция `Parse`.

#### 7. CheckStopConditions

動きを計画する前に、フレームごとに 64 個の条件しかチェックしません。完全なパスの後、250 ミリ秒待機します。

最初の一致は Stop を呼び出します。大きなリストは 1 つのフレーム内で完全に処理されません。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `CheckStopConditions`.

#### 8. StartAt

座標、許容範囲、プレーヤーの状態、および状態の互換性をチェックします。現在のマップ上にポイントを保存します。

タスクの承諾のサインを返します。これはまだその段階に達していません。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `StartAt`.

#### 9. Update

計画前および旅行中の状況を確認します。 Pathfinder 正確な Z および公差 X/Y を送信します。

パスに到達するか、停止するか、失敗すると、タスクはクリアされます。トラック番号は新しいムーブメントを保護します。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `Update`.

#### 10. DelayRetry

_failedPlans を最大 32 まで増やします。これはカウンターの上限で、試行回数の上限ではありません。最初の 3 回は 1000 ミリ秒、その後は 2000、4000、5000 ミリ秒です。_nextPlan = now + delay を保存し、自身では探索や歩行送信を行いません。

```csharp
_nextPlan = now + delay;
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicFollowController.cs`; функция `DelayRetry`.

#### 11. NotifyWalkDenied

キューを消去する前に保存した StepInfo を受け取ります。現在の要求、同じプレイヤー／マップの拒否された移動歩行だけが、有向 XYZ 辺を最大 8 件の一覧に 2000 ミリ秒追加します。AutoWalking の場合に _replanRequested を設定し、探索や歩行送信は後で行います。

```csharp
if (AutoWalking)
    _replanRequested = true;
```

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `NotifyWalkDenied`.

#### 12. RebuildPathFromCurrentPosition

プレイヤー不在、または X/Y/Z の進展なしに 8 回試行した場合は拒否します。目標と規則を維持して探索をリセットし、始点を更新、カウンターを増加し、次の再計算を最低 40 ミリ秒遅らせます。true は分割探索の受け付けで完全経路ではなく、false は再構築や同期探索の失敗です。

true は分割探索の受け付けで完全経路ではなく、false は再構築や同期探索の失敗です。

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `RebuildPathFromCurrentPosition`.

Follow ごとに新しいスレッドや待機ループは作成されません。開いている IDE ウィンドウに関係なく、コントローラーはスクリプト マネージャーとともに更新されます。


## 使用例

### 最後のターゲットを追いかける

```vb
SUB Main()
    # まず、通常のゲーム対象のキャラクター/NPCを選択します。
    VAR leader = UO.GetSerial("lasttarget")
    # target のみ: distance=1、running=true。
    VAR accepted = UO.Follow(leader)
    IF accepted = true THEN
        UO.Print("Following is enabled; script continues")
    ELSE
        UO.Print("Select a loaded nearby character")
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 最後のターゲットの leader ～ serial。部隊は到着ではなく、体制の受け入れを確認する。 END SUB の後、モードはターゲットが停止/損失するまで機能し続けます。

### 3マス歩いて立ち止まる

```vb
SUB Main()
    VAR leader = UO.GetSerial("lasttarget")
    # target=leader、distance=3セル、running=false。
    IF UO.Follow(leader, 3, false) = 1 THEN
        # スクリプトは他の作業を自由に実行できます。ここでは、10 秒待ちます。
        WAIT(10000)
        UO.Follow(0)
        UO.Print("Following stopped")
    END IF
END SUB
```

**パラメーターと実行の説明:**

- WAIT はミリ秒単位で測定されます。 Follow(0) は、一般的な次のモードをオフにします。その後のターゲットの動きはもう動きを引き起こしません。

### 移動時間を制限し、電源をオフにすることを保証する

```vb
SUB Main()
    # 名前 leader は、AddObject を通じて以前に保存されています。
    VAR leader = UO.GetSerial("leader")
    IF UO.Follow(leader, 2, true) = 0 THEN
        UO.Print("Cannot start following")
        RETURN
    END IF
    TRY
        VAR attempts = 0
        WHILE attempts < 20 AND UO.Exists(leader)
            # サイクル内で Follow を再解放することはありません。モードはすでにターゲットを監視しています。
            WAIT(500)
            attempts = attempts + 1
        WEND
    FINALLY
        # 引数なし - 停止します。これは新しい目標を選択することではありません。
        UO.Follow()
    END TRY
END SUB
```

**パラメーターと実行の説明:**

- distance=2、running=true; 500 ミリ秒に対する最大 20 期待値。 Exists はオブジェクトの存在をチェックしますが、パスの到達可能性はチェックしません。 FINALLY は、通常の終了/エラー時にモードを停止します。緊急の所有者のキャンセルはクライアントによってさらに処理されます。

### 距離、HP、または時間で立ち寄ります

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # カスタム関数: 単一の条件行を作成します。
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    VAR leader = UO.GetSerial("lasttarget")
    DIM conditions[2] # 3 つの条件: インデックス 0、1、2。
    conditions[0] = StopWhen("distance", ">", 12)
    conditions[1] = StopWhen("self.hppercent", "<=", 40)
    conditions[2] = StopWhen("elapsed", ">=", 30000)
    # distance=2 ここでの制限は追跡距離であり、12 の方が高いです。
    VAR accepted = UO.Follow(leader, 2, true, conditions)
    IF accepted = 0 THEN
        UO.Print("Cannot follow this target")
    END IF
    # スクリプトは終了し、クライアントはサポートとチェックを継続します。
END SUB
```

**パラメーターと実行の説明:**

- いずれかの条件で停止しています: ターゲットが 12 セルより遠い、または HP が 40% 以下である、または 30 秒が経過しました。これはANDではありません。 StopWhen は完全に指定されており、Include に移動できます。 1 つは到着ではなく受け入れを意味します。

### 事前定義されたサイズを使用せずにリストを介して条件を追加する

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # カスタム関数: 単一の条件行を作成します。
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    VAR checks = List()
    checks.Add(StopWhen("target.hidden", "=", true))
    checks.Add(StopWhen("target.dead", "=", true))
    checks.Add(StopWhen("target.notoriety", "<>", 2))
    checks.Add(StopWhen("self.stam", "<=", 5))
    checks.Add(StopWhen("height", ">", 16))
    # 他の条件/しきい値には checks.Add(...) を追加できます。
    VAR leader = UO.GetSerial("lasttarget")
    VAR conditions = checks.ToArray()
    UO.Follow(leader, 2, false, conditions)
END SUB
```

**パラメーターと実行の説明:**

- ターゲットが消えた/死亡した/Allyではなくなった、スタミナが5しか残っていない、またはZの差が16を超えた場合、停止します。 falseは歩くという意味です。 ToArray は条件行のリストを渡します。サイズは事前に指定されていません。ターゲットがAllyでなくなった場合、移動は開始されません。

### 近づくまで追跡し、その後モードを完全にオフにします

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # カスタム関数: 単一の条件行を作成します。
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    DIM conditions[1]
    conditions[0] = StopWhen("distance", "<=", 3)
    conditions[1] = StopWhen("elapsed", ">=", 15000)
    # 普通 Follow ターゲットの近くはアクティブのままです。状態 distance<=3
    # モードを完全にオフにします。ターゲットのさらなる離脱を追跡しなくなりました。
    UO.Follow(UO.GetSerial("lasttarget"), 1, true, conditions)
END SUB
```

**パラメーターと実行の説明:**

- サポートされる距離 1、停止条件 <=3;毎回チェックする 250 ms は遅れて達成に気づく可能性があります。タイムアウト 15000 MS は無期限の同行を許可しません。戻る Follow まだ受け入れを意味し、3 つの正方形に達していません。

### DO ... LOOP で条件を収集: ステータス 5 または 6 で停止

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # カスタム関数: 単一の条件行を作成します。
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    # リストを編集します。ここには 2 つのステータスがありますが、他のステータスを追加することもできます。
    VAR statuses = List()
    statuses.Add(5) # Enemy.
    statuses.Add(6) # Murderer.
    VAR checks = List()
    VAR index = 0
    DO WHILE index < statuses.Count()
        checks.Add(StopWhen("target.notoriety", "=", statuses[index]))
        index += 1
    LOOP
    # 構築されたリストに別のタイプの条件を追加します。
    checks.Add(StopWhen("self.hppercent", "<=", 40))
    checks.Add(StopWhen("elapsed", ">=", 30000))
    # 1 回の呼び出しで、最後の行だけでなくリスト全体が設定されます。
    VAR accepted = UO.Follow(UO.GetSerial("lasttarget"), 2, true, checks.ToArray())
    IF accepted = 0 THEN
        UO.Print("Select a loaded nearby character")
    END IF
END SUB
```

**パラメーターと実行の説明:**

- DO WHILE 要素ごとに個別の条件を収集します statuses。ステータスで停止 5 または 6、 彼らの HP <=40% またはスルー 30000 MS。空の statuses ループをスキップしますが、次の 2 つの条件は残ります。前に新しい行を追加 Follow;その後の変化 List すでにインストールされているコピーは変更されません。のために background-ループ本体のチェックを繰り返す必要はありません。

### LOOP UNTIL の独自の式と Finally の必須の停止

```vb
FUNCTION StopEscort(leader, startedAt)
    # フィールド文字列 stopConditions ではなく、スクリプト関数。
    # ここでの HP は、パーセンテージではなく健康単位で表されます。
    RETURN (UO.GetDistance(leader) > 12) OrElse (UO.GetHP("self") <= 30) OrElse (Now() - startedAt >= 30000)
END FUNCTION

SUB Main()
    VAR leader = UO.GetSerial("lasttarget")
    VAR startedAt = Now() # ミリ秒。 UO.Timer()ではありません。
    # 最初のステップ/待機の前にもチェックします。
    # GetSerial は hex 文字列を返すので、それを文字列 0 と比較します。
    IF leader = "0x00000000" OrElse StopEscort(leader, startedAt) THEN
        RETURN
    END IF
    IF UO.Follow(leader, 2, true) = 0 THEN
        RETURN
    END IF
    TRY
        DO
            UO.Wait(250) # 待機せずに継続的にゲームをポーリングすることはありません。
        LOOP UNTIL StopEscort(leader, startedAt)
    FINALLY
        # LOOP を終了しても、それ自体ではバックグラウンド追跡はオフになりません。
        UO.Follow(0)
    END TRY
END SUB
```

**パラメーターと実行の説明:**

- StopEscort(leader, startedAt) を返します Boolean-互換性がある 1/0：さらにターゲットを絞る 12 細胞またはあなたの細胞 HP <=30 または合格 30 秒追加 OrElse (別の条件); 2 つのチェックの必須の組み合わせには、(conditionA AndAlso 状態B）。未知 HP 次のように読むことができます 0;その後、この例は開始を拒否します。スクリプトの実行中、ほぼ毎回式をチェックします。 250 MS;スクリプトを一時停止すると、これらのチェックも一時停止されます。 Finally 通常の終了/エラー時に停止を送信します。所有者のキャンセルはクライアントによってさらに追跡されます。ターゲットが消滅し、クライアントが既に停止している場合 Follow、このサイクルは、条件に従って、タイムアウト チェックまでに終了します。この後の仕事のために END SUB 前の例と同様に 4 番目の引数を使用します。

### 正確な X、Y、Z まで実行します。

```vb
SUB Main()
    # 座標と Z をマップ上のアクセス可能なポイントに置き換えます。
    # distance=0: 正確な X/Y。 running=true: 実行中。
    VAR accepted = UO.Follow(1445, 1690, 0, 0, true)
    IF accepted = 0 THEN
        UO.Print("Coordinate task was not accepted")
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 5 つの引数: X=1445、Y=1690、Z=0、許容誤差 X/Y=0、実行します。 1 の返送は、受領済みであり、到着が完了していないことを示します。そこに到達すると、タスクは完全にオフになります。手動で早期に停止するには、UO.Follow(0) を呼び出します。

### HP、麻痺、または時間に応じて停止してポイントへ

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # カスタム関数: 単一の条件行を作成します。
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    VAR checks = List()
    checks.Add(StopWhen("self.hppercent", "<=", 40))
    checks.Add(StopWhen("self.paralyzed", "=", true))
    checks.Add(StopWhen("elapsed", ">=", 30000))
    # 1 つの課題: ポイント、入場 2 セル、ラン、一連の条件全体。
    UO.Follow(1445, 1690, 0, 2, true, checks.ToArray())
    # END SUB は、旅行中のクライアント チェックを無効にしません。
END SUB
```

**パラメーターと実行の説明:**

- で HP <=40%、麻痺以降 30 クライアントが現在のパスを停止する秒数。それ以外の場合、タスクは 2 つのセル以内に完了します X/Y から （1445,1690)、厳密に Z=0。チェックは経路探索中と移動中の両方で継続されます。これは開始前に 1 回限りのチェックではありません。 target.* はここでは適用されません。

### ポイントに移動しますが、その 3 マス前でエスコートを終了します

```vb
FUNCTION StopWhen(field, comparison, threshold)
    # カスタム関数: 単一の条件行を作成します。
    DIM rule[2]
    rule[0] = field
    rule[1] = comparison
    rule[2] = threshold
    RETURN rule
END FUNCTION

SUB Main()
    VAR checks = List()
    checks.Add(StopWhen("distance", "<=", 3))
    checks.Add(StopWhen("height", ">", 16))
    checks.Add(StopWhen("elapsed", ">=", 20000))
    # ポイントは現在位置から 10 セル東です。
    VAR x = UO.GetX("self") + 10
    VAR y = UO.GetY("self")
    VAR z = UO.GetZ("self")
    UO.Follow(x, y, z, 0, false, checks.ToArray())
END SUB
```

**パラメーターと実行の説明:**

- distance=0 呼び出しでは正確な到着を指定しますが、条件は distance<=3 次のチェックでそのような距離に気づいたときに、タスクをより早く停止します。 false 歩くという意味です。落とす Z>16 または 20000 ms もタスクを停止します。方向は通行可能を保証するものではありません。オフセットをルート ポイントに置き換えます。

## 標準の移動速度

1 歩の最小間隔：徒歩時は歩行 400 ms、走行 200 ms。騎乗時は歩行 200 ms、走行 100 ms。

これはクライアントの標準制限であり、シャードの設定を自動検出した値ではありません。サーバーの速度モードと飛行は別途考慮されます。スクリプトのタイマーは移動を遅くできますが、この制限を下回ることはできません。

単歩、経路、Follow、マウス／キーボード、地図はキャラクターの移動キューを共有します。経路変更、方向転換、サーバーの位置補正でも、移動要求後に残っている待機時間は消えません。フレームが遅れても高速な連続送信で埋め合わせません。確認待ち、障害物、接続不良で移動が遅くなることがあります。

---

[ru](API-UO-Follow) · [en](API-UO-Follow-en) · [uk](API-UO-Follow-uk) · [de](API-UO-Follow-de) · [fr](API-UO-Follow-fr) · [it](API-UO-Follow-it) · [es](API-UO-Follow-es) · [zh-tw](API-UO-Follow-zh-tw) · [ja](API-UO-Follow-ja) · [ko](API-UO-Follow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
