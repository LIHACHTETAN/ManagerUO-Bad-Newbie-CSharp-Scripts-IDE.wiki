[Українська](API-UO-SetEventProc) · [Русский](RU-API-UO-SetEventProc) · [English](EN-API-UO-SetEventProc) · [Deutsch](DE-API-UO-SetEventProc) · [Français](FR-API-UO-SetEventProc) · [Italiano](IT-API-UO-SetEventProc) · [Español](ES-API-UO-SetEventProc) · [繁體中文](ZH-TW-API-UO-SetEventProc) · [日本語](JA-API-UO-SetEventProc) · [한국어](KO-API-UO-SetEventProc)

# UO.SetEventProc

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.SetEventProc(object? arg0, object? arg1);
```

観察された状態が変化したときにクライアントが実行する手順を指定します。たとえば、健康が失われたとき、マナが変化したとき、または新しい mobile が現れたときです。反応をメインサイクルから分離できます。登録自体は何も実行しません。メイン スクリプトはアクティブなままにしておく必要があります。 C# - コントロール ポイント、WaitAsync および UO.Wait はイベントを処理します。

## 引数

- `Eventname` — 5 つの名前のいずれかを含む文字列: ChangeHitPoints、ChangeMana、ChangeStamina、Death、SeeNewPlayer。大文字と小文字は重要ではありません。接頭辞 ev を使用できます (例: evChangeMana)。端の周りの空白が削除されます。イベントの数値カタログはありません。任意の名前では新しいイベントは作成されません。

## 戻り値

void - 値なし。 var result = を指定せず、true/1 との比較を行わずに、別の回線で呼び出します。登録を完了しても、ハンドラーが見つかったこと、開始されたこと、またはサーバーがアクションを実行したことは確認されません。イベントでプロシージャ名が見つからない場合、呼び出しは行われません。

## 動作

- 両方の引数が必要です。サブスクリプションは繰り返し行われます。新たに検出された変更により、新たな起動が試行されます。 1 つの実行中のスクリプトでは、1 つの正規化されたイベント名に 1 つのハンドラーが割り当てられます。再登録するとそれが置き換えられ、最初のスナップショットが更新されます。 SetEventProc(event, "") は同じスクリプトでサブスクライブを解除します。 1 回限りの反応の場合は、SetEvent(event, true, false, "Handler") を使用します。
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

### 1。 10 秒間の健全性の変化を監視 - 直接スクリプト

**引数と実行の流れ：**

- ChangeHitPoints は、HP のキャラクターを観察します。 OnHealthChanged - 同じロードされたファイル内の Main の下/上のメソッドの名前。 UO.Wait はイベントを処理します。 2 番目の引数を空にすると、繰り返しが無効になります。
- ハンドラーは警告のみを行い、自動的に治療を選択しません。 HP 60 → 50 → 70 を変更すると、2 つの反応が実行されます。これはヒットカウンターではありません。

```csharp
var registrationOnHealthChanged = RegisterRoutine("OnHealthChanged", OnHealthChanged);
UO.SetEventProc("ChangeHitPoints", "OnHealthChanged");
try
{
    for (int tick = (int)(1); tick <= 40; tick += (int)(1))
    {
        UO.Wait(250);
    }
}
finally
{
    UO.SetEventProc("ChangeHitPoints", "");
}

void OnHealthChanged()
{
    var hp = UO.HP();
    if (Truth(hp < 40))
    {
        UO.Print("Low health: " + Convert.ToString(hp) + ". Check healing or retreat.");
    }
    else
    {
        UO.Print("Health changed: " + Convert.ToString(hp));
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。準備中のマナとスタミナの監視はスクリプト機能です

**引数と実行の流れ：**

- evChangeMana と ChangeMana は 1 つのイベントです。同じ名前の下に 2 つのハンドラーではなく、2 つの独立したサブスクリプションと 2 つの異なるハンドラーがあります。しきい値20と10は変更できます。
- 待機は 5 秒続きます。リソースの回復も検出されますが、値がすでにしきい値を超えている場合には警告は発行されません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registrationOnManaChanged = RegisterRoutine("OnManaChanged", OnManaChanged);
    var registrationOnStaminaChanged = RegisterRoutine("OnStaminaChanged", OnStaminaChanged);
    UO.SetEventProc("evChangeMana", "OnManaChanged");
    UO.SetEventProc("ChangeStamina", "OnStaminaChanged");
    try
    {
        for (int tick = (int)(1); tick <= 20; tick += (int)(1))
        {
            UO.Wait(250);
        }
    }
    finally
    {
        UO.SetEventProc("ChangeMana", "");
        UO.SetEventProc("ChangeStamina", "");
    }

    return null;
}

void OnManaChanged()
{
    if (Truth(UO.Mana() < 20))
    {
        UO.Print("Mana below 20: postpone expensive spells");
    }
}

void OnStaminaChanged()
{
    if (Truth(UO.Stamina() < 10))
    {
        UO.Print("Stamina below 10: consider a movement break");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。新しいモバイルに気づき、監視を無効にする - スクリプト クラス

**引数と実行の流れ：**

- SeeNewPlayer は、NPC を含む、ロードされたモバイルのセットでの serial の発生を検出します。一度に5体のクリーチャーをロードしても、5回の召喚が保証されるわけではありません。
- GetMobiles() - イベントからの ID ではなく、実際のセットの個別の読み取り。敵を選択するには、明示的な条件が必要です。この例は意図的に誰かを攻撃しているわけではありません。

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
        var registrationOnMobileAppeared = RegisterRoutine("OnMobileAppeared", OnMobileAppeared);
        UO.SetEventProc("SeeNewPlayer", "OnMobileAppeared");
        try
        {
            UO.Wait(5000);
        }
        finally
        {
            UO.SetEventProc("SeeNewPlayer", "");
        }

        UO.Wait(1000);
        return null;
    }

    void OnMobileAppeared()
    {
        var mobiles = UO.GetMobiles();
        UO.Print("Loaded mobiles now: " + Convert.ToString(ArrayLength(mobiles)));
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```
