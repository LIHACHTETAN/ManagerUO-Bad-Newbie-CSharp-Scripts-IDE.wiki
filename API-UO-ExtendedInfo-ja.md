# UO.ExtendedInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

現在のクライアント接続構成の 4 つのフィールドを返します。

## 正確な構文

```text
UO.ExtendedInfo() -> Any
```

## パラメーター

引数はありません。

## 戻り値

Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String, GameServerPort:Integer].

## 動作

- フィールドの順序は固定されています。 ClientPath および CurrentProfilePath はクライアント パスです。 GameServerAddress および GameServerPort は、グローバル Settings.GlobalSettings.IP/Port を読み取ります。これは設定されたアドレスであり、実際の peer マネージャー セッションをチェックしません。リストにはパスワードが含まれておらず、サーバーに情報の入力を求めるプロンプトも表示されません。プロファイル/接続を選択する前に、値を空白にすることができます。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

現在のクライアント接続構成の 4 つのフィールドを返します。フィールドの順序は固定されています。 ClientPath および CurrentProfilePath はクライアント パスです。 GameServerAddress および GameServerPort は、グローバル Settings.GlobalSettings.IP/Port を読み取ります。これは設定されたアドレスであり、実際の peer マネージャー セッションをチェックしません。リストにはパスワードが含まれておらず、サーバーに情報の入力を求めるプロンプトも表示されません。プロファイル/接続を選択する前に、値を空白にすることができます。

```csharp
case "extendedinfo":
                    return new InjectionValue(new[] { new InjectionValue(bridge.ClientPath), new InjectionValue(bridge.CurrentProfilePath), new InjectionValue(bridge.GameServerAddress), new InjectionValue(bridge.GameServerPort) });
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

外部コマンド結果: Array [ClientPath:String、CurrentProfilePath:String、GameServerAddress:String、GameServerPort:Integer]。


## 使用例

### 出力フィールド

```vb
# 出力フィールド
#
# 現在のクライアント接続構成の 4 つのフィールドを返します。
#
# Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String,
# GameServerPort:Integer].

SUB Main()
    # 配列には混合型が含まれるため、CStr が使用されます。

    # 配列には混合型が含まれるため、CStr が使用されます。
    VAR info = UO.ExtendedInfo()
    FOR i = 0 TO GetArrayLength(info)-1
        UO.Print(CStr(info[i]))
    NEXT
END SUB
```

**パラメーターと実行の説明:**

- 配列には混合型が含まれるため、CStr が使用されます。

### アドレスとポートを印刷する

```vb
# アドレスとポートを印刷する
#
# 現在のクライアント接続構成の 4 つのフィールドを返します。
#
# Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String,
# GameServerPort:Integer].

SUB Main()
    # インデックス 2 および 3 - アドレスとポート。

    # インデックス 2 および 3 - アドレスとポート。
    VAR info = UO.ExtendedInfo()
    UO.Print(CStr(info[2])+':'+CStr(info[3]))
END SUB
```

**パラメーターと実行の説明:**

- インデックス 2 および 3 - アドレスとポート。

### プロファイルパスの読み取り

```vb
# プロファイルパスの読み取り
#
# 現在のクライアント接続構成の 4 つのフィールドを返します。
#
# Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String,
# GameServerPort:Integer].

SUB Main()
    # 1 インデックスは、ClientPath ではなく、CurrentProfilePath です。

    # 1 インデックスは、ClientPath ではなく、CurrentProfilePath です。
    VAR info = UO.ExtendedInfo()
    VAR path = info[1]
    UO.Print(path)
END SUB
```

**パラメーターと実行の説明:**

- 1 インデックスは、ClientPath ではなく、CurrentProfilePath です。

---

[ru](API-UO-ExtendedInfo) · [en](API-UO-ExtendedInfo-en) · [uk](API-UO-ExtendedInfo-uk) · [de](API-UO-ExtendedInfo-de) · [fr](API-UO-ExtendedInfo-fr) · [it](API-UO-ExtendedInfo-it) · [es](API-UO-ExtendedInfo-es) · [zh-tw](API-UO-ExtendedInfo-zh-tw) · [ja](API-UO-ExtendedInfo-ja) · [ko](API-UO-ExtendedInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
