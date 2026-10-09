# UO.GetPauseScriptOnDisconnectStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

マネージャーが無効な場合に、スクリプトの一時停止設定を読み取ります。

## 正確な構文

```text
UO.GetPauseScriptOnDisconnectStatus() -> Any
```

## パラメーター

引数はありません。

## 戻り値

Integer 1 — PauseScriptsOnDisconnect が有効。 0 - 無効。

## 動作

- 個々のスクリプトの現在の一時停止ではなく、マネージャー フラグを読み取ります。通話自体は一時停止または一時停止解除されません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

マネージャーが無効な場合に、スクリプトの一時停止設定を読み取ります。この段階で、`GetPauseScriptOnDisconnectStatus` が呼び出されます。個々のスクリプトの現在の一時停止ではなく、マネージャー フラグを読み取ります。通話自体は一時停止または一時停止解除されません。

```csharp
case "getpausescriptondisconnectstatus": return new InjectionValue(bridge.GetPauseScriptOnDisconnectStatus());
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. GetPauseScriptOnDisconnectStatus

`GetPauseScriptOnDisconnectStatus` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int GetPauseScriptOnDisconnectStatus() => _manager.PauseScriptsOnDisconnect ? 1 : 0;
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetPauseScriptOnDisconnectStatus`.

外部コマンドの結果: Integer 1 - PauseScriptsOnDisconnect が有効。 0 - 無効。


## 使用例

### 設定の読み取り

```vb
# 設定の読み取り
#
# マネージャーが無効な場合に、スクリプトの一時停止設定を読み取ります。
#
# Integer 1 — PauseScriptsOnDisconnect が有効。 0 - 無効。

SUB Main()
    # 値はマネージャーの設定を表します。

    # 値はマネージャーの設定を表します。
    VAR enabled = UO.GetPauseScriptOnDisconnectStatus()
    UO.Print(STR(enabled))
END SUB
```

**パラメーターと実行の説明:**

- 値はマネージャーの設定を表します。

### 別途接続を確認してください

```vb
# 別途接続を確認してください
#
# マネージャーが無効な場合に、スクリプトの一時停止設定を読み取ります。
#
# Integer 1 — PauseScriptsOnDisconnect が有効。 0 - 無効。

SUB Main()
    # 構成フラグと接続は独立して読み取られます。

    # 構成フラグと接続は独立して読み取られます。
    VAR pauseOnDisconnect = UO.GetPauseScriptOnDisconnectStatus()
    VAR online = UO.Connected
    UO.Print(STR(pauseOnDisconnect)+' '+STR(online))
END SUB
```

**パラメーターと実行の説明:**

- 構成フラグと接続は独立して読み取られます。

### 値を保存する

```vb
# 値を保存する
#
# マネージャーが無効な場合に、スクリプトの一時停止設定を読み取ります。
#
# Integer 1 — PauseScriptsOnDisconnect が有効。 0 - 無効。

SUB Main()
    # 変数には、読み取り時の設定のスナップショットが含まれています。

    # 変数には、読み取り時の設定のスナップショットが含まれています。
    VAR saved = UO.GetPauseScriptOnDisconnectStatus()
    WAIT(100)
    UO.Print(STR(saved))
END SUB
```

**パラメーターと実行の説明:**

- 変数には、読み取り時の設定のスナップショットが含まれています。

---

[ru](API-UO-GetPauseScriptOnDisconnectStatus) · [en](API-UO-GetPauseScriptOnDisconnectStatus-en) · [uk](API-UO-GetPauseScriptOnDisconnectStatus-uk) · [de](API-UO-GetPauseScriptOnDisconnectStatus-de) · [fr](API-UO-GetPauseScriptOnDisconnectStatus-fr) · [it](API-UO-GetPauseScriptOnDisconnectStatus-it) · [es](API-UO-GetPauseScriptOnDisconnectStatus-es) · [zh-tw](API-UO-GetPauseScriptOnDisconnectStatus-zh-tw) · [ja](API-UO-GetPauseScriptOnDisconnectStatus-ja) · [ko](API-UO-GetPauseScriptOnDisconnectStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
