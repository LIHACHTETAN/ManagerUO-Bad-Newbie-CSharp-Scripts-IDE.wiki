# UO.ExtChangeProfile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

會話斷開連線時變更下一個自客戶端連線的選定設定檔。

## 完整語法

```text
UO.ExtChangeProfile(ProfileName:Any) -> Any
UO.ExtChangeProfile(ProfileName:Any, ShardName:Any) -> Any
UO.ExtChangeProfile(ProfileName:Any, ShardName:Any, CharName:Any) -> Any
```

## 參數

- `ProfileName` — 由 TryResolveProfileCharacter 為選定的 shard 解析的已儲存設定檔/角色的名稱。空/未知名稱給出 -4。
- `ShardName` — 可選名稱 shard。空值使用 CurrentProfile.ServerName、World.ServerName 或 LastServerName。
- `CharName` — 可選的角色名稱。空值使用已儲存的設定檔名稱。

## 傳回值

Integer：0——選擇已準備好；-2 — 經理會話或連線/遊戲世界處於活動狀態；-3 - 執行多個腳本；-4 - 不允許設定檔名稱/shard。

## 行為

- ChangeProfile傳輸空shard/character;ExtChangeProfile 允許明確 shard 和 character。在管理器會話中，您需要在 ClassicUO Manager 中選擇另一個會話 - 正在執行的會話儲存其設定檔。
- 如果成功，請儲存並卸載目前設定文件，更改 LastServerName，儲存設定並指派下一個 character。連線本身不會啟動；單獨稱為Connect。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

會話斷開連線時變更下一個自客戶端連線的選定設定檔。此階段稱為`ChangeProfileSelection`。 ChangeProfile傳輸空shard/character;ExtChangeProfile 允許明確 shard 和 character。在管理器會話中，您需要在 ClassicUO Manager 中選擇另一個會話 - 正在執行的會話儲存其設定檔。如果成功，請儲存並卸載目前設定文件，更改 LastServerName，儲存設定並指派下一個 character。連接本身不會啟動；單獨稱為Connect。

```csharp
case "extchangeprofile":
                {
                    string requestedProfile = Text(0);
                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;
                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;
                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));
                }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. ChangeProfileSelection

`ChangeProfileSelection` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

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

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `ChangeProfileSelection`.

外部指令的結果：Integer：0 - 選擇已準備好；-2 — 經理會話或連線/遊戲世界處於活動狀態；-3 - 執行多個腳本；-4 - 不允許設定檔名稱/shard。


## 範例

### 檢查故障碼

```vb
# 檢查故障碼
#
# 會話斷開連線時變更下一個自客戶端連線的選定設定檔。
#
# Integer：0——選擇已準備好；-2 — 經理會話或連線/遊戲世界處於活動狀態；-3 - 執行多個腳本；-4 - 不允許設定檔名稱/shard。

SUB Main()
    # 使用實際儲存的設定檔名稱；負代碼描述失敗。

    # 使用實際儲存的設定檔名稱；負代碼描述失敗。
    VAR status = UO.ExtChangeProfile('ExampleProfile')
    UO.Print(STR(status))
END SUB
```

**參數與執行說明:**

- 使用實際儲存的設定檔名稱；負代碼描述失敗。

### 姓名為空

```vb
# 姓名為空
#
# 會話斷開連線時變更下一個自客戶端連線的選定設定檔。
#
# Integer：0——選擇已準備好；-2 — 經理會話或連線/遊戲世界處於活動狀態；-3 - 執行多個腳本；-4 - 不允許設定檔名稱/shard。

SUB Main()
    # 沒有其他違規的已停用 standalone 用戶端將傳回 -4 作為空名稱。

    # 沒有其他違規的已停用 standalone 用戶端將傳回 -4 作為空名稱。
    VAR status = UO.ExtChangeProfile('')
    UO.Print(STR(status))
END SUB
```

**參數與執行說明:**

- 沒有其他違規的已停用 standalone 用戶端將傳回 -4 作為空名稱。

### 選擇成功後連接

```vb
# 選擇成功後連接
#
# 會話斷開連線時變更下一個自客戶端連線的選定設定檔。
#
# Integer：0——選擇已準備好；-2 — 經理會話或連線/遊戲世界處於活動狀態；-3 - 執行多個腳本；-4 - 不允許設定檔名稱/shard。

SUB Main()
    # Connect僅在代碼0之後呼叫；伺服器回應尚未確認。

    # Connect僅在代碼0之後呼叫；伺服器回應尚未確認。
    VAR status = UO.ExtChangeProfile('ExampleProfile')
    IF status = 0 THEN
        UO.Connect()
    END IF
END SUB
```

**參數與執行說明:**

- Connect僅在代碼0之後呼叫；伺服器回應尚未確認。

---

[ru](API-UO-ExtChangeProfile) · [en](API-UO-ExtChangeProfile-en) · [uk](API-UO-ExtChangeProfile-uk) · [de](API-UO-ExtChangeProfile-de) · [fr](API-UO-ExtChangeProfile-fr) · [it](API-UO-ExtChangeProfile-it) · [es](API-UO-ExtChangeProfile-es) · [zh-tw](API-UO-ExtChangeProfile-zh-tw) · [ja](API-UO-ExtChangeProfile-ja) · [ko](API-UO-ExtChangeProfile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
