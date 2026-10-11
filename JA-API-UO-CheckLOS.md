[Українська](API-UO-CheckLOS) · [Русский](RU-API-UO-CheckLOS) · [English](EN-API-UO-CheckLOS) · [Deutsch](DE-API-UO-CheckLOS) · [Français](FR-API-UO-CheckLOS) · [Italiano](IT-API-UO-CheckLOS) · [Español](ES-API-UO-CheckLOS) · [繁體中文](ZH-TW-API-UO-CheckLOS) · [日本語](JA-API-UO-CheckLOS) · [한국어](KO-API-UO-CheckLOS)

# UO.CheckLOS

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.CheckLOS(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

CheckPortableLineOfSight を介して 2 つのマップポイント間のラインのローカル通過可能性をチェックします。

## 引数

- `Xfrom` — ソース X: 0..65535。
- `Yfrom` — ソース Y: 0..65535。
- `Zfrom` — イニシャル Z、int。
- `Xto` - 終了 X: 0..65535。
- `Yto` - 終了 Y: 0..65535。
- `Zto` — 最終 Z、int。
- `WorldNum` - 0..255。ゼロ以外の長さのビームは、現在ロードされている _world.Map/World.Map のみを読み取ります。 CheckWorldStep を介して、WorldNum == _world.MapIndex とライブ Player.Pathfinder が必要です。別のファセットはロードまたは要求されていません。マップ/キャラクター/パスファインダーがないか、ステップが利用できません - 0。同一の X/Y を除外すると、セルのサイクル全体がスキップされます。X/Y が 0..65535、WorldNum が 0..255 で、abs(Zfrom-Zto)<=20 は、カードがロードされていない場合やカード番号が異なる場合でも、1 を返します。これは、ジオメトリや到達可能性を証明するものではありません。結果はローカルであり、LOS サーバー ソリューションではありません。

## 戻り値

int 1 — ローカル光線は X/Y に到達し、最終的な高さは Zto との差が 20 以内です。 0 - 無効な座標、障害物、またはチェック限界。

## 動作

- ビームはブレゼンハム アルゴリズムを使用して、最大 4096 ステップで移動します。各セルでは、BadLocations、CheckWorldStep、および返された高さが考慮されます。
- LosOptions != 0 に加えて CheckLosCell が使用される場合。ビット 0x100 は、対角線の両側の正方形をチェックします。ローカル ジオメトリ チェックでは、サーバー固有の LOS ルールは検証されず、何も移動されません。
- マイナー byte (値 & 0xFF) はアルゴリズム 1..4 を選択します。 CheckLosCell のマイナー byte の他の値には、3 アルゴリズムが使用されます。アルゴリズム1/2は壁と通行不能をブロックし、3はさらにNoShootをブロックし、4は0x200でのみNoShootを有効にし、0x400でのみ窓の障害物を許可します。ビット 0x100 は、選択されたアルゴリズムの各対角ビーム ステップの両側のセルをさらにチェックします。 value=0 は追加の CheckLosCell/対角チェックを無効にしますが、BadLocations と CheckWorldStep は残ります。たとえば、4+0x100+0x200+0x400 は 3 つのフラグを持つカスタムを選択します。 setter は、正規化されたアルゴリズムではなく、元の int を保持します。
- ゼロ以外の長さのビームは、現在ロードされている _world.Map/World.Map のみを読み取ります。 CheckWorldStep を介して、WorldNum == _world.MapIndex とライブ Player.Pathfinder が必要です。別のファセットはロードまたは要求されていません。マップ/キャラクター/パスファインダーがないか、ステップが利用できません - 0。同一の X/Y を除外すると、セルのサイクル全体がスキップされます。X/Y が 0..65535、WorldNum が 0..255 で、abs(Zfrom-Zto)<=20 は、ロードされているカードがなくても、または異なるカード番号があっても、1 を返します。これは、ジオメトリや到達可能性を証明するものではありません。結果はローカルであり、LOS サーバー ソリューションではありません。
- CheckLosCell は、1 つのセルのロードされた Land/Static/Multi/Item をバイパスします。 ABS(rayZ-land.Z)<=20 の通行不能な土地ブロック。 Static/Multi/Item フラグは、tile.Z-2 .. tile.Z+max(1,Height)+2; の範囲でのみ有効です。許可されたカスタム ウィンドウは、Wall/Impassable/NoShoot がチェックされるまでスキップされます。 X/Y ビームはブレゼンハムを使用し、最大 4096 ステップ。 Z はサーフェス CheckWorldStep から取得され、Zto に補間されません。最終的な高さの許容差は 20 です。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。現在のセルの行 - 直接スクリプト

**引数と実行の流れ：**

- 同一の点が許容される X/Y/マップ内を通過します。

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var visible = UO.CheckLOS(x,y,z,x,y,z,UO.WorldNum());
UO.Print(Convert.ToString(visible));
```

### 2。 Checking adjacent cell - script function

**引数と実行の流れ：**

- 隣接セルの高さと透過率はローカル マップから読み取られます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    var clear = UO.CheckLOS(x, y, z, x + 1, y, z, UO.WorldNum());
    UO.Print(Convert.ToString(clear));
    return null;
}
```

### 3。無効な座標 — スクリプト クラス

**引数と実行の流れ：**

- 負の X は、マップを通過せずに 0 という結果で拒否されます。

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
        var clear = UO.CheckLOS(-1, 0, 0, 0, 0, 0, 0);
        UO.Print(Convert.ToString(clear));
        return null;
    }
}
```
