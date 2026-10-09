# UO.ExtChangeProfile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

세션 연결이 끊어지면 다음 셀프 클라이언트 연결을 위해 선택한 프로필을 변경합니다.

## 정확한 구문

```text
UO.ExtChangeProfile(ProfileName:Any) -> Any
UO.ExtChangeProfile(ProfileName:Any, ShardName:Any) -> Any
UO.ExtChangeProfile(ProfileName:Any, ShardName:Any, CharName:Any) -> Any
```

## 매개변수

- `ProfileName` — 선택한 shard에 대해 TryResolveProfileCharacter로 확인된 저장된 프로필/캐릭터의 이름입니다. 비어 있거나 알 수 없는 이름은 -4를 제공합니다.
- `ShardName` — 선택적 이름 shard. 빈 값은 CurrentProfile.ServerName, World.ServerName 또는 LastServerName를 사용합니다.
- `CharName` — 선택적 캐릭터 이름. 빈 값은 저장된 프로필 이름을 사용합니다.

## 반환값

Integer: 0 - 선택이 준비되었습니다. -2 — 관리자 세션 또는 연결/게임 세계가 활성화되었습니다. -3 - 둘 이상의 스크립트가 실행됩니다. -4 - 프로필 이름/shard는 허용되지 않습니다.

## 동작

- ChangeProfile는 빈 shard/character를 전송합니다. ExtChangeProfile는 명시적인 shard 및 character를 허용합니다. 관리자 세션에서는 ClassicUO Manager에서 다른 세션을 선택해야 합니다. 실행 중인 세션은 해당 프로필을 저장합니다.
- 성공하면 현재 프로필을 저장 및 언로드하고, LastServerName를 변경하고, 설정을 저장하고, 다음 character를 할당합니다. 연결 자체가 시작되지 않습니다. Connect는 별도로 호출됩니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

세션 연결이 끊어지면 다음 셀프 클라이언트 연결을 위해 선택한 프로필을 변경합니다. 이 단계에서는 `ChangeProfileSelection`가 호출됩니다. ChangeProfile는 빈 shard/character를 전송합니다. ExtChangeProfile는 명시적인 shard 및 character를 허용합니다. 관리자 세션에서는 ClassicUO Manager에서 다른 세션을 선택해야 합니다. 실행 중인 세션은 해당 프로필을 저장합니다. 성공하면 현재 프로필을 저장 및 언로드하고, LastServerName를 변경하고, 설정을 저장하고, 다음 character를 할당합니다. 연결 자체가 시작되지 않습니다. Connect는 별도로 호출됩니다.

```csharp
case "extchangeprofile":
                {
                    string requestedProfile = Text(0);
                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;
                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;
                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));
                }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. ChangeProfileSelection

`ChangeProfileSelection` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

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

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `ChangeProfileSelection`.

외부 명령의 결과: Integer: 0 - 선택 사항이 준비되었습니다. -2 — 관리자 세션 또는 연결/게임 세계가 활성화되었습니다. -3 - 둘 이상의 스크립트가 실행됩니다. -4 - 프로필 이름/shard는 허용되지 않습니다.


## 예제

### 고장코드 확인

```vb
# 고장코드 확인
#
# 세션 연결이 끊어지면 다음 셀프 클라이언트 연결을 위해 선택한 프로필을 변경합니다.
#
# Integer: 0 - 선택이 준비되었습니다. -2 — 관리자 세션 또는 연결/게임 세계가 활성화되었습니다. -3 - 둘 이상의 스크립트가 실행됩니다. -4 - 프로필
# 이름/shard는 허용되지 않습니다.

SUB Main()
    # 실제 저장된 프로필 이름을 사용하세요. 음수 코드는 실패를 나타냅니다.

    # 실제 저장된 프로필 이름을 사용하세요. 음수 코드는 실패를 나타냅니다.
    VAR status = UO.ExtChangeProfile('ExampleProfile')
    UO.Print(STR(status))
END SUB
```

**매개변수 및 실행 설명:**

- 실제 저장된 프로필 이름을 사용하세요. 음수 코드는 실패를 나타냅니다.

### 빈 이름

```vb
# 빈 이름
#
# 세션 연결이 끊어지면 다음 셀프 클라이언트 연결을 위해 선택한 프로필을 변경합니다.
#
# Integer: 0 - 선택이 준비되었습니다. -2 — 관리자 세션 또는 연결/게임 세계가 활성화되었습니다. -3 - 둘 이상의 스크립트가 실행됩니다. -4 - 프로필
# 이름/shard는 허용되지 않습니다.

SUB Main()
    # 다른 위반이 없는 비활성화된 standalone 클라이언트는 빈 이름에 대해 -4를 반환합니다.

    # 다른 위반이 없는 비활성화된 standalone 클라이언트는 빈 이름에 대해 -4를 반환합니다.
    VAR status = UO.ExtChangeProfile('')
    UO.Print(STR(status))
END SUB
```

**매개변수 및 실행 설명:**

- 다른 위반이 없는 비활성화된 standalone 클라이언트는 빈 이름에 대해 -4를 반환합니다.

### 선택 성공 후 연결

```vb
# 선택 성공 후 연결
#
# 세션 연결이 끊어지면 다음 셀프 클라이언트 연결을 위해 선택한 프로필을 변경합니다.
#
# Integer: 0 - 선택이 준비되었습니다. -2 — 관리자 세션 또는 연결/게임 세계가 활성화되었습니다. -3 - 둘 이상의 스크립트가 실행됩니다. -4 - 프로필
# 이름/shard는 허용되지 않습니다.

SUB Main()
    # Connect는 코드 0 다음에만 호출됩니다. 아직 서버 응답이 확인되지 않았습니다.

    # Connect는 코드 0 다음에만 호출됩니다. 아직 서버 응답이 확인되지 않았습니다.
    VAR status = UO.ExtChangeProfile('ExampleProfile')
    IF status = 0 THEN
        UO.Connect()
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- Connect는 코드 0 다음에만 호출됩니다. 아직 서버 응답이 확인되지 않았습니다.

---

[ru](API-UO-ExtChangeProfile) · [en](API-UO-ExtChangeProfile-en) · [uk](API-UO-ExtChangeProfile-uk) · [de](API-UO-ExtChangeProfile-de) · [fr](API-UO-ExtChangeProfile-fr) · [it](API-UO-ExtChangeProfile-it) · [es](API-UO-ExtChangeProfile-es) · [zh-tw](API-UO-ExtChangeProfile-zh-tw) · [ja](API-UO-ExtChangeProfile-ja) · [ko](API-UO-ExtChangeProfile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
