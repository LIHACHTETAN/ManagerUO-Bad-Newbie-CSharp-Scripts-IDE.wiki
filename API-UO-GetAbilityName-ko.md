# UO.GetAbilityName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

ID 디렉토리에서 무기 능력의 이름을 반환합니다.

## 정확한 구문

```text
UO.GetAbilityName(abilityId:Integer) -> String
```

## 매개변수

- `abilityId` — Integer: ID 인덱싱은 1에서 시작됩니다. bridge는 AbilityData.Abilities[abilityId-1]를 읽습니다.

## 반환값

String 디렉터리 이름입니다. ID가 1보다 작거나 디렉터리 길이보다 큰 경우 빈 문자열이 반환됩니다.

## 동작

- 판독값은 지역적이며 능력을 활성화하지 않습니다. 카탈로그의 ID는 현재 무기에 해당 능력이 존재한다는 의미는 아닙니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. GetAbilityName

ID 디렉토리에서 무기 능력의 이름을 반환합니다. 이 단계에서는 `GetAbilityName`가 호출됩니다. 판독값은 지역적이며 능력을 활성화하지 않습니다. 카탈로그의 ID는 현재 무기에 해당 능력이 존재한다는 의미는 아닙니다.

```csharp
public string GetAbilityName(int abilityId) => bridge.GetAbilityName(abilityId);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetAbilityName`.

#### 2. GetAbilityName

`GetAbilityName` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public string GetAbilityName(int abilityId) => abilityId >= 1 && abilityId <= AbilityData.Abilities.Length
            ? AbilityData.Abilities[abilityId - 1].Name
            : string.Empty;
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetAbilityName`.

외부 명령의 결과: String 디렉터리 이름. ID가 1보다 작거나 디렉터리 길이보다 큰 경우 빈 문자열이 반환됩니다.


## 예제

### 이름

```vb
# 이름
#
# ID 디렉토리에서 무기 능력의 이름을 반환합니다.
#
# String 디렉터리 이름입니다. ID가 1보다 작거나 디렉터리 길이보다 큰 경우 빈 문자열이 반환됩니다.

SUB Main()
    # ID 1는 첫 번째 디렉터리 요소와 일치합니다.

    # ID 1는 첫 번째 디렉터리 요소와 일치합니다.
    VAR name = UO.GetAbilityName(1)
    UO.Print(name)
END SUB
```

**매개변수 및 실행 설명:**

- ID 1는 첫 번째 디렉터리 요소와 일치합니다.

### 역해상도

```vb
# 역해상도
#
# ID 디렉토리에서 무기 능력의 이름을 반환합니다.
#
# String 디렉터리 이름입니다. ID가 1보다 작거나 디렉터리 길이보다 큰 경우 빈 문자열이 반환됩니다.

SUB Main()
    # 이름은 확인자가 찾은 ID를 기반으로 반환됩니다.

    # 이름은 확인자가 찾은 ID를 기반으로 반환됩니다.
    VAR id = UO.GetAbilityID('Armor Ignore')
    IF id > 0 THEN
        UO.Print(UO.GetAbilityName(id))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 이름은 확인자가 찾은 ID를 기반으로 반환됩니다.

### 잘못된 ID

```vb
# 잘못된 ID
#
# ID 디렉토리에서 무기 능력의 이름을 반환합니다.
#
# String 디렉터리 이름입니다. ID가 1보다 작거나 디렉터리 길이보다 큰 경우 빈 문자열이 반환됩니다.

SUB Main()
    # ID 0는 길이가 0인 문자열을 반환합니다.

    # ID 0는 길이가 0인 문자열을 반환합니다.
    VAR name = UO.GetAbilityName(0)
    UO.Print(STR(Len(name)))
END SUB
```

**매개변수 및 실행 설명:**

- ID 0는 길이가 0인 문자열을 반환합니다.

---

[ru](API-UO-GetAbilityName) · [en](API-UO-GetAbilityName-en) · [uk](API-UO-GetAbilityName-uk) · [de](API-UO-GetAbilityName-de) · [fr](API-UO-GetAbilityName-fr) · [it](API-UO-GetAbilityName-it) · [es](API-UO-GetAbilityName-es) · [zh-tw](API-UO-GetAbilityName-zh-tw) · [ja](API-UO-GetAbilityName-ja) · [ko](API-UO-GetAbilityName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
