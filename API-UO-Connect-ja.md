# UO.Connect

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

現在のクライアント セッションの接続または再接続を要求します。

## 正確な構文

```text
UO.Connect() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 戻り値はありません。

## 動作

- マネージャーセッションで、SessionControl.RequestConnect を呼び出します。スタンドアロン クライアントでは、アクティブ/準備済みの接続は変更されません。
- GameScene の場合、Update 中に scene が変更されないように、保存された再接続を計画します。 LoginScene では、現在のアカウントと保存されたパスワードを使用し、Reconnect をオンにし、自動 reconnect がオフになっている場合でも、shard/character を記憶した状態で Connect を呼び出します。
- チームは世界への参入を待っていません。さらにアクションで接続が必要な場合は、別の待機後に UO.Connected を確認してください。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

現在のクライアント セッションの接続または再接続を要求します。この段階で、`ConnectClient` が呼び出されます。マネージャーセッションで、SessionControl.RequestConnect を呼び出します。スタンドアロン クライアントでは、アクティブ/準備済みの接続は変更されません。 GameScene の場合、Update 中に scene が変更されないように、保存された再接続を計画します。 LoginScene では、自動 reconnect がオフになっている場合でも、現在のアカウントと保存されたパスワードを使用し、Reconnect をオンにし、保存された shard/character で Connect を呼び出します。チームは世界への参入を待っていません。さらにアクションで接続が必要な場合は、別の待機後に UO.Connected を確認してください。

```csharp
case "connect": bridge.ConnectClient(); return InjectionValue.Unit;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. ConnectClient

`ConnectClient` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void ConnectClient() => Invoke(() =>
        {
            if (_world.SessionControl is { } session)
            {
                session.RequestConnect();
                return;
            }
            if (NetClient.Socket.IsConnected || NetClient.Socket.IsConnecting)
                return;

            LoginScene loginScene = Client.Game.GetScene<LoginScene>();

            if (loginScene == null)
            {
                GameScene gameScene = Client.Game.GetScene<GameScene>();
                if (gameScene != null)
                {
                    // This API normally runs from YokoScripts.Update inside
                    // GameScene.Update. Replacing the scene reentrantly would
                    // clear the world underneath the remainder of that frame.
                    gameScene.RequestReconnectPreservingYoko();
                    return;
                }

                loginScene = new LoginScene(_world);
                Client.Game.SetScene(loginScene);
            }

            string account = !string.IsNullOrEmpty(LoginScene.Account)
                ? LoginScene.Account
                : Settings.GlobalSettings.Username;
            string password = LoginScene.ResolveReconnectPassword(account);

            // UO.Connect means reconnect the current character, including the
            // remembered shard/character selection, even when global automatic
            // reconnect is disabled.
            loginScene.Reconnect = true;
            loginScene.Connect(
                account,
                password
            );
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `ConnectClient`.

外部コマンドの結果: Unit - 戻り値なし。


## 使用例

### 接続する

```vb
# 接続する
#
# 現在のクライアント セッションの接続または再接続を要求します。
#
# Unit - 戻り値はありません。

SUB Main()
    # この呼び出しは接続を開始するだけです。

    # この呼び出しは接続を開始するだけです。
    UO.Connect()
END SUB
```

**パラメーターと実行の説明:**

- この呼び出しは接続を開始するだけです。

### 接続がないときに接続する

```vb
# 接続がないときに接続する
#
# 現在のクライアント セッションの接続または再接続を要求します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 検証により再リクエストを回避できます。

    # 検証により再リクエストを回避できます。
    IF NOT UO.Connected THEN
        UO.Connect()
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 検証により再リクエストを回避できます。

### 後でステータスを確認してください

```vb
# 後でステータスを確認してください
#
# 現在のクライアント セッションの接続または再接続を要求します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 1000 ミリ秒待ってもエントリは保証されません。出力には実際の現在のフラグが表示されます。

    # 1000 ミリ秒待ってもエントリは保証されません。出力には実際の現在のフラグが表示されます。
    UO.Connect()
    WAIT(1000)
    UO.Print(STR(UO.Connected))
END SUB
```

**パラメーターと実行の説明:**

- 1000 ミリ秒待ってもエントリは保証されません。出力には実際の現在のフラグが表示されます。

---

[ru](API-UO-Connect) · [en](API-UO-Connect-en) · [uk](API-UO-Connect-uk) · [de](API-UO-Connect-de) · [fr](API-UO-Connect-fr) · [it](API-UO-Connect-it) · [es](API-UO-Connect-es) · [zh-tw](API-UO-Connect-zh-tw) · [ja](API-UO-Connect-ja) · [ko](API-UO-Connect-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
