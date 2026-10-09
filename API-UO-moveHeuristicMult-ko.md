# UO.moveHeuristicMult

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

경험적 승수 Pathfinder(%)입니다.

## 정확한 구문

```text
UO.moveHeuristicMult() -> Any
UO.moveHeuristicMult(value:Any) -> Any
```

## 매개변수

- `value` — 선택적 새 값입니다. 정수 >=0는 보존됩니다. 적어도 1를 검색하기 전에. 100 값은 일반적인 추정치에 해당합니다. >100는 최소 비용 보장 없이 더 빠른 검색을 선호할 수 있습니다. Optimized=FALSE인 경우 1가 사용됩니다.

## 반환값

Integer는 현재 저장된 값입니다. 인수 없이는 읽기만 합니다. 인수를 사용하면 위의 규칙을 적용한 후 값을 반환합니다. 이것은 움직임의 결과가 아니라 설정입니다.

## 동작

- 설정은 runtime 상태에 저장되며 시작 시 해당 명령에 의해 사용됩니다. 변경 사항은 이미 빌드된 경로를 자동으로 덮어쓰지 않습니다.
- 정상적으로 완료되면 원래 값을 반환하는 것으로 표시됩니다. 충돌 후에는 다음 복구 라인이 실행되지 않습니다.
- 일반 클라이언트 host에서 이 상태 데이터는 manager.GetPersistentState에서 오며 같은 세계·프로필의 스크립트, 채팅, 매크로가 공유합니다. 한 스크립트의 전용 데이터가 아닙니다. 별도 프로세스나 명시적으로 독립된 InjectionRuntimeState는 다른 상태를 씁니다. 프로필 로드·정리로 상태가 바뀔 수 있으며 저장한 serial은 현재 세계에서 검증해야 합니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

경험적 승수 Pathfinder(%)입니다.

등록된 양식:
```text
UO.moveHeuristicMult() -> Any
UO.moveHeuristicMult(value:Any) -> Any
```

설정은 runtime 상태에 저장되며 시작 시 해당 명령에 의해 사용됩니다. 변경 사항은 이미 빌드된 경로를 자동으로 덮어쓰지 않습니다.

테스트된 조각 C#:
```csharp
case "moveheuristicmult": if (arguments.Length > 0) state.MoveHeuristicMultiplier = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveHeuristicMultiplier);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

Integer는 현재 저장된 값입니다. 인수 없이는 읽기만 합니다. 인수를 사용하면 위의 규칙을 적용한 후 값을 반환합니다. 이것은 움직임의 결과가 아니라 설정입니다.


## 예제

### 설정 읽기

```vb
# 설정 읽기
#
# 경험적 승수 Pathfinder(%)입니다.
#
# Integer는 현재 저장된 값입니다. 인수 없이는 읽기만 합니다. 인수 반환 포함
# 규칙을 적용한 후의 값은 더 높습니다. 이것은 움직임의 결과가 아니라 설정입니다.

SUB Main()
    # 인수가 없으며 상태가 변경되지 않습니다.
    # value는 이 설정의 숫자 값입니다.

    VAR value = UO.moveHeuristicMult()
    UO.Print(STR(value))
END SUB
```

**매개변수 및 실행 설명:**

- 인수가 없으며 상태가 변경되지 않습니다.
- value는 이 설정의 숫자 값입니다.

### 명시적 값 설정

```vb
# 명시적 값 설정
#
# 경험적 승수 Pathfinder(%)입니다.
#
# Integer는 현재 저장된 값입니다. 인수 없이는 읽기만 합니다. 인수 반환 포함
# 규칙을 적용한 후의 값은 더 높습니다. 이것은 움직임의 결과가 아니라 설정입니다.

SUB Main()
    # value=100. 정수 >=0는 보존됩니다. 적어도 1를 검색하기 전에. 100 값은 일반적인 값에 해당합니다.
    # 평가; >100는 최소 비용 보장 없이 더 빠른 검색을 선호할 수 있습니다. 언제
    # Optimized=FALSE는 1에서 사용됩니다.
    # applied는 목표의 성공적인 달성이 아닌 저장된 가치를 보여줍니다.

    VAR applied = UO.moveHeuristicMult(100)
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**매개변수 및 실행 설명:**

- value=100. 정수 >=0는 보존됩니다. 적어도 1를 검색하기 전에. 100 값은 일반적인 추정치에 해당합니다. >100는 최소 비용 보장 없이 더 빠른 검색을 선호할 수 있습니다. Optimized=FALSE인 경우 1가 사용됩니다.
- applied는 목표의 성공적인 달성이 아닌 저장된 가치를 보여줍니다.

### 스크립트의 한 섹션에 적용

```vb
# 스크립트의 한 섹션에 적용
#
# 경험적 승수 Pathfinder(%)입니다.
#
# Integer는 현재 저장된 값입니다. 인수 없이는 읽기만 합니다. 인수 반환 포함
# 규칙을 적용한 후의 값은 더 높습니다. 이것은 움직임의 결과가 아니라 설정입니다.

SUB Main()
    # previous는 원래 설정을 저장합니다. NewMoveXY는 3000 ms로 제한됩니다.
    # 마지막 명령은 정상적인 이동 복귀 후 설정을 복원합니다.

    VAR previous = UO.moveHeuristicMult()
    UO.moveHeuristicMult(100)
    VAR ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), TRUE, 0, FALSE, 0, 3000)
    UO.moveHeuristicMult(previous)
    UO.Print(STR(ok))
END SUB
```

**매개변수 및 실행 설명:**

- previous는 원래 설정을 저장합니다. NewMoveXY는 3000 ms로 제한됩니다.
- 마지막 명령은 정상적인 이동 복귀 후 설정을 복원합니다.

---

[ru](API-UO-moveHeuristicMult) · [en](API-UO-moveHeuristicMult-en) · [uk](API-UO-moveHeuristicMult-uk) · [de](API-UO-moveHeuristicMult-de) · [fr](API-UO-moveHeuristicMult-fr) · [it](API-UO-moveHeuristicMult-it) · [es](API-UO-moveHeuristicMult-es) · [zh-tw](API-UO-moveHeuristicMult-zh-tw) · [ja](API-UO-moveHeuristicMult-ja) · [ko](API-UO-moveHeuristicMult-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
