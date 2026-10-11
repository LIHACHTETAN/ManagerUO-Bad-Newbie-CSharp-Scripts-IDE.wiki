[Українська](API-UO-ReqProfile) · [Русский](RU-API-UO-ReqProfile) · [English](EN-API-UO-ReqProfile) · [Deutsch](DE-API-UO-ReqProfile) · [Français](FR-API-UO-ReqProfile) · [Italiano](IT-API-UO-ReqProfile) · [Español](ES-API-UO-ReqProfile) · [繁體中文](ZH-TW-API-UO-ReqProfile) · [日本語](JA-API-UO-ReqProfile) · [한국어](KO-API-UO-ReqProfile)

# UO.ReqProfile

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.ReqProfile();
void UO.ReqProfile(object? arg0);
```

キャラクターの既知のプロフィールテキストを印刷します。

## 引数

- `mobile` - オプションの serial/エイリアス。引数なし - 「lasttarget」。これはローカル設定プロファイル ClassicUO ではありません。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- ExecuteLegacyManualAlias は GetProfile を呼び出し、次に SystemMessage を呼び出します。 Bridge.GetProfile は RequestProfile を送信し、25 ミリ秒の一時停止を伴い、最大 3 秒間で CharacterPanels.Profile.CurrentText をチェックします。既存のテキストはすぐに返すことができます。タイムアウトがあると、メッセージが表示され、空の行が表示されます。このコマンドはテキストを出力しますが、テキストを返しません。
- string の値には、UO.GetProfile を使用します。テキストの存在は、名前変更が成功したことやキャラクターのステータスを証明するものではありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- キャラクターの既知のプロフィールテキストを印刷します。

```csharp
UO.ReqProfile();
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- ExecuteLegacyManualAlias は GetProfile を呼び出し、次に SystemMessage を呼び出します。 Bridge.GetProfile は RequestProfile を送信し、25 ミリ秒の一時停止を伴い、最大 3 秒間で CharacterPanels.Profile.CurrentText をチェックします。既存のテキストはすぐに返すことができます。タイムアウトがあると、メッセージが表示され、空の行が表示されます。このコマンドはテキストを出力しますが、テキストを返しません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ReqProfile("self");
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- string の値には、UO.GetProfile を使用します。テキストの存在は、名前変更が成功したことやキャラクターのステータスを証明するものではありません。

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.ReqProfile(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
