# Hex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

整数を 16 進数のテキストにフォーマットします。

## 正確な構文

```text
Hex(value:Integer) -> String
```

## パラメーター

- `value` — 符号付き整数 Int32。負の値は、2 の補数の 32 ビットで表されます。

## 戻り値

String - 0x プレフィックスなし、固定最小幅なしの数値 0..9/A..F。 Hex(0) は、"0"、Hex(-1) - "FFFFFFFF" を与えます。これはテキストであり、graphic や serial 自体ではありません。

## 動作

- ローカルで実行され、ゲームサーバーにはアクセスしません。元の文字列は変更されません。結果は保存するか、渡す必要があります。
- 線の位置と長さは単位でカウントされます UTF-16。外側のシンボル BMP、 例えば emoji、2つのユニットを必要とします。バイト数じゃないよ UTF-8.

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. Register

整数を 16 進数のテキストにフォーマットします。ローカルで実行され、ゲームサーバーにはアクセスしません。元の文字列は変更されません。結果は保存するか、渡す必要があります。線の位置と長さは単位でカウントされます UTF-16。外側のシンボル BMP、 例えば emoji、2つのユニットを必要とします。バイト数じゃないよ UTF-8.

```csharp
            metadata.Add(new NativeSubrutineDefinition("IsNumeric", (Func<InjectionValue, int>)BasicIsNumeric));
            metadata.Add(new NativeSubrutineDefinition("Hex", (Func<int, string>)(value => value.ToString("X", CultureInfo.InvariantCulture))));
            metadata.Add(new NativeSubrutineDefinition("Sin", 1,
                values => new InjectionValue(Math.Sin(BasicDouble(values[0]))), new[] { "radians" },
                new[] { "CALCULATION -> Math.Sin(radians)",
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 機能 `Register`.

外部コマンドの結果: String - 0x プレフィックスなし、固定最小幅なしの数値 0..9/A..F。 Hex(0) は、"0"、Hex(-1) - "FFFFFFFF" を与えます。これはテキストであり、graphic や serial 自体ではありません。


## 使用例

### グラフィック type として hex

```vb
# グラフィック type として hex
#
# 整数を 16 進数のテキストにフォーマットします。
#
# String - 0x プレフィックスなし、固定最小幅なしの数値 0..9/A..F。 Hex(0) は、"0"、Hex(-1) - "FFFFFFFF"
# を与えます。これはテキストであり、graphic や serial 自体ではありません。

SUB Main()
    # 3821 は、0x0EED の 10 進数値です。
    # 予期される結果: 文字列 EED。 result は式の結果を保存します。 Print のみ表示されます。

    # 3821 は、0x0EED の 10 進数値です。
    VAR result = Hex(3821)
    UO.Print(CStr(result))
END SUB
```

**パラメーターと実行の説明:**

- 3821 は、0x0EED の 10 進数値です。
- 予期される結果: 文字列 EED。 result は式の結果を保存します。 Print のみ表示されます。

### 出力 serial のプレフィックスを追加します

```vb
# 出力 serial のプレフィックスを追加します
#
# 整数を 16 進数のテキストにフォーマットします。
#
# String - 0x プレフィックスなし、固定最小幅なしの数値 0..9/A..F。 Hex(0) は、"0"、Hex(-1) - "FFFFFFFF"
# を与えます。これはテキストであり、graphic や serial 自体ではありません。

SUB Main()
    # プレフィックスは明示的に追加されます。数値はすべての 32 ビットを保存します。
    # 予期される結果: 文字列 0x40001234。 result は式の結果を保存します。 Print のみ表示されます。

    # プレフィックスは明示的に追加されます。数値はすべての 32 ビットを保存します。
    VAR result = '0x' + Hex(0x40001234)
    UO.Print(CStr(result))
END SUB
```

**パラメーターと実行の説明:**

- プレフィックスは明示的に追加されます。数値はすべての 32 ビットを保存します。
- 予期される結果: 文字列 0x40001234。 result は式の結果を保存します。 Print のみ表示されます。

### 符号付き負の値

```vb
# 符号付き負の値
#
# 整数を 16 進数のテキストにフォーマットします。
#
# String - 0x プレフィックスなし、固定最小幅なしの数値 0..9/A..F。 Hex(0) は、"0"、Hex(-1) - "FFFFFFFF"
# を与えます。これはテキストであり、graphic や serial 自体ではありません。

SUB Main()
    # -1 は、バイコンプリメンタリ Int32 の 8 桁の hex として表されます。
    # 予期される結果: 文字列 FFFFFFFF。 result は式の結果を保存します。 Print のみ表示されます。

    # -1 は、バイコンプリメンタリ Int32 の 8 桁の hex として表されます。
    VAR result = Hex(-1)
    UO.Print(CStr(result))
END SUB
```

**パラメーターと実行の説明:**

- -1 は、バイコンプリメンタリ Int32 の 8 桁の hex として表されます。
- 予期される結果: 文字列 FFFFFFFF。 result は式の結果を保存します。 Print のみ表示されます。

---

[ru](API-Hex) · [en](API-Hex-en) · [uk](API-Hex-uk) · [de](API-Hex-de) · [fr](API-Hex-fr) · [it](API-Hex-it) · [es](API-Hex-es) · [zh-tw](API-Hex-zh-tw) · [ja](API-Hex-ja) · [ko](API-Hex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
