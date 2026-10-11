[Українська](API-UO-FindDistance) · [Русский](RU-API-UO-FindDistance) · [English](EN-API-UO-FindDistance) · [Deutsch](DE-API-UO-FindDistance) · [Français](FR-API-UO-FindDistance) · [Italiano](IT-API-UO-FindDistance) · [Español](ES-API-UO-FindDistance) · [繁體中文](ZH-TW-API-UO-FindDistance) · [日本語](JA-API-UO-FindDistance) · [한국어](KO-API-UO-FindDistance)

# UO.FindDistance

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.FindDistance();
void UO.FindDistance(object? arg0);
```

デフォルトの水平検索半径を読み取るか変更します。

## 引数

- `value` - オプションのint。引数なし - 読み取り;値 — 設定。値は 0..255 の範囲に制限されます。マイナスはノーリミットではなく0になります。新しいランタイム: 18;復元された状態には異なる値が含まれる場合があります。小数はゼロに切り捨てられます。数値文字列 double/0x も使用できます。暗黙的な変換を回避するには、int を使用します。

## 戻り値

引数なし: int は現在の制限 (セル内の距離) であり、ID、オブジェクトの数、または bool は見つかりません。 0 は失敗ではなくゼロ限界を意味します。値あり: void - 値なし。これはtrue/false や古い設定ではありません。インストールしたら、FindDistance() を読み取って、保存されている値を確認します。

## 動作

- 距離: クライアント範囲の現在の参照点からの max(abs(dx), abs(dy))。対角線上の正方形は 1 つとしてカウントされます。境界線がオンになります。 0 の場合、同じ X/Y 上のオブジェクトのみが適しています。モバイルの移動の場合、距離にはステップのキューの最終位置が考慮されます。
- 設定は現在のスクリプトのランタイムに保存されます。そのプロシージャでは単一の値が使用されます。独立したランタイムには個別の設定があります。読み取りと書き込みでは、検索、FindItem/FindCount/GetFoundItems のクリア、パケットの送信、キャラクターの移動、または遠くのオブジェクトのロードはトリガーされません。
- FindTypeEx と FindTypesArrayEx は、地上で探索するときにこれらの制限を使用しますが、コンテナ内では使用しません。残りのフィルターは、type、hue、Ignore、およびロードされたオブジェクトの存在です。 FindAtCoord は両方の制限を無視します。拡張コマンドでは、明示的な距離/maxZ で設定をオーバーライドできます。このようなパラメータの -1 は、設定自体を -1 に設定するのではなく、設定を取得することを意味します。 FindList はコンテナを検索するときに Z もフィルタリングします。指定されたコンテナ例外は適用されません。
- 一時的に検索する前に、値を保存して、Finally に戻します。インストールは自動的にはキャンセルされません。最後に、正常に完了し、スクリプト エラーが捕捉された場合に動作します。非常停止をクリーニング機構として使用することはできません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。読み取り、設定、および範囲制限 - 直接スクリプト

**引数と実行の流れ：**

- 前回は実際の設定を保存します。 value:=5 は通常の制限を設定します。 1000は255までのリミットを示します。 Print は、引数なしの別の呼び出しとして結果を読み取ります。ようやく以前に戻ります。

```csharp
var previous = UO.FindDistance();
try
{
    UO.FindDistance(5);
    UO.Print(Convert.ToString(UO.FindDistance()));
    UO.FindDistance(1000);
    UO.Print(Convert.ToString(UO.FindDistance()));
}
finally
{
    UO.FindDistance(previous);
}
```

### 2。 Temporary Ground Search - Script Function

**引数と実行の流れ：**

- 前に呼び出しコードの設定を保存します。 5 は FindDistance のみを変更します。 2 番目の制限は変わりません。 0x0EED - ゴールドグラフィック、-1 - 任意の hue、Container=-1 - ワールド、false - コンテナ再帰なし。 ID - 1 serial; != 0 は空き状況を確認します。 FindCount はオブジェクト/スタック全体をカウントします。最後に、結果のリストではなく、設定を復元します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.FindDistance();
    try
    {
        UO.FindDistance(5);
        var id = UO.FindTypeEx(0x0EED, -1, -1, false);
        if (Truth(id != 0))
        {
            UO.Print(Hex(id) + ":" + Convert.ToString(UO.FindCount()));
        }
        else
        {
            UO.Print("0");
        }
    }
    finally
    {
        UO.FindDistance(previous);
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。フル機能 CountGroundInRange - スクリプトクラス

**引数と実行の流れ：**

- CountGroundInRange(graphic, 半径, 高さ) は両方の制限を保存し、半径=5 と高さ=10 を設定し、graphic=0x0EED を探して、FindCount() を返します。スタックは 1 つのオブジェクトとみなされます。完全な関数は Main の後に与えられます。最終的には、リターンで終了する場合でも両方の制限を復元します。検索結果は引き続き利用可能です。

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
        var count = CountGroundInRange(0x0EED, 5, 10);
        UO.Print(Convert.ToString(count));
        return null;
    }

    dynamic CountGroundInRange(dynamic graphic, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypeEx(graphic, -1, -1, false);
            return UO.FindCount();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }
}
```
