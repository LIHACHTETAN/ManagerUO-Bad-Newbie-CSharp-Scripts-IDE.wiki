[Українська](API-UO-CancelGump) · [Русский](RU-API-UO-CancelGump) · [English](EN-API-UO-CancelGump) · [Deutsch](DE-API-UO-CancelGump) · [Français](FR-API-UO-CancelGump) · [Italiano](IT-API-UO-CancelGump) · [Español](ES-API-UO-CancelGump) · [繁體中文](ZH-TW-API-UO-CancelGump) · [日本語](JA-API-UO-CancelGump) · [한국어](KO-API-UO-CancelGump)

# UO.CancelGump

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.CancelGump();
void UO.CancelGump(object? arg0);
```

互換性のあるリゾルバー CloseSimpleGump を介して、選択したサーバーガンプを閉じます。

## 引数

- `gumpId` - オプションのint/数値。リゾルバーは、まず一致するサーバー/ローカル serial を検索し、次にサーバーのガンプ インデックスを検索します。引数なしでは、-1 が渡され、最後のガンプが選択されます。

## 戻り値

void - 戻り値はありません。

## 動作

- gumpId という名前の引数は、ID のみを検索することを保証しません。サーバーガンプのCloseGumpUnsafeはボタン0を送信し、ローカルウィンドウを削除します。ガンプが見つからない場合、アクションはありません。これはCancelMenu ではなく、保留中の WaitGump をクリアするものでもありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。最後のガンプを閉じる - 直接スクリプト

**引数と実行の流れ：**

- 引数のないフォームでは、利用可能な最新のサーバー ガンプが選択されます。

```csharp
UO.CancelGump();
```

### 2。既知のID - スクリプト関数によってガンプを閉じる

**引数と実行の流れ：**

- 最初のガンプの実際の ID が使用されます。リストは通話の間に変更される場合があります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetGumpID(0);
    if (Truth(id != 0))
    {
        UO.CancelGump(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。明示的な最後のインデックス - スクリプト クラス

**引数と実行の流れ：**

- 値 -1 は、リゾルバー内の最後のガンプを明示的に選択します。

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
        UO.CancelGump(-1);
        return null;
    }
}
```
