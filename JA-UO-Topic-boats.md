[Українська](UO-Topic-boats) · [Русский](RU-UO-Topic-boats) · [English](EN-UO-Topic-boats) · [Deutsch](DE-UO-Topic-boats) · [Français](FR-UO-Topic-boats) · [Italiano](IT-UO-Topic-boats) · [Español](ES-UO-Topic-boats) · [繁體中文](ZH-TW-UO-Topic-boats) · [日本語](JA-UO-Topic-boats) · [한국어](KO-UO-Topic-boats)

# ボート

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

ボートの移動と停止を制御します。チームの空き状況は、現在のボートとサーバーによって決まります。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| MoveBoat | [UO.MoveBoat](JA-UO-Topic-boats#uo-moveboat) |
| StopBoat | [UO.StopBoat](JA-UO-Topic-boats#uo-stopboat) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### ボートコントロール

[UO.MoveBoat](JA-UO-Topic-boats#uo-moveboat) · [UO.StopBoat](JA-UO-Topic-boats#uo-stopboat)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.MoveBoat

[パラメータ、結果、およびすべてのシナリオ](JA-UO-Topic-boats#uo-moveboat)

```csharp
UO.MoveBoat(0, 1);
```

### UO.StopBoat

[パラメータ、結果、およびすべてのシナリオ](JA-UO-Topic-boats#uo-stopboat)

```csharp
UO.StopBoat();
```

## コマンドの完全なリファレンス

---

<a name="uo-moveboat"></a>
## UO.MoveBoat

[Українська](UO-Topic-boats#uo-moveboat) · [Русский](RU-UO-Topic-boats#uo-moveboat) · [English](EN-UO-Topic-boats#uo-moveboat) · [Deutsch](DE-UO-Topic-boats#uo-moveboat) · [Français](FR-UO-Topic-boats#uo-moveboat) · [Italiano](IT-UO-Topic-boats#uo-moveboat) · [Español](ES-UO-Topic-boats#uo-moveboat) · [繁體中文](ZH-TW-UO-Topic-boats#uo-moveboat) · [日本語](JA-UO-Topic-boats#uo-moveboat) · [한국어](KO-UO-Topic-boats#uo-moveboat)

<a name="uo-moveboat-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.MoveBoat(object? arg0, object? arg1);
```

ボートの方向と速度を要求します。

<a name="uo-moveboat-引数"></a>
### 引数

- `Direction` - int、下位 3 ビットは方向 0..7: N、NE、E、SE、S、SW、W、NW を指定します。
- `Speed` - int、0..255 に制限され、byte に削減されます。 0—停止リクエスト。セル/秒単位の速度ではなく、プロトコル コード。

<a name="uo-moveboat-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-moveboat-動作"></a>
### 動作

- Bridge.MoveBoat は BoatMovingManager.MoveRequest((Direction)(方向&7)、クランプ(速度,0,255))を呼び出します。現在のボートおよび制御権はクライアント/サーバーによって決定されます。
- パスファインダーを介してキャラクターを移動したり、ステップを待機したり、ボートの座標を返したりしません。サーバーがリクエストを拒否する可能性があります。

<a name="uo-moveboat-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-moveboat-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.MoveBoat");
UO.MoveBoat(0, 1);
```

<a name="uo-moveboat-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- ボートの方向と速度を要求します。

```csharp
UO.MoveBoat(0, 1);
```

<a name="uo-moveboat-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Bridge.MoveBoat は BoatMovingManager.MoveRequest((Direction)(方向&7)、クランプ(速度,0,255))を呼び出します。現在のボートおよび制御権はクライアント/サーバーによって決定されます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MoveBoat(2, 1);
    UO.Wait(500);
    UO.StopBoat();
    return null;
}
```

<a name="uo-moveboat-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- パスファインダーを介してキャラクターを移動したり、ステップを待機したり、ボートの座標を返したりしません。サーバーがリクエストを拒否する可能性があります。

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
        UO.MoveBoat(0, 0);
        return null;
    }
}
```

---

<a name="uo-stopboat"></a>
## UO.StopBoat

[Українська](UO-Topic-boats#uo-stopboat) · [Русский](RU-UO-Topic-boats#uo-stopboat) · [English](EN-UO-Topic-boats#uo-stopboat) · [Deutsch](DE-UO-Topic-boats#uo-stopboat) · [Français](FR-UO-Topic-boats#uo-stopboat) · [Italiano](IT-UO-Topic-boats#uo-stopboat) · [Español](ES-UO-Topic-boats#uo-stopboat) · [繁體中文](ZH-TW-UO-Topic-boats#uo-stopboat) · [日本語](JA-UO-Topic-boats#uo-stopboat) · [한국어](KO-UO-Topic-boats#uo-stopboat)

<a name="uo-stopboat-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.StopBoat();
```

ボートに動きを止めるよう要求します。

<a name="uo-stopboat-引数"></a>
### 引数

パラメータはありません。

<a name="uo-stopboat-戻り値"></a>
### 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

<a name="uo-stopboat-動作"></a>
### 動作

- StopBoat は、Player.Direction (または Player なしの北)、speed=0 を指定して BoatMovingManager.MoveRequest を呼び出します。このリクエストはボートのサーバー位置を返しません。
- 例では、UO.Wait はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

<a name="uo-stopboat-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-stopboat-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.StopBoat");
UO.StopBoat();
```

<a name="uo-stopboat-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- ボートに動きを止めるよう要求します。

```csharp
UO.StopBoat();
```

<a name="uo-stopboat-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- StopBoat は、Player.Direction (または Player なしの北)、speed=0 を指定して BoatMovingManager.MoveRequest を呼び出します。このリクエストはボートのサーバー位置を返しません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.IsOnline()))
    {
        UO.StopBoat();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-stopboat-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 例では、UO.Wait はスクリプトの一時停止のみを指定します。一時停止が終了しても、サーバーがリクエストを完了したことは証明されません。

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
        UO.StopBoat();
        UO.Wait(250);
        UO.Print(UO.GetX());
        return null;
    }
}
```
