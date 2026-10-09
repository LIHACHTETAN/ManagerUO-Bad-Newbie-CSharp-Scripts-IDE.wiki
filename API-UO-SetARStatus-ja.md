# UO.SetARStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

自動再接続を有効または無効にします。

## 正確な構文

```text
UO.SetARStatus(Value:Any) -> Unit
```

## パラメーター

- `Value` — 0 がオフになります。ゼロ以外の整数にはすべてが含まれます。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- Bridge.SetAutoReconnect は自動再接続設定を変更します。値は enabled != 0 として解釈されます。サーバーへの即時のログイン/ログアウトはありません。
- クライアントの設定を変更します。この値は接続テストの結果ではなく、サーバーによる処理を確認するものではありません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

自動再接続を有効または無効にします。

Bridge.SetAutoReconnect は自動再接続設定を変更します。値は enabled != 0 として解釈されます。サーバーへの即時のログイン/ログアウトはありません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. SetAutoReconnect

Bridge.SetAutoReconnect は自動再接続設定を変更します。値は enabled != 0 として解釈されます。サーバーへの即時のログイン/ログアウトはありません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `SetAutoReconnect`.

クライアントの設定を変更します。この値は接続テストの結果ではなく、サーバーによる処理を確認するものではありません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 自動再接続を有効または無効にします。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 自動再接続を有効または無効にします。

    # 自動再接続を有効または無効にします。
    UO.SetARStatus(1)
End Sub
```

**パラメーターと実行の説明:**

- 自動再接続を有効または無効にします。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 自動再接続を有効または無効にします。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Bridge.SetAutoReconnect は自動再接続設定を変更します。意味が解釈される
    # enabled != 0として;サーバーへの即時のログイン/ログアウトはありません。

    # Bridge.SetAutoReconnect は自動再接続設定を変更します。値は enabled != 0 として解釈されます。サーバーへの即時のログイン/ログアウトはありません。
    UO.SetARStatus(0)
End Sub
```

**パラメーターと実行の説明:**

- Bridge.SetAutoReconnect は自動再接続設定を変更します。値は enabled != 0 として解釈されます。サーバーへの即時のログイン/ログアウトはありません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 自動再接続を有効または無効にします。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # クライアントの設定を変更します。この値は接続テストの結果ではなく、
    # サーバーによる処理を確認します。

    # クライアントの設定を変更します。この値は接続テストの結果ではなく、サーバーによる処理を確認するものではありません。
    ApplyMode(1)
End Sub

Sub ApplyMode(mode)
    # mode は別の引数として渡されます
    UO.SetARStatus(mode)
End Sub
```

**パラメーターと実行の説明:**

- クライアントの設定を変更します。この値は接続テストの結果ではなく、サーバーによる処理を確認するものではありません。

---

[ru](API-UO-SetARStatus) · [en](API-UO-SetARStatus-en) · [uk](API-UO-SetARStatus-uk) · [de](API-UO-SetARStatus-de) · [fr](API-UO-SetARStatus-fr) · [it](API-UO-SetARStatus-it) · [es](API-UO-SetARStatus-es) · [zh-tw](API-UO-SetARStatus-zh-tw) · [ja](API-UO-SetARStatus-ja) · [ko](API-UO-SetARStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
