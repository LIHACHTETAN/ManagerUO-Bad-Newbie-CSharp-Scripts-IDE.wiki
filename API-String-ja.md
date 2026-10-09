# String

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

1 つの文字を指定された回数繰り返します。

## 正確な構文

```text
String(count:Integer, characterCode:Integer) -> String
String(count:Integer, value:String) -> String
```

## パラメーター

- `count` — 繰り返しの数。 <=0 は空の文字列を返します。数値が非常に大きい場合は、大量のメモリが必要になります。
- `value` — 文字列形式は最初の単位のみを取ります UTF-16 から value、空行選択 NUL。数値形式の制限 characterCode 範囲 0..65535;これがそれです UTF-16 char、 とは異なり Chr いっぱいで Unicode-コード。
- `characterCode` — 文字列形式は最初の単位のみを取ります UTF-16 から value、空行選択 NUL。数値形式の制限 characterCode 範囲 0..65535;これがそれです UTF-16 char、 とは異なり Chr いっぱいで Unicode-コード。

## 戻り値

1 つの char を String ～ count 回繰り返します。 "abc" という行は、テキスト全体ではなく、"a" のみを繰り返します。 BMP 以外の完全な Unicode 文字の場合、このコマンドは Chr の代わりにはなりません。

## 動作

- ローカルで実行され、ゲームサーバーにはアクセスしません。元の文字列は変更されません。結果は保存するか、渡す必要があります。
- 線の位置と長さは単位でカウントされます UTF-16。外側のシンボル BMP、 例えば emoji、2つのユニットを必要とします。バイト数じゃないよ UTF-8.

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. BasicString

1 つの文字を指定された回数繰り返します。ローカルで実行され、ゲームサーバーにはアクセスしません。元の文字列は変更されません。結果は保存するか、渡す必要があります。線の位置と長さは単位でカウントされます UTF-16。外側のシンボル BMP、 例えば emoji、2つのユニットを必要とします。バイト数じゃないよ UTF-8.

```csharp
private static string BasicString(int count, string value)
            => new string(string.IsNullOrEmpty(value) ? '\0' : value[0], Math.Max(0, count));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 機能 `BasicString`.

#### 2. BasicString

`BasicString` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
private static string BasicString(int count, int characterCode)
            => new string((char)Math.Max(char.MinValue, Math.Min(char.MaxValue, characterCode)), Math.Max(0, count));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 機能 `BasicString`.

外部コマンドの結果: char を String ～ count 回繰り返します。 "abc" という行は、テキスト全体ではなく、"a" のみを繰り返します。 BMP 以外の完全な Unicode 文字の場合、このコマンドは Chr の代わりにはなりません。


## 使用例

### 分割線

```vb
# 分割線
#
# 1 つの文字を指定された回数繰り返します。
#
# 1 つの char を String ～ count 回繰り返します。 "abc" という行は、テキスト全体ではなく、"a" のみを繰り返します。 BMP 以外の完全な Unicode
# 文字の場合、このコマンドは Chr の代わりにはなりません。

SUB Main()
    # count=5, value="-".
    # 期待される結果: 文字列 -----。 result は式の結果を保存します。 Print のみ表示されます。

    # count=5, value="-".
    VAR result = String(5, '-')
    UO.Print(CStr(result))
END SUB
```

**パラメーターと実行の説明:**

- count=5, value="-".
- 期待される結果: 文字列 -----。 result は式の結果を保存します。 Print のみ表示されます。

### 数字の文字コード

```vb
# 数字の文字コード
#
# 1 つの文字を指定された回数繰り返します。
#
# 1 つの char を String ～ count 回繰り返します。 "abc" という行は、テキスト全体ではなく、"a" のみを繰り返します。 BMP 以外の完全な Unicode
# 文字の場合、このコマンドは Chr の代わりにはなりません。

SUB Main()
    # characterCode=65 は、A、count=3 を意味します。
    # 予期される結果: 文字列 AAA。 result は式の結果を保存します。 Print のみ表示されます。

    # characterCode=65 は、A、count=3 を意味します。
    VAR result = String(3, 65)
    UO.Print(CStr(result))
END SUB
```

**パラメーターと実行の説明:**

- characterCode=65 は、A、count=3 を意味します。
- 予期される結果: 文字列 AAA。 result は式の結果を保存します。 Print のみ表示されます。

### 複数の文字列

```vb
# 複数の文字列
#
# 1 つの文字を指定された回数繰り返します。
#
# 1 つの char を String ～ count 回繰り返します。 "abc" という行は、テキスト全体ではなく、"a" のみを繰り返します。 BMP 以外の完全な Unicode
# 文字の場合、このコマンドは Chr の代わりにはなりません。

SUB Main()
    # 最初のユニットのみが取得されます UTF-16 から value.
    # 予期される結果: 文字列 aaa。 result は式の結果を保存します。 Print のみ表示されます。

    # 最初のユニットのみが取得されます UTF-16 から value.
    VAR result = String(3, 'abc')
    UO.Print(CStr(result))
END SUB
```

**パラメーターと実行の説明:**

- 最初のユニットのみが取得されます UTF-16 から value.
- 予期される結果: 文字列 aaa。 result は式の結果を保存します。 Print のみ表示されます。

---

[ru](API-String) · [en](API-String-en) · [uk](API-String-uk) · [de](API-String-de) · [fr](API-String-fr) · [it](API-String-it) · [es](API-String-es) · [zh-tw](API-String-zh-tw) · [ja](API-String-ja) · [ko](API-String-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
