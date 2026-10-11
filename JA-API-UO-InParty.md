[Українська](API-UO-InParty) · [Русский](RU-API-UO-InParty) · [English](EN-API-UO-InParty) · [Deutsch](DE-API-UO-InParty) · [Français](FR-API-UO-InParty) · [Italiano](IT-API-UO-InParty) · [Español](ES-API-UO-InParty) · [繁體中文](ZH-TW-API-UO-InParty) · [日本語](JA-API-UO-InParty) · [한국어](KO-API-UO-InParty)

# UO.InParty

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.InParty();
```

クライアントのパーティー ステータスに基づいて、現在のグループの存在を確認します。

## 引数

パラメータはありません。

## 戻り値

int 1 — ゼロではないserial リーダーが党内で知られています。 int 0 - リーダーはいません。これは参加者数やリスト内の自分のキャラクターのインデックスではありません。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

## 動作

- ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。
- 結果は読書の瞬間を指します。 UO.Wait またはその他のアクションの後、オブジェクトとそのフラグが変更される場合があります。
- このクライアントは、空ではないリスト行の数だけでなく、Party.Leader もチェックします。招待が受け入れられると、サーバーの更新後にステータスが変わります。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。グループの存在に基づいたフォーク スクリプト - 直接スクリプト

**引数と実行の流れ：**

- 議論はありません。現在のキャラクターのグループがチェックされます。
- チームはグループを作成せず、招待を受け入れません。

```csharp
if (Truth(UO.InParty()))
{
    UO.Print("Party is active");
}
else
{
    UO.Print("No active party");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。状態を一度保存​​ - スクリプト関数

**引数と実行の流れ：**

- inParty は数値 bool であり、参加者の数ではありません。
- 変数を再利用しても、変更されたグループは再読み込みされません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var inParty = UO.InParty();
    UO.Print("Party 1/0: " + Convert.ToString(inParty));
    return null;
}
```

### 3。更新を待つのは数回のチェックのみ - スクリプト クラス

**引数と実行の流れ：**

- 10 の一時停止時間は 200 ミリ秒以内です。サイクルは、コマンドの実行を加えた約 2 秒に制限されます。
- 待機しても、招待状は送信されず、グループへのメンバーシップも保証されません。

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
        var attempts = 0;
        while (Truth(UO.InParty() == 0) && Truth(attempts < 10))
        {
            await Delay(200);
            attempts = attempts + 1;
        }

        if (Truth(UO.InParty()))
        {
            UO.Print("Party state received");
        }
        else
        {
            UO.Print("Party still absent");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
