[Українська](API-UO-ContainerOff) · [Русский](RU-API-UO-ContainerOff) · [English](EN-API-UO-ContainerOff) · [Deutsch](DE-API-UO-ContainerOff) · [Français](FR-API-UO-ContainerOff) · [Italiano](IT-API-UO-ContainerOff) · [Español](ES-API-UO-ContainerOff) · [繁體中文](ZH-TW-API-UO-ContainerOff) · [日本語](JA-API-UO-ContainerOff) · [한국어](KO-API-UO-ContainerOff)

# UO.ContainerOff

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.ContainerOff();
```

指定された受信側ランタイム コンテナーをリセットします。

## 引数

パラメータはありません。

## 戻り値

void - 戻り値はありません。

## 動作

- UnsetReceivingContainer を呼び出し、State.ReceivingContainer=0 を書き込みます。明示的な割り当てのない次の Grab 操作では、バックパックが使用可能な場合はバックパックを使用します。アイテムは移動せず、コンテナ ウィンドウも閉じません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。割り当てのリセット - 直接スクリプト

**引数と実行の流れ：**

- 状態 ReceivingContainer が 0 になります。

```csharp
UO.ContainerOff();
```

### 2。割り当て後のリセット - スクリプト関数

**引数と実行の流れ：**

- 割り当てはクリアされます。このアクションによってコンテンツは移動されません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetReceivingContainer("backpack");
    UO.ContainerOff();
    return null;
}
```

### 3。リセット - スクリプト クラス

**引数と実行の流れ：**

- ヌル状態では、繰り返しリセットできます。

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
        UO.ContainerOff();
        UO.ContainerOff();
        return null;
    }
}
```
