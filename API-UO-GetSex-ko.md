# UO.GetSex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

클라이언트 모델에서 성별 및 인종 코드를 읽습니다.

## 정확한 구문

```text
UO.GetSex() -> Integer
```

## 매개변수

매개변수가 없습니다.

## 반환값

Integer - 호환 코드: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male, 5=gargoyle female. 문자가 없는 0도 있으므로 Exists(self)의 사용 가능 여부를 확인하세요. 이것은 단순한 Boolean female가 아닙니다.

## 동작

- 이미 수신된 로컬 데이터를 읽습니다. 요청은 status를 열지 않으며 서버가 업데이트를 보내도록 강제하지 않습니다. 사망, 맵 전환 또는 객체 삭제 후 두 호출 사이에 값이 변경될 수 있습니다.
- 이는 읽기 기능입니다. 결과를 변수에 할당하면 스냅샷이 저장됩니다. 캐릭터의 특성은 바뀌지 않습니다. 이름은 대소문자를 구분하지 않습니다. 필요한 수의 인수와 함께 표시된 형식을 정확하게 사용하십시오.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. RegisterCharacterGetterAliases

클라이언트 모델에서 성별 및 인종 코드를 읽습니다. 이미 수신된 로컬 데이터를 읽습니다. 요청은 status를 열지 않으며 서버가 업데이트를 보내도록 강제하지 않습니다. 사망, 맵 전환 또는 객체 삭제 후 두 호출 사이에 값이 변경될 수 있습니다. 이는 읽기 기능입니다. 결과를 변수에 할당하면 스냅샷이 저장됩니다. 캐릭터의 특성은 바뀌지 않습니다. 이름은 대소문자를 구분하지 않습니다. 필요한 수의 인수와 함께 표시된 형식을 정확하게 사용하십시오.

```csharp
void AddInteger(Func<int> getter, params string[] names)
            {
                foreach (string shortName in names)
                {
                    string name = "UO." + shortName;
                    if (!metadata.NativeSubrutineExists(name, 0))
                        metadata.Add(new NativeSubrutineDefinition(name, getter));
                    if (!metadata.IntrinsicVariableExists(name))
                        metadata.AddIntrinsicVariable(new NativeSubrutineDefinition(name, getter));
                }
            }

AddInteger(() => bridge.Sex, "Sex", "GetSex");
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `RegisterCharacterGetterAliases`.

#### 2. Invoke

클라이언트 모델에서 성별 및 인종 코드를 읽습니다. Integer - 호환 코드: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male, 5=gargoyle female. 문자가 없는 0도 있으므로 Exists(self)의 사용 가능 여부를 확인하세요. 이것은 단순한 Boolean female가 아닙니다.

```csharp
public int Sex => Invoke(() => CurrentPlayer is { } player
            ? Math.Max(0, ((int)player.Race - 1) * 2) + (player.IsFemale ? 1 : 0) : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `Invoke`.

외부 명령 요약: Integer - 호환 코드: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male, 5=gargoyle female. 문자가 없는 0도 있으므로 Exists(self)의 사용 가능 여부를 확인하세요. 이것은 단순한 Boolean female가 아닙니다.


## 예제

### 캐릭터의 현재 값을 표시합니다.

```vb
# 캐릭터의 현재 값을 표시합니다.
#
# 클라이언트 모델에서 성별 및 인종 코드를 읽습니다.
#
# Integer - 호환 코드: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male,
# 5=gargoyle female. 문자가 없는 0도 있으므로 Exists(self)의 사용 가능 여부를 확인하세요. 이것은 단순한 Boolean female가 아닙니다.

SUB Main()
    # 인수가 없는 호출은 self를 참조합니다. 성별과 인종 코드는 value에 저장됩니다.
    # STR는 출력할 숫자를 변환하고 결과의 의미를 변경하지 않습니다.

    # 인수가 없는 호출은 self를 참조합니다. 성별과 인종 코드는 value에 저장됩니다.
    VAR value = UO.GetSex()
    UO.Print('GetSex: ' + STR(value))
END SUB
```

**매개변수 및 실행 설명:**

- 인수가 없는 호출은 self를 참조합니다. 성별과 인종 코드는 value에 저장됩니다.
- STR는 출력할 숫자를 변환하고 결과의 의미를 변경하지 않습니다.

### 애플리케이션 검증에 가치 사용

```vb
# 애플리케이션 검증에 가치 사용
#
# 클라이언트 모델에서 성별 및 인종 코드를 읽습니다.
#
# Integer - 호환 코드: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male,
# 5=gargoyle female. 문자가 없는 0도 있으므로 Exists(self)의 사용 가능 여부를 확인하세요. 이것은 단순한 Boolean female가 아닙니다.

SUB Main()
    # 인수 없이 값을 한 번 읽습니다. 성별 및 인종 코드는 표시된 계산 또는 조건에 사용됩니다.
    # 숫자 임계값은 스크립트 조건의 예이며 새로운 클라이언트 제한이 아닙니다. 필드에는 위에 설명된 서버 단위 및 제한 사항이 저장됩니다.

    # 인수 없이 값을 한 번 읽습니다. 성별 및 인종 코드는 표시된 계산 또는 조건에 사용됩니다.
    VAR value = UO.GetSex()
    IF value = 4 OR value = 5 THEN
        UO.Print('Gargoyle sex/race code')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 인수 없이 값을 한 번 읽습니다. 성별 및 인종 코드는 표시된 계산 또는 조건에 사용됩니다.
- 숫자 임계값은 스크립트 조건의 예이며 새로운 클라이언트 제한이 아닙니다. 필드에는 위에 설명된 서버 단위 및 제한 사항이 저장됩니다.

### 1초 만에 변화를 확인하세요

```vb
# 1초 만에 변화를 확인하세요
#
# 클라이언트 모델에서 성별 및 인종 코드를 읽습니다.
#
# Integer - 호환 코드: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male,
# 5=gargoyle female. 문자가 없는 0도 있으므로 Exists(self)의 사용 가능 여부를 확인하세요. 이것은 단순한 Boolean female가 아닙니다.

SUB Main()
    # 인수가 없는 두 호출 모두 현재 값을 읽습니다. WAIT(1000)는 스냅샷 사이에 밀리초 단위로 일시 중지를 제공합니다.
    # 변경 사항이 비교됩니다: 성별 및 인종 코드. 예는 세상의 어떤 것도 바꾸지 않으며 끝없이 기다리지도 않습니다. 이 초 내의 이벤트가 누락될 수 있습니다.

    # 인수가 없는 두 호출 모두 현재 값을 읽습니다. WAIT(1000)는 스냅샷 사이에 밀리초 단위로 일시 중지를 제공합니다.
    VAR before = UO.GetSex()
    WAIT(1000)
    VAR after = UO.GetSex()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 인수가 없는 두 호출 모두 현재 값을 읽습니다. WAIT(1000)는 스냅샷 사이에 밀리초 단위로 일시 중지를 제공합니다.
- 변경 사항이 비교됩니다: 성별 및 인종 코드. 예는 세상의 어떤 것도 바꾸지 않으며 끝없이 기다리지도 않습니다. 이 초 내의 이벤트가 누락될 수 있습니다.

---

[ru](API-UO-GetSex) · [en](API-UO-GetSex-en) · [uk](API-UO-GetSex-uk) · [de](API-UO-GetSex-de) · [fr](API-UO-GetSex-fr) · [it](API-UO-GetSex-it) · [es](API-UO-GetSex-es) · [zh-tw](API-UO-GetSex-zh-tw) · [ja](API-UO-GetSex-ja) · [ko](API-UO-GetSex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
