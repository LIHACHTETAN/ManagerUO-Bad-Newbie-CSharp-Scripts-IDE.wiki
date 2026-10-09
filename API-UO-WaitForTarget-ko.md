# UO.WaitForTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

제한 시간 내에 활성 대상 커서가 나타날 때까지 기다립니다.

## 정확한 구문

```text
UO.WaitForTarget(MaxWaitTimeMS:Any) -> Any
```

## 매개변수

- `MaxWaitTimeMS` — 최대 대기 시간(밀리초)입니다. 0과 음수 값은 즉시 확인을 제공합니다. 끝없는 기다림이 아닙니다.

## 반환값

Integer 1 — 확인 중에 커서가 활성화되었습니다. 0 - 커서 없이 시간 초과되었습니다. 로컬 callback 조준경도 이 테스트를 만족합니다. 이것은 준비된 WaitTarget의 사용을 확인하는 것이 아닙니다. 자동 응답은 확인하기 전에 이미 커서를 사용할 수 있습니다.

논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

## 동작

- 검사는 스크립트 스레드에서 최대 25 ms 동안 일시 중지하여 수행되며 이를 중지하면 중단될 수 있습니다.
- 메서드 자체는 십자선을 생성하거나 대상을 선택하지 않습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

제한 시간 내에 활성 대상 커서가 나타날 때까지 기다립니다.

등록된 양식:
```text
UO.WaitForTarget(MaxWaitTimeMS:Any) -> Any
```

검사는 스크립트 스레드에서 최대 25 ms의 일시 중지로 수행되며 이를 중지하여 중단할 수 있습니다.

테스트된 조각 C#:
```csharp
case "waitfortarget": return new InjectionValue(bridge.WaitUntilTargeting(Arg(0)));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. WaitUntilTargeting

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

메서드 자체는 십자선을 생성하거나 대상을 선택하지 않습니다.

테스트된 조각 C#:
```csharp
public int WaitUntilTargeting(int maxWaitMs)
        {
            DateTime deadline = DateTime.UtcNow.AddMilliseconds(Math.Max(0, maxWaitMs));
            do
            {
                if (IsTargeting() != 0) return 1;
                if (DateTime.UtcNow >= deadline) return 0;
                Wait(Math.Min(25, Math.Max(1, maxWaitMs)));
            } while (true);
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `WaitUntilTargeting`.

Integer 1 — 확인 중에 커서가 활성화되었습니다. 0 - 커서 없이 시간 초과되었습니다. 로컬 callback 조준경도 이 테스트를 만족합니다. 이것은 준비된 WaitTarget의 사용을 확인하는 것이 아닙니다. 자동 응답은 확인하기 전에 이미 커서를 사용할 수 있습니다.


## 예제

### 스킬시력을 기대하세요

```vb
# 스킬시력을 기대하세요
#
# 제한 시간 내에 활성 대상 커서가 나타날 때까지 기다립니다.
#
# Integer 1 — 테스트 중에 커서가 활성화되었습니다. 0 - 커서 없이 시간 초과되었습니다. 현지의
# callback 조준경도 이 테스트를 만족합니다. 이는 사용 증명이 아닙니다.
# WaitTarget에 의해 준비됨: 자동 응답은 확인하기 전에 이미 커서를 사용할 수 있습니다.

SUB Main()
    # MaxWaitTimeMS=3000이면 self가 선택됩니다.
    # WaitTargetSelf는 사전 설정되어 있지 않습니다. 이 예는 명시적으로 응답합니다.

    UO.UseSkill('Anatomy')
    IF UO.WaitForTarget(3000) THEN
        UO.TargetToObject('self')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- MaxWaitTimeMS=3000이면 self가 선택됩니다.
- WaitTargetSelf는 사전 설정되어 있지 않습니다. 이 예는 명시적으로 응답합니다.

### 수표 1개

```vb
# 수표 1개
#
# 제한 시간 내에 활성 대상 커서가 나타날 때까지 기다립니다.
#
# Integer 1 — 테스트 중에 커서가 활성화되었습니다. 0 - 커서 없이 시간 초과되었습니다. 현지의
# callback 조준경도 이 테스트를 만족합니다. 이는 사용 증명이 아닙니다.
# WaitTarget에 의해 준비됨: 자동 응답은 확인하기 전에 이미 커서를 사용할 수 있습니다.

SUB Main()
    # MaxWaitTimeMS=0.
    # ready - 1 또는 0; 긴 멈춤이 없습니다.

    VAR ready = UO.WaitForTarget(0)
    UO.Print(STR(ready))
END SUB
```

**매개변수 및 실행 설명:**

- MaxWaitTimeMS=0.
- ready - 1 또는 0; 긴 멈춤이 없습니다.

### 시간 초과 처리

```vb
# 시간 초과 처리
#
# 제한 시간 내에 활성 대상 커서가 나타날 때까지 기다립니다.
#
# Integer 1 — 테스트 중에 커서가 활성화되었습니다. 0 - 커서 없이 시간 초과되었습니다. 현지의
# callback 조준경도 이 테스트를 만족합니다. 이는 사용 증명이 아닙니다.
# WaitTarget에 의해 준비됨: 자동 응답은 확인하기 전에 이미 커서를 사용할 수 있습니다.

SUB Main()
    # 500 - 0.5초.
    # 시력이 없으면 작업이 실패하거나 자동 처리가 실패할 수 있습니다. 확인
    # 게임 잡지.

    IF UO.WaitForTarget(500) = 0 THEN
        UO.CancelWaitTarget()
        UO.Print('Cursor did not arrive')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 500 - 0.5초.
- 시력이 없다는 것은 작업이 실패했거나 자동으로 처리되고 있음을 의미할 수 있습니다. 게임 로그를 확인하세요.

---

[ru](API-UO-WaitForTarget) · [en](API-UO-WaitForTarget-en) · [uk](API-UO-WaitForTarget-uk) · [de](API-UO-WaitForTarget-de) · [fr](API-UO-WaitForTarget-fr) · [it](API-UO-WaitForTarget-it) · [es](API-UO-WaitForTarget-es) · [zh-tw](API-UO-WaitForTarget-zh-tw) · [ja](API-UO-WaitForTarget-ja) · [ko](API-UO-WaitForTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
