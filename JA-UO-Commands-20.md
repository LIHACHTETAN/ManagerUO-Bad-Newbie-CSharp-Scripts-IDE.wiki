# UO コマンド 20

<a name="entry-api-uo-launch"></a>

[Українська](UO-Commands-22#entry-api-uo-launch) · [Русский](RU-UO-Commands-22#entry-api-uo-launch) · [English](EN-UO-Commands-17#entry-api-uo-launch) · [Deutsch](DE-UO-Commands-18#entry-api-uo-launch) · [Français](FR-UO-Commands-18#entry-api-uo-launch) · [Italiano](IT-UO-Commands-18#entry-api-uo-launch) · [Español](ES-UO-Commands-18#entry-api-uo-launch) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-launch) · [日本語](JA-UO-Commands-20#entry-api-uo-launch) · [한국어](KO-UO-Commands-18#entry-api-uo-launch)

<a name="entry-api-uo-launch-uolaunch"></a>
## UO.Launch

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-launch-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.Launch(object? file);
int UO.Launch(object? file, object? parameters);
int UO.Launch(object? file, object? parameters, object? workingDirectory);
int UO.Launch(object? file, object? parameters, object? workingDirectory, object? hidden);
```

<a name="entry-api-uo-launch-引数"></a>
### 引数

- `file` — プログラムまたはドキュメントの必須のパス/名前。テキストに変換されると、外側のスペースが削除されます。値が空の場合は、0 とエラー メッセージが表示されます。正確なプログラムを選択するには、フルパスを使用します。ファイル自体に外側の引用符を追加する必要はありません。
- `workingDirectory` — プロセスのオプションの作業フォルダー。省略または空行がある場合は、現在のスクリプトのフォルダーが使用されます。ランタイムにそのようなフォルダーがない場合、ブリッジはクライアントの現在の作業フォルダーを使用します。これは必ずしもゲーム フォルダーや EXE クライアント フォルダーであるとは限りません。
- `hidden` — オプションのブール値、デフォルトは false。 true は、OS シェルから開くことを無効にし、コンソール ウィンドウなしで起動するように要求します。実行可能ファイルが必要です。 false ではドキュメントの関連付けが可能です。 GUI プログラム自体は引き続きウィンドウを表示できます。

<a name="entry-api-uo-launch-戻り値"></a>
### 戻り値

int: 1 (true) Process.Start がプロセス オブジェクトを返した場合。それ以外の場合は、0 (false)。 C# では、結果 == 1 または結果 != 0 を確認します。 int を true と直接比較することはできません。これはPID、終了コード、または作業完了の確認ではありません。例外が発生した場合はエラーが出力され、0が返されます。すでに実行中のプログラムを通じてドキュメントを開くと、OS が新しいプロセスを返さないことがあります。この場合、0 はドキュメントが開かれていないことを証明しません。

<a name="entry-api-uo-launch-動作"></a>
### 動作

- 指定された順序で 1 ～ 4 つの引数のオーバーロードのみが許可されます。 hidden を指定し、デフォルトの作業フォルダーをそのまま使用するには、3 番目の引数として空の文字列を渡します。 file/parameters/workingDirectory をテキストに変換する場合、ファイルの存在は事前にチェックされません。
- デフォルトのフォルダーは、現在実行中のスクリプトによって決まります。 hidden=true を指定すると、相対プログラム パスが最初に workingDirectory と照合されます。部分的な OS 名の検索と関連付けはシステム固有です。フルパスを使用すると曖昧さがなくなります。作業フォルダーまたはプログラムが使用できない場合、起動に失敗する可能性があります。
- 外部プロセスは独立して実行されます。 Launch は完了を待たず、stdout/stderr を読み取らず、スクリプトが停止しても終了しません。 hidden の true は起動メソッドのリクエストであり、ウィンドウが非表示になることを保証するものではありません。 Process オブジェクトはリクエスト後に解放されます。実行中のプログラム自体は引き続き実行されます。

<a name="entry-api-uo-launch-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-launch-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.Launch("loot-report.txt");
UO.Print("Launch: " + Convert.ToString(result));
```

<a name="entry-api-uo-launch-1既製のマイニング-レポートを開く---直接スクリプト"></a>
#### 1。既製のマイニング レポートを開く - 直接スクリプト

**引数と実行の流れ：**

- 既存の loot-report.txt をスクリプトの隣に配置します。 OS は、.txt に割り当てられたアプリケーションでそれを開きます。 Main は、レポートの内容やレポートが読み取られたことの確認ではなく、Launch リクエストの結果を返します。

```csharp
var started = UO.Launch("loot-report.txt");
return started;
```

<a name="entry-api-uo-launch-2スペースを含むパスをエディターに渡す---スクリプト関数"></a>
#### 2。スペースを含むパスをエディターに渡す - スクリプト関数

**引数と実行の流れ：**

- フォルダーとレポートは存在する必要があります。それらを自分のものに置き換えてください。 Chr(34) ​​は、引数内のレポートの完全なパスを二重引用符で囲みます。 notepad.exe はシステムにアクセスできる必要があります。 false は通常のエディタ ウィンドウを有効にします。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var report = "C:\\UO Scripts\\loot report.txt";
    var arguments = Chr(34) + report + Chr(34);
    return UO.Launch("notepad.exe", arguments, "C:\\UO Scripts", false);
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

<a name="entry-api-uo-launch-3コンソール-ウィンドウを使用せずにローカル-ログのリストを作成する---スクリプト-クラス"></a>
#### 3。コンソール ウィンドウを使用せずにローカル ログのリストを作成する - スクリプト クラス

**引数と実行の流れ：**

- Windows の例では、組み込みの cmd.exe が実行されます。スクリプト フォルダーに、*.log のリストを含む log-files.txt が作成または上書きされます。 3 番目の引数を空にするとスクリプト フォルダーが保存され、true はコンソールを非表示にします。 Main からの true は起動のみを意味します。ファイルはまだ準備ができていない可能性があり、*.log やユーティリティ エラーがない場合でも、すでに取得されている結果 Launch は変更されません。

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-launch-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-launch-uolaunchfile--uolaunchany"></a>
#### `UO.Launch(file)` — `UO.Launch(Any)`

**引数:** `file` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Launch]`](JA-Runtime-Helpers-E#helper-e1a8f663e10dc80e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactLaunch`](JA-Runtime-Helpers-5#helper-53221c21b967e319): `CompactLaunch(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactLaunch(values))
```

<a name="entry-api-uo-launch-uolaunchfile-parameters--uolaunchanyany"></a>
#### `UO.Launch(file, parameters)` — `UO.Launch(Any,Any)`

**引数:** `file` (Any), `parameters` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Launch]`](JA-Runtime-Helpers-E#helper-e1a8f663e10dc80e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactLaunch`](JA-Runtime-Helpers-5#helper-53221c21b967e319): `CompactLaunch(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactLaunch(values))
```

<a name="entry-api-uo-launch-uolaunchfile-parameters-workingdirectory--uolaunchanyanyany"></a>
#### `UO.Launch(file, parameters, workingDirectory)` — `UO.Launch(Any,Any,Any)`

**引数:** `file` (Any), `parameters` (Any), `workingDirectory` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Launch]`](JA-Runtime-Helpers-E#helper-e1a8f663e10dc80e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactLaunch`](JA-Runtime-Helpers-5#helper-53221c21b967e319): `CompactLaunch(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactLaunch(values))
```

<a name="entry-api-uo-launch-uolaunchfile-parameters-workingdirectory-hidden--uolaunchanyanyanyany"></a>
#### `UO.Launch(file, parameters, workingDirectory, hidden)` — `UO.Launch(Any,Any,Any,Any)`

**引数:** `file` (Any), `parameters` (Any), `workingDirectory` (Any), `hidden` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Launch]`](JA-Runtime-Helpers-E#helper-e1a8f663e10dc80e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactLaunch`](JA-Runtime-Helpers-5#helper-53221c21b967e319): `CompactLaunch(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactLaunch(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-life"></a>

[Українська](UO-Commands-22#entry-api-uo-life) · [Русский](RU-UO-Commands-22#entry-api-uo-life) · [English](EN-UO-Commands-17#entry-api-uo-life) · [Deutsch](DE-UO-Commands-18#entry-api-uo-life) · [Français](FR-UO-Commands-18#entry-api-uo-life) · [Italiano](IT-UO-Commands-18#entry-api-uo-life) · [Español](ES-UO-Commands-18#entry-api-uo-life) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-life) · [日本語](JA-UO-Commands-20#entry-api-uo-life) · [한국어](KO-UO-Commands-18#entry-api-uo-life)

<a name="entry-api-uo-life-uolife"></a>
## UO.Life

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-life-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.Life();
```

ローカル モデルから現在の健全性を読み取ります。

<a name="entry-api-uo-life-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-life-戻り値"></a>
### 戻り値

int は、パーセンテージや bool ではなく、Hits フィールドの値です。 0 は、実際の値または欠損データを示す可能性があります。ゼロ最大値を除数として使用することはできません。他人のmobileの場合は意味が分からない可能性があります。 HP/HitsMax には、正確なポイントではなく、相対的なサーバー スケールが含まれる場合があります。 HP=0 は死亡を証明するものではありません。これには Dead/IsDead があります。

<a name="entry-api-uo-life-動作"></a>
### 動作

- このコマンドはステータスをオープンせず、サーバーの更新も要求しません。クライアントは、すでにロードされているデータのみを読み取ります。特性を変更せず、パケットを送信しません。
- 結果は別の読み物になります。 Exists と次の挑戦の間に世界は変わるかもしれません。複数のクエリはアトミック スナップショットを形成しません。
- オブジェクトを読み取るとき、World.Get は欠落しているものまたは IsDestroyed を拒否し、結果は 0 になります。 HP/HitsMax は、これらのフィールドを持つ項目を含めてエンティティから読み取られます。 Mana/Stamina - モバイル専用。引数なしでselfをお読みください。パラメーターのない同じ名前のバリアントには、必ずしも ID を持つバリアントがあるとは限りません: シグネチャを参照してください。
- 引数なしで読み取ると、プレーヤーが見つからないか破壊された場合にも 0 が返されます。これは、World.Get 経由のフォームだけでなく、直接の Mana/Stamina とその最大値にも適用されます。死んだキャラクターが存在しても値を保持できます。

<a name="entry-api-uo-life-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-life-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.Life();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-life-1キャラクターの値を出力します---直接スクリプト"></a>
#### 1。キャラクターの値を出力します - 直接スクリプト

**引数と実行の流れ：**

- 引数なしの呼び出しは self となります。 value には 1 つの数値が格納されます。Convert.ToString はメッセージのみに変換されます。

```csharp
var value = UO.Life();
UO.Print("Life: " + Convert.ToString(value));
```

<a name="entry-api-uo-life-2チェックまたは計算に値を適用---スクリプト関数"></a>
#### 2。チェックまたは計算に値を適用 - スクリプト関数

**引数と実行の流れ：**

- このフィールドに適用されたしきい値または計算が表示されます。条件内の数値は設定例であり、サーバーの制限ではありません。最大値で割る前に、その正性がチェックされます。

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-life-3完全なヘルパー関数-readvalue---スクリプト-クラス"></a>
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-life-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-life-uolife--uolife"></a>
#### `UO.Life()` — `UO.Life()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-A#helper-a186b54dc25a72ca).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](JA-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "life": return new InjectionValue(bridge.GetHP(bridge.Self));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-light"></a>

[Українська](UO-Commands-22#entry-api-uo-light) · [Русский](RU-UO-Commands-22#entry-api-uo-light) · [English](EN-UO-Commands-17#entry-api-uo-light) · [Deutsch](DE-UO-Commands-18#entry-api-uo-light) · [Français](FR-UO-Commands-18#entry-api-uo-light) · [Italiano](IT-UO-Commands-18#entry-api-uo-light) · [Español](ES-UO-Commands-18#entry-api-uo-light) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-light) · [日本語](JA-UO-Commands-20#entry-api-uo-light) · [한국어](KO-UO-Commands-18#entry-api-uo-light)

<a name="entry-api-uo-light-uolight"></a>
## UO.Light

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-light-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.Light();
void UO.Light(object? value);
```

クライアントの全体的な照明をローカルに設定します。

<a name="entry-api-uo-light-引数"></a>
### 引数

- `value` — オプションの整数: 0..30、この範囲に限定されます。引数のない形式では 0 を使用します。これは読み取りではなく書き込みです。

<a name="entry-api-uo-light-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="entry-api-uo-light-動作"></a>
### 動作

- ExecuteLegacyManualAlias は Arg(0) を渡しますが、不足している引数は 0 です。 SetLight は、Light.Overall および Light.RealOverall に byte の制限値を割り当てます。
- 他のプレイヤーの照明を変更せず、サーバーに要求しません。次のライティング サーバー パッケージで値を置き換えることができます。

<a name="entry-api-uo-light-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-light-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.Light");
UO.Light();
```

<a name="entry-api-uo-light-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- クライアントの全体的な照明をローカルに設定します。

```csharp
UO.Light();
```

<a name="entry-api-uo-light-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- ExecuteLegacyManualAlias は Arg(0) を渡しますが、不足している引数は 0 です。 SetLight は、Light.Overall および Light.RealOverall に byte の制限値を割り当てます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Light(15);
    return null;
}
```

<a name="entry-api-uo-light-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 他のプレイヤーの照明を変更せず、サーバーに要求しません。次のライティング サーバー パッケージで値を置き換えることができます。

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
        UO.Light(99);
        UO.Print("Light clamped to 30");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-light-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-light-uolight--uolight"></a>
#### `UO.Light()` — `UO.Light()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-F#helper-f39840976ee8ced2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetLight`](JA-Runtime-Helpers-1#helper-152c5cffc72a9404): `bridge.SetLight(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](JA-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "light": bridge.SetLight(Arg(0)); break;
```

<a name="entry-api-uo-light-uolightvalue--uolightany"></a>
#### `UO.Light(value)` — `UO.Light(Any)`

**引数:** `value` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-F#helper-f39840976ee8ced2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetLight`](JA-Runtime-Helpers-1#helper-152c5cffc72a9404): `bridge.SetLight(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](JA-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "light": bridge.SetLight(Arg(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-linecount"></a>

[Українська](UO-Commands-22#entry-api-uo-linecount) · [Русский](RU-UO-Commands-22#entry-api-uo-linecount) · [English](EN-UO-Commands-17#entry-api-uo-linecount) · [Deutsch](DE-UO-Commands-18#entry-api-uo-linecount) · [Français](FR-UO-Commands-18#entry-api-uo-linecount) · [Italiano](IT-UO-Commands-18#entry-api-uo-linecount) · [Español](ES-UO-Commands-18#entry-api-uo-linecount) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-linecount) · [日本語](JA-UO-Commands-20#entry-api-uo-linecount) · [한국어](KO-UO-Commands-19#entry-api-uo-linecount)

<a name="entry-api-uo-linecount-uolinecount"></a>
## UO.LineCount

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-linecount-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.LineCount();
```

最後の検索から一致する行の数を読み取ります。

<a name="entry-api-uo-linecount-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-linecount-戻り値"></a>
### 戻り値

int は、最後にチェックされた領域内の一致するレコードの数です。一致するものがない場合は 0; newestOnly=true の場合、1 以下です。これは、ログ全体の行数、1 つのメッセージ内の部分文字列の出現数、または見つかったテキストの位置ではありません。

<a name="entry-api-uo-linecount-動作"></a>
### 動作

- 検索では、制限、時間、serial、hue、および 1 つの引数 SetJournalLine が考慮されます。直接 Journal/GetJournal はカウンターを再計算しません。掃除するとリセットされます。カウンタは現在のスクリプトのブリッジに属します。

<a name="entry-api-uo-linecount-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-linecount-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.LineCount();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-linecount-1すべてのマッチは直接スクリプトです"></a>
#### 1。すべてのマッチは直接スクリプトです

**引数と実行の流れ：**

- 無制限に検索して登録してください。ライン内の鉱石の数ではなく、ラインがカウントされます。
- 結果 — 位置プラス 1;一致 - 別個の数量。

```csharp
var result = UO.InJournal("ore", -1);
var matches = UO.LineCount();
UO.Print(Convert.ToString(matches));
```

<a name="entry-api-uo-linecount-2最後の-10-行間の一致はスクリプトの機能です"></a>
#### 2。最後の 10 行間の一致はスクリプトの機能です

**引数と実行の流れ：**

- 10 — チェックされる最大行数。場合が考慮されます。
- もっと古い一致がある場合でも、カウントの範囲は 0 から 10 までです。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var result = UO.InJournal("ore", 10);
    UO.Print(Convert.ToString(UO.LineCount()));
    return null;
}
```

<a name="entry-api-uo-linecount-3早期終了検索---スクリプト-クラス"></a>
#### 3。早期終了検索 - スクリプト クラス

**引数と実行の流れ：**

- serial/color=-1、time=0/0 — フィルターは無効になります。 true は、最初に一致した行で検索を停止します。
- checkedMatches は 0 または 1 と等しく、ログ全体の一致の総数を示しません。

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
        var result = UO.InJournal("ore", -1, -1, 0, 0, true, false);
        var checkedMatches = UO.LineCount();
        UO.Print(Convert.ToString(checkedMatches));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-linecount-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-linecount-uolinecount--uolinecount"></a>
#### `UO.LineCount()` — `UO.LineCount()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-7#helper-72b8d5fc64d5e7f5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalMatchCount`](JA-Runtime-Helpers-6#helper-65c6654762b535b4): `bridge.JournalMatchCount()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "linecount": return new InjectionValue(bridge.JournalMatchCount());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lineid"></a>

[Українська](UO-Commands-22#entry-api-uo-lineid) · [Русский](RU-UO-Commands-22#entry-api-uo-lineid) · [English](EN-UO-Commands-17#entry-api-uo-lineid) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lineid) · [Français](FR-UO-Commands-18#entry-api-uo-lineid) · [Italiano](IT-UO-Commands-18#entry-api-uo-lineid) · [Español](ES-UO-Commands-18#entry-api-uo-lineid) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lineid) · [日本語](JA-UO-Commands-20#entry-api-uo-lineid) · [한국어](KO-UO-Commands-19#entry-api-uo-lineid)

<a name="entry-api-uo-lineid-uolineid"></a>
## UO.LineID

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-lineid-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.LineID();
```

選択した日記エントリの著者の数値 serial を返します。

<a name="entry-api-uo-lineid-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-lineid-戻り値"></a>
### 戻り値

作者のint - 32-bit serial。選択肢はありません - 0。最上位ビットは、符号付き int により負の数になる場合があります。 GetFoundedTextSerial は完全な 16 進表現を保持します。これはgraphic/typeではありません。

<a name="entry-api-uo-lineid-動作"></a>
### 動作

- Search and Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのエントリのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。
- Getter は検索を実行せず、最新の行を選択します。 Null/空の値は有効なデータである可能性があります。検索結果を考慮してください。

<a name="entry-api-uo-lineid-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-lineid-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.LineID();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-lineid-1検索後にフィールドを読み取る---直接スクリプト"></a>
#### 1。検索後にフィールドを読み取る - 直接スクリプト

**引数と実行の流れ：**

- Notice — 検索されたテキストの例。 Getter は、検索が成功した後にのみパラメーターなしで呼び出されます。
- 作者のint - 32-bit serial。選択肢はありません - 0。最上位ビットは、符号付き int により負の数になる場合があります。 GetFoundedTextSerial は完全な 16 進表現を保持します。これはgraphic/typeではありません。

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.LineID();
    UO.Print("Speaker serial: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lineid-2特定の行のフィールドを読み取る---スクリプト関数"></a>
#### 2。特定の行のフィールドを読み取る - スクリプト関数

**引数と実行の流れ：**

- Journal(0) は新しいエントリを選択します。インデックスと値はPrintまで読み込まれます。
- インデックス チェックを使用すると、レコードが存在しないことと、有効な null または空のフィールドを区別できます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.LineID();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lineid-3次のルックアップの前にフィールドを保存---スクリプト-クラス"></a>
#### 3。次のルックアップの前にフィールドを保存 - スクリプト クラス

**引数と実行の流れ：**

- 最初の検索では成功が選択され、2 番目の検索では選択が置換またはリセットされます。保存されたファイルには、必須フィールドのコピーがすでに含まれています。
- 保存された var は、新たな検索、メッセージの消去または受信によって変更されません。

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
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.LineID();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lineid-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-lineid-uolineid--uolineid"></a>
#### `UO.LineID()` — `UO.LineID()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-B#helper-bb547dc37a78e6a8).

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "lineid": return new InjectionValue(selectedJournalEntry?.Serial ?? 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lineindex"></a>

[Українська](UO-Commands-22#entry-api-uo-lineindex) · [Русский](RU-UO-Commands-22#entry-api-uo-lineindex) · [English](EN-UO-Commands-17#entry-api-uo-lineindex) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lineindex) · [Français](FR-UO-Commands-19#entry-api-uo-lineindex) · [Italiano](IT-UO-Commands-18#entry-api-uo-lineindex) · [Español](ES-UO-Commands-18#entry-api-uo-lineindex) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lineindex) · [日本語](JA-UO-Commands-20#entry-api-uo-lineindex) · [한국어](KO-UO-Commands-19#entry-api-uo-lineindex)

<a name="entry-api-uo-lineindex-uolineindex"></a>
## UO.LineIndex

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-lineindex-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.LineIndex();
```

選択したエントリがまだログに保存されている場合は、そのエントリの現在のインデックスを返します。

<a name="entry-api-uo-lineindex-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-lineindex-戻り値"></a>
### 戻り値

int は、0 (最新の行) からの現在のインデックスです。 -1 は、選択の余地がない、または選択したエントリがすでに削除/削除されていることを意味します。これは InJournal の結果ではありません。1 をインデックスから差し引く必要はありません。

<a name="entry-api-uo-lineindex-動作"></a>
### 動作

- Search and Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのエントリのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。
- インデックスはレコードの ID に基づいて再計算されます。新しいメッセージを受信すると増加します。保存されている古いインデックスは定数 ID ではありません。テキストの場合は、GetFoundedText の方が安全です。

<a name="entry-api-uo-lineindex-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-lineindex-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.LineIndex();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-lineindex-1見つかったレコードのインデックス---直接スクリプト"></a>
#### 1。見つかったレコードのインデックス - 直接スクリプト

**引数と実行の流れ：**

- 引数なしの Getter は、現在のスクリプトの選択内容を読み取ります。 0 — 新しい行、-1 — 現在のバッファーに行がありません。
- テキストは保存されたエントリから取得されるため、新しいメッセージによって置き換えられることはありません。

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var index = UO.LineIndex();
    var text = UO.GetFoundedText();
    UO.Print(Convert.ToString(index) + ": " + text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lineindex-2チェックフォワードリード---スクリプト関数"></a>
#### 2。チェックフォワードリード - スクリプト関数

**引数と実行の流れ：**

- Journal(0) は最後のエントリを選択します。チェックでは空のログは除外されます。
- 有効なエントリには空のテキストが許可されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    if (Truth(UO.LineIndex() >= 0))
    {
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lineindex-3待機後のインデックスの更新---スクリプト-クラス"></a>
#### 3。待機後のインデックスの更新 - スクリプト クラス

**引数と実行の流れ：**

- 100 ミリ秒待つと、新しいメッセージが到着します。同じエントリが再び見つかった後。
- 削除すると増加するか、-1になる可能性があります。 GetFoundedText には保存されたテキストがまだ含まれています。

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
        if (Truth(UO.InJournal("needle") > 0))
        {
            var before = UO.LineIndex();
            UO.Wait(100);
            var after = UO.LineIndex();
            UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lineindex-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-lineindex-uolineindex--uolineindex"></a>
#### `UO.LineIndex()` — `UO.LineIndex()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-E#helper-e2d002807cd83e19).
- [`InjectionScript.Runtime.InjectionApiUO.GetFoundedTextIndex`](JA-Runtime-Helpers-7#helper-79dc02fd3f22786f): `GetFoundedTextIndex()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "lineindex": return new InjectionValue(GetFoundedTextIndex());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-linemsgtype"></a>

[Українська](UO-Commands-22#entry-api-uo-linemsgtype) · [Русский](RU-UO-Commands-22#entry-api-uo-linemsgtype) · [English](EN-UO-Commands-17#entry-api-uo-linemsgtype) · [Deutsch](DE-UO-Commands-18#entry-api-uo-linemsgtype) · [Français](FR-UO-Commands-19#entry-api-uo-linemsgtype) · [Italiano](IT-UO-Commands-18#entry-api-uo-linemsgtype) · [Español](ES-UO-Commands-18#entry-api-uo-linemsgtype) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-linemsgtype) · [日本語](JA-UO-Commands-20#entry-api-uo-linemsgtype) · [한국어](KO-UO-Commands-19#entry-api-uo-linemsgtype)

<a name="entry-api-uo-linemsgtype-uolinemsgtype"></a>
## UO.LineMsgType

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-linemsgtype-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.LineMsgType();
```

選択したログ エントリのネットワーク メッセージ タイプを返します。

<a name="entry-api-uo-linemsgtype-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-linemsgtype-戻り値"></a>
### 戻り値

int - コード MessageType: 0 レギュラー、1 システム、2 エモート、3 リミット 3 スペル、6 ラベル、7 フォーカス、8 ささやき、9 エール、 10 呪文、13 ギルド、14 アライアンス、15 コマンド、16 GmChat、192 エンコード、255 パーティー。仕方がありません0。これらはクラシック コード UO です。サードパーティの例とは異なる番号に置き換えないでください。

<a name="entry-api-uo-linemsgtype-動作"></a>
### 動作

- Search and Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのエントリのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。
- Getter は検索を実行せず、最新の行を選択します。 Null/空の値は有効なデータである可能性があります。検索結果を考慮してください。

<a name="entry-api-uo-linemsgtype-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-linemsgtype-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.LineMsgType();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-linemsgtype-1検索後にフィールドを読み取る---直接スクリプト"></a>
#### 1。検索後にフィールドを読み取る - 直接スクリプト

**引数と実行の流れ：**

- Notice — 検索されたテキストの例。 Getter は、検索が成功した後にのみパラメーターなしで呼び出されます。
- int - コード MessageType: 0 レギュラー、1 システム、2 エモート、3 リミット 3 スペル、6 ラベル、7 フォーカス、8 ささやき、9 エール、 10 呪文、13 ギルド、14 アライアンス、15 コマンド、16 GmChat、192 エンコード、255 パーティー。仕方がありません0。これらはクラシック コード UO です。サードパーティの例とは異なる番号に置き換えないでください。

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.LineMsgType();
    UO.Print("Message type: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linemsgtype-2特定の行のフィールドを読み取る---スクリプト関数"></a>
#### 2。特定の行のフィールドを読み取る - スクリプト関数

**引数と実行の流れ：**

- Journal(0) は新しいエントリを選択します。インデックスと値はPrintまで読み込まれます。
- インデックス チェックを使用すると、レコードが存在しないことと、有効な null または空のフィールドを区別できます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.LineMsgType();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linemsgtype-3次のルックアップの前にフィールドを保存---スクリプト-クラス"></a>
#### 3。次のルックアップの前にフィールドを保存 - スクリプト クラス

**引数と実行の流れ：**

- 最初の検索では成功が選択され、2 番目の検索では選択が置換またはリセットされます。保存されたファイルには、必須フィールドのコピーがすでに含まれています。
- 保存された var は、新たな検索、メッセージの消去または受信によって変更されません。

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
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.LineMsgType();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-linemsgtype-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-linemsgtype-uolinemsgtype--uolinemsgtype"></a>
#### `UO.LineMsgType()` — `UO.LineMsgType()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-A#helper-a7a56a0cf5b45d41).

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "linemsgtype": return new InjectionValue(selectedJournalEntry?.MessageType ?? 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-linename"></a>

[Українська](UO-Commands-22#entry-api-uo-linename) · [Русский](RU-UO-Commands-22#entry-api-uo-linename) · [English](EN-UO-Commands-17#entry-api-uo-linename) · [Deutsch](DE-UO-Commands-18#entry-api-uo-linename) · [Français](FR-UO-Commands-19#entry-api-uo-linename) · [Italiano](IT-UO-Commands-18#entry-api-uo-linename) · [Español](ES-UO-Commands-18#entry-api-uo-linename) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-linename) · [日本語](JA-UO-Commands-20#entry-api-uo-linename) · [한국어](KO-UO-Commands-19#entry-api-uo-linename)

<a name="entry-api-uo-linename-uolinename"></a>
## UO.LineName

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-linename-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.LineName();
```

選択した日記エントリの著者名を返します。

<a name="entry-api-uo-linename-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-linename-戻り値"></a>
### 戻り値

string — 選択したエントリの作成者の名前 (システム名やキャラクター名など)。選択/名前のない空の文字列。名前はキャラクターの一意性を保証するものではありません。

<a name="entry-api-uo-linename-動作"></a>
### 動作

- Search and Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのエントリのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。
- Getter は検索を実行せず、最新の行を選択します。 Null/空の値は有効なデータである可能性があります。検索結果を考慮してください。

<a name="entry-api-uo-linename-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-linename-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.LineName();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-linename-1検索後にフィールドを読み取る---直接スクリプト"></a>
#### 1。検索後にフィールドを読み取る - 直接スクリプト

**引数と実行の流れ：**

- Notice — 検索されたテキストの例。 Getter は、検索が成功した後にのみパラメーターなしで呼び出されます。
- string — 選択したエントリの作成者の名前 (システム名やキャラクター名など)。選択/名前のない空の文字列。名前はキャラクターの一意性を保証するものではありません。

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.LineName();
    UO.Print("Speaker: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linename-2特定の行のフィールドを読み取る---スクリプト関数"></a>
#### 2。特定の行のフィールドを読み取る - スクリプト関数

**引数と実行の流れ：**

- Journal(0) は新しいエントリを選択します。インデックスと値はPrintまで読み込まれます。
- インデックス チェックを使用すると、レコードが存在しないことと、有効な null または空のフィールドを区別できます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.LineName();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linename-3次のルックアップの前にフィールドを保存---スクリプト-クラス"></a>
#### 3。次のルックアップの前にフィールドを保存 - スクリプト クラス

**引数と実行の流れ：**

- 最初の検索では成功が選択され、2 番目の検索では選択が置換またはリセットされます。保存されたファイルには、必須フィールドのコピーがすでに含まれています。
- 保存された var は、新たな検索、メッセージの消去または受信によって変更されません。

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
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.LineName();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-linename-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-linename-uolinename--uolinename"></a>
#### `UO.LineName()` — `UO.LineName()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-5#helper-593d5eb131733ee0).

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "linename": return new InjectionValue(selectedJournalEntry?.Name ?? string.Empty);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-linetextcolor"></a>

[Українська](UO-Commands-22#entry-api-uo-linetextcolor) · [Русский](RU-UO-Commands-22#entry-api-uo-linetextcolor) · [English](EN-UO-Commands-17#entry-api-uo-linetextcolor) · [Deutsch](DE-UO-Commands-18#entry-api-uo-linetextcolor) · [Français](FR-UO-Commands-19#entry-api-uo-linetextcolor) · [Italiano](IT-UO-Commands-18#entry-api-uo-linetextcolor) · [Español](ES-UO-Commands-18#entry-api-uo-linetextcolor) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-linetextcolor) · [日本語](JA-UO-Commands-20#entry-api-uo-linetextcolor) · [한국어](KO-UO-Commands-19#entry-api-uo-linetextcolor)

<a name="entry-api-uo-linetextcolor-uolinetextcolor"></a>
## UO.LineTextColor

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-linetextcolor-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.LineTextColor();
```

選択したログ エントリの数値の色を返します。

<a name="entry-api-uo-linetextcolor-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-linetextcolor-戻り値"></a>
### 戻り値

選択したエントリのint - UO hue (0…65535);仕方がありません0。ゼロは色として許容されます。これは作者のRGB や ID ではありません。

<a name="entry-api-uo-linetextcolor-動作"></a>
### 動作

- Search and Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのエントリのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。
- Getter は検索を実行せず、最新の行を選択します。 Null/空の値は有効なデータである可能性があります。検索結果を考慮してください。

<a name="entry-api-uo-linetextcolor-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-linetextcolor-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.LineTextColor();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-linetextcolor-1検索後にフィールドを読み取る---直接スクリプト"></a>
#### 1。検索後にフィールドを読み取る - 直接スクリプト

**引数と実行の流れ：**

- Notice — 検索されたテキストの例。 Getter は、検索が成功した後にのみパラメーターなしで呼び出されます。
- 選択したエントリのint - UO hue (0…65535);仕方がありません0。ゼロは色として許容されます。これは作者のRGB や ID ではありません。

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.LineTextColor();
    UO.Print("Hue: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linetextcolor-2特定の行のフィールドを読み取る---スクリプト関数"></a>
#### 2。特定の行のフィールドを読み取る - スクリプト関数

**引数と実行の流れ：**

- Journal(0) は新しいエントリを選択します。インデックスと値はPrintまで読み込まれます。
- インデックス チェックを使用すると、レコードが存在しないことと、有効な null または空のフィールドを区別できます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.LineTextColor();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linetextcolor-3次のルックアップの前にフィールドを保存---スクリプト-クラス"></a>
#### 3。次のルックアップの前にフィールドを保存 - スクリプト クラス

**引数と実行の流れ：**

- 最初の検索では成功が選択され、2 番目の検索では選択が置換またはリセットされます。保存されたファイルには、必須フィールドのコピーがすでに含まれています。
- 保存された var は、新たな検索、メッセージの消去または受信によって変更されません。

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
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.LineTextColor();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-linetextcolor-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-linetextcolor-uolinetextcolor--uolinetextcolor"></a>
#### `UO.LineTextColor()` — `UO.LineTextColor()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-6#helper-6d0780633fdeb8be).

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "linetextcolor":

                    return new InjectionValue(selectedJournalEntry?.Color ?? 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-linetextfont"></a>

[Українська](UO-Commands-22#entry-api-uo-linetextfont) · [Русский](RU-UO-Commands-22#entry-api-uo-linetextfont) · [English](EN-UO-Commands-17#entry-api-uo-linetextfont) · [Deutsch](DE-UO-Commands-18#entry-api-uo-linetextfont) · [Français](FR-UO-Commands-19#entry-api-uo-linetextfont) · [Italiano](IT-UO-Commands-18#entry-api-uo-linetextfont) · [Español](ES-UO-Commands-18#entry-api-uo-linetextfont) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-linetextfont) · [日本語](JA-UO-Commands-20#entry-api-uo-linetextfont) · [한국어](KO-UO-Commands-19#entry-api-uo-linetextfont)

<a name="entry-api-uo-linetextfont-uolinetextfont"></a>
## UO.LineTextFont

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-linetextfont-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.LineTextFont();
```

選択したログ エントリのフォントを返します。

<a name="entry-api-uo-linetextfont-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-linetextfont-戻り値"></a>
### 戻り値

int — 選択したレコードの UO フォント ID (クライアントでは 0…255);仕方がありません0。これは ID ゲームのフォントであり、IDE のフォント サイズではありません。

<a name="entry-api-uo-linetextfont-動作"></a>
### 動作

- Search and Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのエントリのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。
- Getter は検索を実行せず、最新の行を選択します。 Null/空の値は有効なデータである可能性があります。検索結果を考慮してください。

<a name="entry-api-uo-linetextfont-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-linetextfont-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.LineTextFont();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-linetextfont-1検索後にフィールドを読み取る---直接スクリプト"></a>
#### 1。検索後にフィールドを読み取る - 直接スクリプト

**引数と実行の流れ：**

- Notice — 検索されたテキストの例。 Getter は、検索が成功した後にのみパラメーターなしで呼び出されます。
- int — 選択したレコードの UO フォント ID (クライアントでは 0…255);仕方がありません0。これは ID ゲームのフォントであり、IDE のフォント サイズではありません。

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.LineTextFont();
    UO.Print("Font ID: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linetextfont-2特定の行のフィールドを読み取る---スクリプト関数"></a>
#### 2。特定の行のフィールドを読み取る - スクリプト関数

**引数と実行の流れ：**

- Journal(0) は新しいエントリを選択します。インデックスと値はPrintまで読み込まれます。
- インデックス チェックを使用すると、レコードが存在しないことと、有効な null または空のフィールドを区別できます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.LineTextFont();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linetextfont-3次のルックアップの前にフィールドを保存---スクリプト-クラス"></a>
#### 3。次のルックアップの前にフィールドを保存 - スクリプト クラス

**引数と実行の流れ：**

- 最初の検索では成功が選択され、2 番目の検索では選択が置換またはリセットされます。保存されたファイルには、必須フィールドのコピーがすでに含まれています。
- 保存された var は、新たな検索、メッセージの消去または受信によって変更されません。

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
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.LineTextFont();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-linetextfont-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-linetextfont-uolinetextfont--uolinetextfont"></a>
#### `UO.LineTextFont()` — `UO.LineTextFont()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-8#helper-8a3e7a99e0656c67).

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "linetextfont": return new InjectionValue(selectedJournalEntry?.Font ?? 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-linetime"></a>

[Українська](UO-Commands-22#entry-api-uo-linetime) · [Русский](RU-UO-Commands-22#entry-api-uo-linetime) · [English](EN-UO-Commands-17#entry-api-uo-linetime) · [Deutsch](DE-UO-Commands-18#entry-api-uo-linetime) · [Français](FR-UO-Commands-19#entry-api-uo-linetime) · [Italiano](IT-UO-Commands-18#entry-api-uo-linetime) · [Español](ES-UO-Commands-18#entry-api-uo-linetime) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-linetime) · [日本語](JA-UO-Commands-20#entry-api-uo-linetime) · [한국어](KO-UO-Commands-19#entry-api-uo-linetime)

<a name="entry-api-uo-linetime-uolinetime"></a>
## UO.LineTime

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-linetime-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.LineTime();
```

選択したログ エントリのカレンダー タイムスタンプを返します。

<a name="entry-api-uo-linetime-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-linetime-戻り値"></a>
### 戻り値

double — OLE 自動化 Date、30.12.1899 からの日数、小数部は時刻を指定します。選択肢はありません0。これは Now() ミリ秒や Unix タイムスタンプ全体ではありません。このような 2 つのマークの差に、ミリ秒単位で 86400000 が乗算されます。

<a name="entry-api-uo-linetime-動作"></a>
### 動作

- Search and Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのエントリのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。
- Getter は検索を実行せず、最新の行を選択します。 Null/空の値は有効なデータである可能性があります。検索結果を考慮してください。

<a name="entry-api-uo-linetime-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-linetime-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.LineTime();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-linetime-1検索後にフィールドを読み取る---直接スクリプト"></a>
#### 1。検索後にフィールドを読み取る - 直接スクリプト

**引数と実行の流れ：**

- Notice — 検索されたテキストの例。 Getter は、検索が成功した後にのみパラメーターなしで呼び出されます。
- double — OLE 自動化 Date、30.12.1899 からの日数、小数部は時刻を指定します。選択肢はありません0。これは Now() ミリ秒や Unix タイムスタンプ全体ではありません。このような 2 つのマークの差に、ミリ秒単位で 86400000 が乗算されます。

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.LineTime();
    UO.Print("OLE date: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linetime-2特定の行のフィールドを読み取る---スクリプト関数"></a>
#### 2。特定の行のフィールドを読み取る - スクリプト関数

**引数と実行の流れ：**

- Journal(0) は新しいエントリを選択します。インデックスと値はPrintまで読み込まれます。
- インデックス チェックを使用すると、レコードが存在しないことと、有効な null または空のフィールドを区別できます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.LineTime();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linetime-3次のルックアップの前にフィールドを保存---スクリプト-クラス"></a>
#### 3。次のルックアップの前にフィールドを保存 - スクリプト クラス

**引数と実行の流れ：**

- 最初の検索では成功が選択され、2 番目の検索では選択が置換またはリセットされます。保存されたファイルには、必須フィールドのコピーがすでに含まれています。
- 保存された var は、新たな検索、メッセージの消去または受信によって変更されません。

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
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.LineTime();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-linetime-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-linetime-uolinetime--uolinetime"></a>
#### `UO.LineTime()` — `UO.LineTime()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-0#helper-0255997a1657c575).

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "linetime": return new InjectionValue(selectedJournalEntry?.Timestamp ?? 0d);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-linetype"></a>

[Українська](UO-Commands-22#entry-api-uo-linetype) · [Русский](RU-UO-Commands-22#entry-api-uo-linetype) · [English](EN-UO-Commands-17#entry-api-uo-linetype) · [Deutsch](DE-UO-Commands-18#entry-api-uo-linetype) · [Français](FR-UO-Commands-19#entry-api-uo-linetype) · [Italiano](IT-UO-Commands-18#entry-api-uo-linetype) · [Español](ES-UO-Commands-18#entry-api-uo-linetype) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-linetype) · [日本語](JA-UO-Commands-20#entry-api-uo-linetype) · [한국어](KO-UO-Commands-19#entry-api-uo-linetype)

<a name="entry-api-uo-linetype-uolinetype"></a>
## UO.LineType

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-linetype-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.LineType();
```

選択したログ エントリのテキスト カテゴリを返します。

<a name="entry-api-uo-linetype-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-linetype-戻り値"></a>
### 戻り値

int - クライアントのカテゴリ TextType: 0 CLIENT、1 SYSTEM、2 OBJECT、3 GUILD_ALLY。仕方がありません0。これは表示カテゴリーであり、serial、graphic、MessageType ではありません。

<a name="entry-api-uo-linetype-動作"></a>
### 動作

- Search and Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのエントリのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。
- Getter は検索を実行せず、最新の行を選択します。 Null/空の値は有効なデータである可能性があります。検索結果を考慮してください。

<a name="entry-api-uo-linetype-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-linetype-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.LineType();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-linetype-1検索後にフィールドを読み取る---直接スクリプト"></a>
#### 1。検索後にフィールドを読み取る - 直接スクリプト

**引数と実行の流れ：**

- Notice — 検索されたテキストの例。 Getter は、検索が成功した後にのみパラメーターなしで呼び出されます。
- int - クライアントのカテゴリ TextType: 0 CLIENT、1 SYSTEM、2 OBJECT、3 GUILD_ALLY。仕方がありません0。これは表示カテゴリーであり、serial、graphic、MessageType ではありません。

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.LineType();
    UO.Print("Text category: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linetype-2特定の行のフィールドを読み取る---スクリプト関数"></a>
#### 2。特定の行のフィールドを読み取る - スクリプト関数

**引数と実行の流れ：**

- Journal(0) は新しいエントリを選択します。インデックスと値はPrintまで読み込まれます。
- インデックス チェックを使用すると、レコードが存在しないことと、有効な null または空のフィールドを区別できます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.LineType();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linetype-3次のルックアップの前にフィールドを保存---スクリプト-クラス"></a>
#### 3。次のルックアップの前にフィールドを保存 - スクリプト クラス

**引数と実行の流れ：**

- 最初の検索では成功が選択され、2 番目の検索では選択が置換またはリセットされます。保存されたファイルには、必須フィールドのコピーがすでに含まれています。
- 保存された var は、新たな検索、メッセージの消去または受信によって変更されません。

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
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.LineType();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-linetype-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-linetype-uolinetype--uolinetype"></a>
#### `UO.LineType()` — `UO.LineType()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-9#helper-96546328b6a7f779).

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "linetype": return new InjectionValue(selectedJournalEntry?.TextType ?? 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-loadhotkeys"></a>

[Українська](UO-Commands-22#entry-api-uo-loadhotkeys) · [Русский](RU-UO-Commands-22#entry-api-uo-loadhotkeys) · [English](EN-UO-Commands-17#entry-api-uo-loadhotkeys) · [Deutsch](DE-UO-Commands-18#entry-api-uo-loadhotkeys) · [Français](FR-UO-Commands-19#entry-api-uo-loadhotkeys) · [Italiano](IT-UO-Commands-18#entry-api-uo-loadhotkeys) · [Español](ES-UO-Commands-18#entry-api-uo-loadhotkeys) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-loadhotkeys) · [日本語](JA-UO-Commands-20#entry-api-uo-loadhotkeys) · [한국어](KO-UO-Commands-19#entry-api-uo-loadhotkeys)

<a name="entry-api-uo-loadhotkeys-uoloadhotkeys"></a>
## UO.LoadHotkeys

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-loadhotkeys-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.LoadHotkeys();
```

保存されたマクロとホットキーをロードします。

<a name="entry-api-uo-loadhotkeys-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-loadhotkeys-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="entry-api-uo-loadhotkeys-動作"></a>
### 動作

- LoadHotkeys は Invoke 経由で _world.Macros.Load を呼び出します。現在のマクロ テーブルはローカル プロファイル データに置き換えられます。
- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。

<a name="entry-api-uo-loadhotkeys-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-loadhotkeys-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.LoadHotkeys");
UO.LoadHotkeys();
```

<a name="entry-api-uo-loadhotkeys-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 保存されたマクロとホットキーをロードします。

```csharp
UO.LoadHotkeys();
```

<a name="entry-api-uo-loadhotkeys-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- LoadHotkeys は Invoke 経由で _world.Macros.Load を呼び出します。現在のマクロ テーブルはローカル プロファイル データに置き換えられます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ProfileName());
    UO.LoadHotkeys();
    return null;
}
```

<a name="entry-api-uo-loadhotkeys-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。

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
        UO.LoadHotkeys();
        UO.Print("Macros loaded");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-loadhotkeys-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-loadhotkeys-uoloadhotkeys--uoloadhotkeys"></a>
#### `UO.LoadHotkeys()` — `UO.LoadHotkeys()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-2#helper-28cf5f8d3d289284).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LoadHotkeys`](JA-Runtime-Helpers-F#helper-f64758d6b573bfc5): `bridge.LoadHotkeys()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "loadhotkeys": bridge.LoadHotkeys(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lowjournal"></a>

[Українська](UO-Commands-22#entry-api-uo-lowjournal) · [Русский](RU-UO-Commands-22#entry-api-uo-lowjournal) · [English](EN-UO-Commands-17#entry-api-uo-lowjournal) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lowjournal) · [Français](FR-UO-Commands-19#entry-api-uo-lowjournal) · [Italiano](IT-UO-Commands-18#entry-api-uo-lowjournal) · [Español](ES-UO-Commands-18#entry-api-uo-lowjournal) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lowjournal) · [日本語](JA-UO-Commands-20#entry-api-uo-lowjournal) · [한국어](KO-UO-Commands-19#entry-api-uo-lowjournal)

<a name="entry-api-uo-lowjournal-uolowjournal"></a>
## UO.LowJournal

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-lowjournal-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.LowJournal();
```

利用可能な最小のログ インデックスを返します。

<a name="entry-api-uo-lowjournal-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-lowjournal-戻り値"></a>
### 戻り値
int: マガジンが空の場合は -1。それ以外の場合、0 は利用可能な最新のレコードのインデックスです。 Journal/GetJournal は、新しいレコードから古いレコードまでゼロインデックスを使用します。肯定的な結果 InJournal は、別の単一カウントを使用します。

<a name="entry-api-uo-lowjournal-動作"></a>
### 動作

- 新しいメッセージとクリーニングによって境界が変わります。ここでの順序は、新しいレコードから古いレコードへJournal(0)です。

<a name="entry-api-uo-lowjournal-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-lowjournal-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.LowJournal();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-lowjournal-1エントリのチェック---直接スクリプト"></a>
#### 1。エントリのチェック - 直接スクリプト

**引数と実行の流れ：**

- 負の境界は空のバッファを意味します。
- バッファが空でない場合、Journal(0) は新しいエントリを読み取ります。

```csharp
if (Truth(UO.LowJournal() >= 0))
{
    var text = UO.Journal(0);
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lowjournal-2境界で行を読み取る---スクリプト関数"></a>
#### 2。境界で行を読み取る - スクリプト関数

**引数と実行の流れ：**

- インデックスは 1 を減算することなく、Journal に直接渡されます。
- インデックスは受信メッセージによって変化する可能性があります。バッファは呼び出し間でフリーズされません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var index = UO.LowJournal();
    if (Truth(index >= 0))
    {
        var text = UO.Journal(index);
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lowjournal-3現在のログ範囲の読み取り---スクリプト-クラス"></a>
#### 3。現在のログ範囲の読み取り - スクリプト クラス

**引数と実行の流れ：**

- LowJournal と HighJournal がインデックスの境界を形成します。行数ではありません。ログの内容は呼び出しの間に変更される場合があります。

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
        int first = UO.LowJournal();
        int last = UO.HighJournal();
        if (first > last)
            return null;
        for (int index = first; index <= last; index++)
            UO.Print($"{index}: {UO.Journal(index)}");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lowjournal-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-lowjournal-uolowjournal--uolowjournal"></a>
#### `UO.LowJournal()` — `UO.LowJournal()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-A#helper-a21f1e736cd3677b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalEntryCount`](JA-Runtime-Helpers-6#helper-6a5f444900d40366): `bridge.JournalEntryCount()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "lowjournal": return new InjectionValue(bridge.JournalEntryCount() == 0 ? -1 : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-luck"></a>

[Українська](UO-Commands-22#entry-api-uo-luck) · [Русский](RU-UO-Commands-22#entry-api-uo-luck) · [English](EN-UO-Commands-17#entry-api-uo-luck) · [Deutsch](DE-UO-Commands-18#entry-api-uo-luck) · [Français](FR-UO-Commands-19#entry-api-uo-luck) · [Italiano](IT-UO-Commands-18#entry-api-uo-luck) · [Español](ES-UO-Commands-18#entry-api-uo-luck) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-luck) · [日本語](JA-UO-Commands-20#entry-api-uo-luck) · [한국어](KO-UO-Commands-19#entry-api-uo-luck)

<a name="entry-api-uo-luck-uoluck"></a>
## UO.Luck

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-luck-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.Luck();
```

キャラクターのステータスカウンター、つまり幸運ポイントを読み取ります。

<a name="entry-api-uo-luck-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-luck-戻り値"></a>
### 戻り値

int — クライアントモデルの幸運ポイント、0..65535。 0 は、実際の値である場合もあれば、データがない場合もあれば、紛失または破壊されたプレーヤーである場合もあります。これは数量であり、bool、ID、type ではありません。1 は 1 単位を意味し、成功ではありません。このコマンドはオブジェクトを反復処理せず、配列を返しません。

<a name="entry-api-uo-luck-動作"></a>
### 動作

- このコマンドには引数はかかりません。上記の正確な署名を使用してください。
- 現在の Player が存在し、破棄されていない場合、ゲーム スレッドの読み取りには Player.Luck がかかります。それ以外の場合は、0。装備はソートされず、ボーナスは再計算されず、ステータスは要求されず、更新を待つこともありません。現在のゴーストは破壊されたプレイヤーと同等ではありません。
- Luck は、ステータス type >= 4 から UInt16 として保存されているサーバーの幸運ポイントを読み取ります。これは割合、乱数、または戦利品の品質を保証するものではありません。読み取り時にクライアントはドロップ率を計算せず、装備ボーナスを追加しません。
- CharacterStatus は更新前に必要な本体をチェックします。 Weight は独自の拡張ステータス、スロット - type 3、Luck - type 4、サーバー WeightMax - type 5 で利用可能です。オプションのカウンターのないコンパクト/古いパッケージは、以前のキャッシュを残します。新しいプレーヤーは最初から始まります。この呼び出しは、新しいステータスの受信を証明するものではありません。
- これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。 C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。
- 呼び出しごとに、ローカル データが新たに読み取られます。変数にはスナップショットが保存されます。個々の読み取りは異なるサーバー更新を受信する場合があります。ゼロ以外の結果は接続をテストしません。ゼロには値を指定することも、データを指定しないこともできます。

<a name="entry-api-uo-luck-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-luck-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.Luck();
UO.Print("Luck: " + Convert.ToString(result));
```

<a name="entry-api-uo-luck-1-display-saved-counter---direct-script"></a>
#### 1。 Display saved counter - direct script

**引数と実行の流れ：**

- value には、それ自体の文字に対する引数なしの呼び出しが 1 つ格納されます。 Convert.ToString は、意味を変えずにログの番号をフォーマットします。

```csharp
var value = UO.Luck();
UO.Print("Luck: " + Convert.ToString(value));
```

<a name="entry-api-uo-luck-2変化の観察---スクリプト関数"></a>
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

<a name="entry-api-uo-luck-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- LuckAtLeast(最小) は数値要件を受け取ります。 1000 は一例であり、制限や割合ではありません。プレイヤーの不在を拒否し、運を一度読み取り、最小値以上の値で bool: true または false を返します。運自体はboolではありません。キャッシュされたポイントは比較され、戦利品のドロップは予測されません。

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-luck-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-luck-uoluck--uoluck"></a>
#### `UO.Luck()` — `UO.Luck()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-C#helper-cfa7193494159889).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Luck`](JA-Runtime-Helpers-E#helper-e85e223d751ec801): `bridge.Luck`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "luck": return new InjectionValue(bridge.Luck);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-mfgi"></a>

[Українська](UO-Commands-22#entry-api-uo-mfgi) · [Русский](RU-UO-Commands-22#entry-api-uo-mfgi) · [English](EN-UO-Commands-17#entry-api-uo-mfgi) · [Deutsch](DE-UO-Commands-18#entry-api-uo-mfgi) · [Français](FR-UO-Commands-19#entry-api-uo-mfgi) · [Italiano](IT-UO-Commands-18#entry-api-uo-mfgi) · [Español](ES-UO-Commands-18#entry-api-uo-mfgi) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-mfgi) · [日本語](JA-UO-Commands-20#entry-api-uo-mfgi) · [한국어](KO-UO-Commands-19#entry-api-uo-mfgi)

<a name="entry-api-uo-mfgi-uomfgi"></a>
## UO.MFGI

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-mfgi-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.MFGI();
```

現在の検索結果のリストを印刷します。

<a name="entry-api-uo-mfgi-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-mfgi-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="entry-api-uo-mfgi-動作"></a>
### 動作

- ExecuteLegacyManualAlias は GetFoundItems を読み取り、各 serial を 0xXXXXXXXX としてフォーマットし、行を「|」で連結します。デリミタ。新しい検索は実行されません。空のリストは空の文字列を返します。
- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。

<a name="entry-api-uo-mfgi-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-mfgi-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.MFGI");
UO.MFGI();
```

<a name="entry-api-uo-mfgi-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 現在の検索結果のリストを印刷します。

```csharp
UO.MFGI();
```

<a name="entry-api-uo-mfgi-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- ExecuteLegacyManualAlias は GetFoundItems を読み取り、各 serial を 0xXXXXXXXX としてフォーマットし、行を「|」で連結します。デリミタ。新しい検索は実行されません。空のリストは空の文字列を返します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.FindType("0x0E21");
    UO.MFGI();
    return null;
}
```

<a name="entry-api-uo-mfgi-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。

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
        UO.MFGI();
        UO.Print(UO.GetArrayLength(UO.GetFoundItems()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-mfgi-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-mfgi-uomfgi--uomfgi"></a>
#### `UO.MFGI()` — `UO.MFGI()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-5#helper-545117d72a8959d0).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](JA-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(string.Join(" | ", bridge.GetFoundItems().Select(id => $"0x{id:X8}")))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFoundItems`](JA-Runtime-Helpers-5#helper-5b5b73bb7c444dbf): `bridge.GetFoundItems()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "mfgi":

                    SystemMessage(string.Join(" | ", bridge.GetFoundItems().Select(id => $"0x{id:X8}")));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-makefakeitem"></a>

[Українська](UO-Commands-22#entry-api-uo-makefakeitem) · [Русский](RU-UO-Commands-22#entry-api-uo-makefakeitem) · [English](EN-UO-Commands-17#entry-api-uo-makefakeitem) · [Deutsch](DE-UO-Commands-18#entry-api-uo-makefakeitem) · [Français](FR-UO-Commands-19#entry-api-uo-makefakeitem) · [Italiano](IT-UO-Commands-18#entry-api-uo-makefakeitem) · [Español](ES-UO-Commands-18#entry-api-uo-makefakeitem) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-makefakeitem) · [日本語](JA-UO-Commands-20#entry-api-uo-makefakeitem) · [한국어](KO-UO-Commands-19#entry-api-uo-makefakeitem)

<a name="entry-api-uo-makefakeitem-uomakefakeitem"></a>
## UO.MakeFakeItem

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-makefakeitem-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.MakeFakeItem(object? @type);
void UO.MakeFakeItem(object? @type, object? serial);
void UO.MakeFakeItem(object? @type, object? serial, object? count);
void UO.MakeFakeItem(object? @type, object? serial, object? count, object? color);
void UO.MakeFakeItem(object? @type, object? serial, object? count, object? color, object? x);
void UO.MakeFakeItem(object? @type, object? serial, object? count, object? color, object? x, object? y);
```

ローカル クライアント アイテムのみを作成または変更します。

<a name="entry-api-uo-makefakeitem-引数"></a>
### 引数

- `type` - 必須 graphic 1..65535; unnamed type から ResolveType: このレガシー ブランチは Arg/int を使用します。
- `serial` - オプションのserial アイテム。 0 (デフォルト) は、0x7FFEFFFF の周りのローカル範囲から空き ID を割り当てます。明示的な項目 serial は、すでにロードされている項目と一致し、そのローカル モデルを変更できます。
- `count` - オプションの数量、デフォルトは 1。非陽性は 1 になります。最大65535。
- `color` - オプションの hue、デフォルトの 0; 0..65535 に限定されます。
- `x` - オプションの世界座標。デフォルトは self です。否定的なものは self を使用し、それから自分自身を 0..65535 に制限します。 Z は常に現在の Player.Z です。
- `y` - オプションの世界座標。デフォルトは self です。否定的なものは self を使用し、それから自分自身を 0..65535 に制限します。 Z は常に現在の Player.Z です。

<a name="entry-api-uo-makefakeitem-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="entry-api-uo-makefakeitem-動作"></a>
### 動作

- CreateFakeItem にはプレーヤーと有効な graphic/アイテム serial が必要です。 GetOrCreateItem はローカル モデルを返します。コンテナ内にある場合は、接続を削除します。 ground コンテナ 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false および IsMulti=false。
- Legacy コマンドは、返された serial を破棄します。 0 にエラーメッセージが表示される場合。サーバーはアイテムを作成しません。アクションは実際のアイテム、戦利品、譲渡の権利を提供しません。たとえば、serial=0 のままにします。

<a name="entry-api-uo-makefakeitem-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-makefakeitem-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.MakeFakeItem");
UO.MakeFakeItem(0x0E21);
```

<a name="entry-api-uo-makefakeitem-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- ローカル クライアント アイテムのみを作成または変更します。

```csharp
UO.MakeFakeItem(0x0E21);
```

<a name="entry-api-uo-makefakeitem-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- CreateFakeItem にはプレーヤーと有効な graphic/アイテム serial が必要です。 GetOrCreateItem はローカル モデルを返します。コンテナ内にある場合は、接続を削除します。 ground コンテナ 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false および IsMulti=false。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.MakeFakeItem(0x0E21, 0, 5, 0);
    return null;
}
```

<a name="entry-api-uo-makefakeitem-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- Legacy コマンドは、返された serial を破棄します。 0 にエラーメッセージが表示される場合。サーバーはアイテムを作成しません。アクションは実際のアイテム、戦利品、譲渡の権利を提供しません。たとえば、serial=0 のままにします。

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
        UO.MakeFakeItem(0x0E21, 0, 1, 0, UO.GetX(), UO.GetY());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-makefakeitem-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-makefakeitem-uomakefakeitemtype--uomakefakeitemany"></a>
#### `UO.MakeFakeItem(type)` — `UO.MakeFakeItem(Any)`

**引数:** `type` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-0#helper-06f9a7d81282d353).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](JA-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](JA-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](JA-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](JA-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](JA-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<a name="entry-api-uo-makefakeitem-uomakefakeitemtype-serial--uomakefakeitemanyany"></a>
#### `UO.MakeFakeItem(type, serial)` — `UO.MakeFakeItem(Any,Any)`

**引数:** `type` (Any), `serial` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-0#helper-06f9a7d81282d353).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](JA-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](JA-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](JA-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](JA-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](JA-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<a name="entry-api-uo-makefakeitem-uomakefakeitemtype-serial-count--uomakefakeitemanyanyany"></a>
#### `UO.MakeFakeItem(type, serial, count)` — `UO.MakeFakeItem(Any,Any,Any)`

**引数:** `type` (Any), `serial` (Any), `count` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-0#helper-06f9a7d81282d353).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](JA-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](JA-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](JA-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](JA-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](JA-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<a name="entry-api-uo-makefakeitem-uomakefakeitemtype-serial-count-color--uomakefakeitemanyanyanyany"></a>
#### `UO.MakeFakeItem(type, serial, count, color)` — `UO.MakeFakeItem(Any,Any,Any,Any)`

**引数:** `type` (Any), `serial` (Any), `count` (Any), `color` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-0#helper-06f9a7d81282d353).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](JA-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](JA-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](JA-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](JA-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](JA-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<a name="entry-api-uo-makefakeitem-uomakefakeitemtype-serial-count-color-x--uomakefakeitemanyanyanyanyany"></a>
#### `UO.MakeFakeItem(type, serial, count, color, x)` — `UO.MakeFakeItem(Any,Any,Any,Any,Any)`

**引数:** `type` (Any), `serial` (Any), `count` (Any), `color` (Any), `x` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-0#helper-06f9a7d81282d353).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](JA-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](JA-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](JA-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](JA-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](JA-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<a name="entry-api-uo-makefakeitem-uomakefakeitemtype-serial-count-color-x-y--uomakefakeitemanyanyanyanyanyany"></a>
#### `UO.MakeFakeItem(type, serial, count, color, x, y)` — `UO.MakeFakeItem(Any,Any,Any,Any,Any,Any)`

**引数:** `type` (Any), `serial` (Any), `count` (Any), `color` (Any), `x` (Any), `y` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-0#helper-06f9a7d81282d353).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](JA-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](JA-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](JA-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](JA-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](JA-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-mana"></a>

[Українська](UO-Commands-22#entry-api-uo-mana) · [Русский](RU-UO-Commands-22#entry-api-uo-mana) · [English](EN-UO-Commands-17#entry-api-uo-mana) · [Deutsch](DE-UO-Commands-18#entry-api-uo-mana) · [Français](FR-UO-Commands-19#entry-api-uo-mana) · [Italiano](IT-UO-Commands-18#entry-api-uo-mana) · [Español](ES-UO-Commands-18#entry-api-uo-mana) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-mana) · [日本語](JA-UO-Commands-20#entry-api-uo-mana) · [한국어](KO-UO-Commands-19#entry-api-uo-mana)

<a name="entry-api-uo-mana-uomana"></a>
## UO.Mana

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-mana-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.Mana();
```

ローカルモデルから現在のマナを読み取ります。

<a name="entry-api-uo-mana-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-mana-戻り値"></a>
### 戻り値

int は、パーセンテージや bool ではなく、Mana フィールドの値です。 0 は、実際の値または欠損データを示す可能性があります。ゼロ最大値を除数として使用することはできません。他人のmobile の場合、意味がわからない可能性があります。 HP/HitsMax には、正確なポイントではなく、相対的なサーバー スケールが含まれる場合があります。 HP=0 は死亡を証明するものではありません。これには Dead/IsDead があります。

<a name="entry-api-uo-mana-動作"></a>
### 動作

- このコマンドはステータスをオープンせず、サーバーの更新も要求しません。クライアントは、すでにロードされているデータのみを読み取ります。特性を変更せず、パケットを送信しません。
- 結果は別の読み物になります。 Exists と次の挑戦の間に世界は変わるかもしれません。複数のクエリはアトミック スナップショットを形成しません。
- オブジェクトを読み取るとき、World.Get は欠落しているものまたは IsDestroyed を拒否し、結果は 0 になります。 HP/HitsMax は、これらのフィールドを持つ項目を含めてエンティティから読み取られます。 Mana/Stamina - モバイル専用。引数なしでselfをお読みください。パラメーターのない同じ名前のバリアントには、必ずしも ID を持つバリアントがあるとは限りません: シグネチャを参照してください。
- 引数なしで読み取ると、プレーヤーが見つからないか破壊された場合にも 0 が返されます。これは、World.Get 経由のフォームだけでなく、直接の Mana/Stamina とその最大値にも適用されます。死んだキャラクターが存在しても値を保持できます。

<a name="entry-api-uo-mana-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-mana-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.Mana();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-mana-1キャラクターの値を出力します---直接スクリプト"></a>
#### 1。キャラクターの値を出力します - 直接スクリプト

**引数と実行の流れ：**

- 引数なしの呼び出しは self となります。 value には 1 つの数値が格納されます。Convert.ToString はメッセージのみに変換されます。

```csharp
var value = UO.Mana();
UO.Print("Mana: " + Convert.ToString(value));
```

<a name="entry-api-uo-mana-2チェックまたは計算に値を適用---スクリプト関数"></a>
#### 2。チェックまたは計算に値を適用 - スクリプト関数

**引数と実行の流れ：**

- このフィールドに適用されたしきい値または計算が表示されます。条件内の数値は設定例であり、サーバーの制限ではありません。最大値で割る前に、その正性がチェックされます。

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-mana-3完全なヘルパー関数-readvalue---スクリプト-クラス"></a>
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-mana-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-mana-uomana--uomana"></a>
#### `UO.Mana()` — `UO.Mana()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-D#helper-d046fb270cdbc90f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mana`](JA-Runtime-Helpers-3#helper-3233fd8bd13bf59f): `bridge.Mana`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "mana": return new InjectionValue(bridge.Mana);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-massmove"></a>

[Українська](UO-Commands-22#entry-api-uo-massmove) · [Русский](RU-UO-Commands-22#entry-api-uo-massmove) · [English](EN-UO-Commands-17#entry-api-uo-massmove) · [Deutsch](DE-UO-Commands-19#entry-api-uo-massmove) · [Français](FR-UO-Commands-19#entry-api-uo-massmove) · [Italiano](IT-UO-Commands-18#entry-api-uo-massmove) · [Español](ES-UO-Commands-18#entry-api-uo-massmove) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-massmove) · [日本語](JA-UO-Commands-20#entry-api-uo-massmove) · [한국어](KO-UO-Commands-19#entry-api-uo-massmove)

<a name="entry-api-uo-massmove-uomassmove"></a>
## UO.MassMove

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-massmove-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.MassMove();
void UO.MassMove(object? delay);
void UO.MassMove(object? delay, object? quantity);
void UO.MassMove(object? delay, object? quantity, object? @type);
void UO.MassMove(object? delay, object? quantity, object? @type, object? destination);
void UO.MassMove(object? delay, object? quantity, object? @type, object? destination, object? x, object? y, object? z);
```

選択したタイプのアイテムの 1 回限りの一括転送を有効にします。 MassMove をアクティブ化した後、マウスで適切な項目を 1 つドラッグします。そこからソース コンテナが決定されます。同じソースからのこのタイプの他の項目が自動的に続きます。 3 番目のパラメータは、アイテムの ID ではなく、TYPE/Graphic です。すべてのフォームには、最初の手動転送の待機が含まれます。明示的な宛先は、送信先を指定します。

<a name="entry-api-uo-massmove-引数"></a>
### 引数

- `delay` — 最初のパラメータは、転送リクエスト間の遅延 (ミリ秒単位) で、0 から 2147483647 までの整数です。 350 は 0,35 秒を意味します。 0 では、ゲーム フレームごとに次のキャリーが 1 つだけ送信されます。 GrabDelay には遅延は追加されません。負の値を指定するとモードが無効になり、キューがクリアされます。スイッチをオフにする場合は、明確な UO.MassMove() 表記が推奨されます。
- `quantity` - 2 番目のパラメーターは、最初の手動転送を含む、個々の項目 (アイテム) の合計制限です。中の数量に関係なく、1 スタック/スタックで 1 つのアイテムとみなされます。 50 は、最大 50 スタック全体、または 50 単一アイテムを意味します。スタックはこの制限では分割されません。 0 またはパラメータなし - すべての適切な項目。負の値は許可されません。
- `type` - 3 番目のパラメーターは、アイテム タイプ コード (グラフィック/タイプ)、整数 0..65535、たとえば 0x0EED またはゴールドの場合は文字列 "0x0EED" です。これはserial/ID ではなく、AddObject という名前でもありません。 0の有無は最初の手動転送でタイプを決定します。明示的なタイプの場合、別のタイプをドラッグしてもキューはアクティブになりません。このモードは適切なアイテムを待ち続けます。
- `destination` — 4 番目のパラメーターは目的です。チェストのシリアル (番号/16 進文字列) または保存された名前 AddObject によってコンテナが選択されます。 X/Y はその窓の内側の場所です。 backpack、self、my は、現在のキャラクターのバックパックを選択し、バックパック内の座標も選択します。 ground または 0 は土地を選択します: X/Y/Z - 地図上の絶対位置。3 つのパラメーターすべてが必要です。 lastcontainer — 最後に開いたコンテナ。 lastobject、lasttarget、lastcorpse、finditem、laststatus は、使用可能なコンテナーを指している場合に有効です。 receiving と catchbag は、インストールされている SetCatchBag コンテナを選択し、インストールされていない場合はバックパックを選択します。ここでのself/myはバックパックを意味しますが、GetX(self)はキャラクターの位置を読み取ります。名前は大文字と小文字を区別せずに比較されます。名前が不明であるか、まだ設定されていない場合は、アイテムを地面に落とすのではなく、エラーが発生します。目的地を指定しないと、最初の手動リセットから場所が記憶されます。サンプルをコンテナ内または地面に置くことができます。地球にとっては、最初のリセットの世界X/Y/Zが記憶されます。
- `x` — 5 番目のパラメーター。コンテナの場合は、コンテナ内の座標。 -1 または 65535 は自動配置を意味します。土地の場合は、0 から 65535 までの絶対地図座標。 X/Y/Z のないフォームの場合、明示的なコンテナーで -1 が使用されます。
- `y` — 6 番目のパラメーター。コンテナの場合 - コンテナ内の座標、自動配置の場合は -1/65535。地面の場合 - 絶対マップ座標 0..65535。明示的なコンテナ内に座標のないフォームの場合は、-1 を使用します。
- `z` — 7 番目のパラメータは出力先の高さ、整数 -128..127 です。コンテナには通常、0 が含まれています。地上では実際の高さを示します。短い形式では、高さと X/Y は手動転送から取得されます。

<a name="entry-api-uo-massmove-戻り値"></a>
### 戻り値

void: 値がありません。 MassMove を有効にすると、手動転送待機が有効になります。合計行には、最初のものも含め、リクエストが送信された個々のアイテムの数が報告されます。スタックは 1 つのアイテムとみなされます。結果は、サーバーによる各リクエストの受け入れを確認するものではありません。

<a name="entry-api-uo-massmove-動作"></a>
### 動作

- 0、1、2、3、4、7 引数を持つフォームが登録されます。 X/Y/Zは同時に指定する必要があります。 5、6、または 8 引数を含むフォームはサポートされていません。順序: 遅延、数量、type、目的地、x、y、z。
- BEFORE マウス キャプチャ モードをアクティブにします。最初の手動転送は 1 つのアイテムとみなされます。1000 からのスタックは完全に転送され、制限 50 から 1 つのスペースのみを消費します。有効なモードでは、分割ダイアログなしでフルスタックが使用されます。スタックの一部が取り込まれる前に取得された場合、転送は拒否されます。その部分を元に戻して、再度開始します。
- 1 回のアクティベーションは 1 回の手動転送を指します。サンプルを選択すると、選択モードがオフになります。残りのキューは自動的に処理されます。別のスクリプトからの MoveItem への通常の呼び出しは、手動サンプル選択としてカウントされません。
- グラフィックタイプを比較します。このコマンドでは色はフィルタリングされません。ソースコンテナの直接の内容のみが処理されます。同封されている袋は開きません。キューの作成後に表示される新しい項目はキューに追加されません。サンプルが地面に置かれている場合、キャプチャ半径内の同じタイプのロードされたオブジェクトが考慮されます。
- 数量はリクエストの上限です。このコマンドは、サーバーによって拒否された転送を自動的に再試行しません。サーバーに障害が発生した場合、目的地が利用できない場合、キャラクターが死亡した場合、または次のアイテムを取得できない場合、操作は終了します。カーソルがビジー状態の場合、キューは空になるまで最大 5 秒待機します。
- UO.MassMove() はモードをオフにし、残りのキューをキャンセルします。 UO.TerminateAll()とキャラクターから離れるとキャンセルされます。すでに送信されたリクエストは、キャンセルによってロールバックされません。キューは、コマンドが返された後にクライアントによって実行されます。スクリプトの次の行は、サーバーがすでに転送を完了していることを意味するものではありません。
- さまざまな種類のコンテンツを完全に移行するには、EmptyContainer を使用します。特定のアイテムを 1 つ運ぶ - MoveItem。 8 つの引数ソース、type、カラー、デスティネーション、x、y、z、遅延は、MassMove ではなく、MoveItems を参照します。
- モードがまだ最初のマウスドラッグを待機している間に、同じコマンドを繰り返し正しく呼び出すと、待機がオフになります: Deactivate MassMove/MassPriceMove がゲームウィンドウに直接表示されます。次の呼び出しでは、モードが再びオンになります。最初の転送後、引数なしの形式を使用して残りのキューを停止します。すでに送信されたリクエストはロールバックされません。

<a name="entry-api-uo-massmove-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-massmove-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.MassMove");
UO.MassMove(350, 0);
```

<a name="entry-api-uo-massmove-1数を制限せずにマウス転送を有効にする---直接スクリプト"></a>
#### 1。数を制限せずにマウス転送を有効にする - 直接スクリプト

**引数と実行の流れ：**

- 遅延=350: 次のリクエストは少なくとも 350 ミリ秒間隔で行われます。数量=0: ユーザーの上限はありません。
- type、宛先、X/Y/Zは送信されません。 MassMove をアクティブ化した後、サンプルをバッグからチェストにドラッグします。タイプとソースはそこから取得され、宛先はドロップ場所から取得されます。
- サンプルが金の場合、同じ元のコンテナにロードされた金スタックが移動されます。他の種類のアイテムは残ります。 Print では、後続の手動アクションのみを説明します。

```csharp
UO.MassMove(350, 0);
UO.Print("Drag one sample item to the destination container");
```

<a name="entry-api-uo-massmove-2-50-スタック全体を-100-から転送---スクリプト関数"></a>
#### 2。 50 スタック全体を 100 から転送 - スクリプト関数

**引数と実行の流れ：**

- 遅延は 350 ミリ秒を設定します。合計は 2 番目の数量パラメーターに渡され、操作全体 50 を個々の項目に制限します。
- ソースに同じタイプの 100 スタックが含まれている場合、50 スタック全体 (最初の手動スタックともう 1 つ 49) が転送されます。各スタックには異なる量が含まれる場合があります。カウンターには影響しません。単品の場合は50単品が転送されます。
- 他のオプションはありません。最初のキャプチャと割り当ては、呼び出し後にマウスで選択されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var delay = 350;
    var total = 50;
    UO.MassMove(delay, total);
    return null;
}
```

<a name="entry-api-uo-massmove-3ゴールドの種類を選択しチェストを事前に設定する--シナリオクラス"></a>
#### 3。ゴールドの種類を選択し、チェストを事前に設定する – シナリオクラス

**引数と実行の流れ：**

- goldType - TYPE ゴールド、ID は別個のスタックです。 AddObjectはチェストのserialをチェストに保存します。 0x40005678 を ID に置き換えてください。
- 遅延=350ミリ秒、数量=50個別アイテム、type=0x0EED、目的地=チェスト。制限には最初の山が含まれ、49 までです。全部。
- x=-1 および y=-1 は胸部への自動配置を設定します (z=0)。これらはすべて 7 つのパラメータです。
- ゴールドを手動でドラッグするとキューが開始されます。彼のオリジナルバッグがソースとなります。マウスのリセット位置が明示的なチェストに置き換えられます。別のタイプの項目はキューを開始しません。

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
        var goldType = "0x0EED";
        UO.AddObject("chest", "0x40005678");
        UO.MassMove(350, 50, goldType, "chest", -1, -1, 0);
        UO.Print("Now drag one gold stack from the source bag");
        return null;
    }
}
```

<a name="entry-api-uo-massmove-4マウスでサンプルを選択しますが事前に地面を設定します---直接スクリプト"></a>
#### 4。マウスでサンプルを選択しますが、事前に地面を設定します - 直接スクリプト

**引数と実行の流れ：**

- 遅延=350 ミリ秒、数量=0 — すべての適切なアイテム。 type=0 は、将来の手動転送からタイプを取得します。
- destination=0 は土地を意味するため、完全なトリプル x、y、z が与えられます。ここでの GetX/GetY/GetZ は、キャラクターの現在位置を返します。
- 呼び出し後、マウスでサンプルを拾い上げてドロップします。このコマンドは、マウスがコンテナー上にあった場合でも、コンテナーとその他の一致するアイテムを指定された座標に送信します。サーバーは土地の空き状況を確認します。

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
UO.MassMove(350, 0, 0, 0, x, y, z);
```

<a name="entry-api-uo-massmove-5既知のタイプの最大-10-個のアイテムをバックパックに移動---スクリプト機能"></a>
#### 5。既知のタイプの最大 10 個のアイテムをバックパックに移動 - スクリプト機能

**引数と実行の流れ：**

- 遅延=500 — 0.5秒;数量=10 - 操作全体で 10 個の個別アイテム/スタック。
- type=0x0F7A — アイテムのグラフィックタイプ。あなたのタイプを教えてください。ここでは、0x40001234 形式のシリアル番号は使用できません。
- destination=backpack — キャラクターのバックパック。座標は送信されないので、内部ではx=-1、y=-1、z=0が使用されます。
- ソースは、最初に適切なアイテムを手動で転送することによって選択されます。ソースがすでにバックパックである場合は、持ち運びに便利な別のソース バッグを選択してください。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.MassMove(500, 10, "0x0F7A", "backpack");
    UO.Print("Drag one matching item from the source chest");
    return null;
}
```

<a name="entry-api-uo-massmove-6すでに横になっているアイテムに基づいてチェスト内の場所を選択する---シナリオ-クラス"></a>
#### 6。すでに横になっているアイテムに基づいてチェスト内の場所を選択する - シナリオ クラス

**引数と実行の流れ：**

- まず、アイテムをチェスト内の目的の場所に手動で配置します。最初の AddObject はチェスト自体を選択し、それをチェスト ID に保存します。 2 つ目は、その中の項目を選択し、ID をposition_sample に保存します。
- コンテナ内のアイテムの GetX/GetY は、そのコンテナ内のアイテムの座標を返します。これらは、胸部ウィンドウが画面上のどこに配置されているかには依存しません。
- 遅延=350ミリ秒、数量=50整数アイテム、type=0はソースからの将来の手動転送によって決定され、宛先=チェスト。
- x と y は胸部内の選択された位置、最後の z=0 を定義します。 Position_sample オブジェクトは座標を読み取るためにのみ機能します。移行されるソースとタイプは、その後の手動移行によって決定されます。
- バックパックの場合は、チェストをbackpackまたはselfに交換してください。土地の場合は、ground を使用し、キャラクターの現在位置の引数なしで、UO.GetX()、UO.GetY()、UO.GetZ() などのマップ座標を使用します。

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
        UO.Print("Select the destination chest");
        UO.AddObject("chest");
        UO.Print("Select an item already at the desired position inside that chest");
        UO.AddObject("position_sample");
        var x = UO.GetX("position_sample");
        var y = UO.GetY("position_sample");
        UO.MassMove(350, 50, 0, "chest", x, y, 0);
        UO.Print("Drag one source item to start the transfer");
        return null;
    }
}
```

<a name="entry-api-uo-massmove-7胸から地面までマウスで場所を選択---ダイレクトスクリプト"></a>
#### 7。胸から地面まで：マウスで場所を選択 - ダイレクトスクリプト

**引数と実行の流れ：**

- 遅延=350 — 後続のリクエスト間の間隔は少なくとも 350 ミリ秒です。数量=50 - 最大 50 の個々のアイテム/スタック全体 (サンプルを含む)。これらは同じスタックの 50 ユニットではありません。
- MassMoveをアクティブ化した後、開いたチェストからアイテムを拾い、マウスで地面に置きます。そのタイプと元のチェストはパターンによって決まります。ワールド X/Y/Z の目的地は、このリセットの場所に記憶されます。
- このチェストからロードされた同じ種類の残りのアイテムは、地上の同じポイントに送られます。ネストバッグやその他のタイプの内容には影響しません。一致するすべての項目について、50 を 0 に置き換えます。
- MassMove には戻り値がありません。モードが有効になった後、手順は終了し、キューはクライアントで動作し続けます。最後のメッセージでは、サーバーの確認ではなく、送信されたリクエストがカウントされます。残りのキューをキャンセルするには、UO.MassMove() に電話してください。

```csharp
UO.MassMove(350, 50);
UO.Print("Drag one item from the chest onto the ground");
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-massmove-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-massmove-uomassmove--uomassmove"></a>
#### `UO.MassMove()` — `UO.MassMove()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](JA-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](JA-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<a name="entry-api-uo-massmove-uomassmovedelay--uomassmoveany"></a>
#### `UO.MassMove(delay)` — `UO.MassMove(Any)`

**引数:** `delay` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](JA-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](JA-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<a name="entry-api-uo-massmove-uomassmovedelay-quantity--uomassmoveanyany"></a>
#### `UO.MassMove(delay, quantity)` — `UO.MassMove(Any,Any)`

**引数:** `delay` (Any), `quantity` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](JA-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](JA-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<a name="entry-api-uo-massmove-uomassmovedelay-quantity-type--uomassmoveanyanyany"></a>
#### `UO.MassMove(delay, quantity, type)` — `UO.MassMove(Any,Any,Any)`

**引数:** `delay` (Any), `quantity` (Any), `type` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](JA-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](JA-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<a name="entry-api-uo-massmove-uomassmovedelay-quantity-type-destination--uomassmoveanyanyanyany"></a>
#### `UO.MassMove(delay, quantity, type, destination)` — `UO.MassMove(Any,Any,Any,Any)`

**引数:** `delay` (Any), `quantity` (Any), `type` (Any), `destination` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](JA-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](JA-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<a name="entry-api-uo-massmove-uomassmovedelay-quantity-type-destination-x-y-z--uomassmoveanyanyanyanyanyanyany"></a>
#### `UO.MassMove(delay, quantity, type, destination, x, y, z)` — `UO.MassMove(Any,Any,Any,Any,Any,Any,Any)`

**引数:** `delay` (Any), `quantity` (Any), `type` (Any), `destination` (Any), `x` (Any), `y` (Any), `z` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](JA-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](JA-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-masspricemove"></a>

[Українська](UO-Commands-22#entry-api-uo-masspricemove) · [Русский](RU-UO-Commands-23#entry-api-uo-masspricemove) · [English](EN-UO-Commands-17#entry-api-uo-masspricemove) · [Deutsch](DE-UO-Commands-19#entry-api-uo-masspricemove) · [Français](FR-UO-Commands-19#entry-api-uo-masspricemove) · [Italiano](IT-UO-Commands-18#entry-api-uo-masspricemove) · [Español](ES-UO-Commands-19#entry-api-uo-masspricemove) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-masspricemove) · [日本語](JA-UO-Commands-20#entry-api-uo-masspricemove) · [한국어](KO-UO-Commands-19#entry-api-uo-masspricemove)

<a name="entry-api-uo-masspricemove-uomasspricemove"></a>
## UO.MassPriceMove

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-masspricemove-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.MassPriceMove();
void UO.MassPriceMove(object? delay, object? quantity, object? @type, object? price);
void UO.MassPriceMove(object? delay, object? quantity, object? @type, object? price, object? destination);
void UO.MassPriceMove(object? delay, object? quantity, object? @type, object? price, object? destination, object? x, object? y, object? z);
```

ベンダーの在庫で自動価格設定を使用して、1 つの TYPE のアイテムを一括転送できます。ソースは最初の手動転送によって決定されます。各スタックは完全に転送され、1 つのアイテムとみなされます。価格要求の後、クライアントは応答し、それから初めてキューを続行します。

<a name="entry-api-uo-masspricemove-引数"></a>
### 引数

- `delay` — 最初のパラメータは、転送リクエスト間の遅延 (ミリ秒単位) で、0 から 2147483647 までの整数です。 350 は 0,35 秒を意味します。 0 では、ゲーム フレームごとに次のキャリーが 1 つだけ送信されます。 GrabDelay には遅延は追加されません。負の値を指定するとモードが無効になり、キューがクリアされます。スイッチをオフにする場合は、明確な UO.MassPriceMove() 表記が推奨されます。
- `quantity` - 2 番目のパラメーターは、最初の手動転送を含む、個々の項目 (アイテム) の合計制限です。中の数量に関係なく、1 スタック/スタックで 1 つのアイテムとみなされます。 50 は、最大 50 スタック全体、または 50 単一アイテムを意味します。スタックはこの制限では分割されません。 0 - すべての適切なアイテム。負の値は許可されません。
- `type` - 3 番目のパラメーターは、アイテム タイプ コード (グラフィック/タイプ)、整数 0..65535、たとえば 0x0EED またはゴールドの場合は文字列 "0x0EED" です。これはserial/ID ではなく、AddObject という名前でもありません。 0は最初の手動転送でタイプを決定します。明示的なタイプの場合、別のタイプをドラッグしてもキューはアクティブになりません。このモードは適切なアイテムを待ち続けます。
- `price` — 4 番目の必須パラメーターは、表示されている完全なアイテム/スタックごとの全体価格 0..2147483647 です。 0 は、無料、シャットダウンなしを意味します。マイナス価格は拒否されます。
- `destination` - 5 番目のオプションのパラメータは、serial、またはベンダーの在庫に保存されているコンテナの名前です。存在しない場合は、手動リセットから取得されます。普通のバックパック、地面にあるチェスト、目的地=0 はここでは逸脱しています。地上で価格を設定することは不可能です。
- `x` — 6 番目のパラメータはベンダーコンテナ内の X です。自動配置の場合は -1 または 65535、それ以外の場合は 0..65535 です。 Y および Z と一緒にのみ示されます。
- `y` - 7 番目のパラメータ - ベンダーコンテナ内の Y: 自動配置の場合は -1/65535、それ以外の場合は 0..65535。 X および Z と一緒にのみ示されます。
- `z` — 8 番目のパラメーターは高さ -128..127、コンテナー内の通常は0 です。明示的な X/Y/Z がない場合、指定された宛先では、-1、-1,0 が使用されます。手動で割り当てる場合、リセットされた場所が取得されます。

<a name="entry-api-uo-masspricemove-戻り値"></a>
### 戻り値

void: 値がありません。 MassPriceMove をアクティブにすると、手動サンプル待機が有効になります。転送メッセージと価格メッセージは、送信されたリクエストを示すものであり、サーバーの受け入れを保証するものではありません。

<a name="entry-api-uo-masspricemove-動作"></a>
### 動作

- 0、4、5、または8 引数を含むフォーム。正確な順序: 遅延、数量、type、価格、目的地、x、y、z。部分的な座標トリプルはサポートされていません。
- まずコマンドを呼び出し、次に適切な項目全体を選択してドラッグします。 0 と入力すると TYPE が記憶されます。明示的なタイプは、他のタイプの手動ラップをスキップします。ソースは常に最初の適切な項目から取得されます。
- 数量には最初の手動品目が含まれます。 50 は、スタックの 50 ユニットではなく、100 からの 50 のフルスタックを意味します。 0 - すべての適切な直線オブジェクト。カラーはフィルターされず、ネストされたコンテナーは展開されません。
- ASCII/Unicode および 10 秒の待機を含む、AllPrice 価格リクエスト認識ルールが適用されます。一時停止遅延 - 最小間隔: サーバーが遅い場合は、価格を混乱させないように遅延を増やします。
- 一般モード AllPrice を有効にする必要はありません。この操作の価格は AllPrice より優先されます。キュー中に価格 AllPrice を変更したり、追加のアイテムを手動で転送したりすることはお勧めできません。不明な応答やサーバー障害によりキューが中断されます。
- MassPriceMove() は現在の転送キューをオフにし、保留中の価格応答をキャンセルします。一般的な AllPrice が個別に有効になっている場合は、保持されます。 TerminateAll() は両方のモードをオフにします。これは MassMove と共通の 1 つのキューです。新しいアクティベーションが古いアクティベーションを置き換えます。
- 価格リクエストが認識されない場合、コマンドは手動入力用のダイアログを終了し、それ以上の送金を停止します。サーバーの障害、死亡、マップの変更、使用できないアイテムやコンテナも機能を停止します。
- モードがまだ最初のマウスドラッグを待機している間に、同じコマンドを繰り返し正しく呼び出すと、待機がオフになります: Deactivate MassMove/MassPriceMove がゲームウィンドウに直接表示されます。次の呼び出しでは、モードが再びオンになります。最初の転送後、引数なしの形式を使用して残りのキューを停止します。すでに送信されたリクエストはロールバックされません。

<a name="entry-api-uo-masspricemove-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-masspricemove-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.MassPriceMove");
UO.MassPriceMove();
```

<a name="entry-api-uo-masspricemove-1-50-スタックを価格とともに移動しマウスでタイプを決定---直接スクリプト"></a>
#### 1。 50 スタックを価格とともに移動し、マウスでタイプを決定 - 直接スクリプト

**引数と実行の流れ：**

- 遅延=350ミリ秒;個々のアイテムの数量=50 (最初の手動アイテムを含む); type=0 は TYPE サンプルを記憶します。各アイテム全体の価格=125。
- 目的地と座標が欠落しています。サンプルをベンダーの在庫に直接ドラッグしてください。
- 元のスタックが 100 の場合、最大 50 の完全なスタックが転送されます。サーバーがリクエストした後、それぞれが価格 125 を受け取ります。

```csharp
UO.MassPriceMove(350, 50, 0, 125);
UO.Print("Drag one complete stack into your vendor bag");
```

<a name="entry-api-uo-masspricemove-2既知のタイプのすべてのアイテムを選択したベンダー-バッグに入れる---スクリプト関数"></a>
#### 2。既知のタイプのすべてのアイテムを選択したベンダー バッグに入れる - スクリプト関数

**引数と実行の流れ：**

- AddObject は、ベンダー バッグを選択するように求め、それをvendor_bag として保存します。ここが ID の目的地です。 type はコード 0x0F7A のままです。
- 遅延=500、数量=0、無制限、type=0x0F7A、価格=250、目的地=vendor_bag。
- X/Y/Z が欠落しています: -1、-1,0。キューを開始するには、適切なタイプの項目を 1 つ手動でドラッグします。そこからオリジナルのバッグが決まります。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddObject("vendor_bag");
    UO.MassPriceMove(500, 0, "0x0F7A", 250, "vendor_bag");
    UO.Print("Now drag one matching item from the source");
    return null;
}
```

<a name="entry-api-uo-masspricemove-3-8-つのパラメータすべてとバッグ内の場所を指定します---シナリオ-クラス"></a>
#### 3。 8 つのパラメータすべてとバッグ内の場所を指定します - シナリオ クラス

**引数と実行の流れ：**

- 遅延=350ミリ秒;数量=10 全商品; type=itemType=0x0EED;フルスタックごとに価格=1000。
- destination=vendorBag はベンダーのバッグの実際の ID です。例を置き換えてください。これは 4 番目のパラメーターではなく、5 番目のパラメーターです。
- x=60、y=70はこのバッグ内の場所、z=0です。これらはマップ上のキャラクターの座標ではありません。
- 呼び出されたら、ソースから適切なサンプルを手動でドラッグ アンド ドロップします。サーバーが配置を拒否した場合、それ以降のリクエストは停止されます。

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
        var itemType = "0x0EED";
        var vendorBag = "0x40005678";
        UO.MassPriceMove(350, 10, itemType, 1000, vendorBag, 60, 70, 0);
        return null;
    }
}
```

<a name="entry-api-uo-masspricemove-4キューと保留中の価格応答をキャンセル---直接スクリプト"></a>
#### 4。キューと保留中の価格応答をキャンセル - 直接スクリプト

**引数と実行の流れ：**

- 引数を指定しないと、このコマンドは一般的な一括転送キューをオフにし、保留中の価格応答をクリアします。
- サーバーによってすでに受け入れられた価格と送金はロールバックされません。他の手順を停止し、個別に有効化した AllPrice を停止するには、UO.TerminateAll() を使用します。

<a name="entry-api-uo-masspricemove-shop-リスト--売買リスト"></a>
### Shop リスト / 売買リスト

[Shop リスト / 売買リスト](JA-Shop-Lists)

```csharp
UO.MassPriceMove();
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-masspricemove-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-masspricemove-uomasspricemove--uomasspricemove"></a>
#### `UO.MassPriceMove()` — `UO.MassPriceMove()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-6#helper-67208c850e822939).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](JA-Runtime-Helpers-3#helper-3e5bed6dcd51e7e1): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](JA-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[4], true)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "masspricemove":

                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);

                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),

                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),

                        NumberConversions.ToInt(arguments[3]),

                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,

                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);

                    break;
```

<a name="entry-api-uo-masspricemove-uomasspricemovedelay-quantity-type-price--uomasspricemoveanyanyanyany"></a>
#### `UO.MassPriceMove(delay, quantity, type, price)` — `UO.MassPriceMove(Any,Any,Any,Any)`

**引数:** `delay` (Any), `quantity` (Any), `type` (Any), `price` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-6#helper-67208c850e822939).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](JA-Runtime-Helpers-3#helper-3e5bed6dcd51e7e1): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](JA-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[4], true)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "masspricemove":

                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);

                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),

                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),

                        NumberConversions.ToInt(arguments[3]),

                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,

                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);

                    break;
```

<a name="entry-api-uo-masspricemove-uomasspricemovedelay-quantity-type-price-destination--uomasspricemoveanyanyanyanyany"></a>
#### `UO.MassPriceMove(delay, quantity, type, price, destination)` — `UO.MassPriceMove(Any,Any,Any,Any,Any)`

**引数:** `delay` (Any), `quantity` (Any), `type` (Any), `price` (Any), `destination` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-6#helper-67208c850e822939).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](JA-Runtime-Helpers-3#helper-3e5bed6dcd51e7e1): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](JA-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[4], true)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "masspricemove":

                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);

                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),

                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),

                        NumberConversions.ToInt(arguments[3]),

                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,

                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);

                    break;
```

<a name="entry-api-uo-masspricemove-uomasspricemovedelay-quantity-type-price-destination-x-y-z--uomasspricemoveanyanyanyanyanyanyanyany"></a>
#### `UO.MassPriceMove(delay, quantity, type, price, destination, x, y, z)` — `UO.MassPriceMove(Any,Any,Any,Any,Any,Any,Any,Any)`

**引数:** `delay` (Any), `quantity` (Any), `type` (Any), `price` (Any), `destination` (Any), `x` (Any), `y` (Any), `z` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-6#helper-67208c850e822939).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](JA-Runtime-Helpers-3#helper-3e5bed6dcd51e7e1): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](JA-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[4], true)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "masspricemove":

                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);

                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),

                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),

                        NumberConversions.ToInt(arguments[3]),

                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,

                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-maxhp"></a>

[Українська](UO-Commands-23#entry-api-uo-maxhp) · [Русский](RU-UO-Commands-23#entry-api-uo-maxhp) · [English](EN-UO-Commands-18#entry-api-uo-maxhp) · [Deutsch](DE-UO-Commands-19#entry-api-uo-maxhp) · [Français](FR-UO-Commands-19#entry-api-uo-maxhp) · [Italiano](IT-UO-Commands-19#entry-api-uo-maxhp) · [Español](ES-UO-Commands-19#entry-api-uo-maxhp) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-maxhp) · [日本語](JA-UO-Commands-20#entry-api-uo-maxhp) · [한국어](KO-UO-Commands-19#entry-api-uo-maxhp)

<a name="entry-api-uo-maxhp-uomaxhp"></a>
## UO.MaxHP

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-maxhp-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.MaxHP();
```

ローカル モデルから最大健全性を読み取ります。

<a name="entry-api-uo-maxhp-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-maxhp-戻り値"></a>
### 戻り値

int は、パーセンテージや bool ではなく、HitsMax フィールドの値です。 0 は、実際の値または欠損データを示す可能性があります。ゼロ最大値を除数として使用することはできません。他人のmobile の場合、意味がわからない可能性があります。 HP/HitsMax には、正確なポイントではなく相対的なサーバースケールが含まれる場合があります。 HP=0 は死亡を証明するものではありません。これには Dead/IsDead があります。

<a name="entry-api-uo-maxhp-動作"></a>
### 動作

- このコマンドはステータスをオープンせず、サーバーの更新も要求しません。クライアントは、すでにロードされているデータのみを読み取ります。特性を変更せず、パケットを送信しません。
- 結果は別の読み物になります。 Exists と次の挑戦の間に世界は変わるかもしれません。複数のクエリはアトミック スナップショットを形成しません。
- オブジェクトを読み取るとき、World.Get は欠落しているものまたは IsDestroyed を拒否し、結果は 0 になります。 HP/HitsMax は、これらのフィールドを持つ項目を含めてエンティティから読み取られます。 Mana/Stamina - モバイル専用。引数なしでselfをお読みください。パラメーターのない同じ名前のバリアントには、必ずしも ID を持つバリアントがあるとは限りません: シグネチャを参照してください。
- 引数なしで読み取ると、プレーヤーが見つからないか破壊された場合にも 0 が返されます。これは、World.Get 経由のフォームだけでなく、直接の Mana/Stamina とその最大値にも適用されます。死んだキャラクターが存在しても値を保持できます。

<a name="entry-api-uo-maxhp-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-maxhp-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.MaxHP();
UO.Print("MaxHP: " + Convert.ToString(result));
```

<a name="entry-api-uo-maxhp-1キャラクターの値を出力します---直接スクリプト"></a>
#### 1。キャラクターの値を出力します - 直接スクリプト

**引数と実行の流れ：**

- 引数なしの呼び出しは self となります。 value には 1 つの数値が格納されます。Convert.ToString はメッセージのみに変換されます。

```csharp
var value = UO.MaxHP();
UO.Print("MaxHP: " + Convert.ToString(value));
```

<a name="entry-api-uo-maxhp-2チェックまたは計算に値を適用---スクリプト関数"></a>
#### 2。チェックまたは計算に値を適用 - スクリプト関数

**引数と実行の流れ：**

- このフィールドに適用されたしきい値または計算が表示されます。条件内の数値は設定例であり、サーバーの制限ではありません。最大値で割る前に、その正性がチェックされます。

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-maxhp-3完全なヘルパー関数-readvalue---スクリプト-クラス"></a>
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-maxhp-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-maxhp-uomaxhp--uomaxhp"></a>
#### `UO.MaxHP()` — `UO.MaxHP()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [MaxHP]`](JA-Runtime-Helpers-C#helper-c58ba8b32c9a0765).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](JA-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.GetMaxHP(bridge.Self)
```

**API の作成:** これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](JA-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-maxlife"></a>

[Українська](UO-Commands-23#entry-api-uo-maxlife) · [Русский](RU-UO-Commands-23#entry-api-uo-maxlife) · [English](EN-UO-Commands-18#entry-api-uo-maxlife) · [Deutsch](DE-UO-Commands-19#entry-api-uo-maxlife) · [Français](FR-UO-Commands-19#entry-api-uo-maxlife) · [Italiano](IT-UO-Commands-19#entry-api-uo-maxlife) · [Español](ES-UO-Commands-19#entry-api-uo-maxlife) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-maxlife) · [日本語](JA-UO-Commands-20#entry-api-uo-maxlife) · [한국어](KO-UO-Commands-19#entry-api-uo-maxlife)

<a name="entry-api-uo-maxlife-uomaxlife"></a>
## UO.MaxLife

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-maxlife-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.MaxLife();
```

ローカル モデルから最大健全性を読み取ります。

<a name="entry-api-uo-maxlife-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-maxlife-戻り値"></a>
### 戻り値

int は、パーセンテージや bool ではなく、HitsMax フィールドの値です。 0 は、実際の値または欠損データを示す可能性があります。ゼロ最大値を除数として使用することはできません。他人のmobile の場合、意味がわからない可能性があります。 HP/HitsMax には、正確なポイントではなく相対的なサーバースケールが含まれる場合があります。 HP=0 は死亡を証明するものではありません。これには Dead/IsDead があります。

<a name="entry-api-uo-maxlife-動作"></a>
### 動作

- このコマンドはステータスをオープンせず、サーバーの更新も要求しません。クライアントは、すでにロードされているデータのみを読み取ります。特性を変更せず、パケットを送信しません。
- 結果は別の読み物になります。 Exists と次の挑戦の間に世界は変わるかもしれません。複数のクエリはアトミック スナップショットを形成しません。
- オブジェクトを読み取るとき、World.Get は欠落しているものまたは IsDestroyed を拒否し、結果は 0 になります。 HP/HitsMax は、これらのフィールドを持つ項目を含めてエンティティから読み取られます。 Mana/Stamina - モバイル専用。引数なしでselfをお読みください。パラメーターのない同じ名前のバリアントには、必ずしも ID を持つバリアントがあるとは限りません: シグネチャを参照してください。
- 引数なしで読み取ると、プレーヤーが見つからないか破壊された場合にも 0 が返されます。これは、World.Get 経由のフォームだけでなく、直接の Mana/Stamina とその最大値にも適用されます。死んだキャラクターが存在しても値を保持できます。

<a name="entry-api-uo-maxlife-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-maxlife-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.MaxLife();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-maxlife-1キャラクターの値を出力します---直接スクリプト"></a>
#### 1。キャラクターの値を出力します - 直接スクリプト

**引数と実行の流れ：**

- 引数なしの呼び出しは self となります。 value には 1 つの数値が格納されます。Convert.ToString はメッセージのみに変換されます。

```csharp
var value = UO.MaxLife();
UO.Print("MaxLife: " + Convert.ToString(value));
```

<a name="entry-api-uo-maxlife-2チェックまたは計算に値を適用---スクリプト関数"></a>
#### 2。チェックまたは計算に値を適用 - スクリプト関数

**引数と実行の流れ：**

- このフィールドに適用されたしきい値または計算が表示されます。条件内の数値は設定例であり、サーバーの制限ではありません。最大値で割る前に、その正性がチェックされます。

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-maxlife-3完全なヘルパー関数-readvalue---スクリプト-クラス"></a>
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-maxlife-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-maxlife-uomaxlife--uomaxlife"></a>
#### `UO.MaxLife()` — `UO.MaxLife()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-E#helper-e2e61172cd859014).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](JA-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "maxlife": return new InjectionValue(bridge.GetMaxHP(bridge.Self));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


