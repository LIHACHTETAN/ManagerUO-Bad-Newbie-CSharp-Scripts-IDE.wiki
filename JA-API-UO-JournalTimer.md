[Українська](API-UO-JournalTimer) · [Русский](RU-API-UO-JournalTimer) · [English](EN-API-UO-JournalTimer) · [Deutsch](DE-API-UO-JournalTimer) · [Français](FR-API-UO-JournalTimer) · [Italiano](IT-API-UO-JournalTimer) · [Español](ES-API-UO-JournalTimer) · [繁體中文](ZH-TW-API-UO-JournalTimer) · [日本語](JA-API-UO-JournalTimer) · [한국어](KO-API-UO-JournalTimer)

# UO.JournalTimer

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.JournalTimer(object? arg0);
```

選択したエントリを変更せずに、現在のインデックスにある行のタイムスタンプ フィールドを読み取ります。

## 引数

- `index` - 必須 int - 現在のインデックス: 0 は最新の行を意味し、1 - 前の行を意味します。インデックスはメッセージが到着するとシフトされます。これは、パターンの serial や ID の変形ではなく、InJournal の陽性結果でもありません。

## 戻り値

int — ランタイムの開始からのミリ秒単位のレコード ラベル。Now() と互換性があります。 0 実行前に記録します。 -1 無効なインデックス/時間。これは記録の時代や 10 分の 1 秒 UO.Timer() ではありません。

## 動作

- 各呼び出しは現在位置を読み取ります。同じレコードの一致したテキストとフィールドの場合は、最初に Journal(インデックス)、次に GetFoundedText/Line* となります。 Null 値は実際のデータである可能性があります。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。新しいレコードフィールド - ダイレクトスクリプト

**引数と実行の流れ：**

- 0 は新しい行のインデックスです。バッファの存在がチェックされます。
- int — ランタイムの開始からのミリ秒単位のレコード ラベル。Now() と互換性があります。 0 実行前に記録します。 -1 無効なインデックス/時間。これは記録の時代や 10 分の 1 秒 UO.Timer() ではありません。

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var value = UO.JournalTimer(0);
    UO.Print(Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。前のレコードフィールド - スクリプト関数

**引数と実行の流れ：**

- 1 は前の行であり、serial=1 ではありません。
- 検索で選択されたエントリGetFoundedText/Line*は変更されません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var value = UO.JournalTimer(1);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。次のアクションの前に値を保存 - スクリプト クラス

**引数と実行の流れ：**

- value は呼び出し時にフィールドをコピーします。待機しても変数は更新されません。
- 現在の行 0 を再度読み取るには、コマンドを再度呼び出します。これはすでに別のエントリである可能性があります。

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
        var value = UO.JournalTimer(0);
        UO.Wait(100);
        UO.Print("Saved value: " + Convert.ToString(value));
        return null;
    }
}
```
