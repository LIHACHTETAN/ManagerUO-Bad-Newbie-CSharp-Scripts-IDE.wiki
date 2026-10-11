[Українська](API-UO-FindMan) · [Русский](RU-API-UO-FindMan) · [English](EN-API-UO-FindMan) · [Deutsch](DE-API-UO-FindMan) · [Français](FR-API-UO-FindMan) · [Italiano](IT-API-UO-FindMan) · [Español](ES-API-UO-FindMan) · [繁體中文](ZH-TW-API-UO-FindMan) · [日本語](JA-API-UO-FindMan) · [한국어](KO-API-UO-FindMan)

# UO.FindMan

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.FindMan();
dynamic UO.FindMan(object? arg0);
dynamic UO.FindMan(object? arg0, object? arg1);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2, object? arg3);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

知名度、距離、身長、体格、および hue から 1 つの serial を見つけます。自動攻撃を行わずにターゲットを事前に選択するために使用されます。

## 引数

- `notoriety` — サーバーから受け取ったキャラクターとの関係ステータス: 0 — 不明、1 — 無実、2 — 味方、3 — 灰色、4 — 犯罪者、5 — 敵、6 — 殺人者、 7 - 無敵。数字は 1 つのステータスを意味します。 "5|6" または数値の配列 - 上記のいずれか。服の色やクラスではありません。負の数 (通常は -1)、0xFFFF、「任意」、空の文字列または空の配列は、このフィルターを個別に無効にします。有効な数値のない無効な文字列は誰も見つかりません。ステータスの順序によって優先度が設定されるわけではありません。 5 フィルターは、NPC/モンスターを自動的に選択するのではなく、敵を選択します。実際の値はサーバーによって異なります。
- `distance` — セル内の水平半径: 5 では、距離 0..5 が許可されます。距離は max(abs(dx),abs(dy)) なので、隣接する対角線も 1 です。デフォルトまたは数値が負の場合、無制限の検索ではなく UO.FindDistance() が使用されます。 0 は同じ X/Y セルを残します。ルートの長さではありません。障害物と床はこのパラメータではチェックされません。
- デフォルトでは、`nearest` - true/1 - 最も近く、等距離であればserial が小さくなります。 false/0 - クライアントのリストの一番遠いものではなく、最初のものです。
- `maxZ` — 最大腹筋 (Z ターゲット - キャラクターの Z) を含み、Z ワールドの単位。これはフロアやセル X/Y の数ではありません。 maxZ=4 と Z プレーヤー 10 により、Z が 6..14 をターゲットにすることができます。 0 にはまったく同じ高さが必要です。デフォルトでは、負の数値の場合、UO.FindVertical() が使用されます。階段では、Z に相当するターゲットを排除できます。たとえわずかな違い Z であっても、床へのアクセスのしやすさを証明するものではありません。
- `body` - 特定のキャラクターのID や着用している鎧のtype ではなく、キャラクターの身体/NPC のグラフィック。数値、16 進文字列、文字列 "0x0190|0x0191"、または数値の配列。 0x0190 (400) - 人間の男性。 0x0191 (401) - 人間の女性。マスクは両方の体を結合します。リストには、他の種族、ゴースト、または変身は自動的には含まれません。標準グラフィックボディタイプの表。負の数 (デフォルトでは -1)、0xFFFF、「任意」、空の文字列または空の配列単独 - 任意の本体。有効な番号のない不明なテキストは空の結果を生成します。
- `color` — mobile 自体の色相: int または数値/16 進文字列。負の数 (デフォルトでは -1) および 0xFFFF - 任意の hue; 0 は正確に hue 0 であり、値ではありません。悪評の帯の色や衣服の色合いではありません。このパラメータは、着用されているアイテムの色をチェックしません。
- `includeSelf` - true/1 は、他のフィルターの対象となる self を許可します。 false/0 はデフォルトで除外されます。 Ignoreはselfにも適用されます。

## 戻り値

int serial、または 0 結果なし。 ID を確認してください != 0;それはboolではなく、量でもありません。 FindItem/FindCount/GetFoundItems は変化せず、攻撃も開始しません。

## 動作

- ローカル検索: ダウンロード済みのモバイルのみ。 Ignore が考慮されます。 self は、それをサポートするコマンド内の明示的な includeSelf=true を除き、除外されます。コンテナやアイテムはモバイルではありません。
- 条件は同時に適用されます (AND)。 body/悪評内の有効な代替案は、OR を通じて結合されます。 FindItem、FindCount、GetFoundItems の検索は変わりません。
- body/notoriety では、有効な番号を持つマスクはこれらを使用します: "any|5" は依然として 5 に制限します。有効な数値の隣にある空白/無効な要素は無視されます。制限がない場合は、-1 を個別に渡します。このルールを classMask に適用しないでください。不明なクラス名はリスト全体を拒否します。
- チームは世界のエリアを開拓したり、ゴールまで走ったり、ルートの通行可能性を確認したりしません。選択とサーバーの処理の間に、世界の状態が変化する可能性があります。
- true および 1 を渡すことは、フラグ、false および 0 と同様に同等です。他のゼロ以外の数値も true に変換されますが、8/9 は別個のモードではありません。明確な true/false を使用します。
- 正確な順序: 知名度、距離、最も近い、maxZ、body、色、includeSelf。 AttackNearestやGetMobilesとは異なります。
- パラメータ classMask、aliveOnly、visibleOnly はありません。必要に応じて、見つかった ID を個別に確認してください。すべての生きている/表示されているものの中から選択するには、GetMobiles を使用して、最も近い死んだものが他のものを隠さないようにします。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。最も近い味方を見つけて保存 - 直接スクリプト

**引数と実行の流れ：**

- 2 - 味方、12 - 半径。残り: 最も近い=true、maxZ=FindVertical()、任意のbody/hue、selfは除外されます。チームはターゲットを救うだけで、攻撃はしません。

```csharp
var ally = UO.FindMan(2, 12);
if (Truth(ally == 0))
{
    return null;
}
UO.AddObject("ally_nearby", ally);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。さらにアクションを起こす前に各条件を指定する - スクリプト関数

**引数と実行の流れ：**

- IsDead チェックは個別に実行されました。 body はボディを指定します。 bodyHue=-1 は、hue に限定されません。このチームは服装で分類していません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = 5;
    var radius = 8;
    dynamic nearest = true;
    var height = 4;
    var bodies = "0x0190|0x0191";
    var bodyHue = -1;
    dynamic includeMe = false;
    var enemy = UO.FindMan(status, radius, nearest, height, bodies, bodyHue, includeMe);
    if (Truth(enemy != 0))
    {
        if (Truth(UO.IsDead(enemy) == 0))
        {
            UO.Attack(enemy);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。特定の hue で最初の mobile を検索します - スクリプト クラス

**引数と実行の流れ：**

- 最初の -1 は悪名を無効にし、2 番目の -1 は body を無効にします。 3 番目の位置の false は並べ替えをオフにします。最後の false には self が含まれません。衣装の色合いはチェックしておりません。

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
        var chosenHue = 0x0455;
        var mobile = UO.FindMan(-1, 10, false, 8, -1, chosenHue, false);
        if (Truth(mobile == 0))
        {
            return null;
        }

        UO.AddObject("body_hue_match", mobile);
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
