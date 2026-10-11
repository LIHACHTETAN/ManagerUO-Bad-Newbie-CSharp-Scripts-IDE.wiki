[Українська](API-UO-PartyMembersList) · [Русский](RU-API-UO-PartyMembersList) · [English](EN-API-UO-PartyMembersList) · [Deutsch](DE-API-UO-PartyMembersList) · [Français](FR-API-UO-PartyMembersList) · [Italiano](IT-API-UO-PartyMembersList) · [Español](ES-API-UO-PartyMembersList) · [繁體中文](ZH-TW-API-UO-PartyMembersList) · [日本語](JA-API-UO-PartyMembersList) · [한국어](KO-API-UO-PartyMembersList)

# UO.PartyMembersList

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.PartyMembersList();
```

Bridge は空ではない Party.Members エントリをフィルタリングして除外し、リスト順に serial を保存します。

## 引数

パラメータはありません。

## 戻り値

地元の Party.Members からの int serial メンバーを配列します。空のエントリ/Serial=0は除外されます。配列は空である可能性があります。

## 動作

- Bridge は空ではない Party.Members エントリをフィルタリングして除外し、リスト順に serial を保存します。この呼び出しではサーバーからグループが更新されず、メンバーも招待されません。
- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- Bridge は空ではない Party.Members エントリをフィルタリングして除外し、リスト順に serial を保存します。

```csharp
var members = UO.PartyMembersList();
UO.Print(UO.GetArrayLength(members));
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Bridge は空ではない Party.Members エントリをフィルタリングして除外し、リスト順に serial を保存します。この呼び出しではサーバーからグループが更新されず、メンバーも招待されません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var members = UO.PartyMembersList();
    if (Truth(UO.GetArrayLength(members) > 0))
    {
        UO.Print(Hex(members[0]));
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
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
        var before = UO.PartyMembersList();
        UO.Wait(500);
        var after = UO.PartyMembersList();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```
