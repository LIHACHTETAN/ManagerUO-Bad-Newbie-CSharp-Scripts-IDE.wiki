[Українська](API-UO-ConvertIntegerToFlags) · [Русский](RU-API-UO-ConvertIntegerToFlags) · [English](EN-API-UO-ConvertIntegerToFlags) · [Deutsch](DE-API-UO-ConvertIntegerToFlags) · [Français](FR-API-UO-ConvertIntegerToFlags) · [Italiano](IT-API-UO-ConvertIntegerToFlags) · [Español](ES-API-UO-ConvertIntegerToFlags) · [繁體中文](ZH-TW-API-UO-ConvertIntegerToFlags) · [日本語](JA-API-UO-ConvertIntegerToFlags) · [한국어](KO-API-UO-ConvertIntegerToFlags)

# UO.ConvertIntegerToFlags

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.ConvertIntegerToFlags(object? arg0, object? arg1);
```

タイル フラグの数値マスクを解析して列挙名 TileFlag の配列にします。

## 引数

- `Group` - int: 1 または 2 のみが変換を有効にします。他の値を指定すると空の配列になります。
- `Value` — Arg が符号付き 32 ビット int に変換し、ブリッジして ulong に導くマスク。上位 64 ビット フラグの場合、この形式では完全なマスクが保持されません。

## 戻り値

非ゼロ TileFlag という名前の文字列の配列。そのビットはマスク内に完全に存在します。マスク 0 は空の配列を生成します。

## 動作

- グループ 1 と 2 は、異なるディレクトリではなく、同じ Enum.GetValues<TileFlag> を使用します。これはローカル マスク変換です。タイルデータは要求されません。
- API-登録は object? を使用しますが、Arg(1) ディスパッチャは int を渡します。 ulong にキャストする場合、負の int は符号拡張されます。 GetTileFlags は、下位の 32 ビットのみを signed int として返します。この互換性のあるペアは、完全な 64 ビットのタイルデータ コントラクトを提供しません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 Null マスク - 直接スクリプト

**引数と実行の流れ：**

- マスク 0 にはゼロ以外のフラグが存在しません。

```csharp
var flags = UO.ConvertIntegerToFlags(1,0);
UO.Print(Convert.ToString(ArrayLength(flags)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2。下位ビットマスク - スクリプト関数

**引数と実行の流れ：**

- 配列には、選択したマスクの実際の名前 TileFlag が含まれます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var flags = UO.ConvertIntegerToFlags(2, 1);
    for (int i = (int)(0); i <= ArrayLength(flags) - 1; i += (int)(1))
    {
        UO.Print(flags[i]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 3。無効なグループ - スクリプト クラス

**引数と実行の流れ：**

- グループ 0 はこのコマンドでは受け入れられず、空の配列を返します。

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
        var flags = UO.ConvertIntegerToFlags(0, 1);
        UO.Print(Convert.ToString(ArrayLength(flags)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
