[Українська](API-UO-GetAutoSellDelay) · [Русский](RU-API-UO-GetAutoSellDelay) · [English](EN-API-UO-GetAutoSellDelay) · [Deutsch](DE-API-UO-GetAutoSellDelay) · [Français](FR-API-UO-GetAutoSellDelay) · [Italiano](IT-API-UO-GetAutoSellDelay) · [Español](ES-API-UO-GetAutoSellDelay) · [繁體中文](ZH-TW-API-UO-GetAutoSellDelay) · [日本語](JA-API-UO-GetAutoSellDelay) · [한국어](KO-API-UO-GetAutoSellDelay)

# UO.GetAutoSellDelay

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.GetAutoSellDelay();
```

顧客プロファイルから現在の自動販売遅延を読み取ります。

## 引数

パラメータはありません。

## 戻り値

int — 現在の遅延 (ミリ秒単位)。設定者が書き込む値は0…65535に限定されます。 0 は追加の遅延がないことを意味します。これは間違いではありません。ロードされたプロファイルがない場合は、3 が返されます。読み取りによって商品の数量が返されたり、トランザクションが確認されたりすることはありません。

## 動作

- この設定は現在のプロファイルの一般的なものです。別のスクリプトまたは UI での変更は、次回それを読み取るときに表示されます。ゼロは有効な設定ですが、データが欠落していることを示すものではなく、古いスクリプト キャッシュを返す理由にもなりません。
- デフォルト値は 3 ミリ秒です。自動操作を送信した後、マネージャーは次に許可される操作の時間を設定します。先に到着したベンダー リストは、このパスでは処理されません。 getter は待機をトリガーせず、売買自体を送信しません。
- これは、MassMove、Drag/Drop の遅延や手動取引ではありません。新しい値は、次の遅延をスケジュールするときに適用されます。すでに割り当てられているモーメントは再計算されません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。現在の遅延を表示 - 直接スクリプト

**引数と実行の流れ：**

- 議論はありません。遅延 — ミリ秒単位の時間。
- 値は通話時のプロファイルを反映します。保存された var は後で更新されません。

```csharp
var delay = UO.GetAutoSellDelay();
UO.Print("Delay ms: " + Convert.ToString(delay));
```

### 2。設定変更と制限値読み出し - スクリプト機能

**引数と実行の流れ：**

- セッターは 70000 ミリ秒を取得します。許容最大値は 65535 です。この例では、プロファイル設定を変更します。
- プロファイルがロードされるとき、実際には 65535 が含まれている必要があります。 Getter は、元の引数 70000 ではなく、実際の制約された値を返します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetAutoSellDelay(70000);
    var actual = UO.GetAutoSellDelay();
    UO.Print(Convert.ToString(actual));
    return null;
}
```

### 3。ゼロ遅延とゼロ以外の遅延を区別する - シナリオ クラス

**引数と実行の流れ：**

- ゼロは明示的にチェックされます。この例ではプロファイルは変更されません。
- 遅延がゼロであっても、操作が完了したことを意味するわけではありません。トランザクションの結果については、ゲーム オブジェクトを確認してください。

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
        var current = UO.GetAutoSellDelay();
        if (Truth(current == 0))
        {
            UO.Print("No additional delay");
        }
        else
        {
            UO.Print("Delay: " + Convert.ToString(current) + " ms");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
