[Українська](API-UO-SetMulPath) · [Русский](RU-API-UO-SetMulPath) · [English](EN-API-UO-SetMulPath) · [Deutsch](DE-API-UO-SetMulPath) · [Français](FR-API-UO-SetMulPath) · [Italiano](IT-API-UO-SetMulPath) · [Español](ES-API-UO-SetMulPath) · [繁體中文](ZH-TW-API-UO-SetMulPath) · [日本語](JA-API-UO-SetMulPath) · [한국어](KO-API-UO-SetMulPath)

# UO.SetMulPath

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.SetMulPath(object? arg0);
```

実行時にパス文字列 mulPath を保存します。

## 引数

- `pathValue` — テキスト経由 ToString;送信済みとして保存されます。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- mulPath = ToString または空の文字列を割り当てます。この機能では、ファイルは開かず、地図データは再ロードされず、パスの利用可能性もチェックされません。
- これは、現在のランタイムの互換性ストレージです。プロジェクトのプライベート mulPath/showZ にはコンシューマがありません。この変更によってアセットが再ロードされたり、高さの表示が変更されることはありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 実行時にパス文字列 mulPath を保存します。

```csharp
UO.SetMulPath("C:\\Ultima Online");
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- mulPath = ToString または空の文字列を割り当てます。この機能では、ファイルは開かず、地図データは再ロードされず、パスの利用可能性もチェックされません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetMulPath("");
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- これは、現在のランタイムの互換性ストレージです。プロジェクトのプライベート mulPath/showZ にはコンシューマがありません。この変更によってアセットが再ロードされたり、高さの表示が変更されることはありません。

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
        ApplyValue("C:\\Ultima Online");
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetMulPath(value);
    }
}
```
