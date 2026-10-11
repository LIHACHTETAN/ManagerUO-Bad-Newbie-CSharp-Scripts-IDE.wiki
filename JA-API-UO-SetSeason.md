[Українська](API-UO-SetSeason) · [Русский](RU-API-UO-SetSeason) · [English](EN-API-UO-SetSeason) · [Deutsch](DE-API-UO-SetSeason) · [Français](FR-API-UO-SetSeason) · [Italiano](IT-API-UO-SetSeason) · [Español](ES-API-UO-SetSeason) · [繁體中文](ZH-TW-API-UO-SetSeason) · [日本語](JA-API-UO-SetSeason) · [한국어](KO-API-UO-SetSeason)

# UO.SetSeason

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.SetSeason(object? arg0);
```

表示される季節をローカルに変更します。

## 引数

- `season` — int: 0..4; 0 より下の値/4 より上の値は、最も近い境界に制限されます。この番号は、クライアントの列挙型 Season に対応します。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- Bridge.SetSeason は _world.ChangeSeason((シーズン)クランプ(シーズン,0,4), -1) を呼び出します。これはクライアントの世界の表示であり、サーバーの季節を変更する要求ではありません。
- サーバーのデータにより、後で季節が再び変更される可能性があります。このコマンドは、地図、サーバーの天気、カレンダーの日付を変更しません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 表示される季節をローカルに変更します。

```csharp
UO.SetSeason(0);
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Bridge.SetSeason は _world.ChangeSeason((シーズン)クランプ(シーズン,0,4), -1) を呼び出します。これはクライアントの世界の表示であり、サーバーの季節を変更する要求ではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetSeason(4);
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- サーバーのデータにより、後で季節が再び変更される可能性があります。このコマンドは、地図、サーバーの天気、カレンダーの日付を変更しません。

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
        UO.SetSeason(99);
        UO.Print("Season clamped to 4");
        return null;
    }
}
```
