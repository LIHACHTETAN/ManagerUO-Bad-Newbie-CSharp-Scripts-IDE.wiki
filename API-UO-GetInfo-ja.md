# UO.GetInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

正確なセレクター character のキャラクター名のみを返します。

## 正確な構文

```text
UO.GetInfo(arg:String) -> String
```

## パラメーター

- `arg` — String。大文字と小文字を区別する正確な値 character は、GetName("self") を呼び出します。他の値は認識されません。

## 戻り値

String - character のキャラクターの名前。他のすべての引数には文字列リテラル UNKNOWN。文字がない場合、名前は空でも構いません。

## 動作

- StringComparison.Ordinal の比較では大文字と小文字が区別されます。セレクタ character のみがサポートされています。このコマンドはネットワーク要求を行いません。ローカルの文字モデルから名前を読み取ります。ウィンドウ FillInfoWindow は個別に制御されます。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. GetInfo

正確なセレクター character のキャラクター名のみを返します。 StringComparison.Ordinal の比較では大文字と小文字が区別されます。 character セレクターのみがサポートされています。このコマンドはネットワーク要求を行いません。ローカルの文字モデルから名前を読み取ります。 FillInfoWindow ウィンドウは個別に制御されます。

```csharp
private string GetInfo(string arg)
        {
            if (arg.Equals("character", StringComparison.Ordinal))
                return GetName("self");

            return "UNKNOWN";
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetInfo`.

外部コマンドの結果: String - character のキャラクターの名前。他のすべての引数には文字列リテラル UNKNOWN。文字がない場合、名前は空でも構いません。


## 使用例

### キャラクター名

```vb
# キャラクター名
#
# 正確なセレクター character のキャラクター名のみを返します。
#
# String - character のキャラクターの名前。他のすべての引数には文字列リテラル UNKNOWN。文字がない場合、名前は空でも構いません。

SUB Main()
    # 正確なリテラル character は self となります。

    # 正確なリテラル character は self となります。
    VAR name = UO.GetInfo('character')
    UO.Print(name)
END SUB
```

**パラメーターと実行の説明:**

- 正確なリテラル character は self となります。

### 異なるレジスタ

```vb
# 異なるレジスタ
#
# 正確なセレクター character のキャラクター名のみを返します。
#
# String - character のキャラクターの名前。他のすべての引数には文字列リテラル UNKNOWN。文字がない場合、名前は空でも構いません。

SUB Main()
    # Character は一致しないため、UNKNOWN を返します。

    # Character は一致しないため、UNKNOWN を返します。
    VAR value = UO.GetInfo('Character')
    UO.Print(value)
END SUB
```

**パラメーターと実行の説明:**

- Character は一致しないため、UNKNOWN を返します。

### 不明なセレクター

```vb
# 不明なセレクター
#
# 正確なセレクター character のキャラクター名のみを返します。
#
# String - character のキャラクターの名前。他のすべての引数には文字列リテラル UNKNOWN。文字がない場合、名前は空でも構いません。

SUB Main()
    # profile はこの実装ではサポートされていません。

    # profile はこの実装ではサポートされていません。
    VAR value = UO.GetInfo('profile')
    UO.Print(value)
END SUB
```

**パラメーターと実行の説明:**

- profile はこの実装ではサポートされていません。

---

[ru](API-UO-GetInfo) · [en](API-UO-GetInfo-en) · [uk](API-UO-GetInfo-uk) · [de](API-UO-GetInfo-de) · [fr](API-UO-GetInfo-fr) · [it](API-UO-GetInfo-it) · [es](API-UO-GetInfo-es) · [zh-tw](API-UO-GetInfo-zh-tw) · [ja](API-UO-GetInfo-ja) · [ko](API-UO-GetInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
