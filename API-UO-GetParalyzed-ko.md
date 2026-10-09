# UO.GetParalyzed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

클라이언트가 현재 알고 있는 mobile의 마비 플래그를 읽습니다.

## 정확한 구문

```text
UO.GetParalyzed() -> Integer
UO.GetParalyzed(value:Any) -> Integer
```

## 매개변수

- `value` — 선택적 mobile serial/ID: 정수, 16진수 문자열, self, lasttarget, 다른 표준 객체 별칭 또는 AddObject 이름입니다. graphic/type이 아닙니다. 생략하면 self를 선택합니다. 해석할 수 없는 별칭은 0이 되며 타깃 커서를 열지 않습니다.

## 반환값

Integer Boolean: 로드된 mobile에 IsParalyzed가 있으면 1 = TRUE입니다. 플래그가 없거나, mobile이 알려지지 않았거나 삭제되었거나, 객체가 아이템이면 0 = FALSE입니다. 남은 마비 시간이 아니며 0이어도 이동이 가능하다는 보장은 없습니다.

## 동작

- Paralyzed로 마비 플래그를 확인합니다. Is/Get 변형, GetParalisa, Frozen, GetLocked도 같은 플래그를 읽습니다.
- 로컬 데이터 조회입니다. 마비를 걸거나 해제하지 않고, 끝날 때까지 기다리지 않으며, 서버에 갱신을 요청하지 않습니다.
- 이 판정에서는 value = TRUE, value = 1, IF value가 같습니다. TRUE/FALSE에는 따옴표를 쓰지 않습니다. 반환값은 플래그이며 수량이나 ID가 아닙니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. RegisterCharacterGetterAliases

클라이언트가 현재 알고 있는 mobile의 마비 플래그를 읽습니다. Paralyzed로 마비 플래그를 확인합니다. Is/Get 변형, GetParalisa, Frozen, GetLocked도 같은 플래그를 읽습니다. 로컬 데이터 조회입니다. 마비를 걸거나 해제하지 않고, 끝날 때까지 기다리지 않으며, 서버에 갱신을 요청하지 않습니다. 이 판정에서는 value = TRUE, value = 1, IF value가 같습니다. TRUE/FALSE에는 따옴표를 쓰지 않습니다. 반환값은 플래그이며 수량이나 ID가 아닙니다.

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

void AddState(Func<int, int> getter, params string[] names)
            {
                AddInteger(() => getter(bridge.Self), names);
                foreach (string shortName in names)
                {
                    string name = "UO." + shortName;
                    if (!metadata.NativeSubrutineExists(name, 1))
                        metadata.Add(new NativeSubrutineDefinition(name,
                            (Func<InjectionValue, int>)(value => getter(GetObject(value)))));
                }
            }

AddState(serial => bridge.GetLocked(serial),
                "Paralyzed", "IsParalyzed", "GetParalyzed",
                "IsParalysed", "GetParalysed", "GetParalisa",
                "Frozen", "IsFrozen", "GetFrozen");
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `RegisterCharacterGetterAliases`.

#### 2. GetLocked

`GetLocked` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `Get`가 호출됩니다.

```csharp
public int GetLocked(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetLocked`.

외부 명령의 결과: Integer Boolean: 1 = TRUE - 로드된 mobile에는 IsParalyzed 플래그가 있습니다. 0 = FALSE - 플래그 없음, mobile가 알 수 없거나 삭제되었거나 개체가 항목입니다. 이것은 마비의 시간이 아니며 0의 결과로 이동하는 능력을 보장하지 않습니다.


## 예제

### TRUE로 자신을 확인하기

```vb
# TRUE로 자신을 확인하기
#
# 클라이언트가 현재 알고 있는 mobile의 마비 플래그를 읽습니다.
#
# Integer Boolean: 로드된 mobile에 IsParalyzed가 있으면 1 = TRUE입니다. 플래그가 없거나, mobile이 알려지지 않았거나 삭제되었거나,
# 객체가 아이템이면 0 = FALSE입니다. 남은 마비 시간이 아니며 0이어도 이동이 가능하다는 보장은 없습니다.

SUB Main()
    # 빈 괄호는 self를 선택합니다. state는 플래그의 한 시점 값을 저장하고 TRUE는 숫자 상수 1입니다.
    # FALSE라도 벽, 스태미나 부족 또는 다른 이동 방해 원인이 있을 수 있습니다.

    VAR state = UO.GetParalyzed()
    IF state = TRUE THEN
        UO.Print('Paralysis flag is set')
    ELSE
        UO.Print('Paralysis flag is absent or unavailable')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 빈 괄호는 self를 선택합니다. state는 플래그의 한 시점 값을 저장하고 TRUE는 숫자 상수 1입니다.
- FALSE라도 벽, 스태미나 부족 또는 다른 이동 방해 원인이 있을 수 있습니다.

### 선택한 mobile 확인하기

```vb
# 선택한 mobile 확인하기
#
# 클라이언트가 현재 알고 있는 mobile의 마비 플래그를 읽습니다.
#
# Integer Boolean: 로드된 mobile에 IsParalyzed가 있으면 1 = TRUE입니다. 플래그가 없거나, mobile이 알려지지 않았거나 삭제되었거나,
# 객체가 아이템이면 0 = FALSE입니다. 남은 마비 시간이 아니며 0이어도 이동이 가능하다는 보장은 없습니다.

SUB Main()
    # target은 마지막 타깃의 serial을 16진수 문자열로 저장합니다. IsNpc는 플레이어를 포함하여 로드된 mobile인지 확인합니다.
    # 인수는 저장된 target을 선택합니다. 커서를 열거나 lasttarget을 변경하지 않습니다.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.GetParalyzed(target)
        UO.Print('Selected mobile paralysis 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- target은 마지막 타깃의 serial을 16진수 문자열로 저장합니다. IsNpc는 플레이어를 포함하여 로드된 mobile인지 확인합니다.
- 인수는 저장된 target을 선택합니다. 커서를 열거나 lasttarget을 변경하지 않습니다.

### 제한을 두고 마비 해제 기다리기

```vb
# 제한을 두고 마비 해제 기다리기
#
# 클라이언트가 현재 알고 있는 mobile의 마비 플래그를 읽습니다.
#
# Integer Boolean: 로드된 mobile에 IsParalyzed가 있으면 1 = TRUE입니다. 플래그가 없거나, mobile이 알려지지 않았거나 삭제되었거나,
# 객체가 아이템이면 0 = FALSE입니다. 남은 마비 시간이 아니며 0이어도 이동이 가능하다는 보장은 없습니다.

SUB Main()
    # 100밀리초 대기를 최대 10회 수행합니다. 인수 없는 호출마다 self를 다시 읽습니다.
    # 반복문 뒤에는 self가 여전히 존재하는지 따로 확인합니다. 약 1초에 실행 시간을 더한 관찰일 뿐이며 회복을 보장하지 않습니다.

    VAR attempts = 0
    WHILE UO.GetParalyzed() = TRUE AND attempts < 10
        WAIT(100)
        attempts = attempts + 1
    WEND
    IF UO.IsNpc('self') THEN
        IF UO.GetParalyzed() = FALSE THEN
            UO.Print('Paralysis flag is clear')
        ELSE
            UO.Print('Still paralyzed')
        END IF
    ELSE
        UO.Print('Self is unavailable')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 100밀리초 대기를 최대 10회 수행합니다. 인수 없는 호출마다 self를 다시 읽습니다.
- 반복문 뒤에는 self가 여전히 존재하는지 따로 확인합니다. 약 1초에 실행 시간을 더한 관찰일 뿐이며 회복을 보장하지 않습니다.

---

[ru](API-UO-GetParalyzed) · [en](API-UO-GetParalyzed-en) · [uk](API-UO-GetParalyzed-uk) · [de](API-UO-GetParalyzed-de) · [fr](API-UO-GetParalyzed-fr) · [it](API-UO-GetParalyzed-it) · [es](API-UO-GetParalyzed-es) · [zh-tw](API-UO-GetParalyzed-zh-tw) · [ja](API-UO-GetParalyzed-ja) · [ko](API-UO-GetParalyzed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
