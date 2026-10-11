[Українська](API-UO-ClearBadObjectList) · [Русский](RU-API-UO-ClearBadObjectList) · [English](EN-API-UO-ClearBadObjectList) · [Deutsch](DE-API-UO-ClearBadObjectList) · [Français](FR-API-UO-ClearBadObjectList) · [Italiano](IT-API-UO-ClearBadObjectList) · [Español](ES-API-UO-ClearBadObjectList) · [繁體中文](ZH-TW-API-UO-ClearBadObjectList) · [日本語](JA-API-UO-ClearBadObjectList) · [한국어](KO-API-UO-ClearBadObjectList)

# UO.ClearBadObjectList

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.ClearBadObjectList();
```

現在のランタイムで SetBadObject によって追加されたすべての type/hue/radius ルールを削除します。

## 引数

パラメータはありません。

## 戻り値

void - 戻り値はありません。別の回線で電話してください。 true/false や歩数ではありません。

## 動作

- パラメータはありません。リストが空のときに再度呼び出しても安全です。
- SetBadLocation を浄化したり、自然の障害物を除去したりするものではありません。新しい移動またはパスの要求では、クリアされたリストが使用されます。以前に開始されたルートは、独自のスナップショットを保存します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。項目ルールのリセット - 直接スクリプト

**引数と実行の流れ：**

- 引数はありません。通話は別の回線に記録されます。
- 結果 true/false はなく、削除されたルールの数もありません。

```csharp
UO.ClearBadObjectList();
```

### 2。ルールセットの置換 - スクリプト関数

**引数と実行の流れ：**

- クリア後​​は任意の色のtype=0x398Cのみが追加されます。
- 半径=2は、次のルートの適切なアイテムの周囲の5×5の正方形を除外します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, -1, 2);
    return null;
}
```

### 3。アプリケーション禁止完全リセット後のパス再計算 - スクリプトクラス

**引数と実行の流れ：**

- 2 つのリストは独立しています。両方のコマンドを呼び出して両方をリセットします。
- 東の 3 つの正方形はターゲットの例です。マップの通行可能性、高度、探索限界は維持されます。空の配列も有効な結果です。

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
        UO.ClearBadObjectList();
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), true, 0);
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
