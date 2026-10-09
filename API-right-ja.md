# right

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

文字列の末尾からの部分を返します。

## 正確な構文

```text
right(str:String, length:Integer) -> String
```

## パラメーター

- `str` — ソーステキスト。
- `length` — ユニット数 UTF-16。負の値は次のように置き換えられます。 0;大きすぎると文字列の長さによって制限されます。

## 戻り値

String - 選択された部分。で length<=0 空の文字列を返します。で length>=Len(str) 元のテキスト全体が返されます。

## 動作

- ローカルで実行され、ゲームサーバーにはアクセスしません。元の文字列は変更されません。結果は保存するか、渡す必要があります。
- 線の位置と長さは単位でカウントされます UTF-16。外側のシンボル BMP、 例えば emoji、2つのユニットを必要とします。バイト数じゃないよ UTF-8.

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. Right

文字列の末尾からの部分を返します。ローカルで実行され、ゲームサーバーにはアクセスしません。元の文字列は変更されません。結果は保存するか、渡す必要があります。線の位置と長さは単位でカウントされます UTF-16。外側のシンボル BMP、 例えば emoji、2つのユニットを必要とします。バイト数じゃないよ UTF-8.

```csharp
public static string Right(string str, int length)
        {
            if (str == null) str = string.Empty;
            length = Math.Max(0, length);
            length = str.Length < length ? str.Length : length;

            return str.Substring(str.Length - length, length);
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InternalSubrutines.cs`; 機能 `Right`.

外部コマンドの概要: String - 選択された部分。で length<=0 空の文字列を返します。で length>=Len(str) 元のテキスト全体が返されます。


## 使用例

### 3 文字を選択してください

```vb
# 3 文字を選択してください
#
# 文字列の末尾からの部分を返します。
#
# String - 選択された部分。で length<=0 空の文字列を返します。で length>=Len(str) 元のテキスト全体が返されます。

SUB Main()
    # str="abcdef"、length=3;読書は終わりから始まります。
    # 予期される結果: 文字列 def。 result は式の結果を保存します。 Print のみ表示されます。

    # str="abcdef"、length=3;読書は終わりから始まります。
    VAR result = right('abcdef', 3)
    UO.Print(CStr(result))
END SUB
```

**パラメーターと実行の説明:**

- str="abcdef"、length=3;読書は終わりから始まります。
- 予期される結果: 文字列 def。 result は式の結果を保存します。 Print のみ表示されます。

### テキストよりも長い長さ

```vb
# テキストよりも長い長さ
#
# 文字列の末尾からの部分を返します。
#
# String - 選択された部分。で length<=0 空の文字列を返します。で length>=Len(str) 元のテキスト全体が返されます。

SUB Main()
    # length=100 は、使用可能なシンボルが 3 つに制限されています。
    # 予期される結果: 文字列 abc。 result は式の結果を保存します。 Print のみ表示されます。

    # length=100 は、使用可能なシンボルが 3 つに制限されています。
    VAR result = right('abc', 100)
    UO.Print(CStr(result))
END SUB
```

**パラメーターと実行の説明:**

- length=100 は、使用可能なシンボルが 3 つに制限されています。
- 予期される結果: 文字列 abc。 result は式の結果を保存します。 Print のみ表示されます。

### 数量ゼロ

```vb
# 数量ゼロ
#
# 文字列の末尾からの部分を返します。
#
# String - 選択された部分。で length<=0 空の文字列を返します。で length>=Len(str) 元のテキスト全体が返されます。

SUB Main()
    # ゼロは文字列全体ではなく空の部分を意味します。
    # 期待される結果: 空の文字列。 result は式の結果を保存します。 Print のみ表示されます。

    # ゼロは文字列全体ではなく空の部分を意味します。
    VAR result = right('abc', 0)
    UO.Print(CStr(result))
END SUB
```

**パラメーターと実行の説明:**

- ゼロは文字列全体ではなく空の部分を意味します。
- 期待される結果: 空の文字列。 result は式の結果を保存します。 Print のみ表示されます。

---

[ru](API-right) · [en](API-right-en) · [uk](API-right-uk) · [de](API-right-de) · [fr](API-right-fr) · [it](API-right-it) · [es](API-right-es) · [zh-tw](API-right-zh-tw) · [ja](API-right-ja) · [ko](API-right-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
