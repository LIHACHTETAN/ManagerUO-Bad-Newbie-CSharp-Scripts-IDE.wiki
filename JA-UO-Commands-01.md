# UO コマンド 1

<a name="entry-api-uo-activatehandle"></a>

[Українська](UO-Commands-01#entry-api-uo-activatehandle) · [Русский](RU-UO-Commands-01#entry-api-uo-activatehandle) · [English](EN-UO-Commands-01#entry-api-uo-activatehandle) · [Deutsch](DE-UO-Commands-01#entry-api-uo-activatehandle) · [Français](FR-UO-Commands-01#entry-api-uo-activatehandle) · [Italiano](IT-UO-Commands-01#entry-api-uo-activatehandle) · [Español](ES-UO-Commands-01#entry-api-uo-activatehandle) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-activatehandle) · [日本語](JA-UO-Commands-01#entry-api-uo-activatehandle) · [한국어](KO-UO-Commands-01#entry-api-uo-activatehandle)

<a name="entry-api-uo-activatehandle-uoactivatehandle"></a>
## UO.ActivateHandle

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-activatehandle-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.ActivateHandle();
```

Windows/SDL に現在のクライアント ウィンドウを最前面に表示するよう要求します。引数や結果はありません。これはウィンドウ コマンドであり、アイテム、スキル、ターゲット アプリケーションではありません。実際のフォーカスはウィンドウ システムによって異なります。

<a name="entry-api-uo-activatehandle-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-activatehandle-戻り値"></a>
### 戻り値

`void`。この呼び出しはウィンドウのアクティブ化のみを要求します。ウィンドウ システムがそれをフォアグラウンドに持ってきたことを認識していません。

<a name="entry-api-uo-activatehandle-動作"></a>
### 動作

- クライアントは、SDL を介してゲーム ビュー ウィンドウを表示します。このコマンドは、ゲーム パケットを送信したり、ワールド内でアクションを実行したりしません。最小化されたウィンドウやウィンドウ システムの制限により、実際のフォーカスが妨げられる場合があります。
- RequireGameView には Client.Game が必要です。 ClassicUO グラフィックス ウィンドウが開いていない場合、ブリッジは InvalidOperationException をスローします。 SDL_RaiseWindow は、既存のウィンドウを上げることを要求します。フォーカスに関する決定はウィンドウ システムに委ねられます。

<a name="entry-api-uo-activatehandle-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-activatehandle-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.ActivateHandle");
UO.ActivateHandle();
```

<a name="entry-api-uo-activatehandle-1クライアント-ウィンドウを最前面に表示するように要求します---直接スクリプト"></a>
#### 1。クライアント ウィンドウを最前面に表示するように要求します。 - 直接スクリプト

**引数と実行の流れ：**

- クライアント ウィンドウを最前面に表示するように要求します。

```csharp
UO.ActivateHandle();
```

<a name="entry-api-uo-activatehandle-2ゲームに接続する前にウィンドウのフォーカスを要求しないでください---スクリプト機能"></a>
#### 2。ゲームに接続する前にウィンドウのフォーカスを要求しないでください。 - スクリプト機能

**引数と実行の流れ：**

- ゲームに接続する前にウィンドウのフォーカスを要求しないでください。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        UO.ActivateHandle();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-activatehandle-3ウィンドウ-アクションを再利用可能なプロシージャにラップします---スクリプトクラス"></a>
#### 3。ウィンドウ アクションを再利用可能なプロシージャにラップします。 - スクリプトクラス

**引数と実行の流れ：**

- ウィンドウ アクションを再利用可能なプロシージャにラップします。
- 補助プロシージャを通じてリクエストを実行します。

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
        RunAction();
        return null;
    }

    void RunAction()
    {
        UO.ActivateHandle();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-activatehandle-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-activatehandle-uoactivatehandle--uoactivatehandle"></a>
#### `UO.ActivateHandle()` — `UO.ActivateHandle()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ActivateHandle`](JA-Runtime-Helpers-2#helper-29cd54cec880ce23).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ActivateHandle`](JA-Runtime-Helpers-6#helper-6051ff22f14bcce9): `bridge.ActivateHandle()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void ActivateHandle() => bridge.ActivateHandle();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addchatuserignore"></a>

[Українська](UO-Commands-01#entry-api-uo-addchatuserignore) · [Русский](RU-UO-Commands-01#entry-api-uo-addchatuserignore) · [English](EN-UO-Commands-01#entry-api-uo-addchatuserignore) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addchatuserignore) · [Français](FR-UO-Commands-01#entry-api-uo-addchatuserignore) · [Italiano](IT-UO-Commands-01#entry-api-uo-addchatuserignore) · [Español](ES-UO-Commands-01#entry-api-uo-addchatuserignore) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addchatuserignore) · [日本語](JA-UO-Commands-01#entry-api-uo-addchatuserignore) · [한국어](KO-UO-Commands-01#entry-api-uo-addchatuserignore)

<a name="entry-api-uo-addchatuserignore-uoaddchatuserignore"></a>
## UO.AddChatUserIgnore

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-addchatuserignore-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.AddChatUserIgnore(object? userName);
```

送信者の名前をローカルのログ メッセージ フィルタリング リストに追加します。フィルターはこのクライアント上で動作し、サーバーにリクエストを送信しません。

<a name="entry-api-uo-addchatuserignore-引数"></a>
### 引数

- `userName` はログ送信者の名前です。空の値またはスペースが含まれる値は無視されます。エッジスペースが削除されます。

<a name="entry-api-uo-addchatuserignore-戻り値"></a>
### 戻り値

`void`。コマンドは正常な追加を返しません。

<a name="entry-api-uo-addchatuserignore-動作"></a>
### 動作

- 送信者名の比較では大文字と小文字は区別されません。一致する名前からのメッセージは、ローカル ログ フィルターによって隠されます。これはサーバー上のプレーヤーをブロックするものではありません。 `UO.ClearChatUserIgnore()` はローカルの名前リスト全体をクリアします。フィルタをクリアしても、すでに表示から除外されているレコードは復元されません。

<a name="entry-api-uo-addchatuserignore-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-addchatuserignore-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.AddChatUserIgnore");
UO.AddChatUserIgnore("ExampleVendor");
```

<a name="entry-api-uo-addchatuserignore-1現在のテナントでこの名前の新しいログ-エントリを非表示にします---直接スクリプト"></a>
#### 1。現在のテナントでこの名前の新しいログ エントリを非表示にします。 - 直接スクリプト

**引数と実行の流れ：**

- 現在のテナントでこの名前の新しいログ エントリを非表示にします。

```csharp
UO.AddChatUserIgnore("ExampleVendor");
```

<a name="entry-api-uo-addchatuserignore-2文字列変数を介して名前を渡します---スクリプト機能"></a>
#### 2。文字列変数を介して名前を渡します。 - スクリプト機能

**引数と実行の流れ：**

- 文字列変数を介して名前を渡します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var sender = "ExampleVendor";
    UO.AddChatUserIgnore(sender);
    return null;
}
```

<a name="entry-api-uo-addchatuserignore-3ローカル-フィルターに-2-つの名前を追加します呼び出しはサーバー上でそれらをブロックしません---スクリプトクラス"></a>
#### 3。ローカル フィルターに 2 つの名前を追加します。呼び出しはサーバー上でそれらをブロックしません。 - スクリプトクラス

**引数と実行の流れ：**

- ローカル フィルターに 2 つの名前を追加します。呼び出しはサーバー上でそれらをブロックしません。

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
        UO.AddChatUserIgnore("ExampleVendor");
        UO.AddChatUserIgnore("ExamplePlayer");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addchatuserignore-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-addchatuserignore-uoaddchatuserignoreusername--uoaddchatuserignoreany"></a>
#### `UO.AddChatUserIgnore(userName)` — `UO.AddChatUserIgnore(Any)`

**引数:** `userName` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-0#helper-09563d39850bb9de).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddChatUserIgnore`](JA-Runtime-Helpers-6#helper-6aed3108867cf0c8): `bridge.AddChatUserIgnore(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "addchatuserignore": bridge.AddChatUserIgnore(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-adddir"></a>

<a name="entry-api-uo-adddir-uoadddir"></a>
## UO.AddDir

[Українська](UO-Topic-movement#uo-adddir) · [Русский](RU-UO-Topic-movement#uo-adddir) · [English](EN-UO-Topic-movement#uo-adddir) · [Deutsch](DE-UO-Topic-movement#uo-adddir) · [Français](FR-UO-Topic-movement#uo-adddir) · [Italiano](IT-UO-Topic-movement#uo-adddir) · [Español](ES-UO-Topic-movement#uo-adddir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-adddir) · [日本語](JA-UO-Topic-movement#uo-adddir) · [한국어](KO-UO-Topic-movement#uo-adddir)

<a name="entry-api-uo-adddir-uo-adddir-c-のシグネチャ"></a>
<a name="entry-api-uo-adddir-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.AddDir(object? directions);
```

<a name="entry-api-uo-adddir-uo-adddir-引数"></a>
<a name="entry-api-uo-adddir-引数"></a>
### 引数

- `directions` は、従来のリストに保存されている文字列です。値の意味と形式は、それを使用する互換性のあるスクリプトによって異なります。

<a name="entry-api-uo-adddir-uo-adddir-戻り値"></a>
<a name="entry-api-uo-adddir-戻り値"></a>
### 戻り値

`void`。追記した内容は動作確認ではありません。

<a name="entry-api-uo-adddir-uo-adddir-動作"></a>
<a name="entry-api-uo-adddir-動作"></a>
### 動作

- 値は、現在の実行時状態のリスト `AddDir` に追加されます。呼び出し自体はモーション パケットを渡さず、キャラクターを動かしません。また、このリストを読み取るための文書化されたパブリック ゲッターもありません。

<a name="entry-api-uo-adddir-uo-adddir-単独で実行できる-c-スクリプト"></a>
<a name="entry-api-uo-adddir-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-adddir-uo-adddir-簡単な例"></a>
<a name="entry-api-uo-adddir-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.AddDir");
UO.AddDir("E");
```

<a name="entry-api-uo-adddir-uo-adddir-1キャラクターを移動せずに方向をレガシー互換エントリとして保存します---直接スクリプト"></a>
<a name="entry-api-uo-adddir-1キャラクターを移動せずに方向をレガシー互換エントリとして保存します---直接スクリプト"></a>
#### 1。キャラクターを移動せずに、方向をレガシー互換エントリとして保存します。 - 直接スクリプト

**引数と実行の流れ：**

- キャラクターを移動せずに、方向をレガシー互換エントリとして保存します。

```csharp
UO.AddDir("E");
```

<a name="entry-api-uo-adddir-uo-adddir-2変数の値を従来のリスト-adddir-に渡します---スクリプト機能"></a>
<a name="entry-api-uo-adddir-2変数の値を従来のリスト-adddir-に渡します---スクリプト機能"></a>
#### 2。変数の値を従来のリスト AddDir に渡します。 - スクリプト機能

**引数と実行の流れ：**

- 変数の値を従来のリスト AddDir に渡します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var directionEntry = "north-east";
    UO.AddDir(directionEntry);
    return null;
}
```

<a name="entry-api-uo-adddir-uo-adddir-3呼び出しごとにランタイム状態に別の文字列エントリが追加されます---スクリプトクラス"></a>
<a name="entry-api-uo-adddir-3呼び出しごとにランタイム状態に別の文字列エントリが追加されます---スクリプトクラス"></a>
#### 3。呼び出しごとに、ランタイム状態に別の文字列エントリが追加されます。 - スクリプトクラス

**引数と実行の流れ：**

- 呼び出しごとに、ランタイム状態に別の文字列エントリが追加されます。
- 補助プロシージャもモーション コマンドを送信しません。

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
        AddLegacyDirection("W");
        return null;
    }

    void AddLegacyDirection(dynamic entry)
    {
        UO.AddDir(entry);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-adddir-uo-adddir-コマンドの実装"></a>
<a name="entry-api-uo-adddir-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-adddir-uo-adddir-uoadddirdirections--uoadddirany"></a>
<a name="entry-api-uo-adddir-uoadddirdirections--uoadddirany"></a>
#### `UO.AddDir(directions)` — `UO.AddDir(Any)`

**引数:** `directions` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-6#helper-685bbe2236caf830).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](JA-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](JA-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-adddir-uo-addstep"></a>


<a name="entry-api-uo-addfigure"></a>

[Українська](UO-Commands-01#entry-api-uo-addfigure) · [Русский](RU-UO-Commands-01#entry-api-uo-addfigure) · [English](EN-UO-Commands-01#entry-api-uo-addfigure) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addfigure) · [Français](FR-UO-Commands-01#entry-api-uo-addfigure) · [Italiano](IT-UO-Commands-01#entry-api-uo-addfigure) · [Español](ES-UO-Commands-01#entry-api-uo-addfigure) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addfigure) · [日本語](JA-UO-Commands-01#entry-api-uo-addfigure) · [한국어](KO-UO-Commands-01#entry-api-uo-addfigure)

<a name="entry-api-uo-addfigure-uoaddfigure"></a>
## UO.AddFigure

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-addfigure-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.AddFigure(object? figure);
```

ClassicUO ワールドマップにローカル図を追加し、その ID を返します。数値はクライアント側に保存され、ゲームサーバーには通知されません。

<a name="entry-api-uo-addfigure-引数"></a>
### 引数

<a name="entry-api-uo-addfigure-戻り値"></a>
### 戻り値

`int` は加算された数値の正の ID です。 `0` は、図形データが正しくない場合、またはカードが追加を拒否した場合に返されます。受け取ったIDを`UO.UpdateFigure`または`UO.RemoveFigure`に転送します。

<a name="entry-api-uo-addfigure-動作"></a>
### 動作

- `WorldMapGump` のローカル図を作成します。線、楕円、長方形、方向矢印、テキストがサポートされています。 `fcWorld` 座標はマップの変換と縮尺に従います。 `fcScreen` はマップ ウィンドウを基準にして測定されます。選択したファセットの形状が表示されます。

配列形式: `[kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text]`。 `kind`: `0` 線、`1` 楕円、`2` 長方形、`3` 方向矢印、`4` テキスト。 `coord`: `0` world、`1` 画面。 `color` は、Delphi `TColor` (`0x00BBGGRR`) バイトオーダーを使用します。ワールド座標と `x2=0,y2=0` を含む矢印の場合、開始点は現在のキャラクターです。互換性のために、歴史的な `brushColor` および `brushStyle` が採用されています。ビジュアル シェーディングは、Delphi との完全な一致を保証するものではありません。

Figure は、削除またはパージされるか、プロセスが終了するまで、クライアント コレクションに残ります。ファセットを変更すると、別のファセットに属する図形が非表示になるだけです。
- 少なくとも 9 フィールドが受け入れられます。 worldNum がない場合は、現在のカードが使用されます。テキストがない場合は、空の文字列が取得されます。種類は 0..4、座標 - 0..1 に限定されます。他の意味は 0 になります。負の worldNum を指定すると、どのファセットでも表示できます。 ID カウンターは SetBadNewbieMapFigure がチェックされる前にインクリメントされるため、拒否されたピースは ID にギャップを残す可能性があります。 WorldMapGump 静的コレクションが進行中です。 1 つのマネージャーの通常のスクリプトは、共通の永続的なランタイム状態を使用します。
- brushColor と brushStyle はエントリに保存されますが、現在のレンダラはそれらを使用しません。線と長方形は輪郭として描画されます。楕円は 32 セグメントで構成されます。テキスト署名は kind=4; の場合にのみ描画されます。他の種類では出力されません。 color は、アウトラインを COLORREF 0x00BBGGRR の形式で指定します。

<a name="entry-api-uo-addfigure-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-addfigure-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.AddFigure(new object?[] { 0, 0, UO.X(), UO.Y(), UO.X() + 3, UO.Y(), 0, 0, 255 });
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-addfigure-1ゲームマップ上の四角形の赤い輪郭---直接スクリプト"></a>
#### 1。ゲームマップ上の四角形の赤い輪郭 - 直接スクリプト

**引数と実行の流れ：**

- kind=2 は赤い輪郭を描きます。値「Area」を持つテキストフィールドは保存されますが、この種類のラベルは描画されません。テキスト出力は kind=4 です。

```csharp
dynamic[] fig = new dynamic[checked((int)(11) + 1)];
fig[0] = 2;
fig[1] = 0;
fig[2] = UO.GetX("self")-3;
fig[3] = UO.GetY("self")-3;
fig[4] = UO.GetX("self")+3;
fig[5] = UO.GetY("self")+3;
fig[6] = 0;
fig[7] = 1;
fig[8] = 255;
fig[9] = UO.WorldNum();
fig[10] = "Area";
var figureId = UO.AddFigure(fig);
```

<a name="entry-api-uo-addfigure-2キャラクターからゲームマップ上の点への矢印---スクリプト関数"></a>
#### 2。キャラクターからゲームマップ上の点への矢印 - スクリプト関数

**引数と実行の流れ：**

- world 座標と x2=0,y2=0 を使用すると、矢印の原点は描画時のキャラクターの位置から取得されます。 kind=3 の値が East のテキストは出力されません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] dirFig = new dynamic[checked((int)(11) + 1)];
    dirFig[0] = 3;
    dirFig[1] = 0;
    dirFig[2] = UO.GetX("self") + 10;
    dirFig[3] = UO.GetY("self");
    dirFig[4] = 0;
    dirFig[5] = 0;
    dirFig[6] = 0;
    dirFig[7] = 1;
    dirFig[8] = 65280;
    dirFig[9] = UO.WorldNum();
    dirFig[10] = "East";
    var arrowId = UO.AddFigure(dirFig);
    return null;
}
```

<a name="entry-api-uo-addfigure-3現在のファセットの-2-点の間に青い線を作成します---スクリプトクラス"></a>
#### 3。現在のファセットの 2 点の間に青い線を作成します。 - スクリプトクラス

**引数と実行の流れ：**

- 現在のファセットの 2 点の間に青い線を作成します。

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
        dynamic[] lineFig = new dynamic[checked((int)(11) + 1)];
        lineFig[0] = 0;
        lineFig[1] = 0;
        lineFig[2] = UO.GetX("self");
        lineFig[3] = UO.GetY("self");
        lineFig[4] = UO.GetX("self") + 8;
        lineFig[5] = UO.GetY("self");
        lineFig[6] = 0;
        lineFig[7] = 1;
        lineFig[8] = 16711680;
        lineFig[9] = UO.WorldNum();
        lineFig[10] = "";
        var lineId = UO.AddFigure(lineFig);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addfigure-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-addfigure-uoaddfigurefigure--uoaddfigureany"></a>
#### `UO.AddFigure(figure)` — `UO.AddFigure(Any)`

**引数:** `figure` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-9#helper-94fcaa9dd57afb0a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::TryMapFigureArg`](JA-Runtime-Helpers-3#helper-35cf24539e81de11): `TryMapFigureArg(0, out int[] figure, out string figureText)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMapFigure`](JA-Runtime-Helpers-7#helper-75867d3798246055): `bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::SerializeMapFigure`](JA-Runtime-Helpers-8#helper-82885928c6e118ce): `SerializeMapFigure(figure, figureText)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "addfigure":

                {

                    if (!TryMapFigureArg(0, out int[] figure, out string figureText))

                        return InjectionValue.Zero;

                    int id = state.NextMapFigureId++;

                    if (bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText) == 0)

                        return InjectionValue.Zero;

                    state.MapFigures[id] = SerializeMapFigure(figure, figureText);

                    return new InjectionValue(id);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addfindlist"></a>

[Українська](UO-Commands-01#entry-api-uo-addfindlist) · [Русский](RU-UO-Commands-01#entry-api-uo-addfindlist) · [English](EN-UO-Commands-01#entry-api-uo-addfindlist) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addfindlist) · [Français](FR-UO-Commands-01#entry-api-uo-addfindlist) · [Italiano](IT-UO-Commands-01#entry-api-uo-addfindlist) · [Español](ES-UO-Commands-01#entry-api-uo-addfindlist) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addfindlist) · [日本語](JA-UO-Commands-01#entry-api-uo-addfindlist) · [한국어](KO-UO-Commands-01#entry-api-uo-addfindlist)

<a name="entry-api-uo-addfindlist-uoaddfindlist"></a>
## UO.AddFindList

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-addfindlist-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.AddFindList(object? list, object? @type);
void UO.AddFindList(object? list, object? @type, object? color);
```

ルール type/hue を UO.FindList の名前付きセットに追加します。このセットでは、複数のタイプのオブジェクトまたはモバイルを繰り返し検索し、追加順にタイプの優先順位を設定できます。

<a name="entry-api-uo-addfindlist-引数"></a>
### 引数

- `list` — ルールセットの名前 (例: 「loot」)。 | を付けずに文字列を渡します。この文字はレコード内の区切り文字として使用されます。名前では大文字と小文字は区別されません。これは、serial コンテナーや見つかったアイテムの配列ではありません。
- `type` - アイテムのグラフィック/type または body mobile、その serial ではありません。通常は int 0..65535 (0x0EED を含む) -1 または 0xFFFF は、検索時に任意の type を意味します。エントリごとに 1 つの値を指定します。いくつかのタイプは個別の呼び出しによって追加されます。
- `color` — RGB ではなく、オブジェクト/ボディの色相。 int 0..65535; 0 - 通常の hue 0、-1 または 0xFFFF - 任意。 AddFindList では、色をスキップすることは検索時に任意の hue を意味します。

<a name="entry-api-uo-addfindlist-戻り値"></a>
### 戻り値

void: 戻り値はありません。呼び出しを変数に割り当てたり、true/1 でテストしたりしないでください。定義の状態は推測できます UO.InfoFindList();検索自体は、UO.FindList() 経由で個別に起動されます。

<a name="entry-api-uo-addfindlist-動作"></a>
### 動作

- 定義は、指定されたスクリプト ランタイムの状態になります。独立した他のランタイムには独自のセットがあります。 IDE ウィンドウを閉じても、これらのルールはクリアされません。これは設定ファイルやグローバル ゲーム オブジェクトのリストではありません。
- AddFindList はエントリを最後に追加します。繰り返しは削除されません。キットを再プロビジョニングするには、まず ClearFindList("name") を呼び出します。定義を変更しても、すでに受信したFindItem/FindCount/GetFoundItemsはクリアされません。
- レコードにはテキスト フィールドが保存されます。数値リテラル 0x0EED は「3821」として保存され、文字列「0x0EED」は「0x0EED」として保存されます。検索では両方のオプションが数値に変換され、DeleteFindList は保存されたテキストを比較します。追加時も削除時も同じフォームを使用してください。
- FindList の不明な名前は空の登録セットではありません。エンジンはそれを数値型のリストとして解析しようとします。数値以外の名前を使用すると、変換エラーが発生します。最後のエントリを削除した後、その名前を検索する前に新しいセットを作成してください。
- 引数はすぐに保存されます。数値 type/hue チェックは FindList で実行されます。 AddFindList は、アイテムを検索したり、運んだり、serial を Ignore に追加したりしません。

<a name="entry-api-uo-addfindlist-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-addfindlist-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.AddFindList");
UO.AddFindList("simple_loot", 0x0EED);
```

<a name="entry-api-uo-addfindlist-1独自の戦利品セットを準備して結果を取得---直接スクリプト"></a>
#### 1。独自の戦利品セットを準備して結果を取得 - 直接スクリプト

**引数と実行の流れ：**

- 0x0EED はゴールド、0x0F7A はセットの 2 番目の graphic です。他のサーバー データの場合は、グラフィックを置き換えます。完全な BuildLoot 手順は上記に記載されています。
- FindCount(item) は、特定のスタックのユニット数を読み取ります。 GetFoundItems には個別の serial が含まれています。この例では転送は実行されません。

```csharp
BuildLoot();
var first = UO.FindList("loot", "ground", 2, -1, false, 5, false);
if (Truth(first == ""))
{
    UO.Print("No matching loot nearby");
    return null;
}
var items = UO.GetFoundItems();
foreach (var item in items)
{
    UO.Print(UO.GetName(item) + " | stack: " + Convert.ToString(UO.FindCount(item)));
}

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addfindlist-2バックパックの中から希望の色のアイテムだけを検索---スクリプト機能"></a>
#### 2。バックパックの中から希望の色のアイテムだけを検索 - スクリプト機能

**引数と実行の流れ：**

- 0x0044 フィルター hue;これはserialではありません。 backpack はバックパックの直接の中身を検索します。 AddObject は、選択したオブジェクトをこのランタイムに名前を付けて保存します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearFindList("colored");
    UO.AddFindList("colored", 0x0EED, 0x0044);
    var first = UO.FindList("colored", "backpack");
    if (Truth(first != ""))
    {
        UO.AddObject("colored_item", first);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addfindlist-3体型と複数の悪名---スクリプトクラス"></a>
#### 3。体型と複数の悪名 - スクリプトクラス

**引数と実行の流れ：**

- 各エントリで、欠落している色はいずれかの hue を意味します。 「5|6」行では 2 つの悪名コードが許可されます。このフィルターでは通常のアイテムが除外されます。検索は Follow を攻撃したり起動したりしません。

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
        UO.ClearFindList("watch");
        UO.AddFindList("watch", 0x0190);
        UO.AddFindList("watch", 0x0191);
        var nearby = UO.FindList("watch", "ground", 12, "5|6", true, 10);
        if (Truth(nearby != ""))
        {
            UO.AddObject("watched_mobile", nearby);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addfindlist-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-addfindlist-uoaddfindlistlist-type--uoaddfindlistanyany"></a>
#### `UO.AddFindList(list, type)` — `UO.AddFindList(Any,Any)`

**引数:** `list` (Any), `type` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-B#helper-b41c58a2edb04908).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](JA-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](JA-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<a name="entry-api-uo-addfindlist-uoaddfindlistlist-type-color--uoaddfindlistanyanyany"></a>
#### `UO.AddFindList(list, type, color)` — `UO.AddFindList(Any,Any,Any)`

**引数:** `list` (Any), `type` (Any), `color` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-B#helper-b41c58a2edb04908).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](JA-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](JA-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addgate"></a>

[Українська](UO-Commands-01#entry-api-uo-addgate) · [Русский](RU-UO-Commands-01#entry-api-uo-addgate) · [English](EN-UO-Commands-01#entry-api-uo-addgate) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addgate) · [Français](FR-UO-Commands-01#entry-api-uo-addgate) · [Italiano](IT-UO-Commands-01#entry-api-uo-addgate) · [Español](ES-UO-Commands-01#entry-api-uo-addgate) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addgate) · [日本語](JA-UO-Commands-01#entry-api-uo-addgate) · [한국어](KO-UO-Commands-01#entry-api-uo-addgate)

<a name="entry-api-uo-addgate-uoaddgate"></a>
## UO.AddGate

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-addgate-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.AddGate(object? bookSerial);
```

<a name="entry-api-uo-addgate-引数"></a>
### 引数

- `bookSerial` は、互換性のあるスクリプトがレガシー リスト エントリとして保存する識別子の値です。現在の実行時、値は文字列にシリアル化されます。このコマンドは、ワールド内のオブジェクトの存在をチェックしません。

<a name="entry-api-uo-addgate-戻り値"></a>
### 戻り値

`void`。チームは、この本の入手可能性やゲーム ポータルの作成については確認していません。

<a name="entry-api-uo-addgate-動作"></a>
### 動作

- 値は、現在の実行時状態のリスト `AddGate` に追加されます。 ClassicUO では、この互換性リストはゲーム アクションをトリガーせず、読み取るための文書化されたパブリック ゲッターもありません。

<a name="entry-api-uo-addgate-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-addgate-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.AddGate");
UO.AddGate("0x40012345");
```

<a name="entry-api-uo-addgate-1ゲートを開かずにidをレガシーデータとして保存します---直接スクリプト"></a>
#### 1。ゲートを開かずにIDをレガシーデータとして保存します。 - 直接スクリプト

**引数と実行の流れ：**

- ゲートを開かずにIDをレガシーデータとして保存します。

```csharp
UO.AddGate("0x40012345");
```

<a name="entry-api-uo-addgate-2互換性のあるスクリプトに渡された文字列の値を使用します---スクリプト機能"></a>
#### 2。互換性のあるスクリプトに渡された文字列の値を使用します。 - スクリプト機能

**引数と実行の流れ：**

- 互換性のあるスクリプトに渡された文字列の値を使用します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bookSerial = "0x40012345";
    UO.AddGate(bookSerial);
    return null;
}
```

<a name="entry-api-uo-addgate-3値をランタイムリスト-addgate-に書き込みます---スクリプトクラス"></a>
#### 3。値をランタイムリスト AddGate に書き込みます。 - スクリプトクラス

**引数と実行の流れ：**

- 値をランタイムリスト AddGate に書き込みます。
- この呼び出しでは互換性データが保存されます。彼は世界中でその本を使いません。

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
        RememberGateBook("0x40012345");
        return null;
    }

    void RememberGateBook(dynamic bookSerial)
    {
        UO.AddGate(bookSerial);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addgate-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-addgate-uoaddgatebookserial--uoaddgateany"></a>
#### `UO.AddGate(bookSerial)` — `UO.AddGate(Any)`

**引数:** `bookSerial` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-1#helper-1114d0aca126fde8).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](JA-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](JA-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addgumpignorebyid"></a>

[Українська](UO-Commands-01#entry-api-uo-addgumpignorebyid) · [Русский](RU-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [English](EN-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [Français](FR-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [Italiano](IT-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [Español](ES-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [日本語](JA-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [한국어](KO-UO-Commands-01#entry-api-uo-addgumpignorebyid)

<a name="entry-api-uo-addgumpignorebyid-uoaddgumpignorebyid"></a>
## UO.AddGumpIgnoreByID

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-addgumpignorebyid-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.AddGumpIgnoreByID(object? id);
```

`UO.GetGumpInfo` によって使用されるローカル例外リストに数値 ID ガンプを追加します。

<a name="entry-api-uo-addgumpignorebyid-引数"></a>
### 引数

- `id` は、`UO.GetGumpInfo` を返す数値 ID ガンプです。

<a name="entry-api-uo-addgumpignorebyid-戻り値"></a>
### 戻り値

`void`。 ID を追加してもウィンドウは閉じられず、サーバーがウィンドウを処理したことも確認されません。

<a name="entry-api-uo-addgumpignorebyid-動作"></a>
### 動作

<a name="entry-api-uo-addgumpignorebyid-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-addgumpignorebyid-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.AddGumpIgnoreByID");
UO.AddGumpIgnoreByID(123);
```

<a name="entry-api-uo-addgumpignorebyid-1-uogetgumpinfoの結果からid-123でガンプを解消します---直接スクリプト"></a>
#### 1。 UO.GetGumpInfoの結果からID 123でガンプを解消します。 - 直接スクリプト

**引数と実行の流れ：**

- UO.GetGumpInfoの結果からID 123でガンプを解消します。

```csharp
UO.AddGumpIgnoreByID(123);
```

<a name="entry-api-uo-addgumpignorebyid-2例外をスローする前にid-を変数に格納します---スクリプト機能"></a>
#### 2。例外をスローする前に、ID を変数に格納します。 - スクリプト機能

**引数と実行の流れ：**

- 例外をスローする前に、ID を変数に格納します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ignoredId = 123;
    UO.AddGumpIgnoreByID(ignoredId);
    return null;
}
```

<a name="entry-api-uo-addgumpignorebyid-3-id-を追加します各例外は-getgumpinfo-に影響します---スクリプトクラス"></a>
#### 3。 ID を追加します。各例外は GetGumpInfo に影響します。 - スクリプトクラス

**引数と実行の流れ：**

- ID を追加します。各例外は GetGumpInfo に影響します。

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
        UO.AddGumpIgnoreByID(123);
        UO.AddGumpIgnoreByID(456);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addgumpignorebyid-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-addgumpignorebyid-uoaddgumpignorebyidid--uoaddgumpignorebyidany"></a>
#### `UO.AddGumpIgnoreByID(id)` — `UO.AddGumpIgnoreByID(Any)`

**引数:** `id` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-2#helper-2a3188f0d83c8372).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "addgumpignorebyid": state.IgnoredGumpIds.Add(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addgumpignorebyserial"></a>

[Українська](UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [Русский](RU-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [English](EN-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [Français](FR-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [Italiano](IT-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [Español](ES-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [日本語](JA-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [한국어](KO-UO-Commands-01#entry-api-uo-addgumpignorebyserial)

<a name="entry-api-uo-addgumpignorebyserial-uoaddgumpignorebyserial"></a>
## UO.AddGumpIgnoreBySerial

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-addgumpignorebyserial-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.AddGumpIgnoreBySerial(object? serial);
```

`UO.GetGumpInfo` によって使用されるローカル例外リストに serial ガンプを追加します。

<a name="entry-api-uo-addgumpignorebyserial-引数"></a>
### 引数

- `serial` は、`UO.GetGumpInfo` を返す数値 serial ガンプです。

<a name="entry-api-uo-addgumpignorebyserial-戻り値"></a>
### 戻り値

`void`。 serial を追加してもウィンドウは閉じられず、サーバーがウィンドウを処理したことも確認されません。

<a name="entry-api-uo-addgumpignorebyserial-動作"></a>
### 動作

<a name="entry-api-uo-addgumpignorebyserial-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-addgumpignorebyserial-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.AddGumpIgnoreBySerial");
UO.AddGumpIgnoreBySerial(1073741824);
```

<a name="entry-api-uo-addgumpignorebyserial-1結果-uogetgumpinfo-から-serial-1073741824-でガンプを除去します---直接スクリプト"></a>
#### 1。結果 UO.GetGumpInfo から serial 1073741824 でガンプを除去します。 - 直接スクリプト

**引数と実行の流れ：**

- 結果 UO.GetGumpInfo から serial 1073741824 でガンプを除去します。

```csharp
UO.AddGumpIgnoreBySerial(1073741824);
```

<a name="entry-api-uo-addgumpignorebyserial-2変数からserialを渡します---スクリプト機能"></a>
#### 2。変数からserialを渡します。 - スクリプト機能

**引数と実行の流れ：**

- 変数からserialを渡します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ignoredSerial = 1073741824;
    UO.AddGumpIgnoreBySerial(ignoredSerial);
    return null;
}
```

<a name="entry-api-uo-addgumpignorebyserial-3-getgumpinfo-の出力から-2-つの-serial-ガンプを除去します---スクリプトクラス"></a>
#### 3。 GetGumpInfo の出力から 2 つの serial ガンプを除去します。 - スクリプトクラス

**引数と実行の流れ：**

- GetGumpInfo の出力から 2 つの serial ガンプを除去します。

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
        UO.AddGumpIgnoreBySerial(1073741824);
        UO.AddGumpIgnoreBySerial(1073741825);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addgumpignorebyserial-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-addgumpignorebyserial-uoaddgumpignorebyserialserial--uoaddgumpignorebyserialany"></a>
#### `UO.AddGumpIgnoreBySerial(serial)` — `UO.AddGumpIgnoreBySerial(Any)`

**引数:** `serial` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-7#helper-7f1675c567b2c112).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "addgumpignorebyserial": state.IgnoredGumpSerials.Add(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addignorelist"></a>

[Українська](UO-Commands-01#entry-api-uo-addignorelist) · [Русский](RU-UO-Commands-01#entry-api-uo-addignorelist) · [English](EN-UO-Commands-01#entry-api-uo-addignorelist) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addignorelist) · [Français](FR-UO-Commands-01#entry-api-uo-addignorelist) · [Italiano](IT-UO-Commands-01#entry-api-uo-addignorelist) · [Español](ES-UO-Commands-01#entry-api-uo-addignorelist) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addignorelist) · [日本語](JA-UO-Commands-01#entry-api-uo-addignorelist) · [한국어](KO-UO-Commands-01#entry-api-uo-addignorelist)

<a name="entry-api-uo-addignorelist-uoaddignorelist"></a>
## UO.AddIgnoreList

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-addignorelist-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.AddIgnoreList(object? list, object? @type);
void UO.AddIgnoreList(object? list, object? @type, object? color);
```

検索時にスキップする必要があるものの名​​前付きセットを準備します。たとえば、金を選択しない、または特定の色のものを選択しないでください。ルールは type と hue によって指定されるため、後で出現するオブジェクトを含むすべての適切なオブジェクトに適用されます。設定後、SelectIgnoreList経由でダイヤルできるようにしてください。

<a name="entry-api-uo-addignorelist-引数"></a>
### 引数

- `list` — 空ではない任意の名前、たとえば「loot_skip」。名前では大文字と小文字は区別されません。これはアイテムの名前ではなく、serial コンテナの名前でも、FindList の名前でもありません。
- `type` - アイテムのグラフィック/type または body mobile。たとえば、0x0EED は金、0x0191 は女性の人体です。数値または数値文字列 ("0x0EED"、"3821"); -1/その他のネガティブ/0xFFFF - 任意のtype。 65535 より大きい値は許可されません。複数の type の場合は、複数のルールを追加します。
- `color` - 色相: 0 - 無色のみ、0x0044 - 正確な色の例。陰性または 0xFFFF - 任意。 65535 より大きい値は許可されません。 [追加] のデフォルトは 1 です。 1 つのルール内の Type と hue は AND 条件で接続されます。異なるルール - または。

<a name="entry-api-uo-addignorelist-戻り値"></a>
### 戻り値

void - 値なし。 var result = およびチェック =true を使用せずに、別の行で使用します。このコマンドはローカル フィルターを変更します。アイテムの数を返さず、サーバーに何も送信しません。

<a name="entry-api-uo-addignorelist-動作"></a>
### 動作

- 現在選択されているリストに関係なく、FIRST 引数で指定されたリストに追加します。数値的に同一のペアが繰り返される場合、重複することはありません。
- 名前付きリストにはルール graphic/type + hue が含まれ、通常の Ignore には特定の serial が含まれます。これらは異なるフィルタです。検索でサポートされている場合は結合されます。オブジェクトは引き続き表示され、UseObject/MoveItem から直接アクセスできます。これはHide や行為の禁止ではありません。
- リスト名では大文字と小文字が区別されません。エッジスペースが削除されます。 1 つの名前付きリストがアクティブで、初期状態はデフォルトです。 AddIgnoreList は自動的に選択しません。 SelectIgnoreList("") は、指定されたフィルターのみを無効にします。
- このルールは、追加後にアップロードされたアイテムを含む、新しい検索に適用されます。すでに受信した配列と前の結果 FindCount は、新たな検索が行われるまで再計算されません。すべてを除外する場合を除き、ルール -1、-1 を含むリストを選択しないでください。
- フィルターでは、FindType/FindTypeEx/FindTypesArrayEx、FindList、FindAtCoord、FindNotoriety、Count/CountEx、および拡張選択GetMobiles、GetWorldItems、UseType、 WaitTarget、Attack/AttackNearest/FindMan。 includeIgnored=true を指定すると、serial と type/hue の両方がバイパスされます。引数のない完全な列挙型 GetContent/GetEquipment、GetWorldItems()、および口頭の FindMobile(human,near,...) は、これらのルールを使用しません。
- GetIgnoreList は、明示的に追加された serial のみを返します。名前付きリストの行はこの配列には含まれません。 IgnoreReset は serial フィルター全体をクリアし、IgnoreOff(serial) は 1 つの serial 例外を削除します。名前付きルールは保持されます。引数なしの ClearIgnoreList() は両方のビューをクリアします。
- この状態は、クライアント プロファイル スクリプトの一般的な状態に属します。この変更は、この状態の他のスクリプトに影響します。設定は保存されたスナップショットに含まれます。ルールを変更した後、別のスクリプトは以前に取得したスナップショットを使用して検索を実行できます。次の検索では更新が表示されます。

<a name="entry-api-uo-addignorelist-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-addignorelist-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.AddIgnoreList");
UO.AddIgnoreList("simple_skip", 0x0EED);
```

<a name="entry-api-uo-addignorelist-1地面を探索するときにすべての金スタックをスキップ---直接スクリプト"></a>
#### 1。地面を探索するときにすべての金スタックをスキップ - 直接スクリプト

**引数と実行の流れ：**

- loot_skip — 名前を設定します。欠落している色は、いずれかの hue を意味します。 FindType は 16 進文字列 ID または空の文字列を返します。ここでは結果は next_loot に保存され、アイテムは移動されません。土地を探すとmobileも見つかります。

```csharp
UO.AddIgnoreList("loot_skip", 0x0EED);
UO.SelectIgnoreList("loot_skip");
var item = UO.FindType(-1, -1, "ground");
if (Truth(item == ""))
{
    UO.Print("No unignored ground object found");
    return null;
}
UO.AddObject("next_loot", item);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addignorelist-2ローブの-1-色だけを除外する---スクリプト関数"></a>
#### 2。ローブの 1 色だけを除外する - スクリプト関数

**引数と実行の流れ：**

- 0x1F03 - graphic ローブ; 0x0044 は保護色の例です。別のhueのロブ検索が可能です。これは、既知の ID による直接の MoveItem からではなく、フィルター検索による選択からの保護です。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddIgnoreList("keep_colored", 0x1F03, 0x0044);
    UO.SelectIgnoreList("keep_colored");
    var robe = UO.FindType(0x1F03, -1, "backpack");
    if (Truth(robe != ""))
    {
        UO.AddObject("candidate_robe", robe);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addignorelist-3-2-つの独立したセットを作成しその-1-つであるスクリプト-クラスを含めます"></a>
#### 3。 2 つの独立したセットを作成し、その 1 つであるスクリプト クラスを含めます。

**引数と実行の流れ：**

- ルールは両方のリストに保存されます。ゴールドとローブの両方を同時に除外するには、両方の type を同じリストに追加します。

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
        UO.AddIgnoreList("skip_gold", 0x0EED);
        UO.AddIgnoreList("skip_robes", 0x1F03);
        UO.SelectIgnoreList("skip_gold");
        UO.SelectIgnoreList("skip_robes");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addignorelist-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-addignorelist-uoaddignorelistlist-type--uoaddignorelistanyany"></a>
#### `UO.AddIgnoreList(list, type)` — `UO.AddIgnoreList(Any,Any)`

**引数:** `list` (Any), `type` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-5#helper-5c50aff578bce349).
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Add`](JA-Runtime-Helpers-5#helper-5ac2f359660a5324): `state.IgnoreTypeLists.Add(Text(0), ResolveType(arguments[1]), arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](JA-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[2])`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "addignorelist":

                    state.IgnoreTypeLists.Add(Text(0), ResolveType(arguments[1]),

                        arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : -1);

                    break;
```

<a name="entry-api-uo-addignorelist-uoaddignorelistlist-type-color--uoaddignorelistanyanyany"></a>
#### `UO.AddIgnoreList(list, type, color)` — `UO.AddIgnoreList(Any,Any,Any)`

**引数:** `list` (Any), `type` (Any), `color` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-5#helper-5c50aff578bce349).
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Add`](JA-Runtime-Helpers-5#helper-5ac2f359660a5324): `state.IgnoreTypeLists.Add(Text(0), ResolveType(arguments[1]), arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](JA-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[2])`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "addignorelist":

                    state.IgnoreTypeLists.Add(Text(0), ResolveType(arguments[1]),

                        arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : -1);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addjournalignore"></a>

[Українська](UO-Commands-01#entry-api-uo-addjournalignore) · [Русский](RU-UO-Commands-01#entry-api-uo-addjournalignore) · [English](EN-UO-Commands-01#entry-api-uo-addjournalignore) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addjournalignore) · [Français](FR-UO-Commands-01#entry-api-uo-addjournalignore) · [Italiano](IT-UO-Commands-01#entry-api-uo-addjournalignore) · [Español](ES-UO-Commands-01#entry-api-uo-addjournalignore) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addjournalignore) · [日本語](JA-UO-Commands-01#entry-api-uo-addjournalignore) · [한국어](KO-UO-Commands-01#entry-api-uo-addjournalignore)

<a name="entry-api-uo-addjournalignore-uoaddjournalignore"></a>
## UO.AddJournalIgnore

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-addjournalignore-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.AddJournalIgnore(object? str);
```

ClassicUO ゲーム ログ エントリ用のローカル テキスト フィルターを追加します。

<a name="entry-api-uo-addjournalignore-引数"></a>
### 引数

- `str` - 日記エントリのテキスト内で検索する空ではないテキストの断片。

<a name="entry-api-uo-addjournalignore-戻り値"></a>
### 戻り値

`void`。このコマンドは一致の数を返しません。

<a name="entry-api-uo-addjournalignore-動作"></a>
### 動作

- テキストの端が切れています。空行は追加されません。レコードをチェックするとき、部分文字列の検索は大文字と小文字を区別せずに実行されます。一致したエントリはクライアント ログ内でローカルに隠されます。サーバーはフィルターを受信しません。 `UO.ClearJournalIgnore()` は、追加されたすべてのテキストフィルターをクリアします。すでに表示されているエントリは、消去しても復元されません。

<a name="entry-api-uo-addjournalignore-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-addjournalignore-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.AddJournalIgnore");
UO.AddJournalIgnore("You see");
```

<a name="entry-api-uo-addjournalignore-1このフレーズを含む新しい投稿を非表示にします---直接スクリプト"></a>
#### 1。このフレーズを含む新しい投稿を非表示にします。 - 直接スクリプト

**引数と実行の流れ：**

- このフレーズを含む新しい投稿を非表示にします。

```csharp
UO.AddJournalIgnore("You see");
```

<a name="entry-api-uo-addjournalignore-2フィルターは大文字と小文字を区別しない部分文字列を検索します---スクリプト機能"></a>
#### 2。フィルターは、大文字と小文字を区別しない部分文字列を検索します。 - スクリプト機能

**引数と実行の流れ：**

- フィルターは、大文字と小文字を区別しない部分文字列を検索します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var phrase = "vendor";
    UO.AddJournalIgnore(phrase);
    return null;
}
```

<a name="entry-api-uo-addjournalignore-3複数の呼び出しでは独立したテキスト-フィルターが追加されます---スクリプトクラス"></a>
#### 3。複数の呼び出しでは、独立したテキスト フィルターが追加されます。 - スクリプトクラス

**引数と実行の流れ：**

- 複数の呼び出しでは、独立したテキスト フィルターが追加されます。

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
        UO.AddJournalIgnore("You see");
        UO.AddJournalIgnore("vendor");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addjournalignore-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-addjournalignore-uoaddjournalignorestr--uoaddjournalignoreany"></a>
#### `UO.AddJournalIgnore(str)` — `UO.AddJournalIgnore(Any)`

**引数:** `str` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-0#helper-00bbd67be8deef42).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddJournalIgnore`](JA-Runtime-Helpers-1#helper-18f04ebe48a83b58): `bridge.AddJournalIgnore(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "addjournalignore": bridge.AddJournalIgnore(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addobject"></a>

[Українська](UO-Commands-01#entry-api-uo-addobject) · [Русский](RU-UO-Commands-01#entry-api-uo-addobject) · [English](EN-UO-Commands-01#entry-api-uo-addobject) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addobject) · [Français](FR-UO-Commands-01#entry-api-uo-addobject) · [Italiano](IT-UO-Commands-01#entry-api-uo-addobject) · [Español](ES-UO-Commands-01#entry-api-uo-addobject) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addobject) · [日本語](JA-UO-Commands-01#entry-api-uo-addobject) · [한국어](KO-UO-Commands-01#entry-api-uo-addobject)

<a name="entry-api-uo-addobject-uoaddobject"></a>
## UO.AddObject

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-addobject-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.AddObject(object? name);
void UO.AddObject(object? name, object? objectRawId);
```

後でスクリプトで使用できるように、名前付きの serial オブジェクトを保存します。 2 つの引数の形式では、オブジェクトがすぐに指定されます。 1 つの引数は、カーソルによるオブジェクトの選択をトリガーします。

<a name="entry-api-uo-addobject-引数"></a>
### 引数

- `name` は、実行時にオブジェクトを使用できる空ではない名前です。
- `objectRawId` - serial またはすでに保存されているオブジェクト名。 1 引数のオーバーロードはこのパラメーターを受け入れませんが、代わりにオブジェクトの選択を要求します。

<a name="entry-api-uo-addobject-戻り値"></a>
### 戻り値

`void`。オブジェクトを名前で読み取ることにより、保存されたバインディングを確認します。呼び出しは serial に戻りません。

<a name="entry-api-uo-addobject-動作"></a>
### 動作

- 2 つの引数を指定すると、ランタイムは `objectRawId` を解決し、serial を `name` に保存します。 1 つの引数を使用して、クライアントはオブジェクトの選択を要求します。項目または mobile は選択されますが、カード セルは選択されません。選択する前に、同じ名前を持つ以前のバインディングが削除されます。カーソルをキャンセルまたは削除しても、カーソルは復元されません。

<a name="entry-api-uo-addobject-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-addobject-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.AddObject");
UO.AddObject("target");
```

<a name="entry-api-uo-addobject-1既知の項目の-serial-をわかりやすい名前で保存します---直接スクリプト"></a>
#### 1。既知の項目の serial をわかりやすい名前で保存します。 - 直接スクリプト

**引数と実行の流れ：**

- 既知の項目の serial をわかりやすい名前で保存します。

```csharp
UO.AddObject("supplyBox", "0x40012345");
```

<a name="entry-api-uo-addobject-2カーソルを使用して項目または-mobile-の選択を要求しそれに-target-という名前を付けます---スクリプト機能"></a>
#### 2。カーソルを使用して項目または mobile の選択を要求し、それに target という名前を付けます。 - スクリプト機能

**引数と実行の流れ：**

- カーソルを使用して項目または mobile の選択を要求し、それに target という名前を付けます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddObject("target");
    return null;
}
```

<a name="entry-api-uo-addobject-3名前を再度保存するとバインディングが新しい-serial-に置き換えられます---スクリプトクラス"></a>
#### 3。名前を再度保存すると、バインディングが新しい serial に置き換えられます。 - スクリプトクラス

**引数と実行の流れ：**

- 名前を再度保存すると、バインディングが新しい serial に置き換えられます。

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
        var selectedSerial = "0x40012345";
        UO.AddObject("supplyBox", selectedSerial);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addobject-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-addobject-uoaddobjectname--uoaddobjectstring"></a>
#### `UO.AddObject(name)` — `UO.AddObject(String)`

**引数:** `name` (String)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.AddObject`](JA-Runtime-Helpers-8#helper-812cbe9bfc200785).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](JA-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"What is {name}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddObject`](JA-Runtime-Helpers-B#helper-bae4387b6e5cc548): `bridge.AddObject(name)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void AddObject(string name)

        {

            SystemMessage($"What is {name}");

            bridge.AddObject(name);

        }
```

<a name="entry-api-uo-addobject-uoaddobjectname-objectrawid--uoaddobjectanyany"></a>
#### `UO.AddObject(name, objectRawId)` — `UO.AddObject(Any,Any)`

**引数:** `name` (Any), `objectRawId` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.AddObject`](JA-Runtime-Helpers-C#helper-c27bb2a862356f8d).
- [`InjectionScript.Runtime.InjectionApiUO.ObjectChecked`](JA-Runtime-Helpers-E#helper-e3fd377b33eb7902): `ObjectChecked(objectRawId, id => AddObject((string)name, id))`.
- [`InjectionScript.Runtime.InjectionApiUO.AddObject`](JA-Runtime-Helpers-9#helper-9d48ce1df5038f82): `AddObject((string)name, id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void AddObject(InjectionValue name, InjectionValue objectRawId) 

            => ObjectChecked(objectRawId, id => AddObject((string)name, id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addrecall"></a>

[Українська](UO-Commands-01#entry-api-uo-addrecall) · [Русский](RU-UO-Commands-01#entry-api-uo-addrecall) · [English](EN-UO-Commands-01#entry-api-uo-addrecall) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addrecall) · [Français](FR-UO-Commands-01#entry-api-uo-addrecall) · [Italiano](IT-UO-Commands-01#entry-api-uo-addrecall) · [Español](ES-UO-Commands-01#entry-api-uo-addrecall) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addrecall) · [日本語](JA-UO-Commands-01#entry-api-uo-addrecall) · [한국어](KO-UO-Commands-01#entry-api-uo-addrecall)

<a name="entry-api-uo-addrecall-uoaddrecall"></a>
## UO.AddRecall

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-addrecall-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.AddRecall(object? bookSerial);
```

<a name="entry-api-uo-addrecall-引数"></a>
### 引数

- `bookSerial` は、互換性のあるスクリプトがレガシー リスト エントリとして保存する識別子の値です。ランタイムは渡された値を文字列にシリアル化します。

<a name="entry-api-uo-addrecall-戻り値"></a>
### 戻り値

`void`。この呼び出しは結果を返さず、本の存在を確認しません。

<a name="entry-api-uo-addrecall-動作"></a>
### 動作

- 値は、現在の実行時状態のリスト `AddRecall` に追加されます。 ClassicUO では、この互換性リスト自体はゲーム コマンドを送信せず、読み取るための文書化されたパブリック ゲッターもありません。

<a name="entry-api-uo-addrecall-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-addrecall-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.AddRecall");
UO.AddRecall("0x40012345");
```

<a name="entry-api-uo-addrecall-1値を互換性データとして保存しrecall-を実行しないでください---直接スクリプト"></a>
#### 1。値を互換性データとして保存し、Recall を実行しないでください。 - 直接スクリプト

**引数と実行の流れ：**

- 値を互換性データとして保存し、Recall を実行しないでください。

```csharp
UO.AddRecall("0x40012345");
```

<a name="entry-api-uo-addrecall-2文字列変数を介して識別子を渡します---スクリプト機能"></a>
#### 2。文字列変数を介して識別子を渡します。 - スクリプト機能

**引数と実行の流れ：**

- 文字列変数を介して識別子を渡します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bookSerial = "0x40012345";
    UO.AddRecall(bookSerial);
    return null;
}
```

<a name="entry-api-uo-addrecall-3呼び出しごとに現在のランタイムの-addrecall-に個別のエントリが追加されます---スクリプトクラス"></a>
#### 3。呼び出しごとに、現在のランタイムの AddRecall に個別のエントリが追加されます。 - スクリプトクラス

**引数と実行の流れ：**

- 呼び出しごとに、現在のランタイムの AddRecall に個別のエントリが追加されます。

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
        UO.AddRecall("0x40012345");
        UO.AddRecall("0x40012346");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addrecall-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-addrecall-uoaddrecallbookserial--uoaddrecallany"></a>
#### `UO.AddRecall(bookSerial)` — `UO.AddRecall(Any)`

**引数:** `bookSerial` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-B#helper-b5b1904f13e472a5).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](JA-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](JA-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addstep"></a>

<a name="entry-api-uo-addstep-uoaddstep"></a>
## UO.AddStep

[Українська](UO-Topic-movement#uo-addstep) · [Русский](RU-UO-Topic-movement#uo-addstep) · [English](EN-UO-Topic-movement#uo-addstep) · [Deutsch](DE-UO-Topic-movement#uo-addstep) · [Français](FR-UO-Topic-movement#uo-addstep) · [Italiano](IT-UO-Topic-movement#uo-addstep) · [Español](ES-UO-Topic-movement#uo-addstep) · [繁體中文](ZH-TW-UO-Topic-movement#uo-addstep) · [日本語](JA-UO-Topic-movement#uo-addstep) · [한국어](KO-UO-Topic-movement#uo-addstep)

<a name="entry-api-uo-addstep-uo-addstep-c-のシグネチャ"></a>
<a name="entry-api-uo-addstep-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.AddStep(object? directions);
```

<a name="entry-api-uo-addstep-uo-addstep-引数"></a>
<a name="entry-api-uo-addstep-引数"></a>
### 引数

- `directions` は、ランタイムがテキストに変換し、互換性リスト `AddStep` に追加する値です。方向自体は解釈できません。

<a name="entry-api-uo-addstep-uo-addstep-戻り値"></a>
<a name="entry-api-uo-addstep-戻り値"></a>
### 戻り値

`void`。この呼び出しは値を返さず、移動を確認しません。

<a name="entry-api-uo-addstep-uo-addstep-動作"></a>
<a name="entry-api-uo-addstep-動作"></a>
### 動作

- 各呼び出しでは、引数の文字列表現が現在の実行状態のリスト `AddStep` に追加されます。このレガシー エントリはモーション コマンドを送信せず、現在の実装にはパブリック ゲッターがありません。

<a name="entry-api-uo-addstep-uo-addstep-単独で実行できる-c-スクリプト"></a>
<a name="entry-api-uo-addstep-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-addstep-uo-addstep-簡単な例"></a>
<a name="entry-api-uo-addstep-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.AddStep");
UO.AddStep(2);
```

<a name="entry-api-uo-addstep-uo-addstep-1値を従来のリストに書き込みますキャラクターは動きません---直接スクリプト"></a>
<a name="entry-api-uo-addstep-1値を従来のリストに書き込みますキャラクターは動きません---直接スクリプト"></a>
#### 1。値を従来のリストに書き込みます。キャラクターは動きません。 - 直接スクリプト

**引数と実行の流れ：**

- 値を従来のリストに書き込みます。キャラクターは動きません。

```csharp
UO.AddStep(2);
```

<a name="entry-api-uo-addstep-uo-addstep-2テキスト値を渡す-指示として実行されるのではなくレコードとして保存されます---スクリプト機能"></a>
<a name="entry-api-uo-addstep-2テキスト値を渡す-指示として実行されるのではなくレコードとして保存されます---スクリプト機能"></a>
#### 2。テキスト値を渡す: 指示として実行されるのではなく、レコードとして保存されます。 - スクリプト機能

**引数と実行の流れ：**

- テキスト値を渡す: 指示として実行されるのではなく、レコードとして保存されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var legacyValue = "east";
    UO.AddStep(legacyValue);
    return null;
}
```

<a name="entry-api-uo-addstep-uo-addstep-3呼び出しごとに現在のランタイムの-addstep-に個別のエントリが追加されます---スクリプトクラス"></a>
<a name="entry-api-uo-addstep-3呼び出しごとに現在のランタイムの-addstep-に個別のエントリが追加されます---スクリプトクラス"></a>
#### 3。呼び出しごとに、現在のランタイムの AddStep に個別のエントリが追加されます。 - スクリプトクラス

**引数と実行の流れ：**

- 呼び出しごとに、現在のランタイムの AddStep に個別のエントリが追加されます。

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
        UO.AddStep(1);
        UO.AddStep(2);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addstep-uo-addstep-コマンドの実装"></a>
<a name="entry-api-uo-addstep-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-addstep-uo-addstep-uoaddstepdirections--uoaddstepany"></a>
<a name="entry-api-uo-addstep-uoaddstepdirections--uoaddstepany"></a>
#### `UO.AddStep(directions)` — `UO.AddStep(Any)`

**引数:** `directions` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-1#helper-17111d5c209122e5).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](JA-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](JA-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-addstep-uo-alwaysrun"></a>


<a name="entry-api-uo-addtojournal"></a>

[Українська](UO-Commands-01#entry-api-uo-addtojournal) · [Русский](RU-UO-Commands-01#entry-api-uo-addtojournal) · [English](EN-UO-Commands-01#entry-api-uo-addtojournal) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addtojournal) · [Français](FR-UO-Commands-01#entry-api-uo-addtojournal) · [Italiano](IT-UO-Commands-01#entry-api-uo-addtojournal) · [Español](ES-UO-Commands-01#entry-api-uo-addtojournal) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addtojournal) · [日本語](JA-UO-Commands-01#entry-api-uo-addtojournal) · [한국어](KO-UO-Commands-01#entry-api-uo-addtojournal)

<a name="entry-api-uo-addtojournal-uoaddtojournal"></a>
## UO.AddToJournal

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-addtojournal-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.AddToJournal(object? text);
```

スクリプトの進行状況または停止条件に関するローカル メッセージを表示します。他のプレイヤーではなく、あなたがそれを見ます。

<a name="entry-api-uo-addtojournal-引数"></a>
### 引数

<a name="entry-api-uo-addtojournal-戻り値"></a>
### 戻り値

戻り値の型 `void` を持つメソッドの呼び出しは、スタンドアロン ステートメント C# として記述されます。結果を代入したり確認したりすることはできません。ステートメントを完了しても、ゲームサーバーからの確認にはなりません。

<a name="entry-api-uo-addtojournal-動作"></a>
### 動作

- メッセージはゲーム ウィンドウの左下の領域とローカル ログに保存されます。コピーは出力 IDE で利用できます。マネージャーの一般ログで、スクリプト メッセージ フィルターを有効にします。エントリはゲーム ウィンドウなしで利用できます。サーバー システムのメッセージ フィルターは、そのようなレコードを選択しません。ネットワーク音声パケットは送信されません。頭上の碑文にはUO.CharPrintがあります。
- `UO.Print` は、ゲーム メッセージ ログに新しいエントリを追加します。まず、目的の検索文字列/結果を読み取るか保存し、次に診断メッセージを記録します。高速ループでは、反復ごとではなく、変更が発生したときにメッセージを記録します。
- このスクリプト ランタイムのシステム メッセージの色が使用されます。最初は 0x0440、変更された場合は UO.ConColor です。これはローカル エントリです。コマンド名はサーバーへの送信を意味するものではありません。
- [UO.Print](JA-UO-Commands-22#entry-api-uo-print) · [UO.CharPrint](JA-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](JA-UO-Commands-23#entry-api-uo-say) · [UO.ConColor](JA-UO-Commands-05#entry-api-uo-concolor)

<a name="entry-api-uo-addtojournal-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-addtojournal-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.AddToJournal");
UO.AddToJournal("Script started");
```

<a name="entry-api-uo-addtojournal-1簡単なレポート---直接スクリプト"></a>
#### 1。簡単なレポート - 直接スクリプト

**引数と実行の流れ：**

- 処理済み=12 — すでに処理されたアイテムのデモ番号。 Convert.ToString はそれを文字列に変換します。この例では数値のみが報告されます。オブジェクト自体は転送されません。

```csharp
var processed = 12;
UO.AddToJournal("Processed item entries: " + Convert.ToString(processed));
```

<a name="entry-api-uo-addtojournal-2過負荷警告---スクリプト関数"></a>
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
        UO.AddToJournal("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addtojournal-3重みの変更のみをレポート---スクリプト-クラス"></a>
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
            UO.AddToJournal("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addtojournal-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-addtojournal-uoaddtojournaltext--uoaddtojournalany"></a>
#### `UO.AddToJournal(text)` — `UO.AddToJournal(Any)`

**引数:** `text` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-6#helper-6a597fd08c5390b6).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](JA-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "addtojournal":

                case "addtosystemjournal":

                case "clientprint":

                    SystemMessage(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addtosystemjournal"></a>

[Українська](UO-Commands-01#entry-api-uo-addtosystemjournal) · [Русский](RU-UO-Commands-01#entry-api-uo-addtosystemjournal) · [English](EN-UO-Commands-01#entry-api-uo-addtosystemjournal) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addtosystemjournal) · [Français](FR-UO-Commands-01#entry-api-uo-addtosystemjournal) · [Italiano](IT-UO-Commands-01#entry-api-uo-addtosystemjournal) · [Español](ES-UO-Commands-01#entry-api-uo-addtosystemjournal) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addtosystemjournal) · [日本語](JA-UO-Commands-01#entry-api-uo-addtosystemjournal) · [한국어](KO-UO-Commands-01#entry-api-uo-addtosystemjournal)

<a name="entry-api-uo-addtosystemjournal-uoaddtosystemjournal"></a>
## UO.AddToSystemJournal

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-addtosystemjournal-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.AddToSystemJournal(object? text);
```

スクリプトの進行状況または停止条件に関するローカル メッセージを表示します。他のプレイヤーではなく、あなたがそれを見ます。

<a name="entry-api-uo-addtosystemjournal-引数"></a>
### 引数

<a name="entry-api-uo-addtosystemjournal-戻り値"></a>
### 戻り値

戻り値の型 `void` を持つメソッドの呼び出しは、スタンドアロン ステートメント C# として記述されます。結果を代入したり確認したりすることはできません。ステートメントを完了しても、ゲームサーバーからの確認にはなりません。

<a name="entry-api-uo-addtosystemjournal-動作"></a>
### 動作

- メッセージはゲーム ウィンドウの左下の領域とローカル ログに保存されます。コピーは出力 IDE で利用できます。マネージャーの一般ログで、スクリプト メッセージ フィルターを有効にします。エントリはゲーム ウィンドウなしで利用できます。サーバー システムのメッセージ フィルターは、そのようなレコードを選択しません。ネットワーク音声パケットは送信されません。頭上の碑文にはUO.CharPrintがあります。
- `UO.Print` は、ゲーム メッセージ ログに新しいエントリを追加します。まず、目的の検索文字列/結果を読み取るか保存し、次に診断メッセージを記録します。高速ループでは、反復ごとではなく、変更が発生したときにメッセージを記録します。
- このスクリプト ランタイムのシステム メッセージの色が使用されます。最初は 0x0440、変更された場合は UO.ConColor です。これはローカル エントリです。コマンド名はサーバーへの送信を意味するものではありません。
- [UO.Print](JA-UO-Commands-22#entry-api-uo-print) · [UO.CharPrint](JA-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](JA-UO-Commands-23#entry-api-uo-say) · [UO.ConColor](JA-UO-Commands-05#entry-api-uo-concolor)

<a name="entry-api-uo-addtosystemjournal-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-addtosystemjournal-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.AddToSystemJournal");
UO.AddToSystemJournal("Script started");
```

<a name="entry-api-uo-addtosystemjournal-1簡単なレポート---直接スクリプト"></a>
#### 1。簡単なレポート - 直接スクリプト

**引数と実行の流れ：**

- 処理済み=12 — すでに処理されたアイテムのデモ番号。 Convert.ToString はそれを文字列に変換します。この例では数値のみが報告されます。オブジェクト自体は転送されません。

```csharp
var processed = 12;
UO.AddToSystemJournal("Processed item entries: " + Convert.ToString(processed));
```

<a name="entry-api-uo-addtosystemjournal-2過負荷警告---スクリプト関数"></a>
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
        UO.AddToSystemJournal("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addtosystemjournal-3重みの変更のみをレポート---スクリプト-クラス"></a>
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
            UO.AddToSystemJournal("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addtosystemjournal-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-addtosystemjournal-uoaddtosystemjournaltext--uoaddtosystemjournalany"></a>
#### `UO.AddToSystemJournal(text)` — `UO.AddToSystemJournal(Any)`

**引数:** `text` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-E#helper-ebbffb998462ea08).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](JA-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "addtojournal":

                case "addtosystemjournal":

                case "clientprint":

                    SystemMessage(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addtosystemjournalex"></a>

[Українська](UO-Commands-01#entry-api-uo-addtosystemjournalex) · [Русский](RU-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [English](EN-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [Français](FR-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [Italiano](IT-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [Español](ES-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [日本語](JA-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [한국어](KO-UO-Commands-01#entry-api-uo-addtosystemjournalex)

<a name="entry-api-uo-addtosystemjournalex-uoaddtosystemjournalex"></a>
## UO.AddToSystemJournalEx

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-addtosystemjournalex-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.AddToSystemJournalEx(object? text, object? textColor, object? bgColor, object? fontSize, object? fontName);
```

指定されたデザインのおおよその表示を含むローカル ラインをゲーム ウィンドウとログに出力します。スクリプト診断メッセージを区別できるようにするのに役立ちます。

<a name="entry-api-uo-addtosystemjournalex-引数"></a>
### 引数

- `textColor` — UO hue ではなく、0xRRGGBB 形式のテキストの色。アルファチャンネルは使用されません。例 0xFF8800 - オレンジ;エンジンは、UO パレットから最も近い色を選択します。
- `bgColor` - 負の数 - デフォルトの背景。非負 - RGB 0xRRGGBB。要求された背景は IDE の出力に書き込まれますが、線の後ろにある別の色付きの四角形はゲーム ウィンドウに描画されません。
- `fontSize` — リクエストされたサイズ (ポイント単位): 値 <= 0 は 10 に置き換えられ、範囲 4..72 が適用されます。ゲームフォント番号は、(サイズ + 1) / 3 として整数で計算されます。ゲーム ウィンドウには正確なデスクトップ サイズはありません。
- `fontName` — IDE に出力するデザイン情報を書き込むフォントの名前。端の周りの空白は削除されます。空の値は Consola を意味します。このコマンドは、任意の Windows フォントをゲーム ウィンドウにロードしません。

<a name="entry-api-uo-addtosystemjournalex-戻り値"></a>
### 戻り値

戻り値の型 `void` を持つメソッドの呼び出しは、スタンドアロン ステートメント C# として記述されます。結果を代入したり確認したりすることはできません。ステートメントを完了しても、ゲームサーバーからの確認にはなりません。

<a name="entry-api-uo-addtosystemjournalex-動作"></a>
### 動作

- Text、TextColor、BGColor、FontSize、FontName の 5 つの引数はすべて必須です。テキストはローカルで表示されます。 IDE では、リクエストされたデザインが追加で保存されます。背景色とフォント名はデザイン上のヒントであり、正確に再現されることは保証されません。 ConColor は、明示的に渡された RGB を変更しません。
- メッセージはゲーム ウィンドウの左下の領域とローカル ログに保存されます。コピーは出力 IDE で利用できます。マネージャーの一般ログで、スクリプト メッセージ フィルターを有効にします。エントリはゲーム ウィンドウなしで利用できます。サーバー システムのメッセージ フィルターは、そのようなレコードを選択しません。ネットワーク音声パケットは送信されません。頭上の碑文にはUO.CharPrintがあります。
- [UO.Print](JA-UO-Commands-22#entry-api-uo-print) · [UO.CharPrint](JA-UO-Commands-03#entry-api-uo-charprint) · [UO.ClientPrintEx](JA-UO-Commands-04#entry-api-uo-clientprintex) · [UO.AddToSystemJournalEx](JA-UO-Commands-01#entry-api-uo-addtosystemjournalex)

<a name="entry-api-uo-addtosystemjournalex-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-addtosystemjournalex-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.AddToSystemJournalEx");
UO.AddToSystemJournalEx("Route started", 0xFF8800, -1, 12, "Consolas");
```

<a name="entry-api-uo-addtosystemjournalex-1-uoaddtosystemjournalex---1---直接スクリプト"></a>
#### 1。 UO.AddToSystemJournalEx - 1 - 直接スクリプト

**引数と実行の流れ：**

- オレンジ色のメッセージ、デフォルトの背景 - 1、サイズ 12: これにより、ゲーム フォントが 4 になります。 Consolas は IDE 情報に保存されます。ゲームパレットにより、色は正確なRGBと異なる場合があります。

```csharp
UO.AddToSystemJournalEx("Route started", 0xFF8800, -1, 12, "Consolas");
```

<a name="entry-api-uo-addtosystemjournalex-2-uoaddtosystemjournalex--2--スクリプト関数"></a>
#### 2。 UO.AddToSystemJournalEx — 2 — スクリプト関数

**引数と実行の流れ：**

- 正の BGColor 値 0x112233 は、バックグラウンドリクエストを IDE に保存します。 FontSize=0 10 が使用される場合、空の FontName が Consolas になります。ゲーム ウィンドウでは、このパラメータに従って背景は塗りつぶされません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddToSystemJournalEx("Formatting details", 0x33AAFF, 0x112233, 0, "");
    return null;
}
```

<a name="entry-api-uo-addtosystemjournalex-3-uoaddtosystemjournalex---3---シナリオクラス"></a>
#### 3。 UO.AddToSystemJournalEx - 3 - シナリオクラス

**引数と実行の流れ：**

- ReportCount は完全に宣言されたプロシージャです。数量の変化のみを報告し、増加する場合は緑の RGB を選択し、減少する場合は赤を選択します。次の比較のために新しい数量を返します。結果は AddToSystemJournalEx ではなく ReportCount に属します。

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
        var previous = 10;
        previous = ReportCount(previous, 12);
        return null;
    }

    dynamic ReportCount(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            var textColor = 0xCC3333;
            if (Truth(current > previous))
            {
                textColor = 0x33AA66;
            }

            UO.AddToSystemJournalEx("Count: " + Convert.ToString(current), textColor, -1, 10, "Consolas");
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addtosystemjournalex-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-addtosystemjournalex-uoaddtosystemjournalextext-textcolor-bgcolor-fontsize-fontname--uoaddtosystemjournalexanyanyanyanyany"></a>
#### `UO.AddToSystemJournalEx(text, textColor, bgColor, fontSize, fontName)` — `UO.AddToSystemJournalEx(Any,Any,Any,Any,Any)`

**引数:** `text` (Any), `textColor` (Any), `bgColor` (Any), `fontSize` (Any), `fontName` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-C#helper-cefdce47724a7b30).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrintFormattedJournal`](JA-Runtime-Helpers-8#helper-8981d83be496a9f8): `bridge.PrintFormattedJournal(Text(0), Arg(1), Arg(2), Arg(3), Text(4))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "addtosystemjournalex":

                    bridge.PrintFormattedJournal(Text(0), Arg(1), Arg(2), Arg(3), Text(4)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addtype"></a>

[Українська](UO-Commands-01#entry-api-uo-addtype) · [Русский](RU-UO-Commands-01#entry-api-uo-addtype) · [English](EN-UO-Commands-01#entry-api-uo-addtype) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addtype) · [Français](FR-UO-Commands-01#entry-api-uo-addtype) · [Italiano](IT-UO-Commands-01#entry-api-uo-addtype) · [Español](ES-UO-Commands-01#entry-api-uo-addtype) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addtype) · [日本語](JA-UO-Commands-01#entry-api-uo-addtype) · [한국어](KO-UO-Commands-01#entry-api-uo-addtype)

<a name="entry-api-uo-addtype-uoaddtype"></a>
## UO.AddType

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-addtype-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.AddType(object? name);
void UO.AddType(object? name, object? @type);
```

アイテムまたは本体グラフィック タイプ mobile のフレンドリ名を保存します。たとえば、UO.AddType("bandage", 0x0E21) の後には、各行で数値 type を繰り返さなくても、「bandage」という名前で包帯を検索または使用できます。これは、名前 → グラフィック マッピングを設定することであり、項目を作成したり、特定の ID を記憶したりするものではありません。

<a name="entry-api-uo-addtype-引数"></a>
### 引数

- `name` - 引用符で囲まれた必須の文字列 - タイプ名。エッジ スペースは削除されます。大文字と小文字は重要ではありません。「包帯」と「包帯」は 1 つのエントリです。空の文字列、数値名、任意の単語、文字 |および制御文字は禁止されています。これはパラメータ値であり、新しい変数や UO コマンドではありません。後続の呼び出しにも引用符が必要です。
- `type` - オプションの int 0..65535: 0x0E21 や 3617 などのグラフィック/type。 10 進数/16 進数の文字列、またはすでに保存されている型の名前を使用できます。後者は現在の番号をコピーしますが、名前間の接続は作成されません。 0x40001001 形式の ID、負の数、分数、不明な名前は受け入れられません。引数がない場合は、選択カーソルが表示されます。コンテナ内を含むロードされた項目をクリックするか、mobile をクリックします。選択したオブジェクトのグラフィックが保存されます。地面や静止タイルには適しません。

<a name="entry-api-uo-addtype-戻り値"></a>
### 戻り値

void - 戻り値はありません。 var result = を指定せず、true/1 との比較もせずに、別の行に記述します。このコマンドは、選択された type、serial、または成功フラグを返しません。マウスでキャンセルすると、古いエントリが保持されます。以前に名前がなかった場合は、未定義のままになります。スクリプトの次の行は通常のキャンセルの後に実行されるため、ユーザーが確実に新しい項目を選択したと仮定してアクションを自動的にトリガーしないでください。

<a name="entry-api-uo-addtype-動作"></a>
### 動作

- AddType(name, type) の形式は、カーソルやネットワーク アクションを使用せずに、番号を即座に保存します。同じ名前の繰り返しにより、そのタイプが置き換えられます。値が間違っていても、前のエントリは破壊されません。フォーム AddType(名前) は選択を待っています。 Esc キー、カーソルを別のアクションに置き換えるキー、または不適切なターゲットを使用すると、エントリは変更されないままになります。スクリプトを強制的に停止すると、待機が中断され、それに属するカーソルのみが解放されます。
- 型名は AddObject とは別に保持されます。同じ単語が FindType では type を、UseObject では serial を表す可能性があります。 AddType("供給", 0x0E21) は、それ自体では UseObject("供給") を有効にしません。特定の項目については、AddObject/GetSerial を使用します。アイテムファミリー - AddType とパラメータ type の場合。
- 名前はパラメータ type FindType (すべての形式)、FindTypeEx、FindTypesArrayEx、FindList、FindNotoriety、GetWorldItems、UseType、UseFromGround、Count、 CountGround、CountEx、EquipT、WaitTargetType、WaitTargetGround、WaitTargetObjectType。 GetMobiles/FindAnyType/WaitTarget タイプのマスクでは、 | を使用して名前を組み合わせることができます。または配列。悪名に関するルールは別のままです。 human/near という単語とその他の FindMobile フィルターは上書きされません。
- グラフィックのみが保存され、色、数量、コンテナ、アイテム名、レイヤー、プロパティは保存されません。同じ種類の異なる色の 2 つのアイテムを検索するには、別の色が必要です。このエントリは、アイテムが現在存在すること、利用可能であること、またはサーバーがアクションを許可することを確認するものではありません。

<a name="entry-api-uo-addtype-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-addtype-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.AddType");
UO.AddType("my_tool");
```

<a name="entry-api-uo-addtype-1見つかった金の山を-1-つ増やす---直接スクリプト"></a>
#### 1。見つかった金の山を 1 つ増やす - 直接スクリプト

**引数と実行の流れ：**

- gold_stack - 名前; 0x0EED – Graphic gold. FindType: -1 - 任意の色、ground - 地球、2 - 検索範囲。文字列 serial または空の文字列が返されます。
- MoveItem は、見つかった serial、スタック全体の 0、および宛先として backpack を受け取ります。これは 1 つのスタックであり、半径内のすべてのスタックではありません。転送の可用性と実際の結果はサーバーによって異なります。型定義自体は何も持ちません。

```csharp
UO.AddType("gold_stack", 0x0EED);
var item = UO.FindType("gold_stack", -1, "ground", 2);
if (Truth(item == ""))
{
    UO.Print("No loaded gold stack within 2 tiles");
    return null;
}
var moved = UO.MoveItem(item, 0, "backpack");
if (Truth(moved == 0))
{
    UO.Print("Move request failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addtype-2健康状態が低い場合にのみ包帯を使用する---スクリプト機能"></a>
#### 2。健康状態が低い場合にのみ包帯を使用する - スクリプト機能

**引数と実行の流れ：**

- 文字列番号 0x0E21 は int グラフィックとして保存されます。 Life/MaxHP HP 文字を比較します。 FindType はナップザック内の任意の色を再帰的に検索します。距離の -1 は標準の検索動作を使用します。
- selfは適用目的、FindTypeの後の包帯はserialの変数です。ターゲットのキューはアイテムを使用する前に準備されます。スクリプトは使用状況を送信しますが、処理がすでに完了していることを表明しません。処理タイマー/ルールはサーバーによって異なります。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddType("bandage", "0x0E21");
    if (Truth(UO.Life() >= UO.MaxHP()))
    {
        return null;
    }

    var bandage = UO.FindType("bandage", -1, "backpack", -1, true);
    if (Truth(bandage == ""))
    {
        UO.Print("No loaded bandages in backpack");
        return null;
    }

    UO.WaitTargetObject("self");
    UO.UseObject(bandage);
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addtype-3ツールをマウスに割り当て別のプロシージャとして適用します---スクリプト-クラス"></a>
#### 3。ツールをマウスに割り当て、別のプロシージャとして適用します - スクリプト クラス

**引数と実行の流れ：**

- Main には名前のみが含まれるため、カーソルが開きます。 ID や色ではなく、ツールのタイプが保存されます。 UseSavedTool は通常のスタンドアロン プロシージャ C# であり、組み込みコマンドではありません。
- UseType はバックパック内の任意の色の保存済みタイプのインスタンスを検索し、それを使用します。欠落している場合は、int serial または 0 を返します。名前が定義されていない場合、それは 0 の結果ではなく、引数エラーです。割り当て解除後、Main は UseSavedTool を呼び出しません。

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
        UO.AddType("my_tool");
        return null;
    }

    void UseSavedTool()
    {
        var used = UO.UseType("my_tool", -1, "backpack");
        if (Truth(used == 0))
        {
            UO.Print("No matching loaded tool in backpack");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addtype-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-addtype-uoaddtypename--uoaddtypeany"></a>
#### `UO.AddType(name)` — `UO.AddType(Any)`

**引数:** `name` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-8#helper-8cca1ac7e21731cf).
- [`InjectionScript.Runtime.InjectionApiUO.AddType`](JA-Runtime-Helpers-F#helper-f2ebe165524baff7): `AddType(arguments)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "addtype":

                    AddType(arguments);

                    break;
```

<a name="entry-api-uo-addtype-uoaddtypename-type--uoaddtypeanyany"></a>
#### `UO.AddType(name, type)` — `UO.AddType(Any,Any)`

**引数:** `name` (Any), `type` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-8#helper-8cca1ac7e21731cf).
- [`InjectionScript.Runtime.InjectionApiUO.AddType`](JA-Runtime-Helpers-F#helper-f2ebe165524baff7): `AddType(arguments)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "addtype":

                    AddType(arguments);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-adduserstatic"></a>

[Українська](UO-Commands-01#entry-api-uo-adduserstatic) · [Русский](RU-UO-Commands-01#entry-api-uo-adduserstatic) · [English](EN-UO-Commands-01#entry-api-uo-adduserstatic) · [Deutsch](DE-UO-Commands-01#entry-api-uo-adduserstatic) · [Français](FR-UO-Commands-01#entry-api-uo-adduserstatic) · [Italiano](IT-UO-Commands-01#entry-api-uo-adduserstatic) · [Español](ES-UO-Commands-01#entry-api-uo-adduserstatic) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-adduserstatic) · [日本語](JA-UO-Commands-01#entry-api-uo-adduserstatic) · [한국어](KO-UO-Commands-01#entry-api-uo-adduserstatic)

<a name="entry-api-uo-adduserstatic-uoadduserstatic"></a>
## UO.AddUserStatic

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-adduserstatic-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.AddUserStatic(object? staticItem, object? worldNum);
int UO.AddUserStatic(object? graphic, object? x, object? y, object? z, object? hue, object? map);
```

カスタム静的エントリをローカル スクリプト状態に追加します。数値 graphic は、パスファインダーによるローカル障害物チェックに使用されます。オブジェクトはサーバー上に作成されません。番号なしのテキストを使用した 2 つの引数の呼び出しでは、従来の値が保持され、パスファインダーに静的値が追加されません。

<a name="entry-api-uo-adduserstatic-引数"></a>
### 引数

- `staticItem` — 数値 graphic または従来のテキスト値。
- `worldNum` - 記録またはローカル静的カードのインデックス。
- `graphic` — ID `0` から `65535` までの静的。
- `z` — 高さ。パスファインダーに追加される場合、値は符号付きの byte の範囲に制限されます。
- `hue` - hue;追加する場合は`0`～`65535`の範囲に限定されます。
- `map` — マップインデックス。マネージャー処理の場合、範囲は`0`–`255`に制限されます。
- `x` — 世界のX ユーザー統計。 int。マネージャーは、現在ロードされているマップ内の座標を受け入れます。
- `y` — 世界のY ユーザー統計。 int。マネージャーは、現在ロードされているマップ内の座標を受け入れます。

<a name="entry-api-uo-adduserstatic-戻り値"></a>
### 戻り値

作成したエントリのポジティブ ID。 6 パラメーター形式の場合、負の `graphic`、`x`、`y`、または `map`、および `65535` 上の `graphic` は、`-1` になります。 ID は、`UO.UserStaticExists`、`UO.RemoveUserStatic` に渡すことも、レガシー レコードの確認/削除に使用することもできます。返された ID 自体は、静的がサーバー上で表示または適用されることを確認するものではありません。

<a name="entry-api-uo-adduserstatic-動作"></a>
### 動作

- - `UO.AddUserStatic('tree', 0)` - `tree` は数値ではないため、元の値のペアを実行時状態のレガシー レコードとして保存します。パスファインダーは使用しません。
- 数値 graphic を使用した 2 つのパラメーター呼び出しは、その graphic のスタティックを、キャラクターの `z` と hue `0` を使用してキャラクターの現在の座標に追加します。
- 6 つのパラメーターの呼び出しでは、指定された graphic、座標、高度、hue、および地図を使用して静的データが追加されます。パスファインディングでは、アクティブなマップ上で、クライアント タイルデータの graphic フラグに従ってのみ考慮されます。

これらのエントリはスクリプト クライアントに対してローカルです。ゲーム オブジェクトの作成、ネットワーク リクエストの作成、シャード データの変更は行いません。

<a name="entry-api-uo-adduserstatic-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-adduserstatic-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.AddUserStatic(0x0CCA, UO.GetWorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-adduserstatic-1ペアをレガシー-データとして保存しますテキスト-staticitem-はパスファインダーの障害物にはなりません---直接スクリプト"></a>
#### 1。ペアをレガシー データとして保存します。テキスト StaticItem はパスファインダーの障害物にはなりません。 - 直接スクリプト

**引数と実行の流れ：**

- ペアをレガシー データとして保存します。テキスト StaticItem はパスファインダーの障害物にはなりません。

```csharp
var legacyId = UO.AddUserStatic("tree", 0);
UO.Print(Convert.ToString(legacyId));
```

<a name="entry-api-uo-adduserstatic-2現在のマップ上のキャラクターの位置に数値-graphic-が追加されます---スクリプト機能"></a>
#### 2。現在のマップ上のキャラクターの位置に数値 graphic が追加されます。 - スクリプト機能

**引数と実行の流れ：**

- 現在のマップ上のキャラクターの位置に数値 graphic が追加されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var staticId = UO.AddUserStatic(0x0CCA, UO.GetWorldNum());
    UO.Print(Convert.ToString(staticId));
    return null;
}
```

<a name="entry-api-uo-adduserstatic-3ローカル静的-graphic-を指定された位置と指定されたマップに明示的に追加します---スクリプトクラス"></a>
#### 3。ローカル静的 graphic を指定された位置と指定されたマップに明示的に追加します。 - スクリプトクラス

**引数と実行の流れ：**

- ローカル静的 graphic を指定された位置と指定されたマップに明示的に追加します。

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
        var staticId = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.GetWorldNum());
        UO.Print(Convert.ToString(staticId));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-adduserstatic-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-adduserstatic-uoadduserstaticstaticitem-worldnum--uoadduserstaticanyany"></a>
#### `UO.AddUserStatic(staticItem, worldNum)` — `UO.AddUserStatic(Any,Any)`

**引数:** `staticItem` (Any), `worldNum` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-F#helper-fe538a1750e9b41d).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1, bridge.WorldNumber)`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](JA-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(arguments[0].String, out graphic)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.AddUserStatic`](JA-Runtime-Helpers-2#helper-2a732a826c4f3400): `AddUserStatic(graphic, bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), bridge.GetZ(bridge.Self), 0, map)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](JA-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](JA-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](JA-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](JA-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "adduserstatic":

                {

                    int map = Arg(1, bridge.WorldNumber);

                    if (arguments[0].Kind != InjectionValueKind.Array)

                    {

                        int graphic = 0;

                        if (arguments[0].Kind == InjectionValueKind.String &&

                            !NumberConversions.TryStr2Int(arguments[0].String, out graphic))

                        {

                            int legacyId = state.NextUserStaticId++;

                            state.UserStatics[legacyId] = Text(0) + "|" + Text(1);

                            return new InjectionValue(legacyId);

                        }

                        graphic = arguments[0].Kind == InjectionValueKind.String

                            ? graphic

                            : NumberConversions.ToInt(arguments[0]);

                        return new InjectionValue(AddUserStatic(graphic, bridge.GetX(bridge.Self), bridge.GetY(bridge.Self),

                            bridge.GetZ(bridge.Self), 0, map));

                    }

                    if (arguments[0].Array.Length < 4)

                        throw new NativeSubrutineException("AddUserStatic expects [graphic,x,y,z,color] and world number, or graphic,x,y,z,color,world.");

                    InjectionValue[] item = arguments[0].Array;

                    return new InjectionValue(AddUserStatic(

                        NumberConversions.ToInt(item[0]), NumberConversions.ToInt(item[1]), NumberConversions.ToInt(item[2]),

                        NumberConversions.ToInt(item[3]), item.Length > 4 ? NumberConversions.ToInt(item[4]) : 0, map));

                }
```

<a name="entry-api-uo-adduserstatic-uoadduserstaticgraphic-x-y-z-hue-map--uoadduserstaticanyanyanyanyanyany"></a>
#### `UO.AddUserStatic(graphic, x, y, z, hue, map)` — `UO.AddUserStatic(Any,Any,Any,Any,Any,Any)`

**引数:** `graphic` (Any), `x` (Any), `y` (Any), `z` (Any), `hue` (Any), `map` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [AddUserStatic]`](JA-Runtime-Helpers-4#helper-4dcc541a5551130a).
- [`InjectionScript.Runtime.InjectionApiUO.AddUserStatic`](JA-Runtime-Helpers-2#helper-2a732a826c4f3400): `AddUserStatic( NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]), NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5]))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(AddUserStatic(

                    NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]),

                    NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5])))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-alarm"></a>

[Українська](UO-Commands-01#entry-api-uo-alarm) · [Русский](RU-UO-Commands-01#entry-api-uo-alarm) · [English](EN-UO-Commands-01#entry-api-uo-alarm) · [Deutsch](DE-UO-Commands-01#entry-api-uo-alarm) · [Français](FR-UO-Commands-01#entry-api-uo-alarm) · [Italiano](IT-UO-Commands-01#entry-api-uo-alarm) · [Español](ES-UO-Commands-01#entry-api-uo-alarm) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-alarm) · [日本語](JA-UO-Commands-01#entry-api-uo-alarm) · [한국어](KO-UO-Commands-01#entry-api-uo-alarm)

<a name="entry-api-uo-alarm-uoalarm"></a>
## UO.Alarm

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-alarm-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.Alarm();
```

「Alarm」という単語をローカルの ClassicUO syslog に出力します。スクリプト内の条件の発生に関するメモとして使用します。

<a name="entry-api-uo-alarm-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-alarm-戻り値"></a>
### 戻り値

void - 値なし。別行で実行してください。これは、bool ではなく、ユーザーがメッセージを見たという確認でもありません。

<a name="entry-api-uo-alarm-動作"></a>
### 動作

- パラメータのないフォームUO.Alarm()のみが登録されます。独自のテキストについては、UO.Print(text) を使用してください。
- このコマンドは、サウンドの再生、アイコンの点滅、またはウィンドウのアクティブ化を行いません。メッセージはローカルに残ります。ゲーム チャットには送信されません。

<a name="entry-api-uo-alarm-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-alarm-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.Alarm");
UO.Alarm();
```

<a name="entry-api-uo-alarm-1ジャーナルにマークを付ける---直接スクリプト"></a>
#### 1。ジャーナルにマークを付ける - 直接スクリプト

**引数と実行の流れ：**

- パラメータはありません。 Alarm という単語がシステム ログに表示されます。

```csharp
UO.Alarm();
```

<a name="entry-api-uo-alarm-2体力が低下したときに警告する---スクリプト関数"></a>
#### 2。体力が低下したときに警告する - スクリプト関数

**引数と実行の流れ：**

- Alarm にはテキスト オプションがありません。 Life は数値 HP を返します。 Print に理由の明確な説明を追加します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Life() < 30))
    {
        UO.Alarm();
        UO.Print("Health is below 30");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-alarm-3マーク検索結果---スクリプトクラス"></a>
#### 3。マーク検索結果 - スクリプトクラス

**引数と実行の流れ：**

- 0x0EED - ゴールドタイプ、-1 - 任意の色、backpack - バックパック。 Alarm は、serial が見つかった場合にのみ呼び出されます。このような呼び出しをすぐにループに入れないでください。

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            UO.Alarm();
            UO.Print("Gold stack found: " + Convert.ToString(item));
        }
        else
        {
            UO.Print("No gold stack in the loaded backpack");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-alarm-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-alarm-uoalarm--uoalarm"></a>
#### `UO.Alarm()` — `UO.Alarm()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-E#helper-e93ee3951357252b).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](JA-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(arguments.Length > 0 ? Text(0) : "Alarm")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "alarm":

                    SystemMessage(arguments.Length > 0 ? Text(0) : "Alarm"); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-alive"></a>

[Українська](UO-Commands-01#entry-api-uo-alive) · [Русский](RU-UO-Commands-01#entry-api-uo-alive) · [English](EN-UO-Commands-01#entry-api-uo-alive) · [Deutsch](DE-UO-Commands-01#entry-api-uo-alive) · [Français](FR-UO-Commands-01#entry-api-uo-alive) · [Italiano](IT-UO-Commands-01#entry-api-uo-alive) · [Español](ES-UO-Commands-01#entry-api-uo-alive) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-alive) · [日本語](JA-UO-Commands-01#entry-api-uo-alive) · [한국어](KO-UO-Commands-01#entry-api-uo-alive)

<a name="entry-api-uo-alive-uoalive"></a>
## UO.Alive

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-alive-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.Alive();
int UO.Alive(object? value);
```

死の兆候のないオブジェクトの存在を確認します。

<a name="entry-api-uo-alive-引数"></a>
### 引数

- `value` — 次の形式のオプションのオブジェクト: 数値/16 進文字列による serial、self、lasttarget、または登録名 AddObject。これはtypeではありません。引数なしでselfをお読みください。フォームによっては不明なテキストがあると変換エラーが発生します。電話をかける前に名前を確認してください。

<a name="entry-api-uo-alive-戻り値"></a>
### 戻り値

数値フラグ int: 1 (条件が満たされた)、0 (条件が満たされていない)。これは数値フラグです: C# チェック結果 != 0 または結果 == 0 。 int と true/false の直接比較、および if (結果) は許可されません。 1 - 陽性の serial が存在しますが、死亡とマークされていません。有名なアイテムには 1 もあります。これは mobile フィルターではありません。死亡/紛失したオブジェクトは 0 を与えます。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

<a name="entry-api-uo-alive-動作"></a>
### 動作

- ローカル モデルを読み取ります。ターゲットを開いたり、ステータスを要求したり、フラグを変更したり、パケットを送信したりしません。破壊されたオブジェクトは、エントリが辞書から削除される前であっても、紛失したものとみなされます。
- 結果は別の読み物になります。 Exists と次の挑戦の間に世界は変わるかもしれません。複数のクエリはアトミック スナップショットを形成しません。

<a name="entry-api-uo-alive-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-alive-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.Alive();
UO.Print("Alive: " + Convert.ToString(result));
```

<a name="entry-api-uo-alive-1自分の状態を確認する---直接スクリプト"></a>
#### 1。自分の状態を確認する - 直接スクリプト

**引数と実行の流れ：**

- 空の括弧は self となります。 active は結果を 1 回保存します。 true と false は 2 つのブランチを定義します。 Print はメッセージの例のみを表示します。

```csharp
var active = UO.Alive();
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

<a name="entry-api-uo-alive-2選択されたオブジェクトと全機能-readstate---スクリプト機能"></a>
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
    return UO.Alive(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-alive-3-05-秒後の変化に注目してください---スクリプト-クラス"></a>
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
        var before = UO.Alive();
        await Delay(500);
        var after = UO.Alive();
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
<a name="entry-api-uo-alive-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-alive-uoalive--uoalive"></a>
#### `UO.Alive()` — `UO.Alive()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Alive]`](JA-Runtime-Helpers-A#helper-a8acc412a4772961).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](JA-Runtime-Helpers-7#helper-792afe6d25ddc95a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](JA-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](JA-Runtime-Helpers-D#helper-dd3b909aab902f33): `IsDeadState(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**API の作成:** これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](JA-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-alive-uoalivevalue--uoaliveany"></a>
#### `UO.Alive(value)` — `UO.Alive(Any)`

**引数:** `value` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Alive]`](JA-Runtime-Helpers-A#helper-a8acc412a4772961).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](JA-Runtime-Helpers-F#helper-fdd5f51c4afe19ee).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](JA-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](JA-Runtime-Helpers-D#helper-dd3b909aab902f33): `IsDeadState(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**API の作成:** これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](JA-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-allprice"></a>

[Українська](UO-Commands-01#entry-api-uo-allprice) · [Русский](RU-UO-Commands-01#entry-api-uo-allprice) · [English](EN-UO-Commands-01#entry-api-uo-allprice) · [Deutsch](DE-UO-Commands-01#entry-api-uo-allprice) · [Français](FR-UO-Commands-01#entry-api-uo-allprice) · [Italiano](IT-UO-Commands-01#entry-api-uo-allprice) · [Español](ES-UO-Commands-01#entry-api-uo-allprice) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-allprice) · [日本語](JA-UO-Commands-01#entry-api-uo-allprice) · [한국어](KO-UO-Commands-01#entry-api-uo-allprice)

<a name="entry-api-uo-allprice-uoallprice"></a>
## UO.AllPrice

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-allprice-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.AllPrice();
void UO.AllPrice(object? price);
void UO.AllPrice(object? price, object? @type);
```

仕入先の在庫に品目を置いた後、自動価格入力を有効にします。チーム自体がアイテムを運ぶわけではありません。まずモードをオンにしてから、項目をドラッグします。価格は、対応するサーバーリクエストの後にのみ送信されます。 2 番目のパラメーターは、項目の TYPE をフィルターします。

<a name="entry-api-uo-allprice-引数"></a>
### 引数

- `price` — 最初のパラメータは、0 から 2147483647 までの公開アイテム/スタック全体の価格です。 125 は価格 125 を意味します。 0 - 明らかにゼロ価格 (サーバーで許可されていれば無料)、シャットダウンなし。負の値を指定するとモードがオフになります。引数なしのUO.AllPrice() を推奨します。
- `type` — 2 番目のオプションのパラメーターは、TYPE/0 から 65535 までのグラフィック、数値または 16 進文字列 (0x0EED など) です。 0 または不在 - あらゆるタイプ。アイテムのシリアル番号とオブジェクト名が適切ではありません。カラーはフィルタリングされていません。

<a name="entry-api-uo-allprice-戻り値"></a>
### 戻り値

void: 値がありません。 Activate AllPrice はアクティブ化を報告します。送信された価格の行は、サーバーによって確認された価格の受け入れではなく、応答が送信されたことを示します。

<a name="entry-api-uo-allprice-動作"></a>
### 動作

- このモードは、オフになるまで後続の転送に適用されます。包含/転送前にすでに保留されていた価格リクエストは、自動的には入力されません。ベンダー/ストアの名前変更リクエストには応答しません。
- コンテナがクライアントに知られている別の文字/NPC に属している必要があります。ベンダーを管理する権利と価格の妥当性はサーバーによってチェックされます。キャラクターの通常のバックパック、地面にあるチェスト、および土地には自動価格が適用されません。
- 標準ベンダーの場合、cliloc 1043303 価格リクエストはクライアントの言語に関係なく認識されます。 「価格を入力してください」、「価格を入力してください」、「価格を入力してください」、「価格を入力してください」、または「価格を入力してください」で始まるシステム テキスト プロンプトもサポートされています。不明な招待状は手動で応答するために残されます。
- ASCII および Unicode サーバー クエリがサポートされています。招待状が 10 秒以内に届かない場合、遅延返信はキャンセルされます。一括転送中はキューも停止します。すでに送信された返信は取り消されません。
- 他の TYPE アイテムには価格が付けられません。 MassMove が有効な場合、次の送信は価格リクエストが処理されるまで待機します。不明なリクエストまたは不適切なリクエストは、アイテムの混同を避けるためにキューを停止します。
- AllPrice() は保留中の価格をクリアし、モードをオフにします。 TerminateAll()、終了、死亡、またはカードの変更も自動価格をリセットします。このコマンドは、すでにリストされている製品の価格を変更しません。

<a name="entry-api-uo-allprice-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-allprice-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.AllPrice");
UO.AllPrice();
```

<a name="entry-api-uo-allprice-1任意のタイプの後続アイテムに対する単一の価格---直接スクリプト"></a>
#### 1。任意のタイプの後続アイテムに対する単一の価格 - 直接スクリプト

**引数と実行の流れ：**

- Price=125 — 各アイテムの合計価格。 type なし: すべてのタイプが適しています。
- 発売後、ベンダーの在庫に手動でアイテムを追加します。顧客は価格リクエストに 125 で応答します。後続の各アイテムには、スイッチがオフになるまで同じ価格が適用されます。
- Print はアクションが似ているだけです。この手順自体は何も転送しません。

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

<a name="entry-api-uo-allprice-2指定されたタイプのみの自動価格---スクリプト関数"></a>
#### 2。指定されたタイプのみの自動価格 - スクリプト関数

**引数と実行の流れ：**

- salePrice は価格=250 として送信されます。 itemType は、別製品の serial ではなく、type=0x0F7A として送信されます。
- 価格 250 は、表示されているスタック全体を指します。このコマンドは、価格にその中のユニット数を乗算しません。
- 他のタイプは自動応答なしのままです。これらの場合は、価格を手動で入力するか、別のフィルターで AllPrice を含めます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var itemType = "0x0F7A";
    var salePrice = 250;
    UO.AllPrice(salePrice, itemType);
    return null;
}
```

<a name="entry-api-uo-allprice-3アイテムを無料で明示的に公開する---スクリプト-クラス"></a>
#### 3。アイテムを無料で明示的に公開する - スクリプト クラス

**引数と実行の流れ：**

- Price=0 — 文字列 0 を価格としてサーバーに送信します。これはダイアログをキャンセルしたりシャットダウンしたりするものではありません。
- type=0x0F7A は、無料価格をこのタイプに制限します。無料セールの動作はサーバーのルールによって異なります。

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
        UO.AllPrice(0, "0x0F7A");
        return null;
    }
}
```

<a name="entry-api-uo-allprice-4自動価格設定を無効にする---直接スクリプト"></a>
#### 4。自動価格設定を無効にする - 直接スクリプト

**引数と実行の流れ：**

- 引数なし: モードはオフになり、保留中の応答は削除されます。
- サーバーによってすでに設定されている価格は変更されません。ユーザーは次の価格リクエストを自分で入力します。

<a name="entry-api-uo-allprice-shop-リスト--売買リスト"></a>
### Shop リスト / 売買リスト

[Shop リスト / 売買リスト](JA-Shop-Lists)

```csharp
UO.AllPrice();
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-allprice-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-allprice-uoallprice--uoallprice"></a>
#### `UO.AllPrice()` — `UO.AllPrice()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-A#helper-aed77d8ac966e6e8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](JA-Runtime-Helpers-5#helper-5b9f824779189978): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<a name="entry-api-uo-allprice-uoallpriceprice--uoallpriceany"></a>
#### `UO.AllPrice(price)` — `UO.AllPrice(Any)`

**引数:** `price` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-A#helper-aed77d8ac966e6e8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](JA-Runtime-Helpers-5#helper-5b9f824779189978): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<a name="entry-api-uo-allprice-uoallpriceprice-type--uoallpriceanyany"></a>
#### `UO.AllPrice(price, type)` — `UO.AllPrice(Any,Any)`

**引数:** `price` (Any), `type` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-A#helper-aed77d8ac966e6e8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](JA-Runtime-Helpers-5#helper-5b9f824779189978): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-alwaysrun"></a>

<a name="entry-api-uo-alwaysrun-uo-alwaysrun"></a>
<a name="entry-api-uo-alwaysrun-uoalwaysrun"></a>
## UO.AlwaysRun

[エントリーポイントの実装](JA-Runtime-Entry-Points#entry-uo-alwaysrun)

[Українська](UO-Topic-movement#uo-alwaysrun) · [English](EN-UO-Topic-movement#uo-alwaysrun) · [Русский](RU-UO-Topic-movement#uo-alwaysrun) · [Deutsch](DE-UO-Topic-movement#uo-alwaysrun) · [Français](FR-UO-Topic-movement#uo-alwaysrun) · [Italiano](IT-UO-Topic-movement#uo-alwaysrun) · [Español](ES-UO-Topic-movement#uo-alwaysrun) · [繁體中文](ZH-TW-UO-Topic-movement#uo-alwaysrun) · [日本語](JA-UO-Topic-movement#uo-alwaysrun) · [한국어](KO-UO-Topic-movement#uo-alwaysrun)

<a name="entry-api-uo-alwaysrun-c-シグネチャ"></a>
### C# シグネチャ

```csharp
int UO.AlwaysRun();
void UO.AlwaysRun(object? enabled);
```

<a name="entry-api-uo-alwaysrun-用途"></a>
### 用途

この実行の常時走行設定.

<a name="entry-api-uo-alwaysrun-パラメーター"></a>
### パラメーター

`value` — この実行の常時走行設定. `0` / `1`.

<a name="entry-api-uo-alwaysrun-戻り値"></a>
### 戻り値

`int` → CLR `int`.

初期値: `0`.

<a name="entry-api-uo-alwaysrun-有効範囲"></a>
### 有効範囲

この設定は現在のスクリプト実行に属します。新しい実行は独立したエンジン／チャットの既定値を一度だけコピーし、GUI の Profile は読みません。スクリプトの設定メソッドは GUI や実行中の他のスクリプトを変更しません。名前付きオブジェクト、型、装備セット、Ignore リスト、グローバル値は、記載された共有範囲を意図的に維持します。

単独のチャットコマンドは持続するエンジン環境を変更します。後続のコマンドはその値を読み、新しい実行はコピーします。実行中のスクリプトの値は変わりません。チャットの自動処理には専用のコントローラーがあり、コマンド終了後も動作します。GUI の自動処理は別の設定を使います。

<a name="entry-api-uo-alwaysrun-実際の動作"></a>
### 実際の動作

`InjectionRuntimeState.AlwaysRun → ScriptGameActionContext → PlayerMobile.Walk`.

この実行で true は `moveCheckStamina=0`、false は 1 を設定します。キャラクターの通り抜けには別の `moveThroughNPC` 閾値を使い、GUI IgnoreStamina は明示値を置き換えません。サーバーは移動を拒否できます。

[実行状態とゲーム設定](JA-Script-Gameplay-Settings)も参照してください。

<a name="entry-api-uo-alwaysrun-単独で実行できる例"></a>
### 単独で実行できる例

実行前に例の serial や名前を自分の値に置き換えてください。各ブロックは隠れたラッパーを持たない、完全に独立した `.csx` です。

```csharp
int current = UO.AlwaysRun();
UO.Print("AlwaysRun: " + current);
```

```csharp
int previous = UO.AlwaysRun();
UO.AlwaysRun(1);
UO.Print("Local running policy: " + UO.AlwaysRun());
UO.AlwaysRun(previous);
```

<a name="entry-api-uo-alwaysrun-チャットから実行"></a>
### チャットから実行

現在のチャット接頭辞を使います。初期値は `,` です。引数は空白で区切ります。読み取りは現在値を表示し、設定は結果を表示しません。Bool には `true`／`false` または `1`／`0` を使えます。空白を含む文字列と JSON 引数全体は引用符で囲んでください。C# とチャットは同じネイティブ登録を使います。

```text
,AlwaysRun 0
```


<a name="entry-api-uo-apinameexists"></a>

[Українська](UO-Commands-01#entry-api-uo-apinameexists) · [Русский](RU-UO-Commands-01#entry-api-uo-apinameexists) · [English](EN-UO-Commands-01#entry-api-uo-apinameexists) · [Deutsch](DE-UO-Commands-01#entry-api-uo-apinameexists) · [Français](FR-UO-Commands-01#entry-api-uo-apinameexists) · [Italiano](IT-UO-Commands-01#entry-api-uo-apinameexists) · [Español](ES-UO-Commands-01#entry-api-uo-apinameexists) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-apinameexists) · [日本語](JA-UO-Commands-01#entry-api-uo-apinameexists) · [한국어](KO-UO-Commands-01#entry-api-uo-apinameexists)

<a name="entry-api-uo-apinameexists-uoapinameexists"></a>
## UO.ApiNameExists

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-apinameexists-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.ApiNameExists(object? name);
```

呼び出されるネイティブ関数名の登録を確認します。

<a name="entry-api-uo-apinameexists-引数"></a>
### 引数

- `name` - 必須 string: 呼び出し表現ではなく、正確な登録名。大文字と小文字のスペースとエッジのスペースは重要ではありません。 UO。は自動的には追加されません。空の名前または不明な名前は 0 になります。ユーザーの手順は考慮されていません。

<a name="entry-api-uo-apinameexists-戻り値"></a>
### 戻り値

`int`：`1` は名前が登録済み、`0` は未登録です。C# では `result != 0` または `result == 0` を使用します。`int` と `true` または `false` は比較できません。登録はサーバーの動作完了を確認するものではありません。

<a name="entry-api-uo-apinameexists-動作"></a>
### 動作

<a name="entry-api-uo-apinameexists-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-apinameexists-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.ApiNameExists("UO.GetType");
UO.Print("ApiNameExists: " + Convert.ToString(result));
```

<a name="entry-api-uo-apinameexists-1-uoapinameexists---1---直接スクリプト"></a>
#### 1。 UO.ApiNameExists - 1 - 直接スクリプト

**引数と実行の流れ：**

- 最初の例では、明示的な UO を使用してゲーム名をテストします。そして 1 を返します。テストされる正確な名前と、それが必要な場合の引数の数が呼び出しに表示されます。

```csharp
return UO.ApiNameExists("UO.GetType");
```

<a name="entry-api-uo-apinameexists-2-uoapinameexists--2--スクリプト関数"></a>
#### 2。 UO.ApiNameExists — 2 — スクリプト関数

ネイティブ名の登録だけを確認します。`Convert.ToInt32` は .NET メソッドであり、UO API の登録ではないため、`ApiNameExists` は `0` を返します。このメソッドは通常の C# で利用できます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var name = "Convert.ToInt32";
    return UO.ApiNameExists(name);
    return null;
}
```

<a name="entry-api-uo-apinameexists-3-uoapinameexists---3---シナリオクラス"></a>
#### 3。 UO.ApiNameExists - 3 - シナリオクラス

各数値結果を `0` と比較した後、`&&` で 2 つの `bool` 値を組み合わせます。この名前の場合、結果は `false` です。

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
        return HasBoth("GetType", "UO.GetType");
        return null;
    }

    dynamic HasBoth(dynamic first, dynamic second)
    {
        return UO.ApiNameExists(first) != 0 && UO.ApiNameExists(second) != 0;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-apinameexists-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-apinameexists-uoapinameexistsname--uoapinameexistsstring"></a>
#### `UO.ApiNameExists(name)` — `UO.ApiNameExists(String)`

**引数:** `name` (String)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ApiNameExists`](JA-Runtime-Helpers-0#helper-0b04464a550f85ad).
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeApiName`](JA-Runtime-Helpers-6#helper-64f147eab42c6214): `NormalizeApiName(name)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int ApiNameExists(string name)

        {

            string normalized = NormalizeApiName(name);

            return metadata.NativeSubrutines.Any(definition =>

                definition.Name.Equals(normalized, StringComparison.OrdinalIgnoreCase)) ? 1 : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-apiparameterexists"></a>

[Українська](UO-Commands-01#entry-api-uo-apiparameterexists) · [Русский](RU-UO-Commands-01#entry-api-uo-apiparameterexists) · [English](EN-UO-Commands-01#entry-api-uo-apiparameterexists) · [Deutsch](DE-UO-Commands-01#entry-api-uo-apiparameterexists) · [Français](FR-UO-Commands-01#entry-api-uo-apiparameterexists) · [Italiano](IT-UO-Commands-01#entry-api-uo-apiparameterexists) · [Español](ES-UO-Commands-01#entry-api-uo-apiparameterexists) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-apiparameterexists) · [日本語](JA-UO-Commands-01#entry-api-uo-apiparameterexists) · [한국어](KO-UO-Commands-01#entry-api-uo-apiparameterexists)

<a name="entry-api-uo-apiparameterexists-uoapiparameterexists"></a>
## UO.ApiParameterExists

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-apiparameterexists-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.ApiParameterExists(object? name);
```

ランタイム値または名前付きオブジェクトが登録されているかどうかを確認します。

<a name="entry-api-uo-apiparameterexists-引数"></a>
### 引数

- `name` - 必須 string: 呼び出し表現ではなく、正確な登録名。大文字と小文字のスペースとエッジのスペースは重要ではありません。 UO。は自動的には追加されません。空の名前または不明な名前は 0 になります。ユーザーの手順は考慮されていません。

<a name="entry-api-uo-apiparameterexists-戻り値"></a>
### 戻り値

`int`：`1` は名前が登録済み、`0` は未登録です。C# では `result != 0` または `result == 0` を使用します。`int` と `true` または `false` は比較できません。登録はサーバーの動作完了を確認するものではありません。

<a name="entry-api-uo-apiparameterexists-動作"></a>
### 動作

<a name="entry-api-uo-apiparameterexists-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-apiparameterexists-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.ApiParameterExists("backpack");
UO.Print("ApiParameterExists: " + Convert.ToString(result));
```

<a name="entry-api-uo-apiparameterexists-1-uoapiparameterexists---1---直接スクリプト"></a>
#### 1。 UO.ApiParameterExists - 1 - 直接スクリプト

**引数と実行の流れ：**

- 最初の例では、明示的な UO を使用してゲーム名をテストします。そして 1 を返します。テストされる正確な名前と、それが必要な場合の引数の数が呼び出しに表示されます。

```csharp
return UO.ApiParameterExists("UO.GetHP");
```

<a name="entry-api-uo-apiparameterexists-2-uoapiparameterexists--2--スクリプト関数"></a>
#### 2。 UO.ApiParameterExists — 2 — スクリプト関数

登録済みの `backpack` セレクターを確認し、`1` を返します。C# メソッドの引数や、ゲーム内でのバックパックの存在を確認するものではありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var name = "backpack";
    return UO.ApiParameterExists(name);
    return null;
}
```

<a name="entry-api-uo-apiparameterexists-3-uoapiparameterexists---3---シナリオクラス"></a>
#### 3。 UO.ApiParameterExists - 3 - シナリオクラス

**引数と実行の流れ：**

- 3 番目の例には、完全なヘルパー関数が含まれています。削除された短い形式またはサポートされていないアリティを、利用可能な形式と比較します。パラメータ名、first、second、および count のパス名/カウントは変更されません。結果は、呼び出しチェックの場合は 0、値チェックの場合は 0:1 です。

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
        return CompareNames("GetHP", "UO.GetHP");
        return null;
    }

    dynamic CompareNames(dynamic first, dynamic second)
    {
        return Convert.ToString(UO.ApiParameterExists(first)) + ":" + Convert.ToString(UO.ApiParameterExists(second));
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-apiparameterexists-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-apiparameterexists-uoapiparameterexistsname--uoapiparameterexistsstring"></a>
#### `UO.ApiParameterExists(name)` — `UO.ApiParameterExists(String)`

**引数:** `name` (String)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ApiParameterExists`](JA-Runtime-Helpers-5#helper-5a06539c0d471ef3).
- [`InjectionScript.Runtime.Metadata.IntrinsicVariableExists`](JA-Runtime-Helpers-B#helper-b2372a7e4d1be25e): `metadata.IntrinsicVariableExists(value)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int ApiParameterExists(string name)

        {

            string value = (name ?? string.Empty).Trim();

            if (value.Length == 0)

                return 0;



            if (Metadata.ShortcutVariables.Any(item => item.Equals(value, StringComparison.OrdinalIgnoreCase)))

                return 1;



            return metadata.IntrinsicVariableExists(value) ? 1 : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-apisignatureexists"></a>

[Українська](UO-Commands-01#entry-api-uo-apisignatureexists) · [Русский](RU-UO-Commands-01#entry-api-uo-apisignatureexists) · [English](EN-UO-Commands-01#entry-api-uo-apisignatureexists) · [Deutsch](DE-UO-Commands-01#entry-api-uo-apisignatureexists) · [Français](FR-UO-Commands-01#entry-api-uo-apisignatureexists) · [Italiano](IT-UO-Commands-01#entry-api-uo-apisignatureexists) · [Español](ES-UO-Commands-01#entry-api-uo-apisignatureexists) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-apisignatureexists) · [日本語](JA-UO-Commands-01#entry-api-uo-apisignatureexists) · [한국어](KO-UO-Commands-01#entry-api-uo-apisignatureexists)

<a name="entry-api-uo-apisignatureexists-uoapisignatureexists"></a>
## UO.ApiSignatureExists

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-apisignatureexists-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.ApiSignatureExists(object? name, object? argumentCount);
```

指定された数の引数を使用して名前の登録をテストします。

<a name="entry-api-uo-apisignatureexists-引数"></a>
### 引数

- `name` - 必須 string: 呼び出し表現ではなく、正確な登録名。大文字と小文字のスペースとエッジのスペースは重要ではありません。 UO。は自動的には追加されません。空の名前または不明な名前は 0 になります。ユーザーの手順は考慮されていません。
- `argumentCount` — 必須 int: 明示的に渡されるオプションの引数を含む、位置引数の合計数。負の数量またはサポートされていない数量は 0 になります。引数自体の型はチェックされません。

<a name="entry-api-uo-apisignatureexists-戻り値"></a>
### 戻り値

`int`：`1` は名前が登録済み、`0` は未登録です。C# では `result != 0` または `result == 0` を使用します。`int` と `true` または `false` は比較できません。登録はサーバーの動作完了を確認するものではありません。

<a name="entry-api-uo-apisignatureexists-動作"></a>
### 動作

<a name="entry-api-uo-apisignatureexists-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-apisignatureexists-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.ApiSignatureExists("UO.GetType", 1);
UO.Print("ApiSignatureExists: " + Convert.ToString(result));
```

<a name="entry-api-uo-apisignatureexists-1-uoapisignatureexists---1---直接スクリプト"></a>
#### 1。 UO.ApiSignatureExists - 1 - 直接スクリプト

**引数と実行の流れ：**

- 最初の例では、明示的な UO を使用してゲーム名をテストします。そして 1 を返します。テストされる正確な名前と、それが必要な場合の引数の数が呼び出しに表示されます。

```csharp
return UO.ApiSignatureExists("UO.GetType",1);
```

<a name="entry-api-uo-apisignatureexists-2-uoapisignatureexists--2--スクリプト関数"></a>
#### 2。 UO.ApiSignatureExists — 2 — スクリプト関数

`UO.FindType` の引数が 1 個と 0 個の形式を確認します。結果は文字列 `"1:0"` です。引数なしの形式は登録されていません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    return Convert.ToString(UO.ApiSignatureExists("UO.FindType", 1)) + ":" + Convert.ToString(UO.ApiSignatureExists("UO.FindType", 0));
    return null;
}
```

<a name="entry-api-uo-apisignatureexists-3-uoapisignatureexists---3---シナリオクラス"></a>
#### 3。 UO.ApiSignatureExists - 3 - シナリオクラス

**引数と実行の流れ：**

- 3 番目の例には、完全なヘルパー関数が含まれています。削除された短い形式またはサポートされていないアリティを、利用可能な形式と比較します。パラメータ名、first、second、および count のパス名/カウントは変更されません。結果は、呼び出しチェックの場合は 0、値チェックの場合は 0:1 です。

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
        return CheckForm("UO.GetType", 0);
        return null;
    }

    dynamic CheckForm(dynamic name, dynamic count)
    {
        return UO.ApiSignatureExists(name, count);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-apisignatureexists-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-apisignatureexists-uoapisignatureexistsname-argumentcount--uoapisignatureexistsstringinteger"></a>
#### `UO.ApiSignatureExists(name, argumentCount)` — `UO.ApiSignatureExists(String,Integer)`

**引数:** `name` (String), `argumentCount` (Integer)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ApiSignatureExists`](JA-Runtime-Helpers-3#helper-300ad5ea123b474b).
- [`InjectionScript.Runtime.Metadata.NativeSubrutineExists`](JA-Runtime-Helpers-D#helper-d277bd32545f6cd4): `metadata.NativeSubrutineExists(NormalizeApiName(name), argumentCount)`.
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeApiName`](JA-Runtime-Helpers-6#helper-64f147eab42c6214): `NormalizeApiName(name)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int ApiSignatureExists(string name, int argumentCount)

            => metadata.NativeSubrutineExists(NormalizeApiName(name), argumentCount) ? 1 : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-arm"></a>

[Українська](UO-Commands-02#entry-api-uo-arm) · [Русский](RU-UO-Commands-02#entry-api-uo-arm) · [English](EN-UO-Commands-01#entry-api-uo-arm) · [Deutsch](DE-UO-Commands-01#entry-api-uo-arm) · [Français](FR-UO-Commands-01#entry-api-uo-arm) · [Italiano](IT-UO-Commands-01#entry-api-uo-arm) · [Español](ES-UO-Commands-01#entry-api-uo-arm) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-arm) · [日本語](JA-UO-Commands-01#entry-api-uo-arm) · [한국어](KO-UO-Commands-01#entry-api-uo-arm)

<a name="entry-api-uo-arm-uoarm"></a>
## UO.Arm

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-arm-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.Arm(object? name);
```

以前に保存した名前付きの武器と盾のセットを復元します。

<a name="entry-api-uo-arm-引数"></a>
### 引数

- `name` — 「travel」や「battle」などのセットの文字列名。名前では大文字と小文字が区別されません。衣服と武器のセットは別々に保存されます。両方に同じ名前を使用できます。これは ID のものやファイル名ではありません。 SetDress のみが名前の不在を許可します。その場合、DressSavedSet/EquipDressSet に対して別のセットが記録されます。

<a name="entry-api-uo-arm-戻り値"></a>
### 戻り値

void - 値なし。別の回線で電話してください。結果を割り当てたり、true と比較したりしないでください。保存および削除すると、機器ではなくエントリが変更されます。

<a name="entry-api-uo-arm-動作"></a>
### 動作

- 服装: レイヤー3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24。武器: 1 と 2 のみ。髪、ひげ、バックパック、動物、銀行はこれらのセットには含まれません。
- すでにロードされている特定のserial は独自のレイヤーに記録されます。同じ名前を再度保存すると、エントリが置き換えられます。空のレイヤーも意味があります。復元すると、対応する占有レイヤーが独自のバックパックに解放されます。したがって、完全に空のセットを保存すると、そのレイヤーからオブジェクトが削除されます。
- セットは実行時の状態で保存されます。呼び出し自体はファイルを作成せず、セットが別のプロファイルまたは新しいランタイムに転送されることを保証しません。まず、目的のセットを使用済みの状態で保存します。クライアントの一般的な状態のロード/保存は別のメカニズムです。
- 現在と保存されたものとの完全一致 ID 繰り返し使用/育成することなくスキップされました。不足している商品を類似商品と交換することはできません type。 1 つの操作が失敗しても、成功した操作がキャンセルされることはなく、他の操作の試みが妨げられることもありません。自動ロールバックはありません。接続とロードされたものが必要です。取り外すと本物のバックパックになります。
- UO.Set("equipfordress", 0) はアイテムの使用要求を選択します (初期モード)。ゼロ以外の値 - ピックアップ/装備。目的のウェアラブル レイヤーは両方のモードでチェックされます。すでに着用しているアイテムを繰り返し使用しても切り替えることはできません。 DressSpeed はリクエストが受け入れられた後に有効となり、撤回はさらに DropDelay を考慮します。
- Dress と Arm は失敗しても void を返します。リクエストが受け入れられたというメッセージは、サーバーによる確認を意味するものではありません。継続が着用に依存する場合は、限定的な期待を持って実際のレイヤーを確認してください。
- [UO.SetDress](JA-UO-Commands-24#entry-api-uo-setdress) · [UO.Dress](JA-UO-Commands-05#entry-api-uo-dress) · [UO.DressSavedSet](JA-UO-Commands-06#entry-api-uo-dresssavedset) · [UO.SetArm](JA-UO-Commands-24#entry-api-uo-setarm) · [UO.Arm](JA-UO-Commands-01#entry-api-uo-arm) · [UO.DressSpeed](JA-UO-Commands-06#entry-api-uo-dressspeed)

<a name="entry-api-uo-arm-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-arm-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.Arm");
UO.Arm("battle");
```

<a name="entry-api-uo-arm-1直接使用---直接スクリプト"></a>
#### 1。直接使用 - 直接スクリプト

**引数と実行の流れ：**

- 必要なセットは、同じ実行時状態で以前に保存する必要があります。各復元の直前に SetDress/SetArm を呼び出さないでください。これにより、ターゲットが現在の項目で上書きされます。

```csharp
UO.Arm("battle");
```

<a name="entry-api-uo-arm-2名前とクエリモード---スクリプト関数"></a>
#### 2。名前とクエリモード - スクリプト関数

**引数と実行の流れ：**

- ゼロ以外の equipfordress はピックアップ/装備を選択します。 350 — ミリ秒 DressSpeed。これらの設定は、例の後も実行時に残ります。脱着と着用はサーバーによって決定されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Set("equipfordress", 1);
    UO.DressSpeed(350);
    UO.Arm("battle");
    return null;
}
```

<a name="entry-api-uo-arm-3完全なヘルパー-スクリプト---スクリプト-クラス"></a>
#### 3。完全なヘルパー スクリプト - スクリプト クラス

**引数と実行の流れ：**

- lasttarget — ID 以前に保存されたセットに含める必要があるもの。コントロール層 3 は靴、1 は右手を意味します。 AwaitSlot は、100 ミリ秒の一時停止で20 までのチェックを行い、コマンドを繰り返しません。これにより、セット全体ではなく、選択した項目のみが確認されます。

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
        var expected = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(expected == 0))
        {
            return 0;
        }

        UO.Arm("battle");
        return AwaitSlot(1, expected);
        return null;
    }

    dynamic AwaitSlot(dynamic layer, dynamic expected)
    {
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == expected))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-arm-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-arm-uoarmname--uoarmstring"></a>
#### `UO.Arm(name)` — `UO.Arm(String)`

**引数:** `name` (String)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Arm`](JA-Runtime-Helpers-F#helper-f63ff3905cab5841).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](JA-Runtime-Helpers-2#helper-22a9a43fecdb5dc9): `Equip(name, armSets, weaponLayers, "Weapon set requests processed.", "No weapons set with setarm.")`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void Arm(string name)

            => Equip(name, armSets, weaponLayers, "Weapon set requests processed.", "No weapons set with setarm.");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-armor"></a>

[Українська](UO-Commands-02#entry-api-uo-armor) · [Русский](RU-UO-Commands-02#entry-api-uo-armor) · [English](EN-UO-Commands-01#entry-api-uo-armor) · [Deutsch](DE-UO-Commands-01#entry-api-uo-armor) · [Français](FR-UO-Commands-01#entry-api-uo-armor) · [Italiano](IT-UO-Commands-01#entry-api-uo-armor) · [Español](ES-UO-Commands-01#entry-api-uo-armor) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-armor) · [日本語](JA-UO-Commands-01#entry-api-uo-armor) · [한국어](KO-UO-Commands-01#entry-api-uo-armor)

<a name="entry-api-uo-armor-uoarmor"></a>
## UO.Armor

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-armor-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.Armor();
```

現在のキャラクターの抵抗フィールド (物理的な鎧/抵抗) を読み取ります。

<a name="entry-api-uo-armor-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-armor-戻り値"></a>
### 戻り値

int は、クライアント モデルの署名付きステータス値 -32768..32767 です。負の値は保持されます。 0 は、実際のレジスタンス、データの欠如、プレーヤーの紛失/破壊である可能性があります。 GetResist は、不明なセレクターに対して 0 も与えます。 bool、ID、スキルや耐性の制限ではありません。 1 は成功ではなく、1 ポイントを意味します。

<a name="entry-api-uo-armor-動作"></a>
### 動作

- このコマンドには引数はかかりません。上記の正確な署名を使用してください。
- 現在の Player が存在し、破棄されていない場合、ゲーム スレッドの読み取りには Player.PhysicalResistance がかかります。それ以外の場合は、0。装備はソートされず、ボーナスは再計算されず、ステータスは要求されず、更新を待つこともありません。現在のゴーストは破壊されたプレイヤーと同等ではありません。
- PhysicalResistance - サーバー アーマー/ステータス フィールド: クラシック サーバーはアーマー レーティングを送信でき、耐性のあるルールは物理耐性を送信できます。 API は一方から他方への変換を行わず、ダメージ軽減のパーセンテージを計算しません。 Armor と物理エイリアスは同じフィールドを読み取ります。
- CharacterStatus は、名前、健康状態、自身の特性を変更する前に必要な本体をチェックし、各抵抗ワードを符号付き Int16 に変換します。トリミングされた必須ボディは以前のデータを変更しません。オプションの末尾 type 6 も同じルールを保持します。抵抗コマンドはそこから最大制限を読み取りません。
- 呼び出しごとに、ローカル データが新たに読み取られます。変数にはスナップショットが保存されます。個々の読み取りは異なるサーバー更新を受信する場合があります。ゼロ以外の結果は接続をテストしません。ゼロには値を指定することも、データを指定しないこともできます。
- これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。 C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-armor-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-armor-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.Armor();
UO.Print("Armor: " + Convert.ToString(result));
```

<a name="entry-api-uo-armor-1保存された値を印刷---直接スクリプト"></a>
#### 1。保存された値を印刷 - 直接スクリプト

**引数と実行の流れ：**

- value には 1 回の呼び出しの結果が格納されます。 Convert.ToString はログの数値をフォーマットします。議論はありません。自分の文字を読み取ることができます。

```csharp
var value = UO.Armor();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-armor-2-2-つの画像を比較---スクリプト関数"></a>
#### 2。 2 つの画像を比較 - スクリプト関数

**引数と実行の流れ：**

- 前後の間には UO.Wait(500) ミリ秒があります。差がマイナスになることもあります。中間更新が失われる可能性があります。一時停止は例を指しており、遅延 API ではありません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Armor();
    await Delay(500);
    var after = UO.Armor();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-armor-3完全な最小抵抗テスト関数---スクリプト-クラス"></a>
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

        var value = UO.Armor();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-armor-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-armor-uoarmor--uoarmor"></a>
#### `UO.Armor()` — `UO.Armor()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-1#helper-122de3509b6c7202).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](JA-Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "armor": return new InjectionValue(bridge.Armor);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


