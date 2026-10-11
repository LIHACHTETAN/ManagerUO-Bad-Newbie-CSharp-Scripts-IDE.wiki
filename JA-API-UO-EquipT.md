[Українська](API-UO-EquipT) · [Русский](RU-API-UO-EquipT) · [English](EN-API-UO-EquipT) · [Deutsch](DE-API-UO-EquipT) · [Français](FR-API-UO-EquipT) · [Italiano](IT-API-UO-EquipT) · [Español](ES-API-UO-EquipT) · [繁體中文](ZH-TW-API-UO-EquipT) · [日本語](JA-API-UO-EquipT) · [한국어](KO-API-UO-EquipT)

# UO.EquipT

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.EquipT(object? arg0, object? arg1);
```

## 引数

- `layer` — 機器レイヤー。線「Rhand」は右手 (1)、「Lhand」は左手 (2) です。数値も使用できます。認識されたすべての名前がレイヤー テーブルにリストされます。文字列「1」は数値 1 を置き換えません。不明な文字列名はエラーの原因となります。物自体の実際のレイヤーを選択します。コマンドはその有効なスロットを変更しません。
- `type` - 1 つの graphic アイテム (例: 0x0F51 - 短剣)。それは特定の物のserial ではなく、また身体mobileのgraphicでもありません。数値または 16 進数値文字列。色は指定されていません: 任意の hue が検索されます。検索には、ナップサックのロードされたサブコンテナが再帰的に含まれます。 -1/0xFFFF は、ここでのワイルドカード検索として、武器の選択には実質的に役に立ちません。レイヤーに一致しない可能性のある最初のものが選択されます。

## 戻り値

void: この C# フォームは値を返しません。その呼び出しを変数に割り当てたり、if で使用したりしないでください。 2 つの整数引数を含むリクエストの受け入れをテストするには、UO.Equipt を使用します。どちらの場合もObjAtLayer、GetTypeを介してサーバーが応答した後、実機を確認してください。

## 動作

- 両方の引数が必要です。まず、FindType がバックパック内のアイテムを探し、次に Equip がその適合性を確認します。検索により、全体的な結果 FindItem/FindCount/GetFoundItems が更新されます。複数の一致がある場合は、検索に適した最初の項目が選択されます。品質、hue、または名前を個別に選択することはできません。
- クライアントは、ウェアラブル フラグ、アイテムの実際のレイヤー (1..29)、およびそれを持ち上げる機能をチェックします。アイテムをロードする必要があります。サーバーはさらに、着用を許可するかどうかを決定します。受け入れられたローカル要求は成功とは証明されません。
- 項目が見つからない場合、void フォームには「項目が見つかりませんでした」というメッセージが表示されます。数値形式は 0 を返します。カラー/serialで特定のアイテムを選択する必要がある場合は、FindTypeとEquipを別々にご使用ください。 [UO.Equip](JA-API-UO-Equip)は、見つかったアイテムのIDを受け取ります。
- 応答を待っている間は、同時に別のアイテムの転送を開始しないでください。アクションを延々と繰り返すのではなく、レイヤーの変化を確認してください。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。文字列レイヤー名でダガーを装備 - 直接スクリプト

**引数と実行の流れ：**

- Rhand ラインは右側のレイヤーを選択します。短剣は荷物を積んだバックパックの中でアクセスできる必要があります。任意の色。引数の数は常に 2 です。

```csharp
if (Truth(UO.Connected()))
{
    UO.EquipT("Rhand", 0x0F51);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。ハンドル番号フォームの失敗 - スクリプト関数

**引数と実行の流れ：**

- 1 - レイヤー、0x0F51 - type。 EquipT からの文字列 C# は void を返します。リクエストの受け入れはその結果によって確認できません。 300 ms - たとえば、短い待機時間。その後何も表示されないことは、決定的なサーバー障害を証明するものではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.EquipT("Rhand", 0x0F51);
    await Delay(300);
    var worn = UO.ObjAtLayer(1);
    if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
    {
        UO.AddObject("equipped_dagger", worn);
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。フル機能: 装着して希望のtype - シナリオクラスを待ちます

**引数と実行の流れ：**

- timeoutMs=2000 は、最大待機時間をミリ秒単位で指定します。 50 ミリ秒ごとにチェックしても、再装備は送信されません。このカスタム関数の true は、クライアントがレイヤー上で目的の type をすでに認識していることを意味します。これは、返される Equipt リクエストの承認よりも強力なチェックです。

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
        if (Truth(UO.Connected()) && !(Truth(await EnsureDagger(2000))))
        {
            UO.Print("Dagger was not confirmed within the timeout");
        }

        return null;
    }

    async Task<dynamic> EnsureDagger(dynamic timeoutMs)
    {
        var worn = UO.ObjAtLayer(1);
        if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
        {
            return true;
        }

        UO.EquipT("Rhand", 0x0F51);
        var started = Now();
        while (Truth(Now() - started < timeoutMs))
        {
            await Delay(50);
            worn = UO.ObjAtLayer(1);
            if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
            {
                return true;
            }
        }

        return false;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```
