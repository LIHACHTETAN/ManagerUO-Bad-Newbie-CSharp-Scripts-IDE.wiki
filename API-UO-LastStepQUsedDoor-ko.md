# UO.LastStepQUsedDoor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

마지막 명령 StepQ를 사용하여 문 열기 시도 표시를 읽거나 수동으로 변경합니다.

## 정확한 구문

```text
UO.LastStepQUsedDoor() -> Any
UO.LastStepQUsedDoor(value:Any) -> Any
```

## 매개변수

- `value` — 선택적 정수입니다. 정확히 이 숫자는 인수와 함께 저장됩니다. 인수가 없으면 읽기가 수행됩니다.

## 반환값

Integer — 저장된 마크. 일반적인 StepQ는 이를 0로 재설정하고 moveOpenDoor가 활성화되면 TryOpenDoorForStep의 결과를 기록합니다. 시도가 감지되면 1, 그렇지 않으면 0입니다. 수동 양식에서는 다른 번호를 허용합니다. 이것은 serial 문이나 열림 확인이 아닙니다.

## 동작

- 검사는 서버에서 도어 상태를 읽지 않습니다. 대체 호출 OpenDoor는 0 표시를 변경하지 않습니다.
- StepQ가 연결/내구성으로 인해 조기에 실패할 경우 아직 재설정이 수행되지 않으므로 이전 값이 남아 있을 수 있습니다.
- 일반 클라이언트 host에서 이 상태 데이터는 manager.GetPersistentState에서 오며 같은 세계·프로필의 스크립트, 채팅, 매크로가 공유합니다. 한 스크립트의 전용 데이터가 아닙니다. 별도 프로세스나 명시적으로 독립된 InjectionRuntimeState는 다른 상태를 씁니다. 프로필 로드·정리로 상태가 바뀔 수 있으며 저장한 serial은 현재 세계에서 검증해야 합니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

마지막 명령 StepQ로 문을 열려고 시도한 표시를 읽거나 수동으로 변경합니다.

등록된 양식:
```text
UO.LastStepQUsedDoor() -> Any
UO.LastStepQUsedDoor(value:Any) -> Any
```

검사는 서버에서 도어 상태를 읽지 않습니다. 백업 호출 OpenDoor는 0 표시를 변경하지 않습니다.

테스트된 조각 C#:
```csharp
case "laststepquseddoor":
                    if (arguments.Length > 0) state.LastStepUsedDoor = Arg(0);
                    return new InjectionValue(state.LastStepUsedDoor);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

Integer — 저장된 마크. 일반적인 StepQ는 이를 0로 재설정하고 moveOpenDoor가 활성화되면 TryOpenDoorForStep의 결과를 기록합니다. 시도가 감지되면 1, 그렇지 않으면 0입니다. 수동 양식에서는 다른 번호를 허용합니다. 이것은 serial 문이나 열림 확인이 아닙니다.


## 예제

### 읽기 표시

```vb
# 읽기 표시
#
# 마지막 명령 StepQ를 사용하여 문 열기 시도 표시를 읽거나 수동으로 변경합니다.
#
# Integer — 저장된 마크. 일반적인 StepQ는 0로 재설정하고 moveOpenDoor가 켜지면
# 시도가 감지되면 결과 TryOpenDoorForStep: 1를 기록하고 그렇지 않으면 0를 기록합니다. 수동 양식
# 다른 번호를 허용합니다. 이것은 serial 문이나 열림 확인이 아닙니다.

SUB Main()
    # 인수가 없으면 저장된 숫자를 읽습니다.
    # UseObject에는 ID로 사용하지 마십시오.

    UO.Print(STR(UO.LastStepQUsedDoor()))
END SUB
```

**매개변수 및 실행 설명:**

- 인수가 없으면 저장된 숫자를 읽습니다.
- UseObject에는 ID로 사용하지 마십시오.

### 단계를 시도하기 전에 재설정

```vb
# 단계를 시도하기 전에 재설정
#
# 마지막 명령 StepQ를 사용하여 문 열기 시도 표시를 읽거나 수동으로 변경합니다.
#
# Integer — 저장된 마크. 일반적인 StepQ는 0로 재설정하고 moveOpenDoor가 켜지면
# 시도가 감지되면 결과 TryOpenDoorForStep: 1를 기록하고 그렇지 않으면 0를 기록합니다. 수동 양식
# 다른 번호를 허용합니다. 이것은 serial 문이나 열림 확인이 아닙니다.

SUB Main()
    # value=0는 이전 표시를 지웁니다. direction=2 - E; run=FALSE.
    # 결과 StepQ와 도어 마크는 다른 의미를 갖습니다.

    UO.LastStepQUsedDoor(0)
    VAR status = UO.StepQ(2, FALSE)
    UO.Print(STR(UO.LastStepQUsedDoor()))
END SUB
```

**매개변수 및 실행 설명:**

- value=0는 이전 표시를 지웁니다. direction=2 - E; run=FALSE.
- 결과 StepQ와 도어 마크는 다른 의미를 갖습니다.

### 저장 및 복원 표시

```vb
# 저장 및 복원 표시
#
# 마지막 명령 StepQ를 사용하여 문 열기 시도 표시를 읽거나 수동으로 변경합니다.
#
# Integer — 저장된 마크. 일반적인 StepQ는 0로 재설정하고 moveOpenDoor가 켜지면
# 시도가 감지되면 결과 TryOpenDoorForStep: 1를 기록하고 그렇지 않으면 0를 기록합니다. 수동 양식
# 다른 번호를 허용합니다. 이것은 serial 문이나 열림 확인이 아닙니다.

SUB Main()
    # previous — 저장된 값.
    # 수동 복구는 도어에 대해 어떤 작업도 수행하지 않습니다.

    VAR previous = UO.LastStepQUsedDoor()
    UO.LastStepQUsedDoor(0)
    UO.Print(STR(UO.LastStepQUsedDoor()))
    UO.LastStepQUsedDoor(previous)
END SUB
```

**매개변수 및 실행 설명:**

- previous — 저장된 값.
- 수동 복구는 도어에 대해 어떤 작업도 수행하지 않습니다.

---

[ru](API-UO-LastStepQUsedDoor) · [en](API-UO-LastStepQUsedDoor-en) · [uk](API-UO-LastStepQUsedDoor-uk) · [de](API-UO-LastStepQUsedDoor-de) · [fr](API-UO-LastStepQUsedDoor-fr) · [it](API-UO-LastStepQUsedDoor-it) · [es](API-UO-LastStepQUsedDoor-es) · [zh-tw](API-UO-LastStepQUsedDoor-zh-tw) · [ja](API-UO-LastStepQUsedDoor-ja) · [ko](API-UO-LastStepQUsedDoor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
