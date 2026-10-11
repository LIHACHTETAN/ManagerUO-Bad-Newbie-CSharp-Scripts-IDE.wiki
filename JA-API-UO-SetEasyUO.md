[Українська](API-UO-SetEasyUO) · [Русский](RU-API-UO-SetEasyUO) · [English](EN-API-UO-SetEasyUO) · [Deutsch](DE-API-UO-SetEasyUO) · [Français](FR-API-UO-SetEasyUO) · [Italiano](IT-API-UO-SetEasyUO) · [Español](ES-API-UO-SetEasyUO) · [繁體中文](ZH-TW-API-UO-SetEasyUO) · [日本語](JA-API-UO-SetEasyUO) · [한국어](KO-API-UO-SetEasyUO)

# UO.SetEasyUO

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.SetEasyUO(object? arg0, object? arg1);
```

文字列値を Windows レジストリ EasyUO に書き込みます。

## 引数

- `number` — int 値の番号。* プレフィックスのない double でフォーマットされます。
- `value` — テキスト経由 ToString;送信済みとして保存されます。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- Windows では、書き込み権限、SetValue(decimalNumber,value,RegistryValueKind.string) を使用して HKCU\Software\EasyUO を開く/作成します。他の OS では、メッセージが表示されますが、記録されません。
- これは、現在のユーザーのレジストリ内の外部永続エントリであり、スコープ指定されたグローバル ランタイムやゲーム serial ではありません。この機能ではレジストリアクセスエラーは隠蔽されません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 文字列値を Windows レジストリ EasyUO に書き込みます。

```csharp
UO.SetEasyUO(9001, "manual-example");
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Windows では、書き込み権限、SetValue(decimalNumber,value,RegistryValueKind.String) を使用して HKCU\Software\EasyUO を開く/作成します。他の OS では、メッセージが表示されますが、記録されません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetEasyUO(9001, "");
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- これは、現在のユーザーのレジストリ内の外部永続エントリであり、スコープ指定されたグローバル ランタイムやゲーム serial ではありません。この機能ではレジストリアクセスエラーは隠蔽されません。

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
        UO.SetEasyUO(9001, "manual-example");
        UO.Print(UO.GetEasyUO(9001));
        return null;
    }
}
```
