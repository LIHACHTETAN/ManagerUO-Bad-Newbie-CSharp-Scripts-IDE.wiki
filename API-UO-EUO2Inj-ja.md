# UO.EUO2Inj

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

基数 26 のリテラル表記 EasyUO を A=0 でデコードします。

## 正確な構文

```text
UO.EUO2Inj(easyValue:Any) -> String
```

## パラメーター

- `easyValue` — 文字列/値 EasyUO。文字は大文字に変換されます。文字以外の文字はスキップされます。

## 戻り値

String — 結果の serial の hex 文字列 Injection。

## 動作

- value=value*26+(letter-A)を順次計算します。 uint アキュムレータは unchecked を実行するため、オーバーフローは 32 ビットをラップアラウンドします。空の文字列と文字のない文字列は 0 になります。世界中のオブジェクトを検索しません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. EUO2Inj

文字表記 EasyUO を、A=0 でベース 26 にデコードします。 value=value*26+(letter-A)を順次計算します。 uint アキュムレータは unchecked を実行するため、オーバーフローは 32 ビットにラップされます。空の文字列と文字のない文字列は 0 になります。世界中のオブジェクトを検索しません。

```csharp
public string EUO2Inj(InjectionValue easyValue)
        {
            uint value = 0;
            foreach (char c in easyValue.ToString().ToUpperInvariant())
            {
                if (c < 'A' || c > 'Z')
                    continue;
                value = unchecked(value * 26 + (uint)(c - 'A'));
            }
            return NumberConversions.ToHex(unchecked((int)value));
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `EUO2Inj`.

外部コマンドの結果: String - 受信した serial の hex-string Injection。


## 使用例

### 単一文字の値

```vb
# 単一文字の値
#
# 基数 26 のリテラル表記 EasyUO を A=0 でデコードします。
#
# String — 結果の serial の hex 文字列 Injection。

SUB Main()
    # B は数値 1 をエンコードします。

    # B は数値 1 をエンコードします。
    VAR value = UO.EUO2Inj('B')
    UO.Print(CStr(value))
END SUB
```

**パラメーターと実行の説明:**

- B は数値 1 をエンコードします。

### 文字以外の文字

```vb
# 文字以外の文字
#
# 基数 26 のリテラル表記 EasyUO を A=0 でデコードします。
#
# String — 結果の serial の hex 文字列 Injection。

SUB Main()
    # 大文字と小文字は重要ではありません。ハイフンと感嘆符は省略されます。

    # 大文字と小文字は重要ではありません。ハイフンと感嘆符は省略されます。
    VAR value = UO.EUO2Inj('b-!')
    UO.Print(CStr(value))
END SUB
```

**パラメーターと実行の説明:**

- 大文字と小文字は重要ではありません。ハイフンと感嘆符は省略されます。

### 空のエントリ

```vb
# 空のエントリ
#
# 基数 26 のリテラル表記 EasyUO を A=0 でデコードします。
#
# String — 結果の serial の hex 文字列 Injection。

SUB Main()
    # A はゼロをエンコードします。結果は、オブジェクトが見つかったことを示しません。

    # A はゼロをエンコードします。結果は、オブジェクトが見つかったことを示しません。
    VAR value = UO.EUO2Inj('A')
    UO.Print(CStr(value))
END SUB
```

**パラメーターと実行の説明:**

- A はゼロをエンコードします。結果は、オブジェクトが見つかったことを示しません。

---

[ru](API-UO-EUO2Inj) · [en](API-UO-EUO2Inj-en) · [uk](API-UO-EUO2Inj-uk) · [de](API-UO-EUO2Inj-de) · [fr](API-UO-EUO2Inj-fr) · [it](API-UO-EUO2Inj-it) · [es](API-UO-EUO2Inj-es) · [zh-tw](API-UO-EUO2Inj-zh-tw) · [ja](API-UO-EUO2Inj-ja) · [ko](API-UO-EUO2Inj-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
