[Українська](API-UO-DropDelay) · [Русский](RU-API-UO-DropDelay) · [English](EN-API-UO-DropDelay) · [Deutsch](DE-API-UO-DropDelay) · [Français](FR-API-UO-DropDelay) · [Italiano](IT-API-UO-DropDelay) · [Español](ES-API-UO-DropDelay) · [繁體中文](ZH-TW-API-UO-DropDelay) · [日本語](JA-API-UO-DropDelay) · [한국어](KO-API-UO-DropDelay)

# UO.DropDelay

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.DropDelay();
dynamic UO.DropDelay(object? arg0);
```

アイテム転送で使用されるGrabDelay 実行時遅延を読み取りまたは変更します。

## 引数

- `value` — ミリ秒単位のオプションの遅延。ブリッジ制限は 50..10000 です。

## 戻り値

現在の GrabDelay で int 引数なし。両方のフォームのメタデータに object? が含まれている場合でも、入力フォームは null を返します。

## 動作

- SetDropDelay と GetDropDelay は状態を使用します。 GrabDelay。この設定では、サーバーによる転送の完了の確認ではなく、クライアントによる転送の遅延を指定します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。読み取り遅延 - 直接スクリプト

**引数と実行の流れ：**

- 読み取りはミリ秒を返します。

```csharp
var ms = UO.DropDelay();
UO.Print(Convert.ToString(ms));
```

### 2。遅延の設定 - スクリプト関数

**引数と実行の流れ：**

- このエントリは 250 ミリ秒を設定します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.DropDelay(250);
    return null;
}
```

### 3。ボーダーボトム - スクリプトクラス

**引数と実行の流れ：**

- ゼロは 50 ミリ秒に制限され、その後は前の値に戻ります。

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
        var previous = UO.DropDelay();
        UO.DropDelay(0);
        UO.Print(Convert.ToString(UO.DropDelay()));
        UO.DropDelay(previous);
        return null;
    }
}
```
