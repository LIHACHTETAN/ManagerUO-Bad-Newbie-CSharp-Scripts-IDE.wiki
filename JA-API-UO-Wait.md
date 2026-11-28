[Українська](API-UO-Wait) · [Русский](RU-API-UO-Wait) · [English](EN-API-UO-Wait) · [Deutsch](DE-API-UO-Wait) · [Français](FR-API-UO-Wait) · [Italiano](IT-API-UO-Wait) · [Español](ES-API-UO-Wait) · [繁體中文](ZH-TW-API-UO-Wait) · [日本語](JA-API-UO-Wait) · [한국어](KO-API-UO-Wait)

# UO.Wait

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.Wait(object? waitTimeMS);
```

現在のスクリプトを指定されたミリ秒間一時停止します。ステータスチェックを繰り返す間に、スクリプトが連続ループで実行されるのを防ぐのに役立ちます。

## 引数

- `waitTimeMS` — ミリ秒単位の整数時間: 1000 = 1 秒。 0..2147483647 を使用します。これはステップ数、秒数、サーバー確認タイムアウトではありません。

## 戻り値

void - 結果はありません。別回線でお電話ください。遅延の終了は、オブジェクトが移動したこと、呪文が完了したこと、または接続が確立されたことを意味するものではありません。目的の状態を個別に確認してください。

## 動作

- 0 は実際の遅延を生じさせず、高速ループ内の一時停止としては適していません。負の時間は無限大を意味するわけではありません。UO.Wait はそれを 0 に短縮します。 UO.Wait/sleep はアクティブなコールバックを使用してそれを拒否できますが、それらのないクライアント ブリッジでは待機しません。移植可能なスクリプトの場合は、負でない時刻のみを使用してください。

## 例 .csx

```csharp
UO.Wait(100);
// For an asynchronous script, use the host helper:
await WaitAsync(100);
```

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.Wait");
UO.Wait(250);
```

### 1。 UO.Wait - 1 - 直接スクリプト

**引数と実行の流れ：**

- 250 - 4分の1秒。待機後に次の行が実行されます。遅延完了メッセージは例のテキストであり、返される結果ではありません。

```csharp
UO.Wait(250);
UO.Print("Delay complete");
```

### 2。 UO.Wait — 2 — スクリプト関数

**引数と実行の流れ：**

- WaitForOnline はこのスクリプトで完全に宣言されています。引数 20 は、250 ミリ秒の最大 20 回の一時停止を意味します。接続は一時停止の前と最後の一時停止の後に再度チェックされます。ヘルパーは状態 Connected (1/0) を返します。 wait コマンド自体は何も返さず、サーバーに接続しません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    return WaitForOnline(20);
    return null;
}

dynamic WaitForOnline(dynamic checks)
{
    while (Truth(checks > 0))
    {
        if (Truth(UO.Connected()))
        {
            return 1;
        }

        UO.Wait(250);
        checks = checks - 1;
    }

    return UO.Connected();
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。 UO.Wait - 3 - シナリオクラス

**引数と実行の流れ：**

- ループは正確に 3 つの重量の読み取りを行います。読み取りの間には 2 回の 500 ミリ秒の一時停止があり、最後の読み取りの後は一時停止はありません。メッセージは、最初に読み取られたときと重量が変化したときに出力されます。前の変数は、ゲームの重みを調整するのではなく、比較する値を保存します。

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
        var previous = -1;
        var checks = 0;
        while (Truth(checks < 3))
        {
            var weight = UO.Weight();
            if (Truth(weight != previous))
            {
                UO.Print("Weight: " + Convert.ToString(weight));
                previous = weight;
            }

            checks = checks + 1;
            if (Truth(checks < 3))
            {
                UO.Wait(500);
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

### `UO.Wait(waitTimeMS)` — `UO.Wait(Any)`

**引数:** `waitTimeMS` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`ClassicUO.CSharp.CSharpScriptGlobals.WaitAsync`](JA-Runtime-Helpers-9#helper-9c101b0f584344bd).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-C#helper-cdc8797b38537800).
- [`InjectionScript.Runtime.InjectionApiUO.WaitWithEvents`](JA-Runtime-Helpers-0#helper-0b888612bd2babbf): `WaitWithEvents(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public async Task WaitAsync(int milliseconds)
    {
        ArgumentOutOfRangeException.ThrowIfNegative(milliseconds);
        Checkpoint();
        // Short slices allow Pause to suspend further script progress promptly.
        int remaining = milliseconds;
        while (remaining > 0)
        {
            int slice = Math.Min(remaining, 25);
            await Task.Delay(slice, Cancellation).ConfigureAwait(false);
            Checkpoint(); remaining -= slice;
        }
    }
```

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "wait": WaitWithEvents(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
