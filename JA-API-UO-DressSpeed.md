[Українська](API-UO-DressSpeed) · [Русский](RU-API-UO-DressSpeed) · [English](EN-API-UO-DressSpeed) · [Deutsch](DE-API-UO-DressSpeed) · [Français](FR-API-UO-DressSpeed) · [Italiano](IT-API-UO-DressSpeed) · [Español](ES-API-UO-DressSpeed) · [繁體中文](ZH-TW-API-UO-DressSpeed) · [日本語](JA-API-UO-DressSpeed) · [한국어](KO-API-UO-DressSpeed)

# UO.DressSpeed

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.DressSpeed();
dynamic UO.DressSpeed(object? arg0);
```

現在のランタイムでの着脱操作間の一時停止を読み取るか設定します。一連のアクションの送信がサーバー ルールに対して速すぎることを回避できます。

## 引数

- `value` - オプションのミリ秒。引数なし - 読み取り;引数を指定すると、値は 10..10000 に制限されます。遅延がまだ設定されていない場合、ランタイムの初期値は 0 になります。このコマンドを使用して 0 を書き込むことはできません。

## 戻り値

引数なし: int、現在のミリ秒。引数付き: null、戻り値なし。その後、UO.DressSpeed() を個別に読んでください。ここはboolではありません。

## 動作

- EquipItems/UnequipItems は、受け入れられた操作の後、次の要素の前に DressSpeed を適用します。 Disarm/Undress - 各占有レイヤー後。キャリーが受け入れられた場合、引き出しはさらに DropDelay を尊重します。他のランタイムの同じ設定は変更されません。高速化はサーバーの制限をオーバーライドしません。
- [UO.EquipItems](JA-API-UO-EquipItems) · [UO.UnequipItems](JA-API-UO-UnequipItems) · [UO.DressSpeed](JA-API-UO-DressSpeed) · [UO.DropDelay](JA-API-UO-DropDelay) · [UO.ObjAtLayerEx](JA-API-UO-ObjAtLayerEx)

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 DressSpeed - 1 - 直接スクリプト

**引数と実行の流れ：**

- 現在の一時停止を読み取り、次のセットの最小値を選択します。 0 は、まだ設定されていない遅延を意味します。

```csharp
var delay = UO.DressSpeed();
if (Truth(delay < 350))
{
    UO.DressSpeed(350);
}
return UO.DressSpeed();

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。 DressSpeed — 2 — スクリプト関数

**引数と実行の流れ：**

- 350 ms を設定し、保存された値を別途確認してください。セッターの結果を変数に代入することはできません。セッターは Unit を返します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.DressSpeed(350);
    return UO.DressSpeed();
    return null;
}
```

### 3。 DressSpeed - 3 - シナリオクラス

**引数と実行の流れ：**

- ConfigureDressDelay はスクリプト設定を受け入れます。 15000 は 10000 ミリ秒に制限されます。アシスタントは、実際に保存されたミリ秒を返します。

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
        return ConfigureDressDelay(15000);
        return null;
    }

    dynamic ConfigureDressDelay(dynamic requested)
    {
        UO.DressSpeed(requested);
        return UO.DressSpeed();
    }
}
```
