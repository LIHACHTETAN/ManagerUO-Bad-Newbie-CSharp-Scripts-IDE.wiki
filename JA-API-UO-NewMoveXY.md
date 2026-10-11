[Українська](API-UO-NewMoveXY) · [Русский](RU-API-UO-NewMoveXY) · [English](EN-API-UO-NewMoveXY) · [Deutsch](DE-API-UO-NewMoveXY) · [Français](FR-API-UO-NewMoveXY) · [Italiano](IT-API-UO-NewMoveXY) · [Español](ES-API-UO-NewMoveXY) · [繁體中文](ZH-TW-API-UO-NewMoveXY) · [日本語](JA-API-UO-NewMoveXY) · [한국어](KO-API-UO-NewMoveXY)

# UO.NewMoveXY

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
```

キャラクターを X/Y に移動し、終了を待って目標の達成を確認します。追加の制限とコールバックをサポートします。

## 引数

- `Xdst` — 目的地の世界座標 X、0..65535。ここはserial やガンプ内の位置ではありません。
- `x` — 目的地の世界座標 X、0..65535。ここはserial やガンプ内の位置ではありません。
- `Ydst` — 目的地のワールド Y 座標、0..65535。
- `y` — 目的地のワールド Y 座標、0..65535。
- `Optimized` - true - 前方のパスを検索および確認する通常モード。 false - ヒューリスティックと最近接ステップのチェックを削減します。 false は障害物回避を無効にしません。
- `Accuracy` — セル内の X と Y の許容値: 両方の偏差がその範囲内に収まる必要があります。値は 0..20 の範囲に制限されます。 0 には正確な X/Y が必要です。
- `Running` - true/1 - リクエストの実行、false/0 - ステップ。サーバー動作の遅延は継続します。速度倍率ではありません。
- `timeout` — ミリ秒単位のオプションの待機制限。引数 0 が欠落しており、負の値は、この追加制限がないことを示します。
- `maxSteps` — ネットワークパケットではなく、観測された位置変化のオプションの制限。 0/陰性/不在 - この制限なし。ポーリング間にいくつかのステップが存在する可能性があるため、これは正確なセルカウンターではありません。
- `maxDistance` — ターゲットまでの初期距離 max(abs(dx),abs(dy)) のオプション制限。 0/不在はそれを無効にします。これは、トラバース中に許容される偏差ではなく、見つかったパスの長さでもありません。
- `AccuracyZ` — 高さの許容差: abs(実際の Z - 必要な Z)、0..255 によって制限されます。ゼロには正確な高度が必要です。 255 は基本的に Z リミットを無効にします。 NewMoveXY の場合、ターゲット Z は召喚時のキャラクターの Z と等しくなります。デフォルトの許容誤差は 255 です。
- `avoidMobiles` — オプションのフラグ: true は、考慮される文字を通過することを禁止します。 false はその試みを許可します。引数なしでは、moveThroughNPC が使用されます。サーバーは依然としてアクセスを拒否する可能性があります。
- `openDoors` — 途中でドアを開けるためのオプションのフラグ。引数なしでは、moveOpenDoor が使用されます。 true では、ロックされたドアにはアクセスできません。
- `stopOnStuck` - true は、約 1000 ms の計画の後、X/Y/Z が変化していない場合、0 で移動を完了します。アクティブな検索と再計算部分はこのタイマーをリセットします。個別のタイムアウトは引き続き動作します。デフォルトはfalseです。

## 戻り値

int 1 - チェックの最後に、キャラクターは、チャレンジ前にすでにそこにいたときを含め、指定された許容範囲 X/Y/Z 内にあります。 int 0 - 無効な座標、発射失敗、未到達点、またはトリガーされた停止条件。歩数やserialではありません。緊急キャンセルの場合は、通常0に戻らず、手続きが中止されます。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

## 動作

- 完全な A* ルートは、最初のステップの前に、クライアント更新間の短い部分で構築されます。 Optimized=true の場合、パスの次の 4 セルがチェックされます。 false が最も近いステップの場合。これはすでに計算された経路のチェックであり、ルート全体の距離やマウスを動かしたときの迂回スライダーではありません。
- サーバー障害 DenyWalk または新しい障害物により、ステップのキューを完了した後、現在の位置からの再計算が要求されます。繰り返しの数と再計算の頻度は制限されています。どのパスも 0 で移動を終了することはできません。
- ルートは、それを開始したプロシージャに属します。その緊急停止により、残りの自動パスがキャンセルされます。別の実行またはユーザーがすでにルートを置き換えている場合、前の所有者をキャンセルしても新しいルートには影響しません。すでに送信されたステップは呼び出されません。
- SetBadLocation と SetBadObject は、ルートの開始時に現在のランタイムの禁止事項のスナップショットとして使用されます。これらは内部の再計算中に保存されます。リストを変更またはクリアすると、すでに進行中のルートが上書きされるのではなく、次のルートに影響します。
- リクエストを受け入れた後、呼び出しはスクリプト スレッドで待機します。初期検索と再計算はゲーム ストリーム上でチャンク単位で実行されます。最大 32 ノード拡張とチャンクあたり約 1 ミリ秒のソフト バジェットです。 1 回の複雑な細胞チェックやカード読み取りでは、この予算を超える場合があります。部分の間では、クライアントは更新を続けます。合計検索制限は 10000 ノードのままです。
- タイムアウトはリクエストが受け入れられた後にカウントされ、その後の検索と再計算の部分が含まれます。 stopOnStuck は、実行中の検索を文字のスタックとはみなしません。計画が完了すると、位置の変更は再度考慮されません。最後の 1/0 は、パスの準備状況だけでなく、実際の座標をチェックします。
- 結果にはクライアントのローカル位置が考慮されます。その後のサーバー修正はまだ可能です。異なるルーチンから競合する移動コマンドを実行すると、キャラクターの全体的なルートが変更されます。
- 設定 moveCheckStamina、moveExitOnDisconnect、moveOpenDoor、moveThroughCorner、moveThroughNPC、moveHeuristicMult、moveTurnCost、moveBetweenTwoCorners はパフォーマンスに影響します。明示的な avoidMobiles/openDoors は、この呼び出しに対応する値をオーバーライドします。
- 結果 0 は正確な原因を示していません。座標、接続、スタミナ、ログを確認します。 UO.Wait と試行回数制限なしで動きを際限なく繰り返さないでください。
- メイン ブリッジは、リクエスト番号、プレーヤー/パスファインダー/マップ インスタンス、およびマップ インデックスを記録します。新しいリクエスト、コンテキストの変更、または最終的な拒否では、0 が与えられます。座標と最後のコールバックを読み取った後、チェックが繰り返されます。タイムアウト、maxSteps、およびコールバック=0 は、保存されたリクエストを停止するだけであり、新しい外部ルートは停止しません。一時的にブロックされても、回復がまだアクティブである間は所有権を失うことはなく、待機は継続されます。 IApiMovementOwnershipBridge のない外部レガシー ブリッジの場合、以前の互換性のあるメカニズムが保持されます。
- 一般的なパスファインダーは、対応するアクティブなリクエストの移動が拒否された場合に限り、2000 ミリ秒間の方向遷移 X/Y/Z の一時的な禁止を最大 8 まで保存します。ローテーション、未知のシーケンス、再同期、および古い/外部リクエストでは、そのような禁止は発生しません。新しい外部リクエストとマップ/プレイヤー コンテキストの損失により、それらはクリアされます。ロードされたジオメトリ検索は遷移をバイパスしようとします。サーバーの障害をすべて知っているわけではありません。プレーヤーの X/Y/Z を変更せずに、少なくとも 40 ミリ秒の一時停止を伴って、最大 8 の内部再計算が許可されます。完全なパスが存在しないか、この予算が使い果たされているため、ルートは終了します。調整タスクは、送信されたステップを処理した後に完了します。 mobile-Follow は遅延に基づいて再試行する場合があります。

C# のステップ コールバックは、RegisterStepCallback(name, Func<int,int,int,bool>) または Func<int,int,int,int> を介して明示的に登録されます。 x/y/z 座標は int として送信されます。 false/0 はルートを停止し、true/ゼロ以外の番号は継続します。登録は現在の実行では有効であり、それとともに解放されます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。次のポイントに到達し、結果を確認します - 直接スクリプト

**引数と実行の流れ：**

- x/y — 世界ターゲット。 Optimized=true、Accuracy=0 は正確な X/Y を必要とし、Running=false は歩行を指定します。
- ok - int 1 または 0、通過したセルの数ではありません。ターゲットは現在のマップ上で利用可能である必要があります。

```csharp
var x = UO.GetX() + 3;
var y = UO.GetY();
var ok = UO.NewMoveXY(x, y, true, 0, false);
if (Truth(ok))
{
    UO.Print("Destination reached");
}
else
{
    UO.Print("Destination not reached");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。時間と距離を制限して走る - スクリプト機能

**引数と実行の流れ：**

- 1445/1690 - 目標の例;精度=1 では、近くに駐車できます。走行中=true。 StepCallback=0 はコールバックを無効にします。
- タイムアウト=5000ミリ秒; maxSteps=100 観察された動き。 maxDistance=30を原点からチェックします。
- AccuracyZ=255 には床は必要ありません。 avoidMobiles=true、openDoors=true、stopOnStuck=true には、これらの条件が含まれます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.NewMoveXY(1445, 1690, true, 1, true, 0, 5000, 100, 30, 255, true, true, true);
    UO.Print("Move result: " + Convert.ToString(ok));
    return null;
}
```

### 3。コールバックでの耐久性のテスト - スクリプト クラス

**引数と実行の流れ：**

- StepCallback="AfterStep" は 3 つの座標を受け取ります。 RegisterStepCallback 登録により、名前が bool デリゲートに関連付けられます。 Stamina <= 10 の場合、false に戻り、動きを停止します。 true がルートを続行します。
- timeout=5000ms は待機時間を制限します。コールバックは変更が通知された後に呼び出されますが、すべてのネットワーク ステップで保証されるわけではありません。長時間の待ち時間や新しいルートを設定しないでください。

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
        var stepRegistration = RegisterStepCallback("AfterStep", AfterStep);
        var ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), true, 0, false, "AfterStep", 5000);
        UO.Print("Move result: " + Convert.ToString(ok));
        return null;
    }

    bool AfterStep(int x, int y, int z)
    {
        UO.Print("Position: " + Convert.ToString(x) + "," + Convert.ToString(y) + "," + Convert.ToString(z));
        return UO.Stamina() > 10;
    }

    private IDisposable RegisterStepCallback(string name, Func<int, int, int, bool> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterStepCallback(name, handler);
    private IDisposable RegisterStepCallback(string name, Func<int, int, int, int> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterStepCallback(name, handler);
}
```

### 4。 GoToPoint: 完全なヘルパー関数コードと Main - 直接スクリプト

**引数と実行の流れ：**

- GoToPoint は、この例専用のヘルパー関数です。その 4 つのパラメータ x/y/accuracy/running は関数宣言の上に記述されています。関数の完全な本体は、コピーされた同じブロック内にあります。
- Main はターゲットを評価し、GoToPoint を呼び出します。これは、optimized=true、callback=0、timeout=8000、および maxSteps=100 を追加し、NewMoveXY を 1 回呼び出して、返された int を Main に返します。
- NewMoveXY は組み込みのクライアント コマンドです。その A* 検索、パテンシー チェック、およびサーバー ステップの処理は、このスクリプトの追加の隠しプロシージャではなく、クライアントに実装されます。
- この例では、コールバックが無効になっています。別の例でコールバック名を指定するか、追加のスクリプト関数を呼び出す場合は、その定義も完全に指定する必要があります。
- C# で (到達!= 0) かどうかを確認します。数値結果 0 は失敗を示します。 int と bool を直接比較することは認められません。緊急キャンセルは実行を中断するため、false を返す必要はありません。

```csharp
var x = UO.GetX() + 3;
var y = UO.GetY();
var reached = GoToPoint(x, y, 0, true);
if (Truth(Truth(reached) == true))
{
    UO.Print("Destination reached");
}
else
{
    UO.Print("Destination not reached");
}

dynamic GoToPoint(dynamic x, dynamic y, dynamic accuracy, dynamic running)
{
    dynamic optimized = true;
    var callback = 0;
    var timeout = 8000;
    var maxSteps = 100;
    var reached = UO.NewMoveXY(x, y, optimized, accuracy, running, callback, timeout, maxSteps);
    return reached;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
