[Українська](API-UO-PrivateGetTile) · [Русский](RU-API-UO-PrivateGetTile) · [English](EN-API-UO-PrivateGetTile) · [Deutsch](DE-API-UO-PrivateGetTile) · [Français](FR-API-UO-PrivateGetTile) · [Italiano](IT-API-UO-PrivateGetTile) · [Español](ES-API-UO-PrivateGetTile) · [繁體中文](ZH-TW-API-UO-PrivateGetTile) · [日本語](JA-API-UO-PrivateGetTile) · [한국어](KO-API-UO-PrivateGetTile)

# UO.PrivateGetTile

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
string UO.PrivateGetTile(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

ローカル セル内の指定された範囲で最初の graphic を検索します。

## 引数

- `x` — 現在のマップの int ワールド座標。
- `y` — 現在のマップの int ワールド座標。
- `unknown` — 従来のパラメーター int は構文内に保持されますが、ブリッジはそれを使用しません。
- `minTile` - int 包含境界 graphic。順序は自動的に変更されません。 minTile>maxTile が一致しません。
- `maxTile` - int 包含境界 graphic。順序は自動的に変更されません。 minTile>maxTile が一致しません。

## 戻り値

string 最初に一致したgraphicの「0xXXXX」; 「0x0000」 - 一致しないか、マップがロードされていません。実際のgraphic=0 もこの表現を持ちます。

## 動作

- PrivateGetTile は、すべてのセル オブジェクトの TNext チェーンをマップ順に走査し、graphic>=minTile && graphic<=maxTile を比較します。静的のみフィルタリングされず、hue/高さは考慮されません。
- パスファインダー/サーバー要求はありません。正確に構造化されたジオメトリを作成するには、GetWorldCell/ReadStaticsXY を使用します。不足しているカードのガードは、以前の不一致のセンチネルを返します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- ローカル セル内の指定された範囲で最初の graphic を検索します。

```csharp
UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535));
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- PrivateGetTile は、すべてのセル オブジェクトの TNext チェーンをマップ順に走査し、graphic>=minTile && graphic<=maxTile を比較します。静的のみフィルタリングされず、hue/高さは考慮されません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0x0E21, 0x0E21));
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- パスファインダー/サーバー要求はありません。正確に構造化されたジオメトリを作成するには、GetWorldCell/ReadStaticsXY を使用します。不足しているカードのガードは、以前の不一致のセンチネルを返します。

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
        var tile = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535);
        if (Truth(tile != "0x0000"))
        {
            UO.Print(tile);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
