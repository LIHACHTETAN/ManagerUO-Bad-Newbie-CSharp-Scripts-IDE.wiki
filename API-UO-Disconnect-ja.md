# UO.Disconnect

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

現在またはインストールされているクライアント トランスポートを切断し、再接続用のスクリプトを準備します。

## 正確な構文

```text
UO.Disconnect() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 戻り値はありません。

## 動作

- 自動 reconnect がオフになっている場合、BeginScriptControlledDisconnect は呼び出し元の worker を後続の UO.Connect のために保存します。マネージャーセッションはRequestDisconnectを受信します。
- スタンドアロン クライアントは、Socket.Disconnect および PrepareForReconnect を呼び出します。グローバルが有効な場合、reconnect は保存されたシーンのトランジションを明示的にスケジュールします。 LoginScene は popup をクリアし、Main を返します。
- Unit を返しても、再接続の結果は報告されません。接続ステータスは個別に読み取られます。自動 reconnect 設定により、新しいエントリを開始できます。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

現在またはインストールされているクライアント トランスポートを切断し、再接続用のスクリプトを準備します。この段階で、`DisconnectClient` が呼び出されます。自動 reconnect がオフになっている場合、BeginScriptControlledDisconnect は呼び出し元の worker を後の UO.Connect のために保存します。マネージャー セッションは RequestDisconnect を受け取ります。スタンドアロン クライアントは、Socket.Disconnect および PrepareForReconnect を呼び出します。グローバルが有効な場合、reconnect は保存されたシーンのトランジションを明示的にスケジュールします。 LoginScene は popup をクリアし、Main を返します。 Return Unit は再接続の結果を報告しません。接続ステータスは個別に読み取られます。自動 reconnect 設定により、新しいエントリを開始できます。

```csharp
case "disconnect": bridge.DisconnectClient(); return InjectionValue.Unit;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. DisconnectClient

`DisconnectClient` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階では、`BeginScriptControlledDisconnect`、`PrepareForReconnect` が呼び出されます。

```csharp
public void DisconnectClient() => Invoke(() =>
        {
            // With AR enabled, let the automatic disconnect pause resume on
            // login. With AR disabled, this worker must reach its own Connect.
            if (!(_world.SessionControl?.AutoReconnect ?? Settings.GlobalSettings.Reconnect))
                _manager.BeginScriptControlledDisconnect(_scriptKey);
            if (_world.SessionControl is { } session)
            {
                session.RequestDisconnect();
                _manager.PrepareForReconnect();
                return;
            }
            LoginScene loginScene = Client.Game.GetScene<LoginScene>();

            // Disconnect also cancels any active or in-flight transport.
            NetClient.Socket.Disconnect();
            _manager.PrepareForReconnect();

            // Socket.Disconnect detaches its callback, so it does not trigger
            // GameScene's normal connection-loss handler. Schedule the same
            // preserving transition explicitly when automatic reconnect is on.
            // With AR off, keep the worker alive for a later UO.Connect call.
            if (Settings.GlobalSettings.Reconnect)
                Client.Game?.GetScene<GameScene>()?.RequestReconnectPreservingYoko();
            if (loginScene != null)
            {
                loginScene.Reconnect = Settings.GlobalSettings.Reconnect;
                loginScene.PopupMessage = null;
                loginScene.CurrentLoginStep = LoginSteps.Main;
            }
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `DisconnectClient`.

外部コマンドの結果: Unit - 戻り値なし。


## 使用例

### セッションを無効にする

```vb
# セッションを無効にする
#
# 現在またはインストールされているクライアント トランスポートを切断し、再接続用のスクリプトを準備します。
#
# Unit - 戻り値はありません。

SUB Main()
    # このコマンドは、アクティブなトランスポートとインストールされているトランスポートの両方をキャンセルします。

    # このコマンドは、アクティブなトランスポートとインストールされているトランスポートの両方をキャンセルします。
    UO.Disconnect()
END SUB
```

**パラメーターと実行の説明:**

- このコマンドは、アクティブなトランスポートとインストールされているトランスポートの両方をキャンセルします。

### 明示的な再接続

```vb
# 明示的な再接続
#
# 現在またはインストールされているクライアント トランスポートを切断し、再接続用のスクリプトを準備します。
#
# Unit - 戻り値はありません。

SUB Main()
    # AR がオフになっている場合、worker の呼び出し元は Connect 自身に到達できます。

    # AR がオフになっている場合、worker の呼び出し元は Connect 自身に到達できます。
    UO.Disconnect()
    WAIT(1000)
    UO.Connect()
END SUB
```

**パラメーターと実行の説明:**

- AR がオフになっている場合、worker の呼び出し元は Connect 自身に到達できます。

### 接続されているセッションのみを切断します

```vb
# 接続されているセッションのみを切断します
#
# 現在またはインストールされているクライアント トランスポートを切断し、再接続用のスクリプトを準備します。
#
# Unit - 戻り値はありません。

SUB Main()
    # この条件では、現在のセッションのローカル フラグが使用されます。

    # この条件では、現在のセッションのローカル フラグが使用されます。
    IF UO.Connected THEN
        UO.Disconnect()
    END IF
END SUB
```

**パラメーターと実行の説明:**

- この条件では、現在のセッションのローカル フラグが使用されます。

---

[ru](API-UO-Disconnect) · [en](API-UO-Disconnect-en) · [uk](API-UO-Disconnect-uk) · [de](API-UO-Disconnect-de) · [fr](API-UO-Disconnect-fr) · [it](API-UO-Disconnect-it) · [es](API-UO-Disconnect-es) · [zh-tw](API-UO-Disconnect-zh-tw) · [ja](API-UO-Disconnect-ja) · [ko](API-UO-Disconnect-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
