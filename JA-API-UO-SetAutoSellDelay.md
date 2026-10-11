[Українська](API-UO-SetAutoSellDelay) · [Русский](RU-API-UO-SetAutoSellDelay) · [English](EN-API-UO-SetAutoSellDelay) · [Deutsch](DE-API-UO-SetAutoSellDelay) · [Français](FR-API-UO-SetAutoSellDelay) · [Italiano](IT-API-UO-SetAutoSellDelay) · [Español](ES-API-UO-SetAutoSellDelay) · [繁體中文](ZH-TW-API-UO-SetAutoSellDelay) · [日本語](JA-API-UO-SetAutoSellDelay) · [한국어](KO-API-UO-SetAutoSellDelay)

# UO.SetAutoSellDelay

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.SetAutoSellDelay(object? arg0);
```

自動販売遅延を設定し、現在のプロファイルを保存します。

## 引数

- `Value` — 必要なミリ秒数。負の値は 0 に制限され、65535 より大きい値は数値 65535 に制限されます。 0 は追加の遅延を無効にしますが、自動取引自体は無効にしません。

## 戻り値

void - 戻り値はありません。別の行として呼び出してから、GetAutoSellDelay() を使用して有効な設定を読み取ります。プロファイルがない場合、セッターは何も保存しません。この状態のゲッターは標準 3 ミリ秒を与えます。

## 動作

- この設定は現在のプロファイルの一般的なものです。別のスクリプトまたは UI での変更は、次回それを読み取るときに表示されます。ゼロは有効な設定ですが、データが欠落していることを示すものではなく、古いスクリプト キャッシュを返す理由にもなりません。
- デフォルト値は 3 ミリ秒です。自動操作を送信した後、マネージャーは次に許可される操作の時間を設定します。先に到着したベンダー リストは、このパスでは処理されません。 getter は待機をトリガーせず、売買自体を送信しません。
- これは、MassMove、Drag/Drop の遅延や手動取引ではありません。新しい値は、次の遅延をスケジュールするときに適用されます。すでに割り当てられているモーメントは再計算されません。
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。間隔を設定 350 ms - 直接スクリプト

**引数と実行の流れ：**

- 値=350 — 許可される自動操作間のミリ秒。
- 設定は現在のプロファイルに保存され、他のスクリプトから参照できるようになります。

```csharp
UO.SetAutoSellDelay(350);
UO.Print(Convert.ToString(UO.GetAutoSellDelay()));
```

### 2。追加の遅延を削除する - スクリプト関数

**引数と実行の流れ：**

- Value=0 には独立した意味があります。以前のゼロ以外の値には置き換えられません。
- 遅延だけが変わります。ルール、リスト、一般的な自動売買スイッチは別途設定されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetAutoSellDelay(0);
    var actual = UO.GetAutoSellDelay();
    if (Truth(actual == 0))
    {
        UO.Print("Delay disabled");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。計算値の適用 - スクリプト クラス

**引数と実行の流れ：**

- requested=70000 が最大値を超えています。適用されると、セッター制限の後にプロファイルが読み取られます。
- プロファイルがロードされると、結果は 65535 になります。標準の遅延に戻すには、3 を使用してセッターを明示的に呼び出します。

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
        var requested = 70000;
        UO.SetAutoSellDelay(requested);
        var applied = UO.GetAutoSellDelay();
        UO.Print("Requested: " + Convert.ToString(requested));
        UO.Print("Applied: " + Convert.ToString(applied));
        return null;
    }
}
```
