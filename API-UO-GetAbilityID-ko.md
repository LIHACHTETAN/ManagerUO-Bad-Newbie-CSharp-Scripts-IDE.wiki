# UO.GetAbilityID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

ID 클라이언트 디렉토리의 무기 능력 이름 또는 번호 문자열을 확인합니다.

## 정확한 구문

```text
UO.GetAbilityID(abilityName:String) -> Integer
```

## 매개변수

- `abilityName` — String: 이름 AbilityData, 이름 enum Ability 또는 십진수 ID. 이름을 비교할 때 공백/구두점은 제거되며 대소문자를 구분하지 않습니다.

## 반환값

Integer 1..AbilityData.Abilities.Length - 알려진 능력; 0 - 알 수 없는 이름, 정규화된 빈 문자열 또는 디렉터리 외부의 숫자 ID입니다.

## 동작

- ResolveClassicUOAbilityId는 먼저 십진수 int를 구문 분석한 다음 정규화된 디렉터리 이름과 enum를 비교합니다. 이 명령은 능력을 활성화하거나 현재 무기와의 호환성을 확인하지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. GetAbilityID

ID 클라이언트 디렉토리의 무기 능력 이름 또는 번호 문자열을 확인합니다. 이 단계에서는 `ResolveAbility`가 호출됩니다. ResolveClassicUOAbilityId는 먼저 십진수 int를 구문 분석한 다음 정규화된 디렉터리 이름과 enum를 비교합니다. 이 명령은 능력을 활성화하거나 현재 무기와의 호환성을 확인하지 않습니다.

```csharp
public int GetAbilityID(string abilityName) => bridge.ResolveAbility(abilityName);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetAbilityID`.

#### 2. ResolveAbility

`ResolveAbility` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int ResolveAbility(string abilityNameOrId) => ResolveClassicUOAbilityId(abilityNameOrId);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `ResolveAbility`.

#### 3. ResolveClassicUOAbilityId

`ResolveClassicUOAbilityId` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
internal static int ResolveClassicUOAbilityId(string abilityNameOrId)
        {
            string requested = (abilityNameOrId ?? string.Empty).Trim();
            if (int.TryParse(requested, NumberStyles.Integer, CultureInfo.InvariantCulture, out int numericId))
                return numericId >= 1 && numericId <= AbilityData.Abilities.Length ? numericId : 0;

            string normalized = NormalizeAbilityName(requested);
            if (normalized.Length == 0)
                return 0;

            for (int index = 0; index < AbilityData.Abilities.Length; index++)
            {
                if (NormalizeAbilityName(AbilityData.Abilities[index].Name) == normalized
                    || NormalizeAbilityName(((Ability)(index + 1)).ToString()) == normalized)
                    return index + 1;
            }

            return 0;
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `ResolveClassicUOAbilityId`.

외부 명령의 결과: Integer 1..AbilityData.Abilities.Length - 알려진 능력; 0 - 알 수 없는 이름, 정규화된 빈 문자열 또는 디렉터리 외부의 숫자 ID입니다.


## 예제

### 이름 확인

```vb
# 이름 확인
#
# ID 클라이언트 디렉토리의 무기 능력 이름 또는 번호 문자열을 확인합니다.
#
# Integer 1..AbilityData.Abilities.Length - 알려진 능력; 0 - 알 수 없는 이름, 정규화된 빈 문자열 또는 디렉터리 외부의 숫자
# ID입니다.

SUB Main()
    # 숫자는 능력의 사용이 아닌 카탈로그의 ID를 나타냅니다.

    # 숫자는 능력의 사용이 아닌 카탈로그의 ID를 나타냅니다.
    VAR id = UO.GetAbilityID('Armor Ignore')
    UO.Print(STR(id))
END SUB
```

**매개변수 및 실행 설명:**

- 숫자는 능력의 사용이 아닌 카탈로그의 ID를 나타냅니다.

### 숫자 문자열

```vb
# 숫자 문자열
#
# ID 클라이언트 디렉토리의 무기 능력 이름 또는 번호 문자열을 확인합니다.
#
# Integer 1..AbilityData.Abilities.Length - 알려진 능력; 0 - 알 수 없는 이름, 정규화된 빈 문자열 또는 디렉터리 외부의 숫자
# ID입니다.

SUB Main()
    # 문자열 1는 리졸버의 숫자 경로를 통과합니다.

    # 문자열 1는 리졸버의 숫자 경로를 통과합니다.
    VAR id = UO.GetAbilityID('1')
    UO.Print(STR(id))
END SUB
```

**매개변수 및 실행 설명:**

- 문자열 1는 리졸버의 숫자 경로를 통과합니다.

### 알 수 없는 이름

```vb
# 알 수 없는 이름
#
# ID 클라이언트 디렉토리의 무기 능력 이름 또는 번호 문자열을 확인합니다.
#
# Integer 1..AbilityData.Abilities.Length - 알려진 능력; 0 - 알 수 없는 이름, 정규화된 빈 문자열 또는 디렉터리 외부의 숫자
# ID입니다.

SUB Main()
    # 누락된 이름은 0를 반환합니다.

    # 누락된 이름은 0를 반환합니다.
    VAR id = UO.GetAbilityID('unknown-example-ability')
    UO.Print(STR(id))
END SUB
```

**매개변수 및 실행 설명:**

- 누락된 이름은 0를 반환합니다.

---

[ru](API-UO-GetAbilityID) · [en](API-UO-GetAbilityID-en) · [uk](API-UO-GetAbilityID-uk) · [de](API-UO-GetAbilityID-de) · [fr](API-UO-GetAbilityID-fr) · [it](API-UO-GetAbilityID-it) · [es](API-UO-GetAbilityID-es) · [zh-tw](API-UO-GetAbilityID-zh-tw) · [ja](API-UO-GetAbilityID-ja) · [ko](API-UO-GetAbilityID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
