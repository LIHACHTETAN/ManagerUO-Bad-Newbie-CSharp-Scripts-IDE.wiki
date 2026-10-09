# UO.GetActiveAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

캐릭터가 활성화한 전투 능력의 이름을 읽습니다.

## 정확한 구문

```text
UO.GetActiveAbility() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

String는 활성화 능력의 영어 이름입니다(예: Armor Ignore). 활성화된 능력이 없거나 문자가 누락된 경우 문자열 "0"입니다. 이는 Integer 0나 ID 능력도 아니며, 적중 성공을 확인하는 것도 아닙니다.

## 동작

- 현재 문자의 PrimaryAbility/SecondaryAbility 플래그를 읽습니다. 둘 다 활성화된 경우 기본 능력이 선택됩니다. 이름이 검색되기 전에 활동 플래그가 번호에서 제거됩니다.
- 데이터는 로컬에서 읽혀집니다. getter 자체는 능력을 활성화하지 않으며 마나를 소비하지 않습니다. 공격 후 서버는 활성화를 제거할 수 있습니다.
- 기본 디렉터리: 

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

캐릭터가 활성화한 전투 능력의 이름을 읽습니다. 이 단계에서는 `GetActiveAbility`가 호출됩니다. 현재 문자의 PrimaryAbility/SecondaryAbility 플래그를 읽습니다. 둘 다 활성화된 경우 기본 능력이 선택됩니다. 이름이 검색되기 전에 활동 플래그가 번호에서 제거됩니다. 데이터는 로컬에서 읽혀집니다. getter 자체는 능력을 활성화하지 않으며 마나를 소비하지 않습니다. 공격 후 서버는 활성화를 제거할 수 있습니다. 기본 디렉터리: 

```csharp
case "getactiveability": return new InjectionValue(bridge.GetActiveAbility());
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. GetActiveAbility

`GetActiveAbility` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public string GetActiveAbility() => Invoke(() =>
        {
            if (_world.Player == null) return "0";
            Ability ability = ((byte)_world.Player.PrimaryAbility & 0x80) != 0
                ? _world.Player.PrimaryAbility
                : ((byte)_world.Player.SecondaryAbility & 0x80) != 0 ? _world.Player.SecondaryAbility : Ability.Invalid;
            int index = ((byte)ability & 0x7F) - 1;
            return index >= 0 && index < AbilityData.Abilities.Length ? AbilityData.Abilities[index].Name : "0";
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetActiveAbility`.

외부 명령 요약: String는 활성화 능력의 영어 이름입니다. 예를 들어 Armor Ignore입니다. 활성화된 능력이 없거나 문자가 누락된 경우 문자열 "0"입니다. 이는 Integer 0나 ID 능력도 아니며, 적중 성공을 확인하는 것도 아닙니다.


## 예제

### 액티브 능력을 보여줘

```vb
# 액티브 능력을 보여줘
#
# 캐릭터가 활성화한 전투 능력의 이름을 읽습니다.
#
# String는 활성화 능력의 영어 이름입니다(예: Armor Ignore). 활성화된 능력이 없거나 문자가 누락된 경우 문자열 "0"입니다. 이는 Integer 0나
# ID 능력도 아니며, 적중 성공을 확인하는 것도 아닙니다.

SUB Main()
    # 논쟁이 없습니다. 현재 클라이언트의 문자를 읽습니다.
    # 활성화가 없으면 0 문자열이 인쇄됩니다.

    # 논쟁이 없습니다. 현재 클라이언트의 문자를 읽습니다.
    VAR name = UO.GetActiveAbility()
    UO.Print(name)
END SUB
```

**매개변수 및 실행 설명:**

- 논쟁이 없습니다. 현재 클라이언트의 문자를 읽습니다.
- 활성화가 없으면 0 문자열이 인쇄됩니다.

### 활성 능력이 없을 때만 기본 능력을 활성화하세요.

```vb
# 활성 능력이 없을 때만 기본 능력을 활성화하세요.
#
# 캐릭터가 활성화한 전투 능력의 이름을 읽습니다.
#
# String는 활성화 능력의 영어 이름입니다(예: Armor Ignore). 활성화된 능력이 없거나 문자가 누락된 경우 문자열 "0"입니다. 이는 Integer 0나
# ID 능력도 아니며, 적중 성공을 확인하는 것도 아닙니다.

SUB Main()
    # 비교는 문자열 0를 사용하여 수행됩니다. UsePrimaryAbility는 별도로 호출됩니다.
    # 이는 활성화 요청이지 성공적인 경고의 증거가 아닙니다. 사용 가능 여부는 무기 및 서버 규칙에 따라 다릅니다.

    # 비교는 문자열 0를 사용하여 수행됩니다. UsePrimaryAbility는 별도로 호출됩니다.
    IF UO.GetActiveAbility() = '0' THEN
        UO.UsePrimaryAbility()
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 비교는 문자열 0를 사용하여 수행됩니다. UsePrimaryAbility는 별도로 호출됩니다.
- 이는 활성화 요청이지 성공적인 경고의 증거가 아닙니다. 사용 가능 여부는 무기 및 서버 규칙에 따라 다릅니다.

### 이름을 ID 능력으로 변환

```vb
# 이름을 ID 능력으로 변환
#
# 캐릭터가 활성화한 전투 능력의 이름을 읽습니다.
#
# String는 활성화 능력의 영어 이름입니다(예: Armor Ignore). 활성화된 능력이 없거나 문자가 누락된 경우 문자열 "0"입니다. 이는 Integer 0나
# ID 능력도 아니며, 적중 성공을 확인하는 것도 아닙니다.

SUB Main()
    # GetAbilityID는 getter가 반환한 이름을 받습니다.
    # ID 능력은 serial 무기나 캐릭터가 아닙니다. 첫째, 활성 능력의 부재가 배제됩니다.

    # GetAbilityID는 getter가 반환한 이름을 받습니다.
    VAR name = UO.GetActiveAbility()
    IF name <> '0' THEN
        VAR id = UO.GetAbilityID(name)
        UO.Print('Ability ID: ' + STR(id))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- GetAbilityID는 getter가 반환한 이름을 받습니다.
- ID 능력은 serial 무기나 캐릭터가 아닙니다. 첫째, 활성 능력의 부재가 배제됩니다.

---

[ru](API-UO-GetActiveAbility) · [en](API-UO-GetActiveAbility-en) · [uk](API-UO-GetActiveAbility-uk) · [de](API-UO-GetActiveAbility-de) · [fr](API-UO-GetActiveAbility-fr) · [it](API-UO-GetActiveAbility-it) · [es](API-UO-GetActiveAbility-es) · [zh-tw](API-UO-GetActiveAbility-zh-tw) · [ja](API-UO-GetActiveAbility-ja) · [ko](API-UO-GetActiveAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
