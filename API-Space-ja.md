# Space

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

通常のスペースから文字列を作成します。

## 正確な構文

```text
Space(count:Integer) -> String
```

## パラメーター

- `count` — スペースの数 U+0020. <=0 空の文字列を返します。値を大きくすると、適切な量のメモリが必要になります。

## 戻り値

String から count スペース、または空行の場合 count<=0。これは実行の一時停止ではありません。

## 動作

- ローカルで実行され、ゲームサーバーにはアクセスしません。元の文字列は変更されません。結果は保存するか、渡す必要があります。
- 線の位置と長さは単位でカウントされます UTF-16。外側のシンボル BMP、 例えば emoji、2つのユニットを必要とします。バイト数じゃないよ UTF-8.

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. Register

通常のスペースから文字列を作成します。ローカルで実行され、ゲームサーバーにはアクセスしません。元の文字列は変更されません。結果は保存するか、渡す必要があります。線の位置と長さは単位でカウントされます UTF-16。外側のシンボル BMP、 例えば emoji、2つのユニットを必要とします。バイト数じゃないよ UTF-8.

```csharp
            metadata.Add(new NativeSubrutineDefinition("Replace", (Func<string, string, string, string>)BasicReplace));
            metadata.Add(new NativeSubrutineDefinition("Space", (Func<int, string>)(count => new string(' ', Math.Max(0, count)))));
            metadata.Add(new NativeSubrutineDefinition("String", (Func<int, string, string>)BasicString));
            metadata.Add(new NativeSubrutineDefinition("String", (Func<int, int, string>)BasicString));
            metadata.Add(new NativeSubrutineDefinition("Abs", (Func<InjectionValue, InjectionValue>)BasicAbs));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 機能 `Register`.

外部コマンドの概要: String から count スペース、または空行の場合 count<=0。これは実行の一時停止ではありません。


## 使用例

### 分割署名

```vb
# 分割署名
#
# 通常のスペースから文字列を作成します。
#
# String から count スペース、または空行の場合 count<=0。これは実行の一時停止ではありません。

SUB Main()
    # count=3 は、A と B の間に 3 つのスペースを挿入します。
    # 予期される結果: 文字列 A B。 result は式の結果を保存します。 Print のみ表示されます。

    # count=3 は、A と B の間に 3 つのスペースを挿入します。
    VAR result = 'A' + Space(3) + 'B'
    UO.Print(CStr(result))
END SUB
```

**パラメーターと実行の説明:**

- count=3 は、A と B の間に 3 つのスペースを挿入します。
- 予期される結果: 文字列 A B。 result は式の結果を保存します。 Print のみ表示されます。

### 長さを確認してください

```vb
# 長さを確認してください
#
# 通常のスペースから文字列を作成します。
#
# String から count スペース、または空行の場合 count<=0。これは実行の一時停止ではありません。

SUB Main()
    # 5 つのスペースが 5 つのユニットを占有します UTF-16.
    # 期待される結果: 5。 result は式の結果を保存します。 Print のみ表示されます。

    # 5 つのスペースが 5 つのユニットを占有します UTF-16.
    VAR result = Len(Space(5))
    UO.Print(CStr(result))
END SUB
```

**パラメーターと実行の説明:**

- 5 つのスペースが 5 つのユニットを占有します UTF-16.
- 期待される結果: 5。 result は式の結果を保存します。 Print のみ表示されます。

### 数量ゼロ

```vb
# 数量ゼロ
#
# 通常のスペースから文字列を作成します。
#
# String から count スペース、または空行の場合 count<=0。これは実行の一時停止ではありません。

SUB Main()
    # ゼロを指定すると空の文字列が作成されます。
    # 期待される結果: 0。 result は式の結果を保存します。 Print のみ表示されます。

    # ゼロを指定すると空の文字列が作成されます。
    VAR result = Len(Space(0))
    UO.Print(CStr(result))
END SUB
```

**パラメーターと実行の説明:**

- ゼロを指定すると空の文字列が作成されます。
- 期待される結果: 0。 result は式の結果を保存します。 Print のみ表示されます。

---

[ru](API-Space) · [en](API-Space-en) · [uk](API-Space-uk) · [de](API-Space-de) · [fr](API-Space-fr) · [it](API-Space-it) · [es](API-Space-es) · [zh-tw](API-Space-zh-tw) · [ja](API-Space-ja) · [ko](API-Space-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
