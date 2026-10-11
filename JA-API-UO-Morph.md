[Українська](API-UO-Morph) · [Русский](RU-API-UO-Morph) · [English](EN-API-UO-Morph) · [Deutsch](DE-API-UO-Morph) · [Français](FR-API-UO-Morph) · [Italiano](IT-API-UO-Morph) · [Español](ES-API-UO-Morph) · [繁體中文](ZH-TW-API-UO-Morph) · [日本語](JA-API-UO-Morph) · [한국어](KO-API-UO-Morph)

# UO.Morph

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.Morph(object? arg0);
```

現在のキャラクターの graphic をローカルに変更します。

## 引数

- `type` - int body graphic、またはResolveType によって解決された文字列 type。 0 は、最初の Morph で保存された graphic を復元します。ゼロ以外の数値は ushort に減らされます。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- Player なしの Bridge.Morph では何も変わりません。初めて呼び出されるとき、_originalGraphic が保存され、それが Player.Graphic に割り当てられます。 Player が見つからない場合でも、ランタイムは ticksAnim=Timer を更新します。
- これはローカルな外観であり、サーバーの変更や種族/利用可能なスキルの変更ではありません。 ushort 以外の値はこのブリッジ機能ではチェックされず、16 ビットに削減されます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 現在のキャラクターの graphic をローカルに変更します。

```csharp
UO.Morph("0x0190");
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Player なしの Bridge.Morph では何も変わりません。初めて呼び出されるとき、_originalGraphic が保存され、それが Player.Graphic に割り当てられます。 Player が見つからない場合でも、ランタイムは ticksAnim=Timer を更新します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Morph(0);
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- これはローカルな外観であり、サーバーの変更や種族/利用可能なスキルの変更ではありません。 ushort 以外の値はこのブリッジ機能ではチェックされず、16 ビットに削減されます。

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
        UO.Morph("0x0190");
        UO.Wait(500);
        UO.Morph(0);
        return null;
    }
}
```
