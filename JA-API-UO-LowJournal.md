[Українська](API-UO-LowJournal) · [Русский](RU-API-UO-LowJournal) · [English](EN-API-UO-LowJournal) · [Deutsch](DE-API-UO-LowJournal) · [Français](FR-API-UO-LowJournal) · [Italiano](IT-API-UO-LowJournal) · [Español](ES-API-UO-LowJournal) · [繁體中文](ZH-TW-API-UO-LowJournal) · [日本語](JA-API-UO-LowJournal) · [한국어](KO-API-UO-LowJournal)

# UO.LowJournal

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.LowJournal();
```

利用可能な最小のログ インデックスを返します。

## 引数

パラメータはありません。

## 戻り値
int: マガジンが空の場合は -1。それ以外の場合、0 は利用可能な最新のレコードのインデックスです。 Journal/GetJournal は、新しいレコードから古いレコードまでゼロインデックスを使用します。肯定的な結果 InJournal は、別の単一カウントを使用します。

## 動作

- 新しいメッセージとクリーニングによって境界が変わります。ここでの順序は、新しいレコードから古いレコードへJournal(0)です。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。エントリのチェック - 直接スクリプト

**引数と実行の流れ：**

- 負の境界は空のバッファを意味します。
- バッファが空でない場合、Journal(0) は新しいエントリを読み取ります。

```csharp
if (Truth(UO.LowJournal() >= 0))
{
    var text = UO.Journal(0);
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。境界で行を読み取る - スクリプト関数

**引数と実行の流れ：**

- インデックスは 1 を減算することなく、Journal に直接渡されます。
- インデックスは受信メッセージによって変化する可能性があります。バッファは呼び出し間でフリーズされません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var index = UO.LowJournal();
    if (Truth(index >= 0))
    {
        var text = UO.Journal(index);
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。現在のログ範囲の読み取り - スクリプト クラス

**引数と実行の流れ：**

- LowJournal と HighJournal がインデックスの境界を形成します。行数ではありません。ログの内容は呼び出しの間に変更される場合があります。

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
        int first = UO.LowJournal();
        int last = UO.HighJournal();
        if (first > last)
            return null;
        for (int index = first; index <= last; index++)
            UO.Print($"{index}: {UO.Journal(index)}");
        return null;
    }
}
```
