[Українська](API-UO-Random) · [Русский](RU-API-UO-Random) · [English](EN-API-UO-Random) · [Deutsch](DE-API-UO-Random) · [Français](FR-API-UO-Random) · [Italiano](IT-API-UO-Random) · [Español](ES-API-UO-Random) · [繁體中文](ZH-TW-API-UO-Random) · [日本語](JA-API-UO-Random) · [한국어](KO-API-UO-Random)

# UO.Random

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.Random(object? arg0);
int UO.Random(object? arg0, object? arg1);
```

ランダムな整数を返します。新しい形式 UO.Random(min, max) は、最小値から最大値までの数値を選択します。以前の形式 UO.Random(max) が保持され、0 から max −1 までが選択されます。結果は変数に保存し、遅延、座標、インデックス、または条件として使用できます。

## 引数

- `min` — 2 引数形式の最初の引数のみが含まれる下限、-2147483648 から 2147483647 までの整数です。負、ゼロ、または正の値を指定できます。最大値を超えてはなりません。引数が 1 つの形式では最小値はなく、渡された数値は最大値を意味します。
- `max` — 2 引数形式の 2 番目の引数には、−2147483648 から 2147483647 までの上限 int が含まれます。前者の引数が 1 つの形式では、単一の引数、上限は除外され、0 から 2147483647 までの整数です。 Random(0) は 0 を返します。 1 つの引数形式で負の最大値を指定することはできません。

## 戻り値

int は 1 つの擬似乱数整数です。 2 つの引数 min ≤ result ≤ max;両方の境界線が外れてしまう可能性があります。 1 つの正の引数 0 ≤ result < max.以前に引いた数字を繰り返すことは許容されます。チームは繰り返しのない数字を選択しません。

## 動作

- 正確に 2 つの形式、UO.Random(max) と UO.Random(min, max) がサポートされています。引数のない呼び出しは登録されません。 「from と to」の範囲の場合は、2 つの引数を使用します。
- Random(5, 5) ​​は常に 5 を返します。 Random(10, 1) は範囲エラーを報告します: 境界はサイレントに交換されません。 −10 が −1 より小さいため、Random(-10, -1) は正しいです。
- どちらの境界も int です。小数の場合は、目的のスケールの整数単位を選択して除算できます。たとえば、Random(0, 100) ​​/ 100.0 は、0 から 1 まで0,01 ずつ増分する離散値を与えます。
- 全範囲 Random(-2147483648, 2147483647) が有効です。この実装では、int の最大値に 1 が追加されないため、上限でオーバーフローすることはありません。広い範囲の場合、除算の余りが選択に偏らないように、余分な値を破棄することが使用されます。
- 通話はローカルで番号を計算し、パケットを送信せず、通話自体は一時停止しません。ランダムな一時停止の場合、結果を UO.Wait に渡します。スクリプトは、サーバーに必要な最小限の遅延を維持する必要があります。
- 同じ数値が複数回必要な場合は、結果を var に保存します。 Random への 2 つの別々の呼び出しでは、異なる値が返される場合があります。このコマンドは、選択した正方形が移動または転送に有効であるかどうかをチェックしません。これは、対応するゲーム コマンドによってチェックされます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 1 から 6 までの乱数 - 直接スクリプト

**引数と実行の流れ：**

- 最小値は下位=1、最大値は上限=6になります。取り得る値は正確に 6 つあります: 1、2、3、4、5、6。
- ロールには受信した番号が 1 つ格納されます。 Print はまさにこれを表示します。 Convert.ToString は、int を文字列に変換します。再度実行すると同じ数値が得られる場合があります。

```csharp
var lower = 1;
var upper = 6;
var roll = UO.Random(lower, upper);
UO.Print("Roll: " + Convert.ToString(roll));
```

### 2。 350 と 700 ミリ秒間のランダムな一時停止 - スクリプト関数

**引数と実行の流れ：**

- min=350 および max=700 は、有効な遅延制限を定義します。 350、512、700 などの結果は遅延するように書き込まれます。
- UO.Wait はミリ秒単位で 1 つの遅延引数を受け取ります。一時停止は UO.Wait で発生します。 Random は数値を計算するだけです。
- サーバーのアクションと要件に基づいて下限を選択します。次のアクションで応答が必要な場合、ランダムな遅延はサーバーの応答を待つ代わりにはなりません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var delay = UO.Random(350, 700);
    UO.Print("Waiting " + Convert.ToString(delay) + " ms");
    UO.Wait(delay);
    UO.Print("Wait finished");
    return null;
}
```

### 3。条件として 3 つのアクションのうち 1 つを選択します - シナリオ クラス

**引数と実行の流れ：**

- min=1、max=3: 選択肢は 1、2 または 3 です。各分岐は有効な数値の 1 つに対応します。
- Random への呼び出しは、if の前に 1 回実行されます。それぞれの条件でもう一度コールすると、異なる選挙になります。
- Print をスクリプト内の目的のアクションに置き換え、それらのアクションの条件、範囲、サーバー応答チェックを維持します。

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
        var choice = UO.Random(1, 3);
        if (Truth(choice == 1))
        {
            UO.Print("First action");
        }
        else
        {
            if (Truth(choice == 2))
            {
                UO.Print("Second action");
            }
            else
            {
                UO.Print("Third action");
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4。バックパック内のMassMoveの場所を選択 - 直接スクリプト

**引数と実行の流れ：**

- 最初の Random: 最小 = 50、最大 = 90、結果 x。 2 番目: 最小 = 60、最大 = 100、結果 y。これらはコンテナ内の 2 つの独立した座標であり、画面座標やマップ座標ではありません。
- MassMove 遅延=350 ミリ秒、数量=10 整数項目では、type=0 は最初の手動転送によって決定され、宛先=backpack、x/y は変数 z=0 から取得されます。
- コマンドの後、マウスを使用して元のコンテナからサンプルをドラッグします。 MassMove のこの組み込み全体では、選択された 1 つの位置が使用されます。個々の項目の位置をランダム化するには、MassMove を 1 回呼び出すのではなく、個別の MoveItem を使用したループが必要です。
- バックパックの利用可能な領域内の X/Y 範囲を選択します。サーバーによりアイテムの配置が変更される場合があります。

```csharp
var x = UO.Random(50, 90);
var y = UO.Random(60, 100);
UO.MassMove(350, 10, 0, "backpack", x, y, 0);
UO.Print("Drag a source item; position: " + Convert.ToString(x) + ", " + Convert.ToString(y));
```

### 5。元の座標を基準とした負のオフセット - スクリプト関数

**引数と実行の流れ：**

- どちらの呼び出しでも、min=−2 および max=2: −2、−1、0、1、2 が可能です。 GetX/GetY は引数なしで文字の座標を読み取ります。
- x/y は、文字の周囲の正方形内の計算されたセルにすぎません。この例では、移動を開始したり、オブジェクトを投げたりしません。
- ランダムなセルは通行できないか、マップの境界を越えている可能性があります。ゲームのアクションの前に、適切な座標とルートのチェックを使用してください。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var offsetX = UO.Random(-2, 2);
    var offsetY = UO.Random(-2, 2);
    var x = UO.GetX() + offsetX;
    var y = UO.GetY() + offsetY;
    UO.Print("Candidate tile: " + Convert.ToString(x) + ", " + Convert.ToString(y));
    return null;
}
```

### 6。 Random(max) - シナリオクラスとの互換性を維持

**引数と実行の流れ：**

- Random(count) では、max=10 のみが存在します。上限はなく、0..9 が可能です。 10 という数字は表示されません。
- Random(0, count−1) ​​min=0 および max=9 では、有効な範囲は同じですが、呼び出しでは新しい独立した選択が行われます。
- インデックス選択の場合、count は正の値である必要があります。特別な互換性のあるケース Random(0)=0 は、空のコレクションのインデックス 0 に要素があることを意味するものではありません。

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
        var count = 10;
        var index = UO.Random(count);
        var equivalent = UO.Random(0, count - 1);
        UO.Print("Index 0..9: " + Convert.ToString(index));
        UO.Print("Another independent index: " + Convert.ToString(equivalent));
        return null;
    }
}
```

### 7。等しい境界と全範囲 int - 直接スクリプト

**引数と実行の流れ：**

- min=7 および max=7 では、単一の結果 7 が得られます。
- min=−100 および max=−50 は、両方の境界を含む負の数のみを示します。
- 最後の呼び出しは、署名された 32 ビット int 全体をカバーします。その結果は、正、負、またはゼロになります。
- 境界は小さい方から大きい方へ渡されます。 Random(10, 1) ​​への誤った呼び出しは、min が max を超えてはいけないというメッセージで停止します。反転範囲に使用する必要はありません。

```csharp
var fixedValue = UO.Random(7, 7);
var negative = UO.Random(-100, -50);
var signedValue = UO.Random(-2147483648, 2147483647);
UO.Print("Fixed: " + Convert.ToString(fixedValue));
UO.Print("Negative: " + Convert.ToString(negative));
UO.Print("Signed Integer: " + Convert.ToString(signedValue));
```
