[Українська](UO-Topic-client-connection) · [Русский](RU-UO-Topic-client-connection) · [English](EN-UO-Topic-client-connection) · [Deutsch](DE-UO-Topic-client-connection) · [Français](FR-UO-Topic-client-connection) · [Italiano](IT-UO-Topic-client-connection) · [Español](ES-UO-Topic-client-connection) · [繁體中文](ZH-TW-UO-Topic-client-connection) · [日本語](JA-UO-Topic-client-connection) · [한국어](KO-UO-Topic-client-connection)

# クライアントと接続

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

接続、ワールドエントリーステータス、レイテンシー、サーバーアドレス、キャラクターリスト。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| Connect | [UO.Connect](JA-UO-Topic-client-connection#uo-connect) |
| Disconnect | [UO.Disconnect](JA-UO-Topic-client-connection#uo-disconnect) |
| Connected | [UO.Connected](JA-UO-Topic-client-connection#uo-connected) |
| Online | [UO.Online](JA-UO-Topic-client-connection#uo-online) |
| Ping | [UO.GetPing](JA-UO-Topic-client-connection#uo-getping) |
| Server IP | [UO.GameServerIPString](JA-UO-Topic-client-connection#uo-gameserveripstring) |
| Shard Name | [UO.ShardName](JA-UO-Topic-client-connection#uo-shardname) |
| Shard Path | [UO.ShardPath](JA-UO-Topic-client-connection#uo-shardpath) |
|キャラクターリスト | [UO.GetCharsListForShard](JA-UO-Topic-client-connection#uo-getcharslistforshard) |
| Resend | [UO.Resend](JA-UO-Topic-client-connection#uo-resend) |
| CheckLag | [UO.CheckLag](JA-UO-Topic-client-connection#uo-checklag) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### 繋がり

[UO.Connect](JA-UO-Topic-client-connection#uo-connect) · [UO.Disconnect](JA-UO-Topic-client-connection#uo-disconnect) · [UO.Connected](JA-UO-Topic-client-connection#uo-connected) · [UO.Online](JA-UO-Topic-client-connection#uo-online) · [UO.IsOnline](JA-UO-Topic-client-connection#uo-isonline) · [UO.ConnectedTime](JA-UO-Topic-client-connection#uo-connectedtime) · [UO.DisconnectedTime](JA-UO-Topic-client-connection#uo-disconnectedtime) · [UO.GetPing](JA-UO-Topic-client-connection#uo-getping) · [UO.CheckLag](JA-UO-Topic-client-connection#uo-checklag) · [UO.GameServerIPString](JA-UO-Topic-client-connection#uo-gameserveripstring) · [UO.ShardName](JA-UO-Topic-client-connection#uo-shardname) · [UO.ShardPath](JA-UO-Topic-client-connection#uo-shardpath) · [UO.GetCharsListForShard](JA-UO-Topic-client-connection#uo-getcharslistforshard) · [UO.Resend](JA-UO-Topic-client-connection#uo-resend) · [UO.CloseUO](JA-UO-Topic-client-connection#uo-closeuo)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.Connected

[パラメータ、結果、およびすべてのシナリオ](JA-UO-Topic-client-connection#uo-connected)

```csharp
if (Truth(Truth(UO.Connected()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GameServerIPString

[パラメータ、結果、およびすべてのシナリオ](JA-UO-Topic-client-connection#uo-gameserveripstring)

```csharp
var address = UO.GameServerIPString();
UO.Print(address);
```

## コマンドの完全なリファレンス

---

<a name="uo-checklag"></a>
## UO.CheckLag

[Українська](UO-Topic-client-connection#uo-checklag) · [Русский](RU-UO-Topic-client-connection#uo-checklag) · [English](EN-UO-Topic-client-connection#uo-checklag) · [Deutsch](DE-UO-Topic-client-connection#uo-checklag) · [Français](FR-UO-Topic-client-connection#uo-checklag) · [Italiano](IT-UO-Topic-client-connection#uo-checklag) · [Español](ES-UO-Topic-client-connection#uo-checklag) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-checklag) · [日本語](JA-UO-Topic-client-connection#uo-checklag) · [한국어](KO-UO-Topic-client-connection#uo-checklag)

<a name="uo-checklag-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.CheckLag();
dynamic UO.CheckLag(object? timeoutMS);
int UO.CheckLag(object? timeout, object? retries);
```

割り当てられた時間内にゲームサーバーから新しい応答を受信したかどうかを確認します。ネットワーク遅延後にスクリプトを続行する前に便利です。

<a name="uo-checklag-引数"></a>
### 引数

- `timeout` — タイムアウト / timeoutMS — 1 回の試行の待機時間 (ミリ秒単位) (int に変換)。負の値はゼロに制限されます。 0 ではリクエストを送信できますが、応答は期待できません。無限のタイムアウトではありません。
- `timeoutMS` — タイムアウト / timeoutMS — 1 回の試行の待機時間 (ミリ秒単位) (int に変換)。負の値はゼロに制限されます。 0 ではリクエストを送信できますが、応答は期待できません。無限のタイムアウトではありません。
- `retries` - 再試行 - 追加の繰り返し数ではなく、試行の合計数。 int に変換され、以下から 1 に制限されます。たとえば、(250、3) - 250 ミリ秒で最大 3 回の試行。応答が成功すると、チェックが早期に完了します。

<a name="uo-checklag-戻り値"></a>
### 戻り値

数値フラグ int: 1 (条件が満たされた) - 新しい応答を受信しました。 0 (条件が満たされていない) - リクエストは不可能か、制限時間が経過しています。単一パラメータ登録 object?実際にはこれ int を返します。これは ping 値や試行回数ではありません。

<a name="uo-checklag-動作"></a>
### 動作

- CheckLag() は 1 回試行し、最大 10000 ミリ秒待機します。 CheckLag(timeoutMS) - 指定された期待値での 1 回の試行。 CheckLag(タイムアウト、再試行) は、成功するか試行の合計回数がなくなるまでチェックを繰り返します。
- 待機すると、ゲームのアクションを確認するのではなく、呼び出しスクリプトが遅延します。このコマンドは再接続せず、ネットワーク設定も変更しません。サーバーが echo に応答しない場合があります: 失敗自体は、接続が切断されたことを証明するものではありません。タイミングはフローのスケジューリングにも依存します。すべてのフレームでアクティブなチェックを呼び出さないでください。スクリプトを停止すると待機が中断されます。
- [UO.GetPing](JA-UO-Topic-client-connection#uo-getping) · [UO.CheckLag](JA-UO-Topic-client-connection#uo-checklag) · [UO.IsOnline](JA-UO-Topic-client-connection#uo-isonline)

<a name="uo-checklag-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-checklag-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.CheckLag();
UO.Print("CheckLag: " + Convert.ToString(result));
```

<a name="uo-checklag-1-checklag---1---直接スクリプト"></a>
#### 1。 CheckLag - 1 - 直接スクリプト

**引数と実行の流れ：**

- パラメーターのないフォームは、最大 10 秒まで待機することができます。 true は新鮮なエコー応答を意味します。非表示は別のコマンドによって呼び出され、ゲームの仕組みによってオーバーライドできます。

```csharp
if (Truth(Truth(UO.CheckLag()) == true))
{
    UO.UseSkill("Hiding");
}
else
{
    UO.Print("No fresh server response");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-checklag-2-checklag--2--スクリプト関数"></a>
#### 2。 CheckLag — 2 — スクリプト関数

**引数と実行の流れ：**

- 250 — 1 回の試行を待機中、3 — 試行の合計数。成功した場合、それ以上の試行は行われません。 0 ではスクリプトは続行されません。これは、250 ミリ秒の ping 測定や追加の 3 回の繰り返しではありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var responsive = UO.CheckLag(250, 3);
    if (Truth(responsive == 0))
    {
        UO.Print("No response after the allowed attempts");
        return null;
    }

    UO.Print("Fresh response received; the script can continue");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-checklag-3-checklag---3---シナリオクラス"></a>
#### 3。 CheckLag - 3 - シナリオクラス

**引数と実行の流れ：**

- CanContinue(timeoutMs, 試行) は最初に UO.IsOnline をチェックし、次に最新の答えをチェックします。 false と 0 は、この述語と同等です。 500 ミリ秒と 2 試行は個別に指定されます。この機能は自動再接続をトリガーしません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (!(Truth(CanContinue(500, 2))))
        {
            return null;
        }

        UO.UseSkill("Hiding");
        return null;
    }

    dynamic CanContinue(dynamic timeoutMs, dynamic attempts)
    {
        if (Truth(Truth(UO.IsOnline()) == false))
        {
            return false;
        }

        return Truth(Truth(UO.CheckLag(timeoutMs, attempts)) == true);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-checklag-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-checklag-uochecklag--uochecklag"></a>
#### `UO.CheckLag()` — `UO.CheckLag()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.CheckLag`](JA-Runtime-Helpers-5#helper-5b8ef4d5ca9a4cd5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](JA-Runtime-Helpers-C#helper-c0511d537dcbec22): `bridge.CheckLag(10_000)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int CheckLag() => bridge.CheckLag(10_000);
```

<a name="uo-checklag-uochecklagtimeoutms--uochecklagany"></a>
#### `UO.CheckLag(timeoutMS)` — `UO.CheckLag(Any)`

**引数:** `timeoutMS` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-8#helper-80a2a28531973060).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](JA-Runtime-Helpers-C#helper-c0511d537dcbec22): `bridge.CheckLag(Arg(0, 10_000))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, 10_000)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "checklag": return new InjectionValue(bridge.CheckLag(Arg(0, 10_000)));
```

<a name="uo-checklag-uochecklagtimeout-retries--uochecklaganyany"></a>
#### `UO.CheckLag(timeout, retries)` — `UO.CheckLag(Any,Any)`

**引数:** `timeout` (Any), `retries` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.CheckLag`](JA-Runtime-Helpers-7#helper-756e27fce6e13197).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](JA-Runtime-Helpers-C#helper-c0511d537dcbec22): `bridge.CheckLag(timeoutMs)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int CheckLag(InjectionValue timeout, InjectionValue retries)

        {

            int timeoutMs = Math.Max(0, NumberConversions.ToInt(timeout));

            int attempts = Math.Max(1, NumberConversions.ToInt(retries));

            for (int attempt = 0; attempt < attempts; attempt++)

            {

                if (bridge.CheckLag(timeoutMs) != 0)

                    return 1;

            }

            return 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-closeuo"></a>
## UO.CloseUO

[Українська](UO-Topic-client-connection#uo-closeuo) · [Русский](RU-UO-Topic-client-connection#uo-closeuo) · [English](EN-UO-Topic-client-connection#uo-closeuo) · [Deutsch](DE-UO-Topic-client-connection#uo-closeuo) · [Français](FR-UO-Topic-client-connection#uo-closeuo) · [Italiano](IT-UO-Topic-client-connection#uo-closeuo) · [Español](ES-UO-Topic-client-connection#uo-closeuo) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-closeuo) · [日本語](JA-UO-Topic-client-connection#uo-closeuo) · [한국어](KO-UO-Topic-client-connection#uo-closeuo)

<a name="uo-closeuo-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.CloseUO();
```

Client.Game.Exit を介して現在のクライアント アプリケーションを終了するように要求します。

<a name="uo-closeuo-引数"></a>
### 引数

パラメータはありません。

<a name="uo-closeuo-戻り値"></a>
### 戻り値

void - 戻り値はありません。

<a name="uo-closeuo-動作"></a>
### 動作

- CloseUO は同じブリッジに送信されます。CloseHandle。終了はゲーム スレッドで実行されます。 Client.Game がない場合、アクションはありません。このコマンドは、別のガンプをシャットダウンするものではありません。

<a name="uo-closeuo-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-closeuo-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.CloseUO");
UO.CloseUO();
```

<a name="uo-closeuo-1クライアントの終了---直接スクリプト"></a>
#### 1。クライアントの終了 - 直接スクリプト

**引数と実行の流れ：**

- この呼び出しは、クライアント アプリケーションの終了を要求します。

```csharp
UO.CloseUO();
```

<a name="uo-closeuo-2明示的な終了条件---スクリプト関数"></a>
#### 2。明示的な終了条件 - スクリプト関数

**引数と実行の流れ：**

- この例は制御された状態を示しています。値 0 はクライアントを開いたままにします。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var finishClient = 0;
    if (Truth(finishClient))
    {
        UO.CloseUO();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-closeuo-3完了手順---スクリプトクラス"></a>
#### 3。完了手順 - スクリプトクラス

**引数と実行の流れ：**

- 完全に宣言されたヘルパーにより、明示的な終了の有効化が可能になります。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        FinishClient(0);
        return null;
    }

    void FinishClient(dynamic enabled)
    {
        if (Truth(enabled))
        {
            UO.CloseUO();
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-closeuo-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-closeuo-uocloseuo--uocloseuo"></a>
#### `UO.CloseUO()` — `UO.CloseUO()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-6#helper-634d90973f26a75a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseHandle`](JA-Runtime-Helpers-E#helper-ec566364e3fede18): `bridge.CloseHandle()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "closeuo": bridge.CloseHandle(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-connect"></a>
## UO.Connect

[Українська](UO-Topic-client-connection#uo-connect) · [Русский](RU-UO-Topic-client-connection#uo-connect) · [English](EN-UO-Topic-client-connection#uo-connect) · [Deutsch](DE-UO-Topic-client-connection#uo-connect) · [Français](FR-UO-Topic-client-connection#uo-connect) · [Italiano](IT-UO-Topic-client-connection#uo-connect) · [Español](ES-UO-Topic-client-connection#uo-connect) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-connect) · [日本語](JA-UO-Topic-client-connection#uo-connect) · [한국어](KO-UO-Topic-client-connection#uo-connect)

<a name="uo-connect-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.Connect();
```

現在のクライアント セッションの接続または再接続を要求します。

<a name="uo-connect-引数"></a>
### 引数

パラメータはありません。

<a name="uo-connect-戻り値"></a>
### 戻り値

void - 戻り値はありません。

<a name="uo-connect-動作"></a>
### 動作

- マネージャーセッションで、SessionControl.RequestConnect を呼び出します。スタンドアロン クライアントでは、アクティブ/準備済みの接続は変更されません。
- GameScene の場合、更新中にシーンが変更されないように、保存された再接続を計画します。 LoginScene では、自動再接続がオフになっている場合でも、現在のアカウントと保存されたパスワードを使用し、再接続をオンにして、記憶されているシャード/キャラクターで Connect を呼び出します。
- チームは世界への参入を待っていません。さらなるアクションで接続が必要な場合は、別の待機後に UO.Connected を確認してください。

<a name="uo-connect-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-connect-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.Connect");
UO.Connect();
```

<a name="uo-connect-1接続---直接スクリプト"></a>
#### 1。接続 - 直接スクリプト

**引数と実行の流れ：**

- この呼び出しは接続を開始するだけです。

```csharp
UO.Connect();
```

<a name="uo-connect-2接続がない場合に接続する---スクリプト関数"></a>
#### 2。接続がない場合に接続する - スクリプト関数

**引数と実行の流れ：**

- 検証により再リクエストを回避できます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (!(Truth(UO.Connected())))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-connect-3後でステータスを確認する---スクリプト-クラス"></a>
#### 3。後でステータスを確認する - スクリプト クラス

**引数と実行の流れ：**

- 1000 ミリ秒待ってもエントリーは保証されません。出力には実際の現在のフラグが表示されます。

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
        UO.Connect();
        await Delay(1000);
        UO.Print(Convert.ToString(UO.Connected()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-connect-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-connect-uoconnect--uoconnect"></a>
#### `UO.Connect()` — `UO.Connect()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-6#helper-683a7c75997f0e48).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConnectClient`](JA-Runtime-Helpers-0#helper-0b7b94537669ae8f): `bridge.ConnectClient()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "connect": bridge.ConnectClient(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-connected"></a>
## UO.Connected

[Українська](UO-Topic-client-connection#uo-connected) · [Русский](RU-UO-Topic-client-connection#uo-connected) · [English](EN-UO-Topic-client-connection#uo-connected) · [Deutsch](DE-UO-Topic-client-connection#uo-connected) · [Français](FR-UO-Topic-client-connection#uo-connected) · [Italiano](IT-UO-Topic-client-connection#uo-connected) · [Español](ES-UO-Topic-client-connection#uo-connected) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-connected) · [日本語](JA-UO-Topic-client-connection#uo-connected) · [한국어](KO-UO-Topic-client-connection#uo-connected)

<a name="uo-connected-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.Connected();
```

現在のセッションがゲーム ワールド内にあるかどうか、およびそのゲーム接続が開いているかどうかを確認します。キャラクターの行動前や入力待ちの際に使用します。

<a name="uo-connected-引数"></a>
### 引数

パラメータはありません。

<a name="uo-connected-戻り値"></a>
### 戻り値

int。 1 - プレーヤー、ロードされたカード、およびアクティブなゲームソケットが同時に存在します。それ以外の場合は 0 。ログイン段階で開いているクライアント ウィンドウ、文字のリスト、または TCP 接続は、1 を意味しません。数値フラグ int: 1 (条件が満たされた)、0 (条件が満たされていない)。これは数値フラグです: C# チェック結果 != 0 または結果 == 0。 int と true/false の直接比較、および if (結果) は許可されません。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

<a name="uo-connected-動作"></a>
### 動作

- パラメータがありません:serial、type、キャラクター名、IPは転送できません。 UO.Online()、UO.Connected()、UO.IsOnline() も同じことをチェックします。これは、特定のセッション所有者の状態であり、別のマネージャー プロファイルではありません。
- このコマンドはローカル状態を読み取るだけです。 ping は送信されず、接続も一時停止もされず、インターネットの可用性も確認されません。読んだ後は接続が変わる可能性があります。 1 は、次のアクションの成功を保証するものではありません。
- UO.Wait にはミリ秒かかります。接続が失われた場合は自動一時停止し、手動一時停止は例の実行を遅らせます。タイムアウト チェックは一時停止が解除された後にのみ続行されます。これらのコマンドは一時停止を解除せず、自動再接続を有効にしません。

<a name="uo-connected-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-connected-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.Connected();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-connected-1ゲーム-スキルをオフラインで実行しない---直接スクリプト"></a>
#### 1。ゲーム スキルをオフラインで実行しない - 直接スクリプト

**引数と実行の流れ：**

- false は 0 と同等です。 return は Main を UseSkill に終了します。非表示はスキル名であるUseSkillの唯一のパラメータです。 1 では、スクリプトはスキルの使用を要求するだけです。結果はキャラクターとサーバーの状態によって異なります。
- このコマンドはローカル状態を読み取るだけです。 ping は送信されず、接続も一時停止もされず、インターネットの可用性も確認されません。読んだ後は接続が変わる可能性があります。 1 は、次のアクションの成功を保証するものではありません。

```csharp
if (Truth(Truth(UO.Connected()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-connected-2接続がない場合に接続を要求---スクリプト関数"></a>
#### 2。接続がない場合に接続を要求 - スクリプト関数

**引数と実行の流れ：**

- 0 との比較では、自動再接続設定ではなく、現在の接続がチェックされます。引数なしの Connect は、保存された設定を使用し、ログインの完了を待ちません。すでに開始されているログイン中にコマンドを繰り返しても、2 番目のセッションは作成されません。
- このコマンドはローカル状態を読み取るだけです。 ping は送信されず、接続も一時停止もされず、インターネットの可用性も確認されません。読んだ後は接続が変わる可能性があります。 1 は、次のアクションの成功を保証するものではありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected() == 0))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-connected-3制限時間内に世界の準備が整うまで待つ---シナリオ-クラス"></a>
#### 3。制限時間内に世界の準備が整うまで待つ - シナリオ クラス

**引数と実行の流れ：**

- WaitForWorld(timeoutMs) ​​は、組み込みコマンドではなく、完全に表示されるユーザー定義関数です。 5000 — ミリ秒単位のバジェット、UO.Wait(50) — チェック間隔。負の値は false を与えます。 0 では既製の世界のみが許可されます。 Timer は秒を測定するため、その差に 1000 を掛けます。自動一時停止を事前にオフにする必要があります。オフにしないとメインが終了します。この関数はConnect を呼び出しず、時間が経過しても開始された入力をキャンセルしません。
- このコマンドはローカル状態を読み取るだけです。 ping は送信されず、接続も一時停止もされず、インターネットの可用性も確認されません。読んだ後は接続が変わる可能性があります。 1 は、次のアクションの成功を保証するものではありません。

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
        if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
        {
            return null;
        }

        if (Truth(await WaitForWorld(5000)))
        {
            UO.UseSkill("Hiding");
        }

        return null;
    }

    async Task<dynamic> WaitForWorld(dynamic timeoutMs)
    {
        if (Truth(timeoutMs < 0))
        {
            return false;
        }

        var started = Environment.TickCount;
        while (!(Truth(UO.Connected())))
        {
            if (Truth((Environment.TickCount - started) * 1000.0 >= timeoutMs))
            {
                return false;
            }

            await Delay(50);
        }

        return true;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-connected-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-connected-uoconnected--uoconnected"></a>
#### `UO.Connected()` — `UO.Connected()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-E#helper-ecffddb947da13f9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](JA-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "connected": return new InjectionValue(bridge.IsOnline());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-connectedtime"></a>
## UO.ConnectedTime

[Українська](UO-Topic-client-connection#uo-connectedtime) · [Русский](RU-UO-Topic-client-connection#uo-connectedtime) · [English](EN-UO-Topic-client-connection#uo-connectedtime) · [Deutsch](DE-UO-Topic-client-connection#uo-connectedtime) · [Français](FR-UO-Topic-client-connection#uo-connectedtime) · [Italiano](IT-UO-Topic-client-connection#uo-connectedtime) · [Español](ES-UO-Topic-client-connection#uo-connectedtime) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-connectedtime) · [日本語](JA-UO-Topic-client-connection#uo-connectedtime) · [한국어](KO-UO-Topic-client-connection#uo-connectedtime)

<a name="uo-connectedtime-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.ConnectedTime();
```

キャラクターがワールドに最後に成功したときのカレンダー スタンプを返します。同じタスクを続行する前に待機中または一時停止中に接続が変更されたかどうかを理解するのに役立ちます。

<a name="uo-connectedtime-引数"></a>
### 引数

パラメータはありません。

<a name="uo-connectedtime-戻り値"></a>
### 戻り値

double: 1899-12-30 の日数、小数部 - 時刻 (OLE 自動化日)。 0 は、このセッション所有者がまだワールドに入っていないことを意味します。切断後は、最後の入力マークが保持されます。 bool や秒単位の継続時間ではありません。

<a name="uo-connectedtime-動作"></a>
### 動作

- 引数はありません。履歴は同じセッション所有者のスクリプトに共通です。遅い開始、一時停止、および終了 IDE ではマークは変わりません。新しいセッションプロセスにより、新しいストーリーが始まります。すべての接続のログではありません。
- キャラクターがワールドに表示されずにログイン試行が失敗した場合は、ログイン成功とみなされません。オフライン チェックを繰り返してもシャットダウン時間は変わりません。現在の状態には、ゼロ以外の日付ではなく UO.Connected() を使用します。
- クロックはコンピュータのローカル クロックから取得されます。差に 86400 を掛けるとカレンダーの秒が得られます。クロック/タイムゾーンを変更すると、結果が歪む可能性があります。タイムアウトの場合は、単調な Timer() を使用します。個々の呼び出しはアトミックなスナップショットを形成しません。同じマークは一意の ID 接続ではありません。
- UO.Wait にはミリ秒かかります。接続が失われた場合は自動一時停止し、手動一時停止は例の実行を遅らせます。タイムアウト チェックは一時停止が解除された後にのみ続行されます。これらのコマンドは一時停止を解除せず、自動再接続を有効にしません。

<a name="uo-connectedtime-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-connectedtime-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.ConnectedTime();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-connectedtime-1最初の入力を要求します---直接スクリプト"></a>
#### 1。最初の入力を要求します - 直接スクリプト

**引数と実行の流れ：**

- 0 は、この特定のプロセスに入力がないかどうかをチェックします。 Connect は保存されたプロファイルを使用し、ログインのみを要求します。この例では、すでに終了した接続を意図的に復元しません。
- UO.Wait にはミリ秒かかります。接続が失われた場合は自動一時停止し、手動一時停止は例の実行を遅らせます。タイムアウト チェックは一時停止が解除された後にのみ続行されます。これらのコマンドは一時停止を解除せず、自動再接続を有効にしません。

```csharp
if (Truth(UO.ConnectedTime() == 0))
{
    UO.Connect();
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-connectedtime-2新規ログイン後に予想されるターゲットをリセット---スクリプト関数"></a>
#### 2。新規ログイン後に予想されるターゲットをリセット - スクリプト関数

**引数と実行の流れ：**

- 30.0 — 数秒で予算を監視 Timer; 250 — 間隔UO.Wait (ミリ秒)。エントリマークを変更した後、CancelWaitTarget は前の遅延ターゲットをクリアします。新しい入力がない場合、ループはこのアクションなしで終了します。
- UO.Wait にはミリ秒かかります。接続が失われた場合は自動一時停止し、手動一時停止は例の実行を遅らせます。タイムアウト チェックは一時停止が解除された後にのみ続行されます。これらのコマンドは一時停止を解除せず、自動再接続を有効にしません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var login = UO.ConnectedTime();
    var started = Environment.TickCount;
    while (Truth(Environment.TickCount - started < 30.0))
    {
        if (Truth(UO.Connected()) && Truth(UO.ConnectedTime() != login))
        {
            UO.CancelWaitTarget();
            return null;
        }

        await Delay(250);
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-connectedtime-3続行する前に接続をテストする---スクリプト-クラス"></a>
#### 3。続行する前に接続をテストする - スクリプト クラス

**引数と実行の流れ：**

- SameConnection(ログイン)はboolを返します。マークを保存し、500 ミリ秒待ってから、接続がない場合や入力が変化した場合は続行を禁止します。これは再テストであり、将来のサーバーの可用性を保証するものではありません。
- UO.Wait にはミリ秒かかります。接続が失われた場合は自動一時停止し、手動一時停止は例の実行を遅らせます。タイムアウト チェックは一時停止が解除された後にのみ続行されます。これらのコマンドは一時停止を解除せず、自動再接続を有効にしません。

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
        var login = UO.ConnectedTime();
        await Delay(500);
        if (!(Truth(SameConnection(login))))
        {
            return null;
        }

        UO.AddToSystemJournal("Same connection; continue this batch");
        return null;
    }

    dynamic SameConnection(dynamic login)
    {
        return Truth(login != 0) && Truth(UO.Connected()) && Truth(UO.ConnectedTime() == login);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-connectedtime-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-connectedtime-uoconnectedtime--uoconnectedtime"></a>
#### `UO.ConnectedTime()` — `UO.ConnectedTime()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-0#helper-06397325882cc544).
- [`InjectionScript.Runtime.InjectionApiUO.UpdateConnectionState`](JA-Runtime-Helpers-0#helper-08d0c1fed024f5dd): `UpdateConnectionState()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "connectedtime":

                    UpdateConnectionState();

                    return new InjectionValue(state.ConnectedTime == default(DateTime) ? 0d : state.ConnectedTime.ToOADate());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-disconnect"></a>
## UO.Disconnect

[Українська](UO-Topic-client-connection#uo-disconnect) · [Русский](RU-UO-Topic-client-connection#uo-disconnect) · [English](EN-UO-Topic-client-connection#uo-disconnect) · [Deutsch](DE-UO-Topic-client-connection#uo-disconnect) · [Français](FR-UO-Topic-client-connection#uo-disconnect) · [Italiano](IT-UO-Topic-client-connection#uo-disconnect) · [Español](ES-UO-Topic-client-connection#uo-disconnect) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-disconnect) · [日本語](JA-UO-Topic-client-connection#uo-disconnect) · [한국어](KO-UO-Topic-client-connection#uo-disconnect)

<a name="uo-disconnect-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.Disconnect();
```

現在またはインストールされているクライアント トランスポートを切断し、再接続用のスクリプトを準備します。

<a name="uo-disconnect-引数"></a>
### 引数

パラメータはありません。

<a name="uo-disconnect-戻り値"></a>
### 戻り値

void - 戻り値はありません。

<a name="uo-disconnect-動作"></a>
### 動作

- 自動再接続がオフになっている場合、BeginScriptControlledDisconnect は、後の UO.Connect のために電話をかける作業者を保存します。マネージャーセッションはRequestDisconnectを受け取ります。
- スタンドアロン クライアントは Socket.Disconnect と PrepareForReconnect を呼び出します。グローバル再接続が有効になっている場合、保存されたシーンの遷移が明示的にスケジュールされます。 LoginScene ではポップアップをクリアし、Main に戻ります。
- void を返しても、再接続の結果は報告されません。接続ステータスは個別に読み取られます。自動再接続設定により、新しいログインを開始できます。

<a name="uo-disconnect-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-disconnect-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.Disconnect");
UO.Disconnect();
```

<a name="uo-disconnect-1セッションの切断---直接スクリプト"></a>
#### 1。セッションの切断 - 直接スクリプト

**引数と実行の流れ：**

- このコマンドは、アクティブなトランスポートとインストールされているトランスポートの両方をキャンセルします。

```csharp
UO.Disconnect();
```

<a name="uo-disconnect-2明示的再接続---スクリプト関数"></a>
#### 2。明示的再接続 - スクリプト関数

**引数と実行の流れ：**

- AR をオフにすると、発信者は Connect に自分自身を接続できます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Disconnect();
    await Delay(1000);
    UO.Connect();
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-disconnect-3接続されたセッションのみを無効にする---スクリプト-クラス"></a>
#### 3。接続されたセッションのみを無効にする - スクリプト クラス

**引数と実行の流れ：**

- この条件では、現在のセッションのローカル フラグが使用されます。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(UO.Connected()))
        {
            UO.Disconnect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-disconnect-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-disconnect-uodisconnect--uodisconnect"></a>
#### `UO.Disconnect()` — `UO.Disconnect()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-A#helper-aa5e997230af991e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DisconnectClient`](JA-Runtime-Helpers-2#helper-2a4afc6277ef0107): `bridge.DisconnectClient()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "disconnect": bridge.DisconnectClient(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-disconnectedtime"></a>
## UO.DisconnectedTime

[Українська](UO-Topic-client-connection#uo-disconnectedtime) · [Русский](RU-UO-Topic-client-connection#uo-disconnectedtime) · [English](EN-UO-Topic-client-connection#uo-disconnectedtime) · [Deutsch](DE-UO-Topic-client-connection#uo-disconnectedtime) · [Français](FR-UO-Topic-client-connection#uo-disconnectedtime) · [Italiano](IT-UO-Topic-client-connection#uo-disconnectedtime) · [Español](ES-UO-Topic-client-connection#uo-disconnectedtime) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-disconnectedtime) · [日本語](JA-UO-Topic-client-connection#uo-disconnectedtime) · [한국어](KO-UO-Topic-client-connection#uo-disconnectedtime)

<a name="uo-disconnectedtime-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.DisconnectedTime();
```

最後にゲーム接続が失われたときのカレンダー スタンプを返します。これは切断を診断し、接続が完了するまでの時間を見積もるために必要であり、ログイン試行回数を決定するために必要ではありません。

<a name="uo-disconnectedtime-引数"></a>
### 引数

パラメータはありません。

<a name="uo-disconnectedtime-戻り値"></a>
### 戻り値

double: 1899-12-30 の日数 (小数部分を含む)。休憩後 - クライアントが停止に気づいた時間。最初のブレークの前は、セッション所有者が作成された時刻です。これはオフライン フラグやミリ秒ではありません。

<a name="uo-disconnectedtime-動作"></a>
### 動作

- 引数はありません。履歴は同じセッション所有者のスクリプトに共通です。遅い開始、一時停止、および終了 IDE ではマークは変わりません。新しいセッションプロセスにより、新しいストーリーが始まります。すべての接続のログではありません。
- キャラクターがワールドに表示されずにログイン試行が失敗した場合は、ログイン成功とみなされません。オフライン チェックを繰り返してもシャットダウン時間は変わりません。現在の状態には、ゼロ以外の日付ではなく UO.Connected() を使用します。
- クロックはコンピュータのローカル クロックから取得されます。差に 86400 を掛けるとカレンダーの秒が得られます。クロック/タイムゾーンを変更すると、結果が歪む可能性があります。タイムアウトの場合は、単調な Timer() を使用します。個々の呼び出しはアトミックなスナップショットを形成しません。同じマークは一意の ID 接続ではありません。
- UO.Wait にはミリ秒かかります。接続が失われた場合は自動一時停止し、手動一時停止は例の実行を遅らせます。タイムアウト チェックは一時停止が解除された後にのみ続行されます。これらのコマンドは一時停止を解除せず、自動再接続を有効にしません。

<a name="uo-disconnectedtime-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-disconnectedtime-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.DisconnectedTime();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-disconnectedtime-1完了した接続の継続時間を見積もる---直接スクリプト"></a>
#### 1。完了した接続の継続時間を見積もる - 直接スクリプト

**引数と実行の流れ：**

- CompletedConnectionSeconds() は、完了した接続がない場合、または読み取り間で入力が変化した場合は秒を返すか、または -1 を返します。 86400 — 1 日の秒数。最後の入力/ブレーク ペアのみが再計算されます。この関数は、すべてのセッションの履歴を要約するわけではありません。
- UO.Wait にはミリ秒かかります。接続が失われた場合は自動一時停止し、手動一時停止は例の実行を遅らせます。タイムアウト チェックは一時停止が解除された後にのみ続行されます。これらのコマンドは一時停止を解除せず、自動再接続を有効にしません。

```csharp
var seconds = CompletedConnectionSeconds();
if (Truth(seconds >= 0))
{
    UO.AddToSystemJournal("Completed connection seconds: " + Convert.ToString(seconds));
}

dynamic CompletedConnectionSeconds()
{
    var login = UO.ConnectedTime();
    var loss = UO.DisconnectedTime();
    if (Truth(login == 0) || Truth(loss < login) || Truth(UO.Connected()))
    {
        return -1;
    }
    if (Truth(UO.ConnectedTime() != login))
    {
        return -1;
    }
    return (loss - login) * 86400.0;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-disconnectedtime-2オフラインで少し待機した後のログイン要求---スクリプト関数"></a>
#### 2。オフラインで少し待機した後のログイン要求 - スクリプト関数

**引数と実行の流れ：**

- 自動一時停止が有効になっている場合、このコントローラーはすぐに終了します。オフラインで作業するには、事前にオフにする必要があります。 UO.Wait(1000) オフライン後、前のブレークマークが再度チェックされます。 Connect は成功を保証するものではなく、自動再接続設定を置き換えるものでもありません。
- UO.Wait にはミリ秒かかります。接続が失われた場合は自動一時停止し、手動一時停止は例の実行を遅らせます。タイムアウト チェックは一時停止が解除された後にのみ続行されます。これらのコマンドは一時停止を解除せず、自動再接続を有効にしません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
    {
        return null;
    }

    if (Truth(UO.Connected()))
    {
        return null;
    }

    var loss = UO.DisconnectedTime();
    await Delay(1000);
    if (!(Truth(UO.Connected())) && Truth(UO.DisconnectedTime() == loss))
    {
        UO.Connect();
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-disconnectedtime-3チェック間の休憩に注目してください---スクリプト-クラス"></a>
#### 3。チェック間の休憩に注目してください - スクリプト クラス

**引数と実行の流れ：**

- previousLossと比較すると、すでに再突入が起こった後でもブレイクしていることがわかります。スクリプト実行中の30 秒制限監視、WaitAsync(250) はチェック間でスレッドを解放します。複数の割り込みを 1 つの通知にまとめることができます。
- UO.Wait にはミリ秒かかります。接続が失われた場合は自動一時停止し、手動一時停止は例の実行を遅らせます。タイムアウト チェックは一時停止が解除された後にのみ続行されます。これらのコマンドは一時停止を解除せず、自動再接続を有効にしません。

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
        var previousLoss = UO.DisconnectedTime();
        var started = Environment.TickCount;
        while (Truth(Environment.TickCount - started < 30.0))
        {
            if (Truth(UO.DisconnectedTime() != previousLoss))
            {
                UO.AddToSystemJournal("A connection loss occurred; check the session");
                return null;
            }

            await Delay(250);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-disconnectedtime-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-disconnectedtime-uodisconnectedtime--uodisconnectedtime"></a>
#### `UO.DisconnectedTime()` — `UO.DisconnectedTime()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-F#helper-f230bc603d709397).
- [`InjectionScript.Runtime.InjectionApiUO.UpdateConnectionState`](JA-Runtime-Helpers-0#helper-08d0c1fed024f5dd): `UpdateConnectionState()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "disconnectedtime":

                    UpdateConnectionState();

                    return new InjectionValue(state.DisconnectedTime.ToOADate());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-gameserveripstring"></a>
## UO.GameServerIPString

[Українська](UO-Topic-client-connection#uo-gameserveripstring) · [Русский](RU-UO-Topic-client-connection#uo-gameserveripstring) · [English](EN-UO-Topic-client-connection#uo-gameserveripstring) · [Deutsch](DE-UO-Topic-client-connection#uo-gameserveripstring) · [Français](FR-UO-Topic-client-connection#uo-gameserveripstring) · [Italiano](IT-UO-Topic-client-connection#uo-gameserveripstring) · [Español](ES-UO-Topic-client-connection#uo-gameserveripstring) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-gameserveripstring) · [日本語](JA-UO-Topic-client-connection#uo-gameserveripstring) · [한국어](KO-UO-Topic-client-connection#uo-gameserveripstring)

<a name="uo-gameserveripstring-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GameServerIPString();
```

構成されたサーバーアドレスをクライアントのグローバル設定から読み取ります。

<a name="uo-gameserveripstring-引数"></a>
### 引数

パラメータはありません。

<a name="uo-gameserveripstring-戻り値"></a>
### 戻り値

string — 設定。GlobalSettings.IP、または値がない場合は空の文字列。

<a name="uo-gameserveripstring-動作"></a>
### 動作

- 現在のブリッジのGameServerAddress は、グローバル設定 IP を読み取ります。これは DNS/ネットワーク リクエストではなく、実際のピアのアドレスをチェックするものでもありません。マネージャー セッションは独自の接続パラメーターを持つことができます。

<a name="uo-gameserveripstring-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-gameserveripstring-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GameServerIPString();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-gameserveripstring-1アドレスの読み取り---直接スクリプト"></a>
#### 1。アドレスの読み取り - 直接スクリプト

**引数と実行の流れ：**

- 現在のグローバル設定を返します IP.

```csharp
var address = UO.GameServerIPString();
UO.Print(address);
```

<a name="uo-gameserveripstring-2空のアドレスのチェック---スクリプト関数"></a>
#### 2。空のアドレスのチェック - スクリプト関数

**引数と実行の流れ：**

- 空白の値は、構成がなく、ネットワーク障害が測定されていないことを示します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var address = UO.GameServerIPString();
    if (Truth(Len(address) == 0))
    {
        UO.Print("no configured address");
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gameserveripstring-3スナップショットの保存---スクリプト-クラス"></a>
#### 3。スナップショットの保存 - スクリプト クラス

**引数と実行の流れ：**

- 変数には、最初の呼び出しで取得した文字列が格納されます。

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
        var address = UO.GameServerIPString();
        await Delay(100);
        UO.Print(address);
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-gameserveripstring-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-gameserveripstring-uogameserveripstring--uogameserveripstring"></a>
#### `UO.GameServerIPString()` — `UO.GameServerIPString()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-B#helper-b50592c00ec700c3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerAddress`](JA-Runtime-Helpers-0#helper-0b4808ae21b970c2): `bridge.GameServerAddress`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "gameserveripstring": return new InjectionValue(bridge.GameServerAddress);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getcharslistforshard"></a>
## UO.GetCharsListForShard

[Українська](UO-Topic-client-connection#uo-getcharslistforshard) · [Русский](RU-UO-Topic-client-connection#uo-getcharslistforshard) · [English](EN-UO-Topic-client-connection#uo-getcharslistforshard) · [Deutsch](DE-UO-Topic-client-connection#uo-getcharslistforshard) · [Français](FR-UO-Topic-client-connection#uo-getcharslistforshard) · [Italiano](IT-UO-Topic-client-connection#uo-getcharslistforshard) · [Español](ES-UO-Topic-client-connection#uo-getcharslistforshard) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-getcharslistforshard) · [日本語](JA-UO-Topic-client-connection#uo-getcharslistforshard) · [한국어](KO-UO-Topic-client-connection#uo-getcharslistforshard)

<a name="uo-getcharslistforshard-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GetCharsListForShard();
```

クライアントが認識している現在のシャードのキャラクター名を返します。

<a name="uo-getcharslistforshard-引数"></a>
### 引数

パラメータはありません。

<a name="uo-getcharslistforshard-戻り値"></a>
### 戻り値

文字列の配列。既知の名前はなく、現在の文字は空の配列です。

<a name="uo-getcharslistforshard-動作"></a>
### 動作

- マネージャー セッションは SessionControl.Characters を読み取ります。スタンドアロンでは、LastCharacterManager がアカウント/サーバーとして最初に使用されます。リストが空の場合は、LoginScene を読んでください。空の名前のない文字。その場合、現在の Player.Name が唯一の要素として使用されます。
- これらは地元では有名な名前です。このコマンドはサーバーに完全なリストを要求せず、キャッシュの鮮度も保証しません。

<a name="uo-getcharslistforshard-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-getcharslistforshard-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.GetCharsListForShard();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getcharslistforshard-1名前の印刷---直接スクリプト"></a>
#### 1。名前の印刷 - 直接スクリプト

**引数と実行の流れ：**

- このループは、既知の名前の実際の配列に対して動作します。

```csharp
var names = UO.GetCharsListForShard();
for (int i = (int)(0); i <= ArrayLength(names)-1; i += (int)(1))
{
    UO.Print(names[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getcharslistforshard-2最初の既知の名前---スクリプト関数"></a>
#### 2。最初の既知の名前 - スクリプト関数

**引数と実行の流れ：**

- インデックス 0 は空ではない配列にのみ使用されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var names = UO.GetCharsListForShard();
    if (Truth(ArrayLength(names) > 0))
    {
        UO.Print(names[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getcharslistforshard-3名前の数---スクリプト-クラス"></a>
#### 3。名前の数 - スクリプト クラス

**引数と実行の流れ：**

- リストのサイズは、サーバー上のアカウント スロットの数を示しません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var names = UO.GetCharsListForShard();
        UO.Print(Convert.ToString(ArrayLength(names)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getcharslistforshard-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-getcharslistforshard-uogetcharslistforshard--uogetcharslistforshard"></a>
#### `UO.GetCharsListForShard()` — `UO.GetCharsListForShard()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-5#helper-5f02184f796848f3).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](JA-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetCharactersForCurrentShard())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetCharactersForCurrentShard`](JA-Runtime-Helpers-B#helper-b37c85b903c71b6b): `bridge.GetCharactersForCurrentShard()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getcharslistforshard": return StringArray(bridge.GetCharactersForCurrentShard());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getping"></a>
## UO.GetPing

[Українська](UO-Topic-client-connection#uo-getping) · [Русский](RU-UO-Topic-client-connection#uo-getping) · [English](EN-UO-Topic-client-connection#uo-getping) · [Deutsch](DE-UO-Topic-client-connection#uo-getping) · [Français](FR-UO-Topic-client-connection#uo-getping) · [Italiano](IT-UO-Topic-client-connection#uo-getping) · [Español](ES-UO-Topic-client-connection#uo-getping) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-getping) · [日本語](JA-UO-Topic-client-connection#uo-getping) · [한국어](KO-UO-Topic-client-connection#uo-getping)

<a name="uo-getping-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.GetPing();
int UO.GetPing(object? timeout);
```

ゲームサーバーの応答遅延を読み取ります。引数を指定しないと、最後の次元が使用されます。タイムアウトを指定すると、新しい応答が要求されます。

<a name="uo-getping-引数"></a>
### 引数

- `timeout` — タイムアウト / timeoutMS — 1 回の試行の待機時間 (ミリ秒単位) (int に変換)。負の値はゼロに制限されます。 0 ではリクエストを送信できますが、応答は期待できません。無限のタイムアウトではありません。

<a name="uo-getping-戻り値"></a>
### 戻り値

int、ミリ秒。値 >= 0 – 測定値。 0 ms も許容されます。 -1 - 測定なし: 引数のあるフォームの場合、リクエストが完了しなかったか、応答が時間通りに受信されませんでした。これは bool ではありません。 0 を失敗、-1 を成功とみなすことはできません。

<a name="uo-getping-動作"></a>
### 動作

- GetPing() は何も送信せず、すぐに最後の ServerPing を読み取ります。古い値自体は、接続が現在機能していることを証明するものではありません。これは最後のサーバー エコー測定であり、平滑化/バックアップ TCP インジケーター ping や ICMP Ping (ホスト) ではありません。 GetPing(タイムアウト) は、新しい応答を待ってから、最後のサーバー測定値を読み取ります。
- 待機すると、ゲームのアクションを確認するのではなく、呼び出しスクリプトが遅延します。このコマンドは再接続せず、ネットワーク設定も変更しません。サーバーが echo に応答しない場合があります: 失敗自体は、接続が切断されたことを証明するものではありません。タイミングはフローのスケジューリングにも依存します。すべてのフレームでアクティブなチェックを呼び出さないでください。スクリプトを停止すると待機が中断されます。
- [UO.GetPing](JA-UO-Topic-client-connection#uo-getping) · [UO.CheckLag](JA-UO-Topic-client-connection#uo-checklag) · [UO.IsOnline](JA-UO-Topic-client-connection#uo-isonline)

<a name="uo-getping-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-getping-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetPing();
UO.Print("GetPing: " + Convert.ToString(result));
```

<a name="uo-getping-1-getping---1---直接スクリプト"></a>
#### 1。 GetPing - 1 - 直接スクリプト

**引数と実行の流れ：**

- 新しいネットワーク要求なしでキャッシュを読み取ります。この例では、50 または 200 ミリ秒を選択して、250 ミリ秒のしきい値でスクリプト自体を待機します。未知の次元は個別に処理されます。これらの数値は設定例であり、ユニバーサル サーバーの制限ではありません。

```csharp
var pingMs = UO.GetPing();
if (Truth(pingMs < 0))
{
    UO.Print("No server latency sample");
    return null;
}
var delayMs = 50;
if (Truth(pingMs > 250))
{
    delayMs = 200;
}
await Delay(delayMs);

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getping-2-getping--2--スクリプト関数"></a>
#### 2。 GetPing — 2 — スクリプト関数

**引数と実行の流れ：**

- 1000 — 新しい応答を待機する最大時間 (ミリ秒)。 -1 で手順は終了します。測定が成功した場合は、非表示が要求されます。エコー応答は、スキルの使用が成功したことを証明するものではありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var pingMs = UO.GetPing(1000);
    if (Truth(pingMs == -1))
    {
        UO.Print("No fresh server response");
        return null;
    }

    UO.UseSkill("Hiding");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getping-3-getping---3---シナリオクラス"></a>
#### 3。 GetPing - 3 - シナリオクラス

**引数と実行の流れ：**

- MeanPing(サンプル、timeoutMs) ​​は完全に表示されます: 3 は 500 ミリ秒で試行されます。失敗した測定は平均から除外されます。成功したものがない場合は、-1 が返されます。サンプルは1–10に限定されます。 UO.Wait(100) は、試行間のリクエスト率を減らします。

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
        var meanMs = await MeanPing(3, 500);
        if (Truth(meanMs < 0))
        {
            UO.Print("No successful samples");
        }
        else
        {
            UO.Print("Measured mean, ms: " + Convert.ToString(meanMs));
        }

        return null;
    }

    async Task<dynamic> MeanPing(dynamic samples, dynamic timeoutMs)
    {
        if (Truth(samples < 1) || Truth(samples > 10))
        {
            return -1;
        }

        var total = 0;
        var count = 0;
        for (int i = (int)(1); i <= samples; i += (int)(1))
        {
            var current = UO.GetPing(timeoutMs);
            if (Truth(current >= 0))
            {
                total = total + current;
                count = count + 1;
            }

            await Delay(100);
        }

        if (Truth(count == 0))
        {
            return -1;
        }

        return total / count;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getping-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-getping-uogetping--uogetping"></a>
#### `UO.GetPing()` — `UO.GetPing()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetPing`](JA-Runtime-Helpers-3#helper-3bb5c75fbeec5653).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPing`](JA-Runtime-Helpers-7#helper-7899f3921eaa1062): `bridge.GetPing()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetPing() => bridge.GetPing();
```

<a name="uo-getping-uogetpingtimeout--uogetpingany"></a>
#### `UO.GetPing(timeout)` — `UO.GetPing(Any)`

**引数:** `timeout` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetPing`](JA-Runtime-Helpers-D#helper-d7cf481b45ce31a1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPing`](JA-Runtime-Helpers-F#helper-fb7713c0209f6d32): `bridge.GetPing(Math.Max(0, NumberConversions.ToInt(timeout)))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetPing(InjectionValue timeout) => bridge.GetPing(Math.Max(0, NumberConversions.ToInt(timeout)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-isonline"></a>
## UO.IsOnline

[Українська](UO-Topic-client-connection#uo-isonline) · [Русский](RU-UO-Topic-client-connection#uo-isonline) · [English](EN-UO-Topic-client-connection#uo-isonline) · [Deutsch](DE-UO-Topic-client-connection#uo-isonline) · [Français](FR-UO-Topic-client-connection#uo-isonline) · [Italiano](IT-UO-Topic-client-connection#uo-isonline) · [Español](ES-UO-Topic-client-connection#uo-isonline) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-isonline) · [日本語](JA-UO-Topic-client-connection#uo-isonline) · [한국어](KO-UO-Topic-client-connection#uo-isonline)

<a name="uo-isonline-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.IsOnline();
```

現在のセッションがゲーム ワールド内にあるかどうか、およびそのゲーム接続が開いているかどうかを確認します。キャラクターの行動前や入力待ちの際に使用します。

<a name="uo-isonline-引数"></a>
### 引数

パラメータはありません。

<a name="uo-isonline-戻り値"></a>
### 戻り値

int。 1 - プレーヤー、ロードされたカード、およびアクティブなゲームソケットが同時に存在します。それ以外の場合は 0 。ログイン段階で開いているクライアント ウィンドウ、文字のリスト、または TCP 接続は、1 を意味しません。数値フラグ int: 1 (条件が満たされた)、0 (条件が満たされていない)。これは数値フラグです: C# チェック結果 != 0 または結果 == 0。 int と true/false の直接比較、および if (結果) は許可されません。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

<a name="uo-isonline-動作"></a>
### 動作

- パラメータがありません:serial、type、キャラクター名、IPは転送できません。 UO.Online()、UO.Connected()、UO.IsOnline() も同じことをチェックします。これは、特定のセッション所有者の状態であり、別のマネージャー プロファイルではありません。
- このコマンドはローカル状態を読み取るだけです。 ping は送信されず、接続も一時停止もされず、インターネットの可用性も確認されません。読んだ後は接続が変わる可能性があります。 1 は、次のアクションの成功を保証するものではありません。
- UO.Wait にはミリ秒かかります。接続が失われた場合は自動一時停止し、手動一時停止は例の実行を遅らせます。タイムアウト チェックは一時停止が解除された後にのみ続行されます。これらのコマンドは一時停止を解除せず、自動再接続を有効にしません。

<a name="uo-isonline-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-isonline-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.IsOnline();
UO.Print("IsOnline: " + Convert.ToString(result));
```

<a name="uo-isonline-1ゲーム-スキルをオフラインで実行しない---直接スクリプト"></a>
#### 1。ゲーム スキルをオフラインで実行しない - 直接スクリプト

**引数と実行の流れ：**

- false は 0 と同等です。 return は Main を UseSkill に終了します。非表示はスキル名であるUseSkillの唯一のパラメータです。 1 では、スクリプトはスキルの使用を要求するだけです。結果はキャラクターとサーバーの状態によって異なります。
- このコマンドはローカル状態を読み取るだけです。 ping は送信されず、接続も一時停止もされず、インターネットの可用性も確認されません。読んだ後は接続が変わる可能性があります。 1 は、次のアクションの成功を保証するものではありません。

```csharp
if (Truth(Truth(UO.IsOnline()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isonline-2接続がない場合に接続を要求---スクリプト関数"></a>
#### 2。接続がない場合に接続を要求 - スクリプト関数

**引数と実行の流れ：**

- 0 との比較では、自動再接続設定ではなく、現在の接続がチェックされます。引数なしの Connect は、保存された設定を使用し、ログインの完了を待ちません。すでに開始されているログイン中にコマンドを繰り返しても、2 番目のセッションは作成されません。
- このコマンドはローカル状態を読み取るだけです。 ping は送信されず、接続も一時停止もされず、インターネットの可用性も確認されません。読んだ後は接続が変わる可能性があります。 1 は、次のアクションの成功を保証するものではありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline() == 0))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isonline-3制限時間内に世界の準備が整うまで待つ---シナリオ-クラス"></a>
#### 3。制限時間内に世界の準備が整うまで待つ - シナリオ クラス

**引数と実行の流れ：**

- WaitForWorld(timeoutMs) ​​は、組み込みコマンドではなく、完全に表示されるユーザー定義関数です。 5000 — ミリ秒単位のバジェット、UO.Wait(50) — チェック間隔。負の値は false を与えます。 0 では既製の世界のみが許可されます。 Timer は秒を測定するため、その差に 1000 を掛けます。自動一時停止を事前にオフにする必要があります。オフにしないとメインが終了します。この関数はConnect を呼び出しず、時間が経過しても開始された入力をキャンセルしません。
- このコマンドはローカル状態を読み取るだけです。 ping は送信されず、接続も一時停止もされず、インターネットの可用性も確認されません。読んだ後は接続が変わる可能性があります。 1 は、次のアクションの成功を保証するものではありません。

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
        if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
        {
            return null;
        }

        if (Truth(await WaitForWorld(5000)))
        {
            UO.UseSkill("Hiding");
        }

        return null;
    }

    async Task<dynamic> WaitForWorld(dynamic timeoutMs)
    {
        if (Truth(timeoutMs < 0))
        {
            return false;
        }

        var started = Environment.TickCount;
        while (!(Truth(UO.IsOnline())))
        {
            if (Truth((Environment.TickCount - started) * 1000.0 >= timeoutMs))
            {
                return false;
            }

            await Delay(50);
        }

        return true;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-isonline-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-isonline-uoisonline--uoisonline"></a>
#### `UO.IsOnline()` — `UO.IsOnline()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.IsOnline`](JA-Runtime-Helpers-E#helper-e487a1d4bacc6e0f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](JA-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int IsOnline() => bridge.IsOnline();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-online"></a>
## UO.Online

[Українська](UO-Topic-client-connection#uo-online) · [Русский](RU-UO-Topic-client-connection#uo-online) · [English](EN-UO-Topic-client-connection#uo-online) · [Deutsch](DE-UO-Topic-client-connection#uo-online) · [Français](FR-UO-Topic-client-connection#uo-online) · [Italiano](IT-UO-Topic-client-connection#uo-online) · [Español](ES-UO-Topic-client-connection#uo-online) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-online) · [日本語](JA-UO-Topic-client-connection#uo-online) · [한국어](KO-UO-Topic-client-connection#uo-online)

<a name="uo-online-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.Online();
```

現在のセッションがゲーム ワールド内にあるかどうか、およびそのゲーム接続が開いているかどうかを確認します。キャラクターの行動前や入力待ちの際に使用します。

<a name="uo-online-引数"></a>
### 引数

パラメータはありません。

<a name="uo-online-戻り値"></a>
### 戻り値

int。 1 - プレーヤー、ロードされたカード、およびアクティブなゲームソケットが同時に存在します。それ以外の場合は 0 。ログイン段階で開いているクライアント ウィンドウ、文字のリスト、または TCP 接続は、1 を意味しません。数値フラグ int: 1 (条件が満たされた)、0 (条件が満たされていない)。これは数値フラグです: C# チェック結果 != 0 または結果 == 0。 int と true/false の直接比較、および if (結果) は許可されません。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

<a name="uo-online-動作"></a>
### 動作

- パラメータがありません:serial、type、キャラクター名、IPは転送できません。 UO.Online()、UO.Connected()、UO.IsOnline() も同じことをチェックします。これは、特定のセッション所有者の状態であり、別のマネージャー プロファイルではありません。
- このコマンドはローカル状態を読み取るだけです。 ping は送信されず、接続も一時停止もされず、インターネットの可用性も確認されません。読んだ後は接続が変わる可能性があります。 1 は、次のアクションの成功を保証するものではありません。
- UO.Wait にはミリ秒かかります。接続が失われた場合は自動一時停止し、手動一時停止は例の実行を遅らせます。タイムアウト チェックは一時停止が解除された後にのみ続行されます。これらのコマンドは一時停止を解除せず、自動再接続を有効にしません。

<a name="uo-online-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-online-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.Online();
UO.Print("Online: " + Convert.ToString(result));
```

<a name="uo-online-1ゲーム-スキルをオフラインで実行しない---直接スクリプト"></a>
#### 1。ゲーム スキルをオフラインで実行しない - 直接スクリプト

**引数と実行の流れ：**

- false は 0 と同等です。 return は Main を UseSkill に終了します。非表示はスキル名であるUseSkillの唯一のパラメータです。 1 では、スクリプトはスキルの使用を要求するだけです。結果はキャラクターとサーバーの状態によって異なります。
- このコマンドはローカル状態を読み取るだけです。 ping は送信されず、接続も一時停止もされず、インターネットの可用性も確認されません。読んだ後は接続が変わる可能性があります。 1 は、次のアクションの成功を保証するものではありません。

```csharp
if (Truth(Truth(UO.Online()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-online-2接続がない場合に接続を要求---スクリプト関数"></a>
#### 2。接続がない場合に接続を要求 - スクリプト関数

**引数と実行の流れ：**

- 0 との比較では、自動再接続設定ではなく、現在の接続がチェックされます。引数なしの Connect は、保存された設定を使用し、ログインの完了を待ちません。すでに開始されているログイン中にコマンドを繰り返しても、2 番目のセッションは作成されません。
- このコマンドはローカル状態を読み取るだけです。 ping は送信されず、接続も一時停止もされず、インターネットの可用性も確認されません。読んだ後は接続が変わる可能性があります。 1 は、次のアクションの成功を保証するものではありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Online() == 0))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-online-3制限時間内に世界の準備が整うまで待つ---シナリオ-クラス"></a>
#### 3。制限時間内に世界の準備が整うまで待つ - シナリオ クラス

**引数と実行の流れ：**

- WaitForWorld(timeoutMs) ​​は、組み込みコマンドではなく、完全に表示されるユーザー定義関数です。 5000 — ミリ秒単位のバジェット、UO.Wait(50) — チェック間隔。負の値は false を与えます。 0 では既製の世界のみが許可されます。 Timer は秒を測定するため、その差に 1000 を掛けます。自動一時停止を事前にオフにする必要があります。オフにしないとメインが終了します。この関数はConnect を呼び出しず、時間が経過しても開始された入力をキャンセルしません。
- このコマンドはローカル状態を読み取るだけです。 ping は送信されず、接続も一時停止もされず、インターネットの可用性も確認されません。読んだ後は接続が変わる可能性があります。 1 は、次のアクションの成功を保証するものではありません。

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
        if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
        {
            return null;
        }

        if (Truth(await WaitForWorld(5000)))
        {
            UO.UseSkill("Hiding");
        }

        return null;
    }

    async Task<dynamic> WaitForWorld(dynamic timeoutMs)
    {
        if (Truth(timeoutMs < 0))
        {
            return false;
        }

        var started = Environment.TickCount;
        while (!(Truth(UO.Online())))
        {
            if (Truth((Environment.TickCount - started) * 1000.0 >= timeoutMs))
            {
                return false;
            }

            await Delay(50);
        }

        return true;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-online-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-online-uoonline--uoonline"></a>
#### `UO.Online()` — `UO.Online()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Online]`](Runtime-Helpers-C.md#helper-ca87f1a438835003).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](JA-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.IsOnline()
```

**API の作成:** これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](JA-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-resend"></a>
## UO.Resend

[Українська](UO-Topic-client-connection#uo-resend) · [Русский](RU-UO-Topic-client-connection#uo-resend) · [English](EN-UO-Topic-client-connection#uo-resend) · [Deutsch](DE-UO-Topic-client-connection#uo-resend) · [Français](FR-UO-Topic-client-connection#uo-resend) · [Italiano](IT-UO-Topic-client-connection#uo-resend) · [Español](ES-UO-Topic-client-connection#uo-resend) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-resend) · [日本語](JA-UO-Topic-client-connection#uo-resend) · [한국어](KO-UO-Topic-client-connection#uo-resend)

<a name="uo-resend-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.Resend();
```

世界を再同期するリクエストを送信します。

<a name="uo-resend-引数"></a>
### 引数

パラメータはありません。

<a name="uo-resend-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-resend-動作"></a>
### 動作

- Resync はゲーム スレッドで NetClient.Socket.Send_Resync を送信します。これは更新リクエストであり、再接続やデータ受信の確認ではありません。
- 例では、UO.Wait はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

<a name="uo-resend-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-resend-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.Resend");
UO.Resend();
```

<a name="uo-resend-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 世界を再同期するリクエストを送信します。

```csharp
UO.Resend();
```

<a name="uo-resend-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Resync はゲーム スレッドで NetClient.Socket.Send_Resync を送信します。これは更新リクエストであり、再接続やデータ受信の確認ではありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.Resend();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-resend-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 例では、UO.Wait はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.Resend();
        UO.Wait(500);
        UO.Print(UO.GetX());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-resend-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-resend-uoresend--uoresend"></a>
#### `UO.Resend()` — `UO.Resend()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-6#helper-6643cc21b6afb88c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Resync`](JA-Runtime-Helpers-D#helper-d2e129ec6a079fc8): `bridge.Resync()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "resend": bridge.Resync(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-shardname"></a>
## UO.ShardName

[Українська](UO-Topic-client-connection#uo-shardname) · [Русский](RU-UO-Topic-client-connection#uo-shardname) · [English](EN-UO-Topic-client-connection#uo-shardname) · [Deutsch](DE-UO-Topic-client-connection#uo-shardname) · [Français](FR-UO-Topic-client-connection#uo-shardname) · [Italiano](IT-UO-Topic-client-connection#uo-shardname) · [Español](ES-UO-Topic-client-connection#uo-shardname) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-shardname) · [日本語](JA-UO-Topic-client-connection#uo-shardname) · [한국어](KO-UO-Topic-client-connection#uo-shardname)

<a name="uo-shardname-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.ShardName();
```

シャード名を読み取ります。

<a name="uo-shardname-引数"></a>
### 引数

パラメータはありません。

<a name="uo-shardname-戻り値"></a>
### 戻り値

string — ブリッジフィールドのテキスト。ShardName;利用可能なデータがない場合は、空の文字列が可能です。これは接続記号ではなく、数字の ID でもありません。

<a name="uo-shardname-動作"></a>
### 動作

- ExecuteClientApiCompatibility は、プロファイルやサーバーの選択を変更せずに、bridge.ShardName を返します。
- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

<a name="uo-shardname-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-shardname-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.ShardName();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-shardname-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- シャード名を読み取ります。

```csharp
var value = UO.ShardName();
UO.Print(value);
```

<a name="uo-shardname-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- ExecuteClientApiCompatibility は、プロファイルやサーバーの選択を変更せずに、bridge.ShardName を返します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.ShardName();
    if (Truth(Len(value) > 0))
    {
        UO.TextPrint(value);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-shardname-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var before = UO.ShardName();
        UO.Wait(500);
        var after = UO.ShardName();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-shardname-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-shardname-uoshardname--uoshardname"></a>
#### `UO.ShardName()` — `UO.ShardName()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-9#helper-9ecd8c4659ef2bff).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`](JA-Runtime-Helpers-5#helper-5684d2f5dc1b72c2): `bridge.ShardName`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "shardname":

                case "profileshardname": return new InjectionValue(bridge.ShardName);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-shardpath"></a>
## UO.ShardPath

[Українська](UO-Topic-client-connection#uo-shardpath) · [Русский](RU-UO-Topic-client-connection#uo-shardpath) · [English](EN-UO-Topic-client-connection#uo-shardpath) · [Deutsch](DE-UO-Topic-client-connection#uo-shardpath) · [Français](FR-UO-Topic-client-connection#uo-shardpath) · [Italiano](IT-UO-Topic-client-connection#uo-shardpath) · [Español](ES-UO-Topic-client-connection#uo-shardpath) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-shardpath) · [日本語](JA-UO-Topic-client-connection#uo-shardpath) · [한국어](KO-UO-Topic-client-connection#uo-shardpath)

<a name="uo-shardpath-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.ShardPath();
```

現在のプロファイルのパスを読み取ります。

<a name="uo-shardpath-引数"></a>
### 引数

パラメータはありません。

<a name="uo-shardpath-戻り値"></a>
### 戻り値

string — ブリッジフィールドのテキスト。CurrentProfilePath;利用可能なデータがない場合は、空の文字列が可能です。これは接続記号ではなく、数字の ID でもありません。

<a name="uo-shardpath-動作"></a>
### 動作

- ExecuteClientApiCompatibility は、プロファイルやサーバーの選択を変更せずに、bridge.CurrentProfilePath を返します。
- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

<a name="uo-shardpath-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-shardpath-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.ShardPath();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-shardpath-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 現在のプロファイルのパスを読み取ります。

```csharp
var value = UO.ShardPath();
UO.Print(value);
```

<a name="uo-shardpath-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- ExecuteClientApiCompatibility は、プロファイルやサーバーの選択を変更せずに、bridge.CurrentProfilePath を返します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.ShardPath();
    if (Truth(Len(value) > 0))
    {
        UO.TextPrint(value);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-shardpath-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var before = UO.ShardPath();
        UO.Wait(500);
        var after = UO.ShardPath();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-shardpath-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-shardpath-uoshardpath--uoshardpath"></a>
#### `UO.ShardPath()` — `UO.ShardPath()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-C#helper-c573b56e1240b078).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath`](JA-Runtime-Helpers-0#helper-03791d9cd245078e): `bridge.CurrentProfilePath`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "shardpath":

                case "clientprofilepath": return new InjectionValue(bridge.CurrentProfilePath);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
