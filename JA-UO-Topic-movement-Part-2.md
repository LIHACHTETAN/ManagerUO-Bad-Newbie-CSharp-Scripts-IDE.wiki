[Українська](UO-Topic-movement-Part-2) · [Русский](RU-UO-Topic-movement-Part-2) · [English](EN-UO-Topic-movement-Part-2) · [Deutsch](DE-UO-Topic-movement-Part-2) · [Français](FR-UO-Topic-movement-Part-2) · [Italiano](IT-UO-Topic-movement-Part-2) · [Español](ES-UO-Topic-movement-Part-2) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2) · [日本語](JA-UO-Topic-movement-Part-2) · [한국어](KO-UO-Topic-movement-Part-2)

# 動き — 2

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## リファレンスの各部

[1](JA-UO-Topic-movement) · [2](JA-UO-Topic-movement-Part-2)

## コマンドの完全なリファレンス

---

<a name="uo-setrunmounttimer"></a>
## UO.SetRunMountTimer

[Українська](UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [English](EN-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uo-setrunmounttimer)

<a name="uo-setrunmounttimer-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.SetRunMountTimer(object? arg0);
```

馬に乗って走るときのステップ間隔を設定します。意図的に速度を落としたり、標準速度に戻したりする場合に使用します。このコマンドでは、標準テンポを超えて動きを速くすることはできません。

<a name="uo-setrunmounttimer-引数"></a>
### 引数

- `Value` — 必要な整数のミリ秒。範囲 100..2000; 0 や負の値を含む小さな値は 100 まで増加し、大きな値は 2000 まで減少します。

<a name="uo-setrunmounttimer-戻り値"></a>
### 戻り値

void - 値がありません。別回線でお電話ください。適用された間隔を読み取るには、UO.GetRunMountTimer() を使用します。これはサーバーによるステップの確認ではありません。

<a name="uo-setrunmounttimer-動作"></a>
### 動作

- 設定はライディングモードに適用されます。標準および最小許容値は 100 ミリ秒です。上限は 2000 ミリ秒です。他の 3 つのモードには個別の設定があります。
- これはキャラクターのローカル移動間隔であり、ping、FPS、経路探索タイムアウト、または測定されたサーバー ステップ継続時間ではありません。数値を大きくすると動きが遅くなります。標準間隔より短くしても、パケットの送信速度は向上しません。
- チーム自体は移動を開始せず、マウントに乗り、歩行/走行モードを変更しません。モードは運転中に選択されます。サーバーによって指定された速度モードとフライトは、クライアントによっても考慮されます。
- この設定は、このクライアントの移動に一般的なものです。手動制御、マップ ルート、その他のスクリプトで使用できます。一時的に変更し、前の値を保持し、操作後に復元します。複数の手順から 1 つのモードを同時に変更しないでください。
- ターンや逸脱ステップは通常の動きとは異なります。サーバーの確認や通信の遅延、障害などにより実際の時間が長くなる可能性があります。クライアントは、欠落したフレームを補うために一連の高速化されたステップを送信しません。
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。

<a name="uo-setrunmounttimer-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-setrunmounttimer-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.SetRunMountTimer");
UO.SetRunMountTimer(100);
```

<a name="uo-setrunmounttimer-1標準テンポに戻す---直接スクリプト"></a>
#### 1。標準テンポに戻す - 直接スクリプト

**引数と実行の流れ：**

- 値=100 — ミリ秒。この呼び出しはその後の移動を設定しますが、ルートは開始されません。

```csharp
UO.SetRunMountTimer(100);
```

<a name="uo-setrunmounttimer-2-1-つのモーション-リクエストを一時的に遅くする---スクリプト機能"></a>
#### 2。 1 つのモーション リクエストを一時的に遅くする - スクリプト機能

**引数と実行の流れ：**

- 値=200 は、標準間隔に 100 ミリ秒を追加します。この変更は騎馬走行にのみ適用されます。たとえば、自由な方向を選択します。
- UO.Step は Direction=2 および Running=true を取得します。コード 7 は方向転換のみを意味します。他のコードはtrue/falseではありません。 `finally` は、通常のシャットダウンまたはエラー処理時に以前の設定を復元します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.GetRunMountTimer();
    try
    {
        UO.SetRunMountTimer(200);
        var stepResult = UO.Step(2, true);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetRunMountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setrunmounttimer-3値が低すぎる場合の保護をチェックする---スクリプト-クラス"></a>
#### 3。値が低すぎる場合の保護をチェックする - スクリプト クラス

**引数と実行の流れ：**

- 適用後の値=1は100と等しくなります。この例では文字は移動せず、元の間隔に戻します。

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
        var previous = UO.GetRunMountTimer();
        try
        {
            UO.SetRunMountTimer(1);
            var applied = UO.GetRunMountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetRunMountTimer(previous);
        }

        return null;
    }
}
```

---

<a name="uo-setrununmounttimer"></a>
## UO.SetRunUnmountTimer

[Українська](UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [English](EN-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uo-setrununmounttimer)

<a name="uo-setrununmounttimer-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.SetRunUnmountTimer(object? arg0);
```

歩く歩幅の間隔を設定します。意図的に速度を落としたり、標準速度に戻したりする場合に使用します。このコマンドでは、標準テンポを超えて動きを速くすることはできません。

<a name="uo-setrununmounttimer-引数"></a>
### 引数

- `Value` — 必要な整数のミリ秒。範囲 200..2000; 0 や負の値を含む小さな値は 200 まで増加し、大きな値は 2000 まで減少します。

<a name="uo-setrununmounttimer-戻り値"></a>
### 戻り値

void - 値がありません。別回線でお電話ください。適用された間隔を読み取るには、UO.GetRunUnmountTimer() を使用します。これはサーバーによるステップの確認ではありません。

<a name="uo-setrununmounttimer-動作"></a>
### 動作

- この設定は歩行モードに適用されます。標準および最小許容値は 200 ミリ秒です。上限は 2000 ミリ秒です。他の 3 つのモードには個別の設定があります。
- これはキャラクターのローカル移動間隔であり、ping、FPS、経路探索タイムアウト、または測定されたサーバー ステップ継続時間ではありません。数値を大きくすると動きが遅くなります。標準間隔より短くしても、パケットの送信速度は向上しません。
- チーム自体は移動を開始せず、マウントに乗り、歩行/走行モードを変更しません。モードは運転中に選択されます。サーバーによって指定された速度モードとフライトは、クライアントによっても考慮されます。
- この設定は、このクライアントの移動に一般的なものです。手動制御、マップ ルート、その他のスクリプトで使用できます。一時的に変更し、前の値を保持し、操作後に復元します。複数の手順から 1 つのモードを同時に変更しないでください。
- ターンや逸脱ステップは通常の動きとは異なります。サーバーの確認や通信の遅延、障害などにより実際の時間が長くなる可能性があります。クライアントは、欠落したフレームを補うために一連の高速化されたステップを送信しません。
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。

<a name="uo-setrununmounttimer-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-setrununmounttimer-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.SetRunUnmountTimer");
UO.SetRunUnmountTimer(200);
```

<a name="uo-setrununmounttimer-1標準テンポに戻す---直接スクリプト"></a>
#### 1。標準テンポに戻す - 直接スクリプト

**引数と実行の流れ：**

- 値=200 — ミリ秒。この呼び出しはその後の移動を設定しますが、ルートは開始されません。

```csharp
UO.SetRunUnmountTimer(200);
```

<a name="uo-setrununmounttimer-2-1-つのモーション-リクエストを一時的に遅くする---スクリプト機能"></a>
#### 2。 1 つのモーション リクエストを一時的に遅くする - スクリプト機能

**引数と実行の流れ：**

- 値=300 は、標準間隔に 100 ミリ秒を追加します。この変更は徒歩でのランニングにのみ適用されます。たとえば、自由な方向を選択します。
- UO.Step は Direction=2 および Running=true を取得します。コード 7 は方向転換のみを意味します。他のコードはtrue/falseではありません。 `finally` は、通常のシャットダウンまたはエラー処理時に以前の設定を復元します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.GetRunUnMountTimer();
    try
    {
        UO.SetRunUnmountTimer(300);
        var stepResult = UO.Step(2, true);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetRunUnmountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setrununmounttimer-3値が低すぎる場合の保護をチェックする---スクリプト-クラス"></a>
#### 3。値が低すぎる場合の保護をチェックする - スクリプト クラス

**引数と実行の流れ：**

- 適用後の値=1は200と等しくなります。この例では文字は移動せず、元の間隔に戻します。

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
        var previous = UO.GetRunUnMountTimer();
        try
        {
            UO.SetRunUnmountTimer(1);
            var applied = UO.GetRunUnMountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetRunUnmountTimer(previous);
        }

        return null;
    }
}
```

---

<a name="uo-setwalkmounttimer"></a>
## UO.SetWalkMountTimer

[Українська](UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [English](EN-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uo-setwalkmounttimer)

<a name="uo-setwalkmounttimer-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.SetWalkMountTimer(object? arg0);
```

馬上で歩くときの歩幅を設定します。意図的に速度を落としたり、標準速度に戻したりする場合に使用します。このコマンドでは、標準テンポを超えて動きを速くすることはできません。

<a name="uo-setwalkmounttimer-引数"></a>
### 引数

- `Value` — 必要な整数のミリ秒。範囲 200..2000; 0 や負の値を含む小さな値は 200 まで増加し、大きな値は 2000 まで減少します。

<a name="uo-setwalkmounttimer-戻り値"></a>
### 戻り値

void - 値がありません。別回線でお電話ください。適用された間隔を読み取るには、UO.GetWalkMountTimer() を使用します。これはサーバーによるステップの確認ではありません。

<a name="uo-setwalkmounttimer-動作"></a>
### 動作

- 設定はライディングモードに適用されます。標準および最小許容値は 200 ミリ秒です。上限は 2000 ミリ秒です。他の 3 つのモードには個別の設定があります。
- これはキャラクターのローカル移動間隔であり、ping、FPS、経路探索タイムアウト、または測定されたサーバー ステップ継続時間ではありません。数値を大きくすると動きが遅くなります。標準間隔より短くしても、パケットの送信速度は向上しません。
- チーム自体は移動を開始せず、マウントに乗り、歩行/走行モードを変更しません。モードは運転中に選択されます。サーバーによって指定された速度モードとフライトは、クライアントによっても考慮されます。
- この設定は、このクライアントの移動に一般的なものです。手動制御、マップ ルート、その他のスクリプトで使用できます。一時的に変更し、前の値を保持し、操作後に復元します。複数の手順から 1 つのモードを同時に変更しないでください。
- ターンや逸脱ステップは通常の動きとは異なります。サーバーの確認や通信の遅延、障害などにより実際の時間が長くなる可能性があります。クライアントは、欠落したフレームを補うために一連の高速化されたステップを送信しません。
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。

<a name="uo-setwalkmounttimer-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-setwalkmounttimer-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.SetWalkMountTimer");
UO.SetWalkMountTimer(200);
```

<a name="uo-setwalkmounttimer-1標準テンポに戻す---直接スクリプト"></a>
#### 1。標準テンポに戻す - 直接スクリプト

**引数と実行の流れ：**

- 値=200 — ミリ秒。この呼び出しはその後の移動を設定しますが、ルートは開始されません。

```csharp
UO.SetWalkMountTimer(200);
```

<a name="uo-setwalkmounttimer-2-1-つのモーション-リクエストを一時的に遅くする---スクリプト機能"></a>
#### 2。 1 つのモーション リクエストを一時的に遅くする - スクリプト機能

**引数と実行の流れ：**

- 値=300 は、標準間隔に 100 ミリ秒を追加します。この変更は乗馬にのみ適用されます。たとえば、自由な方向を選択します。
- UO.Step は Direction=2 および Running=false を取得します。コード 7 は方向転換のみを意味します。他のコードはtrue/falseではありません。 `finally` は、通常のシャットダウンまたはエラー処理時に以前の設定を復元します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.GetWalkMountTimer();
    try
    {
        UO.SetWalkMountTimer(300);
        var stepResult = UO.Step(2, false);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetWalkMountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setwalkmounttimer-3値が低すぎる場合の保護をチェックする---スクリプト-クラス"></a>
#### 3。値が低すぎる場合の保護をチェックする - スクリプト クラス

**引数と実行の流れ：**

- 適用後の値=1は200と等しくなります。この例では文字は移動せず、元の間隔に戻します。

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
        var previous = UO.GetWalkMountTimer();
        try
        {
            UO.SetWalkMountTimer(1);
            var applied = UO.GetWalkMountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetWalkMountTimer(previous);
        }

        return null;
    }
}
```

---

<a name="uo-setwalkunmounttimer"></a>
## UO.SetWalkUnmountTimer

[Українська](UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [English](EN-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uo-setwalkunmounttimer)

<a name="uo-setwalkunmounttimer-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.SetWalkUnmountTimer(object? arg0);
```

歩行ステップ間隔を設定します。意図的に速度を落としたり、標準速度に戻したりする場合に使用します。このコマンドでは、標準テンポを超えて動きを速くすることはできません。

<a name="uo-setwalkunmounttimer-引数"></a>
### 引数

- `Value` — 必要な整数のミリ秒。範囲 400..2000; 0 や負の値を含む小さな値は 400 まで増加し、大きな値は 2000 まで減少します。

<a name="uo-setwalkunmounttimer-戻り値"></a>
### 戻り値

void - 値がありません。別回線でお電話ください。適用された間隔を読み取るには、UO.GetWalkUnmountTimer() を使用します。これはサーバーによるステップの確認ではありません。

<a name="uo-setwalkunmounttimer-動作"></a>
### 動作

- この設定は歩行モードに適用されます。標準および最小許容値は 400 ミリ秒です。上限は 2000 ミリ秒です。他の 3 つのモードには個別の設定があります。
- これはキャラクターのローカル移動間隔であり、ping、FPS、経路探索タイムアウト、または測定されたサーバー ステップ継続時間ではありません。数値を大きくすると動きが遅くなります。標準間隔より短くしても、パケットの送信速度は向上しません。
- チーム自体は移動を開始せず、マウントに乗り、歩行/走行モードを変更しません。モードは運転中に選択されます。サーバーによって指定された速度モードとフライトは、クライアントによっても考慮されます。
- この設定は、このクライアントの移動に一般的なものです。手動制御、マップ ルート、その他のスクリプトで使用できます。一時的に変更し、前の値を保持し、操作後に復元します。複数の手順から 1 つのモードを同時に変更しないでください。
- ターンや逸脱ステップは通常の動きとは異なります。サーバーの確認や通信の遅延、障害などにより実際の時間が長くなる可能性があります。クライアントは、欠落したフレームを補うために一連の高速化されたステップを送信しません。
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。

<a name="uo-setwalkunmounttimer-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-setwalkunmounttimer-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.SetWalkUnmountTimer");
UO.SetWalkUnmountTimer(400);
```

<a name="uo-setwalkunmounttimer-1標準テンポに戻す---直接スクリプト"></a>
#### 1。標準テンポに戻す - 直接スクリプト

**引数と実行の流れ：**

- 値=400 — ミリ秒。この呼び出しはその後の移動を設定しますが、ルートは開始されません。

```csharp
UO.SetWalkUnmountTimer(400);
```

<a name="uo-setwalkunmounttimer-2-1-つのモーション-リクエストを一時的に遅くする---スクリプト機能"></a>
#### 2。 1 つのモーション リクエストを一時的に遅くする - スクリプト機能

**引数と実行の流れ：**

- 値=500 は、標準間隔に 100 ミリ秒を追加します。この変更は歩行にのみ適用されます。たとえば、自由な方向を選択します。
- UO.Step は Direction=2 および Running=false を取得します。コード 7 は方向転換のみを意味します。他のコードはtrue/falseではありません。 `finally` は、通常のシャットダウンまたはエラー処理時に以前の設定を復元します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.GetWalkUnmountTimer();
    try
    {
        UO.SetWalkUnmountTimer(500);
        var stepResult = UO.Step(2, false);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetWalkUnmountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setwalkunmounttimer-3値が低すぎる場合の保護をチェックする---スクリプト-クラス"></a>
#### 3。値が低すぎる場合の保護をチェックする - スクリプト クラス

**引数と実行の流れ：**

- 適用後の値=1は400と等しくなります。この例では文字は移動せず、元の間隔に戻します。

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
        var previous = UO.GetWalkUnmountTimer();
        try
        {
            UO.SetWalkUnmountTimer(1);
            var applied = UO.GetWalkUnmountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetWalkUnmountTimer(previous);
        }

        return null;
    }
}
```

---

<a name="uo-step"></a>
## UO.Step

[Українська](UO-Topic-movement-Part-2#uo-step) · [Русский](RU-UO-Topic-movement-Part-2#uo-step) · [English](EN-UO-Topic-movement-Part-2#uo-step) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-step) · [Français](FR-UO-Topic-movement-Part-2#uo-step) · [Italiano](IT-UO-Topic-movement-Part-2#uo-step) · [Español](ES-UO-Topic-movement-Part-2#uo-step) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-step) · [日本語](JA-UO-Topic-movement-Part-2#uo-step) · [한국어](KO-UO-Topic-movement-Part-2#uo-step)

<a name="uo-step-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.Step(object? arg0, object? arg1);
```

単一のステップ/ローテーションを要求し、ステップが送信された場合はサーバーの確認を待ちます。

<a name="uo-step-引数"></a>
### 引数

- `Direction` — 方向 0=N、1=NE、2=E、3=SE、4=S、5=SW、 6=W、7=NW。この実装では、ビット単位の &7; が適用されます。わかりやすくするために、0..7 を使用してください。
- `Running` - true/1 - リクエストの実行、false/0 - ステップ。サーバー動作の遅延は継続します。速度倍率ではありません。

<a name="uo-step-戻り値"></a>
### 戻り値

int: 7 — ステップが確認されるか、ターンのみが実行されます。 5 — サーバーがステップを拒否しました。 4 — 確認がタイムアウトしました (最大 10000 ミリ秒)。 3 — クライアントによってステップがブロックされました。 2 — キューがいっぱいです。 0 - 一般的な障害、シャットダウン、または耐久性が不十分です。 true/false ではありません。たとえば、ゼロ以外のコード 5 は失敗を意味します。

<a name="uo-step-動作"></a>
### 動作

- 1 つのチームが最初にキャラクターをローテーションできます。これは必ずしも次のマスに移動することを意味するわけではありません。
- moveCheckStamina、moveExitOnDisconnect、moveOpenDoor が考慮されます。サーバーの禁止とローカルの禁止は異なります。
- 結果を分析せずにループでコマンドを繰り返さないでください。 UO.Wait: モーション キューとサーバーの速度には制限があります。
- ゲーム ストリームの QueueStep は、プレーヤー、接続、方向、キュー、テンポ、ローカル トラフィックをチェックします。 Player.Walk の前に、各呼び出しはシーケンスと Walker の確認/拒否の世代を個別に記録します。次に、このスナップショットとともに Result を返します。 Step と保留中の StepControlled は、次のリクエストの共通フィールドではなく、この保存されたペアのみをチェックします。代わりのプレーヤー/ウォーカーは一般的な拒否で待機を終了します。別の通常のコマンドを確認しても、このステップは確認されません。移動を伴わない回転は別のケースのままです。

<a name="uo-step-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-step-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.Step(2, false);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-step-1ステップイースト---ダイレクトスクリプト"></a>
#### 1。ステップイースト - ダイレクトスクリプト

**引数と実行の流れ：**

- Direction=2 — E、実行中=false — ステップ。
- 正確なコード 7 がチェックされます。動きを確認するには、前後のX/Yを比較してください。

```csharp
var result = UO.Step(2, false);
if (Truth(result == 7))
{
    UO.Print("Step accepted or turn completed");
}
else
{
    UO.Print("Movement status: " + Convert.ToString(result));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-step-2回転と平行移動の区別---スクリプト関数"></a>
#### 2。回転と平行移動の区別 - スクリプト関数

**引数と実行の流れ：**

- Direction=0 — N。座標は呼び出しの前後に読み取られます。
- 回転時や故障時に位置が変わらない可能性があるため、別途結果が必要となります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var result = UO.Step(0, false);
    if (Truth(UO.GetX() == x) && Truth(UO.GetY() == y))
    {
        UO.Print("Position unchanged; status=" + Convert.ToString(result));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-step-3実行時のサーバー障害の処理---スクリプト-クラス"></a>
#### 3。実行時のサーバー障害の処理 - スクリプト クラス

**引数と実行の流れ：**

- Direction=4 — S, Running=true.
- コード 5 - サーバー障害。 UO.Wait=250 ms はスクリプトの一時停止を指定しますが、次の試行が成功することを保証するものではありません。

<a name="uo-step-標準走行速度"></a>
### 標準走行速度

最小ステップ間隔: ウォーキング - ウォーキング 400 ミリ秒、ランニング 200 ミリ秒。乗車 - ウォーキング 200 ミリ秒、ランニング 100 ミリ秒。

これらは標準的なクライアント制限であり、シャードに対して自動的に定義される設定ではありません。サーバーの速度とフライト モードは個別にカウントされます。スクリプト タイマーは動作を遅くする可能性がありますが、これらの制限は軽減されません。

ステップ、ルート、Follow、マウス/キー コントロール、マップはキャラクターの共有キューを使用します。サーバーによるルートの置き換え、方向転換、または位置の調整では、ステップ要求後の残りの一時停止はキャンセルされません。遅延の後は、ドロップされたフレームを補うための高速バーストはありません。確認を待っていたり、障害物があったり、コミュニケーションが不十分だったりすると、動きが遅くなる可能性があります。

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
        var result = UO.Step(4, true);
        if (Truth(result == 5))
        {
            UO.Print("Server denied the step");
            await Delay(250);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-stepq"></a>
## UO.StepQ

[Українська](UO-Topic-movement-Part-2#uo-stepq) · [Русский](RU-UO-Topic-movement-Part-2#uo-stepq) · [English](EN-UO-Topic-movement-Part-2#uo-stepq) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-stepq) · [Français](FR-UO-Topic-movement-Part-2#uo-stepq) · [Italiano](IT-UO-Topic-movement-Part-2#uo-stepq) · [Español](ES-UO-Topic-movement-Part-2#uo-stepq) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-stepq) · [日本語](JA-UO-Topic-movement-Part-2#uo-stepq) · [한국어](KO-UO-Topic-movement-Part-2#uo-stepq)

<a name="uo-stepq-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.StepQ(object? arg0, object? arg1);
int UO.StepQ(object? arg0, object? arg1, object? arg2);
int UO.StepQ(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.StepQ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

リクエストはキューを 1 ステップ通過します。追加のフォームは、キューが空いて確認されるまで待機する場合があります。

<a name="uo-stepq-引数"></a>
### 引数

- `direction` — 方向 0=N、1=NE、2=E、3=SE、4=S、5=SW、 6=W、7=NW。この実装では、ビット単位の &7; が適用されます。わかりやすくするために、0..7 を使用してください。
- `run` - true/1 - リクエストの実行、false/0 - ステップ。サーバー動作の遅延は継続します。速度倍率ではありません。
- `timeout` — オプションのキュー待機時間 (ミリ秒)。 0/negative はリリースを待ちません。 waitForAck=true およびタイムアウト=0 では、10000 ミリ秒前に確認が期待されます。値が正の場合、確認の待機は同じ期間の別の期間を受け取ります。
- `queue` — オプションのフラグ、デフォルトは true。 false は、ステップを要求するときに forcePacket を送信します。サーバー制限をオーバーライドしたり、蓄積されたキューをクリアしたりしません。
- `waitForAck` - false/absent - ステートメントの結果をすぐに返します。 true — 送信されたステップについて、確認/拒否を待ちます。

<a name="uo-stepq-戻り値"></a>
### 戻り値

waitForAck なしの int: 0..255 — 有効な 0 を含む、送信されたリクエストのシーケンス。 256 - ターンのみ。 -2 — クライアント上の障害。 -1 - 一般的な障害/キューがいっぱい/シャットダウン/耐久性。 waitForAck=trueの場合: 7 - 確認、5 - サーバー障害、4 - タイムアウト。 -1/-2/256 は以前の意味を保持します。待機なしのフォーム内の番号 7 は順序であり、確認ではありません。特定の数値コードを確認してください。 C# の int の (結果) が無効です。

<a name="uo-stepq-動作"></a>
### 動作

- 1 つのチームが最初にキャラクターをローテーションできます。これは必ずしも次のマスに移動することを意味するわけではありません。
- moveCheckStamina、moveExitOnDisconnect、moveOpenDoor が考慮されます。サーバーの禁止とローカルの禁止は異なります。
- 結果を分析せずにループでコマンドを繰り返さないでください。 UO.Wait: モーション キューとサーバーの速度には制限があります。
- 待機しないと、コマンドは位置の変更を確認しません。 LastStepQUsedDoor は、ステップの結果ではなく、ドアを開けようとしたことを示します。
- ゲーム ストリームの QueueStep は、プレーヤー、接続、方向、キュー、テンポ、ローカル トラフィックをチェックします。 Player.Walk の前に、各呼び出しはシーケンスと Walker の確認/拒否の世代を個別に記録します。次に、このスナップショットとともに Result を返します。 Step と保留中の StepControlled は、次のリクエストの共通フィールドではなく、この保存されたペアのみをチェックします。代わりのプレーヤー/ウォーカーは一般的な拒否で待機を終了します。別の通常のコマンドを確認しても、このステップは確認されません。移動を伴わない回転は別のケースのままです。

<a name="uo-stepq-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-stepq-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.StepQ(2, false);
UO.Print("StepQ: " + Convert.ToString(result));
```

<a name="uo-stepq-1待たずにシーケンスを取得---直接スクリプト"></a>
#### 1。待たずにシーケンスを取得 - 直接スクリプト

**引数と実行の流れ：**

- 方向=2 — E、実行=false。引数が 2 つある場合は、確認を待たずに通常の設定を行うことを意味します。
- sequence=0 は有効なステージング成功です。 sequence=256 は回転を意味します。

```csharp
var sequence = UO.StepQ(2, false);
if (Truth(sequence >= 0) && Truth(sequence <= 255))
{
    UO.Print("Queued sequence: " + Convert.ToString(sequence));
}
else
{
    UO.Print("Queue status: " + Convert.ToString(sequence));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-stepq-2確認を待つ---スクリプト関数"></a>
#### 2。確認を待つ - スクリプト関数

**引数と実行の流れ：**

- direction=4 — S, run=true, timeout=1500 MS。キュー=true waitForAck=true.
- 席を待ってから応答するまでに、最大 2 1500 ミリ秒の間隔がかかる場合があります。 256 では回転について別途考慮する必要があります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = UO.StepQ(4, true, 1500, true, true);
    if (Truth(status == 7))
    {
        UO.Print("Server confirmed");
    }
    else
    {
        UO.Print("Step status: " + Convert.ToString(status));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-stepq-3ローカルウォールを別途処理---スクリプトクラス"></a>
#### 3。ローカルウォールを別途処理 - スクリプトクラス

**引数と実行の流れ：**

- 方向 = 6 — W、実行 = false; timeout=0 は列に並んで待機しません。 queue=false リクエスト forcePacket、waitForAck=false。
- ForcePacket には壁を通過する権利は与えられません。 -2 の場合、同じセルに再度送信するのではなく、別のルートを計算します。

<a name="uo-stepq-標準走行速度"></a>
### 標準走行速度

最小ステップ間隔: ウォーキング - ウォーキング 400 ミリ秒、ランニング 200 ミリ秒。乗車 - ウォーキング 200 ミリ秒、ランニング 100 ミリ秒。

これらは標準的なクライアント制限であり、シャードに対して自動的に定義される設定ではありません。サーバーの速度とフライト モードは個別にカウントされます。スクリプト タイマーは動作を遅くする可能性がありますが、これらの制限は軽減されません。

ステップ、ルート、Follow、マウス/キー コントロール、マップはキャラクターの共有キューを使用します。サーバーによるルートの置き換え、方向転換、または位置の調整では、ステップ要求後の残りの一時停止はキャンセルされません。遅延の後は、ドロップされたフレームを補うための高速バーストはありません。確認を待っていたり、障害物があったり、コミュニケーションが不十分だったりすると、動きが遅くなる可能性があります。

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
        var status = UO.StepQ(6, false, 0, false, false);
        if (Truth(status == -2))
        {
            UO.Print("Local obstacle; calculate another route");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-movebetweentwocorners"></a>
## UO.moveBetweenTwoCorners

[Українська](UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Русский](RU-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [English](EN-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Français](FR-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Italiano](IT-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Español](ES-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [日本語](JA-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [한국어](KO-UO-Topic-movement-Part-2#uo-movebetweentwocorners)

<a name="uo-movebetweentwocorners-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.moveBetweenTwoCorners();
dynamic UO.moveBetweenTwoCorners(object? arg0);
```

2 辺の正方形がブロックされた対角解像度。

<a name="uo-movebetweentwocorners-引数"></a>
### 引数

- `value` — オプションの新しい値。 0 は禁止し、非ゼロは 1 になります。サーバーは、クライアントの構成に関係なく、そのようなパスを拒否する場合があります。

<a name="uo-movebetweentwocorners-戻り値"></a>
### 戻り値

int は現在格納されている値です。引数なしの場合は読み取りのみです。引数を指定すると、上記のルールを適用した後の値が返されます。これは設定であり、動きの結果ではありません。

<a name="uo-movebetweentwocorners-動作"></a>
### 動作

- 設定は実行時の状態に保存され、起動時に対応するコマンドによって使用されます。この変更によって、すでに構築されているパスが自動的に上書きされることはありません。
- 正常終了の場合は元の値を返す場合を示します。クラッシュ後、次の回復行は実行されません。
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。

<a name="uo-movebetweentwocorners-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-movebetweentwocorners-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.moveBetweenTwoCorners();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-movebetweentwocorners-1設定読み取り---直接スクリプト"></a>
#### 1。設定読み取り - 直接スクリプト

**引数と実行の流れ：**

- 引数がないので状態は変わりません。
- value は、この設定の数値です。

```csharp
var value = UO.moveBetweenTwoCorners();
UO.Print(Convert.ToString(value));
```

<a name="uo-movebetweentwocorners-2明示的な値の設定---スクリプト関数"></a>
#### 2。明示的な値の設定 - スクリプト関数

**引数と実行の流れ：**

- 値=0。 0 は禁止し、非ゼロは 1 になります。サーバーは、クライアントの構成に関係なく、そのようなパスを拒否する場合があります。
- apply は、目標の成功の達成ではなく、保存された値を示します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveBetweenTwoCorners(0);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-movebetweentwocorners-3スクリプトの-1-つのセクション-スクリプト-クラス-に適用します"></a>
#### 3。スクリプトの 1 つのセクション (スクリプト クラス) に適用します。

**引数と実行の流れ：**

- 前には初期設定が保存されます。 NewMoveXY は 3000 ミリ秒に制限されます。
- 最後のコマンドは通常動作復帰後の設定を復元します。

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
        var previous = UO.moveBetweenTwoCorners();
        UO.moveBetweenTwoCorners(0);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveBetweenTwoCorners(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

---

<a name="uo-movecheckstamina"></a>
## UO.moveCheckStamina

[Українська](UO-Topic-movement-Part-2#uo-movecheckstamina) · [Русский](RU-UO-Topic-movement-Part-2#uo-movecheckstamina) · [English](EN-UO-Topic-movement-Part-2#uo-movecheckstamina) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-movecheckstamina) · [Français](FR-UO-Topic-movement-Part-2#uo-movecheckstamina) · [Italiano](IT-UO-Topic-movement-Part-2#uo-movecheckstamina) · [Español](ES-UO-Topic-movement-Part-2#uo-movecheckstamina) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-movecheckstamina) · [日本語](JA-UO-Topic-movement-Part-2#uo-movecheckstamina) · [한국어](KO-UO-Topic-movement-Part-2#uo-movecheckstamina)

<a name="uo-movecheckstamina-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.moveCheckStamina();
dynamic UO.moveCheckStamina(object? arg0);
```

移動コマンドの最小スタミナ。

<a name="uo-movecheckstamina-引数"></a>
### 引数

- `value` — オプションの新しい値。整数 >=0;マイナスは0になります。ゼロを指定すると、しきい値チェックがオフになります。

<a name="uo-movecheckstamina-戻り値"></a>
### 戻り値

int は現在格納されている値です。引数なしの場合は読み取りのみです。引数を指定すると、上記のルールを適用した後の値が返されます。これは設定であり、動きの結果ではありません。

<a name="uo-movecheckstamina-動作"></a>
### 動作

- 設定は実行時の状態に保存され、起動時に対応するコマンドによって使用されます。この変更によって、すでに構築されているパスが自動的に上書きされることはありません。
- 正常終了の場合は元の値を返す場合を示します。クラッシュ後、次の回復行は実行されません。
- デフォルトは1です。値 0 は、このローカル チェックを無効にします。正の値は最小耐久性を設定します。しきい値を下回ると、スタミナの回復を待たずに発射が拒否されるか、動きが停止されます。
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。

<a name="uo-movecheckstamina-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-movecheckstamina-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.moveCheckStamina();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-movecheckstamina-1設定読み取り---直接スクリプト"></a>
#### 1。設定読み取り - 直接スクリプト

**引数と実行の流れ：**

- 引数がないので状態は変わりません。
- value は、この設定の数値です。

```csharp
var value = UO.moveCheckStamina();
UO.Print(Convert.ToString(value));
```

<a name="uo-movecheckstamina-2明示的な値の設定---スクリプト関数"></a>
#### 2。明示的な値の設定 - スクリプト関数

**引数と実行の流れ：**

- 値=15。整数 >=0;マイナスは0になります。ゼロを指定すると、しきい値チェックがオフになります。
- apply は、目標の成功の達成ではなく、保存された値を示します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveCheckStamina(15);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-movecheckstamina-3スクリプトの-1-つのセクション-スクリプト-クラス-に適用します"></a>
#### 3。スクリプトの 1 つのセクション (スクリプト クラス) に適用します。

**引数と実行の流れ：**

- 前には初期設定が保存されます。 NewMoveXY は 3000 ミリ秒に制限されます。
- 最後のコマンドは通常動作復帰後の設定を復元します。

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
        var previous = UO.moveCheckStamina();
        UO.moveCheckStamina(15);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveCheckStamina(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

---

<a name="uo-moveexitondisconnect"></a>
## UO.moveExitOnDisconnect

[Українська](UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [Русский](RU-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [English](EN-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [Français](FR-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [Italiano](IT-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [Español](ES-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [日本語](JA-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [한국어](KO-UO-Topic-movement-Part-2#uo-moveexitondisconnect)

<a name="uo-moveexitondisconnect-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.moveExitOnDisconnect();
dynamic UO.moveExitOnDisconnect(object? arg0);
```

接続が切断されたときに動作を停止/拒否します。

<a name="uo-moveexitondisconnect-引数"></a>
### 引数

- `value` — オプションの新しい値。 0 がオフになり、非ゼロは 1 になります。検証を無効にすると、接続せずにサーバー上を移動できなくなります。

<a name="uo-moveexitondisconnect-戻り値"></a>
### 戻り値

int は現在格納されている値です。引数なしの場合は読み取りのみです。引数を指定すると、上記のルールを適用した後の値が返されます。これは設定であり、動きの結果ではありません。

<a name="uo-moveexitondisconnect-動作"></a>
### 動作

- 設定は実行時の状態に保存され、起動時に対応するコマンドによって使用されます。この変更によって、すでに構築されているパスが自動的に上書きされることはありません。
- 正常終了の場合は元の値を返す場合を示します。クラッシュ後、次の回復行は実行されません。
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。

<a name="uo-moveexitondisconnect-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-moveexitondisconnect-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.moveExitOnDisconnect();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveexitondisconnect-1設定読み取り---直接スクリプト"></a>
#### 1。設定読み取り - 直接スクリプト

**引数と実行の流れ：**

- 引数がないので状態は変わりません。
- value は、この設定の数値です。

```csharp
var value = UO.moveExitOnDisconnect();
UO.Print(Convert.ToString(value));
```

<a name="uo-moveexitondisconnect-2明示的な値の設定---スクリプト関数"></a>
#### 2。明示的な値の設定 - スクリプト関数

**引数と実行の流れ：**

- 値=1。 0 がオフになり、非ゼロは 1 になります。検証を無効にすると、接続せずにサーバー上を移動できなくなります。
- apply は、目標の成功の達成ではなく、保存された値を示します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveExitOnDisconnect(1);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-moveexitondisconnect-3スクリプトの-1-つのセクション-スクリプト-クラス-に適用します"></a>
#### 3。スクリプトの 1 つのセクション (スクリプト クラス) に適用します。

**引数と実行の流れ：**

- 前には初期設定が保存されます。 NewMoveXY は 3000 ミリ秒に制限されます。
- 最後のコマンドは通常動作復帰後の設定を復元します。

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
        var previous = UO.moveExitOnDisconnect();
        UO.moveExitOnDisconnect(1);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveExitOnDisconnect(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

---

<a name="uo-moveheuristicmult"></a>
## UO.moveHeuristicMult

[Українська](UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Русский](RU-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [English](EN-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Français](FR-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Italiano](IT-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Español](ES-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [日本語](JA-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [한국어](KO-UO-Topic-movement-Part-2#uo-moveheuristicmult)

<a name="uo-moveheuristicmult-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.moveHeuristicMult();
dynamic UO.moveHeuristicMult(object? arg0);
```

パスファインダーのヒューリスティック乗数 (パーセンテージ)。

<a name="uo-moveheuristicmult-引数"></a>
### 引数

- `value` — オプションの新しい値。整数 >=0 は保持されます。 1 を確認してください。 100 値は通常の推定値に対応します。 >100 は、最低コスト保証なしでより高速な検索を好む場合があります。最適化=false または 1。

<a name="uo-moveheuristicmult-戻り値"></a>
### 戻り値

int は現在格納されている値です。引数なしの場合は読み取りのみです。引数を指定すると、上記のルールを適用した後の値が返されます。これは設定であり、動きの結果ではありません。

<a name="uo-moveheuristicmult-動作"></a>
### 動作

- 設定は実行時の状態に保存され、起動時に対応するコマンドによって使用されます。この変更によって、すでに構築されているパスが自動的に上書きされることはありません。
- 正常終了の場合は元の値を返す場合を示します。クラッシュ後、次の回復行は実行されません。
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。

<a name="uo-moveheuristicmult-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-moveheuristicmult-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.moveHeuristicMult();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveheuristicmult-1設定読み取り---直接スクリプト"></a>
#### 1。設定読み取り - 直接スクリプト

**引数と実行の流れ：**

- 引数がないので状態は変わりません。
- value は、この設定の数値です。

```csharp
var value = UO.moveHeuristicMult();
UO.Print(Convert.ToString(value));
```

<a name="uo-moveheuristicmult-2明示的な値の設定---スクリプト関数"></a>
#### 2。明示的な値の設定 - スクリプト関数

**引数と実行の流れ：**

- 値=100。整数 >=0 は保持されます。少なくとも 1 を検索する前に。 100 値は通常の推定値に対応します。 >100 は、最低コスト保証なしでより高速な検索を好む場合があります。 Optimized=false の場合、1 が使用されます。
- apply は、目標の成功の達成ではなく、保存された値を示します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveHeuristicMult(100);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-moveheuristicmult-3スクリプトの-1-つのセクション-スクリプト-クラス-に適用します"></a>
#### 3。スクリプトの 1 つのセクション (スクリプト クラス) に適用します。

**引数と実行の流れ：**

- 前には初期設定が保存されます。 NewMoveXY は 3000 ミリ秒に制限されます。
- 最後のコマンドは通常動作復帰後の設定を復元します。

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
        var previous = UO.moveHeuristicMult();
        UO.moveHeuristicMult(100);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveHeuristicMult(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

---

<a name="uo-moveopendoor"></a>
## UO.moveOpenDoor

[Українська](UO-Topic-movement-Part-2#uo-moveopendoor) · [Русский](RU-UO-Topic-movement-Part-2#uo-moveopendoor) · [English](EN-UO-Topic-movement-Part-2#uo-moveopendoor) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-moveopendoor) · [Français](FR-UO-Topic-movement-Part-2#uo-moveopendoor) · [Italiano](IT-UO-Topic-movement-Part-2#uo-moveopendoor) · [Español](ES-UO-Topic-movement-Part-2#uo-moveopendoor) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-moveopendoor) · [日本語](JA-UO-Topic-movement-Part-2#uo-moveopendoor) · [한국어](KO-UO-Topic-movement-Part-2#uo-moveopendoor)

<a name="uo-moveopendoor-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.moveOpenDoor();
dynamic UO.moveOpenDoor(object? arg0);
```

進行方向のドアを開けようとします。

<a name="uo-moveopendoor-引数"></a>
### 引数

- `value` — オプションの新しい値。 0 がオフになり、非ゼロは 1 になります。 NewMoveXY/MoveXYZ の明示的な openDoors は、呼び出し中にこのフラグを置き換えます。

<a name="uo-moveopendoor-戻り値"></a>
### 戻り値

int は現在格納されている値です。引数なしの場合は読み取りのみです。引数を指定すると、上記のルールを適用した後の値が返されます。これは設定であり、動きの結果ではありません。

<a name="uo-moveopendoor-動作"></a>
### 動作

- 設定は実行時の状態に保存され、起動時に対応するコマンドによって使用されます。この変更によって、すでに構築されているパスが自動的に上書きされることはありません。
- 正常終了の場合は元の値を返す場合を示します。クラッシュ後、次の回復行は実行されません。
- デフォルトは0です。 1 では、ドアセルは A* 中に通行可能とみなされます。ステップの前に、隣接する特定のドアを開けようとする試みが行われます。既知のドア オブジェクトがない場合は、OpenDoor クエリが使用されます。
- このフラグはドア自体を閉めるわけではありません。キャラクターによって開かれたドアを閉じることは、別のクライアント設定です。ドアがロックされたり、サーバーが禁止されたりすると、ルートが中断される可能性があります。
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。

<a name="uo-moveopendoor-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-moveopendoor-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.moveOpenDoor();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveopendoor-1設定読み取り---直接スクリプト"></a>
#### 1。設定読み取り - 直接スクリプト

**引数と実行の流れ：**

- 引数がないので状態は変わりません。
- value は、この設定の数値です。

```csharp
var value = UO.moveOpenDoor();
UO.Print(Convert.ToString(value));
```

<a name="uo-moveopendoor-2明示的な値の設定---スクリプト関数"></a>
#### 2。明示的な値の設定 - スクリプト関数

**引数と実行の流れ：**

- 値=1。 0 がオフになり、非ゼロは 1 になります。 NewMoveXY/MoveXYZ の明示的な openDoors は、呼び出し中にこのフラグを置き換えます。
- apply は、目標の成功の達成ではなく、保存された値を示します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveOpenDoor(1);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-moveopendoor-3スクリプトの-1-つのセクション-スクリプト-クラス-に適用します"></a>
#### 3。スクリプトの 1 つのセクション (スクリプト クラス) に適用します。

**引数と実行の流れ：**

- 前には初期設定が保存されます。 NewMoveXY は 3000 ミリ秒に制限されます。
- 最後のコマンドは通常動作復帰後の設定を復元します。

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
        var previous = UO.moveOpenDoor();
        UO.moveOpenDoor(1);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveOpenDoor(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

---

<a name="uo-movethroughcorner"></a>
## UO.moveThroughCorner

[Українська](UO-Topic-movement-Part-2#uo-movethroughcorner) · [Русский](RU-UO-Topic-movement-Part-2#uo-movethroughcorner) · [English](EN-UO-Topic-movement-Part-2#uo-movethroughcorner) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-movethroughcorner) · [Français](FR-UO-Topic-movement-Part-2#uo-movethroughcorner) · [Italiano](IT-UO-Topic-movement-Part-2#uo-movethroughcorner) · [Español](ES-UO-Topic-movement-Part-2#uo-movethroughcorner) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-movethroughcorner) · [日本語](JA-UO-Topic-movement-Part-2#uo-movethroughcorner) · [한국어](KO-UO-Topic-movement-Part-2#uo-movethroughcorner)

<a name="uo-movethroughcorner-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.moveThroughCorner();
dynamic UO.moveThroughCorner(object? arg0);
```

片側のセルがブロックされた場合のセル間の対角線の解像度。

<a name="uo-movethroughcorner-引数"></a>
### 引数

- `value` — オプションの新しい値。 0 は禁止し、非ゼロは 1 になります。両側のマスがブロックされた場合、moveBetweenTwoCornersが適用されます。

<a name="uo-movethroughcorner-戻り値"></a>
### 戻り値

int は現在格納されている値です。引数なしの場合は読み取りのみです。引数を指定すると、上記のルールを適用した後の値が返されます。これは設定であり、動きの結果ではありません。

<a name="uo-movethroughcorner-動作"></a>
### 動作

- 設定は実行時の状態に保存され、起動時に対応するコマンドによって使用されます。この変更によって、すでに構築されているパスが自動的に上書きされることはありません。
- 正常終了の場合は元の値を返す場合を示します。クラッシュ後、次の回復行は実行されません。
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。

<a name="uo-movethroughcorner-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-movethroughcorner-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.moveThroughCorner();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-movethroughcorner-1設定読み取り---直接スクリプト"></a>
#### 1。設定読み取り - 直接スクリプト

**引数と実行の流れ：**

- 引数がないので状態は変わりません。
- value は、この設定の数値です。

```csharp
var value = UO.moveThroughCorner();
UO.Print(Convert.ToString(value));
```

<a name="uo-movethroughcorner-2明示的な値の設定---スクリプト関数"></a>
#### 2。明示的な値の設定 - スクリプト関数

**引数と実行の流れ：**

- 値=0。 0 は禁止し、非ゼロは 1 になります。両側のマスがブロックされた場合、moveBetweenTwoCornersが適用されます。
- apply は、目標の成功の達成ではなく、保存された値を示します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveThroughCorner(0);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-movethroughcorner-3スクリプトの-1-つのセクション-スクリプト-クラス-に適用します"></a>
#### 3。スクリプトの 1 つのセクション (スクリプト クラス) に適用します。

**引数と実行の流れ：**

- 前には初期設定が保存されます。 NewMoveXY は 3000 ミリ秒に制限されます。
- 最後のコマンドは通常動作復帰後の設定を復元します。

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
        var previous = UO.moveThroughCorner();
        UO.moveThroughCorner(0);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveThroughCorner(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

---

<a name="uo-movethroughnpc"></a>
## UO.moveThroughNPC

[Українська](UO-Topic-movement-Part-2#uo-movethroughnpc) · [Русский](RU-UO-Topic-movement-Part-2#uo-movethroughnpc) · [English](EN-UO-Topic-movement-Part-2#uo-movethroughnpc) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-movethroughnpc) · [Français](FR-UO-Topic-movement-Part-2#uo-movethroughnpc) · [Italiano](IT-UO-Topic-movement-Part-2#uo-movethroughnpc) · [Español](ES-UO-Topic-movement-Part-2#uo-movethroughnpc) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-movethroughnpc) · [日本語](JA-UO-Topic-movement-Part-2#uo-movethroughnpc) · [한국어](KO-UO-Topic-movement-Part-2#uo-movethroughnpc)

<a name="uo-movethroughnpc-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.moveThroughNPC();
dynamic UO.moveThroughNPC(object? arg0);
```

文字を通過する試みを許可します。

<a name="uo-movethroughnpc-引数"></a>
### 引数

- `value` — オプションの新しい値。整数 >=0、負の場合は 0;肯定的な場合はその試みが許可されます。明示的な avoidMobiles は、単一呼び出しの逆制約を指定します。

<a name="uo-movethroughnpc-戻り値"></a>
### 戻り値

int は現在格納されている値です。引数なしの場合は読み取りのみです。引数を指定すると、上記のルールを適用した後の値が返されます。これは設定であり、動きの結果ではありません。

<a name="uo-movethroughnpc-動作"></a>
### 動作

- 設定は実行時の状態に保存され、起動時に対応するコマンドによって使用されます。この変更によって、すでに構築されているパスが自動的に上書きされることはありません。
- 正常終了の場合は元の値を返す場合を示します。クラッシュ後、次の回復行は実行されません。
- デフォルトは1000です。値 0 は、ロードされたキャラクターを障害物として保存します。値 >0 は、それらを通過する試みを許可します。これは耐久性のしきい値ではありません。値 1 と 1000 には同じレジームが含まれます。サーバーへのアクセス禁止は引き続き有効です。
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。

<a name="uo-movethroughnpc-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-movethroughnpc-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.moveThroughNPC();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-movethroughnpc-1設定読み取り---直接スクリプト"></a>
#### 1。設定読み取り - 直接スクリプト

**引数と実行の流れ：**

- 引数がないので状態は変わりません。
- value は、この設定の数値です。

```csharp
var value = UO.moveThroughNPC();
UO.Print(Convert.ToString(value));
```

<a name="uo-movethroughnpc-2明示的な値の設定---スクリプト関数"></a>
#### 2。明示的な値の設定 - スクリプト関数

**引数と実行の流れ：**

- 値=0。整数 >=0、負の場合は 0;肯定的な場合はその試みが許可されます。明示的な avoidMobiles は、単一呼び出しの逆制約を指定します。
- apply は、目標の成功の達成ではなく、保存された値を示します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveThroughNPC(0);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-movethroughnpc-3スクリプトの-1-つのセクション-スクリプト-クラス-に適用します"></a>
#### 3。スクリプトの 1 つのセクション (スクリプト クラス) に適用します。

**引数と実行の流れ：**

- 前には初期設定が保存されます。 NewMoveXY は 3000 ミリ秒に制限されます。
- 最後のコマンドは通常動作復帰後の設定を復元します。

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
        var previous = UO.moveThroughNPC();
        UO.moveThroughNPC(0);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveThroughNPC(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

---

<a name="uo-moveturncost"></a>
## UO.moveTurnCost

[Українська](UO-Topic-movement-Part-2#uo-moveturncost) · [Русский](RU-UO-Topic-movement-Part-2#uo-moveturncost) · [English](EN-UO-Topic-movement-Part-2#uo-moveturncost) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-moveturncost) · [Français](FR-UO-Topic-movement-Part-2#uo-moveturncost) · [Italiano](IT-UO-Topic-movement-Part-2#uo-moveturncost) · [Español](ES-UO-Topic-movement-Part-2#uo-moveturncost) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-moveturncost) · [日本語](JA-UO-Topic-movement-Part-2#uo-moveturncost) · [한국어](KO-UO-Topic-movement-Part-2#uo-moveturncost)

<a name="uo-moveturncost-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.moveTurnCost();
dynamic UO.moveTurnCost(object? arg0);
```

パスを見つけるときに方向を変更すると追加コストがかかります。

<a name="uo-moveturncost-引数"></a>
### 引数

- `value` — オプションの新しい値。整数 >=0、負の場合は 0 になります。これはミリ秒ではなくルートの重みです。直線のステップでは 10、斜めのステップでは 14 のコストがかかり、これはターンごとの追加です。

<a name="uo-moveturncost-戻り値"></a>
### 戻り値

int は現在格納されている値です。引数なしの場合は読み取りのみです。引数を指定すると、上記のルールを適用した後の値が返されます。これは設定であり、動きの結果ではありません。

<a name="uo-moveturncost-動作"></a>
### 動作

- 設定は実行時の状態に保存され、起動時に対応するコマンドによって使用されます。この変更によって、すでに構築されているパスが自動的に上書きされることはありません。
- 正常終了の場合は元の値を返す場合を示します。クラッシュ後、次の回復行は実行されません。
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。

<a name="uo-moveturncost-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-moveturncost-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.moveTurnCost();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveturncost-1設定読み取り---直接スクリプト"></a>
#### 1。設定読み取り - 直接スクリプト

**引数と実行の流れ：**

- 引数がないので状態は変わりません。
- value は、この設定の数値です。

```csharp
var value = UO.moveTurnCost();
UO.Print(Convert.ToString(value));
```

<a name="uo-moveturncost-2明示的な値の設定---スクリプト関数"></a>
#### 2。明示的な値の設定 - スクリプト関数

**引数と実行の流れ：**

- 値=14。整数 >=0、負の場合は 0 になります。これはミリ秒ではなくルートの重みです。直線のステップでは 10、斜めのステップでは 14 のコストがかかり、これはターンごとの追加です。
- apply は、目標の成功の達成ではなく、保存された値を示します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveTurnCost(14);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-moveturncost-3スクリプトの-1-つのセクション-スクリプト-クラス-に適用します"></a>
#### 3。スクリプトの 1 つのセクション (スクリプト クラス) に適用します。

**引数と実行の流れ：**

- 前には初期設定が保存されます。 NewMoveXY は 3000 ミリ秒に制限されます。
- 最後のコマンドは通常動作復帰後の設定を復元します。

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
        var previous = UO.moveTurnCost();
        UO.moveTurnCost(14);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveTurnCost(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```
