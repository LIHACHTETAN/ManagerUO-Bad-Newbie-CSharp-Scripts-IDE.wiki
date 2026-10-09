# UO.ScanInt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

位置から始まる文字列内の最初の符号付き decimal/hex 番号を検索します。

## 正確な構文

```text
UO.ScanInt(textValue:Any, startValue:Any) -> Integer
```

## パラメーター

- `textValue` — ToString 経由でテキストメッセージを送信します。正規表現 [-+]?(?:0[xX][0-9A-Fa-f]+|\d+) の最初の一致を検索します。
- `startValue` — Integer、ゼロ位置 UTF-16。限定 0..text.Length;からのインデックスではありません 1.

## 戻り値

Integer は、最初に認識された 32 ビット番号です。一致するものがないか、番号が適合しません - 0;真のゼロも 0 になります。

## 動作

- Regex.Match は Substring(start) に適用されます。最初の一致で TryStr2Int を変換できなかった場合、次の番号は検索されません。 .5 などの小数部分は数値トークンには含まれません。
- 負の start は 0 になり、行末を超える start は text.Length になり、結果は 0 になります。元の行は変わりません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ScanInt

位置から始まる文字列内の最初の符号付き decimal/hex 番号を検索します。

Regex.Match は Substring(start) に適用されます。最初の一致で TryStr2Int を変換できなかった場合、次の番号は検索されません。 .5 などの小数部分は数値トークンには含まれません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ScanInt`.

#### 2. TryStr2Int

Regex.Match は Substring(start) に適用されます。最初の一致で TryStr2Int を変換できなかった場合、次の番号は検索されません。 .5 などの小数部分は数値トークンには含まれません。

Integer は、最初に認識された 32 ビット番号です。一致するものがないか、番号が適合しません - 0;真のゼロも 0 になります。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; 機能 `TryStr2Int`.

負の start は 0 になり、行末を超える start は text.Length になり、結果は 0 になります。元の行は変わりません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 位置から始まる文字列内の最初の符号付き decimal/hex 番号を検索します。
#
# Integer は、最初に認識された 32 ビット番号です。一致するものがないか、番号が適合しません - 0;
# 真のゼロも 0 になります。

Sub Main()
    # 位置から始まる文字列内の最初の符号付き decimal/hex 番号を検索します。

    # 位置から始まる文字列内の最初の符号付き decimal/hex 番号を検索します。
    UO.Print(UO.ScanInt("gold=123", 0))
End Sub
```

**パラメーターと実行の説明:**

- 位置から始まる文字列内の最初の符号付き decimal/hex 番号を検索します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 位置から始まる文字列内の最初の符号付き decimal/hex 番号を検索します。
#
# Integer は、最初に認識された 32 ビット番号です。一致するものがないか、番号が適合しません - 0;
# 真のゼロも 0 になります。

Sub Main()
    # Regex.Match は Substring(start) に適用されます。最初の一致が変換できなかった場合
    # TryStr2Int、以下の番号は検索されません。 .5 などの小数部分は数値トークンには含まれません。

    # Regex.Match は Substring(start) に適用されます。最初の一致で TryStr2Int を変換できなかった場合、次の番号は検索されません。 .5 などの小数部分は数値トークンには含まれません。
    UO.Print(UO.ScanInt("-7 0xFF", 3))
End Sub
```

**パラメーターと実行の説明:**

- Regex.Match は Substring(start) に適用されます。最初の一致で TryStr2Int を変換できなかった場合、次の番号は検索されません。 .5 などの小数部分は数値トークンには含まれません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 位置から始まる文字列内の最初の符号付き decimal/hex 番号を検索します。
#
# Integer は、最初に認識された 32 ビット番号です。一致するものがないか、番号が適合しません - 0;
# 真のゼロも 0 になります。

Sub Main()
    # 負の start は 0 になり、行末を超える start は text.Length になり、結果は 0 になります。オリジナル
    # ラインは変わらない。

    # 負の start は 0 になり、行末を超える start は text.Length になり、結果は 0 になります。元の行は変わりません。
    Dim text = "count=0x20"
    Dim amount = UO.ScanInt(text, 6)
    UO.Print(amount)
End Sub
```

**パラメーターと実行の説明:**

- 負の start は 0 になり、行末を超える start は text.Length になり、結果は 0 になります。元の行は変わりません。

---

[ru](API-UO-ScanInt) · [en](API-UO-ScanInt-en) · [uk](API-UO-ScanInt-uk) · [de](API-UO-ScanInt-de) · [fr](API-UO-ScanInt-fr) · [it](API-UO-ScanInt-it) · [es](API-UO-ScanInt-es) · [zh-tw](API-UO-ScanInt-zh-tw) · [ja](API-UO-ScanInt-ja) · [ko](API-UO-ScanInt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
