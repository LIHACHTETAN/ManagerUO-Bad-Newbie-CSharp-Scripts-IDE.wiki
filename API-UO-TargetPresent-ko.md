# UO.TargetPresent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

클라이언트에서 활성 대상 선택 커서를 확인합니다.

## 정확한 구문

```text
UO.TargetPresent() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

Integer 1 — TargetManager.IsTargeting가 설치되었습니다. 0 - 활성 커서가 없습니다. 로컬 callback 시력도 고려됩니다. 이는 serial 또는 대기열 상태 WaitTarget가 아닙니다.

논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

## 동작

- 상태를 한 번 읽습니다. 커서가 나타날 때까지 기다리지 않습니다.
- 게임 작업 후 서버 십자선을 기다리려면 WaitForTarget를 사용하세요. 로컬 결과 ClientRequest* - WaitForClientTargetResponse의 경우.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

클라이언트에서 활성 대상 선택 커서를 확인합니다.

등록된 양식:
```text
UO.TargetPresent() -> Any
```

상태를 한 번 읽습니다. 커서가 나타날 때까지 기다리지 않습니다.

테스트된 조각 C#:
```csharp
case "targetpresent": return new InjectionValue(IsTargeting());
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. IsTargeting

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

게임 작업 후 서버 십자선을 기다리려면 WaitForTarget를 사용하세요. 로컬 결과 ClientRequest* - WaitForClientTargetResponse의 경우.

테스트된 조각 C#:
```csharp
public int IsTargeting() => bridge.IsTargeting();
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `IsTargeting`.

#### 3. IsTargeting

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

게임 작업 후 서버 십자선을 기다리려면 WaitForTarget를 사용하세요. 로컬 결과 ClientRequest* - WaitForClientTargetResponse의 경우.

테스트된 조각 C#:
```csharp
public int IsTargeting() => Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `IsTargeting`.

Integer 1 — TargetManager.IsTargeting가 설치되었습니다. 0 - 활성 커서가 없습니다. 로컬 callback 시력도 고려됩니다. 이는 serial 또는 대기열 상태 WaitTarget가 아닙니다.


## 예제

### 상태 표시

```vb
# 상태 표시
#
# 클라이언트에서 활성 대상 선택 커서를 확인합니다.
#
# Integer 1 — TargetManager.IsTargeting가 설치되었습니다. 0 - 활성 커서가 없습니다. 그것은 또한 고려됩니다
# 로컬 callback 광경. 이는 serial 또는 대기열 상태 WaitTarget가 아닙니다.

SUB Main()
    # 논쟁이 없습니다.
    # 1 또는 0를 출력합니다.

    UO.Print(STR(UO.TargetPresent()))
END SUB
```

**매개변수 및 실행 설명:**

- 논쟁이 없습니다.
- 1 또는 0를 출력합니다.

### 열린 커서 취소

```vb
# 열린 커서 취소
#
# 클라이언트에서 활성 대상 선택 커서를 확인합니다.
#
# Integer 1 — TargetManager.IsTargeting가 설치되었습니다. 0 - 활성 커서가 없습니다. 그것은 또한 고려됩니다
# 로컬 callback 광경. 이는 serial 또는 대기열 상태 WaitTarget가 아닙니다.

SUB Main()
    # 조건은 활성 커서로 확인됩니다.
    # 이 클라이언트의 CancelTarget는 준비된 응답도 지웁니다.

    IF UO.TargetPresent() THEN
        UO.CancelTarget()
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 조건은 활성 커서로 확인됩니다.
- 이 클라이언트의 CancelTarget는 준비된 응답도 지웁니다.

### 게임 작업을 요청한 후

```vb
# 게임 작업을 요청한 후
#
# 클라이언트에서 활성 대상 선택 커서를 확인합니다.
#
# Integer 1 — TargetManager.IsTargeting가 설치되었습니다. 0 - 활성 커서가 없습니다. 그것은 또한 고려됩니다
# 로컬 callback 광경. 이는 serial 또는 대기열 상태 WaitTarget가 아닙니다.

SUB Main()
    # UseSkill는 스킬을 요청하고, WaitForTarget는 3000 ms까지 기다립니다.
    # TargetToObject는 활성 서버 target에만 응답합니다. 시간 초과시 지점은 그렇지 않습니다
    # 실행 중입니다.

    UO.UseSkill('Anatomy')
    IF UO.WaitForTarget(3000) THEN
        IF UO.TargetPresent() THEN
            UO.TargetToObject('self')
        END IF
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- UseSkill는 스킬을 요청하고, WaitForTarget는 3000 ms까지 기다립니다.
- TargetToObject는 활성 서버 target에만 응답합니다. 시간 초과가 있으면 분기가 실행되지 않습니다.

---

[ru](API-UO-TargetPresent) · [en](API-UO-TargetPresent-en) · [uk](API-UO-TargetPresent-uk) · [de](API-UO-TargetPresent-de) · [fr](API-UO-TargetPresent-fr) · [it](API-UO-TargetPresent-it) · [es](API-UO-TargetPresent-es) · [zh-tw](API-UO-TargetPresent-zh-tw) · [ja](API-UO-TargetPresent-ja) · [ko](API-UO-TargetPresent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
