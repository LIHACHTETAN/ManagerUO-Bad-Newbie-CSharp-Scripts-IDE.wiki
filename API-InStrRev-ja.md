# InStrRev

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

文字列の最後の出現位置を探します。パスとファイル名、拡張子、カテゴリの最後の部分を分けるのに便利です。

## 正確な構文

```text
InStrRev(value:String, search:String) -> Integer
```

## パラメーター

- `value` — 設定や読み取り済み日誌行などの入力文字列。関数自体は日誌を読みません。
- `search` — 検索する部分文字列で "" も使えます。大小文字を無視するなら先に両文字列へ LCase を適用できます。関数のモードではありません。

## 戻り値

Integer：1始まりの最後の一致位置、なければ0。空検索は Len(value)+1、空入力でも1です。2引数のみで別の開始位置はありません。True との等値でなく result > 0 を確認します。

## 動作

- ローカル文字列処理で、パケットやゲーム動作はなく入力も変えません。位置と長さは UTF-16 単位です。emoji は2単位の場合があり、UTF-8 バイト数や表示文字数ではありません。大文字小文字を区別する完全一致検索で、追加比較モードや正規表現引数はありません。
- [InStr](API-InStr-ja) · [InStrRev](API-InStrRev-ja) · [mid](API-mid-ja)

### 内部関数：呼び出しから結果まで

ローカル文字列処理で、パケットやゲーム動作はなく入力も変えません。位置と長さは UTF-16 単位です。emoji は2単位の場合があり、UTF-8 バイト数や表示文字数ではありません。大文字小文字を区別する完全一致検索で、追加比較モードや正規表現引数はありません。

#### 1. BasicInStrRev

設定や読み取り済み日誌行などの入力文字列。関数自体は日誌を読みません。 検索する部分文字列で "" も使えます。大小文字を無視するなら先に両文字列へ LCase を適用できます。関数のモードではありません。

Integer：1始まりの最後の一致位置、なければ0。空検索は Len(value)+1、空入力でも1です。2引数のみで別の開始位置はありません。True との等値でなく result > 0 を確認します。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 関数 `BasicInStrRev`.




## 使用例

### InStrRev — 1

```vb
# InStrRev — 1
#
# 文字列の最後の出現位置を探します。パスとファイル名、拡張子、カテゴリの最後の部分を分けるのに便利です。
#
# Integer：1始まりの最後の一致位置、なければ0。空検索は Len(value)+1、空入力でも1です。2引数のみで別の開始位置はありません。True との等値でなく result >
# 0 を確認します。

SUB Main()
    # FileName は "Scripts/harvest.sc" を受け、最後の / と逆斜線 Chr(92)
    # の位置を比較して後の区切りの次から取得：harvest.sc。区切りなしは全文、末尾が区切りなら ""。ファイルは開きません。

    RETURN FileName("Scripts/harvest.sc")
END SUB

SUB FileName(path)
    VAR p = InStrRev(path, "/")
    VAR other = InStrRev(path, Chr(92))
    IF other > p THEN
        p = other
    END IF
    RETURN Mid(path, p + 1)
END SUB
```

**パラメーターと実行の説明:**

- FileName は "Scripts/harvest.sc" を受け、最後の / と逆斜線 Chr(92) の位置を比較して後の区切りの次から取得：harvest.sc。区切りなしは全文、末尾が区切りなら ""。ファイルは開きません。

### InStrRev — 2

```vb
# InStrRev — 2
#
# 文字列の最後の出現位置を探します。パスとファイル名、拡張子、カテゴリの最後の部分を分けるのに便利です。
#
# Integer：1始まりの最後の一致位置、なければ0。空検索は Len(value)+1、空入力でも1です。2引数のみで別の開始位置はありません。True との等値でなく result >
# 0 を確認します。

SUB Main()
    # FileStem はパスなしの "harvest.logs.sc" を受けます。最後の点で拡張子を分け、harvest.logs
    # を返します。点なしはそのまま、唯一の点が先頭なら幹は空。ファイル名は変更しません。

    RETURN FileStem("harvest.logs.sc")
END SUB

SUB FileStem(name)
    VAR p = InStrRev(name, ".")
    IF p = 0 THEN
        RETURN name
    END IF
    RETURN Left(name, p - 1)
END SUB
```

**パラメーターと実行の説明:**

- FileStem はパスなしの "harvest.logs.sc" を受けます。最後の点で拡張子を分け、harvest.logs を返します。点なしはそのまま、唯一の点が先頭なら幹は空。ファイル名は変更しません。

### InStrRev — 3

```vb
# InStrRev — 3
#
# 文字列の最後の出現位置を探します。パスとファイル名、拡張子、カテゴリの最後の部分を分けるのに便利です。
#
# Integer：1始まりの最後の一致位置、なければ0。空検索は Len(value)+1、空入力でも1です。2引数のみで別の開始位置はありません。True との等値でなく result >
# 0 を確認します。

SUB Main()
    # ParentCategory は "craft/mining/logs" を受けます。最後の / は13、Left(text,p-1) は craft/mining。/ なしなら
    # ""。グループを変更しません。

    RETURN ParentCategory("craft/mining/logs")
END SUB

SUB ParentCategory(text)
    VAR p = InStrRev(text, "/")
    IF p = 0 THEN
        RETURN ""
    END IF
    RETURN Left(text, p - 1)
END SUB
```

**パラメーターと実行の説明:**

- ParentCategory は "craft/mining/logs" を受けます。最後の / は13、Left(text,p-1) は craft/mining。/ なしなら ""。グループを変更しません。

---

[ru](API-InStrRev) · [en](API-InStrRev-en) · [uk](API-InStrRev-uk) · [de](API-InStrRev-de) · [fr](API-InStrRev-fr) · [it](API-InStrRev-it) · [es](API-InStrRev-es) · [zh-tw](API-InStrRev-zh-tw) · [ja](API-InStrRev-ja) · [ko](API-InStrRev-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
