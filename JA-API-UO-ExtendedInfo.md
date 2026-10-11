[Українська](API-UO-ExtendedInfo) · [Русский](RU-API-UO-ExtendedInfo) · [English](EN-API-UO-ExtendedInfo) · [Deutsch](DE-API-UO-ExtendedInfo) · [Français](FR-API-UO-ExtendedInfo) · [Italiano](IT-API-UO-ExtendedInfo) · [Español](ES-API-UO-ExtendedInfo) · [繁體中文](ZH-TW-API-UO-ExtendedInfo) · [日本語](JA-API-UO-ExtendedInfo) · [한국어](KO-API-UO-ExtendedInfo)

# UO.ExtendedInfo

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.ExtendedInfo();
```

現在のクライアント接続構成の 4 つのフィールドを返します。

## 引数

パラメータはありません。

## 戻り値

Array [ClientPath:string, CurrentProfilePath:string, GameServerAddress:string, GameServerPort:int].

## 動作

- フィールドの順序は固定されています。 ClientPath と CurrentProfilePath はクライアント パスです。 GameServerAddress および GameServerPort はグローバル設定を読み取ります。GlobalSettings.IP/ポート: これは設定されたアドレスであり、実際のピア マネージャー セッションはチェックしません。リストにはパスワードが含まれておらず、サーバーに情報の入力を求めるプロンプトも表示されません。プロファイル/接続を選択する前に、値を空白にすることができます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。出力フィールド - 直接スクリプト

**引数と実行の流れ：**

- 配列には混合型が含まれているため、Convert.ToString が使用されます。

```csharp
var info = UO.ExtendedInfo();
for (int i = (int)(0); i <= ArrayLength(info)-1; i += (int)(1))
{
    UO.Print(Convert.ToString(info[i]));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2。アドレスとポートの印刷 - スクリプト関数

**引数と実行の流れ：**

- インデックス 2 と 3 はアドレスとポートです。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var info = UO.ExtendedInfo();
    UO.Print(Convert.ToString(info[2]) + ":" + Convert.ToString(info[3]));
    return null;
}
```

### 3。プロファイル パスの読み取り - スクリプト クラス

**引数と実行の流れ：**

- インデックス 1 — ClientPath ではなく、CurrentProfilePath。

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
        var info = UO.ExtendedInfo();
        var path = info[1];
        UO.Print(path);
        return null;
    }
}
```
