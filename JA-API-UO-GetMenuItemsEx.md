[Українська](API-UO-GetMenuItemsEx) · [Русский](RU-API-UO-GetMenuItemsEx) · [English](EN-API-UO-GetMenuItemsEx) · [Deutsch](DE-API-UO-GetMenuItemsEx) · [Français](FR-API-UO-GetMenuItemsEx) · [Italiano](IT-API-UO-GetMenuItemsEx) · [Español](ES-API-UO-GetMenuItemsEx) · [繁體中文](ZH-TW-API-UO-GetMenuItemsEx) · [日本語](JA-API-UO-GetMenuItemsEx) · [한국어](KO-API-UO-GetMenuItemsEx)

# UO.GetMenuItemsEx

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.GetMenuItemsEx(object? arg0);
```

すでに開いている古いサーバーメニューの項目を読み取ります。

## 引数

- `Caption` — 古いサーバー メニューのタイトルの部分文字列。 OrdinalIgnoreCase を検索してください。空の行は任意のヘッダーと一致します。

## 戻り値

文字列の配列。文字列 graphicHex|hueHex|インデックス|名前、たとえば、0x0001|0x0000|1|選択。適切なメニューが見つからない場合は、空の配列が返されます。

## 動作

- 一致するタイトル部分文字列を持つ最後の非廃棄メニューが選択されます。このコマンドはメニューを開いたり、フックを配置したり、項目を選択したりしません。これはコンテキスト メニューや通常のサーバー ガンプではありません。
- 次数はモデルの点に対応します。リストはスナップショットです。その後メニューを変更しても、保存された配列は更新されません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。すべての項目を表示 - 直接スクリプト

**引数と実行の流れ：**

- 空の配列はループセーフです。

```csharp
var items = UO.GetMenuItemsEx("");
for (int i = (int)(0); i <= ArrayLength(items)-1; i += (int)(1))
{
    UO.Print(items[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2。最初のポイントはスクリプト機能です

**引数と実行の流れ：**

- インデックス 0 は、サイズを確認した後にのみ読み取られます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetMenuItemsEx("");
    if (Truth(ArrayLength(items) > 0))
    {
        UO.Print(items[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。閉じる前にスナップショットを保存 - スクリプト クラス

**引数と実行の流れ：**

- サーバー メニューをキャンセルした後も、アレイは引き続き使用できます。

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
        var items = UO.GetMenuItemsEx("");
        UO.CloseMenu();
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
