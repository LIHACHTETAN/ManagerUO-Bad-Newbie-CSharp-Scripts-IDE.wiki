[Українська](API-UO-LastTile) · [Русский](RU-API-UO-LastTile) · [English](EN-API-UO-LastTile) · [Deutsch](DE-API-UO-LastTile) · [Français](FR-API-UO-LastTile) · [Italiano](IT-API-UO-LastTile) · [Español](ES-API-UO-LastTile) · [繁體中文](ZH-TW-API-UO-LastTile) · [日本語](JA-API-UO-LastTile) · [한국어](KO-API-UO-LastTile)

# UO.LastTile

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
string UO.LastTile();
int UO.LastTile(object? arg0);
```

最後に保存されたタイル ターゲットを読み取ります。

## 引数

- `index` - オプション int 0..3: 0=graphic、1=X、2=Y、 3=Z。範囲外 - 0。インデックスがない場合は、レコード全体の行が返されます。

## 戻り値

引数なし string "graphic X Y Z" 10 進フィールドあり。 1 つのフィールドのインデックス - int 付き。欠落している/短いエントリにはゼロが埋め込まれます。

## 動作

- NormalizeLastTile は、不足しているフィールドを 4 つまで補完します。この行にはmap/hue/serialが含まれていません。値 0 は、実際の graphic/座標、またはフィールドを意味しない可能性があります。
- このコマンドは、保存されたタイル ターゲットのみを読み取ります。ターゲットを作成したり、新しいセルを選択したりしません。 WaitTargetTile("lasttile") は、別のレコードの存在チェックを使用します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 最後に保存されたタイル ターゲットを読み取ります。

```csharp
UO.Print(UO.LastTile());
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- NormalizeLastTile は、不足しているフィールドを 4 つまで補完します。この行にはmap/hue/serialが含まれていません。値 0 は、実際の graphic/座標、またはフィールドを意味しない可能性があります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.LastTile(1));
    UO.Print(UO.LastTile(2));
    UO.Print(UO.LastTile(3));
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- このコマンドは、保存されたタイル ターゲットのみを読み取ります。ターゲットを作成したり、新しいセルを選択したりしません。 WaitTargetTile("lasttile") は、別のレコードの存在チェックを使用します。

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
        var graphic = UO.LastTile(0);
        var x = UO.LastTile(1);
        var y = UO.LastTile(2);
        var z = UO.LastTile(3);
        UO.Print(Convert.ToString(graphic) + " " + Convert.ToString(x) + " " + Convert.ToString(y) + " " + Convert.ToString(z));
        return null;
    }
}
```
