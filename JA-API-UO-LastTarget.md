[Українська](API-UO-LastTarget) · [Русский](RU-API-UO-LastTarget) · [English](EN-API-UO-LastTarget) · [Deutsch](DE-API-UO-LastTarget) · [Français](FR-API-UO-LastTarget) · [Italiano](IT-API-UO-LastTarget) · [Español](ES-API-UO-LastTarget) · [繁體中文](ZH-TW-API-UO-LastTarget) · [日本語](JA-API-UO-LastTarget) · [한국어](KO-API-UO-LastTarget)

# UO.LastTarget

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.LastTarget();
```

最後に保存されたターゲットオブジェクトのserialを読み取ります。

## 引数

パラメータはありません。

## 戻り値

int - serial/ID。type やbool ではありません。 0 は、目標オブジェクトの不在を意味します。 ground と static にも serial 0 がありますが、座標は保存できます。すべての32 ビットは保持されます。ゼロ以外の ID を確認するには、> 0 や == true ではなく、!= 0 を使用します。

## 動作

- パラメータはありません。照準器をオンにせず、新しいターゲットを選択せず​​、攻撃したりパケットを送信したりしません。 LastTarget は、LastAttack および LastStatus とは異なります。通常の選択 self は最後のターゲットを置き換えません。明示的な ClientMarkChar によって変更できます。
- SetEntity では、既知の Entity.X/Y が保存されます。コンテナ内のアイテムの場合、これは内容の座標になる可能性があります。 SetLand/SetStatic 選択したポイントのワールド X/Y を保存します。その後、オブジェクトを移動/削除しても、保存された座標は変更されません。現在位置については GetX/GetY(serial) を使用します。
- Clear および World.Clear のクリアな記録 (スクリプトの保存時を含む)。明示的な設定の不明な serial は、以前の X/Y を継承せず、0 になります。これは、ターゲットがサーバー上に存在することを保証するものではありません。
- serial と X/Y を別々のコマンドで読み取ることはアトミックではありません。ターゲット オブジェクト LastTile の場合、ネットワーク X/Y=65535 が格納されます。これは保存されたオブジェクトの位置ではありません。グランド/スタティック LastTile(1)/(2) の場合、選択された X/Y を読み取ります。括弧のない lasttarget は、変数によってオーバーライドされない限り、組み込みのライブ値です。
- World.Clear は ClearWorldState を呼び出します: アクティブなコールバック、保存されたターゲット、およびリプレイ パケットをリセットします。通常のリセットでは履歴が保存されます。内部 TargetLast は、保存されているパケットをアクティブなサーバー ターゲットにのみ送信します。履歴がない場合、またはローカル コールバックの場合は、何も送信せず、ターゲットを保存します。アクティブなクライアント コールバックは、キャンセルとして null を 1 回受け取ります。応答が空の場合、ClientTargetResponsePresent は 1 になります。完了した選択は再度通知されません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。保存された値の読み取り - 直接スクリプト

**引数と実行の流れ：**

- value はコマンドの唯一の結果です。 HEXはIDを示し、Convert.ToStringは座標です。この呼び出しでは何も選択されません。

```csharp
var value = UO.LastTarget();
UO.Print("Saved value: " + Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 2。保存された位置と現在位置を比較 - スクリプト関数

**引数と実行の流れ：**

- ID — serial が保存されました。 Exists は、GetX/GetY の前にオブジェクトの存在を確認します。保存された座標と現在の座標は異なる場合があります。 serial=0 を使用すると、例では選択された点が印刷されますが、0 自体はその点が選択されたことを証明しません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.LastTarget();
    var x = UO.LastTargetX();
    var y = UO.LastTargetY();
    UO.Print("Saved XY: " + Convert.ToString(x) + "," + Convert.ToString(y));
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print("Live XY: " + Convert.ToString(UO.GetX(id)) + "," + Convert.ToString(UO.GetY(id)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。フルヘルパー ReadTargetValue - スクリプトクラス

**引数と実行の流れ：**

- minimum/maximum は、API パラメータではなく、アシスタントの結果の許容範囲を指定します。アシスタントは完全に定義されています。 -1 は、それ自体が範囲外に出る兆候です。 ID の場合、チェックは範囲ではなく最上位ビットを含むゼロ以外のすべての serial を保存します。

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
        var value = ReadTargetValue();
        UO.Print("Checked value: " + Convert.ToString(value));
        return null;
    }

    dynamic ReadTargetValue()
    {
        var value = UO.LastTarget();
        if (Truth(value == 0))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
