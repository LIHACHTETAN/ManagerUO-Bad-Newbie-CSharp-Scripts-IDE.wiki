[Українська](UO-Topic-world-geometry-Part-2) · [Русский](RU-UO-Topic-world-geometry-Part-2) · [English](EN-UO-Topic-world-geometry-Part-2) · [Deutsch](DE-UO-Topic-world-geometry-Part-2) · [Français](FR-UO-Topic-world-geometry-Part-2) · [Italiano](IT-UO-Topic-world-geometry-Part-2) · [Español](ES-UO-Topic-world-geometry-Part-2) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2) · [日本語](JA-UO-Topic-world-geometry-Part-2) · [한국어](KO-UO-Topic-world-geometry-Part-2)

# 世界と幾何学 — 2

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## リファレンスの各部

[1](JA-UO-Topic-world-geometry) · [2](JA-UO-Topic-world-geometry-Part-2)

## コマンドの完全なリファレンス

---

<a name="uo-removeuserstatic"></a>
## UO.RemoveUserStatic

[Українська](UO-Topic-world-geometry-Part-2#uo-removeuserstatic) · [Русский](RU-UO-Topic-world-geometry-Part-2#uo-removeuserstatic) · [English](EN-UO-Topic-world-geometry-Part-2#uo-removeuserstatic) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uo-removeuserstatic) · [Français](FR-UO-Topic-world-geometry-Part-2#uo-removeuserstatic) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uo-removeuserstatic) · [Español](ES-UO-Topic-world-geometry-Part-2#uo-removeuserstatic) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uo-removeuserstatic) · [日本語](JA-UO-Topic-world-geometry-Part-2#uo-removeuserstatic) · [한국어](KO-UO-Topic-world-geometry-Part-2#uo-removeuserstatic)

<a name="uo-removeuserstatic-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.RemoveUserStatic(object? arg0);
```

カスタム静的エントリを削除します。 ID.

<a name="uo-removeuserstatic-引数"></a>
### 引数

- `ID` - int ID、返された AddUserStatic; graphic/type ではありません。

<a name="uo-removeuserstatic-戻り値"></a>
### 戻り値

数値フラグ int: 1 - レコードが削除されました、0 - ID が見つかりませんでした。

<a name="uo-removeuserstatic-動作"></a>
### 動作

- 最初の状態。UserStatics。削除します。削除が成功した場合のみ、bridge.RemoveUserStatic(id) が呼び出されます。削除は標準の静的マップ ファイルには適用されません。
- ローカルのカスタム ジオメトリが現在の状態から削除されます。サーバー項目およびその他の ID 項目は変更されません。
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。

<a name="uo-removeuserstatic-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-removeuserstatic-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.RemoveUserStatic(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-removeuserstatic-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- カスタム静的エントリを削除します。 ID.

```csharp
UO.Print(UO.RemoveUserStatic(1));
```

<a name="uo-removeuserstatic-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- 最初の状態。UserStatics。削除します。削除が成功した場合のみ、bridge.RemoveUserStatic(id) が呼び出されます。削除は標準の静的マップ ファイルには適用されません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.UserStaticExists(1)))
    {
        UO.Print(UO.RemoveUserStatic(1));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-removeuserstatic-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- ローカルのカスタム ジオメトリが現在の状態から削除されます。サーバー項目およびその他の ID 項目は変更されません。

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
        var records = UO.GetUserStatics();
        if (Truth(UO.GetArrayLength(records) > 0))
        {
            var id = records[0][0];
            UO.Print(UO.RemoveUserStatic(id));
            UO.Print(UO.UserStaticExists(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-userstaticexists"></a>
## UO.UserStaticExists

[Українська](UO-Topic-world-geometry-Part-2#uo-userstaticexists) · [Русский](RU-UO-Topic-world-geometry-Part-2#uo-userstaticexists) · [English](EN-UO-Topic-world-geometry-Part-2#uo-userstaticexists) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uo-userstaticexists) · [Français](FR-UO-Topic-world-geometry-Part-2#uo-userstaticexists) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uo-userstaticexists) · [Español](ES-UO-Topic-world-geometry-Part-2#uo-userstaticexists) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uo-userstaticexists) · [日本語](JA-UO-Topic-world-geometry-Part-2#uo-userstaticexists) · [한국어](KO-UO-Topic-world-geometry-Part-2#uo-userstaticexists)

<a name="uo-userstaticexists-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.UserStaticExists(object? arg0);
```

ユーザーの静的レコードに ID が存在するかどうかを確認します。

<a name="uo-userstaticexists-引数"></a>
### 引数

- `id` — int ID AddUserStatic; graphic/type ではなく、serial ではありません。

<a name="uo-userstaticexists-戻り値"></a>
### 戻り値

数値フラグ int: 1 - キーは状態にあります。 UserStatics、0 - 不在。

<a name="uo-userstaticexists-動作"></a>
### 動作

- 実行時辞書では ContainsKey のみがチェックされます。マップ上のオブジェクトの可視性、ブリッジ オブジェクトの正常な作成、およびサーバー ワールドはチェックされません。
- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。
- 通常のクライアント ホストでは、この状態データは GetPersistentState マネージャーから取得され、同じワールド/プロファイルのスクリプト/チャット/マクロに共通であり、1 つのスクリプトに属しません。別のプロセス、または明らかに別個の InjectionRuntimeState の状態は異なります。プロファイルをロード/クリアすると、プロファイルを置き換えることができます。保存された serial はロードされたワールドに対して引き続きチェックされます。

<a name="uo-userstaticexists-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-userstaticexists-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.UserStaticExists(1);
UO.Print("UserStaticExists: " + Convert.ToString(result));
```

<a name="uo-userstaticexists-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- ユーザーの静的レコードに ID が存在するかどうかを確認します。

```csharp
UO.Print(UO.UserStaticExists(1));
```

<a name="uo-userstaticexists-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- 実行時辞書では ContainsKey のみがチェックされます。マップ上のオブジェクトの可視性、ブリッジ オブジェクトの正常な作成、およびサーバー ワールドはチェックされません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.UserStaticExists(1)))
    {
        UO.Print(UO.GetUserStatic(1));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-userstaticexists-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 現在のローカル状態を読み取ります。パッケージ、ターゲット、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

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
        var records = UO.GetUserStatics();
        if (Truth(UO.GetArrayLength(records) > 0))
        {
            UO.Print(UO.UserStaticExists(records[0][0]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-worldnum"></a>
## UO.WorldNum

[Українська](UO-Topic-world-geometry-Part-2#uo-worldnum) · [Русский](RU-UO-Topic-world-geometry-Part-2#uo-worldnum) · [English](EN-UO-Topic-world-geometry-Part-2#uo-worldnum) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uo-worldnum) · [Français](FR-UO-Topic-world-geometry-Part-2#uo-worldnum) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uo-worldnum) · [Español](ES-UO-Topic-world-geometry-Part-2#uo-worldnum) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uo-worldnum) · [日本語](JA-UO-Topic-world-geometry-Part-2#uo-worldnum) · [한국어](KO-UO-Topic-world-geometry-Part-2#uo-worldnum)

<a name="uo-worldnum-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.WorldNum();
```

クライアントモデルから現在のカード番号を読み取ります。

<a name="uo-worldnum-引数"></a>
### 引数

パラメータはありません。

<a name="uo-worldnum-戻り値"></a>
### 戻り値

int — クライアントの現在のカードのインデックス。通常は、0=フェルッカ、1=トランメル、2=イルシェナー、3=マラス、4=トクノ、5=テル・ムールです。ユーザー サーバーは異なるカード セットを使用する場合があります。 0 は本格的なマップであり、エラーの兆候ではありません。

<a name="uo-worldnum-動作"></a>
### 動作

- 受信済みのローカルデータを読み込みます。このリクエストはステータスをオープンせず、サーバーに更新の送信を強制しません。死亡、マップの遷移、またはオブジェクトの削除後、2 つの呼び出しの間で値が変化する可能性があります。
- これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

<a name="uo-worldnum-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-worldnum-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.WorldNum();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-worldnum-1キャラクターの現在の値を表示---直接スクリプト"></a>
#### 1。キャラクターの現在の値を表示 - 直接スクリプト

**引数と実行の流れ：**

- 引数なしの呼び出しは、self を参照します。 valueには現在のカード番号が格納されます。
- Convert.ToString は出力する数値を変換するもので、結果の意味は変わりません。

```csharp
var value = UO.WorldNum();
UO.Print("WorldNum: " + Convert.ToString(value));
```

<a name="uo-worldnum-2アプリケーション検証での値の使用---スクリプト関数"></a>
#### 2。アプリケーション検証での値の使用 - スクリプト関数

**引数と実行の流れ：**

- 値は引数なしで 1 回読み取られます。現在のカード番号は、表示される計算または条件に使用されます。
- 数値しきい値はスクリプト条件の例であり、新しいクライアントの制限ではありません。このフィールドには、上記のサーバー単位と制限が格納されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.WorldNum();
    var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), value);
    UO.Print("Land record length: " + Convert.ToString(ArrayLength(land)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-worldnum-3変化を-1-秒で監視する---スクリプト-クラス"></a>
#### 3。変化を 1 秒で監視する - スクリプト クラス

**引数と実行の流れ：**

- 引数なしの両方の呼び出しは、現在の値を読み取ります。 UO.Wait(1000) はショット間にミリ秒単位の一時停止を与えます。
- 比較される変化は現在のカードの番号です。例は世界を変えることはなく、無限に待つこともありません。この 1 秒以内のイベントは見逃される可能性があります。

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
        var before = UO.WorldNum();
        await Delay(1000);
        var after = UO.WorldNum();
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

<a name="uo-x"></a>
## UO.X

[Українська](UO-Topic-world-geometry-Part-2#uo-x) · [Русский](RU-UO-Topic-world-geometry-Part-2#uo-x) · [English](EN-UO-Topic-world-geometry-Part-2#uo-x) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uo-x) · [Français](FR-UO-Topic-world-geometry-Part-2#uo-x) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uo-x) · [Español](ES-UO-Topic-world-geometry-Part-2#uo-x) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uo-x) · [日本語](JA-UO-Topic-world-geometry-Part-2#uo-x) · [한국어](KO-UO-Topic-world-geometry-Part-2#uo-x)

<a name="uo-x-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.X();
```

クライアント モデルから X 座標を読み取ります。

<a name="uo-x-引数"></a>
### 引数

パラメータはありません。

<a name="uo-x-戻り値"></a>
### 戻り値

int はロードされたオブジェクトの X 座標です。キャラクター/ワールド アイテムの場合、これはワールド セルです。バッグ内のアイテムの場合、これはコンテナ内の座標です。未知のオブジェクトは 0 を与えますが、X=0 も有効です。

<a name="uo-x-動作"></a>
### 動作

- 受信済みのローカルデータを読み込みます。このリクエストはステータスをオープンせず、サーバーに更新の送信を強制しません。死亡、マップの遷移、またはオブジェクトの削除後、2 つの呼び出しの間で値が変化する可能性があります。
- これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

<a name="uo-x-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-x-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.X();
UO.Print("X: " + Convert.ToString(result));
```

<a name="uo-x-1キャラクターの現在の値を表示---直接スクリプト"></a>
#### 1。キャラクターの現在の値を表示 - 直接スクリプト

**引数と実行の流れ：**

- 引数なしの呼び出しは、self を参照します。 valueにはx座標が格納されます。
- Convert.ToString は出力する数値を変換するもので、結果の意味は変わりません。

```csharp
var value = UO.X();
UO.Print("X: " + Convert.ToString(value));
```

<a name="uo-x-2アプリケーション検証での値の使用---スクリプト関数"></a>
#### 2。アプリケーション検証での値の使用 - スクリプト関数

**引数と実行の流れ：**

- 値は引数なしで 1 回読み取られます。 x 座標は、示されている計算または条件で使用されます。
- 数値しきい値はスクリプト条件の例であり、新しいクライアントの制限ではありません。このフィールドには、上記のサーバー単位と制限が格納されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.X();
    UO.Print("Two tiles east would be X=" + Convert.ToString(value + 2));
    return null;
}
```

<a name="uo-x-3変化を-1-秒で監視する---スクリプト-クラス"></a>
#### 3。変化を 1 秒で監視する - スクリプト クラス

**引数と実行の流れ：**

- 引数なしの両方の呼び出しは、現在の値を読み取ります。 UO.Wait(1000) はショット間にミリ秒単位の一時停止を与えます。
- 変更は X 座標で比較されます。この例では何も変更せず、無期限に待機することもありません。この 1 秒以内のイベントは見逃される可能性があります。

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
        var before = UO.X();
        await Delay(1000);
        var after = UO.X();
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

<a name="uo-y"></a>
## UO.Y

[Українська](UO-Topic-world-geometry-Part-2#uo-y) · [Русский](RU-UO-Topic-world-geometry-Part-2#uo-y) · [English](EN-UO-Topic-world-geometry-Part-2#uo-y) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uo-y) · [Français](FR-UO-Topic-world-geometry-Part-2#uo-y) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uo-y) · [Español](ES-UO-Topic-world-geometry-Part-2#uo-y) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uo-y) · [日本語](JA-UO-Topic-world-geometry-Part-2#uo-y) · [한국어](KO-UO-Topic-world-geometry-Part-2#uo-y)

<a name="uo-y-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.Y();
```

クライアント モデルから Y 座標を読み取ります。

<a name="uo-y-引数"></a>
### 引数

パラメータはありません。

<a name="uo-y-戻り値"></a>
### 戻り値

int — ロードされたオブジェクトの Y 座標。キャラクター/ワールド アイテムの場合、これはワールド セルであり、バッグ内のアイテムの場合、これはコンテナ内の位置です。未知のオブジェクトは 0 を与えます。

<a name="uo-y-動作"></a>
### 動作

- 受信済みのローカルデータを読み込みます。このリクエストはステータスをオープンせず、サーバーに更新の送信を強制しません。死亡、マップの遷移、またはオブジェクトの削除後、2 つの呼び出しの間で値が変化する可能性があります。
- これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

<a name="uo-y-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-y-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.Y();
UO.Print("Y: " + Convert.ToString(result));
```

<a name="uo-y-1キャラクターの現在の値を表示---直接スクリプト"></a>
#### 1。キャラクターの現在の値を表示 - 直接スクリプト

**引数と実行の流れ：**

- 引数なしの呼び出しは、self を参照します。 valueにはy座標が格納されます。
- Convert.ToString は出力する数値を変換するもので、結果の意味は変わりません。

```csharp
var value = UO.Y();
UO.Print("Y: " + Convert.ToString(value));
```

<a name="uo-y-2アプリケーション検証での値の使用---スクリプト関数"></a>
#### 2。アプリケーション検証での値の使用 - スクリプト関数

**引数と実行の流れ：**

- 値は引数なしで 1 回読み取られます。 y 座標は、示されている計算または条件で使用されます。
- 数値しきい値はスクリプト条件の例であり、新しいクライアントの制限ではありません。このフィールドには、上記のサーバー単位と制限が格納されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.Y();
    UO.Print("Two tiles south would be Y=" + Convert.ToString(value + 2));
    return null;
}
```

<a name="uo-y-3変化を-1-秒で監視する---スクリプト-クラス"></a>
#### 3。変化を 1 秒で監視する - スクリプト クラス

**引数と実行の流れ：**

- 引数なしの両方の呼び出しは、現在の値を読み取ります。 UO.Wait(1000) はショット間にミリ秒単位の一時停止を与えます。
- 変更は Y 座標で比較されます。この例では何も変更せず、無期限に待機することもありません。この 1 秒以内のイベントは見逃される可能性があります。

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
        var before = UO.Y();
        await Delay(1000);
        var after = UO.Y();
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

<a name="uo-z"></a>
## UO.Z

[Українська](UO-Topic-world-geometry-Part-2#uo-z) · [Русский](RU-UO-Topic-world-geometry-Part-2#uo-z) · [English](EN-UO-Topic-world-geometry-Part-2#uo-z) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uo-z) · [Français](FR-UO-Topic-world-geometry-Part-2#uo-z) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uo-z) · [Español](ES-UO-Topic-world-geometry-Part-2#uo-z) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uo-z) · [日本語](JA-UO-Topic-world-geometry-Part-2#uo-z) · [한국어](KO-UO-Topic-world-geometry-Part-2#uo-z)

<a name="uo-z-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.Z();
```

クライアント モデルから Z 高さを読み取ります。

<a name="uo-z-引数"></a>
### 引数

パラメータはありません。

<a name="uo-z-戻り値"></a>
### 戻り値

int はワールド単位で表したオブジェクトの高さで、通常は -128..127 です。これはフロア番号や機器の階層ではありません。 0 は、実際の高さ、または物体の不在の結果である可能性があります。

<a name="uo-z-動作"></a>
### 動作

- 受信済みのローカルデータを読み込みます。このリクエストはステータスをオープンせず、サーバーに更新の送信を強制しません。死亡、マップの遷移、またはオブジェクトの削除後、2 つの呼び出しの間で値が変化する可能性があります。
- これらは読み取り関数です。結果を変数に代入すると、スナップショットが保存されます。キャラクターの特性は変わりません。名前では大文字と小文字が区別されません。必要な数の引数を指定して、示されている形式を正確に使用してください。

<a name="uo-z-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-z-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.Z();
UO.Print("Z: " + Convert.ToString(result));
```

<a name="uo-z-1キャラクターの現在の値を表示---直接スクリプト"></a>
#### 1。キャラクターの現在の値を表示 - 直接スクリプト

**引数と実行の流れ：**

- 引数なしの呼び出しは、self を参照します。 Z高さはvalueに格納されます。
- Convert.ToString は出力する数値を変換するもので、結果の意味は変わりません。

```csharp
var value = UO.Z();
UO.Print("Z: " + Convert.ToString(value));
```

<a name="uo-z-2アプリケーション検証での値の使用---スクリプト関数"></a>
#### 2。アプリケーション検証での値の使用 - スクリプト関数

**引数と実行の流れ：**

- 値は引数なしで 1 回読み取られます。 Z 高さは、示されている計算または条件で使用されます。
- 数値しきい値はスクリプト条件の例であり、新しいクライアントの制限ではありません。このフィールドには、上記のサーバー単位と制限が格納されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.Z();
    var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
    if (Truth(ArrayLength(land) >= 3))
    {
        UO.Print("Height above land: " + Convert.ToString(value - land[1]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-z-3変化を-1-秒で監視する---スクリプト-クラス"></a>
#### 3。変化を 1 秒で監視する - スクリプト クラス

**引数と実行の流れ：**

- 引数なしの両方の呼び出しは、現在の値を読み取ります。 UO.Wait(1000) はショット間にミリ秒単位の一時停止を与えます。
- 比較される変化は高さ Z です。この例ではワールド内で何も変更せず、無期限に待機することもありません。この 1 秒以内のイベントは見逃される可能性があります。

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
        var before = UO.Z();
        await Delay(1000);
        var after = UO.Z();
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
