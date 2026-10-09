# BasicXor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

2 つの数値条件の排他的論理和。これはビットごとの XOR マスクではありません。

## 正確な構文

```text
BasicXor(left:Any, right:Any) -> Integer
```

## パラメーター

- `left` — 数値 Integer/Decimal、またはドットとオプションの指数を含む数値文字列 ("-1.25e2" など)。変換はインターフェイス言語に依存しません。認識できない文字列 Unit、Array、および Object は 0 に変換されます。ユーザー入力の場合は、まず IsNumeric を確認してください。
- `right` — 数値 Integer/Decimal、またはドットとオプションの指数を含む数値文字列 ("-1.25e2" など)。変換はインターフェイス言語に依存しません。認識できない文字列 Unit、Array、および Object は 0 に変換されます。ユーザー入力の場合は、まず IsNumeric を確認してください。

## 戻り値

Integer 1 変換された 2 つの引数のうちの 1 つがゼロ以外の場合。他の場合は0。 BasicXor(2,4)=0: 両方の引数が true ですが、ビット単位の結果 6 はここにありません。

## 動作

- サーバーの応答を待たずに、ローカルで計算されます。
- Decimal は、この言語では double として保存されます。バイナリ算術エラーが存在する可能性があります。これは 10 進数の財務タイプ .NET decimal ではありません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. BasicXor

2 つの数値条件の排他的論理和。これはビットごとの XOR マスクではありません。サーバーの応答を待たずに、ローカルで計算されます。 Decimal は、この言語では double として保存されます。バイナリ算術エラーが存在する可能性があります。これは 10 進数の財務タイプ .NET decimal ではありません。

```csharp
private static int BasicXor(InjectionValue left, InjectionValue right)
            => (BasicDouble(left) != 0) ^ (BasicDouble(right) != 0) ? 1 : 0;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 機能 `BasicXor`.

外部コマンドの結果は、変換された 2 つの引数のうちの 1 つがゼロ以外の場合、Integer 1 となります。他の場合は0。 BasicXor(2,4)=0: 両方の引数が true ですが、ビット単位の結果 6 はここにありません。


## 使用例

### 一つの本当の条件

```vb
# 一つの本当の条件
#
# 2 つの数値条件の排他的論理和。これはビットごとの XOR マスクではありません。
#
# Integer 1 変換された 2 つの引数のうちの 1 つがゼロ以外の場合。他の場合は0。 BasicXor(2,4)=0: 両方の引数が true ですが、ビット単位の結果 6
# はここにありません。

SUB Main()
    # left=1 は true、right=0 は false。
    # 期待される結果: 1。 value は戻り値を格納します。 Printは出力のみです。

    # left=1 は true、right=0 は false。
    VAR value = BasicXor(1, 0)
    UO.Print(STR(value))
END SUB
```

**パラメーターと実行の説明:**

- left=1 は true、right=0 は false。
- 期待される結果: 1。 value は戻り値を格納します。 Printは出力のみです。

### ゼロ以外の 2 つの数値

```vb
# ゼロ以外の 2 つの数値
#
# 2 つの数値条件の排他的論理和。これはビットごとの XOR マスクではありません。
#
# Integer 1 変換された 2 つの引数のうちの 1 つがゼロ以外の場合。他の場合は0。 BasicXor(2,4)=0: 両方の引数が true ですが、ビット単位の結果 6
# はここにありません。

SUB Main()
    # どちらの値も true とみなされます。
    # 期待される結果: 0。 value は戻り値を格納します。 Printは出力のみです。

    # どちらの値も true とみなされます。
    VAR value = BasicXor(2, 4)
    UO.Print(STR(value))
END SUB
```

**パラメーターと実行の説明:**

- どちらの値も true とみなされます。
- 期待される結果: 0。 value は戻り値を格納します。 Printは出力のみです。

### 1 つのモードだけを許可する

```vb
# 1 つのモードだけを許可する
#
# 2 つの数値条件の排他的論理和。これはビットごとの XOR マスクではありません。
#
# Integer 1 変換された 2 つの引数のうちの 1 つがゼロ以外の場合。他の場合は0。 BasicXor(2,4)=0: 両方の引数が true ですが、ビット単位の結果 6
# はここにありません。

SUB Main()
    # left=buyMode および right=sellMode はスクリプト フラグです。
    # 両方の 0、または両方の非ゼロは ELSE に分類されます。この関数は売買をトリガーしません。

    # left=buyMode および right=sellMode はスクリプト フラグです。
    VAR buyMode = 1
    VAR sellMode = 0
    IF BasicXor(buyMode, sellMode) THEN
        UO.Print('Exactly one mode enabled')
    ELSE
        UO.Print('Choose one mode')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- left=buyMode および right=sellMode はスクリプト フラグです。
- 両方の 0、または両方の非ゼロは ELSE に分類されます。この関数は売買をトリガーしません。

---

[ru](API-BasicXor) · [en](API-BasicXor-en) · [uk](API-BasicXor-uk) · [de](API-BasicXor-de) · [fr](API-BasicXor-fr) · [it](API-BasicXor-it) · [es](API-BasicXor-es) · [zh-tw](API-BasicXor-zh-tw) · [ja](API-BasicXor-ja) · [ko](API-BasicXor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
