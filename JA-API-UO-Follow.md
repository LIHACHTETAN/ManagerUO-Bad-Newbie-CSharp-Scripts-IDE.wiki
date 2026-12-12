# UO.Follow

[内部関数の役割とソースコード](JA-Runtime-Movement-Internals#follow-request)

Follow は UO.LimitMove、moveCheckStamina、moveOpenDoor、moveThroughCorner、moveThroughNPC、moveHeuristicMult、moveTurnCost、moveExitOnDisconnect、moveBetweenTwoCorners と SetBadLocation/SetBadObject のスナップショットを適用します。キャラクターへの接近距離も 0 を指定できます。これは UO.LimitMove の目的地距離とは別です。

[Українська](UO-Topic-movement#uo-follow) · [Русский](RU-UO-Topic-movement#uo-follow) · [English](EN-UO-Topic-movement#uo-follow) · [Deutsch](DE-UO-Topic-movement#uo-follow) · [Français](FR-UO-Topic-movement#uo-follow) · [Italiano](IT-UO-Topic-movement#uo-follow) · [Español](ES-UO-Topic-movement#uo-follow) · [繁體中文](ZH-TW-UO-Topic-movement#uo-follow) · [日本語](JA-UO-Topic-movement#uo-follow) · [한국어](KO-UO-Topic-movement#uo-follow)

<a name="uo-follow-c-のシグネチャ"></a>
## C# のシグネチャ

```csharp
int UO.Follow();
int UO.Follow(object? target);
int UO.Follow(object? target, object? distance);
int UO.Follow(object? target, object? distance, object? running);
int UO.Follow(object? target, object? distance, object? running, object? stopConditions);
int UO.Follow(object? x, object? y, object? z, object? distance, object? running);
int UO.Follow(object? x, object? y, object? z, object? distance, object? running, object? stopConditions);
```

ロードされたキャラクター/NPC のバックグラウンド追跡、またはポイント X、Y、Z への移動を有効にします。移動中、クライアントは送信された停止条件をチェックします。スクリプトは呼び出し直後に実行を継続します。

<a name="uo-follow-引数"></a>
## 引数

- `target` — 文字シリアル/NPC: int、16 進数/10 進数の文字列、lasttarget、またはAddObject 経由で以前に保存された名前。これらはgraphic/type や座標ではありません。自分自身やオブジェクトをフォローすることはできません。 0 はフォローを停止します。引数がない場合、Follow() も停止します。光景は現れない。
- `distance` — セル内の X/Y 許容差: 最大 |dx|そして|dy|。文字 int 0..18 の場合、デフォルトは 1; Z の許容差は [UO.FollowAccuracyZ](JA-API-UO-FollowAccuracyZ) で指定します。既定値は 16 です。ポイント int 0..18 の場合、引数が必要です。0 は正確な X/Y を必要とし、2 は 2 セル以内で停止できます。 Z は正確に一致する必要があります。無効な値は以前の動作を置き換えません。
- `running` - bool と互換性のある値: true/1 - ランニング、false/0 - ウォーキング。デフォルトは true です。サーバーの速度制限、スタミナ、麻痺、障害物は残ります。このフラグはサーバーのステップを高速化しません。
- `stopConditions` — 停止条件のオプションの配列: 4 番目の引数は文字、6 番目は座標。各要素は、正確に 3 つの値 [フィールド、比較、しきい値] の配列です。フィールドと比較は文字列、しきい値は int/double;フラグの場合は、true/false (1/0) が適しています。 ANY 条件のトリガーは Follow (OR) ​​で終了します。空の配列は条件を追加しません。要素の数は固定の 3/5/10 項目に限定されず、メモリによって制限されます。大きなリストはまとめてチェックされます。許可されるフィールドと単位は以下にリストされています。未知のフィールド、演算子、または無効な配列形式があると、前の Follow が置き換えられる前にエラーが発生します。
- `x` - 5/6 引数を持つフォームのみ: 現在のマップ、0..65535、およびロードされたマップ境界内の整数の世界座標。これらはウィンドウ/ガンプ座標や serial ではありません。他のカードへの移行はございません。
- `y` - 5/6 引数を持つフォームのみ: 現在のマップ、0..65535、およびロードされたマップ境界内の整数の世界座標。これらはウィンドウ/ガンプ座標や serial ではありません。他のカードへの移行はございません。
- `z` — `z` に `"all"` を指定すると、経路探索は X と Y から指定距離内の到達可能な高さを選びます。高さを指定する場合は数値の Z を使用します。`height` の許容差は数値の Z にのみ適用されます。

<a name="uo-follow-戻り値"></a>
## 戻り値

int 1 (true) — 次のモードがクライアントによって受け入れられたか、停止要求が完了しました。 int 0 (false) - 適切なキャラクターがロードされていない、プレイヤーが利用できない/死亡している、ターゲットが見えない、距離が間違っている、またはクライアントがチームをサポートしていません。これは到着の結果でも、serialでも、歩数の結果でもありません。 C# では、if (result != 0) または if (result == 1) を使用します。結果のタイプは bool ではなく、int です。タイプ エラーや不明なオブジェクト名により、スクリプト エラーが発生する可能性があります。座標の場合、0 は無効な X/Y/Z または許容誤差も意味します。 1 は、バックグラウンド タスクのみを受け入れることを意味します。到着と今後の占有はまだ確認されていません。

<a name="uo-follow-動作"></a>
## 動作

- クライアントごとに 1 つのモード Follow: 文字または座標。呼び出しが成功すると、ターゲットとパラメータが再び置き換えられます。チャレンジが失敗しても、前の目標はキャンセルされません。キャラクターをフォローするには、そのキャラクターが ClientViewRange 内のロード済みモバイル リストに既に存在している必要があります。座標点はビューよりも遠い場合があります。
- キャラクターの近くまで到達すると歩行は停止しますが、モードはオンのままで、ターゲットが遠ざかると動きを再開します。基準点の近くで、X/Y 公差と正確な Z が満たされていれば、タスクは完了します。このコマンドは、起動時にルートの到達可能性が保証されていることを報告しません。
- `UO.Follow()` または `UO.Follow(0)` を一度呼び出すと、現在のタスクが停止します。経路の開始時に障害物の情報を取得します。すでにサーバーに送信した移動ステップは実行されることがあります。
- Follow()、Follow(0)、MoverStop()、手動のマウス/矢印の移動、新しいスクリプト ルート、または標準クライアントのフォローにより、このモードが停止します。 TerminateAll/Terminate("all") も停止します。まだ実行中のオーナー スクリプトをキャンセルすると、Follow が停止します。
- マップやキャラクターの変更、またはプレイヤーの死亡で、どちらのモードも終了します。切断中は、スクリプトが開始した `Follow` が一時停止します。同じマップに同じ生存中のキャラクターで復帰し、元のスクリプトが実行中で、そのタスクが移動の制御を維持していれば再開できます。再ログイン後、未読み込みの対象を ID で約 250 ミリ秒ごとに、最長 5 秒間確認します。読み込まれた対象が視界の範囲内にいる場合に再開します。接続中に対象が消えた場合は、もう一度 `Follow` を呼び出します。
- 開始元のスクリプトが正常終了するかキャンセルされると、その `Follow` は停止します。IDE を閉じたりスクリプトを一時停止したりしても、移動が続く場合があります。一時停止前に移動を止めるには `UO.Follow(0)` を呼び出します。
- パスファインダーは、ゲーム ストリーム上のチャンク単位でパスを計算します。不完全な検索は再開されません。 mobile の場合、通常のルート更新は 500 ミリ秒に制限されます。アプローチなしでルートが失敗または終了した後、最初の 3 回の再試行遅延は 1000 ミリ秒、次に 2000、4000 ミリ秒、最大 5000 ミリ秒になります。バウンスカウンターは、X/Y/Z プレイヤーまたはターゲットが変わるとリセットされます。ターゲットを変更すると、待機時間を最大 500 ミリ秒短縮できます。使用可能な mobile ターゲットの繰り返し回数に一般的な制限はありません。モードは移動せずにアクティブのままにすることができるため、経過時間を設定するか、明示的に停止します。パスが完全に失敗すると、調整タスクは終了します。
- 距離/時間フィールド: 距離 — ターゲットまでの現在の距離 (セル単位) max(abs(dx),abs(dy));高さ — ワールド単位での絶対差 Z;経過 - この Follow が受け入れられてからのミリ秒。距離 > 12 は 12 セルよりも遠くに移動し、経過 >= 30000 - 30 秒後に停止します。 Follow が繰り返し成功すると、カウントダウンが再び始まります。
- キャラクターの状態: self.hp / self.mana / self.stam - 現在の値。 self.hppercent / self.manapercent / self.stampercent - 対応する最大値からのパーセンテージ 0..100。未知の最大値 (<=0) は未知の値を意味します。つまり、この特性の条件は、架空の 0 を受け取るのではなく、トリガーされません。
- キャラクターの論理フィールド: self.poisoned (毒)、self.paralyzed (麻痺)、self.hidden (非表示)。値1/0。条件配列 Follow では、演算子「=」と値 true を含むフィールド「self.paralyzed」のルールは、麻痺すると従うのを停止します。これはルール フィールドの文字列名であり、C# 変数 self ではありません。
- ターゲットフィールド: target.dead - デッド mobile、target.hidden - 非表示、target.visible - クライアントに表示 (CheckLOS ではない)、target.hp / target.hppercent - ロード済み HP/パーセント。 HP max が不明な場合、HP 条件は失敗します。サーバーは他の人のキャラクターの相対スケール HP を送信できるため、hppercent の方が便利です。
- 追加のターゲットフィールド: target.notoriety - ステータス 0..7 (0 不明、1 無実、2 味方、3 灰色、4 犯罪者、5 敵、6殺人者、7 無敵); target.body — ボディの数値graphic。これらはtypeの服ではありません。たとえば、target.notoriety != 2 は、味方ステータスが失われると追跡を停止します。
- 呼び出されると、数値しきい値を含む条件のコピーがキャプチャされます。ソース配列/変数を変更してもモードは更新されません。新しいアレイで Follow を繰り返します。キャンセルされたモードは、条件が満たされなくなっても再開されません。
- 条件は、移動中と、キャラクターがターゲットの近くに立っているときの両方でチェックされます。最大 64 要素の通常のリストが 1 ゲーム フレームでチェックされ、次のチェックは 250 ミリ秒後以降に行われます。より大きなリスト - フレームあたり 64 要素、その後一時停止 250 ミリ秒。経過フィールドは、チェック/フレームの継続時間のしきい値よりも遅く停止する場合があります。これは正確なタイマーではありません。
- リスト全体の最初のチェックが完了するまで、新しいルートは開始されません。条件がすでに満たされている場合、Follow は受け入れられたリクエストに対して 1 を返し、最初のステップを行わずに更新で停止します。前の動作からのステップのパケットがすでに送信されている可能性があります。
- 新しい条件では、ターゲット/プレイヤー/マップの喪失、プレイヤーの死亡、オーナーのキャンセル、Terminateすべておよび手動/その他の移動などの強制停止理由は無効になりません。スクリプト コードはゲーム スレッドでは実行されません。リストされたローカル値のみがチェックされます。
- 座標形式: Follow(x,y,z, distance,running) および Follow(x,y,z, distance,running,stopConditions)。最初の 5 つの引数は必須です。 Follow(x,y,z) は座標の短縮形ではありません。3 つの引数は依然としてターゲット、距離、ランニングを意味します。
- 座標モードでは、条件内の距離はポイントまでの残りの X/Y 距離を意味し、高さはその Z からの絶対差を意味します。時間が経過すると、すべての self.* は通常どおりに動作します。 target.* フィールドは無効です。ポイントには HP、本文、またはステータスがありません。これらを渡そうとすると、古いモードが置き換えられるまでスクリプト エラーが発生します。
- 条件は、最初のルートの前、計算中、およびキャラクターの移動中にチェックされます。何らかの条件がトリガーされると、タスクが削除され、それに属するパスがキャンセルされます。大きなリストの頻度と処理は、文字を追跡する場合と同じです。すでにサーバーに送信されたステップは完了する可能性があります。
- 座標タスクは、その点に到達するか、検索と移動が失敗するか、その点に到達せずに終了すると終了します。到達不可能なポイントへの無限の再試行はトリガーされません。障害物に対するパスファインダーの通常の内部再計算は保持されます。完了後にその場所を離れても、タスクは再開されません。
- パスファインダーがすでに最後のステップを送信してパスを完了しているが、それらのステップがまだ実行中または確認を待機している場合、タスクは引き続き条件をチェックします。送信されたステップのキュー自体は消去されません。通常のサーバーの移動および確認メカニズムによって処理される必要があります。
- リストは、DO ... ループの終わりまたは FOR で List.Add を介して組み立てられ、適切な形式の最後の引数として checks.ToArray() に一度渡されます。反復ごとに再度 Follow を呼び出す必要はありません。これによりモードが置き換えられ、経過時間がリセットされます。行数は少数に限定されませんが、サポートされるフィールドのセットは上記のフィールドに限定されます。
- X/Y/Z を変更せずに2000 ミリ秒経過すると、プレイヤーmobile-Follow は静止ターゲットへのパスを再要求できます。チェックは、Player.Steps と Walker キューが解放された後、検索以外で次の期限が発生し、次のステップが許可された場合にのみ実行されます。ゆっくりとしたペースで移動して確認を待ってもコストはかかりません。送信した歩数は消去されません。座標 Follow は、そのような外部の無限の繰り返しを開始しません。そのパスの復元は、制限されたパスファインダーによって処理されます。
- キャラクターや X/Y/Z 座標への経路に残りの歩数があり、目的地に着いていない間、クライアントは次の一歩を送信できる時間を計測します。送信できる状態が 2 秒続いても一歩も送信キューに入らない場合、現在位置から同じ目的地への経路を再計算します。移動間隔が次の一歩を許し、一時停止、再同期、経路探索、応答待ちの移動要求、歩行アニメーションがない間だけ計測します。サーバーによる移動の拒否は別途処理されます。
- 一般的なパスファインダーは、対応するアクティブなリクエストの移動が拒否された場合に限り、2000 ミリ秒間の方向遷移 X/Y/Z の一時的な禁止を最大 8 まで保存します。ローテーション、未知のシーケンス、再同期、および古い/外部リクエストでは、そのような禁止は発生しません。新しい外部リクエストとマップ/プレイヤー コンテキストの損失により、それらはクリアされます。ロードされたジオメトリ検索は遷移をバイパスしようとします。サーバーの障害をすべて知っているわけではありません。プレーヤーの X/Y/Z を変更せずに、少なくとも 40 ミリ秒の一時停止を伴って、最大 8 の内部再計算が許可されます。完全なパスが存在しないか、この予算が使い果たされているため、ルートは終了します。調整タスクは、送信されたステップを処理した後に完了します。 mobile-Follow は遅延に基づいて再試行する場合があります。
- コントローラーは、AutoWalking という事実ではなく、自身のモーション リクエストの数を比較します。つまり、パスの自然な終端は外部コマンドとみなされません。 StopOwnedPath は保存されている番号を StopAutoWalkIfRequestGeneration に転送します。新しい外部リクエストは古い Follow を終了します。それを停止しても、他の人の新しいルートはキャンセルされません。

<a name="uo-follow-単独で実行できる-c-スクリプト"></a>
## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-follow-簡単な例"></a>
### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.Follow();
UO.Print("Follow: " + Convert.ToString(result));
```

<a name="uo-follow-1最後のターゲットの後に実行---直接スクリプト"></a>
### 1。最後のターゲットの後に実行 - 直接スクリプト

**引数と実行の流れ：**

- リーダー — 最後のターゲットの serial。部隊は到着ではなく、体制の受け入れを確認する。メソッドの終了後、モードはターゲットが停止/損失するまで動作し続けます。

```csharp
var leader = UO.GetSerial("lasttarget");
var accepted = UO.Follow(leader);
if (Truth(Truth(accepted) == true))
{
    UO.Print("Following is enabled; script continues");
}
else
{
    UO.Print("Select a loaded nearby character");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-2-3-マス離れて歩いてから停止---スクリプト関数"></a>
### 2。 3 マス離れて歩いてから停止 - スクリプト関数

**引数と実行の流れ：**

- UO.Wait はミリ秒単位で測定されます。 Follow(0)は一般的なフォローモードをオフにします。その後のターゲットの動きはもう動きを引き起こしません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var leader = UO.GetSerial("lasttarget");
    if (Truth(UO.Follow(leader, 3, false) == 1))
    {
        await Delay(10000);
        UO.Follow(0);
        UO.Print("Following stopped");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-3移動時間を制限し確実にオフにする---シナリオ-クラス"></a>
### 3。移動時間を制限し、確実にオフにする - シナリオ クラス

**引数と実行の流れ：**

- 距離=2、走行=true; 500 ミリ秒を超える最大 20 期待値。 Exists はオブジェクトの存在をチェックしますが、パスの到達可能性はチェックしません。 `finally` は、通常の終了/エラー中にモードを停止します。緊急の所有者のキャンセルはクライアントによってさらに処理されます。

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var leader = UO.GetSerial("leader");
        if (Truth(UO.Follow(leader, 2, true) == 0))
        {
            UO.Print("Cannot start following");
            return null;
        }

        try
        {
            var attempts = 0;
            while (Truth(attempts < 20) && Truth(UO.Exists(leader)))
            {
                await Delay(500);
                attempts = attempts + 1;
            }
        }
        finally
        {
            UO.Follow();
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-follow-4距離hpまたは時間による停車---直接スクリプト"></a>
### 4。距離、HP、または時間による停車 - 直接スクリプト

**引数と実行の流れ：**

- あらゆる条件で停止: ターゲットが 12 セルよりも遠い、または HP が 40% 以内、または 30 秒が経過している。ここはANDではありません。 StopWhen は完全に指定されており、Include に含めることができます。 1 つは到着ではなく受け入れを意味します。

```csharp
var leader = UO.GetSerial("lasttarget");
dynamic[] conditions = new dynamic[checked((int)(2) + 1)];
conditions[0] = StopWhen("distance", ">", 12);
conditions[1] = StopWhen("self.hppercent", "<=", 40);
conditions[2] = StopWhen("elapsed", ">=", 30000);
var accepted = UO.Follow(leader, 2, true, conditions);
if (Truth(accepted == 0))
{
    UO.Print("Cannot follow this target");
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-5事前定義されたサイズを使用せずにリストを介して条件を追加する---スクリプト関数"></a>
### 5。事前定義されたサイズを使用せずにリストを介して条件を追加する - スクリプト関数

**引数と実行の流れ：**

- ターゲットが消えた/死亡した/味方ではなくなった場合、耐久力が5しか残っていない場合、またはZの差が16を超えた場合、停止します。 false は歩くという意味です。 ToArray は条件行のリストを渡します。サイズは事前に指定されていません。ターゲットが味方でなくなった場合、移動は開始されません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var checks = new List<object?>();
    checks.Add(StopWhen("target.hidden", "=", true));
    checks.Add(StopWhen("target.dead", "=", true));
    checks.Add(StopWhen("target.notoriety", "<>", 2));
    checks.Add(StopWhen("self.stam", "<=", 5));
    checks.Add(StopWhen("height", ">", 16));
    var leader = UO.GetSerial("lasttarget");
    var conditions = checks.ToArray();
    UO.Follow(leader, 2, false, conditions);
    return null;
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}
```

<a name="uo-follow-6近づくまで追跡しその後モードを完全にオフにする---シナリオ-クラス"></a>
### 6。近づくまで追跡し、その後モードを完全にオフにする - シナリオ クラス

**引数と実行の流れ：**

- 維持距離 1、停止条件 <=3; 250 ミリ秒ごとにチェックすると、達成の遅れに気づく可能性があります。 15000 ms タイムアウトでは、無期限の追跡は許可されません。 Follow を返しても、3 マスに達せずに受諾を意味します。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        dynamic[] conditions = new dynamic[checked((int)(1) + 1)];
        conditions[0] = StopWhen("distance", "<=", 3);
        conditions[1] = StopWhen("elapsed", ">=", 15000);
        UO.Follow(UO.GetSerial("lasttarget"), 1, true, conditions);
        return null;
    }

    dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
    {
        dynamic[] rule = new dynamic[checked((int)(2) + 1)];
        rule[0] = field;
        rule[1] = comparison;
        rule[2] = threshold;
        return rule;
    }
}
```

<a name="uo-follow-7-do-で条件を収集--サイクルの終了-ステータス-5-または-6-で停止---直接スクリプト"></a>
### 7。 DO で条件を収集 ... サイクルの終了: ステータス 5 または 6 で停止 - 直接スクリプト

**引数と実行の流れ：**

- while は、ステータス要素ごとに個別の条件を収集します。ステータス 5 または 6、自身の HP <=40% または 30000 ミリ秒後に停止します。空のステータスはループをスキップしますが、次の 2 つの条件は残ります。 Follow まで新しい行を追加します。その後リストに変更を加えても、すでにインストールされているコピーは変更されません。バックグラウンド チェックの場合、ループ本体を繰り返す必要はありません。

```csharp
var statuses = new List<object?>();
statuses.Add(5);
statuses.Add(6);
var checks = new List<object?>();
var index = 0;
while (index < statuses.Count)
{
checks.Add(StopWhen("target.notoriety", "=", statuses[index]));
index += 1;
}
checks.Add(StopWhen("self.hppercent", "<=", 40));
checks.Add(StopWhen("elapsed", ">=", 30000));
var accepted = UO.Follow(UO.GetSerial("lasttarget"), 2, true, checks.ToArray());
if (Truth(accepted == 0))
{
    UO.Print("Select a loaded nearby character");
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-8ループ-until-の終わりにある独自の式とfinally-での必須の停止---スクリプト関数"></a>
### 8。ループ UNTIL の終わりにある独自の式と、Finally での必須の停止 - スクリプト関数

**引数と実行の流れ：**

- StopEscort(リーダー、startedAt) ​​は、bool 互換の 1/0 を返します: 12 セルを超えるターゲット、または自身の HP <=30 または 30 秒が経過しました。 || を追加(別の条件); 2 つのチェックを必須で組み合わせるには、(conditionA &&conditionB) を使用します。不明な HP は 0 と読み取れます。その後、この例は開始を拒否します。スクリプトの実行中、およそ 250 ミリ秒ごとに式をチェックします。スクリプトを一時停止すると、これらのチェックも一時停止されます。最後に、通常の終了/エラー時に停止をディスパッチします。所有者のキャンセルはクライアントによってさらに追跡されます。ターゲットが消滅し、クライアントがすでに Follow を停止している場合、このループはタイムアウト チェックまでに自然に終了します。メソッドの終了後に作業するには、前の例と同様に 4 番目の引数を使用します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var leader = UO.GetSerial("lasttarget");
    var startedAt = Now();
    if (Truth(leader == "0x00000000") || Truth(StopEscort(leader, startedAt)))
    {
        return null;
    }

    if (Truth(UO.Follow(leader, 2, true) == 0))
    {
        return null;
    }

    try
    {
        do
        {
            UO.Wait(250);
        }
        while (!StopEscort(leader, startedAt));
    }
    finally
    {
        UO.Follow(0);
    }

    return null;
}

dynamic StopEscort(dynamic leader, dynamic startedAt)
{
    return (UO.GetDistance(leader) > 12) || (UO.GetHP("self") <= 30) || (Now() - startedAt >= 30000);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-9-run-to-exact-x-y-z---script-class"></a>
### 9。 Run to Exact X, Y, Z - Script Class

**引数と実行の流れ：**

- 5 つの引数: X=1445、Y=1690、Z=0、許容誤差 X/Y=0、実行。戻り 1 は、到着が完了したことではなく、受諾を意味します。そこに到達すると、タスクは完全にオフになります。手動で早期に停止するには、UO.Follow(0) に電話してください。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var accepted = UO.Follow(1445, 1690, 0, 0, true);
        if (Truth(accepted == 0))
        {
            UO.Print("Coordinate task was not accepted");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-follow-10-hp麻痺または時間に応じて停止のあるポイントへ---直接スクリプト"></a>
### 10。 HP、麻痺、または時間に応じて停止のあるポイントへ - 直接スクリプト

**引数と実行の流れ：**

- HP <=40%、麻痺、または 30 秒後に、クライアントは現在のパスを停止します。それ以外の場合、タスクは (1445,1690) の 2 X/Y セル以内、厳密には Z=0 で終了します。チェックは経路探索中と移動中の両方で継続されます。これは開始前に 1 回限りのチェックではありません。 target.* はここでは適用されません。

```csharp
var checks = new List<object?>();
checks.Add(StopWhen("self.hppercent", "<=", 40));
checks.Add(StopWhen("self.paralyzed", "=", true));
checks.Add(StopWhen("elapsed", ">=", 30000));
UO.Follow(1445, 1690, 0, 2, true, checks.ToArray());

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}
```

<a name="uo-follow-11要点に進みますがエスコートを-3-セル前で終了するのはスクリプトの機能です"></a>
### 11。要点に進みますが、エスコートを 3 セル前で終了するのはスクリプトの機能です

**引数と実行の流れ：**

- 呼び出し内の distance=0 は正確な到着を指定しますが、 distance<=3 条件は、次のチェックでそのような距離が検出されたときにタスクをより早く終了します。 false は歩くことを意味します。 Z>16 または 20000 ミリ秒の差もタスクを停止します。方向は通行可能を保証するものではありません。オフセットをルート ポイントに置き換えます。

<a name="uo-follow-標準走行速度"></a>
## 標準走行速度

最小ステップ間隔: ウォーキング - ウォーキング 400 ミリ秒、ランニング 200 ミリ秒。乗車 - ウォーキング 200 ミリ秒、ランニング 100 ミリ秒。

これらは標準的なクライアント制限であり、シャードに対して自動的に定義される設定ではありません。サーバーの速度とフライト モードは個別にカウントされます。スクリプト タイマーは動作を遅くする可能性がありますが、これらの制限は軽減されません。

ステップ、ルート、Follow、マウス/キー コントロール、マップはキャラクターの共有キューを使用します。サーバーによるルートの置き換え、方向転換、または位置の調整では、ステップ要求後の残りの一時停止はキャンセルされません。遅延の後は、ドロップされたフレームを補うための高速バーストはありません。確認を待っていたり、障害物があったり、コミュニケーションが不十分だったりすると、動きが遅くなる可能性があります。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var checks = new List<object?>();
    checks.Add(StopWhen("distance", "<=", 3));
    checks.Add(StopWhen("height", ">", 16));
    checks.Add(StopWhen("elapsed", ">=", 20000));
    var x = UO.GetX("self") + 10;
    var y = UO.GetY("self");
    var z = UO.GetZ("self");
    UO.Follow(x, y, z, 0, false, checks.ToArray());
    return null;
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-follow-コマンドの実装"></a>
## コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-follow-uofollow--uofollow"></a>
### `UO.Follow()` — `UO.Follow()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](JA-Runtime-Helpers-7#helper-7919b7b812b312c4).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a name="uo-follow-uofollowtarget--uofollowany"></a>
### `UO.Follow(target)` — `UO.Follow(Any)`

**引数:** `target` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](JA-Runtime-Helpers-7#helper-7919b7b812b312c4).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a name="uo-follow-uofollowtarget-distance--uofollowanyany"></a>
### `UO.Follow(target, distance)` — `UO.Follow(Any,Any)`

**引数:** `target` (Any), `distance` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](JA-Runtime-Helpers-7#helper-7919b7b812b312c4).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a name="uo-follow-uofollowtarget-distance-running--uofollowanyanyany"></a>
### `UO.Follow(target, distance, running)` — `UO.Follow(Any,Any,Any)`

**引数:** `target` (Any), `distance` (Any), `running` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](JA-Runtime-Helpers-7#helper-7919b7b812b312c4).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a name="uo-follow-uofollowtarget-distance-running-stopconditions--uofollowanyanyanyany"></a>
### `UO.Follow(target, distance, running, stopConditions)` — `UO.Follow(Any,Any,Any,Any)`

**引数:** `target` (Any), `distance` (Any), `running` (Any), `stopConditions` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](JA-Runtime-Helpers-F#helper-ffb51c852a49da33).
- [`InjectionScript.Runtime.FollowStopCondition.Parse`](JA-Runtime-Helpers-8#helper-80b4cf5425c285da): `FollowStopCondition.Parse(values[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](JA-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[2])`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values =>

                {

                    FollowStopCondition[] conditions = FollowStopCondition.Parse(values[3]);

                    return new InjectionValue(bridge is IApiConditionalFollowBridge follow

                        ? follow.Follow(GetObject(values[0]), NumberConversions.ToInt(values[1]), ToBoolean(values[2]), conditions) : 0);

                }
```

<a name="uo-follow-uofollowx-y-z-distance-running--uofollowanyanyanyanyany"></a>
### `UO.Follow(x, y, z, distance, running)` — `UO.Follow(Any,Any,Any,Any,Any)`

**引数:** `x` (Any), `y` (Any), `z` (Any), `distance` (Any), `running` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](JA-Runtime-Helpers-E#helper-eca321d6e19568f7).
- [`InjectionScript.Runtime.FollowStopCondition.Parse`](JA-Runtime-Helpers-8#helper-80b4cf5425c285da): `FollowStopCondition.Parse(values[5], coordinateGoal: true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](JA-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[4])`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        FollowStopCondition[] conditions = count == 6

                            ? FollowStopCondition.Parse(values[5], coordinateGoal: true) : Array.Empty<FollowStopCondition>();

                        return new InjectionValue(bridge is IApiCoordinateFollowBridge follow

                            ? follow.FollowPoint(NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]),

                                NumberConversions.ToInt(values[2]), NumberConversions.ToInt(values[3]), ToBoolean(values[4]), conditions) : 0);

                    }
```

<a name="uo-follow-uofollowx-y-z-distance-running-stopconditions--uofollowanyanyanyanyanyany"></a>
### `UO.Follow(x, y, z, distance, running, stopConditions)` — `UO.Follow(Any,Any,Any,Any,Any,Any)`

**引数:** `x` (Any), `y` (Any), `z` (Any), `distance` (Any), `running` (Any), `stopConditions` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](JA-Runtime-Helpers-E#helper-eca321d6e19568f7).
- [`InjectionScript.Runtime.FollowStopCondition.Parse`](JA-Runtime-Helpers-8#helper-80b4cf5425c285da): `FollowStopCondition.Parse(values[5], coordinateGoal: true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](JA-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[4])`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        FollowStopCondition[] conditions = count == 6

                            ? FollowStopCondition.Parse(values[5], coordinateGoal: true) : Array.Empty<FollowStopCondition>();

                        return new InjectionValue(bridge is IApiCoordinateFollowBridge follow

                            ? follow.FollowPoint(NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]),

                                NumberConversions.ToInt(values[2]), NumberConversions.ToInt(values[3]), ToBoolean(values[4]), conditions) : 0);

                    }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getdir"></a>

## 高さの自動選択

`z` に `"all"` を指定すると、経路探索は X と Y から指定距離内の到達可能な高さを選びます。高さを指定する場合は数値の Z を使用します。`height` の許容差は数値の Z にのみ適用されます。

```csharp
var accepted = UO.Follow(1430, 1660, "all", 0, true);
```
