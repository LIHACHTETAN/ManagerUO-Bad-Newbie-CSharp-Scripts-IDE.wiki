# BasicMod

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

整数の除算の余りを計算します。 BASIC は Mod 演算子も使用します。

## 正確な構文

```text
BasicMod(numerator:Integer, denominator:Integer) -> Integer
```

## パラメーター

- `numerator` — 符号付き整数 int32 は被除数です。
- `denominator` — 符号付き整数 int32 は約数です。ゼロを指定すると、エラー BASIC Mod cannot divide by zero が発生します。

## 戻り値

Integer - 残り。非ゼロの剰余の符号は、被除数の符号と一致します。除数 -1 は、最小の int32 を含む 0 を与えます。

## 動作

- サーバーの応答を待たずに、ローカルで計算されます。
- Decimal は、この言語では double として保存されます。バイナリ算術エラーが存在する可能性があります。これは 10 進数の財務タイプ .NET decimal ではありません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. BasicMod

整数の除算の余りを計算します。 BASIC は Mod 演算子も使用します。エラー分岐は NativeSubrutineException をスローします。条件はコードに示されています。サーバーの応答を待たずに、ローカルで計算されます。 Decimal は、この言語では double として保存されます。バイナリ算術エラーが存在する可能性があります。これは 10 進数の財務タイプ .NET decimal ではありません。

```csharp
private static int BasicMod(int numerator, int denominator)
        {
            if (denominator == 0) throw new NativeSubrutineException("BASIC Mod cannot divide by zero.");
            return denominator == -1 ? 0 : numerator % denominator;
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 機能 `BasicMod`.

外部コマンドの結果: Integer - 残り。非ゼロの剰余の符号は、被除数の符号と一致します。除数 -1 は、最小の int32 を含む 0 を与えます。


## 使用例

### 割り算の余り

```vb
# 割り算の余り
#
# 整数の除算の余りを計算します。 BASIC は Mod 演算子も使用します。
#
# Integer - 残り。非ゼロの剰余の符号は、被除数の符号と一致します。除数 -1 は、最小の int32 を含む 0 を与えます。

SUB Main()
    # numerator=17, denominator=5: 17=3*5+2.
    # 期待される結果: 2。 value は戻り値を格納します。 Printは出力のみです。

    # numerator=17, denominator=5: 17=3*5+2.
    VAR value = BasicMod(17, 5)
    UO.Print(STR(value))
END SUB
```

**パラメーターと実行の説明:**

- numerator=17, denominator=5: 17=3*5+2.
- 期待される結果: 2。 value は戻り値を格納します。 Printは出力のみです。

### マイナス配当

```vb
# マイナス配当
#
# 整数の除算の余りを計算します。 BASIC は Mod 演算子も使用します。
#
# Integer - 残り。非ゼロの剰余の符号は、被除数の符号と一致します。除数 -1 は、最小の int32 を含む 0 を与えます。

SUB Main()
    # numerator=-17、denominator=5。これは余りであり、必ずしも正の modulo になるわけではありません。
    # 期待される結果: -2。 value は戻り値を格納します。 Printは出力のみです。

    # numerator=-17、denominator=5。これは余りであり、必ずしも正の modulo になるわけではありません。
    VAR value = BasicMod(-17, 5)
    UO.Print(STR(value))
END SUB
```

**パラメーターと実行の説明:**

- numerator=-17、denominator=5。これは余りであり、必ずしも正の modulo になるわけではありません。
- 期待される結果: -2。 value は戻り値を格納します。 Printは出力のみです。

### 5 サイクルに 1 回アクションを実行します

```vb
# 5 サイクルに 1 回アクションを実行します
#
# 整数の除算の余りを計算します。 BASIC は Mod 演算子も使用します。
#
# Integer - 残り。非ゼロの剰余の符号は、被除数の符号と一致します。除数 -1 は、最小の int32 を含む 0 を与えます。

SUB Main()
    # numerator=i - 反復数、denominator=5 - 期間。
    # i=5 および i=10 の場合にメッセージが表示されます。ループは有限であり、ゲーム内では何も動きません。

    # numerator=i - 反復数、denominator=5 - 期間。
    VAR i = 0
    FOR i = 1 TO 10
        IF BasicMod(i, 5) = 0 THEN
            UO.Print('Checkpoint: ' + STR(i))
        END IF
    NEXT
END SUB
```

**パラメーターと実行の説明:**

- numerator=i - 反復数、denominator=5 - 期間。
- i=5 および i=10 の場合にメッセージが表示されます。ループは有限であり、ゲーム内では何も動きません。

---

[ru](API-BasicMod) · [en](API-BasicMod-en) · [uk](API-BasicMod-uk) · [de](API-BasicMod-de) · [fr](API-BasicMod-fr) · [it](API-BasicMod-it) · [es](API-BasicMod-es) · [zh-tw](API-BasicMod-zh-tw) · [ja](API-BasicMod-ja) · [ko](API-BasicMod-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
