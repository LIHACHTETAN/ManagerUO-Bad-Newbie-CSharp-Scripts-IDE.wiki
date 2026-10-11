[Українська](API-UO-StealthCnt) · [Русский](RU-API-UO-StealthCnt) · [English](EN-API-UO-StealthCnt) · [Deutsch](DE-API-UO-StealthCnt) · [Français](FR-API-UO-StealthCnt) · [Italiano](IT-API-UO-StealthCnt) · [Español](ES-API-UO-StealthCnt) · [繁體中文](ZH-TW-API-UO-StealthCnt) · [日本語](JA-API-UO-StealthCnt) · [한국어](KO-API-UO-StealthCnt)

# UO.StealthCnt

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.StealthCnt();
```

キャラクターのローカル ステルス オフセット カウンターを読み取ります。

## 引数

パラメータはありません。

## 戻り値

int は、IsHidden での呼び出し間の累積合計 max(abs(deltaX),abs(deltaY)) です。これは、サーバー ステルス ステップの保証された数や残りの制限ではありません。

## 動作

- Player がない場合、または Player が非表示になっていない場合、count=0 がリセットされ、現在の X/Y (または -1) ​​が保存されます。ステルス時、以前に保存された X/Y と比較し、オフセットを追加して座標を更新します。
- カウンタは読み取られると変化します。通話間を行ったり来たりすることはスキップできます。 X/Y を使用せずに Z を変更しても、カウンターは増加しません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- キャラクターのローカル ステルス オフセット カウンターを読み取ります。

```csharp
UO.Print(UO.StealthCnt());
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Player がない場合、または Player が非表示になっていない場合、count=0 がリセットされ、現在の X/Y (または -1) ​​が保存されます。ステルス時、以前に保存された X/Y と比較し、オフセットを追加して座標を更新します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.StealthCnt();
    UO.Wait(500);
    UO.Print(UO.StealthCnt() - before);
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- カウンタは読み取られると変化します。通話間を行ったり来たりすることはスキップできます。 X/Y を使用せずに Z を変更しても、カウンターは増加しません。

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
        if (Truth(UO.Hidden()))
        {
            UO.Print(UO.StealthCnt());
        }
        else
        {
            UO.Print(UO.StealthCnt());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
