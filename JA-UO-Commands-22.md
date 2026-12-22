# UO コマンド 22

<a name="entry-api-uo-obstaclelookahead"></a>

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead"></a>
<a name="entry-api-uo-obstaclelookahead-uoobstaclelookahead"></a>
## UO.ObstacleLookAhead

[エントリーポイントの実装](JA-Runtime-Entry-Points#entry-uo-obstaclelookahead)

[Українська](UO-Topic-gameplay-settings#uo-obstaclelookahead) · [English](EN-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Русский](RU-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Français](FR-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Italiano](IT-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Español](ES-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [日本語](JA-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [한국어](KO-UO-Topic-gameplay-settings#uo-obstaclelookahead)

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-signatures"></a>
<a name="entry-api-uo-obstaclelookahead-c-シグネチャ"></a>
### C# シグネチャ

```csharp
int UO.ObstacleLookAhead();
void UO.ObstacleLookAhead(int value);
```

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-purpose"></a>
<a name="entry-api-uo-obstaclelookahead-用途"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 経路の先読み.

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-parameters"></a>
<a name="entry-api-uo-obstaclelookahead-パラメーター"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `int` | 経路の先読み. ワールドのタイル. 値は 0…5 に制限されます。 |

パラメーターはありません。 → getter.

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-returns"></a>
<a name="entry-api-uo-obstaclelookahead-戻り値"></a>
### 戻り値

`int` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `3`.

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-ownership"></a>
<a name="entry-api-uo-obstaclelookahead-有効範囲"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-behavior"></a>
<a name="entry-api-uo-obstaclelookahead-実際の動作"></a>
### 実際の動作

Step は実行ごとの範囲を制限した回避プランナーを使います。探索は小分けで実行し、予算 0 では迂回を探しません。先読み 0 でも次のタイルは確認します。MoveTo 経路は独自の明示引数を持ちます。

`InjectionRuntimeState.ObstacleLookAhead → BackNewbieNavigationRoute.IsClearAhead`.

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-examples"></a>
<a name="entry-api-uo-obstaclelookahead-単独で実行できる例"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
int current = UO.ObstacleLookAhead();
UO.Print("ObstacleLookAhead: " + current);
```

```csharp
UO.AutoNavigateAroundObstacles(true);
UO.ObstacleLookAhead(5);
UO.Print("Look-ahead: " + UO.ObstacleLookAhead());
UO.Print("Step result: " + UO.Step(2, false));
```

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-chat"></a>
<a name="entry-api-uo-obstaclelookahead-チャットから実行"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,ObstacleLookAhead
,ObstacleLookAhead 5
```

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-related"></a>
<a name="entry-api-uo-obstaclelookahead-関連コマンド"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.AutoNavigateAroundObstacles](JA-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [UO.ObstacleScanDistance](JA-UO-Topic-gameplay-settings#uo-obstaclescandistance)


<a name="entry-api-uo-obstaclescandistance"></a>

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance"></a>
<a name="entry-api-uo-obstaclescandistance-uoobstaclescandistance"></a>
## UO.ObstacleScanDistance

[エントリーポイントの実装](JA-Runtime-Entry-Points#entry-uo-obstaclescandistance)

[Українська](UO-Topic-gameplay-settings#uo-obstaclescandistance) · [English](EN-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Русский](RU-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Français](FR-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Italiano](IT-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Español](ES-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [日本語](JA-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [한국어](KO-UO-Topic-gameplay-settings#uo-obstaclescandistance)

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-signatures"></a>
<a name="entry-api-uo-obstaclescandistance-c-シグネチャ"></a>
### C# シグネチャ

```csharp
int UO.ObstacleScanDistance();
void UO.ObstacleScanDistance(int value);
```

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-purpose"></a>
<a name="entry-api-uo-obstaclescandistance-用途"></a>
### 用途

引数なしで読み取り、引数を1つ指定して変更 — 横方向の迂回範囲.

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-parameters"></a>
<a name="entry-api-uo-obstaclescandistance-パラメーター"></a>
### パラメーター

| パラメーター | 型 | 意味 |
| --- | --- | --- |
| `value` | `int` | 横方向の迂回範囲. ワールドのタイル. 値は 0…5 に制限されます。 |

パラメーターはありません。 → getter.

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-returns"></a>
<a name="entry-api-uo-obstaclescandistance-戻り値"></a>
### 戻り値

`int` — 現在の値を返します。読み取りでは操作を開始しません。設定メソッドの戻り値は void です。

初期値: `2`.

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-ownership"></a>
<a name="entry-api-uo-obstaclescandistance-有効範囲"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-behavior"></a>
<a name="entry-api-uo-obstaclescandistance-実際の動作"></a>
### 実際の動作

Step は実行ごとの範囲を制限した回避プランナーを使います。探索は小分けで実行し、予算 0 では迂回を探しません。先読み 0 でも次のタイルは確認します。MoveTo 経路は独自の明示引数を持ちます。

`InjectionRuntimeState.ObstacleScanDistance → bounded Step detour planner`.

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-examples"></a>
<a name="entry-api-uo-obstaclescandistance-単独で実行できる例"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
int current = UO.ObstacleScanDistance();
UO.Print("ObstacleScanDistance: " + current);
```

```csharp
UO.AutoNavigateAroundObstacles(true);
UO.ObstacleScanDistance(0);
UO.Print("No detour search: " + UO.ObstacleScanDistance());
UO.ObstacleScanDistance(3);
UO.Print("Lateral budget: " + UO.ObstacleScanDistance());
```

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-chat"></a>
<a name="entry-api-uo-obstaclescandistance-チャットから実行"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,ObstacleScanDistance
,ObstacleScanDistance 3
```

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-related"></a>
<a name="entry-api-uo-obstaclescandistance-関連コマンド"></a>
### 関連コマンド

[実行状態とゲーム設定](JA-Script-Gameplay-Settings) · [UO.AutoNavigateAroundObstacles](JA-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [UO.ObstacleLookAhead](JA-UO-Topic-gameplay-settings#uo-obstaclelookahead)


<a name="entry-api-uo-online"></a>

[Українська](UO-Commands-24#entry-api-uo-online) · [Русский](RU-UO-Commands-24#entry-api-uo-online) · [English](EN-UO-Commands-18#entry-api-uo-online) · [Deutsch](DE-UO-Commands-20#entry-api-uo-online) · [Français](FR-UO-Commands-20#entry-api-uo-online) · [Italiano](IT-UO-Commands-20#entry-api-uo-online) · [Español](ES-UO-Commands-20#entry-api-uo-online) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-online) · [日本語](JA-UO-Commands-22#entry-api-uo-online) · [한국어](KO-UO-Commands-20#entry-api-uo-online)

<a name="entry-api-uo-online-uoonline"></a>
## UO.Online

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-online-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.Online();
```

現在のセッションがゲーム ワールド内にあるかどうか、およびそのゲーム接続が開いているかどうかを確認します。キャラクターの行動前や入力待ちの際に使用します。

<a name="entry-api-uo-online-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-online-戻り値"></a>
### 戻り値

int。 1 - プレーヤー、ロードされたカード、およびアクティブなゲームソケットが同時に存在します。それ以外の場合は 0 。ログイン段階で開いているクライアント ウィンドウ、文字のリスト、または TCP 接続は、1 を意味しません。数値フラグ int: 1 (条件が満たされた)、0 (条件が満たされていない)。これは数値フラグです: C# チェック結果 != 0 または結果 == 0。 int と true/false の直接比較、および if (結果) は許可されません。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

<a name="entry-api-uo-online-動作"></a>
### 動作

- パラメータがありません:serial、type、キャラクター名、IPは転送できません。 UO.Online()、UO.Connected()、UO.IsOnline() も同じことをチェックします。これは、特定のセッション所有者の状態であり、別のマネージャー プロファイルではありません。
- このコマンドはローカル状態を読み取るだけです。 ping は送信されず、接続も一時停止もされず、インターネットの可用性も確認されません。読んだ後は接続が変わる可能性があります。 1 は、次のアクションの成功を保証するものではありません。
- UO.Wait にはミリ秒かかります。接続が失われた場合は自動一時停止し、手動一時停止は例の実行を遅らせます。タイムアウト チェックは一時停止が解除された後にのみ続行されます。これらのコマンドは一時停止を解除せず、自動再接続を有効にしません。

<a name="entry-api-uo-online-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-online-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.Online();
UO.Print("Online: " + Convert.ToString(result));
```

<a name="entry-api-uo-online-1ゲーム-スキルをオフラインで実行しない---直接スクリプト"></a>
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

<a name="entry-api-uo-online-2接続がない場合に接続を要求---スクリプト関数"></a>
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

<a name="entry-api-uo-online-3制限時間内に世界の準備が整うまで待つ---シナリオ-クラス"></a>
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
<a name="entry-api-uo-online-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-online-uoonline--uoonline"></a>
#### `UO.Online()` — `UO.Online()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Online]`](JA-Runtime-Helpers-C#helper-ca87f1a438835003).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](JA-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.IsOnline()
```

**API の作成:** これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](JA-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-opendoor"></a>

<a name="entry-api-uo-opendoor-uoopendoor"></a>
## UO.OpenDoor

[Українська](UO-Topic-movement-Part-2#uo-opendoor) · [Русский](RU-UO-Topic-movement-Part-2#uo-opendoor) · [English](EN-UO-Topic-movement-Part-2#uo-opendoor) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-opendoor) · [Français](FR-UO-Topic-movement-Part-2#uo-opendoor) · [Italiano](IT-UO-Topic-movement-Part-2#uo-opendoor) · [Español](ES-UO-Topic-movement-Part-2#uo-opendoor) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-opendoor) · [日本語](JA-UO-Topic-movement-Part-2#uo-opendoor) · [한국어](KO-UO-Topic-movement-Part-2#uo-opendoor)

<a name="entry-api-uo-opendoor-uo-opendoor-c-のシグネチャ"></a>
<a name="entry-api-uo-opendoor-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.OpenDoor();
```

キャラクターにドアを開けるよう要求します。

<a name="entry-api-uo-opendoor-uo-opendoor-引数"></a>
<a name="entry-api-uo-opendoor-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-opendoor-uo-opendoor-戻り値"></a>
<a name="entry-api-uo-opendoor-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="entry-api-uo-opendoor-uo-opendoor-動作"></a>
<a name="entry-api-uo-opendoor-動作"></a>
### 動作

- OpenDoor は Invoke 経由で GameActions.OpenDoor を呼び出します。シリアルドアは受け入れられません。検索ルールと検出ルールは GameActions/server に属します。
- 例では、UO.Wait はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

<a name="entry-api-uo-opendoor-uo-opendoor-単独で実行できる-c-スクリプト"></a>
<a name="entry-api-uo-opendoor-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-opendoor-uo-opendoor-簡単な例"></a>
<a name="entry-api-uo-opendoor-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.OpenDoor");
UO.OpenDoor();
```

<a name="entry-api-uo-opendoor-uo-opendoor-1直接呼び出し---直接スクリプト"></a>
<a name="entry-api-uo-opendoor-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- キャラクターにドアを開けるよう要求します。

```csharp
UO.OpenDoor();
```

<a name="entry-api-uo-opendoor-uo-opendoor-2明示的なオプション---スクリプト関数"></a>
<a name="entry-api-uo-opendoor-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- OpenDoor は Invoke 経由で GameActions.OpenDoor を呼び出します。シリアルドアは受け入れられません。検索ルールと検出ルールは GameActions/server に属します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.OpenDoor();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-opendoor-uo-opendoor-3完全なヘルパー関数---スクリプト-クラス"></a>
<a name="entry-api-uo-opendoor-3完全なヘルパー関数---スクリプト-クラス"></a>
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
        UO.OpenDoor();
        UO.Wait(250);
        UO.Print("Door request sent");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-opendoor-uo-opendoor-コマンドの実装"></a>
<a name="entry-api-uo-opendoor-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-opendoor-uo-opendoor-uoopendoor--uoopendoor"></a>
<a name="entry-api-uo-opendoor-uoopendoor--uoopendoor"></a>
#### `UO.OpenDoor()` — `UO.OpenDoor()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-C#helper-c0d3da23d94e3998).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenDoor`](JA-Runtime-Helpers-D#helper-ddf8ee58689cc375): `bridge.OpenDoor()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "opendoor": bridge.OpenDoor(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---


<a name="entry-api-uo-paralyzed"></a>

[Українська](UO-Commands-24#entry-api-uo-paralyzed) · [Русский](RU-UO-Commands-24#entry-api-uo-paralyzed) · [English](EN-UO-Commands-19#entry-api-uo-paralyzed) · [Deutsch](DE-UO-Commands-20#entry-api-uo-paralyzed) · [Français](FR-UO-Commands-20#entry-api-uo-paralyzed) · [Italiano](IT-UO-Commands-20#entry-api-uo-paralyzed) · [Español](ES-UO-Commands-20#entry-api-uo-paralyzed) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-paralyzed) · [日本語](JA-UO-Commands-22#entry-api-uo-paralyzed) · [한국어](KO-UO-Commands-20#entry-api-uo-paralyzed)

<a name="entry-api-uo-paralyzed-uoparalyzed"></a>
## UO.Paralyzed

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-paralyzed-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.Paralyzed();
int UO.Paralyzed(object? value);
```

クライアントが認識しているキャラクターの麻痺フラグを確認します。

<a name="entry-api-uo-paralyzed-引数"></a>
### 引数

- `value` - オプションの serial/ID mobile: 数値、16 進文字列、self、lasttarget、またはその他の標準オブジェクト名または AddObject 名。これはgraphic/typeではありません。引数なしでは、self が使用されます。不明な名前は 0 で解決されています。ターゲットが開かない。

<a name="entry-api-uo-paralyzed-戻り値"></a>
### 戻り値

数値フラグ int: 1 (条件が満たされた) - ロードされた mobile にはフラグ IsParalyzed があります。 0 (条件が満たされていない) - フラグなし、mobile 不明、削除済み、またはオブジェクトがアイテムです。これは麻痺の時間ではなく、0 の結果として動ける能力を保証するものではありません。

<a name="entry-api-uo-paralyzed-動作"></a>
### 動作

- Paralyzed を使用して麻痺フラグを確認します。バリアント Is/Get、GetParalisa、Frozen、および GetLocked は同じフラグを読み取ります。
- このコマンドはローカル データのみを読み取ります。麻痺を適用または解除したり、麻痺が終了するのを待ったり、サーバーに更新リクエストを送信したりすることはありません。
- このコマンドの結果はタイプ int です: if (value != 0) または if (value == 0) を使用します。 true/false および C# の if (値) との直接比較は許可されません。値は数量や ID ではなく、フラグの意味を保持します。

<a name="entry-api-uo-paralyzed-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-paralyzed-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.Paralyzed();
UO.Print("Paralyzed: " + Convert.ToString(result));
```

<a name="entry-api-uo-paralyzed-1-true---直接スクリプトで自分自身をテストしてください"></a>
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

<a name="entry-api-uo-paralyzed-2選択されたチェックmobile---スクリプト関数"></a>
#### 2。選択されたチェックmobile - スクリプト関数

**引数と実行の流れ：**

- target には、最後のターゲットの 16 進文字列 serial が格納されます。 IsNpc は、プレーヤーを含むロードされた mobile であることを確認します。
- 引数を指定したコマンドはターゲットを読み取ります。彼女は新しいキャラクターを選択したり、lasttarget を変更したりしません。

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-paralyzed-3麻痺が解除されるまでの待ち時間を制限---シナリオクラス"></a>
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-paralyzed-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-paralyzed-uoparalyzed--uoparalyzed"></a>
#### `UO.Paralyzed()` — `UO.Paralyzed()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-5#helper-54eaf71af84ac0d0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](JA-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "paralyzed": return new InjectionValue(bridge.GetLocked(bridge.Self));
```

<a name="entry-api-uo-paralyzed-uoparalyzedvalue--uoparalyzedany"></a>
#### `UO.Paralyzed(value)` — `UO.Paralyzed(Any)`

**引数:** `value` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Paralyzed]`](JA-Runtime-Helpers-A#helper-ae0a936722d56b88).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](JA-Runtime-Helpers-3#helper-3af2b32770c25baa).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](JA-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**API の作成:** これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](JA-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-partyacceptinvite"></a>

[Українська](UO-Commands-24#entry-api-uo-partyacceptinvite) · [Русский](RU-UO-Commands-24#entry-api-uo-partyacceptinvite) · [English](EN-UO-Commands-19#entry-api-uo-partyacceptinvite) · [Deutsch](DE-UO-Commands-20#entry-api-uo-partyacceptinvite) · [Français](FR-UO-Commands-20#entry-api-uo-partyacceptinvite) · [Italiano](IT-UO-Commands-20#entry-api-uo-partyacceptinvite) · [Español](ES-UO-Commands-20#entry-api-uo-partyacceptinvite) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-partyacceptinvite) · [日本語](JA-UO-Commands-22#entry-api-uo-partyacceptinvite) · [한국어](KO-UO-Commands-20#entry-api-uo-partyacceptinvite)

<a name="entry-api-uo-partyacceptinvite-uopartyacceptinvite"></a>
## UO.PartyAcceptInvite

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-partyacceptinvite-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.PartyAcceptInvite();
```

保存されたグループへの招待を受け入れます。

<a name="entry-api-uo-partyacceptinvite-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-partyacceptinvite-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="entry-api-uo-partyacceptinvite-動作"></a>
### 動作

- PartyAcceptInvite Party.Inviter がゼロ以外の場合、RequestPartyAccept を送信し、ローカルで Leader=Inviter を割り当て、Inviter をクリアします。招待がなければアクションはありません。
- 例では、UO.Wait はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

<a name="entry-api-uo-partyacceptinvite-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-partyacceptinvite-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.PartyAcceptInvite");
UO.PartyAcceptInvite();
```

<a name="entry-api-uo-partyacceptinvite-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 保存されたグループへの招待を受け入れます。

```csharp
UO.PartyAcceptInvite();
```

<a name="entry-api-uo-partyacceptinvite-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- PartyAcceptInvite Party.Inviter がゼロ以外の場合、RequestPartyAccept を送信し、ローカルで Leader=Inviter を割り当て、Inviter をクリアします。招待がなければアクションはありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.PartyAcceptInvite();
    UO.Print(UO.InParty());
    return null;
}
```

<a name="entry-api-uo-partyacceptinvite-3完全なヘルパー関数---スクリプト-クラス"></a>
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
        UO.PartyAcceptInvite();
        UO.Wait(500);
        UO.Print(UO.GetArrayLength(UO.PartyMembersList()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-partyacceptinvite-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-partyacceptinvite-uopartyacceptinvite--uopartyacceptinvite"></a>
#### `UO.PartyAcceptInvite()` — `UO.PartyAcceptInvite()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-7#helper-7e84cbf9516be394).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyAcceptInvite`](JA-Runtime-Helpers-2#helper-27205c40bd7c2bd4): `bridge.PartyAcceptInvite()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "partyacceptinvite": bridge.PartyAcceptInvite(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-partycanlootme"></a>

[Українська](UO-Commands-24#entry-api-uo-partycanlootme) · [Русский](RU-UO-Commands-24#entry-api-uo-partycanlootme) · [English](EN-UO-Commands-19#entry-api-uo-partycanlootme) · [Deutsch](DE-UO-Commands-20#entry-api-uo-partycanlootme) · [Français](FR-UO-Commands-20#entry-api-uo-partycanlootme) · [Italiano](IT-UO-Commands-20#entry-api-uo-partycanlootme) · [Español](ES-UO-Commands-20#entry-api-uo-partycanlootme) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-partycanlootme) · [日本語](JA-UO-Commands-22#entry-api-uo-partycanlootme) · [한국어](KO-UO-Commands-20#entry-api-uo-partycanlootme)

<a name="entry-api-uo-partycanlootme-uopartycanlootme"></a>
## UO.PartyCanLootMe

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-partycanlootme-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.PartyCanLootMe(object? value);
```

パーティーメンバーが死体からアイテムを削除できるかどうかを変更します。

<a name="entry-api-uo-partycanlootme-引数"></a>
### 引数

- `value` - 0 がオフになります。ゼロ以外の整数にはすべてが含まれます。

<a name="entry-api-uo-partycanlootme-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="entry-api-uo-partycanlootme-動作"></a>
### 動作

- PartyCanLoot はローカルで Party.CanLoot を設定し、RequestPartyLootState (有効) を呼び出します。ゼロ以外の値はオンになり、0はオフになります。サーバーは引き続きルールをチェックします。
- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

<a name="entry-api-uo-partycanlootme-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-partycanlootme-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.PartyCanLootMe");
UO.PartyCanLootMe(1);
```

<a name="entry-api-uo-partycanlootme-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- パーティーメンバーが死体からアイテムを削除できるかどうかを変更します。

```csharp
UO.PartyCanLootMe(1);
```

<a name="entry-api-uo-partycanlootme-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- PartyCanLoot はローカルで Party.CanLoot を設定し、RequestPartyLootState (有効) を呼び出します。ゼロ以外の値はオンになり、0はオフになります。サーバーは引き続きルールをチェックします。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.PartyCanLootMe(0);
    return null;
}
```

<a name="entry-api-uo-partycanlootme-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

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
        ApplyMode(1);
        return null;
    }

    void ApplyMode(dynamic mode)
    {
        UO.PartyCanLootMe(mode);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-partycanlootme-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-partycanlootme-uopartycanlootmevalue--uopartycanlootmeany"></a>
#### `UO.PartyCanLootMe(value)` — `UO.PartyCanLootMe(Any)`

**引数:** `value` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-8#helper-8e3b20d44576e177).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyCanLoot`](JA-Runtime-Helpers-1#helper-1f2ec060ab360d7d): `bridge.PartyCanLoot(Arg(0) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "partycanlootme": bridge.PartyCanLoot(Arg(0) != 0); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-partydeclineinvite"></a>

[Українська](UO-Commands-24#entry-api-uo-partydeclineinvite) · [Русский](RU-UO-Commands-24#entry-api-uo-partydeclineinvite) · [English](EN-UO-Commands-19#entry-api-uo-partydeclineinvite) · [Deutsch](DE-UO-Commands-20#entry-api-uo-partydeclineinvite) · [Français](FR-UO-Commands-20#entry-api-uo-partydeclineinvite) · [Italiano](IT-UO-Commands-20#entry-api-uo-partydeclineinvite) · [Español](ES-UO-Commands-20#entry-api-uo-partydeclineinvite) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-partydeclineinvite) · [日本語](JA-UO-Commands-22#entry-api-uo-partydeclineinvite) · [한국어](KO-UO-Commands-20#entry-api-uo-partydeclineinvite)

<a name="entry-api-uo-partydeclineinvite-uopartydeclineinvite"></a>
## UO.PartyDeclineInvite

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-partydeclineinvite-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.PartyDeclineInvite();
```

保存されたグループへの招待を拒否します。

<a name="entry-api-uo-partydeclineinvite-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-partydeclineinvite-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="entry-api-uo-partydeclineinvite-動作"></a>
### 動作

- PartyDeclineInvite Party.Inviter がゼロ以外の場合、Send_PartyDecline を送信し、Inviter をクリアします。招待がなければアクションはありません。
- 例では、UO.Wait はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

<a name="entry-api-uo-partydeclineinvite-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-partydeclineinvite-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.PartyDeclineInvite");
UO.PartyDeclineInvite();
```

<a name="entry-api-uo-partydeclineinvite-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 保存されたグループへの招待を拒否します。

```csharp
UO.PartyDeclineInvite();
```

<a name="entry-api-uo-partydeclineinvite-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- PartyDeclineInvite Party.Inviter がゼロ以外の場合、Send_PartyDecline を送信し、Inviter をクリアします。招待がなければアクションはありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.PartyDeclineInvite();
    UO.Print(UO.InParty());
    return null;
}
```

<a name="entry-api-uo-partydeclineinvite-3完全なヘルパー関数---スクリプト-クラス"></a>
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
        UO.PartyDeclineInvite();
        UO.Wait(500);
        UO.Print(UO.GetArrayLength(UO.PartyMembersList()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-partydeclineinvite-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-partydeclineinvite-uopartydeclineinvite--uopartydeclineinvite"></a>
#### `UO.PartyDeclineInvite()` — `UO.PartyDeclineInvite()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-7#helper-7ce7397bff30c9c4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyDeclineInvite`](JA-Runtime-Helpers-4#helper-4dd2b45d8ec7b8b8): `bridge.PartyDeclineInvite()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "partydeclineinvite": bridge.PartyDeclineInvite(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-partyleave"></a>

[Українська](UO-Commands-24#entry-api-uo-partyleave) · [Русский](RU-UO-Commands-24#entry-api-uo-partyleave) · [English](EN-UO-Commands-19#entry-api-uo-partyleave) · [Deutsch](DE-UO-Commands-20#entry-api-uo-partyleave) · [Français](FR-UO-Commands-20#entry-api-uo-partyleave) · [Italiano](IT-UO-Commands-20#entry-api-uo-partyleave) · [Español](ES-UO-Commands-20#entry-api-uo-partyleave) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-partyleave) · [日本語](JA-UO-Commands-22#entry-api-uo-partyleave) · [한국어](KO-UO-Commands-20#entry-api-uo-partyleave)

<a name="entry-api-uo-partyleave-uopartyleave"></a>
## UO.PartyLeave

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-partyleave-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.PartyLeave();
```

現在のキャラクターにグループからの脱退を要求します。

<a name="entry-api-uo-partyleave-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-partyleave-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="entry-api-uo-partyleave-動作"></a>
### 動作

- PartyLeave プレイヤーがいる場合、GameActions.RequestPartyQuit(_world.Player); を呼び出します。 Player がないと何も送信されません。
- 例では、UO.Wait はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

<a name="entry-api-uo-partyleave-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-partyleave-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.PartyLeave");
UO.PartyLeave();
```

<a name="entry-api-uo-partyleave-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 現在のキャラクターにグループからの脱退を要求します。

```csharp
UO.PartyLeave();
```

<a name="entry-api-uo-partyleave-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- PartyLeave プレイヤーがいる場合、GameActions.RequestPartyQuit(_world.Player); を呼び出します。 Player がないと何も送信されません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.InParty()))
    {
        UO.PartyLeave();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-partyleave-3完全なヘルパー関数---スクリプト-クラス"></a>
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
        UO.PartyLeave();
        UO.Wait(500);
        UO.Print(UO.InParty());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-partyleave-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-partyleave-uopartyleave--uopartyleave"></a>
#### `UO.PartyLeave()` — `UO.PartyLeave()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-7#helper-7753cf59007b65e8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyLeave`](JA-Runtime-Helpers-E#helper-ec77b11e3257b27d): `bridge.PartyLeave()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "partyleave": bridge.PartyLeave(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-partymemberslist"></a>

[Українська](UO-Commands-24#entry-api-uo-partymemberslist) · [Русский](RU-UO-Commands-24#entry-api-uo-partymemberslist) · [English](EN-UO-Commands-19#entry-api-uo-partymemberslist) · [Deutsch](DE-UO-Commands-20#entry-api-uo-partymemberslist) · [Français](FR-UO-Commands-20#entry-api-uo-partymemberslist) · [Italiano](IT-UO-Commands-20#entry-api-uo-partymemberslist) · [Español](ES-UO-Commands-20#entry-api-uo-partymemberslist) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-partymemberslist) · [日本語](JA-UO-Commands-22#entry-api-uo-partymemberslist) · [한국어](KO-UO-Commands-20#entry-api-uo-partymemberslist)

<a name="entry-api-uo-partymemberslist-uopartymemberslist"></a>
## UO.PartyMembersList

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-partymemberslist-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.PartyMembersList();
```

Bridge は空ではない Party.Members エントリをフィルタリングして除外し、リスト順に serial を保存します。

<a name="entry-api-uo-partymemberslist-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-partymemberslist-戻り値"></a>
### 戻り値

地元の Party.Members からの int serial メンバーを配列します。空のエントリ/Serial=0は除外されます。配列は空である可能性があります。

<a name="entry-api-uo-partymemberslist-動作"></a>
### 動作

- Bridge は空ではない Party.Members エントリをフィルタリングして除外し、リスト順に serial を保存します。この呼び出しではサーバーからグループが更新されず、メンバーも招待されません。
- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

<a name="entry-api-uo-partymemberslist-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-partymemberslist-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.PartyMembersList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-partymemberslist-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- Bridge は空ではない Party.Members エントリをフィルタリングして除外し、リスト順に serial を保存します。

```csharp
var members = UO.PartyMembersList();
UO.Print(UO.GetArrayLength(members));
```

<a name="entry-api-uo-partymemberslist-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Bridge は空ではない Party.Members エントリをフィルタリングして除外し、リスト順に serial を保存します。この呼び出しではサーバーからグループが更新されず、メンバーも招待されません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var members = UO.PartyMembersList();
    if (Truth(UO.GetArrayLength(members) > 0))
    {
        UO.Print(Hex(members[0]));
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-partymemberslist-3完全なヘルパー関数---スクリプト-クラス"></a>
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
        var before = UO.PartyMembersList();
        UO.Wait(500);
        var after = UO.PartyMembersList();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-partymemberslist-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-partymemberslist-uopartymemberslist--uopartymemberslist"></a>
#### `UO.PartyMembersList()` — `UO.PartyMembersList()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-F#helper-f57d4a0c8a2f4e9d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyMembersList`](JA-Runtime-Helpers-E#helper-e7392d5628e42c16): `bridge.PartyMembersList()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "partymemberslist":

                    return new InjectionValue(bridge.PartyMembersList().Select(serial => new InjectionValue(serial)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-partyprivatemessageto"></a>

[Українська](UO-Commands-24#entry-api-uo-partyprivatemessageto) · [Русский](RU-UO-Commands-24#entry-api-uo-partyprivatemessageto) · [English](EN-UO-Commands-19#entry-api-uo-partyprivatemessageto) · [Deutsch](DE-UO-Commands-20#entry-api-uo-partyprivatemessageto) · [Français](FR-UO-Commands-20#entry-api-uo-partyprivatemessageto) · [Italiano](IT-UO-Commands-20#entry-api-uo-partyprivatemessageto) · [Español](ES-UO-Commands-20#entry-api-uo-partyprivatemessageto) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-partyprivatemessageto) · [日本語](JA-UO-Commands-22#entry-api-uo-partyprivatemessageto) · [한국어](KO-UO-Commands-21#entry-api-uo-partyprivatemessageto)

<a name="entry-api-uo-partyprivatemessageto-uopartyprivatemessageto"></a>
## UO.PartyPrivateMessageTo

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-partyprivatemessageto-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.PartyPrivateMessageTo(object? objID, object? msg);
```

グループメンバーにプライベートメッセージを送信します。

<a name="entry-api-uo-partyprivatemessageto-引数"></a>
### 引数

- `objID` — シリアル/ID オブジェクト: int、数値/16 進文字列、または確立されたエイリアス (例: "lasttarget")。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `msg` — テキスト経由 ToString;送信済みとして保存されます。

<a name="entry-api-uo-partyprivatemessageto-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="entry-api-uo-partyprivatemessageto-動作"></a>
### 動作

- PartySay は Text(1) と Arg(0) を取得します。 GameActions.SayParty(テキスト、serial) は、送信されたserial にメッセージをアドレス指定します。順序は、最初に ObjID、次に Msg です。
- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

<a name="entry-api-uo-partyprivatemessageto-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-partyprivatemessageto-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.PartyPrivateMessageTo");
UO.PartyPrivateMessageTo("lasttarget", "Ready");
```

<a name="entry-api-uo-partyprivatemessageto-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- グループメンバーにプライベートメッセージを送信します。

```csharp
UO.PartyPrivateMessageTo("lasttarget", "Ready");
```

<a name="entry-api-uo-partyprivatemessageto-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- PartySay は Text(1) と Arg(0) を取得します。 GameActions.SayParty(テキスト、serial) は、送信されたserial にメッセージをアドレス指定します。順序は、最初に ObjID、次に Msg です。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)))
    {
        UO.PartyPrivateMessageTo(id, "Ready");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-partyprivatemessageto-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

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
        SendPartyMessage(UO.GetSerial("lasttarget"), "Ready");
        return null;
    }

    void SendPartyMessage(dynamic id, dynamic message)
    {
        if (Truth(id != "0x00000000") && Truth(Len(message) > 0))
        {
            UO.PartyPrivateMessageTo(id, message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-partyprivatemessageto-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-partyprivatemessageto-uopartyprivatemessagetoobjid-msg--uopartyprivatemessagetoanyany"></a>
#### `UO.PartyPrivateMessageTo(objID, msg)` — `UO.PartyPrivateMessageTo(Any,Any)`

**引数:** `objID` (Any), `msg` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-8#helper-8773db800170fd7c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartySay`](JA-Runtime-Helpers-5#helper-5b4dd54cb4f3c7c1): `bridge.PartySay(Text(1), Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "partyprivatemessageto": bridge.PartySay(Text(1), Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-partysay"></a>

[Українська](UO-Commands-24#entry-api-uo-partysay) · [Русский](RU-UO-Commands-24#entry-api-uo-partysay) · [English](EN-UO-Commands-19#entry-api-uo-partysay) · [Deutsch](DE-UO-Commands-20#entry-api-uo-partysay) · [Français](FR-UO-Commands-20#entry-api-uo-partysay) · [Italiano](IT-UO-Commands-20#entry-api-uo-partysay) · [Español](ES-UO-Commands-20#entry-api-uo-partysay) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-partysay) · [日本語](JA-UO-Commands-22#entry-api-uo-partysay) · [한국어](KO-UO-Commands-21#entry-api-uo-partysay)

<a name="entry-api-uo-partysay-uopartysay"></a>
## UO.PartySay

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-partysay-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.PartySay(object? msg);
```

グループ全体にメッセージを送信します。

<a name="entry-api-uo-partysay-引数"></a>
### 引数

- `msg` — テキスト経由 ToString;送信済みとして保存されます。

<a name="entry-api-uo-partysay-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="entry-api-uo-partysay-動作"></a>
### 動作

- GameActions.SayParty(テキスト、0) を呼び出します。 Null serial はグループ メッセージを意味します。グループの構成と配信はサーバーによって決定されます。
- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

<a name="entry-api-uo-partysay-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-partysay-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.PartySay");
UO.PartySay("Ready");
```

<a name="entry-api-uo-partysay-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- グループ全体にメッセージを送信します。

```csharp
UO.PartySay("Ready");
```

<a name="entry-api-uo-partysay-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- GameActions.SayParty(テキスト、0) を呼び出します。 Null serial はグループ メッセージを意味します。グループの構成と配信はサーバーによって決定されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var message = "Ready";
    if (Truth(UO.IsOnline()))
    {
        UO.PartySay(message);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-partysay-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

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
        SendText("Ready");
        return null;
    }

    void SendText(dynamic message)
    {
        if (Truth(Len(message) > 0))
        {
            UO.PartySay(message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-partysay-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-partysay-uopartysaymsg--uopartysayany"></a>
#### `UO.PartySay(msg)` — `UO.PartySay(Any)`

**引数:** `msg` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-1#helper-1e4971317e7327c9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartySay`](JA-Runtime-Helpers-5#helper-5b4dd54cb4f3c7c1): `bridge.PartySay(Text(0), 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "partysay": bridge.PartySay(Text(0), 0); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-petscurrent"></a>

[Українська](UO-Commands-24#entry-api-uo-petscurrent) · [Русский](RU-UO-Commands-24#entry-api-uo-petscurrent) · [English](EN-UO-Commands-19#entry-api-uo-petscurrent) · [Deutsch](DE-UO-Commands-20#entry-api-uo-petscurrent) · [Français](FR-UO-Commands-21#entry-api-uo-petscurrent) · [Italiano](IT-UO-Commands-20#entry-api-uo-petscurrent) · [Español](ES-UO-Commands-20#entry-api-uo-petscurrent) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-petscurrent) · [日本語](JA-UO-Commands-22#entry-api-uo-petscurrent) · [한국어](KO-UO-Commands-21#entry-api-uo-petscurrent)

<a name="entry-api-uo-petscurrent-uopetscurrent"></a>
## UO.PetsCurrent

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-petscurrent-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.PetsCurrent();
```

キャラクターに次の飼い慣らされたクリーチャーまたは召喚されたクリーチャーのための十分なスペースがあるかどうかを事前に判断するのに役立ちます。 Followers は占有されている制御スロットを示し、FollowersMax はその合計制限を示します。これは近くにいる動物の数や移動コマンドFollowではありません。
キャラクターのステータス カウンター、つまり占有されているペット コントロール スロットを読み取ります。

<a name="entry-api-uo-petscurrent-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-petscurrent-戻り値"></a>
### 戻り値

int - 占有されているペット コントロール スロット、クライアント モデルの 0..255。 0 は、実際の値である場合もあれば、データがない場合もあれば、紛失または破壊されたプレーヤーである場合もあります。これは数量であり、bool、ID、type ではありません。1 は 1 単位を意味し、成功ではありません。このコマンドはオブジェクトを反復処理せず、配列を返しません。

<a name="entry-api-uo-petscurrent-動作"></a>
### 動作

- たとえば、5 の 3 は占有されていますが、スロット 2 は空いています。値4は、1つのスロットに4体のクリーチャー、4体に1体、またはその他の組み合わせを意味します。 2 のクリーチャーの場合、「ビジー < 最大」チェック スロットでは十分ではありません。最大 - 現在 >= 2 が必要です。特定のクリーチャーのコストと制限はサーバーによって決定されます。 FollowersMax を定数 5 に置き換えないでください。
- 0 は、ペットの紛失、死亡、または解放を証明するものではありません。ペットが空であるか、ステータスがまだ更新されていない可能性があります。カウンタの増加は、制御が変更されたことを示す追加の兆候にすぎません。どのクリーチャーが飼い慣らされるかは決まりません。サーバーやペット自体からのメッセージも確認してください。これらのスロットは厩舎内の場所と同じではありません。
- このコマンドには引数はかかりません。上記の正確な署名を使用してください。
- 現在の Player が存在し、破棄されていない場合、ゲーム スレッドの読み取りには Player.Followers がかかります。それ以外の場合は、0。装備はソートされず、ボーナスは再計算されず、ステータスは要求されず、更新を待つこともありません。現在のゴーストは破壊されたプレイヤーと同等ではありません。
- PetsCurrent/Followers は、ステータス type >= 3 から占有されている制御スロットを報告します。 1 匹のペットが複数のスロットを占有することができます。召喚および飼い慣らされた生き物のルールはサーバーによって設定されます。これは、表示されている mobile の数でも、ID ペットのリストでも、近くにある動物の数でもありません。
- CharacterStatus は更新前に必要な本体をチェックします。 Weight は独自の拡張ステータス、スロット - type 3、Luck - type 4、サーバー WeightMax - type 5 で利用可能です。オプションのカウンターのないコンパクト/古いパッケージは、以前のキャッシュを残します。新しいプレーヤーは最初から始まります。この呼び出しは、新しいステータスの受信を証明するものではありません。
- これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。 C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。
- 呼び出しごとに、ローカル データが新たに読み取られます。変数にはスナップショットが保存されます。個々の読み取りは異なるサーバー更新を受信する場合があります。ゼロ以外の結果は接続をテストしません。ゼロには値を指定することも、データを指定しないこともできます。

<a name="entry-api-uo-petscurrent-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-petscurrent-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.PetsCurrent();
UO.Print("PetsCurrent: " + Convert.ToString(result));
```

<a name="entry-api-uo-petscurrent-1終了する前に利用可能なスロットを計算する---直接スクリプト"></a>
#### 1。終了する前に利用可能なスロットを計算する - 直接スクリプト

**引数と実行の流れ：**

- 現在 - ビジー、最大 - 制限、freeSlots - 差。制限値が不明またはゼロである場合、またはデータに一貫性がない場合、この例はスペースが空いていることを表明せずに終了します。このコマンドは最新のステータスを読み取るだけであり、新しい更新は要求しません。

```csharp
var current = UO.PetsCurrent();
var maximum = UO.FollowersMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-petscurrent-2動物を飼いならす前に容量を確認---スクリプト機能"></a>
#### 2。動物を飼いならす前に容量を確認 - スクリプト機能

**引数と実行の流れ：**

- まず、ID が lasttarget に入るように、目的の動物を選択します。 requiredSlots=2 - 設定例。サーバー上のこのクリーチャーの実際のコストに置き換えてください。十分なスペースがない場合、ターゲットは設定されず、スキルは呼び出されません。それ以外の場合、ターゲットのキューは単一の引数 UseSkill("Animal Taming") の前に準備されます。試みを開始しても成功が保証されるわけではありません。スキル、範囲、飼いならしやすさ、サーバーの応答が重要です。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.PetsCurrent();
    var maximum = UO.FollowersMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-petscurrent-3異なるコストのクリーチャーの再利用チェック---シナリオ-クラス"></a>
#### 3。異なるコストのクリーチャーの再利用チェック - シナリオ クラス

**引数と実行の流れ：**

- CanAddFollower は、新しい UO コマンドではなく、完全に宣言されたユーザー ヘルパーです。十分なキャッシュ制限がある場合は 1/true を返し、そうでない場合は 0/false を返します。 extraSlots パラメータは追加されるクリーチャーのコストであり、type/ID ではありません。 2 - 例;この機能は飼いならしたり召喚したりするものではありません。アクションの直前にチェックを繰り返す必要があります。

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.PetsCurrent();
        var maximum = UO.PetsMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-petscurrent-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-petscurrent-uopetscurrent--uopetscurrent"></a>
#### `UO.PetsCurrent()` — `UO.PetsCurrent()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-E#helper-eca220c08b7a2a78).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`](JA-Runtime-Helpers-E#helper-ed45f403e8e17b24): `bridge.Followers`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "petscurrent": return new InjectionValue(bridge.Followers);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-petsmax"></a>

[Українська](UO-Commands-24#entry-api-uo-petsmax) · [Русский](RU-UO-Commands-24#entry-api-uo-petsmax) · [English](EN-UO-Commands-19#entry-api-uo-petsmax) · [Deutsch](DE-UO-Commands-20#entry-api-uo-petsmax) · [Français](FR-UO-Commands-21#entry-api-uo-petsmax) · [Italiano](IT-UO-Commands-20#entry-api-uo-petsmax) · [Español](ES-UO-Commands-20#entry-api-uo-petsmax) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-petsmax) · [日本語](JA-UO-Commands-22#entry-api-uo-petsmax) · [한국어](KO-UO-Commands-21#entry-api-uo-petsmax)

<a name="entry-api-uo-petsmax-uopetsmax"></a>
## UO.PetsMax

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-petsmax-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.PetsMax();
```

キャラクターに次の飼い慣らされたクリーチャーまたは召喚されたクリーチャーのための十分なスペースがあるかどうかを事前に判断するのに役立ちます。 Followers は占有されている制御スロットを示し、FollowersMax はその合計制限を示します。これは近くにいる動物の数や移動コマンドFollowではありません。
キャラクターのステータスカウンター、つまりペット制御スロットの最大値を読み取ります。

<a name="entry-api-uo-petsmax-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-petsmax-戻り値"></a>
### 戻り値

int - 最大ペット制御スロット、クライアント モデルでは 0..255。 0 は、実際の値である場合もあれば、データがない場合もあれば、紛失または破壊されたプレーヤーである場合もあります。これは数量であり、bool、ID、type ではありません。1 は 1 単位を意味し、成功ではありません。このコマンドはオブジェクトを反復処理せず、配列を返しません。

<a name="entry-api-uo-petsmax-動作"></a>
### 動作

- たとえば、5 の 3 は占有されていますが、スロット 2 は空いています。値4は、1つのスロットに4体のクリーチャー、4体に1体、またはその他の組み合わせを意味します。 2 のクリーチャーの場合、「ビジー < 最大」チェック スロットでは十分ではありません。最大 - 現在 >= 2 が必要です。特定のクリーチャーのコストと制限はサーバーによって決定されます。 FollowersMax を定数 5 に置き換えないでください。
- 0 は、ペットの紛失、死亡、または解放を証明するものではありません。ペットが空であるか、ステータスがまだ更新されていない可能性があります。カウンタの増加は、制御が変更されたことを示す追加の兆候にすぎません。どのクリーチャーが飼い慣らされるかは決まりません。サーバーやペット自体からのメッセージも確認してください。これらのスロットは厩舎内の場所と同じではありません。
- このコマンドには引数はかかりません。上記の正確な署名を使用してください。
- 現在の Player が存在し、破棄されていない場合、ゲーム スレッドの読み取りには Player.FollowersMax がかかります。それ以外の場合は、0。装備はソートされず、ボーナスは再計算されず、ステータスは要求されず、更新を待つこともありません。現在のゴーストは破壊されたプレイヤーと同等ではありません。
- PetsMax/FollowersMax は、空きスロットではなく、ステータス type >= 3 からサーバーによって許可される合計スロット制限を報告します。制限を超えるスロットが占有されている可能性があります。空き容量を最大電流とみなして、負の結果を 0 に置き換えます。チームは何も解放せず、何も飼いならさず、何も要求しません。
- CharacterStatus は更新前に必要な本体をチェックします。 Weight は独自の拡張ステータス、スロット - type 3、Luck - type 4、サーバー WeightMax - type 5 で利用可能です。オプションのカウンターのないコンパクト/古いパッケージは、以前のキャッシュを残します。新しいプレーヤーは最初から始まります。この呼び出しは、新しいステータスの受信を証明するものではありません。
- これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。 C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。
- 呼び出しごとに、ローカル データが新たに読み取られます。変数にはスナップショットが保存されます。個々の読み取りは異なるサーバー更新を受信する場合があります。ゼロ以外の結果は接続をテストしません。ゼロには値を指定することも、データを指定しないこともできます。

<a name="entry-api-uo-petsmax-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-petsmax-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.PetsMax();
UO.Print("PetsMax: " + Convert.ToString(result));
```

<a name="entry-api-uo-petsmax-1終了する前に利用可能なスロットを計算する---直接スクリプト"></a>
#### 1。終了する前に利用可能なスロットを計算する - 直接スクリプト

**引数と実行の流れ：**

- 現在 - ビジー、最大 - 制限、freeSlots - 差。制限値が不明またはゼロである場合、またはデータに一貫性がない場合、この例はスペースが空いていることを表明せずに終了します。このコマンドは最新のステータスを読み取るだけであり、新しい更新は要求しません。

```csharp
var current = UO.Followers();
var maximum = UO.PetsMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-petsmax-2動物を飼いならす前に容量を確認---スクリプト機能"></a>
#### 2。動物を飼いならす前に容量を確認 - スクリプト機能

**引数と実行の流れ：**

- まず、ID が lasttarget に入るように、目的の動物を選択します。 requiredSlots=2 - 設定例。サーバー上のこのクリーチャーの実際のコストに置き換えてください。十分なスペースがない場合、ターゲットは設定されず、スキルは呼び出されません。それ以外の場合、ターゲットのキューは単一の引数 UseSkill("Animal Taming") の前に準備されます。試みを開始しても成功が保証されるわけではありません。スキル、範囲、飼いならしやすさ、サーバーの応答が重要です。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.Followers();
    var maximum = UO.PetsMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-petsmax-3異なるコストのクリーチャーの再利用チェック---シナリオ-クラス"></a>
#### 3。異なるコストのクリーチャーの再利用チェック - シナリオ クラス

**引数と実行の流れ：**

- CanAddFollower は、新しい UO コマンドではなく、完全に宣言されたユーザー ヘルパーです。十分なキャッシュ制限がある場合は 1/true を返し、そうでない場合は 0/false を返します。 extraSlots パラメータは追加されるクリーチャーのコストであり、type/ID ではありません。 2 - 例;この機能は飼いならしたり召喚したりするものではありません。アクションの直前にチェックを繰り返す必要があります。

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.PetsCurrent();
        var maximum = UO.PetsMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-petsmax-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-petsmax-uopetsmax--uopetsmax"></a>
#### `UO.PetsMax()` — `UO.PetsMax()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-F#helper-f40b6fb3331204e4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`](JA-Runtime-Helpers-1#helper-1c8085a541f4961e): `bridge.FollowersMax`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "petsmax": return new InjectionValue(bridge.FollowersMax);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-physicalresist"></a>

[Українська](UO-Commands-24#entry-api-uo-physicalresist) · [Русский](RU-UO-Commands-24#entry-api-uo-physicalresist) · [English](EN-UO-Commands-19#entry-api-uo-physicalresist) · [Deutsch](DE-UO-Commands-20#entry-api-uo-physicalresist) · [Français](FR-UO-Commands-21#entry-api-uo-physicalresist) · [Italiano](IT-UO-Commands-20#entry-api-uo-physicalresist) · [Español](ES-UO-Commands-20#entry-api-uo-physicalresist) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-physicalresist) · [日本語](JA-UO-Commands-22#entry-api-uo-physicalresist) · [한국어](KO-UO-Commands-21#entry-api-uo-physicalresist)

<a name="entry-api-uo-physicalresist-uophysicalresist"></a>
## UO.PhysicalResist

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-physicalresist-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.PhysicalResist();
```

現在のキャラクターの抵抗フィールド (物理的な鎧/抵抗) を読み取ります。

<a name="entry-api-uo-physicalresist-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-physicalresist-戻り値"></a>
### 戻り値

int は、クライアント モデルの署名付きステータス値 -32768..32767 です。負の値は保持されます。 0 は、実際のレジスタンス、データの欠如、プレーヤーの紛失/破壊である可能性があります。 GetResist は、不明なセレクターに対して 0 も与えます。 bool、ID、スキルや耐性の制限ではありません。 1 は成功ではなく、1 ポイントを意味します。

<a name="entry-api-uo-physicalresist-動作"></a>
### 動作

- このコマンドには引数はかかりません。上記の正確な署名を使用してください。
- 現在の Player が存在し、破棄されていない場合、ゲーム スレッドの読み取りには Player.PhysicalResistance がかかります。それ以外の場合は、0。装備はソートされず、ボーナスは再計算されず、ステータスは要求されず、更新を待つこともありません。現在のゴーストは破壊されたプレイヤーと同等ではありません。
- PhysicalResistance - サーバー アーマー/ステータス フィールド: クラシック サーバーはアーマー レーティングを送信でき、耐性のあるルールは物理耐性を送信できます。 API は一方から他方への変換を行わず、ダメージ軽減のパーセンテージを計算しません。 Armor と物理エイリアスは同じフィールドを読み取ります。
- CharacterStatus は、名前、健康状態、自身の特性を変更する前に必要な本体をチェックし、各抵抗ワードを符号付き Int16 に変換します。トリミングされた必須ボディは以前のデータを変更しません。オプションの末尾 type 6 も同じルールを保持します。抵抗コマンドはそこから最大制限を読み取りません。
- 呼び出しごとに、ローカル データが新たに読み取られます。変数にはスナップショットが保存されます。個々の読み取りは異なるサーバー更新を受信する場合があります。ゼロ以外の結果は接続をテストしません。ゼロには値を指定することも、データを指定しないこともできます。
- これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。 C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-physicalresist-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-physicalresist-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.PhysicalResist();
UO.Print("PhysicalResist: " + Convert.ToString(result));
```

<a name="entry-api-uo-physicalresist-1保存された値を印刷---直接スクリプト"></a>
#### 1。保存された値を印刷 - 直接スクリプト

**引数と実行の流れ：**

- value には 1 回の呼び出しの結果が格納されます。 Convert.ToString はログの数値をフォーマットします。議論はありません。自分の文字を読み取ることができます。

```csharp
var value = UO.PhysicalResist();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-physicalresist-2-2-つの画像を比較---スクリプト関数"></a>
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

<a name="entry-api-uo-physicalresist-3完全な最小抵抗テスト関数---スクリプト-クラス"></a>
#### 3。完全な最小抵抗テスト関数 - スクリプト クラス

**引数と実行の流れ：**

- minimum=50 は要件の一例であり、クライアントの制限ではありません。 ResistanceAtLeast は、見つからないプレーヤーを拒否し、値を 1 つ読み取り、値 >= 最小値の場合は bool: true または false を返します。抵抗自体はboolではありません。関数は以下で完全に宣言されています。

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-physicalresist-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-physicalresist-uophysicalresist--uophysicalresist"></a>
#### `UO.PhysicalResist()` — `UO.PhysicalResist()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [PhysicalResist]`](JA-Runtime-Helpers-9#helper-9e236093848d6ce5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](JA-Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.Armor
```

**API の作成:** これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](JA-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-picking"></a>

[Українська](UO-Commands-24#entry-api-uo-picking) · [Русский](RU-UO-Commands-24#entry-api-uo-picking) · [English](EN-UO-Commands-19#entry-api-uo-picking) · [Deutsch](DE-UO-Commands-20#entry-api-uo-picking) · [Français](FR-UO-Commands-21#entry-api-uo-picking) · [Italiano](IT-UO-Commands-20#entry-api-uo-picking) · [Español](ES-UO-Commands-20#entry-api-uo-picking) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-picking) · [日本語](JA-UO-Commands-22#entry-api-uo-picking) · [한국어](KO-UO-Commands-21#entry-api-uo-picking)

<a name="entry-api-uo-picking-uopicking"></a>
## UO.Picking

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-picking-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.Picking();
```

クライアントのカーソルが選択されたアイテムによって占められているかどうかを確認します。

<a name="entry-api-uo-picking-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-picking-戻り値"></a>
### 戻り値

int 1 - ItemHold.有効なセット; 0 - インストールされていません。これはクライアントの状態であり、ID やサーバーの配信確認ではありません。マウスまたは他のスクリプトによって選択されたオブジェクトが考慮されます。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

<a name="entry-api-uo-picking-動作"></a>
### 動作

- 読み取りではオブジェクトを拾ったり落としたりしません。
- 自分の転送については、Drag/DragItem; の結果も確認してください。他の誰かのビジーカーソルは、目的のアイテムが正常に取得されたことを意味するものではありません。

<a name="entry-api-uo-picking-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-picking-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.Picking();
UO.Print("Picking: " + Convert.ToString(result));
```

<a name="entry-api-uo-picking-1ステータスの表示---直接スクリプト"></a>
#### 1。ステータスの表示 - 直接スクリプト

**引数と実行の流れ：**

- 議論はありません。
- 1または0が表示されます。

```csharp
UO.Print(Convert.ToString(UO.Picking()));
```

<a name="entry-api-uo-picking-2握る前に使用中の手を確認---スクリプト機能"></a>
#### 2。握る前に使用中の手を確認 - スクリプト機能

**引数と実行の流れ：**

- 1 つの引数 Drag はスタック全体とタイムアウト = 0 を意味します。
- Picking はクライアントの共有カーソルをチェックします。 2 つの独立した移行を同時に実行しないでください。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Picking() == 0))
    {
        if (Truth(UO.Drag("loot")))
        {
            var dropped = UO.DropItem("backpack", -1, -1, 0);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-picking-3制限付きでカーソルが空くまで待機---スクリプト-クラス"></a>
#### 3。制限付きでカーソルが空くまで待機 - スクリプト クラス

**引数と実行の流れ：**

- チェックは、50 ミリ秒の休止を挟みながら、最大 20 回繰り返されます。
- このコマンドはカーソルを解放したり、他の人の移動をキャンセルしたりしません。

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
        var tries = 0;
        while (Truth(UO.Picking()) && Truth(tries < 20))
        {
            await Delay(50);
            tries = tries + 1;
        }

        if (Truth(UO.Picking()))
        {
            UO.Print("Cursor is still occupied");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-picking-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-picking-uopicking--uopicking"></a>
#### `UO.Picking()` — `UO.Picking()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Picking`](JA-Runtime-Helpers-7#helper-7252ce62bf60c66b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Picking`](JA-Runtime-Helpers-A#helper-a3ba5525b22895dd): `bridge.Picking()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Picking() => bridge.Picking();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-playwav"></a>

[Українська](UO-Commands-24#entry-api-uo-playwav) · [Русский](RU-UO-Commands-24#entry-api-uo-playwav) · [English](EN-UO-Commands-19#entry-api-uo-playwav) · [Deutsch](DE-UO-Commands-20#entry-api-uo-playwav) · [Français](FR-UO-Commands-21#entry-api-uo-playwav) · [Italiano](IT-UO-Commands-20#entry-api-uo-playwav) · [Español](ES-UO-Commands-20#entry-api-uo-playwav) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-playwav) · [日本語](JA-UO-Commands-22#entry-api-uo-playwav) · [한국어](KO-UO-Commands-21#entry-api-uo-playwav)

<a name="entry-api-uo-playwav-uoplaywav"></a>
## UO.PlayWav

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-playwav-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.PlayWav(object? file);
```

ローカルオーディオファイルを再生します。

<a name="entry-api-uo-playwav-引数"></a>
### 引数

- `file` — オーディオ ファイルへのパス。絶対パスは保持され、相対パスは CUOEnviroment.ExecutablePath から解決されます。拡張子自体はチェックされません。ファイルは SoundEffect.FromStream となります。

<a name="entry-api-uo-playwav-戻り値"></a>
### 戻り値

数値フラグ int: 1 - sound.Play() が受け入れられ、0 - ファイルがないか、再生が失敗したか、エラーが捕捉されました。これで再生は終了ではありません。

<a name="entry-api-uo-playwav-動作"></a>
### 動作

- Bridge はファイルを読み取り用に開き、SoundEffect.FromStream をデコードし、受信したサウンドを制限された _sounds リストに保存し、制限に達すると古いサウンドを削除/破棄します。
- ファイル/エラーが存在しない場合は、メッセージが表示され、結果は 0 となります。このコマンドはサウンドの終了を待たず、ファイルをサーバーに転送しません。

<a name="entry-api-uo-playwav-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-playwav-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.PlayWav("alert.wav");
UO.Print("PlayWav: " + Convert.ToString(result));
```

<a name="entry-api-uo-playwav-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- ローカルオーディオファイルを再生します。

```csharp
UO.Print(UO.PlayWav("alert.wav"));
```

<a name="entry-api-uo-playwav-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Bridge はファイルを読み取り用に開き、SoundEffect.FromStream をデコードし、受信したサウンドを制限された _sounds リストに保存し、制限に達すると古いサウンドを削除/破棄します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.PlayWav("C:\\UO Sounds\\alert.wav"));
    return null;
}
```

<a name="entry-api-uo-playwav-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- ファイル/エラーが存在しない場合は、メッセージが表示され、結果は 0 となります。このコマンドはサウンドの終了を待たず、ファイルをサーバーに転送しません。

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
        var accepted = UO.PlayWav("alert.wav");
        if (Truth(accepted == 0))
        {
            UO.Print("Audio file could not be played");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-playwav-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-playwav-uoplaywavfile--uoplaywavany"></a>
#### `UO.PlayWav(file)` — `UO.PlayWav(Any)`

**引数:** `file` (Any/String)

**結果:** `int` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-8#helper-8747d5e23e05a90a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PlayWav`](JA-Runtime-Helpers-C#helper-c05195e3122cc807): `bridge.PlayWav(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "playwav": return new InjectionValue(bridge.PlayWav(Text(0)));
```

<a name="entry-api-uo-playwav-uoplaywavfile--uoplaywavstring"></a>
#### `UO.PlayWav(file)` — `UO.PlayWav(String)`

**引数:** `file` (Any/String)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.PlayWav`](JA-Runtime-Helpers-0#helper-0c56c2e0e2c64b21).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PlayWav`](JA-Runtime-Helpers-C#helper-c05195e3122cc807): `bridge.PlayWav(file)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int PlayWav(string file) => bridge.PlayWav(file);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-poison"></a>

[Українська](UO-Commands-24#entry-api-uo-poison) · [Русский](RU-UO-Commands-24#entry-api-uo-poison) · [English](EN-UO-Commands-19#entry-api-uo-poison) · [Deutsch](DE-UO-Commands-20#entry-api-uo-poison) · [Français](FR-UO-Commands-21#entry-api-uo-poison) · [Italiano](IT-UO-Commands-20#entry-api-uo-poison) · [Español](ES-UO-Commands-20#entry-api-uo-poison) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-poison) · [日本語](JA-UO-Commands-22#entry-api-uo-poison) · [한국어](KO-UO-Commands-21#entry-api-uo-poison)

<a name="entry-api-uo-poison-uopoison"></a>
## UO.Poison

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-poison-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.Poison();
void UO.Poison(object? target);
```

必要に応じて、特定のターゲットに毒スキルを使用します。

<a name="entry-api-uo-poison-引数"></a>
### 引数

- `target` - オプションの serial/ターゲットエイリアス。引数はありません - UseSkill(「中毒」) のみ。引数付き - UseSkillAtTarget(「中毒」、ターゲット)。

<a name="entry-api-uo-poison-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="entry-api-uo-poison-動作"></a>
### 動作

- 登録されているレガシーコマンドは、毒耐性や毒ステータスのゲッターではありません。ブランチはスキルを召喚し、1/0を破棄します。
- ターゲットのあるフォームでは、UseSkillAtTarget はポジティブな serial をチェックし、スキルを要求する前にターゲットを準備します。スキルが受け入れられなかった場合、ターゲットはキャンセルされます。サーバーによるターゲットの汚染は保証されません。

<a name="entry-api-uo-poison-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-poison-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.Poison");
UO.Poison();
```

<a name="entry-api-uo-poison-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 必要に応じて、特定のターゲットに毒スキルを使用します。

```csharp
UO.Poison();
```

<a name="entry-api-uo-poison-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- 登録されているレガシーコマンドは、毒耐性や毒ステータスのゲッターではありません。ブランチはスキルを召喚し、1/0を破棄します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.Poison("lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-poison-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- ターゲットのあるフォームでは、UseSkillAtTarget はポジティブな serial をチェックし、スキルを要求する前にターゲットを準備します。スキルが受け入れられなかった場合、ターゲットはキャンセルされます。サーバーによるターゲットの汚染は保証されません。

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-poison-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-poison-uopoison--uopoison"></a>
#### `UO.Poison()` — `UO.Poison()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-F#helper-f777f9c0ed1a103c).
- [`InjectionScript.Runtime.InjectionApiUO.UseSkillAtTarget`](JA-Runtime-Helpers-4#helper-488264956963e523): `UseSkillAtTarget(new InjectionValue("Poisoning"), arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.UseSkill`](JA-Runtime-Helpers-3#helper-3ebd18055033b48c): `UseSkill("Poisoning")`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "poison":

                    if (arguments.Length > 0) UseSkillAtTarget(new InjectionValue("Poisoning"), arguments[0]);

                    else UseSkill("Poisoning");

                    break;
```

<a name="entry-api-uo-poison-uopoisontarget--uopoisonany"></a>
#### `UO.Poison(target)` — `UO.Poison(Any)`

**引数:** `target` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-F#helper-f777f9c0ed1a103c).
- [`InjectionScript.Runtime.InjectionApiUO.UseSkillAtTarget`](JA-Runtime-Helpers-4#helper-488264956963e523): `UseSkillAtTarget(new InjectionValue("Poisoning"), arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.UseSkill`](JA-Runtime-Helpers-3#helper-3ebd18055033b48c): `UseSkill("Poisoning")`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "poison":

                    if (arguments.Length > 0) UseSkillAtTarget(new InjectionValue("Poisoning"), arguments[0]);

                    else UseSkill("Poisoning");

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-poisonresist"></a>

[Українська](UO-Commands-24#entry-api-uo-poisonresist) · [Русский](RU-UO-Commands-25#entry-api-uo-poisonresist) · [English](EN-UO-Commands-19#entry-api-uo-poisonresist) · [Deutsch](DE-UO-Commands-20#entry-api-uo-poisonresist) · [Français](FR-UO-Commands-21#entry-api-uo-poisonresist) · [Italiano](IT-UO-Commands-20#entry-api-uo-poisonresist) · [Español](ES-UO-Commands-20#entry-api-uo-poisonresist) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-poisonresist) · [日本語](JA-UO-Commands-22#entry-api-uo-poisonresist) · [한국어](KO-UO-Commands-21#entry-api-uo-poisonresist)

<a name="entry-api-uo-poisonresist-uopoisonresist"></a>
## UO.PoisonResist

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-poisonresist-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.PoisonResist();
```

現在のキャラクターの抵抗フィールド「毒」を読み取ります。

<a name="entry-api-uo-poisonresist-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-poisonresist-戻り値"></a>
### 戻り値

int は、クライアント モデルの署名付きステータス値 -32768..32767 です。負の値は保持されます。 0 は、実際のレジスタンス、データの欠如、プレーヤーの紛失/破壊である可能性があります。 GetResist は、不明なセレクターに対して 0 も与えます。 bool、ID、スキルや耐性の制限ではありません。 1 は成功ではなく、1 ポイントを意味します。

<a name="entry-api-uo-poisonresist-動作"></a>
### 動作

- このコマンドには引数はかかりません。上記の正確な署名を使用してください。
- 現在の Player が存在し、破棄されていない場合、ゲーム スレッドの読み取りには Player.PoisonResistance がかかります。それ以外の場合は、0。装備はソートされず、ボーナスは再計算されず、ステータスは要求されず、更新を待つこともありません。現在のゴーストは破壊されたプレイヤーと同等ではありません。
- 要素フィールドは拡張 CharacterStatus (0x11)、type >= 4 になります。コマンド自体はサーバー エポックをチェックしません。これらのフィールドのないコンパクト/古いステータスは、以前のキャッシュを残します。新しいプレーヤーは最初は 0 です。毒耐性は Poisoned フラグではありません。また、これは Resisting Spells スキルでもありません。
- CharacterStatus は、名前、健康状態、自身の特性を変更する前に必要な本体をチェックし、各抵抗ワードを符号付き Int16 に変換します。トリミングされた必須ボディは以前のデータを変更しません。オプションの末尾 type 6 も同じルールを保持します。抵抗コマンドはそこから最大制限を読み取りません。
- 呼び出しごとに、ローカル データが新たに読み取られます。変数にはスナップショットが保存されます。個々の読み取りは異なるサーバー更新を受信する場合があります。ゼロ以外の結果は接続をテストしません。ゼロには値を指定することも、データを指定しないこともできます。
- これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。 C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-poisonresist-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-poisonresist-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.PoisonResist();
UO.Print("PoisonResist: " + Convert.ToString(result));
```

<a name="entry-api-uo-poisonresist-1保存された値を印刷---直接スクリプト"></a>
#### 1。保存された値を印刷 - 直接スクリプト

**引数と実行の流れ：**

- value には 1 回の呼び出しの結果が格納されます。 Convert.ToString はログの数値をフォーマットします。議論はありません。自分の文字を読み取ることができます。

```csharp
var value = UO.PoisonResist();
UO.Print("PoisonResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-poisonresist-2-2-つの画像を比較---スクリプト関数"></a>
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

<a name="entry-api-uo-poisonresist-3完全な最小抵抗テスト関数---スクリプト-クラス"></a>
#### 3。完全な最小抵抗テスト関数 - スクリプト クラス

**引数と実行の流れ：**

- minimum=50 は要件の一例であり、クライアントの制限ではありません。 ResistanceAtLeast は、見つからないプレーヤーを拒否し、値を 1 つ読み取り、値 >= 最小値の場合は bool: true または false を返します。抵抗自体はboolではありません。関数は以下で完全に宣言されています。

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-poisonresist-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-poisonresist-uopoisonresist--uopoisonresist"></a>
#### `UO.PoisonResist()` — `UO.PoisonResist()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-A#helper-a6a1e8c278b5c4b6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](JA-Runtime-Helpers-C#helper-c53f0f7e6b12691c): `bridge.PoisonResistance`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "poisonresist": return new InjectionValue(bridge.PoisonResistance);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-poisoned"></a>

[Українська](UO-Commands-24#entry-api-uo-poisoned) · [Русский](RU-UO-Commands-25#entry-api-uo-poisoned) · [English](EN-UO-Commands-19#entry-api-uo-poisoned) · [Deutsch](DE-UO-Commands-20#entry-api-uo-poisoned) · [Français](FR-UO-Commands-21#entry-api-uo-poisoned) · [Italiano](IT-UO-Commands-20#entry-api-uo-poisoned) · [Español](ES-UO-Commands-20#entry-api-uo-poisoned) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-poisoned) · [日本語](JA-UO-Commands-22#entry-api-uo-poisoned) · [한국어](KO-UO-Commands-21#entry-api-uo-poisoned)

<a name="entry-api-uo-poisoned-uopoisoned"></a>
## UO.Poisoned

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-poisoned-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.Poisoned();
int UO.Poisoned(object? id);
```

キャラクターの毒状態をチェックします。

<a name="entry-api-uo-poisoned-引数"></a>
### 引数

- `id` — 次の形式のオプションのオブジェクト: 数値/16 進文字列による serial、self、lasttarget、または登録名 AddObject。これはtypeではありません。引数なしでselfをお読みください。フォームによっては不明なテキストがあると変換エラーが発生します。電話をかける前に名前を確認してください。

<a name="entry-api-uo-poisoned-戻り値"></a>
### 戻り値

数値フラグ int: 1 (条件が満たされた)、0 (条件が満たされていない)。これは数値フラグです: C# チェック結果 != 0 または結果 == 0。 int と true/false の直接比較、および if (結果) は許可されません。 1 - mobile には IsPoisoned があり、0 にはフラグがないか、mobile がありません。毒度や残り時間は返されません。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

<a name="entry-api-uo-poisoned-動作"></a>
### 動作

- ローカル モデルを読み取ります。ターゲットを開いたり、ステータスを要求したり、フラグを変更したり、パケットを送信したりしません。破壊されたオブジェクトは、エントリが辞書から削除される前であっても、紛失したものとみなされます。
- 結果は別の読み物になります。 Exists と次の挑戦の間に世界は変わるかもしれません。複数のクエリはアトミック スナップショットを形成しません。
- Poisoned/Flying では、プロトコルのバージョンが考慮されます。7.0.0.0 までは、0x04 ビットはポイズンを意味します。 7.0.0.0で始まるのは飛行を意味し、毒は別に保管されます。フライトはZから計算されません。

<a name="entry-api-uo-poisoned-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-poisoned-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.Poisoned();
UO.Print("Poisoned: " + Convert.ToString(result));
```

<a name="entry-api-uo-poisoned-1自分の状態を確認する---直接スクリプト"></a>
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

<a name="entry-api-uo-poisoned-2選択されたオブジェクトと全機能-readstate---スクリプト機能"></a>
#### 2。選択されたオブジェクトと全機能 ReadState - スクリプト機能

**引数と実行の流れ：**

- lasttarget - 以前に選択したオブジェクト。 Exists は、その存在をチェックします。 obj は唯一のパラメータ ReadState です。この関数はコマンドの結果を変更せずに返します。その定義はコピーされたコードに含まれています。

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-poisoned-3-05-秒後の変化に注目してください---スクリプト-クラス"></a>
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-poisoned-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-poisoned-uopoisoned--uopoisoned"></a>
#### `UO.Poisoned()` — `UO.Poisoned()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Poisoned`](JA-Runtime-Helpers-A#helper-aebaaef72362cdc2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`](JA-Runtime-Helpers-0#helper-09f03662cd669bce): `bridge.Poisoned(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Poisoned() => bridge.Poisoned(bridge.Self);
```

<a name="entry-api-uo-poisoned-uopoisonedid--uopoisonedany"></a>
#### `UO.Poisoned(id)` — `UO.Poisoned(Any)`

**引数:** `id` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Poisoned`](JA-Runtime-Helpers-0#helper-0feaad28418eed56).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`](JA-Runtime-Helpers-0#helper-09f03662cd669bce): `bridge.Poisoned(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Poisoned(InjectionValue id) => bridge.Poisoned(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-predicteddirection"></a>

<a name="entry-api-uo-predicteddirection-uopredicteddirection"></a>
## UO.PredictedDirection

[Українська](UO-Topic-movement-Part-2#uo-predicteddirection) · [Русский](RU-UO-Topic-movement-Part-2#uo-predicteddirection) · [English](EN-UO-Topic-movement-Part-2#uo-predicteddirection) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-predicteddirection) · [Français](FR-UO-Topic-movement-Part-2#uo-predicteddirection) · [Italiano](IT-UO-Topic-movement-Part-2#uo-predicteddirection) · [Español](ES-UO-Topic-movement-Part-2#uo-predicteddirection) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-predicteddirection) · [日本語](JA-UO-Topic-movement-Part-2#uo-predicteddirection) · [한국어](KO-UO-Topic-movement-Part-2#uo-predicteddirection)

<a name="entry-api-uo-predicteddirection-uo-predicteddirection-c-のシグネチャ"></a>
<a name="entry-api-uo-predicteddirection-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.PredictedDirection();
```

キャラクターがすでにキューに入れられたステップの後に、予測された方向側を読み取ります。

<a name="entry-api-uo-predicteddirection-uo-predicteddirection-引数"></a>
<a name="entry-api-uo-predicteddirection-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-predicteddirection-uo-predicteddirection-戻り値"></a>
<a name="entry-api-uo-predicteddirection-戻り値"></a>
### 戻り値

int 方向 0..7、ランビットなし。 0 - 北またはキャラクターの不在。

<a name="entry-api-uo-predicteddirection-uo-predicteddirection-動作"></a>
<a name="entry-api-uo-predicteddirection-動作"></a>
### 動作

- 構文に示されている関数のみ、引数なしの UO です。ターゲット、serial、type、ターゲット、距離、タイムアウトのパラメータはありません。 bool、ID、またはタイル表記: 1 ではない数字は、目標を達成することを意味しません。
- GetEndPosition は、最後に追加された Mobile.Step の X/Y/Z/方向を読み取ります。キューが空の場合、キャラクターの現在の位置/方向を読み取ります。これは O(1) ​​読み取りです。ステップは取得されず、モーションとパケットは送信されず、ルートは計算されず、コマンドは達成を待機しません。
- 世界の方向: 0 北、1 北東、2 東、3 南東、4 南、5 南西、6 西、7 北西。画面はアイソメトリックです。 Direction.Mask は実行中のフラグを削除します。スピードが戻らない。
- これは現地の予報であり、到着が確認されたものではありません。新規/完了したステップ、サーバー障害、キューのクリア、またはテレポートによって変更される可能性があります。個々のコンポーネントの呼び出しはアトミックではありません。 X の一致は、Y/Z の一致やサーバーの確認を証明するものではありません。
- Invoke はゲーム スレッドで読み取りを実行します。ワーカー スレッドは、マネージャーがリクエストを処理するのを待っています。スクリプトをキャンセルすると待機が中断されます。一時停止や追加のネットワーク リクエストは追加されません。
- IPredictedMovementBridge を使用しない IApiBridge の外部実装は、現在の座標/方向のフォールバック読み取り値を保持します。クラシック UO はキュー対応インターフェイスを実装しています。

<a name="entry-api-uo-predicteddirection-uo-predicteddirection-単独で実行できる-c-スクリプト"></a>
<a name="entry-api-uo-predicteddirection-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-predicteddirection-uo-predicteddirection-簡単な例"></a>
<a name="entry-api-uo-predicteddirection-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.PredictedDirection();
UO.Print("PredictedDirection: " + Convert.ToString(result));
```

<a name="entry-api-uo-predicteddirection-uo-predicteddirection-1-1-つのコンポーネントを読み取る---直接スクリプト"></a>
<a name="entry-api-uo-predicteddirection-1-1-つのコンポーネントを読み取る---直接スクリプト"></a>
#### 1。 1 つのコンポーネントを読み取る - 直接スクリプト

**引数と実行の流れ：**

- 予測により、引数なしで 1 回の呼び出しが節約されます。 Convert.ToString はログの数値をフォーマットします。

```csharp
var predicted = UO.PredictedDirection();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="entry-api-uo-predicteddirection-uo-predicteddirection-2予測変化の監視---スクリプト関数"></a>
<a name="entry-api-uo-predicteddirection-2予測変化の監視---スクリプト関数"></a>
#### 2。予測変化の監視 - スクリプト関数

**引数と実行の流れ：**

- UO.Wait(100) は、例を 100 ミリ秒間一時停止します。中間の動きでも前後が一致することがあります。これらの測定値は動きを開始するものではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedDirection();
    await Delay(100);
    var after = UO.PredictedDirection();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-predicteddirection-uo-predicteddirection-3完全比較関数---スクリプトクラス"></a>
<a name="entry-api-uo-predicteddirection-3完全比較関数---スクリプトクラス"></a>
#### 3。完全比較関数 - スクリプトクラス

**引数と実行の流れ：**

- 期待される - 座標/高さ/方向の例であり、ネイティブ コマンドへの引数ではありません。 PredictionEquals は UO.Self() をチェックし、値を 1 回読み取り、等しい場合は 1 (条件が満たされた) を返し、そうでない場合は 0 (条件が満たされていない) を返します。関数コード全体を Main の下に示します。 1 つの要素の偶然の一致は、到着を意味しません。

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
        if (Truth(Truth(PredictionEquals(4)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedDirection();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-predicteddirection-uo-predicteddirection-コマンドの実装"></a>
<a name="entry-api-uo-predicteddirection-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-predicteddirection-uo-predicteddirection-uopredicteddirection--uopredicteddirection"></a>
<a name="entry-api-uo-predicteddirection-uopredicteddirection--uopredicteddirection"></a>
#### `UO.PredictedDirection()` — `UO.PredictedDirection()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-7#helper-770d91d53b0686e0).
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](JA-Runtime-Helpers-0#helper-02c64c37bac8c5c8): `ReadPredictedCoordinate(3)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "predicteddirection": return new InjectionValue(ReadPredictedCoordinate(3));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-predicteddirection-uo-predictedx"></a>


<a name="entry-api-uo-predictedx"></a>

<a name="entry-api-uo-predictedx-uopredictedx"></a>
## UO.PredictedX

[Українська](UO-Topic-movement-Part-2#uo-predictedx) · [Русский](RU-UO-Topic-movement-Part-2#uo-predictedx) · [English](EN-UO-Topic-movement-Part-2#uo-predictedx) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-predictedx) · [Français](FR-UO-Topic-movement-Part-2#uo-predictedx) · [Italiano](IT-UO-Topic-movement-Part-2#uo-predictedx) · [Español](ES-UO-Topic-movement-Part-2#uo-predictedx) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-predictedx) · [日本語](JA-UO-Topic-movement-Part-2#uo-predictedx) · [한국어](KO-UO-Topic-movement-Part-2#uo-predictedx)

<a name="entry-api-uo-predictedx-uo-predictedx-c-のシグネチャ"></a>
<a name="entry-api-uo-predictedx-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.PredictedX();
```

キャラクターがすでにキューに入れられたステップの後に、予測された X 座標を読み取ります。

<a name="entry-api-uo-predictedx-uo-predictedx-引数"></a>
<a name="entry-api-uo-predictedx-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-predictedx-uo-predictedx-戻り値"></a>
<a name="entry-api-uo-predictedx-戻り値"></a>
### 戻り値

マップセル内の int X。 0 - 有効な座標または文字がありません。

<a name="entry-api-uo-predictedx-uo-predictedx-動作"></a>
<a name="entry-api-uo-predictedx-動作"></a>
### 動作

- 構文に示されている関数のみ、引数なしの UO です。ターゲット、serial、type、ターゲット、距離、タイムアウトのパラメータはありません。 bool、ID、またはタイル表記: 1 ではない数字は、目標を達成することを意味しません。
- GetEndPosition は、最後に追加された Mobile.Step の X/Y/Z/方向を読み取ります。キューが空の場合、キャラクターの現在の位置/方向を読み取ります。これは O(1) ​​読み取りです。ステップは取得されず、モーションとパケットは送信されず、ルートは計算されず、コマンドは達成を待機しません。
- X と Y はワールド/マップ座標であり、コンテナ ガンプ ピクセルではありません。 Z - 階数ではなく、高さです。配列やルート全体の最終目的地ではなく、単一のコンポーネントが返されます。
- これは現地の予報であり、到着が確認されたものではありません。新規/完了したステップ、サーバー障害、キューのクリア、またはテレポートによって変更される可能性があります。個々のコンポーネントの呼び出しはアトミックではありません。 X の一致は、Y/Z の一致やサーバーの確認を証明するものではありません。
- Invoke はゲーム スレッドで読み取りを実行します。ワーカー スレッドは、マネージャーがリクエストを処理するのを待っています。スクリプトをキャンセルすると待機が中断されます。一時停止や追加のネットワーク リクエストは追加されません。
- IPredictedMovementBridge を使用しない IApiBridge の外部実装は、現在の座標/方向のフォールバック読み取り値を保持します。クラシック UO はキュー対応インターフェイスを実装しています。

<a name="entry-api-uo-predictedx-uo-predictedx-単独で実行できる-c-スクリプト"></a>
<a name="entry-api-uo-predictedx-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-predictedx-uo-predictedx-簡単な例"></a>
<a name="entry-api-uo-predictedx-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.PredictedX();
UO.Print("PredictedX: " + Convert.ToString(result));
```

<a name="entry-api-uo-predictedx-uo-predictedx-1-1-つのコンポーネントを読み取る---直接スクリプト"></a>
<a name="entry-api-uo-predictedx-1-1-つのコンポーネントを読み取る---直接スクリプト"></a>
#### 1。 1 つのコンポーネントを読み取る - 直接スクリプト

**引数と実行の流れ：**

- 予測により、引数なしで 1 回の呼び出しが節約されます。 Convert.ToString はログの数値をフォーマットします。

```csharp
var predicted = UO.PredictedX();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="entry-api-uo-predictedx-uo-predictedx-2予測変化の監視---スクリプト関数"></a>
<a name="entry-api-uo-predictedx-2予測変化の監視---スクリプト関数"></a>
#### 2。予測変化の監視 - スクリプト関数

**引数と実行の流れ：**

- UO.Wait(100) は、例を 100 ミリ秒間一時停止します。中間の動きでも前後が一致することがあります。これらの測定値は動きを開始するものではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedX();
    await Delay(100);
    var after = UO.PredictedX();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-predictedx-uo-predictedx-3完全比較関数---スクリプトクラス"></a>
<a name="entry-api-uo-predictedx-3完全比較関数---スクリプトクラス"></a>
#### 3。完全比較関数 - スクリプトクラス

**引数と実行の流れ：**

- 期待される - 座標/高さ/方向の例であり、ネイティブ コマンドへの引数ではありません。 PredictionEquals は UO.Self() をチェックし、値を 1 回読み取り、等しい場合は 1 (条件が満たされた) を返し、そうでない場合は 0 (条件が満たされていない) を返します。関数コード全体を Main の下に示します。 1 つの要素の偶然の一致は、到着を意味しません。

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
        if (Truth(Truth(PredictionEquals(1445)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedX();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-predictedx-uo-predictedx-コマンドの実装"></a>
<a name="entry-api-uo-predictedx-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-predictedx-uo-predictedx-uopredictedx--uopredictedx"></a>
<a name="entry-api-uo-predictedx-uopredictedx--uopredictedx"></a>
#### `UO.PredictedX()` — `UO.PredictedX()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-C#helper-cdc90c06e994f906).
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](JA-Runtime-Helpers-0#helper-02c64c37bac8c5c8): `ReadPredictedCoordinate(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "predictedx": return new InjectionValue(ReadPredictedCoordinate(0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-predictedx-uo-predictedy"></a>


<a name="entry-api-uo-predictedy"></a>

<a name="entry-api-uo-predictedy-uopredictedy"></a>
## UO.PredictedY

[Українська](UO-Topic-movement-Part-2#uo-predictedy) · [Русский](RU-UO-Topic-movement-Part-2#uo-predictedy) · [English](EN-UO-Topic-movement-Part-2#uo-predictedy) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-predictedy) · [Français](FR-UO-Topic-movement-Part-2#uo-predictedy) · [Italiano](IT-UO-Topic-movement-Part-2#uo-predictedy) · [Español](ES-UO-Topic-movement-Part-2#uo-predictedy) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-predictedy) · [日本語](JA-UO-Topic-movement-Part-2#uo-predictedy) · [한국어](KO-UO-Topic-movement-Part-2#uo-predictedy)

<a name="entry-api-uo-predictedy-uo-predictedy-c-のシグネチャ"></a>
<a name="entry-api-uo-predictedy-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.PredictedY();
```

キャラクターがすでにキューに入れられたステップの後に、予測された Y 座標を読み取ります。

<a name="entry-api-uo-predictedy-uo-predictedy-引数"></a>
<a name="entry-api-uo-predictedy-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-predictedy-uo-predictedy-戻り値"></a>
<a name="entry-api-uo-predictedy-戻り値"></a>
### 戻り値

マップセル内の int Y。 0 - 有効な座標または文字がありません。

<a name="entry-api-uo-predictedy-uo-predictedy-動作"></a>
<a name="entry-api-uo-predictedy-動作"></a>
### 動作

- 構文に示されている関数のみ、引数なしの UO です。ターゲット、serial、type、ターゲット、距離、タイムアウトのパラメータはありません。 bool、ID、またはタイル表記: 1 ではない数字は、目標を達成することを意味しません。
- GetEndPosition は、最後に追加された Mobile.Step の X/Y/Z/方向を読み取ります。キューが空の場合、キャラクターの現在の位置/方向を読み取ります。これは O(1) ​​読み取りです。ステップは取得されず、モーションとパケットは送信されず、ルートは計算されず、コマンドは達成を待機しません。
- X と Y はワールド/マップ座標であり、コンテナ ガンプ ピクセルではありません。 Z - 階数ではなく、高さです。配列やルート全体の最終目的地ではなく、単一のコンポーネントが返されます。
- これは現地の予報であり、到着が確認されたものではありません。新規/完了したステップ、サーバー障害、キューのクリア、またはテレポートによって変更される可能性があります。個々のコンポーネントの呼び出しはアトミックではありません。 X の一致は、Y/Z の一致やサーバーの確認を証明するものではありません。
- Invoke はゲーム スレッドで読み取りを実行します。ワーカー スレッドは、マネージャーがリクエストを処理するのを待っています。スクリプトをキャンセルすると待機が中断されます。一時停止や追加のネットワーク リクエストは追加されません。
- IPredictedMovementBridge を使用しない IApiBridge の外部実装は、現在の座標/方向のフォールバック読み取り値を保持します。クラシック UO はキュー対応インターフェイスを実装しています。

<a name="entry-api-uo-predictedy-uo-predictedy-単独で実行できる-c-スクリプト"></a>
<a name="entry-api-uo-predictedy-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-predictedy-uo-predictedy-簡単な例"></a>
<a name="entry-api-uo-predictedy-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.PredictedY();
UO.Print("PredictedY: " + Convert.ToString(result));
```

<a name="entry-api-uo-predictedy-uo-predictedy-1-1-つのコンポーネントを読み取る---直接スクリプト"></a>
<a name="entry-api-uo-predictedy-1-1-つのコンポーネントを読み取る---直接スクリプト"></a>
#### 1。 1 つのコンポーネントを読み取る - 直接スクリプト

**引数と実行の流れ：**

- 予測により、引数なしで 1 回の呼び出しが節約されます。 Convert.ToString はログの数値をフォーマットします。

```csharp
var predicted = UO.PredictedY();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="entry-api-uo-predictedy-uo-predictedy-2予測変化の監視---スクリプト関数"></a>
<a name="entry-api-uo-predictedy-2予測変化の監視---スクリプト関数"></a>
#### 2。予測変化の監視 - スクリプト関数

**引数と実行の流れ：**

- UO.Wait(100) は、例を 100 ミリ秒間一時停止します。中間の動きでも前後が一致することがあります。これらの測定値は動きを開始するものではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedY();
    await Delay(100);
    var after = UO.PredictedY();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-predictedy-uo-predictedy-3完全比較関数---スクリプトクラス"></a>
<a name="entry-api-uo-predictedy-3完全比較関数---スクリプトクラス"></a>
#### 3。完全比較関数 - スクリプトクラス

**引数と実行の流れ：**

- 期待される - 座標/高さ/方向の例であり、ネイティブ コマンドへの引数ではありません。 PredictionEquals は UO.Self() をチェックし、値を 1 回読み取り、等しい場合は 1 (条件が満たされた) を返し、そうでない場合は 0 (条件が満たされていない) を返します。関数コード全体を Main の下に示します。 1 つの要素の偶然の一致は、到着を意味しません。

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
        if (Truth(Truth(PredictionEquals(1690)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedY();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-predictedy-uo-predictedy-コマンドの実装"></a>
<a name="entry-api-uo-predictedy-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-predictedy-uo-predictedy-uopredictedy--uopredictedy"></a>
<a name="entry-api-uo-predictedy-uopredictedy--uopredictedy"></a>
#### `UO.PredictedY()` — `UO.PredictedY()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-6#helper-66a58ac13d344457).
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](JA-Runtime-Helpers-0#helper-02c64c37bac8c5c8): `ReadPredictedCoordinate(1)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "predictedy": return new InjectionValue(ReadPredictedCoordinate(1));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-predictedy-uo-predictedz"></a>


<a name="entry-api-uo-predictedz"></a>

<a name="entry-api-uo-predictedz-uopredictedz"></a>
## UO.PredictedZ

[Українська](UO-Topic-movement-Part-2#uo-predictedz) · [Русский](RU-UO-Topic-movement-Part-2#uo-predictedz) · [English](EN-UO-Topic-movement-Part-2#uo-predictedz) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-predictedz) · [Français](FR-UO-Topic-movement-Part-2#uo-predictedz) · [Italiano](IT-UO-Topic-movement-Part-2#uo-predictedz) · [Español](ES-UO-Topic-movement-Part-2#uo-predictedz) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-predictedz) · [日本語](JA-UO-Topic-movement-Part-2#uo-predictedz) · [한국어](KO-UO-Topic-movement-Part-2#uo-predictedz)

<a name="entry-api-uo-predictedz-uo-predictedz-c-のシグネチャ"></a>
<a name="entry-api-uo-predictedz-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.PredictedZ();
```

キャラクターがすでにキューに入れられたステップの後に、予測される Z 高さを読み取ります。

<a name="entry-api-uo-predictedz-uo-predictedz-引数"></a>
<a name="entry-api-uo-predictedz-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-predictedz-uo-predictedz-戻り値"></a>
<a name="entry-api-uo-predictedz-戻り値"></a>
### 戻り値

int Z、符号付き高さ -128..127;負の値は保持されます。 0 - キャラクターの許容可能な高さまたは不在。

<a name="entry-api-uo-predictedz-uo-predictedz-動作"></a>
<a name="entry-api-uo-predictedz-動作"></a>
### 動作

- 構文に示されている関数のみ、引数なしの UO です。ターゲット、serial、type、ターゲット、距離、タイムアウトのパラメータはありません。 bool、ID、またはタイル表記: 1 ではない数字は、目標を達成することを意味しません。
- GetEndPosition は、最後に追加された Mobile.Step の X/Y/Z/方向を読み取ります。キューが空の場合、キャラクターの現在の位置/方向を読み取ります。これは O(1) ​​読み取りです。ステップは取得されず、モーションとパケットは送信されず、ルートは計算されず、コマンドは達成を待機しません。
- X と Y はワールド/マップ座標であり、コンテナ ガンプ ピクセルではありません。 Z - 階数ではなく、高さです。配列やルート全体の最終目的地ではなく、単一のコンポーネントが返されます。
- これは現地の予報であり、到着が確認されたものではありません。新規/完了したステップ、サーバー障害、キューのクリア、またはテレポートによって変更される可能性があります。個々のコンポーネントの呼び出しはアトミックではありません。 X の一致は、Y/Z の一致やサーバーの確認を証明するものではありません。
- Invoke はゲーム スレッドで読み取りを実行します。ワーカー スレッドは、マネージャーがリクエストを処理するのを待っています。スクリプトをキャンセルすると待機が中断されます。一時停止や追加のネットワーク リクエストは追加されません。
- IPredictedMovementBridge を使用しない IApiBridge の外部実装は、現在の座標/方向のフォールバック読み取り値を保持します。クラシック UO はキュー対応インターフェイスを実装しています。

<a name="entry-api-uo-predictedz-uo-predictedz-単独で実行できる-c-スクリプト"></a>
<a name="entry-api-uo-predictedz-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-predictedz-uo-predictedz-簡単な例"></a>
<a name="entry-api-uo-predictedz-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.PredictedZ();
UO.Print("PredictedZ: " + Convert.ToString(result));
```

<a name="entry-api-uo-predictedz-uo-predictedz-1-1-つのコンポーネントを読み取る---直接スクリプト"></a>
<a name="entry-api-uo-predictedz-1-1-つのコンポーネントを読み取る---直接スクリプト"></a>
#### 1。 1 つのコンポーネントを読み取る - 直接スクリプト

**引数と実行の流れ：**

- 予測により、引数なしで 1 回の呼び出しが節約されます。 Convert.ToString はログの数値をフォーマットします。

```csharp
var predicted = UO.PredictedZ();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="entry-api-uo-predictedz-uo-predictedz-2予測変化の監視---スクリプト関数"></a>
<a name="entry-api-uo-predictedz-2予測変化の監視---スクリプト関数"></a>
#### 2。予測変化の監視 - スクリプト関数

**引数と実行の流れ：**

- UO.Wait(100) は、例を 100 ミリ秒間一時停止します。中間の動きでも前後が一致することがあります。これらの測定値は動きを開始するものではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedZ();
    await Delay(100);
    var after = UO.PredictedZ();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-predictedz-uo-predictedz-3完全比較関数---スクリプトクラス"></a>
<a name="entry-api-uo-predictedz-3完全比較関数---スクリプトクラス"></a>
#### 3。完全比較関数 - スクリプトクラス

**引数と実行の流れ：**

- 期待される - 座標/高さ/方向の例であり、ネイティブ コマンドへの引数ではありません。 PredictionEquals は UO.Self() をチェックし、値を 1 回読み取り、等しい場合は 1 (条件が満たされた) を返し、そうでない場合は 0 (条件が満たされていない) を返します。関数コード全体を Main の下に示します。 1 つの要素の偶然の一致は、到着を意味しません。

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
        if (Truth(Truth(PredictionEquals(-4)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedZ();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-predictedz-uo-predictedz-コマンドの実装"></a>
<a name="entry-api-uo-predictedz-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-predictedz-uo-predictedz-uopredictedz--uopredictedz"></a>
<a name="entry-api-uo-predictedz-uopredictedz--uopredictedz"></a>
#### `UO.PredictedZ()` — `UO.PredictedZ()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-0#helper-02edaf3c1614fe51).
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](JA-Runtime-Helpers-0#helper-02c64c37bac8c5c8): `ReadPredictedCoordinate(2)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "predictedz": return new InjectionValue(ReadPredictedCoordinate(2));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-predictedz-uo-setrunmounttimer"></a>


<a name="entry-api-uo-press"></a>

[Українська](UO-Commands-25#entry-api-uo-press) · [Русский](RU-UO-Commands-25#entry-api-uo-press) · [English](EN-UO-Commands-19#entry-api-uo-press) · [Deutsch](DE-UO-Commands-20#entry-api-uo-press) · [Français](FR-UO-Commands-21#entry-api-uo-press) · [Italiano](IT-UO-Commands-20#entry-api-uo-press) · [Español](ES-UO-Commands-20#entry-api-uo-press) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-press) · [日本語](JA-UO-Commands-22#entry-api-uo-press) · [한국어](KO-UO-Commands-21#entry-api-uo-press)

<a name="entry-api-uo-press-uopress"></a>
## UO.Press

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-press-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.Press(object? key);
void UO.Press(object? key, object? count);
void UO.Press(object? key, object? count, object? delay);
```

1 つ以上の仮想キーの押下を合成します。

<a name="entry-api-uo-press-引数"></a>
### 引数

- `key` - int 仮想キー Windows、byte に縮小されます。これは文字列ではなく、ID ターゲットでもありません。
- `count` — オプションの繰り返し回数、デフォルトは 1。 0/ネガティブ - 押すことも待つこともありません。
- `delay` - 最後のボタンを含め、各ボタンを押すたびにミリ秒単位のオプションの一時停止。デフォルトは 105 です。この機能によるさらなる制限なしに、ブリッジWait によって送信されます。

<a name="entry-api-uo-press-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="entry-api-uo-press-動作"></a>
### 動作

- Press はすべてのフォームを KeyPress に転送します。 KeyPress はループ count>0 を実行します: ブリッジ。KeyPress(キー)、ブリッジ。Wait(遅延)、カウント--。ブリッジは user32 keybd_event をダウン/アップに送信します。
- 入力フォーカスを使用して Graphics ClassicUO を開く必要があります。それ以外の場合、RequireGameInput はエラーをスローします。クリックすると現在のインターフェイス/マクロが処理されますが、サーバー コマンドの結果は返されません。

<a name="entry-api-uo-press-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-press-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.Press");
UO.Press(0x70);
```

<a name="entry-api-uo-press-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 1 つ以上の仮想キーの押下を合成します。

```csharp
UO.Press(0x70);
```

<a name="entry-api-uo-press-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Press はすべてのフォームを KeyPress に転送します。 KeyPress はループ count>0 を実行します: ブリッジ。KeyPress(キー)、ブリッジ。Wait(遅延)、カウント--。ブリッジは user32 keybd_event をダウン/アップに送信します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Press(0x70, 2, 250);
    return null;
}
```

<a name="entry-api-uo-press-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 入力フォーカスを使用して Graphics ClassicUO を開く必要があります。それ以外の場合、RequireGameInput はエラーをスローします。クリックすると現在のインターフェイス/マクロが処理されますが、サーバー コマンドの結果は返されません。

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
        UO.Press(0x70, 0);
        UO.Print("Zero count sends no key");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-press-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-press-uopresskey--uopressinteger"></a>
#### `UO.Press(key)` — `UO.Press(Integer)`

**引数:** `key` (Integer)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Press`](JA-Runtime-Helpers-8#helper-86c1ba7c248bd5b3).
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](JA-Runtime-Helpers-B#helper-bf13ca12b8aed727): `KeyPress(key)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void Press(int key) => KeyPress(key);
```

<a name="entry-api-uo-press-uopresskey-count--uopressintegerinteger"></a>
#### `UO.Press(key, count)` — `UO.Press(Integer,Integer)`

**引数:** `key` (Integer), `count` (Integer)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Press`](JA-Runtime-Helpers-4#helper-49017d38d65f4f75).
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](JA-Runtime-Helpers-E#helper-e08ad21e0d20a63d): `KeyPress(key, count)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void Press(int key, int count) => KeyPress(key, count);
```

<a name="entry-api-uo-press-uopresskey-count-delay--uopressintegerintegerinteger"></a>
#### `UO.Press(key, count, delay)` — `UO.Press(Integer,Integer,Integer)`

**引数:** `key` (Integer), `count` (Integer), `delay` (Integer)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Press`](JA-Runtime-Helpers-A#helper-a21a08da92d099ca).
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](JA-Runtime-Helpers-4#helper-40017d6d528c3ba6): `KeyPress(key, count, delay)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void Press(int key, int count, int delay) => KeyPress(key, count, delay);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-print"></a>

[Українська](UO-Commands-25#entry-api-uo-print) · [Русский](RU-UO-Commands-25#entry-api-uo-print) · [English](EN-UO-Commands-19#entry-api-uo-print) · [Deutsch](DE-UO-Commands-21#entry-api-uo-print) · [Français](FR-UO-Commands-21#entry-api-uo-print) · [Italiano](IT-UO-Commands-20#entry-api-uo-print) · [Español](ES-UO-Commands-20#entry-api-uo-print) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-print) · [日本語](JA-UO-Commands-22#entry-api-uo-print) · [한국어](KO-UO-Commands-21#entry-api-uo-print)

<a name="entry-api-uo-print-uoprint"></a>
## UO.Print

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-print-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.Print(object? msg);
void UO.Print(object? msg, object? color);
```

スクリプトの進行状況または停止条件に関するローカル メッセージを表示します。他のプレイヤーではなく、あなたがそれを見ます。

<a name="entry-api-uo-print-引数"></a>
### 引数

- RGB ではなく、`color` - UO hue。数値または 16 進数の文字列。ブリッジは下位 16 ビットを使用します。 graphic/typeと混同しないでください。例の 0x0044 は、選択された hue です。カラーなしの場合は、hue 0x03B2 が使用されます。 UO.Print(text, color) は最初にテキストを受け入れます。 UO.ColorPrint(color, text) – 最初に色を付けます。

<a name="entry-api-uo-print-戻り値"></a>
### 戻り値

戻り値の型 `void` を持つメソッドの呼び出しは、スタンドアロン ステートメント C# として記述されます。結果を代入したり確認したりすることはできません。ステートメントを完了しても、ゲームサーバーからの確認にはなりません。

<a name="entry-api-uo-print-動作"></a>
### 動作

- メッセージはゲーム ウィンドウの左下の領域とローカル ログに保存されます。コピーは出力 IDE で利用できます。マネージャーの一般ログで、スクリプト メッセージ フィルターを有効にします。エントリはゲーム ウィンドウなしで利用できます。サーバー システムのメッセージ フィルターは、そのようなレコードを選択しません。ネットワーク音声パケットは送信されません。頭上の碑文にはUO.CharPrintがあります。
- `UO.Print` は、ゲーム メッセージ ログに新しいエントリを追加します。まず、目的の検索文字列/結果を読み取るか保存し、次に診断メッセージを記録します。高速ループでは、反復ごとではなく、変更が発生したときにメッセージを記録します。
- 色なしの場合は、hue 0x03B2 が使用されます。 UO.Print(text, color) は最初にテキストを受け入れます。 UO.ColorPrint(color, text) – 最初に色を付けます。
- [UO.Print](JA-UO-Commands-22#entry-api-uo-print) · [UO.CharPrint](JA-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](JA-UO-Commands-23#entry-api-uo-say) · [UO.ConColor](JA-UO-Commands-05#entry-api-uo-concolor)

<a name="entry-api-uo-print-例-csx"></a>
### 例 .csx

```csharp
UO.Print("C# script started");
UO.Print($"Position: {UO.GetX()}, {UO.GetY()}");
```

<a name="entry-api-uo-print-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-print-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文で、戻り値はありません（`void`）。メッセージ本文は呼び出しに直接記載されています。

```csharp
UO.Print("Hello from C#");
```

<a name="entry-api-uo-print-1簡単なレポート---直接スクリプト"></a>
#### 1。簡単なレポート - 直接スクリプト

**引数と実行の流れ：**

- 処理済み=12 — すでに処理されたアイテムのデモ番号。 Convert.ToString はそれを文字列に変換します。この例では数値のみが報告されます。オブジェクト自体は転送されません。

```csharp
var processed = 12;
UO.Print("Processed item entries: " + Convert.ToString(processed), 0x0044);
```

<a name="entry-api-uo-print-2過負荷警告---スクリプト関数"></a>
#### 2。過負荷警告 - スクリプト関数

**引数と実行の流れ：**

- キャラクターの体重と最大値を読み取ります。ゼロまたは不明な最大値は過負荷とみなされません。重み >= 最大の場合、1 行が印刷され、メインが終了します。アイテムは捨てられません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.Print("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum), 0x0044);
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-print-3重みの変更のみをレポート---スクリプト-クラス"></a>
#### 3。重みの変更のみをレポート - スクリプト クラス

**引数と実行の流れ：**

- Main は重みを記憶し、1000 ミリ秒待機して、完全に宣言された ReportWeight を呼び出します。アシスタントは、重量が変更された場合にのみ印刷し、次のチェックのために新しい重量を返します。それ自体は無限ループを作成しません。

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.Print("Weight changed: " + Convert.ToString(current), 0x0044);
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-print-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-print-uoprintmsg--uoprintany"></a>
#### `UO.Print(msg)` — `UO.Print(Any)`

**引数:** `msg` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Print`](JA-Runtime-Helpers-4#helper-4c2c34ebac4ab5a7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](JA-Runtime-Helpers-4#helper-41a6467268a37a5e): `bridge.Print(msg.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](JA-Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void Print(InjectionValue msg)

        {

            bridge.Print(msg.ToString());

        }
```

<a name="entry-api-uo-print-uoprintmsg-color--uoprintanyany"></a>
#### `UO.Print(msg, color)` — `UO.Print(Any,Any)`

**引数:** `msg` (Any), `color` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Print`](JA-Runtime-Helpers-5#helper-53434bcf4a88ec2d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](JA-Runtime-Helpers-C#helper-c717484eee38f833): `bridge.Print(NumberConversions.ToInt(color), msg.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](JA-Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void Print(InjectionValue msg, InjectionValue color)

        {

            bridge.Print(NumberConversions.ToInt(color), msg.ToString());

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-privategettile"></a>

[Українська](UO-Commands-25#entry-api-uo-privategettile) · [Русский](RU-UO-Commands-25#entry-api-uo-privategettile) · [English](EN-UO-Commands-19#entry-api-uo-privategettile) · [Deutsch](DE-UO-Commands-21#entry-api-uo-privategettile) · [Français](FR-UO-Commands-21#entry-api-uo-privategettile) · [Italiano](IT-UO-Commands-20#entry-api-uo-privategettile) · [Español](ES-UO-Commands-20#entry-api-uo-privategettile) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-privategettile) · [日本語](JA-UO-Commands-22#entry-api-uo-privategettile) · [한국어](KO-UO-Commands-21#entry-api-uo-privategettile)

<a name="entry-api-uo-privategettile-uoprivategettile"></a>
## UO.PrivateGetTile

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-privategettile-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
string UO.PrivateGetTile(object? x, object? y, object? unknown, object? minTile, object? maxTile);
```

ローカル セル内の指定された範囲で最初の graphic を検索します。

<a name="entry-api-uo-privategettile-引数"></a>
### 引数

- `x` — 現在のマップの int ワールド座標。
- `y` — 現在のマップの int ワールド座標。
- `unknown` — 従来のパラメーター int は構文内に保持されますが、ブリッジはそれを使用しません。
- `minTile` - int 包含境界 graphic。順序は自動的に変更されません。 minTile>maxTile が一致しません。
- `maxTile` - int 包含境界 graphic。順序は自動的に変更されません。 minTile>maxTile が一致しません。

<a name="entry-api-uo-privategettile-戻り値"></a>
### 戻り値

string 最初に一致したgraphicの「0xXXXX」; 「0x0000」 - 一致しないか、マップがロードされていません。実際のgraphic=0 もこの表現を持ちます。

<a name="entry-api-uo-privategettile-動作"></a>
### 動作

- PrivateGetTile は、すべてのセル オブジェクトの TNext チェーンをマップ順に走査し、graphic>=minTile && graphic<=maxTile を比較します。静的のみフィルタリングされず、hue/高さは考慮されません。
- パスファインダー/サーバー要求はありません。正確に構造化されたジオメトリを作成するには、GetWorldCell/ReadStaticsXY を使用します。不足しているカードのガードは、以前の不一致のセンチネルを返します。

<a name="entry-api-uo-privategettile-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-privategettile-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535);
UO.Print("PrivateGetTile: " + Convert.ToString(result));
```

<a name="entry-api-uo-privategettile-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- ローカル セル内の指定された範囲で最初の graphic を検索します。

```csharp
UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535));
```

<a name="entry-api-uo-privategettile-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- PrivateGetTile は、すべてのセル オブジェクトの TNext チェーンをマップ順に走査し、graphic>=minTile && graphic<=maxTile を比較します。静的のみフィルタリングされず、hue/高さは考慮されません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0x0E21, 0x0E21));
    return null;
}
```

<a name="entry-api-uo-privategettile-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- パスファインダー/サーバー要求はありません。正確に構造化されたジオメトリを作成するには、GetWorldCell/ReadStaticsXY を使用します。不足しているカードのガードは、以前の不一致のセンチネルを返します。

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
        var tile = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535);
        if (Truth(tile != "0x0000"))
        {
            UO.Print(tile);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-privategettile-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-privategettile-uoprivategettilex-y-unknown-mintile-maxtile--uoprivategettileintegerintegerintegerintegerinteger"></a>
#### `UO.PrivateGetTile(x, y, unknown, minTile, maxTile)` — `UO.PrivateGetTile(Integer,Integer,Integer,Integer,Integer)`

**引数:** `x` (Integer), `y` (Integer), `unknown` (Integer), `minTile` (Integer), `maxTile` (Integer)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.PrivateGetTile`](JA-Runtime-Helpers-5#helper-570ab35c8ec26b8b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrivateGetTile`](JA-Runtime-Helpers-F#helper-f125a59b04870f35): `bridge.PrivateGetTile(x, y, unknown, minTile, maxTile)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string PrivateGetTile(int x, int y, int unknown, int minTile, int maxTile)

            => bridge.PrivateGetTile(x, y, unknown, minTile, maxTile);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-proxyip"></a>

[Українська](UO-Commands-25#entry-api-uo-proxyip) · [Русский](RU-UO-Commands-25#entry-api-uo-proxyip) · [English](EN-UO-Commands-19#entry-api-uo-proxyip) · [Deutsch](DE-UO-Commands-21#entry-api-uo-proxyip) · [Français](FR-UO-Commands-21#entry-api-uo-proxyip) · [Italiano](IT-UO-Commands-20#entry-api-uo-proxyip) · [Español](ES-UO-Commands-20#entry-api-uo-proxyip) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-proxyip) · [日本語](JA-UO-Commands-22#entry-api-uo-proxyip) · [한국어](KO-UO-Commands-21#entry-api-uo-proxyip)

<a name="entry-api-uo-proxyip-uoproxyip"></a>
## UO.ProxyIP

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-proxyip-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.ProxyIP();
```

現在のプロファイルのプロキシ アドレスを読み取り、接続する前に選択されたルートを確認します。

<a name="entry-api-uo-proxyip-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-proxyip-戻り値"></a>
### 戻り値

string: 指定された IP または DNS はプロキシ名です。直接結合の場合は空の文字列。ここでは、DNS-name は IP に変換されません。これはゲームサーバーのアドレスではありません。

<a name="entry-api-uo-proxyip-動作"></a>
### 動作

- パラメータはありません。接続なしの場合も含めて、このセッションの所有者の設定を読み取ります。プロキシを有効または無効にせず、プロキシにアクセスせず、再接続したり、パスワードを公開したりしません。マネージド プロキシを使用しない通常の Full は、直接接続値を返します。接続の変更を適用するには、プロファイルを変更し、セッションを再起動します。プロファイルはログインとゲーム接続の両方に使用されます。

<a name="entry-api-uo-proxyip-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-proxyip-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.ProxyIP();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-proxyip-1-uoproxyip---1---直接スクリプト"></a>
#### 1。 UO.ProxyIP - 1 - 直接スクリプト

**引数と実行の流れ：**

- Main は現在の設定を返します。 proxy.example.invalid:1080 の場合、アドレスは「proxy.example.invalid」、ポート 1080、UseProxy == 1 です。直接接続の場合は、それぞれ「」、0、0。サンプル ドメインはスタブであり、動作するプロキシではありません。

```csharp
return UO.ProxyIP();
```

<a name="entry-api-uo-proxyip-2-uoproxyip--2--スクリプト関数"></a>
#### 2。 UO.ProxyIP — 2 — スクリプト関数

**引数と実行の流れ：**

- 配列には、完全に一致する 2 つの解決されたアドレスが含まれています。ループは、UseProxy == 1 の場合にのみ設定された名前を比較し、一致する場合は 1 を返し、一致しない場合は 0 を返します。名前を自分の名前に置き換えます。これは構成チェックであり、リモート プロキシの信頼性ではありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] allowed = new dynamic[checked((int)(1) + 1)];
    allowed[0] = "proxy.example.invalid";
    allowed[1] = "127.0.0.1";
    if (Truth(UO.UseProxy()))
    {
        var index = 0;
        while (Truth(index < ArrayLength(allowed)))
        {
            if (Truth(UO.ProxyIP() == allowed[index]))
            {
                return 1;
            }

            index = index + 1;
        }
    }

    return 0;
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-proxyip-3-uoproxyip---3---シナリオクラス"></a>
#### 3。 UO.ProxyIP - 3 - シナリオクラス

**引数と実行の流れ：**

- RequireRoute はアドレス = "proxy.example.invalid"、ポート = 1080 を受け取ります。 UO.Connect までの 3 つの設定をすべて確認します。不一致がある場合、接続なしで 0 が与えられます。マッチは接続を要求し、1 を与えます。これはリクエストであり、ゲームへの参加を確認するものではありません。両方のプラグを交換します。 UO.Connected 別途ご確認ください。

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
        return RequireRoute("proxy.example.invalid", 1080);
        return null;
    }

    dynamic RequireRoute(dynamic address, dynamic port)
    {
        if (!(Truth(UO.UseProxy())))
        {
            return 0;
        }

        if (Truth(UO.ProxyIP() != address) || Truth(UO.ProxyPort() != port))
        {
            return 0;
        }

        UO.Connect();
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-proxyip-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-proxyip-uoproxyip--uoproxyip"></a>
#### `UO.ProxyIP()` — `UO.ProxyIP()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-5#helper-553e956dc1c03feb).

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "proxyip": return new InjectionValue((bridge as IProxyMetadataBridge)?.ProxyAddress ?? string.Empty);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


