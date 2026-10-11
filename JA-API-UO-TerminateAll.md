[Українська](API-UO-TerminateAll) · [Русский](RU-API-UO-TerminateAll) · [English](EN-API-UO-TerminateAll) · [Deutsch](DE-API-UO-TerminateAll) · [Français](FR-API-UO-TerminateAll) · [Italiano](IT-API-UO-TerminateAll) · [Español](ES-API-UO-TerminateAll) · [繁體中文](ZH-TW-API-UO-TerminateAll) · [日本語](JA-API-UO-TerminateAll) · [한국어](KO-API-UO-TerminateAll)

# UO.TerminateAll

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.TerminateAll();
```

## 引数

パラメータはありません。

## 戻り値

void: 結果がありません。このコマンドは、現在のすべての実行のキャンセルを要求し、それ自体がキャンセルされていない場合は呼び出し元のコードに制御を返します。ワーカー スレッドは、キャンセル チェックがトリガーされた後にクリーンアップされます。

## 動作

- 正確な構文は UO.TerminateAll() で、名前の中にスペースや引数は含まれません。 UO.Terminate("all") は互換性のある代替表記としてサポートされています。
- 実行中のプロシージャ、手動で一時停止してブレークポイントを設定したプロシージャ、組み込みの待機、および登録された遅延実行を停止します。仕事がないときに折り返し電話するのが安全です。
- ローカルの観光スポットと自動ルートを削除することは、その所有者を考慮に入れます。停止したスクリプトの残りのルートはゲーム スレッド上でキャンセルされます。それを置き換えたユーザーの新しいルートが保存されます。すでに送信されたモーション パッケージはキャンセルされません。
- キャンセルしても、すでにサーバーに送信されたアクションはロールバックされません。キャンセルをサポートしていないサードパーティのネイティブ プラグイン コードは、ストリームとともに安全に破棄できません。コマンド実行後の新しい明示的な開始は許可されます。チェックボックスが有効になっている場合、クリーンアップが完了するまで試行はキューに入れられるのではなくスキップされるという意味で、スペースが空くまで待機します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。動作中のスクリプト内のすべてのスクリプトのチェックを停止します - 直接スクリプト

**引数と実行の流れ：**

- TerminateAll にはパラメータがありません。条件 UO.Dead() は、次の反復の前にキャラクターの死亡をチェックします。
- 条件が満たされると、現在のメイン実行と残りの実行 C# の両方がキャンセルされます。 Print メッセージは停止の前に配置されます。これは、このプロシージャのコードが停止の後に停止するためです。
- この例では、WaitAsync(250) ​​はチェック間の一時停止 250 ミリ秒を指定します。 stop コマンドは、通常のスクリプトの一時停止の長さを変更しません。

```csharp
for (int cycle = (int)(1); cycle <= 10; cycle += (int)(1))
{
    if (Truth(UO.Dead()))
    {
        UO.Print("Character is dead: stopping all C# scripts");
        UO.TerminateAll();
    }
    await Delay(250);
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。すべてのスクリプト機能と互換性のあるフォーム

**引数と実行の流れ：**

- この代替表記では、UO.Terminate を 1 つのパラメーター subrutineName="all" とともに使用します。これは UO.TerminateAll() に相当します。
- 文字列 all は特別な値であり、宣言する必要があるプロシージャの名前ではありません。 EmergencyStopもキャンセルされます。
- 緊急ゲーム キーの場合は、最初の例の 1 行コマンドを使用します。別のプロシージャ EmergencyStop 自体は、並列実行の禁止の対象となります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print("Stopping all C# scripts");
    UO.Terminate("all");
    return null;
}
```

### 3。必要なオブジェクトが使用できなくなった場合は、一般的な操作を停止します - スクリプト クラス

**引数と実行の流れ：**

- GetSerial は、serial に必要なオブジェクト、ここでは独自のバックパックを格納します。 Exists=0 は、このオブジェクトが現在クライアントにとって不明であることを意味します。
- TerminateAll は、選択した条件に違反した場合にのみ、引数なしで呼び出されます。このポリシーは、特定のバックパックでの作業だけでなく、すべての手順を停止します。
- まず、停止理由が表示されます。キャンセル要求が行われると、現在の手順も終了します。次の行動は期待できません。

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
        var bag = UO.GetSerial("backpack");
        if (Truth(UO.Exists(bag) == 0))
        {
            UO.Print("Required backpack is unavailable: stopping all scripts");
            UO.TerminateAll();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4。接続が失われた後にすべての作業を停止 - 直接スクリプト

**引数と実行の流れ：**

- 接続がない場合はすべての起動が停止します。このコマンドはキャンセルされたスクリプトの数を返さず、現在の実行もキャンセルします。

```csharp
if (UO.Connected() == 0)
{
    UO.Print("Disconnected: requesting cancellation of every active script");
    UO.TerminateAll();
}
```
