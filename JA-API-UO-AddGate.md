[Українська](API-UO-AddGate) · [Русский](RU-API-UO-AddGate) · [English](EN-API-UO-AddGate) · [Deutsch](DE-API-UO-AddGate) · [Français](FR-API-UO-AddGate) · [Italiano](IT-API-UO-AddGate) · [Español](ES-API-UO-AddGate) · [繁體中文](ZH-TW-API-UO-AddGate) · [日本語](JA-API-UO-AddGate) · [한국어](KO-API-UO-AddGate)

# UO.AddGate

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.AddGate(object? arg0);
```

## 引数

- `bookSerial` は、互換性のあるスクリプトがレガシー リスト エントリとして保存する識別子の値です。現在の実行時、値は文字列にシリアル化されます。このコマンドは、ワールド内のオブジェクトの存在をチェックしません。

## 戻り値

`void`。チームは、この本の入手可能性やゲーム ポータルの作成については確認していません。

## 動作

- 値は、現在の実行時状態のリスト `AddGate` に追加されます。 ClassicUO では、この互換性リストはゲーム アクションをトリガーせず、読み取るための文書化されたパブリック ゲッターもありません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。ゲートを開かずにIDをレガシーデータとして保存します。 - 直接スクリプト

**引数と実行の流れ：**

- ゲートを開かずにIDをレガシーデータとして保存します。

```csharp
UO.AddGate("0x40012345");
```

### 2。互換性のあるスクリプトに渡された文字列の値を使用します。 - スクリプト機能

**引数と実行の流れ：**

- 互換性のあるスクリプトに渡された文字列の値を使用します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bookSerial = "0x40012345";
    UO.AddGate(bookSerial);
    return null;
}
```

### 3。値をランタイムリスト AddGate に書き込みます。 - スクリプトクラス

**引数と実行の流れ：**

- 値をランタイムリスト AddGate に書き込みます。
- この呼び出しでは互換性データが保存されます。彼は世界中でその本を使いません。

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
        RememberGateBook("0x40012345");
        return null;
    }

    void RememberGateBook(dynamic bookSerial)
    {
        UO.AddGate(bookSerial);
    }
}
```
