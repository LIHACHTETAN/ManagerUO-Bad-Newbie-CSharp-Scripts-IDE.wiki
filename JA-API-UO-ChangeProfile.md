[Українська](API-UO-ChangeProfile) · [Русский](RU-API-UO-ChangeProfile) · [English](EN-API-UO-ChangeProfile) · [Deutsch](DE-API-UO-ChangeProfile) · [Français](FR-API-UO-ChangeProfile) · [Italiano](IT-API-UO-ChangeProfile) · [Español](ES-API-UO-ChangeProfile) · [繁體中文](ZH-TW-API-UO-ChangeProfile) · [日本語](JA-API-UO-ChangeProfile) · [한국어](KO-API-UO-ChangeProfile)

# UO.ChangeProfile

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.ChangeProfile(object? arg0);
```

セッションが切断されたときに、次のセルフクライアント接続用に選択したプロファイルを変更します。

## 引数

- `ProfileName` — 選択したシャードのTryResolveProfileCharacter によって解決された、保存されたプロファイル/キャラクター名。空の/不明な名前は -4 を与えます。
- `Name` — 選択したシャードのTryResolveProfileCharacter によって解決された、保存されたプロファイル/キャラクター名。空の/不明な名前は -4 を与えます。

## 戻り値

int: 0 — 選択範囲が準備されています。 -2 — マネージャー セッションまたは接続/ゲーム ワールドがアクティブです。 -3 — 複数のスクリプトが実行されます。 -4 - プロファイル名/シャードは許可されません。

## 動作

- ChangeProfile は空のシャード/キャラクターを渡します。 ExtChangeProfile では、明示的なシャードとキャラクターが許可されます。マネージャー セッションでは、ClassicUO マネージャーで別のセッションを選択する必要があります。実行中のセッションはそのプロファイルを保存します。
- 成功すると、現在のプロファイルを保存してアンロードし、LastServerName を変更し、設定を保存して次の文字を割り当てます。接続自体は開始されません。 Connect は別途呼び出されます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。失敗コードのチェック - 直接スクリプト

**引数と実行の流れ：**

- 実際に保存されているプロファイル名を使用します。負のコードは失敗を表します。

```csharp
var status = UO.ChangeProfile("ExampleProfile");
UO.Print(Convert.ToString(status));
```

### 2。空の名前 - スクリプト関数

**引数と実行の流れ：**

- 他に違反がなく無効化されたスタンドアロン クライアントは、空の名前に対して -4 を返します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = UO.ChangeProfile("");
    UO.Print(Convert.ToString(status));
    return null;
}
```

### 3。選択が成功した後の接続 - スクリプト クラス

**引数と実行の流れ：**

- Connect はコード 0 の後にのみ呼び出されます。サーバーの応答はまだ確認されていません。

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
        var status = UO.ChangeProfile("ExampleProfile");
        if (Truth(status == 0))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
