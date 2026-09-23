# CDbl

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Basic](Basic-Language-Manual)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

計算用の数値設定を読み取ります。たとえば秒単位の待機時間です。

## 正確な構文

```text
CDbl(value:Any) -> Decimal
```

## パラメーター

- `value` — 必須の Integer/Decimal または数値 String 一つ。文字列は言語に関係なく小数点と任意の指数を使います。ここで "0x0EED" は数値文字列ではありません。不正な文字列、Array、Object、Unit は 0 になります。入力を IsNumeric で確認してください。

## 戻り値

64 ビット double で保持される Decimal。CDbl と CSng は同じ変換と精度を使い、CSng は 32 ビット Single に縮小しません。不正入力は 0 となるため、ゼロだけでは成功を判定できません。NaN や Infinity もあり得るので範囲を別途検査します。

## 動作

- 必須の Integer/Decimal または数値 String 一つ。文字列は言語に関係なく小数点と任意の指数を使います。ここで "0x0EED" は数値文字列ではありません。不正な文字列、Array、Object、Unit は 0 になります。入力を IsNumeric で確認してください。
- 64 ビット double で保持される Decimal。CDbl と CSng は同じ変換と精度を使い、CSng は 32 ビット Single に縮小しません。不正入力は 0 となるため、ゼロだけでは成功を判定できません。NaN や Infinity もあり得るので範囲を別途検査します。

### 内部関数：呼び出しから結果まで

計算用の数値設定を読み取ります。たとえば秒単位の待機時間です。

#### 1. BasicDouble

必須の Integer/Decimal または数値 String 一つ。文字列は言語に関係なく小数点と任意の指数を使います。ここで "0x0EED" は数値文字列ではありません。不正な文字列、Array、Object、Unit は 0 になります。入力を IsNumeric で確認してください。

64 ビット double で保持される Decimal。CDbl と CSng は同じ変換と精度を使い、CSng は 32 ビット Single に縮小しません。不正入力は 0 となるため、ゼロだけでは成功を判定できません。NaN や Infinity もあり得るので範囲を別途検査します。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 関数 `BasicDouble`.




## 使用例

### CDbl — 1

```vb
# CDbl — 1
#
# 計算用の数値設定を読み取ります。たとえば秒単位の待機時間です。
#
# 64 ビット double で保持される Decimal。CDbl と CSng は同じ変換と精度を使い、CSng は 32 ビット Single に縮小しません。不正入力は 0
# となるため、ゼロだけでは成功を判定できません。NaN や Infinity もあり得るので範囲を別途検査します。

SUB Main()
    # value="0.35" は小数点付き文字列です。Main は Decimal 0.35 秒を返し、待機しません。

    RETURN CDbl("0.35")
END SUB
```

**パラメーターと実行の説明:**

- value="0.35" は小数点付き文字列です。Main は Decimal 0.35 秒を返し、待機しません。

### CDbl — 2

```vb
# CDbl — 2
#
# 計算用の数値設定を読み取ります。たとえば秒単位の待機時間です。
#
# 64 ビット double で保持される Decimal。CDbl と CSng は同じ変換と精度を使い、CSng は 32 ビット Single に縮小しません。不正入力は 0
# となるため、ゼロだけでは成功を判定できません。NaN や Infinity もあり得るので範囲を別途検査します。

SUB Main()
    # value="3e1" は 30 を表し、4 で割ると Decimal 7.5 です。指数表記は UI 言語に依存しません。

    VAR total = CDbl("3e1")
    RETURN total / 4
END SUB
```

**パラメーターと実行の説明:**

- value="3e1" は 30 を表し、4 で割ると Decimal 7.5 です。指数表記は UI 言語に依存しません。

### CDbl — 3

```vb
# CDbl — 3
#
# 計算用の数値設定を読み取ります。たとえば秒単位の待機時間です。
#
# 64 ビット double で保持される Decimal。CDbl と CSng は同じ変換と精度を使い、CSng は 32 ビット Single に縮小しません。不正入力は 0
# となるため、ゼロだけでは成功を判定できません。NaN や Infinity もあり得るので範囲を別途検査します。

SUB Main()
    # Milliseconds の secondsText="0.35"。非数値文字列、NaN、0.1..5 秒の範囲外は -1。範囲内なら 1000 倍して Decimal 350
    # を返します。後の待機用の計算であり、Wait は呼びません。

    RETURN Milliseconds("0.35")
END SUB

SUB Milliseconds(secondsText)
    IF NOT IsNumeric(secondsText) THEN
        RETURN -1
    END IF
    VAR seconds = CDbl(secondsText)
    IF CStr(seconds) = "NaN" OR seconds < 0.1 OR seconds > 5 THEN
        RETURN -1
    END IF
    RETURN seconds * 1000
END SUB
```

**パラメーターと実行の説明:**

- Milliseconds の secondsText="0.35"。非数値文字列、NaN、0.1..5 秒の範囲外は -1。範囲内なら 1000 倍して Decimal 350 を返します。後の待機用の計算であり、Wait は呼びません。

[Русский](API-CDbl) · [English](API-CDbl-en) · [Українська](API-CDbl-uk) · [Français](API-CDbl-fr) · [Deutsch](API-CDbl-de) · [Italiano](API-CDbl-it) · [Español](API-CDbl-es) · [繁體中文](API-CDbl-zh-tw) · [日本語](API-CDbl-ja) · [한국어](API-CDbl-ko)
