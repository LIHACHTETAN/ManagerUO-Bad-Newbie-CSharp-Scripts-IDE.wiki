[Українська](API-UO-FindMobile) · [Русский](RU-API-UO-FindMobile) · [English](EN-API-UO-FindMobile) · [Deutsch](DE-API-UO-FindMobile) · [Français](FR-API-UO-FindMobile) · [Italiano](IT-API-UO-FindMobile) · [Español](ES-API-UO-FindMobile) · [繁體中文](ZH-TW-API-UO-FindMobile) · [日本語](JA-API-UO-FindMobile) · [한국어](KO-API-UO-FindMobile)

# UO.FindMobile

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.FindMobile();
int UO.FindMobile(object? arg0);
int UO.FindMobile(object? arg0, object? arg1);
int UO.FindMobile(object? arg0, object? arg1, object? arg2);
int UO.FindMobile(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.FindMobile(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

ジョイント文字列フィルターを使用して、ロードされた最も近い 1 つのキャラクター/クリーチャーを検索します。プレイヤー本人は対象外となります。

## 引数

- `stateFilter` - 通常はすべて / 生きている / 死んでいます。オプション。実装内のすべての引数はフィルター文字列であるため、1 つの引数で複数の単語を組み合わせることができます。
- `rangeFilter` - 通常、すべて / 近い (0..4) / 中 (5..9) / 遠い (10 から合計半径まで)。この位置では数値半径は受け入れられません。全体の制限は UO.FindDistance(value) を通じて変化します。
- `verticalFilter` - すべて / 上 / 下。上:candidate.Z > self.Z、下:candidate.Z < self.Z。これはフロアまたは Z の数値許容差ではありません。
- `directionOrKind` — 4 つの引数を持つフォームの 4 番目の位置: all、北/南/東/西、または人間/NPC/Mob。複合文字列も可能です。
- `directionFilter` — 5 つの引数を持つフォームの 4 番目の位置: all または比較 X/Y 北/南/東/西。これはself を基準とした相対的な位置であり、視点の方向ではありません。
- `kindFilter` - 5 番目の位置: すべて / 人間 / NPC / Mob。人間には男性と女性のボディが含まれます: 0x0190 - 男性の人間、0x0191 - 女性の人間、および標準的なエルフ/ガーゴイルとゴーストのボディ。完全なリスト: 人間。 NPC - IsNpc と人間。暴徒 - IsNpc で人間ではありません。モンスターや女性という言葉は受け入れられません。

## 戻り値

int: 1 つの mobile の serial、または一致しない場合は 0。それは数量でも、配列でも、type や bool でもありません。チェックが見つかりました != 0 は結果が存在することを意味します。比較が見つかりました == true は C# では無効です: int は bool と比較できません。

## 動作

- UO.FindMobile: 0 ～ 5 引数に適用されます。欠落している末尾の引数はすべてです。各引数には、スペース、タブ、カンマ、セミコロン、| で区切られた 1 つの単語または複数の単語を含めることができます。または+。すべての条件は AND を通じて結合されます。記号 |ここではORという意味ではありません。
- 検索はダウンロードされたモバイルのみを参照し、self を除外し、距離を最大 (1、UO.FindDistance()) に制限します。距離は、ルール max(abs(dx), abs(dy)) に従って測定されます。対角線上の正方形は 1 つとしてカウントされます。移動するオブジェクトの場合、距離にはステップのキューが考慮され、X/Y/Z の比較により現在の座標が読み取られます。
- 適切なものの中から最も近いものが選択されます。等距離 - 小さい serial。 true/false、カウントまたは配列ではなく、int serial または 0 を返します。
- UO.FindMobile は FindItem/FindCount/GetFoundItems を変更せず、Ignore および UO.FindVertical を適用せず、視認性、通行可能性、視線をチェックしません。リモート オブジェクトを移動したり、ターゲットにしたり、ロードしたりすることはありません。
- 数値の半径/Z/方向、モンスター、北東、北西、南東、南西という単語はフィルターではありません。未知の単語があると、候補をチェックするときにエラーが発生します。候補者がいない場合、このセクションは実行されない可能性があります。斜めのエリアの場合は北東などを組み合わせます。数値検証の場合は、見つかったオブジェクトのプロパティまたは UO.GetMobiles() を使用します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。検索と結果の確認 - 直接スクリプト

**引数と実行の流れ：**

- すべて合格、すべて合格: オブジェクトの高さは厳密にキャラクターの Z よりも大きいです。等しい Z は適切ではありません。
- 0 はプロパティが読み取られる前に処理されます。 Print は ID、名前と身長を示します。ゲームアクションはトリガーされません。

```csharp
var found = UO.FindMobile("all", "all", "above");
if (Truth(found == 0))
{
    UO.Print("No matching mobile");
    return null;
}
UO.Print("ID: " + Convert.ToString(found) + " | Name: " + UO.GetName(found));
UO.Print("Z: " + Convert.ToString(UO.GetZ(found)) + " | Self Z: " + Convert.ToString(UO.GetZ("self")));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。条件と時間半径の組み合わせ - スクリプト関数

**引数と実行の流れ：**

- 18 - 外部制限。生きている、近い、すべて、すべて、モブは協力条件を設定します。近い場合は 4 までの範囲、中程度 - 5..9、遠い場合 - 10 までです。
- 最後に、正常に完了するかエラーが処理された場合に、前の半径を返します。このスクリプトはワールドの読み込みを拡張しません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.FindDistance();
    try
    {
        UO.FindDistance(18);
        var found = UO.FindMobile("alive", "near", "all", "all", "mob");
        if (Truth(found != 0))
        {
            UO.Print("Match: " + Convert.ToString(found));
            UO.Print("Distance: " + Convert.ToString(UO.GetDistance(found)));
        }
        else
        {
            UO.Print("No match in the loaded area");
        }
    }
    finally
    {
        UO.FindDistance(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。複合フィルタの完全な関数 - スクリプト クラス

**引数と実行の流れ：**

- 文字列「north east」がヘルパーに渡されます。これらは 1 つのリクエストの複数の条件であり、異なる目標を順番に検索するものではありません。
- FindAndDescribe は完全に宣言されます。ターゲットやキャラクターを変更せずにID/0を返します。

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
        var id = FindAndDescribe("north east");
        UO.Print("Returned ID: " + Convert.ToString(id));
        return null;
    }

    dynamic FindAndDescribe(dynamic filters)
    {
        var id = UO.FindMobile(filters);
        if (Truth(id == 0))
        {
            UO.Print("Nothing matched: " + filters);
            return 0;
        }

        UO.Print(UO.GetName(id) + " | " + Convert.ToString(id));
        return id;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4。生き物を見つけて正確な距離を個別に確認する - 直接スクリプト

**引数と実行の流れ：**

- alive/all/all/all/mob - サポートされている 5 つのポジション。距離 2 は、最も近い結果が得られた後にチェックされます。
- このようなスクリプトは、クリーチャーへのパスをチェックせず、移動を開始しません。

```csharp
var found = UO.FindMobile("alive", "all", "all", "all", "mob");
if (Truth(found == 0))
{
    UO.Print("No loaded creature");
    return null;
}
if (Truth(UO.GetDistance(found) <= 2))
{
    UO.Print("Creature within two tiles: " + Convert.ToString(found));
}
else
{
    UO.Print("Nearest creature is farther away");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
