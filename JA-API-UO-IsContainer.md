[Українська](API-UO-IsContainer) · [Русский](RU-API-UO-IsContainer) · [English](EN-API-UO-IsContainer) · [Deutsch](DE-API-UO-IsContainer) · [Français](FR-API-UO-IsContainer) · [Italiano](IT-API-UO-IsContainer) · [Español](ES-API-UO-IsContainer) · [繁體中文](ZH-TW-API-UO-IsContainer) · [日本語](JA-API-UO-IsContainer) · [한국어](KO-API-UO-IsContainer)

# UO.IsContainer

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.IsContainer(object? arg0);
```

ロードされたアイテムのグラフィック タイプのタイルデータ内のコンテナ フラグを確認します。

## 引数

- `ObjID` — 特定のオブジェクトの必須 serial/ID: int、16 進文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または name AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しいターゲットを開きません。

## 戻り値

int 1 - 既知のアイテムの graphic データにコンテナ属性があります。 int 0 - そのような兆候はありません。オブジェクトは mobile で、不明または削除されています。これはコンテナ内の物の数ではなく、ガンプが開いている兆候でも、中身へのアクセスの確認でもありません。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

## 動作

- ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。
- 結果は読書の瞬間を指します。 UO.Wait またはその他のアクションの後、オブジェクトとそのフラグが変更される場合があります。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。最後に使用したアイテムを確認する - 直接スクリプト

**引数と実行の流れ：**

- item はオブジェクト lastobject の serial であり、その type ではありません。
- このコマンドはコンテナー属性を読み取るだけで、オープンしません。

```csharp
var item = UO.GetSerial("lastobject");
if (Truth(UO.IsContainer(item)))
{
    UO.Print("Known container: " + item);
}
else
{
    UO.Print("Not a known container");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。検索前にコンテナを選択 - スクリプト関数

**引数と実行の流れ：**

- バッグは事前に選択し、中身をクライアントに知らせる必要があります。
- FindType は、type ゴールド、任意の hue および serial コンテナを受け取ります。結果が空であっても、サーバー コンテナが空であることは証明されません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bag = UO.GetSerial("lasttarget");
    if (Truth(UO.IsContainer(bag)))
    {
        var found = UO.FindType(0x0EED, -1, bag);
        UO.Print("Known gold item: " + found);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。存在と分類を個別に確認 - シナリオクラス

**引数と実行の流れ：**

- Exists と IsContainer は、同じ serial についての異なる質問に答えます。
- tiledata が不適切であるか、まだ利用できない場合、分類は予期されたものと異なる可能性があります。胸の権利を確認するためにそれを使用しないでください。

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
        var bag = UO.GetSerial("backpack");
        var exists = UO.Exists(bag);
        var container = UO.IsContainer(bag);
        UO.Print("Loaded: " + Convert.ToString(exists));
        UO.Print("Container flag: " + Convert.ToString(container));
        return null;
    }
}
```
