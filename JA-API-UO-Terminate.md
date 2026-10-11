[Українська](API-UO-Terminate) · [Русский](RU-API-UO-Terminate) · [English](EN-API-UO-Terminate) · [Deutsch](DE-API-UO-Terminate) · [Français](FR-API-UO-Terminate) · [Italiano](IT-API-UO-Terminate) · [Español](ES-API-UO-Terminate) · [繁體中文](ZH-TW-API-UO-Terminate) · [日本語](JA-API-UO-Terminate) · [한국어](KO-API-UO-Terminate)

# UO.Terminate

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.Terminate();
void UO.Terminate(object? arg0);
```

## 引数

- `subrutineName` - オプションの文字列: 実行中のプロシージャの名前 (例: Harvest)。または、ディレクトリからの正確なキー (例: Harvest.csx::Main)。大文字と小文字は重要ではありません。 「all」はすべて停止を意味し、UO.TerminateAll()と同等です。空の文字列は、引数がない場合と同様に、最後に実行されていたプロシージャを選択します。不明な空ではない名前は何も停止しません。

## 戻り値

void: コマンドは数値を返さず、ワーカー スレッドが終了するのを待ちません。彼女はすぐにキャンセルを要求します。実行は次のキャンセルチェックで停止します。一時停止、ブレークポイント、および組み込みの待機は中断されます。キャンセル前にすでにディスパッチされたサーバー アクションはロールバックされません。

## 動作

- UO.Terminate() は、名前、編集行、最終アクション時刻、表示順序ではなく、実行順序によってプロシージャを選択します。一時停止されたプロシージャも実行中とみなされます。
- この実行に属するローカル ターゲットはクリアされ、残りの自動ルートはキャンセルされます。モーション キャンセルはゲーム スレッドで実行されます。ルートがすでに別の実行またはユーザーによって置き換えられている場合、前の所有者はルートを停止しません。サーバーに送信されたステップはリコールされません。
- このコマンドは、1 つの同時起動の設定が有効になっている場合でも使用できます。キャンセルされたプロシージャは、そのワーカー スレッドがクリアされた後にのみスペースを解放します。これより前は、新しい起動はスキップされます。
- 名前で停止すると、対応する保留中の開始もキャンセルされます。完了した手順は変更されません。クライアントは、ステータスに適切な起動がないことを報告します。キャンセルをサポートしていないサードパーティのネイティブ プラグインへのスタック呼び出しは、スレッドを強制的に強制終了しても安全に中断できません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。名前による収集を停止し、他のプロシージャを残す - 直接スクリプト

**引数と実行の流れ：**

- 単一パラメータ subrutineName は、文字列 Harvest である値 procedureName を受け取ります。
- Harvest という名前で同時に実行されているすべてのプロシージャは、異なるファイルからのものを含め、キャンセルを受け取ります。 Heal などの別の名前のプロシージャは引き続き実行されます。
- Print は、すべてのスレッドの完了を確認するのではなく、キャンセル要求が送信されたことを示します。このユーティリティ メソッドは実行できる必要があります。並列プロシージャの禁止が有効な場合は、同じUO.Terminate("Harvest")をコマンドマクロ内で直接使用してください。

```csharp
var procedureName = "Harvest";
UO.Terminate(procedureName);
UO.Print("Cancellation requested for Harvest");
```

### 2。特定のファイルからメインのみを選択 - スクリプト関数

**引数と実行の流れ：**

- subrutineName パラメーターは、完全なキー Harvest.csx::Main: 自動ロードに関連するファイル名、2 つのコロン、およびプロシージャの名前を受け取ります。
- サンプルキーをプロシージャの正確なキーに置き換えます。同じ名前の 2 番目のアドバタイズメントの場合、ディレクトリにはサフィックス #2 が含まれる場合があります。
- このキーは、heal.csx::Main と一致しません。他のファイルは実行されたままです。キーが見つからない場合、ランダムな手順は選択されません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var procedureKey = "harvest.csx::Main";
    UO.Terminate(procedureKey);
    UO.Print("Cancellation requested: " + procedureKey);
    return null;
}
```

### 3。 Exec 経由の互換性のあるコンソール フォーム - スクリプト クラス

**引数と実行の流れ：**

- UO.Exec は 1 つの文字列コマンドパラメータを受け取ります。行内の terminate はコマンドであり、Harvest はプロシージャの名前を持つ唯一の引数です。
- UO.Terminate("Harvest")と同じ停止要求です。ゲームチャットでは、標準の接頭辞は「,terminate Harvest」です。
- ::; を付けずに、プロシージャ名の代わりにファイル名を追加しないでください。セパレータ。正確に選択するには、前の例のフォームを使用してください。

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
        var command = "terminate Harvest";
        UO.Exec(command);
        UO.Print("Stop command sent");
        return null;
    }
}
```

### 4。ヘルスが低い場合は最後の実行を停止 - 直接スクリプト

**引数と実行の流れ：**

- 引数のないフォームでは、一時停止されたスクリプトも含め、最後に実行中のスクリプトが選択されます。これは例としての政策であり、健康不良に対する強制的な対応ではありません。キャンセル要求の前にメッセージが表示されます。

```csharp
if (UO.GetHP() <= 30)
{
    UO.Print("Low health: requesting cancellation of the most recent run");
    UO.Terminate();
}
```
