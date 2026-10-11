[Українська](API-UO-IsMoving) · [Русский](RU-API-UO-IsMoving) · [English](EN-API-UO-IsMoving) · [Deutsch](DE-API-UO-IsMoving) · [Français](FR-API-UO-IsMoving) · [Italiano](IT-API-UO-IsMoving) · [Español](ES-API-UO-IsMoving) · [繁體中文](ZH-TW-API-UO-IsMoving) · [日本語](JA-API-UO-IsMoving) · [한국어](KO-API-UO-IsMoving)

# UO.IsMoving

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.IsMoving();
```

キャラクターの動きを確認します。

## 引数

パラメータはありません。

## 戻り値

int bool (1/0): 1 - 自動パスファインダーがアクティブであるか、キャラクターのキューにまだステップが存在します。 0 - 両方が欠落しているか、キャラクターがロードされていません。これは目標や歩数の達成を確認するものではありません。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

## 動作

- 受信済みのローカルデータを読み込みます。このリクエストはステータスをオープンせず、サーバーに更新の送信を強制しません。死亡、マップの遷移、またはオブジェクトの削除後、2 つの呼び出しの間で値が変化する可能性があります。
- これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。自分の状態を確認する - 直接スクリプト

**引数と実行の流れ：**

- 空の括弧は self を読み取ります。アクティブ — 番号 1 または 0;メッセージ本文は分岐処理の一例です。
- 1 - 自動パスファインダーがアクティブであるか、キャラクターのキューにまだステップが残っています。 0 - 両方が欠落しているか、キャラクターがロードされていません。これは目標や歩数の達成を確認するものではありません。

```csharp
var active = UO.IsMoving();
if (Truth(active))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。キャラクターの存在をチェックするのはスクリプトの機能です

**引数と実行の流れ：**

- このコマンドにはオブジェクト引数がありません。Exists(self) の後でも、それ自体の状態を読み取るだけです。
- Exists(self) は、要求されたフラグとは別にプレーヤーのロードをチェックします。世界はチェックの間に変わる可能性があります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("self")))
    {
        var state = UO.IsMoving();
        UO.Print("State 1/0: " + Convert.ToString(state));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。無期限に待機せずに状態変化を通知する - スクリプト クラス

**引数と実行の流れ：**

- 引数なしの 2 つの呼び出しは self となります。 UO.Wait(500) - 0.5 秒間停止します。
- 2 つのフラグのスナップショットが比較されます。ショット間のトランジションはスキップされる場合があります。すべてのサーバー イベントをサブスクリプションするわけではありません。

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
        var before = UO.IsMoving();
        await Delay(500);
        var after = UO.IsMoving();
        if (Truth(before != after))
        {
            UO.Print("State changed from " + Convert.ToString(before) + " to " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
