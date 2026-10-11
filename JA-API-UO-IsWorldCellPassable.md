[Українська](API-UO-IsWorldCellPassable) · [Русский](RU-API-UO-IsWorldCellPassable) · [English](EN-API-UO-IsWorldCellPassable) · [Deutsch](DE-API-UO-IsWorldCellPassable) · [Français](FR-API-UO-IsWorldCellPassable) · [Italiano](IT-API-UO-IsWorldCellPassable) · [Español](ES-API-UO-IsWorldCellPassable) · [繁體中文](ZH-TW-API-UO-IsWorldCellPassable) · [日本語](JA-API-UO-IsWorldCellPassable) · [한국어](KO-API-UO-IsWorldCellPassable)

# UO.IsWorldCellPassable

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.IsWorldCellPassable(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

隣接するワールド セルへの 1 つの遷移をチェックし、高さとともに通過可能フラグを返します。

## 引数

- `CurrX` — ソースセルの必須のワールド X 座標。ロードされたマップ内の整数 0..65535。これはガンプコーディネートではありません。
- `CurrY` — ソースセルの必須のワールド Y 座標。ロードされたマップ内の整数 0..65535。これはガンプコーディネートではありません。
- `CurrZ` — 必須の初期高さ −128..127。これは階数ではなく、世界の高さです。無効な高さは拒否され、トリミングされません。
- `DestX` — ターゲット セルの必須のワールド X 座標。ロードされたマップ内の整数 0..65535。これはガンプコーディネートではありません。
- `DestY` — ターゲット セルの必須のワールド Y 座標。ロードされたマップ内の整数 0..65535。これはガンプコーディネートではありません。
- `DestZ` - 必須の入力スペア Z、通常は CurrZ。これは var ではありません。変数は変更されず、必要な下限も設定されません。結果から計算された高さを読み取ります[1]。この橋は常にその高さを返します。引数は Pascal 形式との互換性のために必要です。
- `WorldNum` — 必須のカード番号: UO.WorldNum()。既知の寸法を持つ現在のマップのみがチェックされます。他のマップは読み込まれません。

## 戻り値

2 つの int の配列: [0] - 通過可能性、1 (条件が満たされた)、0 (条件が満たされていない)。 [1] - Z を計算しました。最初の要素のみが論理的です。アレイ自体を true と比較することはできません。身長 0/マイナスも許容されます。 [0]=0 の場合、高さは到達可能性を証明しません。引数を拒否すると、[0, CurrZ] が返されます。

## 動作

- 動きはなく、ドアが開き、十字線もネットワークパケットもありません。既存のローカル ジオメトリが読み取られます。サーバーは後でステップを拒否する可能性があります。 2 つのリクエストには異なる状態が表示される場合があります。
- 隣接するセルは受け入れられます (X/Y の差は 1 以下です)。より遠くのターゲット、マップを超えている場合、キャラクター/カードがない場合、および IsDestroyed は計算前に拒否します。完全なルートを表示するには、GetPathArray または NewMoveXY を使用します。
- 同じ有効な X/Y は、衝突チェックなしで [1, CurrZ] を与えます。ステップは必要ありません。これは檻から脱出する能力を試すものではありません。キャラクターの状態と現在のパスファインダー ルールは、隣接するステップに影響します。ロードされたジオメトリがないと拒否される可能性があります。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。東のセルをチェック - 直接スクリプト

**引数と実行の流れ：**

- x/y/z は開始位置、x+1/y は隣接するセル、6 番目のパラメーター z は予備の Z、最後のパラメーターは現在のカードです。 result[0]はresult[1]を使用する前にチェックされます。

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var result = UO.IsWorldCellPassable(x,y,z,x+1,y,z,UO.WorldNum());
if (Truth(Truth(result[0]) == true))
{
    UO.Print("Passable, Z=" + Convert.ToString(result[1]));
}
else
{
    UO.Print("Blocked");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。入力引数を変更せずに Z を読み取る - スクリプト関数

**引数と実行の流れ：**

- 呼び出し後、proposedZ は 0 のままです。 targetZ は引数からではなく、結果 [1] から取得されます。失敗した場合、この例では高さについての推論は行われません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    var proposedZ = 0;
    var result = UO.IsWorldCellPassable(x, y, z, x, y + 1, proposedZ, UO.WorldNum());
    if (Truth(result[0] == 1))
    {
        var targetZ = result[1];
        UO.Print("Input=" + Convert.ToString(proposedZ) + "; result=" + Convert.ToString(targetZ));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。フル機能 IsCellOpen - スクリプトクラス

**引数と実行の流れ：**

- Main の下の完全なヘルパーは、ソース X/Y/Z、ターゲット X/Y、およびマップを受け入れます。必要な 6 番目の引数を追加し、配列ではなく int 1/0 のみを返します。したがって、IsCellOpen の結果は true と比較できます。コードはキャラクターを動かしません。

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
        var x = UO.GetX();
        var y = UO.GetY();
        var openCell = IsCellOpen(x, y, UO.GetZ(), x + 1, y + 1, UO.WorldNum());
        if (Truth(Truth(openCell) == true))
        {
            UO.Print("Diagonal cell is locally passable");
        }

        return null;
    }

    dynamic IsCellOpen(dynamic x, dynamic y, dynamic z, dynamic toX, dynamic toY, dynamic map)
    {
        var cellResult = UO.IsWorldCellPassable(x, y, z, toX, toY, z, map);
        if (Truth(ArrayLength(cellResult) != 2))
        {
            return 0;
        }

        return cellResult[0];
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
