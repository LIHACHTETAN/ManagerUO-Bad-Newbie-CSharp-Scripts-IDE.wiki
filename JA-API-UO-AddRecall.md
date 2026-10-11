[Українська](API-UO-AddRecall) · [Русский](RU-API-UO-AddRecall) · [English](EN-API-UO-AddRecall) · [Deutsch](DE-API-UO-AddRecall) · [Français](FR-API-UO-AddRecall) · [Italiano](IT-API-UO-AddRecall) · [Español](ES-API-UO-AddRecall) · [繁體中文](ZH-TW-API-UO-AddRecall) · [日本語](JA-API-UO-AddRecall) · [한국어](KO-API-UO-AddRecall)

# UO.AddRecall

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.AddRecall(object? arg0);
```

## 引数

- `bookSerial` は、互換性のあるスクリプトがレガシー リスト エントリとして保存する識別子の値です。ランタイムは渡された値を文字列にシリアル化します。

## 戻り値

`void`。この呼び出しは結果を返さず、本の存在を確認しません。

## 動作

- 値は、現在の実行時状態のリスト `AddRecall` に追加されます。 ClassicUO では、この互換性リスト自体はゲーム コマンドを送信せず、読み取るための文書化されたパブリック ゲッターもありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。値を互換性データとして保存し、Recall を実行しないでください。 - 直接スクリプト

**引数と実行の流れ：**

- 値を互換性データとして保存し、Recall を実行しないでください。

```csharp
UO.AddRecall("0x40012345");
```

### 2。文字列変数を介して識別子を渡します。 - スクリプト機能

**引数と実行の流れ：**

- 文字列変数を介して識別子を渡します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bookSerial = "0x40012345";
    UO.AddRecall(bookSerial);
    return null;
}
```

### 3。呼び出しごとに、現在のランタイムの AddRecall に個別のエントリが追加されます。 - スクリプトクラス

**引数と実行の流れ：**

- 呼び出しごとに、現在のランタイムの AddRecall に個別のエントリが追加されます。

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
        UO.AddRecall("0x40012345");
        UO.AddRecall("0x40012346");
        return null;
    }
}
```
