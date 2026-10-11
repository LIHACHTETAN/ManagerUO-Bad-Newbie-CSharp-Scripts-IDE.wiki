[Українська](API-UO-ClientPrintEx) · [Русский](RU-API-UO-ClientPrintEx) · [English](EN-API-UO-ClientPrintEx) · [Deutsch](DE-API-UO-ClientPrintEx) · [Français](FR-API-UO-ClientPrintEx) · [Italiano](IT-API-UO-ClientPrintEx) · [Español](ES-API-UO-ClientPrintEx) · [繁體中文](ZH-TW-API-UO-ClientPrintEx) · [日本語](JA-API-UO-ClientPrintEx) · [한국어](KO-API-UO-ClientPrintEx)

# UO.ClientPrintEx

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.ClientPrintEx(object? arg0, object? arg1, object? arg2, object? arg3);
```

ロードされたオブジェクトの上にあなただけに見える碑文を作成します。たとえば、選択したターゲットのマークやキャラクターの上の警告などです。これはキャラクターのスピーチやゲーム ウィンドウの下部に表示されるメッセージではありません。

## 引数

- `SenderID` はオブジェクトのシリアル番号であり、graphic/type や座標ではありません。 3 引数形式の UO.CharPrint は、self、lasttarget、および格納されたオブジェクト名も理解します。 UO.ClientPrintEx の SenderID には、UO.Hex2Int(UO.GetSerial("self") などの番号を使用します。文字列エイリアスはそこでオブジェクトとして解決されません。
- `Color` は RGB ではなく、UO hue です。数値の最下位 16 ビットが取得されます。 0x0044 は一例です。 -1は「任意の色」という意味ではなく、0xFFFFになります。カラーConColorはここでは使用されていません。
- `Font` — ポイント サイズや Windows フォント名ではなく、フォント番号 UO。番号は 0..255 の範囲に制限されます。特定のフォントが利用できるかどうかは、ゲーム ファイルによって異なります。例では、3 が通常のフォント番号です。

## 戻り値

戻り値の型 `void` を持つメソッドの呼び出しは、スタンドアロン ステートメント C# として記述されます。結果を代入したり確認したりすることはできません。ステートメントを完了しても、ゲームサーバーからの確認にはなりません。

## 動作

- オブジェクトはロードされたワールドに存在する必要があり、削除されてはなりません。空のテキストや欠落しているターゲットは描画されません。このコマンドはサーバーからオブジェクトをダウンロードしません。サーバーと他のプレイヤーはこのメッセージを受け取りません。ゲーム ウィンドウがなければ、碑文は世界中で見ることができません。これはマネージャーの syslog に代わるものではありません。
- UO.CharPrint(color, msg) は自分のキャラクターを選択します。 UO.CharPrint(id, color, msg) は指定されたオブジェクトを選択します。どちらの形式でもフォント 3 が使用されます。 UO.ClientPrintEx には、SenderID、Color、Font、Text の順で 4 つの引数すべてが必要です。
- フォント番号は UO であり、ポイント サイズや Windows フォント名ではありません。番号は 0..255 の範囲に制限されます。特定のフォントが利用できるかどうかは、ゲーム ファイルによって異なります。例では、3 が通常のフォント番号です。
- GetSerial は 16 進文字列を返します。 Hex2Int は、数値 0 と比較する前に、それを int に変換します。文字列「0x00000000」を数値0としてチェックすることはできません。
- [UO.Print](JA-API-UO-Print) · [UO.CharPrint](JA-API-UO-CharPrint) · [UO.ClientPrintEx](JA-API-UO-ClientPrintEx) · [UO.AddToSystemJournalEx](JA-API-UO-AddToSystemJournalEx)

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 UO.ClientPrintEx - 1 - 直接スクリプト

**引数と実行の流れ：**

- 最初の形式 CharPrint は、その文字の上に Ready を配置します。 ClientPrintEx は、UO.Hex2Int(UO.GetSerial("self") 経由でserial) を受け取り、フォントを明示的に 3 に渡します。碑文にはゲームモードは含まれていません。
- GetSerial は 16 進文字列を返します。 Hex2Int は、数値 0 と比較する前に、それを int に変換します。文字列「0x00000000」を数値0としてチェックすることはできません。

```csharp
UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Ready");
```

### 2。 UO.ClientPrintEx — 2 — スクリプト関数

**引数と実行の流れ：**

- ターゲット — 最後のターゲットの serial。この例では、ゼロはタグ付けする人がいないことを意味します。選択されたターゲット - ローカル シグネチャのみ: ターゲットは攻撃されず、アクティブ サーバー ターゲットは満たされません。
- GetSerial は 16 進文字列を返します。 Hex2Int は、数値 0 と比較する前に、それを int に変換します。文字列「0x00000000」を数値0としてチェックすることはできません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.Hex2Int(UO.GetSerial("lasttarget"));
    if (Truth(target != 0))
    {
        UO.ClientPrintEx(target, 0x0044, 3, "Selected target");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。 UO.ClientPrintEx - 3 - シナリオクラス

**引数と実行の流れ：**

- ShowWeightWarning の全文を以下に宣言します。彼女はその重さを既知の正の制限と比較し、過負荷になった場合にのみキャラクターを上書きします。何も捨てません。 Convert.ToString は重みをテキストに変換します。
- GetSerial は 16 進文字列を返します。 Hex2Int は、数値 0 と比較する前に、それを int に変換します。文字列「0x00000000」を数値0としてチェックすることはできません。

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
        ShowWeightWarning(UO.Weight(), UO.MaxWeight());
        return null;
    }

    void ShowWeightWarning(dynamic weight, dynamic maximum)
    {
        if (Truth(maximum > 0) && Truth(weight >= maximum))
        {
            UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Too heavy: " + Convert.ToString(weight));
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
