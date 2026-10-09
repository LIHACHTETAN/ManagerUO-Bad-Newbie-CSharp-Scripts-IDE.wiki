# CStr

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

スクリプト値をテキストに変換します。

## 正確な構文

```text
CStr(value:Any) -> String
```

## パラメーター

- `value` — BASIC の任意の値: 数値、String、Array、Object、または Unit。

## 戻り値

String: 数値は言語に関係なくフォーマットされます。Windows、分数にはドットが付きます。行が保存されます。 Array は要素のテキストを記号 | で接続し、Object はオブジェクト タイプの名前を与え、Unit はテキスト <unit> を与えます。これは出力表現であり、配列の可逆シリアル化ではありません。

## 動作

- 数値の書式設定はローカライズに依存しません。プレフィックスのない明示的な hex の場合は、Hex を使用します。
- 区切り文字 |配列要素内はエスケープされません。構造化データを保存するには、CStr(Array) を解析するのではなく、明示的なフィールドを使用します。
- 循環配列 (それ自体を直接的または間接的に含む) および 256 レベルを超えるネストでは、スクリプト エラーが発生します。 2 つの独立した要素を持つ同じネストされた配列は許容されます。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. Register

スクリプト値をテキストに変換します。数値の書式設定はローカライズに依存しません。プレフィックスのない明示的な hex の場合は、Hex を使用します。区切り文字 |配列要素内はエスケープされません。構造化データを保存するには、CStr(Array) を解析するのではなく、明示的なフィールドを使用します。循環配列 (それ自体を直接的または間接的に含む) および 256 レベルを超えるネストでは、スクリプト エラーが発生します。 2 つの独立した要素を持つ同じネストされた配列は許容されます。

```csharp
            metadata.Add(new NativeSubrutineDefinition("CLng", (Func<InjectionValue, int>)(value => BasicInteger(Math.Round(BasicDouble(value), MidpointRounding.AwayFromZero), "CLng"))));
            metadata.Add(new NativeSubrutineDefinition("CStr", (Func<InjectionValue, string>)(value => value.ToString())));
            metadata.Add(new NativeSubrutineDefinition("CBool", (Func<InjectionValue, int>)(value => BasicDouble(value) != 0 ? 1 : 0)));
            metadata.Add(new NativeSubrutineDefinition("IsNumeric", (Func<InjectionValue, int>)BasicIsNumeric));
            metadata.Add(new NativeSubrutineDefinition("Hex", (Func<int, string>)(value => value.ToString("X", CultureInfo.InvariantCulture))));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 機能 `Register`.

外部コマンドの結果: String: 数値は言語に関係なくフォーマットされます。Windows、小数点にはドットが付きます。行が保存されます。 Array は要素のテキストを記号 | で接続し、Object はオブジェクト タイプの名前を与え、Unit はテキスト <unit> を与えます。これは出力表現であり、配列の可逆シリアル化ではありません。


## 使用例

### あらゆるインターフェース言語での分数

```vb
# あらゆるインターフェース言語での分数
#
# スクリプト値をテキストに変換します。
#
# String: 数値は言語に関係なくフォーマットされます。Windows、分数にはドットが付きます。行が保存されます。 Array は要素のテキストを記号 | で接続し、Object
# はオブジェクト タイプの名前を与え、Unit はテキスト <unit> を与えます。これは出力表現であり、配列の可逆シリアル化ではありません。

SUB Main()
    # value - Decimal。小数点区切り文字は常にドットです。
    # 予期される結果: 文字列 -1.25。 result は式の結果を保存します。 Print のみ表示されます。

    # value - Decimal。小数点区切り文字は常にドットです。
    VAR result = CStr(-1.25)
    UO.Print(CStr(result))
END SUB
```

**パラメーターと実行の説明:**

- value - Decimal。小数点区切り文字は常にドットです。
- 予期される結果: 文字列 -1.25。 result は式の結果を保存します。 Print のみ表示されます。

### 数字を使ってメッセージを作成する

```vb
# 数字を使ってメッセージを作成する
#
# スクリプト値をテキストに変換します。
#
# String: 数値は言語に関係なくフォーマットされます。Windows、分数にはドットが付きます。行が保存されます。 Array は要素のテキストを記号 | で接続し、Object
# はオブジェクト タイプの名前を与え、Unit はテキスト <unit> を与えます。これは出力表現であり、配列の可逆シリアル化ではありません。

SUB Main()
    # CStr は Integer を変換して署名に接続します。
    # 予期される結果: 文字列 Amount: 50。 result は式の結果を保存します。 Print のみ表示されます。

    # CStr は Integer を変換して署名に接続します。
    VAR result = 'Amount: ' + CStr(50)
    UO.Print(CStr(result))
END SUB
```

**パラメーターと実行の説明:**

- CStr は Integer を変換して署名に接続します。
- 予期される結果: 文字列 Amount: 50。 result は式の結果を保存します。 Print のみ表示されます。

### 文字列を再度解析せずに保存します

```vb
# 文字列を再度解析せずに保存します
#
# スクリプト値をテキストに変換します。
#
# String: 数値は言語に関係なくフォーマットされます。Windows、分数にはドットが付きます。行が保存されます。 Array は要素のテキストを記号 | で接続し、Object
# はオブジェクト タイプの名前を与え、Unit はテキスト <unit> を与えます。これは出力表現であり、配列の可逆シリアル化ではありません。

SUB Main()
    # 入力はすでに String です: hex は 10 進数に変換されません。
    # 予期される結果: 文字列 0x0EED。 result は式の結果を保存します。 Print のみ表示されます。

    # 入力はすでに String です: hex は 10 進数に変換されません。
    VAR result = CStr('0x0EED')
    UO.Print(CStr(result))
END SUB
```

**パラメーターと実行の説明:**

- 入力はすでに String です: hex は 10 進数に変換されません。
- 予期される結果: 文字列 0x0EED。 result は式の結果を保存します。 Print のみ表示されます。

---

[ru](API-CStr) · [en](API-CStr-en) · [uk](API-CStr-uk) · [de](API-CStr-de) · [fr](API-CStr-fr) · [it](API-CStr-it) · [es](API-CStr-es) · [zh-tw](API-CStr-zh-tw) · [ja](API-CStr-ja) · [ko](API-CStr-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
