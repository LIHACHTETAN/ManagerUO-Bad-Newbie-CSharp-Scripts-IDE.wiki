[Українська](API-UO-FixWalk) · [Русский](RU-API-UO-FixWalk) · [English](EN-API-UO-FixWalk) · [Deutsch](DE-API-UO-FixWalk) · [Français](FR-API-UO-FixWalk) · [Italiano](IT-API-UO-FixWalk) · [Español](ES-API-UO-FixWalk) · [繁體中文](ZH-TW-API-UO-FixWalk) · [日本語](JA-API-UO-FixWalk) · [한국어](KO-API-UO-FixWalk)

# UO.FixWalk

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.FixWalk();
```

従来のネイティブ クライアント パッチ FixWalk が ClassicUO に必要ないという通知を出力します。

## 引数

パラメータはありません。

## 戻り値

void - 戻り値はありません。

## 動作

- ExecuteLegacyManualAlias ブランチは SystemMessage のみを呼び出します。動き、音声、コンテナ、ネットワーク プロトコルは修正されません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。互換性に関する通知 - ダイレクト スクリプト

**引数と実行の流れ：**

- このメッセージには、古いパッチが必要ないことが説明されています。

```csharp
UO.FixWalk();
```

### 2。プロシージャの呼び出し - スクリプト関数

**引数と実行の流れ：**

- 互換性手順によってゲームの世界が変わるわけではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    CompatibilityNotice();
    return null;
}

void CompatibilityNotice()
{
    UO.FixWalk();
}
```

### 3。スクリプトの継続 - スクリプト クラス

**引数と実行の流れ：**

- 診断メッセージの後、実行は続行されます。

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
        UO.FixWalk();
        UO.Print("continued");
        return null;
    }
}
```
