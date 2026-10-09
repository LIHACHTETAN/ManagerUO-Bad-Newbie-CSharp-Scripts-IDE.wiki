# UO.IsParalyzed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

클라이언트가 현재 알고 있는 mobile의 마비 플래그를 읽습니다.

## 정확한 구문

```text
UO.IsParalyzed() -> Integer
UO.IsParalyzed(ObjID:Any) -> Integer
```

## 매개변수

- `ObjID` — 선택적 mobile serial/ID: 정수, 16진수 문자열, self, lasttarget, 다른 표준 객체 별칭 또는 AddObject 이름입니다. graphic/type이 아닙니다. 생략하면 self를 선택합니다. 해석할 수 없는 별칭은 0이 되며 타깃 커서를 열지 않습니다.

## 반환값

Integer Boolean: 로드된 mobile에 IsParalyzed가 있으면 1 = TRUE입니다. 플래그가 없거나, mobile이 알려지지 않았거나 삭제되었거나, 객체가 아이템이면 0 = FALSE입니다. 남은 마비 시간이 아니며 0이어도 이동이 가능하다는 보장은 없습니다.

## 동작

- Paralyzed로 마비 플래그를 확인합니다. Is/Get 변형, GetParalisa, Frozen, GetLocked도 같은 플래그를 읽습니다.
- 로컬 데이터 조회입니다. 마비를 걸거나 해제하지 않고, 끝날 때까지 기다리지 않으며, 서버에 갱신을 요청하지 않습니다.
- 이 판정에서는 value = TRUE, value = 1, IF value가 같습니다. TRUE/FALSE에는 따옴표를 쓰지 않습니다. 반환값은 플래그이며 수량이나 ID가 아닙니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. RegisterCharacterGetterAliases

클라이언트에 알려진 캐릭터의 마비 플래그를 확인합니다.

등록된 양식:
```text
UO.IsParalyzed() -> Integer
UO.IsParalyzed(ObjID:Any) -> Integer
```

마비 플래그를 테스트하려면 Paralyzed를 사용하세요. 변형 Is/Get, GetParalisa, Frozen 및 GetLocked는 동일한 플래그를 읽습니다.

테스트된 조각 C#:
```csharp
            AddState(serial => bridge.GetLocked(serial),
                "Paralyzed", "IsParalyzed", "GetParalyzed",
                "IsParalysed", "GetParalysed", "GetParalisa",
                "Frozen", "IsFrozen", "GetFrozen");
            AddState(serial => bridge.Flying(serial), "Flying", "IsFlying", "GetFlying");
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `RegisterCharacterGetterAliases`.

#### 2. ExecuteClientApiCompatibility

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

이 명령은 로컬 데이터만 읽습니다. 마비를 적용하거나 제거하지 않으며, 마비가 끝날 때까지 기다리지 않으며, 서버에 업데이트 요청을 보내지 않습니다.

테스트된 조각 C#:
```csharp
case "isparalyzed": return new InjectionValue(bridge.GetLocked(Arg(0, bridge.Self)));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 3. Dead

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

이 확인 결과 value = TRUE, value = 1 및 IF value 조건은 동일합니다. TRUE/FALSE는 ​​따옴표 없이 작성됩니다. 값은 수량이나 ID가 아닌 플래그의 의미를 유지합니다.

확인된 조각 C#:
```csharp
public int Dead() => Invoke(() => _world.Player?.IsDead == true ? 1 : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `Dead`.

#### 4. IsDead

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

이 확인 결과 value = TRUE, value = 1 및 IF value 조건은 동일합니다. TRUE/FALSE는 ​​따옴표 없이 작성됩니다. 값은 수량이나 ID가 아닌 플래그의 의미를 유지합니다.

확인된 조각 C#:
```csharp
public int IsDead(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsDead == true ? 1 : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `IsDead`.

#### 5. GetHP

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

이 확인 결과 value = TRUE, value = 1 및 IF value 조건은 동일합니다. TRUE/FALSE는 ​​따옴표 없이 작성됩니다. 값은 수량이나 ID가 아닌 플래그의 의미를 유지합니다.

확인된 조각 C#:
```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetHP`.

#### 6. GetMaxHP

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

이 확인 결과 value = TRUE, value = 1 및 IF value 조건은 동일합니다. TRUE/FALSE는 ​​따옴표 없이 작성됩니다. 값은 수량이나 ID가 아닌 플래그의 의미를 유지합니다.

확인된 조각 C#:
```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetMaxHP`.

#### 7. GetX

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

이 확인 결과 value = TRUE, value = 1 및 IF value 조건은 동일합니다. TRUE/FALSE는 ​​따옴표 없이 작성됩니다. 값은 수량이나 ID가 아닌 플래그의 의미를 유지합니다.

확인된 조각 C#:
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetX`.

#### 8. GetY

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

이 확인 결과 value = TRUE, value = 1 및 IF value 조건은 동일합니다. TRUE/FALSE는 ​​따옴표 없이 작성됩니다. 값은 수량이나 ID가 아닌 플래그의 의미를 유지합니다.

확인된 조각 C#:
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetY`.

#### 9. GetZ

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

이 확인 결과 value = TRUE, value = 1 및 IF value 조건은 동일합니다. TRUE/FALSE는 ​​따옴표 없이 작성됩니다. 값은 수량이나 ID가 아닌 플래그의 의미를 유지합니다.

확인된 조각 C#:
```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetZ`.

#### 10. GetDir

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

이 확인 결과 value = TRUE, value = 1 및 IF value 조건은 동일합니다. TRUE/FALSE는 ​​따옴표 없이 작성됩니다. 값은 수량이나 ID가 아닌 플래그의 의미를 유지합니다.

확인된 조각 C#:
```csharp
public int GetDir(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetDir`.

#### 11. GetNotoriety

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

이 확인 결과 value = TRUE, value = 1 및 IF value 조건은 동일합니다. TRUE/FALSE는 ​​따옴표 없이 작성됩니다. 값은 수량이나 ID가 아닌 플래그의 의미를 유지합니다.

확인된 조각 C#:
```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetNotoriety`.

#### 12. Exists

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

이 확인 결과 value = TRUE, value = 1 및 IF value 조건은 동일합니다. TRUE/FALSE는 ​​따옴표 없이 작성됩니다. 값은 수량이나 ID가 아닌 플래그의 의미를 유지합니다.

확인된 조각 C#:
```csharp
public int Exists(int id) => Invoke(() => _world.Get((uint)id) != null ? 1 : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `Exists`.

#### 13. Hidden

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

이 확인 결과 value = TRUE, value = 1 및 IF value 조건은 동일합니다. TRUE/FALSE는 ​​따옴표 없이 작성됩니다. 값은 수량이나 ID가 아닌 플래그의 의미를 유지합니다.

확인된 조각 C#:
```csharp
public int Hidden(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsHidden == true ? 1 : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `Hidden`.

#### 14. Poisoned

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

이 확인 결과 value = TRUE, value = 1 및 IF value 조건은 동일합니다. TRUE/FALSE는 ​​따옴표 없이 작성됩니다. 값은 수량이나 ID가 아닌 플래그의 의미를 유지합니다.

확인된 조각 C#:
```csharp
public int Poisoned(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsPoisoned == true ? 1 : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `Poisoned`.

#### 15. GetLocked

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

이 확인 결과 value = TRUE, value = 1 및 IF value 조건은 동일합니다. TRUE/FALSE는 ​​따옴표 없이 작성됩니다. 값은 수량이나 ID가 아닌 플래그의 의미를 유지합니다.

확인된 조각 C#:
```csharp
public int GetLocked(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetLocked`.

#### 16. Flying

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

이 확인 결과 value = TRUE, value = 1 및 IF value 조건은 동일합니다. TRUE/FALSE는 ​​따옴표 없이 작성됩니다. 값은 수량이나 ID가 아닌 플래그의 의미를 유지합니다.

확인된 조각 C#:
```csharp
public int Flying(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFlying == true ? 1 : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `Flying`.

#### 17. IsMoving

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

이 확인 결과 value = TRUE, value = 1 및 IF value 조건은 동일합니다. TRUE/FALSE는 ​​따옴표 없이 작성됩니다. 값은 수량이나 ID가 아닌 플래그의 의미를 유지합니다.

확인된 조각 C#:
```csharp
public int IsMoving() => Invoke(() => _world.Player != null && (_world.Player.Pathfinder.AutoWalking || _world.Player.Steps.Count > 0) ? 1 : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `IsMoving`.

#### 18. IsOnline

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

이 확인 결과 value = TRUE, value = 1 및 IF value 조건은 동일합니다. TRUE/FALSE는 ​​따옴표 없이 작성됩니다. 값은 수량이나 ID가 아닌 플래그의 의미를 유지합니다.

확인된 조각 C#:
```csharp
public int IsOnline() => Invoke(() =>
            _world.InGame && NetClient.Socket.IsConnected ? 1 : 0
        );
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `IsOnline`.

#### 19. GetName

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

이 확인 결과 value = TRUE, value = 1 및 IF value 조건은 동일합니다. TRUE/FALSE는 ​​따옴표 없이 작성됩니다. 값은 수량이나 ID가 아닌 플래그의 의미를 유지합니다.

확인된 조각 C#:
```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetName`.

Integer Boolean: 1 = TRUE - 로드된 mobile에는 IsParalyzed 플래그가 있습니다. 0 = FALSE - 플래그 없음, mobile가 알 수 없거나 삭제되었거나 개체가 항목입니다. 이것은 마비의 시간이 아니며 0의 결과로 이동하는 능력을 보장하지 않습니다.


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

    VAR state = UO.IsParalyzed()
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
        VAR state = UO.IsParalyzed(target)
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
    WHILE UO.IsParalyzed() = TRUE AND attempts < 10
        WAIT(100)
        attempts = attempts + 1
    WEND
    IF UO.IsNpc('self') THEN
        IF UO.IsParalyzed() = FALSE THEN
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

[ru](API-UO-IsParalyzed) · [en](API-UO-IsParalyzed-en) · [uk](API-UO-IsParalyzed-uk) · [de](API-UO-IsParalyzed-de) · [fr](API-UO-IsParalyzed-fr) · [it](API-UO-IsParalyzed-it) · [es](API-UO-IsParalyzed-es) · [zh-tw](API-UO-IsParalyzed-zh-tw) · [ja](API-UO-IsParalyzed-ja) · [ko](API-UO-IsParalyzed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
