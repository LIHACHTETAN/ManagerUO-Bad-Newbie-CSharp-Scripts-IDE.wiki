[Українська](API-UO-GetPathArray3D) · [Русский](RU-API-UO-GetPathArray3D) · [English](EN-API-UO-GetPathArray3D) · [Deutsch](DE-API-UO-GetPathArray3D) · [Français](FR-API-UO-GetPathArray3D) · [Italiano](IT-API-UO-GetPathArray3D) · [Español](ES-API-UO-GetPathArray3D) · [繁體中文](ZH-TW-API-UO-GetPathArray3D) · [日本語](JA-API-UO-GetPathArray3D) · [한국어](KO-API-UO-GetPathArray3D)

# UO.GetPathArray3D

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15);
```

高さ制御と追加のフィルターを使用して、世界の 2 点間の完全なパスの配列を計算します。

## 引数

- `startX` — 初期ワールド X、0..65535。
- `startY` — 初期ワールド Y、0..65535。
- `startZ` — 初期高さ - 128..127。
- `finishX` — ターゲットワールド X、0..65535。
- `finishY` — ターゲットワールド Y、0..65535。
- `finishZ` — ターゲットの高さ - 128..127。
- `map` — 現在ロードされているカードの番号 (例: UO.WorldNum())。もう 1 つのマップは、一致する X/Y/Z を含む空の配列を提供します。
- `accuracyXY` — セル内の X と Y の許容値: 両方の偏差がその範囲内に収まる必要があります。値は 0..20 の範囲に制限されます。 0 には正確な X/Y が必要です。
- `accuracyZ` — 高さの許容差: abs(実際の Z - 必要な Z)、0..255 によって制限されます。ゼロには正確な高度が必要です。 255 は、Z リミットを事実上無効にします。
- `run` - 互換性のある実行フラグが必要です。リクエストは何も動きません。この形式では、最適化は常に true であるため、実行してもセルの順序やステップ数は変更されません。
- `maxSteps` — 開始点のない、パス エッジの数に対するオプションの制限。 0/陰性/不在の場合は、一般制限値 4096 を使用します。ここでは、NewMoveXY で観察された変化とは対照的に、細胞について考察します。
- `maxDistance` — ターゲットまでの初期距離 max(abs(dx),abs(dy)) のオプション制限。 0/不在はそれを無効にします。これは、トラバース中に許容される偏差ではなく、見つかったパスの長さでもありません。
- `avoidMobiles` - true は、呼び出し開始時のスナップショットによって、self を除くX/Y のロードされた文字を除外します。このフィルターの高さは考慮されません。デフォルトはfalseです。通常のクライアント許可チェックは引き続き適用されます。
- `avoidStatics` - true は、移動可能または異なる高さであっても、静的エントリを持つセルを除外します。デフォルトはfalseです。これは厳格なフィルターであり、単に通行できない壁を禁止するものではありません。
- `allowDoors` - true は、閉じたドアが通常のチェックに合格しなかった場合でも、見つかったドア タイルを通過する暫定的なパスを許可します。デフォルトはfalseです。ドアは開きません。アクセス、Z、透磁率は実行中に再度チェックする必要があります。
- `allowDiagonal` - true/なしでは、角度チェック付きで 8 方向が許可されます。 false - 前進方向は 4 つだけです。

## 戻り値

`[x,y,z]` レコードの配列。各フィールドは int です。外側の配列の `[0]` が開始点です。最後のエントリは、指定されたターゲット許容値内にあります。空でない配列の場合のみ、ステップ数は ArrayLength(パス)-1 です。空の配列 `[]` は、完全な有効なパスが取得されていないことを意味します (到達不能なターゲット/マップ、制限または検索制限)。開始点がすでに適切である場合、1 つのレコードが返され、ステップ数は 0 になります。部分パスは返されません。

## 動作

- チームはルートを計算するだけです。動き始めたり、ドアが開いたりすることはありません。実行するには、NewMoveXY/MoveXYZ を使用し、自身の結果を確認します。
- 探索では、隣接する移動が等しいコストであるとみなして障害物を回避します。一定のマップ上で、ステップ数が最小のパスが検索されます。クライアントの対角線の高さと制限を含め、各肋骨の実際の開通性がチェックされます。
- 開いているノードは 4096 まで、ステップは 4096 までです。長く複雑なパスがある場合でも、作業制限により空の配列が作成される可能性があります。長いルートをセクションに分割します。
- クライアントでは、計算は最大 32 ノードの部分に分割され、ノード間で約 1 ミリ秒のバジェット チェックが行われます。キャンセルはサービングの間にチェックされます。カードの読み取りはゲーム スレッドに残ります。個々のディスクの固定読み取り時間を保証するものではありません。
- 検証後にマップが変更される場合があります。キャラクターが移動したり、ドアが閉まり、サーバーが状況を修正したりします。結果として得られる配列は、使用可能なローカル データの計画であり、サーバーの確認ではありません。
- SetBadLocation はセルを除外し、SetBadObject は適切に読み込まれたワールド オブジェクトの周囲の領域を除外します。リクエスト時のランタイム リストのスナップショットが使用されます。別の起動からの禁止は継承されません。開始セルが立っているかどうかはチェックされません。開始セルは呼び出しコードによって指定されます。壁内の任意の Z を有効な開始位置として使用することはできません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。正確な許容差を備えた同じ高さのパス - 直接スクリプト

**引数と実行の流れ：**

- 最初の 3 つの値は元の X/Y/Z です。次の 3 つが目的です。
- map=WorldNum()、accuracyXY=0、accuracyZ=0 には正確な位置が必要です。 run=false はウォーキングをトリガーしません。

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var path = UO.GetPathArray3D(x, y, z, x + 4, y, z, UO.WorldNum(), 0, 0, false);
if (Truth(ArrayLength(path) > 0))
{
    UO.Print("Steps: " + Convert.ToString(ArrayLength(path) - 1));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。フィルターを含むすべてのパラメーターはスクリプト関数です

**引数と実行の流れ：**

- ターゲット1445/1690/20; accuracyXY=1、accuracyZ=2; run=true は互換性フラグのままです。
- maxSteps=80、maxDistance=30; avoidMobiles=true、avoidStatics=false、allowDoors=true、allowDiagonal=false。配列は空である可能性があります。
- ドアの隙間は計画上の前提条件です。開いて通過できるという保証はありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 20, UO.WorldNum(), 1, 2, true, 80, 30, true, false, true, false);
    UO.Print("Points: " + Convert.ToString(ArrayLength(path)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 3。最終到達点の読み取り - スクリプト クラス

**引数と実行の流れ：**

- accuracyXY=2/accuracyZ=5 最も近い適切なポイントを解決します。 maxSteps=100。
- last は、キャラクターの現在の位置ではなく、プラン内の最後のエントリです。チームは彼を動かさない。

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
        var path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 0, UO.WorldNum(), 2, 5, false, 100);
        var count = ArrayLength(path);
        if (Truth(count > 0))
        {
            var last = path[count - 1];
            UO.Print("X=" + Convert.ToString(last[0]) + " Y=" + Convert.ToString(last[1]) + " Z=" + Convert.ToString(last[2]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
