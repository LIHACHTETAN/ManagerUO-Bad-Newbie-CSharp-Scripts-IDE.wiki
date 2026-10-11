[Українська](UO-Topic-character-Part-3) · [Русский](RU-UO-Topic-character-Part-3) · [English](EN-UO-Topic-character-Part-3) · [Deutsch](DE-UO-Topic-character-Part-3) · [Français](FR-UO-Topic-character-Part-3) · [Italiano](IT-UO-Topic-character-Part-3) · [Español](ES-UO-Topic-character-Part-3) · [繁體中文](ZH-TW-UO-Topic-character-Part-3) · [日本語](JA-UO-Topic-character-Part-3) · [한국어](KO-UO-Topic-character-Part-3)

# キャラクター — 3

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## リファレンスの各部

[1](JA-UO-Topic-character) · [2](JA-UO-Topic-character-Part-2) · [3](JA-UO-Topic-character-Part-3) · [4](JA-UO-Topic-character-Part-4)

## コマンドの完全なリファレンス

---

<a name="uo-isfrozen"></a>
## UO.IsFrozen

[Українська](UO-Topic-character-Part-3#uo-isfrozen) · [Русский](RU-UO-Topic-character-Part-3#uo-isfrozen) · [English](EN-UO-Topic-character-Part-3#uo-isfrozen) · [Deutsch](DE-UO-Topic-character-Part-3#uo-isfrozen) · [Français](FR-UO-Topic-character-Part-3#uo-isfrozen) · [Italiano](IT-UO-Topic-character-Part-3#uo-isfrozen) · [Español](ES-UO-Topic-character-Part-3#uo-isfrozen) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-isfrozen) · [日本語](JA-UO-Topic-character-Part-3#uo-isfrozen) · [한국어](KO-UO-Topic-character-Part-3#uo-isfrozen)

<a name="uo-isfrozen-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.IsFrozen();
int UO.IsFrozen(object? arg0);
```

クライアントが認識しているキャラクターの麻痺フラグを確認します。

<a name="uo-isfrozen-引数"></a>
### 引数

- `value` - オプションの serial/ID mobile: 数値、16 進文字列、self、lasttarget、またはその他の標準オブジェクト名または AddObject 名。これはgraphic/typeではありません。引数なしでは、self が使用されます。不明な名前は 0 で解決されています。ターゲットが開かない。

<a name="uo-isfrozen-戻り値"></a>
### 戻り値

数値フラグ int: 1 (条件が満たされた) - ロードされた mobile にはフラグ IsParalyzed があります。 0 (条件が満たされていない) - フラグなし、mobile 不明、削除済み、またはオブジェクトがアイテムです。これは麻痺の時間ではなく、0 の結果として動ける能力を保証するものではありません。

<a name="uo-isfrozen-動作"></a>
### 動作

- Paralyzed を使用して麻痺フラグを確認します。バリアント Is/Get、GetParalisa、Frozen、および GetLocked は同じフラグを読み取ります。
- このコマンドはローカル データのみを読み取ります。麻痺を適用または解除したり、麻痺が終了するのを待ったり、サーバーに更新リクエストを送信したりすることはありません。
- このコマンドの結果はタイプ int です: if (value != 0) または if (value == 0) を使用します。 true/false および C# の if (値) との直接比較は許可されません。値は数量や ID ではなく、フラグの意味を保持します。

<a name="uo-isfrozen-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-isfrozen-1-true---直接スクリプトで自分自身をテストしてください"></a>
#### 1。 true - 直接スクリプトで自分自身をテストしてください

**引数と実行の流れ：**

- 空の括弧は self を選択します。状態にはフラグの 1 つのスナップショットが保存されます。 true — 数値定数 1。
- false という結果は、壁、スタミナ不足、またはその他の停止理由を排除するものではありません。

```csharp
var state = UO.IsFrozen();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isfrozen-2選択されたチェックmobile---スクリプト関数"></a>
#### 2。選択されたチェックmobile - スクリプト関数

**引数と実行の流れ：**

- target には、最後のターゲットの 16 進文字列 serial が格納されます。 IsNpc は、プレーヤーを含むロードされた mobile であることを確認します。
- 引数を指定したコマンドはターゲットを読み取ります。彼女は新しいキャラクターを選択したり、lasttarget を変更したりしません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsFrozen(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isfrozen-3麻痺が解除されるまでの待ち時間を制限---シナリオクラス"></a>
#### 3。麻痺が解除されるまでの待ち時間を制限 - シナリオクラス

**引数と実行の流れ：**

- 10 の一時停止時間は 100 ミリ秒以内です。引数のない各呼び出しは、self を再度読み取ります。
- ループの後、self の存在が個別にチェックされます。これはコマンドの実行に加えて約 1 秒間の観察であり、麻痺の解除を保証するものではありません。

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
        var attempts = 0;
        while (Truth(Truth(UO.IsFrozen()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.IsFrozen()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-ishidden"></a>
## UO.IsHidden

[Українська](UO-Topic-character-Part-3#uo-ishidden) · [Русский](RU-UO-Topic-character-Part-3#uo-ishidden) · [English](EN-UO-Topic-character-Part-3#uo-ishidden) · [Deutsch](DE-UO-Topic-character-Part-3#uo-ishidden) · [Français](FR-UO-Topic-character-Part-3#uo-ishidden) · [Italiano](IT-UO-Topic-character-Part-3#uo-ishidden) · [Español](ES-UO-Topic-character-Part-3#uo-ishidden) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-ishidden) · [日本語](JA-UO-Topic-character-Part-3#uo-ishidden) · [한국어](KO-UO-Topic-character-Part-3#uo-ishidden)

<a name="uo-ishidden-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.IsHidden();
dynamic UO.IsHidden(object? arg0);
```

キャラクターのステルス性をテストします。

<a name="uo-ishidden-引数"></a>
### 引数

- `ObjID` — 次の形式のオプションのオブジェクト: 数値/16 進文字列による serial、self、lasttarget、または登録名 AddObject。これはtypeではありません。引数なしでselfをお読みください。フォームによっては不明なテキストがあると変換エラーが発生します。電話をかける前に名前を確認してください。

<a name="uo-ishidden-戻り値"></a>
### 戻り値

数値フラグ int: 1 (条件が満たされた)、0 (条件が満たされていない)。これは数値フラグです: C# チェック結果 != 0 または結果 == 0。 int と true/false の直接比較、および if (結果) は許可されません。 1 - mobile には IsHidden があり、0 にはフラグがないか、mobile がありません。これはサーバーのフラグであり、壁の後ろの可視性ではありません。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

<a name="uo-ishidden-動作"></a>
### 動作

- ローカル モデルを読み取ります。ターゲットを開いたり、ステータスを要求したり、フラグを変更したり、パケットを送信したりしません。破壊されたオブジェクトは、エントリが辞書から削除される前であっても、紛失したものとみなされます。
- 結果は別の読み物になります。 Exists と次の挑戦の間に世界は変わるかもしれません。複数のクエリはアトミック スナップショットを形成しません。

<a name="uo-ishidden-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-ishidden-1自分の状態を確認する---直接スクリプト"></a>
#### 1。自分の状態を確認する - 直接スクリプト

**引数と実行の流れ：**

- 空の括弧は self となります。 active は結果を 1 回保存します。 true と false は 2 つのブランチを定義します。 Print はメッセージの例のみを表示します。

```csharp
var active = UO.IsHidden();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ishidden-2選択されたオブジェクトと全機能-readstate---スクリプト機能"></a>
#### 2。選択されたオブジェクトと全機能 ReadState - スクリプト機能

**引数と実行の流れ：**

- lasttarget - 以前に選択したオブジェクト。 Exists は、その存在をチェックします。 obj は唯一のパラメータ ReadState です。この関数はコマンドの結果を変更せずに返します。その定義はコピーされたコードに含まれています。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.IsHidden(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ishidden-3-05-秒後の変化に注目してください---スクリプト-クラス"></a>
#### 3。 0.5 秒後の変化に注目してください - スクリプト クラス

**引数と実行の流れ：**

- 引数なしの 2 つの呼び出しは、self を読み取り、UO.Wait(500) は 500 ミリ秒を設定します。 2 つの画像を比較します。中間の遷移はスキップされる場合があります。終わりのない待ち時間はありません。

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
        var before = UO.IsHidden();
        await Delay(500);
        var after = UO.IsHidden();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-isparalysed"></a>
## UO.IsParalysed

[Українська](UO-Topic-character-Part-3#uo-isparalysed) · [Русский](RU-UO-Topic-character-Part-3#uo-isparalysed) · [English](EN-UO-Topic-character-Part-3#uo-isparalysed) · [Deutsch](DE-UO-Topic-character-Part-3#uo-isparalysed) · [Français](FR-UO-Topic-character-Part-3#uo-isparalysed) · [Italiano](IT-UO-Topic-character-Part-3#uo-isparalysed) · [Español](ES-UO-Topic-character-Part-3#uo-isparalysed) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-isparalysed) · [日本語](JA-UO-Topic-character-Part-3#uo-isparalysed) · [한국어](KO-UO-Topic-character-Part-3#uo-isparalysed)

<a name="uo-isparalysed-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.IsParalysed();
int UO.IsParalysed(object? arg0);
```

クライアントが認識しているキャラクターの麻痺フラグを確認します。

<a name="uo-isparalysed-引数"></a>
### 引数

- `value` - オプションの serial/ID mobile: 数値、16 進文字列、self、lasttarget、またはその他の標準オブジェクト名または AddObject 名。これはgraphic/typeではありません。引数なしでは、self が使用されます。不明な名前は 0 で解決されています。ターゲットが開かない。

<a name="uo-isparalysed-戻り値"></a>
### 戻り値

数値フラグ int: 1 (条件が満たされた) - ロードされた mobile にはフラグ IsParalyzed があります。 0 (条件が満たされていない) - フラグなし、mobile 不明、削除済み、またはオブジェクトがアイテムです。これは麻痺の時間ではなく、0 の結果として動ける能力を保証するものではありません。

<a name="uo-isparalysed-動作"></a>
### 動作

- Paralyzed を使用して麻痺フラグを確認します。バリアント Is/Get、GetParalisa、Frozen、および GetLocked は同じフラグを読み取ります。
- このコマンドはローカル データのみを読み取ります。麻痺を適用または解除したり、麻痺が終了するのを待ったり、サーバーに更新リクエストを送信したりすることはありません。
- このコマンドの結果はタイプ int です: if (value != 0) または if (value == 0) を使用します。 true/false および C# の if (値) との直接比較は許可されません。値は数量や ID ではなく、フラグの意味を保持します。

<a name="uo-isparalysed-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-isparalysed-1-true---直接スクリプトで自分自身をテストしてください"></a>
#### 1。 true - 直接スクリプトで自分自身をテストしてください

**引数と実行の流れ：**

- 空の括弧は self を選択します。状態にはフラグの 1 つのスナップショットが保存されます。 true — 数値定数 1。
- false という結果は、壁、スタミナ不足、またはその他の停止理由を排除するものではありません。

```csharp
var state = UO.IsParalysed();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isparalysed-2選択されたチェックmobile---スクリプト関数"></a>
#### 2。選択されたチェックmobile - スクリプト関数

**引数と実行の流れ：**

- target には、最後のターゲットの 16 進文字列 serial が格納されます。 IsNpc は、プレーヤーを含むロードされた mobile であることを確認します。
- 引数を指定したコマンドはターゲットを読み取ります。彼女は新しいキャラクターを選択したり、lasttarget を変更したりしません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsParalysed(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isparalysed-3麻痺が解除されるまでの待ち時間を制限---シナリオクラス"></a>
#### 3。麻痺が解除されるまでの待ち時間を制限 - シナリオクラス

**引数と実行の流れ：**

- 10 の一時停止時間は 100 ミリ秒以内です。引数のない各呼び出しは、self を再度読み取ります。
- ループの後、self の存在が個別にチェックされます。これはコマンドの実行に加えて約 1 秒間の観察であり、麻痺の解除を保証するものではありません。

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
        var attempts = 0;
        while (Truth(Truth(UO.IsParalysed()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.IsParalysed()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-isparalyzed"></a>
## UO.IsParalyzed

[Українська](UO-Topic-character-Part-3#uo-isparalyzed) · [Русский](RU-UO-Topic-character-Part-3#uo-isparalyzed) · [English](EN-UO-Topic-character-Part-3#uo-isparalyzed) · [Deutsch](DE-UO-Topic-character-Part-3#uo-isparalyzed) · [Français](FR-UO-Topic-character-Part-3#uo-isparalyzed) · [Italiano](IT-UO-Topic-character-Part-3#uo-isparalyzed) · [Español](ES-UO-Topic-character-Part-3#uo-isparalyzed) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-isparalyzed) · [日本語](JA-UO-Topic-character-Part-3#uo-isparalyzed) · [한국어](KO-UO-Topic-character-Part-3#uo-isparalyzed)

<a name="uo-isparalyzed-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.IsParalyzed();
int UO.IsParalyzed(object? arg0);
```

クライアントが認識しているキャラクターの麻痺フラグを確認します。

<a name="uo-isparalyzed-引数"></a>
### 引数

- `ObjID` - オプションの serial/ID mobile: 数値、16 進文字列、self、lasttarget、またはその他の標準オブジェクト名または AddObject 名。これはgraphic/typeではありません。引数なしでは、self が使用されます。不明な名前は 0 で解決されています。ターゲットが開かない。

<a name="uo-isparalyzed-戻り値"></a>
### 戻り値

数値フラグ int: 1 (条件が満たされた) - ロードされた mobile にはフラグ IsParalyzed があります。 0 (条件が満たされていない) - フラグなし、mobile 不明、削除済み、またはオブジェクトがアイテムです。これは麻痺の時間ではなく、0 の結果として動ける能力を保証するものではありません。

<a name="uo-isparalyzed-動作"></a>
### 動作

- Paralyzed を使用して麻痺フラグを確認します。バリアント Is/Get、GetParalisa、Frozen、および GetLocked は同じフラグを読み取ります。
- このコマンドはローカル データのみを読み取ります。麻痺を適用または解除したり、麻痺が終了するのを待ったり、サーバーに更新リクエストを送信したりすることはありません。
- このコマンドの結果はタイプ int です: if (value != 0) または if (value == 0) を使用します。 true/false および C# の if (値) との直接比較は許可されません。値は数量や ID ではなく、フラグの意味を保持します。

<a name="uo-isparalyzed-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-isparalyzed-1-true---直接スクリプトで自分自身をテストしてください"></a>
#### 1。 true - 直接スクリプトで自分自身をテストしてください

**引数と実行の流れ：**

- 空の括弧は self を選択します。状態にはフラグの 1 つのスナップショットが保存されます。 true — 数値定数 1。
- false という結果は、壁、スタミナ不足、またはその他の停止理由を排除するものではありません。

```csharp
var state = UO.IsParalyzed();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isparalyzed-2選択されたチェックmobile---スクリプト関数"></a>
#### 2。選択されたチェックmobile - スクリプト関数

**引数と実行の流れ：**

- target には、最後のターゲットの 16 進文字列 serial が格納されます。 IsNpc は、プレーヤーを含むロードされた mobile であることを確認します。
- 引数を指定したコマンドはターゲットを読み取ります。彼女は新しいキャラクターを選択したり、lasttarget を変更したりしません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsParalyzed(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isparalyzed-3麻痺が解除されるまでの待ち時間を制限---シナリオクラス"></a>
#### 3。麻痺が解除されるまでの待ち時間を制限 - シナリオクラス

**引数と実行の流れ：**

- 10 の一時停止時間は 100 ミリ秒以内です。引数のない各呼び出しは、self を再度読み取ります。
- ループの後、self の存在が個別にチェックされます。これはコマンドの実行に加えて約 1 秒間の観察であり、麻痺の解除を保証するものではありません。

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
        var attempts = 0;
        while (Truth(Truth(UO.IsParalyzed()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.IsParalyzed()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-ispoisoned"></a>
## UO.IsPoisoned

[Українська](UO-Topic-character-Part-3#uo-ispoisoned) · [Русский](RU-UO-Topic-character-Part-3#uo-ispoisoned) · [English](EN-UO-Topic-character-Part-3#uo-ispoisoned) · [Deutsch](DE-UO-Topic-character-Part-3#uo-ispoisoned) · [Français](FR-UO-Topic-character-Part-3#uo-ispoisoned) · [Italiano](IT-UO-Topic-character-Part-3#uo-ispoisoned) · [Español](ES-UO-Topic-character-Part-3#uo-ispoisoned) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-ispoisoned) · [日本語](JA-UO-Topic-character-Part-3#uo-ispoisoned) · [한국어](KO-UO-Topic-character-Part-3#uo-ispoisoned)

<a name="uo-ispoisoned-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.IsPoisoned();
dynamic UO.IsPoisoned(object? arg0);
```

キャラクターの毒状態をチェックします。

<a name="uo-ispoisoned-引数"></a>
### 引数

- `ObjID` — 次の形式のオプションのオブジェクト: 数値/16 進文字列による serial、self、lasttarget、または登録名 AddObject。これはtypeではありません。引数なしでselfをお読みください。フォームによっては不明なテキストがあると変換エラーが発生します。電話をかける前に名前を確認してください。

<a name="uo-ispoisoned-戻り値"></a>
### 戻り値

数値フラグ int: 1 (条件が満たされた)、0 (条件が満たされていない)。これは数値フラグです: C# チェック結果 != 0 または結果 == 0。 int と true/false の直接比較、および if (結果) は許可されません。 1 - mobile には IsPoisoned があり、0 にはフラグがないか、mobile がありません。毒度や残り時間は返されません。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

<a name="uo-ispoisoned-動作"></a>
### 動作

- ローカル モデルを読み取ります。ターゲットを開いたり、ステータスを要求したり、フラグを変更したり、パケットを送信したりしません。破壊されたオブジェクトは、エントリが辞書から削除される前であっても、紛失したものとみなされます。
- 結果は別の読み物になります。 Exists と次の挑戦の間に世界は変わるかもしれません。複数のクエリはアトミック スナップショットを形成しません。
- Poisoned/Flying では、プロトコルのバージョンが考慮されます。7.0.0.0 までは、0x04 ビットはポイズンを意味します。 7.0.0.0で始まるのは飛行を意味し、毒は別に保管されます。フライトはZから計算されません。

<a name="uo-ispoisoned-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-ispoisoned-1自分の状態を確認する---直接スクリプト"></a>
#### 1。自分の状態を確認する - 直接スクリプト

**引数と実行の流れ：**

- 空の括弧は self となります。 active は結果を 1 回保存します。 true と false は 2 つのブランチを定義します。 Print はメッセージの例のみを表示します。

```csharp
var active = UO.IsPoisoned();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ispoisoned-2選択されたオブジェクトと全機能-readstate---スクリプト機能"></a>
#### 2。選択されたオブジェクトと全機能 ReadState - スクリプト機能

**引数と実行の流れ：**

- lasttarget - 以前に選択したオブジェクト。 Exists は、その存在をチェックします。 obj は唯一のパラメータ ReadState です。この関数はコマンドの結果を変更せずに返します。その定義はコピーされたコードに含まれています。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.IsPoisoned(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ispoisoned-3-05-秒後の変化に注目してください---スクリプト-クラス"></a>
#### 3。 0.5 秒後の変化に注目してください - スクリプト クラス

**引数と実行の流れ：**

- 引数なしの 2 つの呼び出しは、self を読み取り、UO.Wait(500) は 500 ミリ秒を設定します。 2 つの画像を比較します。中間の遷移はスキップされる場合があります。終わりのない待ち時間はありません。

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
        var before = UO.IsPoisoned();
        await Delay(500);
        var after = UO.IsPoisoned();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-isyellowhits"></a>
## UO.IsYellowHits

[Українська](UO-Topic-character-Part-3#uo-isyellowhits) · [Русский](RU-UO-Topic-character-Part-3#uo-isyellowhits) · [English](EN-UO-Topic-character-Part-3#uo-isyellowhits) · [Deutsch](DE-UO-Topic-character-Part-3#uo-isyellowhits) · [Français](FR-UO-Topic-character-Part-3#uo-isyellowhits) · [Italiano](IT-UO-Topic-character-Part-3#uo-isyellowhits) · [Español](ES-UO-Topic-character-Part-3#uo-isyellowhits) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-isyellowhits) · [日本語](JA-UO-Topic-character-Part-3#uo-isyellowhits) · [한국어](KO-UO-Topic-character-Part-3#uo-isyellowhits)

<a name="uo-isyellowhits-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.IsYellowHits(object? arg0);
```

黄色のヘルスバーフラグ mobile を確認します。

<a name="uo-isyellowhits-引数"></a>
### 引数

- `id` — 特定のオブジェクトの必須 serial/ID: int、16 進文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または name AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しいターゲットを開きません。引数は必須です。あなた自身のために、self を渡してください。
- `ObjID` — 特定のオブジェクトの必須 serial/ID: int、16 進文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または name AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しいターゲットを開きません。引数は必須です。あなた自身のために、self を渡してください。
- `MobID` — 特定のオブジェクトの必須 serial/ID: int、16 進文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または name AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しいターゲットを開きません。引数は必須です。あなた自身のために、self を渡してください。

<a name="uo-isyellowhits-戻り値"></a>
### 戻り値

int 1 - ロードされた mobile には属性 IsYellowHits があります。 int 0 - 属性が欠落しています。オブジェクトは mobile ではないか、不明または削除されています。これはサーバー/互換性フラグであり、テーマカラー IDE や数量 HP ではありません。フラグがないことは脆弱性を証明するものではありません。サーバーは保護を異なる方法で示す可能性があります。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

<a name="uo-isyellowhits-動作"></a>
### 動作

- ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。
- 結果は読書の瞬間を指します。 UO.Wait またはその他のアクションの後、オブジェクトとそのフラグが変更される場合があります。
- これはサーバー/互換性フラグであり、テーマカラー IDE や数量 HP ではありません。フラグがないことは脆弱性を証明するものではありません。サーバーは保護を異なる方法で示す可能性があります。

<a name="uo-isyellowhits-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-isyellowhits-1自分の状態を確認する---直接スクリプト"></a>
#### 1。自分の状態を確認する - 直接スクリプト

**引数と実行の流れ：**

- self 引数はその文字を明示的に選択します。状態 - 1/0 のみ。
- これはサーバー/互換性フラグであり、テーマカラー IDE や数量 HP ではありません。フラグがないことは脆弱性を証明するものではありません。サーバーは保護を異なる方法で示す可能性があります。

```csharp
var state = UO.IsYellowHits("self");
var hp = UO.GetHP("self");
UO.Print("Yellow flag: " + Convert.ToString(state));
UO.Print("Known HP: " + Convert.ToString(hp));
```

<a name="uo-isyellowhits-2選択されたチェックmobile---スクリプト関数"></a>
#### 2。選択されたチェックmobile - スクリプト関数

**引数と実行の流れ：**

- IsNpc は被写体と未知のオブジェクトを除外します。 target は、変化する lasttarget へのライブ参照ではなく、単一の serial を保存します。
- 結果はフィールド IsYellowHits を参照します。データは、クライアントが適切な状態を受け取った後にのみ更新されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsYellowHits(target);
        UO.Print("Selected mobile state 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isyellowhits-3一時停止前後の状態の比較---スクリプト-クラス"></a>
#### 3。一時停止前後の状態の比較 - スクリプト クラス

**引数と実行の流れ：**

- UO.Wait(500) — ミリ秒単位で一時停止します。その後、mobile がまだ存在するかどうかが別途確認されます。
- 2 つの画像を比較します。中間の変更は見逃される可能性があり、これはサーバー イベントへの継続的なサブスクリプションではありません。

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.IsNPC(target)))
        {
            var before = UO.IsYellowHits(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.IsYellowHits(target);
                if (Truth(before != after))
                {
                    UO.Print("Flag changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
                }
            }
            else
            {
                UO.Print("Mobile left the local world");
            }
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-laststatus"></a>
## UO.LastStatus

[Українська](UO-Topic-character-Part-3#uo-laststatus) · [Русский](RU-UO-Topic-character-Part-3#uo-laststatus) · [English](EN-UO-Topic-character-Part-3#uo-laststatus) · [Deutsch](DE-UO-Topic-character-Part-3#uo-laststatus) · [Français](FR-UO-Topic-character-Part-3#uo-laststatus) · [Italiano](IT-UO-Topic-character-Part-3#uo-laststatus) · [Español](ES-UO-Topic-character-Part-3#uo-laststatus) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-laststatus) · [日本語](JA-UO-Topic-character-Part-3#uo-laststatus) · [한국어](KO-UO-Topic-character-Part-3#uo-laststatus)

<a name="uo-laststatus-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.LastStatus();
```

クライアントがステータスを受け入れた最後のオブジェクトの serial を返します。

<a name="uo-laststatus-引数"></a>
### 引数

パラメータはありません。

<a name="uo-laststatus-戻り値"></a>
### 戻り値

int は type ではなく、32 ビット serial であり、論理結果ではありません。 0: まだステータスが承認されていないか、ワールドがクリアされています。最上位ビットは保持されます。負の数も serial を表すことができます。 > 0 や == true ではなく、!= 0 を確認してください。

<a name="uo-laststatus-動作"></a>
### 動作

- パラメータはありません。読み取りでは、パケットの送信、ウィンドウのオープン、応答の待機は行われません。 UO.GetStatus(id)、RequestStats、UpdateObject はデータのみを要求します。送信してもLastStatus は変わりません。
- 受信したパッケージ 0x11 は、すべてのスクリプトの serial とクライアント既知の X/Y を一緒に World に保存します。不明または破棄されたオブジェクトと不完全な基本パッケージは、エントリを置き換えません。他のオブジェクトの後続のパッケージで置き換えられる可能性があります。
- X/Y は、現在の位置ではなく、受信時のエンティティのスナップショットです。 mobile の場合、これらはワールド セルです。コンテナ内のアイテムの場合、これはコンテンツの座標になる可能性があります。ステータスパッケージ自体はX/Yを送信しません。受信後にオブジェクトを移動/削除しても画像は変わりません。 World.Clear でリセットされます。既存のフィーチャの現在の座標については、GetX/GetY を使用します。
- 個々の呼び出しはアトミックなスナップショットを形成しません。サーバーはそれらの間のレコードを更新できます。等式 serial は、特にクエリに対する新しい答えを証明するものではありません。括弧のない laststatus は、スクリプトが変数でオーバーライドしていない場合、ライブの組み込み値です。 UO.LastStatus() は登録された機能です。

<a name="uo-laststatus-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-laststatus-1最後の値を読み取る---直接スクリプト"></a>
#### 1。最後の値を読み取る - 直接スクリプト

**引数と実行の流れ：**

- 値は 1 回読み取られます。 serial の場合、HEX は便利な 16 進表記を維持します。座標の Convert.ToString は数値を出力します。この呼び出しではオブジェクトは選択されません。

```csharp
var value = UO.LastStatus();
UO.Print("Saved value: " + Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-laststatus-2ステータスのクエリと既知のデータの読み取り---スクリプト関数"></a>
#### 2。ステータスのクエリと既知のデータの読み取り - スクリプト関数

**引数と実行の流れ：**

- 件名 — serial self。 500 はミリ秒単位の一時停止であり、例としてのみ選択されています。答えを保証するものではありません。現在のレコードが表示されますが、古いままであるか、別のオブジェクトに属している可能性があります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var subject = UO.Self();
    if (Truth(subject != 0))
    {
        UO.GetStatus(subject);
        await Delay(500);
        var value = UO.LastStatus();
        UO.Print("Known value: " + Hex(value));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-laststatus-3フルヘルパー-readsavedstatus---スクリプトクラス"></a>
#### 3。フルヘルパー ReadSavedStatus - スクリプトクラス

**引数と実行の流れ：**

- expectedId - serial、メインに保存されます。ヘルパーは以下で完全に定義されています。 -1 は、選択したエントリがもう存在せず、コマンド自体の結果ではないことを意味します。前後チェックによりオブジェクトが混在するリスクは軽減されますが、同じ serial を更新する際のアトミック性は保証されません。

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
        var expectedId = UO.LastStatus();
        if (Truth(expectedId != 0))
        {
            var value = ReadSavedStatus(expectedId);
            UO.Print("Checked value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadSavedStatus(dynamic expectedId)
    {
        if (Truth(expectedId == 0) || Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        var value = UO.LastStatus();
        if (Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-laststatusx"></a>
## UO.LastStatusX

[Українська](UO-Topic-character-Part-3#uo-laststatusx) · [Русский](RU-UO-Topic-character-Part-3#uo-laststatusx) · [English](EN-UO-Topic-character-Part-3#uo-laststatusx) · [Deutsch](DE-UO-Topic-character-Part-3#uo-laststatusx) · [Français](FR-UO-Topic-character-Part-3#uo-laststatusx) · [Italiano](IT-UO-Topic-character-Part-3#uo-laststatusx) · [Español](ES-UO-Topic-character-Part-3#uo-laststatusx) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-laststatusx) · [日本語](JA-UO-Topic-character-Part-3#uo-laststatusx) · [한국어](KO-UO-Topic-character-Part-3#uo-laststatusx)

<a name="uo-laststatusx-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.LastStatusX();
```

最後に受け入れられたステータス オブジェクトの保存された X 座標を返します。

<a name="uo-laststatusx-引数"></a>
### 引数

パラメータはありません。

<a name="uo-laststatusx-戻り値"></a>
### 戻り値

int は、X の保存された座標であり、ステータス ウィンドウのピクセルや bool ではありません。最初のステータスになる前またはワールドをクリアした後 - 0;座標0自体も許容されます。 UO.LastStatus() をチェックして、欠落しているエントリを区別します。

<a name="uo-laststatusx-動作"></a>
### 動作

- パラメータはありません。読み取りでは、パケットの送信、ウィンドウのオープン、応答の待機は行われません。 UO.GetStatus(id)、RequestStats、UpdateObject はデータのみを要求します。送信してもLastStatus は変わりません。
- 受信したパッケージ 0x11 は、すべてのスクリプトの serial とクライアント既知の X/Y を一緒に World に保存します。不明または破棄されたオブジェクトと不完全な基本パッケージは、エントリを置き換えません。他のオブジェクトの後続のパッケージで置き換えられる可能性があります。
- X/Y は、現在の位置ではなく、受信時のエンティティのスナップショットです。 mobile の場合、これらはワールド セルです。コンテナ内のアイテムの場合、これはコンテンツの座標になる可能性があります。ステータスパッケージ自体はX/Yを送信しません。受信後にオブジェクトを移動/削除しても画像は変わりません。 World.Clear でリセットされます。既存のフィーチャの現在の座標については、GetX/GetY を使用します。
- 個々の呼び出しはアトミックなスナップショットを形成しません。サーバーはそれらの間のレコードを更新できます。等式 serial は、特にクエリに対する新しい答えを証明するものではありません。括弧のない laststatus は、スクリプトが変数でオーバーライドしていない場合、ライブの組み込み値です。 UO.LastStatus() は登録された機能です。

<a name="uo-laststatusx-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-laststatusx-1最後の値を読み取る---直接スクリプト"></a>
#### 1。最後の値を読み取る - 直接スクリプト

**引数と実行の流れ：**

- 値は 1 回読み取られます。 serial の場合、HEX は便利な 16 進表記を維持します。座標の Convert.ToString は数値を出力します。この呼び出しではオブジェクトは選択されません。

```csharp
var value = UO.LastStatusX();
UO.Print("Saved value: " + Convert.ToString(value));
```

<a name="uo-laststatusx-2ステータスのクエリと既知のデータの読み取り---スクリプト関数"></a>
#### 2。ステータスのクエリと既知のデータの読み取り - スクリプト関数

**引数と実行の流れ：**

- 件名 — serial self。 500 はミリ秒単位の一時停止であり、例としてのみ選択されています。答えを保証するものではありません。現在のレコードが表示されますが、古いままであるか、別のオブジェクトに属している可能性があります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var subject = UO.Self();
    if (Truth(subject != 0))
    {
        UO.GetStatus(subject);
        await Delay(500);
        var value = UO.LastStatusX();
        UO.Print("Known value: " + Convert.ToString(value));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-laststatusx-3フルヘルパー-readsavedstatus---スクリプトクラス"></a>
#### 3。フルヘルパー ReadSavedStatus - スクリプトクラス

**引数と実行の流れ：**

- expectedId - serial、メインに保存されます。ヘルパーは以下で完全に定義されています。 -1 は、選択したエントリがもう存在せず、コマンド自体の結果ではないことを意味します。前後チェックによりオブジェクトが混在するリスクは軽減されますが、同じ serial を更新する際のアトミック性は保証されません。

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
        var expectedId = UO.LastStatus();
        if (Truth(expectedId != 0))
        {
            var value = ReadSavedStatus(expectedId);
            UO.Print("Checked value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadSavedStatus(dynamic expectedId)
    {
        if (Truth(expectedId == 0) || Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        var value = UO.LastStatusX();
        if (Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-laststatusy"></a>
## UO.LastStatusY

[Українська](UO-Topic-character-Part-3#uo-laststatusy) · [Русский](RU-UO-Topic-character-Part-3#uo-laststatusy) · [English](EN-UO-Topic-character-Part-3#uo-laststatusy) · [Deutsch](DE-UO-Topic-character-Part-3#uo-laststatusy) · [Français](FR-UO-Topic-character-Part-3#uo-laststatusy) · [Italiano](IT-UO-Topic-character-Part-3#uo-laststatusy) · [Español](ES-UO-Topic-character-Part-3#uo-laststatusy) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-laststatusy) · [日本語](JA-UO-Topic-character-Part-3#uo-laststatusy) · [한국어](KO-UO-Topic-character-Part-3#uo-laststatusy)

<a name="uo-laststatusy-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.LastStatusY();
```

最後に受け入れられたステータス オブジェクトの保存された Y 座標を返します。

<a name="uo-laststatusy-引数"></a>
### 引数

パラメータはありません。

<a name="uo-laststatusy-戻り値"></a>
### 戻り値

int は、Y の保存された座標であり、ステータス ウィンドウのピクセルや bool ではありません。最初のステータスになる前またはワールドをクリアした後 - 0;座標0自体も許容されます。 UO.LastStatus() をチェックして、欠落しているエントリを区別します。

<a name="uo-laststatusy-動作"></a>
### 動作

- パラメータはありません。読み取りでは、パケットの送信、ウィンドウのオープン、応答の待機は行われません。 UO.GetStatus(id)、RequestStats、UpdateObject はデータのみを要求します。送信してもLastStatus は変わりません。
- 受信したパッケージ 0x11 は、すべてのスクリプトの serial とクライアント既知の X/Y を一緒に World に保存します。不明または破棄されたオブジェクトと不完全な基本パッケージは、エントリを置き換えません。他のオブジェクトの後続のパッケージで置き換えられる可能性があります。
- X/Y は、現在の位置ではなく、受信時のエンティティのスナップショットです。 mobile の場合、これらはワールド セルです。コンテナ内のアイテムの場合、これはコンテンツの座標になる可能性があります。ステータスパッケージ自体はX/Yを送信しません。受信後にオブジェクトを移動/削除しても画像は変わりません。 World.Clear でリセットされます。既存のフィーチャの現在の座標については、GetX/GetY を使用します。
- 個々の呼び出しはアトミックなスナップショットを形成しません。サーバーはそれらの間のレコードを更新できます。等式 serial は、特にクエリに対する新しい答えを証明するものではありません。括弧のない laststatus は、スクリプトが変数でオーバーライドしていない場合、ライブの組み込み値です。 UO.LastStatus() は登録された機能です。

<a name="uo-laststatusy-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-laststatusy-1最後の値を読み取る---直接スクリプト"></a>
#### 1。最後の値を読み取る - 直接スクリプト

**引数と実行の流れ：**

- 値は 1 回読み取られます。 serial の場合、HEX は便利な 16 進表記を維持します。座標の Convert.ToString は数値を出力します。この呼び出しではオブジェクトは選択されません。

```csharp
var value = UO.LastStatusY();
UO.Print("Saved value: " + Convert.ToString(value));
```

<a name="uo-laststatusy-2ステータスのクエリと既知のデータの読み取り---スクリプト関数"></a>
#### 2。ステータスのクエリと既知のデータの読み取り - スクリプト関数

**引数と実行の流れ：**

- 件名 — serial self。 500 はミリ秒単位の一時停止であり、例としてのみ選択されています。答えを保証するものではありません。現在のレコードが表示されますが、古いままであるか、別のオブジェクトに属している可能性があります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var subject = UO.Self();
    if (Truth(subject != 0))
    {
        UO.GetStatus(subject);
        await Delay(500);
        var value = UO.LastStatusY();
        UO.Print("Known value: " + Convert.ToString(value));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-laststatusy-3フルヘルパー-readsavedstatus---スクリプトクラス"></a>
#### 3。フルヘルパー ReadSavedStatus - スクリプトクラス

**引数と実行の流れ：**

- expectedId - serial、メインに保存されます。ヘルパーは以下で完全に定義されています。 -1 は、選択したエントリがもう存在せず、コマンド自体の結果ではないことを意味します。前後チェックによりオブジェクトが混在するリスクは軽減されますが、同じ serial を更新する際のアトミック性は保証されません。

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
        var expectedId = UO.LastStatus();
        if (Truth(expectedId != 0))
        {
            var value = ReadSavedStatus(expectedId);
            UO.Print("Checked value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadSavedStatus(dynamic expectedId)
    {
        if (Truth(expectedId == 0) || Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        var value = UO.LastStatusY();
        if (Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-life"></a>
## UO.Life

[Українська](UO-Topic-character-Part-3#uo-life) · [Русский](RU-UO-Topic-character-Part-3#uo-life) · [English](EN-UO-Topic-character-Part-3#uo-life) · [Deutsch](DE-UO-Topic-character-Part-3#uo-life) · [Français](FR-UO-Topic-character-Part-3#uo-life) · [Italiano](IT-UO-Topic-character-Part-3#uo-life) · [Español](ES-UO-Topic-character-Part-3#uo-life) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-life) · [日本語](JA-UO-Topic-character-Part-3#uo-life) · [한국어](KO-UO-Topic-character-Part-3#uo-life)

<a name="uo-life-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.Life();
```

ローカル モデルから現在の健全性を読み取ります。

<a name="uo-life-引数"></a>
### 引数

パラメータはありません。

<a name="uo-life-戻り値"></a>
### 戻り値

int は、パーセンテージや bool ではなく、Hits フィールドの値です。 0 は、実際の値または欠損データを示す可能性があります。ゼロ最大値を除数として使用することはできません。他人のmobileの場合は意味が分からない可能性があります。 HP/HitsMax には、正確なポイントではなく、相対的なサーバー スケールが含まれる場合があります。 HP=0 は死亡を証明するものではありません。これには Dead/IsDead があります。

<a name="uo-life-動作"></a>
### 動作

- このコマンドはステータスをオープンせず、サーバーの更新も要求しません。クライアントは、すでにロードされているデータのみを読み取ります。特性を変更せず、パケットを送信しません。
- 結果は別の読み物になります。 Exists と次の挑戦の間に世界は変わるかもしれません。複数のクエリはアトミック スナップショットを形成しません。
- オブジェクトを読み取るとき、World.Get は欠落しているものまたは IsDestroyed を拒否し、結果は 0 になります。 HP/HitsMax は、これらのフィールドを持つ項目を含めてエンティティから読み取られます。 Mana/Stamina - モバイル専用。引数なしでselfをお読みください。パラメーターのない同じ名前のバリアントには、必ずしも ID を持つバリアントがあるとは限りません: シグネチャを参照してください。
- 引数なしで読み取ると、プレーヤーが見つからないか破壊された場合にも 0 が返されます。これは、World.Get 経由のフォームだけでなく、直接の Mana/Stamina とその最大値にも適用されます。死んだキャラクターが存在しても値を保持できます。

<a name="uo-life-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-life-1キャラクターの値を出力します---直接スクリプト"></a>
#### 1。キャラクターの値を出力します - 直接スクリプト

**引数と実行の流れ：**

- 引数なしの呼び出しは self となります。 value には 1 つの数値が格納されます。Convert.ToString はメッセージのみに変換されます。

```csharp
var value = UO.Life();
UO.Print("Life: " + Convert.ToString(value));
```

<a name="uo-life-2チェックまたは計算に値を適用---スクリプト関数"></a>
#### 2。チェックまたは計算に値を適用 - スクリプト関数

**引数と実行の流れ：**

- このフィールドに適用されたしきい値または計算が表示されます。条件内の数値は設定例であり、サーバーの制限ではありません。最大値で割る前に、その正性がチェックされます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.Life();
    var maximum = UO.GetMaxHP();
    if (Truth(maximum > 0) && Truth(value * 100 / maximum < 50))
    {
        UO.Print("Health below half of the known maximum");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-life-3完全なヘルパー関数-readvalue---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 ReadValue - スクリプト クラス

**引数と実行の流れ：**

- この名前には ID という形式はありません。パラメータなしの ReadValue は self を読み取ります。 2 つの呼び出しは UO.Wait(1000) によって区切られます。 2 つのスナップショットを比較すると、中間の変更が失われる可能性があります。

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.Life();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-luck"></a>
## UO.Luck

[Українська](UO-Topic-character-Part-3#uo-luck) · [Русский](RU-UO-Topic-character-Part-3#uo-luck) · [English](EN-UO-Topic-character-Part-3#uo-luck) · [Deutsch](DE-UO-Topic-character-Part-3#uo-luck) · [Français](FR-UO-Topic-character-Part-3#uo-luck) · [Italiano](IT-UO-Topic-character-Part-3#uo-luck) · [Español](ES-UO-Topic-character-Part-3#uo-luck) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-luck) · [日本語](JA-UO-Topic-character-Part-3#uo-luck) · [한국어](KO-UO-Topic-character-Part-3#uo-luck)

<a name="uo-luck-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.Luck();
```

キャラクターのステータスカウンター、つまり幸運ポイントを読み取ります。

<a name="uo-luck-引数"></a>
### 引数

パラメータはありません。

<a name="uo-luck-戻り値"></a>
### 戻り値

int — クライアントモデルの幸運ポイント、0..65535。 0 は、実際の値である場合もあれば、データがない場合もあれば、紛失または破壊されたプレーヤーである場合もあります。これは数量であり、bool、ID、type ではありません。1 は 1 単位を意味し、成功ではありません。このコマンドはオブジェクトを反復処理せず、配列を返しません。

<a name="uo-luck-動作"></a>
### 動作

- このコマンドには引数はかかりません。上記の正確な署名を使用してください。
- 現在の Player が存在し、破棄されていない場合、ゲーム スレッドの読み取りには Player.Luck がかかります。それ以外の場合は、0。装備はソートされず、ボーナスは再計算されず、ステータスは要求されず、更新を待つこともありません。現在のゴーストは破壊されたプレイヤーと同等ではありません。
- Luck は、ステータス type >= 4 から UInt16 として保存されているサーバーの幸運ポイントを読み取ります。これは割合、乱数、または戦利品の品質を保証するものではありません。読み取り時にクライアントはドロップ率を計算せず、装備ボーナスを追加しません。
- CharacterStatus は更新前に必要な本体をチェックします。 Weight は独自の拡張ステータス、スロット - type 3、Luck - type 4、サーバー WeightMax - type 5 で利用可能です。オプションのカウンターのないコンパクト/古いパッケージは、以前のキャッシュを残します。新しいプレーヤーは最初から始まります。この呼び出しは、新しいステータスの受信を証明するものではありません。
- RegisterCharacterGetterAliases は、欠落している引数なしの関数とフィールドのインライン名を追加します。既存の互換性ブランチは同じブリッジ フィールドを読み取ります。名前の大文字と小文字は重要ではありません。括弧のない組み込み関数は、変数によってオーバーライドされない場合、再度読み取られます。
- 呼び出しごとに、ローカル データが新たに読み取られます。変数にはスナップショットが保存されます。個々の読み取りは異なるサーバー更新を受信する場合があります。ゼロ以外の結果は接続をテストしません。ゼロには値を指定することも、データを指定しないこともできます。

<a name="uo-luck-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-luck-1-display-saved-counter---direct-script"></a>
#### 1。 Display saved counter - direct script

**引数と実行の流れ：**

- value には、それ自体の文字に対する引数なしの呼び出しが 1 つ格納されます。 Convert.ToString は、意味を変えずにログの番号をフォーマットします。

```csharp
var value = UO.Luck();
UO.Print("Luck: " + Convert.ToString(value));
```

<a name="uo-luck-2変化の観察---スクリプト関数"></a>
#### 2。変化の観察 - スクリプト関数

**引数と実行の流れ：**

- UO.Wait(500) は前後を 500 ミリ秒で区切ります。差は正、ゼロ、負のいずれかになります。暫定的な更新やキャラクターの変更はスキップされる場合があります。一時停止はその一例です。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Luck();
    await Delay(500);
    var after = UO.Luck();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-luck-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- LuckAtLeast(最小) は数値要件を受け取ります。 1000 は一例であり、制限や割合ではありません。プレイヤーの不在を拒否し、運を一度読み取り、最小値以上の値で bool: true または false を返します。運自体はboolではありません。キャッシュされたポイントは比較され、戦利品のドロップは予測されません。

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
        if (Truth(Truth(LuckAtLeast(1000)) == true))
        {
            UO.Print("Local check passed");
        }
        else
        {
            UO.Print("Local check failed or data unavailable");
        }

        return null;
    }

    dynamic LuckAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.Luck();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-mana"></a>
## UO.Mana

[Українська](UO-Topic-character-Part-3#uo-mana) · [Русский](RU-UO-Topic-character-Part-3#uo-mana) · [English](EN-UO-Topic-character-Part-3#uo-mana) · [Deutsch](DE-UO-Topic-character-Part-3#uo-mana) · [Français](FR-UO-Topic-character-Part-3#uo-mana) · [Italiano](IT-UO-Topic-character-Part-3#uo-mana) · [Español](ES-UO-Topic-character-Part-3#uo-mana) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-mana) · [日本語](JA-UO-Topic-character-Part-3#uo-mana) · [한국어](KO-UO-Topic-character-Part-3#uo-mana)

<a name="uo-mana-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.Mana();
```

ローカルモデルから現在のマナを読み取ります。

<a name="uo-mana-引数"></a>
### 引数

パラメータはありません。

<a name="uo-mana-戻り値"></a>
### 戻り値

int は、パーセンテージや bool ではなく、Mana フィールドの値です。 0 は、実際の値または欠損データを示す可能性があります。ゼロ最大値を除数として使用することはできません。他人のmobile の場合、意味がわからない可能性があります。 HP/HitsMax には、正確なポイントではなく、相対的なサーバー スケールが含まれる場合があります。 HP=0 は死亡を証明するものではありません。これには Dead/IsDead があります。

<a name="uo-mana-動作"></a>
### 動作

- このコマンドはステータスをオープンせず、サーバーの更新も要求しません。クライアントは、すでにロードされているデータのみを読み取ります。特性を変更せず、パケットを送信しません。
- 結果は別の読み物になります。 Exists と次の挑戦の間に世界は変わるかもしれません。複数のクエリはアトミック スナップショットを形成しません。
- オブジェクトを読み取るとき、World.Get は欠落しているものまたは IsDestroyed を拒否し、結果は 0 になります。 HP/HitsMax は、これらのフィールドを持つ項目を含めてエンティティから読み取られます。 Mana/Stamina - モバイル専用。引数なしでselfをお読みください。パラメーターのない同じ名前のバリアントには、必ずしも ID を持つバリアントがあるとは限りません: シグネチャを参照してください。
- 引数なしで読み取ると、プレーヤーが見つからないか破壊された場合にも 0 が返されます。これは、World.Get 経由のフォームだけでなく、直接の Mana/Stamina とその最大値にも適用されます。死んだキャラクターが存在しても値を保持できます。

<a name="uo-mana-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-mana-1キャラクターの値を出力します---直接スクリプト"></a>
#### 1。キャラクターの値を出力します - 直接スクリプト

**引数と実行の流れ：**

- 引数なしの呼び出しは self となります。 value には 1 つの数値が格納されます。Convert.ToString はメッセージのみに変換されます。

```csharp
var value = UO.Mana();
UO.Print("Mana: " + Convert.ToString(value));
```

<a name="uo-mana-2チェックまたは計算に値を適用---スクリプト関数"></a>
#### 2。チェックまたは計算に値を適用 - スクリプト関数

**引数と実行の流れ：**

- このフィールドに適用されたしきい値または計算が表示されます。条件内の数値は設定例であり、サーバーの制限ではありません。最大値で割る前に、その正性がチェックされます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.Mana();
    if (Truth(value >= 10))
    {
        UO.Print("At least ten mana points are known");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-mana-3完全なヘルパー関数-readvalue---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 ReadValue - スクリプト クラス

**引数と実行の流れ：**

- この名前には ID という形式はありません。パラメータなしの ReadValue は self を読み取ります。 2 つの呼び出しは UO.Wait(1000) によって区切られます。 2 つのスナップショットを比較すると、中間の変更が失われる可能性があります。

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.Mana();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-maxhp"></a>
## UO.MaxHP

[Українська](UO-Topic-character-Part-3#uo-maxhp) · [Русский](RU-UO-Topic-character-Part-3#uo-maxhp) · [English](EN-UO-Topic-character-Part-3#uo-maxhp) · [Deutsch](DE-UO-Topic-character-Part-3#uo-maxhp) · [Français](FR-UO-Topic-character-Part-3#uo-maxhp) · [Italiano](IT-UO-Topic-character-Part-3#uo-maxhp) · [Español](ES-UO-Topic-character-Part-3#uo-maxhp) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-maxhp) · [日本語](JA-UO-Topic-character-Part-3#uo-maxhp) · [한국어](KO-UO-Topic-character-Part-3#uo-maxhp)

<a name="uo-maxhp-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.MaxHP();
```

ローカル モデルから最大健全性を読み取ります。

<a name="uo-maxhp-引数"></a>
### 引数

パラメータはありません。

<a name="uo-maxhp-戻り値"></a>
### 戻り値

int は、パーセンテージや bool ではなく、HitsMax フィールドの値です。 0 は、実際の値または欠損データを示す可能性があります。ゼロ最大値を除数として使用することはできません。他人のmobile の場合、意味がわからない可能性があります。 HP/HitsMax には、正確なポイントではなく相対的なサーバースケールが含まれる場合があります。 HP=0 は死亡を証明するものではありません。これには Dead/IsDead があります。

<a name="uo-maxhp-動作"></a>
### 動作

- このコマンドはステータスをオープンせず、サーバーの更新も要求しません。クライアントは、すでにロードされているデータのみを読み取ります。特性を変更せず、パケットを送信しません。
- 結果は別の読み物になります。 Exists と次の挑戦の間に世界は変わるかもしれません。複数のクエリはアトミック スナップショットを形成しません。
- オブジェクトを読み取るとき、World.Get は欠落しているものまたは IsDestroyed を拒否し、結果は 0 になります。 HP/HitsMax は、これらのフィールドを持つ項目を含めてエンティティから読み取られます。 Mana/Stamina - モバイル専用。引数なしでselfをお読みください。パラメーターのない同じ名前のバリアントには、必ずしも ID を持つバリアントがあるとは限りません: シグネチャを参照してください。
- 引数なしで読み取ると、プレーヤーが見つからないか破壊された場合にも 0 が返されます。これは、World.Get 経由のフォームだけでなく、直接の Mana/Stamina とその最大値にも適用されます。死んだキャラクターが存在しても値を保持できます。

<a name="uo-maxhp-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-maxhp-1キャラクターの値を出力します---直接スクリプト"></a>
#### 1。キャラクターの値を出力します - 直接スクリプト

**引数と実行の流れ：**

- 引数なしの呼び出しは self となります。 value には 1 つの数値が格納されます。Convert.ToString はメッセージのみに変換されます。

```csharp
var value = UO.MaxHP();
UO.Print("MaxHP: " + Convert.ToString(value));
```

<a name="uo-maxhp-2チェックまたは計算に値を適用---スクリプト関数"></a>
#### 2。チェックまたは計算に値を適用 - スクリプト関数

**引数と実行の流れ：**

- このフィールドに適用されたしきい値または計算が表示されます。条件内の数値は設定例であり、サーバーの制限ではありません。最大値で割る前に、その正性がチェックされます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.MaxHP();
    if (Truth(value > 0))
    {
        UO.Print("Known HP percent: " + Convert.ToString(UO.GetHP() * 100 / value));
    }
    else
    {
        UO.Print("HP maximum unavailable");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-maxhp-3完全なヘルパー関数-readvalue---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 ReadValue - スクリプト クラス

**引数と実行の流れ：**

- この名前には ID という形式はありません。パラメータなしの ReadValue は self を読み取ります。 2 つの呼び出しは UO.Wait(1000) によって区切られます。 2 つのスナップショットを比較すると、中間の変更が失われる可能性があります。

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.MaxHP();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-maxlife"></a>
## UO.MaxLife

[Українська](UO-Topic-character-Part-3#uo-maxlife) · [Русский](RU-UO-Topic-character-Part-3#uo-maxlife) · [English](EN-UO-Topic-character-Part-3#uo-maxlife) · [Deutsch](DE-UO-Topic-character-Part-3#uo-maxlife) · [Français](FR-UO-Topic-character-Part-3#uo-maxlife) · [Italiano](IT-UO-Topic-character-Part-3#uo-maxlife) · [Español](ES-UO-Topic-character-Part-3#uo-maxlife) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-maxlife) · [日本語](JA-UO-Topic-character-Part-3#uo-maxlife) · [한국어](KO-UO-Topic-character-Part-3#uo-maxlife)

<a name="uo-maxlife-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.MaxLife();
```

ローカル モデルから最大健全性を読み取ります。

<a name="uo-maxlife-引数"></a>
### 引数

パラメータはありません。

<a name="uo-maxlife-戻り値"></a>
### 戻り値

int は、パーセンテージや bool ではなく、HitsMax フィールドの値です。 0 は、実際の値または欠損データを示す可能性があります。ゼロ最大値を除数として使用することはできません。他人のmobile の場合、意味がわからない可能性があります。 HP/HitsMax には、正確なポイントではなく相対的なサーバースケールが含まれる場合があります。 HP=0 は死亡を証明するものではありません。これには Dead/IsDead があります。

<a name="uo-maxlife-動作"></a>
### 動作

- このコマンドはステータスをオープンせず、サーバーの更新も要求しません。クライアントは、すでにロードされているデータのみを読み取ります。特性を変更せず、パケットを送信しません。
- 結果は別の読み物になります。 Exists と次の挑戦の間に世界は変わるかもしれません。複数のクエリはアトミック スナップショットを形成しません。
- オブジェクトを読み取るとき、World.Get は欠落しているものまたは IsDestroyed を拒否し、結果は 0 になります。 HP/HitsMax は、これらのフィールドを持つ項目を含めてエンティティから読み取られます。 Mana/Stamina - モバイル専用。引数なしでselfをお読みください。パラメーターのない同じ名前のバリアントには、必ずしも ID を持つバリアントがあるとは限りません: シグネチャを参照してください。
- 引数なしで読み取ると、プレーヤーが見つからないか破壊された場合にも 0 が返されます。これは、World.Get 経由のフォームだけでなく、直接の Mana/Stamina とその最大値にも適用されます。死んだキャラクターが存在しても値を保持できます。

<a name="uo-maxlife-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-maxlife-1キャラクターの値を出力します---直接スクリプト"></a>
#### 1。キャラクターの値を出力します - 直接スクリプト

**引数と実行の流れ：**

- 引数なしの呼び出しは self となります。 value には 1 つの数値が格納されます。Convert.ToString はメッセージのみに変換されます。

```csharp
var value = UO.MaxLife();
UO.Print("MaxLife: " + Convert.ToString(value));
```

<a name="uo-maxlife-2チェックまたは計算に値を適用---スクリプト関数"></a>
#### 2。チェックまたは計算に値を適用 - スクリプト関数

**引数と実行の流れ：**

- このフィールドに適用されたしきい値または計算が表示されます。条件内の数値は設定例であり、サーバーの制限ではありません。最大値で割る前に、その正性がチェックされます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.MaxLife();
    if (Truth(value > 0))
    {
        UO.Print("Known HP percent: " + Convert.ToString(UO.GetHP() * 100 / value));
    }
    else
    {
        UO.Print("HP maximum unavailable");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-maxlife-3完全なヘルパー関数-readvalue---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 ReadValue - スクリプト クラス

**引数と実行の流れ：**

- この名前には ID という形式はありません。パラメータなしの ReadValue は self を読み取ります。 2 つの呼び出しは UO.Wait(1000) によって区切られます。 2 つのスナップショットを比較すると、中間の変更が失われる可能性があります。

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.MaxLife();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-maxmana"></a>
## UO.MaxMana

[Українська](UO-Topic-character-Part-3#uo-maxmana) · [Русский](RU-UO-Topic-character-Part-3#uo-maxmana) · [English](EN-UO-Topic-character-Part-3#uo-maxmana) · [Deutsch](DE-UO-Topic-character-Part-3#uo-maxmana) · [Français](FR-UO-Topic-character-Part-3#uo-maxmana) · [Italiano](IT-UO-Topic-character-Part-3#uo-maxmana) · [Español](ES-UO-Topic-character-Part-3#uo-maxmana) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-maxmana) · [日本語](JA-UO-Topic-character-Part-3#uo-maxmana) · [한국어](KO-UO-Topic-character-Part-3#uo-maxmana)

<a name="uo-maxmana-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.MaxMana();
```

ローカルモデルから最大マナを読み取ります。

<a name="uo-maxmana-引数"></a>
### 引数

パラメータはありません。

<a name="uo-maxmana-戻り値"></a>
### 戻り値

int は、パーセンテージや bool ではなく、ManaMax フィールドの値です。 0 は、実際の値または欠損データを示す可能性があります。ゼロ最大値を除数として使用することはできません。他人のmobile の場合、意味がわからない可能性があります。 HP/HitsMax には、正確なポイントではなく相対的なサーバースケールが含まれる場合があります。 HP=0 は死亡を証明するものではありません。これには Dead/IsDead があります。

<a name="uo-maxmana-動作"></a>
### 動作

- このコマンドはステータスをオープンせず、サーバーの更新も要求しません。クライアントは、すでにロードされているデータのみを読み取ります。特性を変更せず、パケットを送信しません。
- 結果は別の読み物になります。 Exists と次の挑戦の間に世界は変わるかもしれません。複数のクエリはアトミック スナップショットを形成しません。
- オブジェクトを読み取るとき、World.Get は欠落しているものまたは IsDestroyed を拒否し、結果は 0 になります。 HP/HitsMax は、これらのフィールドを持つ項目を含めてエンティティから読み取られます。 Mana/Stamina - モバイル専用。引数なしでselfをお読みください。パラメーターのない同じ名前のバリアントには、必ずしも ID を持つバリアントがあるとは限りません: シグネチャを参照してください。
- 引数なしで読み取ると、プレーヤーが見つからないか破壊された場合にも 0 が返されます。これは、World.Get 経由のフォームだけでなく、直接の Mana/Stamina とその最大値にも適用されます。死んだキャラクターが存在しても値を保持できます。

<a name="uo-maxmana-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-maxmana-1キャラクターの値を出力します---直接スクリプト"></a>
#### 1。キャラクターの値を出力します - 直接スクリプト

**引数と実行の流れ：**

- 引数なしの呼び出しは self となります。 value には 1 つの数値が格納されます。Convert.ToString はメッセージのみに変換されます。

```csharp
var value = UO.MaxMana();
UO.Print("MaxMana: " + Convert.ToString(value));
```

<a name="uo-maxmana-2チェックまたは計算に値を適用---スクリプト関数"></a>
#### 2。チェックまたは計算に値を適用 - スクリプト関数

**引数と実行の流れ：**

- このフィールドに適用されたしきい値または計算が表示されます。条件内の数値は設定例であり、サーバーの制限ではありません。最大値で割る前に、その正性がチェックされます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.MaxMana();
    if (Truth(value > 0))
    {
        UO.Print("Mana percent: " + Convert.ToString(UO.Mana() * 100 / value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-maxmana-3完全なヘルパー関数-readvalue---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 ReadValue - スクリプト クラス

**引数と実行の流れ：**

- この名前には ID という形式はありません。パラメータなしの ReadValue は self を読み取ります。 2 つの呼び出しは UO.Wait(1000) によって区切られます。 2 つのスナップショットを比較すると、中間の変更が失われる可能性があります。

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.MaxMana();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-maxstam"></a>
## UO.MaxStam

[Українська](UO-Topic-character-Part-3#uo-maxstam) · [Русский](RU-UO-Topic-character-Part-3#uo-maxstam) · [English](EN-UO-Topic-character-Part-3#uo-maxstam) · [Deutsch](DE-UO-Topic-character-Part-3#uo-maxstam) · [Français](FR-UO-Topic-character-Part-3#uo-maxstam) · [Italiano](IT-UO-Topic-character-Part-3#uo-maxstam) · [Español](ES-UO-Topic-character-Part-3#uo-maxstam) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-maxstam) · [日本語](JA-UO-Topic-character-Part-3#uo-maxstam) · [한국어](KO-UO-Topic-character-Part-3#uo-maxstam)

<a name="uo-maxstam-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.MaxStam();
```

ローカル モデルから最大耐久性を読み取ります。

<a name="uo-maxstam-引数"></a>
### 引数

パラメータはありません。

<a name="uo-maxstam-戻り値"></a>
### 戻り値

int は、パーセンテージや bool ではなく、StaminaMax フィールドの値です。 0 は、実際の値または欠損データを示す可能性があります。ゼロ最大値を除数として使用することはできません。他人のmobile の場合、意味がわからない可能性があります。 HP/HitsMax には、正確なポイントではなく相対的なサーバースケールが含まれる場合があります。 HP=0 は死亡を証明するものではありません。これには Dead/IsDead があります。

<a name="uo-maxstam-動作"></a>
### 動作

- このコマンドはステータスをオープンせず、サーバーの更新も要求しません。クライアントは、すでにロードされているデータのみを読み取ります。特性を変更せず、パケットを送信しません。
- 結果は別の読み物になります。 Exists と次の挑戦の間に世界は変わるかもしれません。複数のクエリはアトミック スナップショットを形成しません。
- オブジェクトを読み取るとき、World.Get は欠落しているものまたは IsDestroyed を拒否し、結果は 0 になります。 HP/HitsMax は、これらのフィールドを持つ項目を含めてエンティティから読み取られます。 Mana/Stamina - モバイル専用。引数なしでselfをお読みください。パラメーターのない同じ名前のバリアントには、必ずしも ID を持つバリアントがあるとは限りません: シグネチャを参照してください。
- 引数なしで読み取ると、プレーヤーが見つからないか破壊された場合にも 0 が返されます。これは、World.Get 経由のフォームだけでなく、直接の Mana/Stamina とその最大値にも適用されます。死んだキャラクターが存在しても値を保持できます。

<a name="uo-maxstam-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-maxstam-1キャラクターの値を出力します---直接スクリプト"></a>
#### 1。キャラクターの値を出力します - 直接スクリプト

**引数と実行の流れ：**

- 引数なしの呼び出しは self となります。 value には 1 つの数値が格納されます。Convert.ToString はメッセージのみに変換されます。

```csharp
var value = UO.MaxStam();
UO.Print("MaxStam: " + Convert.ToString(value));
```

<a name="uo-maxstam-2チェックまたは計算に値を適用---スクリプト関数"></a>
#### 2。チェックまたは計算に値を適用 - スクリプト関数

**引数と実行の流れ：**

- このフィールドに適用されたしきい値または計算が表示されます。条件内の数値は設定例であり、サーバーの制限ではありません。最大値で割る前に、その正性がチェックされます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.MaxStam();
    if (Truth(value > 0))
    {
        UO.Print("Stamina percent: " + Convert.ToString(UO.Stamina() * 100 / value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-maxstam-3完全なヘルパー関数-readvalue---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 ReadValue - スクリプト クラス

**引数と実行の流れ：**

- この名前には ID という形式はありません。パラメータなしの ReadValue は self を読み取ります。 2 つの呼び出しは UO.Wait(1000) によって区切られます。 2 つのスナップショットを比較すると、中間の変更が失われる可能性があります。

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.MaxStam();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-maxstamina"></a>
## UO.MaxStamina

[Українська](UO-Topic-character-Part-3#uo-maxstamina) · [Русский](RU-UO-Topic-character-Part-3#uo-maxstamina) · [English](EN-UO-Topic-character-Part-3#uo-maxstamina) · [Deutsch](DE-UO-Topic-character-Part-3#uo-maxstamina) · [Français](FR-UO-Topic-character-Part-3#uo-maxstamina) · [Italiano](IT-UO-Topic-character-Part-3#uo-maxstamina) · [Español](ES-UO-Topic-character-Part-3#uo-maxstamina) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-maxstamina) · [日本語](JA-UO-Topic-character-Part-3#uo-maxstamina) · [한국어](KO-UO-Topic-character-Part-3#uo-maxstamina)

<a name="uo-maxstamina-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.MaxStamina();
```

ローカル モデルから最大耐久性を読み取ります。

<a name="uo-maxstamina-引数"></a>
### 引数

パラメータはありません。

<a name="uo-maxstamina-戻り値"></a>
### 戻り値

int は、パーセンテージや bool ではなく、StaminaMax フィールドの値です。 0 は、実際の値または欠損データを示す可能性があります。ゼロ最大値を除数として使用することはできません。他人のmobile の場合、意味がわからない可能性があります。 HP/HitsMax には、正確なポイントではなく相対的なサーバースケールが含まれる場合があります。 HP=0 は死亡を証明するものではありません。これには Dead/IsDead があります。

<a name="uo-maxstamina-動作"></a>
### 動作

- このコマンドはステータスをオープンせず、サーバーの更新も要求しません。クライアントは、すでにロードされているデータのみを読み取ります。特性を変更せず、パケットを送信しません。
- 結果は別の読み物になります。 Exists と次の挑戦の間に世界は変わるかもしれません。複数のクエリはアトミック スナップショットを形成しません。
- オブジェクトを読み取るとき、World.Get は欠落しているものまたは IsDestroyed を拒否し、結果は 0 になります。 HP/HitsMax は、これらのフィールドを持つ項目を含めてエンティティから読み取られます。 Mana/Stamina - モバイル専用。引数なしでselfをお読みください。パラメーターのない同じ名前のバリアントには、必ずしも ID を持つバリアントがあるとは限りません: シグネチャを参照してください。
- 引数なしで読み取ると、プレーヤーが見つからないか破壊された場合にも 0 が返されます。これは、World.Get 経由のフォームだけでなく、直接の Mana/Stamina とその最大値にも適用されます。死んだキャラクターが存在しても値を保持できます。

<a name="uo-maxstamina-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-maxstamina-1キャラクターの値を出力します---直接スクリプト"></a>
#### 1。キャラクターの値を出力します - 直接スクリプト

**引数と実行の流れ：**

- 引数なしの呼び出しは self となります。 value には 1 つの数値が格納されます。Convert.ToString はメッセージのみに変換されます。

```csharp
var value = UO.MaxStamina();
UO.Print("MaxStamina: " + Convert.ToString(value));
```

<a name="uo-maxstamina-2チェックまたは計算に値を適用---スクリプト関数"></a>
#### 2。チェックまたは計算に値を適用 - スクリプト関数

**引数と実行の流れ：**

- このフィールドに適用されたしきい値または計算が表示されます。条件内の数値は設定例であり、サーバーの制限ではありません。最大値で割る前に、その正性がチェックされます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.MaxStamina();
    if (Truth(value > 0))
    {
        UO.Print("Stamina percent: " + Convert.ToString(UO.Stamina() * 100 / value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-maxstamina-3完全なヘルパー関数-readvalue---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 ReadValue - スクリプト クラス

**引数と実行の流れ：**

- この名前には ID という形式はありません。パラメータなしの ReadValue は self を読み取ります。 2 つの呼び出しは UO.Wait(1000) によって区切られます。 2 つのスナップショットを比較すると、中間の変更が失われる可能性があります。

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.MaxStamina();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-maxweight"></a>
## UO.MaxWeight

[Українська](UO-Topic-character-Part-3#uo-maxweight) · [Русский](RU-UO-Topic-character-Part-3#uo-maxweight) · [English](EN-UO-Topic-character-Part-3#uo-maxweight) · [Deutsch](DE-UO-Topic-character-Part-3#uo-maxweight) · [Français](FR-UO-Topic-character-Part-3#uo-maxweight) · [Italiano](IT-UO-Topic-character-Part-3#uo-maxweight) · [Español](ES-UO-Topic-character-Part-3#uo-maxweight) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-maxweight) · [日本語](JA-UO-Topic-character-Part-3#uo-maxweight) · [한국어](KO-UO-Topic-character-Part-3#uo-maxweight)

<a name="uo-maxweight-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.MaxWeight();
```

キャラクターのステータスカウンター（石の最大重量）を読み取ります。

<a name="uo-maxweight-引数"></a>
### 引数

パラメータはありません。

<a name="uo-maxweight-戻り値"></a>
### 戻り値

int — 石の最大重量、クライアント モデルでは 0..65535。 0 は、実際の値である場合もあれば、データがない場合もあれば、紛失または破壊されたプレーヤーである場合もあります。これは数量であり、bool、ID、type ではありません。1 は 1 単位を意味し、成功ではありません。このコマンドはオブジェクトを反復処理せず、配列を返しません。

<a name="uo-maxweight-動作"></a>
### 動作

- このコマンドには引数はかかりません。上記の正確な署名を使用してください。
- 現在の Player が存在し、破棄されていない場合、ゲーム スレッドの読み取りには Player.WeightMax がかかります。それ以外の場合は、0。装備はソートされず、ボーナスは再計算されず、ステータスは要求されず、更新を待つこともありません。現在のゴーストは破壊されたプレイヤーと同等ではありません。
- MaxWeight は WeightMax キャッシュを読み取ります。ネイティブ ステータス type >= 5 は、0 に等しい場合でも、サーバー制限を UInt16 に設定します。古い拡張ステータスは、受信時に一度計算します: プロトコル UO >= 5.0.0a - 7 * Floor(Convert.ToString / 2) + 40;古いものは Convert.ToString * 4 + 25 です。結果は UInt16 として保存されます。極値はモジュロ 65536 でラップされます。 Convert.ToString=101 は、それぞれ 390 または 429 を与えます。 Convert.ToStringを個別に変更する場合、ゲッター自体は制限を再計算しません。
- CharacterStatus は更新前に必要な本体をチェックします。 Weight は独自の拡張ステータス、スロット - type 3、Luck - type 4、サーバー WeightMax - type 5 で利用可能です。オプションのカウンターのないコンパクト/古いパッケージは、以前のキャッシュを残します。新しいプレーヤーは最初から始まります。この呼び出しは、新しいステータスの受信を証明するものではありません。
- RegisterCharacterGetterAliases は、欠落している引数なしの関数とフィールドのインライン名を追加します。既存の互換性ブランチは同じブリッジ フィールドを読み取ります。名前の大文字と小文字は重要ではありません。括弧のない組み込み関数は、変数によってオーバーライドされない場合、再度読み取られます。
- 呼び出しごとに、ローカル データが新たに読み取られます。変数にはスナップショットが保存されます。個々の読み取りは異なるサーバー更新を受信する場合があります。ゼロ以外の結果は接続をテストしません。ゼロには値を指定することも、データを指定しないこともできます。

<a name="uo-maxweight-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-maxweight-1-display-saved-counter---direct-script"></a>
#### 1。 Display saved counter - direct script

**引数と実行の流れ：**

- value には、それ自体の文字に対する引数なしの呼び出しが 1 つ格納されます。 Convert.ToString は、意味を変えずにログの番号をフォーマットします。

```csharp
var value = UO.MaxWeight();
UO.Print("WeightMax: " + Convert.ToString(value));
```

<a name="uo-maxweight-2変化の観察---スクリプト関数"></a>
#### 2。変化の観察 - スクリプト関数

**引数と実行の流れ：**

- UO.Wait(500) は前後を 500 ミリ秒で区切ります。差は正、ゼロ、負のいずれかになります。暫定的な更新やキャラクターの変更はスキップされる場合があります。一時停止はその一例です。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.MaxWeight();
    await Delay(500);
    var after = UO.MaxWeight();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-maxweight-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- CanCarry(追加) 石の重量が追加されます。 10 は一例であり、スタック数ではありません。マイナスのエクストラ、プレーヤーなし、または最大値 <= 0 を拒否し、現在の重量と制限を読み取り、エクストラ <= 最大値 - 現在の値で bool: true または false を返します。減算により、電流と余分なオーバーフローが回避されます。オーバーロードすると、extra=0であっても結果はfalseになります。これはローカルの評価であり、サーバーの解決策ではありません。読み取りはアトミックではないため、ゼロの重みが不明である可能性があります。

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
        if (Truth(Truth(CanCarry(10)) == true))
        {
            UO.Print("Local check passed");
        }
        else
        {
            UO.Print("Local check failed or data unavailable");
        }

        return null;
    }

    dynamic CanCarry(dynamic extra)
    {
        if (Truth(extra < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.Weight();
        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extra <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-mount"></a>
## UO.Mount

[Українська](UO-Topic-character-Part-3#uo-mount) · [Русский](RU-UO-Topic-character-Part-3#uo-mount) · [English](EN-UO-Topic-character-Part-3#uo-mount) · [Deutsch](DE-UO-Topic-character-Part-3#uo-mount) · [Français](FR-UO-Topic-character-Part-3#uo-mount) · [Italiano](IT-UO-Topic-character-Part-3#uo-mount) · [Español](ES-UO-Topic-character-Part-3#uo-mount) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-mount) · [日本語](JA-UO-Topic-character-Part-3#uo-mount) · [한국어](KO-UO-Topic-character-Part-3#uo-mount)

<a name="uo-mount-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.Mount();
void UO.Mount(object? arg0);
```

選択したマウント/アイテムのマウントを要求します。

<a name="uo-mount-引数"></a>
### 引数

- `mount` - オプションのserial ターゲット。引数がなければ、LastTarget が採用されます。これはgraphic/typeではなく、IDです。生きている mobile をロードし、1 セル以上離れてはいけません。アイテムはキャラクターのインベントリ内にある必要があります (例: エーテルマウント)。インベントリ内の任意のアイテムがマウント可能になることはありません。サーバーが決定します。

<a name="uo-mount-戻り値"></a>
### 戻り値

void - 戻り値はありません。別の回線として呼び出し、結果を 1/true と比較しないでください。サーバーが応答したら、25 レイヤーを確認します。

<a name="uo-mount-動作"></a>
### 動作

- このコマンドは、マウス エミュレーションを行わずに、プロトコル オブジェクト UO (0x06) を使用するリクエストを送信します。これは、インターフェイスの一般的な double クリック ハンドラーをバイパスします。戦争モードでは、リクエストは攻撃に置き換えられません。
- マウントの状態はレイヤー25から読み取られます。これはサーバーデータの後に変更されます。コマンドから戻っても、着陸/降車の完了は確認されません。
- 繰り返されるマウント/マウント解除リクエストは一時的にマージされます。レイヤー変更、キャラクター変更、または 5 秒が経過するまで、新しいリクエストは送信されません。これにより、スクリプト間の重複が防止されます。
- キャラクターが不在、ゲーム外、または死亡したキャラクターの場合、リクエストは送信されません。所有権、空き状況、座席に関する最終ルールはサーバーによって決定されます。
- キャラクターがすでにマウントされている場合、ターゲットが 0/self である場合、破壊されている場合、死亡している場合、または指定された条件下で利用できない場合、リクエストは送信されません。地面にあるオブジェクトは拒否されます。

<a name="uo-mount-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-mount-1パラメータなしで-lasttarget-に到達---直接スクリプト"></a>
#### 1。パラメータなしで lasttarget に到達 - 直接スクリプト

**引数と実行の流れ：**

- 引数なし: LastTarget が使用されます。 Print はサーバーの同意を確認しません。

```csharp
if (Truth(UO.GetSerial("lasttarget") == "0x00000000"))
{
    UO.Print("Mount target not selected");
    return null;
}
UO.Mount();
UO.Print("Mount request processed locally");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-mount-2明示的な-id-を渡してレイヤーをチェックする---スクリプト関数"></a>
#### 2。明示的な ID を渡してレイヤーをチェックする - スクリプト関数

**引数と実行の流れ：**

- mount=target, 番号 25 はカスタム キャラクター レイヤーを指します。すでにご乗車されている場合は、新たなお申込みは不要です。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(target == "0x00000000"))
    {
        return null;
    }

    if (Truth(UO.ObjAtLayer(25) == 0))
    {
        UO.Mount(target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-mount-3制限付き待機を伴う完全な関数---スクリプト-クラス"></a>
#### 3。制限付き待機を伴う完全な関数 - スクリプト クラス

**引数と実行の流れ：**

- ターゲット — ID ターゲット。 1 つのリクエストで、20 までは 50 ミリ秒待機します。 true/false はヘルパーを返し、UO.Mount 自体は Unit を返します。
- false は、レイヤーがこの期間内に表示されなかったことを意味します。サーバーの応答が遅れる可能性は依然としてあります。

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
        var mounted = await TryMount("lasttarget");
        UO.Print("Mounted within one second: " + Convert.ToString(mounted));
        return null;
    }

    async Task<dynamic> TryMount(dynamic target)
    {
        if (Truth(UO.ObjAtLayer(25) != 0))
        {
            return true;
        }

        if (Truth(target == "0x00000000"))
        {
            return false;
        }

        UO.Mount(target);
        var attempts = 0;
        while (Truth(attempts < 20))
        {
            if (Truth(UO.ObjAtLayer(25) != 0))
            {
                return true;
            }

            await Delay(50);
            attempts = attempts + 1;
        }

        return false;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-objatlayer"></a>
## UO.ObjAtLayer

[Українська](UO-Topic-character-Part-3#uo-objatlayer) · [Русский](RU-UO-Topic-character-Part-3#uo-objatlayer) · [English](EN-UO-Topic-character-Part-3#uo-objatlayer) · [Deutsch](DE-UO-Topic-character-Part-3#uo-objatlayer) · [Français](FR-UO-Topic-character-Part-3#uo-objatlayer) · [Italiano](IT-UO-Topic-character-Part-3#uo-objatlayer) · [Español](ES-UO-Topic-character-Part-3#uo-objatlayer) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-objatlayer) · [日本語](JA-UO-Topic-character-Part-3#uo-objatlayer) · [한국어](KO-UO-Topic-character-Part-3#uo-objatlayer)

<a name="uo-objatlayer-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.ObjAtLayer(object? arg0);
```

自分のキャラクターの装備の指定されたレイヤーにあるアイテムを検索します。

<a name="uo-objatlayer-引数"></a>
### 引数

- `layer` — 1 つの必須引数: レイヤー番号 1..29 または以下のリストの文字列名。番号 0 と名前 Invalid により 0 が与えられます。名前の大文字と小文字と末尾のスペースは無視されます。不明な文字列名はスクリプト エラーの原因となります。数値文字列「1」は数値1を置き換えません。
- `LayerType` — 1 つの必須引数: レイヤー番号 1..29 または以下のリストの文字列名。番号 0 と名前 Invalid により 0 が与えられます。名前の大文字と小文字と末尾のスペースは無視されます。不明な文字列名はスクリプト エラーの原因となります。数値文字列「1」は数値1を置き換えません。

<a name="uo-objatlayer-戻り値"></a>
### 戻り値

数値形式は、アイテムの場合は int - serial、空/無効なレイヤーの場合は 0 を返します。文字列形式は、項目が見つかった場合は "0x40001001" 形式の string を返し、それ以外の場合は int 0 を返します。これはアイテムの ID であり、レイヤー番号、graphic/type、または数量ではありません。メタデータ object?文字列形式は 2 つの可能な結果タイプを反映しています。

<a name="uo-objatlayer-動作"></a>
### 動作

- ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。
- 結果は読書の瞬間を指します。 UO.Wait またはその他のアクションの後、オブジェクトとそのフラグが変更される場合があります。
- 機器データselfを確認します。チームはバッグを開けたり、アイテムを装着したり、検査リクエストを送ったりすることはありません。
- 1..29 の外側の数値は、モジュロ変換なしで 0 256 を与えます。たとえば、257 は右手を選択できません。
- サポートされているすべての数値レイヤーと文字列名:
- 1 OneHanded/Rhand/RightHand; 2 TwoHanded/Lhand/LeftHand; 3 Shoes; 4 Pants; 5 Shirt; 6 Helmet/Hat; 7 Gloves; 8 Ring; 9 Talisman; 10 Necklace/Neck.
- 11 Hair; 12 Waist; 13 Torso; 14 Bracelet/Brace; 15 Face; 16 Beard; 17 Tunic; 18 Earrings/Ear; 19 Arms; 20 Cloak.
- 21 Backpack/Bpack/BackpackLayer; 22 Robe; 23 Skirt; 24 Legs; 25 Mount; 26 ShopBuyRestock/Rstk; 27 ShopBuy/NRstk; 28 ShopSell/Sell; 29 Bank.

<a name="uo-objatlayer-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-objatlayer-1レイヤー名ごとに右側の項目---直接スクリプト"></a>
#### 1。レイヤー名ごとに右側の項目 - 直接スクリプト

**引数と実行の流れ：**

- Rhand はレイヤー 1 を選択します。成功した場合、hand は 16 進文字列になります。存在しない場合は、番号 0。
- Convert.ToString を使用すると、可能な両方のタイプを出力できます。その結果を武器のgraphicとして受け取ることはできません。

```csharp
object? hand = UO.ObjAtLayer("Rhand");
if (hand is string serial)
{
    UO.Print("Right hand serial: " + serial);
}
else
{
    UO.Print("Right hand is empty or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-objatlayer-2番号レイヤーとアイテムのプロパティ---スクリプト関数"></a>
#### 2。番号レイヤーとアイテムのプロパティ - スクリプト関数

**引数と実行の流れ：**

- 番号 2 は TwoHanded を選択します。このフォームは常に int を返します。
- Exists は、アイテムがそのプロパティを読み取ることができるかどうかを確認します。 GetGraphic は別の type を返します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.ObjAtLayer(2);
    if (Truth(UO.Exists(item)))
    {
        UO.Print("Two-handed layer serial: " + Convert.ToString(item));
        UO.Print("Graphic: " + UO.GetGraphic(item));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-objatlayer-3バックパックを取得し無効なレイヤーを確認します---スクリプト-クラス"></a>
#### 3。バックパックを取得し、無効なレイヤーを確認します - スクリプト クラス

**引数と実行の流れ：**

- 21 - レイヤー Backpack;結果0は機器をロードする前に可能です。
- 257 はリストの外にあり、常に 0 を与えます。これは、1 層の代替指定ではありません。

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
        var bag = UO.ObjAtLayer(21);
        var invalid = UO.ObjAtLayer(257);
        UO.Print("Backpack serial: " + Convert.ToString(bag));
        UO.Print("Invalid layer: " + Convert.ToString(invalid));
        return null;
    }
}
```

---

<a name="uo-objatlayerex"></a>
## UO.ObjAtLayerEx

[Українська](UO-Topic-character-Part-3#uo-objatlayerex) · [Русский](RU-UO-Topic-character-Part-3#uo-objatlayerex) · [English](EN-UO-Topic-character-Part-3#uo-objatlayerex) · [Deutsch](DE-UO-Topic-character-Part-3#uo-objatlayerex) · [Français](FR-UO-Topic-character-Part-3#uo-objatlayerex) · [Italiano](IT-UO-Topic-character-Part-3#uo-objatlayerex) · [Español](ES-UO-Topic-character-Part-3#uo-objatlayerex) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-objatlayerex) · [日本語](JA-UO-Topic-character-Part-3#uo-objatlayerex) · [한국어](KO-UO-Topic-character-Part-3#uo-objatlayerex)

<a name="uo-objatlayerex-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.ObjAtLayerEx(object? arg0, object? arg1);
```

指定されたロードされたキャラクターの指定されたレイヤー内のアイテム/コンテナを読み取ります。

<a name="uo-objatlayerex-引数"></a>
### 引数

- `LayerType` — レイヤー1..29 の数値。整数または数値文字列 (26 や "0x1A" など) を受け入れます。文字列名 Rhand/ShopBuyRestock と裸のレイヤー定数は、ここでは数値に変換されません。番号を使用します。
- `PlayerID` — 文字シリアル/mobile、数値、16 進文字列、または解決可能なオブジェクト名 (「self」/「lasttarget」など)。アイテムのグラフィック/type またはコンテナ自体のID は適切ではありません。

<a name="uo-objatlayerex-戻り値"></a>
### 戻り値

int: レイヤー上のアイテム/コンテナの serial、またはレイヤーが空/不明、番号が無効、またはモバイルがロードされていない場合は 0。これはbool やレイヤー番号ではありません。

<a name="uo-objatlayerex-動作"></a>
### 動作

- 読み取りはローカルで、ターゲット、購入、コンテナーのオープン、およびネットワーク要求はありません。
- 範囲 1..29 がチェックされます。不適切な文字列パラメータを変換すると、エラーが発生する可能性があります。任意のレイヤー名を数値の代わりに渡さないでください。
- 文字列レイヤー名を持つカスタム キャラクターには、別の UO.ObjAtLayer が使用できます。レイヤーを、静的インデックスまたはガンプ座標である world Z と混同しないでください。

<a name="uo-objatlayerex-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-objatlayerex-1ストアコンテナを受け取り製品をリストする---直接スクリプト"></a>
#### 1。ストアコンテナを受け取り、製品をリストする - 直接スクリプト

**引数と実行の流れ：**

- LayerType=26; PlayerID=ベンダー;ショップ — serial コンテナ。 GetContent の場合、レイヤー番号ではなくショップが渡されます。
- 配列には、0 から1 を引いた長さまでインデックスが付けられます。各要素は serial です。空の配列は、ロードされた即時要素がないことを意味します。購入は履行されません。

```csharp
var vendor = UO.GetSerial("lasttarget");
if (Truth(vendor == "0x00000000"))
{
    UO.Print("Vendor not selected");
    return null;
}
var shop = UO.ObjAtLayerEx(26, vendor);
if (Truth(shop == 0))
{
    UO.Print("ShopBuyRestock container is not loaded");
    return null;
}
UO.Print("Shop container ID: " + Convert.ToString(shop));
var items = UO.GetContent(shop);
var i = 0;
while (Truth(i < ArrayLength(items)))
{
    var item = items[i];
    UO.Print(UO.GetName(item) + " | ID: " + Convert.ToString(item));
    UO.Print("Graphic: " + Convert.ToString(UO.GetType(item)));
    i = i + 1;
}
UO.Print("Loaded entries: " + Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-objatlayerex-2希望のgraphicの商品を選択し個数をカウントします---スクリプト機能"></a>
#### 2。希望のgraphicの商品を選択し、個数をカウントします - スクリプト機能

**引数と実行の流れ：**

- wantedTypeはgraphic、アイテムは個別アイテムのIDです。 stacks はレコード/スタックをカウントします。単位はそれらの数値を加算します。
- これはすでに受け取った数量の読み取り値であり、将来の購入によって保証される残高ではありません。ここでは価格の指定はありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var vendor = UO.GetSerial("lasttarget");
    if (Truth(vendor == "0x00000000"))
    {
        UO.Print("Vendor not selected");
        return null;
    }

    var shop = UO.ObjAtLayerEx(26, vendor);
    if (Truth(shop == 0))
    {
        UO.Print("Shop layer is not loaded");
        return null;
    }

    var wantedType = 0x1766;
    var stacks = 0;
    var units = 0;
    var items = UO.GetContent(shop);
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        var item = items[i];
        if (Truth(UO.GetType(item) == wantedType))
        {
            stacks = stacks + 1;
            units = units + UO.GetQuantity(item);
        }

        i = i + 1;
    }

    UO.Print("Stacks: " + Convert.ToString(stacks) + " | Units: " + Convert.ToString(units));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-objatlayerex-3完全な手順を通じて-3-つの店舗レイヤーを比較---スクリプト-クラス"></a>
#### 3。完全な手順を通じて 3 つの店舗レイヤーを比較 - スクリプト クラス

**引数と実行の流れ：**

- ShowVendorLayer は完全に宣言されます。ベンダー - ID NPC、layerNumber - 26/27/28、キャプション - 署名のみ。
- コンテナはクライアントにとって未知である可能性があります。 0 は GetContent の前にチェックされます。明示的な GetContent(0) は、地上にあるアイテムを要求することを意味しますが、ここでは必要ありません。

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
        var vendor = UO.GetSerial("lasttarget");
        if (Truth(vendor == "0x00000000"))
        {
            UO.Print("Vendor not selected");
            return null;
        }

        ShowVendorLayer(vendor, 26, "ShopBuyRestock / Rstk");
        ShowVendorLayer(vendor, 27, "ShopBuy / NRstk");
        ShowVendorLayer(vendor, 28, "ShopSell / Sell");
        return null;
    }

    void ShowVendorLayer(dynamic vendor, dynamic layerNumber, dynamic caption)
    {
        var container = UO.ObjAtLayerEx(layerNumber, vendor);
        if (Truth(container == 0))
        {
            UO.Print(caption + ": not loaded");
            return;
        }

        var items = UO.GetContent(container);
        UO.Print(caption + " | Container ID: " + Convert.ToString(container));
        UO.Print("Loaded entries: " + Convert.ToString(ArrayLength(items)));
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-paralyzed"></a>
## UO.Paralyzed

[Українська](UO-Topic-character-Part-3#uo-paralyzed) · [Русский](RU-UO-Topic-character-Part-3#uo-paralyzed) · [English](EN-UO-Topic-character-Part-3#uo-paralyzed) · [Deutsch](DE-UO-Topic-character-Part-3#uo-paralyzed) · [Français](FR-UO-Topic-character-Part-3#uo-paralyzed) · [Italiano](IT-UO-Topic-character-Part-3#uo-paralyzed) · [Español](ES-UO-Topic-character-Part-3#uo-paralyzed) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-paralyzed) · [日本語](JA-UO-Topic-character-Part-3#uo-paralyzed) · [한국어](KO-UO-Topic-character-Part-3#uo-paralyzed)

<a name="uo-paralyzed-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.Paralyzed();
int UO.Paralyzed(object? arg0);
```

クライアントが認識しているキャラクターの麻痺フラグを確認します。

<a name="uo-paralyzed-引数"></a>
### 引数

- `value` - オプションの serial/ID mobile: 数値、16 進文字列、self、lasttarget、またはその他の標準オブジェクト名または AddObject 名。これはgraphic/typeではありません。引数なしでは、self が使用されます。不明な名前は 0 で解決されています。ターゲットが開かない。

<a name="uo-paralyzed-戻り値"></a>
### 戻り値

数値フラグ int: 1 (条件が満たされた) - ロードされた mobile にはフラグ IsParalyzed があります。 0 (条件が満たされていない) - フラグなし、mobile 不明、削除済み、またはオブジェクトがアイテムです。これは麻痺の時間ではなく、0 の結果として動ける能力を保証するものではありません。

<a name="uo-paralyzed-動作"></a>
### 動作

- Paralyzed を使用して麻痺フラグを確認します。バリアント Is/Get、GetParalisa、Frozen、および GetLocked は同じフラグを読み取ります。
- このコマンドはローカル データのみを読み取ります。麻痺を適用または解除したり、麻痺が終了するのを待ったり、サーバーに更新リクエストを送信したりすることはありません。
- このコマンドの結果はタイプ int です: if (value != 0) または if (value == 0) を使用します。 true/false および C# の if (値) との直接比較は許可されません。値は数量や ID ではなく、フラグの意味を保持します。

<a name="uo-paralyzed-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-paralyzed-1-true---直接スクリプトで自分自身をテストしてください"></a>
#### 1。 true - 直接スクリプトで自分自身をテストしてください

**引数と実行の流れ：**

- 空の括弧は self を選択します。状態にはフラグの 1 つのスナップショットが保存されます。 true — 数値定数 1。
- false という結果は、壁、スタミナ不足、またはその他の停止理由を排除するものではありません。

```csharp
var state = UO.Paralyzed();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-paralyzed-2選択されたチェックmobile---スクリプト関数"></a>
#### 2。選択されたチェックmobile - スクリプト関数

**引数と実行の流れ：**

- target には、最後のターゲットの 16 進文字列 serial が格納されます。 IsNpc は、プレーヤーを含むロードされた mobile であることを確認します。
- 引数を指定したコマンドはターゲットを読み取ります。彼女は新しいキャラクターを選択したり、lasttarget を変更したりしません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.Paralyzed(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-paralyzed-3麻痺が解除されるまでの待ち時間を制限---シナリオクラス"></a>
#### 3。麻痺が解除されるまでの待ち時間を制限 - シナリオクラス

**引数と実行の流れ：**

- 10 の一時停止時間は 100 ミリ秒以内です。引数のない各呼び出しは、self を再度読み取ります。
- ループの後、self の存在が個別にチェックされます。これはコマンドの実行に加えて約 1 秒間の観察であり、麻痺の解除を保証するものではありません。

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
        var attempts = 0;
        while (Truth(Truth(UO.Paralyzed()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.Paralyzed()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-physicalresist"></a>
## UO.PhysicalResist

[Українська](UO-Topic-character-Part-3#uo-physicalresist) · [Русский](RU-UO-Topic-character-Part-3#uo-physicalresist) · [English](EN-UO-Topic-character-Part-3#uo-physicalresist) · [Deutsch](DE-UO-Topic-character-Part-3#uo-physicalresist) · [Français](FR-UO-Topic-character-Part-3#uo-physicalresist) · [Italiano](IT-UO-Topic-character-Part-3#uo-physicalresist) · [Español](ES-UO-Topic-character-Part-3#uo-physicalresist) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-physicalresist) · [日本語](JA-UO-Topic-character-Part-3#uo-physicalresist) · [한국어](KO-UO-Topic-character-Part-3#uo-physicalresist)

<a name="uo-physicalresist-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.PhysicalResist();
```

現在のキャラクターの抵抗フィールド (物理的な鎧/抵抗) を読み取ります。

<a name="uo-physicalresist-引数"></a>
### 引数

パラメータはありません。

<a name="uo-physicalresist-戻り値"></a>
### 戻り値

int は、クライアント モデルの署名付きステータス値 -32768..32767 です。負の値は保持されます。 0 は、実際のレジスタンス、データの欠如、プレーヤーの紛失/破壊である可能性があります。 GetResist は、不明なセレクターに対して 0 も与えます。 bool、ID、スキルや耐性の制限ではありません。 1 は成功ではなく、1 ポイントを意味します。

<a name="uo-physicalresist-動作"></a>
### 動作

- このコマンドには引数はかかりません。上記の正確な署名を使用してください。
- 現在の Player が存在し、破棄されていない場合、ゲーム スレッドの読み取りには Player.PhysicalResistance がかかります。それ以外の場合は、0。装備はソートされず、ボーナスは再計算されず、ステータスは要求されず、更新を待つこともありません。現在のゴーストは破壊されたプレイヤーと同等ではありません。
- PhysicalResistance - サーバー アーマー/ステータス フィールド: クラシック サーバーはアーマー レーティングを送信でき、耐性のあるルールは物理耐性を送信できます。 API は一方から他方への変換を行わず、ダメージ軽減のパーセンテージを計算しません。 Armor と物理エイリアスは同じフィールドを読み取ります。
- CharacterStatus は、名前、健康状態、自身の特性を変更する前に必要な本体をチェックし、各抵抗ワードを符号付き Int16 に変換します。トリミングされた必須ボディは以前のデータを変更しません。オプションの末尾 type 6 も同じルールを保持します。抵抗コマンドはそこから最大制限を読み取りません。
- 呼び出しごとに、ローカル データが新たに読み取られます。変数にはスナップショットが保存されます。個々の読み取りは異なるサーバー更新を受信する場合があります。ゼロ以外の結果は接続をテストしません。ゼロには値を指定することも、データを指定しないこともできます。
- RegisterCharacterGetterAliases は、欠落している引数なしの関数とフィールドのインライン名を追加します。既存の互換性ブランチは同じブリッジ フィールドを読み取ります。名前の大文字と小文字は重要ではありません。括弧のない組み込み関数は、変数によってオーバーライドされない場合、再度読み取られます。

<a name="uo-physicalresist-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-physicalresist-1保存された値を印刷---直接スクリプト"></a>
#### 1。保存された値を印刷 - 直接スクリプト

**引数と実行の流れ：**

- value には 1 回の呼び出しの結果が格納されます。 Convert.ToString はログの数値をフォーマットします。議論はありません。自分の文字を読み取ることができます。

```csharp
var value = UO.PhysicalResist();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="uo-physicalresist-2-2-つの画像を比較---スクリプト関数"></a>
#### 2。 2 つの画像を比較 - スクリプト関数

**引数と実行の流れ：**

- 前後の間には UO.Wait(500) ミリ秒があります。差がマイナスになることもあります。中間更新が失われる可能性があります。一時停止は例を指しており、遅延 API ではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PhysicalResist();
    await Delay(500);
    var after = UO.PhysicalResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-physicalresist-3完全な最小抵抗テスト関数---スクリプト-クラス"></a>
#### 3。完全な最小抵抗テスト関数 - スクリプト クラス

**引数と実行の流れ：**

- minimum=50 は要件の一例であり、クライアントの制限ではありません。 ResistanceAtLeast は、見つからないプレーヤーを拒否し、値を 1 つ読み取り、値 >= 最小値の場合は bool: true または false を返します。抵抗自体はboolではありません。関数は以下で完全に宣言されています。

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.PhysicalResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-poison"></a>
## UO.Poison

[Українська](UO-Topic-character-Part-3#uo-poison) · [Русский](RU-UO-Topic-character-Part-3#uo-poison) · [English](EN-UO-Topic-character-Part-3#uo-poison) · [Deutsch](DE-UO-Topic-character-Part-3#uo-poison) · [Français](FR-UO-Topic-character-Part-3#uo-poison) · [Italiano](IT-UO-Topic-character-Part-3#uo-poison) · [Español](ES-UO-Topic-character-Part-3#uo-poison) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-poison) · [日本語](JA-UO-Topic-character-Part-3#uo-poison) · [한국어](KO-UO-Topic-character-Part-3#uo-poison)

<a name="uo-poison-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.Poison();
void UO.Poison(object? arg0);
```

必要に応じて、特定のターゲットに毒スキルを使用します。

<a name="uo-poison-引数"></a>
### 引数

- `target` - オプションの serial/ターゲットエイリアス。引数はありません - UseSkill(「中毒」) のみ。引数付き - UseSkillAtTarget(「中毒」、ターゲット)。

<a name="uo-poison-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-poison-動作"></a>
### 動作

- 登録されているレガシーコマンドは、毒耐性や毒ステータスのゲッターではありません。ブランチはスキルを召喚し、1/0を破棄します。
- ターゲットのあるフォームでは、UseSkillAtTarget はポジティブな serial をチェックし、スキルを要求する前にターゲットを準備します。スキルが受け入れられなかった場合、ターゲットはキャンセルされます。サーバーによるターゲットの汚染は保証されません。

<a name="uo-poison-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-poison-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 必要に応じて、特定のターゲットに毒スキルを使用します。

```csharp
UO.Poison();
```

<a name="uo-poison-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- 登録されているレガシーコマンドは、毒耐性や毒ステータスのゲッターではありません。ブランチはスキルを召喚し、1/0を破棄します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.Poison("lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-poison-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- ターゲットのあるフォームでは、UseSkillAtTarget はポジティブな serial をチェックし、スキルを要求する前にターゲットを準備します。スキルが受け入れられなかった場合、ターゲットはキャンセルされます。サーバーによるターゲットの汚染は保証されません。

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.Poison(id);
            UO.Print(UO.Waiting());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-poisonresist"></a>
## UO.PoisonResist

[Українська](UO-Topic-character-Part-3#uo-poisonresist) · [Русский](RU-UO-Topic-character-Part-3#uo-poisonresist) · [English](EN-UO-Topic-character-Part-3#uo-poisonresist) · [Deutsch](DE-UO-Topic-character-Part-3#uo-poisonresist) · [Français](FR-UO-Topic-character-Part-3#uo-poisonresist) · [Italiano](IT-UO-Topic-character-Part-3#uo-poisonresist) · [Español](ES-UO-Topic-character-Part-3#uo-poisonresist) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-poisonresist) · [日本語](JA-UO-Topic-character-Part-3#uo-poisonresist) · [한국어](KO-UO-Topic-character-Part-3#uo-poisonresist)

<a name="uo-poisonresist-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.PoisonResist();
```

現在のキャラクターの抵抗フィールド「毒」を読み取ります。

<a name="uo-poisonresist-引数"></a>
### 引数

パラメータはありません。

<a name="uo-poisonresist-戻り値"></a>
### 戻り値

int は、クライアント モデルの署名付きステータス値 -32768..32767 です。負の値は保持されます。 0 は、実際のレジスタンス、データの欠如、プレーヤーの紛失/破壊である可能性があります。 GetResist は、不明なセレクターに対して 0 も与えます。 bool、ID、スキルや耐性の制限ではありません。 1 は成功ではなく、1 ポイントを意味します。

<a name="uo-poisonresist-動作"></a>
### 動作

- このコマンドには引数はかかりません。上記の正確な署名を使用してください。
- 現在の Player が存在し、破棄されていない場合、ゲーム スレッドの読み取りには Player.PoisonResistance がかかります。それ以外の場合は、0。装備はソートされず、ボーナスは再計算されず、ステータスは要求されず、更新を待つこともありません。現在のゴーストは破壊されたプレイヤーと同等ではありません。
- 要素フィールドは拡張 CharacterStatus (0x11)、type >= 4 になります。コマンド自体はサーバー エポックをチェックしません。これらのフィールドのないコンパクト/古いステータスは、以前のキャッシュを残します。新しいプレーヤーは最初は 0 です。毒耐性は Poisoned フラグではありません。また、これは Resisting Spells スキルでもありません。
- CharacterStatus は、名前、健康状態、自身の特性を変更する前に必要な本体をチェックし、各抵抗ワードを符号付き Int16 に変換します。トリミングされた必須ボディは以前のデータを変更しません。オプションの末尾 type 6 も同じルールを保持します。抵抗コマンドはそこから最大制限を読み取りません。
- 呼び出しごとに、ローカル データが新たに読み取られます。変数にはスナップショットが保存されます。個々の読み取りは異なるサーバー更新を受信する場合があります。ゼロ以外の結果は接続をテストしません。ゼロには値を指定することも、データを指定しないこともできます。
- RegisterCharacterGetterAliases は、欠落している引数なしの関数とフィールドのインライン名を追加します。既存の互換性ブランチは同じブリッジ フィールドを読み取ります。名前の大文字と小文字は重要ではありません。括弧のない組み込み関数は、変数によってオーバーライドされない場合、再度読み取られます。

<a name="uo-poisonresist-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-poisonresist-1保存された値を印刷---直接スクリプト"></a>
#### 1。保存された値を印刷 - 直接スクリプト

**引数と実行の流れ：**

- value には 1 回の呼び出しの結果が格納されます。 Convert.ToString はログの数値をフォーマットします。議論はありません。自分の文字を読み取ることができます。

```csharp
var value = UO.PoisonResist();
UO.Print("PoisonResistance: " + Convert.ToString(value));
```

<a name="uo-poisonresist-2-2-つの画像を比較---スクリプト関数"></a>
#### 2。 2 つの画像を比較 - スクリプト関数

**引数と実行の流れ：**

- 前後の間には UO.Wait(500) ミリ秒があります。差がマイナスになることもあります。中間更新が失われる可能性があります。一時停止は例を指しており、遅延 API ではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PoisonResist();
    await Delay(500);
    var after = UO.PoisonResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-poisonresist-3完全な最小抵抗テスト関数---スクリプト-クラス"></a>
#### 3。完全な最小抵抗テスト関数 - スクリプト クラス

**引数と実行の流れ：**

- minimum=50 は要件の一例であり、クライアントの制限ではありません。 ResistanceAtLeast は、見つからないプレーヤーを拒否し、値を 1 つ読み取り、値 >= 最小値の場合は bool: true または false を返します。抵抗自体はboolではありません。関数は以下で完全に宣言されています。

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.PoisonResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-poisoned"></a>
## UO.Poisoned

[Українська](UO-Topic-character-Part-3#uo-poisoned) · [Русский](RU-UO-Topic-character-Part-3#uo-poisoned) · [English](EN-UO-Topic-character-Part-3#uo-poisoned) · [Deutsch](DE-UO-Topic-character-Part-3#uo-poisoned) · [Français](FR-UO-Topic-character-Part-3#uo-poisoned) · [Italiano](IT-UO-Topic-character-Part-3#uo-poisoned) · [Español](ES-UO-Topic-character-Part-3#uo-poisoned) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-poisoned) · [日本語](JA-UO-Topic-character-Part-3#uo-poisoned) · [한국어](KO-UO-Topic-character-Part-3#uo-poisoned)

<a name="uo-poisoned-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.Poisoned();
int UO.Poisoned(object? arg0);
```

キャラクターの毒状態をチェックします。

<a name="uo-poisoned-引数"></a>
### 引数

- `id` — 次の形式のオプションのオブジェクト: 数値/16 進文字列による serial、self、lasttarget、または登録名 AddObject。これはtypeではありません。引数なしでselfをお読みください。フォームによっては不明なテキストがあると変換エラーが発生します。電話をかける前に名前を確認してください。

<a name="uo-poisoned-戻り値"></a>
### 戻り値

数値フラグ int: 1 (条件が満たされた)、0 (条件が満たされていない)。これは数値フラグです: C# チェック結果 != 0 または結果 == 0。 int と true/false の直接比較、および if (結果) は許可されません。 1 - mobile には IsPoisoned があり、0 にはフラグがないか、mobile がありません。毒度や残り時間は返されません。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

<a name="uo-poisoned-動作"></a>
### 動作

- ローカル モデルを読み取ります。ターゲットを開いたり、ステータスを要求したり、フラグを変更したり、パケットを送信したりしません。破壊されたオブジェクトは、エントリが辞書から削除される前であっても、紛失したものとみなされます。
- 結果は別の読み物になります。 Exists と次の挑戦の間に世界は変わるかもしれません。複数のクエリはアトミック スナップショットを形成しません。
- Poisoned/Flying では、プロトコルのバージョンが考慮されます。7.0.0.0 までは、0x04 ビットはポイズンを意味します。 7.0.0.0で始まるのは飛行を意味し、毒は別に保管されます。フライトはZから計算されません。

<a name="uo-poisoned-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-poisoned-1自分の状態を確認する---直接スクリプト"></a>
#### 1。自分の状態を確認する - 直接スクリプト

**引数と実行の流れ：**

- 空の括弧は self となります。 active は結果を 1 回保存します。 true と false は 2 つのブランチを定義します。 Print はメッセージの例のみを表示します。

```csharp
var active = UO.Poisoned();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-poisoned-2選択されたオブジェクトと全機能-readstate---スクリプト機能"></a>
#### 2。選択されたオブジェクトと全機能 ReadState - スクリプト機能

**引数と実行の流れ：**

- lasttarget - 以前に選択したオブジェクト。 Exists は、その存在をチェックします。 obj は唯一のパラメータ ReadState です。この関数はコマンドの結果を変更せずに返します。その定義はコピーされたコードに含まれています。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.Poisoned(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-poisoned-3-05-秒後の変化に注目してください---スクリプト-クラス"></a>
#### 3。 0.5 秒後の変化に注目してください - スクリプト クラス

**引数と実行の流れ：**

- 引数なしの 2 つの呼び出しは、self を読み取り、UO.Wait(500) は 500 ミリ秒を設定します。 2 つの画像を比較します。中間の遷移はスキップされる場合があります。終わりのない待ち時間はありません。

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
        var before = UO.Poisoned();
        await Delay(500);
        var after = UO.Poisoned();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-race"></a>
## UO.Race

[Українська](UO-Topic-character-Part-3#uo-race) · [Русский](RU-UO-Topic-character-Part-3#uo-race) · [English](EN-UO-Topic-character-Part-3#uo-race) · [Deutsch](DE-UO-Topic-character-Part-3#uo-race) · [Français](FR-UO-Topic-character-Part-3#uo-race) · [Italiano](IT-UO-Topic-character-Part-3#uo-race) · [Español](ES-UO-Topic-character-Part-3#uo-race) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-race) · [日本語](JA-UO-Topic-character-Part-3#uo-race) · [한국어](KO-UO-Topic-character-Part-3#uo-race)

<a name="uo-race-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.Race();
```

クライアントモデルからキャラクターの種族を読み取ります。

<a name="uo-race-引数"></a>
### 引数

パラメータはありません。

<a name="uo-race-戻り値"></a>
### 戻り値

int — クライアントモデルに応じて、1=人間、2=エルフ、3=ガーゴイル。 0 はキャラクターがロードされていないことを意味します。 body/graphic ではなく、serial でもありません。

<a name="uo-race-動作"></a>
### 動作

- 受信済みのローカルデータを読み込みます。このリクエストはステータスをオープンせず、サーバーに更新の送信を強制しません。死亡、マップの遷移、またはオブジェクトの削除後、2 つの呼び出しの間で値が変化する可能性があります。
- これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

<a name="uo-race-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-race-1キャラクターの現在の値を表示---直接スクリプト"></a>
#### 1。キャラクターの現在の値を表示 - 直接スクリプト

**引数と実行の流れ：**

- 引数なしの呼び出しは、self を参照します。キャラクターの種族はvalueに格納されます。
- Convert.ToString は出力する数値を変換するもので、結果の意味は変わりません。

```csharp
var value = UO.Race();
UO.Print("Race: " + Convert.ToString(value));
```

<a name="uo-race-2アプリケーション検証での値の使用---スクリプト関数"></a>
#### 2。アプリケーション検証での値の使用 - スクリプト関数

**引数と実行の流れ：**

- 値は引数なしで 1 回読み取られます。表示される計算や条件にはキャラクターの種族が使用されます。
- 数値しきい値はスクリプト条件の例であり、新しいクライアントの制限ではありません。このフィールドには、上記のサーバー単位と制限が格納されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.Race();
    if (Truth(value == 3))
    {
        UO.Print("Player race is gargoyle");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-race-3変化を-1-秒で監視する---スクリプト-クラス"></a>
#### 3。変化を 1 秒で監視する - スクリプト クラス

**引数と実行の流れ：**

- 引数なしの両方の呼び出しは、現在の値を読み取ります。 UO.Wait(1000) はショット間にミリ秒単位の一時停止を与えます。
- 比較した変更点: キャラクターの種族。例は世界を変えることはなく、無限に待つこともありません。この 1 秒以内のイベントは見逃される可能性があります。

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
        var before = UO.Race();
        await Delay(1000);
        var after = UO.Race();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-removeearrings"></a>
## UO.RemoveEarrings

[Українська](UO-Topic-character-Part-3#uo-removeearrings) · [Русский](RU-UO-Topic-character-Part-3#uo-removeearrings) · [English](EN-UO-Topic-character-Part-3#uo-removeearrings) · [Deutsch](DE-UO-Topic-character-Part-3#uo-removeearrings) · [Français](FR-UO-Topic-character-Part-3#uo-removeearrings) · [Italiano](IT-UO-Topic-character-Part-3#uo-removeearrings) · [Español](ES-UO-Topic-character-Part-3#uo-removeearrings) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-removeearrings) · [日本語](JA-UO-Topic-character-Part-3#uo-removeearrings) · [한국어](KO-UO-Topic-character-Part-3#uo-removeearrings)

<a name="uo-removeearrings-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.RemoveEarrings();
```

Ear レイヤーからのアイテムの削除を要求します。

<a name="uo-removeearrings-引数"></a>
### 引数

パラメータはありません。

<a name="uo-removeearrings-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-removeearrings-動作"></a>
### 動作

- ExecuteLegacyManualAlias は Unequip(「Ear」) を呼び出します。 ConvertLayer は数値レイヤー、ブリッジを選択します。 Unequip はバックパックへの転送を要求します。
- 従来のコマンドの内部 Unequip (1/0) の結果は破棄されます。別の回線で電話してください。アイテム/バックパックがない場合、リクエストは実行されない場合があります。呼び出し後のObjAtLayer チェックでは、ローカル状態のみが読み取られます。

<a name="uo-removeearrings-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-removeearrings-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- Ear レイヤーからのアイテムの削除を要求します。

```csharp
UO.RemoveEarrings();
```

<a name="uo-removeearrings-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- ExecuteLegacyManualAlias は Unequip(「Ear」) を呼び出します。 ConvertLayer は数値レイヤー、ブリッジを選択します。 Unequip はバックパックへの転送を要求します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ObjAtLayer("Ear"));
    UO.RemoveEarrings();
    return null;
}
```

<a name="uo-removeearrings-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 従来のコマンドの内部 Unequip (1/0) の結果は破棄されます。別の回線で電話してください。アイテム/バックパックがない場合、リクエストは実行されない場合があります。呼び出し後のObjAtLayer チェックでは、ローカル状態のみが読み取られます。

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
        UO.RemoveEarrings();
        UO.Wait(500);
        UO.Print(UO.ObjAtLayer("Ear"));
        return null;
    }
}
```

---

<a name="uo-removehat"></a>
## UO.RemoveHat

[Українська](UO-Topic-character-Part-3#uo-removehat) · [Русский](RU-UO-Topic-character-Part-3#uo-removehat) · [English](EN-UO-Topic-character-Part-3#uo-removehat) · [Deutsch](DE-UO-Topic-character-Part-3#uo-removehat) · [Français](FR-UO-Topic-character-Part-3#uo-removehat) · [Italiano](IT-UO-Topic-character-Part-3#uo-removehat) · [Español](ES-UO-Topic-character-Part-3#uo-removehat) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-removehat) · [日本語](JA-UO-Topic-character-Part-3#uo-removehat) · [한국어](KO-UO-Topic-character-Part-3#uo-removehat)

<a name="uo-removehat-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.RemoveHat();
```

Hat レイヤーからの項目の削除を要求します。

<a name="uo-removehat-引数"></a>
### 引数

パラメータはありません。

<a name="uo-removehat-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-removehat-動作"></a>
### 動作

- ExecuteLegacyManualAlias は Unequip(「ハット」) を呼び出します。 ConvertLayer は数値レイヤー、ブリッジを選択します。 Unequip はバックパックへの転送を要求します。
- 従来のコマンドの内部 Unequip (1/0) の結果は破棄されます。別の回線で電話してください。アイテム/バックパックがない場合、リクエストは実行されない場合があります。呼び出し後のObjAtLayer チェックでは、ローカル状態のみが読み取られます。

<a name="uo-removehat-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-removehat-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- Hat レイヤーからの項目の削除を要求します。

```csharp
UO.RemoveHat();
```

<a name="uo-removehat-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- ExecuteLegacyManualAlias は Unequip(「ハット」) を呼び出します。 ConvertLayer は数値レイヤー、ブリッジを選択します。 Unequip はバックパックへの転送を要求します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ObjAtLayer("Hat"));
    UO.RemoveHat();
    return null;
}
```

<a name="uo-removehat-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 従来のコマンドの内部 Unequip (1/0) の結果は破棄されます。別の回線で電話してください。アイテム/バックパックがない場合、リクエストは実行されない場合があります。呼び出し後のObjAtLayer チェックでは、ローカル状態のみが読み取られます。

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
        UO.RemoveHat();
        UO.Wait(500);
        UO.Print(UO.ObjAtLayer("Hat"));
        return null;
    }
}
```

---

<a name="uo-removeneckless"></a>
## UO.RemoveNeckless

[Українська](UO-Topic-character-Part-3#uo-removeneckless) · [Русский](RU-UO-Topic-character-Part-3#uo-removeneckless) · [English](EN-UO-Topic-character-Part-3#uo-removeneckless) · [Deutsch](DE-UO-Topic-character-Part-3#uo-removeneckless) · [Français](FR-UO-Topic-character-Part-3#uo-removeneckless) · [Italiano](IT-UO-Topic-character-Part-3#uo-removeneckless) · [Español](ES-UO-Topic-character-Part-3#uo-removeneckless) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-removeneckless) · [日本語](JA-UO-Topic-character-Part-3#uo-removeneckless) · [한국어](KO-UO-Topic-character-Part-3#uo-removeneckless)

<a name="uo-removeneckless-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.RemoveNeckless();
```

ネックレイヤーからアイテムを削除するようリクエストします。

<a name="uo-removeneckless-引数"></a>
### 引数

パラメータはありません。

<a name="uo-removeneckless-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-removeneckless-動作"></a>
### 動作

- ExecuteLegacyManualAlias は Unequip(「ネック」) を呼び出します。 ConvertLayer は数値レイヤー、ブリッジを選択します。 Unequip はバックパックへの転送を要求します。
- 従来のコマンドの内部 Unequip (1/0) の結果は破棄されます。別の回線で電話してください。アイテム/バックパックがない場合、リクエストは実行されない場合があります。呼び出し後のObjAtLayer チェックでは、ローカル状態のみが読み取られます。

<a name="uo-removeneckless-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-removeneckless-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- ネックレイヤーからアイテムを削除するようリクエストします。

```csharp
UO.RemoveNeckless();
```

<a name="uo-removeneckless-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- ExecuteLegacyManualAlias は Unequip(「ネック」) を呼び出します。 ConvertLayer は数値レイヤー、ブリッジを選択します。 Unequip はバックパックへの転送を要求します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ObjAtLayer("Neck"));
    UO.RemoveNeckless();
    return null;
}
```

<a name="uo-removeneckless-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 従来のコマンドの内部 Unequip (1/0) の結果は破棄されます。別の回線で電話してください。アイテム/バックパックがない場合、リクエストは実行されない場合があります。呼び出し後のObjAtLayer チェックでは、ローカル状態のみが読み取られます。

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
        UO.RemoveNeckless();
        UO.Wait(500);
        UO.Print(UO.ObjAtLayer("Neck"));
        return null;
    }
}
```

---

<a name="uo-removering"></a>
## UO.RemoveRing

[Українська](UO-Topic-character-Part-3#uo-removering) · [Русский](RU-UO-Topic-character-Part-3#uo-removering) · [English](EN-UO-Topic-character-Part-3#uo-removering) · [Deutsch](DE-UO-Topic-character-Part-3#uo-removering) · [Français](FR-UO-Topic-character-Part-3#uo-removering) · [Italiano](IT-UO-Topic-character-Part-3#uo-removering) · [Español](ES-UO-Topic-character-Part-3#uo-removering) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-removering) · [日本語](JA-UO-Topic-character-Part-3#uo-removering) · [한국어](KO-UO-Topic-character-Part-3#uo-removering)

<a name="uo-removering-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.RemoveRing();
```

リングレイヤーからの項目の削除を要求します。

<a name="uo-removering-引数"></a>
### 引数

パラメータはありません。

<a name="uo-removering-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-removering-動作"></a>
### 動作

- ExecuteLegacyManualAlias は Unequip(「呼び出し音」) を呼び出します。 ConvertLayer は数値レイヤー、ブリッジを選択します。 Unequip はバックパックへの転送を要求します。
- 従来のコマンドの内部 Unequip (1/0) の結果は破棄されます。別の回線で電話してください。アイテム/バックパックがない場合、リクエストは実行されない場合があります。呼び出し後のObjAtLayer チェックでは、ローカル状態のみが読み取られます。

<a name="uo-removering-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-removering-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- リングレイヤーからの項目の削除を要求します。

```csharp
UO.RemoveRing();
```

<a name="uo-removering-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- ExecuteLegacyManualAlias は Unequip(「呼び出し音」) を呼び出します。 ConvertLayer は数値レイヤー、ブリッジを選択します。 Unequip はバックパックへの転送を要求します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ObjAtLayer("Ring"));
    UO.RemoveRing();
    return null;
}
```

<a name="uo-removering-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 従来のコマンドの内部 Unequip (1/0) の結果は破棄されます。別の回線で電話してください。アイテム/バックパックがない場合、リクエストは実行されない場合があります。呼び出し後のObjAtLayer チェックでは、ローカル状態のみが読み取られます。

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
        UO.RemoveRing();
        UO.Wait(500);
        UO.Print(UO.ObjAtLayer("Ring"));
        return null;
    }
}
```

---

<a name="uo-requeststats"></a>
## UO.RequestStats

[Українська](UO-Topic-character-Part-3#uo-requeststats) · [Русский](RU-UO-Topic-character-Part-3#uo-requeststats) · [English](EN-UO-Topic-character-Part-3#uo-requeststats) · [Deutsch](DE-UO-Topic-character-Part-3#uo-requeststats) · [Français](FR-UO-Topic-character-Part-3#uo-requeststats) · [Italiano](IT-UO-Topic-character-Part-3#uo-requeststats) · [Español](ES-UO-Topic-character-Part-3#uo-requeststats) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-requeststats) · [日本語](JA-UO-Topic-character-Part-3#uo-requeststats) · [한국어](KO-UO-Topic-character-Part-3#uo-requeststats)

<a name="uo-requeststats-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.RequestStats(object? arg0);
```

serialでキャラクターのステータスをリクエストします。

<a name="uo-requeststats-引数"></a>
### 引数

- `id` — シリアル/ID オブジェクト: int、数値/16 進文字列、または確立されたエイリアス (例: "lasttarget")。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `ObjID` — シリアル/ID オブジェクト: int、数値/16 進文字列、または確立されたエイリアス (例: "lasttarget")。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `serialOrName` — シリアル/ID オブジェクト: int、数値/16 進文字列、または確立されたエイリアス (例: "lasttarget")。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。

<a name="uo-requeststats-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-requeststats-動作"></a>
### 動作

- RequestStats は RequestMobileStatus(_world、serial、true) を呼び出します。この呼び出しは特性の配列を返さず、応答を待ちません。 GetHP/GetStr の後にローカル モデルを読み取ります。
- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

<a name="uo-requeststats-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-requeststats-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- serialでキャラクターのステータスをリクエストします。

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RequestStats(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-requeststats-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- RequestStats は RequestMobileStatus(_world、serial、true) を呼び出します。この呼び出しは特性の配列を返さず、応答を待ちません。 GetHP/GetStr の後にローカル モデルを読み取ります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.RequestStats(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-requeststats-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.RequestStats(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-resistcold"></a>
## UO.ResistCold

[Українська](UO-Topic-character-Part-3#uo-resistcold) · [Русский](RU-UO-Topic-character-Part-3#uo-resistcold) · [English](EN-UO-Topic-character-Part-3#uo-resistcold) · [Deutsch](DE-UO-Topic-character-Part-3#uo-resistcold) · [Français](FR-UO-Topic-character-Part-3#uo-resistcold) · [Italiano](IT-UO-Topic-character-Part-3#uo-resistcold) · [Español](ES-UO-Topic-character-Part-3#uo-resistcold) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-resistcold) · [日本語](JA-UO-Topic-character-Part-3#uo-resistcold) · [한국어](KO-UO-Topic-character-Part-3#uo-resistcold)

<a name="uo-resistcold-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.ResistCold();
```

現在のキャラクターの抵抗フィールド「冷気」を読み取ります。

<a name="uo-resistcold-引数"></a>
### 引数

パラメータはありません。

<a name="uo-resistcold-戻り値"></a>
### 戻り値

int は、クライアント モデルの署名付きステータス値 -32768..32767 です。負の値は保持されます。 0 は、実際のレジスタンス、データの欠如、プレーヤーの紛失/破壊である可能性があります。 GetResist は、不明なセレクターに対して 0 も与えます。 bool、ID、スキルや耐性の制限ではありません。 1 は成功ではなく、1 ポイントを意味します。

<a name="uo-resistcold-動作"></a>
### 動作

- このコマンドには引数はかかりません。上記の正確な署名を使用してください。
- 現在の Player が存在し、破棄されていない場合、ゲーム スレッドの読み取りには Player.ColdResistance がかかります。それ以外の場合は、0。装備はソートされず、ボーナスは再計算されず、ステータスは要求されず、更新を待つこともありません。現在のゴーストは破壊されたプレイヤーと同等ではありません。
- 要素フィールドは拡張 CharacterStatus (0x11)、type >= 4 になります。コマンド自体はサーバー エポックをチェックしません。これらのフィールドのないコンパクト/古いステータスは、以前のキャッシュを残します。新しいプレーヤーは最初は 0 です。毒耐性は Poisoned フラグではありません。また、これは Resisting Spells スキルでもありません。
- CharacterStatus は、名前、健康状態、自身の特性を変更する前に必要な本体をチェックし、各抵抗ワードを符号付き Int16 に変換します。トリミングされた必須ボディは以前のデータを変更しません。オプションの末尾 type 6 も同じルールを保持します。抵抗コマンドはそこから最大制限を読み取りません。
- 呼び出しごとに、ローカル データが新たに読み取られます。変数にはスナップショットが保存されます。個々の読み取りは異なるサーバー更新を受信する場合があります。ゼロ以外の結果は接続をテストしません。ゼロには値を指定することも、データを指定しないこともできます。
- RegisterCharacterGetterAliases は、欠落している引数なしの関数とフィールドのインライン名を追加します。既存の互換性ブランチは同じブリッジ フィールドを読み取ります。名前の大文字と小文字は重要ではありません。括弧のない組み込み関数は、変数によってオーバーライドされない場合、再度読み取られます。

<a name="uo-resistcold-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-resistcold-1保存された値を印刷---直接スクリプト"></a>
#### 1。保存された値を印刷 - 直接スクリプト

**引数と実行の流れ：**

- value には 1 回の呼び出しの結果が格納されます。 Convert.ToString はログの数値をフォーマットします。議論はありません。自分の文字を読み取ることができます。

```csharp
var value = UO.ResistCold();
UO.Print("ColdResistance: " + Convert.ToString(value));
```

<a name="uo-resistcold-2-2-つの画像を比較---スクリプト関数"></a>
#### 2。 2 つの画像を比較 - スクリプト関数

**引数と実行の流れ：**

- 前後の間には UO.Wait(500) ミリ秒があります。差がマイナスになることもあります。中間更新が失われる可能性があります。一時停止は例を指しており、遅延 API ではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.ResistCold();
    await Delay(500);
    var after = UO.ResistCold();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-resistcold-3完全な最小抵抗テスト関数---スクリプト-クラス"></a>
#### 3。完全な最小抵抗テスト関数 - スクリプト クラス

**引数と実行の流れ：**

- minimum=50 は要件の一例であり、クライアントの制限ではありません。 ResistanceAtLeast は、見つからないプレーヤーを拒否し、値を 1 つ読み取り、値 >= 最小値の場合は bool: true または false を返します。抵抗自体はboolではありません。関数は以下で完全に宣言されています。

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.ResistCold();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-resistenergy"></a>
## UO.ResistEnergy

[Українська](UO-Topic-character-Part-3#uo-resistenergy) · [Русский](RU-UO-Topic-character-Part-3#uo-resistenergy) · [English](EN-UO-Topic-character-Part-3#uo-resistenergy) · [Deutsch](DE-UO-Topic-character-Part-3#uo-resistenergy) · [Français](FR-UO-Topic-character-Part-3#uo-resistenergy) · [Italiano](IT-UO-Topic-character-Part-3#uo-resistenergy) · [Español](ES-UO-Topic-character-Part-3#uo-resistenergy) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-resistenergy) · [日本語](JA-UO-Topic-character-Part-3#uo-resistenergy) · [한국어](KO-UO-Topic-character-Part-3#uo-resistenergy)

<a name="uo-resistenergy-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.ResistEnergy();
```

現在のキャラクターの抵抗フィールド、つまりエネルギーを読み取ります。

<a name="uo-resistenergy-引数"></a>
### 引数

パラメータはありません。

<a name="uo-resistenergy-戻り値"></a>
### 戻り値

int は、クライアント モデルの署名付きステータス値 -32768..32767 です。負の値は保持されます。 0 は、実際のレジスタンス、データの欠如、プレーヤーの紛失/破壊である可能性があります。 GetResist は、不明なセレクターに対して 0 も与えます。 bool、ID、スキルや耐性の制限ではありません。 1 は成功ではなく、1 ポイントを意味します。

<a name="uo-resistenergy-動作"></a>
### 動作

- このコマンドには引数はかかりません。上記の正確な署名を使用してください。
- 現在の Player が存在し、破棄されていない場合、ゲーム スレッドの読み取りには Player.EnergyResistance がかかります。それ以外の場合は、0。装備はソートされず、ボーナスは再計算されず、ステータスは要求されず、更新を待つこともありません。現在のゴーストは破壊されたプレイヤーと同等ではありません。
- 要素フィールドは拡張 CharacterStatus (0x11)、type >= 4 になります。コマンド自体はサーバー エポックをチェックしません。これらのフィールドのないコンパクト/古いステータスは、以前のキャッシュを残します。新しいプレーヤーは最初は 0 です。毒耐性は Poisoned フラグではありません。また、これは Resisting Spells スキルでもありません。
- CharacterStatus は、名前、健康状態、自身の特性を変更する前に必要な本体をチェックし、各抵抗ワードを符号付き Int16 に変換します。トリミングされた必須ボディは以前のデータを変更しません。オプションの末尾 type 6 も同じルールを保持します。抵抗コマンドはそこから最大制限を読み取りません。
- 呼び出しごとに、ローカル データが新たに読み取られます。変数にはスナップショットが保存されます。個々の読み取りは異なるサーバー更新を受信する場合があります。ゼロ以外の結果は接続をテストしません。ゼロには値を指定することも、データを指定しないこともできます。
- RegisterCharacterGetterAliases は、欠落している引数なしの関数とフィールドのインライン名を追加します。既存の互換性ブランチは同じブリッジ フィールドを読み取ります。名前の大文字と小文字は重要ではありません。括弧のない組み込み関数は、変数によってオーバーライドされない場合、再度読み取られます。

<a name="uo-resistenergy-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-resistenergy-1保存された値を印刷---直接スクリプト"></a>
#### 1。保存された値を印刷 - 直接スクリプト

**引数と実行の流れ：**

- value には 1 回の呼び出しの結果が格納されます。 Convert.ToString はログの数値をフォーマットします。議論はありません。自分の文字を読み取ることができます。

```csharp
var value = UO.ResistEnergy();
UO.Print("EnergyResistance: " + Convert.ToString(value));
```

<a name="uo-resistenergy-2-2-つの画像を比較---スクリプト関数"></a>
#### 2。 2 つの画像を比較 - スクリプト関数

**引数と実行の流れ：**

- 前後の間には UO.Wait(500) ミリ秒があります。差がマイナスになることもあります。中間更新が失われる可能性があります。一時停止は例を指しており、遅延 API ではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.ResistEnergy();
    await Delay(500);
    var after = UO.ResistEnergy();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-resistenergy-3完全な最小抵抗テスト関数---スクリプト-クラス"></a>
#### 3。完全な最小抵抗テスト関数 - スクリプト クラス

**引数と実行の流れ：**

- minimum=50 は要件の一例であり、クライアントの制限ではありません。 ResistanceAtLeast は、見つからないプレーヤーを拒否し、値を 1 つ読み取り、値 >= 最小値の場合は bool: true または false を返します。抵抗自体はboolではありません。関数は以下で完全に宣言されています。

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.ResistEnergy();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-resistfire"></a>
## UO.ResistFire

[Українська](UO-Topic-character-Part-3#uo-resistfire) · [Русский](RU-UO-Topic-character-Part-3#uo-resistfire) · [English](EN-UO-Topic-character-Part-3#uo-resistfire) · [Deutsch](DE-UO-Topic-character-Part-3#uo-resistfire) · [Français](FR-UO-Topic-character-Part-3#uo-resistfire) · [Italiano](IT-UO-Topic-character-Part-3#uo-resistfire) · [Español](ES-UO-Topic-character-Part-3#uo-resistfire) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-resistfire) · [日本語](JA-UO-Topic-character-Part-3#uo-resistfire) · [한국어](KO-UO-Topic-character-Part-3#uo-resistfire)

<a name="uo-resistfire-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.ResistFire();
```

現在のキャラクターの抵抗フィールド (火) を読み取ります。

<a name="uo-resistfire-引数"></a>
### 引数

パラメータはありません。

<a name="uo-resistfire-戻り値"></a>
### 戻り値

int は、クライアント モデルの署名付きステータス値 -32768..32767 です。負の値は保持されます。 0 は、実際のレジスタンス、データの欠如、プレーヤーの紛失/破壊である可能性があります。 GetResist は、不明なセレクターに対して 0 も与えます。 bool、ID、スキルや耐性の制限ではありません。 1 は成功ではなく、1 ポイントを意味します。

<a name="uo-resistfire-動作"></a>
### 動作

- このコマンドには引数はかかりません。上記の正確な署名を使用してください。
- 現在の Player が存在し、破棄されていない場合、ゲーム スレッドの読み取りには Player.FireResistance がかかります。それ以外の場合は、0。装備はソートされず、ボーナスは再計算されず、ステータスは要求されず、更新を待つこともありません。現在のゴーストは破壊されたプレイヤーと同等ではありません。
- 要素フィールドは拡張 CharacterStatus (0x11)、type >= 4 になります。コマンド自体はサーバー エポックをチェックしません。これらのフィールドのないコンパクト/古いステータスは、以前のキャッシュを残します。新しいプレーヤーは最初は 0 です。毒耐性は Poisoned フラグではありません。また、これは Resisting Spells スキルでもありません。
- CharacterStatus は、名前、健康状態、自身の特性を変更する前に必要な本体をチェックし、各抵抗ワードを符号付き Int16 に変換します。トリミングされた必須ボディは以前のデータを変更しません。オプションの末尾 type 6 も同じルールを保持します。抵抗コマンドはそこから最大制限を読み取りません。
- 呼び出しごとに、ローカル データが新たに読み取られます。変数にはスナップショットが保存されます。個々の読み取りは異なるサーバー更新を受信する場合があります。ゼロ以外の結果は接続をテストしません。ゼロには値を指定することも、データを指定しないこともできます。
- RegisterCharacterGetterAliases は、欠落している引数なしの関数とフィールドのインライン名を追加します。既存の互換性ブランチは同じブリッジ フィールドを読み取ります。名前の大文字と小文字は重要ではありません。括弧のない組み込み関数は、変数によってオーバーライドされない場合、再度読み取られます。

<a name="uo-resistfire-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-resistfire-1保存された値を印刷---直接スクリプト"></a>
#### 1。保存された値を印刷 - 直接スクリプト

**引数と実行の流れ：**

- value には 1 回の呼び出しの結果が格納されます。 Convert.ToString はログの数値をフォーマットします。議論はありません。自分の文字を読み取ることができます。

```csharp
var value = UO.ResistFire();
UO.Print("FireResistance: " + Convert.ToString(value));
```

<a name="uo-resistfire-2-2-つの画像を比較---スクリプト関数"></a>
#### 2。 2 つの画像を比較 - スクリプト関数

**引数と実行の流れ：**

- 前後の間には UO.Wait(500) ミリ秒があります。差がマイナスになることもあります。中間更新が失われる可能性があります。一時停止は例を指しており、遅延 API ではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.ResistFire();
    await Delay(500);
    var after = UO.ResistFire();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-resistfire-3完全な最小抵抗テスト関数---スクリプト-クラス"></a>
#### 3。完全な最小抵抗テスト関数 - スクリプト クラス

**引数と実行の流れ：**

- minimum=50 は要件の一例であり、クライアントの制限ではありません。 ResistanceAtLeast は、見つからないプレーヤーを拒否し、値を 1 つ読み取り、値 >= 最小値の場合は bool: true または false を返します。抵抗自体はboolではありません。関数は以下で完全に宣言されています。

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.ResistFire();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-resistphysical"></a>
## UO.ResistPhysical

[Українська](UO-Topic-character-Part-3#uo-resistphysical) · [Русский](RU-UO-Topic-character-Part-3#uo-resistphysical) · [English](EN-UO-Topic-character-Part-3#uo-resistphysical) · [Deutsch](DE-UO-Topic-character-Part-3#uo-resistphysical) · [Français](FR-UO-Topic-character-Part-3#uo-resistphysical) · [Italiano](IT-UO-Topic-character-Part-3#uo-resistphysical) · [Español](ES-UO-Topic-character-Part-3#uo-resistphysical) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-resistphysical) · [日本語](JA-UO-Topic-character-Part-3#uo-resistphysical) · [한국어](KO-UO-Topic-character-Part-3#uo-resistphysical)

<a name="uo-resistphysical-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.ResistPhysical();
```

現在のキャラクターの抵抗フィールド (物理的な鎧/抵抗) を読み取ります。

<a name="uo-resistphysical-引数"></a>
### 引数

パラメータはありません。

<a name="uo-resistphysical-戻り値"></a>
### 戻り値

int は、クライアント モデルの署名付きステータス値 -32768..32767 です。負の値は保持されます。 0 は、実際のレジスタンス、データの欠如、プレーヤーの紛失/破壊である可能性があります。 GetResist は、不明なセレクターに対して 0 も与えます。 bool、ID、スキルや耐性の制限ではありません。 1 は成功ではなく、1 ポイントを意味します。

<a name="uo-resistphysical-動作"></a>
### 動作

- このコマンドには引数はかかりません。上記の正確な署名を使用してください。
- 現在の Player が存在し、破棄されていない場合、ゲーム スレッドの読み取りには Player.PhysicalResistance がかかります。それ以外の場合は、0。装備はソートされず、ボーナスは再計算されず、ステータスは要求されず、更新を待つこともありません。現在のゴーストは破壊されたプレイヤーと同等ではありません。
- PhysicalResistance - サーバー アーマー/ステータス フィールド: クラシック サーバーはアーマー レーティングを送信でき、耐性のあるルールは物理耐性を送信できます。 API は一方から他方への変換を行わず、ダメージ軽減のパーセンテージを計算しません。 Armor と物理エイリアスは同じフィールドを読み取ります。
- CharacterStatus は、名前、健康状態、自身の特性を変更する前に必要な本体をチェックし、各抵抗ワードを符号付き Int16 に変換します。トリミングされた必須ボディは以前のデータを変更しません。オプションの末尾 type 6 も同じルールを保持します。抵抗コマンドはそこから最大制限を読み取りません。
- 呼び出しごとに、ローカル データが新たに読み取られます。変数にはスナップショットが保存されます。個々の読み取りは異なるサーバー更新を受信する場合があります。ゼロ以外の結果は接続をテストしません。ゼロには値を指定することも、データを指定しないこともできます。
- RegisterCharacterGetterAliases は、欠落している引数なしの関数とフィールドのインライン名を追加します。既存の互換性ブランチは同じブリッジ フィールドを読み取ります。名前の大文字と小文字は重要ではありません。括弧のない組み込み関数は、変数によってオーバーライドされない場合、再度読み取られます。

<a name="uo-resistphysical-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-resistphysical-1保存された値を印刷---直接スクリプト"></a>
#### 1。保存された値を印刷 - 直接スクリプト

**引数と実行の流れ：**

- value には 1 回の呼び出しの結果が格納されます。 Convert.ToString はログの数値をフォーマットします。議論はありません。自分の文字を読み取ることができます。

```csharp
var value = UO.ResistPhysical();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="uo-resistphysical-2-2-つの画像を比較---スクリプト関数"></a>
#### 2。 2 つの画像を比較 - スクリプト関数

**引数と実行の流れ：**

- 前後の間には UO.Wait(500) ミリ秒があります。差がマイナスになることもあります。中間更新が失われる可能性があります。一時停止は例を指しており、遅延 API ではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.ResistPhysical();
    await Delay(500);
    var after = UO.ResistPhysical();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-resistphysical-3完全な最小抵抗テスト関数---スクリプト-クラス"></a>
#### 3。完全な最小抵抗テスト関数 - スクリプト クラス

**引数と実行の流れ：**

- minimum=50 は要件の一例であり、クライアントの制限ではありません。 ResistanceAtLeast は、見つからないプレーヤーを拒否し、値を 1 つ読み取り、値 >= 最小値の場合は bool: true または false を返します。抵抗自体はboolではありません。関数は以下で完全に宣言されています。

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.ResistPhysical();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-resistpoison"></a>
## UO.ResistPoison

[Українська](UO-Topic-character-Part-3#uo-resistpoison) · [Русский](RU-UO-Topic-character-Part-3#uo-resistpoison) · [English](EN-UO-Topic-character-Part-3#uo-resistpoison) · [Deutsch](DE-UO-Topic-character-Part-3#uo-resistpoison) · [Français](FR-UO-Topic-character-Part-3#uo-resistpoison) · [Italiano](IT-UO-Topic-character-Part-3#uo-resistpoison) · [Español](ES-UO-Topic-character-Part-3#uo-resistpoison) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-resistpoison) · [日本語](JA-UO-Topic-character-Part-3#uo-resistpoison) · [한국어](KO-UO-Topic-character-Part-3#uo-resistpoison)

<a name="uo-resistpoison-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.ResistPoison();
```

現在のキャラクターの抵抗フィールド「毒」を読み取ります。

<a name="uo-resistpoison-引数"></a>
### 引数

パラメータはありません。

<a name="uo-resistpoison-戻り値"></a>
### 戻り値

int は、クライアント モデルの署名付きステータス値 -32768..32767 です。負の値は保持されます。 0 は、実際のレジスタンス、データの欠如、プレーヤーの紛失/破壊である可能性があります。 GetResist は、不明なセレクターに対して 0 も与えます。 bool、ID、スキルや耐性の制限ではありません。 1 は成功ではなく、1 ポイントを意味します。

<a name="uo-resistpoison-動作"></a>
### 動作

- このコマンドには引数はかかりません。上記の正確な署名を使用してください。
- 現在の Player が存在し、破棄されていない場合、ゲーム スレッドの読み取りには Player.PoisonResistance がかかります。それ以外の場合は、0。装備はソートされず、ボーナスは再計算されず、ステータスは要求されず、更新を待つこともありません。現在のゴーストは破壊されたプレイヤーと同等ではありません。
- 要素フィールドは拡張 CharacterStatus (0x11)、type >= 4 になります。コマンド自体はサーバー エポックをチェックしません。これらのフィールドのないコンパクト/古いステータスは、以前のキャッシュを残します。新しいプレーヤーは最初は 0 です。毒耐性は Poisoned フラグではありません。また、これは Resisting Spells スキルでもありません。
- CharacterStatus は、名前、健康状態、自身の特性を変更する前に必要な本体をチェックし、各抵抗ワードを符号付き Int16 に変換します。トリミングされた必須ボディは以前のデータを変更しません。オプションの末尾 type 6 も同じルールを保持します。抵抗コマンドはそこから最大制限を読み取りません。
- 呼び出しごとに、ローカル データが新たに読み取られます。変数にはスナップショットが保存されます。個々の読み取りは異なるサーバー更新を受信する場合があります。ゼロ以外の結果は接続をテストしません。ゼロには値を指定することも、データを指定しないこともできます。
- RegisterCharacterGetterAliases は、欠落している引数なしの関数とフィールドのインライン名を追加します。既存の互換性ブランチは同じブリッジ フィールドを読み取ります。名前の大文字と小文字は重要ではありません。括弧のない組み込み関数は、変数によってオーバーライドされない場合、再度読み取られます。

<a name="uo-resistpoison-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-resistpoison-1保存された値を印刷---直接スクリプト"></a>
#### 1。保存された値を印刷 - 直接スクリプト

**引数と実行の流れ：**

- value には 1 回の呼び出しの結果が格納されます。 Convert.ToString はログの数値をフォーマットします。議論はありません。自分の文字を読み取ることができます。

```csharp
var value = UO.ResistPoison();
UO.Print("PoisonResistance: " + Convert.ToString(value));
```

<a name="uo-resistpoison-2-2-つの画像を比較---スクリプト関数"></a>
#### 2。 2 つの画像を比較 - スクリプト関数

**引数と実行の流れ：**

- 前後の間には UO.Wait(500) ミリ秒があります。差がマイナスになることもあります。中間更新が失われる可能性があります。一時停止は例を指しており、遅延 API ではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.ResistPoison();
    await Delay(500);
    var after = UO.ResistPoison();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-resistpoison-3完全な最小抵抗テスト関数---スクリプト-クラス"></a>
#### 3。完全な最小抵抗テスト関数 - スクリプト クラス

**引数と実行の流れ：**

- minimum=50 は要件の一例であり、クライアントの制限ではありません。 ResistanceAtLeast は、見つからないプレーヤーを拒否し、値を 1 つ読み取り、値 >= 最小値の場合は bool: true または false を返します。抵抗自体はboolではありません。関数は以下で完全に宣言されています。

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.ResistPoison();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-self"></a>
## UO.Self

[Українська](UO-Topic-character-Part-3#uo-self) · [Русский](RU-UO-Topic-character-Part-3#uo-self) · [English](EN-UO-Topic-character-Part-3#uo-self) · [Deutsch](DE-UO-Topic-character-Part-3#uo-self) · [Français](FR-UO-Topic-character-Part-3#uo-self) · [Italiano](IT-UO-Topic-character-Part-3#uo-self) · [Español](ES-UO-Topic-character-Part-3#uo-self) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-self) · [日本語](JA-UO-Topic-character-Part-3#uo-self) · [한국어](KO-UO-Topic-character-Part-3#uo-self)

<a name="uo-self-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.Self();
```

現在の文字のIDを返します。

<a name="uo-self-引数"></a>
### 引数

パラメータはありません。

<a name="uo-self-戻り値"></a>
### 戻り値

int - serial/ID、graphic/type、レイヤー、アイテム数、bool ではありません。 0 - 現在のオブジェクトはありません。すべての 32 ビット serial が保存されます。 == true や > 0 ではなく、!= 0 を確認してください。保存された結果自体は更新されません。 World.Player.Serial を読み取ります。行方不明または破壊されたプレイヤーは0を与えます。死は除去とは異なります。存在するゴーストはキャラクターの ID を保持します。

<a name="uo-self-動作"></a>
### 動作

- パラメータはありません。ゲーム ストリームの Invoke を介してローカル データを読み取ります。スクリプトをキャンセルすると、そのスレッドの待機が中断されます。パッケージを送信せず、コンテナ/ターゲットを開けず、アイテムを転送しません。
- 括弧のない組み込みの self/backpack は、スクリプト変数によってオーバーライドされない限り、再度読み取られます。文字列名は受信コマンドによって処理されます。持ち運び先の「self」はバックパックを意味し、UO.Self()はキャラクターのserialを返します。 ID コンテナーの場合は、明示的に UO.Backpack() を使用します。
- World.Clear はプレーヤーを削除します。その後の読み取り値は 0 となります。ワールドに入るか、装備しているバッグを変更すると、IDが変化します。個々の読み取りはアトミックではありません。ゼロ以外の ID は、接続、サーバーの解像度、コンテンツの読み込みを証明しません。

<a name="uo-self-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-self-1読み取りと出力-id---直接スクリプト"></a>
#### 1。読み取りと出力 ID - 直接スクリプト

**引数と実行の流れ：**

- id には 1 回の呼び出しの結果が格納されます。 HEX はログ用に serial をフォーマットします。この例では何も選択または使用していません。

```csharp
var id = UO.Self();
UO.Print("ID: " + Hex(id));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-self-2変更の検出-id---スクリプト関数"></a>
#### 2。変更の検出 ID - スクリプト関数

**引数と実行の流れ：**

- before/afterは250ms間隔で読み込まれます。 UO.Wait は例としてのみ追加されました。等しいとは、最終的な ID が同一であることを意味します。中間の変更が見逃される可能性があります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Self();
    await Delay(250);
    var after = UO.Self();
    if (Truth(before != after))
    {
        UO.Print("ID changed: " + Hex(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-self-3フル機能-isownserial---スクリプトクラス"></a>
#### 3。フル機能 IsOwnSerial - スクリプトクラス

**引数と実行の流れ：**

- 候補者 - ID LastTarget が保存されました。 IsOwnSerial(候補)は 1 つの serial を受け取り、bool: true を現在の非ゼロの自身の ID に対して、それ以外の場合は false を返します。関数定義は完全に示されています。目標は変わりません。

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
        var candidate = UO.LastTarget();
        if (Truth(Truth(IsOwnSerial(candidate)) == true))
        {
            UO.Print("Own object selected");
        }
        else
        {
            UO.Print("Different object or no own object");
        }

        return null;
    }

    dynamic IsOwnSerial(dynamic candidate)
    {
        var current = UO.Self();
        return Truth(current != 0) && Truth(current == candidate);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-setarextparams"></a>
## UO.SetARExtParams

[Українська](UO-Topic-character-Part-3#uo-setarextparams) · [Русский](RU-UO-Topic-character-Part-3#uo-setarextparams) · [English](EN-UO-Topic-character-Part-3#uo-setarextparams) · [Deutsch](DE-UO-Topic-character-Part-3#uo-setarextparams) · [Français](FR-UO-Topic-character-Part-3#uo-setarextparams) · [Italiano](IT-UO-Topic-character-Part-3#uo-setarextparams) · [Español](ES-UO-Topic-character-Part-3#uo-setarextparams) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-setarextparams) · [日本語](JA-UO-Topic-character-Part-3#uo-setarextparams) · [한국어](KO-UO-Topic-character-Part-3#uo-setarextparams)

<a name="uo-setarextparams-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.SetARExtParams();
void UO.SetARExtParams(object? arg0);
void UO.SetARExtParams(object? arg0, object? arg1);
void UO.SetARExtParams(object? arg0, object? arg1, object? arg2);
```

シャードのリストからサーバーを指定し、以降のログイン用の文字を指定します。同じアカウントの特定のキャラクターによってスクリプトを再接続する必要がある場合に便利です。

<a name="uo-setarextparams-引数"></a>
### 引数

- `ShardName` — IP やポートではなく、ログイン リストからのサーバーのオプションの表示名。空の値または欠損値は、現在の ShardName によって取得されます。端の周りの空白が削除されます。
- `CharName` - 既存のアカウントキャラクターのオプションの名前。空の値または欠損値は、既知の場合は self という名前になります。これは名前であり、スロット番号や serial ではありません。空でない名前はプロファイル スロットより優先されます。
- `UseAtEveryConnect` - オプションのフラグ: デフォルトでは false/0 - 1 回限りの選択。 true/1 またはその他のゼロ以外の整数 - このセッションでの将来のログインのために選択内容を保存します。

<a name="uo-setarextparams-戻り値"></a>
### 戻り値

void - 値がありません。これは次の入力を設定するものであり、キャラクターの接続や存在を確認するものではありません。

<a name="uo-setarextparams-動作"></a>
### 動作

- マネージャーでは、失敗したネットワーク試行全体で nonce が保存され、ワー​​ルドに入った後にのみ消費されます。次回の接続ではプロファイル設定に戻ります。永続的な選択は、新しい設定またはセッション所有者が終了するまで持続します。マネージャープロファイルファイルは上書きされません。ログイン中の新しい設定は次回のログインに適用され、現在の設定が完了しても失われません。
- 別のグラフィカル クライアントでは、サーバーは LastServerName として保存され、キャラクターは LastCharacterManager として保存されます。ログインに成功すると、そのキャラクターは最後に使用されたキャラクターにもなります。使い捨てとは、自動的に前のキャラクターに戻ることを意味するものではありません。永続的なオーバーライドは現在のプロセス内に存在します。
- コマンド自体は自動再接続を有効にせず、接続を切断しません。これを行うには、SetARStatus、Connect、Disconnect を個別に使用します。名前はサーバーリストに存在する必要があります。比較では大文字と小文字は区別されません。マネージャーで自動文字入力が無効になっている場合は、手動選択が残ります。 self という名前はオフラインでは認識されない可能性があります。名前を明示的に指定してください。このコマンドは、アカウント、パスワード、IP、ポート、および暗号化を変更しません。現在の名前が使用できない空の値は、以前に設定された選択をクリアしません。

<a name="uo-setarextparams-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-setarextparams-1-setarextparams---1---直接スクリプト"></a>
#### 1。 SetARExtParams - 1 - 直接スクリプト

**引数と実行の流れ：**

- 最初の例はオンラインでのみ機能します。 2 つの空の行には現在の名前が入ります。 true は繰り返しログインできるように保存し、SetARStatus(true) は自動再接続ポリシーを有効にします。すぐに再接続されることはありません。

```csharp
if (!(Truth(UO.Connected())))
{
    return null;
}
UO.SetARExtParams("", "", true);
UO.SetARStatus(true);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setarextparams-2-setarextparams--2--スクリプト関数"></a>
#### 2。 SetARExtParams — 2 — スクリプト関数

**引数と実行の流れ：**

- 2 番目の例では、この名前が実際の GetCharsListForShard にある場合にのみサンプル文字を選択します。配列には 0 というインデックスが付けられます。 ToLowerInvariant は、大文字と小文字を区別しない方法で名前を比較します。 false は入力が 1 回成功したことを意味し、設定後、自動再接続が有効になり、Disconnect が呼び出されます。名前をあなたの名前に置き換えます。名前がない場合、接続は維持されます。自動一時停止により、接続が復元されるまで復帰が遅れる場合があります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (!(Truth(UO.Connected())))
    {
        return null;
    }

    var wanted = "Example Character";
    var names = UO.GetCharsListForShard();
    var i = 0;
    while (Truth(i < ArrayLength(names)))
    {
        if (Truth(Convert.ToString(names[i]) == Convert.ToString(wanted)))
        {
            UO.SetARExtParams("", names[i], false);
            UO.SetARStatus(true);
            UO.Disconnect();
            return null;
        }

        i += 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setarextparams-3-setarextparams---3---シナリオクラス"></a>
#### 3。 SetARExtParams - 3 - シナリオクラス

**引数と実行の流れ：**

- 3 番目の例は、実行中のオフライン スクリプトから起動されます。サンプル シャードとサンプル キャラクターは明示的に指定されています。それらを実際の名前に置き換えます。 SetARStatus の true は選択を保持し、false は自動再試行を無効にし、Connect は 1 つの入力を要求します。保存されたアカウントの詳細が必要です。 Connect は世界の準備が整うのを待ちません。自動的に一時停止されたスクリプトは、再開しないとこれらの行に到達しません。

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
        if (Truth(UO.Connected()))
        {
            return null;
        }

        UO.SetARExtParams("Example Shard", "Example Character", true);
        UO.SetARStatus(false);
        UO.Connect();
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-setarstatus"></a>
## UO.SetARStatus

[Українська](UO-Topic-character-Part-3#uo-setarstatus) · [Русский](RU-UO-Topic-character-Part-3#uo-setarstatus) · [English](EN-UO-Topic-character-Part-3#uo-setarstatus) · [Deutsch](DE-UO-Topic-character-Part-3#uo-setarstatus) · [Français](FR-UO-Topic-character-Part-3#uo-setarstatus) · [Italiano](IT-UO-Topic-character-Part-3#uo-setarstatus) · [Español](ES-UO-Topic-character-Part-3#uo-setarstatus) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-setarstatus) · [日本語](JA-UO-Topic-character-Part-3#uo-setarstatus) · [한국어](KO-UO-Topic-character-Part-3#uo-setarstatus)

<a name="uo-setarstatus-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.SetARStatus(object? arg0);
```

自動再接続を有効または無効にします。

<a name="uo-setarstatus-引数"></a>
### 引数

- `Value` - 0 がオフになります。ゼロ以外の整数にはすべてが含まれます。

<a name="uo-setarstatus-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-setarstatus-動作"></a>
### 動作

- Bridge.SetAutoReconnect は自動再接続設定を変更します。値は有効であると解釈されます != 0;サーバーへの即時のログイン/ログアウトはありません。
- クライアントの設定を変更します。この値は接続テストの結果ではなく、サーバーによる処理を確認するものではありません。

<a name="uo-setarstatus-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-setarstatus-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 自動再接続を有効または無効にします。

```csharp
UO.SetARStatus(1);
```

<a name="uo-setarstatus-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Bridge.SetAutoReconnect は自動再接続設定を変更します。値は有効であると解釈されます != 0;サーバーへの即時のログイン/ログアウトはありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetARStatus(0);
    return null;
}
```

<a name="uo-setarstatus-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- クライアントの設定を変更します。この値は接続テストの結果ではなく、サーバーによる処理を確認するものではありません。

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
        ApplyMode(1);
        return null;
    }

    void ApplyMode(dynamic mode)
    {
        UO.SetARStatus(mode);
    }
}
```

---

<a name="uo-setarm"></a>
## UO.SetArm

[Українська](UO-Topic-character-Part-3#uo-setarm) · [Русский](RU-UO-Topic-character-Part-3#uo-setarm) · [English](EN-UO-Topic-character-Part-3#uo-setarm) · [Deutsch](DE-UO-Topic-character-Part-3#uo-setarm) · [Français](FR-UO-Topic-character-Part-3#uo-setarm) · [Italiano](IT-UO-Topic-character-Part-3#uo-setarm) · [Español](ES-UO-Topic-character-Part-3#uo-setarm) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-setarm) · [日本語](JA-UO-Topic-character-Part-3#uo-setarm) · [한국어](KO-UO-Topic-character-Part-3#uo-setarm)

<a name="uo-setarm-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.SetArm(object? arg0);
```

名前付きセット内の現在の武器と盾を記憶します。

<a name="uo-setarm-引数"></a>
### 引数

- `name` — 「travel」や「battle」などのセットの文字列名。名前では大文字と小文字が区別されません。衣服と武器のセットは別々に保存されます。両方に同じ名前を使用できます。これは ID のものやファイル名ではありません。 SetDress のみが名前の不在を許可します。その場合、DressSavedSet/EquipDressSet に対して別のセットが記録されます。

<a name="uo-setarm-戻り値"></a>
### 戻り値

void - 値なし。別の回線で電話してください。結果を割り当てたり、true と比較したりしないでください。保存および削除すると、機器ではなくエントリが変更されます。

<a name="uo-setarm-動作"></a>
### 動作

- 服装: レイヤー3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24。武器: 1 と 2 のみ。髪、ひげ、バックパック、動物、銀行はこれらのセットには含まれません。
- すでにロードされている特定のserial は独自のレイヤーに記録されます。同じ名前を再度保存すると、エントリが置き換えられます。空のレイヤーも意味があります。復元すると、対応する占有レイヤーが独自のバックパックに解放されます。したがって、完全に空のセットを保存すると、そのレイヤーからオブジェクトが削除されます。
- セットは実行時の状態で保存されます。呼び出し自体はファイルを作成せず、セットが別のプロファイルまたは新しいランタイムに転送されることを保証しません。まず、目的のセットを使用済みの状態で保存します。クライアントの一般的な状態のロード/保存は別のメカニズムです。
- [UO.SetDress](JA-UO-Topic-character-Part-3#uo-setdress) · [UO.Dress](JA-UO-Topic-character#uo-dress) · [UO.DressSavedSet](JA-UO-Topic-character#uo-dresssavedset) · [UO.SetArm](JA-UO-Topic-character-Part-3#uo-setarm) · [UO.Arm](JA-UO-Topic-character#uo-arm) · [UO.DressSpeed](JA-UO-Topic-character#uo-dressspeed)
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。

<a name="uo-setarm-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-setarm-1直接使用---直接スクリプト"></a>
#### 1。直接使用 - 直接スクリプト

**引数と実行の流れ：**

- 写真は必要なものをすでに装着した状態で撮影したものです。このチャレンジではバックパックからアイテムを装備することはできません。

```csharp
UO.SetArm("battle");
```

<a name="uo-setarm-2名前とクエリモード---スクリプト関数"></a>
#### 2。名前とクエリモード - スクリプト関数

**引数と実行の流れ：**

- 異なるリポジトリで同じ名前が使用されます。 SetDress() は、名前のないセットも個別に保存します。これは、以前に記録された名前を選択したものではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetArm("battle");
    UO.SetDress("battle");
    return null;
}
```

<a name="uo-setarm-3完全なヘルパー-スクリプト---スクリプト-クラス"></a>
#### 3。完全なヘルパー スクリプト - スクリプト クラス

**引数と実行の流れ：**

- SaveIfReady はコントロール層をチェックします: 3 - 服の場合は靴、1 - 武器の場合は右手。空の場合、スナップショットは上書きされません。返された 1/0 は、SetDress/SetArm ではなく、ヘルパーに属します。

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
        return SaveIfReady("battle");
        return null;
    }

    dynamic SaveIfReady(dynamic name)
    {
        if (Truth(UO.ObjAtLayerEx(1, UO.Self()) == 0))
        {
            return 0;
        }

        UO.SetArm(name);
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-setdress"></a>
## UO.SetDress

[Українська](UO-Topic-character-Part-3#uo-setdress) · [Русский](RU-UO-Topic-character-Part-3#uo-setdress) · [English](EN-UO-Topic-character-Part-3#uo-setdress) · [Deutsch](DE-UO-Topic-character-Part-3#uo-setdress) · [Français](FR-UO-Topic-character-Part-3#uo-setdress) · [Italiano](IT-UO-Topic-character-Part-3#uo-setdress) · [Español](ES-UO-Topic-character-Part-3#uo-setdress) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-setdress) · [日本語](JA-UO-Topic-character-Part-3#uo-setdress) · [한국어](KO-UO-Topic-character-Part-3#uo-setdress)

<a name="uo-setdress-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.SetDress();
void UO.SetDress(object? arg0);
```

現在着用している衣服や鎧を後で修復するために記憶します。

<a name="uo-setdress-引数"></a>
### 引数

- `name` — 「travel」や「battle」などのセットの文字列名。名前では大文字と小文字が区別されません。衣服と武器のセットは別々に保存されます。両方に同じ名前を使用できます。これは ID のものやファイル名ではありません。 SetDress のみが名前の不在を許可します。その場合、DressSavedSet/EquipDressSet に対して別のセットが記録されます。

<a name="uo-setdress-戻り値"></a>
### 戻り値

void - 値なし。別の回線で電話してください。結果を割り当てたり、true と比較したりしないでください。保存および削除すると、機器ではなくエントリが変更されます。

<a name="uo-setdress-動作"></a>
### 動作

- 服装: レイヤー3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24。武器: 1 と 2 のみ。髪、ひげ、バックパック、動物、銀行はこれらのセットには含まれません。
- すでにロードされている特定のserial は独自のレイヤーに記録されます。同じ名前を再度保存すると、エントリが置き換えられます。空のレイヤーも意味があります。復元すると、対応する占有レイヤーが独自のバックパックに解放されます。したがって、完全に空のセットを保存すると、そのレイヤーからオブジェクトが削除されます。
- セットは実行時の状態で保存されます。呼び出し自体はファイルを作成せず、セットが別のプロファイルまたは新しいランタイムに転送されることを保証しません。まず、目的のセットを使用済みの状態で保存します。クライアントの一般的な状態のロード/保存は別のメカニズムです。
- [UO.SetDress](JA-UO-Topic-character-Part-3#uo-setdress) · [UO.Dress](JA-UO-Topic-character#uo-dress) · [UO.DressSavedSet](JA-UO-Topic-character#uo-dresssavedset) · [UO.SetArm](JA-UO-Topic-character-Part-3#uo-setarm) · [UO.Arm](JA-UO-Topic-character#uo-arm) · [UO.DressSpeed](JA-UO-Topic-character#uo-dressspeed)
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。

<a name="uo-setdress-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-setdress-1直接使用---直接スクリプト"></a>
#### 1。直接使用 - 直接スクリプト

**引数と実行の流れ：**

- 写真は必要なものをすでに装着した状態で撮影したものです。このチャレンジではバックパックからアイテムを装備することはできません。

```csharp
UO.SetDress("travel");
```

<a name="uo-setdress-2名前とクエリモード---スクリプト関数"></a>
#### 2。名前とクエリモード - スクリプト関数

**引数と実行の流れ：**

- 異なるリポジトリで同じ名前が使用されます。 SetDress() は、名前のないセットも個別に保存します。これは、以前に記録された名前を選択したものではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetArm("battle");
    UO.SetDress("battle");
    UO.SetDress();
    return null;
}
```

<a name="uo-setdress-3完全なヘルパー-スクリプト---スクリプト-クラス"></a>
#### 3。完全なヘルパー スクリプト - スクリプト クラス

**引数と実行の流れ：**

- SaveIfReady はコントロール層をチェックします: 3 - 服の場合は靴、1 - 武器の場合は右手。空の場合、スナップショットは上書きされません。返された 1/0 は、SetDress/SetArm ではなく、ヘルパーに属します。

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
        return SaveIfReady("travel");
        return null;
    }

    dynamic SaveIfReady(dynamic name)
    {
        if (Truth(UO.ObjAtLayerEx(3, UO.Self()) == 0))
        {
            return 0;
        }

        UO.SetDress(name);
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-setdressspeed"></a>
## UO.SetDressSpeed

[Українська](UO-Topic-character-Part-3#uo-setdressspeed) · [Русский](RU-UO-Topic-character-Part-3#uo-setdressspeed) · [English](EN-UO-Topic-character-Part-3#uo-setdressspeed) · [Deutsch](DE-UO-Topic-character-Part-3#uo-setdressspeed) · [Français](FR-UO-Topic-character-Part-3#uo-setdressspeed) · [Italiano](IT-UO-Topic-character-Part-3#uo-setdressspeed) · [Español](ES-UO-Topic-character-Part-3#uo-setdressspeed) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-setdressspeed) · [日本語](JA-UO-Topic-character-Part-3#uo-setdressspeed) · [한국어](KO-UO-Topic-character-Part-3#uo-setdressspeed)

<a name="uo-setdressspeed-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.SetDressSpeed(object? arg0);
```

着替えのリクエストの間に一時停止を設定します。

<a name="uo-setdressspeed-引数"></a>
### 引数

- `delayms` — int、ミリ秒。値は 10..10000 に制限されます。

<a name="uo-setdressspeed-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-setdressspeed-動作"></a>
### 動作

- SetDressSpeed は状態を保存します。DressSpeed = max(10, min(10000, latems))。保存セットの操作はこれを利用します。サーバーによって許可されるアクションの速度は変わりません。
- 10 より小さい値は 10 になり、10000 より大きい値は 10000 になります。チームはアイテムの着脱を行いません。
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。

<a name="uo-setdressspeed-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-setdressspeed-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 着替えのリクエストの間に一時停止を設定します。

```csharp
UO.SetDressSpeed(250);
```

<a name="uo-setdressspeed-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- SetDressSpeed は状態を保存します。DressSpeed = max(10, min(10000, latems))。保存セットの操作はこれを利用します。サーバーによって許可されるアクションの速度は変わりません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetDressSpeed(0);
    UO.Print(UO.DressSpeed());
    return null;
}
```

<a name="uo-setdressspeed-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 10 より小さい値は 10 になり、10000 より大きい値は 10000 になります。チームはアイテムの着脱を行いません。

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
        UO.SetDressSpeed(20000);
        UO.Print(UO.DressSpeed());
        return null;
    }
}
```

---

<a name="uo-setstatlockstate"></a>
## UO.SetStatLockState

[Українська](UO-Topic-character-Part-3#uo-setstatlockstate) · [Русский](RU-UO-Topic-character-Part-3#uo-setstatlockstate) · [English](EN-UO-Topic-character-Part-3#uo-setstatlockstate) · [Deutsch](DE-UO-Topic-character-Part-3#uo-setstatlockstate) · [Français](FR-UO-Topic-character-Part-3#uo-setstatlockstate) · [Italiano](IT-UO-Topic-character-Part-3#uo-setstatlockstate) · [Español](ES-UO-Topic-character-Part-3#uo-setstatlockstate) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-setstatlockstate) · [日本語](JA-UO-Topic-character-Part-3#uo-setstatlockstate) · [한국어](KO-UO-Topic-character-Part-3#uo-setstatlockstate)

<a name="uo-setstatlockstate-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.SetStatLockState(object? arg0, object? arg1);
```

特性モードへの変更を要求します。

<a name="uo-setstatlockstate-引数"></a>
### 引数

- `statNum` - 必須の特性番号: 0 - ToString、1 - DEX、2 - INT を変換します。これは現在の値ではなく、文字列の名前でもありません。
- `statState` — 必須モード: 0 — 増加、1 — 減少、2 — ブロック。これらは 3 つのコードであり、bool ではありません。 true/false は、すべてのモードの名前を置き換えるわけではありません。

<a name="uo-setstatlockstate-戻り値"></a>
### 戻り値

void - 戻り値はありません。結果を成功/エラーとして使用したり、true と比較したりすることはできません。その後の読み取りでは、サーバーの確認ではなく、ローカル モデルが表示されます。

<a name="uo-setstatlockstate-動作"></a>
### 動作

- 有効なリクエストは 1 つのパケットを GameActions 経由で送信し、すぐにローカル モードを変更します。サーバーは独自の制限を適用できます。スキルやステータスの上昇は保証されません。不明なスキル、無効なインデックス/モード、欠落文字はパッケージなしでは無視されます。
- 必須の特性番号: 0 - ToString、1 - DEX、2 - INT。これは現在の値ではなく、文字列の名前でもありません。
- ExecuteClientApiCompatibility はコマンドブランチを選択します。 Text はスキル セレクターを読み取り、Arg は数値とモードを読み取ります。変換できない引数は、変換エラーで呼び出しに失敗する可能性があります。

<a name="uo-setstatlockstate-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-setstatlockstate-1読み取りと出力---直接スクリプト"></a>
#### 1。読み取りと出力 - 直接スクリプト

**引数と実行の流れ：**

- この例では、セレクターと、録音時のモードが明示的に指定されています。最初の行では、スキルを名前で選択するか、特性を番号で選択します。 Print は結果のみを印刷します。

```csharp
var selector = 0;
var mode = 2;
UO.SetStatLockState(selector, mode);
UO.Print(Convert.ToString(UO.GetStatLockState(selector)));
```

<a name="uo-setstatlockstate-2条件または比較で適用---スクリプト関数"></a>
#### 2。条件または比較で適用 - スクリプト関数

**引数と実行の流れ：**

- しきい値 95.1 とモード 0/1/2 は例として示されています。 −1はモードを変更する前にチェックされます。書き込み後は、ローカル コピーのみが読み取られます。サーバーの応答を待っているわけではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var selector = 0;
    var before = UO.GetStatLockState(selector);
    if (Truth(before >= 0) && Truth(before <= 2))
    {
        UO.SetStatLockState(selector, 0);
        UO.Print(Convert.ToString(UO.GetStatLockState(selector)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setstatlockstate-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- すべてのヘルパー コードは Main の下に示されています。セレクターはスキル/特性を選択し、モードは記録モードを設定します。 ReadValue/ReadMode 元の番号を返します。 ApplyMode は引数をチェックし、アクションを実行しますが、値を返しません。読み取り例のUO.Wait(1000) は 2 つの画像を分離します。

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
        ApplyMode(0, 2);
        return null;
    }

    void ApplyMode(dynamic selector, dynamic mode)
    {
        if (Truth(mode < 0) || Truth(mode > 2))
        {
            return;
        }

        if (Truth(UO.GetStatLockState(selector) < 0))
        {
            return;
        }

        UO.SetStatLockState(selector, mode);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-setstatstate"></a>
## UO.SetStatState

[Українська](UO-Topic-character-Part-3#uo-setstatstate) · [Русский](RU-UO-Topic-character-Part-3#uo-setstatstate) · [English](EN-UO-Topic-character-Part-3#uo-setstatstate) · [Deutsch](DE-UO-Topic-character-Part-3#uo-setstatstate) · [Français](FR-UO-Topic-character-Part-3#uo-setstatstate) · [Italiano](IT-UO-Topic-character-Part-3#uo-setstatstate) · [Español](ES-UO-Topic-character-Part-3#uo-setstatstate) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-setstatstate) · [日本語](JA-UO-Topic-character-Part-3#uo-setstatstate) · [한국어](KO-UO-Topic-character-Part-3#uo-setstatstate)

<a name="uo-setstatstate-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.SetStatState(object? arg0, object? arg1);
```

特性モードへの変更を要求します。

<a name="uo-setstatstate-引数"></a>
### 引数

- `statNum` - 必須の特性番号: 0 - ToString、1 - DEX、2 - INT を変換します。これは現在の値ではなく、文字列の名前でもありません。
- `statState` — 必須モード: 0 — 増加、1 — 減少、2 — ブロック。これらは 3 つのコードであり、bool ではありません。 true/false は、すべてのモードの名前を置き換えるわけではありません。

<a name="uo-setstatstate-戻り値"></a>
### 戻り値

void - 戻り値はありません。結果を成功/エラーとして使用したり、true と比較したりすることはできません。その後の読み取りでは、サーバーの確認ではなく、ローカル モデルが表示されます。

<a name="uo-setstatstate-動作"></a>
### 動作

- 有効なリクエストは 1 つのパケットを GameActions 経由で送信し、すぐにローカル モードを変更します。サーバーは独自の制限を適用できます。スキルやステータスの上昇は保証されません。不明なスキル、無効なインデックス/モード、欠落文字はパッケージなしでは無視されます。
- 必須の特性番号: 0 - ToString、1 - DEX、2 - INT。これは現在の値ではなく、文字列の名前でもありません。
- ExecuteClientApiCompatibility はコマンドブランチを選択します。 Text はスキル セレクターを読み取り、Arg は数値とモードを読み取ります。変換できない引数は、変換エラーで呼び出しに失敗する可能性があります。

<a name="uo-setstatstate-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-setstatstate-1読み取りと出力---直接スクリプト"></a>
#### 1。読み取りと出力 - 直接スクリプト

**引数と実行の流れ：**

- この例では、セレクターと、録音時のモードが明示的に指定されています。最初の行では、スキルを名前で選択するか、特性を番号で選択します。 Print は結果のみを印刷します。

```csharp
var selector = 0;
var mode = 2;
UO.SetStatState(selector, mode);
UO.Print(Convert.ToString(UO.GetStatLockState(selector)));
```

<a name="uo-setstatstate-2条件または比較で適用---スクリプト関数"></a>
#### 2。条件または比較で適用 - スクリプト関数

**引数と実行の流れ：**

- しきい値 95.1 とモード 0/1/2 は例として示されています。 −1はモードを変更する前にチェックされます。書き込み後は、ローカル コピーのみが読み取られます。サーバーの応答を待っているわけではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var selector = 0;
    var before = UO.GetStatLockState(selector);
    if (Truth(before >= 0) && Truth(before <= 2))
    {
        UO.SetStatState(selector, 0);
        UO.Print(Convert.ToString(UO.GetStatLockState(selector)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setstatstate-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- すべてのヘルパー コードは Main の下に示されています。セレクターはスキル/特性を選択し、モードは記録モードを設定します。 ReadValue/ReadMode 元の番号を返します。 ApplyMode は引数をチェックし、アクションを実行しますが、値を返しません。読み取り例のUO.Wait(1000) は 2 つの画像を分離します。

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
        ApplyMode(0, 2);
        return null;
    }

    void ApplyMode(dynamic selector, dynamic mode)
    {
        if (Truth(mode < 0) || Truth(mode > 2))
        {
            return;
        }

        if (Truth(UO.GetStatLockState(selector) < 0))
        {
            return;
        }

        UO.SetStatState(selector, mode);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
