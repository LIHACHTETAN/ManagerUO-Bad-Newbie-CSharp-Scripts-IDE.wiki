# UO.GameServerIPString

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

構成されたサーバーアドレスをクライアントのグローバル設定から読み取ります。

## 正確な構文

```text
UO.GameServerIPString() -> Any
```

## パラメーター

引数はありません。

## 戻り値

String - Settings.GlobalSettings.IP、または値がない場合は空の文字列。

## 動作

- 現在の bridge の GameServerAddress は、グローバル設定 IP を読み取ります。これは DNS/ネットワーク リクエストではなく、実際の peer のアドレスをチェックするものでもありません。マネージャー セッションは独自の接続パラメーターを持つことができます。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

構成されたサーバーアドレスをクライアントのグローバル設定から読み取ります。現在の bridge の GameServerAddress は、グローバル設定 IP を読み取ります。これは DNS/ネットワーク リクエストではなく、実際の peer のアドレスをチェックするものでもありません。マネージャー セッションは独自の接続パラメーターを持つことができます。

```csharp
case "gameserveripstring": return new InjectionValue(bridge.GameServerAddress);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

外部コマンドの結果: String - Settings.GlobalSettings.IP、または値がない場合は空の文字列。


## 使用例

### 読み取りアドレス

```vb
# 読み取りアドレス
#
# 構成されたサーバーアドレスをクライアントのグローバル設定から読み取ります。
#
# String - Settings.GlobalSettings.IP、または値がない場合は空の文字列。

SUB Main()
    # 現在のグローバル設定 IP を返します。

    # 現在のグローバル設定 IP を返します。
    VAR address = UO.GameServerIPString()
    UO.Print(address)
END SUB
```

**パラメーターと実行の説明:**

- 現在のグローバル設定 IP を返します。

### 空のアドレスを確認する

```vb
# 空のアドレスを確認する
#
# 構成されたサーバーアドレスをクライアントのグローバル設定から読み取ります。
#
# String - Settings.GlobalSettings.IP、または値がない場合は空の文字列。

SUB Main()
    # 空白の値は、構成がなく、ネットワーク障害が測定されていないことを示します。

    # 空白の値は、構成がなく、ネットワーク障害が測定されていないことを示します。
    VAR address = UO.GameServerIPString()
    IF Len(address) = 0 THEN
        UO.Print('no configured address')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 空白の値は、構成がなく、ネットワーク障害が測定されていないことを示します。

### 写真を保存

```vb
# 写真を保存
#
# 構成されたサーバーアドレスをクライアントのグローバル設定から読み取ります。
#
# String - Settings.GlobalSettings.IP、または値がない場合は空の文字列。

SUB Main()
    # 変数には、最初の呼び出しで取得した文字列が格納されます。

    # 変数には、最初の呼び出しで取得した文字列が格納されます。
    VAR address = UO.GameServerIPString()
    WAIT(100)
    UO.Print(address)
END SUB
```

**パラメーターと実行の説明:**

- 変数には、最初の呼び出しで取得した文字列が格納されます。

---

[ru](API-UO-GameServerIPString) · [en](API-UO-GameServerIPString-en) · [uk](API-UO-GameServerIPString-uk) · [de](API-UO-GameServerIPString-de) · [fr](API-UO-GameServerIPString-fr) · [it](API-UO-GameServerIPString-it) · [es](API-UO-GameServerIPString-es) · [zh-tw](API-UO-GameServerIPString-zh-tw) · [ja](API-UO-GameServerIPString-ja) · [ko](API-UO-GameServerIPString-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
