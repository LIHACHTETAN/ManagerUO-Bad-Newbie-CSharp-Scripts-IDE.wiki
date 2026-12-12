# UO.MoveXYZ

[内部関数の役割とソースコード](JA-Runtime-Movement-Internals#script-move)

[Українська](UO-Topic-movement#uo-movexyz) · [Русский](RU-UO-Topic-movement#uo-movexyz) · [English](EN-UO-Topic-movement#uo-movexyz) · [Deutsch](DE-UO-Topic-movement#uo-movexyz) · [Français](FR-UO-Topic-movement#uo-movexyz) · [Italiano](IT-UO-Topic-movement#uo-movexyz) · [Español](ES-UO-Topic-movement#uo-movexyz) · [繁體中文](ZH-TW-UO-Topic-movement#uo-movexyz) · [日本語](JA-UO-Topic-movement#uo-movexyz) · [한국어](KO-UO-Topic-movement#uo-movexyz)

<a name="uo-movexyz-c-のシグネチャ"></a>
## C# のシグネチャ

```csharp
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout, object? maxSteps);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout, object? maxSteps, object? avoidMobiles);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout, object? maxSteps, object? avoidMobiles, object? openDoors);
```

別々の水平許容値と垂直許容値を使用して、キャラクターをワールド内の点に移動します。

<a name="uo-movexyz-引数"></a>
## 引数

- `x` — 必須 int: 現在のマップ上の目的地 0..65535 のワールド X 座標。ガンプコーデではありません。
- `y` — 必須 int: 現在のマップ上の目的地、0..65535 のワールド Y 座標。
- `z` — 必須 int: ターゲット ワールドの高さ - 128..127。これは階数ではなく表面の高さです。
- `accuracyXY` - 必須 int。セル内のX と Y の許容値: 両方の偏差がその範囲内に収まる必要があります。値は 0..20 の範囲に制限されます。 0 には正確な X/Y が必要です。
- `accuracyZ` - 必須 int。高さの許容差: ABS (実際の Z - 必須 Z)、0..255 に制限されます。ゼロには正確な高度が必要です。 255 は、実質的に Z の制限を無効にします。
- `running` — 必須のブールフラグ。 true/1 — リクエストの実行、false/0 — ステップ。サーバー動作の遅延は継続します。速度倍率ではありません。
- `timeout` — ミリ秒単位のオプションの待機制限。引数 0 が欠落しており、負の値は、この追加制限がないことを示します。カウントダウンは、ルートの実行が受け入れられた後に始まります。これは、ルートの準備に伴う通話全体の継続時間に対する厳密な制限ではありません。
- `maxSteps` — ネットワークパケットではなく、観測された位置変化のオプションの制限。 0/陰性/不在 - この制限なし。ポーリング間にいくつかのステップが存在する可能性があるため、これは正確なセルカウンターではありません。
- `avoidMobiles` — オプションのフラグ: true は、考慮される文字を通過することを禁止します。 false はその試みを許可します。引数なしでは、moveThroughNPC が使用されます。サーバーは依然としてアクセスを拒否する可能性があります。
- `openDoors` — 途中でドアを開けるためのオプションのフラグ。引数なしでは、moveOpenDoor が使用されます。 true では、ロックされたドアにはアクセスできません。

<a name="uo-movexyz-戻り値"></a>
## 戻り値

int 1 - チェックの最後に、キャラクターは、チャレンジ前にすでにそこにいたときを含め、指定された許容範囲 X/Y/Z 内にあります。 int 0 - 無効な座標、発射失敗、未到達点、またはトリガーされた停止条件。歩数やserialではありません。緊急キャンセルの場合は、通常0に戻らず、手続きが中止されます。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

<a name="uo-movexyz-動作"></a>
## 動作

- 仕組み、ステップ 1: 座標、設定された接続および耐久条件を確認します。キャラクターがすでに accuracyXY と accuracyZ 内にある場合は、新しいルートを作成せずにすぐに 1 を返します。
- ステップ 2: 路面の高さ、障害物、選択された通過条件を考慮して、現在の地図上にルートを構築します。ここのコマンド内で最適化モードが有効になっています。このようなパラメータを MoveXYZ に渡す必要はありません。
- ステップ 3: ルートに沿ってウォーキングまたはランニングを開始し、現在の手順の結果を待ちます。呼び出しの後の行は、呼び出しが完了した後に実行されます。クライアント インターフェイスは引き続き動作します。
- ステップ 4: ステップが失敗した場合、または新たな障害物が発生した場合、クライアントは現在位置からルートを再計算できます。試みには限界があります。タイムアウトが発生したり、目標を超えて観察可能な移動の限界に達した場合、移動は0で停止します。
- ステップ 5: 移動終了後、クライアントの実際の X/Y/Z をターゲットと比較します。 abs(X-x)<=accuracyXY、abs(Y-y)<=accuracyXY、および abs(Z-z)<=accuracyZ の両方が必要です。たとえば、ターゲット 1279/540/20 に許容誤差 1 および 2 X=1278..1280、Y=539..541 が適しています。 Z=18..22。
- 最小形式には 6 つの引数 UO.MoveXYZ(1279,540,20,1,2,true) が含まれます。追加の引数は、タイムアウト、maxSteps、avoidMobiles、openDoors の順序で右側に追加されます。 openDoors を指定するには、前の位置も渡す必要があります。カンマ間の空白はサポートされていません。
- ルートは、それを開始したプロシージャに属します。その緊急停止により、残りの自動パスがキャンセルされます。別の実行またはユーザーがすでにルートを置き換えている場合、前の所有者をキャンセルしても新しいルートには影響しません。すでに送信されたステップは呼び出されません。
- SetBadLocation と SetBadObject は、ルートの開始時に現在のランタイムの禁止事項のスナップショットとして使用されます。これらは内部の再計算中に保存されます。リストを変更またはクリアすると、すでに進行中のルートが上書きされるのではなく、次のルートに影響します。
- UO.LimitMove は目的地の距離を制限します。初期値 2000、0 は無制限です。4096 ステップ／ノード、10000 ノードの隠れた上限はありません。処理は分割され停止できます。GetPathArray は moveThroughNPC のスタミナ閾値と moveOpenDoor を使います。
- タイムアウトはリクエストが受け入れられた後にカウントされ、その後の検索と再計算の部分が含まれます。最後の 1/0 は、パスの準備状況だけでなく、実際の座標をチェックします。
- 結果にはクライアントのローカル位置が考慮されます。その後のサーバー修正はまだ可能です。異なるルーチンから競合する移動コマンドを実行すると、キャラクターの全体的なルートが変更されます。
- 設定 moveCheckStamina、moveExitOnDisconnect、moveOpenDoor、moveThroughCorner、moveThroughNPC、moveHeuristicMult、moveTurnCost、moveBetweenTwoCorners はパフォーマンスに影響します。明示的な avoidMobiles/openDoors は、この呼び出しに対応する値をオーバーライドします。
- 結果 0 は正確な原因を示していません。座標、接続、スタミナ、ログを確認します。 UO.Wait と試行回数制限なしで動きを際限なく繰り返さないでください。
- メイン ブリッジは、リクエスト番号、プレーヤー/パスファインダー/マップ インスタンス、およびマップ インデックスを記録します。新しいリクエスト、コンテキストの変更、または最終的な拒否では、0 が与えられます。座標を読み取った後、チェックが繰り返されます。タイムアウトとmaxSteps は、保存されたリクエストを停止するだけであり、新しい外部ルートは停止しません。一時的にブロックされても、回復がまだアクティブである間は所有権を失うことはなく、待機は継続されます。 IApiMovementOwnershipBridge のない外部レガシー ブリッジの場合、以前の互換性のあるメカニズムが保持されます。
- 指定した座標への経路に残りの歩数があり、目的地に着いていない間、クライアントは次の一歩を送信できる時間を計測します。送信できる状態が 2 秒続いても一歩も送信キューに入らない場合、現在位置から同じ目的地への経路を再計算します。移動間隔が次の一歩を許し、一時停止、再同期、経路探索、応答待ちの移動要求、歩行アニメーションがない間だけ計測します。 送信した一歩の承認と拒否は、サーバーから実際に応答があったときだけ確定します。 設定済みの `timeout`、`maxSteps` の上限、または手動停止により、コマンドが先に終了する場合があります。
- 一般的なパスファインダーは、対応するアクティブなリクエストの移動が拒否された場合に限り、2000 ミリ秒間の方向遷移 X/Y/Z の一時的な禁止を最大 8 まで保存します。ローテーション、未知のシーケンス、再同期、および古い/外部リクエストでは、そのような禁止は発生しません。新しい外部リクエストとマップ/プレイヤー コンテキストの損失により、それらはクリアされます。ロードされたジオメトリ検索は遷移をバイパスしようとします。サーバーの障害をすべて知っているわけではありません。プレーヤーの X/Y/Z を変更せずに、少なくとも 40 ミリ秒の一時停止を伴って、最大 8 の内部再計算が許可されます。完全なパスが存在しないか、この予算が使い果たされているため、ルートは終了します。調整タスクは、送信されたステップを処理した後に完了します。 mobile-Follow は遅延に基づいて再試行する場合があります。

<a name="uo-movexyz-単独で実行できる-c-スクリプト"></a>
## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-movexyz-簡単な例"></a>
### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.MoveXYZ(UO.GetX() + 1, UO.GetY(), UO.GetZ(), 0, 0, false);
UO.Print("MoveXYZ: " + Convert.ToString(result));
```

<a name="uo-movexyz-1同じ高さにある隣接セル---直接スクリプト"></a>
### 1。同じ高さにある隣接セル - 直接スクリプト

**引数と実行の流れ：**

- x/y/z はターゲット点です。 accuracyXY=0 および accuracyZ=0 には正確な位置が必要です。
- running=false - ウォーキング。隣接するサーフェスの高さが異なる場合、結果は 0 になる可能性があります。

```csharp
var ok = UO.MoveXYZ(UO.GetX() + 1, UO.GetY(), UO.GetZ(), 0, 0, false);
UO.Print(Convert.ToString(ok));
```

<a name="uo-movexyz-2必要な高さの点にアプローチし結果を確認する---スクリプト関数"></a>
### 2。必要な高さの点にアプローチし、結果を確認する - スクリプト関数

**引数と実行の流れ：**

- 準備: キャラクターがゲーム内に存在し、ポイントが現在のマップ上に存在する必要があります。 1279/540/20 はトレーニング座標です。サーフェスの実際の高さを含む、使用可能なポイントに置き換えます。
- 1。 destinationX=1279 は最初の引数、ターゲットの X ワールド座標です。
- 2。 destinationY=540 は 2 番目の引数、ターゲットの Y ワールド座標です。
- 3。 destinationZ=20 — 3 番目の引数、高さ。チームは通路または階段を見つけなければなりません。値 20 自体はフロアに転送されません。
- 4。 accuracyXY=1 を使用すると、各水平座標に沿って 1 つのセル内で終了できます。斜めに隣接するセルも適しています。
- 5。 accuracyZ=2 では、18 から 22 までの高さを許可します。別のフロアでの X/Y マッチだけでは成功には十分ではありません。
- 6。 running=true リクエストが実行中です。歩行の場合は、true を false に置き換えます。
- 7。 timeout=8000 は、ルート開始後の待機を 8 秒に制限します。この時間が経過すると、まだ動作が進行中ですが、コマンドは動作を停止し、0 を返します。
- 8。 maxSteps=100 は、観察される位置変化の数を制限します。これは、通過した正方形の正確な数ではありません。ポーリングの間に複数のステップが発生する場合があります。
- 9。 avoidMobiles=true は、ルートの計算時に考慮される文字の通過を禁止します。
- 10。 openDoors=true は、途中でドアを開ける試みを許可します。このフラグは、ロックされたドアやサーバーの制限を回避しません。
- 通話終了後、到達した人は int 1 または 0 を受信します。 == 1 に達した場合は成功分岐を実行します。 else は、コマンドを際限なく繰り返すことなく、目標の達成に失敗した場合に処理します。
- 最後の行は、確認のために現在の X/Y/Z を出力します。プロシージャが中止されると、この出力を含むそれ以降の行は実行されません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var destinationX = 1279;
    var destinationY = 540;
    var destinationZ = 20;
    var accuracyXY = 1;
    var accuracyZ = 2;
    dynamic running = true;
    var timeout = 8000;
    var maxSteps = 100;
    dynamic avoidMobiles = true;
    dynamic openDoors = true;
    var reached = UO.MoveXYZ(destinationX, destinationY, destinationZ, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors);
    if (Truth(reached == 1))
    {
        UO.Print("Destination reached");
    }
    else
    {
        UO.Print("Destination not reached; check the path and limits");
    }

    UO.Print("Position: " + Convert.ToString(UO.GetX()) + "," + Convert.ToString(UO.GetY()) + "," + Convert.ToString(UO.GetZ()));
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-movexyz-3制限付きでの走行とドアを開けることの禁止---シナリオクラス"></a>
### 3。制限付きでの走行とドアを開けることの禁止 - シナリオクラス

**引数と実行の流れ：**

- x/y/z=1445/1690/0; accuracyXY=1, accuracyZ=3; running=true.
- 観察された動きのタイムアウト=5000、maxSteps=60、avoidMobiles=true、openDoors=false。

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
        var ok = UO.MoveXYZ(1445, 1690, 0, 1, 3, true, 5000, 60, true, false);
        UO.Print("Result: " + Convert.ToString(ok));
        return null;
    }
}
```

<a name="uo-movexyz-4スクリプト内にコメントを含む既製の関数---ダイレクト-スクリプト"></a>
### 4。スクリプト内にコメントを含む既製の関数 - ダイレクト スクリプト

**引数と実行の流れ：**

- # の付いた行は C# コメントです。コピー中に保存され、実行されません。この例には、関数 GoToPoint と実行可能なプロシージャ Main という両方の必要な部分が含まれています。
- 6 つのパラメータ GoToPoint はすべて、変更せずに MoveXYZ に渡されます。関数内では、8000 ミリ秒、100 観測された位置変化、キャラクターの移動、およびドアの開きという 4 つの追加パラメーターが指定されます。
- この目的には、1279/540/20、公差1/2 X=1278..1280、Y=539..541、Z=18..22が適しています。 18..22 を超える別の高度にあるポイントには到達したとみなされません。
- これは実際のコマンドのラッパーであり、スクリプト内のパスファインディングの 2 番目の実装ではありません。追加の GetPathArray を呼び出したり、無限の再試行をトリガーしたりすることはありません。達成されなかった場合、呼び出し側プロシージャは 0 を受け取り、さらなるアクションを選択します。

<a name="uo-movexyz-標準走行速度"></a>
## 標準走行速度

最小ステップ間隔: ウォーキング - ウォーキング 400 ミリ秒、ランニング 200 ミリ秒。乗車 - ウォーキング 200 ミリ秒、ランニング 100 ミリ秒。

これらは標準的なクライアント制限であり、シャードに対して自動的に定義される設定ではありません。サーバーの速度とフライト モードは個別にカウントされます。スクリプト タイマーは動作を遅くする可能性がありますが、これらの制限は軽減されません。

ステップ、ルート、Follow、マウス/キー コントロール、マップはキャラクターの共有キューを使用します。サーバーによるルートの置き換え、方向転換、または位置の調整では、ステップ要求後の残りの一時停止はキャンセルされません。遅延の後は、ドロップされたフレームを補うための高速バーストはありません。確認を待っていたり、障害物があったり、コミュニケーションが不十分だったりすると、動きが遅くなる可能性があります。

```csharp
var reached = GoToPoint(1279, 540, 20, 1, 2, true);
if (Truth(Truth(reached) == true))
{
    UO.Print("Destination reached");
}
else
{
    UO.Print("Destination not reached");
}

dynamic GoToPoint(dynamic x, dynamic y, dynamic z, dynamic accuracyXY, dynamic accuracyZ, dynamic running)
{
    var timeout = 8000;
    var maxSteps = 100;
    dynamic avoidMobiles = true;
    dynamic openDoors = true;
    var reached = UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors);
    return reached;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-movexyz-コマンドの実装"></a>
## コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running--uomovexyzanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any)`

**引数:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](Runtime-Helpers-B.md#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](JA-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout--uomovexyzanyanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any)`

**引数:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](Runtime-Helpers-B.md#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](JA-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout-maxsteps--uomovexyzanyanyanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any,Any)`

**引数:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any), `maxSteps` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](Runtime-Helpers-B.md#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](JA-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout-maxsteps-avoidmobiles--uomovexyzanyanyanyanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**引数:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any), `maxSteps` (Any), `avoidMobiles` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](Runtime-Helpers-B.md#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](JA-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout-maxsteps-avoidmobiles-opendoors--uomovexyzanyanyanyanyanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**引数:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any), `maxSteps` (Any), `avoidMobiles` (Any), `openDoors` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](Runtime-Helpers-B.md#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](JA-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moverstop"></a>
