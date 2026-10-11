[Українська](API-UO-SetContextMenuHook) · [Русский](RU-API-UO-SetContextMenuHook) · [English](EN-API-UO-SetContextMenuHook) · [Deutsch](DE-API-UO-SetContextMenuHook) · [Français](FR-API-UO-SetContextMenuHook) · [Italiano](IT-API-UO-SetContextMenuHook) · [Español](ES-API-UO-SetContextMenuHook) · [繁體中文](ZH-TW-API-UO-SetContextMenuHook) · [日本語](JA-API-UO-SetContextMenuHook) · [한국어](KO-API-UO-SetContextMenuHook)

# UO.SetContextMenuHook

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.SetContextMenuHook(object? arg0, object? arg1);
```

コンテキスト メニュー項目の 1 回限りの選択を登録します。

## 引数

- `MenuID` — メニューオブジェクトのシリアル。uint に縮小されます。 0 はすべての serial に適合します。これはサーバーガンプIDではありません。
- `EntryNumber` — ゼロ点インデックス。負の値を指定すると、保留中のコンテキスト フックが無効になります。 0..GetArrayLength(UO.GetContextMenu())-1。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- Bridge はデータを _manager.SetContextMenuHook に渡します。ここには、_contextMenuSerial/_contextMenuEntry が保存されます。 ProcessMenuHooks ハンドラーは、既存の一致するコンテキスト メニューを待ちます。
- SelectYokoItem が成功すると、フィールドは 0/-1 にクリアされます。メニューはこのセッターによって要求されません。RequestContextMenu を単独で使用してください。呼び出し自体は、サーバーのアクションをブロックしたり確認したりしません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- コンテキスト メニュー項目の 1 回限りの選択を登録します。

```csharp
UO.SetContextMenuHook(0, 0);
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Bridge はデータを _manager.SetContextMenuHook に渡します。ここには、_contextMenuSerial/_contextMenuEntry が保存されます。 ProcessMenuHooks ハンドラーは、既存の一致するコンテキスト メニューを待ちます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("lasttarget");
    UO.SetContextMenuHook(UO.Hex2Int(id), 0);
    UO.RequestContextMenu(id);
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- SelectYokoItem が成功すると、フィールドは 0/-1 にクリアされます。メニューはこのセッターによって要求されません。RequestContextMenu を単独で使用してください。呼び出し自体は、サーバーのアクションをブロックしたり確認したりしません。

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
        UO.SetContextMenuHook(0, -1);
        UO.Print(UO.GetContextMenu());
        return null;
    }
}
```
