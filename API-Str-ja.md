# str

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

Str(value) は Basic のスカラー値を文字列に整形します。

## 正確な構文

```text
str(value:Decimal) -> String
str(value:Integer) -> String
str(value:String) -> String
```

## パラメーター

- `value` — 必須の Integer、Decimal、String を一つ渡します。実際の種類でオーバーロードを選択します。Array、Object、Unit に対応する Str はありません。

## 戻り値

String：言語に依存しない数値文字列、または変更されない元の String。正数の前に空白は付きません。桁数の引数はありません。

## 動作

- どちらもゲームを問い合わせずローカルで計算します。引数の省略はエラーです。能力値は UO.Int()/UO.Str() で読み、Int()/Str() では読みません。Int は BasicDouble と Math.Floor、Str は種類に合う InternalSubrutines.Str と固定カルチャの書式を使います。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. Str

Str(value) は、スカラー値 Basic をテキストに変換します。どちらの関数も、ゲームを参照せずにローカルで評価されます。引数がない場合はエラーになります。 Int() および Str() は特性を読み取りません。これには、UO.Int() および UO.Str() が使用されます。 Int は BasicDouble および Math.Floor を通過します。 Str は、言語に依存しない形式で、対応する InternalSubrutines.Str を選択します。

```csharp
public int Str() => bridge.Strength;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Str`.

外部コマンドの結果: String: 言語に依存しない形式の数値テキスト、または変更されていない元の String。正の数の前にスペースは追加されません。文字数を指定するパラメータはありません。


## 使用例

### Str — 1

```vb
# Str — 1
#
# Str(value) は Basic のスカラー値を文字列に整形します。
#
# String：言語に依存しない数値文字列、または変更されない元の String。正数の前に空白は付きません。桁数の引数はありません。

SUB Main()
    # value=42 は Integer です。Str は先頭空白のない "42" を作り、Main がこの String を返します。

    RETURN Str(42)
END SUB
```

**パラメーターと実行の説明:**

- value=42 は Integer です。Str は先頭空白のない "42" を作り、Main がこの String を返します。

### Str — 2

```vb
# Str — 2
#
# Str(value) は Basic のスカラー値を文字列に整形します。
#
# String：言語に依存しない数値文字列、または変更されない元の String。正数の前に空白は付きません。桁数の引数はありません。

SUB Main()
    # amount=-12.5 は Decimal です。表示言語に関係なく Str はドット付きの "-12.5" を text に保存します。Main は text を返し、amount
    # は数値のままです。

    VAR amount = -12.5
    VAR text = Str(amount)
    RETURN text
END SUB
```

**パラメーターと実行の説明:**

- amount=-12.5 は Decimal です。表示言語に関係なく Str はドット付きの "-12.5" を text に保存します。Main は text を返し、amount は数値のままです。

### Str — 3

```vb
# Str — 3
#
# Str(value) は Basic のスカラー値を文字列に整形します。
#
# String：言語に依存しない数値文字列、または変更されない元の String。正数の前に空白は付きません。桁数の引数はありません。

SUB Main()
    # ItemLabel は name="ore"、count=3 を受け取ります。Str(name) は名前を保ち、Str(count) は "3" を作ります。関数が " x"
    # で結合し、Main は "ore x3" を返します。

    RETURN ItemLabel("ore",3)
END SUB

SUB ItemLabel(name,count)
    RETURN Str(name) + " x" + Str(count)
END SUB
```

**パラメーターと実行の説明:**

- ItemLabel は name="ore"、count=3 を受け取ります。Str(name) は名前を保ち、Str(count) は "3" を作ります。関数が " x" で結合し、Main は "ore x3" を返します。

---

[ru](API-Str) · [en](API-Str-en) · [uk](API-Str-uk) · [de](API-Str-de) · [fr](API-Str-fr) · [it](API-Str-it) · [es](API-Str-es) · [zh-tw](API-Str-zh-tw) · [ja](API-Str-ja) · [ko](API-Str-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
