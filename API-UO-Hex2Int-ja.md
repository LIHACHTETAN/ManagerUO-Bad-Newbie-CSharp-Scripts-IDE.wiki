# UO.Hex2Int

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

数値または数値テキストを Integer に変換します。

## 正確な構文

```text
UO.Hex2Int(value:Any) -> Integer
```

## パラメーター

- `value` — Integer、Decimal、decimal-テキスト、または hex-テキスト (0x 付き)。端と記号の周囲にスペースを入れることは許可されます。ここではエイリアス文字列 "self"/"lasttarget" は許可されません。

## 戻り値

Integer と 32 ビット。 hex 0xFFFFFFFF は -1 になります。 Decimal は範囲チェックでゼロに切り捨てられます。 NumberConversions.ToInt の Array と Unit は 0 になります。

## 動作

- 名前に反して、10 進数のテキストが受け入れられます。無効なテキストは FormatException、サポートされていないタイプ - InvalidCastException を与えます。オーバーフロー Decimal - 変換エラー。
- 逆フォーマット - UO.Int2Hex。変換はオブジェクトの存在を証明するものではありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. Hex2Int

数値または数値テキストを Integer に変換します。

名前に反して、10 進数のテキストが受け入れられます。無効なテキストは FormatException、サポートされていないタイプ - InvalidCastException を与えます。オーバーフロー Decimal - 変換エラー。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Hex2Int`.

#### 2. ToInt

名前に反して、10 進数のテキストが受け入れられます。無効なテキストは FormatException、サポートされていないタイプ - InvalidCastException を与えます。オーバーフロー Decimal - 変換エラー。

逆フォーマット - UO.Int2Hex。変換はオブジェクトの存在を証明するものではありません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; 機能 `ToInt`.

#### 3. TryStr2Int

逆フォーマット - UO.Int2Hex。変換はオブジェクトの存在を証明するものではありません。

Integer と 32 ビット。 hex 0xFFFFFFFF は -1 になります。 Decimal は範囲チェックでゼロに切り捨てられます。 NumberConversions.ToInt の Array と Unit は 0 になります。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; 機能 `TryStr2Int`.

逆フォーマット - UO.Int2Hex。変換はオブジェクトの存在を証明するものではありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 数値または数値テキストを Integer に変換します。
#
# Integer と 32 ビット。 hex 0xFFFFFFFF は -1 を与えます。 Decimal は範囲チェックでゼロに切り捨てられます。
# NumberConversions.ToInt の Array と Unit は 0 になります。

Sub Main()
    # 数値または数値テキストを Integer に変換します。

    # 数値または数値テキストを Integer に変換します。
    UO.Print(UO.Hex2Int("0x40001234"))
End Sub
```

**パラメーターと実行の説明:**

- 数値または数値テキストを Integer に変換します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 数値または数値テキストを Integer に変換します。
#
# Integer と 32 ビット。 hex 0xFFFFFFFF は -1 を与えます。 Decimal は範囲チェックでゼロに切り捨てられます。
# NumberConversions.ToInt の Array と Unit は 0 になります。

Sub Main()
    # 名前に反して、10 進数のテキストが受け入れられます。間違ったテキストでは FormatException が表示されます。
    # サポートされていないタイプ - InvalidCastException;オーバーフロー Decimal - 変換エラー。

    # 名前に反して、10 進数のテキストが受け入れられます。無効なテキストは FormatException、サポートされていないタイプ - InvalidCastException を与えます。オーバーフロー Decimal - 変換エラー。
    UO.Print(UO.Hex2Int("255"))
    UO.Print(UO.Hex2Int("0xFFFFFFFF"))
End Sub
```

**パラメーターと実行の説明:**

- 名前に反して、10 進数のテキストが受け入れられます。無効なテキストは FormatException、サポートされていないタイプ - InvalidCastException を与えます。オーバーフロー Decimal - 変換エラー。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 数値または数値テキストを Integer に変換します。
#
# Integer と 32 ビット。 hex 0xFFFFFFFF は -1 を与えます。 Decimal は範囲チェックでゼロに切り捨てられます。
# NumberConversions.ToInt の Array と Unit は 0 になります。

Sub Main()
    # 逆フォーマット - UO.Int2Hex。変換はオブジェクトの存在を証明するものではありません。

    # 逆フォーマット - UO.Int2Hex。変換はオブジェクトの存在を証明するものではありません。
    Dim number = UO.Hex2Int("0x000000FF")
    UO.Print(UO.Int2Hex(number))
End Sub
```

**パラメーターと実行の説明:**

- 逆フォーマット - UO.Int2Hex。変換はオブジェクトの存在を証明するものではありません。

---

[ru](API-UO-Hex2Int) · [en](API-UO-Hex2Int-en) · [uk](API-UO-Hex2Int-uk) · [de](API-UO-Hex2Int-de) · [fr](API-UO-Hex2Int-fr) · [it](API-UO-Hex2Int-it) · [es](API-UO-Hex2Int-es) · [zh-tw](API-UO-Hex2Int-zh-tw) · [ja](API-UO-Hex2Int-ja) · [ko](API-UO-Hex2Int-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
