[Українська](API-UO-TargetByResource) · [Русский](RU-API-UO-TargetByResource) · [English](EN-API-UO-TargetByResource) · [Deutsch](DE-API-UO-TargetByResource) · [Français](FR-API-UO-TargetByResource) · [Italiano](IT-API-UO-TargetByResource) · [Español](ES-API-UO-TargetByResource) · [繁體中文](ZH-TW-API-UO-TargetByResource) · [日本語](JA-API-UO-TargetByResource) · [한국어](KO-API-UO-TargetByResource)

# UO.TargetByResource

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.TargetByResource(object? arg0, object? arg1);
```

graphicでアイテムを検索し、指定されたターゲットを準備し、見つかったアイテムを使用します。

## 引数

- `ObjID` — シリアル/ID オブジェクト: int、数値/16 進文字列、または確立されたエイリアス (例: "lasttarget")。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `Resource` — 検索するグラフィック/type アイテム、ResolveType が許可されます。これは Pascal API のリソース フィールド番号ではありません。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- この実装では、FindType(ResolveType(リソース), -1, 0, -1, true) が項目を検索します。 != 0 が見つかった場合、最初に Bridge.WaitTargetObject(ObjID)、次に Bridge.UseObject(見つかった)。
- 何も見つかりませんでした。何もインストールまたは使用されていません。このコマンドは、別個のリソース ターゲット パケットを送信しません。 scope=0 は、インベントリの内容/装備を含む、RootContainer=Player.Serial を持つアイテムを選択します。 recursive=true はブリッジに渡されますが、このscope0 ブランチ自体は RootContainer を使用します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- graphicでアイテムを検索し、指定されたターゲットを準備し、見つかったアイテムを使用します。

```csharp
UO.TargetByResource("self", "0x0E21");
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- この実装では、FindType(ResolveType(リソース), -1, 0, -1, true) が項目を検索します。 != 0 が見つかった場合、最初に Bridge.WaitTargetObject(ObjID)、次に Bridge.UseObject(見つかった)。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.TargetByResource("lasttarget", "0x0E21");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 何も見つかりませんでした。何もインストールまたは使用されていません。このコマンドは、別個のリソース ターゲット パケットを送信しません。 scope=0 は、インベントリの内容/装備を含む、RootContainer=Player.Serial を持つアイテムを選択します。 recursive=true はブリッジに渡されますが、このscope0 ブランチ自体は RootContainer を使用します。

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
        UO.TargetByResource("self", "0x0E21");
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```
