# UO.Int2Hex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

Integer を hexadecimal serial 文字列としてフォーマットします。

## 正確な構文

```text
UO.Int2Hex(value:Any) -> String
```

## パラメーター

- `value` — Integer または数値/hex テキスト。 Decimal は、オーバーフロー チェックによりゼロに切り捨てられます。オブジェクトのエイリアスが見つかりません。

## 戻り値

String "0xXXXXXXXX": hex の 8 桁、すべての 32 ビット Integer。負の値は 2 の補数で表されます。

## 動作

- NumberConversions.ToInt が変換を行った後、ToHex が X8 形式を使用します。たとえば、-1 は "0xFFFFFFFF" となります。無効な数値テキストを使用するとエラーが発生します。これは、serial の存在をテストするものではありません。
- 数値を表すには変換だけで十分です。オブジェクトの存在は、UO.Exists によって個別にチェックされます。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. Int2Hex

Integer を hexadecimal serial 文字列としてフォーマットします。

NumberConversions.ToInt が変換を行った後、ToHex が X8 形式を使用します。たとえば、-1 は "0xFFFFFFFF" となります。無効な数値テキストを使用するとエラーが発生します。これは、serial の存在をテストするものではありません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Int2Hex`.

#### 2. ToInt

NumberConversions.ToInt が変換を行った後、ToHex が X8 形式を使用します。たとえば、-1 は "0xFFFFFFFF" となります。無効な数値テキストを使用するとエラーが発生します。これは、serial の存在をテストするものではありません。

数値を表すには変換だけで十分です。オブジェクトの存在は、UO.Exists によって個別にチェックされます。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; 機能 `ToInt`.

#### 3. ToHex

数値を表すには変換だけで十分です。オブジェクトの存在は、UO.Exists によって個別にチェックされます。

String "0xXXXXXXXX": hex の 8 桁、すべての 32 ビット Integer。負の値は 2 の補数で表されます。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; 機能 `ToHex`.

数値を表すには変換だけで十分です。オブジェクトの存在は、UO.Exists によって個別にチェックされます。


## 使用例

### 直接電話

```vb
# 直接電話
#
# Integer を hexadecimal serial 文字列としてフォーマットします。
#
# String "0xXXXXXXXX": hex の 8 桁、すべての 32 ビット Integer。負の値を表す
# 追加のコードで。

Sub Main()
    # Integer を hexadecimal serial 文字列としてフォーマットします。

    # Integer を hexadecimal serial 文字列としてフォーマットします。
    UO.Print(UO.Int2Hex(1073746484))
End Sub
```

**パラメーターと実行の説明:**

- Integer を hexadecimal serial 文字列としてフォーマットします。

### 明示的なオプション

```vb
# 明示的なオプション
#
# Integer を hexadecimal serial 文字列としてフォーマットします。
#
# String "0xXXXXXXXX": hex の 8 桁、すべての 32 ビット Integer。負の値を表す
# 追加のコードで。

Sub Main()
    # NumberConversions.ToInt が変換を行うと、ToHex は X8 形式を使用します。たとえば
    # -1 は "0xFFFFFFFF" を与えます。無効な数値テキストを使用するとエラーが発生します。これは存在チェックではありません
    # serial.

    # NumberConversions.ToInt が変換を行った後、ToHex が X8 形式を使用します。たとえば、-1 は "0xFFFFFFFF" となります。無効な数値テキストを使用するとエラーが発生します。これは、serial の存在をテストするものではありません。
    UO.Print(UO.Int2Hex(-1))
End Sub
```

**パラメーターと実行の説明:**

- NumberConversions.ToInt が変換を行った後、ToHex が X8 形式を使用します。たとえば、-1 は "0xFFFFFFFF" となります。無効な数値テキストを使用するとエラーが発生します。これは、serial の存在をテストするものではありません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# Integer を hexadecimal serial 文字列としてフォーマットします。
#
# String "0xXXXXXXXX": hex の 8 桁、すべての 32 ビット Integer。負の値を表す
# 追加のコードで。

Sub Main()
    # 数値を表すには変換だけで十分です。オブジェクトの存在がチェックされます UO.Exists
    # 別に。

    # 数値を表すには変換だけで十分です。オブジェクトの存在は、UO.Exists によって個別にチェックされます。
    Dim encoded = UO.Int2Hex(255)
    UO.Print(encoded)
    UO.Print(UO.Hex2Int(encoded))
End Sub
```

**パラメーターと実行の説明:**

- 数値を表すには変換だけで十分です。オブジェクトの存在は、UO.Exists によって個別にチェックされます。

---

[ru](API-UO-Int2Hex) · [en](API-UO-Int2Hex-en) · [uk](API-UO-Int2Hex-uk) · [de](API-UO-Int2Hex-de) · [fr](API-UO-Int2Hex-fr) · [it](API-UO-Int2Hex-it) · [es](API-UO-Int2Hex-es) · [zh-tw](API-UO-Int2Hex-zh-tw) · [ja](API-UO-Int2Hex-ja) · [ko](API-UO-Int2Hex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
