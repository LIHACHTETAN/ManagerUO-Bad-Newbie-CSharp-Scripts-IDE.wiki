[Українська](API-UO-Connected) · [Русский](RU-API-UO-Connected) · [English](EN-API-UO-Connected) · [Deutsch](DE-API-UO-Connected) · [Français](FR-API-UO-Connected) · [Italiano](IT-API-UO-Connected) · [Español](ES-API-UO-Connected) · [繁體中文](ZH-TW-API-UO-Connected) · [日本語](JA-API-UO-Connected) · [한국어](KO-API-UO-Connected)

# UO.Connected

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.Connected();
```

現在のセッションがゲーム ワールド内にあるかどうか、およびそのゲーム接続が開いているかどうかを確認します。キャラクターの行動前や入力待ちの際に使用します。

## 引数

パラメータはありません。

## 戻り値

int。 1 - プレーヤー、ロードされたカード、およびアクティブなゲームソケットが同時に存在します。それ以外の場合は 0 。ログイン段階で開いているクライアント ウィンドウ、文字のリスト、または TCP 接続は、1 を意味しません。数値フラグ int: 1 (条件が満たされた)、0 (条件が満たされていない)。これは数値フラグです: C# チェック結果 != 0 または結果 == 0。 int と true/false の直接比較、および if (結果) は許可されません。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

## 動作

- パラメータがありません:serial、type、キャラクター名、IPは転送できません。 UO.Online()、UO.Connected()、UO.IsOnline() も同じことをチェックします。これは、特定のセッション所有者の状態であり、別のマネージャー プロファイルではありません。
- このコマンドはローカル状態を読み取るだけです。 ping は送信されず、接続も一時停止もされず、インターネットの可用性も確認されません。読んだ後は接続が変わる可能性があります。 1 は、次のアクションの成功を保証するものではありません。
- UO.Wait にはミリ秒かかります。接続が失われた場合は自動一時停止し、手動一時停止は例の実行を遅らせます。タイムアウト チェックは一時停止が解除された後にのみ続行されます。これらのコマンドは一時停止を解除せず、自動再接続を有効にしません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.Connected();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

### 1。ゲーム スキルをオフラインで実行しない - 直接スクリプト

**引数と実行の流れ：**

- false は 0 と同等です。 return は Main を UseSkill に終了します。非表示はスキル名であるUseSkillの唯一のパラメータです。 1 では、スクリプトはスキルの使用を要求するだけです。結果はキャラクターとサーバーの状態によって異なります。
- このコマンドはローカル状態を読み取るだけです。 ping は送信されず、接続も一時停止もされず、インターネットの可用性も確認されません。読んだ後は接続が変わる可能性があります。 1 は、次のアクションの成功を保証するものではありません。

```csharp
if (Truth(Truth(UO.Connected()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。接続がない場合に接続を要求 - スクリプト関数

**引数と実行の流れ：**

- 0 との比較では、自動再接続設定ではなく、現在の接続がチェックされます。引数なしの Connect は、保存された設定を使用し、ログインの完了を待ちません。すでに開始されているログイン中にコマンドを繰り返しても、2 番目のセッションは作成されません。
- このコマンドはローカル状態を読み取るだけです。 ping は送信されず、接続も一時停止もされず、インターネットの可用性も確認されません。読んだ後は接続が変わる可能性があります。 1 は、次のアクションの成功を保証するものではありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected() == 0))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。制限時間内に世界の準備が整うまで待つ - シナリオ クラス

**引数と実行の流れ：**

- WaitForWorld(timeoutMs) ​​は、組み込みコマンドではなく、完全に表示されるユーザー定義関数です。 5000 — ミリ秒単位のバジェット、UO.Wait(50) — チェック間隔。負の値は false を与えます。 0 では既製の世界のみが許可されます。 Timer は秒を測定するため、その差に 1000 を掛けます。自動一時停止を事前にオフにする必要があります。オフにしないとメインが終了します。この関数はConnect を呼び出しず、時間が経過しても開始された入力をキャンセルしません。
- このコマンドはローカル状態を読み取るだけです。 ping は送信されず、接続も一時停止もされず、インターネットの可用性も確認されません。読んだ後は接続が変わる可能性があります。 1 は、次のアクションの成功を保証するものではありません。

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
        if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
        {
            return null;
        }

        if (Truth(await WaitForWorld(5000)))
        {
            UO.UseSkill("Hiding");
        }

        return null;
    }

    async Task<dynamic> WaitForWorld(dynamic timeoutMs)
    {
        if (Truth(timeoutMs < 0))
        {
            return false;
        }

        var started = Environment.TickCount;
        while (!(Truth(UO.Connected())))
        {
            if (Truth((Environment.TickCount - started) * 1000.0 >= timeoutMs))
            {
                return false;
            }

            await Delay(50);
        }

        return true;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

### `UO.Connected()` — `UO.Connected()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-E#helper-ecffddb947da13f9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](JA-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "connected": return new InjectionValue(bridge.IsOnline());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
