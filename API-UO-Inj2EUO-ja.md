# UO.Inj2EUO

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

32 ビット数値 serial を文字 A..Z でエンコードし、EasyUO にします。

## 正確な構文

```text
UO.Inj2EUO(serialValue:Any) -> String
```

## パラメーター

- `serialValue` — NumberConversions.ToInt、次に unsigned uint までの番号をビットを保持します。エイリアスの場合は、まず GetSerial/Hex2Int を取得します。

## 戻り値

String - 通常の基本数字 26 (A=0..Z=25)。ゼロは "A" になります。これは hex またはオブジェクト名ではありません。

## 動作

- このアルゴリズムは、文字 A + value % 26 を左側に挿入し、uint を 26 で除算してゼロにします。これはプロジェクト独自の変換であり、Excel A1 列番号ではありません。
- EUO2Inj は、hex 文字列への逆変換を実行します。エンコードではオブジェクトが作成されず、クライアントからオブジェクトが要求されません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. Inj2EUO

32 ビット数値 serial を文字 A..Z でエンコードし、EasyUO にします。

このアルゴリズムは、文字 A + value % 26 を左側に挿入し、uint を 26 で除算してゼロにします。これはプロジェクト独自の変換であり、Excel A1 列番号ではありません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Inj2EUO`.

#### 2. EUO2Inj

このアルゴリズムは、文字 A + value % 26 を左側に挿入し、uint を 26 で除算してゼロにします。これはプロジェクト独自の変換であり、Excel A1 列番号ではありません。

String - 通常の基本数字 26 (A=0..Z=25)。ゼロは "A" になります。これは hex またはオブジェクト名ではありません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `EUO2Inj`.

EUO2Inj は、hex 文字列への逆変換を実行します。エンコードではオブジェクトが作成されず、クライアントからオブジェクトが要求されません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 32 ビット数値 serial を文字 A..Z でエンコードし、EasyUO にします。
#
# String - 通常の基本数字 26 (A=0..Z=25)。ゼロは "A" になります。これは hex またはオブジェクト名ではありません。

Sub Main()
    # 32 ビット数値 serial を文字 A..Z でエンコードし、EasyUO にします。

    # 32 ビット数値 serial を文字 A..Z でエンコードし、EasyUO にします。
    UO.Print(UO.Inj2EUO(0))
End Sub
```

**パラメーターと実行の説明:**

- 32 ビット数値 serial を文字 A..Z でエンコードし、EasyUO にします。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 32 ビット数値 serial を文字 A..Z でエンコードし、EasyUO にします。
#
# String - 通常の基本数字 26 (A=0..Z=25)。ゼロは "A" になります。これは hex またはオブジェクト名ではありません。

Sub Main()
    # アルゴリズムは、文字 A + value % 26 を左側に挿入し、uint を 26 で除算してゼロにします。これはあなた自身のものです
    # Excel A1 列番号ではなく、プロジェクト変換です。

    # このアルゴリズムは、文字 A + value % 26 を左側に挿入し、uint を 26 で除算してゼロにします。これはプロジェクト独自の変換であり、Excel A1 列番号ではありません。
    UO.Print(UO.Inj2EUO(26))
    UO.Print(UO.Inj2EUO(25))
End Sub
```

**パラメーターと実行の説明:**

- このアルゴリズムは、文字 A + value % 26 を左側に挿入し、uint を 26 で除算してゼロにします。これはプロジェクト独自の変換であり、Excel A1 列番号ではありません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 32 ビット数値 serial を文字 A..Z でエンコードし、EasyUO にします。
#
# String - 通常の基本数字 26 (A=0..Z=25)。ゼロは "A" になります。これは hex またはオブジェクト名ではありません。

Sub Main()
    # EUO2Inj は、hex 文字列への逆変換を実行します。コーディングではオブジェクトは作成されません。
    # クライアントからリクエストされます。

    # EUO2Inj は、hex 文字列への逆変換を実行します。エンコードではオブジェクトが作成されず、クライアントからオブジェクトが要求されません。
    Dim value = UO.Hex2Int("0x40001234")
    Dim encoded = UO.Inj2EUO(value)
    UO.Print(encoded)
    UO.Print(UO.EUO2Inj(encoded))
End Sub
```

**パラメーターと実行の説明:**

- EUO2Inj は、hex 文字列への逆変換を実行します。エンコードではオブジェクトが作成されず、クライアントからオブジェクトが要求されません。

---

[ru](API-UO-Inj2EUO) · [en](API-UO-Inj2EUO-en) · [uk](API-UO-Inj2EUO-uk) · [de](API-UO-Inj2EUO-de) · [fr](API-UO-Inj2EUO-fr) · [it](API-UO-Inj2EUO-it) · [es](API-UO-Inj2EUO-es) · [zh-tw](API-UO-Inj2EUO-zh-tw) · [ja](API-UO-Inj2EUO-ja) · [ko](API-UO-Inj2EUO-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
