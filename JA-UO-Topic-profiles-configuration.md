[Українська](UO-Topic-profiles-configuration) · [Русский](RU-UO-Topic-profiles-configuration) · [English](EN-UO-Topic-profiles-configuration) · [Deutsch](DE-UO-Topic-profiles-configuration) · [Français](FR-UO-Topic-profiles-configuration) · [Italiano](IT-UO-Topic-profiles-configuration) · [Español](ES-UO-Topic-profiles-configuration) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration) · [日本語](JA-UO-Topic-profiles-configuration) · [한국어](KO-UO-Topic-profiles-configuration)

# プロファイルと構成

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

コマンドの詳細ページ: [UO.ProfileName](JA-API-UO-ProfileName) · [UO.ProfileShardName](JA-API-UO-ProfileShardName)

プロファイル、設定の保存、グローバル値、ホットキー。グローバル ランタイム値とローカル プロシージャ変数の有効期間は異なります。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| GetProfile | [UO.GetProfile](JA-UO-Topic-profiles-configuration#uogetprofile) |
| ProfileName | [UO.ProfileName](JA-UO-Topic-profiles-configuration#uoprofilename) |
| ProfileShardName | [UO.ProfileShardName](JA-UO-Topic-profiles-configuration#uoprofileshardname) |
| ChangeProfile | [UO.ChangeProfile](JA-UO-Topic-profiles-configuration#uochangeprofile) |
| ExtChangeProfile | [UO.ExtChangeProfile](JA-UO-Topic-profiles-configuration#uoextchangeprofile) |
| ResetProfile | [UO.ResetProfile](JA-UO-Topic-profiles-configuration#uoresetprofile) |
| SaveConfig | [UO.SaveConfig](JA-UO-Topic-profiles-configuration#uosaveconfig) |
| Global Variables | [UO.GetGlobal](JA-UO-Topic-profiles-configuration#uogetglobal-1) · [UO.SetGlobal](JA-UO-Topic-profiles-configuration#uosetglobal-1) · [UO.GListGet](JA-UO-Topic-profiles-configuration#uoglistget) · [UO.GListSet](JA-UO-Topic-profiles-configuration#uoglistset) · [UO.GListSize](JA-UO-Topic-profiles-configuration#uoglistsize) |
| EasyUO Variables | [UO.GetEasyUO](JA-UO-Topic-profiles-configuration#uogeteasyuo) · [UO.SetEasyUO](JA-UO-Topic-profiles-configuration#uoseteasyuo) |
| MUL Path | [UO.SetMulPath](JA-UO-Topic-profiles-configuration#uosetmulpath) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### プロフィール

[UO.GetProfile](JA-UO-Topic-profiles-configuration#uogetprofile) · [UO.ProfileName](JA-UO-Topic-profiles-configuration#uoprofilename) · [UO.ProfileShardName](JA-UO-Topic-profiles-configuration#uoprofileshardname) · [UO.ChangeProfile](JA-UO-Topic-profiles-configuration#uochangeprofile) · [UO.ExtChangeProfile](JA-UO-Topic-profiles-configuration#uoextchangeprofile) · [UO.ResetProfile](JA-UO-Topic-profiles-configuration#uoresetprofile) · [UO.SaveConfig](JA-UO-Topic-profiles-configuration#uosaveconfig) · [UO.ReqProfile](JA-UO-Topic-profiles-configuration#uoreqprofile) · [UO.ClientProfilePath](JA-UO-Topic-profiles-configuration#uoclientprofilepath) · [UO.ClientPath](JA-UO-Topic-profiles-configuration#uoclientpath) · [UO.SetMulPath](JA-UO-Topic-profiles-configuration#uosetmulpath)

### グローバル変数

[UO.GetGlobal](JA-UO-Topic-profiles-configuration#uogetglobal-1) · [UO.SetGlobal](JA-UO-Topic-profiles-configuration#uosetglobal-1) · [UO.GetEasyUO](JA-UO-Topic-profiles-configuration#uogeteasyuo) · [UO.SetEasyUO](JA-UO-Topic-profiles-configuration#uoseteasyuo) · [UO.GListClear](JA-UO-Topic-profiles-configuration#uoglistclear) · [UO.GListGet](JA-UO-Topic-profiles-configuration#uoglistget) · [UO.GListPosName](JA-UO-Topic-profiles-configuration#uoglistposname) · [UO.GListPosValue](JA-UO-Topic-profiles-configuration#uoglistposvalue) · [UO.GListSet](JA-UO-Topic-profiles-configuration#uoglistset) · [UO.GListSize](JA-UO-Topic-profiles-configuration#uoglistsize)

### ホットキー/設定

[UO.LoadHotkeys](JA-UO-Topic-profiles-configuration#uoloadhotkeys) · [UO.SaveHotkeys](JA-UO-Topic-profiles-configuration#uosavehotkeys) · [UO.Set](JA-UO-Topic-profiles-configuration#uoset) · [UO.SetDefault](JA-UO-Topic-profiles-configuration#uosetdefault)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.GetGlobal

[パラメータ、結果、およびすべてのシナリオ](JA-UO-Topic-profiles-configuration#uogetglobal-1)

```csharp
var text = UO.GetGlobal("manual.delay");
var delayMs = 350;
if (Truth(text != "N/A") && Truth(IsNumeric(text)))
{
    var parsed = Val(text);
    if (Truth(parsed >= 50) && Truth(parsed <= 5000))
    {
        delayMs = checked((int)parsed);
    }
}
await Delay(delayMs);

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```

### UO.SetGlobal

[パラメータ、結果、およびすべてのシナリオ](JA-UO-Topic-profiles-configuration#uosetglobal-1)

```csharp
UO.SetGlobal("manual.delay", 350);
UO.SetGlobal("manual.delay", 600);
var text = UO.GetGlobal("manual.delay");
if (Truth(IsNumeric(text)))
{
    await Delay(Val(text));
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```

## コマンドの完全なリファレンス

---

<a name="uo-changeprofile"></a>
## UO.ChangeProfile

[Українська](UO-Topic-profiles-configuration#uochangeprofile) · [Русский](RU-UO-Topic-profiles-configuration#uochangeprofile) · [English](EN-UO-Topic-profiles-configuration#uochangeprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uochangeprofile) · [Français](FR-UO-Topic-profiles-configuration#uochangeprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uochangeprofile) · [Español](ES-UO-Topic-profiles-configuration#uochangeprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uochangeprofile) · [日本語](JA-UO-Topic-profiles-configuration#uochangeprofile) · [한국어](KO-UO-Topic-profiles-configuration#uochangeprofile)

<a name="uo-changeprofile-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.ChangeProfile(object? name);
```

セッションが切断されたときに、次のセルフクライアント接続用に選択したプロファイルを変更します。

<a name="uo-changeprofile-引数"></a>
### 引数

- `name` — 選択したシャードのTryResolveProfileCharacter によって解決された、保存されたプロファイル/キャラクター名。空の/不明な名前は -4 を与えます。

<a name="uo-changeprofile-戻り値"></a>
### 戻り値

int: 0 — 選択範囲が準備されています。 -2 — マネージャー セッションまたは接続/ゲーム ワールドがアクティブです。 -3 — 複数のスクリプトが実行されます。 -4 - プロファイル名/シャードは許可されません。

<a name="uo-changeprofile-動作"></a>
### 動作

- ChangeProfile は空のシャード/キャラクターを渡します。 ExtChangeProfile では、明示的なシャードとキャラクターが許可されます。マネージャー セッションでは、ClassicUO マネージャーで別のセッションを選択する必要があります。実行中のセッションはそのプロファイルを保存します。
- 成功すると、現在のプロファイルを保存してアンロードし、LastServerName を変更し、設定を保存して次の文字を割り当てます。接続自体は開始されません。 Connect は別途呼び出されます。

<a name="uo-changeprofile-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-changeprofile-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.ChangeProfile("ExampleProfile");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-changeprofile-1失敗コードのチェック---直接スクリプト"></a>
#### 1。失敗コードのチェック - 直接スクリプト

**引数と実行の流れ：**

- 実際に保存されているプロファイル名を使用します。負のコードは失敗を表します。

```csharp
var status = UO.ChangeProfile("ExampleProfile");
UO.Print(Convert.ToString(status));
```

<a name="uo-changeprofile-2空の名前---スクリプト関数"></a>
#### 2。空の名前 - スクリプト関数

**引数と実行の流れ：**

- 他に違反がなく無効化されたスタンドアロン クライアントは、空の名前に対して -4 を返します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = UO.ChangeProfile("");
    UO.Print(Convert.ToString(status));
    return null;
}
```

<a name="uo-changeprofile-3選択が成功した後の接続---スクリプト-クラス"></a>
#### 3。選択が成功した後の接続 - スクリプト クラス

**引数と実行の流れ：**

- Connect はコード 0 の後にのみ呼び出されます。サーバーの応答はまだ確認されていません。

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
        var status = UO.ChangeProfile("ExampleProfile");
        if (Truth(status == 0))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-changeprofile-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-changeprofile-uochangeprofilename--uochangeprofileany"></a>
#### `UO.ChangeProfile(name)` — `UO.ChangeProfile(Any)`

**引数:** `name` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](JA-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgechangeprofileselection): `bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "changeprofile":

                    return new InjectionValue(bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientpath"></a>
## UO.ClientPath

[Українська](UO-Topic-profiles-configuration#uoclientpath) · [Русский](RU-UO-Topic-profiles-configuration#uoclientpath) · [English](EN-UO-Topic-profiles-configuration#uoclientpath) · [Deutsch](DE-UO-Topic-profiles-configuration#uoclientpath) · [Français](FR-UO-Topic-profiles-configuration#uoclientpath) · [Italiano](IT-UO-Topic-profiles-configuration#uoclientpath) · [Español](ES-UO-Topic-profiles-configuration#uoclientpath) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoclientpath) · [日本語](JA-UO-Topic-profiles-configuration#uoclientpath) · [한국어](KO-UO-Topic-profiles-configuration#uoclientpath)

<a name="uo-clientpath-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
string UO.ClientPath();
```

クライアントのインストール/実行可能ディレクトリを返します。

<a name="uo-clientpath-引数"></a>
### 引数

パラメータはありません。

<a name="uo-clientpath-戻り値"></a>
### 戻り値

string — ディレクトリへのパス。 bool、配列、そしてID​​ ではありません。空のパスは、値が使用できないことを意味します。これをデフォルトの現在の作業フォルダーとして使用しないでください。

<a name="uo-clientpath-動作"></a>
### 動作

- CUOEnviroment.ExecutablePath を読み取ります。これは、運転ルート、ウェイポイントのリスト、スクリプト フォルダー、またはゲーム データへのパスではありません。
- このコマンドはパスを読み取るだけで、何も開いたり、作成したり、保存したりしません。末尾の区切り文字は想定されるべきではありません。ヘルパーの例では、必要に応じてそれを追加します。
- 名前はゲーム/クライアント名 API で、UO と綴られます。 ClientPath はクライアント ディレクトリを返し、ClientProfilePath はアクティブなプロファイル ディレクトリを返します。

<a name="uo-clientpath-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-clientpath-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.ClientPath();
UO.Print("ClientPath: " + Convert.ToString(result));
```

<a name="uo-clientpath-1読み取りパス---直接スクリプト"></a>
#### 1。読み取りパス - 直接スクリプト

**引数と実行の流れ：**

- 引数はありません。フォルダー - 文字列;空の値は個別に処理されます。

```csharp
var folder = UO.ClientPath();
if (Truth(folder == ""))
{
    UO.Print("Folder is not available");
    return null;
}
UO.Print(folder);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientpath-2クライアントフォルダーとプロファイルフォルダーの比較---スクリプト関数"></a>
#### 2。クライアントフォルダーとプロファイルフォルダーの比較 - スクリプト関数

**引数と実行の流れ：**

- これらのフォルダーにはさまざまな目的があります。スクリプトは、構成やプロファイルを変更せずに両方の行を出力します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var client = UO.ClientPath();
    var profile = UO.ClientProfilePath();
    UO.Print("Client: " + client);
    if (Truth(profile == ""))
    {
        UO.Print("No current profile");
    }
    else
    {
        UO.Print("Profile: " + profile);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientpath-3ファイルへのパスを構築するための完全な関数---スクリプト-クラス"></a>
#### 3。ファイルへのパスを構築するための完全な関数 - スクリプト クラス

**引数と実行の流れ：**

- ChildPath は全体が表示されます。フォルダーは結果のディレクトリ、リーフはファイル名です。これは指定された名前の文字列連結であり、ユニバーサル パス ノーマライザーではありません。
- ファイルは作成も読み取りもされません。まず、結果の文字列を確認できます。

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
        var folder = UO.ClientPath();
        var filePath = ChildPath(folder, "sample.json");
        if (Truth(filePath != ""))
        {
            UO.Print("Example path: " + filePath);
        }

        return null;
    }

    dynamic ChildPath(dynamic folder, dynamic leaf)
    {
        if (Truth(folder == ""))
        {
            return "";
        }

        var last = Right(folder, 1);
        if (Truth(last == "/") || Truth(last == "\\"))
        {
            return folder + leaf;
        }

        return folder + "/" + leaf;
    }

    string Right(object? value, int count)
    {
        string text = Convert.ToString(value) ?? "";
        return text[Math.Max(0, text.Length - count)..];
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientpath-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-clientpath-uoclientpath--uoclientpath"></a>
#### `UO.ClientPath()` — `UO.ClientPath()`

**引数:** 引数はありません。

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`](JA-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgeclientpath): `bridge.ClientPath`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "clientpath": return new InjectionValue(bridge.ClientPath);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientprofilepath"></a>
## UO.ClientProfilePath

[Українська](UO-Topic-profiles-configuration#uoclientprofilepath) · [Русский](RU-UO-Topic-profiles-configuration#uoclientprofilepath) · [English](EN-UO-Topic-profiles-configuration#uoclientprofilepath) · [Deutsch](DE-UO-Topic-profiles-configuration#uoclientprofilepath) · [Français](FR-UO-Topic-profiles-configuration#uoclientprofilepath) · [Italiano](IT-UO-Topic-profiles-configuration#uoclientprofilepath) · [Español](ES-UO-Topic-profiles-configuration#uoclientprofilepath) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoclientprofilepath) · [日本語](JA-UO-Topic-profiles-configuration#uoclientprofilepath) · [한국어](KO-UO-Topic-profiles-configuration#uoclientprofilepath)

<a name="uo-clientprofilepath-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
string UO.ClientProfilePath();
```

現在のクライアント プロファイル ディレクトリを返します。

<a name="uo-clientprofilepath-引数"></a>
### 引数

パラメータはありません。

<a name="uo-clientprofilepath-戻り値"></a>
### 戻り値

string — ディレクトリへのパス。 bool、配列、そしてID​​ ではありません。空のパスは、値が使用できないことを意味します。これをデフォルトの現在の作業フォルダーとして使用しないでください。

<a name="uo-clientprofilepath-動作"></a>
### 動作

- ProfileManager.ProfilePath を読み取ります。プロファイルがまだ選択されていない場合は、空の文字列が返されます。通話自体はプロファイルを作成せず、設定も転送しません。
- このコマンドはパスを読み取るだけで、何も開いたり、作成したり、保存したりしません。末尾の区切り文字は想定されるべきではありません。ヘルパーの例では、必要に応じてそれを追加します。
- 名前はゲーム/クライアント名 API で、UO と綴られます。 ClientPath はクライアント ディレクトリを返し、ClientProfilePath はアクティブなプロファイル ディレクトリを返します。

<a name="uo-clientprofilepath-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-clientprofilepath-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.ClientProfilePath();
UO.Print("ClientProfilePath: " + Convert.ToString(result));
```

<a name="uo-clientprofilepath-1読み取りパス---直接スクリプト"></a>
#### 1。読み取りパス - 直接スクリプト

**引数と実行の流れ：**

- 引数はありません。フォルダー - 文字列;空の値は個別に処理されます。

```csharp
var folder = UO.ClientProfilePath();
if (Truth(folder == ""))
{
    UO.Print("Folder is not available");
    return null;
}
UO.Print(folder);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientprofilepath-2クライアントフォルダーとプロファイルフォルダーの比較---スクリプト関数"></a>
#### 2。クライアントフォルダーとプロファイルフォルダーの比較 - スクリプト関数

**引数と実行の流れ：**

- これらのフォルダーにはさまざまな目的があります。スクリプトは、構成やプロファイルを変更せずに両方の行を出力します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var client = UO.ClientPath();
    var profile = UO.ClientProfilePath();
    UO.Print("Client: " + client);
    if (Truth(profile == ""))
    {
        UO.Print("No current profile");
    }
    else
    {
        UO.Print("Profile: " + profile);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientprofilepath-3ファイルへのパスを構築するための完全な関数---スクリプト-クラス"></a>
#### 3。ファイルへのパスを構築するための完全な関数 - スクリプト クラス

**引数と実行の流れ：**

- ChildPath は全体が表示されます。フォルダーは結果のディレクトリ、リーフはファイル名です。これは指定された名前の文字列連結であり、ユニバーサル パス ノーマライザーではありません。
- ファイルは作成も読み取りもされません。まず、結果の文字列を確認できます。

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
        var folder = UO.ClientProfilePath();
        var filePath = ChildPath(folder, "sample.json");
        if (Truth(filePath != ""))
        {
            UO.Print("Example path: " + filePath);
        }

        return null;
    }

    dynamic ChildPath(dynamic folder, dynamic leaf)
    {
        if (Truth(folder == ""))
        {
            return "";
        }

        var last = Right(folder, 1);
        if (Truth(last == "/") || Truth(last == "\\"))
        {
            return folder + leaf;
        }

        return folder + "/" + leaf;
    }

    string Right(object? value, int count)
    {
        string text = Convert.ToString(value) ?? "";
        return text[Math.Max(0, text.Length - count)..];
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientprofilepath-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-clientprofilepath-uoclientprofilepath--uoclientprofilepath"></a>
#### `UO.ClientProfilePath()` — `UO.ClientProfilePath()`

**引数:** 引数はありません。

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath`](JA-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgecurrentprofilepath): `bridge.CurrentProfilePath`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "shardpath":

                case "clientprofilepath": return new InjectionValue(bridge.CurrentProfilePath);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-extchangeprofile"></a>
## UO.ExtChangeProfile

[Українська](UO-Topic-profiles-configuration#uoextchangeprofile) · [Русский](RU-UO-Topic-profiles-configuration#uoextchangeprofile) · [English](EN-UO-Topic-profiles-configuration#uoextchangeprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uoextchangeprofile) · [Français](FR-UO-Topic-profiles-configuration#uoextchangeprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uoextchangeprofile) · [Español](ES-UO-Topic-profiles-configuration#uoextchangeprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoextchangeprofile) · [日本語](JA-UO-Topic-profiles-configuration#uoextchangeprofile) · [한국어](KO-UO-Topic-profiles-configuration#uoextchangeprofile)

<a name="uo-extchangeprofile-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.ExtChangeProfile(object? profileName);
dynamic UO.ExtChangeProfile(object? profileName, object? shardName);
dynamic UO.ExtChangeProfile(object? profileName, object? shardName, object? charName);
```

セッションが切断されたときに、次のセルフクライアント接続用に選択したプロファイルを変更します。

<a name="uo-extchangeprofile-引数"></a>
### 引数

- `profileName` — 選択したシャードのTryResolveProfileCharacter によって解決された、保存されたプロファイル/キャラクター名。空の/不明な名前は -4 を与えます。
- `shardName` — オプションのシャード名。空の値には、CurrentProfile.ServerName、World.ServerName、または LastServerName が使用されます。
- `charName` - オプションのキャラクター名。値が空の場合は、保存されたプロファイル名が使用されます。

<a name="uo-extchangeprofile-戻り値"></a>
### 戻り値

int: 0 — 選択範囲が準備されています。 -2 — マネージャー セッションまたは接続/ゲーム ワールドがアクティブです。 -3 — 複数のスクリプトが実行されます。 -4 - プロファイル名/シャードは許可されません。

<a name="uo-extchangeprofile-動作"></a>
### 動作

- ChangeProfile は空のシャード/キャラクターを渡します。 ExtChangeProfile では、明示的なシャードとキャラクターが許可されます。マネージャー セッションでは、ClassicUO マネージャーで別のセッションを選択する必要があります。実行中のセッションはそのプロファイルを保存します。
- 成功すると、現在のプロファイルを保存してアンロードし、LastServerName を変更し、設定を保存して次の文字を割り当てます。接続自体は開始されません。 Connect は別途呼び出されます。

<a name="uo-extchangeprofile-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-extchangeprofile-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.ExtChangeProfile("ExampleProfile");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-extchangeprofile-1失敗コードのチェック---直接スクリプト"></a>
#### 1。失敗コードのチェック - 直接スクリプト

**引数と実行の流れ：**

- 実際に保存されているプロファイル名を使用します。負のコードは失敗を表します。

```csharp
var status = UO.ExtChangeProfile("ExampleProfile");
UO.Print(Convert.ToString(status));
```

<a name="uo-extchangeprofile-2空の名前---スクリプト関数"></a>
#### 2。空の名前 - スクリプト関数

**引数と実行の流れ：**

- 他に違反がなく無効化されたスタンドアロン クライアントは、空の名前に対して -4 を返します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = UO.ExtChangeProfile("");
    UO.Print(Convert.ToString(status));
    return null;
}
```

<a name="uo-extchangeprofile-3選択が成功した後の接続---スクリプト-クラス"></a>
#### 3。選択が成功した後の接続 - スクリプト クラス

**引数と実行の流れ：**

- Connect はコード 0 の後にのみ呼び出されます。サーバーの応答はまだ確認されていません。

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
        var status = UO.ExtChangeProfile("ExampleProfile");
        if (Truth(status == 0))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-extchangeprofile-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-extchangeprofile-uoextchangeprofileprofilename--uoextchangeprofileany"></a>
#### `UO.ExtChangeProfile(profileName)` — `UO.ExtChangeProfile(Any)`

**引数:** `profileName` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-7).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](JA-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgechangeprofileselection): `bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "extchangeprofile":

                {

                    string requestedProfile = Text(0);

                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;

                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;

                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));

                }
```

<a name="uo-extchangeprofile-uoextchangeprofileprofilename-shardname--uoextchangeprofileanyany"></a>
#### `UO.ExtChangeProfile(profileName, shardName)` — `UO.ExtChangeProfile(Any,Any)`

**引数:** `profileName` (Any), `shardName` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-7).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](JA-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgechangeprofileselection): `bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "extchangeprofile":

                {

                    string requestedProfile = Text(0);

                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;

                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;

                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));

                }
```

<a name="uo-extchangeprofile-uoextchangeprofileprofilename-shardname-charname--uoextchangeprofileanyanyany"></a>
#### `UO.ExtChangeProfile(profileName, shardName, charName)` — `UO.ExtChangeProfile(Any,Any,Any)`

**引数:** `profileName` (Any), `shardName` (Any), `charName` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-7).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](JA-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgechangeprofileselection): `bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "extchangeprofile":

                {

                    string requestedProfile = Text(0);

                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;

                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;

                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistclear"></a>
## UO.GListClear

[Українська](UO-Topic-profiles-configuration#uoglistclear) · [Русский](RU-UO-Topic-profiles-configuration#uoglistclear) · [English](EN-UO-Topic-profiles-configuration#uoglistclear) · [Deutsch](DE-UO-Topic-profiles-configuration#uoglistclear) · [Français](FR-UO-Topic-profiles-configuration#uoglistclear) · [Italiano](IT-UO-Topic-profiles-configuration#uoglistclear) · [Español](ES-UO-Topic-profiles-configuration#uoglistclear) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoglistclear) · [日本語](JA-UO-Topic-profiles-configuration#uoglistclear) · [한국어](KO-UO-Topic-profiles-configuration#uoglistclear)

<a name="uo-glistclear-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.GListClear();
```

新しい一連のアクションの前に、一時リスト全体をクリアします。

<a name="uo-glistclear-引数"></a>
### 引数

パラメータはありません。

<a name="uo-glistclear-戻り値"></a>
### 戻り値

void - 結果はありません。クリア後​​、GListSize()は0を返します。

<a name="uo-glistclear-動作"></a>
### 動作

- リストはランタイム インスタンスに属します。他のスクリプト実行には独自のリストがあります。 GList は、クロスプロファイル共有ストレージではありません。これらのコマンドはファイルを書き込まず、保存されたプロファイル状態に入りません。新しいランタイムは空のリストを取得します。また、var/変数宣言でも、UO.SetGlobal でもありません。
- 新しい名前が末尾に追加されます。大文字と小文字を区別しない名前を繰り返すと、名前の意味とスペルが元の場所に置き換えられます。読んでも何も削除されません。安定したインデックスが必要な場合は、検索の途中でレコードをクリアしたり追加したりすることはできません。
- 操作はローカルです。パケット、オブジェクト検索、遅延はありません。 Set/Get は名前を順番に検索します。大きなセットの場合は辞書を使用します。このファミリーの 1 つのキーを削除するための個別のコマンドはありません。 Clear はすべてのエントリをクリアします。

<a name="uo-glistclear-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-glistclear-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.GListClear");
UO.GListClear();
```

<a name="uo-glistclear-1-glistclear---1---直接スクリプト"></a>
#### 1。 GListClear - 1 - 直接スクリプト

**引数と実行の流れ：**

- Clear は両方のルールを削除し、Size は空を確認します。キャラクターのアイテムはそのまま残ります。

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
UO.GListClear();
if (Truth(UO.GListSize() == 0))
{
    UO.Print("Batch rules cleared");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistclear-2-glistclear--2--スクリプト関数"></a>
#### 2。 GListClear — 2 — スクリプト関数

**引数と実行の流れ：**

- 古いルールは鉱石が追加される前に削除されます。検索では、graphic 0x19B9 を含む新しいルールのみが表示されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    UO.GListClear();
    UO.GListSet("ore", 0x19B9);
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        var name = UO.GListPosName(i);
        var graphic = UO.GListPosValue(i);
        UO.Print(name + " | graphic: " + Convert.ToString(graphic));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistclear-3-glistclear---3---シナリオクラス"></a>
#### 3。 GListClear - 3 - シナリオクラス

**引数と実行の流れ：**

- 以前に読み込まれて保持された番号は、リストがクリアされた後も使用可能になります。リストにはすでに 0 エントリが含まれています。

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
        UO.GListClear();
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        var retained = UO.GListGet("bandage");
        UO.GListClear();
        UO.Print("Retained graphic: " + Convert.ToString(retained));
        UO.Print("Remaining entries: " + Convert.ToString(UO.GListSize()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistclear-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-glistclear-uoglistclear--uoglistclear"></a>
#### `UO.GListClear()` — `UO.GListClear()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GListClear`](JA-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoglistclear).

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void GListClear() => globalList.Clear();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistget"></a>
## UO.GListGet

[Українська](UO-Topic-profiles-configuration#uoglistget) · [Русский](RU-UO-Topic-profiles-configuration#uoglistget) · [English](EN-UO-Topic-profiles-configuration#uoglistget) · [Deutsch](DE-UO-Topic-profiles-configuration#uoglistget) · [Français](FR-UO-Topic-profiles-configuration#uoglistget) · [Italiano](IT-UO-Topic-profiles-configuration#uoglistget) · [Español](ES-UO-Topic-profiles-configuration#uoglistget) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoglistget) · [日本語](JA-UO-Topic-profiles-configuration#uoglistget) · [한국어](KO-UO-Topic-profiles-configuration#uoglistget)

<a name="uo-glistget-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GListGet(object? nameValue);
```

ルールまたはカウンター名によって一時リストから値を読み取ります。

<a name="uo-glistget-引数"></a>
### 引数

- `nameValue` — object?文字列に変換されます。名前は大文字と小文字を区別せずに比較されます。「bandage」と「BANDAGE」は 1 つのキーです。空ではない文字列名を使用することをお勧めします。空の名前も受け入れられます。

<a name="uo-glistget-戻り値"></a>
### 戻り値

object? — 同じタイプの保存された値。キーがない場合は、int 0。保存された 0 は、存在しない GListGet と区別できません。名前を確認してください。

<a name="uo-glistget-動作"></a>
### 動作

- リストはランタイム インスタンスに属します。他のスクリプト実行には独自のリストがあります。 GList は、クロスプロファイル共有ストレージではありません。これらのコマンドはファイルを書き込まず、保存されたプロファイル状態に入りません。新しいランタイムは空のリストを取得します。また、var/変数宣言でも、UO.SetGlobal でもありません。
- 新しい名前が末尾に追加されます。大文字と小文字を区別しない名前を繰り返すと、名前の意味とスペルが元の場所に置き換えられます。読んでも何も削除されません。安定したインデックスが必要な場合は、検索の途中でレコードをクリアしたり追加したりすることはできません。
- 操作はローカルです。パケット、オブジェクト検索、遅延はありません。 Set/Get は名前を順番に検索します。大きなセットの場合は辞書を使用します。このファミリーの 1 つのキーを削除するための個別のコマンドはありません。 Clear はすべてのエントリをクリアします。

<a name="uo-glistget-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-glistget-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
UO.GListSet("simple_value", 42);
object? result = UO.GListGet("simple_value");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-glistget-1-glistget---1---直接スクリプト"></a>
#### 1。 GListGet - 1 - 直接スクリプト

**引数と実行の流れ：**

- BANDAGEは包帯の鍵を見つけます。 0x0E21 - graphic の包帯であり、彼の固有の serial ではありません。

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
var graphic = UO.GListGet("BANDAGE");
if (Truth(graphic == 0x0E21))
{
    UO.Print("Bandage rule selected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistget-2-glistget--2--スクリプト関数"></a>
#### 2。 GListGet — 2 — スクリプト関数

**引数と実行の流れ：**

- 完全な関数 HasEntry は名前を反復処理します。したがって、0 が処理済みであることは、欠落していることとは異なります。独自のキーの場合、ここでは ASCII-name が使用されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    if (Truth(HasEntry("processed")))
    {
        var count = UO.GListGet("processed");
        UO.Print("Recorded count: " + Convert.ToString(count));
    }

    if (!(Truth(HasEntry("missing"))))
    {
        UO.Print("No entry named missing");
    }

    return null;
}

dynamic HasEntry(dynamic name)
{
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        if (Truth(Convert.ToString(UO.GListPosName(i)) == Convert.ToString(name)))
        {
            return true;
        }

        i = i + 1;
    }

    return false;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistget-3-glistget---3---シナリオクラス"></a>
#### 3。 GListGet - 3 - シナリオクラス

**引数と実行の流れ：**

- 遅延 — ミリ秒数。 UO.Wait は、50–5000 の範囲の値に対してのみ呼び出されます。この例では、350 ミリ秒間待機します。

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
        UO.GListClear();
        UO.GListSet("delay", 350);
        var delayMs = UO.GListGet("delay");
        if (Truth(delayMs >= 50) && Truth(delayMs <= 5000))
        {
            await Delay(delayMs);
        }
        else
        {
            UO.Print("Delay outside the accepted range");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistget-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-glistget-uoglistgetnamevalue--uoglistgetany"></a>
#### `UO.GListGet(nameValue)` — `UO.GListGet(Any)`

**引数:** `nameValue` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GListGet`](JA-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoglistget).
- [`InjectionScript.Runtime.InjectionValue.ToString`](JA-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `nameValue.ToString()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public InjectionValue GListGet(InjectionValue nameValue)

        {

            string name = nameValue.ToString();

            int index = globalList.FindIndex(pair => pair.Key.Equals(name, StringComparison.OrdinalIgnoreCase));

            return index >= 0 ? globalList[index].Value : InjectionValue.Zero;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistposname"></a>
## UO.GListPosName

[Українська](UO-Topic-profiles-configuration#uoglistposname) · [Русский](RU-UO-Topic-profiles-configuration#uoglistposname) · [English](EN-UO-Topic-profiles-configuration#uoglistposname) · [Deutsch](DE-UO-Topic-profiles-configuration#uoglistposname) · [Français](FR-UO-Topic-profiles-configuration#uoglistposname) · [Italiano](IT-UO-Topic-profiles-configuration#uoglistposname) · [Español](ES-UO-Topic-profiles-configuration#uoglistposname) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoglistposname) · [日本語](JA-UO-Topic-profiles-configuration#uoglistposname) · [한국어](KO-UO-Topic-profiles-configuration#uoglistposname)

<a name="uo-glistposname-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
string UO.GListPosName(object? index);
```

レコード名をその位置で読み取り、ルールを列挙します。

<a name="uo-glistposname-引数"></a>
### 引数

- `index` - int: 0 から GListSize()-1 までのインデックス。 serial、graphic、またはスタック内のユニットの数ではありません。

<a name="uo-glistposname-戻り値"></a>
### 戻り値

string は、レジスタの最後に記録された形式の名前です。無効なインデックスは "" を返します。空のキーも「」を返します。

<a name="uo-glistposname-動作"></a>
### 動作

- リストはランタイム インスタンスに属します。他のスクリプト実行には独自のリストがあります。 GList は、クロスプロファイル共有ストレージではありません。これらのコマンドはファイルを書き込まず、保存されたプロファイル状態に入りません。新しいランタイムは空のリストを取得します。また、var/変数宣言でも、UO.SetGlobal でもありません。
- 新しい名前が末尾に追加されます。大文字と小文字を区別しない名前を繰り返すと、名前の意味とスペルが元の場所に置き換えられます。読んでも何も削除されません。安定したインデックスが必要な場合は、検索の途中でレコードをクリアしたり追加したりすることはできません。
- 操作はローカルです。パケット、オブジェクト検索、遅延はありません。 Set/Get は名前を順番に検索します。大きなセットの場合は辞書を使用します。このファミリーの 1 つのキーを削除するための個別のコマンドはありません。 Clear はすべてのエントリをクリアします。

<a name="uo-glistposname-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-glistposname-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
UO.GListClear();
UO.GListSet("simple_value", 42);
var result = UO.GListPosName(0);
UO.Print("GListPosName: " + Convert.ToString(result));
```

<a name="uo-glistposname-1-glistposname---1---直接スクリプト"></a>
#### 1。 GListPosName - 1 - 直接スクリプト

**引数と実行の流れ：**

- インデックス 0 は最初のルールを意味します。読み取る前に、リストが空でないことがチェックされます。

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
if (Truth(UO.GListSize() > 0))
{
    var first = UO.GListPosName(0);
    UO.Print("First rule: " + first);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistposname-2-glistposname--2--スクリプト関数"></a>
#### 2。 GListPosName — 2 — スクリプト関数

**引数と実行の流れ：**

- HasEntry は、ヌルカウンターが書き込まれている場合は true を返し、名前が欠落している場合は false を返します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    if (Truth(HasEntry("processed")))
    {
        var count = UO.GListGet("processed");
        UO.Print("Recorded count: " + Convert.ToString(count));
    }

    if (!(Truth(HasEntry("missing"))))
    {
        UO.Print("No entry named missing");
    }

    return null;
}

dynamic HasEntry(dynamic name)
{
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        if (Truth(Convert.ToString(UO.GListPosName(i)) == Convert.ToString(name)))
        {
            return true;
        }

        i = i + 1;
    }

    return false;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistposname-3-glistposname---3---シナリオクラス"></a>
#### 3。 GListPosName - 3 - シナリオクラス

**引数と実行の流れ：**

- BANDAGE を繰り返すと、最初の位置の名前のスペルが変更されます。金は引き続き2位です。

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
        UO.GListClear();
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        UO.GListSet("BANDAGE", 0x0E21);
        var i = 0;
        while (Truth(i < UO.GListSize()))
        {
            var name = UO.GListPosName(i);
            var graphic = UO.GListPosValue(i);
            UO.Print(name + " | graphic: " + Convert.ToString(graphic));
            i = i + 1;
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistposname-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-glistposname-uoglistposnameindex--uoglistposnameinteger"></a>
#### `UO.GListPosName(index)` — `UO.GListPosName(Integer)`

**引数:** `index` (Integer)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GListPosName`](JA-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoglistposname).

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string GListPosName(int index) => index >= 0 && index < globalList.Count ? globalList[index].Key : string.Empty;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistposvalue"></a>
## UO.GListPosValue

[Українська](UO-Topic-profiles-configuration#uoglistposvalue) · [Русский](RU-UO-Topic-profiles-configuration#uoglistposvalue) · [English](EN-UO-Topic-profiles-configuration#uoglistposvalue) · [Deutsch](DE-UO-Topic-profiles-configuration#uoglistposvalue) · [Français](FR-UO-Topic-profiles-configuration#uoglistposvalue) · [Italiano](IT-UO-Topic-profiles-configuration#uoglistposvalue) · [Español](ES-UO-Topic-profiles-configuration#uoglistposvalue) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoglistposvalue) · [日本語](JA-UO-Topic-profiles-configuration#uoglistposvalue) · [한국어](KO-UO-Topic-profiles-configuration#uoglistposvalue)

<a name="uo-glistposvalue-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.GListPosValue(object? index);
```

事前に設定されたリストから、graphic などの位置に基づいてエントリの値を読み取ります。

<a name="uo-glistposvalue-引数"></a>
### 引数

- `index` - int: 0 から GListSize()-1 までのインデックス。 serial、graphic、またはスタック内のユニットの数ではありません。

<a name="uo-glistposvalue-戻り値"></a>
### 戻り値

object? — 保存された型を持つ値。無効なインデックスは int 0 を返します。 true 0 は許容されるため、境界を確認してください。

<a name="uo-glistposvalue-動作"></a>
### 動作

- リストはランタイム インスタンスに属します。他のスクリプト実行には独自のリストがあります。 GList は、クロスプロファイル共有ストレージではありません。これらのコマンドはファイルを書き込まず、保存されたプロファイル状態に入りません。新しいランタイムは空のリストを取得します。また、var/変数宣言でも、UO.SetGlobal でもありません。
- 新しい名前が末尾に追加されます。大文字と小文字を区別しない名前を繰り返すと、名前の意味とスペルが元の場所に置き換えられます。読んでも何も削除されません。安定したインデックスが必要な場合は、検索の途中でレコードをクリアしたり追加したりすることはできません。
- 操作はローカルです。パケット、オブジェクト検索、遅延はありません。 Set/Get は名前を順番に検索します。大きなセットの場合は辞書を使用します。このファミリーの 1 つのキーを削除するための個別のコマンドはありません。 Clear はすべてのエントリをクリアします。

<a name="uo-glistposvalue-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-glistposvalue-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
UO.GListClear();
UO.GListSet("simple_value", 42);
object? result = UO.GListPosValue(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-glistposvalue-1-glistposvalue---1---直接スクリプト"></a>
#### 1。 GListPosValue - 1 - 直接スクリプト

**引数と実行の流れ：**

- インデックス 1 は 2 番目のゴールド ルールを選択します。境界チェックは値を読み取る前に行われます。

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
var index = 1;
if (Truth(index >= 0) && Truth(index < UO.GListSize()))
{
    var graphic = UO.GListPosValue(index);
    UO.Print("Second rule graphic: " + Convert.ToString(graphic));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistposvalue-2-glistposvalue--2--スクリプト関数"></a>
#### 2。 GListPosValue — 2 — スクリプト関数

**引数と実行の流れ：**

- ブルート フォースは、ワールド内のアイテムではなく、ルール内の graphic 包帯を検索します。ゲームリクエストは送信されません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    var total = UO.GListSize();
    var i = 0;
    while (Truth(i < total))
    {
        var graphic = UO.GListPosValue(i);
        if (Truth(graphic == 0x0E21))
        {
            UO.Print("Bandage rule at index " + Convert.ToString(i));
        }

        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistposvalue-3-glistposvalue---3---シナリオクラス"></a>
#### 3。 GListPosValue - 3 - シナリオクラス

**引数と実行の流れ：**

- インデックス 0 が存在するため、値 0 は有効なカウンターです。ここで値が null でないことを確認するとエラーになります。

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
        UO.GListClear();
        UO.GListSet("processed", 0);
        var index = 0;
        if (Truth(index < UO.GListSize()))
        {
            var count = UO.GListPosValue(index);
            UO.Print("Valid zero count: " + Convert.ToString(count));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistposvalue-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-glistposvalue-uoglistposvalueindex--uoglistposvalueinteger"></a>
#### `UO.GListPosValue(index)` — `UO.GListPosValue(Integer)`

**引数:** `index` (Integer)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GListPosValue`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoglistposvalue).

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public InjectionValue GListPosValue(int index) => index >= 0 && index < globalList.Count ? globalList[index].Value : InjectionValue.Zero;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistset"></a>
## UO.GListSet

[Українська](UO-Topic-profiles-configuration#uoglistset) · [Русский](RU-UO-Topic-profiles-configuration#uoglistset) · [English](EN-UO-Topic-profiles-configuration#uoglistset) · [Deutsch](DE-UO-Topic-profiles-configuration#uoglistset) · [Français](FR-UO-Topic-profiles-configuration#uoglistset) · [Italiano](IT-UO-Topic-profiles-configuration#uoglistset) · [Español](ES-UO-Topic-profiles-configuration#uoglistset) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoglistset) · [日本語](JA-UO-Topic-profiles-configuration#uoglistset) · [한국어](KO-UO-Topic-profiles-configuration#uoglistset)

<a name="uo-glistset-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.GListSet(object? nameValue, object? value);
```

名前付きの値を一時リストに書き込みます: 例: graphic 戦利品ルールやアイテム処理カウンター。

<a name="uo-glistset-引数"></a>
### 引数

- `nameValue` — object?文字列に変換されます。名前は大文字と小文字を区別せずに比較されます。「bandage」と「BANDAGE」は 1 つのキーです。空ではない文字列名を使用することをお勧めします。空の名前も受け入れられます。

<a name="uo-glistset-戻り値"></a>
### 戻り値

void - 結果なし。割り当てのない別のコマンド。

<a name="uo-glistset-動作"></a>
### 動作

- リストはランタイム インスタンスに属します。他のスクリプト実行には独自のリストがあります。 GList は、クロスプロファイル共有ストレージではありません。これらのコマンドはファイルを書き込まず、保存されたプロファイル状態に入りません。新しいランタイムは空のリストを取得します。また、var/変数宣言でも、UO.SetGlobal でもありません。
- 新しい名前が末尾に追加されます。大文字と小文字を区別しない名前を繰り返すと、名前の意味とスペルが元の場所に置き換えられます。読んでも何も削除されません。安定したインデックスが必要な場合は、検索の途中でレコードをクリアしたり追加したりすることはできません。
- 操作はローカルです。パケット、オブジェクト検索、遅延はありません。 Set/Get は名前を順番に検索します。大きなセットの場合は辞書を使用します。このファミリーの 1 つのキーを削除するための個別のコマンドはありません。 Clear はすべてのエントリをクリアします。

<a name="uo-glistset-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-glistset-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.GListSet");
UO.GListSet("gold", 0x0EED);
```

<a name="uo-glistset-1-glistset---1---直接スクリプト"></a>
#### 1。 GListSet - 1 - 直接スクリプト

**引数と実行の流れ：**

- 包帯と金はルールの名前で、番号はgraphicです。 BANDAGE は最初のエントリを置き換えますが、3 番目のエントリは作成しません。出力には順序が表示されます。

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
UO.GListSet("BANDAGE", 0x0E21);
var i = 0;
while (Truth(i < UO.GListSize()))
{
    var name = UO.GListPosName(i);
    var graphic = UO.GListPosValue(i);
    UO.Print(name + " | graphic: " + Convert.ToString(graphic));
    i = i + 1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistset-2-glistset--2--スクリプト関数"></a>
#### 2。 GListSet — 2 — スクリプト関数

**引数と実行の流れ：**

- 処理されるのは 0 で始まります。 3 つのステップで、保存されているカウンターが 3 まで増加します。ゲームアイテムはここでは移動しません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    for (int i = (int)(1); i <= 3; i += (int)(1))
    {
        UO.GListSet("processed", UO.GListGet("processed") + 1);
    }

    UO.Print("Recorded count: " + Convert.ToString(UO.GListGet("processed")));
    return null;
}
```

<a name="uo-glistset-3-glistset---3---シナリオクラス"></a>
#### 3。 GListSet - 3 - シナリオクラス

**引数と実行の流れ：**

- モード — 文字列、制限 — 数値 2。モードは分岐を選択し、番号は処理を 2 つのステップに制限します。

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
        UO.GListClear();
        UO.GListSet("mode", "inspect");
        UO.GListSet("limit", 2);
        if (Truth(UO.GListGet("mode") == "inspect"))
        {
            for (int i = (int)(1); i <= UO.GListGet("limit"); i += (int)(1))
            {
                UO.Print("Inspect batch: " + Convert.ToString(i));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistset-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-glistset-uoglistsetnamevalue-value--uoglistsetanyany"></a>
#### `UO.GListSet(nameValue, value)` — `UO.GListSet(Any,Any)`

**引数:** `nameValue` (Any), `value` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GListSet`](JA-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoglistset).
- [`InjectionScript.Runtime.InjectionValue.ToString`](JA-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `nameValue.ToString()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void GListSet(InjectionValue nameValue, InjectionValue value)

        {

            string name = nameValue.ToString();

            int index = globalList.FindIndex(pair => pair.Key.Equals(name, StringComparison.OrdinalIgnoreCase));

            var entry = new KeyValuePair<string, InjectionValue>(name, value);

            if (index >= 0)

                globalList[index] = entry;

            else

                globalList.Add(entry);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistsize"></a>
## UO.GListSize

[Українська](UO-Topic-profiles-configuration#uoglistsize) · [Русский](RU-UO-Topic-profiles-configuration#uoglistsize) · [English](EN-UO-Topic-profiles-configuration#uoglistsize) · [Deutsch](DE-UO-Topic-profiles-configuration#uoglistsize) · [Français](FR-UO-Topic-profiles-configuration#uoglistsize) · [Italiano](IT-UO-Topic-profiles-configuration#uoglistsize) · [Español](ES-UO-Topic-profiles-configuration#uoglistsize) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoglistsize) · [日本語](JA-UO-Topic-profiles-configuration#uoglistsize) · [한국어](KO-UO-Topic-profiles-configuration#uoglistsize)

<a name="uo-glistsize-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.GListSize();
```

一時リスト内の名前付きエントリをカウントして、空かどうかを確認したり、ブルート フォースを制限したりします。

<a name="uo-glistsize-引数"></a>
### 引数

パラメータはありません。

<a name="uo-glistsize-戻り値"></a>
### 戻り値

int >= 0 — スタック内のアイテムやユニットの数ではなく、一意の名前の数。

<a name="uo-glistsize-動作"></a>
### 動作

- リストはランタイム インスタンスに属します。他のスクリプト実行には独自のリストがあります。 GList は、クロスプロファイル共有ストレージではありません。これらのコマンドはファイルを書き込まず、保存されたプロファイル状態に入りません。新しいランタイムは空のリストを取得します。また、var/変数宣言でも、UO.SetGlobal でもありません。
- 新しい名前が末尾に追加されます。大文字と小文字を区別しない名前を繰り返すと、名前の意味とスペルが元の場所に置き換えられます。読んでも何も削除されません。安定したインデックスが必要な場合は、検索の途中でレコードをクリアしたり追加したりすることはできません。
- 操作はローカルです。パケット、オブジェクト検索、遅延はありません。 Set/Get は名前を順番に検索します。大きなセットの場合は辞書を使用します。このファミリーの 1 つのキーを削除するための個別のコマンドはありません。 Clear はすべてのエントリをクリアします。

<a name="uo-glistsize-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-glistsize-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GListSize();
UO.Print("GListSize: " + Convert.ToString(result));
```

<a name="uo-glistsize-1-glistsize---1---直接スクリプト"></a>
#### 1。 GListSize - 1 - 直接スクリプト

**引数と実行の流れ：**

- 空のセットは、ルールが処理される前にプロシージャを停止します。

```csharp
UO.GListClear();
if (Truth(UO.GListSize() == 0))
{
    UO.Print("No batch rules; stop here");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistsize-2-glistsize--2--スクリプト関数"></a>
#### 2。 GListSize — 2 — スクリプト関数

**引数と実行の流れ：**

- 2 つのルールは、インデックス 0 と 1 に対して反復されます。 i < サイズの条件では、インデックス 2 へのアクセスが許可されません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        var name = UO.GListPosName(i);
        var graphic = UO.GListPosValue(i);
        UO.Print(name + " | graphic: " + Convert.ToString(graphic));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistsize-3-glistsize---3---シナリオクラス"></a>
#### 3。 GListSize - 3 - シナリオクラス

**引数と実行の流れ：**

- BANDAGE を置換しても名前の数は増えません。前後サイズは2です。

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
        UO.GListClear();
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        var before = UO.GListSize();
        UO.GListSet("BANDAGE", 0x0E21);
        if (Truth(UO.GListSize() == before))
        {
            UO.Print("Existing rule updated without an extra entry");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistsize-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-glistsize-uoglistsize--uoglistsize"></a>
#### `UO.GListSize()` — `UO.GListSize()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GListSize`](JA-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoglistsize).

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GListSize() => globalList.Count;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-geteasyuo"></a>
## UO.GetEasyUO

[Українська](UO-Topic-profiles-configuration#uogeteasyuo) · [Русский](RU-UO-Topic-profiles-configuration#uogeteasyuo) · [English](EN-UO-Topic-profiles-configuration#uogeteasyuo) · [Deutsch](DE-UO-Topic-profiles-configuration#uogeteasyuo) · [Français](FR-UO-Topic-profiles-configuration#uogeteasyuo) · [Italiano](IT-UO-Topic-profiles-configuration#uogeteasyuo) · [Español](ES-UO-Topic-profiles-configuration#uogeteasyuo) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uogeteasyuo) · [日本語](JA-UO-Topic-profiles-configuration#uogeteasyuo) · [한국어](KO-UO-Topic-profiles-configuration#uogeteasyuo)

<a name="uo-geteasyuo-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
string UO.GetEasyUO(object? number);
```

ユーザーの Windows レジストリ EasyUO から文字列を読み取ります。

<a name="uo-geteasyuo-引数"></a>
### 引数

- `number` は、NumberConversions.ToInt によって変換される int/value です。 10 進数の名前レジストリ値を形成します。

<a name="uo-geteasyuo-戻り値"></a>
### 戻り値

string — 値 HKCU\Software\EasyUO\<数値>;存在しない場合は、名前 *<number> がチェックされます。キー/値が見つからない場合、または Windows の外部にある場合は、空の文字列が返されます。

<a name="uo-geteasyuo-動作"></a>
### 動作

- 読んでもキーが作成されたり、ゲーム世界にアクセスされたりすることはありません。従来のレジストリ インターフェイスは GetGlobal とは異なります。システム レジストリ アクセス エラーが広がる可能性があります。ブリッジには別個のキャッチはありません。

<a name="uo-geteasyuo-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-geteasyuo-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetEasyUO(1);
UO.Print("GetEasyUO: " + Convert.ToString(result));
```

<a name="uo-geteasyuo-1エントリ-1-の読み取り---直接スクリプト"></a>
#### 1。エントリ 1 の読み取り - 直接スクリプト

**引数と実行の流れ：**

- 名前は最初に 1、次に *1 と読み取られます。

```csharp
var value = UO.GetEasyUO(1);
UO.Print(value);
```

<a name="uo-geteasyuo-2空の結果をチェックする---スクリプト関数"></a>
#### 2。空の結果をチェックする - スクリプト関数

**引数と実行の流れ：**

- 空の文字列には値がないことも、空のテキストを格納することもできます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetEasyUO(999);
    if (Truth(Len(value) == 0))
    {
        UO.Print("empty");
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-geteasyuo-3保存された番号---スクリプト-クラス"></a>
#### 3。保存された番号 - スクリプト クラス

**引数と実行の流れ：**

- この番号は、オブジェクトの serial ではなく、レジストリ値を定義します。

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
        var number = 2;
        var value = UO.GetEasyUO(number);
        UO.Print(value);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-geteasyuo-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-geteasyuo-uogeteasyuonumber--uogeteasyuoany"></a>
#### `UO.GetEasyUO(number)` — `UO.GetEasyUO(Any)`

**引数:** `number` (Any)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetEasyUO`](JA-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuogeteasyuo).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEasyUO`](JA-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgegeteasyuo): `bridge.GetEasyUO(NumberConversions.ToInt(number))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(number)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string GetEasyUO(InjectionValue number) => bridge.GetEasyUO(NumberConversions.ToInt(number));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getglobal"></a>
## UO.GetGlobal

## C# シグネチャ

```csharp
string UO.GetGlobal(object? name);
dynamic UO.GetGlobal(object? globalRegion, object? varName);
```

### 動作と戻り値

SetGlobal と GetGlobal はすべてのスクリプト、プロファイル、Full Client/Client プロセスで共有されます。値は文字列で、存在しないキーは "N/A" です。キーは大文字と小文字を区別し、region 形式は region/name の組を使用します。Manager/Game Manager/CSharp/globals.json をプロセス間ロックで読み直し、再起動後も保持します。Shared 形式も同じ保存先です。

### 引数

- `globalRegion` — キー名と組み合わせる名前空間。
- `name` — 大文字と小文字を区別する共有キー名。
- `varName` — 大文字と小文字を区別する共有キー名。

各コードブロックは独立した完全な .csx です。例の serial、type、座標を置き換えてください。引数順序と C# の名前付き引数はシグネチャに従います。

### チャットコマンド

```text
#getglobal team.target
#get global team.message
```

### 完全な C# の例

各コードブロックは独立した完全な .csx です。例の serial、type、座標を置き換えてください。引数順序と C# の名前付き引数はシグネチャに従います。

### 1

```csharp
string value = UO.GetGlobal("team.target");
UO.Print(value);
```

### 2

```csharp
string value = UO.GetGlobal("team.delay");
if (int.TryParse(value, out int milliseconds))
    UO.Print(milliseconds.ToString());
```

### 3

```csharp
UO.Print(Convert.ToString(UO.GetGlobal("team", "delay")));
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        string value = api.GetGlobal("team.target");
        api.Print(value);
    }
}
```

### 内部呼び出し

```text
CSharpGameApi.GetGlobal
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.RegisterClientApiCompatibility
  -> InjectionScript.Runtime.State.Globals.GetGlobal
```

```text
Globals -> SharedGlobalStore -> named mutex -> atomic JSON replacement
```

<a name="uo-getglobal-c-のシグネチャ"></a>
<a name="uo-getglobal-引数"></a>
<a name="uo-getglobal-戻り値"></a>
<a name="uo-getglobal-動作"></a>
<a name="uo-getglobal-単独で実行できる-c-スクリプト"></a>
<a name="uo-getglobal-簡単な例"></a>
<a name="uo-getglobal-1-getglobal---1---直接スクリプト"></a>
<a name="uo-getglobal-2-getglobal--2--スクリプト関数"></a>
<a name="uo-getglobal-3-getglobal---3---シナリオクラス"></a>
<a name="uo-getglobal-コマンドの実装"></a>
<a name="uo-getglobal-uogetglobalname--uogetglobalstring"></a>
<a name="uo-getglobal-uogetglobalglobalregion-varname--uogetglobalanyany"></a>

---

<a name="uo-getprofile"></a>
## UO.GetProfile

[Українська](UO-Topic-profiles-configuration#uogetprofile) · [Русский](RU-UO-Topic-profiles-configuration#uogetprofile) · [English](EN-UO-Topic-profiles-configuration#uogetprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uogetprofile) · [Français](FR-UO-Topic-profiles-configuration#uogetprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uogetprofile) · [Español](ES-UO-Topic-profiles-configuration#uogetprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uogetprofile) · [日本語](JA-UO-Topic-profiles-configuration#uogetprofile) · [한국어](KO-UO-Topic-profiles-configuration#uogetprofile)

<a name="uo-getprofile-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
string UO.GetProfile(object? serial);
```

サーバーがプロファイル ウィンドウに送信する公開文字の説明を読み取ります。メモを読んだり、選択したキャラクターの説明文を検索したりするのに便利です。これらはマネージャーのプロファイル設定ではありません。

<a name="uo-getprofile-引数"></a>
### 引数

- `serial` — 文字シリアル: 数値、ID 0x... の文字列、または「self」や「lasttarget」などのオブジェクト セレクター。これは、本文の種類、ファイル名、または管理者のプロフィールではありません。

<a name="uo-getprofile-戻り値"></a>
### 戻り値

string — タイトルと署名のない主な説明のテキスト。空の説明は合法です。 3 秒以内に応答がない場合、結果が空白になる可能性もあります。これはtrue/falseではありません。リクエストは呼び出しごとに送信されます。説明がすでにセッションに保存されている場合は、開いているウィンドウの下書きを含む説明がすぐに返されます。これは、新しいサーバー応答が保証されるものではありません。

<a name="uo-getprofile-動作"></a>
### 動作

- 説明とその草稿はセッションに属します。ゲーム ウィンドウを閉じると公開せずに保存され、開くとプロフィール ウィンドウが復元されます。自分のプロファイルを明示的に閉じると、変更されたテキストが 1 回送信されます。他の人のテキストは送信されません。新しいサーバーの応答によって古いデータが置き換えられ、接続を切断すると古いデータが消去されます。 GetProfile 自体は何も編集しません。

<a name="uo-getprofile-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-getprofile-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.GetProfile("self");
UO.Print("GetProfile: " + Convert.ToString(result));
```

<a name="uo-getprofile-1直接適用---直接スクリプト"></a>
#### 1。直接適用 - 直接スクリプト

**引数と実行の流れ：**

- 「self」 - キャラクターの説明。アカウント設定ではありません。サーバーから受信したテキスト、またはセッションにすでに保存されているテキストが表示されます。

```csharp
var note = UO.GetProfile("self");
if (Truth(note != ""))
{
    UO.Print(note);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getprofile-2ゲームコンディション---シナリオ機能"></a>
#### 2。ゲームコンディション - シナリオ機能

**引数と実行の流れ：**

- 既存の lasttarget が必要です。 FindText は、フリーテキストで大文字と小文字を区別して「Healer」という単語を検索します。一致するものがあれば、AddObject は選択した serial を healerNote という名前で保存します。これはユーザーのメモであり、職業の証明 NPC ではありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (!(Truth(UO.Exists("lasttarget"))))
    {
        return null;
    }

    var note = UO.GetProfile("lasttarget");
    if (Truth(FindText(note, "Healer") > 0))
    {
        UO.AddObject("healerNote", "lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
int FindText(int start, object? text, object? value)
{
    string input = Convert.ToString(text) ?? "";
    return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
}
```

<a name="uo-getprofile-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 関数 HasPublicNote の全体を以下に示します。オブジェクトと部分文字列の存在を確認し、true/false を返します。 「ギルド」 - デモテキスト。空の応答は、サーバー上にそのようなレコードが存在しないことを確認するものではありません。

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
        if (Truth(HasPublicNote("lasttarget", "Guild")))
        {
            UO.AddObject("guildNote", "lasttarget");
        }

        return null;
    }

    dynamic HasPublicNote(dynamic serial, dynamic phrase)
    {
        if (!(Truth(UO.Exists(serial))))
        {
            return false;
        }

        return FindText(UO.GetProfile(serial), phrase) > 0;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
    int FindText(int start, object? text, object? value)
    {
        string input = Convert.ToString(text) ?? "";
        return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getprofile-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-getprofile-uogetprofileserial--uogetprofileany"></a>
#### `UO.GetProfile(serial)` — `UO.GetProfile(Any)`

**引数:** `serial` (Any)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](JA-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuogetprofile).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetProfile`](JA-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgegetprofile): `bridge.GetProfile(GetObject(serial))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetobject): `GetObject(serial)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string GetProfile(InjectionValue serial) => bridge.GetProfile(GetObject(serial));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-loadhotkeys"></a>
## UO.LoadHotkeys

[Українська](UO-Topic-profiles-configuration#uoloadhotkeys) · [Русский](RU-UO-Topic-profiles-configuration#uoloadhotkeys) · [English](EN-UO-Topic-profiles-configuration#uoloadhotkeys) · [Deutsch](DE-UO-Topic-profiles-configuration#uoloadhotkeys) · [Français](FR-UO-Topic-profiles-configuration#uoloadhotkeys) · [Italiano](IT-UO-Topic-profiles-configuration#uoloadhotkeys) · [Español](ES-UO-Topic-profiles-configuration#uoloadhotkeys) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoloadhotkeys) · [日本語](JA-UO-Topic-profiles-configuration#uoloadhotkeys) · [한국어](KO-UO-Topic-profiles-configuration#uoloadhotkeys)

<a name="uo-loadhotkeys-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.LoadHotkeys();
```

保存されたマクロとホットキーをロードします。

<a name="uo-loadhotkeys-引数"></a>
### 引数

パラメータはありません。

<a name="uo-loadhotkeys-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-loadhotkeys-動作"></a>
### 動作

- LoadHotkeys は Invoke 経由で _world.Macros.Load を呼び出します。現在のマクロ テーブルはローカル プロファイル データに置き換えられます。
- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。

<a name="uo-loadhotkeys-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-loadhotkeys-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.LoadHotkeys");
UO.LoadHotkeys();
```

<a name="uo-loadhotkeys-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 保存されたマクロとホットキーをロードします。

```csharp
UO.LoadHotkeys();
```

<a name="uo-loadhotkeys-2明示的なオプション---スクリプト関数"></a>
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

<a name="uo-loadhotkeys-3完全なヘルパー関数---スクリプト-クラス"></a>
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
<a name="uo-loadhotkeys-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-loadhotkeys-uoloadhotkeys--uoloadhotkeys"></a>
#### `UO.LoadHotkeys()` — `UO.LoadHotkeys()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LoadHotkeys`](JA-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeloadhotkeys): `bridge.LoadHotkeys()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "loadhotkeys": bridge.LoadHotkeys(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-profilename"></a>
## UO.ProfileName

[Українська](UO-Topic-profiles-configuration#uoprofilename) · [Русский](RU-UO-Topic-profiles-configuration#uoprofilename) · [English](EN-UO-Topic-profiles-configuration#uoprofilename) · [Deutsch](DE-UO-Topic-profiles-configuration#uoprofilename) · [Français](FR-UO-Topic-profiles-configuration#uoprofilename) · [Italiano](IT-UO-Topic-profiles-configuration#uoprofilename) · [Español](ES-UO-Topic-profiles-configuration#uoprofilename) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoprofilename) · [日本語](JA-UO-Topic-profiles-configuration#uoprofilename) · [한국어](KO-UO-Topic-profiles-configuration#uoprofilename)

<a name="uo-profilename-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.ProfileName();
```

現在のプロファイルの名前を読み取ります。

<a name="uo-profilename-引数"></a>
### 引数

パラメータはありません。

<a name="uo-profilename-戻り値"></a>
### 戻り値

string — ブリッジフィールドのテキスト。ProfileName;利用可能なデータがない場合は、空の文字列が可能です。これは接続記号ではなく、数字の ID でもありません。

<a name="uo-profilename-動作"></a>
### 動作

- ExecuteClientApiCompatibility は、プロファイルやサーバーの選択を変更せずに、bridge.ProfileName を返します。
- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

<a name="uo-profilename-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-profilename-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.ProfileName();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-profilename-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 現在のプロファイルの名前を読み取ります。

```csharp
var value = UO.ProfileName();
UO.Print(value);
```

<a name="uo-profilename-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- ExecuteClientApiCompatibility は、プロファイルやサーバーの選択を変更せずに、bridge.ProfileName を返します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.ProfileName();
    if (Truth(Len(value) > 0))
    {
        UO.TextPrint(value);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-profilename-3完全なヘルパー関数---スクリプト-クラス"></a>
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
        var before = UO.ProfileName();
        UO.Wait(500);
        var after = UO.ProfileName();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-profilename-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-profilename-uoprofilename--uoprofilename"></a>
#### `UO.ProfileName()` — `UO.ProfileName()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-21).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ProfileName`](JA-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgeprofilename): `bridge.ProfileName`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "profilename": return new InjectionValue(bridge.ProfileName);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-profileshardname"></a>
## UO.ProfileShardName

[Українська](UO-Topic-profiles-configuration#uoprofileshardname) · [Русский](RU-UO-Topic-profiles-configuration#uoprofileshardname) · [English](EN-UO-Topic-profiles-configuration#uoprofileshardname) · [Deutsch](DE-UO-Topic-profiles-configuration#uoprofileshardname) · [Français](FR-UO-Topic-profiles-configuration#uoprofileshardname) · [Italiano](IT-UO-Topic-profiles-configuration#uoprofileshardname) · [Español](ES-UO-Topic-profiles-configuration#uoprofileshardname) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoprofileshardname) · [日本語](JA-UO-Topic-profiles-configuration#uoprofileshardname) · [한국어](KO-UO-Topic-profiles-configuration#uoprofileshardname)

<a name="uo-profileshardname-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.ProfileShardName();
```

シャード名を読み取ります。

<a name="uo-profileshardname-引数"></a>
### 引数

パラメータはありません。

<a name="uo-profileshardname-戻り値"></a>
### 戻り値

string — ブリッジフィールドのテキスト。ShardName;利用可能なデータがない場合は、空の文字列が可能です。これは接続記号ではなく、数字の ID でもありません。

<a name="uo-profileshardname-動作"></a>
### 動作

- ExecuteClientApiCompatibility は、プロファイルやサーバーの選択を変更せずに、bridge.ShardName を返します。
- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

<a name="uo-profileshardname-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-profileshardname-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.ProfileShardName();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-profileshardname-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- シャード名を読み取ります。

```csharp
var value = UO.ProfileShardName();
UO.Print(value);
```

<a name="uo-profileshardname-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- ExecuteClientApiCompatibility は、プロファイルやサーバーの選択を変更せずに、bridge.ShardName を返します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.ProfileShardName();
    if (Truth(Len(value) > 0))
    {
        UO.TextPrint(value);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-profileshardname-3完全なヘルパー関数---スクリプト-クラス"></a>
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
        var before = UO.ProfileShardName();
        UO.Wait(500);
        var after = UO.ProfileShardName();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-profileshardname-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-profileshardname-uoprofileshardname--uoprofileshardname"></a>
#### `UO.ProfileShardName()` — `UO.ProfileShardName()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-26).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`](JA-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeshardname): `bridge.ShardName`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "shardname":

                case "profileshardname": return new InjectionValue(bridge.ShardName);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-reqprofile"></a>
## UO.ReqProfile

[Українська](UO-Topic-profiles-configuration#uoreqprofile) · [Русский](RU-UO-Topic-profiles-configuration#uoreqprofile) · [English](EN-UO-Topic-profiles-configuration#uoreqprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uoreqprofile) · [Français](FR-UO-Topic-profiles-configuration#uoreqprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uoreqprofile) · [Español](ES-UO-Topic-profiles-configuration#uoreqprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoreqprofile) · [日本語](JA-UO-Topic-profiles-configuration#uoreqprofile) · [한국어](KO-UO-Topic-profiles-configuration#uoreqprofile)

<a name="uo-reqprofile-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.ReqProfile();
void UO.ReqProfile(object? mobile);
```

キャラクターの既知のプロフィールテキストを印刷します。

<a name="uo-reqprofile-引数"></a>
### 引数

- `mobile` - オプションの serial/エイリアス。引数なし - 「lasttarget」。これはローカル設定プロファイル ClassicUO ではありません。

<a name="uo-reqprofile-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-reqprofile-動作"></a>
### 動作

- ExecuteLegacyManualAlias は GetProfile を呼び出し、次に SystemMessage を呼び出します。 Bridge.GetProfile は RequestProfile を送信し、25 ミリ秒の一時停止を伴い、最大 3 秒間で CharacterPanels.Profile.CurrentText をチェックします。既存のテキストはすぐに返すことができます。タイムアウトがあると、メッセージが表示され、空の行が表示されます。このコマンドはテキストを出力しますが、テキストを返しません。
- string の値には、UO.GetProfile を使用します。テキストの存在は、名前変更が成功したことやキャラクターのステータスを証明するものではありません。

<a name="uo-reqprofile-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-reqprofile-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.ReqProfile");
UO.ReqProfile();
```

<a name="uo-reqprofile-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- キャラクターの既知のプロフィールテキストを印刷します。

```csharp
UO.ReqProfile();
```

<a name="uo-reqprofile-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- ExecuteLegacyManualAlias は GetProfile を呼び出し、次に SystemMessage を呼び出します。 Bridge.GetProfile は RequestProfile を送信し、25 ミリ秒の一時停止を伴い、最大 3 秒間で CharacterPanels.Profile.CurrentText をチェックします。既存のテキストはすぐに返すことができます。タイムアウトがあると、メッセージが表示され、空の行が表示されます。このコマンドはテキストを出力しますが、テキストを返しません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ReqProfile("self");
    return null;
}
```

<a name="uo-reqprofile-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- string の値には、UO.GetProfile を使用します。テキストの存在は、名前変更が成功したことやキャラクターのステータスを証明するものではありません。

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
            UO.ReqProfile(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-reqprofile-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-reqprofile-uoreqprofile--uoreqprofile"></a>
#### `UO.ReqProfile()` — `UO.ReqProfile()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-5).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](JA-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](JA-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuogetprofile): `GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget"))`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "reqprofile":

                    SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")));

                    break;
```

<a name="uo-reqprofile-uoreqprofilemobile--uoreqprofileany"></a>
#### `UO.ReqProfile(mobile)` — `UO.ReqProfile(Any)`

**引数:** `mobile` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-5).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](JA-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](JA-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuogetprofile): `GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget"))`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "reqprofile":

                    SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-resetprofile"></a>
## UO.ResetProfile

[Українська](UO-Topic-profiles-configuration#uoresetprofile) · [Русский](RU-UO-Topic-profiles-configuration#uoresetprofile) · [English](EN-UO-Topic-profiles-configuration#uoresetprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uoresetprofile) · [Français](FR-UO-Topic-profiles-configuration#uoresetprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uoresetprofile) · [Español](ES-UO-Topic-profiles-configuration#uoresetprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoresetprofile) · [日本語](JA-UO-Topic-profiles-configuration#uoresetprofile) · [한국어](KO-UO-Topic-profiles-configuration#uoresetprofile)

<a name="uo-resetprofile-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.ResetProfile();
```

アクティブなプロファイルをデフォルト値にリセットします。

<a name="uo-resetprofile-引数"></a>
### 引数

パラメータはありません。

<a name="uo-resetprofile-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-resetprofile-動作"></a>
### 動作

- ResetProfile は ProfileManager.ResetCurrentProfileToDefault を呼び出します。アクティブなプロファイルがない場合は、エラーが表示されます。ローカル設定を変更するため、保存されたユーザー値が失われる可能性があります。
- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。

<a name="uo-resetprofile-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-resetprofile-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.ResetProfile");
UO.ResetProfile();
```

<a name="uo-resetprofile-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- アクティブなプロファイルをデフォルト値にリセットします。

```csharp
UO.ResetProfile();
```

<a name="uo-resetprofile-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- ResetProfile は ProfileManager.ResetCurrentProfileToDefault を呼び出します。アクティブなプロファイルがない場合は、エラーが表示されます。ローカル設定を変更するため、保存されたユーザー値が失われる可能性があります。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ProfileName());
    UO.ResetProfile();
    return null;
}
```

<a name="uo-resetprofile-3完全なヘルパー関数---スクリプト-クラス"></a>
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
        UO.ResetProfile();
        UO.SaveConfig();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-resetprofile-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-resetprofile-uoresetprofile--uoresetprofile"></a>
#### `UO.ResetProfile()` — `UO.ResetProfile()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResetProfile`](JA-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgeresetprofile): `bridge.ResetProfile()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "resetprofile": bridge.ResetProfile(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-saveconfig"></a>
## UO.SaveConfig

[Українська](UO-Topic-profiles-configuration#uosaveconfig) · [Русский](RU-UO-Topic-profiles-configuration#uosaveconfig) · [English](EN-UO-Topic-profiles-configuration#uosaveconfig) · [Deutsch](DE-UO-Topic-profiles-configuration#uosaveconfig) · [Français](FR-UO-Topic-profiles-configuration#uosaveconfig) · [Italiano](IT-UO-Topic-profiles-configuration#uosaveconfig) · [Español](ES-UO-Topic-profiles-configuration#uosaveconfig) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uosaveconfig) · [日本語](JA-UO-Topic-profiles-configuration#uosaveconfig) · [한국어](KO-UO-Topic-profiles-configuration#uosaveconfig)

<a name="uo-saveconfig-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.SaveConfig();
```

現在の ClassicUO プロファイルを保存します。

<a name="uo-saveconfig-引数"></a>
### 引数

パラメータはありません。

<a name="uo-saveconfig-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-saveconfig-動作"></a>
### 動作

- SaveConfig は Invoke 経由で ProfileManager.SaveCurrentProfile を呼び出します。このコマンドはローカル プロファイル設定を書き込みます。パスはProfileManagerから取得されます。
- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。

<a name="uo-saveconfig-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-saveconfig-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.SaveConfig");
UO.SaveConfig();
```

<a name="uo-saveconfig-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 現在の ClassicUO プロファイルを保存します。

```csharp
UO.SaveConfig();
```

<a name="uo-saveconfig-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- SaveConfig は Invoke 経由で ProfileManager.SaveCurrentProfile を呼び出します。このコマンドはローカル プロファイル設定を書き込みます。パスはProfileManagerから取得されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ProfileName());
    UO.SaveConfig();
    return null;
}
```

<a name="uo-saveconfig-3完全なヘルパー関数---スクリプト-クラス"></a>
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
        UO.SaveConfig();
        UO.Print(UO.ShardPath());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-saveconfig-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-saveconfig-uosaveconfig--uosaveconfig"></a>
#### `UO.SaveConfig()` — `UO.SaveConfig()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.SaveConfig`](JA-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuosaveconfig).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SaveConfig`](JA-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgesaveconfig): `bridge.SaveConfig()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void SaveConfig() => bridge.SaveConfig();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-savehotkeys"></a>
## UO.SaveHotkeys

[Українська](UO-Topic-profiles-configuration#uosavehotkeys) · [Русский](RU-UO-Topic-profiles-configuration#uosavehotkeys) · [English](EN-UO-Topic-profiles-configuration#uosavehotkeys) · [Deutsch](DE-UO-Topic-profiles-configuration#uosavehotkeys) · [Français](FR-UO-Topic-profiles-configuration#uosavehotkeys) · [Italiano](IT-UO-Topic-profiles-configuration#uosavehotkeys) · [Español](ES-UO-Topic-profiles-configuration#uosavehotkeys) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uosavehotkeys) · [日本語](JA-UO-Topic-profiles-configuration#uosavehotkeys) · [한국어](KO-UO-Topic-profiles-configuration#uosavehotkeys)

<a name="uo-savehotkeys-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.SaveHotkeys();
```

マクロとホットキーを保存します。

<a name="uo-savehotkeys-引数"></a>
### 引数

パラメータはありません。

<a name="uo-savehotkeys-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-savehotkeys-動作"></a>
### 動作

- SaveHotkeys は、Invoke 経由で _world.Macros.Save を呼び出します。現在のプロファイルのローカル マクロ テーブルが保存されます。
- 指定されたローカル データのみを変更または表示します。このコマンドにはサーバーの確認はありません。

<a name="uo-savehotkeys-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-savehotkeys-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.SaveHotkeys");
UO.SaveHotkeys();
```

<a name="uo-savehotkeys-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- マクロとホットキーを保存します。

```csharp
UO.SaveHotkeys();
```

<a name="uo-savehotkeys-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- SaveHotkeys は、Invoke 経由で _world.Macros.Save を呼び出します。現在のプロファイルのローカル マクロ テーブルが保存されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ProfileName());
    UO.SaveHotkeys();
    return null;
}
```

<a name="uo-savehotkeys-3完全なヘルパー関数---スクリプト-クラス"></a>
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
        UO.SaveHotkeys();
        UO.LoadHotkeys();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-savehotkeys-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-savehotkeys-uosavehotkeys--uosavehotkeys"></a>
#### `UO.SaveHotkeys()` — `UO.SaveHotkeys()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SaveHotkeys`](JA-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgesavehotkeys): `bridge.SaveHotkeys()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "savehotkeys": bridge.SaveHotkeys(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-set"></a>
## UO.Set

[Українська](UO-Topic-profiles-configuration#uoset) · [Русский](RU-UO-Topic-profiles-configuration#uoset) · [English](EN-UO-Topic-profiles-configuration#uoset) · [Deutsch](DE-UO-Topic-profiles-configuration#uoset) · [Français](FR-UO-Topic-profiles-configuration#uoset) · [Italiano](IT-UO-Topic-profiles-configuration#uoset) · [Español](ES-UO-Topic-profiles-configuration#uoset) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoset) · [日本語](JA-UO-Topic-profiles-configuration#uoset) · [한국어](KO-UO-Topic-profiles-configuration#uoset)

<a name="uo-set-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.Set(object? name, object? value);
```

3 つの従来の設定の 1 つを変更します。

<a name="uo-set-引数"></a>
### 引数

- `name` — 大文字と小文字を区別しない文字列: "find distance"、"grablay"、または "equipfordress"。不明な名前は黙って無視されます。
- `value` - int または double/0x-text。文字列形式の場合は TryStr2Int;間違ったテキストはエラーではなく 0 になります。

<a name="uo-set-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-set-動作"></a>
### 動作

- find distance は Bridge.SetFindDistance を呼び出し、grabDelay は Bridge.SetGrabDelay を呼び出し、equipfordress は state を割り当てます。UseEquipForDress。これらは 3 つの個別の設定です。任意のプロパティに対する汎用セッターはありません。
- 文字列値は最初に、fallback=0 を使用して TryStr2Int に変換されます。したがって、タイプミスにより、認識された設定に 0 が書き込まれる可能性があります。 Set 自身は物を探したり、服を着替えたりしません。

<a name="uo-set-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-set-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.Set");
UO.Set("finddistance", 10);
```

<a name="uo-set-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 3 つの従来の設定の 1 つを変更します。

```csharp
UO.Set("finddistance", 10);
```

<a name="uo-set-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- find distance は Bridge.SetFindDistance を呼び出し、grabDelay は Bridge.SetGrabDelay を呼び出し、equipfordress は state を割り当てます。UseEquipForDress。これらは 3 つの個別の設定です。任意のプロパティに対する汎用セッターはありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Set("grabdelay", "250");
    return null;
}
```

<a name="uo-set-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 文字列値は最初に、fallback=0 を使用して TryStr2Int に変換されます。したがって、タイプミスにより、認識された設定に 0 が書き込まれる可能性があります。 Set 自身は物を探したり、服を着替えたりしません。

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
        UO.Set("equipfordress", 1);
        UO.Print(UO.FindDistance());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-set-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-set-uosetname-value--uosetstringinteger"></a>
#### `UO.Set(name, value)` — `UO.Set(String,Integer)`

**引数:** `name` (String), `value` (Integer/String)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Set`](JA-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoset).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindDistance`](JA-Runtime-Helpers-9#classicuogamemanagersclassicuoinjectionapibridgesetfinddistance): `bridge.SetFindDistance(value)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGrabDelay`](JA-Runtime-Helpers-9#classicuogamemanagersclassicuoinjectionapibridgesetgrabdelay): `bridge.SetGrabDelay(value)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void Set(string name, int value)

        {

            if (name.Equals("finddistance", StringComparison.OrdinalIgnoreCase))

            {

                bridge.SetFindDistance(value);

            }

            else if (name.Equals("grabdelay", StringComparison.OrdinalIgnoreCase))

            {

                bridge.SetGrabDelay(value);

            }

            else if (name.Equals("equipfordress", StringComparison.OrdinalIgnoreCase))

            {

                state.UseEquipForDress = value;

            }

        }
```

<a name="uo-set-uosetname-value--uosetstringstring"></a>
#### `UO.Set(name, value)` — `UO.Set(String,String)`

**引数:** `name` (String), `value` (Integer/String)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Set`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoset).
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](JA-Runtime-Helpers-F#injectionscriptruntimenumberconversionstrystr2int): `NumberConversions.TryStr2Int(valueStr, out var value)`.
- [`InjectionScript.Runtime.InjectionApiUO.Set`](JA-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoset): `Set(name, valueInt)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void Set(string name, string valueStr)

        {

            int valueInt = NumberConversions.TryStr2Int(valueStr, out var value) ? value : 0;

            Set(name, valueInt);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setdefault"></a>
## UO.SetDefault

[Українська](UO-Topic-profiles-configuration#uosetdefault) · [Русский](RU-UO-Topic-profiles-configuration#uosetdefault) · [English](EN-UO-Topic-profiles-configuration#uosetdefault) · [Deutsch](DE-UO-Topic-profiles-configuration#uosetdefault) · [Français](FR-UO-Topic-profiles-configuration#uosetdefault) · [Italiano](IT-UO-Topic-profiles-configuration#uosetdefault) · [Español](ES-UO-Topic-profiles-configuration#uosetdefault) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uosetdefault) · [日本語](JA-UO-Topic-profiles-configuration#uosetdefault) · [한국어](KO-UO-Topic-profiles-configuration#uosetdefault)

<a name="uo-setdefault-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.SetDefault(object? name, object? @object);
```

名前付きエイリアス serial を実行時状態で保存します。

<a name="uo-setdefault-引数"></a>
### 引数

- `name` — エイリアスをテキストとして名前付けし、大文字と小文字を区別してオブジェクト ディクショナリを処理します。
- `object` — Arg/GetObject を介したシリアル/エイリアス。名前、serialの順です。

<a name="uo-setdefault-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-setdefault-動作"></a>
### 動作

- ExecuteLegacyManualAlias は state.Objects.Set(Text(0),Arg(1)) を呼び出します。インタラクティブな選択肢はありません。 serial の存在は確認されていません。
- これはオブジェクト名を記録するものであり、プロファイルをリセットしたり、すべての設定をデフォルトに変更したりするものではありません。後続の呼び出しでは、エイリアスが再度解決されます。
- この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。 単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

<a name="uo-setdefault-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-setdefault-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.SetDefault");
UO.SetDefault("manualObject", UO.Self());
```

<a name="uo-setdefault-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 名前付きエイリアス serial を実行時状態で保存します。

```csharp
UO.SetDefault("manualObject", UO.Self());
```

<a name="uo-setdefault-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- ExecuteLegacyManualAlias は state.Objects.Set(Text(0),Arg(1)) を呼び出します。インタラクティブな選択肢はありません。 serial の存在は確認されていません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetDefault("manualBag", UO.Backpack());
    UO.Print(UO.GetSerial("manualBag"));
    return null;
}
```

<a name="uo-setdefault-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- これはオブジェクト名を記録するものであり、プロファイルをリセットしたり、すべての設定をデフォルトに変更したりするものではありません。後続の呼び出しでは、エイリアスが再度解決されます。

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
            UO.SetDefault("manualTarget", id);
            UO.Print(UO.GetName("manualTarget"));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setdefault-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-setdefault-uosetdefaultname-object--uosetdefaultanyany"></a>
#### `UO.SetDefault(name, object)` — `UO.SetDefault(Any,Any)`

**引数:** `name` (Any), `object` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-3).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](JA-Runtime-Helpers-7#injectionscriptruntimestateruntimedictionaryset): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](JA-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliastext): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](JA-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(1)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "setdefault":

                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-seteasyuo"></a>
## UO.SetEasyUO

[Українська](UO-Topic-profiles-configuration#uoseteasyuo) · [Русский](RU-UO-Topic-profiles-configuration#uoseteasyuo) · [English](EN-UO-Topic-profiles-configuration#uoseteasyuo) · [Deutsch](DE-UO-Topic-profiles-configuration#uoseteasyuo) · [Français](FR-UO-Topic-profiles-configuration#uoseteasyuo) · [Italiano](IT-UO-Topic-profiles-configuration#uoseteasyuo) · [Español](ES-UO-Topic-profiles-configuration#uoseteasyuo) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoseteasyuo) · [日本語](JA-UO-Topic-profiles-configuration#uoseteasyuo) · [한국어](KO-UO-Topic-profiles-configuration#uoseteasyuo)

<a name="uo-seteasyuo-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.SetEasyUO(object? number, object? value);
```

文字列値を Windows レジストリ EasyUO に書き込みます。

<a name="uo-seteasyuo-引数"></a>
### 引数

- `number` — int 値の番号。* プレフィックスのない double でフォーマットされます。
- `value` — テキスト経由 ToString;送信済みとして保存されます。

<a name="uo-seteasyuo-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-seteasyuo-動作"></a>
### 動作

- Windows では、書き込み権限、SetValue(decimalNumber,value,RegistryValueKind.string) を使用して HKCU\Software\EasyUO を開く/作成します。他の OS では、メッセージが表示されますが、記録されません。
- これは、現在のユーザーのレジストリ内の外部永続エントリであり、スコープ指定されたグローバル ランタイムやゲーム serial ではありません。この機能ではレジストリアクセスエラーは隠蔽されません。

<a name="uo-seteasyuo-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-seteasyuo-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.SetEasyUO");
UO.SetEasyUO(9001, "manual-example");
```

<a name="uo-seteasyuo-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 文字列値を Windows レジストリ EasyUO に書き込みます。

```csharp
UO.SetEasyUO(9001, "manual-example");
```

<a name="uo-seteasyuo-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Windows では、書き込み権限、SetValue(decimalNumber,value,RegistryValueKind.String) を使用して HKCU\Software\EasyUO を開く/作成します。他の OS では、メッセージが表示されますが、記録されません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetEasyUO(9001, "");
    return null;
}
```

<a name="uo-seteasyuo-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- これは、現在のユーザーのレジストリ内の外部永続エントリであり、スコープ指定されたグローバル ランタイムやゲーム serial ではありません。この機能ではレジストリアクセスエラーは隠蔽されません。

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
        UO.SetEasyUO(9001, "manual-example");
        UO.Print(UO.GetEasyUO(9001));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-seteasyuo-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-seteasyuo-uoseteasyuonumber-value--uoseteasyuoanyany"></a>
#### `UO.SetEasyUO(number, value)` — `UO.SetEasyUO(Any,Any)`

**引数:** `number` (Any), `value` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.SetEasyUO`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoseteasyuo).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetEasyUO`](JA-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeseteasyuo): `bridge.SetEasyUO(NumberConversions.ToInt(number), value.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(number)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](JA-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `value.ToString()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void SetEasyUO(InjectionValue number, InjectionValue value)

            => bridge.SetEasyUO(NumberConversions.ToInt(number), value.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setglobal"></a>
## UO.SetGlobal

## C# シグネチャ

```csharp
void UO.SetGlobal(object? name, object? value);
void UO.SetGlobal(object? globalRegion, object? varName, object? varValue);
```

### 動作と戻り値

SetGlobal と GetGlobal はすべてのスクリプト、プロファイル、Full Client/Client プロセスで共有されます。値は文字列で、存在しないキーは "N/A" です。キーは大文字と小文字を区別し、region 形式は region/name の組を使用します。Manager/Game Manager/CSharp/globals.json をプロセス間ロックで読み直し、再起動後も保持します。Shared 形式も同じ保存先です。

### 引数

- `globalRegion` — キー名と組み合わせる名前空間。
- `name` — 大文字と小文字を区別する共有キー名。
- `value` — 文字列として保存する値。
- `varName` — 大文字と小文字を区別する共有キー名。
- `varValue` — 文字列として保存する値。

各コードブロックは独立した完全な .csx です。例の serial、type、座標を置き換えてください。引数順序と C# の名前付き引数はシグネチャに従います。

### チャットコマンド

```text
#setglobal team.target 0x40001234
#set global team.message Привіт усім
```

### 完全な C# の例

各コードブロックは独立した完全な .csx です。例の serial、type、座標を置き換えてください。引数順序と C# の名前付き引数はシグネチャに従います。

### 1

```csharp
UO.SetGlobal("team.target", 0x40001234);
UO.Print(UO.GetGlobal("team.target"));
```

### 2

```csharp
UO.SetGlobal("team.message", "Привіт");
UO.Print(UO.GetGlobal("team.message"));
```

### 3

```csharp
UO.SetGlobal("team", "delay", "350");
UO.Print(Convert.ToString(UO.GetGlobal("team", "delay")));
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.SetGlobal("team.target", 0x40001234);
        api.Print(api.GetGlobal("team.target"));
    }
}
```

### 内部呼び出し

```text
CSharpGameApi.SetGlobal
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.RegisterClientApiCompatibility
  -> InjectionScript.Runtime.State.Globals.SetGlobal
```

```text
Globals -> SharedGlobalStore -> named mutex -> atomic JSON replacement
```

<a name="uo-setglobal-c-のシグネチャ"></a>
<a name="uo-setglobal-引数"></a>
<a name="uo-setglobal-戻り値"></a>
<a name="uo-setglobal-動作"></a>
<a name="uo-setglobal-単独で実行できる-c-スクリプト"></a>
<a name="uo-setglobal-簡単な例"></a>
<a name="uo-setglobal-1-setglobal---1---直接スクリプト"></a>
<a name="uo-setglobal-2-setglobal--2--スクリプト関数"></a>
<a name="uo-setglobal-3-setglobal---3---シナリオクラス"></a>
<a name="uo-setglobal-コマンドの実装"></a>
<a name="uo-setglobal-uosetglobalname-value--uosetglobalstringdecimal"></a>
<a name="uo-setglobal-uosetglobalname-value--uosetglobalstringinteger"></a>
<a name="uo-setglobal-uosetglobalname-value--uosetglobalstringstring"></a>
<a name="uo-setglobal-uosetglobalglobalregion-varname-varvalue--uosetglobalanyanyany"></a>

---

<a name="uo-setmulpath"></a>
## UO.SetMulPath

[Українська](UO-Topic-profiles-configuration#uosetmulpath) · [Русский](RU-UO-Topic-profiles-configuration#uosetmulpath) · [English](EN-UO-Topic-profiles-configuration#uosetmulpath) · [Deutsch](DE-UO-Topic-profiles-configuration#uosetmulpath) · [Français](FR-UO-Topic-profiles-configuration#uosetmulpath) · [Italiano](IT-UO-Topic-profiles-configuration#uosetmulpath) · [Español](ES-UO-Topic-profiles-configuration#uosetmulpath) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uosetmulpath) · [日本語](JA-UO-Topic-profiles-configuration#uosetmulpath) · [한국어](KO-UO-Topic-profiles-configuration#uosetmulpath)

<a name="uo-setmulpath-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.SetMulPath(object? pathValue);
```

実行時にパス文字列 mulPath を保存します。

<a name="uo-setmulpath-引数"></a>
### 引数

- `pathValue` — テキスト経由 ToString;送信済みとして保存されます。

<a name="uo-setmulpath-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-setmulpath-動作"></a>
### 動作

- mulPath = ToString または空の文字列を割り当てます。この機能では、ファイルは開かず、地図データは再ロードされず、パスの利用可能性もチェックされません。
- これは、現在のランタイムの互換性ストレージです。プロジェクトのプライベート mulPath/showZ にはコンシューマがありません。この変更によってアセットが再ロードされたり、高さの表示が変更されることはありません。

<a name="uo-setmulpath-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-setmulpath-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.SetMulPath");
UO.SetMulPath("C:\\Ultima Online");
```

<a name="uo-setmulpath-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 実行時にパス文字列 mulPath を保存します。

```csharp
UO.SetMulPath("C:\\Ultima Online");
```

<a name="uo-setmulpath-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- mulPath = ToString または空の文字列を割り当てます。この機能では、ファイルは開かず、地図データは再ロードされず、パスの利用可能性もチェックされません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetMulPath("");
    return null;
}
```

<a name="uo-setmulpath-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- これは、現在のランタイムの互換性ストレージです。プロジェクトのプライベート mulPath/showZ にはコンシューマがありません。この変更によってアセットが再ロードされたり、高さの表示が変更されることはありません。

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
        ApplyValue("C:\\Ultima Online");
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetMulPath(value);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setmulpath-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-setmulpath-uosetmulpathpathvalue--uosetmulpathany"></a>
#### `UO.SetMulPath(pathValue)` — `UO.SetMulPath(Any)`

**引数:** `pathValue` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.SetMulPath`](JA-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuosetmulpath).
- [`InjectionScript.Runtime.InjectionValue.ToString`](JA-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `pathValue.ToString()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void SetMulPath(InjectionValue pathValue) => mulPath = pathValue.ToString() ?? string.Empty;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
