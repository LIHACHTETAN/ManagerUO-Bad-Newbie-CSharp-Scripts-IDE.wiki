[Українська](UO-Topic-proxy) · [Русский](RU-UO-Topic-proxy) · [English](EN-UO-Topic-proxy) · [Deutsch](DE-UO-Topic-proxy) · [Français](FR-UO-Topic-proxy) · [Italiano](IT-UO-Topic-proxy) · [Español](ES-UO-Topic-proxy) · [繁體中文](ZH-TW-UO-Topic-proxy) · [日本語](JA-UO-Topic-proxy) · [한국어](KO-UO-Topic-proxy)

# プロキシ

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

プロキシの互換性のある名前 API。レジストリに名前が存在するだけでは、トランスポートのサポートが証明されるわけではありません。実際の制限は各カードに示されています。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| UseProxy | [UO.UseProxy](JA-UO-Topic-proxy#uouseproxy) |
| ProxyIP | [UO.ProxyIP](JA-UO-Topic-proxy#uoproxyip-1) |
| ProxyPort | [UO.ProxyPort](JA-UO-Topic-proxy#uoproxyport-1) |
| Authentication | [UO.UseProxy](JA-UO-Topic-proxy#uouseproxy) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### プロキシ構成

[UO.UseProxy](JA-UO-Topic-proxy#uouseproxy) · [UO.ProxyIP](JA-UO-Topic-proxy#uoproxyip-1) · [UO.ProxyPort](JA-UO-Topic-proxy#uoproxyport-1)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.ProxyIP

[パラメータ、結果、およびすべてのシナリオ](JA-UO-Topic-proxy#uoproxyip-1)

```csharp
return UO.ProxyIP();
```

### UO.ProxyPort

[パラメータ、結果、およびすべてのシナリオ](JA-UO-Topic-proxy#uoproxyport-1)

```csharp
return UO.ProxyPort();
```

## コマンドの完全なリファレンス

---

<a name="uo-proxyip"></a>
## UO.ProxyIP

[Українська](UO-Topic-proxy#uoproxyip-1) · [Русский](RU-UO-Topic-proxy#uoproxyip-1) · [English](EN-UO-Topic-proxy#uoproxyip-1) · [Deutsch](DE-UO-Topic-proxy#uoproxyip-1) · [Français](FR-UO-Topic-proxy#uoproxyip-1) · [Italiano](IT-UO-Topic-proxy#uoproxyip-1) · [Español](ES-UO-Topic-proxy#uoproxyip-1) · [繁體中文](ZH-TW-UO-Topic-proxy#uoproxyip-1) · [日本語](JA-UO-Topic-proxy#uoproxyip-1) · [한국어](KO-UO-Topic-proxy#uoproxyip-1)

<a name="uo-proxyip-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.ProxyIP();
```

現在のプロファイルのプロキシ アドレスを読み取り、接続する前に選択されたルートを確認します。

<a name="uo-proxyip-引数"></a>
### 引数

パラメータはありません。

<a name="uo-proxyip-戻り値"></a>
### 戻り値

string: 指定された IP または DNS はプロキシ名です。直接結合の場合は空の文字列。ここでは、DNS-name は IP に変換されません。これはゲームサーバーのアドレスではありません。

<a name="uo-proxyip-動作"></a>
### 動作

- パラメータはありません。接続なしの場合も含めて、このセッションの所有者の設定を読み取ります。プロキシを有効または無効にせず、プロキシにアクセスせず、再接続したり、パスワードを公開したりしません。マネージド プロキシを使用しない通常の Full は、直接接続値を返します。接続の変更を適用するには、プロファイルを変更し、セッションを再起動します。プロファイルはログインとゲーム接続の両方に使用されます。

<a name="uo-proxyip-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-proxyip-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.ProxyIP();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-proxyip-1-uoproxyip---1---直接スクリプト"></a>
#### 1。 UO.ProxyIP - 1 - 直接スクリプト

**引数と実行の流れ：**

- Main は現在の設定を返します。 proxy.example.invalid:1080 の場合、アドレスは「proxy.example.invalid」、ポート 1080、UseProxy == 1 です。直接接続の場合は、それぞれ「」、0、0。サンプル ドメインはスタブであり、動作するプロキシではありません。

```csharp
return UO.ProxyIP();
```

<a name="uo-proxyip-2-uoproxyip--2--スクリプト関数"></a>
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

<a name="uo-proxyip-3-uoproxyip---3---シナリオクラス"></a>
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
<a name="uo-proxyip-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-proxyip-uoproxyip--uoproxyip"></a>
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

---

<a name="uo-proxyport"></a>
## UO.ProxyPort

[Українська](UO-Topic-proxy#uoproxyport-1) · [Русский](RU-UO-Topic-proxy#uoproxyport-1) · [English](EN-UO-Topic-proxy#uoproxyport-1) · [Deutsch](DE-UO-Topic-proxy#uoproxyport-1) · [Français](FR-UO-Topic-proxy#uoproxyport-1) · [Italiano](IT-UO-Topic-proxy#uoproxyport-1) · [Español](ES-UO-Topic-proxy#uoproxyport-1) · [繁體中文](ZH-TW-UO-Topic-proxy#uoproxyport-1) · [日本語](JA-UO-Topic-proxy#uoproxyport-1) · [한국어](KO-UO-Topic-proxy#uoproxyport-1)

<a name="uo-proxyport-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.ProxyPort();
```

現在のプロファイルのプロキシ ポートを読み取り、アドレスとポートのペアを確認します。

<a name="uo-proxyport-引数"></a>
### 引数

パラメータはありません。

<a name="uo-proxyport-戻り値"></a>
### 戻り値

int: 1..65535 に設定されたプロキシ ポート。 0 直接接続用。これはゲームサーバーのポートではありません。

<a name="uo-proxyport-動作"></a>
### 動作

- パラメータはありません。接続なしの場合も含めて、このセッションの所有者の設定を読み取ります。プロキシを有効または無効にせず、プロキシにアクセスせず、再接続したり、パスワードを公開したりしません。マネージド プロキシを使用しない通常の Full は、直接接続値を返します。接続の変更を適用するには、プロファイルを変更し、セッションを再起動します。プロファイルはログインとゲーム接続の両方に使用されます。

<a name="uo-proxyport-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-proxyport-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.ProxyPort();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-proxyport-1-uoproxyport---1---直接スクリプト"></a>
#### 1。 UO.ProxyPort - 1 - 直接スクリプト

**引数と実行の流れ：**

- Main は現在の設定を返します。 proxy.example.invalid:1080 の場合、アドレスは「proxy.example.invalid」、ポート 1080、UseProxy == 1 です。直接接続の場合は、それぞれ「」、0、0。サンプル ドメインはスタブであり、動作するプロキシではありません。

```csharp
return UO.ProxyPort();
```

<a name="uo-proxyport-2-uoproxyport--2--スクリプト関数"></a>
#### 2。 UO.ProxyPort — 2 — スクリプト関数

**引数と実行の流れ：**

- RouteLabel は、設定されたルートの署名を構築します: アドレス:ポート、または直接接続の場合は「direct」。ログイン名とパスワードが読み取れません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    return RouteLabel();
    return null;
}

dynamic RouteLabel()
{
    if (Truth(UO.UseProxy()))
    {
        return UO.ProxyIP() + ":" + Convert.ToString(UO.ProxyPort());
    }

    return "direct";
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-proxyport-3-uoproxyport---3---シナリオクラス"></a>
#### 3。 UO.ProxyPort - 3 - シナリオクラス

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
<a name="uo-proxyport-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-proxyport-uoproxyport--uoproxyport"></a>
#### `UO.ProxyPort()` — `UO.ProxyPort()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-9#helper-9bb9af5afb96e1a3).

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "proxyport": return new InjectionValue((bridge as IProxyMetadataBridge)?.ProxyPort ?? 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-useproxy"></a>
## UO.UseProxy

[Українська](UO-Topic-proxy#uouseproxy) · [Русский](RU-UO-Topic-proxy#uouseproxy) · [English](EN-UO-Topic-proxy#uouseproxy) · [Deutsch](DE-UO-Topic-proxy#uouseproxy) · [Français](FR-UO-Topic-proxy#uouseproxy) · [Italiano](IT-UO-Topic-proxy#uouseproxy) · [Español](ES-UO-Topic-proxy#uouseproxy) · [繁體中文](ZH-TW-UO-Topic-proxy#uouseproxy) · [日本語](JA-UO-Topic-proxy#uouseproxy) · [한국어](KO-UO-Topic-proxy#uouseproxy)

<a name="uo-useproxy-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.UseProxy();
```

このセッションがプロキシ経由で接続するように構成されているかどうかを確認します。

<a name="uo-useproxy-引数"></a>
### 引数

パラメータはありません。

<a name="uo-useproxy-戻り値"></a>
### 戻り値

プロキシが設定されている場合は int 1 (true)、設定されていない場合は 0 (false)。 C# で、(result != 0) または (result == 1) をチェックします。 result のタイプは int であるため、if (result) および true との比較は許可されません。ユニットはプロキシの可用性や認証の成功を確認しません。

<a name="uo-useproxy-動作"></a>
### 動作

- パラメータはありません。接続なしの場合も含めて、このセッションの所有者の設定を読み取ります。プロキシを有効または無効にせず、プロキシにアクセスせず、再接続したり、パスワードを公開したりしません。マネージド プロキシを使用しない通常の Full は、直接接続値を返します。接続の変更を適用するには、プロファイルを変更し、セッションを再起動します。プロファイルはログインとゲーム接続の両方に使用されます。

<a name="uo-useproxy-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-useproxy-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.UseProxy();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-useproxy-1-uouseproxy---1---直接スクリプト"></a>
#### 1。 UO.UseProxy - 1 - 直接スクリプト

**引数と実行の流れ：**

- Main は現在の設定を返します。 proxy.example.invalid:1080 の場合、アドレスは「proxy.example.invalid」、ポート 1080、UseProxy == 1 です。直接接続の場合は、それぞれ「」、0、0。サンプル ドメインはスタブであり、動作するプロキシではありません。

```csharp
return UO.UseProxy();
```

<a name="uo-useproxy-2-uouseproxy--2--スクリプト関数"></a>
#### 2。 UO.UseProxy — 2 — スクリプト関数

**引数と実行の流れ：**

- RouteLabel は、設定されたルートの署名を構築します: アドレス:ポート、または直接接続の場合は「direct」。ログイン名とパスワードが読み取れません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    return RouteLabel();
    return null;
}

dynamic RouteLabel()
{
    if (Truth(UO.UseProxy()))
    {
        return UO.ProxyIP() + ":" + Convert.ToString(UO.ProxyPort());
    }

    return "direct";
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-useproxy-3-uouseproxy---3---シナリオクラス"></a>
#### 3。 UO.UseProxy - 3 - シナリオクラス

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
<a name="uo-useproxy-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-useproxy-uouseproxy--uouseproxy"></a>
#### `UO.UseProxy()` — `UO.UseProxy()`

**引数:** 引数はありません。

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-D#helper-d6e629239f63f115).

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "useproxy": return new InjectionValue((bridge as IProxyMetadataBridge)?.UsesProxy == true ? 1 : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
