[Українська](UO-Topic-mouse-keyboard) · [Русский](RU-UO-Topic-mouse-keyboard) · [English](EN-UO-Topic-mouse-keyboard) · [Deutsch](DE-UO-Topic-mouse-keyboard) · [Français](FR-UO-Topic-mouse-keyboard) · [Italiano](IT-UO-Topic-mouse-keyboard) · [Español](ES-UO-Topic-mouse-keyboard) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard) · [日本語](JA-UO-Topic-mouse-keyboard) · [한국어](KO-UO-Topic-mouse-keyboard)

# マウスとキーボード

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

マウスとキーボードの入力。画面座標、ワールドセル、ガンプ内の座標は意味が異なります。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| Click | [UO.Click](JA-UO-Topic-mouse-keyboard#uo-click) |
| LClick | [UO.LClick](JA-UO-Topic-mouse-keyboard#uo-lclick) |
| RClick | [UO.RClick](JA-UO-Topic-mouse-keyboard#uo-rclick) |
| DoubleClick | [UO.LDblClick](JA-UO-Topic-mouse-keyboard#uo-ldblclick) · [UO.RDblClick](JA-UO-Topic-mouse-keyboard#uo-rdblclick) |
| KeyPress | [UO.KeyPress](JA-UO-Topic-mouse-keyboard#uo-keypress) |
| Press | [UO.Press](JA-UO-Topic-mouse-keyboard#uo-press) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### 入力

[UO.Click](JA-UO-Topic-mouse-keyboard#uo-click) · [UO.LClick](JA-UO-Topic-mouse-keyboard#uo-lclick) · [UO.RClick](JA-UO-Topic-mouse-keyboard#uo-rclick) · [UO.LDblClick](JA-UO-Topic-mouse-keyboard#uo-ldblclick) · [UO.RDblClick](JA-UO-Topic-mouse-keyboard#uo-rdblclick) · [UO.KeyPress](JA-UO-Topic-mouse-keyboard#uo-keypress) · [UO.Press](JA-UO-Topic-mouse-keyboard#uo-press)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.LClick

[パラメータ、結果、およびすべてのシナリオ](JA-UO-Topic-mouse-keyboard#uo-lclick)

```csharp
UO.LClick(100, 100);
```

### UO.KeyPress

[パラメータ、結果、およびすべてのシナリオ](JA-UO-Topic-mouse-keyboard#uo-keypress)

```csharp
UO.KeyPress(0x70);
```

## コマンドの完全なリファレンス

---

<a name="uo-click"></a>
## UO.Click

[Українська](UO-Topic-mouse-keyboard#uo-click) · [Русский](RU-UO-Topic-mouse-keyboard#uo-click) · [English](EN-UO-Topic-mouse-keyboard#uo-click) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-click) · [Français](FR-UO-Topic-mouse-keyboard#uo-click) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-click) · [Español](ES-UO-Topic-mouse-keyboard#uo-click) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-click) · [日本語](JA-UO-Topic-mouse-keyboard#uo-click) · [한국어](KO-UO-Topic-mouse-keyboard#uo-click)

<a name="uo-click-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.Click(object? name);
```

GameActions.SingleClick 経由でオブジェクトのシングルクリックを送信します。

<a name="uo-click-引数"></a>
### 引数

- `name` — オブジェクトのシリアル番号、または self/backpack/lasttarget/saved オブジェクトのサポートされている名前。数値文字列と 0x 文字列は実行時に解決されます。

<a name="uo-click-戻り値"></a>
### 戻り値

void - 戻り値はありません。

<a name="uo-click-動作"></a>
### 動作

- Click は、ObjectChecked を介してリンクを解決します。 ClickOnObject はまず serial に Arg を使用し、Click(int) を呼び出します。これはアイテムの署名/情報のリクエストであり、DoubleClick またはアイテムの使用ではありません。サーバーの応答は非同期で届きます。

<a name="uo-click-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-click-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.Click");
UO.Click("self");
```

<a name="uo-click-1キャラクターをクリック---直接スクリプト"></a>
#### 1。キャラクターをクリック - 直接スクリプト

**引数と実行の流れ：**

- シングルクリックがselfに送信されます。

```csharp
UO.Click("self");
```

<a name="uo-click-2最後のターゲットをクリック---スクリプト関数"></a>
#### 2。最後のターゲットをクリック - スクリプト関数

**引数と実行の流れ：**

- 送信する前に、ターゲットがローカルに存在するかどうかがチェックされます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.Click(target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-click-3バックパック---スクリプト-クラスをクリックします"></a>
#### 3。バックパック - スクリプト クラスをクリックします。

**引数と実行の流れ：**

- バックパックをシングルクリックしても、ダブルクリックのように開きません。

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
        var bag = UO.Backpack();
        if (Truth(bag != 0))
        {
            UO.Click(bag);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-click-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-click-uoclickname--uoclickany"></a>
#### `UO.Click(name)` — `UO.Click(Any)`

**引数:** `name` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Click`](JA-Runtime-Helpers-4#helper-49dc839cfccb5dba).
- [`InjectionScript.Runtime.InjectionApiUO.ObjectChecked`](JA-Runtime-Helpers-E#helper-e3fd377b33eb7902): `ObjectChecked(name, id => Click(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.Click`](JA-Runtime-Helpers-C#helper-c3c0e744ec0ddecc): `Click(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void Click(InjectionValue name) => ObjectChecked(name, id => Click(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-keypress"></a>
## UO.KeyPress

[Українська](UO-Topic-mouse-keyboard#uo-keypress) · [Русский](RU-UO-Topic-mouse-keyboard#uo-keypress) · [English](EN-UO-Topic-mouse-keyboard#uo-keypress) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-keypress) · [Français](FR-UO-Topic-mouse-keyboard#uo-keypress) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-keypress) · [Español](ES-UO-Topic-mouse-keyboard#uo-keypress) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-keypress) · [日本語](JA-UO-Topic-mouse-keyboard#uo-keypress) · [한국어](KO-UO-Topic-mouse-keyboard#uo-keypress)

<a name="uo-keypress-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.KeyPress(object? key);
void UO.KeyPress(object? key, object? count);
void UO.KeyPress(object? key, object? count, object? delay);
```

1 つ以上の仮想キーの押下を合成します。

<a name="uo-keypress-引数"></a>
### 引数

- `key` - int 仮想キー Windows、byte に縮小されます。これは文字列ではなく、ID ターゲットでもありません。
- `count` — オプションの繰り返し回数、デフォルトは 1。 0/ネガティブ - 押すことも待つこともありません。
- `delay` - 最後のボタンを含め、各ボタンを押すたびにミリ秒単位のオプションの一時停止。デフォルトは 105 です。この機能によるさらなる制限なしに、ブリッジWait によって送信されます。

<a name="uo-keypress-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-keypress-動作"></a>
### 動作

- Press はすべてのフォームを KeyPress に転送します。 KeyPress はループ count>0 を実行します: ブリッジ。KeyPress(キー)、ブリッジ。Wait(遅延)、カウント--。ブリッジは user32 keybd_event をダウン/アップに送信します。
- 入力フォーカスを使用して Graphics ClassicUO を開く必要があります。それ以外の場合、RequireGameInput はエラーをスローします。クリックすると現在のインターフェイス/マクロが処理されますが、サーバー コマンドの結果は返されません。

<a name="uo-keypress-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-keypress-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.KeyPress");
UO.KeyPress(0x70);
```

<a name="uo-keypress-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 1 つ以上の仮想キーの押下を合成します。

```csharp
UO.KeyPress(0x70);
```

<a name="uo-keypress-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Press はすべてのフォームを KeyPress に転送します。 KeyPress はループ count>0 を実行します: ブリッジ。KeyPress(キー)、ブリッジ。Wait(遅延)、カウント--。ブリッジは user32 keybd_event をダウン/アップに送信します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.KeyPress(0x70, 2, 250);
    return null;
}
```

<a name="uo-keypress-3完全なヘルパー関数---スクリプト-クラス"></a>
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
        UO.KeyPress(0x70, 0);
        UO.Print("Zero count sends no key");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-keypress-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-keypress-uokeypresskey--uokeypressinteger"></a>
#### `UO.KeyPress(key)` — `UO.KeyPress(Integer)`

**引数:** `key` (Integer)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](JA-Runtime-Helpers-B#helper-bf13ca12b8aed727).
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](JA-Runtime-Helpers-E#helper-e08ad21e0d20a63d): `KeyPress(key, 1)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key) => KeyPress(key, 1);
```

<a name="uo-keypress-uokeypresskey-count--uokeypressintegerinteger"></a>
#### `UO.KeyPress(key, count)` — `UO.KeyPress(Integer,Integer)`

**引数:** `key` (Integer), `count` (Integer)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](JA-Runtime-Helpers-E#helper-e08ad21e0d20a63d).
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](JA-Runtime-Helpers-4#helper-40017d6d528c3ba6): `KeyPress(key, count, 105)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key, int count) => KeyPress(key, count, 105);
```

<a name="uo-keypress-uokeypresskey-count-delay--uokeypressintegerintegerinteger"></a>
#### `UO.KeyPress(key, count, delay)` — `UO.KeyPress(Integer,Integer,Integer)`

**引数:** `key` (Integer), `count` (Integer), `delay` (Integer)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](JA-Runtime-Helpers-4#helper-40017d6d528c3ba6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.KeyPress`](JA-Runtime-Helpers-F#helper-f2bbd82ff5829c85): `bridge.KeyPress(key)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](JA-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(delay)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key, int count, int delay)

        {

            while (count > 0)

            {

                bridge.KeyPress(key);

                bridge.Wait(delay);

                count--;

            }

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-lclick"></a>
## UO.LClick

[Українська](UO-Topic-mouse-keyboard#uo-lclick) · [Русский](RU-UO-Topic-mouse-keyboard#uo-lclick) · [English](EN-UO-Topic-mouse-keyboard#uo-lclick) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-lclick) · [Français](FR-UO-Topic-mouse-keyboard#uo-lclick) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-lclick) · [Español](ES-UO-Topic-mouse-keyboard#uo-lclick) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-lclick) · [日本語](JA-UO-Topic-mouse-keyboard#uo-lclick) · [한국어](KO-UO-Topic-mouse-keyboard#uo-lclick)

<a name="uo-lclick-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.LClick(object? x, object? y);
```

マウスの 1 回のクリック (左ボタン) を合成します。

<a name="uo-lclick-引数"></a>
### 引数

- `x` — 世界座標ではなく、ClassicUO ウィンドウ ピクセルの int X。
- `y` — 世界座標ではなく、ClassicUO ウィンドウ ピクセルの int Y。

<a name="uo-lclick-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-lclick-動作"></a>
### 動作

- Bridge は WarpMouse(x,y) を呼び出し、Mouse.Position と SDL_WarpMouseInWindow を更新してから、MouseButton を 1 回ダウン/アップします。ダブルクリックの間に一時停止はありません。
- 入力フォーカスのある開いた ClassicUO グラフィックス ウィンドウが必要です。それ以外の場合、RequireGameInput は InvalidOperationException をスローします。 user32 Mouse_even は Windows で使用できます。ドットの下のボタン/オブジェクトは、現在のインターフェイスによって異なります。

<a name="uo-lclick-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-lclick-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.LClick");
UO.LClick(100, 100);
```

<a name="uo-lclick-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- マウスの 1 回のクリック (左ボタン) を合成します。

```csharp
UO.LClick(100, 100);
```

<a name="uo-lclick-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Bridge は WarpMouse(x,y) を呼び出し、Mouse.Position と SDL_WarpMouseInWindow を更新してから、MouseButton を 1 回ダウン/アップします。ダブルクリックの間に一時停止はありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = 120;
    var y = 140;
    UO.LClick(x, y);
    return null;
}
```

<a name="uo-lclick-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 入力フォーカスのある開いた ClassicUO グラフィックス ウィンドウが必要です。それ以外の場合、RequireGameInput は InvalidOperationException をスローします。 user32 Mouse_even は Windows で使用できます。ドットの下のボタン/オブジェクトは、現在のインターフェイスによって異なります。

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.LClick(x, y);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-lclick-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-lclick-uolclickx-y--uolclickintegerinteger"></a>
#### `UO.LClick(x, y)` — `UO.LClick(Integer,Integer)`

**引数:** `x` (Integer), `y` (Integer)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.LClick`](JA-Runtime-Helpers-B#helper-b2a0be5ea5699171).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LClick`](JA-Runtime-Helpers-E#helper-ee3bc2e231659a50): `bridge.LClick(x, y)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void LClick(int x, int y) => bridge.LClick(x, y);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-ldblclick"></a>
## UO.LDblClick

[Українська](UO-Topic-mouse-keyboard#uo-ldblclick) · [Русский](RU-UO-Topic-mouse-keyboard#uo-ldblclick) · [English](EN-UO-Topic-mouse-keyboard#uo-ldblclick) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-ldblclick) · [Français](FR-UO-Topic-mouse-keyboard#uo-ldblclick) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-ldblclick) · [Español](ES-UO-Topic-mouse-keyboard#uo-ldblclick) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-ldblclick) · [日本語](JA-UO-Topic-mouse-keyboard#uo-ldblclick) · [한국어](KO-UO-Topic-mouse-keyboard#uo-ldblclick)

<a name="uo-ldblclick-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.LDblClick(object? x, object? y);
```

マウスのダブルクリック: 左ボタンを合成します。

<a name="uo-ldblclick-引数"></a>
### 引数

- `x` — 世界座標ではなく、ClassicUO ウィンドウ ピクセルの int X。
- `y` — 世界座標ではなく、ClassicUO ウィンドウ ピクセルの int Y。

<a name="uo-ldblclick-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-ldblclick-動作"></a>
### 動作

- Bridge は WarpMouse(x,y) を呼び出し、Mouse.Position と SDL_WarpMouseInWindow を更新し、次に MouseButton を 2 回ダウン/アップします。ダブルクリックの間に一時停止はありません。
- 入力フォーカスのある開いた ClassicUO グラフィックス ウィンドウが必要です。それ以外の場合、RequireGameInput は InvalidOperationException をスローします。 user32 Mouse_even は Windows で使用できます。ドットの下のボタン/オブジェクトは、現在のインターフェイスによって異なります。

<a name="uo-ldblclick-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-ldblclick-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.LDblClick");
UO.LDblClick(100, 100);
```

<a name="uo-ldblclick-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- マウスのダブルクリック: 左ボタンを合成します。

```csharp
UO.LDblClick(100, 100);
```

<a name="uo-ldblclick-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Bridge は WarpMouse(x,y) を呼び出し、Mouse.Position と SDL_WarpMouseInWindow を更新し、次に MouseButton を 2 回ダウン/アップします。ダブルクリックの間に一時停止はありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = 120;
    var y = 140;
    UO.LDblClick(x, y);
    return null;
}
```

<a name="uo-ldblclick-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 入力フォーカスのある開いた ClassicUO グラフィックス ウィンドウが必要です。それ以外の場合、RequireGameInput は InvalidOperationException をスローします。 user32 Mouse_even は Windows で使用できます。ドットの下のボタン/オブジェクトは、現在のインターフェイスによって異なります。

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.LDblClick(x, y);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-ldblclick-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-ldblclick-uoldblclickx-y--uoldblclickintegerinteger"></a>
#### `UO.LDblClick(x, y)` — `UO.LDblClick(Integer,Integer)`

**引数:** `x` (Integer), `y` (Integer)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.LDblClick`](JA-Runtime-Helpers-B#helper-bf2a627e05e1d679).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LDblClick`](JA-Runtime-Helpers-5#helper-5e8a900043d0a164): `bridge.LDblClick(x, y)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void LDblClick(int x, int y) => bridge.LDblClick(x, y);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-press"></a>
## UO.Press

[Українська](UO-Topic-mouse-keyboard#uo-press) · [Русский](RU-UO-Topic-mouse-keyboard#uo-press) · [English](EN-UO-Topic-mouse-keyboard#uo-press) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-press) · [Français](FR-UO-Topic-mouse-keyboard#uo-press) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-press) · [Español](ES-UO-Topic-mouse-keyboard#uo-press) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-press) · [日本語](JA-UO-Topic-mouse-keyboard#uo-press) · [한국어](KO-UO-Topic-mouse-keyboard#uo-press)

<a name="uo-press-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.Press(object? key);
void UO.Press(object? key, object? count);
void UO.Press(object? key, object? count, object? delay);
```

1 つ以上の仮想キーの押下を合成します。

<a name="uo-press-引数"></a>
### 引数

- `key` - int 仮想キー Windows、byte に縮小されます。これは文字列ではなく、ID ターゲットでもありません。
- `count` — オプションの繰り返し回数、デフォルトは 1。 0/ネガティブ - 押すことも待つこともありません。
- `delay` - 最後のボタンを含め、各ボタンを押すたびにミリ秒単位のオプションの一時停止。デフォルトは 105 です。この機能によるさらなる制限なしに、ブリッジWait によって送信されます。

<a name="uo-press-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-press-動作"></a>
### 動作

- Press はすべてのフォームを KeyPress に転送します。 KeyPress はループ count>0 を実行します: ブリッジ。KeyPress(キー)、ブリッジ。Wait(遅延)、カウント--。ブリッジは user32 keybd_event をダウン/アップに送信します。
- 入力フォーカスを使用して Graphics ClassicUO を開く必要があります。それ以外の場合、RequireGameInput はエラーをスローします。クリックすると現在のインターフェイス/マクロが処理されますが、サーバー コマンドの結果は返されません。

<a name="uo-press-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-press-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.Press");
UO.Press(0x70);
```

<a name="uo-press-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 1 つ以上の仮想キーの押下を合成します。

```csharp
UO.Press(0x70);
```

<a name="uo-press-2明示的なオプション---スクリプト関数"></a>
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

<a name="uo-press-3完全なヘルパー関数---スクリプト-クラス"></a>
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
<a name="uo-press-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-press-uopresskey--uopressinteger"></a>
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

<a name="uo-press-uopresskey-count--uopressintegerinteger"></a>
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

<a name="uo-press-uopresskey-count-delay--uopressintegerintegerinteger"></a>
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

---

<a name="uo-rclick"></a>
## UO.RClick

[Українська](UO-Topic-mouse-keyboard#uo-rclick) · [Русский](RU-UO-Topic-mouse-keyboard#uo-rclick) · [English](EN-UO-Topic-mouse-keyboard#uo-rclick) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-rclick) · [Français](FR-UO-Topic-mouse-keyboard#uo-rclick) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-rclick) · [Español](ES-UO-Topic-mouse-keyboard#uo-rclick) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-rclick) · [日本語](JA-UO-Topic-mouse-keyboard#uo-rclick) · [한국어](KO-UO-Topic-mouse-keyboard#uo-rclick)

<a name="uo-rclick-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.RClick(object? x, object? y);
```

マウスの 1 回のクリック、つまり右ボタンを合成します。

<a name="uo-rclick-引数"></a>
### 引数

- `x` — 世界座標ではなく、ClassicUO ウィンドウ ピクセルの int X。
- `y` — 世界座標ではなく、ClassicUO ウィンドウ ピクセルの int Y。

<a name="uo-rclick-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-rclick-動作"></a>
### 動作

- Bridge は WarpMouse(x,y) を呼び出し、Mouse.Position と SDL_WarpMouseInWindow を更新してから、MouseButton を 1 回ダウン/アップします。ダブルクリックの間に一時停止はありません。
- 入力フォーカスのある開いた ClassicUO グラフィックス ウィンドウが必要です。それ以外の場合、RequireGameInput は InvalidOperationException をスローします。 user32 Mouse_even は Windows で使用できます。ドットの下のボタン/オブジェクトは、現在のインターフェイスによって異なります。

<a name="uo-rclick-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-rclick-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.RClick");
UO.RClick(100, 100);
```

<a name="uo-rclick-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- マウスの 1 回のクリック、つまり右ボタンを合成します。

```csharp
UO.RClick(100, 100);
```

<a name="uo-rclick-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Bridge は WarpMouse(x,y) を呼び出し、Mouse.Position と SDL_WarpMouseInWindow を更新してから、MouseButton を 1 回ダウン/アップします。ダブルクリックの間に一時停止はありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = 120;
    var y = 140;
    UO.RClick(x, y);
    return null;
}
```

<a name="uo-rclick-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 入力フォーカスのある開いた ClassicUO グラフィックス ウィンドウが必要です。それ以外の場合、RequireGameInput は InvalidOperationException をスローします。 user32 Mouse_even は Windows で使用できます。ドットの下のボタン/オブジェクトは、現在のインターフェイスによって異なります。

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.RClick(x, y);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-rclick-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-rclick-uorclickx-y--uorclickintegerinteger"></a>
#### `UO.RClick(x, y)` — `UO.RClick(Integer,Integer)`

**引数:** `x` (Integer), `y` (Integer)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RClick`](JA-Runtime-Helpers-E#helper-edca463230848e48).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RClick`](JA-Runtime-Helpers-3#helper-37aafedad230a938): `bridge.RClick(x, y)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void RClick(int x, int y) => bridge.RClick(x, y);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-rdblclick"></a>
## UO.RDblClick

[Українська](UO-Topic-mouse-keyboard#uo-rdblclick) · [Русский](RU-UO-Topic-mouse-keyboard#uo-rdblclick) · [English](EN-UO-Topic-mouse-keyboard#uo-rdblclick) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-rdblclick) · [Français](FR-UO-Topic-mouse-keyboard#uo-rdblclick) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-rdblclick) · [Español](ES-UO-Topic-mouse-keyboard#uo-rdblclick) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-rdblclick) · [日本語](JA-UO-Topic-mouse-keyboard#uo-rdblclick) · [한국어](KO-UO-Topic-mouse-keyboard#uo-rdblclick)

<a name="uo-rdblclick-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.RDblClick(object? x, object? y);
```

マウスのダブルクリック、つまり右ボタンを合成します。

<a name="uo-rdblclick-引数"></a>
### 引数

- `x` — 世界座標ではなく、ClassicUO ウィンドウ ピクセルの int X。
- `y` — 世界座標ではなく、ClassicUO ウィンドウ ピクセルの int Y。

<a name="uo-rdblclick-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-rdblclick-動作"></a>
### 動作

- Bridge は WarpMouse(x,y) を呼び出し、Mouse.Position と SDL_WarpMouseInWindow を更新し、次に MouseButton を 2 回ダウン/アップします。ダブルクリックの間に一時停止はありません。
- 入力フォーカスのある開いた ClassicUO グラフィックス ウィンドウが必要です。それ以外の場合、RequireGameInput は InvalidOperationException をスローします。 user32 Mouse_even は Windows で使用できます。ドットの下のボタン/オブジェクトは、現在のインターフェイスによって異なります。

<a name="uo-rdblclick-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-rdblclick-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.RDblClick");
UO.RDblClick(100, 100);
```

<a name="uo-rdblclick-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- マウスのダブルクリック、つまり右ボタンを合成します。

```csharp
UO.RDblClick(100, 100);
```

<a name="uo-rdblclick-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Bridge は WarpMouse(x,y) を呼び出し、Mouse.Position と SDL_WarpMouseInWindow を更新し、次に MouseButton を 2 回ダウン/アップします。ダブルクリックの間に一時停止はありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = 120;
    var y = 140;
    UO.RDblClick(x, y);
    return null;
}
```

<a name="uo-rdblclick-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 入力フォーカスのある開いた ClassicUO グラフィックス ウィンドウが必要です。それ以外の場合、RequireGameInput は InvalidOperationException をスローします。 user32 Mouse_even は Windows で使用できます。ドットの下のボタン/オブジェクトは、現在のインターフェイスによって異なります。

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.RDblClick(x, y);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-rdblclick-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-rdblclick-uordblclickx-y--uordblclickintegerinteger"></a>
#### `UO.RDblClick(x, y)` — `UO.RDblClick(Integer,Integer)`

**引数:** `x` (Integer), `y` (Integer)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RDblClick`](JA-Runtime-Helpers-6#helper-6a68a1150730bca4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RDblClick`](JA-Runtime-Helpers-E#helper-e9d0cde1421da7f8): `bridge.RDblClick(x, y)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void RDblClick(int x, int y) => bridge.RDblClick(x, y);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
