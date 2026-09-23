# IsNumeric

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Basic](Basic-Language-Manual)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

入力を数量、間隔、上限として使う前に、数値かどうか調べます。

## 正確な構文

```text
IsNumeric(value:Any) -> Integer
```

## パラメーター

- `value` — 実行時の任意の種類の必須引数 1 個。Integer/Decimal は常に通ります。String は符号、小数点、前後の空白、指数を認めます。カンマ、16 進文字列、空文字列、Array、Object、Unit は通りません。

## 戻り値

数値または解析できる数値文字列なら Integer 1（True）、それ以外は 0（False）。IF result、result = True、result = 1 が使えます。NaN、Infinity、オーバーフローする指数も通る場合があり、有限性やゲーム上の範囲の検証ではありません。

## 動作

- 実行時の任意の種類の必須引数 1 個。Integer/Decimal は常に通ります。String は符号、小数点、前後の空白、指数を認めます。カンマ、16 進文字列、空文字列、Array、Object、Unit は通りません。
- 数値または解析できる数値文字列なら Integer 1（True）、それ以外は 0（False）。IF result、result = True、result = 1 が使えます。NaN、Infinity、オーバーフローする指数も通る場合があり、有限性やゲーム上の範囲の検証ではありません。

### 内部関数：呼び出しから結果まで

入力を数量、間隔、上限として使う前に、数値かどうか調べます。

#### 1. BasicIsNumeric

実行時の任意の種類の必須引数 1 個。Integer/Decimal は常に通ります。String は符号、小数点、前後の空白、指数を認めます。カンマ、16 進文字列、空文字列、Array、Object、Unit は通りません。

数値または解析できる数値文字列なら Integer 1（True）、それ以外は 0（False）。IF result、result = True、result = 1 が使えます。NaN、Infinity、オーバーフローする指数も通る場合があり、有限性やゲーム上の範囲の検証ではありません。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 関数 `BasicIsNumeric`.




## 使用例

### IsNumeric — 1

```vb
# IsNumeric — 1
#
# 入力を数量、間隔、上限として使う前に、数値かどうか調べます。
#
# 数値または解析できる数値文字列なら Integer 1（True）、それ以外は 0（False）。IF result、result = True、result = 1
# が使えます。NaN、Infinity、オーバーフローする指数も通る場合があり、有限性やゲーム上の範囲の検証ではありません。

SUB Main()
    # 符号と指数を持つ " -1.5e2 " は 1 を返しますが、ゲーム操作で負の数量が許可されるという意味ではありません。

    RETURN IsNumeric(" -1.5e2 ")
END SUB
```

**パラメーターと実行の説明:**

- 符号と指数を持つ " -1.5e2 " は 1 を返しますが、ゲーム操作で負の数量が許可されるという意味ではありません。

### IsNumeric — 2

```vb
# IsNumeric — 2
#
# 入力を数量、間隔、上限として使う前に、数値かどうか調べます。
#
# 数値または解析できる数値文字列なら Integer 1（True）、それ以外は 0（False）。IF result、result = True、result = 1
# が使えます。NaN、Infinity、オーバーフローする指数も通る場合があり、有限性やゲーム上の範囲の検証ではありません。

SUB Main()
    # "0x0EED" は 0。16 進のグラフィック文字列には適切な ID/type 変換を使います。

    RETURN IsNumeric("0x0EED")
END SUB
```

**パラメーターと実行の説明:**

- "0x0EED" は 0。16 進のグラフィック文字列には適切な ID/type 変換を使います。

### IsNumeric — 3

```vb
# IsNumeric — 3
#
# 入力を数量、間隔、上限として使う前に、数値かどうか調べます。
#
# 数値または解析できる数値文字列なら Integer 1（True）、それ以外は 0（False）。IF result、result = True、result = 1
# が使えます。NaN、Infinity、オーバーフローする指数も通る場合があり、有限性やゲーム上の範囲の検証ではありません。

SUB Main()
    # ReadQuantity は text="25"、maximum=100 を受け、Integer 25 を返します。1..maximum
    # の有限整数のみ許可し、空文字列、NaN、小数、上限超過はアイテム操作前に -1 で拒否します。

    RETURN ReadQuantity("25",100)
END SUB

SUB ReadQuantity(text,maximum)
    IF NOT IsNumeric(text) THEN
        RETURN -1
    END IF
    IF NOT IsNumeric(maximum) THEN
        RETURN -1
    END IF
    VAR limit = CDbl(maximum)
    IF CStr(limit) = "NaN" OR limit < 1 OR limit > 2147483647 THEN
        RETURN -1
    END IF
    VAR quantity = CDbl(text)
    IF CStr(quantity) = "NaN" OR quantity < 1 OR quantity > limit THEN
        RETURN -1
    END IF
    IF quantity <> Fix(quantity) THEN
        RETURN -1
    END IF
    RETURN CInt(quantity)
END SUB
```

**パラメーターと実行の説明:**

- ReadQuantity は text="25"、maximum=100 を受け、Integer 25 を返します。1..maximum の有限整数のみ許可し、空文字列、NaN、小数、上限超過はアイテム操作前に -1 で拒否します。

[Русский](API-IsNumeric) · [English](API-IsNumeric-en) · [Українська](API-IsNumeric-uk) · [Français](API-IsNumeric-fr) · [Deutsch](API-IsNumeric-de) · [Italiano](API-IsNumeric-it) · [Español](API-IsNumeric-es) · [繁體中文](API-IsNumeric-zh-tw) · [日本語](API-IsNumeric-ja) · [한국어](API-IsNumeric-ko)
