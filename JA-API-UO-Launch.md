[Українська](API-UO-Launch) · [Русский](RU-API-UO-Launch) · [English](EN-API-UO-Launch) · [Deutsch](DE-API-UO-Launch) · [Français](FR-API-UO-Launch) · [Italiano](IT-API-UO-Launch) · [Español](ES-API-UO-Launch) · [繁體中文](ZH-TW-API-UO-Launch) · [日本語](JA-API-UO-Launch) · [한국어](KO-API-UO-Launch)

# UO.Launch

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.Launch(object? arg0);
int UO.Launch(object? arg0, object? arg1);
int UO.Launch(object? arg0, object? arg1, object? arg2);
int UO.Launch(object? arg0, object? arg1, object? arg2, object? arg3);
```

## 引数

- `file` — プログラムまたはドキュメントの必須のパス/名前。テキストに変換されると、外側のスペースが削除されます。値が空の場合は、0 とエラー メッセージが表示されます。正確なプログラムを選択するには、フルパスを使用します。ファイル自体に外側の引用符を追加する必要はありません。
- `workingDirectory` — プロセスのオプションの作業フォルダー。省略または空行がある場合は、現在のスクリプトのフォルダーが使用されます。ランタイムにそのようなフォルダーがない場合、ブリッジはクライアントの現在の作業フォルダーを使用します。これは必ずしもゲーム フォルダーや EXE クライアント フォルダーであるとは限りません。
- `hidden` — オプションのブール値、デフォルトは false。 true は、OS シェルから開くことを無効にし、コンソール ウィンドウなしで起動するように要求します。実行可能ファイルが必要です。 false ではドキュメントの関連付けが可能です。 GUI プログラム自体は引き続きウィンドウを表示できます。

## 戻り値

int: 1 (true) Process.Start がプロセス オブジェクトを返した場合。それ以外の場合は、0 (false)。 C# では、結果 == 1 または結果 != 0 を確認します。 int を true と直接比較することはできません。これはPID、終了コード、または作業完了の確認ではありません。例外が発生した場合はエラーが出力され、0が返されます。すでに実行中のプログラムを通じてドキュメントを開くと、OS が新しいプロセスを返さないことがあります。この場合、0 はドキュメントが開かれていないことを証明しません。

## 動作

- 指定された順序で 1 ～ 4 つの引数のオーバーロードのみが許可されます。 hidden を指定し、デフォルトの作業フォルダーをそのまま使用するには、3 番目の引数として空の文字列を渡します。 file/parameters/workingDirectory をテキストに変換する場合、ファイルの存在は事前にチェックされません。
- デフォルトのフォルダーは、現在実行中のスクリプトによって決まります。 hidden=true を指定すると、相対プログラム パスが最初に workingDirectory と照合されます。部分的な OS 名の検索と関連付けはシステム固有です。フルパスを使用すると曖昧さがなくなります。作業フォルダーまたはプログラムが使用できない場合、起動に失敗する可能性があります。
- 外部プロセスは独立して実行されます。 Launch は完了を待たず、stdout/stderr を読み取らず、スクリプトが停止しても終了しません。 hidden の true は起動メソッドのリクエストであり、ウィンドウが非表示になることを保証するものではありません。 Process オブジェクトはリクエスト後に解放されます。実行中のプログラム自体は引き続き実行されます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。既製のマイニング レポートを開く - 直接スクリプト

**引数と実行の流れ：**

- 既存の loot-report.txt をスクリプトの隣に配置します。 OS は、.txt に割り当てられたアプリケーションでそれを開きます。 Main は、レポートの内容やレポートが読み取られたことの確認ではなく、Launch リクエストの結果を返します。

```csharp
var started = UO.Launch("loot-report.txt");
return started;
```

### 2。スペースを含むパスをエディターに渡す - スクリプト関数

**引数と実行の流れ：**

- フォルダーとレポートは存在する必要があります。それらを自分のものに置き換えてください。 Chr(34) ​​は、引数内のレポートの完全なパスを二重引用符で囲みます。 notepad.exe はシステムにアクセスできる必要があります。 false は通常のエディタ ウィンドウを有効にします。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var report = "C:\\UO Scripts\\loot report.txt";
    var arguments = Chr(34) + report + Chr(34);
    return UO.Launch("notepad.exe", arguments, "C:\\UO Scripts", false);
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

### 3。コンソール ウィンドウを使用せずにローカル ログのリストを作成する - スクリプト クラス

**引数と実行の流れ：**

- Windows の例では、組み込みの cmd.exe が実行されます。スクリプト フォルダーに、*.log のリストを含む log-files.txt が作成または上書きされます。 3 番目の引数を空にするとスクリプト フォルダーが保存され、true はコンソールを非表示にします。 Main からの true は起動のみを意味します。ファイルはまだ準備ができていない可能性があり、*.log やユーティリティ エラーがない場合でも、すでに取得されている結果 Launch は変更されません。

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
        var started = UO.Launch("cmd.exe", "/d /c dir /b *.log > log-files.txt", "", true);
        if (Truth(started == 0))
        {
            return false;
        }

        return true;
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
