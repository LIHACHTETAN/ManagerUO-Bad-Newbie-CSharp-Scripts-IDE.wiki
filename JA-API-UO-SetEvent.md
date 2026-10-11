[Українська](API-UO-SetEvent) · [Русский](RU-API-UO-SetEvent) · [English](EN-API-UO-SetEvent) · [Deutsch](DE-API-UO-SetEvent) · [Français](FR-API-UO-SetEvent) · [Italiano](IT-API-UO-SetEvent) · [Español](ES-API-UO-SetEvent) · [繁體中文](ZH-TW-API-UO-SetEvent) · [日本語](JA-API-UO-SetEvent) · [한국어](KO-API-UO-SetEvent)

# UO.SetEvent

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.SetEvent(object? arg0, object? arg1);
void UO.SetEvent(object? arg0, object? arg1, object? arg2);
void UO.SetEvent(object? arg0, object? arg1, object? arg2, object? arg3);
```

キャラクターの状態の変化の監視を有効または無効にし、1 回限りの反応または繰り返しの反応を選択できるようにします。たとえば、死亡後に残りのターゲットを一度キャンセルしたり、スタミナ低下に関する警告を受け取ることができます。ハンドラーは条件とは別に指定されます。メイン スクリプトは UO.Wait を実行し続ける必要があります。

## 引数

- `name` — 5 つの名前のいずれかを含む文字列: ChangeHitPoints、ChangeMana、ChangeStamina、Death、SeeNewPlayer。大文字と小文字は重要ではありません。接頭辞 ev を使用できます (例: evChangeMana)。端の周りの空白が削除されます。イベントの数値カタログはありません。任意の名前では新しいイベントは作成されません。
- `nameValue` — 名前と同じイベント名。これは、4 つの引数形式の最初のパラメータの名前であり、オプションの値ではありません。
- `stateValue` - true/1 は監視をオンにし、false/0 は購読を解除します。ブール値を引用符なしで渡します。数値変換では、ゼロ以外の整数には観測値が含まれます。無効にしても、すでに実行中のハンドラーを待機したり停止したりすることはありません。
- `repeatOrHandler` — 3 番目の引数には 2 つの目的があります。 「OnManaChanged」などの数値以外の空でない文字列は、自動繰り返しハンドラーを指定します。番号/bool セットは繰り返しのみ: false/0 — 1 回の操作、true/1 — 繰り返し。このフォームではハンドラーは割り当てられません。文字列「1」も数値であり、プロシージャ名ではありません。 1 回限りのハンドラーの場合は、4 つの引数を使用します。
- `repeatValue` - 4 つの引数を持つ形式: false/0 - 最初に検出された遷移後にサブスクリプションを削除します。 true/1 - 次の変更のために残しておきます。ワンタイムサブスクリプションは、ハンドラーが見つからない場合、またはマネージャーがハンドラーの起動を拒否した場合にもキャンセルされます。イベントの検出と手順の正常な完了を混同しないでください。

## 戻り値

void - 値なし。 var result = を指定せず、true/1 との比較を行わずに、別の回線で呼び出します。登録を完了しても、ハンドラーが見つかったこと、開始されたこと、またはサーバーがアクションを実行したことは確認されません。イベントでプロシージャ名が見つからない場合、呼び出しは行われません。

## 動作

- 2 つの引数: false はイベントを無効にします。 true では、ハンドラーなしで繰り返し観察を行います。名前が一致するプロシージャは自動的に置き換えられません。このフォームは所見を返さず、HP/Mana/Dead テストに代わるものではありません。
- 4 つの引数は、イベント名、イネーブル、リピート、およびハンドラーを明示的に指定します。どちらのブール値パラメータも引用符なしで記述されます。 false/0 = ワンショット: サブスクリプションは、ハンドラーの終了後ではなく、最初の遷移が検出された後にサブスクライブ解除されます。
- 1 つのイベントを再登録すると、以前の設定が置き換えられ、現在の状態が新しい参照ポイントとして記憶されます。 1 つのスクリプト内の 1 つの正規化された名前へのサブスクリプション SetEvent および SetEventProc は 1 つのレコードを使用し、蓄積されません。
- ChangeHitPoints は、現在の HP self を前のスナップショットと比較します。健康を失ったときと回復したときの両方でトリガーされます。 ChangeMana と ChangeStamina は両方向で同様に反応します。それはダメージ、マナ消費、疲労だけではありません。
- 死は、生きている状態から死亡した状態に移行するときにトリガーされます。すでに死亡したキャラクターを登録しても、ハンドラーはすぐには呼び出されません。復活後に再び死ぬと、再びトリガーされる可能性があります。
- SeeNewPlayer は、0 と self を除く、ダウンロードされたモバイルのセットを比較します。この名前は、実際のプレイヤーをテストすることを意味するものではありません。これには、NPC とクリーチャーが含まれます。チェックごとに 1 つ以上の新しい serial により、起動が 1 回試行されます。ロードされたセットから出発したmobileが戻ってきたことも、新たな登場と考えることができます。 ID はハンドラーに渡されません。必要なオブジェクトは個別に見つける必要があります。
- UO.Wait と WaitAsync は、待機を最大 25 ミリ秒の間隔に分割し、それぞれの後にイベントをチェックします。 UO.Wait(0) もチェックを実行します。これは、すべてのネットワーク パケットをインターセプトするのではなく、利用可能な状態をポーリングします。チェック間の高速な変更や戻りが見逃される可能性があります。 UO.Wait のない計算サイクル中、またはメイン スクリプトの完了後は、継続的な監視は行われません。
- ハンドラー名は、RegisterRoutine を介して C# デリゲートに事前に関連付けられています。コールバックはこのセッションで非同期に実行されます。 1 つのタスクがそれ自体に重なることはありません。メインスクリプトの終了後、彼女のさらなる行動は禁止されます。
- サブスクリプションとは、実行中のスクリプトのインスタンスを指します。これを作成した Main で削除します。別個に起動されたハンドラー内の同じ名前のコマンドは、それ自体のサブスクリプションを変更します。登録を解除しても、すでに実行中のハンドラーは停止されません。通常終了または処理可能なエラーの場合は、try/`finally` を使用します。強制停止は、このスクリプトのそれ以降のポーリングも停止します。
- 不明な空ではないイベント名は、登録時にシステム メッセージとともに拒否されます。空の名前は何もしません。ハンドラーの存在は、トリガーされた場合にのみチェックされます。 SubExists で名前の誤りを事前に検出し、IDE でスクリプトをチェックすることをお勧めします。

C# では、ハンドラーを明示的に登録する必要があります: RegisterRoutine("Handler", Handler)。 HP への変更、マナ、スタミナはネイティブ イベント キューを通じて提供されます。死とSeeNewPlayerはローカルワールドのスナップショットと照合されます。引数付きの直接サブスクリプションは、SubscribeEvent("UO.JournalEntry", handler) および同様のネイティブ名を介して利用できます。この実行が完了またはキャンセルされると、すべてのサブスクリプションが解放されます。

## アップロードされたC#-ファイル

ローカルのデリゲートに加えて、現在のマネージャーは、Child.csx::Main のようなキーを持つ明示的に読み込まれた C# エントリをサポートしています。 SubExists と FunRunning はそのようなキーを受け入れます。 CallSub は Args なしでファイルを実行し、Exec("exec Child.csx::Main 'north Gate' 42") は Args を渡します。スペースを含むキーは、Exec 内で引用符で囲まれます。一意の短い名前は許容されますが、あいまいな名前ではランダムなファイルが選択されません。ローカル登録が優先されます。ファイルの起動は、現在のワールド/マネージャー内で独自のコンテキストと有効期間を取得します。ローカル デリゲートは、それらを登録した実行に属します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。未完了のターゲットを死亡後に一度キャンセル - 直接スクリプト

**引数と実行の流れ：**

- 観察は 8 秒間続きます。すでに死亡しているキャラクターが死亡しても、ハンドラーはすぐには呼び出されません。この例では、復活後の 2 番目の死亡イベントは処理されなくなりました。
- ハンドラーは実行時にターゲットのアクティブ カーソルをチェックし、その後でのみ CancelTarget を呼び出します。この例では、アクティブなカーソルのない準備済みキューはキャンセルされません。このスクリプトはキャラクターを復活させたり、すべてのスクリプトを停止したり、メインを終了したりしません。ターゲットをアクティブなままにしておく場合は、この例を実行しないでください。

```csharp
var registrationOnFirstDeath = RegisterRoutine("OnFirstDeath", OnFirstDeath);
UO.SetEvent("Death", true, false, "OnFirstDeath");
try
{
    UO.Wait(8000);
}
finally
{
    UO.SetEvent("Death", false);
}

void OnFirstDeath()
{
    if (Truth(UO.Targeting()))
    {
        UO.CancelTarget();
        UO.Print("Death detected: active targeting cancelled");
    }
    else
    {
        UO.Print("Death detected: no active target");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。スタミナ繰り返し警告: 短い形式 - スクリプト関数

**引数と実行の流れ：**

- 24 × 250 ミリ秒 – 6 秒。 10 はハンドラー内のしきい値であり、追加の引数 SetEvent ではありません。耐久性の増加もハンドラーによって引き起こされますが、10 の値ではメッセージは表示されません。
- true、「OnFatigue」はtrue、trueとは異なり、後者のオプションは手順なしの繰り返しを指定します。このスクリプトは耐久性を向上させたり、サーバーの速度を変更したりすることはありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registrationOnFatigue = RegisterRoutine("OnFatigue", OnFatigue);
    UO.SetEvent("evChangeStamina", true, "OnFatigue");
    try
    {
        for (int tick = (int)(1); tick <= 24; tick += (int)(1))
        {
            UO.Wait(250);
        }
    }
    finally
    {
        UO.SetEvent("ChangeStamina", false);
    }

    return null;
}

void OnFatigue()
{
    var staminaNow = UO.Stamina();
    if (Truth(staminaNow < 10))
    {
        UO.Print("Stamina is " + Convert.ToString(staminaNow) + ": consider resting");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。サブスクリプションを蓄積せずに mana ハンドラーを切り替える - スクリプト クラス

**引数と実行の流れ：**

- 最初の 2 秒間は、変化が検出されるたびに OnManaLog がトリガーされます。次の 3 秒間、OnLowMana が使用されます。 2 番目のハンドラーを登録しても、それ自体はトリガーされません。
- 置き換えによって、すでに実行されている古いプロシージャが中断されることはありません。これらの短いハンドラーは Main ローカル変数を使用しません。手順の強制を禁止する場合、管理者は起動を拒否できます。このモードの場合は、Main で直接 Mana を確認してください。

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
        var registrationOnManaLog = RegisterRoutine("OnManaLog", OnManaLog);
        var registrationOnLowMana = RegisterRoutine("OnLowMana", OnLowMana);
        UO.SetEvent("ChangeMana", true, true, "OnManaLog");
        try
        {
            UO.Wait(2000);
            UO.SetEvent("ChangeMana", true, true, "OnLowMana");
            UO.Wait(3000);
        }
        finally
        {
            UO.SetEvent("ChangeMana", false);
        }

        return null;
    }

    void OnManaLog()
    {
        UO.Print("Mana now: " + Convert.ToString(UO.Mana()));
    }

    void OnLowMana()
    {
        if (Truth(UO.Mana() < 20))
        {
            UO.Print("Mana below 20: check the cost before casting");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```
