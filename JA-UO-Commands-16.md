# UO コマンド 16

<a name="entry-api-uo-getuserstatics"></a>

[Українська](UO-Commands-17#entry-api-uo-getuserstatics) · [Русский](RU-UO-Commands-17#entry-api-uo-getuserstatics) · [English](EN-UO-Commands-13#entry-api-uo-getuserstatics) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getuserstatics) · [Français](FR-UO-Commands-15#entry-api-uo-getuserstatics) · [Italiano](IT-UO-Commands-14#entry-api-uo-getuserstatics) · [Español](ES-UO-Commands-14#entry-api-uo-getuserstatics) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getuserstatics) · [日本語](JA-UO-Commands-16#entry-api-uo-getuserstatics) · [한국어](KO-UO-Commands-15#entry-api-uo-getuserstatics)

<a name="entry-api-uo-getuserstatics-uogetuserstatics"></a>
## UO.GetUserStatics

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getuserstatics-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetUserStatics();
```

状態を読み取ります。UserStatics。

<a name="entry-api-uo-getuserstatics-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-getuserstatics-戻り値"></a>
### 戻り値

ID でソートされた文字列 [id, serializedText] の配列。各 ID は int、serializedText - string です。空の辞書は空の配列を返します。

<a name="entry-api-uo-getuserstatics-動作"></a>
### 動作

- 状態を読み取ります。UserStatics。幾何学的表記は「graphic|x|y|z|hue|map」として保存されます。古いテキスト エントリ AddUserStatic の形式は異なる場合があります。これらはローカル ユーザー エントリであり、すべての静的マップではありません。
- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。
- この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。 単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

<a name="entry-api-uo-getuserstatics-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getuserstatics-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetUserStatics();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getuserstatics-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 状態を読み取ります。UserStatics。

```csharp
var records = UO.GetUserStatics();
UO.Print(UO.GetArrayLength(records));
```

<a name="entry-api-uo-getuserstatics-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- 状態を読み取ります。UserStatics。幾何学的表記は「graphic|x|y|z|hue|map」として保存されます。古いテキスト エントリ AddUserStatic の形式は異なる場合があります。これらはローカル ユーザー エントリであり、すべての静的マップではありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var records = UO.GetUserStatics();
    if (Truth(UO.GetArrayLength(records) > 0))
    {
        UO.Print(records[0][0]);
        UO.Print(records[0][1]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getuserstatics-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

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
        var before = UO.GetUserStatics();
        UO.Wait(500);
        var after = UO.GetUserStatics();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getuserstatics-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getuserstatics-uogetuserstatics--uogetuserstatics"></a>
#### `UO.GetUserStatics()` — `UO.GetUserStatics()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetUserStatics`](JA-Runtime-Helpers-A#helper-a0bf85e9c2a4a7d5).

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetUserStatics()

            => new InjectionValue(state.UserStatics.OrderBy(pair => pair.Key)

                .Select(pair => new InjectionValue(new[] { new InjectionValue(pair.Key), new InjectionValue(pair.Value) }))

                .ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getwalkmounttimer"></a>

<a name="entry-api-uo-getwalkmounttimer-uogetwalkmounttimer"></a>
## UO.GetWalkMountTimer

[Українська](UO-Topic-movement#uo-getwalkmounttimer) · [Русский](RU-UO-Topic-movement#uo-getwalkmounttimer) · [English](EN-UO-Topic-movement#uo-getwalkmounttimer) · [Deutsch](DE-UO-Topic-movement#uo-getwalkmounttimer) · [Français](FR-UO-Topic-movement#uo-getwalkmounttimer) · [Italiano](IT-UO-Topic-movement#uo-getwalkmounttimer) · [Español](ES-UO-Topic-movement#uo-getwalkmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getwalkmounttimer) · [日本語](JA-UO-Topic-movement#uo-getwalkmounttimer) · [한국어](KO-UO-Topic-movement#uo-getwalkmounttimer)

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-c-のシグネチャ"></a>
<a name="entry-api-uo-getwalkmounttimer-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetWalkMountTimer();
```

馬に乗って歩く 1 歩の設定された間隔をミリ秒単位で表示します。モードを確認したり、タイミングを予測したり、一時的に減速する前に設定を保存したりするのに役立ちます。

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-引数"></a>
<a name="entry-api-uo-getwalkmounttimer-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-戻り値"></a>
<a name="entry-api-uo-getwalkmounttimer-戻り値"></a>
### 戻り値

int から 200 から 2000 まで - ミリ秒単位で設定された間隔。デフォルトは200です。これは回数であり、true/false、ID、および通過したセルの数ではありません。

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-動作"></a>
<a name="entry-api-uo-getwalkmounttimer-動作"></a>
### 動作

- 設定はライディングモードに適用されます。標準および最小許容値は 200 ミリ秒です。上限は 2000 ミリ秒です。他の 3 つのモードには個別の設定があります。
- これはキャラクターのローカル移動間隔であり、ping、FPS、経路探索タイムアウト、または測定されたサーバー ステップ継続時間ではありません。数値を大きくすると動きが遅くなります。標準間隔より短くしても、パケットの送信速度は向上しません。
- チーム自体は移動を開始せず、マウントに乗り、歩行/走行モードを変更しません。モードは運転中に選択されます。サーバーによって指定された速度モードとフライトは、クライアントによっても考慮されます。
- この設定は、このクライアントの移動に一般的なものです。手動制御、マップ ルート、その他のスクリプトで使用できます。一時的に変更し、前の値を保持し、操作後に復元します。複数の手順から 1 つのモードを同時に変更しないでください。
- ターンや逸脱ステップは通常の動きとは異なります。サーバーの確認や通信の遅延、障害などにより実際の時間が長くなる可能性があります。クライアントは、欠落したフレームを補うために一連の高速化されたステップを送信しません。
- この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。 単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-単独で実行できる-c-スクリプト"></a>
<a name="entry-api-uo-getwalkmounttimer-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-簡単な例"></a>
<a name="entry-api-uo-getwalkmounttimer-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetWalkMountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-1現在の間隔を確認する---直接スクリプト"></a>
<a name="entry-api-uo-getwalkmounttimer-1現在の間隔を確認する---直接スクリプト"></a>
#### 1。現在の間隔を確認する - 直接スクリプト

**引数と実行の流れ：**

- UO.GetWalkMountTimer() は引数なしで呼び出されます。 delayMs — 馬に乗って歩く間隔。他のモードはここでは測定されません。

```csharp
var delayMs = UO.GetWalkMountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-2短距離ルートに対する遅延の寄与を推定---シナリオ機能"></a>
<a name="entry-api-uo-getwalkmounttimer-2短距離ルートに対する遅延の寄与を推定---シナリオ機能"></a>
#### 2。短距離ルートに対する遅延の寄与を推定 - シナリオ機能

**引数と実行の流れ：**

- Steps=5 は評価するステップ数であり、コマンド パラメータではありません。乗算では、設定された遅延の寄与のみが得られます。到着時間やルートのタイムアウトを約束するものではありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var steps = 5;
    var delayMs = UO.GetWalkMountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-3以前に追加された速度低下を削除する---スクリプト-クラス"></a>
<a name="entry-api-uo-getwalkmounttimer-3以前に追加された速度低下を削除する---スクリプト-クラス"></a>
#### 3。以前に追加された速度低下を削除する - スクリプト クラス

**引数と実行の流れ：**

- 以前は 200 ミリ秒と比較されます。標準間隔が設定され、他の 3 つのモードは保存されます。キャラクターはチャレンジ自体からはどこにも移動しません。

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
        var previous = UO.GetWalkMountTimer();
        if (Truth(previous > 200))
        {
            UO.SetWalkMountTimer(200);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-コマンドの実装"></a>
<a name="entry-api-uo-getwalkmounttimer-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-uogetwalkmounttimer--uogetwalkmounttimer"></a>
<a name="entry-api-uo-getwalkmounttimer-uogetwalkmounttimer--uogetwalkmounttimer"></a>
#### `UO.GetWalkMountTimer()` — `UO.GetWalkMountTimer()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-9#helper-94b3a30973f11448).

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getwalkmounttimer": return new InjectionValue(state.WalkMountTimer);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkunmounttimer"></a>


<a name="entry-api-uo-getwalkunmounttimer"></a>

<a name="entry-api-uo-getwalkunmounttimer-uogetwalkunmounttimer"></a>
## UO.GetWalkUnmountTimer

[Українська](UO-Topic-movement#uo-getwalkunmounttimer) · [Русский](RU-UO-Topic-movement#uo-getwalkunmounttimer) · [English](EN-UO-Topic-movement#uo-getwalkunmounttimer) · [Deutsch](DE-UO-Topic-movement#uo-getwalkunmounttimer) · [Français](FR-UO-Topic-movement#uo-getwalkunmounttimer) · [Italiano](IT-UO-Topic-movement#uo-getwalkunmounttimer) · [Español](ES-UO-Topic-movement#uo-getwalkunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getwalkunmounttimer) · [日本語](JA-UO-Topic-movement#uo-getwalkunmounttimer) · [한국어](KO-UO-Topic-movement#uo-getwalkunmounttimer)

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-c-のシグネチャ"></a>
<a name="entry-api-uo-getwalkunmounttimer-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetWalkUnmountTimer();
```

設定された 1 歩行ステップの間隔をミリ秒単位で表示します。モードを確認したり、タイミングを予測したり、一時的に減速する前に設定を保存したりするのに役立ちます。

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-引数"></a>
<a name="entry-api-uo-getwalkunmounttimer-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-戻り値"></a>
<a name="entry-api-uo-getwalkunmounttimer-戻り値"></a>
### 戻り値

int から 400 から 2000 まで - ミリ秒単位で設定された間隔。デフォルトは400です。これは回数であり、true/false、ID、および通過したセルの数ではありません。

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-動作"></a>
<a name="entry-api-uo-getwalkunmounttimer-動作"></a>
### 動作

- この設定は歩行モードに適用されます。標準および最小許容値は 400 ミリ秒です。上限は 2000 ミリ秒です。他の 3 つのモードには個別の設定があります。
- これはキャラクターのローカル移動間隔であり、ping、FPS、経路探索タイムアウト、または測定されたサーバー ステップ継続時間ではありません。数値を大きくすると動きが遅くなります。標準間隔より短くしても、パケットの送信速度は向上しません。
- チーム自体は移動を開始せず、マウントに乗り、歩行/走行モードを変更しません。モードは運転中に選択されます。サーバーによって指定された速度モードとフライトは、クライアントによっても考慮されます。
- この設定は、このクライアントの移動に一般的なものです。手動制御、マップ ルート、その他のスクリプトで使用できます。一時的に変更し、前の値を保持し、操作後に復元します。複数の手順から 1 つのモードを同時に変更しないでください。
- ターンや逸脱ステップは通常の動きとは異なります。サーバーの確認や通信の遅延、障害などにより実際の時間が長くなる可能性があります。クライアントは、欠落したフレームを補うために一連の高速化されたステップを送信しません。
- この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。 単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-単独で実行できる-c-スクリプト"></a>
<a name="entry-api-uo-getwalkunmounttimer-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-簡単な例"></a>
<a name="entry-api-uo-getwalkunmounttimer-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetWalkUnmountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-1現在の間隔を確認する---直接スクリプト"></a>
<a name="entry-api-uo-getwalkunmounttimer-1現在の間隔を確認する---直接スクリプト"></a>
#### 1。現在の間隔を確認する - 直接スクリプト

**引数と実行の流れ：**

- UO.GetWalkUnmountTimer() は引数なしで呼び出されます。 delayMs — 歩行間隔。他のモードはここでは測定されません。

```csharp
var delayMs = UO.GetWalkUnmountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-2短距離ルートに対する遅延の寄与を推定---シナリオ機能"></a>
<a name="entry-api-uo-getwalkunmounttimer-2短距離ルートに対する遅延の寄与を推定---シナリオ機能"></a>
#### 2。短距離ルートに対する遅延の寄与を推定 - シナリオ機能

**引数と実行の流れ：**

- Steps=5 は評価するステップ数であり、コマンド パラメータではありません。乗算では、設定された遅延の寄与のみが得られます。到着時間やルートのタイムアウトを約束するものではありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var steps = 5;
    var delayMs = UO.GetWalkUnmountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-3以前に追加された速度低下を削除する---スクリプト-クラス"></a>
<a name="entry-api-uo-getwalkunmounttimer-3以前に追加された速度低下を削除する---スクリプト-クラス"></a>
#### 3。以前に追加された速度低下を削除する - スクリプト クラス

**引数と実行の流れ：**

- 以前は 400 ミリ秒と比較されます。標準間隔が設定され、他の 3 つのモードは保存されます。キャラクターはチャレンジ自体からはどこにも移動しません。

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
        var previous = UO.GetWalkUnmountTimer();
        if (Truth(previous > 400))
        {
            UO.SetWalkUnmountTimer(400);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-コマンドの実装"></a>
<a name="entry-api-uo-getwalkunmounttimer-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-uogetwalkunmounttimer--uogetwalkunmounttimer"></a>
<a name="entry-api-uo-getwalkunmounttimer-uogetwalkunmounttimer--uogetwalkunmounttimer"></a>
#### `UO.GetWalkUnmountTimer()` — `UO.GetWalkUnmountTimer()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-8#helper-8a6f53c3b388b9ba).

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getwalkunmounttimer": return new InjectionValue(state.WalkUnmountTimer);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-getwalkunmounttimer-uo-ismoving"></a>


<a name="entry-api-uo-getweaponabilities"></a>

[Українська](UO-Commands-17#entry-api-uo-getweaponabilities) · [Русский](RU-UO-Commands-17#entry-api-uo-getweaponabilities) · [English](EN-UO-Commands-13#entry-api-uo-getweaponabilities) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getweaponabilities) · [Français](FR-UO-Commands-15#entry-api-uo-getweaponabilities) · [Italiano](IT-UO-Commands-14#entry-api-uo-getweaponabilities) · [Español](ES-UO-Commands-14#entry-api-uo-getweaponabilities) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getweaponabilities) · [日本語](JA-UO-Commands-16#entry-api-uo-getweaponabilities) · [한국어](KO-UO-Commands-15#entry-api-uo-getweaponabilities)

<a name="entry-api-uo-getweaponabilities-uogetweaponabilities"></a>
## UO.GetWeaponAbilities

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getweaponabilities-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetWeaponAbilities();
```

Bridge は Player.Abilities を読み取り、((byte)value & 0x7F) ​​を適用し、正の ID を元の順序で保存します。

<a name="entry-api-uo-getweaponabilities-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-getweaponabilities-戻り値"></a>
### 戻り値

現在の武器の正の int ID 能力の配列。ハイフラグ 0x80 は削除されます。ゼロ値は除外されます。プレーヤーなし - 空の配列。

<a name="entry-api-uo-getweaponabilities-動作"></a>
### 動作

- Bridge は Player.Abilities を読み取り、((byte)value & 0x7F) を適用し、正の ID を元の順序で保存します。アクティブなモードの事実や名前ではなく、利用可能な ID を返します。
- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

<a name="entry-api-uo-getweaponabilities-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getweaponabilities-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetWeaponAbilities();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getweaponabilities-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- Bridge は Player.Abilities を読み取り、((byte)value & 0x7F) ​​を適用し、正の ID を元の順序で保存します。

```csharp
var abilities = UO.GetWeaponAbilities();
UO.Print(UO.GetArrayLength(abilities));
```

<a name="entry-api-uo-getweaponabilities-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Bridge は Player.Abilities を読み取り、((byte)value & 0x7F) を適用し、正の ID を元の順序で保存します。アクティブなモードの事実や名前ではなく、利用可能な ID を返します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var abilities = UO.GetWeaponAbilities();
    if (Truth(UO.GetArrayLength(abilities) > 0))
    {
        UO.Print(UO.GetAbilityName(abilities[0]));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getweaponabilities-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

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
        var before = UO.GetWeaponAbilities();
        UO.Wait(500);
        var after = UO.GetWeaponAbilities();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getweaponabilities-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getweaponabilities-uogetweaponabilities--uogetweaponabilities"></a>
#### `UO.GetWeaponAbilities()` — `UO.GetWeaponAbilities()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetWeaponAbilities`](JA-Runtime-Helpers-A#helper-a8c34f17abe1edec).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWeaponAbilities`](JA-Runtime-Helpers-F#helper-f5a53279216a0ff4): `bridge.GetWeaponAbilities()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetWeaponAbilities() => new InjectionValue(

            (bridge.GetWeaponAbilities() ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getweight"></a>

[Українська](UO-Commands-17#entry-api-uo-getweight) · [Русский](RU-UO-Commands-17#entry-api-uo-getweight) · [English](EN-UO-Commands-13#entry-api-uo-getweight) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getweight) · [Français](FR-UO-Commands-15#entry-api-uo-getweight) · [Italiano](IT-UO-Commands-14#entry-api-uo-getweight) · [Español](ES-UO-Commands-14#entry-api-uo-getweight) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getweight) · [日本語](JA-UO-Commands-16#entry-api-uo-getweight) · [한국어](KO-UO-Commands-15#entry-api-uo-getweight)

<a name="entry-api-uo-getweight-uogetweight"></a>
## UO.GetWeight

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getweight-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.GetWeight();
```

キャラクターのステータスカウンター、つまり現在の石の重量を読み取ります。

<a name="entry-api-uo-getweight-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-getweight-戻り値"></a>
### 戻り値

int — 現在の石の重量、クライアント モデルの 0..65535。 0 は、実際の値である場合もあれば、データがない場合もあれば、紛失または破壊されたプレーヤーである場合もあります。これは数量であり、bool、ID、type ではありません。1 は 1 単位を意味し、成功ではありません。このコマンドはオブジェクトを反復処理せず、配列を返しません。

<a name="entry-api-uo-getweight-動作"></a>
### 動作

- このコマンドには引数はかかりません。上記の正確な署名を使用してください。
- 現在の Player が存在し、破棄されていない場合、ゲーム スレッドの読み取りには Player.Weight がかかります。それ以外の場合は、0。装備はソートされず、ボーナスは再計算されず、ステータスは要求されず、更新を待つこともありません。現在のゴーストは破壊されたプレイヤーと同等ではありません。
- Weight は、サーバーによって報告された石単位の総重量を読み取ります。身体、装備品、同封されているバッグの重量が金額に含まれるかどうかは、シャードのルールによって決まります。チームはコンテナ内を調べたり、アイテムの重量を合計したり、閉じたバッグを更新したりすることはありません。これは、個々のアイテムの Weight プロパティでも、アイテムの数でもありません。
- CharacterStatus は更新前に必要な本体をチェックします。 Weight は独自の拡張ステータス、スロット - type 3、Luck - type 4、サーバー WeightMax - type 5 で利用可能です。オプションのカウンターのないコンパクト/古いパッケージは、以前のキャッシュを残します。新しいプレーヤーは最初から始まります。この呼び出しは、新しいステータスの受信を証明するものではありません。
- これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。 C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。
- 呼び出しごとに、ローカル データが新たに読み取られます。変数にはスナップショットが保存されます。個々の読み取りは異なるサーバー更新を受信する場合があります。ゼロ以外の結果は接続をテストしません。ゼロには値を指定することも、データを指定しないこともできます。

<a name="entry-api-uo-getweight-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getweight-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetWeight();
UO.Print("GetWeight: " + Convert.ToString(result));
```

<a name="entry-api-uo-getweight-1-display-saved-counter---direct-script"></a>
#### 1。 Display saved counter - direct script

**引数と実行の流れ：**

- value には、それ自体の文字に対する引数なしの呼び出しが 1 つ格納されます。 Convert.ToString は、意味を変えずにログの番号をフォーマットします。

```csharp
var value = UO.GetWeight();
UO.Print("Weight: " + Convert.ToString(value));
```

<a name="entry-api-uo-getweight-2変化の観察---スクリプト関数"></a>
#### 2。変化の観察 - スクリプト関数

**引数と実行の流れ：**

- UO.Wait(500) は前後を 500 ミリ秒で区切ります。差は正、ゼロ、負のいずれかになります。暫定的な更新やキャラクターの変更はスキップされる場合があります。一時停止はその一例です。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetWeight();
    await Delay(500);
    var after = UO.GetWeight();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getweight-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- CanCarry(追加) 石の重量が追加されます。 10 は一例であり、スタック数ではありません。マイナスのエクストラ、プレーヤーなし、または最大値 <= 0 を拒否し、現在の重量と制限を読み取り、エクストラ <= 最大値 - 現在の値で bool: true または false を返します。減算により、電流と余分なオーバーフローが回避されます。オーバーロードすると、extra=0であっても結果はfalseになります。これはローカルの評価であり、サーバーの解決策ではありません。読み取りはアトミックではないため、ゼロの重みが不明である可能性があります。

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
        if (Truth(Truth(CanCarry(10)) == true))
        {
            UO.Print("Local check passed");
        }
        else
        {
            UO.Print("Local check failed or data unavailable");
        }

        return null;
    }

    dynamic CanCarry(dynamic extra)
    {
        if (Truth(extra < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.GetWeight();
        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extra <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getweight-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getweight-uogetweight--uogetweight"></a>
#### `UO.GetWeight()` — `UO.GetWeight()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Weight`](JA-Runtime-Helpers-C#helper-c7580d9a1421cf06).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Weight`](JA-Runtime-Helpers-B#helper-ba8d744b2c98ef05): `bridge.Weight`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Weight() => bridge.Weight;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getword"></a>

[Українська](UO-Commands-17#entry-api-uo-getword) · [Русский](RU-UO-Commands-18#entry-api-uo-getword) · [English](EN-UO-Commands-14#entry-api-uo-getword) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getword) · [Français](FR-UO-Commands-15#entry-api-uo-getword) · [Italiano](IT-UO-Commands-14#entry-api-uo-getword) · [Español](ES-UO-Commands-14#entry-api-uo-getword) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getword) · [日本語](JA-UO-Commands-16#entry-api-uo-getword) · [한국어](KO-UO-Commands-15#entry-api-uo-getword)

<a name="entry-api-uo-getword-uogetword"></a>
## UO.GetWord

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getword-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
string UO.GetWord(object? value, object? wordIndex);
string UO.GetWord(object? value, object? wordIndex, object? delimiter);
```

テキストから単一の単語またはフィールドを取得します。座標、優先順位のリスト、または保存されたスクリプト設定を解析するのに役立ちます。

<a name="entry-api-uo-getword-引数"></a>
### 引数

- `value` — ソース文字列。この関数は、送信されたテキストを正確に解析します。雑誌、ファイル、機器、またはワールドを独自に読み取ることはありません。
- `wordIndex` — 0 の単語のインデックス全体: 0 が最初、1 が 2 番目です。負のインデックスと単語数以上のインデックスは空の文字列を返します。
- `delimiter` — オプションの区切り文字。これを使用しない場合、"" または単一のスペース " " を使用すると、テキストはタブや改行を含む Unicode 空白文字によって分割されます。もう 1 つの区切り文字は、シーケンス全体を正確に表します。「::」は、すべてのコロンではなく、連続する 2 つのコロンを意味します。空の部分は破棄されます。空でない部分はトリミングされません。

<a name="entry-api-uo-getword-戻り値"></a>
### 戻り値

string — 選択された空でない部分、またはインデックスがない場合は ""。これはテキストであり、ID、type、または数値ではありません。数値の場合は、IsNumeric を個別に確認し、値を変換します。

<a name="entry-api-uo-getword-動作"></a>
### 動作

- パッケージやゲームアクションなしでローカルで動作します。 GetWord と UO.GetWord は同じハンドラーを呼び出します。 GetWordCount、UO.GetWordCountも同様です。呼び出しごとにテキスト全体が再分割されます。ループ内で、事前に数量を保存します。大規模な繰り返し解析の場合は、すでに解析されたフィールドを配列に格納することをお勧めします。これは CSV パーサーではありません。引用符は区切り文字を保護せず、空の列は失われます。
- GetWord · GetWordCount · IsNumeric

<a name="entry-api-uo-getword-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getword-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetWord("red green blue", 1);
UO.Print("GetWord: " + Convert.ToString(result));
```

<a name="entry-api-uo-getword-1-uogetword---1---直接スクリプト"></a>
#### 1。 UO.GetWord - 1 - 直接スクリプト

**引数と実行の流れ：**

- ReadX は文字列「move 1445 1690」を受け取ります。 3 つの単語をテストし、名前を移動します。インデックス 1 は X を選択します。 IsNumeric はテキストをチェックし、変換します。 ToInt32 は 1445 を返します。これはセットアップの内訳にすぎません。キャラクターは動きません。形式が間違っている場合は、-1 が返されます。
- ReadX では、Convert.ToInt32 の前に、範囲 0..65535 の X 全体も必要です。 NaN、無限大、分数の X は拒否されます。 Y はここではテストされていません。

```csharp
return ReadX("move   1445 1690");

dynamic ReadX(dynamic text)
{
    if (Truth(UO.GetWordCount(text) != 3))
    {
        return -1;
    }
    if (Truth(UO.GetWord(text, 0) != "move"))
    {
        return -1;
    }
    var xText = UO.GetWord(text, 1);
    if (!(Truth(IsNumeric(xText))))
    {
        return -1;
    }
    var x = Convert.ToDouble(xText);
    if (Truth(Convert.ToString(x) == "NaN") || Truth(x < 0) || Truth(x > 65535))
    {
        return -1;
    }
    if (Truth(x != Math.Truncate(x)))
    {
        return -1;
    }
    return Convert.ToInt32(x);
}

bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getword-2-uogetword--2--スクリプト関数"></a>
#### 2。 UO.GetWord — 2 — スクリプト関数

**引数と実行の流れ：**

- PriorityAt はリスト「mage||tank|archer|」を取得します。インデックス=1。区切り文字 |空の要素を破棄するため、結果はタンクになります。名前は任意です。ここでは、ClassMask の登録や服装のチェックは行われません。数えたり選択したりするときは、同じ除算ルールを使用します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    return PriorityAt("mage||tank|archer|", 1);
    return null;
}

dynamic PriorityAt(dynamic names, dynamic index)
{
    return UO.GetWord(names, index, "|");
}
```

<a name="entry-api-uo-getword-3-uogetword---3---シナリオクラス"></a>
#### 3。 UO.GetWord - 3 - シナリオクラス

**引数と実行の流れ：**

- ReadPlace は、「Britain::Bank:west」を正確な区切り文字 :: で分割します。インデックス 1 は、内側の単一コロンを残して Bank:west を返します。空ではない部分がちょうど 2 つない場合、ヘルパーは "" を返します。パーツの周囲のスペースは保持されます。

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
        return ReadPlace("Britain::Bank:west");
        return null;
    }

    dynamic ReadPlace(dynamic text)
    {
        if (Truth(UO.GetWordCount(text, "::") != 2))
        {
            return "";
        }

        return UO.GetWord(text, 1, "::");
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getword-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getword-uogetwordvalue-wordindex--uogetwordstringinteger"></a>
#### `UO.GetWord(value, wordIndex)` — `UO.GetWord(String,Integer)`

**引数:** `value` (String), `wordIndex` (Integer)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApi.GetWord`](JA-Runtime-Helpers-6#helper-62767f59c1ed5eff).
- [`InjectionScript.Runtime.InjectionApi.GetWord`](JA-Runtime-Helpers-4#helper-43a601d890170d61): `GetWord(value,wordIndex," ")`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private static string GetWord(string value,int wordIndex) => GetWord(value,wordIndex," ");
```

<a name="entry-api-uo-getword-uogetwordvalue-wordindex-delimiter--uogetwordstringintegerstring"></a>
#### `UO.GetWord(value, wordIndex, delimiter)` — `UO.GetWord(String,Integer,String)`

**引数:** `value` (String), `wordIndex` (Integer), `delimiter` (String)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApi.GetWord`](JA-Runtime-Helpers-4#helper-43a601d890170d61).
- [`InjectionScript.Runtime.InjectionApi.SplitWords`](JA-Runtime-Helpers-6#helper-64929a41121b2aea): `SplitWords(value,delimiter)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private static string GetWord(string value,int wordIndex,string delimiter)
        {
            var words=SplitWords(value,delimiter);return wordIndex>=0&&wordIndex<words.Length?words[wordIndex]:string.Empty;
        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getwordcount"></a>

[Українська](UO-Commands-17#entry-api-uo-getwordcount) · [Русский](RU-UO-Commands-18#entry-api-uo-getwordcount) · [English](EN-UO-Commands-14#entry-api-uo-getwordcount) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getwordcount) · [Français](FR-UO-Commands-15#entry-api-uo-getwordcount) · [Italiano](IT-UO-Commands-14#entry-api-uo-getwordcount) · [Español](ES-UO-Commands-14#entry-api-uo-getwordcount) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getwordcount) · [日本語](JA-UO-Commands-16#entry-api-uo-getwordcount) · [한국어](KO-UO-Commands-15#entry-api-uo-getwordcount)

<a name="entry-api-uo-getwordcount-uogetwordcount"></a>
## UO.GetWordCount

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getwordcount-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.GetWordCount(object? value);
int UO.GetWordCount(object? value, object? delimiter);
```

空ではないテキストフィールドをカウントします。解析する前に座標の数を確認し、リストの列挙の境界を決定できます。

<a name="entry-api-uo-getwordcount-引数"></a>
### 引数

- `value` — ソース文字列。この関数は、送信されたテキストを正確に解析します。雑誌、ファイル、機器、またはワールドを独自に読み取ることはありません。
- `delimiter` — オプションの区切り文字。これを使用しない場合、"" または単一のスペース " " を使用すると、テキストはタブや改行を含む Unicode 空白文字によって分割されます。もう 1 つの区切り文字は、シーケンス全体を正確に表します。「::」は、すべてのコロンではなく、連続する 2 つのコロンを意味します。空の部分は破棄されます。空でない部分はトリミングされません。

<a name="entry-api-uo-getwordcount-戻り値"></a>
### 戻り値

int — 空ではないパーツの数。空の文字列と区切り文字のみの文字列は 0 となります。これはカウンターであり、bool ではありません。2 も有効な結果です。カウント > 0 または必要な正確な数量を確認してください。

<a name="entry-api-uo-getwordcount-動作"></a>
### 動作

- パッケージやゲームアクションなしでローカルで動作します。 GetWord と UO.GetWord は同じハンドラーを呼び出します。 GetWordCount、UO.GetWordCountも同様です。呼び出しごとにテキスト全体が再分割されます。ループ内で、事前に数量を保存します。大規模な繰り返し解析の場合は、すでに解析されたフィールドを配列に格納することをお勧めします。これは CSV パーサーではありません。引用符は区切り文字を保護せず、空の列は失われます。
- GetWord · GetWordCount · IsNumeric

<a name="entry-api-uo-getwordcount-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getwordcount-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetWordCount("red green blue");
UO.Print("GetWordCount: " + Convert.ToString(result));
```

<a name="entry-api-uo-getwordcount-1-uogetwordcount---1---直接スクリプト"></a>
#### 1。 UO.GetWordCount - 1 - 直接スクリプト

**引数と実行の流れ：**

- HasPoint は「1445 1690 0」を受け入れます。それぞれに正確に 3 つの単語と数値テキストが必要で、その場合は 1 を返します。それ以外の場合は0。これは形式のチェックのみであり、地図の有効性、座標境界、通行可能性を確認するものではありません。ここで、GetWordCount は 3 を返し、bool はヘルパーを返します。
- HasPoint はさらに、NaN と無限大を拒否します。これは、IsNumeric 自体が受け入れることができます。小数の有限数は許可されます。移動前に、ゲーム全体の座標を別途チェックする必要があります。

```csharp
return HasPoint("1445 1690 0");

dynamic HasPoint(dynamic text)
{
    if (Truth(UO.GetWordCount(text) != 3))
    {
        return 0;
    }
    var i = 0;
    while (Truth(i < 3))
    {
        if (!(Truth(IsNumeric(UO.GetWord(text, i)))))
        {
            return 0;
        }
        var value = Convert.ToString(Convert.ToDouble(UO.GetWord(text, i)));
        if (Truth(value == "NaN") || Truth(value == "Infinity") || Truth(value == "-Infinity"))
        {
            return 0;
        }
        i = i + 1;
    }
    return 1;
}

bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getwordcount-2-uogetwordcount--2--スクリプト関数"></a>
#### 2。 UO.GetWordCount — 2 — スクリプト関数

**引数と実行の流れ：**

- JoinPriorities は「メイジ||タンク|アーチャー|」を取得します。 3 つの空でない要素を 1 回カウントし、インデックス 0..2 を反復処理して、「mage > Tank > Archer」を返します。始まり、終わり、そして繰り返し |別の優先順位を作成しないでください。

```csharp
return  RunScenario();
 object? RunScenario()
{
    return JoinPriorities("mage||tank|archer|");
    return null;
}

dynamic JoinPriorities(dynamic names)
{
    var count = UO.GetWordCount(names, "|");
    var i = 0;
    var result = "";
    while (Truth(i < count))
    {
        if (Truth(i > 0))
        {
            result = result + " > ";
        }

        result = result + UO.GetWord(names, i, "|");
        i = i + 1;
    }

    return result;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getwordcount-3-uogetwordcount---3---シナリオクラス"></a>
#### 3。 UO.GetWordCount - 3 - シナリオクラス

**引数と実行の流れ：**

- CountPlaces は「英国::銀行:西::」を取得します。 :: 区切り文字によって 2 つのフィールドが指定され、末尾の空のフィールドが削除されます。結果は 2 です。シングル: Bank:west 内でテキストが分割されません。これはクライアントからの都市のリストではなく、セットアップ形式の例です。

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
        return CountPlaces("Britain::Bank:west::");
        return null;
    }

    dynamic CountPlaces(dynamic text)
    {
        return UO.GetWordCount(text, "::");
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getwordcount-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getwordcount-uogetwordcountvalue--uogetwordcountstring"></a>
#### `UO.GetWordCount(value)` — `UO.GetWordCount(String)`

**引数:** `value` (String)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApi.GetWordCount`](JA-Runtime-Helpers-8#helper-8114e5dcdc5389d5).
- [`InjectionScript.Runtime.InjectionApi.GetWordCount`](JA-Runtime-Helpers-F#helper-f9e5e3193e9db113): `GetWordCount(value," ")`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private static int GetWordCount(string value) => GetWordCount(value," ");
```

<a name="entry-api-uo-getwordcount-uogetwordcountvalue-delimiter--uogetwordcountstringstring"></a>
#### `UO.GetWordCount(value, delimiter)` — `UO.GetWordCount(String,String)`

**引数:** `value` (String), `delimiter` (String)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApi.GetWordCount`](JA-Runtime-Helpers-F#helper-f9e5e3193e9db113).
- [`InjectionScript.Runtime.InjectionApi.SplitWords`](JA-Runtime-Helpers-6#helper-64929a41121b2aea): `SplitWords(value,delimiter)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private static int GetWordCount(string value,string delimiter) => SplitWords(value,delimiter).Length;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getworldcell"></a>

[Українська](UO-Commands-17#entry-api-uo-getworldcell) · [Русский](RU-UO-Commands-18#entry-api-uo-getworldcell) · [English](EN-UO-Commands-14#entry-api-uo-getworldcell) · [Deutsch](DE-UO-Commands-15#entry-api-uo-getworldcell) · [Français](FR-UO-Commands-15#entry-api-uo-getworldcell) · [Italiano](IT-UO-Commands-14#entry-api-uo-getworldcell) · [Español](ES-UO-Commands-14#entry-api-uo-getworldcell) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getworldcell) · [日本語](JA-UO-Commands-16#entry-api-uo-getworldcell) · [한국어](KO-UO-Commands-15#entry-api-uo-getworldcell)

<a name="entry-api-uo-getworldcell-uogetworldcell"></a>
## UO.GetWorldCell

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getworldcell-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetWorldCell(object? x, object? y);
dynamic UO.GetWorldCell(object? x, object? y, object? map);
```

選択したエリアの拡張地上レコード、地上レコード、およびロードされたワールド アイテムを読み取ります。

<a name="entry-api-uo-getworldcell-引数"></a>
### 引数

- `x` — 現在ロードされているマップの X セル。ガンプ内の位置ではなく、世界座標。
- `y` — 現在ロードされているマップの Y セル。ガンプ内の位置ではなく、世界座標。
- `map` — カード番号。この引数が選択したフォームに存在しない場合は、現在のマップが使用されます。実際のクライアントは、現在ロードされているマップからタイルを読み取るだけです。

<a name="entry-api-uo-getworldcell-戻り値"></a>
### 戻り値

レコードの配列。各 result[i] 要素の形式は次のとおりです。

1 つのレコードの 11 フィールドの配列。インデックスは 0 で始まります:

- `[0] kind` — string: 「ランド」、「静的」、または「object」。
- `[1] serial` - int: serial 動的アイテム。陸上/静的の場合は 0 です。
- `[2] graphic` - int: type グラフィックス。
- `[3] x`、`[4] y` - int: セルの世界座標。
- `[5] z` - int: ワールドのベースの高さ。
- `[6] hue` - int: 地面 0 に近い色。
- `[7] flags` - int: タイルデータ フラグの下位 32 ビット。
- `[8] name` - string: タイルデータからの名前。
- `[9] layer` - int: タイルデータからの機器のレイヤー、地面 0 の近く。静的インデックスではありません。
- `[10] height` - int: タイルデータからの高さ graphic、地面 0 付近。座標Zではありません。

ArrayLength(結果) - セルの数やルート ステップの数ではなく、レコードの数です。結果は空になる可能性があります。 1 つの x/y には、異なる Z を持つ複数のエントリを含めることができます。エントリ "object" には serial があります。エントリ「static」には使用可能な serial がありません。

<a name="entry-api-uo-getworldcell-動作"></a>
### 動作

- データは現在ロードされているマップを参照します。別のカードまたは到達不能なセルがあると、空の配列になります。直接タイル クエリでは、さらにマップの不一致が報告される場合があります。 GetWorldCell と GetWorldTilesArray は、そのようなメッセージを表示せずに、すぐに空の配列を返します。
- 配列インデックスは 0 で始まります。フィールドを読み取る前に、ArrayLength を確認してください。 Z は世界高度を表します。 Layer はタイルデータからの機器プロパティ、index はセル エントリのシリアル番号です。
- 静的部分は GetStaticTiles を使用します。現在の選択にはマルチ/アイテムも含まれます。ワールド アイテムは、さらに「object」と serial として表示される場合があります。各エントリを一意の項目として扱わないでください。
- GetWorldTilesArray は、1 000 000 セルの領域を制限します。 0…65535 / 0…255 の外側の座標を超えると、部分的な配列ではなくコマンド エラーが発生します。頻繁にポーリングを行う場合は、小さなエリアを選択してください。

<a name="entry-api-uo-getworldcell-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getworldcell-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetWorldCell(UO.GetX(), UO.GetY());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getworldcell-1レコードのカウントとリスト---直接スクリプト"></a>
#### 1。レコードのカウントとリスト - 直接スクリプト

**引数と実行の流れ：**

- GetWorldCell は 1 つのセルを読み取ります。この例の GetWorldTilesArray は、境界線が有効になっている正方形 3×3 を読み取ります。
- cell[i] は入れ子になった配列です。タイル[0] - カテゴリ、[2] - graphic、[5] - Z。

```csharp
var cells = UO.GetWorldCell(UO.GetX(), UO.GetY());
var i = 0;
while (Truth(i < ArrayLength(cells)))
{
    var tile = cells[i];
    UO.Print(tile[0] + ": " + Convert.ToString(tile[2]) + ", Z=" + Convert.ToString(tile[5]));
    i = i + 1;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getworldcell-2項目-serial-を持つエントリのみを表示---スクリプト関数"></a>
#### 2。項目 serial を持つエントリのみを表示 - スクリプト関数

**引数と実行の流れ：**

- 領域はコンテナではなく座標によって選択されます。
- kind="object" チェックは、シリアル項目をグランド/静的項目から分離します。 [1]にはserialが含まれます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var cells = UO.GetWorldCell(UO.GetX(), UO.GetY());
    var i = 0;
    while (Truth(i < ArrayLength(cells)))
    {
        var tile = cells[i];
        if (Truth(tile[0] == "object"))
        {
            UO.Print("Object serial: " + Convert.ToString(tile[1]));
        }

        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getworldcell-3文字の高さでレコードを選択---スクリプト-クラス"></a>
#### 3。文字の高さでレコードを選択 - スクリプト クラス

**引数と実行の流れ：**

- tile[5] と GetZ() は同じワールド高さ単位で比較されます。
- 等価 Z はベースをフィルタリングしますが、フロア全体の通過可能性や一致を意味するものではありません。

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
        var cells = UO.GetWorldCell(UO.GetX(), UO.GetY());
        var i = 0;
        while (Truth(i < ArrayLength(cells)))
        {
            var tile = cells[i];
            if (Truth(tile[5] == UO.GetZ()))
            {
                UO.Print(tile[8]);
            }

            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getworldcell-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getworldcell-uogetworldcellx-y--uogetworldcellanyany"></a>
#### `UO.GetWorldCell(x, y)` — `UO.GetWorldCell(Any,Any)`

**引数:** `x` (Any), `y` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetWorldCell`](JA-Runtime-Helpers-4#helper-4c708c8122e53c45).
- [`InjectionScript.Runtime.InjectionApiUO.GetWorldCell`](JA-Runtime-Helpers-9#helper-978e46889e86680e): `GetWorldCell(x, y, new InjectionValue(bridge.WorldNumber))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](JA-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetWorldCell(InjectionValue x, InjectionValue y)

            => GetWorldCell(x, y, new InjectionValue(bridge.WorldNumber));
```

<a name="entry-api-uo-getworldcell-uogetworldcellx-y-map--uogetworldcellanyanyany"></a>
#### `UO.GetWorldCell(x, y, map)` — `UO.GetWorldCell(Any,Any,Any)`

**引数:** `x` (Any), `y` (Any), `map` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetWorldCell`](JA-Runtime-Helpers-9#helper-978e46889e86680e).
- [`InjectionScript.Runtime.InjectionApiUO.BuildWorldCell`](JA-Runtime-Helpers-9#helper-91dd49cbf390ebea): `BuildWorldCell(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetWorldCell(InjectionValue x, InjectionValue y, InjectionValue map)

            => BuildWorldCell(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), true);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getworlditems"></a>

[Українська](UO-Commands-18#entry-api-uo-getworlditems) · [Русский](RU-UO-Commands-18#entry-api-uo-getworlditems) · [English](EN-UO-Commands-14#entry-api-uo-getworlditems) · [Deutsch](DE-UO-Commands-15#entry-api-uo-getworlditems) · [Français](FR-UO-Commands-15#entry-api-uo-getworlditems) · [Italiano](IT-UO-Commands-14#entry-api-uo-getworlditems) · [Español](ES-UO-Commands-15#entry-api-uo-getworlditems) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getworlditems) · [日本語](JA-UO-Commands-16#entry-api-uo-getworlditems) · [한국어](KO-UO-Commands-15#entry-api-uo-getworlditems)

<a name="entry-api-uo-getworlditems-uogetworlditems"></a>
## UO.GetWorldItems

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getworlditems-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetWorldItems();
dynamic UO.GetWorldItems(object? @type);
dynamic UO.GetWorldItems(object? @type, object? color);
dynamic UO.GetWorldItems(object? @type, object? color, object? distance);
dynamic UO.GetWorldItems(object? @type, object? color, object? distance, object? container);
dynamic UO.GetWorldItems(object? @type, object? color, object? distance, object? container, object? nearest);
dynamic UO.GetWorldItems(object? @type, object? color, object? distance, object? container, object? nearest, object? maxZ);
```

ワールド アイテムまたは選択したコンテナの配列 ID を返します。

<a name="entry-api-uo-getworlditems-引数"></a>
### 引数

- `type` - フィルタリングされた形式の最初の引数: graphic/type、-1 または 0xFFFF - 任意。ここはserialではありません。すべての引数を指定しない場合は、フィルタリングのない別のフォームが使用されます。
- `color` - 色相;デフォルト - 1、任意の色。 0xFFFF は、任意の hue も受け入れます。
- `distance` — X/Y に沿ったセルの半径。負の値または不在の場合は FindDistance を使用します。 0 は同じセルを意味します。コンテナの場合、内部の X/Y ではなく、コンテナまでの距離がチェックされます。
- `container` - デフォルトはグランドです。 ground、数値0/1 とその弦はグラウンドされています。 backpack、my、および数値 -1 はバックパックの直接の内容です。コンテナのシリアル/16 進文字列/エイリアス - その直接の内容。 self は、親が文字である項目を選択します。未知の名前と行方不明のバックパックは、土地ではなく空の配列を与えます。
- `nearest` — デフォルトの false。 true は距離で並べ替え、次に数値で並べ替えます serial。 1 つのコンテナーの場合、すべての結果の距離は同じです。
- `maxZ` — self に対する許容高さの差。負の値または不在の場合は FindVertical を使用します。 0 には同じ高さが必要です。コンテナでは、コンテナ自体の高さが考慮されます。

<a name="entry-api-uo-getworlditems-戻り値"></a>
### 戻り値

配列<int> - type、座標、または量ではなく、serial/ID 項目。一致するものがない空の配列。 GetWorldItems() は、Ignore/range/height を指定せずに、コンテナの外にロードされたすべてのアイテムを返します。 GetWorldItems(type,...) は、リストされたフィルターと Ignore を使用します。 NPC/選手はどのフォームにも含まれません。

<a name="entry-api-uo-getworlditems-動作"></a>
### 動作

- クライアントによって既にダウンロードされているデータが読み込まれます。このコマンドは、コンテナを開いたり、アイテムを移動したり、サーバー全体からオブジェクトをダウンロードしたりしません。
- 配列 - 0 から始まるインデックスを持つ配列。 varに保存し、アクセスする前にArrayLengthを確認してください。スナップショットを作成した後、要素がワールドから消える可能性があります。アクションを実行する前に、Exists(serial) を確認してください。
- 写真FindItem/FindCount/GetFoundItemsは変わりません。チームは容器を開けたり、封入された袋を調べたりすることはありません。
- 制限を無効にするには、-1 だけでは十分ではありません。これは現在の設定の選択であり、無限の半径ではありません。希望する非負の距離/maxZ を指定するか、読み込まれたすべての土地アイテムに対して引数なしのフォームを使用します。

<a name="entry-api-uo-getworlditems-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getworlditems-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetWorldItems();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getworlditems-1ロードされたすべての土地アイテムを数える---直接スクリプト"></a>
#### 1。ロードされたすべての土地アイテムを数える - 直接スクリプト

**引数と実行の流れ：**

- パラメーターなし: フィルターのない特別なフォーム。
- 結果は、すべてのマップまたはサーバー アイテムを意味するわけではありません。 Ignore はここでは適用されません。

```csharp
var items = UO.GetWorldItems();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getworlditems-2目的のタイプと色の最も近いスタックを見つける---スクリプト関数"></a>
#### 2。目的のタイプと色の最も近いスタックを見つける - スクリプト関数

**引数と実行の流れ：**

- type=0x0EED — ゴールド、カラー=-1 — 任意;距離=5、コンテナ=ground、最も近い=true、maxZ=3。
- 最初のエントリは、最もよく一致する無視できない項目です。距離によって壁が確認されたり、アクセシビリティが確保されたりすることはありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetWorldItems(0x0EED, -1, 5, "ground", true, 3);
    if (Truth(ArrayLength(items) > 0))
    {
        var item = items[0];
        if (Truth(UO.Exists(item)))
        {
            UO.Print("Nearest ID: 0x" + Hex(item));
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getworlditems-3バックパックの直接の内容をカウントする---スクリプトクラス"></a>
#### 3。バックパックの直接の内容をカウントする - スクリプトクラス

**引数と実行の流れ：**

- 任意の type/色; my はバックパックを選択します。距離 20 と差 Z 255 はコンテナを指します。 false は元の順序を保持します。
- スタック内のユニットやネストされたバッグの内容ではなく、直接のアイテムがカウントされます。バックパックがない場合は、空の配列が返されます。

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
        var items = UO.GetWorldItems(-1, -1, 20, "my", false, 255);
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<a name="entry-api-uo-getworlditems-uo-getworlditems-execution"></a>
<a name="entry-api-uo-getworlditems-エンジン内の実行"></a>
### エンジン内の実行

- [`CompactGetWorldItems`](JA-Runtime-Helpers-7#helper-7b246506ce8aa342). 読み込み済みアイテムの ID を集め、フィルターと除外条件を適用します。地面の各アイテムまでの距離は一度だけ読み取ります。容器の距離と高さは中身全体で一度だけ確認します。

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getworlditems-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getworlditems-uogetworlditems--uogetworlditems"></a>
#### `UO.GetWorldItems()` — `UO.GetWorldItems()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-3#helper-3ee46aa96884a1b4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`](JA-Runtime-Helpers-2#helper-23d42981a758d0ff): `bridge.GetWorldItems()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getworlditems":

                    return new InjectionValue(bridge.GetWorldItems().Select(serial => new InjectionValue(serial)).ToArray());
```

<a name="entry-api-uo-getworlditems-uogetworlditemstype--uogetworlditemsany"></a>
#### `UO.GetWorldItems(type)` — `UO.GetWorldItems(Any)`

**引数:** `type` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetWorldItems]`](JA-Runtime-Helpers-A#helper-a64048af6a052cfa).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetWorldItems`](JA-Runtime-Helpers-7#helper-7b246506ce8aa342): `CompactGetWorldItems(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => CompactGetWorldItems(values)
```

<a name="entry-api-uo-getworlditems-uogetworlditemstype-color--uogetworlditemsanyany"></a>
#### `UO.GetWorldItems(type, color)` — `UO.GetWorldItems(Any,Any)`

**引数:** `type` (Any), `color` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetWorldItems]`](JA-Runtime-Helpers-A#helper-a64048af6a052cfa).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetWorldItems`](JA-Runtime-Helpers-7#helper-7b246506ce8aa342): `CompactGetWorldItems(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => CompactGetWorldItems(values)
```

<a name="entry-api-uo-getworlditems-uogetworlditemstype-color-distance--uogetworlditemsanyanyany"></a>
#### `UO.GetWorldItems(type, color, distance)` — `UO.GetWorldItems(Any,Any,Any)`

**引数:** `type` (Any), `color` (Any), `distance` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetWorldItems]`](JA-Runtime-Helpers-A#helper-a64048af6a052cfa).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetWorldItems`](JA-Runtime-Helpers-7#helper-7b246506ce8aa342): `CompactGetWorldItems(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => CompactGetWorldItems(values)
```

<a name="entry-api-uo-getworlditems-uogetworlditemstype-color-distance-container--uogetworlditemsanyanyanyany"></a>
#### `UO.GetWorldItems(type, color, distance, container)` — `UO.GetWorldItems(Any,Any,Any,Any)`

**引数:** `type` (Any), `color` (Any), `distance` (Any), `container` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetWorldItems]`](JA-Runtime-Helpers-A#helper-a64048af6a052cfa).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetWorldItems`](JA-Runtime-Helpers-7#helper-7b246506ce8aa342): `CompactGetWorldItems(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => CompactGetWorldItems(values)
```

<a name="entry-api-uo-getworlditems-uogetworlditemstype-color-distance-container-nearest--uogetworlditemsanyanyanyanyany"></a>
#### `UO.GetWorldItems(type, color, distance, container, nearest)` — `UO.GetWorldItems(Any,Any,Any,Any,Any)`

**引数:** `type` (Any), `color` (Any), `distance` (Any), `container` (Any), `nearest` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetWorldItems]`](JA-Runtime-Helpers-A#helper-a64048af6a052cfa).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetWorldItems`](JA-Runtime-Helpers-7#helper-7b246506ce8aa342): `CompactGetWorldItems(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => CompactGetWorldItems(values)
```

<a name="entry-api-uo-getworlditems-uogetworlditemstype-color-distance-container-nearest-maxz--uogetworlditemsanyanyanyanyanyany"></a>
#### `UO.GetWorldItems(type, color, distance, container, nearest, maxZ)` — `UO.GetWorldItems(Any,Any,Any,Any,Any,Any)`

**引数:** `type` (Any), `color` (Any), `distance` (Any), `container` (Any), `nearest` (Any), `maxZ` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetWorldItems]`](JA-Runtime-Helpers-A#helper-a64048af6a052cfa).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetWorldItems`](JA-Runtime-Helpers-7#helper-7b246506ce8aa342): `CompactGetWorldItems(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => CompactGetWorldItems(values)
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getworldnum"></a>

[Українська](UO-Commands-18#entry-api-uo-getworldnum) · [Русский](RU-UO-Commands-18#entry-api-uo-getworldnum) · [English](EN-UO-Commands-14#entry-api-uo-getworldnum) · [Deutsch](DE-UO-Commands-15#entry-api-uo-getworldnum) · [Français](FR-UO-Commands-15#entry-api-uo-getworldnum) · [Italiano](IT-UO-Commands-14#entry-api-uo-getworldnum) · [Español](ES-UO-Commands-15#entry-api-uo-getworldnum) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getworldnum) · [日本語](JA-UO-Commands-16#entry-api-uo-getworldnum) · [한국어](KO-UO-Commands-15#entry-api-uo-getworldnum)

<a name="entry-api-uo-getworldnum-uogetworldnum"></a>
## UO.GetWorldNum

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getworldnum-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.GetWorldNum();
```

クライアントモデルから現在のカード番号を読み取ります。

<a name="entry-api-uo-getworldnum-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-getworldnum-戻り値"></a>
### 戻り値

int — クライアントの現在のカードのインデックス。通常は、0=フェルッカ、1=トランメル、2=イルシェナー、3=マラス、4=トクノ、5=テル・ムールです。ユーザー サーバーは異なるカード セットを使用する場合があります。 0 は本格的なマップであり、エラーの兆候ではありません。

<a name="entry-api-uo-getworldnum-動作"></a>
### 動作

- 受信済みのローカルデータを読み込みます。このリクエストはステータスをオープンせず、サーバーに更新の送信を強制しません。死亡、マップの遷移、またはオブジェクトの削除後、2 つの呼び出しの間で値が変化する可能性があります。
- C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getworldnum-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getworldnum-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetWorldNum();
UO.Print("GetWorldNum: " + Convert.ToString(result));
```

<a name="entry-api-uo-getworldnum-1キャラクターの現在の値を表示---直接スクリプト"></a>
#### 1。キャラクターの現在の値を表示 - 直接スクリプト

**引数と実行の流れ：**

- 引数なしの呼び出しは、self を参照します。 valueには現在のカード番号が格納されます。
- Convert.ToString は出力する数値を変換するもので、結果の意味は変わりません。

```csharp
var value = UO.GetWorldNum();
UO.Print("GetWorldNum: " + Convert.ToString(value));
```

<a name="entry-api-uo-getworldnum-2アプリケーション検証での値の使用---スクリプト関数"></a>
#### 2。アプリケーション検証での値の使用 - スクリプト関数

**引数と実行の流れ：**

- 値は引数なしで 1 回読み取られます。現在のカード番号は、表示される計算または条件に使用されます。
- 数値しきい値はスクリプト条件の例であり、新しいクライアントの制限ではありません。このフィールドには、上記のサーバー単位と制限が格納されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetWorldNum();
    var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), value);
    UO.Print("Land record length: " + Convert.ToString(ArrayLength(land)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getworldnum-3変化を-1-秒で監視する---スクリプト-クラス"></a>
#### 3。変化を 1 秒で監視する - スクリプト クラス

**引数と実行の流れ：**

- 引数なしの両方の呼び出しは、現在の値を読み取ります。 UO.Wait(1000) はショット間にミリ秒単位の一時停止を与えます。
- 比較される変化は現在のカードの番号です。例は世界を変えることはなく、無限に待つこともありません。この 1 秒以内のイベントは見逃される可能性があります。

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
        var before = UO.GetWorldNum();
        await Delay(1000);
        var after = UO.GetWorldNum();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getworldnum-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getworldnum-uogetworldnum--uogetworldnum"></a>
#### `UO.GetWorldNum()` — `UO.GetWorldNum()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetWorldNum]`](JA-Runtime-Helpers-3#helper-3e83ff8d4824923d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](JA-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.WorldNumber
```

**API の作成:** これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](JA-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getworldtilesarray"></a>

[Українська](UO-Commands-18#entry-api-uo-getworldtilesarray) · [Русский](RU-UO-Commands-18#entry-api-uo-getworldtilesarray) · [English](EN-UO-Commands-14#entry-api-uo-getworldtilesarray) · [Deutsch](DE-UO-Commands-15#entry-api-uo-getworldtilesarray) · [Français](FR-UO-Commands-15#entry-api-uo-getworldtilesarray) · [Italiano](IT-UO-Commands-15#entry-api-uo-getworldtilesarray) · [Español](ES-UO-Commands-15#entry-api-uo-getworldtilesarray) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getworldtilesarray) · [日本語](JA-UO-Commands-16#entry-api-uo-getworldtilesarray) · [한국어](KO-UO-Commands-15#entry-api-uo-getworldtilesarray)

<a name="entry-api-uo-getworldtilesarray-uogetworldtilesarray"></a>
## UO.GetWorldTilesArray

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getworldtilesarray-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetWorldTilesArray(object? minX, object? minY, object? maxX, object? maxY, object? map);
```

選択したエリアの拡張地上レコード、地上レコード、およびロードされたワールド アイテムを読み取ります。

<a name="entry-api-uo-getworldtilesarray-引数"></a>
### 引数

- `minX` — 長方形の最初の X 境界線が含まれます。 0…65535。
- `minY` — 長方形の最初の Y 境界線が含まれます。 0…65535。
- `maxX` — 2 番目に含まれる境界 X; 2 つの X のうち小さい方/大きい方が自動的に選択されます。
- `maxY` — 2 番目に含まれる境界 Y; 2 つの Y のうち小さい方/大きい方が自動的に選択されます。
- `map` — カード番号。この引数が選択したフォームに存在しない場合は、現在のマップが使用されます。実際のクライアントは、現在ロードされているマップからタイルを読み取るだけです。

<a name="entry-api-uo-getworldtilesarray-戻り値"></a>
### 戻り値

レコードの配列。各 result[i] 要素の形式は次のとおりです。

1 つのレコードの 11 フィールドの配列。インデックスは 0 で始まります:

- `[0] kind` — string: 「ランド」、「静的」、または「object」。
- `[1] serial` - int: serial 動的アイテム。陸上/静的の場合は 0 です。
- `[2] graphic` - int: type グラフィックス。
- `[3] x`、`[4] y` - int: セルの世界座標。
- `[5] z` - int: ワールドのベースの高さ。
- `[6] hue` - int: 地面 0 に近い色。
- `[7] flags` - int: タイルデータ フラグの下位 32 ビット。
- `[8] name` - string: タイルデータからの名前。
- `[9] layer` - int: タイルデータからの機器のレイヤー、地面 0 の近く。静的インデックスではありません。
- `[10] height` - int: タイルデータからの高さ graphic、地面 0 付近。座標Zではありません。

ArrayLength(結果) - セルの数やルート ステップの数ではなく、レコードの数です。結果は空になる可能性があります。 1 つの x/y には、異なる Z を持つ複数のエントリを含めることができます。エントリ "object" には serial があります。エントリ「static」には使用可能な serial がありません。

<a name="entry-api-uo-getworldtilesarray-動作"></a>
### 動作

- データは現在ロードされているマップを参照します。別のカードまたは到達不能なセルがあると、空の配列になります。直接タイル クエリでは、さらにマップの不一致が報告される場合があります。 GetWorldCell と GetWorldTilesArray は、そのようなメッセージを表示せずに、すぐに空の配列を返します。
- 配列インデックスは 0 で始まります。フィールドを読み取る前に、ArrayLength を確認してください。 Z は世界高度を表します。 Layer はタイルデータからの機器プロパティ、index はセル エントリのシリアル番号です。
- 静的部分は GetStaticTiles を使用します。現在の選択にはマルチ/アイテムも含まれます。ワールド アイテムは、さらに「object」と serial として表示される場合があります。各エントリを一意の項目として扱わないでください。
- GetWorldTilesArray は、1 000 000 セルの領域を制限します。 0…65535 / 0…255 の外側の座標を超えると、部分的な配列ではなくコマンド エラーが発生します。頻繁にポーリングを行う場合は、小さなエリアを選択してください。

<a name="entry-api-uo-getworldtilesarray-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getworldtilesarray-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getworldtilesarray-1レコードのカウントとリスト---直接スクリプト"></a>
#### 1。レコードのカウントとリスト - 直接スクリプト

**引数と実行の流れ：**

- GetWorldCell は 1 つのセルを読み取ります。この例の GetWorldTilesArray は、境界線が有効になっている正方形 3×3 を読み取ります。
- cell[i] は入れ子になった配列です。タイル[0] - カテゴリ、[2] - graphic、[5] - Z。

```csharp
var cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
var i = 0;
while (Truth(i < ArrayLength(cells)))
{
    var tile = cells[i];
    UO.Print(tile[0] + ": " + Convert.ToString(tile[2]) + ", Z=" + Convert.ToString(tile[5]));
    i = i + 1;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getworldtilesarray-2項目-serial-を持つエントリのみを表示---スクリプト関数"></a>
#### 2。項目 serial を持つエントリのみを表示 - スクリプト関数

**引数と実行の流れ：**

- 領域はコンテナではなく座標によって選択されます。
- kind="object" チェックは、シリアル項目をグランド/静的項目から分離します。 [1]にはserialが含まれます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
    var i = 0;
    while (Truth(i < ArrayLength(cells)))
    {
        var tile = cells[i];
        if (Truth(tile[0] == "object"))
        {
            UO.Print("Object serial: " + Convert.ToString(tile[1]));
        }

        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getworldtilesarray-3文字の高さでレコードを選択---スクリプト-クラス"></a>
#### 3。文字の高さでレコードを選択 - スクリプト クラス

**引数と実行の流れ：**

- tile[5] と GetZ() は同じワールド高さ単位で比較されます。
- 等価 Z はベースをフィルタリングしますが、フロア全体の通過可能性や一致を意味するものではありません。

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
        var cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
        var i = 0;
        while (Truth(i < ArrayLength(cells)))
        {
            var tile = cells[i];
            if (Truth(tile[5] == UO.GetZ()))
            {
                UO.Print(tile[8]);
            }

            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getworldtilesarray-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getworldtilesarray-uogetworldtilesarrayminx-miny-maxx-maxy-map--uogetworldtilesarrayanyanyanyanyany"></a>
#### `UO.GetWorldTilesArray(minX, minY, maxX, maxY, map)` — `UO.GetWorldTilesArray(Any,Any,Any,Any,Any)`

**引数:** `minX` (Any), `minY` (Any), `maxX` (Any), `maxY` (Any), `map` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetWorldTilesArray`](JA-Runtime-Helpers-5#helper-57e10f21715db6b6).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(minX)`.
- [`InjectionScript.Runtime.InjectionApiUO.BuildWorldCell`](JA-Runtime-Helpers-9#helper-91dd49cbf390ebea): `BuildWorldCell(cellX, cellY, world, false)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`](JA-Runtime-Helpers-2#helper-23d42981a758d0ff): `bridge.GetWorldItems()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](JA-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](JA-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.BuildWorldTileRecord`](JA-Runtime-Helpers-3#helper-326cd9f5f9963fb3): `BuildWorldTileRecord("object", serial, bridge.GetGraphics(serial), objectX, objectY, bridge.GetZ(serial), bridge.GetColor(serial), 1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](JA-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](JA-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](JA-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](JA-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetWorldTilesArray(InjectionValue minX, InjectionValue minY, InjectionValue maxX, InjectionValue maxY, InjectionValue map)

        {

            int firstX = Math.Min(NumberConversions.ToInt(minX), NumberConversions.ToInt(maxX));

            int lastX = Math.Max(NumberConversions.ToInt(minX), NumberConversions.ToInt(maxX));

            int firstY = Math.Min(NumberConversions.ToInt(minY), NumberConversions.ToInt(maxY));

            int lastY = Math.Max(NumberConversions.ToInt(minY), NumberConversions.ToInt(maxY));

            int world = NumberConversions.ToInt(map);

            if (firstX < 0 || firstY < 0 || lastX > ushort.MaxValue || lastY > ushort.MaxValue

                || world < 0 || world > byte.MaxValue)

                throw new NativeSubrutineException("World tile coordinates must be 0..65535 and the map must be 0..255.");

            if (((long)lastX - firstX + 1) * ((long)lastY - firstY + 1) > 1_000_000L)

                throw new NativeSubrutineException("World tile array is limited to 1,000,000 cells per call.");

            // Live world items have no per-result map field. Never combine the

            // current world's items with a request for a different map, or scan

            // every cell only to report the same unloaded-map failure repeatedly.

            if (world != bridge.WorldNumber)

                return new InjectionValue(Array.Empty<InjectionValue>());



            var result = new List<InjectionValue>();

            for (int cellX = firstX; cellX <= lastX; cellX++)

            for (int cellY = firstY; cellY <= lastY; cellY++)

            {

                InjectionValue cell = BuildWorldCell(cellX, cellY, world, false);

                if (cell.Kind == InjectionValueKind.Array)

                    result.AddRange(cell.Array);

            }



            foreach (int serial in bridge.GetWorldItems() ?? Array.Empty<int>())

            {

                int objectX = bridge.GetX(serial);

                int objectY = bridge.GetY(serial);

                if (objectX >= firstX && objectX <= lastX && objectY >= firstY && objectY <= lastY)

                    result.Add(BuildWorldTileRecord("object", serial, bridge.GetGraphics(serial), objectX, objectY,

                        bridge.GetZ(serial), bridge.GetColor(serial), 1));

            }

            return new InjectionValue(result.ToArray());

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getx"></a>

[Українська](UO-Commands-18#entry-api-uo-getx) · [Русский](RU-UO-Commands-18#entry-api-uo-getx) · [English](EN-UO-Commands-14#entry-api-uo-getx) · [Deutsch](DE-UO-Commands-15#entry-api-uo-getx) · [Français](FR-UO-Commands-15#entry-api-uo-getx) · [Italiano](IT-UO-Commands-15#entry-api-uo-getx) · [Español](ES-UO-Commands-15#entry-api-uo-getx) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getx) · [日本語](JA-UO-Commands-16#entry-api-uo-getx) · [한국어](KO-UO-Commands-15#entry-api-uo-getx)

<a name="entry-api-uo-getx-uogetx"></a>
## UO.GetX

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getx-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.GetX();
int UO.GetX(object? id);
```

ロードされたオブジェクトまたは現在のキャラクターの X フィールドを読み取ります。

<a name="entry-api-uo-getx-引数"></a>
### 引数

- `id` はオブジェクトのシリアル/ID であり、graphic/type ではありません。数値、16 進文字列、標準名 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse または名前 AddObject。エイリアスを設定する必要があります。 Existsで存在を確認します。引数なしで登録されたフォームは self を使用します。

<a name="entry-api-uo-getx-戻り値"></a>
### 戻り値

int は X 座標です。不明なオブジェクトの場合は、0 が返されます。ゼロも有効な座標です。ワールド オブジェクトのセルで測定されます。これらは画面のピクセルではありません。

<a name="entry-api-uo-getx-動作"></a>
### 動作

- クライアントがすでに知っている最新のデータが読み取られます。更新リクエストはサーバーに送信されません。
- 不明なオブジェクトおよびまだ取得されていないプロパティは、null/空の値を持つ可能性があります。 Exists と特定のアクションの条件を確認してください。
- 地面上のキャラクターまたはオブジェクトの場合、これはワールド座標です。コンテナ内のアイテムはガンプ内で X/Y 位置を持ちます。このコマンドは、それらをオーナーのワールド座標に変換しません。
- オブジェクトの現在の座標が読み取られます。保留中のステップは、このコマンドではルート計算に変換されません。

<a name="entry-api-uo-getx-例-csx"></a>
### 例 .csx

```csharp
int x = UO.GetX();
UO.Print($"X = {x}");
```

<a name="entry-api-uo-getx-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getx-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetX();
UO.Print("GetX: " + Convert.ToString(result));
```

<a name="entry-api-uo-getx-1座標を読み取る---直接スクリプト"></a>
#### 1。座標を読み取る - 直接スクリプト

**引数と実行の流れ：**

- 引数のない形式では、現在の文字である self が選択されます。
- 位置には、serial ではなく、X の座標が含まれます。

```csharp
var position = UO.GetX();
UO.Print("X: " + Convert.ToString(position));
```

<a name="entry-api-uo-getx-2選択した文字と比較---スクリプト関数"></a>
#### 2。選択した文字と比較 - スクリプト関数

**引数と実行の流れ：**

- lasttarget は、地面にロードされたキャラクターまたはアイテムを指す必要があります。
- デルタ — 1 つの軸に沿った差。ルートの長さではありません。値は負の値になる可能性があります。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var other = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(other)))
    {
        var delta = UO.GetX(other) - UO.GetX();
        UO.Print("Difference: " + Convert.ToString(delta));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getx-3ポイントを覚えて後で比較する---スクリプト-クラス"></a>
#### 3。ポイントを覚えて後で比較する - スクリプト クラス

**引数と実行の流れ：**

- id="self" は文字選択の明示的な形式です。 UO.Wait=500 ミリ秒。
- 比較では、X 軸の変化のみが表示されます。他の軸または回転の変更はここでは考慮されません。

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
        var before = UO.GetX("self");
        await Delay(500);
        var after = UO.GetX("self");
        if (Truth(before != after))
        {
            UO.Print("Coordinate changed");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getx-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getx-uogetx--uogetx"></a>
#### `UO.GetX()` — `UO.GetX()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](JA-Runtime-Helpers-3#helper-387ce7e60dc28bc5).
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](JA-Runtime-Helpers-2#helper-27cc446e7a443f4f): `GetX("self")`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetX() => GetX("self");
```

<a name="entry-api-uo-getx-uogetxid--uogetxany"></a>
#### `UO.GetX(id)` — `UO.GetX(Any)`

**引数:** `id` (Any/Integer/String)

**結果:** `int` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-A#helper-a1c6fff6233af7f7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](JA-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getx": return new InjectionValue(bridge.GetX(Arg(0, bridge.Self)));
```

<a name="entry-api-uo-getx-uogetxid--uogetxinteger"></a>
#### `UO.GetX(id)` — `UO.GetX(Integer)`

**引数:** `id` (Any/Integer/String)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](JA-Runtime-Helpers-D#helper-d2824ca78fc824ed).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](JA-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetX(int id) => bridge.GetX(id);
```

<a name="entry-api-uo-getx-uogetxid--uogetxstring"></a>
#### `UO.GetX(id)` — `UO.GetX(String)`

**引数:** `id` (Any/Integer/String)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](JA-Runtime-Helpers-2#helper-27cc446e7a443f4f).
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](JA-Runtime-Helpers-D#helper-d2824ca78fc824ed): `GetX(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetX(string id) => GetX(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gety"></a>

[Українська](UO-Commands-18#entry-api-uo-gety) · [Русский](RU-UO-Commands-18#entry-api-uo-gety) · [English](EN-UO-Commands-14#entry-api-uo-gety) · [Deutsch](DE-UO-Commands-15#entry-api-uo-gety) · [Français](FR-UO-Commands-15#entry-api-uo-gety) · [Italiano](IT-UO-Commands-15#entry-api-uo-gety) · [Español](ES-UO-Commands-15#entry-api-uo-gety) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gety) · [日本語](JA-UO-Commands-16#entry-api-uo-gety) · [한국어](KO-UO-Commands-15#entry-api-uo-gety)

<a name="entry-api-uo-gety-uogety"></a>
## UO.GetY

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-gety-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.GetY();
int UO.GetY(object? id);
```

ロードされたオブジェクトまたは現在のキャラクターの Y フィールドを読み取ります。

<a name="entry-api-uo-gety-引数"></a>
### 引数

- `id` はオブジェクトのシリアル/ID であり、graphic/type ではありません。数値、16 進文字列、標準名 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse または名前 AddObject。エイリアスを設定する必要があります。 Existsで存在を確認します。引数なしで登録されたフォームは self を使用します。

<a name="entry-api-uo-gety-戻り値"></a>
### 戻り値

int は Y 座標です。不明なオブジェクトの場合は、0 が返されます。ゼロも有効な座標です。ワールド オブジェクトのセルで測定されます。これらは画面のピクセルではありません。

<a name="entry-api-uo-gety-動作"></a>
### 動作

- クライアントがすでに知っている最新のデータが読み取られます。更新リクエストはサーバーに送信されません。
- 不明なオブジェクトおよびまだ取得されていないプロパティは、null/空の値を持つ可能性があります。 Exists と特定のアクションの条件を確認してください。
- 地面上のキャラクターまたはオブジェクトの場合、これはワールド座標です。コンテナ内のアイテムはガンプ内で X/Y 位置を持ちます。このコマンドは、それらをオーナーのワールド座標に変換しません。
- オブジェクトの現在の座標が読み取られます。保留中のステップは、このコマンドではルート計算に変換されません。

<a name="entry-api-uo-gety-例-csx"></a>
### 例 .csx

```csharp
int y = UO.GetY();
UO.Print($"Y = {y}");
```

<a name="entry-api-uo-gety-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-gety-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetY();
UO.Print("GetY: " + Convert.ToString(result));
```

<a name="entry-api-uo-gety-1座標を読み取る---直接スクリプト"></a>
#### 1。座標を読み取る - 直接スクリプト

**引数と実行の流れ：**

- 引数のない形式では、現在の文字である self が選択されます。
- 位置には、serial ではなく、Y の座標が含まれます。

```csharp
var position = UO.GetY();
UO.Print("Y: " + Convert.ToString(position));
```

<a name="entry-api-uo-gety-2選択した文字と比較---スクリプト関数"></a>
#### 2。選択した文字と比較 - スクリプト関数

**引数と実行の流れ：**

- lasttarget は、地面にロードされたキャラクターまたはアイテムを指す必要があります。
- デルタ — 1 つの軸に沿った差。ルートの長さではありません。値は負の値になる可能性があります。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var other = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(other)))
    {
        var delta = UO.GetY(other) - UO.GetY();
        UO.Print("Difference: " + Convert.ToString(delta));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gety-3ポイントを覚えて後で比較する---スクリプト-クラス"></a>
#### 3。ポイントを覚えて後で比較する - スクリプト クラス

**引数と実行の流れ：**

- id="self" は文字選択の明示的な形式です。 UO.Wait=500 ミリ秒。
- 比較では、Y 軸の変化のみが表示されます。他の軸または回転の変更はここでは考慮されません。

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
        var before = UO.GetY("self");
        await Delay(500);
        var after = UO.GetY("self");
        if (Truth(before != after))
        {
            UO.Print("Coordinate changed");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gety-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-gety-uogety--uogety"></a>
#### `UO.GetY()` — `UO.GetY()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](JA-Runtime-Helpers-2#helper-20df63e0a5a77e91).
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](JA-Runtime-Helpers-6#helper-69f7ecfa59f9715b): `GetY("self")`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetY() => GetY("self");
```

<a name="entry-api-uo-gety-uogetyid--uogetyany"></a>
#### `UO.GetY(id)` — `UO.GetY(Any)`

**引数:** `id` (Any/Integer/String)

**結果:** `int` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-B#helper-b926ee20c50367db).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](JA-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "gety": return new InjectionValue(bridge.GetY(Arg(0, bridge.Self)));
```

<a name="entry-api-uo-gety-uogetyid--uogetyinteger"></a>
#### `UO.GetY(id)` — `UO.GetY(Integer)`

**引数:** `id` (Any/Integer/String)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](JA-Runtime-Helpers-E#helper-ec5432aa9ed31e8a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](JA-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetY(int id) => bridge.GetY(id);
```

<a name="entry-api-uo-gety-uogetyid--uogetystring"></a>
#### `UO.GetY(id)` — `UO.GetY(String)`

**引数:** `id` (Any/Integer/String)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](JA-Runtime-Helpers-6#helper-69f7ecfa59f9715b).
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](JA-Runtime-Helpers-E#helper-ec5432aa9ed31e8a): `GetY(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetY(string id) => GetY(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getyellowbar"></a>

[Українська](UO-Commands-18#entry-api-uo-getyellowbar) · [Русский](RU-UO-Commands-18#entry-api-uo-getyellowbar) · [English](EN-UO-Commands-14#entry-api-uo-getyellowbar) · [Deutsch](DE-UO-Commands-15#entry-api-uo-getyellowbar) · [Français](FR-UO-Commands-15#entry-api-uo-getyellowbar) · [Italiano](IT-UO-Commands-15#entry-api-uo-getyellowbar) · [Español](ES-UO-Commands-15#entry-api-uo-getyellowbar) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getyellowbar) · [日本語](JA-UO-Commands-16#entry-api-uo-getyellowbar) · [한국어](KO-UO-Commands-15#entry-api-uo-getyellowbar)

<a name="entry-api-uo-getyellowbar-uogetyellowbar"></a>
## UO.GetYellowBar

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getyellowbar-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.GetYellowBar(object? id);
```

黄色のヘルスバーフラグ mobile を確認します。

<a name="entry-api-uo-getyellowbar-引数"></a>
### 引数

- `id` — 特定のオブジェクトの必須 serial/ID: int、16 進文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または name AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しいターゲットを開きません。引数は必須です。あなた自身のために、self を渡してください。

<a name="entry-api-uo-getyellowbar-戻り値"></a>
### 戻り値

int 1 - ロードされた mobile には属性 IsYellowHits があります。 int 0 - 属性が欠落しています。オブジェクトは mobile ではないか、不明または削除されています。これはサーバー/互換性フラグであり、テーマカラー IDE や数量 HP ではありません。フラグがないことは脆弱性を証明するものではありません。サーバーは保護を異なる方法で示す可能性があります。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

<a name="entry-api-uo-getyellowbar-動作"></a>
### 動作

- ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。
- 結果は読書の瞬間を指します。 UO.Wait またはその他のアクションの後、オブジェクトとそのフラグが変更される場合があります。
- これはサーバー/互換性フラグであり、テーマカラー IDE や数量 HP ではありません。フラグがないことは脆弱性を証明するものではありません。サーバーは保護を異なる方法で示す可能性があります。

<a name="entry-api-uo-getyellowbar-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getyellowbar-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetYellowBar("self");
UO.Print("GetYellowBar: " + Convert.ToString(result));
```

<a name="entry-api-uo-getyellowbar-1自分の状態を確認する---直接スクリプト"></a>
#### 1。自分の状態を確認する - 直接スクリプト

**引数と実行の流れ：**

- self 引数はその文字を明示的に選択します。状態 - 1/0 のみ。
- これはサーバー/互換性フラグであり、テーマカラー IDE や数量 HP ではありません。フラグがないことは脆弱性を証明するものではありません。サーバーは保護を異なる方法で示す可能性があります。

```csharp
var state = UO.GetYellowBar("self");
var hp = UO.GetHP("self");
UO.Print("Yellow flag: " + Convert.ToString(state));
UO.Print("Known HP: " + Convert.ToString(hp));
```

<a name="entry-api-uo-getyellowbar-2選択されたチェックmobile---スクリプト関数"></a>
#### 2。選択されたチェックmobile - スクリプト関数

**引数と実行の流れ：**

- IsNpc は被写体と未知のオブジェクトを除外します。 target は、変化する lasttarget へのライブ参照ではなく、単一の serial を保存します。
- 結果はフィールド IsYellowHits を参照します。データは、クライアントが適切な状態を受け取った後にのみ更新されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.GetYellowBar(target);
        UO.Print("Selected mobile state 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getyellowbar-3一時停止前後の状態の比較---スクリプト-クラス"></a>
#### 3。一時停止前後の状態の比較 - スクリプト クラス

**引数と実行の流れ：**

- UO.Wait(500) — ミリ秒単位で一時停止します。その後、mobile がまだ存在するかどうかが別途確認されます。
- 2 つの画像を比較します。中間の変更は見逃される可能性があり、これはサーバー イベントへの継続的なサブスクリプションではありません。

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.IsNPC(target)))
        {
            var before = UO.GetYellowBar(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.GetYellowBar(target);
                if (Truth(before != after))
                {
                    UO.Print("Flag changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
                }
            }
            else
            {
                UO.Print("Mobile left the local world");
            }
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getyellowbar-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getyellowbar-uogetyellowbarid--uogetyellowbarany"></a>
#### `UO.GetYellowBar(id)` — `UO.GetYellowBar(Any)`

**引数:** `id` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetYellowBar`](JA-Runtime-Helpers-A#helper-a959b48bda6cece1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetYellowBar`](JA-Runtime-Helpers-4#helper-4df1b57a54e32332): `bridge.GetYellowBar(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetYellowBar(InjectionValue id) => bridge.GetYellowBar(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getz"></a>

[Українська](UO-Commands-18#entry-api-uo-getz) · [Русский](RU-UO-Commands-18#entry-api-uo-getz) · [English](EN-UO-Commands-14#entry-api-uo-getz) · [Deutsch](DE-UO-Commands-15#entry-api-uo-getz) · [Français](FR-UO-Commands-15#entry-api-uo-getz) · [Italiano](IT-UO-Commands-15#entry-api-uo-getz) · [Español](ES-UO-Commands-15#entry-api-uo-getz) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getz) · [日本語](JA-UO-Commands-16#entry-api-uo-getz) · [한국어](KO-UO-Commands-15#entry-api-uo-getz)

<a name="entry-api-uo-getz-uogetz"></a>
## UO.GetZ

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-getz-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.GetZ();
int UO.GetZ(object? id);
```

ロードされたオブジェクトまたは現在のキャラクターの Z フィールドを読み取ります。

<a name="entry-api-uo-getz-引数"></a>
### 引数

- `id` はオブジェクトのシリアル/ID であり、graphic/type ではありません。数値、16 進文字列、標準名 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse または名前 AddObject。エイリアスを設定する必要があります。 Existsで存在を確認します。引数なしで登録されたフォームは self を使用します。

<a name="entry-api-uo-getz-戻り値"></a>
### 戻り値

int は Z の高さです。未知のオブジェクトの場合は、0 が返されます。ゼロも有効な座標です。高さは負の値にすることもできます。これは機器レイヤーや静的インデックスではありません。

<a name="entry-api-uo-getz-動作"></a>
### 動作

- クライアントがすでに知っている最新のデータが読み取られます。更新リクエストはサーバーに送信されません。
- 不明なオブジェクトおよびまだ取得されていないプロパティは、null/空の値を持つ可能性があります。 Exists と特定のアクションの条件を確認してください。
- 地面上のキャラクターまたはオブジェクトの場合、これはワールド座標です。コンテナ内のアイテムはガンプ内で X/Y 位置を持ちます。このコマンドは、それらをオーナーのワールド座標に変換しません。
- オブジェクトの現在の座標が読み取られます。保留中のステップは、このコマンドではルート計算に変換されません。

<a name="entry-api-uo-getz-例-csx"></a>
### 例 .csx

```csharp
int z = UO.GetZ();
UO.Print($"Z = {z}");
```

<a name="entry-api-uo-getz-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-getz-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetZ();
UO.Print("GetZ: " + Convert.ToString(result));
```

<a name="entry-api-uo-getz-1座標を読み取る---直接スクリプト"></a>
#### 1。座標を読み取る - 直接スクリプト

**引数と実行の流れ：**

- 引数のない形式では、現在の文字である self が選択されます。
- 位置には、serial ではなく、Z の高さが含まれます。

```csharp
var position = UO.GetZ();
UO.Print("Z: " + Convert.ToString(position));
```

<a name="entry-api-uo-getz-2選択した文字と比較---スクリプト関数"></a>
#### 2。選択した文字と比較 - スクリプト関数

**引数と実行の流れ：**

- lasttarget は、地面にロードされたキャラクターまたはアイテムを指す必要があります。
- デルタ — 1 つの軸に沿った差。ルートの長さではありません。値は負の値になる可能性があります。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var other = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(other)))
    {
        var delta = UO.GetZ(other) - UO.GetZ();
        UO.Print("Difference: " + Convert.ToString(delta));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getz-3ポイントを覚えて後で比較する---スクリプト-クラス"></a>
#### 3。ポイントを覚えて後で比較する - スクリプト クラス

**引数と実行の流れ：**

- id="self" は文字選択の明示的な形式です。 UO.Wait=500 ミリ秒。
- 比較では、Z 軸の変化のみが表示されます。他の軸または回転の変更はここでは考慮されません。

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
        var before = UO.GetZ("self");
        await Delay(500);
        var after = UO.GetZ("self");
        if (Truth(before != after))
        {
            UO.Print("Coordinate changed");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getz-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-getz-uogetz--uogetz"></a>
#### `UO.GetZ()` — `UO.GetZ()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](JA-Runtime-Helpers-7#helper-7c2c437d03dd3523).
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](JA-Runtime-Helpers-F#helper-fec2024fe8a09d3d): `GetZ("self")`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetZ() => GetZ("self");
```

<a name="entry-api-uo-getz-uogetzid--uogetzany"></a>
#### `UO.GetZ(id)` — `UO.GetZ(Any)`

**引数:** `id` (Any/Integer/String)

**結果:** `int` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-7#helper-7d4fbd6a2829aca8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](JA-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getz": return new InjectionValue(bridge.GetZ(Arg(0, bridge.Self)));
```

<a name="entry-api-uo-getz-uogetzid--uogetzinteger"></a>
#### `UO.GetZ(id)` — `UO.GetZ(Integer)`

**引数:** `id` (Any/Integer/String)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](JA-Runtime-Helpers-7#helper-752272810a7d883a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](JA-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetZ(int id) => bridge.GetZ(id);
```

<a name="entry-api-uo-getz-uogetzid--uogetzstring"></a>
#### `UO.GetZ(id)` — `UO.GetZ(String)`

**引数:** `id` (Any/Integer/String)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](JA-Runtime-Helpers-F#helper-fec2024fe8a09d3d).
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](JA-Runtime-Helpers-7#helper-752272810a7d883a): `GetZ(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetZ(string id) => GetZ(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-globalchatactivechannel"></a>

[Українська](UO-Commands-18#entry-api-uo-globalchatactivechannel) · [Русский](RU-UO-Commands-18#entry-api-uo-globalchatactivechannel) · [English](EN-UO-Commands-14#entry-api-uo-globalchatactivechannel) · [Deutsch](DE-UO-Commands-15#entry-api-uo-globalchatactivechannel) · [Français](FR-UO-Commands-15#entry-api-uo-globalchatactivechannel) · [Italiano](IT-UO-Commands-15#entry-api-uo-globalchatactivechannel) · [Español](ES-UO-Commands-15#entry-api-uo-globalchatactivechannel) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-globalchatactivechannel) · [日本語](JA-UO-Commands-16#entry-api-uo-globalchatactivechannel) · [한국어](KO-UO-Commands-15#entry-api-uo-globalchatactivechannel)

<a name="entry-api-uo-globalchatactivechannel-uoglobalchatactivechannel"></a>
## UO.GlobalChatActiveChannel

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-globalchatactivechannel-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GlobalChatActiveChannel();
```

ChatManager.CurrentChannelName を読み取ります。

<a name="entry-api-uo-globalchatactivechannel-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-globalchatactivechannel-戻り値"></a>
### 戻り値

string - CurrentChannelName、またはチャンネルが選択されていない場合は空の行。

<a name="entry-api-uo-globalchatactivechannel-動作"></a>
### 動作

- ChatManager.CurrentChannelName を読み取ります。空行 - 名前もエラーコードもありません。チャンネル自体は入力されません。
- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

<a name="entry-api-uo-globalchatactivechannel-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-globalchatactivechannel-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GlobalChatActiveChannel();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-globalchatactivechannel-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- ChatManager.CurrentChannelName を読み取ります。

```csharp
UO.Print(UO.GlobalChatActiveChannel());
```

<a name="entry-api-uo-globalchatactivechannel-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- ChatManager.CurrentChannelName を読み取ります。空行 - 名前もエラーコードもありません。チャンネル自体は入力されません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var channel = UO.GlobalChatActiveChannel();
    if (Truth(Len(channel) > 0))
    {
        UO.Print(channel);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-globalchatactivechannel-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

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
        var before = UO.GlobalChatActiveChannel();
        UO.Wait(500);
        var after = UO.GlobalChatActiveChannel();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-globalchatactivechannel-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-globalchatactivechannel-uoglobalchatactivechannel--uoglobalchatactivechannel"></a>
#### `UO.GlobalChatActiveChannel()` — `UO.GlobalChatActiveChannel()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-F#helper-f699f03db152709c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatActiveChannel`](JA-Runtime-Helpers-1#helper-1d3bf3541ea9ea75): `bridge.GlobalChatActiveChannel()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "globalchatactivechannel": return new InjectionValue(bridge.GlobalChatActiveChannel());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-globalchatchannelslist"></a>

[Українська](UO-Commands-18#entry-api-uo-globalchatchannelslist) · [Русский](RU-UO-Commands-18#entry-api-uo-globalchatchannelslist) · [English](EN-UO-Commands-14#entry-api-uo-globalchatchannelslist) · [Deutsch](DE-UO-Commands-15#entry-api-uo-globalchatchannelslist) · [Français](FR-UO-Commands-15#entry-api-uo-globalchatchannelslist) · [Italiano](IT-UO-Commands-15#entry-api-uo-globalchatchannelslist) · [Español](ES-UO-Commands-15#entry-api-uo-globalchatchannelslist) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-globalchatchannelslist) · [日本語](JA-UO-Commands-16#entry-api-uo-globalchatchannelslist) · [한국어](KO-UO-Commands-15#entry-api-uo-globalchatchannelslist)

<a name="entry-api-uo-globalchatchannelslist-uoglobalchatchannelslist"></a>
## UO.GlobalChatChannelsList

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-globalchatchannelslist-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GlobalChatChannelsList();
```

Bridge は ChatManager.Channels.Keys.OrderBy(name => name) を返します。

<a name="entry-api-uo-globalchatchannelslist-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-globalchatchannelslist-戻り値"></a>
### 戻り値

名前でソートされたチャンネル名の文字列の配列。空のローカル テーブルは空の配列を生成します。

<a name="entry-api-uo-globalchatchannelslist-動作"></a>
### 動作

- Bridge は ChatManager.Channels.Keys.OrderBy(name => name) を返します。このリストはクライアントに認識されており、サーバーが更新されるまで完成しない可能性があります。
- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

<a name="entry-api-uo-globalchatchannelslist-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-globalchatchannelslist-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GlobalChatChannelsList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-globalchatchannelslist-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- Bridge は ChatManager.Channels.Keys.OrderBy(name => name) を返します。

```csharp
var channels = UO.GlobalChatChannelsList();
UO.Print(UO.GetArrayLength(channels));
```

<a name="entry-api-uo-globalchatchannelslist-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Bridge は ChatManager.Channels.Keys.OrderBy(name => name) を返します。このリストはクライアントに認識されており、サーバーが更新されるまで完成しない可能性があります。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var channels = UO.GlobalChatChannelsList();
    if (Truth(UO.GetArrayLength(channels) > 0))
    {
        UO.Print(channels[0]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-globalchatchannelslist-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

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
        var before = UO.GlobalChatChannelsList();
        UO.Wait(500);
        var after = UO.GlobalChatChannelsList();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-globalchatchannelslist-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-globalchatchannelslist-uoglobalchatchannelslist--uoglobalchatchannelslist"></a>
#### `UO.GlobalChatChannelsList()` — `UO.GlobalChatChannelsList()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-A#helper-ab8887dbb9e34da5).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](JA-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GlobalChatChannels())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatChannels`](JA-Runtime-Helpers-1#helper-118ee599099eb245): `bridge.GlobalChatChannels()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "globalchatchannelslist": return StringArray(bridge.GlobalChatChannels());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-globalchatjoinchannel"></a>

[Українська](UO-Commands-18#entry-api-uo-globalchatjoinchannel) · [Русский](RU-UO-Commands-18#entry-api-uo-globalchatjoinchannel) · [English](EN-UO-Commands-14#entry-api-uo-globalchatjoinchannel) · [Deutsch](DE-UO-Commands-15#entry-api-uo-globalchatjoinchannel) · [Français](FR-UO-Commands-15#entry-api-uo-globalchatjoinchannel) · [Italiano](IT-UO-Commands-15#entry-api-uo-globalchatjoinchannel) · [Español](ES-UO-Commands-15#entry-api-uo-globalchatjoinchannel) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-globalchatjoinchannel) · [日本語](JA-UO-Commands-16#entry-api-uo-globalchatjoinchannel) · [한국어](KO-UO-Commands-15#entry-api-uo-globalchatjoinchannel)

<a name="entry-api-uo-globalchatjoinchannel-uoglobalchatjoinchannel"></a>
## UO.GlobalChatJoinChannel

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-globalchatjoinchannel-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.GlobalChatJoinChannel(object? chName);
```

グローバル チャット チャネルへの参加を要求します。

<a name="entry-api-uo-globalchatjoinchannel-引数"></a>
### 引数

- `chName` — テキスト経由 ToString;送信済みとして保存されます。

<a name="entry-api-uo-globalchatjoinchannel-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="entry-api-uo-globalchatjoinchannel-動作"></a>
### 動作

- 指定されたチャネル名を使用して Send_ChatJoinCommand を送信します。チャネルの存在と参入許可はサーバーによって決定されます。ローカルのアクティブなチャネルの名前は個別に読み取られます。
- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

<a name="entry-api-uo-globalchatjoinchannel-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-globalchatjoinchannel-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.GlobalChatJoinChannel");
UO.GlobalChatJoinChannel("General");
```

<a name="entry-api-uo-globalchatjoinchannel-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- グローバル チャット チャネルへの参加を要求します。

```csharp
UO.GlobalChatJoinChannel("General");
```

<a name="entry-api-uo-globalchatjoinchannel-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- 指定されたチャネル名を使用して Send_ChatJoinCommand を送信します。チャネルの存在と参入許可はサーバーによって決定されます。ローカルのアクティブなチャネルの名前は個別に読み取られます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var message = "General";
    if (Truth(UO.IsOnline()))
    {
        UO.GlobalChatJoinChannel(message);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-globalchatjoinchannel-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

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
        SendText("General");
        return null;
    }

    void SendText(dynamic message)
    {
        if (Truth(Len(message) > 0))
        {
            UO.GlobalChatJoinChannel(message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-globalchatjoinchannel-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-globalchatjoinchannel-uoglobalchatjoinchannelchname--uoglobalchatjoinchannelany"></a>
#### `UO.GlobalChatJoinChannel(chName)` — `UO.GlobalChatJoinChannel(Any)`

**引数:** `chName` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-2#helper-22e59a9eced3b948).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatJoin`](JA-Runtime-Helpers-8#helper-8dde0acad3ce0eab): `bridge.GlobalChatJoin(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "globalchatjoinchannel": bridge.GlobalChatJoin(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-globalchatleavechannel"></a>

[Українська](UO-Commands-18#entry-api-uo-globalchatleavechannel) · [Русский](RU-UO-Commands-18#entry-api-uo-globalchatleavechannel) · [English](EN-UO-Commands-14#entry-api-uo-globalchatleavechannel) · [Deutsch](DE-UO-Commands-15#entry-api-uo-globalchatleavechannel) · [Français](FR-UO-Commands-15#entry-api-uo-globalchatleavechannel) · [Italiano](IT-UO-Commands-15#entry-api-uo-globalchatleavechannel) · [Español](ES-UO-Commands-15#entry-api-uo-globalchatleavechannel) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-globalchatleavechannel) · [日本語](JA-UO-Commands-16#entry-api-uo-globalchatleavechannel) · [한국어](KO-UO-Commands-15#entry-api-uo-globalchatleavechannel)

<a name="entry-api-uo-globalchatleavechannel-uoglobalchatleavechannel"></a>
## UO.GlobalChatLeaveChannel

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-globalchatleavechannel-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.GlobalChatLeaveChannel();
```

グローバル チャット チャネルからの退出を要求します。

<a name="entry-api-uo-globalchatleavechannel-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-globalchatleavechannel-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="entry-api-uo-globalchatleavechannel-動作"></a>
### 動作

- GlobalChatLeave は Send_ChatLeaveChannelCommand を送信します。ローカル チャネル名は、チャット データが処理された後に変更されます。
- 例では、UO.Wait はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

<a name="entry-api-uo-globalchatleavechannel-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-globalchatleavechannel-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.GlobalChatLeaveChannel");
UO.GlobalChatLeaveChannel();
```

<a name="entry-api-uo-globalchatleavechannel-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- グローバル チャット チャネルからの退出を要求します。

```csharp
UO.GlobalChatLeaveChannel();
```

<a name="entry-api-uo-globalchatleavechannel-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- GlobalChatLeave は Send_ChatLeaveChannelCommand を送信します。ローカル チャネル名は、チャット データが処理された後に変更されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.GlobalChatActiveChannel());
    UO.GlobalChatLeaveChannel();
    return null;
}
```

<a name="entry-api-uo-globalchatleavechannel-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 例では、UO.Wait はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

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
        UO.GlobalChatLeaveChannel();
        UO.Wait(500);
        UO.Print(UO.GlobalChatActiveChannel());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-globalchatleavechannel-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-globalchatleavechannel-uoglobalchatleavechannel--uoglobalchatleavechannel"></a>
#### `UO.GlobalChatLeaveChannel()` — `UO.GlobalChatLeaveChannel()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-F#helper-f22f86662f5910e3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatLeave`](JA-Runtime-Helpers-A#helper-a07dd956e0152d3b): `bridge.GlobalChatLeave()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "globalchatleavechannel": bridge.GlobalChatLeave(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-globalchatsendmsg"></a>

[Українська](UO-Commands-18#entry-api-uo-globalchatsendmsg) · [Русский](RU-UO-Commands-18#entry-api-uo-globalchatsendmsg) · [English](EN-UO-Commands-14#entry-api-uo-globalchatsendmsg) · [Deutsch](DE-UO-Commands-15#entry-api-uo-globalchatsendmsg) · [Français](FR-UO-Commands-15#entry-api-uo-globalchatsendmsg) · [Italiano](IT-UO-Commands-15#entry-api-uo-globalchatsendmsg) · [Español](ES-UO-Commands-15#entry-api-uo-globalchatsendmsg) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-globalchatsendmsg) · [日本語](JA-UO-Commands-16#entry-api-uo-globalchatsendmsg) · [한국어](KO-UO-Commands-15#entry-api-uo-globalchatsendmsg)

<a name="entry-api-uo-globalchatsendmsg-uoglobalchatsendmsg"></a>
## UO.GlobalChatSendMsg

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-globalchatsendmsg-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.GlobalChatSendMsg(object? msgText);
```

グローバル チャットにメッセージを送信します。

<a name="entry-api-uo-globalchatsendmsg-引数"></a>
### 引数

- `msgText` — テキスト経由 ToString;送信済みとして保存されます。

<a name="entry-api-uo-globalchatsendmsg-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="entry-api-uo-globalchatsendmsg-動作"></a>
### 動作

- 送信されたテキストを含む Send_ChatMessageCommand を送信します。チャネルはクライアント/サーバーのチャット状態を使用します。チーム自体がチャンネルを選択するわけではありません。
- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

<a name="entry-api-uo-globalchatsendmsg-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-globalchatsendmsg-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.GlobalChatSendMsg");
UO.GlobalChatSendMsg("Hello");
```

<a name="entry-api-uo-globalchatsendmsg-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- グローバル チャットにメッセージを送信します。

```csharp
UO.GlobalChatSendMsg("Hello");
```

<a name="entry-api-uo-globalchatsendmsg-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- 送信されたテキストを含む Send_ChatMessageCommand を送信します。チャネルはクライアント/サーバーのチャット状態を使用します。チーム自体がチャンネルを選択するわけではありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var message = "Hello";
    if (Truth(UO.IsOnline()))
    {
        UO.GlobalChatSendMsg(message);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-globalchatsendmsg-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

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
        SendText("Hello");
        return null;
    }

    void SendText(dynamic message)
    {
        if (Truth(Len(message) > 0))
        {
            UO.GlobalChatSendMsg(message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-globalchatsendmsg-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-globalchatsendmsg-uoglobalchatsendmsgmsgtext--uoglobalchatsendmsgany"></a>
#### `UO.GlobalChatSendMsg(msgText)` — `UO.GlobalChatSendMsg(Any)`

**引数:** `msgText` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-6#helper-6a1f49a0b42e2c49).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatSend`](JA-Runtime-Helpers-F#helper-f754b355dd89436c): `bridge.GlobalChatSend(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "globalchatsendmsg": bridge.GlobalChatSend(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gold"></a>

[Українська](UO-Commands-18#entry-api-uo-gold) · [Русский](RU-UO-Commands-18#entry-api-uo-gold) · [English](EN-UO-Commands-14#entry-api-uo-gold) · [Deutsch](DE-UO-Commands-15#entry-api-uo-gold) · [Français](FR-UO-Commands-15#entry-api-uo-gold) · [Italiano](IT-UO-Commands-15#entry-api-uo-gold) · [Español](ES-UO-Commands-15#entry-api-uo-gold) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-gold) · [日本語](JA-UO-Commands-16#entry-api-uo-gold) · [한국어](KO-UO-Commands-15#entry-api-uo-gold)

<a name="entry-api-uo-gold-uogold"></a>
## UO.Gold

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-gold-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.Gold();
```

現在のキャラクターのステータスからゴールドの量を読み取ります。

<a name="entry-api-uo-gold-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-gold-戻り値"></a>
### 戻り値

int/double は、負でない合計 0..4294967295 です。 double (Double) を超える 2147483647 int が返され、32 ビットの符号なし整数を正確に表します。 0 は、現在削除されていないプレーヤーまたは受け取った金額が存在しないことも意味します。 bool、ID、スタック数、バックパック/バンクバイパスではありません。

<a name="entry-api-uo-gold-動作"></a>
### 動作

- パラメータはありません。 Player.Gold キャッシュを CharacterStatus (0x11) ​​から読み取ります。サーバーはカウンターにどのゴールドが含まれるかを決定します。チームは荷物を調べたり、銀行残高を尋ねたりしません。プレイヤーなし/破壊 - 0;存在するゴーストはステータス量を維持できます。
- ReadGoldValue は、bridge.Gold を 1 回読み取ります。古い C# ブリッジは Int32 署名を保持し、UInt32 ビットを送信します。チェックされていない変換は、符号なしの合計を復元します。少量の場合は int に、多量の場合は double に変わります。最上位ビットによって残高がマイナスにならなくなりました。変換はローカルで行われ、パッケージはありません。
- 呼び出しごとに、ローカル データが新たに読み取られます。変数にはスナップショットが保存されます。個々の読み取りは異なるサーバー更新を受信する場合があります。ゼロ以外の結果は接続をテストしません。ゼロには値を指定することも、データを指定しないこともできます。

<a name="entry-api-uo-gold-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-gold-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.Gold();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gold-1受け取った金額を引き出す---直接スクリプト"></a>
#### 1。受け取った金額を引き出す - 直接スクリプト

**引数と実行の流れ：**

- amount には 1 つの結果が格納されます。 Convert.ToString は雑誌用にフォーマットします。金は求めたり、持ち運んだり、消費したりするものではありません。

```csharp
var amount = UO.Gold();
UO.Print("Status gold: " + Convert.ToString(amount));
```

<a name="entry-api-uo-gold-2フル機能canafford高額価格---スクリプト機能"></a>
#### 2。フル機能CanAfford、高額価格 - スクリプト機能

**引数と実行の流れ：**

- Price=3000000000.0 は価格の一例であり、上限ではありません。 CanAfford(価格) はマイナスの価格またはプレイヤーを拒否し、金額を 1 回読み取り、金額 >= 価格の場合は bool: true または false を返します。金額自体はboolではありません。この関数は以下で完全に定義されています。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var price = 3000000000.0;
    if (Truth(Truth(CanAfford(price)) == true))
    {
        UO.Print("Local balance is sufficient");
    }
    else
    {
        UO.Print("Local check failed");
    }

    return null;
}

dynamic CanAfford(dynamic price)
{
    if (Truth(price < 0) || Truth(UO.Self() == 0))
    {
        return false;
    }

    var amount = UO.Gold();
    return amount >= price;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gold-3バランスの変化を観察する---スクリプトクラス"></a>
#### 3。バランスの変化を観察する - スクリプトクラス

**引数と実行の流れ：**

- 前/後は UO.Wait(500) ミリ秒を区切ります。残高が減少すると、Difference=after-before がマイナスになることがあります。これは、固定の符号なしカウンター オーバーフローではありません。暫定的なアップデートやキャラクターの変更が見逃される可能性があります。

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
        var before = UO.Gold();
        await Delay(500);
        var after = UO.Gold();
        var difference = after - before;
        UO.Print("Balance change: " + Convert.ToString(difference));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gold-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-gold-uogold--uogold"></a>
#### `UO.Gold()` — `UO.Gold()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-0#helper-054b00a5265161b6).
- [`InjectionScript.Runtime.InjectionApiUO.ReadGoldValue`](JA-Runtime-Helpers-A#helper-a0aed13176f44d44): `ReadGoldValue()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "gold": return ReadGoldValue();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-grab"></a>

[Українська](UO-Commands-18#entry-api-uo-grab) · [Русский](RU-UO-Commands-18#entry-api-uo-grab) · [English](EN-UO-Commands-14#entry-api-uo-grab) · [Deutsch](DE-UO-Commands-15#entry-api-uo-grab) · [Français](FR-UO-Commands-16#entry-api-uo-grab) · [Italiano](IT-UO-Commands-15#entry-api-uo-grab) · [Español](ES-UO-Commands-15#entry-api-uo-grab) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-grab) · [日本語](JA-UO-Commands-16#entry-api-uo-grab) · [한국어](KO-UO-Commands-16#entry-api-uo-grab)

<a name="entry-api-uo-grab-uograb"></a>
## UO.Grab

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-grab-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.Grab();
int UO.Grab(object? id);
int UO.Grab(object? amount, object? id);
int UO.Grab(object? amount, object? item, object? container);
int UO.Grab(object? amount, object? item, object? container, object? timeout);
```

アイテムを指定/受信コンテナに転送するか、アイテム選択を開きます。

<a name="entry-api-uo-grab-引数"></a>
### 引数

- `id` — アイテムのシリアル/エイリアス。引数がない場合、対話型の選択が始まります。 1 つの引数を使用すると、正確に 1 この項目の単位が取得されます。
- `item` — アイテムのシリアル/エイリアス。引数がない場合、対話型の選択が始まります。 1 つの引数を使用すると、正確に 1 この項目の単位が取得されます。
- `id / item` — アイテムのシリアル/エイリアス。引数がない場合、対話型の選択が始まります。 1 つの引数を使用すると、正確に 1 この項目の単位が取得されます。
- `amount` - フォーム内 2..4 - 最初の引数として数量、次に品目。 0 は、ルール MoveItem に従ったスタック全体を意味します。 Grab(item) フォームで順序を変更しないでください。
- `container` - フォーム 3/4 のみ: 明示的な割り当て。それがない場合 - 状態。ReceivingContainer、>0、それ以外の場合はbackpack。目的地の行 self/my/backpack はバックパックを意味します。 ground - 地面。
- `timeout` - 4 form only, milliseconds. CompactMoveItem に送信され、確認を待っています。座標 ground は self、コンテナ - 0xFFFF/0xFFFF/0 から取得されます。

<a name="entry-api-uo-grab-戻り値"></a>
### 戻り値

数値フラグ int: 1 — インタラクティブな選択が受け入れられたか、選択されたフォームに従って転送が受け入れ/確認されました。 0 - 失敗/適切なアイテムがありません。引数のない結果は、項目がすでに転送されたことを意味するものではありません。

<a name="entry-api-uo-grab-動作"></a>
### 動作

- CompactGrab は、歴史的な形式 Grab(アイテム)=1 ユニットを保持します。タイムアウトのないフォームは、確認待機を強制せずに CompactMoveItem を使用します。タイムアウトのあるフォームでは、UO.Wait=true が指定されます。
- シリアル 0 はすぐに 0 を与えます。未解決/不適切なオブジェクトは、MoveItem によってさらにチェックされます。サーバー ルール、スタック量、および現在のコンテナーが結果に影響します。 3 つまたは 4 つの引数はドロップ座標ではありません。
- amount<=0 はスタック全体を要求します。タイムアウトのあるフォームでは、負の一時停止は 0 になりますが、少なくとも 1 つのローカル チェックが実行されます。チェック UO.Wait(10) の間。部分的な転送は初期数量の減少によって確認され、完全な転送は割り当ておよびground X/Y/Z によって確認されます。これは世界の状況を観察したものであり、ID リクエストからの新しいプロトコル応答ではありません。すでに適切な状態であれば、すぐに 1 を与えることができます。リクエストがすでに送信されている場合でも、タイムアウトにより 0 が返されます。

<a name="entry-api-uo-grab-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-grab-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.Grab();
UO.Print("Grab: " + Convert.ToString(result));
```

<a name="entry-api-uo-grab-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- アイテムを指定/受信コンテナに転送するか、アイテム選択を開きます。

```csharp
var accepted = UO.Grab();
UO.Print(accepted);
```

<a name="entry-api-uo-grab-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- CompactGrab は、歴史的な形式 Grab(アイテム)=1 ユニットを保持します。タイムアウトのないフォームは、確認待機を強制せずに CompactMoveItem を使用します。タイムアウトのあるフォームでは、UO.Wait=true が指定されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lastobject")))
    {
        UO.Print(UO.Grab("lastobject"));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-grab-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- シリアル 0 はすぐに 0 を与えます。未解決/不適切なオブジェクトは、MoveItem によってさらにチェックされます。サーバー ルール、スタック量、および現在のコンテナーが結果に影響します。 3 つまたは 4 つの引数はドロップ座標ではありません。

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
        if (Truth(UO.Exists("lastobject")))
        {
            UO.Print(UO.Grab(0, "lastobject", "backpack", 2000));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-grab-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-grab-uograb--uograb"></a>
#### `UO.Grab()` — `UO.Grab()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](JA-Runtime-Helpers-1#helper-1f5633265a73bcf9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveGrabTarget`](JA-Runtime-Helpers-9#helper-94efdc1846dbdcf6): `bridge.RequestInteractiveGrabTarget()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Grab() => bridge.RequestInteractiveGrabTarget();
```

<a name="entry-api-uo-grab-uograbid--uograbany"></a>
#### `UO.Grab(id)` — `UO.Grab(Any)`

**引数:** `id` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](JA-Runtime-Helpers-7#helper-788f5e1f7de35554).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](JA-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { id })`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Grab(InjectionValue id) => CompactGrab(new[] { id });
```

<a name="entry-api-uo-grab-uograbamount-id--uograbanyany"></a>
#### `UO.Grab(amount, id)` — `UO.Grab(Any,Any)`

**引数:** `amount` (Any/Integer/String), `id` (Any/Integer/String)

**結果:** `int` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-1#helper-122342286e4d804c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](JA-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(arguments)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "grab": return new InjectionValue(CompactGrab(arguments));
```

<a name="entry-api-uo-grab-uograbamount-id--uograbintegerinteger"></a>
#### `UO.Grab(amount, id)` — `UO.Grab(Integer,Integer)`

**引数:** `amount` (Any/Integer/String), `id` (Any/Integer/String)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](JA-Runtime-Helpers-9#helper-9de25da214ad407a).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](JA-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) })`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Grab(int amount, int id) => CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) });
```

<a name="entry-api-uo-grab-uograbamount-id--uograbintegerstring"></a>
#### `UO.Grab(amount, id)` — `UO.Grab(Integer,String)`

**引数:** `amount` (Any/Integer/String), `id` (Any/Integer/String)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](JA-Runtime-Helpers-2#helper-2a5f4d88b41ec552).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](JA-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) })`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Grab(int amount, string id) => CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) });
```

<a name="entry-api-uo-grab-uograbamount-id--uograbstringstring"></a>
#### `UO.Grab(amount, id)` — `UO.Grab(String,String)`

**引数:** `amount` (Any/Integer/String), `id` (Any/Integer/String)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](JA-Runtime-Helpers-C#helper-cb7addcb2c79b773).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](JA-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) })`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Grab(string amount, string id) => CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) });
```

<a name="entry-api-uo-grab-uograbamount-item-container--uograbanyanyany"></a>
#### `UO.Grab(amount, item, container)` — `UO.Grab(Any,Any,Any)`

**引数:** `amount` (Any), `item` (Any), `container` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Grab]`](JA-Runtime-Helpers-A#helper-aecfe80af7fdacd9).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](JA-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactGrab(values))
```

<a name="entry-api-uo-grab-uograbamount-item-container-timeout--uograbanyanyanyany"></a>
#### `UO.Grab(amount, item, container, timeout)` — `UO.Grab(Any,Any,Any,Any)`

**引数:** `amount` (Any), `item` (Any), `container` (Any), `timeout` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Grab]`](JA-Runtime-Helpers-A#helper-aecfe80af7fdacd9).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](JA-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactGrab(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ground"></a>

[Українська](UO-Commands-18#entry-api-uo-ground) · [Русский](RU-UO-Commands-18#entry-api-uo-ground) · [English](EN-UO-Commands-14#entry-api-uo-ground) · [Deutsch](DE-UO-Commands-15#entry-api-uo-ground) · [Français](FR-UO-Commands-16#entry-api-uo-ground) · [Italiano](IT-UO-Commands-15#entry-api-uo-ground) · [Español](ES-UO-Commands-15#entry-api-uo-ground) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-ground) · [日本語](JA-UO-Commands-16#entry-api-uo-ground) · [한국어](KO-UO-Commands-16#entry-api-uo-ground)

<a name="entry-api-uo-ground-uoground"></a>
## UO.Ground

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-ground-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.Ground();
```

検索コンテナパラメータまたは転送先の特別なランド指定子を返します。

<a name="entry-api-uo-ground-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-ground-戻り値"></a>
### 戻り値

int、常に 0。このゼロは有効な地上指定子であり、false、検索エラー、ID 項目、graphic、地図番号または座標ではありません。成功の兆候として Ground() をチェックしないでください。この値が渡された検索または転送の結果を確認してください。

<a name="entry-api-uo-ground-動作"></a>
### 動作

- パラメータはありません。 Ground() 呼び出し自体は、何も検索せず、何も移動せず、ターゲットを開いたり、パケットを送信したり、前の検索の結果を変更したりしません。ゲームに入る前には、0 も返されます。
- FindType、FindList、Count、FindTypeEx、FindTypesArrayEx、CountEx、MoveItem コマンドをコンテナ/宛先の位置に送信します。検索では、読み込まれたワールド オブジェクトが表示されますが、離れたセルは読み込まれません。地面への転送用 X/Y/Z - コンテナ ウィンドウのピクセルではなく、世界座標。
- FindType(type, color) は引き続きインベントリに表示されます。2 番目のパラメータは color です。土地の場合は、FindType(type、カラー、UO.Ground())と記入します。古いコンパクト FindType/MoveItem では、数字 -1 は在庫を示します。互換性のある FindTypeEx/FindTypesArrayEx/CountEx - 1 もアースとして使用できます。 UO.Ground() または明示的な名前 ground を使用し、チェックせずに異なるコマンド間で数値指定を転送しないでください。
- コマンドと上記の例の間の表記の違いは、このクライアントについて説明しています。

<a name="entry-api-uo-ground-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-ground-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.Ground();
UO.Print("Ground: " + Convert.ToString(result));
```

<a name="entry-api-uo-ground-1土地記号の読み取り---直接スクリプト"></a>
#### 1。土地記号の読み取り - 直接スクリプト

**引数と実行の流れ：**

- 宛先は int 0 を受信し、Print はこの番号を出力します。呼び出し自体は何も破棄しません。

```csharp
var destination = UO.Ground();
UO.Print(Convert.ToString(destination));
```

<a name="entry-api-uo-ground-2地面にある金の山を見つける---スクリプト関数"></a>
#### 2。地面にある金の山を見つける - スクリプト関数

**引数と実行の流れ：**

- 0x0EED - ゴールドのグラフィック。 2 番目の -1 は、任意の hue を意味します。 Ground() はワールド内の検索を設定し、false はコンテナーの再帰を無効にします。結果がない場合、FindTypeEx は 1 つの serial または 0 を返します。 != 0 は、この serial をチェックします。現在の FindDistance/FindVertical とリスト Ignore が使用されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.FindTypeEx(0x0EED, -1, UO.Ground(), false);
    if (Truth(id != 0))
    {
        UO.Print(Hex(id));
    }
    else
    {
        UO.Print("0");
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ground-3地球上の-2-つのグラフを見つけるための完全な関数---スクリプト-クラス"></a>
#### 3。地球上の 2 つのグラフを見つけるための完全な関数 - スクリプト クラス

**引数と実行の流れ：**

- FindGroundTypes(firstType, secondType, 半径, 高さ) は、半径=5、高さ=10で金0x0EEDと黒真珠0x0F7Aを検索します。変数 type[1] を宣言すると 2 つのセルが作成されます。カラー[0]とコンテナ[0] - 各1つ。スタック全体が 1 つの結果としてカウントされます。タイプ/色は代替であり、交差するコンテナは ID と重複しません。この関数は保存された配列 serial を返します。最後に両方の制限を復元します。メイン出力はIDごとに出力されます。機能コードは完全に記載されています。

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
        var ids = FindGroundTypes(0x0EED, 0x0F7A, 5, 10);
        foreach (var id in ids)
        {
            UO.Print(Hex(id));
        }

        return null;
    }

    dynamic FindGroundTypes(dynamic firstType, dynamic secondType, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = firstType;
        types[1] = secondType;
        dynamic[] colors = new dynamic[checked((int)(0) + 1)];
        colors[0] = -1;
        dynamic[] containers = new dynamic[checked((int)(0) + 1)];
        containers[0] = UO.Ground();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypesArrayEx(types, colors, containers, false);
            return UO.GetFoundItems();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
}
```

<a name="entry-api-uo-ground-4既知のアイテムをキャラクターのセルに移動---直接スクリプト"></a>
#### 4。既知のアイテムをキャラクターのセルに移動 - 直接スクリプト

**引数と実行の流れ：**

- 0x40001001 を入手可能なアイテムの serial に置き換えます。 IsObjectExists はまずロードされたオブジェクトをチェックします。 MoveItem(アイテム、金額、目的地、X、Y、Z): 金額=0 - スタック全体、Ground() - 土地、GetX/GetY/GetZ - キャラクターのワールドセル。クライアントが転送リクエストを受け入れた場合、結果は 1、それ以外の場合は 0 です。これは Ground() ではなく MoveItem の結果であり、サーバーからの配信確認ではありません。

```csharp
var item = 0x40001001;
if (Truth(UO.IsObjectExists(item)))
{
    var result = UO.MoveItem(item, 0, UO.Ground(), UO.GetX("self"), UO.GetY("self"), UO.GetZ("self"));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ground-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-ground-uoground--uoground"></a>
#### `UO.Ground()` — `UO.Ground()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-1#helper-1da3669ea6f4da62).

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "ground": return new InjectionValue(0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gumpautocheckbox"></a>

[Українська](UO-Commands-18#entry-api-uo-gumpautocheckbox) · [Русский](RU-UO-Commands-18#entry-api-uo-gumpautocheckbox) · [English](EN-UO-Commands-14#entry-api-uo-gumpautocheckbox) · [Deutsch](DE-UO-Commands-15#entry-api-uo-gumpautocheckbox) · [Français](FR-UO-Commands-16#entry-api-uo-gumpautocheckbox) · [Italiano](IT-UO-Commands-15#entry-api-uo-gumpautocheckbox) · [Español](ES-UO-Commands-15#entry-api-uo-gumpautocheckbox) · [繁體中文](ZH-TW-UO-Commands-14#entry-api-uo-gumpautocheckbox) · [日本語](JA-UO-Commands-16#entry-api-uo-gumpautocheckbox) · [한국어](KO-UO-Commands-16#entry-api-uo-gumpautocheckbox)

<a name="entry-api-uo-gumpautocheckbox-uogumpautocheckbox"></a>
## UO.GumpAutoCheckBox

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-gumpautocheckbox-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.GumpAutoCheckBox(object? checkBoxID, object? value);
```

最初の適切なサーバーガンプで要素の値を 1 回設定します。要素がまだ存在しない場合は、待ち時間が節約されます。

<a name="entry-api-uo-gumpautocheckbox-引数"></a>
### 引数

- `checkBoxID` - int - 対応するタイプの要素の正確な ID。これはインデックスでも、GumpID でも、serial ウィンドウでもありません。 0 は、最初の要素を置換しない、通常の ID です。
- `value` - int - 1 有効、0 無効。ゼロ以外の数値には次のものも含まれます。 0/1 が推奨されます。ラジオ ボタンを選択すると、そのグループの隣接するラジオ ボタンの選択が解除されます。

<a name="entry-api-uo-gumpautocheckbox-戻り値"></a>
### 戻り値

void - 何も返しません。成功も、新しい値も、サーバーの確認も返しません。

<a name="entry-api-uo-gumpautocheckbox-動作"></a>
### 動作

- 最初に現在のインターフェイス順序で既存のウィンドウをチェックし、次に新規または更新されたサーバー レイアウトをチェックします。タイプと ID が最初に一致したときに 1 回発火します。特定のウィンドウの場合は、インデックスを指定して NumGump* を使用します。
- すべての保留中のフィールドは、自動ボタン応答の前に適用されます。 1 つのスクリプト内の同じタイプの繰り返しと ID は、まだ実行されていない値を置き換えます。制限 — 1024 保留中のクライアント フィールド。それを超えるとスクリプト エラーが発生します。
- プロシージャが正常に完了すると、待ち時間が短縮されます。所有者またはその名前を含む Terminate をキャンセルすると、待機が解消されます。 TerminateAllは、手続き完了後に残ったものも含めて全て削除します。世界を変えるとキューがクリアされます。期待値はプロファイルに保存されません。

<a name="entry-api-uo-gumpautocheckbox-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-gumpautocheckbox-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.GumpAutoCheckBox");
UO.GumpAutoCheckBox(33, 1);
```

<a name="entry-api-uo-gumpautocheckbox-1即時入力---直接スクリプト"></a>
#### 1。即時入力 - 直接スクリプト

**引数と実行の流れ：**

- 最初のパラメータ 33 は、目的の要素の例 ID です。 InfoGump の実際の ID に置き換えます。 2 番目は設定する値です。要素がない場合、アクションは保留されたままになります。

```csharp
UO.GumpAutoCheckBox(33, 1);
```

<a name="entry-api-uo-gumpautocheckbox-2-fill-before-open---script-function"></a>
#### 2。 Fill Before Open - Script Function

**引数と実行の流れ：**

- 33 は要素の ID 、100 は確認 ButtonID の例、0x40001234 はフォームを開くオブジェクトの serial です。 3 つの値をすべて独自の値に置き換えます。ウィンドウが後で到着した場合でも、フィールドは回答前に入力されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GumpAutoCheckBox(33, 1);
    UO.WaitGump(100);
    UO.UseObject("0x40001234");
    return null;
}
```

<a name="entry-api-uo-gumpautocheckbox-3保留中の値の置換---スクリプト-クラス"></a>
#### 3。保留中の値の置換 - スクリプト クラス

**引数と実行の流れ：**

- どちらの呼び出しも ID 33 を使用します。要素がまだ出現していない場合は、最後の値が適用されます。ウィンドウがすでに開いている場合は、両方の変更が順番に即座に実行されます。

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
        UO.GumpAutoCheckBox(33, 1);
        UO.GumpAutoCheckBox(33, 0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gumpautocheckbox-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-gumpautocheckbox-uogumpautocheckboxcheckboxid-value--uogumpautocheckboxanyany"></a>
#### `UO.GumpAutoCheckBox(checkBoxID, value)` — `UO.GumpAutoCheckBox(Any,Any)`

**引数:** `checkBoxID` (Any), `value` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-2#helper-28cfda0722e95f0b).
- [`InjectionScript.Runtime.InjectionApiUO.QueueGumpControl`](JA-Runtime-Helpers-D#helper-dd5498a9e1de6347): `QueueGumpControl("checkbox", Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "gumpautocheckbox": QueueGumpControl("checkbox", Arg(0), Text(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


