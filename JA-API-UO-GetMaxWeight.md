[Українська](API-UO-GetMaxWeight) · [Русский](RU-API-UO-GetMaxWeight) · [English](EN-API-UO-GetMaxWeight) · [Deutsch](DE-API-UO-GetMaxWeight) · [Français](FR-API-UO-GetMaxWeight) · [Italiano](IT-API-UO-GetMaxWeight) · [Español](ES-API-UO-GetMaxWeight) · [繁體中文](ZH-TW-API-UO-GetMaxWeight) · [日本語](JA-API-UO-GetMaxWeight) · [한국어](KO-API-UO-GetMaxWeight)

# UO.GetMaxWeight

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.GetMaxWeight();
```

キャラクターのステータスカウンター（石の最大重量）を読み取ります。

## 引数

パラメータはありません。

## 戻り値

int — 石の最大重量、クライアント モデルでは 0..65535。 0 は、実際の値である場合もあれば、データがない場合もあれば、紛失または破壊されたプレーヤーである場合もあります。これは数量であり、bool、ID、type ではありません。1 は 1 単位を意味し、成功ではありません。このコマンドはオブジェクトを反復処理せず、配列を返しません。

## 動作

- このコマンドには引数はかかりません。上記の正確な署名を使用してください。
- 現在の Player が存在し、破棄されていない場合、ゲーム スレッドの読み取りには Player.WeightMax がかかります。それ以外の場合は、0。装備はソートされず、ボーナスは再計算されず、ステータスは要求されず、更新を待つこともありません。現在のゴーストは破壊されたプレイヤーと同等ではありません。
- MaxWeight は WeightMax キャッシュを読み取ります。ネイティブ ステータス type >= 5 は、0 に等しい場合でも、サーバー制限を UInt16 に設定します。古い拡張ステータスは、受信時に一度計算します: プロトコル UO >= 5.0.0a - 7 * Floor(Convert.ToString / 2) + 40;古いものは Convert.ToString * 4 + 25 です。結果は UInt16 として保存されます。極値はモジュロ 65536 でラップされます。 Convert.ToString=101 は、それぞれ 390 または 429 を与えます。 Convert.ToStringを個別に変更する場合、ゲッター自体は制限を再計算しません。
- CharacterStatus は更新前に必要な本体をチェックします。 Weight は独自の拡張ステータス、スロット - type 3、Luck - type 4、サーバー WeightMax - type 5 で利用可能です。オプションのカウンターのないコンパクト/古いパッケージは、以前のキャッシュを残します。新しいプレーヤーは最初から始まります。この呼び出しは、新しいステータスの受信を証明するものではありません。
- RegisterCharacterGetterAliases は、欠落している引数なしの関数とフィールドのインライン名を追加します。既存の互換性ブランチは同じブリッジ フィールドを読み取ります。名前の大文字と小文字は重要ではありません。括弧のない組み込み関数は、変数によってオーバーライドされない場合、再度読み取られます。
- 呼び出しごとに、ローカル データが新たに読み取られます。変数にはスナップショットが保存されます。個々の読み取りは異なるサーバー更新を受信する場合があります。ゼロ以外の結果は接続をテストしません。ゼロには値を指定することも、データを指定しないこともできます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 Display saved counter - direct script

**引数と実行の流れ：**

- value には、それ自体の文字に対する引数なしの呼び出しが 1 つ格納されます。 Convert.ToString は、意味を変えずにログの番号をフォーマットします。

```csharp
var value = UO.GetMaxWeight();
UO.Print("WeightMax: " + Convert.ToString(value));
```

### 2。変化の観察 - スクリプト関数

**引数と実行の流れ：**

- UO.Wait(500) は前後を 500 ミリ秒で区切ります。差は正、ゼロ、負のいずれかになります。暫定的な更新やキャラクターの変更はスキップされる場合があります。一時停止はその一例です。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetMaxWeight();
    await Delay(500);
    var after = UO.GetMaxWeight();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- CanCarry(追加) 石の重量が追加されます。 10 は一例であり、スタック数ではありません。マイナスのエクストラ、プレーヤーなし、または最大値 <= 0 を拒否し、現在の重量と制限を読み取り、エクストラ <= 最大値 - 現在の値で bool: true または false を返します。減算により、電流と余分なオーバーフローが回避されます。オーバーロードすると、extra=0であっても結果はfalseになります。これはローカルの評価であり、サーバーの解決策ではありません。読み取りはアトミックではないため、ゼロの重みが不明である可能性があります。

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
        if (Truth(Truth(CanCarry(10)) == true))
        {
            UO.Print("Local check passed");
        }
        else
        {
            UO.Print("Local check failed or data unavailable");
        }

        return null;
    }

    dynamic CanCarry(dynamic extra)
    {
        if (Truth(extra < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.Weight();
        var maximum = UO.GetMaxWeight();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extra <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
