[Українська](API-UO-GetUserStatic) · [Русский](RU-API-UO-GetUserStatic) · [English](EN-API-UO-GetUserStatic) · [Deutsch](DE-API-UO-GetUserStatic) · [Français](FR-API-UO-GetUserStatic) · [Italiano](IT-API-UO-GetUserStatic) · [Español](ES-API-UO-GetUserStatic) · [繁體中文](ZH-TW-API-UO-GetUserStatic) · [日本語](JA-API-UO-GetUserStatic) · [한국어](KO-API-UO-GetUserStatic)

# UO.GetUserStatic

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
string UO.GetUserStatic(object? arg0);
```

保存されたユーザー静的レコードを読み取ります。

## 引数

- `id` - int ID、AddUserStatic によって取得。世界のgraphic/typeやserialではありません。

## 戻り値

string — 保存されたシリアル化されたレコード。不明 ID は空の文字列を返します。

## 動作

- state.UserStatics.TryGetValue は文字列を解析せずに返します。幾何学表記 - "graphic|x|y|z|hue|map";古いテキストエントリは異なるテキストである可能性があります。
- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 保存されたユーザー静的レコードを読み取ります。

```csharp
UO.Print(UO.GetUserStatic(1));
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- state.UserStatics.TryGetValue は文字列を解析せずに返します。幾何学表記 - "graphic|x|y|z|hue|map";古いテキストエントリは異なるテキストである可能性があります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.UserStaticExists(1)))
    {
        UO.Print(UO.GetUserStatic(1));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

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
        var records = UO.GetUserStatics();
        if (Truth(UO.GetArrayLength(records) > 0))
        {
            UO.Print(UO.GetUserStatic(records[0][0]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
