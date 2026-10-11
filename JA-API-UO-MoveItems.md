[Українська](API-UO-MoveItems) · [Русский](RU-API-UO-MoveItems) · [English](EN-API-UO-MoveItems) · [Deutsch](DE-API-UO-MoveItems) · [Français](FR-API-UO-MoveItems) · [Italiano](IT-API-UO-MoveItems) · [Español](ES-API-UO-MoveItems) · [繁體中文](ZH-TW-API-UO-MoveItems) · [日本語](JA-API-UO-MoveItems) · [한국어](KO-API-UO-MoveItems)

# UO.MoveItems

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.MoveItems(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
```

すべての適切なアイテムをあるコンテナから別のコンテナまたは地面に直接移します。アイテムはgraphicとhueによって選択されます。各スタックは完全に転送されます。これは物を運ぶことであり、キャラクターの歩行や MassMove のインタラクティブな起動ではありません。

## 引数

- `Container` — ソースコンテナのシリアル (backpack、「backpack」、名前 AddObject、または 16 進数のID)。コンテンツはすでにダウンロードされている必要があります。 0 は有効な情報源ではありません。 ground はキャラクターの周囲のものを選択しません。バックパックの場合は、self ではなく、backpack を使用してください。
- `ItemsType` - グラフィックアイテム、例: 0x0EED - ゴールド。 ID のものでも、mobile 体でもない。負の数または 0xFFFF - すべてのタイプ。配列/型マスクは受け入れられません。
- `ItemsColor` — 色合いに関すること。 -1 (または他の負の数) および 0xFFFF - 任意。 0 - hue 0 のみ。 serial ではないし、悪名もありません。
- `MoveIntoID` — 宛先コンテナーまたはオブジェクトのエイリアスのシリアル。バックパック用 - backpack。土地の場合 - 番号 0 (また ground/"ground"/UO.Ground())。送信元と宛先は異なっていなければなりません。 -1 は、このコマンドの backpack の短縮形ではありません。バックパックを自動的に交換するのではなく、Self - serial mobile に変更します。
- `X` — ゼロ以外のコンテナの場合、ガンプ内の位置。 -1、-1 は配置をサーバーに任せます。地上 - 世界座標 0..65535 では、両方とも必須であり、負ではありません。ゲーム世界の画面ピクセルでも、ルートの終点でもありません。
- `Y` — ゼロ以外のコンテナの場合、ガンプ内の位置。 -1、-1 は配置をサーバーに任せます。地上 - 世界座標 0..65535 では、両方とも必須であり、負ではありません。ゲーム世界の画面ピクセルでも、ルートの終点でもありません。
- `Z` — 地面に配置したときのワールドの高さ。サイトの実際の高度を使用します (プロトコル範囲 -128..127)。コンテナの例では、0 と指定します。これは機器レイヤのインデックスではありません。
- `DelayMS` — 受け付けられたリクエスト間の遅延 (ミリ秒単位)。実際には、max(GrabDelay, max(0, DelayMS));最後の転送が送信された後も待機が発生します。 350 は 350 項目を意味するものではなく、350 ミリ秒以内の確認を保証するものでもありません。

## 戻り値

登録object?実際には、少なくとも 1 つの転送リクエストが受け入れられた場合は int 1/true を返し、そうでない場合は 0/false を返します。これはアイテムの数ではなく、すべての一致が引き継がれることを保証するものでもありません。サーバーが応答したら、内容を確認します。緊急キャンセルの場合は手続きが中止されるため、false を返却する必要はありません。

## 動作

- 8 つの引数はすべて必須です。元のコンテナの直接の子のリストが一度作成されます。再帰的な走査はありません。バッグがリストに追加されると、開梱されるのではなく、その内容とともに 1 つのアイテムとして移動されます。
- 各一致の現在のスタック全体を取得します。アイテムまたはユニットの数の制限は、このコマンドでは設定されません。このようなシナリオについては、[UO.MassMove](JA-API-UO-MassMove) を参照してください。このサンプルの追加フィルターとして Ignore は使用されません。
- 各アクションの前に、アイテムがまだ元のコンテナ内にあるかどうかが再チェックされます。コンテナ自体/子孫内でコンテナをネストすることが禁止されており、アイテムが利用できない場合はスキップされる可能性があります。キューはトランザクションではありません。すでに送信されたアクションはロールバックされません。
- ソース=0、同一のソース/デスティネーション、または負の X/Y を持つグランドの場合、0 を返し、エラーを報告します。サーバーは解像度、範囲、容量、および最終結果を決定します。物を持ち上げた状態で他の作業を同時に行わないでください。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。選択した宝箱からゴールドを集めてバックパックに入れる - 直接スクリプト

**引数と実行の流れ：**

- 0x0EED - type ゴールド; -1 ～ ItemsColor - 任意の hue。 backpack の後の -1、-1 は、地上ではなくガンプ内の自動位置です。 350 ms - GrabDelay を考慮した、必要な最小遅延。まっすぐに積み重ねられた金はすべて丸ごと取り出されます。

```csharp
var source = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(source == 0) || Truth(source == UO.Backpack()) || !(Truth(UO.Exists(source))))
{
    return null;
}
var sent = UO.MoveItems(source, 0x0EED, -1, "backpack", -1, -1, 0, 350);
if (Truth(Truth(sent) == false))
{
    UO.Print("No gold transfer request was accepted");
}

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。胸ガンプの指定された位置に包帯を置きます - スクリプト関数

**引数と実行の流れ：**

- 0x0E21 - 人体ではなく包帯です。 backpack が送信元、宛先はチェストの serial です。すべての試合は 1 点 30,40 に向けられます。サーバーはスタックをマージしたり、位置を調整したりできます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var destination = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(destination == 0) || Truth(destination == UO.Backpack()) || !(Truth(UO.Exists(destination))))
    {
        return null;
    }

    var sent = UO.MoveItems("backpack", 0x0E21, -1, destination, 30, 40, 0, 350);
    if (Truth(sent != 0))
    {
        UO.Print("Transfer requested; verify the destination contents");
    }

    return null;
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。選択したtypeのすべてのストレートスタックを地面に並べて配置します - シナリオクラス

**引数と実行の流れ：**

- itemType は数量ではなくタイプを指定します。そのストレートスタックはすべてバックパックに入れて持ち運ばれます。 X+1/Y/Z は、同じ高さにある隣接点の例です。斜面/壁の場合は、正しい座標を選択します。ワールドモードでは0の割り当てが必要です。 true は、解放されたバックパックではなく、受け入れられたリクエストのみを示します。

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
        if (!(Truth(DropTypeBesideMe(0x0EED))))
        {
            UO.Print("No ground drop request was accepted");
        }

        return null;
    }

    dynamic DropTypeBesideMe(dynamic itemType)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return false;
        }

        var x = UO.GetX() + 1;
        var y = UO.GetY();
        var z = UO.GetZ();
        return UO.MoveItems("backpack", itemType, -1, 0, x, y, z, 350);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
