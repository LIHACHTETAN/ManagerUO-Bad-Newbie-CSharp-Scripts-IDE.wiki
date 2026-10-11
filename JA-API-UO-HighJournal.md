[Українська](API-UO-HighJournal) · [Русский](RU-API-UO-HighJournal) · [English](EN-API-UO-HighJournal) · [Deutsch](DE-API-UO-HighJournal) · [Français](FR-API-UO-HighJournal) · [Italiano](IT-API-UO-HighJournal) · [Español](ES-API-UO-HighJournal) · [繁體中文](ZH-TW-API-UO-HighJournal) · [日本語](JA-API-UO-HighJournal) · [한국어](KO-API-UO-HighJournal)

# UO.HighJournal

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.HighJournal();
```

利用可能な最大のログ インデックスを返します。

## 引数

パラメータはありません。

## 戻り値
int: マガジンが空の場合は -1。それ以外の場合は、保存されているレコードの数から 1 を引いたものが、使用可能な最も古いレコードのインデックスになります。 Journal/GetJournal は、新しいレコードから古いレコードまでゼロインデックスを使用します。肯定的な結果 InJournal は、別の単一カウントを使用します。

## 動作

- 新しいメッセージとクリーニングによって境界が変わります。ここでの順序は、新しいレコードから古いレコードへJournal(0)です。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。エントリのチェック - 直接スクリプト

**引数と実行の流れ：**

- 負の境界は空のバッファを意味します。
- バッファが空でない場合、Journal(0) は新しいエントリを読み取ります。

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var text = UO.Journal(0);
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。使用可能な行数 - スクリプト関数

**引数と実行の流れ：**

- ログが空の場合、HighJournal=-1、したがって合計=0。 LowJournal は行数ではなく下限を表します。
- これは、ローカルに保存されている行の総数です。 LineCount は最後の検索を指します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var total = UO.HighJournal() + 1;
    UO.Print("Rows: " + Convert.ToString(total));
    return null;
}
```

### 3。境界線の読み取り - スクリプト クラス

**引数と実行の流れ：**

- インデックスは 1 を減算することなく、Journal に直接渡されます。
- インデックスは受信メッセージによって変化する可能性があります。バッファは呼び出し間でフリーズされません。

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
        var index = UO.HighJournal();
        if (Truth(index >= 0))
        {
            var text = UO.Journal(index);
            UO.Print(text);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
