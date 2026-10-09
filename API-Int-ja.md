# Int

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

Int(value) は Basic 数値を負の無限大方向へ切り下げます。

## 正確な構文

```text
Int(value:Any) -> Integer
```

## パラメーター

- `value` — 必須の引数は Integer/Decimal または数値文字列一つです。小数点は表示言語によらずドットです。不正な文字列、Array、Object、Unit は 0 に変換されるため、入力を IsNumeric で確認してください。

## 戻り値

Integer：floor(value)。例は 2.9 -> 2、-2.9 -> -3 です。丸めた値を符号付き Int32 の範囲に収め、非有限値や範囲外を渡さないでください。 丸めた結果は有限値かつ -2147483648～2147483647 の範囲内である必要があります。NaN、無限大、範囲外の結果は TRY/CATCH で処理できる実行時エラーとなり、FINALLY は実行されます。代入に失敗すると変数の以前の値が維持されます。範囲内への切り詰めや最小 Integer への置換は行いません。CInt、CLng、Int、Fix に共通する規則です。不正な文字列は従来どおり 0 になります。

## 動作

- どちらもゲームを問い合わせずローカルで計算します。引数の省略はエラーです。能力値は UO.Int()/UO.Str() で読み、Int()/Str() では読みません。Int は BasicDouble と Math.Floor、Str は種類に合う InternalSubrutines.Str と固定カルチャの書式を使います。
- 丸めた結果は有限値かつ -2147483648～2147483647 の範囲内である必要があります。NaN、無限大、範囲外の結果は TRY/CATCH で処理できる実行時エラーとなり、FINALLY は実行されます。代入に失敗すると変数の以前の値が維持されます。範囲内への切り詰めや最小 Integer への置換は行いません。CInt、CLng、Int、Fix に共通する規則です。不正な文字列は従来どおり 0 になります。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. Register

Int(value) は、数値 Basic をマイナス無限大に切り捨てます。どちらの関数も、ゲームを参照せずにローカルで評価されます。引数がない場合はエラーになります。 Int() および Str() は特性を読み取りません。これには、UO.Int() および UO.Str() が使用されます。 Int は BasicDouble および Math.Floor を通過します。 Str は、言語に依存しない形式で、対応する InternalSubrutines.Str を選択します。四捨五入後の結果は最終的なものとなり、-2147483648..2147483647 に配置されます。 NaN、無限大、およびこの範囲を超えると、TRY/CATCH で実行時エラーが発生します。 FINALLYが動作しています。エラーが発生した場合、割り当てによって変数の前の値は変更されません。番号が切り取られたり、最小値の Integer に置き換えられたりすることはありません。このルールは、CInt、CLng、Int、および Fix に共通です。間違ったテキストは、同じルールに従って 0 に変換されます。

```csharp
                    "RESULT -> rounded Decimal value" }, InjectionValueKind.Decimal));
            metadata.Add(new NativeSubrutineDefinition("Int", (Func<InjectionValue, int>)(value => BasicInteger(Math.Floor(BasicDouble(value)), "Int"))));
            metadata.Add(new NativeSubrutineDefinition("Fix", (Func<InjectionValue, int>)(value => BasicInteger(Math.Truncate(BasicDouble(value)), "Fix"))));
            metadata.Add(new NativeSubrutineDefinition("CInt", (Func<InjectionValue, int>)(value => BasicInteger(Math.Round(BasicDouble(value), MidpointRounding.AwayFromZero), "CInt"))));
            metadata.Add(new NativeSubrutineDefinition("CDbl", 1,
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 機能 `Register`.

外部コマンドの結果: Integer: floor(value)、たとえば、2.9 -> 2、-2.9 -> -3。四捨五入された数値は、符号付き Int32 に収まる必要があります。無限大、NaN、オーバーレンジは使用しないでください。四捨五入後の結果は最終的なものとなり、-2147483648..2147483647 に配置されます。 NaN、無限大、およびこの範囲を超えると、TRY/CATCH で実行時エラーが発生します。 FINALLY が実行されています。エラーが発生した場合、割り当てによって変数の前の値は変更されません。番号が切り取られたり、最小値の Integer に置き換えられたりすることはありません。このルールは、CInt、CLng、Int、および Fix に共通です。間違ったテキストは、同じルールに従って 0 に変換されます。


## 使用例

### Int — 1

```vb
# Int — 1
#
# Int(value) は Basic 数値を負の無限大方向へ切り下げます。
#
# Integer：floor(value)。例は 2.9 -> 2、-2.9 -> -3 です。丸めた値を符号付き Int32 の範囲に収め、非有限値や範囲外を渡さないでください。
# 丸めた結果は有限値かつ -2147483648～2147483647 の範囲内である必要があります。NaN、無限大、範囲外の結果は TRY/CATCH
# で処理できる実行時エラーとなり、FINALLY は実行されます。代入に失敗すると変数の以前の値が維持されます。範囲内への切り詰めや最小 Integer
# への置換は行いません。CInt、CLng、Int、Fix に共通する規則です。不正な文字列は従来どおり 0 になります。

SUB Main()
    # value=2.9。切り下げて Integer 2 となり、Main が返します。

    RETURN Int(2.9)
END SUB
```

**パラメーターと実行の説明:**

- value=2.9。切り下げて Integer 2 となり、Main が返します。

### Int — 2

```vb
# Int — 2
#
# Int(value) は Basic 数値を負の無限大方向へ切り下げます。
#
# Integer：floor(value)。例は 2.9 -> 2、-2.9 -> -3 です。丸めた値を符号付き Int32 の範囲に収め、非有限値や範囲外を渡さないでください。
# 丸めた結果は有限値かつ -2147483648～2147483647 の範囲内である必要があります。NaN、無限大、範囲外の結果は TRY/CATCH
# で処理できる実行時エラーとなり、FINALLY は実行されます。代入に失敗すると変数の以前の値が維持されます。範囲内への切り詰めや最小 Integer
# への置換は行いません。CInt、CLng、Int、Fix に共通する規則です。不正な文字列は従来どおり 0 になります。

SUB Main()
    # value=-2.9。切り下げは -3 で、ゼロ方向の切り捨てなら -2 です。Main は Integer -3 を返します。

    VAR value = -2.9
    RETURN Int(value)
END SUB
```

**パラメーターと実行の説明:**

- value=-2.9。切り下げは -3 で、ゼロ方向の切り捨てなら -2 です。Main は Integer -3 を返します。

### Int — 3

```vb
# Int — 3
#
# Int(value) は Basic 数値を負の無限大方向へ切り下げます。
#
# Integer：floor(value)。例は 2.9 -> 2、-2.9 -> -3 です。丸めた値を符号付き Int32 の範囲に収め、非有限値や範囲外を渡さないでください。
# 丸めた結果は有限値かつ -2147483648～2147483647 の範囲内である必要があります。NaN、無限大、範囲外の結果は TRY/CATCH
# で処理できる実行時エラーとなり、FINALLY は実行されます。代入に失敗すると変数の以前の値が維持されます。範囲内への切り詰めや最小 Integer
# への置換は行いません。CInt、CLng、Int、Fix に共通する規則です。不正な文字列は従来どおり 0 になります。

SUB Main()
    # WholeUnits は total=27、size=5 を受け取ります。size<=0 なら 0、そうでなければ Int(total/size) が 5.4 を切り下げます。Main
    # は完全な単位数 5 を返します。関数と二つの引数をすべて定義しています。

    RETURN WholeUnits(27,5)
END SUB

SUB WholeUnits(total,size)
    IF size <= 0 THEN
        RETURN 0
    END IF
    RETURN Int(total/size)
END SUB
```

**パラメーターと実行の説明:**

- WholeUnits は total=27、size=5 を受け取ります。size<=0 なら 0、そうでなければ Int(total/size) が 5.4 を切り下げます。Main は完全な単位数 5 を返します。関数と二つの引数をすべて定義しています。

---

[ru](API-Int) · [en](API-Int-en) · [uk](API-Int-uk) · [de](API-Int-de) · [fr](API-Int-fr) · [it](API-Int-it) · [es](API-Int-es) · [zh-tw](API-Int-zh-tw) · [ja](API-Int-ja) · [ko](API-Int-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
