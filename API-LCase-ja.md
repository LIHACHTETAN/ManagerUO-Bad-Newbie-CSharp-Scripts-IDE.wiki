# LCase

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

文字を小文字に変換します。

## 正確な構文

```text
LCase(value:String) -> String
```

## パラメーター

- `value` — ソース文字列。元の変数は変更されません。

## 戻り値

String - 変換されたテキスト。空行は空のままです。大文字と小文字の変更には、invariant Unicode ルールが使用されます。 Trim/LTrim/RTrim Unicode whitespace を削除し、テキスト内のスペースを保持します。

## 動作

- ローカルで実行され、ゲームサーバーにはアクセスしません。元の文字列は変更されません。結果は保存するか、渡す必要があります。
- 線の位置と長さは単位でカウントされます UTF-16。外側のシンボル BMP、 例えば emoji、2つのユニットを必要とします。バイト数じゃないよ UTF-8.

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. Register

文字を小文字に変換します。ローカルで実行され、ゲームサーバーにはアクセスしません。元の文字列は変更されません。結果は保存するか、渡す必要があります。線の位置と長さは単位でカウントされます UTF-16。外側のシンボル BMP、 例えば emoji、2つのユニットを必要とします。バイト数じゃないよ UTF-8.

```csharp
            metadata.Add(new NativeSubrutineDefinition("Chr", (Func<int, string>)BasicChr));
            metadata.Add(new NativeSubrutineDefinition("LCase", (Func<string, string>)(value => (value ?? string.Empty).ToLowerInvariant())));
            metadata.Add(new NativeSubrutineDefinition("UCase", (Func<string, string>)(value => (value ?? string.Empty).ToUpperInvariant())));
            metadata.Add(new NativeSubrutineDefinition("Trim", (Func<string, string>)(value => (value ?? string.Empty).Trim())));
            metadata.Add(new NativeSubrutineDefinition("LTrim", (Func<string, string>)(value => (value ?? string.Empty).TrimStart())));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 機能 `Register`.

外部コマンドの結果: String - 変換されたテキスト。空行は空のままです。大文字と小文字の変更には、invariant Unicode ルールが使用されます。 Trim/LTrim/RTrim Unicode whitespace を削除し、テキスト内のスペースを保持します。


## 使用例

### テキストを変換する

```vb
# テキストを変換する
#
# 文字を小文字に変換します。
#
# String - 変換されたテキスト。空行は空のままです。大文字と小文字の変更には、invariant Unicode ルールが使用されます。 Trim/LTrim/RTrim
# Unicode whitespace を削除し、テキスト内のスペースを保持します。

SUB Main()
    # value には、示されているソース テキストが含まれています。
    # 期待される結果: 'abc'。 result は式の結果を保存します。 Print のみ表示されます。

    # value には、示されているソース テキストが含まれています。
    VAR result = LCase('AbC')
    UO.Print(CStr(result))
END SUB
```

**パラメーターと実行の説明:**

- value には、示されているソース テキストが含まれています。
- 期待される結果: 'abc'。 result は式の結果を保存します。 Print のみ表示されます。

### 空の値を処理する

```vb
# 空の値を処理する
#
# 文字を小文字に変換します。
#
# String - 変換されたテキスト。空行は空のままです。大文字と小文字の変更には、invariant Unicode ルールが使用されます。 Trim/LTrim/RTrim
# Unicode whitespace を削除し、テキスト内のスペースを保持します。

SUB Main()
    # 空の文字列も受け入れられます。
    # 期待される結果: 空の文字列。 result は式の結果を保存します。 Print のみ表示されます。

    # 空の文字列も受け入れられます。
    VAR result = LCase('')
    UO.Print(CStr(result))
END SUB
```

**パラメーターと実行の説明:**

- 空の文字列も受け入れられます。
- 期待される結果: 空の文字列。 result は式の結果を保存します。 Print のみ表示されます。

### 元の変数を変更せずにチェックする

```vb
# 元の変数を変更せずにチェックする
#
# 文字を小文字に変換します。
#
# String - 変換されたテキスト。空行は空のままです。大文字と小文字の変更には、invariant Unicode ルールが使用されます。 Trim/LTrim/RTrim
# Unicode whitespace を削除し、テキスト内のスペースを保持します。

SUB Main()
    # 関数の結果は、残りのスペースも含めて、予期される文字列と比較されます。
    # 期待される結果: 1。 result は式の結果を保存します。 Print のみ表示されます。

    # 関数の結果は、残りのスペースも含めて、予期される文字列と比較されます。
    VAR result = LCase('AbC') = 'abc'
    UO.Print(CStr(result))
END SUB
```

**パラメーターと実行の説明:**

- 関数の結果は、残りのスペースも含めて、予期される文字列と比較されます。
- 期待される結果: 1。 result は式の結果を保存します。 Print のみ表示されます。

---

[ru](API-LCase) · [en](API-LCase-en) · [uk](API-LCase-uk) · [de](API-LCase-de) · [fr](API-LCase-fr) · [it](API-LCase-it) · [es](API-LCase-es) · [zh-tw](API-LCase-zh-tw) · [ja](API-LCase-ja) · [ko](API-LCase-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
