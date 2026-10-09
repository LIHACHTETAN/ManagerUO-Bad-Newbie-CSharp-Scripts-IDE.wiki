# UO.ExtChangeProfile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

セッションが切断されたときに、次のセルフクライアント接続用に選択したプロファイルを変更します。

## 正確な構文

```text
UO.ExtChangeProfile(ProfileName:Any) -> Any
UO.ExtChangeProfile(ProfileName:Any, ShardName:Any) -> Any
UO.ExtChangeProfile(ProfileName:Any, ShardName:Any, CharName:Any) -> Any
```

## パラメーター

- `ProfileName` — 選択した shard の TryResolveProfileCharacter によって解決された、保存されたプロファイル/キャラクターの名前。空または不明な名前の場合は、-4 が与えられます。
- `ShardName` — オプションの名前 shard。空の値には、CurrentProfile.ServerName、World.ServerName、または LastServerName が使用されます。
- `CharName` — オプションのキャラクター名。値が空の場合は、保存されたプロファイル名が使用されます。

## 戻り値

Integer: 0 - 選択肢は用意されています。 -2 — マネージャー セッションまたは接続/ゲーム ワールドがアクティブです。 -3 - 複数のスクリプトが実行されます。 -4 - プロファイル名/shard は許可されません。

## 動作

- ChangeProfile は空の shard/character を送信します。 ExtChangeProfile では、明示的な shard および character が許可されます。マネージャー セッションでは、ClassicUO Manager で別のセッションを選択する必要があります。実行中のセッションはそのプロファイルを保存します。
- 成功すると、現在のプロファイルを保存してアンロードし、LastServerName を変更し、設定を保存して、次の character を割り当てます。接続自体は開始されません。 Connect は別途呼び出されます。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteClientApiCompatibility

セッションが切断されたときに、次のセルフクライアント接続用に選択したプロファイルを変更します。この段階で、`ChangeProfileSelection` が呼び出されます。 ChangeProfile は空の shard/character を送信します。 ExtChangeProfile では、明示的な shard および character が許可されます。マネージャー セッションでは、ClassicUO Manager で別のセッションを選択する必要があります。実行中のセッションはそのプロファイルを保存します。成功すると、現在のプロファイルを保存してアンロードし、LastServerName を変更し、設定を保存して、次の character を割り当てます。接続自体は開始されません。別途Connectと呼ばれます。

```csharp
case "extchangeprofile":
                {
                    string requestedProfile = Text(0);
                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;
                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;
                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));
                }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. ChangeProfileSelection

`ChangeProfileSelection` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public int ChangeProfileSelection(string profileName, string shardName, string characterName) => Invoke(() =>
        {
            if (_world.SessionControl != null)
            {
                ReportStatus("Choose another profile in ClassicUO Manager. A running session keeps its own profile.");
                return -2;
            }
            if (NetClient.Socket.IsConnected || NetClient.Socket.IsConnecting || _world.InGame)
                return -2;
            if (_manager.RunningScriptCount > 1)
                return -3;
            if (string.IsNullOrWhiteSpace(profileName))
                return -4;

            string targetShard = !string.IsNullOrWhiteSpace(shardName)
                ? shardName.Trim()
                : !string.IsNullOrWhiteSpace(ProfileManager.CurrentProfile?.ServerName)
                    ? ProfileManager.CurrentProfile.ServerName
                    : !string.IsNullOrWhiteSpace(_world.ServerName) && _world.ServerName != "_"
                        ? _world.ServerName
                        : Settings.GlobalSettings.LastServerName;
            if (string.IsNullOrWhiteSpace(targetShard))
                return -4;

            if (!ProfileManager.TryResolveProfileCharacter(targetShard, profileName.Trim(), out string storedCharacter))
                return -4;

            string targetCharacter = !string.IsNullOrWhiteSpace(characterName)
                ? characterName.Trim()
                : storedCharacter;

            ProfileManager.SaveCurrentProfile();
            ProfileManager.UnLoadProfile();
            Settings.GlobalSettings.LastServerName = targetShard;
            Settings.GlobalSettings.Save();
            if (!string.IsNullOrWhiteSpace(targetCharacter))
                LastCharacterManager.OverrideLastCharacter(targetCharacter, false);
            return 0;
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `ChangeProfileSelection`.

外部コマンドの結果: Integer: 0 - 選択肢は準備されています。 -2 — マネージャー セッションまたは接続/ゲーム ワールドがアクティブです。 -3 - 複数のスクリプトが実行されます。 -4 - プロファイル名/shard は許可されません。


## 使用例

### 故障コードを確認してください

```vb
# 故障コードを確認してください
#
# セッションが切断されたときに、次のセルフクライアント接続用に選択したプロファイルを変更します。
#
# Integer: 0 - 選択肢は用意されています。 -2 — マネージャー セッションまたは接続/ゲーム ワールドがアクティブです。 -3 - 複数のスクリプトが実行されます。 -4 -
# プロファイル名/shard は許可されません。

SUB Main()
    # 実際に保存されているプロファイル名を使用します。負のコードは失敗を表します。

    # 実際に保存されているプロファイル名を使用します。負のコードは失敗を表します。
    VAR status = UO.ExtChangeProfile('ExampleProfile')
    UO.Print(STR(status))
END SUB
```

**パラメーターと実行の説明:**

- 実際に保存されているプロファイル名を使用します。負のコードは失敗を表します。

### 空の名前

```vb
# 空の名前
#
# セッションが切断されたときに、次のセルフクライアント接続用に選択したプロファイルを変更します。
#
# Integer: 0 - 選択肢は用意されています。 -2 — マネージャー セッションまたは接続/ゲーム ワールドがアクティブです。 -3 - 複数のスクリプトが実行されます。 -4 -
# プロファイル名/shard は許可されません。

SUB Main()
    # 他に違反がなく無効化された standalone クライアントは、空の名前に対して -4 を返します。

    # 他に違反がなく無効化された standalone クライアントは、空の名前に対して -4 を返します。
    VAR status = UO.ExtChangeProfile('')
    UO.Print(STR(status))
END SUB
```

**パラメーターと実行の説明:**

- 他に違反がなく無効化された standalone クライアントは、空の名前に対して -4 を返します。

### 選択が成功した後の接続

```vb
# 選択が成功した後の接続
#
# セッションが切断されたときに、次のセルフクライアント接続用に選択したプロファイルを変更します。
#
# Integer: 0 - 選択肢は用意されています。 -2 — マネージャー セッションまたは接続/ゲーム ワールドがアクティブです。 -3 - 複数のスクリプトが実行されます。 -4 -
# プロファイル名/shard は許可されません。

SUB Main()
    # Connect は、コード 0 の後にのみ呼び出されます。サーバーの応答はまだ確認されていません。

    # Connect は、コード 0 の後にのみ呼び出されます。サーバーの応答はまだ確認されていません。
    VAR status = UO.ExtChangeProfile('ExampleProfile')
    IF status = 0 THEN
        UO.Connect()
    END IF
END SUB
```

**パラメーターと実行の説明:**

- Connect は、コード 0 の後にのみ呼び出されます。サーバーの応答はまだ確認されていません。

---

[ru](API-UO-ExtChangeProfile) · [en](API-UO-ExtChangeProfile-en) · [uk](API-UO-ExtChangeProfile-uk) · [de](API-UO-ExtChangeProfile-de) · [fr](API-UO-ExtChangeProfile-fr) · [it](API-UO-ExtChangeProfile-it) · [es](API-UO-ExtChangeProfile-es) · [zh-tw](API-UO-ExtChangeProfile-zh-tw) · [ja](API-UO-ExtChangeProfile-ja) · [ko](API-UO-ExtChangeProfile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
