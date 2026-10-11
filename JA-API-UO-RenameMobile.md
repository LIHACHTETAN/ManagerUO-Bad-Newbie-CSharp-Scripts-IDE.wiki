[Українська](API-UO-RenameMobile) · [Русский](RU-API-UO-RenameMobile) · [English](EN-API-UO-RenameMobile) · [Deutsch](DE-API-UO-RenameMobile) · [Français](FR-API-UO-RenameMobile) · [Italiano](IT-API-UO-RenameMobile) · [Español](ES-API-UO-RenameMobile) · [繁體中文](ZH-TW-API-UO-RenameMobile) · [日本語](JA-API-UO-RenameMobile) · [한국어](KO-API-UO-RenameMobile)

# UO.RenameMobile

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.RenameMobile(object? arg0, object? arg1);
```

キャラクター/ペットの名前の変更をリクエストします。

## 引数

- `mobile` — シリアル/ID オブジェクト: int、数値/16 進文字列、または確立されたエイリアス (例: "lasttarget")。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `MobID` — シリアル/ID オブジェクト: int、数値/16 進文字列、または確立されたエイリアス (例: "lasttarget")。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `newName` — テキスト経由 ToString;送信済みとして保存されます。
- `NewName` — テキスト経由 ToString;送信済みとして保存されます。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- serial、新しい名前の順です。ブリッジRenameMobile は、GameActions.Rename(serial、名前) を呼び出します。 API は、CanChangeName をチェックしたり、ローカルの Name 自体を変更したりしません。
- サーバーは名前を変更する権限をチェックします。ペットの場合は、まず MobileCanBeRenamed をチェックしてください。リクエストは名前が受け入れられることを保証するものではありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- キャラクター/ペットの名前の変更をリクエストします。

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.MobileCanBeRenamed(id)))
{
    UO.RenameMobile(id, "Companion");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- serial、新しい名前の順です。ブリッジRenameMobile は、GameActions.Rename(serial、名前) を呼び出します。 API は、CanChangeName をチェックしたり、ローカルの Name 自体を変更したりしません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)) && Truth(UO.MobileCanBeRenamed(id)))
    {
        UO.RenameMobile(id, "Guardian");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- サーバーは名前を変更する権限をチェックします。ペットの場合は、まず MobileCanBeRenamed をチェックしてください。リクエストは名前が受け入れられることを保証するものではありません。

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
        RenamePet(UO.GetSerial("lasttarget"), "Companion");
        return null;
    }

    void RenamePet(dynamic id, dynamic name)
    {
        if (Truth(UO.MobileCanBeRenamed(id)) && Truth(Len(name) > 0))
        {
            UO.RenameMobile(id, name);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
