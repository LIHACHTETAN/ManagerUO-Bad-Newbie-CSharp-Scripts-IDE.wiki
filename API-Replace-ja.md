# Replace

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

部分文字列の正確な出現箇所をすべて置き換えます。

## 正確な構文

```text
Replace(value:String, search:String, replacement:String) -> String
```

## パラメーター

- `value` — ソーステキスト。
- `search` — 検索された空でないテキスト。場合が考慮されます。空の search は、元の文字列を保持します。
- `replacement` — 置換テキスト。空の文字列は一致を削除します。

## 戻り値

String - 置換後の全文。一致するものがない場合は、元の文字列。置換の数ではなく、テキストが返されます。 replacement 内の新しい一致は再び置き換えられません。

## 動作

- ローカルで実行され、ゲームサーバーにはアクセスしません。元の文字列は変更されません。結果は保存するか、渡す必要があります。
- 線の位置と長さは単位でカウントされます UTF-16。外側のシンボル BMP、 例えば emoji、2つのユニットを必要とします。バイト数じゃないよ UTF-8.

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. BasicReplace

部分文字列の正確な出現箇所をすべて置き換えます。ローカルで実行され、ゲームサーバーにはアクセスしません。元の文字列は変更されません。結果は保存するか、渡す必要があります。線の位置と長さは単位でカウントされます UTF-16。外側のシンボル BMP、 例えば emoji、2つのユニットを必要とします。バイト数じゃないよ UTF-8.

```csharp
private static string BasicReplace(string value, string search, string replacement)
            => string.IsNullOrEmpty(search) ? value ?? string.Empty
                : (value ?? string.Empty).Replace(search, replacement ?? string.Empty);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 機能 `BasicReplace`.

外部コマンドの結果: String - 置換後の全文。一致するものがない場合は、元の文字列。置換の数ではなく、テキストが返されます。 replacement 内の新しい一致は再び置き換えられません。


## 使用例

### セパレータを交換する

```vb
# セパレータを交換する
#
# 部分文字列の正確な出現箇所をすべて置き換えます。
#
# String - 置換後の全文。一致するものがない場合は、元の文字列。置換の数ではなく、テキストが返されます。 replacement 内の新しい一致は再び置き換えられません。

SUB Main()
    # value - リスト; search=","; replacement=";"。
    # 予期される結果: 文字列 a;b;c。 result は式の結果を保存します。 Print のみ表示されます。

    # value - リスト; search=","; replacement=";"。
    VAR result = Replace('a,b,c', ',', ';')
    UO.Print(CStr(result))
END SUB
```

**パラメーターと実行の説明:**

- value - リスト; search=","; replacement=";"。
- 予期される結果: 文字列 a;b;c。 result は式の結果を保存します。 Print のみ表示されます。

### スペースを削除する

```vb
# スペースを削除する
#
# 部分文字列の正確な出現箇所をすべて置き換えます。
#
# String - 置換後の全文。一致するものがない場合は、元の文字列。置換の数ではなく、テキストが返されます。 replacement 内の新しい一致は再び置き換えられません。

SUB Main()
    # 通常のスペースはすべて空の文字列に置き換えられます。
    # 予期される結果: 文字列 abc。 result は式の結果を保存します。 Print のみ表示されます。

    # 通常のスペースはすべて空の文字列に置き換えられます。
    VAR result = Replace('a b c', ' ', '')
    UO.Print(CStr(result))
END SUB
```

**パラメーターと実行の説明:**

- 通常のスペースはすべて空の文字列に置き換えられます。
- 予期される結果: 文字列 abc。 result は式の結果を保存します。 Print のみ表示されます。

### 空白検索は安全です

```vb
# 空白検索は安全です
#
# 部分文字列の正確な出現箇所をすべて置き換えます。
#
# String - 置換後の全文。一致するものがない場合は、元の文字列。置換の数ではなく、テキストが返されます。 replacement 内の新しい一致は再び置き換えられません。

SUB Main()
    # 空の search は文字間に x を挿入しません。
    # 予期される結果: 文字列 abc。 result は式の結果を保存します。 Print のみ表示されます。

    # 空の search は文字間に x を挿入しません。
    VAR result = Replace('abc', '', 'x')
    UO.Print(CStr(result))
END SUB
```

**パラメーターと実行の説明:**

- 空の search は文字間に x を挿入しません。
- 予期される結果: 文字列 abc。 result は式の結果を保存します。 Print のみ表示されます。

---

[ru](API-Replace) · [en](API-Replace-en) · [uk](API-Replace-uk) · [de](API-Replace-de) · [fr](API-Replace-fr) · [it](API-Replace-it) · [es](API-Replace-es) · [zh-tw](API-Replace-zh-tw) · [ja](API-Replace-ja) · [ko](API-Replace-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
