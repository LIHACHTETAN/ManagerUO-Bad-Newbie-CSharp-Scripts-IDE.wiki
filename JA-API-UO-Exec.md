[Українська](API-UO-Exec) · [Русский](RU-API-UO-Exec) · [English](EN-API-UO-Exec) · [Deutsch](DE-API-UO-Exec) · [Français](FR-API-UO-Exec) · [Italiano](IT-API-UO-Exec) · [Español](ES-API-UO-Exec) · [繁體中文](ZH-TW-API-UO-Exec) · [日本語](JA-API-UO-Exec) · [한국어](KO-API-UO-Exec)

# UO.Exec

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.Exec(object? arg0);
```

テキスト ゲーム コマンドを実行するか、登録された C# デリゲートまたはロードされた C# ファイルを実行します。

## 引数

- `arg0` - コマンド文字列: たとえば、「useskill Hiding」、「exec Worker 42」、または「exec Child.csx::Main 'north Gate' 42」。文字列内の 2+3 のような式 C# は、自動的には評価されません。

## 戻り値

void: 結果なし。制御を返すことは、サーバーによるゲームの起動やアクションの確認が終了することを意味するものではありません。

## 動作

- ローカル レジストリ RegisterRoutine が最初にチェックされます。 「Name args」、「exec Name args」、および「_exec Name args」がサポートされています。デリゲートは string[] を受け取ります。引数 42 は文字列 "42" のままで、'00123' は先頭のゼロを保持します。一重引用符または二重引用符は、引数とスペースを連結します。 '' は空の文字列を指定します。引用符が閉じられていないとエラーが発生します。このルートでは、バックスラッシュは文字通りそのまま維持されます。事前に作成されたコマンド テキスト内で C# エスケープ構文を使用しないでください。
- ローカル デリゲートは非同期で実行されます。完了するまで待つには、FunRunning と WaitAsync を使用します。アクティブな名前を再起動してもコピーは作成されず、一時停止は解除されません。ヘルパー エラーはチェックポイントでメイン スクリプトに渡されます。
- 明示的にロードされたファイルエントリは、独自の Args と有効期間を持つ現在のマネージャーによって開始されます。起動リクエストを受け入れただけでは、ファイルの作業が完了したことにはなりません。
- 通常のゲーム コマンドはネイティブ ディスパッチャーに渡されます。対応する UO コマンドのパラメーター コントラクトはそこに保存されます。 Print/Msg/Say/ConsolePrint/TextPrint 行の残りの部分をテキストに結合します。正確な C# 型と式については、UO.UseSkill("Hiding") のような直接呼び出しを使用します。不明なコマンド、無効な引数、または引用符により、try/catch によって例外がキャッチされる可能性があります。
- コンソールのエイリアス:sayu → Say、closeuo → CloseHandle、CountOnGround → CountGround、clearignorelist → IgnoreReset、canceltarget → CancelTarget、cancelmove → MoveOff。

## アップロードされたC#-ファイル

ローカルのデリゲートに加えて、現在のマネージャーは、Child.csx::Main のようなキーを持つ明示的に読み込まれた C# エントリをサポートしています。 SubExists と FunRunning はそのようなキーを受け入れます。 CallSub は Args なしでファイルを実行し、Exec("exec Child.csx::Main 'north Gate' 42") は Args を渡します。スペースを含むキーは、Exec 内で引用符で囲まれます。一意の短い名前は許容されますが、あいまいな名前ではランダムなファイルが選択されません。ローカル登録が優先されます。ファイルの起動は、現在のワールド/マネージャー内で独自のコンテキストと有効期間を取得します。ローカル デリゲートは、それらを登録した実行に属します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。選択したスキルを使用する - 直接スクリプト

**引数と実行の流れ：**

- UseSkill に対する唯一の引数は非表示です。ワールドに入ると、クライアントはスキルを使用するリクエストを送信します。非表示が成功するかどうかはサーバーによって決まります。直接呼び出しでも同様の操作: UO.UseSkill("Hiding")。

```csharp
UO.Exec("useskill Hiding");
```

### 2。文字列ラベルをローカル プロシージャに渡す - スクリプト関数

**引数と実行の流れ：**

- SelectSavedRoute は以下で定義され、選択されたルートの名前を記録します。 00123 を囲む引用符では、先行ゼロが保持されます。 Exec は、登録されたデリゲートを非同期的に実行します。 FunRunning と WaitAsync を含むループは、終了するまで明示的に待機し、スクリプトは文字列 00123 を返します。これはトレーニング名の保存であり、移動コマンドではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registration = RegisterRoutine("SelectSavedRoute", (Action<string[]>)(arguments =>
    {
        if (arguments.Length == 1)
            SelectSavedRoute(arguments[0]);
    }));
    UO.Exec("SelectSavedRoute '00123'");
    while (UO.FunRunning("SelectSavedRoute") != 0)
        await WaitAsync(25);
    return UO.GetGlobal("manual", "savedRoute");
    return null;
}

void SelectSavedRoute(dynamic name)
{
    UO.SetGlobal("manual", "savedRoute", name);
}
```

### 3。別個のオブザーバーの実行 - スクリプト クラス

**引数と実行の流れ：**

- この C# スクリプトを実行します。 RegisterRoutine は、名前 WeightWatch を現在の実行で宣言された関数に関連付けます。 exec WeightWatch は 1000 ミリ秒の間隔で 3 つの重量測定を開始し、完了を待ちません。メイン スクリプトは、ローカル アシスタントの実行中もアクティブなままです。アシスタントには個別のマネージャー インデックスがありません。タスクがすでに一時停止されている場合、Exec はタスクを再開しません。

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
        var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
        UO.Exec("exec WeightWatch");
        while (UO.FunRunning("WeightWatch") != 0)
            await WaitAsync(25);
        return null;
    }

    void WeightWatch()
    {
        dynamic sample = 0;
        for (sample = (int)(1); sample <= 3; sample += (int)(1))
        {
            if (Truth(UO.Connected()))
            {
                UO.Print("Weight: " + Convert.ToString(UO.Weight()));
            }

            UO.Wait(1000);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```

### 4。スペースを含むフォルダーからスクリプトをロード - 直接スクリプト

**引数と実行の流れ：**

- Main プロシージャを使用して、パスを既存の C# ファイルに置き換えます。 startscript はファイルをロードし、Main に実行を依頼します。引用符はテキスト コマンドに属します。パスのバックスラッシュは保持されます。 Exec は確認応答を返さないため、起動エラーについては IDE を参照してください。

```csharp
UO.Exec("startscript 'C:\\UO Scripts\\Gather.csx'");
```
