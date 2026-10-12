[Українська](UO-Topic-conversion-compatibility) · [Русский](RU-UO-Topic-conversion-compatibility) · [English](EN-UO-Topic-conversion-compatibility) · [Deutsch](DE-UO-Topic-conversion-compatibility) · [Français](FR-UO-Topic-conversion-compatibility) · [Italiano](IT-UO-Topic-conversion-compatibility) · [Español](ES-UO-Topic-conversion-compatibility) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility) · [日本語](JA-UO-Topic-conversion-compatibility) · [한국어](KO-UO-Topic-conversion-compatibility)

# 変換と互換性

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

数値、serial、および従来のスクリプト形式を変換します。互換性のある名前には制限または明示的に禁止された操作がある場合があります。これはカードに示されています。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| Hex / int | [UO.Hex2Int](JA-UO-Topic-conversion-compatibility#uo-hex2int) · [UO.Int2Hex](JA-UO-Topic-conversion-compatibility#uo-int2hex) |
| EUO ↔ Injection | [UO.EUO2ID](JA-UO-Topic-conversion-compatibility#uo-euo2id) · [UO.EUO2Type](JA-UO-Topic-conversion-compatibility#uo-euo2type) · [UO.EUO2Inj](JA-UO-Topic-conversion-compatibility#uo-euo2inj) · [UO.Inj2EUO](JA-UO-Topic-conversion-compatibility#uo-inj2euo) |
| EasyUO | [UO.GetEasyUO](JA-UO-Topic-profiles-configuration#uo-geteasyuo) · [UO.SetEasyUO](JA-UO-Topic-profiles-configuration#uo-seteasyuo) |
|型変換 | [C#と標準ライブラリ](JA-CSharp-Language-Manual) [C#と標準ライブラリ](JA-CSharp-Language-Manual) [C#と標準ライブラリ](JA-CSharp-Language-Manual) [C#と標準ライブラリ](JA-CSharp-Language-Manual) [C#と標準ライブラリ](JA-CSharp-Language-Manual) · [C# and standard library](JA-CSharp-Language-Manual) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### 変換

[UO.Hex2Int](JA-UO-Topic-conversion-compatibility#uo-hex2int) · [UO.Int2Hex](JA-UO-Topic-conversion-compatibility#uo-int2hex) · [UO.ScanInt](JA-UO-Topic-conversion-compatibility#uo-scanint) · [UO.EUO2ID](JA-UO-Topic-conversion-compatibility#uo-euo2id) · [UO.EUO2Inj](JA-UO-Topic-conversion-compatibility#uo-euo2inj) · [UO.EUO2Type](JA-UO-Topic-conversion-compatibility#uo-euo2type) · [UO.Inj2EUO](JA-UO-Topic-conversion-compatibility#uo-inj2euo)

### 互換性の制限

[UO.BoxHack](JA-UO-Topic-conversion-compatibility#uo-boxhack) · [UO.ShutdownWindows](JA-UO-Topic-conversion-compatibility#uo-shutdownwindows)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.Int2Hex

[パラメータ、結果、およびすべてのシナリオ](JA-UO-Topic-conversion-compatibility#uo-int2hex)

```csharp
UO.Print(UO.Int2Hex(1073746484));
```

### UO.EUO2ID

[パラメータ、結果、およびすべてのシナリオ](JA-UO-Topic-conversion-compatibility#uo-euo2id)

```csharp
var value = UO.EUO2ID("B");
UO.Print(Convert.ToString(value));
```

## コマンドの完全なリファレンス

---

<a name="uo-boxhack"></a>
## UO.BoxHack

[Українська](UO-Topic-conversion-compatibility#uo-boxhack) · [Русский](RU-UO-Topic-conversion-compatibility#uo-boxhack) · [English](EN-UO-Topic-conversion-compatibility#uo-boxhack) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-boxhack) · [Français](FR-UO-Topic-conversion-compatibility#uo-boxhack) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-boxhack) · [Español](ES-UO-Topic-conversion-compatibility#uo-boxhack) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-boxhack) · [日本語](JA-UO-Topic-conversion-compatibility#uo-boxhack) · [한국어](KO-UO-Topic-conversion-compatibility#uo-boxhack)

<a name="uo-boxhack-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.BoxHack();
```

従来のネイティブ クライアント パッチ BoxHack が ClassicUO に必要ないという通知を出力します。

<a name="uo-boxhack-引数"></a>
### 引数

パラメータはありません。

<a name="uo-boxhack-戻り値"></a>
### 戻り値

void - 戻り値はありません。

<a name="uo-boxhack-動作"></a>
### 動作

- ExecuteLegacyManualAlias ブランチは SystemMessage のみを呼び出します。動き、音声、コンテナ、ネットワーク プロトコルは修正されません。

<a name="uo-boxhack-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-boxhack-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

コマンドは独立した文です。直前のメッセージは呼び出しの開始を示し、サーバーの動作完了を確認するものではありません。

```csharp
UO.Print("Calling UO.BoxHack");
UO.BoxHack();
```

<a name="uo-boxhack-1互換性に関する通知---ダイレクト-スクリプト"></a>
#### 1。互換性に関する通知 - ダイレクト スクリプト

**引数と実行の流れ：**

- このメッセージには、古いパッチが必要ないことが説明されています。

```csharp
UO.BoxHack();
```

<a name="uo-boxhack-2プロシージャの呼び出し---スクリプト関数"></a>
#### 2。プロシージャの呼び出し - スクリプト関数

**引数と実行の流れ：**

- 互換性手順によってゲームの世界が変わるわけではありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    CompatibilityNotice();
    return null;
}

void CompatibilityNotice()
{
    UO.BoxHack();
}
```

<a name="uo-boxhack-3スクリプトの継続---スクリプト-クラス"></a>
#### 3。スクリプトの継続 - スクリプト クラス

**引数と実行の流れ：**

- 診断メッセージの後、実行は続行されます。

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
        UO.BoxHack();
        UO.Print("continued");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-boxhack-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-boxhack-uoboxhack--uoboxhack"></a>
#### `UO.BoxHack()` — `UO.BoxHack()`

**引数:** 引数はありません。

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-4#helper-42d052e9ec1072e3).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](JA-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.")`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "boxhack":

                case "fixtalk":

                case "fixwalk":

                    SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.");

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-euo2id"></a>
## UO.EUO2ID

[Українська](UO-Topic-conversion-compatibility#uo-euo2id) · [Русский](RU-UO-Topic-conversion-compatibility#uo-euo2id) · [English](EN-UO-Topic-conversion-compatibility#uo-euo2id) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-euo2id) · [Français](FR-UO-Topic-conversion-compatibility#uo-euo2id) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-euo2id) · [Español](ES-UO-Topic-conversion-compatibility#uo-euo2id) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-euo2id) · [日本語](JA-UO-Topic-conversion-compatibility#uo-euo2id) · [한국어](KO-UO-Topic-conversion-compatibility#uo-euo2id)

<a name="uo-euo2id-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.EUO2ID(object? euo);
```

EasyUO リテラル表記を基数 26 で A=0 でデコードします。

<a name="uo-euo2id-引数"></a>
### 引数

- `euo` — EasyUO 文字列/値。文字は大文字に変換されます。文字以外の文字はスキップされます。

<a name="uo-euo2id-戻り値"></a>
### 戻り値

int — 結果の 32 ビット数値。これは 16 進文字列ではありません。

<a name="uo-euo2id-動作"></a>
### 動作

- value=value*26+(文字-A)を順次計算します。 uint アキュムレータはチェックされずに実行されるため、オーバーフローは 32 ビットにラップアラウンドします。空の文字列と文字のない文字列は 0 になります。世界中のオブジェクトを検索しません。

<a name="uo-euo2id-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-euo2id-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.EUO2ID("B");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-euo2id-1単一文字の値---直接スクリプト"></a>
#### 1。単一文字の値 - 直接スクリプト

**引数と実行の流れ：**

- B は数値 1 をエンコードします。

```csharp
var value = UO.EUO2ID("B");
UO.Print(Convert.ToString(value));
```

<a name="uo-euo2id-2文字以外の文字---スクリプト関数"></a>
#### 2。文字以外の文字 - スクリプト関数

**引数と実行の流れ：**

- 大文字と小文字は重要ではありません。ハイフンと感嘆符は省略されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.EUO2ID("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

<a name="uo-euo2id-3-null-エントリ---スクリプト-クラス"></a>
#### 3。 Null エントリ - スクリプト クラス

**引数と実行の流れ：**

- A コードはゼロです。結果は、オブジェクトが見つかったことを示しません。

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
        var value = UO.EUO2ID("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-euo2id-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-euo2id-uoeuo2ideuo--uoeuo2idany"></a>
#### `UO.EUO2ID(euo)` — `UO.EUO2ID(Any)`

**引数:** `euo` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-B#helper-b32bf6513d81c2d9).
- [`InjectionScript.Runtime.InjectionApiUO.DecodeEasyUoId`](JA-Runtime-Helpers-7#helper-7e2f3bcc3adc75c3): `DecodeEasyUoId(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "euo2id":

                case "euo2type": return new InjectionValue(DecodeEasyUoId(Text(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-euo2inj"></a>
## UO.EUO2Inj

[Українська](UO-Topic-conversion-compatibility#uo-euo2inj) · [Русский](RU-UO-Topic-conversion-compatibility#uo-euo2inj) · [English](EN-UO-Topic-conversion-compatibility#uo-euo2inj) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-euo2inj) · [Français](FR-UO-Topic-conversion-compatibility#uo-euo2inj) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-euo2inj) · [Español](ES-UO-Topic-conversion-compatibility#uo-euo2inj) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-euo2inj) · [日本語](JA-UO-Topic-conversion-compatibility#uo-euo2inj) · [한국어](KO-UO-Topic-conversion-compatibility#uo-euo2inj)

<a name="uo-euo2inj-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
string UO.EUO2Inj(object? easyValue);
```

EasyUO リテラル表記を基数 26 で A=0 でデコードします。

<a name="uo-euo2inj-引数"></a>
### 引数

- `easyValue` — EasyUO 文字列/値。文字は大文字に変換されます。文字以外の文字はスキップされます。

<a name="uo-euo2inj-戻り値"></a>
### 戻り値

string は、結果として得られる serial のインジェクションの 16 進文字列です。

<a name="uo-euo2inj-動作"></a>
### 動作

- value=value*26+(文字-A)を順次計算します。 uint アキュムレータはチェックされずに実行されるため、オーバーフローは 32 ビットにラップアラウンドします。空の文字列と文字のない文字列は 0 になります。世界中のオブジェクトを検索しません。

<a name="uo-euo2inj-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-euo2inj-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.EUO2Inj("B");
UO.Print("EUO2Inj: " + Convert.ToString(result));
```

<a name="uo-euo2inj-1単一文字の値---直接スクリプト"></a>
#### 1。単一文字の値 - 直接スクリプト

**引数と実行の流れ：**

- B は数値 1 をエンコードします。

```csharp
var value = UO.EUO2Inj("B");
UO.Print(Convert.ToString(value));
```

<a name="uo-euo2inj-2文字以外の文字---スクリプト関数"></a>
#### 2。文字以外の文字 - スクリプト関数

**引数と実行の流れ：**

- 大文字と小文字は重要ではありません。ハイフンと感嘆符は省略されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.EUO2Inj("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

<a name="uo-euo2inj-3-null-エントリ---スクリプト-クラス"></a>
#### 3。 Null エントリ - スクリプト クラス

**引数と実行の流れ：**

- A コードはゼロです。結果は、オブジェクトが見つかったことを示しません。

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
        var value = UO.EUO2Inj("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-euo2inj-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-euo2inj-uoeuo2injeasyvalue--uoeuo2injany"></a>
#### `UO.EUO2Inj(easyValue)` — `UO.EUO2Inj(Any)`

**引数:** `easyValue` (Any)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.EUO2Inj`](JA-Runtime-Helpers-7#helper-799f5b754d15a611).
- [`InjectionScript.Runtime.InjectionValue.ToString`](JA-Runtime-Helpers-6#helper-62aab63838058ca3): `easyValue.ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToHex`](JA-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(unchecked((int)value))`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string EUO2Inj(InjectionValue easyValue)

        {

            uint value = 0;

            foreach (char c in easyValue.ToString().ToUpperInvariant())

            {

                if (c < 'A' || c > 'Z')

                    continue;

                value = unchecked(value * 26 + (uint)(c - 'A'));

            }

            return NumberConversions.ToHex(unchecked((int)value));

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-euo2type"></a>
## UO.EUO2Type

[Українська](UO-Topic-conversion-compatibility#uo-euo2type) · [Русский](RU-UO-Topic-conversion-compatibility#uo-euo2type) · [English](EN-UO-Topic-conversion-compatibility#uo-euo2type) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-euo2type) · [Français](FR-UO-Topic-conversion-compatibility#uo-euo2type) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-euo2type) · [Español](ES-UO-Topic-conversion-compatibility#uo-euo2type) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-euo2type) · [日本語](JA-UO-Topic-conversion-compatibility#uo-euo2type) · [한국어](KO-UO-Topic-conversion-compatibility#uo-euo2type)

<a name="uo-euo2type-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
dynamic UO.EUO2Type(object? euo);
```

EasyUO リテラル表記を基数 26 で A=0 でデコードします。

<a name="uo-euo2type-引数"></a>
### 引数

- `euo` — EasyUO 文字列/値。文字は大文字に変換されます。文字以外の文字はスキップされます。

<a name="uo-euo2type-戻り値"></a>
### 戻り値

int — 結果の 32 ビット数値。これは 16 進文字列ではありません。

<a name="uo-euo2type-動作"></a>
### 動作

- value=value*26+(文字-A)を順次計算します。 uint アキュムレータはチェックされずに実行されるため、オーバーフローは 32 ビットにラップアラウンドします。空の文字列と文字のない文字列は 0 になります。世界中のオブジェクトを検索しません。

<a name="uo-euo2type-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-euo2type-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
object? result = UO.EUO2Type("B");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-euo2type-1単一文字の値---直接スクリプト"></a>
#### 1。単一文字の値 - 直接スクリプト

**引数と実行の流れ：**

- B は数値 1 をエンコードします。

```csharp
var value = UO.EUO2Type("B");
UO.Print(Convert.ToString(value));
```

<a name="uo-euo2type-2文字以外の文字---スクリプト関数"></a>
#### 2。文字以外の文字 - スクリプト関数

**引数と実行の流れ：**

- 大文字と小文字は重要ではありません。ハイフンと感嘆符は省略されます。

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.EUO2Type("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

<a name="uo-euo2type-3-null-エントリ---スクリプト-クラス"></a>
#### 3。 Null エントリ - スクリプト クラス

**引数と実行の流れ：**

- A コードはゼロです。結果は、オブジェクトが見つかったことを示しません。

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
        var value = UO.EUO2Type("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-euo2type-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-euo2type-uoeuo2typeeuo--uoeuo2typeany"></a>
#### `UO.EUO2Type(euo)` — `UO.EUO2Type(Any)`

**引数:** `euo` (Any)

**結果:** `dynamic` / `Any`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](JA-Runtime-Helpers-C#helper-ce33b78a55472106).
- [`InjectionScript.Runtime.InjectionApiUO.DecodeEasyUoId`](JA-Runtime-Helpers-7#helper-7e2f3bcc3adc75c3): `DecodeEasyUoId(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "euo2id":

                case "euo2type": return new InjectionValue(DecodeEasyUoId(Text(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-hex2int"></a>
## UO.Hex2Int

[Українська](UO-Topic-conversion-compatibility#uo-hex2int) · [Русский](RU-UO-Topic-conversion-compatibility#uo-hex2int) · [English](EN-UO-Topic-conversion-compatibility#uo-hex2int) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-hex2int) · [Français](FR-UO-Topic-conversion-compatibility#uo-hex2int) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-hex2int) · [Español](ES-UO-Topic-conversion-compatibility#uo-hex2int) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-hex2int) · [日本語](JA-UO-Topic-conversion-compatibility#uo-hex2int) · [한국어](KO-UO-Topic-conversion-compatibility#uo-hex2int)

<a name="uo-hex2int-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.Hex2Int(object? value);
```

数値または数値テキストを int に変換します。

<a name="uo-hex2int-引数"></a>
### 引数

- `value` — int、double、double - テキストまたは 0x を含む 16 進テキスト。端と記号の周囲にスペースを入れることは許可されます。ここではエイリアス文字列「self」/「lasttarget」は許可されません。

<a name="uo-hex2int-戻り値"></a>
### 戻り値

32 ビットを含む int; 16 進数 0xFFFFFFFF は -1 を与えます。 double は範囲チェックによってゼロに切り捨てられます。 NumberConversions.ToInt の配列と null は、0 になります。

<a name="uo-hex2int-動作"></a>
### 動作

- 名前に反して、10 進数のテキストが受け入れられます。無効なテキストは FormatException を与え、サポートされていないタイプは InvalidCastException を与えます。オーバーフロー double - 変換エラー。
- 逆フォーマットは UO.Int2Hex です。変換はオブジェクトの存在を証明するものではありません。

<a name="uo-hex2int-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-hex2int-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.Hex2Int("0x40001234");
UO.Print("Hex2Int: " + Convert.ToString(result));
```

<a name="uo-hex2int-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 数値または数値テキストを int に変換します。

```csharp
UO.Print(UO.Hex2Int("0x40001234"));
```

<a name="uo-hex2int-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- 名前に反して、10 進数のテキストが受け入れられます。無効なテキストは FormatException を与え、サポートされていないタイプは InvalidCastException を与えます。オーバーフロー double - 変換エラー。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.Hex2Int("255"));
    UO.Print(UO.Hex2Int("0xFFFFFFFF"));
    return null;
}
```

<a name="uo-hex2int-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 逆フォーマットは UO.Int2Hex です。変換はオブジェクトの存在を証明するものではありません。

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
        var number = UO.Hex2Int("0x000000FF");
        UO.Print(UO.Int2Hex(number));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-hex2int-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-hex2int-uohex2intvalue--uohex2intany"></a>
#### `UO.Hex2Int(value)` — `UO.Hex2Int(Any)`

**引数:** `value` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Hex2Int`](JA-Runtime-Helpers-A#helper-a02791b3a003926a).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(value)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Hex2Int(InjectionValue value) => NumberConversions.ToInt(value);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-inj2euo"></a>
## UO.Inj2EUO

[Українська](UO-Topic-conversion-compatibility#uo-inj2euo) · [Русский](RU-UO-Topic-conversion-compatibility#uo-inj2euo) · [English](EN-UO-Topic-conversion-compatibility#uo-inj2euo) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-inj2euo) · [Français](FR-UO-Topic-conversion-compatibility#uo-inj2euo) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-inj2euo) · [Español](ES-UO-Topic-conversion-compatibility#uo-inj2euo) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-inj2euo) · [日本語](JA-UO-Topic-conversion-compatibility#uo-inj2euo) · [한국어](KO-UO-Topic-conversion-compatibility#uo-inj2euo)

<a name="uo-inj2euo-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
string UO.Inj2EUO(object? serialValue);
```

EasyUO の 32 ビット数値 serial を文字 A..Z でエンコードします。

<a name="uo-inj2euo-引数"></a>
### 引数

- `serialValue` — NumberConversions.ToInt までの数値、その後ビットが保持された符号なしの uint 。エイリアスの場合は、まず GetSerial/Hex2Int を取得します。

<a name="uo-inj2euo-戻り値"></a>
### 戻り値

string は通常の基本数字 26 (A=0..Z=25) です。ゼロは「A」を与えます。これは 16 進数またはオブジェクト名ではありません。

<a name="uo-inj2euo-動作"></a>
### 動作

- アルゴリズムは、文字 A + 値 % 26 を左側に挿入し、uint を 26 でゼロに除算します。これはプロジェクト独自の変換であり、Excel A1 の列番号ではありません。
- EUO2Inj は 16 進文字列への逆変換を行います。エンコードではオブジェクトが作成されず、クライアントからオブジェクトが要求されません。

<a name="uo-inj2euo-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-inj2euo-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.Inj2EUO(0);
UO.Print("Inj2EUO: " + Convert.ToString(result));
```

<a name="uo-inj2euo-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- EasyUO の 32 ビット数値 serial を文字 A..Z でエンコードします。

```csharp
UO.Print(UO.Inj2EUO(0));
```

<a name="uo-inj2euo-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- アルゴリズムは、文字 A + 値 % 26 を左側に挿入し、uint を 26 でゼロに除算します。これはプロジェクト独自の変換であり、Excel A1 の列番号ではありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.Inj2EUO(26));
    UO.Print(UO.Inj2EUO(25));
    return null;
}
```

<a name="uo-inj2euo-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- EUO2Inj は 16 進文字列への逆変換を行います。エンコードではオブジェクトが作成されず、クライアントからオブジェクトが要求されません。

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
        var value = UO.Hex2Int("0x40001234");
        var encoded = UO.Inj2EUO(value);
        UO.Print(encoded);
        UO.Print(UO.EUO2Inj(encoded));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-inj2euo-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-inj2euo-uoinj2euoserialvalue--uoinj2euoany"></a>
#### `UO.Inj2EUO(serialValue)` — `UO.Inj2EUO(Any)`

**引数:** `serialValue` (Any)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Inj2EUO`](JA-Runtime-Helpers-7#helper-747d9022e3296b9e).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(serialValue)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string Inj2EUO(InjectionValue serialValue)

        {

            uint value = unchecked((uint)NumberConversions.ToInt(serialValue));

            if (value == 0)

                return "A";

            var result = new StringBuilder();

            while (value > 0)

            {

                result.Insert(0, (char)('A' + value % 26));

                value /= 26;

            }

            return result.ToString();

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-int2hex"></a>
## UO.Int2Hex

[Українська](UO-Topic-conversion-compatibility#uo-int2hex) · [Русский](RU-UO-Topic-conversion-compatibility#uo-int2hex) · [English](EN-UO-Topic-conversion-compatibility#uo-int2hex) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-int2hex) · [Français](FR-UO-Topic-conversion-compatibility#uo-int2hex) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-int2hex) · [Español](ES-UO-Topic-conversion-compatibility#uo-int2hex) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-int2hex) · [日本語](JA-UO-Topic-conversion-compatibility#uo-int2hex) · [한국어](KO-UO-Topic-conversion-compatibility#uo-int2hex)

<a name="uo-int2hex-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
string UO.Int2Hex(object? value);
```

int を 16 進数の serial 文字列としてフォーマットします。

<a name="uo-int2hex-引数"></a>
### 引数

- `value` — int または数値/16 進テキスト。 double はオーバーフロー チェックによってゼロに切り捨てられます。オブジェクトのエイリアスが見つかりません。

<a name="uo-int2hex-戻り値"></a>
### 戻り値

string "0xXXXXXXXX": 8 つの 16 進数、すべての 32 ビット int。負の値は 2 の補数で表されます。

<a name="uo-int2hex-動作"></a>
### 動作

- NumberConversions.ToInt が変換を実行し、その後、ToHex が X8 フォーマットを使用します。たとえば、-1 は「0xFFFFFFFF」となります。無効な数値テキストを使用するとエラーが発生します。これはserial の存在をテストするものではありません。
- 数値を表すには変換だけで十分です。オブジェクトの存在はUO.Existsによって個別にチェックされます。

<a name="uo-int2hex-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-int2hex-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.Int2Hex(1073746484);
UO.Print("Int2Hex: " + Convert.ToString(result));
```

<a name="uo-int2hex-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- int を 16 進数の serial 文字列としてフォーマットします。

```csharp
UO.Print(UO.Int2Hex(1073746484));
```

<a name="uo-int2hex-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- NumberConversions.ToInt が変換を実行し、その後、ToHex が X8 フォーマットを使用します。たとえば、-1 は「0xFFFFFFFF」となります。無効な数値テキストを使用するとエラーが発生します。これはserial の存在をテストするものではありません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.Int2Hex(-1));
    return null;
}
```

<a name="uo-int2hex-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 数値を表すには変換だけで十分です。オブジェクトの存在はUO.Existsによって個別にチェックされます。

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
        var encoded = UO.Int2Hex(255);
        UO.Print(encoded);
        UO.Print(UO.Hex2Int(encoded));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-int2hex-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-int2hex-uoint2hexvalue--uoint2hexany"></a>
#### `UO.Int2Hex(value)` — `UO.Int2Hex(Any)`

**引数:** `value` (Any)

**結果:** `string` / `String`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.Int2Hex`](JA-Runtime-Helpers-1#helper-19f8a4eace7437b6).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](JA-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(NumberConversions.ToInt(value))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(value)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string Int2Hex(InjectionValue value) => NumberConversions.ToHex(NumberConversions.ToInt(value));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-scanint"></a>
## UO.ScanInt

[Українська](UO-Topic-conversion-compatibility#uo-scanint) · [Русский](RU-UO-Topic-conversion-compatibility#uo-scanint) · [English](EN-UO-Topic-conversion-compatibility#uo-scanint) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-scanint) · [Français](FR-UO-Topic-conversion-compatibility#uo-scanint) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-scanint) · [Español](ES-UO-Topic-conversion-compatibility#uo-scanint) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-scanint) · [日本語](JA-UO-Topic-conversion-compatibility#uo-scanint) · [한국어](KO-UO-Topic-conversion-compatibility#uo-scanint)

<a name="uo-scanint-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
int UO.ScanInt(object? textValue, object? startValue);
```

位置から始まる文字列内の最初の符号付き double/16 進数を検索します。

<a name="uo-scanint-引数"></a>
### 引数

- `textValue` — ToString 経由でテキストメッセージを送信します。正規表現 [-+]?(?:0[xX][0-9A-Fa-f]+|\d+) の最初に一致するものを検索します。
- `startValue` — int、ゼロ位置 UTF-16。 0..text.Length に制限されます。 1 のインデックスではありません。

<a name="uo-scanint-戻り値"></a>
### 戻り値

int は、認識される最初の 32 ビット番号です。一致するものがないか、番号が適合しません - 0;実数ゼロも 0 になります。

<a name="uo-scanint-動作"></a>
### 動作

- Regex.Match は Substring(start) に適用されます。最初の一致が TryStr2Int の変換に失敗した場合、次の番号は検索されません。 .5 などの小数部は数値トークンには含まれません。
- 負の開始は 0 になり、行末を超える開始は text.Length になり、結果は 0 になります。元の行は変わりません。

<a name="uo-scanint-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-scanint-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

1 回の呼び出し結果をジャーナルに表示します。数値は `bool` に変換されません。配列の場合は要素数を表示します。

```csharp
var result = UO.ScanInt("gold=123", 0);
UO.Print("ScanInt: " + Convert.ToString(result));
```

<a name="uo-scanint-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- 位置から始まる文字列内の最初の符号付き double/16 進数を検索します。

```csharp
UO.Print(UO.ScanInt("gold=123", 0));
```

<a name="uo-scanint-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Regex.Match は Substring(start) に適用されます。最初の一致が TryStr2Int の変換に失敗した場合、次の番号は検索されません。 .5 などの小数部は数値トークンには含まれません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ScanInt("-7 0xFF", 3));
    return null;
}
```

<a name="uo-scanint-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 負の開始は 0 になり、行末を超える開始は text.Length になり、結果は 0 になります。元の行は変わりません。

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
        var text = "count=0x20";
        var amount = UO.ScanInt(text, 6);
        UO.Print(amount);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-scanint-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-scanint-uoscaninttextvalue-startvalue--uoscanintanyany"></a>
#### `UO.ScanInt(textValue, startValue)` — `UO.ScanInt(Any,Any)`

**引数:** `textValue` (Any), `startValue` (Any)

**結果:** `int` / `Integer`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ScanInt`](JA-Runtime-Helpers-9#helper-93aa1a3abe2b81ca).
- [`InjectionScript.Runtime.InjectionValue.ToString`](JA-Runtime-Helpers-6#helper-62aab63838058ca3): `textValue.ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(startValue)`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](JA-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(match.Value, out int value)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int ScanInt(InjectionValue textValue, InjectionValue startValue)

        {

            string text = textValue.ToString() ?? string.Empty;

            int start = Math.Max(0, Math.Min(text.Length, NumberConversions.ToInt(startValue)));

            Match match = Regex.Match(text.Substring(start), @"[-+]?(?:0[xX][0-9A-Fa-f]+|\d+)", RegexOptions.CultureInvariant);

            return match.Success && NumberConversions.TryStr2Int(match.Value, out int value) ? value : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-shutdownwindows"></a>
## UO.ShutdownWindows

[Українська](UO-Topic-conversion-compatibility#uo-shutdownwindows) · [Русский](RU-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [English](EN-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [Deutsch](DE-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [Français](FR-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [Italiano](IT-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [Español](ES-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [日本語](JA-UO-Topic-conversion-compatibility#uo-shutdownwindows) · [한국어](KO-UO-Topic-conversion-compatibility#uo-shutdownwindows)

<a name="uo-shutdownwindows-c-のシグネチャ"></a>
### C# のシグネチャ

```csharp
void UO.ShutdownWindows(object? state);
```

スクリプトから Windows をシャットダウンしようとする試みを常に拒否します。

<a name="uo-shutdownwindows-引数"></a>
### 引数

- `state` - 従来の引数は署名に保存されていますが、使用されません。すべての通話がブロックされます。

<a name="uo-shutdownwindows-戻り値"></a>
### 戻り値

正常な結果はありません: NativeSubrutineException には、「shutdownwindows は意図的にブロックされています: スクリプトは Windows をシャットダウンできない可能性があります。」というメッセージが表示されます。

<a name="uo-shutdownwindows-動作"></a>
### 動作

- ExecuteLegacyManualAlias はすぐに例外をスローします。シャットダウン、再起動、または外部プロセスの起動は実行されません。
- 3 つの例はすべて、禁止された呼び出しを意図的に表示し、実行すると失敗します。これらは、正常にシャットダウンするための条件として使用することはできません。

<a name="uo-shutdownwindows-単独で実行できる-c-スクリプト"></a>
### 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

<a name="uo-shutdownwindows-簡単な例"></a>
#### 簡単な例

このコードを独立した `.csx` ファイルとして実行します。引数は呼び出しに直接記載されています。例の名前、serial、アドレスを自分の値に置き換えてください。

```csharp
try { UO.ShutdownWindows(0); }
catch (Exception error) { UO.Print(error.Message); }
```

<a name="uo-shutdownwindows-1直接呼び出し---直接スクリプト"></a>
#### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- スクリプトから Windows をシャットダウンしようとする試みを常に拒否します。

```csharp
UO.ShutdownWindows(0);
```

<a name="uo-shutdownwindows-2明示的なオプション---スクリプト関数"></a>
#### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- ExecuteLegacyManualAlias はすぐに例外をスローします。シャットダウン、再起動、または外部プロセスの起動は実行されません。

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ShutdownWindows(1);
    return null;
}
```

<a name="uo-shutdownwindows-3完全なヘルパー関数---スクリプト-クラス"></a>
#### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- 3 つの例はすべて、禁止された呼び出しを意図的に表示し、実行すると失敗します。これらは、正常にシャットダウンするための条件として使用することはできません。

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
        UO.Print("The next command is expected to fail");
        UO.ShutdownWindows(0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-shutdownwindows-コマンドの実装"></a>
### コマンドの実装

C# は大文字と小文字を区別します。正確な UO 名を使用してください。数値フラグは 0 と比較し、戻り値が bool の場合だけ bool を使います。

<a name="uo-shutdownwindows-uoshutdownwindowsstate--uoshutdownwindowsany"></a>
#### `UO.ShutdownWindows(state)` — `UO.ShutdownWindows(Any)`

**引数:** `state` (Any)

**結果:** `void` / `Unit`.

**呼び出し時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](JA-Runtime-Helpers-1#helper-1a75130fcbd459ed).

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "shutdownwindows":

                    throw new NativeSubrutineException("shutdownwindows is intentionally blocked: scripts may not shut down Windows.");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
