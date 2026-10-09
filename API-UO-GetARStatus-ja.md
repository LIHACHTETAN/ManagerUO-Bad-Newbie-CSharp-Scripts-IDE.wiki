# UO.GetARStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

現在のマネージャー セッションまたはグローバル クライアントの自動再接続のフラグを読み取ります。

## 正確な構文

```text
UO.GetARStatus() -> Any
```

## パラメーター

引数はありません。

## 戻り値

Integer 1 — 自動 reconnect が有効になります。 0 - 無効。

## 動作

- SessionControl.AutoReconnectが優先されます。 SessionControl がない場合は、Settings.GlobalSettings.Reconnect が使用されます。これは設定であり、現在の接続の状態や試行回数ではありません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

現在のマネージャー セッションまたはグローバル クライアントの自動再接続のフラグを読み取ります。この段階で、`GetAutoReconnect` が呼び出されます。 SessionControl.AutoReconnectが優先されます。 SessionControl が使用できない場合は、Settings.GlobalSettings.Reconnect が使用されます。これは設定であり、現在の接続の状態や試行回数ではありません。

```csharp
case "getarstatus": return new InjectionValue(bridge.GetAutoReconnect());
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. GetAutoReconnect

`GetAutoReconnect` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetAutoReconnect() => Invoke(() =>
            (_world.SessionControl?.AutoReconnect ?? Settings.GlobalSettings.Reconnect) ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetAutoReconnect`.

外部コマンドの結果: Integer 1 - 自動 reconnect が有効になります。 0 - 無効。


## 使用例

### 設定の読み取り

```vb
# 設定の読み取り
#
# 現在のマネージャー セッションまたはグローバル クライアントの自動再接続のフラグを読み取ります。
#
# Integer 1 — 自動 reconnect が有効になります。 0 - 無効。

SUB Main()
    # 読み取りが接続されません。

    # 読み取りが接続されません。
    VAR enabled = UO.GetARStatus()
    UO.Print(STR(enabled))
END SUB
```

**パラメーターと実行の説明:**

- 読み取りが接続されません。

### 接続に合わせて

```vb
# 接続に合わせて
#
# 現在のマネージャー セッションまたはグローバル クライアントの自動再接続のフラグを読み取ります。
#
# Integer 1 — 自動 reconnect が有効になります。 0 - 無効。

SUB Main()
    # AR 設定と実際の接続は 2 つの別個の値です。

    # AR 設定と実際の接続は 2 つの別個の値です。
    VAR enabled = UO.GetARStatus()
    VAR online = UO.Connected
    UO.Print(STR(enabled)+' '+STR(online))
END SUB
```

**パラメーターと実行の説明:**

- AR 設定と実際の接続は 2 つの別個の値です。

### ARがオフの場合の手動接続

```vb
# ARがオフの場合の手動接続
#
# 現在のマネージャー セッションまたはグローバル クライアントの自動再接続のフラグを読み取ります。
#
# Integer 1 — 自動 reconnect が有効になります。 0 - 無効。

SUB Main()
    # 自動 reconnect が無効になっている場合、手動での Connect は許可されます。

    # 自動 reconnect が無効になっている場合、手動での Connect は許可されます。
    IF UO.GetARStatus() = 0 AND NOT UO.Connected THEN
        UO.Connect()
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 自動 reconnect が無効になっている場合、手動での Connect は許可されます。

---

[ru](API-UO-GetARStatus) · [en](API-UO-GetARStatus-en) · [uk](API-UO-GetARStatus-uk) · [de](API-UO-GetARStatus-de) · [fr](API-UO-GetARStatus-fr) · [it](API-UO-GetARStatus-it) · [es](API-UO-GetARStatus-es) · [zh-tw](API-UO-GetARStatus-zh-tw) · [ja](API-UO-GetARStatus-ja) · [ko](API-UO-GetARStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
