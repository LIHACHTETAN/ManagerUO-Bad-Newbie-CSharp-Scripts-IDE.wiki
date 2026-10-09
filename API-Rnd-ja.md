# Rnd

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

シーケンス制御を使用して擬似乱数を返します。

## 正確な構文

```text
Rnd() -> Decimal
Rnd(seedMode:Any) -> Decimal
```

## パラメーター

- `seedMode` — オプションの番号。 >0 または不在 - 次の番号。 0 - 最後のものを繰り返します (最初に呼び出されたときに作成されます)。 <0 - この値を使用してシーケンスを再初期化し、最初の番号を返します。

## 戻り値

ハーフインターバルの Decimal [0,1): 0 は許容されますが、1 は返されません。これはランダムな全体ではありません。このシーケンスは現在の runtime に属しており、暗号化を目的としていません。

## 動作

- 負の値を指定すると、ジェネレータは毎回リセットされます。 Rnd(-123) の後に続行するには、再度 Rnd(-123) ではなく、Rnd() または Rnd(1) を呼び出します。
- 両端を含む範囲の整数の場合は、Random(min,max) を使用します。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. BasicRnd

シーケンス制御を使用して擬似乱数を返します。負の値を指定すると、ジェネレータは毎回リセットされます。 Rnd(-123) の後に続行するには、再度 Rnd(-123) ではなく、Rnd() または Rnd(1) を呼び出します。両端を含む範囲の整数の場合は、Random(min,max) を使用します。

```csharp
private double BasicRnd() => BasicRnd(1d);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 機能 `BasicRnd`.

#### 2. BasicRnd

`BasicRnd` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
private double BasicRnd(double seedMode)
        {
            lock (RandomLock)
            {
                if (seedMode < 0d)
                {
                    long bits = BitConverter.DoubleToInt64Bits(seedMode);
                    BasicRandom = new Random(unchecked((int)(bits ^ (bits >> 32))));
                }
                if (seedMode != 0d || !hasRandom)
                {
                    lastRandom = BasicRandom.NextDouble();
                    hasRandom = true;
                }
                return lastRandom;
            }
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 機能 `BasicRnd`.

#### 3. Register

`Register` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
                    "RESULT -> natural logarithm as Decimal" }, InjectionValueKind.Decimal));
            metadata.Add(new NativeSubrutineDefinition("Rnd", (Func<double>)BasicRnd));
            metadata.Add(new NativeSubrutineDefinition("Rnd", 1,
                values => new InjectionValue(BasicRnd(BasicDouble(values[0]))), new[] { "seedMode" },
                new[] { "CALCULATION -> positive: next value; zero: repeat last value; negative: restart a deterministic runtime-local sequence",
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 機能 `Register`.

#### 4. Register

`Register` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
            metadata.Add(new NativeSubrutineDefinition("Rnd", (Func<double>)BasicRnd));
            metadata.Add(new NativeSubrutineDefinition("Rnd", 1,
                values => new InjectionValue(BasicRnd(BasicDouble(values[0]))), new[] { "seedMode" },
                new[] { "CALCULATION -> positive: next value; zero: repeat last value; negative: restart a deterministic runtime-local sequence",
                    "ARGUMENT -> position 1 seedMode: BASIC-compatible seed/repetition selector",
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 機能 `Register`.

外部コマンドの結果: ハーフインターバルの Decimal [0、1): 0 は受け入れられますが、1 は返されません。これはランダムな全体ではありません。このシーケンスは現在の runtime に属しており、暗号化を目的としていません。


## 使用例

### 新しいランダムな分数

```vb
# 新しいランダムな分数
#
# シーケンス制御を使用して擬似乱数を返します。
#
# ハーフインターバルの Decimal [0,1): 0 は許容されますが、1 は返されません。これはランダムな全体ではありません。このシーケンスは現在の runtime
# に属しており、暗号化を目的としていません。

SUB Main()
    # 引数はありません。シーケンスの次の要素が取得されます。
    # 結果は 0 未満ではなく、厳密には 1 未満になります。

    # 引数はありません。シーケンスの次の要素が取得されます。
    VAR value = Rnd()
    UO.Print(CStr(value))
END SUB
```

**パラメーターと実行の説明:**

- 引数はありません。シーケンスの次の要素が取得されます。
- 結果は 0 未満ではなく、厳密には 1 未満になります。

### 最後の結果を繰り返す

```vb
# 最後の結果を繰り返す
#
# シーケンス制御を使用して擬似乱数を返します。
#
# ハーフインターバルの Decimal [0,1): 0 は許容されますが、1 は返されません。これはランダムな全体ではありません。このシーケンスは現在の runtime
# に属しており、暗号化を目的としていません。

SUB Main()
    # seedMode=0 は、すでに作成された結果を繰り返します。
    # これらの行の間に同じ runtime 内の Rnd への他の呼び出しがなかった場合、比較により 1 が生成されます。

    # seedMode=0 は、すでに作成された結果を繰り返します。
    VAR first = Rnd()
    VAR same = Rnd(0)
    UO.Print(STR(first = same))
END SUB
```

**パラメーターと実行の説明:**

- seedMode=0 は、すでに作成された結果を繰り返します。
- これらの行の間に同じ runtime 内の Rnd への他の呼び出しがなかった場合、比較により 1 が生成されます。

### 再生可能なシーケンス

```vb
# 再生可能なシーケンス
#
# シーケンス制御を使用して擬似乱数を返します。
#
# ハーフインターバルの Decimal [0,1): 0 は許容されますが、1 は返されません。これはランダムな全体ではありません。このシーケンスは現在の runtime
# に属しており、暗号化を目的としていません。

SUB Main()
    # -123 はシーケンスをリセットします。引数のない呼び出しは続行します。
    # 最初と repeated は一致します。リセットを繰り返しても、second は生成されません。

    # -123 はシーケンスをリセットします。引数のない呼び出しは続行します。
    VAR first = Rnd(-123)
    VAR second = Rnd()
    VAR repeated = Rnd(-123)
    UO.Print(STR(first = repeated))
END SUB
```

**パラメーターと実行の説明:**

- -123 はシーケンスをリセットします。引数のない呼び出しは続行します。
- 最初と repeated は一致します。リセットを繰り返しても、second は生成されません。

---

[ru](API-Rnd) · [en](API-Rnd-en) · [uk](API-Rnd-uk) · [de](API-Rnd-de) · [fr](API-Rnd-fr) · [it](API-Rnd-it) · [es](API-Rnd-es) · [zh-tw](API-Rnd-zh-tw) · [ja](API-Rnd-ja) · [ko](API-Rnd-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
