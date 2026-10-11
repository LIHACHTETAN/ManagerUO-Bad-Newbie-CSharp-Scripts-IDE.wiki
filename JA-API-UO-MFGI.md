[Українська](API-UO-MFGI) · [Русский](RU-API-UO-MFGI) · [English](EN-API-UO-MFGI) · [Deutsch](DE-API-UO-MFGI) · [Français](FR-API-UO-MFGI) · [Italiano](IT-API-UO-MFGI) · [Español](ES-API-UO-MFGI) · [繁體中文](ZH-TW-API-UO-MFGI) · [日本語](JA-API-UO-MFGI) · [한국어](KO-API-UO-MFGI)

# UO.MFGI

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.MFGI();
```

現在の検索結果のリストを印刷します。

## 引数

パラメータはありません。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- ExecuteLegacyManualAlias は GetFoundItems を読み取り、各 serial を 0xXXXXXXXX としてフォーマットし、行を「|」で連結します。デリミタ。新しい検索は実行されません。空のリストは空の文字列を返します。
- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 現在の検索結果のリストを印刷します。

```csharp
UO.MFGI();
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- ExecuteLegacyManualAlias は GetFoundItems を読み取り、各 serial を 0xXXXXXXXX としてフォーマットし、行を「|」で連結します。デリミタ。新しい検索は実行されません。空のリストは空の文字列を返します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.FindType("0x0E21");
    UO.MFGI();
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。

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
        UO.MFGI();
        UO.Print(UO.GetArrayLength(UO.GetFoundItems()));
        return null;
    }
}
```
