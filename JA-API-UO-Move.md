[Українська](API-UO-Move) · [Русский](RU-API-UO-Move) · [English](EN-API-UO-Move) · [Deutsch](DE-API-UO-Move) · [Français](FR-API-UO-Move) · [Italiano](IT-API-UO-Move) · [Español](ES-API-UO-Move) · [繁體中文](ZH-TW-API-UO-Move) · [日本語](JA-API-UO-Move) · [한국어](KO-API-UO-Move)

# UO.Move

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.Move();
```

まだ完了していない自動ルートまたはキャラクターステップがあるかどうかを読み取ります。

## 引数

パラメータはありません。

## 戻り値

int 1 — パスファインダーがアクティブであるか、ステップがキャラクター アニメーション キューに残っています。 0 - 両方が欠落しているか、キャラクターがロードされていません。これは、歩数、前の目標に到達した結果、またはマウスを保持している兆候ではありません。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

## 動作

- このコマンドは状態を読み取るだけです。結果がゼロ以外の場合、互換性のあるタイマー TicksAnim が更新されます。マウス/キーによって要求されたステップも、キューに残っている間カウントされます。
- 自動ルートを停止するには、MoverStop を使用します。 MoveOff はその他のキーボードステップを制御します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。ステータスの表示 - 直接スクリプト

**引数と実行の流れ：**

- 議論はありません。
- 0 は目標が達成されたことを証明するものではありません。ルートはキャンセルされた可能性があります。

```csharp
UO.Print("Movement active or queued: " + Convert.ToString(UO.Move()));
```

### 2。停止を境界付きで待つ - スクリプト関数

**引数と実行の流れ：**

- 100 は、おおよその制限値である 5 秒を設定した 50 ミリ秒以上待機します。
- このチェックを実行しても、それ自体は動作を開始または停止しません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var attempts = 0;
    while (Truth(UO.Move()) && Truth(attempts < 100))
    {
        await Delay(50);
        attempts = attempts + 1;
    }

    UO.Print("Still moving: " + Convert.ToString(UO.Move()));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。アクティブなルートの停止 - スクリプト クラス

**引数と実行の流れ：**

- Move() はアクティビティをチェックし、MoverStop() はルートを削除します。
- 送信済みのパケットは引き続きサーバーで確認できます。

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
        if (Truth(UO.Move()))
        {
            UO.MoverStop();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
