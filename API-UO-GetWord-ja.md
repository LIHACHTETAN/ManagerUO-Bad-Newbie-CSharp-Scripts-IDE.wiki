# UO.GetWord

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

文字列から単語やフィールドを取り出します。座標、優先順位一覧、保存したスクリプト設定の解析に使えます。

## 正確な構文

```text
UO.GetWord(value:String, wordIndex:Integer) -> String
UO.GetWord(value:String, wordIndex:Integer, delimiter:String) -> String
```

## パラメーター

- `value` — 入力文字列。この文字列だけを解析し、日誌、ファイル、装備、世界を自動で読み取りません。
- `wordIndex` — 0 始まりの整数インデックスです。0 は最初、1 は2番目。負数または単語数以上なら空文字列を返します。
- `delimiter` — 省略可能な区切り文字列。省略、""、単一スペース " " はタブや改行を含む Unicode 空白全般を意味します。それ以外は完全一致の連続文字列です。"::" は連続する2個のコロンであり、個別のコロンではありません。空の部分は削除し、空でない部分はトリムしません。

## 戻り値

String：選ばれた空でない部分。該当インデックスがなければ ""。文字列であり ID、type、数値ではありません。数値が必要なら IsNumeric で確認してから変換します。

## 動作

- ローカル処理で、パケットやゲーム動作はありません。GetWord/UO.GetWord、GetWordCount/UO.GetWordCount はそれぞれ同じ処理です。呼び出すたびに全文を再分割します。ループ前に個数を保存し、大量の繰り返し解析では分割済みフィールドを配列に保持してください。CSV 解析ではなく、引用符で区切りを保護せず、空列も失われます。
- [GetWord](API-GetWord-ja) · [GetWordCount](API-GetWordCount-ja) · [IsNumeric](API-IsNumeric-ja)

### 内部関数：呼び出しから結果まで

ローカル処理で、パケットやゲーム動作はありません。GetWord/UO.GetWord、GetWordCount/UO.GetWordCount はそれぞれ同じ処理です。呼び出すたびに全文を再分割します。ループ前に個数を保存し、大量の繰り返し解析では分割済みフィールドを配列に保持してください。CSV 解析ではなく、引用符で区切りを保護せず、空列も失われます。

#### 1. SplitWords

入力文字列。この文字列だけを解析し、日誌、ファイル、装備、世界を自動で読み取りません。 省略可能な区切り文字列。省略、""、単一スペース " " はタブや改行を含む Unicode 空白全般を意味します。それ以外は完全一致の連続文字列です。"::" は連続する2個のコロンであり、個別のコロンではありません。空の部分は削除し、空でない部分はトリムしません。

String[]

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 関数 `SplitWords`.

#### 2. GetWord

0 始まりの整数インデックスです。0 は最初、1 は2番目。負数または単語数以上なら空文字列を返します。

String：選ばれた空でない部分。該当インデックスがなければ ""。文字列であり ID、type、数値ではありません。数値が必要なら IsNumeric で確認してから変換します。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 関数 `GetWord`.




## 使用例

### UO.GetWord — 1

```vb
# UO.GetWord — 1
#
# 文字列から単語やフィールドを取り出します。座標、優先順位一覧、保存したスクリプト設定の解析に使えます。
#
# String：選ばれた空でない部分。該当インデックスがなければ ""。文字列であり ID、type、数値ではありません。数値が必要なら IsNumeric で確認してから変換します。

SUB Main()
    # ReadX は "move   1445 1690" を受け取り、3語と move を確認します。インデックス1で X を選び、IsNumeric で確認後 CInt
    # が1445を返します。設定解析のみで移動しません。不正な形式なら -1 です。
    # ReadX は CInt 前に X が0..65535の整数であることも要求し、NaN、無限大、小数を拒否します。ここでは Y を検査しません。

    RETURN ReadX("move   1445 1690")
END SUB

SUB ReadX(text)
    IF UO.GetWordCount(text) <> 3 THEN
        RETURN -1
    END IF
    IF UO.GetWord(text, 0) <> "move" THEN
        RETURN -1
    END IF
    VAR xText = UO.GetWord(text, 1)
    IF NOT IsNumeric(xText) THEN
        RETURN -1
    END IF
    VAR x = CDbl(xText)
    IF CStr(x) = "NaN" OR x < 0 OR x > 65535 THEN
        RETURN -1
    END IF
    IF x <> Fix(x) THEN
        RETURN -1
    END IF
    RETURN CInt(x)
END SUB
```

**パラメーターと実行の説明:**

- ReadX は "move   1445 1690" を受け取り、3語と move を確認します。インデックス1で X を選び、IsNumeric で確認後 CInt が1445を返します。設定解析のみで移動しません。不正な形式なら -1 です。
- ReadX は CInt 前に X が0..65535の整数であることも要求し、NaN、無限大、小数を拒否します。ここでは Y を検査しません。

### UO.GetWord — 2

```vb
# UO.GetWord — 2
#
# 文字列から単語やフィールドを取り出します。座標、優先順位一覧、保存したスクリプト設定の解析に使えます。
#
# String：選ばれた空でない部分。該当インデックスがなければ ""。文字列であり ID、type、数値ではありません。数値が必要なら IsNumeric で確認してから変換します。

SUB Main()
    # PriorityAt は "mage||tank|archer|" と index=1 を受け取ります。| で空要素を除くため tank を返します。名前は自由ですが ClassMask
    # 登録や服装確認は行いません。個数確認と選択で同じ分割規則を使います。

    RETURN PriorityAt("mage||tank|archer|", 1)
END SUB

SUB PriorityAt(names, index)
    RETURN UO.GetWord(names, index, "|")
END SUB
```

**パラメーターと実行の説明:**

- PriorityAt は "mage||tank|archer|" と index=1 を受け取ります。| で空要素を除くため tank を返します。名前は自由ですが ClassMask 登録や服装確認は行いません。個数確認と選択で同じ分割規則を使います。

### UO.GetWord — 3

```vb
# UO.GetWord — 3
#
# 文字列から単語やフィールドを取り出します。座標、優先順位一覧、保存したスクリプト設定の解析に使えます。
#
# String：選ばれた空でない部分。該当インデックスがなければ ""。文字列であり ID、type、数値ではありません。数値が必要なら IsNumeric で確認してから変換します。

SUB Main()
    # ReadPlace は "Britain::Bank:west" を :: で分割します。インデックス1は Bank:west
    # を返し、単独のコロンは残ります。空でない部分がちょうど2個でなければ ""。各部分の前後の空白は残ります。

    RETURN ReadPlace("Britain::Bank:west")
END SUB

SUB ReadPlace(text)
    IF UO.GetWordCount(text, "::") <> 2 THEN
        RETURN ""
    END IF
    RETURN UO.GetWord(text, 1, "::")
END SUB
```

**パラメーターと実行の説明:**

- ReadPlace は "Britain::Bank:west" を :: で分割します。インデックス1は Bank:west を返し、単独のコロンは残ります。空でない部分がちょうど2個でなければ ""。各部分の前後の空白は残ります。

---

[ru](API-UO-GetWord) · [en](API-UO-GetWord-en) · [uk](API-UO-GetWord-uk) · [de](API-UO-GetWord-de) · [fr](API-UO-GetWord-fr) · [it](API-UO-GetWord-it) · [es](API-UO-GetWord-es) · [zh-tw](API-UO-GetWord-zh-tw) · [ja](API-UO-GetWord-ja) · [ko](API-UO-GetWord-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
