[Українська](API-UO-FillNewWindow) · [Русский](RU-API-UO-FillNewWindow) · [English](EN-API-UO-FillNewWindow) · [Deutsch](DE-API-UO-FillNewWindow) · [Français](FR-API-UO-FillNewWindow) · [Italiano](IT-API-UO-FillNewWindow) · [Español](ES-API-UO-FillNewWindow) · [繁體中文](ZH-TW-API-UO-FillNewWindow) · [日本語](JA-API-UO-FillNewWindow) · [한국어](KO-API-UO-FillNewWindow)

# UO.FillNewWindow

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.FillNewWindow(object? arg0);
```

テキスト ウィンドウをクリアし、1 行追加して表示します。

## 引数

- `S` — 行テキスト。値はstringに変換されます。

## 戻り値

void - 戻り値はありません。

## 動作

- TextPrint の前に、TextClear が実行されます。以前に蓄積された行は削除されます。
- TextPrint は行を追加し、YokoTextWindowGump 自体を表示します。 TextOpen はオープン状態を確保します。バッファがオーバーフローすると、最も古い行が削除されます。これは別のテキスト ウィンドウであり、サーバー ガンプや UO.GetInfo ではありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。行を表示 - 直接スクリプト

**引数と実行の流れ：**

- テキストはクライアントのテキスト ウィンドウに送信されます。

```csharp
UO.FillNewWindow("Status ready");
```

### 2。変数からのテキスト - スクリプト関数

**引数と実行の流れ：**

- 文字列はローカル電流 HP から形成されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = "HP: " + Convert.ToString(UO.GetHP());
    UO.FillNewWindow(status);
    return null;
}
```

### 3。連続した 2 行 - スクリプト クラス

**引数と実行の流れ：**

- 2 番目のコマンドは内容を置き換えます。残っているのは 2 番目です。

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
        UO.FillNewWindow("first");
        UO.FillNewWindow("second");
        return null;
    }
}
```
