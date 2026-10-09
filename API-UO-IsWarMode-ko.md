# UO.IsWarMode

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

mobile의 전투 자세를 확인합니다.

## 정확한 구문

```text
UO.IsWarMode(ObjID:Any) -> Integer
```

## 매개변수

- `id` — 특정 개체의 필수 serial/ID: Integer, hex-문자열 또는 별칭 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 또는 이름 AddObject. 이것은 graphic/type가 아닙니다. 지정되지 않은 이름은 0로 확인됩니다. 이 명령은 새로운 target를 열지 않습니다. 인수는 필수입니다. 자신을 위해 self를 전달하십시오.
- `ObjID` — 특정 개체의 필수 serial/ID: Integer, hex-문자열 또는 별칭 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 또는 이름 AddObject. 이것은 graphic/type가 아닙니다. 지정되지 않은 이름은 0로 확인됩니다. 이 명령은 새로운 target를 열지 않습니다. 인수는 필수입니다. 자신을 위해 self를 전달하십시오.
- `MobID` — 특정 개체의 필수 serial/ID: Integer, hex-문자열 또는 별칭 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 또는 이름 AddObject. 이것은 graphic/type가 아닙니다. 지정되지 않은 이름은 0로 확인됩니다. 이 명령은 새로운 target를 열지 않습니다. 인수는 필수입니다. 자신을 위해 self를 전달하십시오.

## 반환값

Integer 1 - 로드된 mobile에는 InWarMode 속성이 있습니다. Integer 0 - 속성이 누락되었습니다. 개체가 mobile가 아니거나 알 수 없거나 삭제되었습니다. 캐릭터가 누구를 공격하고 있는지 알려주지 않으며 전투 모드를 켜지도 않습니다. 외부 모드 읽기는 서버에서 받은 데이터로 제한됩니다.

논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

## 동작

- 로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동하는 일도 없습니다.
- 결과는 읽는 순간을 가리킨다. WAIT 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.
- 캐릭터가 누구를 공격하고 있는지 알려주지 않으며 전투 모드를 켜지도 않습니다. 외부 모드 읽기는 서버에서 받은 데이터로 제한됩니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

mobile의 전투 자세를 확인합니다.

등록된 양식:
```text
UO.IsWarMode(ObjID:Any) -> Integer
```

로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동하는 일도 없습니다.

테스트된 조각 C#:
```csharp
case "iswarmode": return new InjectionValue(arguments.Length > 0 ? bridge.IsWarMode(Arg(0)) : WarMode());
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. WarMode

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

결과는 읽는 순간을 가리킨다. WAIT 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.

테스트된 조각 C#:
```csharp
public void WarMode(int mode) => bridge.WarMode(mode);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `WarMode`.

#### 3. WarMode

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

캐릭터가 누구를 공격하고 있는지 알려주지 않으며 전투 모드를 켜지도 않습니다. 외부 모드 읽기는 서버에서 받은 데이터로 제한됩니다.

테스트된 조각 C#:
```csharp
public int WarMode() => bridge.WarMode();
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `WarMode`.

#### 4. IsWarMode

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

캐릭터가 누구를 공격하고 있는지 알려주지 않으며 전투 모드를 켜지도 않습니다. 외부 모드 읽기는 서버에서 받은 데이터로 제한됩니다.

테스트된 조각 C#:
```csharp
public int IsWarMode(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.InWarMode == true ? 1 : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `IsWarMode`.

#### 5. WarMode

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

캐릭터가 누구를 공격하고 있는지 알려주지 않으며 전투 모드를 켜지도 않습니다. 외부 모드 읽기는 서버에서 받은 데이터로 제한됩니다.

테스트된 조각 C#:
```csharp
public void WarMode(int mode) => Invoke(() =>
        {
            if (_world.Player != null && _world.Player.InWarMode != (mode != 0))
            {
                GameActions.ToggleWarMode(_world.Player);
            }
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `WarMode`.

#### 6. WarMode

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

캐릭터가 누구를 공격하고 있는지 알려주지 않으며 전투 모드를 켜지도 않습니다. 외부 모드 읽기는 서버에서 받은 데이터로 제한됩니다.

테스트된 조각 C#:
```csharp
public int WarMode() => Invoke(() => _world.Player?.InWarMode == true ? 1 : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `WarMode`.

Integer 1 - 로드된 mobile에는 InWarMode 속성이 있습니다. Integer 0 - 속성이 누락되었습니다. 개체가 mobile가 아니거나 알 수 없거나 삭제되었습니다. 캐릭터가 누구를 공격하고 있는지 알려주지 않으며 전투 모드를 켜지도 않습니다. 외부 모드 읽기는 서버에서 받은 데이터로 제한됩니다.


## 예제

### 자신의 상태를 확인해보세요

```vb
# 자신의 상태를 확인해보세요
#
# mobile의 전투 자세를 확인합니다.
#
# Integer 1 - 로드된 mobile에는 InWarMode 속성이 있습니다. Integer 0 - 흔적 없음,
# 개체가 mobile가 아니거나 알 수 없거나 삭제되지 않았습니다. 캐릭터가 누구를 공격하는지 또는 누구를 공격하는지 알려주지 않습니다.
# 전투 모드를 켭니다. 외부 모드 읽기는 서버에서 받은 데이터로 제한됩니다.

SUB Main()
    # self 인수는 해당 문자를 명확하게 선택합니다. state - 1/0만 해당.
    # 캐릭터가 누구를 공격하고 있는지 알려주지 않으며 전투 모드를 켜지도 않습니다. 다른 사람의 모드 읽기
    # 서버에서 받은 데이터에 따라 제한됩니다.

    VAR state = UO.IsWarMode('self')
    IF state THEN
        UO.Print('Combat stance is active')
    ELSE
        UO.Print('Combat stance is inactive')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- self 인수는 해당 문자를 명확하게 선택합니다. state - 1/0만 해당.
- 캐릭터가 누구를 공격하고 있는지 알려주지 않으며 전투 모드를 켜지도 않습니다. 외부 모드 읽기는 서버에서 받은 데이터로 제한됩니다.

### 선택된 mobile를 확인하세요

```vb
# 선택된 mobile를 확인하세요
#
# mobile의 전투 자세를 확인합니다.
#
# Integer 1 - 로드된 mobile에는 InWarMode 속성이 있습니다. Integer 0 - 흔적 없음,
# 개체가 mobile가 아니거나 알 수 없거나 삭제되지 않았습니다. 캐릭터가 누구를 공격하는지 또는 누구를 공격하는지 알려주지 않습니다.
# 전투 모드를 켭니다. 외부 모드 읽기는 서버에서 받은 데이터로 제한됩니다.

SUB Main()
    # IsNpc는 항목과 알 수 없는 개체를 제외합니다. target는 라이브 링크가 아닌 하나의 serial를 저장합니다.
    # lasttarget로 변경됩니다.
    # 결과는 InWarMode 필드를 참조합니다. 데이터는 수신 후에만 업데이트됩니다.
    # 클라이언트의 해당 상태.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.IsWarMode(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- IsNpc는 항목과 알 수 없는 개체를 제외합니다. target는 변경되는 lasttarget에 대한 라이브 링크가 아닌 하나의 serial를 저장합니다.
- 결과는 InWarMode 필드를 참조합니다. 클라이언트가 적절한 상태를 수신한 후에만 데이터가 업데이트됩니다.

### 일시정지 전과 후의 상태 비교

```vb
# 일시정지 전과 후의 상태 비교
#
# mobile의 전투 자세를 확인합니다.
#
# Integer 1 - 로드된 mobile에는 InWarMode 속성이 있습니다. Integer 0 - 흔적 없음,
# 개체가 mobile가 아니거나 알 수 없거나 삭제되지 않았습니다. 캐릭터가 누구를 공격하는지 또는 누구를 공격하는지 알려주지 않습니다.
# 전투 모드를 켭니다. 외부 모드 읽기는 서버에서 받은 데이터로 제한됩니다.

SUB Main()
    # WAIT(500) — 밀리초 단위로 일시 중지됩니다. 이후에는 mobile가 여전히 존재하는지 별도로 확인합니다.
    # 두 사진을 비교합니다. 중간 변화가 누락될 수 있으며 연속적이지 않음
    # 서버 이벤트 구독.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.IsWarMode(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.IsWarMode(target)
            IF before <> after THEN
                UO.Print('Flag changed: ' + STR(before) + ' -> ' + STR(after))
            END IF
        ELSE
            UO.Print('Mobile left the local world')
        END IF
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- WAIT(500) — 밀리초 단위로 일시 중지됩니다. 이후에는 mobile가 여전히 존재하는지 별도로 확인합니다.
- 두 사진을 비교합니다. 중간 변경 사항이 누락될 수 있으며 이는 서버 이벤트에 대한 지속적인 구독이 아닙니다.

---

[ru](API-UO-IsWarMode) · [en](API-UO-IsWarMode-en) · [uk](API-UO-IsWarMode-uk) · [de](API-UO-IsWarMode-de) · [fr](API-UO-IsWarMode-fr) · [it](API-UO-IsWarMode-it) · [es](API-UO-IsWarMode-es) · [zh-tw](API-UO-IsWarMode-zh-tw) · [ja](API-UO-IsWarMode-ja) · [ko](API-UO-IsWarMode-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
