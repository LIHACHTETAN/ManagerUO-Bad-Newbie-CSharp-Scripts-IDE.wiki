[Українська](API-UO-WaitForTarget) · [Русский](RU-API-UO-WaitForTarget) · [English](EN-API-UO-WaitForTarget) · [Deutsch](DE-API-UO-WaitForTarget) · [Français](FR-API-UO-WaitForTarget) · [Italiano](IT-API-UO-WaitForTarget) · [Español](ES-API-UO-WaitForTarget) · [繁體中文](ZH-TW-API-UO-WaitForTarget) · [日本語](JA-API-UO-WaitForTarget) · [한국어](KO-API-UO-WaitForTarget)

# UO.WaitForTarget

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.WaitForTarget(object? arg0);
```

アクティブなターゲット カーソルがタイムアウト内に表示されるまで待機します。

## 引数

- `MaxWaitTimeMS` — ミリ秒単位の最大待機時間。ゼロと負の値を指定すると、即時に 1 つのチェックが行われます。終わりのない待ち時間ではありません。

## 戻り値

int 1 — カーソルは検証中にアクティブでした。 0 - カーソルなしでタイムアウト。ローカル コールバック ターゲットもこのテストを満たします。これは、準備された WaitTarget の使用を確認するものではありません。自動応答は、チェックする前にすでにカーソルを使い果たしている可能性があります。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

## 動作

- チェックはスクリプト スレッド内で最大 25 ミリ秒の一時停止を伴って実行され、スクリプト スレッドを停止することで中断できます。
- メソッド自体は十字線を作成したり、ターゲットを選択したりしません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。スキルサイト待ち - ダイレクトスクリプト

**引数と実行の流れ：**

- MaxWaitTimeMS=3000の場合、selfが選択されます。
- WaitTargetSelf は事前設定されていません: この例は明示的に答えています。

```csharp
UO.UseSkill("Anatomy");
if (Truth(UO.WaitForTarget(3000)))
{
    UO.TargetToObject("self");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。ワンチェック - スクリプト機能

**引数と実行の流れ：**

- MaxWaitTimeMS=0.
- 準備完了 - 1 または 0;長い休止期間はありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ready = UO.WaitForTarget(0);
    UO.Print(Convert.ToString(ready));
    return null;
}
```

### 3。ハンドルタイムアウト - スクリプトクラス

**引数と実行の流れ：**

- 500 - 0.5秒。
- 視界がない場合は、アクションが失敗したか、自動的に処理されている可能性があります。ゲーム ログを確認してください。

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
        if (Truth(UO.WaitForTarget(500) == 0))
        {
            UO.CancelWaitTarget();
            UO.Print("Cursor did not arrive");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
