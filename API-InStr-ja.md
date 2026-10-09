# InStr

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

文字列の最初の出現位置を探します。設定名と値の区切りや、読み取り済みメッセージ内の語に使えます。

## 正確な構文

```text
InStr(start:Integer, value:String, search:String) -> Integer
InStr(value:String, search:String) -> Integer
```

## パラメーター

- `value` — 設定や読み取り済み日誌行などの入力文字列。関数自体は日誌を読みません。
- `search` — 検索する部分文字列で "" も使えます。大小文字を無視するなら先に両文字列へ LCase を適用できます。関数のモードではありません。
- `start` — InStr(start,value,search) の省略可能な先頭引数。1始まりでその位置を含みます。省略または start <= 1 は先頭。start > Len(value)+1 は0です。

## 戻り値

Integer：1始まりの最初の一致位置、なければ0。空検索は選んだ位置に一致し、Len(value)+1 も含みます。位置であり Boolean ではなく、5 は True（1）と等しくありません。result > 0 を確認します。

## 動作

- ローカル文字列処理で、パケットやゲーム動作はなく入力も変えません。位置と長さは UTF-16 単位です。emoji は2単位の場合があり、UTF-8 バイト数や表示文字数ではありません。大文字小文字を区別する完全一致検索で、追加比較モードや正規表現引数はありません。
- [InStr](API-InStr-ja) · [InStrRev](API-InStrRev-ja) · [mid](API-mid-ja)

### 内部関数：呼び出しから結果まで

ローカル文字列処理で、パケットやゲーム動作はなく入力も変えません。位置と長さは UTF-16 単位です。emoji は2単位の場合があり、UTF-8 バイト数や表示文字数ではありません。大文字小文字を区別する完全一致検索で、追加比較モードや正規表現引数はありません。

#### 1. BasicInStr

設定や読み取り済み日誌行などの入力文字列。関数自体は日誌を読みません。 検索する部分文字列で "" も使えます。大小文字を無視するなら先に両文字列へ LCase を適用できます。関数のモードではありません。 InStr(start,value,search) の省略可能な先頭引数。1始まりでその位置を含みます。省略または start <= 1 は先頭。start > Len(value)+1 は0です。

Integer：1始まりの最初の一致位置、なければ0。空検索は選んだ位置に一致し、Len(value)+1 も含みます。位置であり Boolean ではなく、5 は True（1）と等しくありません。result > 0 を確認します。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 関数 `BasicInStr`.




## 使用例

### InStr — 1

```vb
# InStr — 1
#
# 文字列の最初の出現位置を探します。設定名と値の区切りや、読み取り済みメッセージ内の語に使えます。
#
# Integer：1始まりの最初の一致位置、なければ0。空検索は選んだ位置に一致し、Len(value)+1 も含みます。位置であり Boolean ではなく、5 は
# True（1）と等しくありません。result > 0 を確認します。

SUB Main()
    # ReadSetting は "loot=gold" を受け取ります。InStr は = を5で検出し、p < 2 なら = 不在や空の名前を拒否。Mid(text,p+1) は位置6から
    # gold を返します。空値は可能で設定を保存しません。

    RETURN ReadSetting("loot=gold")
END SUB

SUB ReadSetting(text)
    VAR p = InStr(text, "=")
    IF p < 2 THEN
        RETURN ""
    END IF
    RETURN Mid(text, p + 1)
END SUB
```

**パラメーターと実行の説明:**

- ReadSetting は "loot=gold" を受け取ります。InStr は = を5で検出し、p < 2 なら = 不在や空の名前を拒否。Mid(text,p+1) は位置6から gold を返します。空値は可能で設定を保存しません。

### InStr — 2

```vb
# InStr — 2
#
# 文字列の最初の出現位置を探します。設定名と値の区切りや、読み取り済みメッセージ内の語に使えます。
#
# Integer：1始まりの最初の一致位置、なければ0。空検索は選んだ位置に一致し、Len(value)+1 も含みます。位置であり Boolean ではなく、5 は
# True（1）と等しくありません。result > 0 を確認します。

SUB Main()
    # CountMatches は text="aaaa"、needle="aa" に対し重ならない2件を返します。次は p + Len(needle) から検索。空 needle
    # は停止しないループを防ぐため0、該当なしも0です。

    RETURN CountMatches("aaaa", "aa")
END SUB

SUB CountMatches(text, needle)
    IF Len(needle) = 0 THEN
        RETURN 0
    END IF
    VAR start = 1
    VAR count = 0
    WHILE start <= Len(text)
        VAR p = InStr(start, text, needle)
        IF p = 0 THEN
            RETURN count
        END IF
        count = count + 1
        start = p + Len(needle)
    WEND
    RETURN count
END SUB
```

**パラメーターと実行の説明:**

- CountMatches は text="aaaa"、needle="aa" に対し重ならない2件を返します。次は p + Len(needle) から検索。空 needle は停止しないループを防ぐため0、該当なしも0です。

### InStr — 3

```vb
# InStr — 3
#
# 文字列の最初の出現位置を探します。設定名と値の区切りや、読み取り済みメッセージ内の語に使えます。
#
# Integer：1始まりの最初の一致位置、なければ0。空検索は選んだ位置に一致し、Len(value)+1 も含みます。位置であり Boolean ではなく、5 は
# True（1）と等しくありません。result > 0 を確認します。

SUB Main()
    # MentionsBackpack は読み取り済み "You put logs in your backpack." を受けます。LCase 後の backpack 位置 > 0
    # で補助関数は1。移動成功の証明ではなく、同じ語を含む否定メッセージも一致します。他の言語では検索語を変えます。

    RETURN MentionsBackpack("You put logs in your backpack.")
END SUB

SUB MentionsBackpack(text)
    RETURN InStr(LCase(text), "backpack") > 0
END SUB
```

**パラメーターと実行の説明:**

- MentionsBackpack は読み取り済み "You put logs in your backpack." を受けます。LCase 後の backpack 位置 > 0 で補助関数は1。移動成功の証明ではなく、同じ語を含む否定メッセージも一致します。他の言語では検索語を変えます。

---

[ru](API-InStr) · [en](API-InStr-en) · [uk](API-InStr-uk) · [de](API-InStr-de) · [fr](API-InStr-fr) · [it](API-InStr-it) · [es](API-InStr-es) · [zh-tw](API-InStr-zh-tw) · [ja](API-InStr-ja) · [ko](API-InStr-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
