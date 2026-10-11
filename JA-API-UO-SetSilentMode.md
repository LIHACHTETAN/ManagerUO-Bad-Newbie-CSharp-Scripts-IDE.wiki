[Українська](API-UO-SetSilentMode) · [Русский](RU-API-UO-SetSilentMode) · [English](EN-API-UO-SetSilentMode) · [Deutsch](DE-API-UO-SetSilentMode) · [Français](FR-API-UO-SetSilentMode) · [Italiano](IT-API-UO-SetSilentMode) · [Español](ES-API-UO-SetSilentMode) · [繁體中文](ZH-TW-API-UO-SetSilentMode) · [日本語](JA-API-UO-SetSilentMode) · [한국어](KO-API-UO-SetSilentMode)

# UO.SetSilentMode

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.SetSilentMode(object? arg0);
```

ローカルフラグ SilentMode ランタイムを変更します。

## 引数

- `Value` - 0 がオフになります。ゼロ以外の整数にはすべてが含まれます。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- SilentMode を 0/1 として保存します。 GumpLinesResult はフラグを読み取ります。0 では、空ではない結果 GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription がテキスト ウィンドウにさらに出力されて開きます。 1 を使用すると、この追加の表示が抑制されます。返される配列は変更されません。他の Print サウンドとサーバー メッセージは抑制されません。
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- SilentMode を 0/1 として保存します。 GumpLinesResult はフラグを読み取ります。0 では、空ではない結果 GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription がテキスト ウィンドウにさらに出力されて開きます。 1 を使用すると、この追加の表示が抑制されます。返される配列は変更されません。他の Print サウンドとサーバー メッセージは抑制されません。

```csharp
UO.SetSilentMode(1);
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- SilentMode を 0/1 として保存します。 GumpLinesResult はフラグを読み取ります。0 では、空ではない結果 GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription がテキスト ウィンドウにさらに出力されて開きます。 1 を使用すると、この追加の表示が抑制されます。返される配列は変更されません。他の Print サウンドとサーバー メッセージは抑制されません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetSilentMode(0);
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- SilentMode を 0/1 として保存します。 GumpLinesResult はフラグを読み取ります。0 では、空ではない結果 GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription がテキスト ウィンドウにさらに出力されて開きます。 1 を使用すると、この追加の表示が抑制されます。返される配列は変更されません。他の Print サウンドとサーバー メッセージは抑制されません。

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
        ApplyValue(1);
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetSilentMode(value);
    }
}
```
