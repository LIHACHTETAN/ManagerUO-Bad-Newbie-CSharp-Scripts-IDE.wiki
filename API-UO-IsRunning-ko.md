# UO.IsRunning

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

마지막으로 알려진 방향 mobile에서 실행 플래그를 확인합니다.

## 정확한 구문

```text
UO.IsRunning(ObjID:Any) -> Integer
```

## 매개변수

- `id` — 특정 개체의 필수 serial/ID: Integer, hex-문자열 또는 별칭 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 또는 이름 AddObject. 이것은 graphic/type가 아닙니다. 지정되지 않은 이름은 0로 확인됩니다. 이 명령은 새로운 target를 열지 않습니다. 인수는 필수입니다. 자신을 위해 self를 전달하십시오.
- `ObjID` — 특정 개체의 필수 serial/ID: Integer, hex-문자열 또는 별칭 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 또는 이름 AddObject. 이것은 graphic/type가 아닙니다. 지정되지 않은 이름은 0로 확인됩니다. 이 명령은 새로운 target를 열지 않습니다. 인수는 필수입니다. 자신을 위해 self를 전달하십시오.
- `MobID` — 특정 개체의 필수 serial/ID: Integer, hex-문자열 또는 별칭 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 또는 이름 AddObject. 이것은 graphic/type가 아닙니다. 지정되지 않은 이름은 0로 확인됩니다. 이 명령은 새로운 target를 열지 않습니다. 인수는 필수입니다. 자신을 위해 self를 전달하십시오.

## 반환값

Integer 1 - 로드된 mobile에는 Direction.Running 속성이 있습니다. Integer 0 - 속성이 누락되었습니다. 개체가 mobile가 아니거나 알 수 없거나 삭제되었습니다. 마지막 실행 플래그는 중지 후에도 유지될 수 있습니다. 이는 경로의 활동이 아니며 속도나 남은 걸음 수가 아닙니다. self를 이동하려면 Moving()도 사용하세요.

논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

## 동작

- 로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동하는 일도 없습니다.
- 결과는 읽는 순간을 가리킨다. WAIT 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.
- 마지막 실행 플래그는 중지 후에도 유지될 수 있습니다. 이는 경로의 활동이 아니며 속도나 남은 걸음 수가 아닙니다. self를 이동하려면 Moving()도 사용하세요.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

마지막으로 알려진 방향 mobile에서 실행 플래그를 확인합니다.

등록된 양식:
```text
UO.IsRunning(ObjID:Any) -> Integer
```

로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동하는 일도 없습니다.

테스트된 조각 C#:
```csharp
case "isrunning": return new InjectionValue(bridge.GetRun(Arg(0, bridge.Self)));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. GetRun

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

결과는 읽는 순간을 가리킨다. WAIT 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.

테스트된 조각 C#:
```csharp
public int GetRun(int id) => Invoke(() => _world.Get(unchecked((uint)id)) is Mobile m && (m.Direction & Direction.Running) != 0 ? 1 : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetRun`.

Integer 1 - 로드된 mobile에는 Direction.Running 속성이 있습니다. Integer 0 - 속성이 누락되었습니다. 개체가 mobile가 아니거나 알 수 없거나 삭제되었습니다. 마지막 실행 플래그는 중지 후에도 유지될 수 있습니다. 이는 경로의 활동이 아니며 속도나 남은 걸음 수가 아닙니다. self를 이동하려면 Moving()도 사용하세요.


## 예제

### 자신의 상태를 확인해보세요

```vb
# 자신의 상태를 확인해보세요
#
# 마지막으로 알려진 방향 mobile에서 실행 플래그를 확인합니다.
#
# Integer 1 - 로드된 mobile에는 Direction.Running 속성이 있습니다. Integer 0 - 서명
# 누락됨, 개체가 mobile가 아님, 알 수 없거나 삭제됨. 실행의 마지막 플래그는 다음과 같습니다.
# 멈춘 후 저장하세요. 이는 경로 활동이 아니며 속도나 수량도 아닙니다.
# 남은 단계. self를 이동하려면 Moving()도 사용하세요.

SUB Main()
    # self 인수는 해당 문자를 명확하게 선택합니다. state - 1/0만 해당.
    # 마지막 실행 플래그는 중지 후에도 유지될 수 있습니다. 이것은 경로 활동이 아니며 속도가 아닙니다.
    # 남은 단계 수가 아닙니다. self를 이동하려면 Moving()도 사용하세요.

    VAR state = UO.IsRunning('self')
    VAR moving = UO.Moving()
    UO.Print('Running flag: ' + STR(state))
    UO.Print('Self movement active: ' + STR(moving))
END SUB
```

**매개변수 및 실행 설명:**

- self 인수는 해당 문자를 명확하게 선택합니다. state - 1/0만 해당.
- 마지막 실행 플래그는 중지 후에도 유지될 수 있습니다. 이는 경로의 활동이 아니며 속도나 남은 걸음 수가 아닙니다. self를 이동하려면 Moving()도 사용하세요.

### 선택된 mobile를 확인하세요

```vb
# 선택된 mobile를 확인하세요
#
# 마지막으로 알려진 방향 mobile에서 실행 플래그를 확인합니다.
#
# Integer 1 - 로드된 mobile에는 Direction.Running 속성이 있습니다. Integer 0 - 서명
# 누락됨, 개체가 mobile가 아님, 알 수 없거나 삭제됨. 실행의 마지막 플래그는 다음과 같습니다.
# 멈춘 후 저장하세요. 이는 경로 활동이 아니며 속도나 수량도 아닙니다.
# 남은 단계. self를 이동하려면 Moving()도 사용하세요.

SUB Main()
    # IsNpc는 항목과 알 수 없는 개체를 제외합니다. target는 라이브 링크가 아닌 하나의 serial를 저장합니다.
    # lasttarget로 변경됩니다.
    # 결과는 Direction.Running 필드를 참조합니다. 데이터는 수신 후에만 업데이트됩니다.
    # 클라이언트의 해당 상태.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.IsRunning(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- IsNpc는 항목과 알 수 없는 개체를 제외합니다. target는 변경되는 lasttarget에 대한 라이브 링크가 아닌 하나의 serial를 저장합니다.
- 결과는 Direction.Running 필드를 참조합니다. 클라이언트가 적절한 상태를 수신한 후에만 데이터가 업데이트됩니다.

### 일시정지 전과 후의 상태 비교

```vb
# 일시정지 전과 후의 상태 비교
#
# 마지막으로 알려진 방향 mobile에서 실행 플래그를 확인합니다.
#
# Integer 1 - 로드된 mobile에는 Direction.Running 속성이 있습니다. Integer 0 - 서명
# 누락됨, 개체가 mobile가 아님, 알 수 없거나 삭제됨. 실행의 마지막 플래그는 다음과 같습니다.
# 멈춘 후 저장하세요. 이는 경로 활동이 아니며 속도나 수량도 아닙니다.
# 남은 단계. self를 이동하려면 Moving()도 사용하세요.

SUB Main()
    # WAIT(500) — 밀리초 단위로 일시 중지됩니다. 이후에는 mobile가 여전히 존재하는지 별도로 확인합니다.
    # 두 사진을 비교합니다. 중간 변화가 누락될 수 있으며 연속적이지 않음
    # 서버 이벤트 구독.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.IsRunning(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.IsRunning(target)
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

[ru](API-UO-IsRunning) · [en](API-UO-IsRunning-en) · [uk](API-UO-IsRunning-uk) · [de](API-UO-IsRunning-de) · [fr](API-UO-IsRunning-fr) · [it](API-UO-IsRunning-it) · [es](API-UO-IsRunning-es) · [zh-tw](API-UO-IsRunning-zh-tw) · [ja](API-UO-IsRunning-ja) · [ko](API-UO-IsRunning-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
