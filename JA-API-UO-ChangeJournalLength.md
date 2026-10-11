[Українська](API-UO-ChangeJournalLength) · [Русский](RU-API-UO-ChangeJournalLength) · [English](EN-API-UO-ChangeJournalLength) · [Deutsch](DE-API-UO-ChangeJournalLength) · [Français](FR-API-UO-ChangeJournalLength) · [Italiano](IT-API-UO-ChangeJournalLength) · [Español](ES-API-UO-ChangeJournalLength) · [繁體中文](ZH-TW-API-UO-ChangeJournalLength) · [日本語](JA-API-UO-ChangeJournalLength) · [한국어](KO-API-UO-ChangeJournalLength)

# UO.ChangeJournalLength

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.ChangeJournalLength(object? arg0);
```

保持されるクライアント ログ履歴の制限を変更します。

## 引数

- `newLength` — int に変換するレコードの数。ランタイム制限は以下の1; JournalManager は上記の定数からの制限です。MAX_JOURNAL_HISTORY_COUNT。

## 戻り値

void - 戻り値はありません。

## 動作

- 状態JournalLengthを保存し、SetJournalLengthを呼び出します。 JournalManager は、最も古いエントリを新しい制限まで削除することで、既存の履歴を削減します。フィルタリングされたエントリとログ表示は別のメカニズムです。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 100 レコードの履歴 - 直接スクリプト

**引数と実行の流れ：**

- 新しい制限により、保存されるレコードの数が制限されます。

```csharp
UO.ChangeJournalLength(100);
```

### 2。最小限の履歴 - スクリプト関数

**引数と実行の流れ：**

- 制限が減少すると、古いエントリは削除されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ChangeJournalLength(1);
    return null;
}
```

### 3。 Null 入力 - スクリプト クラス

**引数と実行の流れ：**

- ゼロはログをクリアするのではなく、1 に正規化されます。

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
        UO.ChangeJournalLength(0);
        return null;
    }
}
```
