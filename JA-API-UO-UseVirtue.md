[Українська](API-UO-UseVirtue) · [Русский](RU-API-UO-UseVirtue) · [English](EN-API-UO-UseVirtue) · [Deutsch](DE-API-UO-UseVirtue) · [Français](FR-API-UO-UseVirtue) · [Italiano](IT-API-UO-UseVirtue) · [Español](ES-API-UO-UseVirtue) · [繁體中文](ZH-TW-API-UO-UseVirtue) · [日本語](JA-API-UO-UseVirtue) · [한국어](KO-API-UO-UseVirtue)

# UO.UseVirtue

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.UseVirtue(object? arg0);
```

美徳の適用を要求します。

## 引数

- `VirtueName` — 名誉/犠牲/勇気/思いやり/正直/謙虚/正義/霊性の大文字と小文字を区別せず、外側のスペースを削除した名前、または double-テキスト ID 1..8。

## 戻り値

数値フラグ int: 1 - Send_InvokeVirtueRequest 経由で送信された有効な ID 1..8。 0 - 名前が不明/無効な ID。これはサーバーへの影響を確認するものではありません。

## 動作

- 名前はIDに対応します: 名誉=1、犠牲=2、勇気=3、慈悲=4、誠実=5、謙虚=6、正義=7、精神性=8。この関数の数値解析では、0x 変換ではなく int.TryParse が使用されます。
- チーム自体はフォローアップの目標を設定したり、美徳ポイントや利用可能性をチェックしたりしません。これはサーバーによって決定されます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 美徳の適用を要求します。

```csharp
UO.Print(UO.UseVirtue("Honor"));
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- 名前はIDに対応します: 名誉=1、犠牲=2、勇気=3、慈悲=4、誠実=5、謙虚=6、正義=7、精神性=8。この関数の数値解析では、0x 変換ではなく int.TryParse が使用されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.UseVirtue("1"));
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- チーム自体はフォローアップの目標を設定したり、美徳ポイントや利用可能性をチェックしたりしません。これはサーバーによって決定されます。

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
        var accepted = UO.UseVirtue("Honor");
        if (Truth(accepted))
        {
            UO.Print("Virtue request sent");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
