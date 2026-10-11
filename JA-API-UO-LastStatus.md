[Українська](API-UO-LastStatus) · [Русский](RU-API-UO-LastStatus) · [English](EN-API-UO-LastStatus) · [Deutsch](DE-API-UO-LastStatus) · [Français](FR-API-UO-LastStatus) · [Italiano](IT-API-UO-LastStatus) · [Español](ES-API-UO-LastStatus) · [繁體中文](ZH-TW-API-UO-LastStatus) · [日本語](JA-API-UO-LastStatus) · [한국어](KO-API-UO-LastStatus)

# UO.LastStatus

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.LastStatus();
```

クライアントがステータスを受け入れた最後のオブジェクトの serial を返します。

## 引数

パラメータはありません。

## 戻り値

int は type ではなく、32 ビット serial であり、論理結果ではありません。 0: まだステータスが承認されていないか、ワールドがクリアされています。最上位ビットは保持されます。負の数も serial を表すことができます。 > 0 や == true ではなく、!= 0 を確認してください。

## 動作

- パラメータはありません。読み取りでは、パケットの送信、ウィンドウのオープン、応答の待機は行われません。 UO.GetStatus(id)、RequestStats、UpdateObject はデータのみを要求します。送信してもLastStatus は変わりません。
- 受信したパッケージ 0x11 は、すべてのスクリプトの serial とクライアント既知の X/Y を一緒に World に保存します。不明または破棄されたオブジェクトと不完全な基本パッケージは、エントリを置き換えません。他のオブジェクトの後続のパッケージで置き換えられる可能性があります。
- X/Y は、現在の位置ではなく、受信時のエンティティのスナップショットです。 mobile の場合、これらはワールド セルです。コンテナ内のアイテムの場合、これはコンテンツの座標になる可能性があります。ステータスパッケージ自体はX/Yを送信しません。受信後にオブジェクトを移動/削除しても画像は変わりません。 World.Clear でリセットされます。既存のフィーチャの現在の座標については、GetX/GetY を使用します。
- 個々の呼び出しはアトミックなスナップショットを形成しません。サーバーはそれらの間のレコードを更新できます。等式 serial は、特にクエリに対する新しい答えを証明するものではありません。括弧のない laststatus は、スクリプトが変数でオーバーライドしていない場合、ライブの組み込み値です。 UO.LastStatus() は登録された機能です。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。最後の値を読み取る - 直接スクリプト

**引数と実行の流れ：**

- 値は 1 回読み取られます。 serial の場合、HEX は便利な 16 進表記を維持します。座標の Convert.ToString は数値を出力します。この呼び出しではオブジェクトは選択されません。

```csharp
var value = UO.LastStatus();
UO.Print("Saved value: " + Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 2。ステータスのクエリと既知のデータの読み取り - スクリプト関数

**引数と実行の流れ：**

- 件名 — serial self。 500 はミリ秒単位の一時停止であり、例としてのみ選択されています。答えを保証するものではありません。現在のレコードが表示されますが、古いままであるか、別のオブジェクトに属している可能性があります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var subject = UO.Self();
    if (Truth(subject != 0))
    {
        UO.GetStatus(subject);
        await Delay(500);
        var value = UO.LastStatus();
        UO.Print("Known value: " + Hex(value));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。フルヘルパー ReadSavedStatus - スクリプトクラス

**引数と実行の流れ：**

- expectedId - serial、メインに保存されます。ヘルパーは以下で完全に定義されています。 -1 は、選択したエントリがもう存在せず、コマンド自体の結果ではないことを意味します。前後チェックによりオブジェクトが混在するリスクは軽減されますが、同じ serial を更新する際のアトミック性は保証されません。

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
        var expectedId = UO.LastStatus();
        if (Truth(expectedId != 0))
        {
            var value = ReadSavedStatus(expectedId);
            UO.Print("Checked value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadSavedStatus(dynamic expectedId)
    {
        if (Truth(expectedId == 0) || Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        var value = UO.LastStatus();
        if (Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
