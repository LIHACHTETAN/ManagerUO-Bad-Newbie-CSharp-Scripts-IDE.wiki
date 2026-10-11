[Українська](API-UO-FindNotoriety) · [Русский](RU-API-UO-FindNotoriety) · [English](EN-API-UO-FindNotoriety) · [Deutsch](DE-API-UO-FindNotoriety) · [Français](FR-API-UO-FindNotoriety) · [Italiano](IT-API-UO-FindNotoriety) · [Español](ES-API-UO-FindNotoriety) · [繁體中文](ZH-TW-API-UO-FindNotoriety) · [日本語](JA-API-UO-FindNotoriety) · [한국어](KO-API-UO-FindNotoriety)

# UO.FindNotoriety

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.FindNotoriety(object? arg0, object? arg1);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

別の mobile を 1 つずつ body/type と許可された悪名を探します。正しい態度を備えた特定の種類のキャラクターが必要な場合に適しています。高度な形状を使用すると、半径、高さ、hue を制限できます。これは単なるオブジェクトの選択であり、攻撃ではありません。

## 引数

- `type` — 1 つの本文数値 graphic または 16 進文字列。着用アイテムのserial、type、およびアレイではありません。 0x0190 (400) - 人間の男性、0x0191 (401) - 人間の女性。これらは異なる精度のフィルターです。 2 つの body には個別の呼び出し、またはマスクを使用した GetMobiles が必要です。 -1 または 0xFFFF - 任意のボディ。
- `notoriety` — サーバーから受け取ったキャラクターとの関係ステータス: 0 — 不明、1 — 無実、2 — 味方、3 — 灰色、4 — 犯罪者、5 — 敵、6 — 殺人者、 7 - 無敵。数字は 1 つのステータスを意味します。 "5|6" または数値の配列 - 上記のいずれか。服の色やクラスではありません。負の数 (通常は -1)、0xFFFF、「任意」、空の文字列または空の配列は、このフィルターを個別に無効にします。有効な数値のない無効な文字列は誰も見つかりません。ステータスの順序によって優先度が設定されるわけではありません。 5 フィルターは、NPC/モンスターを自動的に選択するのではなく、敵を選択します。実際の値はサーバーによって異なります。複数の値は、OR: 数値 5、文字列 "5|6"、または数値/数値文字列のフラット配列として結合されます。フラット配列と個々の引数を混在させることができます。値の順序に優先順位はありません。数値以外のトークンは除外されます。完全に間違ったマスクでは何も検出されません。ネストされた配列は数値ではないため、無効な要素として無視されます。多次元マスクはサポートされていません。 2 引数の数値形式の特徴: 負のコードのみがフィルターを無効にし、数値 0xFFFF はリテラル コードとみなされ、通常は誰も見つかりません。
- `distance` — セル内の水平半径: 5 では、距離 0..5 が許可されます。距離は max(abs(dx),abs(dy)) なので、隣接する対角線も 1 です。デフォルトまたは数値が負の場合、無制限の検索ではなく UO.FindDistance() が使用されます。 0 は同じ X/Y セルを残します。ルートの長さではありません。障害物と床はこのパラメータではチェックされません。
- `nearest` - false/0 デフォルト: ワールド列挙順で最初に一致します。最も近いまたは小さい ID が保証されません。 true/1: 等しい場合、より小さいserial に最も近い。
- `maxZ` — 最大腹筋 (Z ターゲット - キャラクターの Z) を含み、Z ワールドの単位。これはフロアやセル X/Y の数ではありません。 maxZ=4 と Z プレーヤー 10 により、Z が 6..14 をターゲットにすることができます。 0 にはまったく同じ高さが必要です。デフォルトでは、負の数値の場合、UO.FindVertical() が使用されます。階段では、Z に相当するターゲットを排除できます。たとえわずかな違い Z であっても、床へのアクセスのしやすさを証明するものではありません。
- `color` — mobile 自体の色相: int または数値/16 進文字列。負の数 (デフォルトでは -1) および 0xFFFF - 任意の hue; 0 は正確に hue 0 であり、値ではありません。悪評の帯の色や衣服の色合いではありません。このパラメータは、着用されているアイテムの色をチェックしません。
- `container` - デフォルトでは存在しません: 世界。指定した場合、ground/"ground"/UO.Ground()、数値 0/1、および -1/"my" は、この特定のコマンドで互換性のあるワールド指定として受け入れられます。明示的な serial コンテナまたは "backpack" は 0 を返します。コンテナ内にモバイルはありません。物事の検索を追加しません。

## 戻り値

選択した mobile の int ～ serial、または適切なものがない場合は 0。これは graphic/type ではなく、ID、見つかったオブジェクトの数、または true/false: if (found != 0) { ... }、not found == true を使用します。見つかった ID は、UO.AddObject、UO.Attack、または UO.Follow に渡すことができますが、各ゲーム アクションは個別に呼び出されます。

## 動作

- 検索では、クライアントによって既にダウンロードされているモバイルのみが読み取られます。破壊されたレコードとIgnoreは除外されます。呼び出し自体はターゲットを開いたり、攻撃したり、ターゲットに到達したり、サーバーにリモート オブジェクトを要求したりすることはありません。
- 距離は幾何学的な max(abs(dx),abs(dy)) であり、ルートの長さではありません。近接しているからといって、壁がないことや、別のフロアにアクセスできることは保証されません。返品時に状態が変わる場合がございます。
- ライフ、ステルス、視線は自動的にチェックされません。重要な場合は、GetMobiles と aliveOnly/visibleOnly または独自の小切手を使用します。サーバーが敵ステータスであっても、NPC は対象になりません。
- 2 から 7 までの引数。 maxZ を送信するには、以前の距離と最も近い距離を指定する必要があります。このコマンドで複数の悪名を得るには、2 番目の引数で単一マスク「5|6」またはフラット配列を使用します。 3 番目の引数は距離であり、2 番目のステータスではありません。
- 形式上の重要な違い: NUMERIC の悪名を伴う 2 つの引数がブリッジを呼び出します。FindNotoriety、古い FindItem/FindCount/GetFoundItems が破棄され、すべての一致が記録されます。 2 つの STRING/ARARY 引数、および 3..7 引数を持つフォームは、同じ Find* フィールドを保持して、ID のみを返します。拡張クエリの結果として FindCount を読み取らないでください。
- すべての形式で self と Ignore が除外され、制限 Z が使用されます。ライブ/可視フィルターがあり、視線がありません。一致しない場合は 0 が返されます。 type/距離/maxZ/color が読み取れない場合、変換エラーが発生します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。敵の評判を持つ男女を数える - 直接スクリプト

**引数と実行の流れ：**

- 0x0190 (400) は男性の人体、0x0191 (401) は女性の人体です。 5 - 敵。各呼び出しは 1 つの body を受け取ります。文字列 0x0190|0x0191 は、この位置ではサポートされていません。現在のFindDistance/FindVerticalが使用されます。
- 2 回目の呼び出し以降、FindItem/FindCount/GetFoundItems は女性の身体のみを指します。最初の数量は menCount に保存されます。返される男性/女性は番号ではなく、最初の serial または 0 です。このようなボディを持つ NPC も結果に含めることができます。この 2 つのbody にはゴーストやその他の種族は含まれません。

```csharp
var man = UO.FindNotoriety(0x0190, 5);
var menCount = UO.FindCount();
var woman = UO.FindNotoriety(0x0191, 5);
var womenCount = UO.FindCount();
UO.Print("Male humans: " + Convert.ToString(menCount));
UO.Print("Female humans: " + Convert.ToString(womenCount));
UO.Print("Total humans: " + Convert.ToString(menCount + womenCount));
```

### 2。 2 つの高さ制限ステータスのうち最も近いもの - スクリプト関数

**引数と実行の流れ：**

- 最初のパラメータの -1 — 任意の本文。 -1 6番目 - 任意のhue。 ground - 平和。 FindCount はこのフォーム以降更新されていません。使用が見つかりました。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindNotoriety(-1, "5|6", 12, true, 4, -1, "ground");
    if (Truth(found != 0))
    {
        UO.AddObject("near_enemy", found);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。 2 番目のパラメータのステータスの配列 - シナリオ クラス

**引数と実行の流れ：**

- 配列には 2 つのコードが含まれています。末尾の引数が欠落している場合は、現在の半径/Z、最も近い=false、および任意の hue を意味します。これはエントリ UO.FindNotoriety(type,5,6) ではありません。そこには 6 が半径になります。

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
        dynamic[] allowed = new dynamic[checked((int)(1) + 1)];
        allowed[0] = 5;
        allowed[1] = 6;
        var found = UO.FindNotoriety(0x0191, allowed);
        if (Truth(found != 0))
        {
            UO.AddObject("allowed_mobile", found);
            UO.Print("Selected ID: " + Convert.ToString(found));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
