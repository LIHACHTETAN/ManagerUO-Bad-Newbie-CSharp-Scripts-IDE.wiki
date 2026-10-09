# UO.GetWordCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

空でないフィールドを数えます。座標の個数確認や一覧ループの範囲決定に使えます。

## 正確な構文

```text
UO.GetWordCount(value:String) -> Integer
UO.GetWordCount(value:String, delimiter:String) -> Integer
```

## パラメーター

- `value` — 入力文字列。この文字列だけを解析し、日誌、ファイル、装備、世界を自動で読み取りません。
- `delimiter` — 省略可能な区切り文字列。省略、""、単一スペース " " はタブや改行を含む Unicode 空白全般を意味します。それ以外は完全一致の連続文字列です。"::" は連続する2個のコロンであり、個別のコロンではありません。空の部分は削除し、空でない部分はトリムしません。

## 戻り値

Integer：空でない部分の個数。空入力や区切りだけなら 0。Boolean ではなく個数で、2 も有効です。count > 0 または必要な個数で比較してください。

## 動作

- ローカル処理で、パケットやゲーム動作はありません。GetWord/UO.GetWord、GetWordCount/UO.GetWordCount はそれぞれ同じ処理です。呼び出すたびに全文を再分割します。ループ前に個数を保存し、大量の繰り返し解析では分割済みフィールドを配列に保持してください。CSV 解析ではなく、引用符で区切りを保護せず、空列も失われます。
- [GetWord](API-GetWord-ja) · [GetWordCount](API-GetWordCount-ja) · [IsNumeric](API-IsNumeric-ja)

### 内部関数：呼び出しから結果まで

ローカル処理で、パケットやゲーム動作はありません。GetWord/UO.GetWord、GetWordCount/UO.GetWordCount はそれぞれ同じ処理です。呼び出すたびに全文を再分割します。ループ前に個数を保存し、大量の繰り返し解析では分割済みフィールドを配列に保持してください。CSV 解析ではなく、引用符で区切りを保護せず、空列も失われます。

#### 1. SplitWords

入力文字列。この文字列だけを解析し、日誌、ファイル、装備、世界を自動で読み取りません。 省略可能な区切り文字列。省略、""、単一スペース " " はタブや改行を含む Unicode 空白全般を意味します。それ以外は完全一致の連続文字列です。"::" は連続する2個のコロンであり、個別のコロンではありません。空の部分は削除し、空でない部分はトリムしません。

String[]

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 関数 `SplitWords`.

#### 2. GetWordCount

省略可能な区切り文字列。省略、""、単一スペース " " はタブや改行を含む Unicode 空白全般を意味します。それ以外は完全一致の連続文字列です。"::" は連続する2個のコロンであり、個別のコロンではありません。空の部分は削除し、空でない部分はトリムしません。

Integer：空でない部分の個数。空入力や区切りだけなら 0。Boolean ではなく個数で、2 も有効です。count > 0 または必要な個数で比較してください。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 関数 `GetWordCount`.




## 使用例

### UO.GetWordCount — 1

```vb
# UO.GetWordCount — 1
#
# 空でないフィールドを数えます。座標の個数確認や一覧ループの範囲決定に使えます。
#
# Integer：空でない部分の個数。空入力や区切りだけなら 0。Boolean ではなく個数で、2 も有効です。count > 0 または必要な個数で比較してください。

SUB Main()
    # HasPoint は "1445 1690 0"
    # に対して数値の3語を要求し、合えば1、それ以外は0を返します。形式だけを検査し、マップ、座標範囲、通行可能性は検査しません。GetWordCount は3、Boolean
    # は補助関数の結果です。
    # HasPoint は IsNumeric が受け付ける場合のある NaN と無限大も拒否します。有限の小数は許容するため、移動前に整数のゲーム座標を別途確認します。

    RETURN HasPoint("1445 1690 0")
END SUB

SUB HasPoint(text)
    IF UO.GetWordCount(text) <> 3 THEN
        RETURN 0
    END IF
    VAR i = 0
    WHILE i < 3
        IF NOT IsNumeric(UO.GetWord(text, i)) THEN
            RETURN 0
        END IF
        VAR value = CStr(CDbl(UO.GetWord(text, i)))
        IF value = "NaN" OR value = "Infinity" OR value = "-Infinity" THEN
            RETURN 0
        END IF
        i = i + 1
    WEND
    RETURN 1
END SUB
```

**パラメーターと実行の説明:**

- HasPoint は "1445 1690 0" に対して数値の3語を要求し、合えば1、それ以外は0を返します。形式だけを検査し、マップ、座標範囲、通行可能性は検査しません。GetWordCount は3、Boolean は補助関数の結果です。
- HasPoint は IsNumeric が受け付ける場合のある NaN と無限大も拒否します。有限の小数は許容するため、移動前に整数のゲーム座標を別途確認します。

### UO.GetWordCount — 2

```vb
# UO.GetWordCount — 2
#
# 空でないフィールドを数えます。座標の個数確認や一覧ループの範囲決定に使えます。
#
# Integer：空でない部分の個数。空入力や区切りだけなら 0。Boolean ではなく個数で、2 も有効です。count > 0 または必要な個数で比較してください。

SUB Main()
    # JoinPriorities は "mage||tank|archer|" の空でない3要素を一度だけ数え、0..2を巡回して "mage > tank > archer"
    # を返します。先頭、末尾、連続した | は追加優先項目になりません。

    RETURN JoinPriorities("mage||tank|archer|")
END SUB

SUB JoinPriorities(names)
    VAR count = UO.GetWordCount(names, "|")
    VAR i = 0
    VAR result = ""
    WHILE i < count
        IF i > 0 THEN
            result = result + " > "
        END IF
        result = result + UO.GetWord(names, i, "|")
        i = i + 1
    WEND
    RETURN result
END SUB
```

**パラメーターと実行の説明:**

- JoinPriorities は "mage||tank|archer|" の空でない3要素を一度だけ数え、0..2を巡回して "mage > tank > archer" を返します。先頭、末尾、連続した | は追加優先項目になりません。

### UO.GetWordCount — 3

```vb
# UO.GetWordCount — 3
#
# 空でないフィールドを数えます。座標の個数確認や一覧ループの範囲決定に使えます。
#
# Integer：空でない部分の個数。空入力や区切りだけなら 0。Boolean ではなく個数で、2 も有効です。count > 0 または必要な個数で比較してください。

SUB Main()
    # CountPlaces は "Britain::Bank:west::" を受け取ります。:: で2フィールドとなり末尾の空は削除され、結果2。Bank:west 内の単独 :
    # は区切りません。独自設定形式の例で、組み込みの都市一覧ではありません。

    RETURN CountPlaces("Britain::Bank:west::")
END SUB

SUB CountPlaces(text)
    RETURN UO.GetWordCount(text, "::")
END SUB
```

**パラメーターと実行の説明:**

- CountPlaces は "Britain::Bank:west::" を受け取ります。:: で2フィールドとなり末尾の空は削除され、結果2。Bank:west 内の単独 : は区切りません。独自設定形式の例で、組み込みの都市一覧ではありません。

---

[ru](API-UO-GetWordCount) · [en](API-UO-GetWordCount-en) · [uk](API-UO-GetWordCount-uk) · [de](API-UO-GetWordCount-de) · [fr](API-UO-GetWordCount-fr) · [it](API-UO-GetWordCount-it) · [es](API-UO-GetWordCount-es) · [zh-tw](API-UO-GetWordCount-zh-tw) · [ja](API-UO-GetWordCount-ja) · [ko](API-UO-GetWordCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
