[Українська](API-UO-AddStep) · [Русский](RU-API-UO-AddStep) · [English](EN-API-UO-AddStep) · [Deutsch](DE-API-UO-AddStep) · [Français](FR-API-UO-AddStep) · [Italiano](IT-API-UO-AddStep) · [Español](ES-API-UO-AddStep) · [繁體中文](ZH-TW-API-UO-AddStep) · [日本語](JA-API-UO-AddStep) · [한국어](KO-API-UO-AddStep)

# UO.AddStep

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.AddStep(object? arg0);
```

## 引数

- `directions` は、ランタイムがテキストに変換し、互換性リスト `AddStep` に追加する値です。方向自体は解釈できません。

## 戻り値

`void`。この呼び出しは値を返さず、移動を確認しません。

## 動作

- 各呼び出しでは、引数の文字列表現が現在の実行状態のリスト `AddStep` に追加されます。このレガシー エントリはモーション コマンドを送信せず、現在の実装にはパブリック ゲッターがありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。値を従来のリストに書き込みます。キャラクターは動きません。 - 直接スクリプト

**引数と実行の流れ：**

- 値を従来のリストに書き込みます。キャラクターは動きません。

```csharp
UO.AddStep(2);
```

### 2。テキスト値を渡す: 指示として実行されるのではなく、レコードとして保存されます。 - スクリプト機能

**引数と実行の流れ：**

- テキスト値を渡す: 指示として実行されるのではなく、レコードとして保存されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var legacyValue = "east";
    UO.AddStep(legacyValue);
    return null;
}
```

### 3。呼び出しごとに、現在のランタイムの AddStep に個別のエントリが追加されます。 - スクリプトクラス

**引数と実行の流れ：**

- 呼び出しごとに、現在のランタイムの AddStep に個別のエントリが追加されます。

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
        UO.AddStep(1);
        UO.AddStep(2);
        return null;
    }
}
```
