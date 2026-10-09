# val

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

文字列全体を整数または小数として解析します。

## 正確な構文

```text
val(str:String) -> Any
```

## パラメーター

- `str` — オプションの符号、外部スペース、小数点、指数を含む数値テキスト。 Hex 0x はサポートされていません。ASC(text,fallback) または UO.Hex2Int を使用してください。

## 戻り値

Integer、Int32 を分解できた場合。それ以外の場合は Decimal、double を逆アセンブルできた場合。それ以外の場合は、Integer 0。無効な入力は、数値 0 の 1 つの結果によっては区別できません。 Decimal 内では、財務タイプ decimal ではなく、double が使用されます。

## 動作

- ローカルで実行され、ゲームサーバーにはアクセスしません。元の文字列は変更されません。結果は保存するか、渡す必要があります。
- 線の位置と長さは単位でカウントされます UTF-16。外側のシンボル BMP、 例えば emoji、2つのユニットを必要とします。バイト数じゃないよ UTF-8.

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. Val

文字列全体を整数または小数として解析します。

登録フォーム:
```text
val(str:String) -> Any
```

ローカルで実行され、ゲームサーバーにはアクセスしません。元の文字列は変更されません。結果は保存するか、渡す必要があります。

テストされたフラグメント C#:
```csharp
public static InjectionValue Val(string str)
        {
            if (int.TryParse(str, NumberStyles.Integer, CultureInfo.InvariantCulture, out var integer))
                return new InjectionValue(integer);
            else if (double.TryParse(str, NumberStyles.Float, CultureInfo.InvariantCulture, out var dec))
                return new InjectionValue(dec);

            return InjectionValue.Zero;
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InternalSubrutines.cs`; 機能 `Val`.

Integer、Int32 を分解できた場合。それ以外の場合は Decimal、double を逆アセンブルできた場合。それ以外の場合は、Integer 0。無効な入力は、数値 0 の 1 つの結果によっては区別できません。 Decimal 内では、財務タイプ decimal ではなく、double が使用されます。


## 使用例

### 全量

```vb
# 全量
#
# 文字列全体を整数または小数として解析します。
#
# Integer、Int32 を分解できた場合。それ以外の場合は Decimal、double を逆アセンブルできた場合。それ以外の場合
# Integer 0。無効な入力は、数値 0 の 1 つの結果では区別できません。 Decimal内
# 財務タイプ decimal ではなく、double が使用されます。

SUB Main()
    # ライン全体が Int32 に収まります。
    # 予想される結果: 350 (Integer)。 result は式の結果を保存します。 Printのみ
    # それを示しています。

    VAR result = val('350')
    UO.Print(CStr(result))
END SUB
```

**パラメーターと実行の説明:**

- ライン全体が Int32 に収まります。
- 予想される結果: 350 (Integer)。 result は式の結果を保存します。 Print のみ表示されます。

### 指数付きの分数

```vb
# 指数付きの分数
#
# 文字列全体を整数または小数として解析します。
#
# Integer、Int32 を分解できた場合。それ以外の場合は Decimal、double を逆アセンブルできた場合。それ以外の場合
# Integer 0。無効な入力は、数値 0 の 1 つの結果では区別できません。 Decimal内
# 財務タイプ decimal ではなく、double が使用されます。

SUB Main()
    # 指数は分数解析に使用できます。ドットが使われています。
    # 予想される結果: 125 (Decimal)。 result は式の結果を保存します。 Printのみ
    # それを示しています。

    VAR result = val('1.25e2')
    UO.Print(CStr(result))
END SUB
```

**パラメーターと実行の説明:**

- 指数は分数解析に使用できます。ドットが使われています。
- 予想される結果: 125 (Decimal)。 result は式の結果を保存します。 Print のみ表示されます。

### 無関係な接尾辞を含むテキスト

```vb
# 無関係な接尾辞を含むテキスト
#
# 文字列全体を整数または小数として解析します。
#
# Integer、Int32 を分解できた場合。それ以外の場合は Decimal、double を逆アセンブルできた場合。それ以外の場合
# Integer 0。無効な入力は、数値 0 の 1 つの結果では区別できません。 Decimal内
# 財務タイプ decimal ではなく、double が使用されます。

SUB Main()
    # 一部の BASIC 実装とは異なり、50 プレフィックスは個別に抽出されません。
    # 予想される結果: 0 (Integer)。 result は式の結果を保存します。 Printのみ
    # それを示しています。

    VAR result = val('50 items')
    UO.Print(CStr(result))
END SUB
```

**パラメーターと実行の説明:**

- 一部の BASIC 実装とは異なり、50 プレフィックスは個別に抽出されません。
- 予想される結果: 0 (Integer)。 result は式の結果を保存します。 Print のみ表示されます。

---

[ru](API-val) · [en](API-val-en) · [uk](API-val-uk) · [de](API-val-de) · [fr](API-val-fr) · [it](API-val-it) · [es](API-val-es) · [zh-tw](API-val-zh-tw) · [ja](API-val-ja) · [ko](API-val-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
