[Українська](API-UO-UseFromGround) · [Русский](RU-API-UO-UseFromGround) · [English](EN-API-UO-UseFromGround) · [Deutsch](DE-API-UO-UseFromGround) · [Français](FR-API-UO-UseFromGround) · [Italiano](IT-API-UO-UseFromGround) · [Español](ES-API-UO-UseFromGround) · [繁體中文](ZH-TW-API-UO-UseFromGround) · [日本語](JA-API-UO-UseFromGround) · [한국어](KO-API-UO-UseFromGround)

# UO.UseFromGround

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.UseFromGround(object? arg0);
int UO.UseFromGround(object? arg0, object? arg1);
```

地上/世界で指定された graphic のオブジェクトを検索し、即座にそのアプリケーションを呼び出します。通常、バックパックを開けるなど、近くにある物体に使用されます。このランタイムの重要な機能: 検索は FindType に基づいており、同じ body で mobile も見つけることができます。これは厳密には項目のみの選択ではありません。明示的な半径と最も近い選択範囲を持つ項目の場合は、UseType(..., ground, ...) を使用します。

## 引数

- `type` - 必須 graphic。たとえば、0x0E75 はバックパックです。数値または数値の 16 進文字列。負の数/0xFFFF — 任意の graphic。 0x0190 (男性) や 0x0191 (女性) などの身体値は mobile を選択できます。 type アイテムの代わりに使用しないでください。このフォームでは2種類を同時に送信することはできません。
- `color` - オプションの hue、デフォルト - 1 (任意)。負の数/0xFFFF - 任意、0 - hue 0 のみ。他のパラメータはありません。コンテナ、距離、最近接、および maxZ はこのコマンドに追加されません。

## 戻り値

最初に見つかったオブジェクトの int - serial は、UseObject または 0 に渡されます。これはオブジェクトの数ではなく、graphic や true/false ではありません。オブジェクトは見つかったかもしれませんが、サーバーがその使用を許可していない可能性があります。 id != 0 と期待されるゲーム効果を個別に確認してください。

## 動作

- Ignore を考慮して、現在の FindDistance と FindVertical を使用します。検索コンテナは ground として固定され、ネストされたコンテンツは走査されません。携帯電話にはselfは含まれません。生命、知名度、悪名については別個の制限はありません。
- すべての検索一致で FindItem/FindCount/GetFoundItems を更新しますが、最初の結果のみが適用されます。最も近いものは保証されません。ワールド オブジェクトはモバイルの前にチェックされます。
- バックパック内のアイテムを拾ったり、キャラクターを動かしたり、サーバーの応答やターゲットの終了を待ちません。一致するものがない場合は、メッセージを出力します。アクションを行わずに検索するには、[UO.FindType](JA-API-UO-FindType) を使用します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。標準タイプの横たわっているバックパックを開く - 直接スクリプト

**引数と実行の流れ：**

- type のみ。どれかのhue。現在のFindDistance/FindVerticalが使用されます。バッグ - 最初の結果の ID ですが、必ずしも最も近いものではありません。コンテンツはサーバーが許可した場合にのみ開きます。

```csharp
var bag = UO.UseFromGround(0x0E75);
if (Truth(bag != 0))
{
    UO.AddObject("ground_bag", bag);
}
else
{
    UO.Print("No loaded ground backpack matches the search settings");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。希望の色のバックパックを同じ高さの近くに適用 - スクリプト機能

**引数と実行の流れ：**

- 検索は 2 つのセルと同じ Z に限定されます。色0x0044は例として示されています。アイテムのhueと置き換えてください。エラーが発生しても設定は復元されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var oldDistance = UO.FindDistance();
    var oldZ = UO.FindVertical();
    try
    {
        UO.FindDistance(2);
        UO.FindVertical(0);
        var bag = UO.UseFromGround(0x0E75, 0x0044);
        if (Truth(bag != 0))
        {
            UO.AddObject("colored_ground_bag", bag);
        }
    }
    finally
    {
        UO.FindDistance(oldDistance);
        UO.FindVertical(oldZ);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。明示的な検索範囲を使用した完全な機能 - スクリプト クラス

**引数と実行の流れ：**

- radius は 3 番目の引数 UseFromGround ではなく FindDistance を指定します。 3000 ms — 開封の確認ではなく、例を表示する時間。ウィンドウタイプ 3 - コンテナ。この検索の結果は Find* に残ります。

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
        var selected = OpenGroundBagWithin(2);
        if (Truth(selected != 0))
        {
            await Delay(3000);
            UO.CloseClientUIWindow(3, selected);
        }

        return null;
    }

    dynamic OpenGroundBagWithin(dynamic radius)
    {
        var previous = UO.FindDistance();
        try
        {
            UO.FindDistance(radius);
            return UO.UseFromGround(0x0E75, -1);
        }
        finally
        {
            UO.FindDistance(previous);
        }
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
