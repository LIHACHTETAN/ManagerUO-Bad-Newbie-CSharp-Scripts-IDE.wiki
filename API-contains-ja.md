# contains

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

引数のタイプに応じて、マスク、部分文字列、または配列要素のすべてのビットの存在を確認します。

## 正確な構文

```text
contains(collection:Any, flag:Any) -> Integer
```

## パラメーター

- `collection` — ビットマスクの場合は Integer、部分文字列の場合は String、要素の場合は Array。
- `flag` — それぞれ、Integer-マスク、String-サブストリング、または目的の配列値。

## 戻り値

Integer Boolean: 1 - 条件は満たされていますが、0 - 条件は満たされていません。 Integer ペアの場合、(collection AND mask)=mask がチェックされるため、ヌル マスクは常に 1 になります。文字列の場合、空の部分文字列が一致します。ネストされた Array と参照 Object は、参照の同一性によって比較されます。例外 - Structure: 等しいフィールドを持つ同じ宣言された型の値は等しい。フィールド Array/Object は比較ルールを保持します。検索はネストされた配列を横断しません。

## 動作

- 外部要素を比較しても、コレクションは変更されません。 Integer 1 は Decimal 1.0 と等しいですが、文字列 "1" はそれらと等しくありません。
- 2 つの異なる配列の内容を比較するには、それらの要素を明示的に反復処理します。同じ形式の Array は等しいことを意味しません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. Contains

引数のタイプに応じて、マスク、部分文字列、または配列要素のすべてのビットの存在を確認します。外部要素を比較しても、コレクションは変更されません。 Integer 1 は Decimal 1.0 と等しいですが、文字列 "1" はそれらと等しくありません。 2 つの異なる配列の内容を比較するには、それらの要素を明示的に反復処理します。同じ外観 Array は平等を意味しません。

```csharp
public int Contains(InjectionValue collection, InjectionValue flag)
        {
            if (collection.Kind == InjectionValueKind.Integer && flag.Kind == InjectionValueKind.Integer)
                return (collection.Integer & flag.Integer) == flag.Integer ? 1 : 0;
            if (collection.Kind == InjectionValueKind.String && flag.Kind == InjectionValueKind.String)
                return collection.String.IndexOf(flag.String, StringComparison.Ordinal) >= 0 ? 1 : 0;
            if (collection.Kind == InjectionValueKind.Array)
                return collection.Array.Any(value => value == flag) ? 1 : 0;
            return 0;
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 機能 `Contains`.

外部コマンドの結果: Integer Boolean: 1 - 条件は満たされますが、0 - 条件は満たされません。 Integer ペアの場合、(collection AND mask)=mask がチェックされるため、ヌル マスクは常に 1 になります。文字列の場合、空の部分文字列が一致します。ネストされた Array と参照 Object は、参照の同一性によって比較されます。例外 - Structure: 等しいフィールドを持つ同じ宣言された型の値は等しい。フィールド Array/Object は比較ルールを保持します。検索はネストされた配列を横断しません。


## 使用例

### チェックリスト項目

```vb
# チェックリスト項目
#
# 引数のタイプに応じて、マスク、部分文字列、または配列要素のすべてのビットの存在を確認します。
#
# Integer Boolean: 1 - 条件は満たされていますが、0 - 条件は満たされていません。 Integer ペアの場合、(collection AND mask)=mask
# がチェックされるため、ヌル マスクは常に 1 になります。文字列の場合、空の部分文字列が一致します。ネストされた Array と参照 Object
# は、参照の同一性によって比較されます。例外 - Structure: 等しいフィールドを持つ同じ宣言された型の値は等しい。フィールド Array/Object
# は比較ルールを保持します。検索はネストされた配列を横断しません。

SUB Main()
    # DIM values(1) は 2 つの要素を作成します。コマンドの最初の引数は Array で、2 番目の引数は数値 20 です。
    # 外部レベルで一致すると 1 が得られます。要素インデックスは返されません。

    # DIM values(1) は 2 つの要素を作成します。コマンドの最初の引数は Array で、2 番目の引数は数値 20 です。
    DIM values(1)
    values[0] = 10
    values[1] = 20
    IF contains(values, 20) THEN
        UO.Print('20 is in the array')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- DIM values(1) は 2 つの要素を作成します。コマンドの最初の引数は Array で、2 番目の引数は数値 20 です。
- 外部レベルで一致すると 1 が得られます。要素インデックスは返されません。

### 数値テキストを数字と混同しないでください

```vb
# 数値テキストを数字と混同しないでください
#
# 引数のタイプに応じて、マスク、部分文字列、または配列要素のすべてのビットの存在を確認します。
#
# Integer Boolean: 1 - 条件は満たされていますが、0 - 条件は満たされていません。 Integer ペアの場合、(collection AND mask)=mask
# がチェックされるため、ヌル マスクは常に 1 になります。文字列の場合、空の部分文字列が一致します。ネストされた Array と参照 Object
# は、参照の同一性によって比較されます。例外 - Structure: 等しいフィールドを持つ同じ宣言された型の値は等しい。フィールド Array/Object
# は比較ルールを保持します。検索はネストされた配列を横断しません。

SUB Main()
    # DIM values(0) は 1 つの要素を作成します。検索文字列 "10" は、Integer 10 とは外観が異なります。
    # 結果 0;このコマンドは、文字列に対して暗黙的な val を実行しません。

    # DIM values(0) は 1 つの要素を作成します。検索文字列 "10" は、Integer 10 とは外観が異なります。
    DIM values(0)
    values[0] = 10
    UO.Print(STR(contains(values, '10')))
END SUB
```

**パラメーターと実行の説明:**

- DIM values(0) は 1 つの要素を作成します。検索文字列 "10" は、Integer 10 とは外観が異なります。
- 結果 0;このコマンドは、文字列に対して暗黙的な val を実行しません。

### ネストされた配列への参照を確認する

```vb
# ネストされた配列への参照を確認する
#
# 引数のタイプに応じて、マスク、部分文字列、または配列要素のすべてのビットの存在を確認します。
#
# Integer Boolean: 1 - 条件は満たされていますが、0 - 条件は満たされていません。 Integer ペアの場合、(collection AND mask)=mask
# がチェックされるため、ヌル マスクは常に 1 になります。文字列の場合、空の部分文字列が一致します。ネストされた Array と参照 Object
# は、参照の同一性によって比較されます。例外 - Structure: 等しいフィールドを持つ同じ宣言された型の値は等しい。フィールド Array/Object
# は比較ルールを保持します。検索はネストされた配列を横断しません。

SUB Main()
    # outer[0] には同じ配列 child が含まれています。両方の DIM は単一のインデックス 0 を定義します。
    # 結果は1。同じ番号を持つ別の別の配列を作成すると、0 が生成されます。

    # outer[0] には同じ配列 child が含まれています。両方の DIM は単一のインデックス 0 を定義します。
    DIM child(0)
    DIM outer(0)
    outer[0] = child
    UO.Print(STR(contains(outer, child)))
END SUB
```

**パラメーターと実行の説明:**

- outer[0] には同じ配列 child が含まれています。両方の DIM は単一のインデックス 0 を定義します。
- 結果は1。同じ番号を持つ別の別の配列を作成すると、0 が生成されます。

### チェックビットセット

```vb
# チェックビットセット
#
# 引数のタイプに応じて、マスク、部分文字列、または配列要素のすべてのビットの存在を確認します。
#
# Integer Boolean: 1 - 条件は満たされていますが、0 - 条件は満たされていません。 Integer ペアの場合、(collection AND mask)=mask
# がチェックされるため、ヌル マスクは常に 1 になります。文字列の場合、空の部分文字列が一致します。ネストされた Array と参照 Object
# は、参照の同一性によって比較されます。例外 - Structure: 等しいフィールドを持つ同じ宣言された型の値は等しい。フィールド Array/Object
# は比較ルールを保持します。検索はネストされた配列を横断しません。

SUB Main()
    # 7 にはビット 1、2、4 があります。 3 マスクには、1 ビットと 2 ビットが同時に必要です。
    # 結果は1。これは、2 つの真の数値の論理 AND ではありません。

    # 7 にはビット 1、2、4 があります。 3 マスクには、1 ビットと 2 ビットが同時に必要です。
    UO.Print(STR(contains(7, 3)))
END SUB
```

**パラメーターと実行の説明:**

- 7 にはビット 1、2、4 があります。 3 マスクには、1 ビットと 2 ビットが同時に必要です。
- 結果は1。これは、2 つの真の数値の論理 AND ではありません。

### 文字列の一部を検索する

```vb
# 文字列の一部を検索する
#
# 引数のタイプに応じて、マスク、部分文字列、または配列要素のすべてのビットの存在を確認します。
#
# Integer Boolean: 1 - 条件は満たされていますが、0 - 条件は満たされていません。 Integer ペアの場合、(collection AND mask)=mask
# がチェックされるため、ヌル マスクは常に 1 になります。文字列の場合、空の部分文字列が一致します。ネストされた Array と参照 Object
# は、参照の同一性によって比較されます。例外 - Structure: 等しいフィールドを持つ同じ宣言された型の値は等しい。フィールド Array/Object
# は比較ルールを保持します。検索はネストされた配列を横断しません。

SUB Main()
    # どちらの引数も String であるため、正確な部分文字列が検索されます。
    # 結果 1;検索では大文字と小文字が区別され、位置は返されません。

    # どちらの引数も String であるため、正確な部分文字列が検索されます。
    UO.Print(STR(contains('Iron ore', 'ore')))
END SUB
```

**パラメーターと実行の説明:**

- どちらの引数も String であるため、正確な部分文字列が検索されます。
- 結果 1;検索では大文字と小文字が区別され、位置は返されません。

---

[ru](API-contains) · [en](API-contains-en) · [uk](API-contains-uk) · [de](API-contains-de) · [fr](API-contains-fr) · [it](API-contains-it) · [es](API-contains-es) · [zh-tw](API-contains-zh-tw) · [ja](API-contains-ja) · [ko](API-contains-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
