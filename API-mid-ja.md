# mid

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

設定値や記録のフィールドなど、文字列の一部を取り出します。このエンジンの2形式は索引の基点が異なります。

## 正確な構文

```text
mid(str:String, start:Integer, length:Integer) -> String
mid(value:String, start:Integer) -> String
```

## パラメーター

- `value` — 設定や読み取り済み日誌行などの入力文字列。関数自体は日誌を読みません。
- `str` — 設定や読み取り済み日誌行などの入力文字列。関数自体は日誌を読みません。
- `start` — Mid(value,start) は1始まりで start <= 1 は先頭。Mid(str,start,length) は0始まりで負の start は ""。第3引数を省く際は索引も調整してください。
- `length` — 3引数形式のみ：最大 UTF-16 単位数。length <= 0 は ""、長すぎる指定は残りまで。2引数形式は残り全部です。

## 戻り値

String：選んだ文字列、終端より後は ""。Mid("abc",2) = "bc"、Mid("abc",2,1) = "c"。InStr の位置 p の文字を含めるなら Mid(text,p) または Mid(text,p-1,length)。後ろからなら Mid(text,p+1) または Mid(text,p,length)。

## 動作

- ローカル文字列処理で、パケットやゲーム動作はなく入力も変えません。位置と長さは UTF-16 単位です。emoji は2単位の場合があり、UTF-8 バイト数や表示文字数ではありません。大文字小文字を区別する完全一致検索で、追加比較モードや正規表現引数はありません。
- [InStr](API-InStr-ja) · [InStrRev](API-InStrRev-ja) · [mid](API-mid-ja)

### 内部関数：呼び出しから結果まで

ローカル文字列処理で、パケットやゲーム動作はなく入力も変えません。位置と長さは UTF-16 単位です。emoji は2単位の場合があり、UTF-8 バイト数や表示文字数ではありません。大文字小文字を区別する完全一致検索で、追加比較モードや正規表現引数はありません。

#### 1. BasicMid

設定や読み取り済み日誌行などの入力文字列。関数自体は日誌を読みません。 Mid(value,start) は1始まりで start <= 1 は先頭。Mid(str,start,length) は0始まりで負の start は ""。第3引数を省く際は索引も調整してください。

String：選んだ文字列、終端より後は ""。Mid("abc",2) = "bc"、Mid("abc",2,1) = "c"。InStr の位置 p の文字を含めるなら Mid(text,p) または Mid(text,p-1,length)。後ろからなら Mid(text,p+1) または Mid(text,p,length)。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 関数 `BasicMid`.

#### 2. Mid

Mid(value,start) は1始まりで start <= 1 は先頭。Mid(str,start,length) は0始まりで負の start は ""。第3引数を省く際は索引も調整してください。 3引数形式のみ：最大 UTF-16 単位数。length <= 0 は ""、長すぎる指定は残りまで。2引数形式は残り全部です。

String：選んだ文字列、終端より後は ""。Mid("abc",2) = "bc"、Mid("abc",2,1) = "c"。InStr の位置 p の文字を含めるなら Mid(text,p) または Mid(text,p-1,length)。後ろからなら Mid(text,p+1) または Mid(text,p,length)。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InternalSubrutines.cs`; 関数 `Mid`.




## 使用例

### mid — 1

```vb
# mid — 1
#
# 設定値や記録のフィールドなど、文字列の一部を取り出します。このエンジンの2形式は索引の基点が異なります。
#
# String：選んだ文字列、終端より後は ""。Mid("abc",2) = "bc"、Mid("abc",2,1) = "c"。InStr の位置 p の文字を含めるなら
# Mid(text,p) または Mid(text,p-1,length)。後ろからなら Mid(text,p+1) または Mid(text,p,length)。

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

### mid — 2

```vb
# mid — 2
#
# 設定値や記録のフィールドなど、文字列の一部を取り出します。このエンジンの2形式は索引の基点が異なります。
#
# String：選んだ文字列、終端より後は ""。Mid("abc",2) = "bc"、Mid("abc",2,1) = "c"。InStr の位置 p の文字を含めるなら
# Mid(text,p) または Mid(text,p-1,length)。後ろからなら Mid(text,p+1) または Mid(text,p,length)。

SUB Main()
    # ReadField は "qty=50;next" から = を4、次の ; を7で見つけます。3引数 Mid は0始まりの p=4、つまり = の後から長さ7-4-1=2で
    # "50"。数値変換なし。区切り不在や空の名前は ""。

    RETURN ReadField("qty=50;next")
END SUB

SUB ReadField(text)
    VAR p = InStr(text, "=")
    IF p < 2 THEN
        RETURN ""
    END IF
    VAR finish = InStr(p + 1, text, ";")
    IF finish = 0 THEN
        RETURN ""
    END IF
    RETURN Mid(text, p, finish - p - 1)
END SUB
```

**パラメーターと実行の説明:**

- ReadField は "qty=50;next" から = を4、次の ; を7で見つけます。3引数 Mid は0始まりの p=4、つまり = の後から長さ7-4-1=2で "50"。数値変換なし。区切り不在や空の名前は ""。

### mid — 3

```vb
# mid — 3
#
# 設定値や記録のフィールドなど、文字列の一部を取り出します。このエンジンの2形式は索引の基点が異なります。
#
# String：選んだ文字列、終端より後は ""。Mid("abc",2) = "bc"、Mid("abc",2,1) = "c"。InStr の位置 p の文字を含めるなら
# Mid(text,p) または Mid(text,p-1,length)。後ろからなら Mid(text,p+1) または Mid(text,p,length)。

SUB Main()
    # UnpackPoint は9単位の固定記録 "144516900" を受けます。0始まりの索引0,4,8と長さ4,4,1で X,Y,Z を選び "1445,1690,0"。長さが違えば
    # ""。この例の Z は符号なし1桁で、UO の一般座標形式や数値検査ではありません。

    RETURN UnpackPoint("144516900")
END SUB

SUB UnpackPoint(record)
    IF Len(record) <> 9 THEN
        RETURN ""
    END IF
    VAR x = Mid(record, 0, 4)
    VAR y = Mid(record, 4, 4)
    VAR z = Mid(record, 8, 1)
    RETURN x + "," + y + "," + z
END SUB
```

**パラメーターと実行の説明:**

- UnpackPoint は9単位の固定記録 "144516900" を受けます。0始まりの索引0,4,8と長さ4,4,1で X,Y,Z を選び "1445,1690,0"。長さが違えば ""。この例の Z は符号なし1桁で、UO の一般座標形式や数値検査ではありません。

---

[ru](API-mid) · [en](API-mid-en) · [uk](API-mid-uk) · [de](API-mid-de) · [fr](API-mid-fr) · [it](API-mid-it) · [es](API-mid-es) · [zh-tw](API-mid-zh-tw) · [ja](API-mid-ja) · [ko](API-mid-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
