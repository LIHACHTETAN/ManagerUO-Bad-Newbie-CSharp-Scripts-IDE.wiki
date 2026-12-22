# UO コマンド 26

<a name="entry-api-uo-skilllockstate"></a>

[Українська](UO-Commands-28#entry-api-uo-skilllockstate) · [Русский](RU-UO-Commands-28#entry-api-uo-skilllockstate) · [English](EN-UO-Commands-22#entry-api-uo-skilllockstate) · [Deutsch](DE-UO-Commands-23#entry-api-uo-skilllockstate) · [Français](FR-UO-Commands-24#entry-api-uo-skilllockstate) · [Italiano](IT-UO-Commands-23#entry-api-uo-skilllockstate) · [Español](ES-UO-Commands-23#entry-api-uo-skilllockstate) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-skilllockstate) · [日本語](JA-UO-Commands-26#entry-api-uo-skilllockstate) · [한국어](KO-UO-Commands-24#entry-api-uo-skilllockstate)

<a name="entry-api-uo-skilllockstate-uoskilllockstate"></a>
## UO.SkillLockState

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-skilllockstate-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.SkillLockState(object? skillName, object? skillState);
```

スキルモードへの変更を要求します。

<a name="entry-api-uo-skilllockstate-引数"></a>
### 引数

- `skillName` - 必要なスキル: "Mining" や "Animal Lore" などのクライアント データの名前、または 0 から Skills.Length − 1 までの 10 進数のインデックス、数値または文字列。名前の大文字と小文字は重要ではありません。末尾のスペースは削除され、_ はスペースに置き換えられます。インデックスは件名のIDや1のインデックスではありません。数値文字列は常にインデックスを意味します。
- `skillState` — 必須モード: 0 — 増加、1 — 減少、2 — ブロック。これらは 3 つのコードであり、bool ではありません。 true/false は、すべてのモードの名前を置き換えるわけではありません。

<a name="entry-api-uo-skilllockstate-戻り値"></a>
### 戻り値

void - 戻り値はありません。結果を成功/エラーとして使用したり、true と比較したりすることはできません。その後の読み取りでは、サーバーの確認ではなく、ローカル モデルが表示されます。

<a name="entry-api-uo-skilllockstate-動作"></a>
### 動作

- 有効なリクエストは 1 つのパケットを GameActions 経由で送信し、すぐにローカル モードを変更します。サーバーは独自の制限を適用できます。スキルやステータスの上昇は保証されません。不明なスキル、無効なインデックス/モード、欠落文字はパッケージなしでは無視されます。
- 必要なスキル: "Mining" や "Animal Lore" などのクライアント データの名前、または 0 から Skills.Length − 1 までの 10 進数のインデックス、数値または文字列。名前の大文字と小文字は重要ではありません。末尾のスペースは削除され、_ はスペースに置き換えられます。インデックスは件名の ID や 1 のインデックスではありません。数値文字列は常にインデックスを意味します。
- ExecuteClientApiCompatibility はコマンドブランチを選択します。 Text はスキル セレクターを読み取り、Arg は数値とモードを読み取ります。変換できない引数は、変換エラーで呼び出しに失敗する可能性があります。

<a name="entry-api-uo-skilllockstate-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-skilllockstate-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.SkillLockState");
UO.SkillLockState("Mining", 2);
```

<a name="entry-api-uo-skilllockstate-1読み取りと出力---直接スクリプト"></a>
#### 1。読み取りと出力 - 直接スクリプト

**引数と実行の流れ：**

- この例では、セレクターと、録音時のモードが明示的に指定されています。最初の行では、スキルを名前で選択するか、特性を番号で選択します。 Print は結果のみを印刷します。

```csharp
var selector = "Mining";
var mode = 2;
UO.SkillLockState(selector, mode);
UO.Print(Convert.ToString(UO.GetSkillLockState(selector)));
```

<a name="entry-api-uo-skilllockstate-2条件または比較で適用---スクリプト関数"></a>
#### 2。条件または比較で適用 - スクリプト関数

**引数と実行の流れ：**

- しきい値 95.1 とモード 0/1/2 は例として示されています。 −1はモードを変更する前にチェックされます。書き込み後は、ローカル コピーのみが読み取られます。サーバーの応答を待っているわけではありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var selector = "Mining";
    var before = UO.GetSkillLockState(selector);
    if (Truth(before >= 0) && Truth(before <= 2))
    {
        UO.SkillLockState(selector, 0);
        UO.Print(Convert.ToString(UO.GetSkillLockState(selector)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-skilllockstate-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- すべてのヘルパー コードは Main の下に示されています。セレクターはスキル/特性を選択し、モードは記録モードを設定します。 ReadValue/ReadMode 元の番号を返します。 ApplyMode は引数をチェックし、アクションを実行しますが、値を返しません。読み取り例のUO.Wait(1000) は 2 つの画像を分離します。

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
        ApplyMode("Mining", 2);
        return null;
    }

    void ApplyMode(dynamic selector, dynamic mode)
    {
        if (Truth(mode < 0) || Truth(mode > 2))
        {
            return;
        }

        if (Truth(UO.GetSkillLockState(selector) < 0))
        {
            return;
        }

        UO.SkillLockState(selector, mode);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-skilllockstate-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-skilllockstate-uoskilllockstateskillname-skillstate--uoskilllockstateanyany"></a>
#### `UO.SkillLockState(skillName, skillState)` — `UO.SkillLockState(Any,Any)`

**引数:** `skillName` (Any), `skillState` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-A#helper-a6bbf283af267e7a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSkillLockState`](JA-Runtime-Helpers-E#helper-ed1b5b511a5836cd): `bridge.SetSkillLockState(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "setskilllockstate":

                case "skilllockstate": bridge.SetSkillLockState(Text(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-skillval"></a>

[Українська](UO-Commands-28#entry-api-uo-skillval) · [Русский](RU-UO-Commands-28#entry-api-uo-skillval) · [English](EN-UO-Commands-22#entry-api-uo-skillval) · [Deutsch](DE-UO-Commands-23#entry-api-uo-skillval) · [Français](FR-UO-Commands-24#entry-api-uo-skillval) · [Italiano](IT-UO-Commands-23#entry-api-uo-skillval) · [Español](ES-UO-Commands-23#entry-api-uo-skillval) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-skillval) · [日本語](JA-UO-Commands-26#entry-api-uo-skillval) · [한국어](KO-UO-Commands-24#entry-api-uo-skillval)

<a name="entry-api-uo-skillval-uoskillval"></a>
## UO.SkillVal

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-skillval-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.SkillVal(object? skillName);
int UO.SkillVal(object? skill, object? variant);
```

スキルまたはそのモード/成長のレガシー値を読み取ります。

<a name="entry-api-uo-skillval-引数"></a>
### 引数

- `variant` - オプションの int: 0 - 有効値 (デフォルト)、1 - 基本値、2 - 実行時のこのスキルの最初の読み取りからの基本値の増加、3 - ブロッキング モード。
- `skillName` — ランタイム辞書 skillNameToSkillId からの名前 (例: 「Mining」)。大文字と小文字は重要ではありませんが、スペースは削除されず、_ は置換されません。この従来の関数の数値テキストはインデックスではありません。不明な名前はメッセージを表示し、0 を与えます。
- `skill` — ランタイム辞書 skillNameToSkillId からの名前 (例: 「Mining」)。大文字と小文字は重要ではありませんが、スペースは削除されず、_ は置換されません。この従来の関数の数値テキストはインデックスではありません。不明な名前はメッセージを表示し、0 を与えます。

<a name="entry-api-uo-skillval-戻り値"></a>
### 戻り値

int: オプション 0/1/2 - スキルポイントの 10 分の 1 (951 = 95.1);オプション 3 - モード 0/1/2 またはプレーヤー/スキルがない場合は -1。不明な名前/変種は 0 を与えます。プレーヤーが存在せず、base=0 が存在しない場合を含め、base が保存されたベースライン ランタイムよりも低い場合、オプション 2 は負の値になる可能性があります。ここはboolではありません。

<a name="entry-api-uo-skillval-動作"></a>
### 動作

- バリアントを選択する前に SkillBaseVal が取得され、スキルが初めて読み取られる場合はベースラインが保存されます。したがって、variant=0/1/3 を読み取っても、将来の成長のバリアント =2 の開始点が設定されます。
- 間違ったバリアントではメッセージが表示され、0 が表示されますが、ベースラインはすでに作成されている可能性があります。 GetSkillValue/GetSkillCurrentValue の値はdouble メガネで測定され、スケールが異なります。

<a name="entry-api-uo-skillval-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-skillval-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.SkillVal("Mining");
UO.Print("SkillVal: " + Convert.ToString(result));
```

<a name="entry-api-uo-skillval-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- スキルまたはそのモード/成長のレガシー値を読み取ります。

```csharp
UO.Print(UO.SkillVal("Mining"));
UO.Print(UO.SkillVal("Mining", 1));
```

<a name="entry-api-uo-skillval-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- バリアントを選択する前に SkillBaseVal が取得され、スキルが初めて読み取られる場合はベースラインが保存されます。したがって、variant=0/1/3 を読み取っても、将来の成長のバリアント =2 の開始点が設定されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var baseline = UO.SkillVal("Mining", 2);
    UO.Wait(1000);
    UO.Print(UO.SkillVal("Mining", 2) - baseline);
    return null;
}
```

<a name="entry-api-uo-skillval-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 間違ったバリアントではメッセージが表示され、0 が表示されますが、ベースラインはすでに作成されている可能性があります。 GetSkillValue/GetSkillCurrentValue の値はdouble メガネで測定され、スケールが異なります。

<a name="entry-api-uo-skillval-スキル"></a>
### スキル

[スキル](JA-Skill-Catalog)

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
        var lockMode = UO.SkillVal("Mining", 3);
        if (Truth(lockMode == 2))
        {
            UO.Print("Skill locked");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-skillval-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-skillval-uoskillvalskillname--uoskillvalstring"></a>
#### `UO.SkillVal(skillName)` — `UO.SkillVal(String)`

**引数:** `skillName` (String)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.SkillVal`](JA-Runtime-Helpers-C#helper-cd2c5ac597adcd0a).
- [`InjectionScript.Runtime.InjectionApiUO.SkillVal`](JA-Runtime-Helpers-F#helper-ffca0e5f05af8228): `SkillVal(skillName, 0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int SkillVal(string skillName) => SkillVal(skillName, 0);
```

<a name="entry-api-uo-skillval-uoskillvalskill-variant--uoskillvalanyany"></a>
#### `UO.SkillVal(skill, variant)` — `UO.SkillVal(Any,Any)`

**引数:** `skill` (Any), `variant` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [SkillVal]`](JA-Runtime-Helpers-6#helper-6aed10a9d1f6aee8).
- [`InjectionScript.Runtime.InjectionApiUO.SkillVal`](JA-Runtime-Helpers-F#helper-ffca0e5f05af8228): `SkillVal(values[0].ToString(), NumberConversions.ToInt(values[1]))`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](JA-Runtime-Helpers-6#helper-62aab63838058ca3): `values[0].ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(SkillVal(values[0].ToString(), NumberConversions.ToInt(values[1])))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-snap"></a>

[Українська](UO-Commands-28#entry-api-uo-snap) · [Русский](RU-UO-Commands-28#entry-api-uo-snap) · [English](EN-UO-Commands-22#entry-api-uo-snap) · [Deutsch](DE-UO-Commands-23#entry-api-uo-snap) · [Français](FR-UO-Commands-24#entry-api-uo-snap) · [Italiano](IT-UO-Commands-23#entry-api-uo-snap) · [Español](ES-UO-Commands-23#entry-api-uo-snap) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-snap) · [日本語](JA-UO-Commands-26#entry-api-uo-snap) · [한국어](KO-UO-Commands-24#entry-api-uo-snap)

<a name="entry-api-uo-snap-uosnap"></a>
## UO.Snap

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-snap-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.Snap();
int UO.Snap(object? name);
int UO.Snap(object? name, object? quality);
int UO.Snap(object? file, object? quality, object? includeUI);
```

クライアントのグラフィックス ウィンドウのスナップショットを保存します。

<a name="entry-api-uo-snap-引数"></a>
### 引数

- `name` — オプションのファイル名。 .jpg/.jpeg は JPEG を選択し、その他/なしは PNG を選択します。名前からディレクトリが削除されます。ベース名のみが使用されます。
- `file` — オプションのファイル名。 .jpg/.jpeg は JPEG を選択し、その他/なしは PNG を選択します。名前からディレクトリが削除されます。ベース名のみが使用されます。
- `quality` — オプションの int、デフォルトは 100、1..100 に限定されます。 JPEG に影響します。 PNG は非可逆品質を使用しません。
- `includeUI` - オプションの bool、デフォルトの true。 falseはUIを使わずに世界/照明を描きます。

<a name="entry-api-uo-snap-戻り値"></a>
### 戻り値

数値フラグ int: 1 - 画像ファイルが保存されました、 0 - キャプチャ/書き込みエラー。グラフィックス ウィンドウがないと、RequireGameView は TakeScreenshot の前にエラーをスローします。

<a name="entry-api-uo-snap-動作"></a>
### 動作

- TakeScreenshot は ExecutablePath/Data/Client/Screenshots に書き込み、無効な名前文字をクリアし、空の場合は日付によって名前を自動的に選択し、既存のファイルがある場合は _2/_3 を追加します。任意の絶対パスは使用しません。
- UI を使用するとバックバッファを読み取ります。 UI がない場合は RenderTarget2D が作成され、世界がレンダリングされます。 JPEG は復元により一時的に FNA_GRAPHICS_JPEG_SAVE_QUALITY を設定します。 PNG SaveAsPng。 TakeScreenshot 内のエラーはログに記録され、0 として与えられます。

<a name="entry-api-uo-snap-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-snap-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.Snap();
UO.Print("Snap: " + Convert.ToString(result));
```

<a name="entry-api-uo-snap-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- クライアントのグラフィックス ウィンドウのスナップショットを保存します。

```csharp
UO.Print(UO.Snap());
```

<a name="entry-api-uo-snap-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- TakeScreenshot は ExecutablePath/Data/Client/Screenshots に書き込み、無効な名前文字をクリアし、空の場合は日付によって名前を自動的に選択し、既存のファイルがある場合は _2/_3 を追加します。任意の絶対パスは使用しません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.Snap("manual-example.jpg", 85));
    return null;
}
```

<a name="entry-api-uo-snap-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- UI を使用するとバックバッファを読み取ります。 UI がない場合は RenderTarget2D が作成され、世界がレンダリングされます。 JPEG は復元により一時的に FNA_GRAPHICS_JPEG_SAVE_QUALITY を設定します。 PNG SaveAsPng。 TakeScreenshot 内のエラーはログに記録され、0 として与えられます。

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
        UO.Print(UO.Snap("manual-world.png", 100, false));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-snap-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-snap-uosnap--uosnap"></a>
#### `UO.Snap()` — `UO.Snap()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](JA-Runtime-Helpers-D#helper-dc807891033dd955).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](JA-Runtime-Helpers-2#helper-2a14269a99e31840): `bridge.Snap(null, 100, true)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Snap() => bridge.Snap(null, 100, true);
```

<a name="entry-api-uo-snap-uosnapname--uosnapstring"></a>
#### `UO.Snap(name)` — `UO.Snap(String)`

**引数:** `name` (String)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](JA-Runtime-Helpers-D#helper-df92ca5d6a13eed2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](JA-Runtime-Helpers-2#helper-2a14269a99e31840): `bridge.Snap(name, 100, true)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Snap(string name) => bridge.Snap(name, 100, true);
```

<a name="entry-api-uo-snap-uosnapname-quality--uosnapstringinteger"></a>
#### `UO.Snap(name, quality)` — `UO.Snap(String,Integer)`

**引数:** `name` (String), `quality` (Integer)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](JA-Runtime-Helpers-7#helper-73e809a5f83cd494).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](JA-Runtime-Helpers-2#helper-2a14269a99e31840): `bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), true)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Snap(string name, int quality) => bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), true);
```

<a name="entry-api-uo-snap-uosnapfile-quality-includeui--uosnapanyanyany"></a>
#### `UO.Snap(file, quality, includeUI)` — `UO.Snap(Any,Any,Any)`

**引数:** `file` (Any), `quality` (Any), `includeUI` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Snap]`](JA-Runtime-Helpers-B#helper-bd5c7087ebd39f47).
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](JA-Runtime-Helpers-7#helper-7a14a2c9e3eca7f4): `Snap(values[0].ToString(), NumberConversions.ToInt(values[1]), ToBoolean(values[2]))`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](JA-Runtime-Helpers-6#helper-62aab63838058ca3): `values[0].ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](JA-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[2])`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(Snap(values[0].ToString(), NumberConversions.ToInt(values[1]), ToBoolean(values[2])))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-snoop"></a>

[Українська](UO-Commands-28#entry-api-uo-snoop) · [Русский](RU-UO-Commands-28#entry-api-uo-snoop) · [English](EN-UO-Commands-22#entry-api-uo-snoop) · [Deutsch](DE-UO-Commands-23#entry-api-uo-snoop) · [Français](FR-UO-Commands-24#entry-api-uo-snoop) · [Italiano](IT-UO-Commands-23#entry-api-uo-snoop) · [Español](ES-UO-Commands-23#entry-api-uo-snoop) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-snoop) · [日本語](JA-UO-Commands-26#entry-api-uo-snoop) · [한국어](KO-UO-Commands-24#entry-api-uo-snoop)

<a name="entry-api-uo-snoop-uosnoop"></a>
## UO.Snoop

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-snoop-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.Snoop();
void UO.Snoop(object? container);
```

コンテナ/オブジェクトを使用し、通常はそれを開くように要求します。

<a name="entry-api-uo-snoop-引数"></a>
### 引数

- `container` - オプションの serial/エイリアス。デフォルトはブリッジLastTargetです。このコマンドは、IsContainer または所属をチェックしません。

<a name="entry-api-uo-snoop-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="entry-api-uo-snoop-動作"></a>
### 動作

- ExecuteLegacyManualAlias は、bridge.UseObject(Arg(0,bridge.LastTarget)) を呼び出します。これは通常の double クリック リクエストであり、スヌーピング スキル用の個別のクライアント アルゴリズムではありません。
- Bridge はゲーム ストリームでリクエストを送信します。サーバールールが適用されます。確認を待つ組み込み機能はありません。

<a name="entry-api-uo-snoop-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-snoop-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.Snoop");
UO.Snoop();
```

<a name="entry-api-uo-snoop-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- コンテナ/オブジェクトを使用し、通常はそれを開くように要求します。

```csharp
UO.Snoop();
```

<a name="entry-api-uo-snoop-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- ExecuteLegacyManualAlias は、bridge.UseObject(Arg(0,bridge.LastTarget)) を呼び出します。これは通常の double クリック リクエストであり、スヌーピング スキル用の個別のクライアント アルゴリズムではありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsContainer("lasttarget")))
    {
        UO.Snoop("lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-snoop-3完全なヘルパー関数---スクリプト-クラス"></a>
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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.Snoop(id);
            UO.Wait(500);
            UO.Print(UO.GetContent(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-snoop-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-snoop-uosnoop--uosnoop"></a>
#### `UO.Snoop()` — `UO.Snoop()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-1#helper-1cab56e6adce20d0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](JA-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](JA-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](JA-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "snoop": bridge.UseObject(Arg(0, bridge.LastTarget)); break;
```

<a name="entry-api-uo-snoop-uosnoopcontainer--uosnoopany"></a>
#### `UO.Snoop(container)` — `UO.Snoop(Any)`

**引数:** `container` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-1#helper-1cab56e6adce20d0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](JA-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](JA-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](JA-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "snoop": bridge.UseObject(Arg(0, bridge.LastTarget)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-sound"></a>

[Українська](UO-Commands-28#entry-api-uo-sound) · [Русский](RU-UO-Commands-28#entry-api-uo-sound) · [English](EN-UO-Commands-22#entry-api-uo-sound) · [Deutsch](DE-UO-Commands-23#entry-api-uo-sound) · [Français](FR-UO-Commands-24#entry-api-uo-sound) · [Italiano](IT-UO-Commands-23#entry-api-uo-sound) · [Español](ES-UO-Commands-23#entry-api-uo-sound) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-sound) · [日本語](JA-UO-Commands-26#entry-api-uo-sound) · [한국어](KO-UO-Commands-24#entry-api-uo-sound)

<a name="entry-api-uo-sound-uosound"></a>
## UO.Sound

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-sound-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.Sound(object? soundId);
```

サウンドを再生するのは、 ID クライアントのリソースから。

<a name="entry-api-uo-sound-引数"></a>
### 引数

- `soundId` - int ID リソースサウンド UO; WAV へのパスや期間ではありません。

<a name="entry-api-uo-sound-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="entry-api-uo-sound-動作"></a>
### 動作

- ExecuteLegacyManualAlias は Bridge.PlaySound を呼び出します。ここで、RequireGameView("PlaySound").Audio.PlaySound(sound) はゲーム スレッドで実行されます。
- オーディオ付きのグラフィックス ウィンドウが開いている必要があります。エラー GUI が見つからないと通話が終了する場合があります。この void コマンドは再生結果を返しません。ローカル ファイルの場合は、PlayWav を使用します。

<a name="entry-api-uo-sound-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-sound-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.Sound");
UO.Sound(0x0040);
```

<a name="entry-api-uo-sound-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- サウンドを再生するのは、 ID クライアントのリソースから。

```csharp
UO.Sound(0x0040);
```

<a name="entry-api-uo-sound-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- ExecuteLegacyManualAlias は Bridge.PlaySound を呼び出します。ここで、RequireGameView("PlaySound").Audio.PlaySound(sound) はゲーム スレッドで実行されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var soundId = 0x0040;
    UO.Sound(soundId);
    return null;
}
```

<a name="entry-api-uo-sound-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- オーディオ付きのグラフィックス ウィンドウが開いている必要があります。エラー GUI が見つからないと通話が終了する場合があります。この Unit コマンドは再生結果を返しません。ローカル ファイルの場合は、PlayWav を使用します。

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
        UO.Sound(0x0040);
        UO.Wait(250);
        UO.Print("Sound request made");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-sound-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-sound-uosoundsoundid--uosoundany"></a>
#### `UO.Sound(soundId)` — `UO.Sound(Any)`

**引数:** `soundId` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-3#helper-37309b211b6d5c48).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PlaySound`](JA-Runtime-Helpers-A#helper-abbca7b8e344f051): `bridge.PlaySound(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](JA-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "sound": bridge.PlaySound(Arg(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-specmove"></a>

[Українська](UO-Commands-28#entry-api-uo-specmove) · [Русский](RU-UO-Commands-28#entry-api-uo-specmove) · [English](EN-UO-Commands-22#entry-api-uo-specmove) · [Deutsch](DE-UO-Commands-23#entry-api-uo-specmove) · [Français](FR-UO-Commands-24#entry-api-uo-specmove) · [Italiano](IT-UO-Commands-23#entry-api-uo-specmove) · [Español](ES-UO-Commands-23#entry-api-uo-specmove) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-specmove) · [日本語](JA-UO-Commands-26#entry-api-uo-specmove) · [한국어](KO-UO-Commands-24#entry-api-uo-specmove)

<a name="entry-api-uo-specmove-uospecmove"></a>
## UO.Specmove

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-specmove-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.Specmove(object? direction);
void UO.Specmove(object? direction, object? running);
```

1 つのステップ要求をブリッジに直接送信します。

<a name="entry-api-uo-specmove-引数"></a>
### 引数

- `direction` — int;方向と7 daët 0..7 N、NE、E、SE、S、SW、W、NW。
- `running` - オプションの数値フラグ int: 0/なし - 歩行、非ゼロ - ランニング。

<a name="entry-api-uo-specmove-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="entry-api-uo-specmove-動作"></a>
### 動作

- ExecuteLegacyManualAlias は、bridge.Step(方向 & 7、実行中!= 0) を呼び出し、すべての結果コード 0/2/3/4/5/7; を破棄します。 voidは外に戻ります。これは 1 つのステップ/ターンであり、ルートではありません。 Step ～ 10000 ミリ秒以内の待機は維持されますが、スクリプトは確認応答、失敗、またはタイムアウト コードを受け取りません。
- ブランチは、UO.Step からの実行時条件 MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor を満たしていません。 Bridge/Player.Walk 自体とサーバーは引き続き動きをチェックします。
- ゲーム ストリームの QueueStep は、プレーヤー、接続、方向、キュー、テンポ、ローカル トラフィックをチェックします。 Player.Walk の前に、各呼び出しはシーケンスと Walker の確認/拒否の世代を個別に記録します。次に、このスナップショットとともに Result を返します。 Step と保留中の StepControlled は、次のリクエストの共通フィールドではなく、この保存されたペアのみをチェックします。代わりのプレーヤー/ウォーカーは一般的な拒否で待機を終了します。別の通常のコマンドを確認しても、このステップは確認されません。移動を伴わない回転は別のケースのままです。

<a name="entry-api-uo-specmove-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-specmove-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.Specmove");
UO.Specmove(0);
```

<a name="entry-api-uo-specmove-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 1 つのステップ要求をブリッジに直接送信します。

```csharp
UO.Specmove(0);
```

<a name="entry-api-uo-specmove-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- ExecuteLegacyManualAlias は、bridge.Step(direction&7,running!=0) を呼び出し、返された 1/0 を破棄します。これは 1 つのステップであり、座標へのパスではありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Specmove(2, 1);
    return null;
}
```

<a name="entry-api-uo-specmove-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- ブランチは、UO.Step からの実行時条件 MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor を満たしていません。 Bridge/Player.Walk 自体とサーバーは引き続き動きをチェックします。

<a name="entry-api-uo-specmove-標準走行速度"></a>
### 標準走行速度

最小ステップ間隔: ウォーキング - ウォーキング 400 ミリ秒、ランニング 200 ミリ秒。乗車 - ウォーキング 200 ミリ秒、ランニング 100 ミリ秒。

これらは標準的なクライアント制限であり、シャードに対して自動的に定義される設定ではありません。サーバーの速度とフライト モードは個別にカウントされます。スクリプト タイマーは動作を遅くする可能性がありますが、これらの制限は軽減されません。

ステップ、ルート、Follow、マウス/キー コントロール、マップはキャラクターの共有キューを使用します。サーバーによるルートの置き換え、方向転換、または位置の調整では、ステップ要求後の残りの一時停止はキャンセルされません。遅延の後は、ドロップされたフレームを補うための高速バーストはありません。確認を待っていたり、障害物があったり、コミュニケーションが不十分だったりすると、動きが遅くなる可能性があります。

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
        var before = UO.GetX();
        UO.Specmove(2, 0);
        UO.Wait(500);
        UO.Print(UO.GetX() - before);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-specmove-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-specmove-uospecmovedirection--uospecmoveany"></a>
#### `UO.Specmove(direction)` — `UO.Specmove(Any)`

**引数:** `direction` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-B#helper-b8c13070340c2688).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Step`](JA-Runtime-Helpers-C#helper-c70034395d6b6275): `bridge.Step(Arg(0) & 7, arguments.Length > 1 && Arg(1) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](JA-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "specmove": bridge.Step(Arg(0) & 7, arguments.Length > 1 && Arg(1) != 0); break;
```

<a name="entry-api-uo-specmove-uospecmovedirection-running--uospecmoveanyany"></a>
#### `UO.Specmove(direction, running)` — `UO.Specmove(Any,Any)`

**引数:** `direction` (Any), `running` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-B#helper-b8c13070340c2688).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Step`](JA-Runtime-Helpers-C#helper-c70034395d6b6275): `bridge.Step(Arg(0) & 7, arguments.Length > 1 && Arg(1) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](JA-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "specmove": bridge.Step(Arg(0) & 7, arguments.Length > 1 && Arg(1) != 0); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-stam"></a>

[Українська](UO-Commands-28#entry-api-uo-stam) · [Русский](RU-UO-Commands-28#entry-api-uo-stam) · [English](EN-UO-Commands-22#entry-api-uo-stam) · [Deutsch](DE-UO-Commands-23#entry-api-uo-stam) · [Français](FR-UO-Commands-24#entry-api-uo-stam) · [Italiano](IT-UO-Commands-23#entry-api-uo-stam) · [Español](ES-UO-Commands-23#entry-api-uo-stam) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-stam) · [日本語](JA-UO-Commands-26#entry-api-uo-stam) · [한국어](KO-UO-Commands-24#entry-api-uo-stam)

<a name="entry-api-uo-stam-uostam"></a>
## UO.Stam

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-stam-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.Stam();
```

ローカルモデルから現在のスタミナを読み取ります。

<a name="entry-api-uo-stam-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-stam-戻り値"></a>
### 戻り値

int は、パーセンテージや bool ではなく、Stamina フィールドの値です。 0 は、実際の値または欠損データを示す可能性があります。ゼロ最大値を除数として使用することはできません。他人のmobile の場合、意味がわからない可能性があります。 HP/HitsMax には、正確なポイントではなく、相対的なサーバー スケールが含まれる場合があります。 HP=0 は死亡を証明するものではありません。これには Dead/IsDead があります。

<a name="entry-api-uo-stam-動作"></a>
### 動作

- このコマンドはステータスをオープンせず、サーバーの更新も要求しません。クライアントは、すでにロードされているデータのみを読み取ります。特性を変更せず、パケットを送信しません。
- 結果は別の読み物になります。 Exists と次の挑戦の間に世界は変わるかもしれません。複数のクエリはアトミック スナップショットを形成しません。
- オブジェクトを読み取るとき、World.Get は欠落しているものまたは IsDestroyed を拒否し、結果は 0 になります。 HP/HitsMax は、これらのフィールドを持つ項目を含めてエンティティから読み取られます。 Mana/Stamina - モバイル専用。引数なしでselfをお読みください。パラメーターのない同じ名前のバリアントには、必ずしも ID を持つバリアントがあるとは限りません: シグネチャを参照してください。
- 引数なしで読み取ると、プレーヤーが見つからないか破壊された場合にも 0 が返されます。これは、World.Get 経由のフォームだけでなく、直接の Mana/Stamina とその最大値にも適用されます。死んだキャラクターが存在しても値を保持できます。

<a name="entry-api-uo-stam-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-stam-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.Stam();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-stam-1キャラクターの値を出力します---直接スクリプト"></a>
#### 1。キャラクターの値を出力します - 直接スクリプト

**引数と実行の流れ：**

- 引数なしの呼び出しは self となります。 value には 1 つの数値が格納されます。Convert.ToString はメッセージのみに変換されます。

```csharp
var value = UO.Stam();
UO.Print("Stam: " + Convert.ToString(value));
```

<a name="entry-api-uo-stam-2チェックまたは計算に値を適用---スクリプト関数"></a>
#### 2。チェックまたは計算に値を適用 - スクリプト関数

**引数と実行の流れ：**

- このフィールドに適用されたしきい値または計算が表示されます。条件内の数値は設定例であり、サーバーの制限ではありません。最大値で割る前に、その正性がチェックされます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Stam();
    if (Truth(value < 15))
    {
        UO.Print("Known stamina is below the movement threshold of 15");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-stam-3完全なヘルパー関数-readvalue---スクリプト-クラス"></a>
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
        return UO.Stam();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-stam-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-stam-uostam--uostam"></a>
#### `UO.Stam()` — `UO.Stam()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-C#helper-c9871fdc0f4a45d2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](JA-Runtime-Helpers-E#helper-eb1c328eaa78d880): `bridge.Stamina`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "stam": return new InjectionValue(bridge.Stamina);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-stamina"></a>

[Українська](UO-Commands-28#entry-api-uo-stamina) · [Русский](RU-UO-Commands-29#entry-api-uo-stamina) · [English](EN-UO-Commands-22#entry-api-uo-stamina) · [Deutsch](DE-UO-Commands-23#entry-api-uo-stamina) · [Français](FR-UO-Commands-24#entry-api-uo-stamina) · [Italiano](IT-UO-Commands-23#entry-api-uo-stamina) · [Español](ES-UO-Commands-23#entry-api-uo-stamina) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-stamina) · [日本語](JA-UO-Commands-26#entry-api-uo-stamina) · [한국어](KO-UO-Commands-24#entry-api-uo-stamina)

<a name="entry-api-uo-stamina-uostamina"></a>
## UO.Stamina

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-stamina-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.Stamina();
```

ローカルモデルから現在のスタミナを読み取ります。

<a name="entry-api-uo-stamina-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-stamina-戻り値"></a>
### 戻り値

int は、パーセンテージや bool ではなく、Stamina フィールドの値です。 0 は、実際の値または欠損データを示す可能性があります。ゼロ最大値を除数として使用することはできません。他人のmobile の場合、意味がわからない可能性があります。 HP/HitsMax には、正確なポイントではなく、相対的なサーバー スケールが含まれる場合があります。 HP=0 は死亡を証明するものではありません。これには Dead/IsDead があります。

<a name="entry-api-uo-stamina-動作"></a>
### 動作

- このコマンドはステータスをオープンせず、サーバーの更新も要求しません。クライアントは、すでにロードされているデータのみを読み取ります。特性を変更せず、パケットを送信しません。
- 結果は別の読み物になります。 Exists と次の挑戦の間に世界は変わるかもしれません。複数のクエリはアトミック スナップショットを形成しません。
- オブジェクトを読み取るとき、World.Get は欠落しているものまたは IsDestroyed を拒否し、結果は 0 になります。 HP/HitsMax は、これらのフィールドを持つ項目を含めてエンティティから読み取られます。 Mana/Stamina - モバイル専用。引数なしでselfをお読みください。パラメーターのない同じ名前のバリアントには、必ずしも ID を持つバリアントがあるとは限りません: シグネチャを参照してください。
- 引数なしで読み取ると、プレーヤーが見つからないか破壊された場合にも 0 が返されます。これは、World.Get 経由のフォームだけでなく、直接の Mana/Stamina とその最大値にも適用されます。死んだキャラクターが存在しても値を保持できます。

<a name="entry-api-uo-stamina-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-stamina-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.Stamina();
UO.Print("Stamina: " + Convert.ToString(result));
```

<a name="entry-api-uo-stamina-1キャラクターの値を出力します---直接スクリプト"></a>
#### 1。キャラクターの値を出力します - 直接スクリプト

**引数と実行の流れ：**

- 引数なしの呼び出しは self となります。 value には 1 つの数値が格納されます。Convert.ToString はメッセージのみに変換されます。

```csharp
var value = UO.Stamina();
UO.Print("Stamina: " + Convert.ToString(value));
```

<a name="entry-api-uo-stamina-2チェックまたは計算に値を適用---スクリプト関数"></a>
#### 2。チェックまたは計算に値を適用 - スクリプト関数

**引数と実行の流れ：**

- このフィールドに適用されたしきい値または計算が表示されます。条件内の数値は設定例であり、サーバーの制限ではありません。最大値で割る前に、その正性がチェックされます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Stamina();
    if (Truth(value < 15))
    {
        UO.Print("Known stamina is below the movement threshold of 15");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-stamina-3完全なヘルパー関数-readvalue---スクリプト-クラス"></a>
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
        return UO.Stamina();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-stamina-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-stamina-uostamina--uostamina"></a>
#### `UO.Stamina()` — `UO.Stamina()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Stamina]`](JA-Runtime-Helpers-6#helper-6e3f4347ce17cca1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](JA-Runtime-Helpers-E#helper-eb1c328eaa78d880): `bridge.Stamina`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.Stamina
```

**API の作成:** これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](JA-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-startscript"></a>

[Українська](UO-Commands-28#entry-api-uo-startscript) · [Русский](RU-UO-Commands-29#entry-api-uo-startscript) · [English](EN-UO-Commands-22#entry-api-uo-startscript) · [Deutsch](DE-UO-Commands-24#entry-api-uo-startscript) · [Français](FR-UO-Commands-24#entry-api-uo-startscript) · [Italiano](IT-UO-Commands-23#entry-api-uo-startscript) · [Español](ES-UO-Commands-23#entry-api-uo-startscript) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-startscript) · [日本語](JA-UO-Commands-26#entry-api-uo-startscript) · [한국어](KO-UO-Commands-24#entry-api-uo-startscript)

<a name="entry-api-uo-startscript-uostartscript"></a>
## UO.StartScript

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-startscript-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.StartScript(object? scriptPath);
```

<a name="entry-api-uo-startscript-引数"></a>
### 引数

<a name="entry-api-uo-startscript-戻り値"></a>
### 戻り値

int: 受け入れられた実行後のアクティブな実行の数。 65535 (0xFFFF) = 起動エラー。これは新しいスクリプトのインデックスでも、bool でも、完了の結果でもありません。

<a name="entry-api-uo-startscript-動作"></a>
### 動作

- 実行中および一時停止中の起動が考慮されます。完了済みでキャンセルリクエストを受け取ったものは除きます。通常、実行中のスクリプトはそれ自体を考慮します。 IDE タブをロードするだけでは起動とみなされません。
- インデックスは起動順の現在の位置です。スクリプトの開始/停止により位置がずれることがあります。異なる呼び出しでは、共通のアトミック スナップショットは形成されません。次の制御コマンドの前にリストを再読み取りします。
- GetScriptsList はインデックス、GetScriptsCount は数量、GetScriptState はスリーステートコードを与えます。一方を他方に置き換えたり、null 以外の結果を true として扱ったりしないでください。

<a name="entry-api-uo-startscript-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-startscript-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.StartScript("Scripts/Worker.csx");
UO.Print("StartScript: " + Convert.ToString(result));
```

<a name="entry-api-uo-startscript-1最初の呼び出しと結果---直接スクリプト"></a>
#### 1。最初の呼び出しと結果 - 直接スクリプト

**引数と実行の流れ：**

- 指定された C#-スクリプトを実行します。渡される数字 0 はインデックスを表します。空の括弧は引数がないことを意味します。テキスト Print はメッセージの例にすぎません。
- 例の前に、指定された Worker.csx ファイルを別途作成します。無効またはアクセスできないパス、不適切なメイン、無効な C#、または無効な並列実行により、エラーが発生します。前回の実行がまだ停止している場合は、遅延再試行が可能です。開始を受け入れることは完了を意味しません。短いスクリプトは、返品された数量を読み取る前に終了する場合があります。
- int: 受け入れられた実行後のアクティブな実行の数。 65535 (0xFFFF) = 起動エラー。これは新しいスクリプトのインデックスでも、bool でも、完了の結果でもありません。
- 必須 ScriptPath は文字列です。相対パスは、このクライアントの AutoLoad フォルダーから始まります。絶対パスも使用できます。パスはスペースで引用符で囲みます。トップレベルコードを備えた .csx、またはサポートされているエントリポイント C# を備えた通常の .cs/.csproj が必要です。

```csharp
var count = UO.StartScript("Scripts/Worker.csx");
if (Truth(count==65535))
{
    UO.Print("launch failed");
}
else
{
    UO.Print("Active executions: " + Convert.ToString(count));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-startscript-2ループまたは条件で使用する---スクリプト関数"></a>
#### 2。ループまたは条件で使用する - スクリプト関数

**引数と実行の流れ：**

- コマンド共有の具体例です。配列のインデックス付けはゼロから始まります。長さをご確認の上お取り扱いください。 UO.Wait(250) が使用される場合、250 ミリ秒待機します。
- 例の前に、指定された Worker.csx ファイルを別途作成します。無効またはアクセスできないパス、不適切なメイン、無効な C#、または無効な並列実行により、エラーが発生します。前回の実行がまだ停止している場合は、遅延再試行が可能です。開始を受け入れることは完了を意味しません。短いスクリプトは、返品された数量を読み取る前に終了する場合があります。
- int: 受け入れられた実行後のアクティブな実行の数。 65535 (0xFFFF) = 起動エラー。これは新しいスクリプトのインデックスでも、bool でも、完了の結果でもありません。
- 必須 ScriptPath は文字列です。相対パスは、このクライアントの AutoLoad フォルダーから始まります。絶対パスも使用できます。パスはスペースで引用符で囲みます。トップレベルコードを備えた .csx、またはサポートされているエントリポイント C# を備えた通常の .cs/.csproj が必要です。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var count = UO.StartScript("Scripts/My Worker.csx");
    if (Truth(count != 65535))
    {
        var indices = UO.GetScriptsList();
        foreach (var index in indices)
        {
            UO.Print(Convert.ToString(index) + ": " + UO.GetScriptPath(index));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-startscript-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- Main の下には関数全体があります。そのパラメータと結果は、それが呼び出すAPI-コマンドとは別に説明されます。
- TryStartCSharp は結果を 65535 と比較し、true/false を返します。完了を待たず、数量をインデックスに変換しません。
- int: 受け入れられた実行後のアクティブな実行の数。 65535 (0xFFFF) = 起動エラー。これは新しいスクリプトのインデックスでも、bool でも、完了の結果でもありません。
- 必須 ScriptPath は文字列です。相対パスは、このクライアントの AutoLoad フォルダーから始まります。絶対パスも使用できます。パスはスペースで引用符で囲みます。トップレベルコードを備えた .csx、またはサポートされているエントリポイント C# を備えた通常の .cs/.csproj が必要です。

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
        if (Truth(TryStartCSharp("Scripts/Worker.csx")))
        {
            UO.Print("launch accepted");
        }
        else
        {
            UO.Print("check file, Main and execution settings");
        }

        return null;
    }

    dynamic TryStartCSharp(dynamic fileName)
    {
        var count = UO.StartScript(fileName);
        return Truth(count != 65535);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-startscript-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-startscript-uostartscriptscriptpath--uostartscriptany"></a>
#### `UO.StartScript(scriptPath)` — `UO.StartScript(Any)`

**引数:** `scriptPath` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-F#helper-f1b52d1eb691c526).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StartScript`](JA-Runtime-Helpers-6#helper-6daa5764082c0242): `bridge.StartScript(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "startscript": return new InjectionValue(bridge.StartScript(Text(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-stealthcnt"></a>

[Українська](UO-Commands-28#entry-api-uo-stealthcnt) · [Русский](RU-UO-Commands-29#entry-api-uo-stealthcnt) · [English](EN-UO-Commands-22#entry-api-uo-stealthcnt) · [Deutsch](DE-UO-Commands-24#entry-api-uo-stealthcnt) · [Français](FR-UO-Commands-24#entry-api-uo-stealthcnt) · [Italiano](IT-UO-Commands-23#entry-api-uo-stealthcnt) · [Español](ES-UO-Commands-23#entry-api-uo-stealthcnt) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-stealthcnt) · [日本語](JA-UO-Commands-26#entry-api-uo-stealthcnt) · [한국어](KO-UO-Commands-24#entry-api-uo-stealthcnt)

<a name="entry-api-uo-stealthcnt-uostealthcnt"></a>
## UO.StealthCnt

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-stealthcnt-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.StealthCnt();
```

キャラクターのローカル ステルス オフセット カウンターを読み取ります。

<a name="entry-api-uo-stealthcnt-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-stealthcnt-戻り値"></a>
### 戻り値

int は、IsHidden での呼び出し間の累積合計 max(abs(deltaX),abs(deltaY)) です。これは、サーバー ステルス ステップの保証された数や残りの制限ではありません。

<a name="entry-api-uo-stealthcnt-動作"></a>
### 動作

- Player がない場合、または Player が非表示になっていない場合、count=0 がリセットされ、現在の X/Y (または -1) ​​が保存されます。ステルス時、以前に保存された X/Y と比較し、オフセットを追加して座標を更新します。
- カウンタは読み取られると変化します。通話間を行ったり来たりすることはスキップできます。 X/Y を使用せずに Z を変更しても、カウンターは増加しません。

<a name="entry-api-uo-stealthcnt-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-stealthcnt-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.StealthCnt();
UO.Print("StealthCnt: " + Convert.ToString(result));
```

<a name="entry-api-uo-stealthcnt-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- キャラクターのローカル ステルス オフセット カウンターを読み取ります。

```csharp
UO.Print(UO.StealthCnt());
```

<a name="entry-api-uo-stealthcnt-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Player がない場合、または Player が非表示になっていない場合、count=0 がリセットされ、現在の X/Y (または -1) ​​が保存されます。ステルス時、以前に保存された X/Y と比較し、オフセットを追加して座標を更新します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var before = UO.StealthCnt();
    UO.Wait(500);
    UO.Print(UO.StealthCnt() - before);
    return null;
}
```

<a name="entry-api-uo-stealthcnt-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- カウンタは読み取られると変化します。通話間を行ったり来たりすることはスキップできます。 X/Y を使用せずに Z を変更しても、カウンターは増加しません。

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
        if (Truth(UO.Hidden()))
        {
            UO.Print(UO.StealthCnt());
        }
        else
        {
            UO.Print(UO.StealthCnt());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-stealthcnt-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-stealthcnt-uostealthcnt--uostealthcnt"></a>
#### `UO.StealthCnt()` — `UO.StealthCnt()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.StealthCnt`](JA-Runtime-Helpers-2#helper-23e4362d84b102fd).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StealthCnt`](JA-Runtime-Helpers-3#helper-3943568c1fcaa32b): `bridge.StealthCnt()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int StealthCnt() => bridge.StealthCnt();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-step"></a>

<a name="entry-api-uo-step-uostep"></a>
## UO.Step

[Українська](UO-Topic-movement-Part-2#uo-step) · [Русский](RU-UO-Topic-movement-Part-2#uo-step) · [English](EN-UO-Topic-movement-Part-2#uo-step) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-step) · [Français](FR-UO-Topic-movement-Part-2#uo-step) · [Italiano](IT-UO-Topic-movement-Part-2#uo-step) · [Español](ES-UO-Topic-movement-Part-2#uo-step) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-step) · [日本語](JA-UO-Topic-movement-Part-2#uo-step) · [한국어](KO-UO-Topic-movement-Part-2#uo-step)

<a name="entry-api-uo-step-uo-step-c-のシグネチャ"></a>
<a name="entry-api-uo-step-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.Step(object? direction, object? running);
```

単一のステップ/ローテーションを要求し、ステップが送信された場合はサーバーの確認を待ちます。

<a name="entry-api-uo-step-uo-step-引数"></a>
<a name="entry-api-uo-step-引数"></a>
### 引数

- `direction` — 方向 0=N、1=NE、2=E、3=SE、4=S、5=SW、 6=W、7=NW。この実装では、ビット単位の &7; が適用されます。わかりやすくするために、0..7 を使用してください。
- `running` - true/1 - リクエストの実行、false/0 - ステップ。サーバー動作の遅延は継続します。速度倍率ではありません。

<a name="entry-api-uo-step-uo-step-戻り値"></a>
<a name="entry-api-uo-step-戻り値"></a>
### 戻り値

int: 7 — ステップが確認されるか、ターンのみが実行されます。 5 — サーバーがステップを拒否しました。 4 — 確認がタイムアウトしました (最大 10000 ミリ秒)。 3 — クライアントによってステップがブロックされました。 2 — キューがいっぱいです。 0 - 一般的な障害、シャットダウン、または耐久性が不十分です。 true/false ではありません。たとえば、ゼロ以外のコード 5 は失敗を意味します。

<a name="entry-api-uo-step-uo-step-動作"></a>
<a name="entry-api-uo-step-動作"></a>
### 動作

- 1 つのチームが最初にキャラクターをローテーションできます。これは必ずしも次のマスに移動することを意味するわけではありません。
- moveCheckStamina、moveExitOnDisconnect、moveOpenDoor が考慮されます。サーバーの禁止とローカルの禁止は異なります。
- 結果を分析せずにループでコマンドを繰り返さないでください。 UO.Wait: モーション キューとサーバーの速度には制限があります。
- ゲーム ストリームの QueueStep は、プレーヤー、接続、方向、キュー、テンポ、ローカル トラフィックをチェックします。 Player.Walk の前に、各呼び出しはシーケンスと Walker の確認/拒否の世代を個別に記録します。次に、このスナップショットとともに Result を返します。 Step と保留中の StepControlled は、次のリクエストの共通フィールドではなく、この保存されたペアのみをチェックします。代わりのプレーヤー/ウォーカーは一般的な拒否で待機を終了します。別の通常のコマンドを確認しても、このステップは確認されません。移動を伴わない回転は別のケースのままです。

<a name="entry-api-uo-step-uo-step-単独で実行できる-c-スクリプト"></a>
<a name="entry-api-uo-step-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-step-uo-step-簡単な例"></a>
<a name="entry-api-uo-step-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.Step(2, false);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-step-uo-step-1ステップイースト---ダイレクトスクリプト"></a>
<a name="entry-api-uo-step-1ステップイースト---ダイレクトスクリプト"></a>
#### 1。ステップイースト - ダイレクトスクリプト

**引数と実行の流れ：**

- Direction=2 — E、実行中=false — ステップ。
- 正確なコード 7 がチェックされます。動きを確認するには、前後のX/Yを比較してください。

```csharp
var result = UO.Step(2, false);
if (Truth(result == 7))
{
    UO.Print("Step accepted or turn completed");
}
else
{
    UO.Print("Movement status: " + Convert.ToString(result));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-step-uo-step-2回転と平行移動の区別---スクリプト関数"></a>
<a name="entry-api-uo-step-2回転と平行移動の区別---スクリプト関数"></a>
#### 2。回転と平行移動の区別 - スクリプト関数

**引数と実行の流れ：**

- Direction=0 — N。座標は呼び出しの前後に読み取られます。
- 回転時や故障時に位置が変わらない可能性があるため、別途結果が必要となります。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var result = UO.Step(0, false);
    if (Truth(UO.GetX() == x) && Truth(UO.GetY() == y))
    {
        UO.Print("Position unchanged; status=" + Convert.ToString(result));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-step-uo-step-3実行時のサーバー障害の処理---スクリプト-クラス"></a>
<a name="entry-api-uo-step-3実行時のサーバー障害の処理---スクリプト-クラス"></a>
#### 3。実行時のサーバー障害の処理 - スクリプト クラス

**引数と実行の流れ：**

- Direction=4 — S, Running=true.
- コード 5 - サーバー障害。 UO.Wait=250 ms はスクリプトの一時停止を指定しますが、次の試行が成功することを保証するものではありません。

<a name="entry-api-uo-step-uo-step-標準走行速度"></a>
<a name="entry-api-uo-step-標準走行速度"></a>
### 標準走行速度

最小ステップ間隔: ウォーキング - ウォーキング 400 ミリ秒、ランニング 200 ミリ秒。乗車 - ウォーキング 200 ミリ秒、ランニング 100 ミリ秒。

これらは標準的なクライアント制限であり、シャードに対して自動的に定義される設定ではありません。サーバーの速度とフライト モードは個別にカウントされます。スクリプト タイマーは動作を遅くする可能性がありますが、これらの制限は軽減されません。

ステップ、ルート、Follow、マウス/キー コントロール、マップはキャラクターの共有キューを使用します。サーバーによるルートの置き換え、方向転換、または位置の調整では、ステップ要求後の残りの一時停止はキャンセルされません。遅延の後は、ドロップされたフレームを補うための高速バーストはありません。確認を待っていたり、障害物があったり、コミュニケーションが不十分だったりすると、動きが遅くなる可能性があります。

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
        var result = UO.Step(4, true);
        if (Truth(result == 5))
        {
            UO.Print("Server denied the step");
            await Delay(250);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-step-uo-step-コマンドの実装"></a>
<a name="entry-api-uo-step-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-step-uo-step-uostepdirection-running--uostepanyany"></a>
<a name="entry-api-uo-step-uostepdirection-running--uostepanyany"></a>
#### `UO.Step(direction, running)` — `UO.Step(Any,Any)`

**引数:** `direction` (Any), `running` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-8#helper-89f6b9c79991faa6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](JA-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenDoor`](JA-Runtime-Helpers-D#helper-ddf8ee58689cc375): `bridge.OpenDoor()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Step`](JA-Runtime-Helpers-C#helper-c70034395d6b6275): `bridge.Step(Arg(0) & 7, Arg(1) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](JA-Runtime-Helpers-E#helper-eb1c328eaa78d880): `bridge.Stamina`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "step":

                    if (state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0)

                        return new InjectionValue(0);

                    if (state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina)

                        return new InjectionValue(0);

                    if (state.MoveOpenDoor != 0)

                        bridge.OpenDoor();

                    return new InjectionValue(bridge.Step(Arg(0) & 7, Arg(1) != 0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-step-uo-stepq"></a>


<a name="entry-api-uo-stepq"></a>

<a name="entry-api-uo-stepq-uostepq"></a>
## UO.StepQ

[Українська](UO-Topic-movement-Part-2#uo-stepq) · [Русский](RU-UO-Topic-movement-Part-2#uo-stepq) · [English](EN-UO-Topic-movement-Part-2#uo-stepq) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-stepq) · [Français](FR-UO-Topic-movement-Part-2#uo-stepq) · [Italiano](IT-UO-Topic-movement-Part-2#uo-stepq) · [Español](ES-UO-Topic-movement-Part-2#uo-stepq) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-stepq) · [日本語](JA-UO-Topic-movement-Part-2#uo-stepq) · [한국어](KO-UO-Topic-movement-Part-2#uo-stepq)

<a name="entry-api-uo-stepq-uo-stepq-c-のシグネチャ"></a>
<a name="entry-api-uo-stepq-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.StepQ(object? direction, object? run);
int UO.StepQ(object? direction, object? run, object? timeout);
int UO.StepQ(object? direction, object? run, object? timeout, object? queue);
int UO.StepQ(object? direction, object? run, object? timeout, object? queue, object? waitForAck);
```

リクエストはキューを 1 ステップ通過します。追加のフォームは、キューが空いて確認されるまで待機する場合があります。

<a name="entry-api-uo-stepq-uo-stepq-引数"></a>
<a name="entry-api-uo-stepq-引数"></a>
### 引数

- `direction` — 方向 0=N、1=NE、2=E、3=SE、4=S、5=SW、 6=W、7=NW。この実装では、ビット単位の &7; が適用されます。わかりやすくするために、0..7 を使用してください。
- `run` - true/1 - リクエストの実行、false/0 - ステップ。サーバー動作の遅延は継続します。速度倍率ではありません。
- `timeout` — オプションのキュー待機時間 (ミリ秒)。 0/negative はリリースを待ちません。 waitForAck=true およびタイムアウト=0 では、10000 ミリ秒前に確認が期待されます。値が正の場合、確認の待機は同じ期間の別の期間を受け取ります。
- `queue` — オプションのフラグ、デフォルトは true。 false は、ステップを要求するときに forcePacket を送信します。サーバー制限をオーバーライドしたり、蓄積されたキューをクリアしたりしません。
- `waitForAck` - false/absent - ステートメントの結果をすぐに返します。 true — 送信されたステップについて、確認/拒否を待ちます。

<a name="entry-api-uo-stepq-uo-stepq-戻り値"></a>
<a name="entry-api-uo-stepq-戻り値"></a>
### 戻り値

waitForAck なしの int: 0..255 — 有効な 0 を含む、送信されたリクエストのシーケンス。 256 - ターンのみ。 -2 — クライアント上の障害。 -1 - 一般的な障害/キューがいっぱい/シャットダウン/耐久性。 waitForAck=trueの場合: 7 - 確認、5 - サーバー障害、4 - タイムアウト。 -1/-2/256 は以前の意味を保持します。待機なしのフォーム内の番号 7 は順序であり、確認ではありません。特定の数値コードを確認してください。 C# の int の (結果) が無効です。

<a name="entry-api-uo-stepq-uo-stepq-動作"></a>
<a name="entry-api-uo-stepq-動作"></a>
### 動作

- 1 つのチームが最初にキャラクターをローテーションできます。これは必ずしも次のマスに移動することを意味するわけではありません。
- moveCheckStamina、moveExitOnDisconnect、moveOpenDoor が考慮されます。サーバーの禁止とローカルの禁止は異なります。
- 結果を分析せずにループでコマンドを繰り返さないでください。 UO.Wait: モーション キューとサーバーの速度には制限があります。
- 待機しないと、コマンドは位置の変更を確認しません。 LastStepQUsedDoor は、ステップの結果ではなく、ドアを開けようとしたことを示します。
- ゲーム ストリームの QueueStep は、プレーヤー、接続、方向、キュー、テンポ、ローカル トラフィックをチェックします。 Player.Walk の前に、各呼び出しはシーケンスと Walker の確認/拒否の世代を個別に記録します。次に、このスナップショットとともに Result を返します。 Step と保留中の StepControlled は、次のリクエストの共通フィールドではなく、この保存されたペアのみをチェックします。代わりのプレーヤー/ウォーカーは一般的な拒否で待機を終了します。別の通常のコマンドを確認しても、このステップは確認されません。移動を伴わない回転は別のケースのままです。

<a name="entry-api-uo-stepq-uo-stepq-単独で実行できる-c-スクリプト"></a>
<a name="entry-api-uo-stepq-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-stepq-uo-stepq-簡単な例"></a>
<a name="entry-api-uo-stepq-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.StepQ(2, false);
UO.Print("StepQ: " + Convert.ToString(result));
```

<a name="entry-api-uo-stepq-uo-stepq-1待たずにシーケンスを取得---直接スクリプト"></a>
<a name="entry-api-uo-stepq-1待たずにシーケンスを取得---直接スクリプト"></a>
#### 1。待たずにシーケンスを取得 - 直接スクリプト

**引数と実行の流れ：**

- 方向=2 — E、実行=false。引数が 2 つある場合は、確認を待たずに通常の設定を行うことを意味します。
- sequence=0 は有効なステージング成功です。 sequence=256 は回転を意味します。

```csharp
var sequence = UO.StepQ(2, false);
if (Truth(sequence >= 0) && Truth(sequence <= 255))
{
    UO.Print("Queued sequence: " + Convert.ToString(sequence));
}
else
{
    UO.Print("Queue status: " + Convert.ToString(sequence));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-stepq-uo-stepq-2確認を待つ---スクリプト関数"></a>
<a name="entry-api-uo-stepq-2確認を待つ---スクリプト関数"></a>
#### 2。確認を待つ - スクリプト関数

**引数と実行の流れ：**

- direction=4 — S, run=true, timeout=1500 MS。キュー=true waitForAck=true.
- 席を待ってから応答するまでに、最大 2 1500 ミリ秒の間隔がかかる場合があります。 256 では回転について別途考慮する必要があります。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = UO.StepQ(4, true, 1500, true, true);
    if (Truth(status == 7))
    {
        UO.Print("Server confirmed");
    }
    else
    {
        UO.Print("Step status: " + Convert.ToString(status));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-stepq-uo-stepq-3ローカルウォールを別途処理---スクリプトクラス"></a>
<a name="entry-api-uo-stepq-3ローカルウォールを別途処理---スクリプトクラス"></a>
#### 3。ローカルウォールを別途処理 - スクリプトクラス

**引数と実行の流れ：**

- 方向 = 6 — W、実行 = false; timeout=0 は列に並んで待機しません。 queue=false リクエスト forcePacket、waitForAck=false。
- ForcePacket には壁を通過する権利は与えられません。 -2 の場合、同じセルに再度送信するのではなく、別のルートを計算します。

<a name="entry-api-uo-stepq-uo-stepq-標準走行速度"></a>
<a name="entry-api-uo-stepq-標準走行速度"></a>
### 標準走行速度

最小ステップ間隔: ウォーキング - ウォーキング 400 ミリ秒、ランニング 200 ミリ秒。乗車 - ウォーキング 200 ミリ秒、ランニング 100 ミリ秒。

これらは標準的なクライアント制限であり、シャードに対して自動的に定義される設定ではありません。サーバーの速度とフライト モードは個別にカウントされます。スクリプト タイマーは動作を遅くする可能性がありますが、これらの制限は軽減されません。

ステップ、ルート、Follow、マウス/キー コントロール、マップはキャラクターの共有キューを使用します。サーバーによるルートの置き換え、方向転換、または位置の調整では、ステップ要求後の残りの一時停止はキャンセルされません。遅延の後は、ドロップされたフレームを補うための高速バーストはありません。確認を待っていたり、障害物があったり、コミュニケーションが不十分だったりすると、動きが遅くなる可能性があります。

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
        var status = UO.StepQ(6, false, 0, false, false);
        if (Truth(status == -2))
        {
            UO.Print("Local obstacle; calculate another route");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-stepq-uo-stepq-コマンドの実装"></a>
<a name="entry-api-uo-stepq-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-stepq-uo-stepq-uostepqdirection-run--uostepqanyany"></a>
<a name="entry-api-uo-stepq-uostepqdirection-run--uostepqanyany"></a>
#### `UO.StepQ(direction, run)` — `UO.StepQ(Any,Any)`

**引数:** `direction` (Any), `run` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`](JA-Runtime-Helpers-5#helper-549cdc104f16c78d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](JA-Runtime-Helpers-3#helper-333d17afc18c5d7b): `CompactStepQ(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<a name="entry-api-uo-stepq-uo-stepq-uostepqdirection-run-timeout--uostepqanyanyany"></a>
<a name="entry-api-uo-stepq-uostepqdirection-run-timeout--uostepqanyanyany"></a>
#### `UO.StepQ(direction, run, timeout)` — `UO.StepQ(Any,Any,Any)`

**引数:** `direction` (Any), `run` (Any), `timeout` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`](JA-Runtime-Helpers-5#helper-549cdc104f16c78d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](JA-Runtime-Helpers-3#helper-333d17afc18c5d7b): `CompactStepQ(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<a name="entry-api-uo-stepq-uo-stepq-uostepqdirection-run-timeout-queue--uostepqanyanyanyany"></a>
<a name="entry-api-uo-stepq-uostepqdirection-run-timeout-queue--uostepqanyanyanyany"></a>
#### `UO.StepQ(direction, run, timeout, queue)` — `UO.StepQ(Any,Any,Any,Any)`

**引数:** `direction` (Any), `run` (Any), `timeout` (Any), `queue` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`](JA-Runtime-Helpers-5#helper-549cdc104f16c78d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](JA-Runtime-Helpers-3#helper-333d17afc18c5d7b): `CompactStepQ(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<a name="entry-api-uo-stepq-uo-stepq-uostepqdirection-run-timeout-queue-waitforack--uostepqanyanyanyanyany"></a>
<a name="entry-api-uo-stepq-uostepqdirection-run-timeout-queue-waitforack--uostepqanyanyanyanyany"></a>
#### `UO.StepQ(direction, run, timeout, queue, waitForAck)` — `UO.StepQ(Any,Any,Any,Any,Any)`

**引数:** `direction` (Any), `run` (Any), `timeout` (Any), `queue` (Any), `waitForAck` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`](JA-Runtime-Helpers-5#helper-549cdc104f16c78d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](JA-Runtime-Helpers-3#helper-333d17afc18c5d7b): `CompactStepQ(values)`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-stepq-uo-movebetweentwocorners"></a>


<a name="entry-api-uo-stopallscripts"></a>

[Українська](UO-Commands-29#entry-api-uo-stopallscripts) · [Русский](RU-UO-Commands-29#entry-api-uo-stopallscripts) · [English](EN-UO-Commands-22#entry-api-uo-stopallscripts) · [Deutsch](DE-UO-Commands-24#entry-api-uo-stopallscripts) · [Français](FR-UO-Commands-24#entry-api-uo-stopallscripts) · [Italiano](IT-UO-Commands-23#entry-api-uo-stopallscripts) · [Español](ES-UO-Commands-24#entry-api-uo-stopallscripts) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-stopallscripts) · [日本語](JA-UO-Commands-26#entry-api-uo-stopallscripts) · [한국어](KO-UO-Commands-24#entry-api-uo-stopallscripts)

<a name="entry-api-uo-stopallscripts-uostopallscripts"></a>
## UO.StopAllScripts

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-stopallscripts-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.StopAllScripts();
```

<a name="entry-api-uo-stopallscripts-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-stopallscripts-戻り値"></a>
### 戻り値

void - 戻り値はありません。この通話を true/1 と比較しないでください。別途GetScriptStateを読んで状態を確認してください。このような読み取りの結果は、0 (開始なし)、1 (実行中)、2 (一時停止) になります。

<a name="entry-api-uo-stopallscripts-動作"></a>
### 動作

- 現在のセッションの実行でのみ機能します。実行せずに開いているタブはアクティブな起動ではありません。停止しても元のファイルは削除されず、サーバーへの接続も切断されません。
- インデックスは動的です。別の実行が完了した後に位置が移動する可能性があります。複数の API 呼び出しはアトミックな操作ではありません。これらの例は、リストへの変更が並行して行われないように設計されています。アクションの前に目的の起動を再度探し、UO.Wait 経由でインデックスを保存しないでください。
- 引数はありません。実行中および一時停止されたプロシージャ、保留中のクエリ、および再実行キューはキャンセルされます。呼び出しスクリプトもキャンセルされます。このコマンドの後に必要な保存/レポートを置かないでください。他のプロファイルやプロセスは影響を受けません。

<a name="entry-api-uo-stopallscripts-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-stopallscripts-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.StopAllScripts");
UO.StopAllScripts();
```

<a name="entry-api-uo-stopallscripts-1無条件の一般停止---直接スクリプト"></a>
#### 1。無条件の一般停止 - 直接スクリプト

**引数と実行の流れ：**

- コマンドに空の括弧が含まれています。呼び出す前に、必要な保存を実行してください。コントローラー自体も停止します。
- インデックスは動的です。別の実行が完了した後に位置が移動する可能性があります。複数の API 呼び出しはアトミックな操作ではありません。これらの例は、リストへの変更が並行して行われないように設計されています。アクションの前に目的の起動を再度探し、UO.Wait 経由でインデックスを保存しないでください。

```csharp
UO.StopAllScripts();
```

<a name="entry-api-uo-stopallscripts-2キャラクター死亡時に停止---スクリプト機能"></a>
#### 2。キャラクター死亡時に停止 - スクリプト機能

**引数と実行の流れ：**

- Connected は世界への入り口をチェックし、Dead は死をチェックします。 StopAllScripts は、両方の条件が満たされた場合にのみ呼び出されます。この例ではそれらを 1 回チェックします。
- インデックスは動的です。別の実行が完了した後に位置が移動する可能性があります。複数の API 呼び出しはアトミックな操作ではありません。これらの例は、リストへの変更が並行して行われないように設計されています。アクションの前に目的の起動を再度探し、UO.Wait 経由でインデックスを保存しないでください。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        if (Truth(UO.Dead()))
        {
            UO.StopAllScripts();
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-stopallscripts-3-5-秒後に一般停止---スクリプト-クラス"></a>
#### 3。 5 秒後に一般停止 - スクリプト クラス

**引数と実行の流れ：**

- 5000 は、StopAllScripts パラメータではなく、UO.Wait のミリ秒です。コントローラーの手動または自動の一時停止により、実行が遅れる可能性があります。これは独立したタイマーではありません。
- インデックスは動的です。別の実行が完了した後に位置が移動する可能性があります。複数の API 呼び出しはアトミックな操作ではありません。これらの例は、リストへの変更が並行して行われないように設計されています。アクションの前に目的の起動を再度探し、UO.Wait 経由でインデックスを保存しないでください。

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
        var delayMs = 5000;
        UO.Wait(delayMs);
        UO.StopAllScripts();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-stopallscripts-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-stopallscripts-uostopallscripts--uostopallscripts"></a>
#### `UO.StopAllScripts()` — `UO.StopAllScripts()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-8#helper-80a311c6a670e078).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopAllScripts`](JA-Runtime-Helpers-2#helper-26c16927859ea765): `bridge.StopAllScripts()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "stopallscripts": bridge.StopAllScripts(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-stopboat"></a>

[Українська](UO-Commands-29#entry-api-uo-stopboat) · [Русский](RU-UO-Commands-29#entry-api-uo-stopboat) · [English](EN-UO-Commands-22#entry-api-uo-stopboat) · [Deutsch](DE-UO-Commands-24#entry-api-uo-stopboat) · [Français](FR-UO-Commands-24#entry-api-uo-stopboat) · [Italiano](IT-UO-Commands-23#entry-api-uo-stopboat) · [Español](ES-UO-Commands-24#entry-api-uo-stopboat) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-stopboat) · [日本語](JA-UO-Commands-26#entry-api-uo-stopboat) · [한국어](KO-UO-Commands-24#entry-api-uo-stopboat)

<a name="entry-api-uo-stopboat-uostopboat"></a>
## UO.StopBoat

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-stopboat-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.StopBoat();
```

ボートに動きを止めるよう要求します。

<a name="entry-api-uo-stopboat-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-stopboat-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="entry-api-uo-stopboat-動作"></a>
### 動作

- StopBoat は、Player.Direction (または Player なしの北)、speed=0 を指定して BoatMovingManager.MoveRequest を呼び出します。このリクエストはボートのサーバー位置を返しません。
- 例では、UO.Wait はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

<a name="entry-api-uo-stopboat-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-stopboat-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.StopBoat");
UO.StopBoat();
```

<a name="entry-api-uo-stopboat-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- ボートに動きを止めるよう要求します。

```csharp
UO.StopBoat();
```

<a name="entry-api-uo-stopboat-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- StopBoat は、Player.Direction (または Player なしの北)、speed=0 を指定して BoatMovingManager.MoveRequest を呼び出します。このリクエストはボートのサーバー位置を返しません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.StopBoat();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-stopboat-3完全なヘルパー関数---スクリプト-クラス"></a>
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
        UO.StopBoat();
        UO.Wait(250);
        UO.Print(UO.GetX());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-stopboat-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-stopboat-uostopboat--uostopboat"></a>
#### `UO.StopBoat()` — `UO.StopBoat()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-E#helper-e460f47bf939d01c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopBoat`](JA-Runtime-Helpers-3#helper-37051420ade6521c): `bridge.StopBoat()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "stopboat": bridge.StopBoat(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-stopscript"></a>

[Українська](UO-Commands-29#entry-api-uo-stopscript) · [Русский](RU-UO-Commands-29#entry-api-uo-stopscript) · [English](EN-UO-Commands-22#entry-api-uo-stopscript) · [Deutsch](DE-UO-Commands-24#entry-api-uo-stopscript) · [Français](FR-UO-Commands-24#entry-api-uo-stopscript) · [Italiano](IT-UO-Commands-24#entry-api-uo-stopscript) · [Español](ES-UO-Commands-24#entry-api-uo-stopscript) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-stopscript) · [日本語](JA-UO-Commands-26#entry-api-uo-stopscript) · [한국어](KO-UO-Commands-24#entry-api-uo-stopscript)

<a name="entry-api-uo-stopscript-uostopscript"></a>
## UO.StopScript

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-stopscript-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.StopScript(object? scriptIndex);
```

一時停止中のものも含め、1 つのアクティブな起動のキャンセルを要求します。この実行を後で続行するのではなく、完了する必要がある場合に使用します。

<a name="entry-api-uo-stopscript-引数"></a>
### 引数

- `scriptIndex` - 必須 ScriptIndex - 現在の起動インデックス: 0 は最初のインデックスを意味し、次に 1、2... GetScriptsList を介して取得します。これはファイル名である serial ではなく、StartScript の結果でもありません。負のインデックスまたは欠落したインデックスは何も変わりません。

<a name="entry-api-uo-stopscript-戻り値"></a>
### 戻り値

void - 戻り値はありません。この通話を true/1 と比較しないでください。別途GetScriptStateを読んで状態を確認してください。このような読み取りの結果は、0 (開始なし)、1 (実行中)、2 (一時停止) になります。

<a name="entry-api-uo-stopscript-動作"></a>
### 動作

- 現在のセッションの実行でのみ機能します。実行せずに開いているタブはアクティブな起動ではありません。停止しても元のファイルは削除されず、サーバーへの接続も切断されません。
- インデックスは動的です。別の実行が完了した後に位置が移動する可能性があります。複数の API 呼び出しはアトミックな操作ではありません。これらの例は、リストへの変更が並行して行われないように設計されています。アクションの前に目的の起動を再度探し、UO.Wait 経由でインデックスを保存しないでください。
- キャンセルは協調的です。一時停止を待ち、エンジンによってチェックされます。すでにサーバーに送信されたアクションはキャンセルされません。キャンセルされた起動はアクティブ リストからすぐに削除されますが、リソースの解放は引き続き続行される可能性があります。以前のインデックスに対して完了をチェックしないでください。そのインデックスの下にすでに別の実行が存在する可能性があります。

<a name="entry-api-uo-stopscript-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-stopscript-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

```csharp
for (int index = 0; index < UO.GetScriptsCount(); index++)
    if (UO.GetScriptName(index) == "Worker")
    { UO.StopScript(index); break; }
```

<a name="entry-api-uo-stopscript-1-1-つのプロシージャを停止---直接スクリプト"></a>
#### 1。 1 つのプロシージャを停止 - 直接スクリプト

**引数と実行の流れ：**

- MineOre — 起動名。 -1はStopScriptに転送されません。停止後、保存されたインデックスは使用されなくなります。
- インデックスは動的です。別の実行が完了した後に位置が移動する可能性があります。複数の API 呼び出しはアトミックな操作ではありません。これらの例は、リストへの変更が並行して行われないように設計されています。アクションの前に目的の起動を再度探し、UO.Wait 経由でインデックスを保存しないでください。

```csharp
var index = FindNamedRun("MineOre");
if (Truth(index >= 0))
{
    UO.StopScript(index);
}

dynamic FindNamedRun(dynamic wanted)
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptName(index) == wanted))
        {
            return index;
        }
    }
    return -1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-stopscript-2一時停止した起動を停止する---スクリプト関数"></a>
#### 2。一時停止した起動を停止する - スクリプト関数

**引数と実行の流れ：**

- コード 2 は一時停止された実行を選択します。 StopScript は一時停止を解除するのではなく終了します。他のタスクは続行します。
- インデックスは動的です。別の実行が完了した後に位置が移動する可能性があります。複数の API 呼び出しはアトミックな操作ではありません。これらの例は、リストへの変更が並行して行われないように設計されています。アクションの前に目的の起動を再度探し、UO.Wait 経由でインデックスを保存しないでください。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var index = FindNamedRun("MineOre");
    if (Truth(index >= 0))
    {
        if (Truth(UO.GetScriptState(index) == 2))
        {
            UO.StopScript(index);
        }
    }

    return null;
}

dynamic FindNamedRun(dynamic wanted)
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptName(index) == wanted))
        {
            return index;
        }
    }

    return -1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-stopscript-3特定のファイルからの実行を停止する---スクリプト-クラス"></a>
#### 3。特定のファイルからの実行を停止する - スクリプト クラス

**引数と実行の流れ：**

- 絶対パスは、ファイルの最初のアクティブな実行を選択します。これは、ファイルを削除したり、そのファイルからのすべてのプロシージャを停止したりするものではありません。
- インデックスは動的です。別の実行が完了した後に位置が移動する可能性があります。複数の API 呼び出しはアトミックな操作ではありません。これらの例は、リストへの変更が並行して行われないように設計されています。アクションの前に目的の起動を再度探し、UO.Wait 経由でインデックスを保存しないでください。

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
        var wantedPath = "D:/Game/AutoLoad/Scripts/Worker.csx";
        var index = FindFileRun(wantedPath);
        if (Truth(index >= 0))
        {
            UO.StopScript(index);
        }

        return null;
    }

    dynamic FindFileRun(dynamic wantedPath)
    {
        var indices = UO.GetScriptsList();
        foreach (var index in indices)
        {
            if (Truth(Convert.ToString(ReplaceText(UO.GetScriptPath(index), Chr(92), "/")) == Convert.ToString(ReplaceText(wantedPath, Chr(92), "/"))))
            {
                return index;
            }
        }

        return -1;
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    string ReplaceText(object? value, object? oldValue, object? newValue) => (Convert.ToString(value) ?? "").Replace(Convert.ToString(oldValue) ?? "", Convert.ToString(newValue) ?? "");
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-stopscript-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-stopscript-uostopscriptscriptindex--uostopscriptany"></a>
#### `UO.StopScript(scriptIndex)` — `UO.StopScript(Any)`

**引数:** `scriptIndex` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-D#helper-dda0275558da7740).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopScript`](JA-Runtime-Helpers-0#helper-0f2495420db3eec3): `bridge.StopScript(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "stopscript": bridge.StopScript(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-strength"></a>

[Українська](UO-Commands-29#entry-api-uo-strength) · [Русский](RU-UO-Commands-29#entry-api-uo-strength) · [English](EN-UO-Commands-22#entry-api-uo-strength) · [Deutsch](DE-UO-Commands-24#entry-api-uo-strength) · [Français](FR-UO-Commands-24#entry-api-uo-strength) · [Italiano](IT-UO-Commands-24#entry-api-uo-strength) · [Español](ES-UO-Commands-24#entry-api-uo-strength) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-strength) · [日本語](JA-UO-Commands-26#entry-api-uo-strength) · [한국어](KO-UO-Commands-24#entry-api-uo-strength)

<a name="entry-api-uo-strength-uostrength"></a>
## UO.Strength

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-strength-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.Strength();
```

キャラクターの現在のパワー（Strength、Str）を読み取ります。

<a name="entry-api-uo-strength-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-strength-戻り値"></a>
### 戻り値

int — 現在のステータス ポイント、クライアント モデルの 0..65535。パーセンテージ、ID、スキル、ロックモード、bool ではありません。 0 は、欠落/削除された文字、またはアクセスできないオブジェクトも意味します。 == true ではなく、数値要件と比較してください。これはステータスの上限や修飾子のない保証された基本値ではありません。

<a name="entry-api-uo-strength-動作"></a>
### 動作

- このコマンドには引数はかかりません。上記の正確な署名を使用してください。
- Player が存在し、破壊されていない場合は Player.Strength を読み取ります。それ以外の場合は、0。死んだキャラクターが存在しても、削除されたオブジェクトではありません。ステータスはHP、マナ、スタミナから計算されません。
- GetStr/GetInt/GetDex は ObjID を受け入れます。 PlayerMobile データは self でのみ利用可能です。別の serial - 0、ロードされた mobile であっても。他人の特性を置き換えたり推測したりすることはありません。
- スクリプトによって待機をキャンセルする機能を備えたゲーム ストリームの読み取りを呼び出します。ステータスを問い合わせたり、ターゲットをオープンしたり、パケットを送信したり、特性を変更したり、遅延を追加したりしません。
- 呼び出しごとに、ローカル データが新たに読み取られます。変数にはスナップショットが保存されます。個々の読み取りは異なるサーバー更新を受信する場合があります。ゼロ以外の結果は接続をテストしません。ゼロには値を指定することも、データを指定しないこともできます。
- C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。 `UO.Str()`, `UO.Strength()`, `UO.GetStr()`, `UO.GetStrength()`.

<a name="entry-api-uo-strength-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-strength-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.Strength();
UO.Print("Strength: " + Convert.ToString(result));
```

<a name="entry-api-uo-strength-1ポイントの読み取りと表示---直接スクリプト"></a>
#### 1。ポイントの読み取りと表示 - 直接スクリプト

**引数と実行の流れ：**

- value には数値結果が格納されます。 Convert.ToStringは雑誌用にフォーマットするだけです。引数やキャラクターのアクションはありません。

```csharp
var value = UO.Strength();
UO.Print("Strength: " + Convert.ToString(value));
```

<a name="entry-api-uo-strength-2-2-つの画像を比較---スクリプト関数"></a>
#### 2。 2 つの画像を比較 - スクリプト関数

**引数と実行の流れ：**

- 前後に別々の 1000 ミリ秒。 UO.Wait を例に追加しました。 change=after-before には、正、ゼロ、または負の値を指定できます。それ自体では、すべての中間更新とワールドからの終了を区別しません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Strength();
    await Delay(1000);
    var after = UO.Strength();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-strength-3完全な要件検証機能---スクリプト-クラス"></a>
#### 3。完全な要件検証機能 - スクリプト クラス

**引数と実行の流れ：**

- minimum=80 は要件の一例であり、クライアントの制限ではありません。 AttributeAtLeast(最小) は欠落文字を拒否し、特性を 1 回読み取って bool: true または false (>= 最小の場合) を返します。論理的な意味は、特性自体ではなく、比較によって与えられます。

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
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.Strength();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-strength-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-strength-uostrength--uostrength"></a>
#### `UO.Strength()` — `UO.Strength()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Strength]`](JA-Runtime-Helpers-6#helper-6d2d251fa027ae36).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](JA-Runtime-Helpers-1#helper-126cfe9679ef7bc9): `bridge.Strength`.

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.Strength
```

**API の作成:** これらの関数は API を登録します。コマンドを呼ぶたびに実行されるものではありません。
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](JA-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-subexists"></a>

[Українська](UO-Commands-29#entry-api-uo-subexists) · [Русский](RU-UO-Commands-29#entry-api-uo-subexists) · [English](EN-UO-Commands-22#entry-api-uo-subexists) · [Deutsch](DE-UO-Commands-24#entry-api-uo-subexists) · [Français](FR-UO-Commands-24#entry-api-uo-subexists) · [Italiano](IT-UO-Commands-24#entry-api-uo-subexists) · [Español](ES-UO-Commands-24#entry-api-uo-subexists) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-subexists) · [日本語](JA-UO-Commands-26#entry-api-uo-subexists) · [한국어](KO-UO-Commands-25#entry-api-uo-subexists)

<a name="entry-api-uo-subexists-uosubexists"></a>
## UO.SubExists

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-subexists-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.SubExists(object? subrutineName);
```

指定された名前の C# デリゲートが現在の実行に登録されているかどうかを確認します。これは、リフレクションを通じて任意のメソッドを自動的に検索することなく、特定のセッションのコールバック関数のレジストリです。明示的にロードされたファイル入力には、キーによってアクセスすることもできます。

<a name="entry-api-uo-subexists-引数"></a>
### 引数

- `subrutineName` は、RegisterRoutine によって指定された文字列名です。端の周りの空白は削除されます。登録名の検索では大文字と小文字は区別されません。

<a name="entry-api-uo-subexists-戻り値"></a>
### 戻り値

int: 1 - 条件が満たされています。0 - 条件が満たされていません。複数のチェックで必要な場合は、1 つの呼び出しの結果を保存します。

<a name="entry-api-uo-subexists-動作"></a>
### 動作

- 登録とタスクは同じ実行に属します。別のキャラクター、プロファイル、またはその後の実行には独自のレジストリがあります。
- RegisterRoutine は、`Action`、`Func<Task>`、またはExec への文字列引数の配列を持つデリゲートを受け入れます。登録を削除するとコードは実行されず、名前をそれ以上検索できなくなります。
- メイン スクリプトは、そのヘルパーが必要な間、アクティブなままにしておく必要があります。完了後、タスクはキャンセルされ、登録とサブスクリプションが解放されます。
- FunRunning はマネージャーインデックスではありません。 GetScriptsList と GetScriptState は独立したファイルの起動について説明します。ローカル コールバックは別のインデックスを受け取りません。
- コールバック エラーは、次回のチェック時にメイン スクリプトに渡されます。 WaitAsync、UO.Wait、およびインストルメント化されたC# ループは、一時停止、キャンセル、およびイベント キューの処理をサポートします。

<a name="entry-api-uo-subexists-アップロードされたc-ファイル"></a>
### アップロードされたC#-ファイル

ローカルのデリゲートに加えて、現在のマネージャーは、Child.csx::Main のようなキーを持つ明示的に読み込まれた C# エントリをサポートしています。 SubExists と FunRunning はそのようなキーを受け入れます。 CallSub は Args なしでファイルを実行し、Exec("exec Child.csx::Main 'north Gate' 42") は Args を渡します。スペースを含むキーは、Exec 内で引用符で囲まれます。一意の短い名前は許容されますが、あいまいな名前ではランダムなファイルが選択されません。ローカル登録が優先されます。ファイルの起動は、現在のワールド/マネージャー内で独自のコンテキストと有効期間を取得します。ローカル デリゲートは、それらを登録した実行に属します。

<a name="entry-api-uo-subexists-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-subexists-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

```csharp
RegisterRoutine("Hello", () => UO.Print("Hello"));
UO.Print("Registered flag: " + UO.SubExists("Hello"));
```

<a name="entry-api-uo-subexists-1利用可能なオプションのプロシージャを実行---直接スクリプト"></a>
#### 1。利用可能なオプションのプロシージャを実行 - 直接スクリプト

**引数と実行の流れ：**

- コマンドは int を返します: C# では結果 != 0 または結果 == 1; true との直接比較は認められません。 WeightWatch の定義は以下に示されており、コマンドが呼び出される前に RegisterRoutine を介して登録されます。
- 例を別のファイルとして保存し、IDE/manager にロードして Main を実行すると、残りのプロシージャがこのディレクトリに保存されます。 WeightWatch/ManaWatch - ここで完全に定義されたトレーニング手順: UO.Wait(1000) の間隔で 3 回のウェイト/マナ測定、つまり 1000 ミリ秒、ワールドに入るときにのみ出力されます。これは継続的な監視ではありません。一時停止すると時間が長くなる可能性があります。 2 つのタスクを含む例では、プロシージャの同時起動を許可する必要があります。

```csharp
var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
if (Truth(Truth(UO.SubExists("WeightWatch")) == true))
{
    UO.CallSub("WeightWatch");
}

while (UO.FunRunning("WeightWatch") != 0) await WaitAsync(25);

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
```

<a name="entry-api-uo-subexists-2フォールバック-ハンドラーの選択---スクリプト関数"></a>
#### 2。フォールバック ハンドラーの選択 - スクリプト関数

**引数と実行の流れ：**

- WeightWatchは別のファイルからロードできます。存在しない場合は、ここで宣言された ManaWatch が選択されます。プライマリが見つかっても開始できない場合、セカンダリへの自動移行は行われません。
- 例を別のファイルとして保存し、IDE/manager にロードして Main を実行すると、残りのプロシージャがこのディレクトリに保存されます。 WeightWatch/ManaWatch - ここで完全に定義されたトレーニング手順: UO.Wait(1000) の間隔で 3 回のウェイト/マナ測定、つまり 1000 ミリ秒、ワールドに入るときにのみ出力されます。これは継続的な監視ではありません。一時停止すると時間が長くなる可能性があります。 2 つのタスクを含む例では、プロシージャの同時起動を許可する必要があります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registrationManaWatch = RegisterRoutine("ManaWatch", ManaWatch);
    if (Truth(UO.SubExists("WeightWatch") == 1))
    {
        UO.CallSub("WeightWatch");
    }
    else if (Truth(UO.SubExists("ManaWatch")))
    {
        UO.CallSub("ManaWatch");
    }

    while (UO.FunRunning("ManaWatch") != 0)
        await WaitAsync(25);
    return null;
}

void ManaWatch()
{
    dynamic sample = 0;
    for (sample = (int)(1); sample <= 3; sample += (int)(1))
    {
        if (Truth(UO.Connected()))
        {
            UO.Print("Mana: " + Convert.ToString(UO.Mana()));
        }

        UO.Wait(1000);
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-subexists-3実行前に両方の定義を確認してください---スクリプト-クラス"></a>
#### 3。実行前に両方の定義を確認してください - スクリプト クラス

**引数と実行の流れ：**

- HaveMonitors は && を使用して 2 つの名前をテストします。少なくとも 1 つが欠落している場合、Main はタスクを呼び出しません。一連の定義がテストされますが、同時実行の成功を保証するものではありません。
- 例を別のファイルとして保存し、IDE/manager にロードして Main を実行すると、残りのプロシージャがこのディレクトリに保存されます。 WeightWatch/ManaWatch - ここで完全に定義されたトレーニング手順: UO.Wait(1000) の間隔で 3 回のウェイト/マナ測定、つまり 1000 ミリ秒、ワールドに入るときにのみ出力されます。これは継続的な監視ではありません。一時停止すると時間が長くなる可能性があります。 2 つのタスクを含む例では、プロシージャの同時起動を許可する必要があります。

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
        var registrationManaWatch = RegisterRoutine("ManaWatch", ManaWatch);
        if (Truth(HaveMonitors()))
        {
            UO.CallSub("WeightWatch");
            UO.CallSub("ManaWatch");
        }

        while (UO.FunRunning("WeightWatch") != 0 || UO.FunRunning("ManaWatch") != 0)
            await WaitAsync(25);
        return null;
    }

    dynamic HaveMonitors()
    {
        return UO.SubExists("WeightWatch") != 0 && UO.SubExists("ManaWatch") != 0;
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

    void ManaWatch()
    {
        dynamic sample = 0;
        for (sample = (int)(1); sample <= 3; sample += (int)(1))
        {
            if (Truth(UO.Connected()))
            {
                UO.Print("Mana: " + Convert.ToString(UO.Mana()));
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-subexists-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-subexists-uosubexistssubrutinename--uosubexistsstring"></a>
#### `UO.SubExists(subrutineName)` — `UO.SubExists(String)`

**引数:** `subrutineName` (String)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](JA-Runtime-Helpers-A#helper-ab1077c24570fa16).
- [`InjectionScript.Runtime.InjectionApiUO.SubExists`](JA-Runtime-Helpers-9#helper-9b79b7dc9c0bb1f9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SubExists`](JA-Runtime-Helpers-2#helper-2b08de49206f3314): `bridge.SubExists(subrutineName)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "SubExists":
                string requested = Convert.ToString(arguments[0]) ?? "";
                result = Exists(requested) || events is ICSharpScriptHost known && known.HasCSharpScript(requested) ? 1 : 0;
                return true;
```

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int SubExists(string subrutineName) => bridge.SubExists(subrutineName) ? 1 : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-target"></a>

[Українська](UO-Commands-29#entry-api-uo-target) · [Русский](RU-UO-Commands-29#entry-api-uo-target) · [English](EN-UO-Commands-22#entry-api-uo-target) · [Deutsch](DE-UO-Commands-24#entry-api-uo-target) · [Français](FR-UO-Commands-24#entry-api-uo-target) · [Italiano](IT-UO-Commands-24#entry-api-uo-target) · [Español](ES-UO-Commands-24#entry-api-uo-target) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-target) · [日本語](JA-UO-Commands-26#entry-api-uo-target) · [한국어](KO-UO-Commands-25#entry-api-uo-target)

<a name="entry-api-uo-target-uotarget"></a>
## UO.Target

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-target-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.Target();
void UO.Target(object? @object);
void UO.Target(object? targetKey, object? target);
void UO.Target(object? targetKey, object? target, object? targetType, object? @type, object? x, object? y, object? z);
```

予想されるターゲットをキャンセル/設定するか、明示的なターゲット パケットを送信します。

<a name="entry-api-uo-target-引数"></a>
### 引数

- `object` — 1 つの引数: serial/alias が WaitTargetObject を介して配置されます。引数なし - CancelTarget。
- `targetKey` — ID ターゲット クエリの int 引数の 2/7 形式で、通常は UO.TargetID() です。これはパッケージに直接渡され、キー押下ではありません。
- `target` — フォーム 2: serial/エイリアスまたは「lasttile」。形状 7: serial オブジェクト; 「ground」はserial=0を残します。
- `targetType` - 7 フォームのみ: プロトコル タイプ ターゲット、通常は 0 オブジェクト、1 タイル。 byte に還元可能。
- `type` - 7 形状のみ: graphic およびタイル/未知のオブジェクトの世界座標。 graphic/X/Yはushort、Zはsbyteに減少します。既知のエンティティ ブリッジの場合は、実際のエンティティ フィールドに置き換えます。
- `x` - 7 形状のみ: graphic およびタイル/未知のオブジェクトの世界座標。 graphic/X/Yはushort、Zはsbyteに減少します。既知のエンティティ ブリッジの場合は、実際のエンティティ フィールドに置き換えます。
- `y` - 7 形状のみ: graphic およびタイル/未知のオブジェクトの世界座標。 graphic/X/Yはushort、Zはsbyteに減少します。既知のエンティティ ブリッジの場合は、実際のエンティティ フィールドに置き換えます。
- `z` - 7 形状のみ: graphic およびタイル/未知のオブジェクトの世界座標。 graphic/X/Yはushort、Zはsbyteに減少します。既知のエンティティ ブリッジの場合は、実際のエンティティ フィールドに置き換えます。

<a name="entry-api-uo-target-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="entry-api-uo-target-動作"></a>
### 動作

- 引数がないか、引数が 1 つもないフォームは ExecuteLegacyManualAlias に沿って進み、キューを制御します。フォーム 2/7 は、次のターゲットのキューではなく、Target を直接呼び出し、Send_TargetObject を送信します。
- 2 の形式では、「lasttile」は、保存されているターゲット タイルの graphic/X/Y/Z を取得します。存在しない場合はメッセージが表示されます。不明なオブジェクト エイリアスもメッセージを表示します。 targetType=0 を含むフォーム 7 は、serial を解決しようとします。他のタイプは serial=0 のままです。
- Bridge.Target はアクティブなカーソル/一致 targetKey をチェックしません。電流IDを通過させます。前回のリクエストの古いキーは使用しないでください。呼び出しはサーバーによる受け入れを待ちません。
- 2/7 引数の明示的な形式は、パケットを直接送信します。負の serial は 0 になり、targetKey は uint に減らされます。このブランチはローカル カーソル/キューをクリアしたり、TicksTarget を更新したりしません。 TargetToObject/TargetToTile は、クライアントのアクティブな目的のために異なるパスを使用します。

<a name="entry-api-uo-target-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-target-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.Target");
UO.Target();
```

<a name="entry-api-uo-target-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 予想されるターゲットをキャンセル/設定するか、明示的なターゲット パケットを送信します。

```csharp
UO.Target("self");
UO.Print(UO.Waiting());
UO.Target();
```

<a name="entry-api-uo-target-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- 引数がないか、引数が 1 つもないフォームは ExecuteLegacyManualAlias に沿って進み、キューを制御します。フォーム 2/7 は、次のターゲットのキューではなく、Target を直接呼び出し、Send_TargetObject を送信します。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.TargetPresent()))
    {
        UO.Target(UO.TargetID(), "self");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-target-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- Bridge.Target はアクティブなカーソル/一致 targetKey をチェックしません。電流IDを通過させます。前回のリクエストの古いキーは使用しないでください。呼び出しはサーバーによる受け入れを待ちません。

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
        if (Truth(UO.TargetPresent()))
        {
            UO.Target(UO.TargetID(), "ground", 1, 0, UO.GetX(), UO.GetY(), UO.GetZ());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-target-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-target-uotarget--uotarget"></a>
#### `UO.Target()` — `UO.Target()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-4#helper-42d2b3d13c72f52c).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](JA-Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject(arguments[0].ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](JA-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.CancelTarget`](JA-Runtime-Helpers-1#helper-114c01138961e82b): `CancelTarget()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "target":

                    if (arguments.Length > 0) WaitTargetObject(arguments[0].ToString());

                    else CancelTarget();

                    break;
```

<a name="entry-api-uo-target-uotargetobject--uotargetany"></a>
#### `UO.Target(object)` — `UO.Target(Any)`

**引数:** `object` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-4#helper-42d2b3d13c72f52c).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](JA-Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject(arguments[0].ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](JA-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.CancelTarget`](JA-Runtime-Helpers-1#helper-114c01138961e82b): `CancelTarget()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "target":

                    if (arguments.Length > 0) WaitTargetObject(arguments[0].ToString());

                    else CancelTarget();

                    break;
```

<a name="entry-api-uo-target-uotargettargetkey-target--uotargetanyany"></a>
#### `UO.Target(targetKey, target)` — `UO.Target(Any,Any)`

**引数:** `targetKey` (Any), `target` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Target`](JA-Runtime-Helpers-B#helper-b83d8e306a5bf074).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(targetKey)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTile`](JA-Runtime-Helpers-6#helper-6b1024548571bd2e): `bridge.LastTile()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Target`](JA-Runtime-Helpers-A#helper-a8684079cf6de9b7): `bridge.Target(key, 0, 1, tile[0], tile[1], tile[2], tile[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](JA-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.Target: lasttile is unavailable")`.
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](JA-Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(target, out int serial)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void Target(InjectionValue targetKey, InjectionValue target)

        {

            int key = NumberConversions.ToInt(targetKey);

            string selector = target.Kind == InjectionValueKind.String ? target.String : string.Empty;



            if (selector.Equals("lasttile", StringComparison.OrdinalIgnoreCase))

            {

                int[] tile = bridge.LastTile() ?? Array.Empty<int>();

                if (tile.Length >= 4)

                    bridge.Target(key, 0, 1, tile[0], tile[1], tile[2], tile[3]);

                else

                    SystemMessage("UO.Target: lasttile is unavailable");

                return;

            }



            if (TryGetObject(target, out int serial))

                bridge.Target(key, serial, 0, 0, 0, 0, 0);

            else

                SystemMessage($"UO.Target: invalid target '{selector}'");

        }
```

<a name="entry-api-uo-target-uotargettargetkey-target-targettype-type-x-y-z--uotargetanyanyanyanyanyanyany"></a>
#### `UO.Target(targetKey, target, targetType, type, x, y, z)` — `UO.Target(Any,Any,Any,Any,Any,Any,Any)`

**引数:** `targetKey` (Any), `target` (Any), `targetType` (Any), `type` (Any), `x` (Any), `y` (Any), `z` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Target`](JA-Runtime-Helpers-0#helper-0b33b8a261f4e332).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(targetType)`.
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](JA-Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(target, out serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Target`](JA-Runtime-Helpers-A#helper-a8684079cf6de9b7): `bridge.Target ( NumberConversions.ToInt(targetKey), serial, targetTypeValue, ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z) )`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void Target

        (

            InjectionValue targetKey,

            InjectionValue target,

            InjectionValue targetType,

            InjectionValue type,

            InjectionValue x,

            InjectionValue y,

            InjectionValue z

        )

        {

            int targetTypeValue = NumberConversions.ToInt(targetType);

            string selector = target.Kind == InjectionValueKind.String ? target.String : string.Empty;

            int serial = 0;



            if (targetTypeValue == 0 && !selector.Equals("ground", StringComparison.OrdinalIgnoreCase))

                TryGetObject(target, out serial);



            bridge.Target

            (

                NumberConversions.ToInt(targetKey),

                serial,

                targetTypeValue,

                ResolveType(type),

                NumberConversions.ToInt(x),

                NumberConversions.ToInt(y),

                NumberConversions.ToInt(z)

            );

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-targetbyresource"></a>

[Українська](UO-Commands-29#entry-api-uo-targetbyresource) · [Русский](RU-UO-Commands-29#entry-api-uo-targetbyresource) · [English](EN-UO-Commands-22#entry-api-uo-targetbyresource) · [Deutsch](DE-UO-Commands-24#entry-api-uo-targetbyresource) · [Français](FR-UO-Commands-25#entry-api-uo-targetbyresource) · [Italiano](IT-UO-Commands-24#entry-api-uo-targetbyresource) · [Español](ES-UO-Commands-24#entry-api-uo-targetbyresource) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-targetbyresource) · [日本語](JA-UO-Commands-26#entry-api-uo-targetbyresource) · [한국어](KO-UO-Commands-25#entry-api-uo-targetbyresource)

<a name="entry-api-uo-targetbyresource-uotargetbyresource"></a>
## UO.TargetByResource

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-targetbyresource-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.TargetByResource(object? objID, object? resource);
```

graphicでアイテムを検索し、指定されたターゲットを準備し、見つかったアイテムを使用します。

<a name="entry-api-uo-targetbyresource-引数"></a>
### 引数

- `objID` — シリアル/ID オブジェクト: int、数値/16 進文字列、または確立されたエイリアス (例: "lasttarget")。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `resource` — 検索するグラフィック/type アイテム、ResolveType が許可されます。これは Pascal API のリソース フィールド番号ではありません。

<a name="entry-api-uo-targetbyresource-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="entry-api-uo-targetbyresource-動作"></a>
### 動作

- この実装では、FindType(ResolveType(リソース), -1, 0, -1, true) が項目を検索します。 != 0 が見つかった場合、最初に Bridge.WaitTargetObject(ObjID)、次に Bridge.UseObject(見つかった)。
- 何も見つかりませんでした。何もインストールまたは使用されていません。このコマンドは、別個のリソース ターゲット パケットを送信しません。 scope=0 は、インベントリの内容/装備を含む、RootContainer=Player.Serial を持つアイテムを選択します。 recursive=true はブリッジに渡されますが、このscope0 ブランチ自体は RootContainer を使用します。

<a name="entry-api-uo-targetbyresource-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-targetbyresource-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.TargetByResource");
UO.TargetByResource("self", "0x0E21");
```

<a name="entry-api-uo-targetbyresource-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- graphicでアイテムを検索し、指定されたターゲットを準備し、見つかったアイテムを使用します。

```csharp
UO.TargetByResource("self", "0x0E21");
```

<a name="entry-api-uo-targetbyresource-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- この実装では、FindType(ResolveType(リソース), -1, 0, -1, true) が項目を検索します。 != 0 が見つかった場合、最初に Bridge.WaitTargetObject(ObjID)、次に Bridge.UseObject(見つかった)。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.TargetByResource("lasttarget", "0x0E21");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-targetbyresource-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 何も見つかりませんでした。何もインストールまたは使用されていません。このコマンドは、別個のリソース ターゲット パケットを送信しません。 scope=0 は、インベントリの内容/装備を含む、RootContainer=Player.Serial を持つアイテムを選択します。 recursive=true はブリッジに渡されますが、このscope0 ブランチ自体は RootContainer を使用します。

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
        UO.TargetByResource("self", "0x0E21");
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-targetbyresource-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-targetbyresource-uotargetbyresourceobjid-resource--uotargetbyresourceanyany"></a>
#### `UO.TargetByResource(objID, resource)` — `UO.TargetByResource(Any,Any)`

**引数:** `objID` (Any), `resource` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-B#helper-b581b36419b1652e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](JA-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(arguments[1]), -1, 0, -1, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](JA-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](JA-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(found)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "targetbyresource":

                {

                    int found = bridge.FindType(ResolveType(arguments[1]), -1, 0, -1, true);

                    if (found != 0) { bridge.WaitTargetObject(Arg(0)); bridge.UseObject(found); }

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-targetid"></a>

[Українська](UO-Commands-29#entry-api-uo-targetid) · [Русский](RU-UO-Commands-29#entry-api-uo-targetid) · [English](EN-UO-Commands-22#entry-api-uo-targetid) · [Deutsch](DE-UO-Commands-24#entry-api-uo-targetid) · [Français](FR-UO-Commands-25#entry-api-uo-targetid) · [Italiano](IT-UO-Commands-24#entry-api-uo-targetid) · [Español](ES-UO-Commands-24#entry-api-uo-targetid) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-targetid) · [日本語](JA-UO-Commands-26#entry-api-uo-targetid) · [한국어](KO-UO-Commands-25#entry-api-uo-targetid)

<a name="entry-api-uo-targetid-uotargetid"></a>
## UO.TargetID

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-targetid-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.TargetID();
```

現在のターゲット カーソルの ID を読み取ります。

<a name="entry-api-uo-targetid-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-targetid-戻り値"></a>
### 戻り値

int - 32 最後のオブジェクトの serial ではなく、カーソルのID ビット。カーソルがない場合は0が返されます。最上位ビットが設定されている場合、int は負になります。 Int2Hex はビットを保存します。実数 cursorID=0 とローカル スコープでは 0 も得られます: アクティビティについては TargetPresent を確認してください。このクライアントでは、null ID の特別な非 null 置換は使用されません。

<a name="entry-api-uo-targetid-動作"></a>
### 動作

- LastTarget/GetSerial("lasttarget") は選択されたオブジェクトを指し、TargetID はターゲット リクエストを指します。これらの値を相互に置き換えることはできません。

<a name="entry-api-uo-targetid-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-targetid-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.TargetID();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-targetid-1アクティブなカーソルのidを印刷---直接スクリプト"></a>
#### 1。アクティブなカーソルのIDを印刷 - 直接スクリプト

**引数と実行の流れ：**

- 議論はありません。
- Int2Hex を使用すると、最上位ビットを含む ID のすべてのビットを確認できます。

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.Print(UO.Int2Hex(UO.TargetID()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-targetid-2-2-つのタイプを区別する-id---スクリプト関数"></a>
#### 2。 2 つのタイプを区別する ID - スクリプト関数

**引数と実行の流れ：**

- カーソル — 照準の ID、オブジェクトの object — serial。
- TargetToObjectには、カーソルではなくobjectが渡されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var cursor = UO.TargetID();
    var targetSerial = UO.GetSerial("lasttarget");
    UO.Print("Cursor: " + UO.Int2Hex(cursor));
    UO.Print("Object: " + targetSerial);
    return null;
}
```

<a name="entry-api-uo-targetid-3待機後のチェック---スクリプトクラス"></a>
#### 3。待機後のチェック - スクリプトクラス

**引数と実行の流れ：**

- 1000 — ミリ秒単位の待機タイムアウト。
- 発生の兆候は結果 WaitForTarget です。この場合、カーソルの符号はチェックされません。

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
        if (Truth(UO.WaitForTarget(1000)))
        {
            var cursor = UO.TargetID();
            UO.Print("Request: " + UO.Int2Hex(cursor));
        }
        else
        {
            UO.Print("No cursor arrived");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-targetid-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-targetid-uotargetid--uotargetid"></a>
#### `UO.TargetID()` — `UO.TargetID()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-6#helper-6111d2cfd43a168b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTargetCursorId`](JA-Runtime-Helpers-C#helper-c3c0278903ac764d): `bridge.GetTargetCursorId()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "targetid": return new InjectionValue(bridge.GetTargetCursorId());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-targettoxyz"></a>

[Українська](UO-Commands-29#entry-api-uo-targettoxyz) · [Русский](RU-UO-Commands-29#entry-api-uo-targettoxyz) · [English](EN-UO-Commands-23#entry-api-uo-targettoxyz) · [Deutsch](DE-UO-Commands-24#entry-api-uo-targettoxyz) · [Français](FR-UO-Commands-25#entry-api-uo-targettoxyz) · [Italiano](IT-UO-Commands-24#entry-api-uo-targettoxyz) · [Español](ES-UO-Commands-24#entry-api-uo-targettoxyz) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-targettoxyz) · [日本語](JA-UO-Commands-26#entry-api-uo-targettoxyz) · [한국어](KO-UO-Commands-25#entry-api-uo-targettoxyz)

<a name="entry-api-uo-targettoxyz-uotargettoxyz"></a>
## UO.TargetToXYZ

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-targettoxyz-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.TargetToXYZ(object? x, object? y, object? z);
```

タイル座標を使用して、すでにアクティブなサーバー ターゲットに即座に応答します。

<a name="entry-api-uo-targettoxyz-引数"></a>
### 引数

- `x` — 現在のマップ上の世界 X 座標、0..65535。これは画面のピクセルやガンプ座標ではありません。
- `y` — 現在のマップ上の世界 Y 座標、0..65535。
- `z` - ゲーム ポイントの高さ。ネットワーク ターゲットの場合、-128..127 を使用します。これは床や機器の層ではありません。

<a name="entry-api-uo-targettoxyz-戻り値"></a>
### 戻り値

void - 戻り値はありません。別の回線で電話してください。 true/false、serial、またはtypeとしては使用しないでください。メタデータ object?互換性のあるフォームの場合、実際の結果 void は変わりません。

<a name="entry-api-uo-targettoxyz-動作"></a>
### 動作

- アクティブなサーバー カーソルがないと、何も行われず、遅延応答も作成されません。事前準備にはWaitTargetObject/WaitTargetTile/WaitTargetXYZを使用します。
- ローカル ClientRequest* およびその他のコールバック サイトは、このコマンドでは処理されません。
- graphic=0 のターゲットには十字線が必要です。対物照準器は地面を受け入れません。

<a name="entry-api-uo-targettoxyz-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-targettoxyz-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.TargetToXYZ");
UO.TargetToXYZ(1445, 1690, 0);
```

<a name="entry-api-uo-targettoxyz-1オープンサイトへの返信---直接スクリプト"></a>
#### 1。オープンサイトへの返信 - 直接スクリプト

**引数と実行の流れ：**

- パラメータは実際の点の例を示しています。座標と graphic を目的の値に置き換えます。
- 将来のスコープ キューには何も追加されません。

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToXYZ(1445, 1690, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-targettoxyz-2まずは視界を待つ---スクリプト関数"></a>
#### 2。まずは視界を待つ - スクリプト関数

**引数と実行の流れ：**

- 3000 — ミリ秒単位の最大待機時間。照準を要求したアクションは事前に実行する必要があります。
- このコマンドは、サイトが表示された後にのみ呼び出されます。ゲームのアクションはサーバー障害で終了する可能性があります。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.WaitForTarget(3000)))
    {
        UO.TargetToXYZ(1445, 1690, 0);
    }
    else
    {
        UO.Print("Target timeout");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-targettoxyz-3遅延応答のチェック---スクリプト-クラス"></a>
#### 3。遅延応答のチェック - スクリプト クラス

**引数と実行の流れ：**

- CancelTarget は古いサイトを閉じてキューをクリアします。
- 新しい範囲がなければ、その挑戦は期待を引き起こしません。別のスクリプトが変更しない限り、キューの出力は 0 のままです。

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
        UO.CancelTarget();
        UO.TargetToXYZ(1445, 1690, 0);
        UO.Print("Queued: " + Convert.ToString(UO.IsWaitTargetActive()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-targettoxyz-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-targettoxyz-uotargettoxyzx-y-z--uotargettoxyzanyanyany"></a>
#### `UO.TargetToXYZ(x, y, z)` — `UO.TargetToXYZ(Any,Any,Any)`

**引数:** `x` (Any), `y` (Any), `z` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-8#helper-8c27fea0507cb4b8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetToTile`](JA-Runtime-Helpers-7#helper-78aa6e9faffa305f): `bridge.TargetToTile(0, Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "targettoxyz":

                    bridge.TargetToTile(0, Arg(0), Arg(1), Arg(2)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-targeting"></a>

[Українська](UO-Commands-29#entry-api-uo-targeting) · [Русский](RU-UO-Commands-29#entry-api-uo-targeting) · [English](EN-UO-Commands-23#entry-api-uo-targeting) · [Deutsch](DE-UO-Commands-24#entry-api-uo-targeting) · [Français](FR-UO-Commands-25#entry-api-uo-targeting) · [Italiano](IT-UO-Commands-24#entry-api-uo-targeting) · [Español](ES-UO-Commands-24#entry-api-uo-targeting) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-targeting) · [日本語](JA-UO-Commands-26#entry-api-uo-targeting) · [한국어](KO-UO-Commands-25#entry-api-uo-targeting)

<a name="entry-api-uo-targeting-uotargeting"></a>
## UO.Targeting

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-targeting-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.Targeting();
```

クライアント内のアクティブなターゲット選択カーソルを確認します。

<a name="entry-api-uo-targeting-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-targeting-戻り値"></a>
### 戻り値

int 1 - TargetManager.IsTargeting installed; 0 - no active cursor.ローカル コールバック ターゲットも考慮されます。これは、serial やキュー状態 WaitTarget ではありません。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

<a name="entry-api-uo-targeting-動作"></a>
### 動作

- 状態を 1 回読み取ります。カーソルが表示されるのを待ちません。
- ゲームアクション後にサーバーの十字線を待つには、WaitForTarget を使用します。ローカル ClientRequest* - WaitForClientTargetResponse の結果について。

<a name="entry-api-uo-targeting-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-targeting-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.Targeting();
UO.Print("Targeting: " + Convert.ToString(result));
```

<a name="entry-api-uo-targeting-1ステータスの表示---直接スクリプト"></a>
#### 1。ステータスの表示 - 直接スクリプト

**引数と実行の流れ：**

- 議論はありません。
- 1または0が表示されます。

```csharp
UO.Print(Convert.ToString(UO.Targeting()));
```

<a name="entry-api-uo-targeting-2オープンカーソルのキャンセル---スクリプト関数"></a>
#### 2。オープンカーソルのキャンセル - スクリプト関数

**引数と実行の流れ：**

- 状態はアクティブ カーソルによってチェックされます。
- このクライアントの CancelTarget も、準備された応答をクリアします。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Targeting()))
    {
        UO.CancelTarget();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-targeting-3ゲームアクションリクエスト後---シナリオクラス"></a>
#### 3。ゲームアクションリクエスト後 - シナリオクラス

**引数と実行の流れ：**

- UseSkill はスキルをリクエストし、WaitForTarget は 3000 ミリ秒まで待機します。
- TargetToObject はアクティブなサーバーターゲットにのみ応答します。タイムアウトが発生した場合、分岐は実行されません。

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
        UO.UseSkill("Anatomy");
        if (Truth(UO.WaitForTarget(3000)))
        {
            if (Truth(UO.Targeting()))
            {
                UO.TargetToObject("self");
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-targeting-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-targeting-uotargeting--uotargeting"></a>
#### `UO.Targeting()` — `UO.Targeting()`

**引数:** 引数はありません。

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.IsTargeting`](JA-Runtime-Helpers-9#helper-9b373f1db195c12b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTargeting`](JA-Runtime-Helpers-A#helper-a46e9004df627c9d): `bridge.IsTargeting()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int IsTargeting() => bridge.IsTargeting();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-terminate"></a>

[Українська](UO-Commands-29#entry-api-uo-terminate) · [Русский](RU-UO-Commands-29#entry-api-uo-terminate) · [English](EN-UO-Commands-23#entry-api-uo-terminate) · [Deutsch](DE-UO-Commands-24#entry-api-uo-terminate) · [Français](FR-UO-Commands-25#entry-api-uo-terminate) · [Italiano](IT-UO-Commands-24#entry-api-uo-terminate) · [Español](ES-UO-Commands-24#entry-api-uo-terminate) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-terminate) · [日本語](JA-UO-Commands-26#entry-api-uo-terminate) · [한국어](KO-UO-Commands-25#entry-api-uo-terminate)

<a name="entry-api-uo-terminate-uoterminate"></a>
## UO.Terminate

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-terminate-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.Terminate();
void UO.Terminate(object? subrutineName);
```

<a name="entry-api-uo-terminate-引数"></a>
### 引数

- `subrutineName` — 省略可能な文字列です。引数なし、または空文字列の場合は最後に開始されたファイルを選択します。"all" はすべての実行の取り消しを要求します。C# ファイルには `harvest.csx::Main` のようなカタログ内の正確なキーを使用します。`Harvest` のようなローカル callback 名は、`RegisterRoutine` で明示的に登録した後でのみ有効です。ファイルの入口は 1 つの `Main` です。クラスの各メソッドが自動的に個別起動できるプロシージャになるわけではありません。

<a name="entry-api-uo-terminate-戻り値"></a>
### 戻り値

void: コマンドは数値を返さず、ワーカー スレッドが終了するのを待ちません。彼女はすぐにキャンセルを要求します。実行は次のキャンセルチェックで停止します。一時停止、ブレークポイント、および組み込みの待機は中断されます。キャンセル前にすでにディスパッチされたサーバー アクションはロールバックされません。

<a name="entry-api-uo-terminate-動作"></a>
### 動作

`UO.FunRunning(name) == 0` は、取り消しを要求した直後にも返されます。前の callback の `finally` ブロックが終了したことを意味しません。前のワーカーが実際に終了するまで、同じローカル名の別の `CallSub` または `Exec` はスキップされます。

- UO.Terminate() は、名前、編集行、最終アクション時刻、表示順序ではなく、実行順序によってプロシージャを選択します。一時停止されたプロシージャも実行中とみなされます。
- この実行に属するローカル ターゲットはクリアされ、残りの自動ルートはキャンセルされます。モーション キャンセルはゲーム スレッドで実行されます。ルートがすでに別の実行またはユーザーによって置き換えられている場合、前の所有者はルートを停止しません。サーバーに送信されたステップはリコールされません。
- このコマンドは、1 つの同時起動の設定が有効になっている場合でも使用できます。キャンセルされたプロシージャは、そのワーカー スレッドがクリアされた後にのみスペースを解放します。これより前は、新しい起動はスキップされます。
- 名前で停止すると、対応する保留中の開始もキャンセルされます。完了した手順は変更されません。クライアントは、ステータスに適切な起動がないことを報告します。キャンセルをサポートしていないサードパーティのネイティブ プラグインへのスタック呼び出しは、スレッドを強制的に強制終了しても安全に中断できません。

<a name="entry-api-uo-terminate-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

C# ファイルには `harvest.csx::Main` のようなカタログ内の正確なキーを使用します。`Harvest` のようなローカル callback 名は、`RegisterRoutine` で明示的に登録した後でのみ有効です。ファイルの入口は 1 つの `Main` です。クラスの各メソッドが自動的に個別起動できるプロシージャになるわけではありません。

<a name="entry-api-uo-terminate-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

```csharp
UO.Terminate("harvest.csx::Main");
UO.Print("Cancellation requested for harvest.csx::Main");
```

<a name="entry-api-uo-terminate-1名前による収集を停止し他のプロシージャを残す---直接スクリプト"></a>
#### 1。名前による収集を停止し、他のプロシージャを残す - 直接スクリプト

実行中の `harvest.csx::Main` の取り消しを要求します。メッセージは `finally` の終了を確認するものではなく、実行済みのゲーム動作を元に戻すものでもありません。

```csharp
var procedureName = "harvest.csx::Main";
UO.Terminate(procedureName);
UO.Print("Cancellation requested for harvest.csx::Main");
```

<a name="entry-api-uo-terminate-2特定のファイルからメインのみを選択---スクリプト関数"></a>
#### 2。特定のファイルからメインのみを選択 - スクリプト関数

正確なキー `harvest.csx::Main` は `heal.csx::Main` とは異なります。読み込み済みファイルのキーに置き換えてください。`#2` などの任意の接尾辞で別の入口は作成されません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var procedureKey = "harvest.csx::Main";
    UO.Terminate(procedureKey);
    UO.Print("Cancellation requested: " + procedureKey);
    return null;
}
```

<a name="entry-api-uo-terminate-3-exec-経由の互換性のあるコンソール-フォーム---スクリプト-クラス"></a>
#### 3。 Exec 経由の互換性のあるコンソール フォーム - スクリプト クラス

文字列 `terminate harvest.csx::Main` は `UO.Exec` を通じて同じキーを渡します。空白を含むキーはコマンド文字列内で引用符で囲む必要があります。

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
        var command = "terminate harvest.csx::Main";
        UO.Exec(command);
        UO.Print("Stop command sent");
        return null;
    }
}
```

<a name="entry-api-uo-terminate-4ヘルスが低い場合は最後の実行を停止---直接スクリプト"></a>
#### 4。ヘルスが低い場合は最後の実行を停止 - 直接スクリプト

**引数と実行の流れ：**

- 引数のないフォームでは、一時停止されたスクリプトも含め、最後に実行中のスクリプトが選択されます。これは例としての政策であり、健康不良に対する強制的な対応ではありません。キャンセル要求の前にメッセージが表示されます。

```csharp
if (UO.GetHP() <= 30)
{
    UO.Print("Low health: requesting cancellation of the most recent run");
    UO.Terminate();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-terminate-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-terminate-uoterminate--uoterminate"></a>
#### `UO.Terminate()` — `UO.Terminate()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Terminate`](JA-Runtime-Helpers-6#helper-66fb45b9e4b6fdd2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Terminate`](JA-Runtime-Helpers-9#helper-95d64ec97c642bfc): `bridge.Terminate(string.Empty)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void Terminate() => bridge.Terminate(string.Empty);
```

<a name="entry-api-uo-terminate-uoterminatesubrutinename--uoterminatestring"></a>
#### `UO.Terminate(subrutineName)` — `UO.Terminate(String)`

**引数:** `subrutineName` (String)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](JA-Runtime-Helpers-7#helper-7695f77f11e1d761).
- [`InjectionScript.Runtime.InjectionApiUO.Terminate`](JA-Runtime-Helpers-6#helper-6205bb5821527188).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Terminate`](JA-Runtime-Helpers-9#helper-95d64ec97c642bfc): `bridge.Terminate(subrutineName)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "Terminate" when arguments.Length == 1:
                string routine = Convert.ToString(arguments[0]) ?? "";
                if (Exists(routine)) { Cancel(routine); return true; }
                if (Cancel(routine)) return true;
                return false;
```

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void Terminate(string subrutineName) => bridge.Terminate(subrutineName);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-terminateall"></a>

[Українська](UO-Commands-29#entry-api-uo-terminateall) · [Русский](RU-UO-Commands-29#entry-api-uo-terminateall) · [English](EN-UO-Commands-23#entry-api-uo-terminateall) · [Deutsch](DE-UO-Commands-24#entry-api-uo-terminateall) · [Français](FR-UO-Commands-25#entry-api-uo-terminateall) · [Italiano](IT-UO-Commands-24#entry-api-uo-terminateall) · [Español](ES-UO-Commands-24#entry-api-uo-terminateall) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-terminateall) · [日本語](JA-UO-Commands-26#entry-api-uo-terminateall) · [한국어](KO-UO-Commands-25#entry-api-uo-terminateall)

<a name="entry-api-uo-terminateall-uoterminateall"></a>
## UO.TerminateAll

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

<a name="entry-api-uo-terminateall-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.TerminateAll();
```

<a name="entry-api-uo-terminateall-引数"></a>
### 引数

パラメータはありません。

<a name="entry-api-uo-terminateall-戻り値"></a>
### 戻り値

void: 結果がありません。このコマンドは、現在のすべての実行のキャンセルを要求し、それ自体がキャンセルされていない場合は呼び出し元のコードに制御を返します。ワーカー スレッドは、キャンセル チェックがトリガーされた後にクリーンアップされます。

<a name="entry-api-uo-terminateall-動作"></a>
### 動作

- 正確な構文は UO.TerminateAll() で、名前の中にスペースや引数は含まれません。 UO.Terminate("all") は互換性のある代替表記としてサポートされています。
- 実行中のプロシージャ、手動で一時停止してブレークポイントを設定したプロシージャ、組み込みの待機、および登録された遅延実行を停止します。仕事がないときに折り返し電話するのが安全です。
- ローカルの観光スポットと自動ルートを削除することは、その所有者を考慮に入れます。停止したスクリプトの残りのルートはゲーム スレッド上でキャンセルされます。それを置き換えたユーザーの新しいルートが保存されます。すでに送信されたモーション パッケージはキャンセルされません。
- キャンセルしても、すでにサーバーに送信されたアクションはロールバックされません。キャンセルをサポートしていないサードパーティのネイティブ プラグイン コードは、ストリームとともに安全に破棄できません。コマンド実行後の新しい明示的な開始は許可されます。チェックボックスが有効になっている場合、クリーンアップが完了するまで試行はキューに入れられるのではなくスキップされるという意味で、スペースが空くまで待機します。

<a name="entry-api-uo-terminateall-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="entry-api-uo-terminateall-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.TerminateAll");
UO.TerminateAll();
```

<a name="entry-api-uo-terminateall-1動作中のスクリプト内のすべてのスクリプトのチェックを停止します---直接スクリプト"></a>
#### 1。動作中のスクリプト内のすべてのスクリプトのチェックを停止します - 直接スクリプト

**引数と実行の流れ：**

- TerminateAll にはパラメータがありません。条件 UO.Dead() は、次の反復の前にキャラクターの死亡をチェックします。
- 条件が満たされると、現在のメイン実行と残りの実行 C# の両方がキャンセルされます。 Print メッセージは停止の前に配置されます。これは、このプロシージャのコードが停止の後に停止するためです。
- この例では、WaitAsync(250) ​​はチェック間の一時停止 250 ミリ秒を指定します。 stop コマンドは、通常のスクリプトの一時停止の長さを変更しません。

```csharp
for (int cycle = (int)(1); cycle <= 10; cycle += (int)(1))
{
    if (Truth(UO.Dead()))
    {
        UO.Print("Character is dead: stopping all C# scripts");
        UO.TerminateAll();
    }
    await Delay(250);
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-terminateall-2すべてのスクリプト機能と互換性のあるフォーム"></a>
#### 2。すべてのスクリプト機能と互換性のあるフォーム

**引数と実行の流れ：**

- この代替表記では、UO.Terminate を 1 つのパラメーター subrutineName="all" とともに使用します。これは UO.TerminateAll() に相当します。
- 文字列 all は特別な値であり、宣言する必要があるプロシージャの名前ではありません。 EmergencyStopもキャンセルされます。
- 緊急ゲーム キーの場合は、最初の例の 1 行コマンドを使用します。別のプロシージャ EmergencyStop 自体は、並列実行の禁止の対象となります。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print("Stopping all C# scripts");
    UO.Terminate("all");
    return null;
}
```

<a name="entry-api-uo-terminateall-3必要なオブジェクトが使用できなくなった場合は一般的な操作を停止します---スクリプト-クラス"></a>
#### 3。必要なオブジェクトが使用できなくなった場合は、一般的な操作を停止します - スクリプト クラス

**引数と実行の流れ：**

- GetSerial は、serial に必要なオブジェクト、ここでは独自のバックパックを格納します。 Exists=0 は、このオブジェクトが現在クライアントにとって不明であることを意味します。
- TerminateAll は、選択した条件に違反した場合にのみ、引数なしで呼び出されます。このポリシーは、特定のバックパックでの作業だけでなく、すべての手順を停止します。
- まず、停止理由が表示されます。キャンセル要求が行われると、現在の手順も終了します。次の行動は期待できません。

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
        var bag = UO.GetSerial("backpack");
        if (Truth(UO.Exists(bag) == 0))
        {
            UO.Print("Required backpack is unavailable: stopping all scripts");
            UO.TerminateAll();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-terminateall-4接続が失われた後にすべての作業を停止---直接スクリプト"></a>
#### 4。接続が失われた後にすべての作業を停止 - 直接スクリプト

**引数と実行の流れ：**

- 接続がない場合はすべての起動が停止します。このコマンドはキャンセルされたスクリプトの数を返さず、現在の実行もキャンセルします。

```csharp
if (UO.Connected() == 0)
{
    UO.Print("Disconnected: requesting cancellation of every active script");
    UO.TerminateAll();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-terminateall-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="entry-api-uo-terminateall-uoterminateall--uoterminateall"></a>
#### `UO.TerminateAll()` — `UO.TerminateAll()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.TerminateAll`](JA-Runtime-Helpers-0#helper-0673761e99013dfe).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Terminate`](JA-Runtime-Helpers-9#helper-95d64ec97c642bfc): `bridge.Terminate("all")`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void TerminateAll() => bridge.Terminate("all");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


