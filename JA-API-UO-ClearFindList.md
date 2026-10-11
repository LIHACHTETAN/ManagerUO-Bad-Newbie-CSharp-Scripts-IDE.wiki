[Українська](API-UO-ClearFindList) · [Русский](RU-API-UO-ClearFindList) · [English](EN-API-UO-ClearFindList) · [Deutsch](DE-API-UO-ClearFindList) · [Français](FR-API-UO-ClearFindList) · [Italiano](IT-API-UO-ClearFindList) · [Español](ES-API-UO-ClearFindList) · [繁體中文](ZH-TW-API-UO-ClearFindList) · [日本語](JA-API-UO-ClearFindList) · [한국어](KO-API-UO-ClearFindList)

# UO.ClearFindList

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.ClearFindList();
void UO.ClearFindList(object? arg0);
```

現在のランタイムの 1 つの名前付き検索セット、またはすべてのセット AddFindList の定義を削除します。ルールが蓄積するのを防ぐためにフィルターを再構成する前に使用されます。

## 引数

- `list` — ルールセットの名前 (例: 「loot」)。 | を付けずに文字列を渡します。この文字はレコード内の区切り文字として使用されます。名前では大文字と小文字は区別されません。これは、serial コンテナーや見つかったアイテムの配列ではありません。引数が欠落している場合、このランタイムの AddFindList のすべての定義が削除されます。

## 戻り値

void: 戻り値はありません。呼び出しを変数に割り当てたり、true/1 でテストしたりしないでください。定義の状態は推測できます UO.InfoFindList();検索自体は、UO.FindList() 経由で個別に起動されます。

## 動作

- 定義は、指定されたスクリプト ランタイムの状態になります。独立した他のランタイムには独自のセットがあります。 IDE ウィンドウを閉じても、これらのルールはクリアされません。これは設定ファイルやグローバル ゲーム オブジェクトのリストではありません。
- AddFindList はエントリを最後に追加します。繰り返しは削除されません。キットを再プロビジョニングするには、まず ClearFindList("name") を呼び出します。定義を変更しても、すでに受信したFindItem/FindCount/GetFoundItemsはクリアされません。
- レコードにはテキスト フィールドが保存されます。数値リテラル 0x0EED は「3821」として保存され、文字列「0x0EED」は「0x0EED」として保存されます。検索では両方のオプションが数値に変換され、DeleteFindList は保存されたテキストを比較します。追加時も削除時も同じフォームを使用してください。
- FindList の不明な名前は空の登録セットではありません。エンジンはそれを数値型のリストとして解析しようとします。数値以外の名前を使用すると、変換エラーが発生します。最後のエントリを削除した後、その名前を検索する前に新しいセットを作成してください。
- 存在しない名前は安全です。何も削除されません。このコマンドは、ゲーム アイテムの削除、Ignore のクリア、または移動のキャンセルを行いません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 1 つのセットの再構成 - 直接スクリプト

**引数と実行の流れ：**

- BuildLoot 内では戦利品のみがクリアされます。このスクリプトの他の名前付きセットは保存されます。

```csharp
BuildLoot();
BuildLoot();
UO.InfoFindList();

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}
```

### 2。季節セットを交換し、予備を保持 - スクリプト機能

**引数と実行の流れ：**

- SEASON レジスタは重要ではありません。予備が残っています。今シーズンは新しい type/hue のみです。クリーニング後、最初にレコードが追加され、その後、名前による検索が許可されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddFindList("reserve", 0x0EED);
    UO.AddFindList("season", 0x0F7A);
    UO.ClearFindList("SEASON");
    UO.AddFindList("season", 0x0EED, 0x0044);
    UO.InfoFindList();
    return null;
}
```

### 3。新しいスクリプト モードの前に完全にリセット - スクリプト クラス

**引数と実行の流れ：**

- ClearFindList() は現在のランタイムのすべての定義に影響を与えるため、ライブラリ プロシージャには通常、自己名前付きフォームの方が適しています。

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
        UO.AddFindList("old_loot", 0x0EED);
        UO.AddFindList("old_watch", 0x0190);
        UO.AddFindList("old_watch", 0x0191);
        UO.ClearFindList();
        UO.AddFindList("current", 0x0F7A, -1);
        var found = UO.FindList("current", "backpack");
        if (Truth(found != ""))
        {
            UO.AddObject("current_supply", found);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
