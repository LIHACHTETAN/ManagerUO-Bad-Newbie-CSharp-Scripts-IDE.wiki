# UO.IsWaitTargetActive

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

준비된 응답이 target 대기열에 남아 있는지 확인합니다.

## 정확한 구문

```text
UO.IsWaitTargetActive() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

Integer 1 - 물체, 타일의 취소되지 않은 지연된 대상이 있거나 다음 광경이 취소되었습니다. 0 - 대기열이 비어 있습니다. 열린 커서가 없습니다. 커서의 경우 TargetPresent/Targeting를 사용하세요.

논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

## 동작

- 전체 클라이언트의 대기열을 읽습니다. 여러 프로시저가 동시에 실행되는 경우 각 프로시저의 응답이 고려됩니다.
- 0은 보류 중인 응답이 없음을 의미합니다. 서버에서 스킬이나 주문의 성공적인 사용을 확인하지는 않습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

준비된 응답이 target 대기열에 남아 있는지 확인합니다.

등록된 양식:
```text
UO.IsWaitTargetActive() -> Any
```

전체 클라이언트의 대기열을 읽습니다. 여러 프로시저가 동시에 실행되는 경우 각 프로시저의 응답이 고려됩니다.

테스트된 조각 C#:
```csharp
case "iswaittargetactive": return new InjectionValue(Waiting());
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. Waiting

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

0은 보류 중인 응답이 없음을 의미합니다. 서버에서 스킬이나 주문의 성공적인 사용을 확인하지는 않습니다.

테스트된 조각 C#:
```csharp
public int Waiting() => bridge.GetWaitTargetQueue().Length > 0 ? 1 : 0;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Waiting`.

#### 3. GetWaitTargetQueue

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

0은 보류 중인 응답이 없음을 의미합니다. 서버에서 스킬이나 주문의 성공적인 사용을 확인하지는 않습니다.

테스트된 조각 C#:
```csharp
public int[] GetWaitTargetQueue() => _manager.GetPendingTargetSerials();
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetWaitTargetQueue`.

Integer 1 - 물체, 타일의 취소되지 않은 지연된 대상이 있거나 다음 광경이 취소되었습니다. 0 - 대기열이 비어 있습니다. 열린 커서가 없습니다. 커서의 경우 TargetPresent/Targeting를 사용하세요.


## 예제

### 준비사항 확인

```vb
# 준비사항 확인
#
# 준비된 응답이 target 대기열에 남아 있는지 확인합니다.
#
# Integer 1 - 취소되지 않은 지연된 물체, 타일 또는 다음 광경의 취소가 있습니다. 0
# — 대기열이 비어 있습니다. 열린 커서가 없습니다. 커서 사용을 위해
# TargetPresent/Targeting.

SUB Main()
    # WaitTargetSelf 이후 및 서버 target 이전에는 1가 예상됩니다.
    # CancelWaitTarget는 대기열을 제거합니다. 다음 검사에서는 0가 제공됩니다.

    UO.WaitTargetSelf()
    UO.Print(STR(UO.IsWaitTargetActive()))
    UO.CancelWaitTarget()
END SUB
```

**매개변수 및 실행 설명:**

- WaitTargetSelf 이후 및 서버 target 이전에는 1가 예상됩니다.
- CancelWaitTarget는 대기열을 제거합니다. 다음 검사에서는 0가 제공됩니다.

### 응답이 소비될 때까지 기다려야 합니다.

```vb
# 응답이 소비될 때까지 기다려야 합니다.
#
# 준비된 응답이 target 대기열에 남아 있는지 확인합니다.
#
# Integer 1 - 취소되지 않은 지연된 물체, 타일 또는 다음 광경의 취소가 있습니다. 0
# — 대기열이 비어 있습니다. 열린 커서가 없습니다. 커서 사용을 위해
# TargetPresent/Targeting.

SUB Main()
    # 수표에는 매개변수가 없습니다. WAIT=50 ms, 최대 20 기대치입니다.
    # 답변이 남아 있으면 취소됩니다. 서버 작업 결과에 대한 확인 추가
    # 별도로.

    VAR attempts = 0
    WHILE UO.IsWaitTargetActive() AND attempts < 20
        WAIT(50)
        attempts = attempts + 1
    WEND
    IF UO.IsWaitTargetActive() THEN
        UO.CancelWaitTarget()
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 수표에는 매개변수가 없습니다. WAIT=50 ms, 최대 20 기대치입니다.
- 답변이 남아 있으면 취소됩니다. 서버 액션 결과에 대한 확인을 별도로 추가합니다.

### 버스트와 시력의 차이점을 보여줍니다.

```vb
# 버스트와 시력의 차이점을 보여줍니다.
#
# 준비된 응답이 target 대기열에 남아 있는지 확인합니다.
#
# Integer 1 - 취소되지 않은 지연된 물체, 타일 또는 다음 광경의 취소가 있습니다. 0
# — 대기열이 비어 있습니다. 열린 커서가 없습니다. 커서 사용을 위해
# TargetPresent/Targeting.

SUB Main()
    # 첫 번째 줄에는 지연된 응답이 표시되고 두 번째 줄에는 시력 상태가 표시됩니다.
    # 커서가 없는 큐와 큐가 없는 커서가 가능합니다. 이 값은 서로 바꿔 사용할 수 없습니다.

    UO.Print('Queued: ' + STR(UO.IsWaitTargetActive()))
    UO.Print('Cursor: ' + STR(UO.TargetPresent()))
END SUB
```

**매개변수 및 실행 설명:**

- 첫 번째 줄에는 지연된 응답이 표시되고 두 번째 줄에는 시력 상태가 표시됩니다.
- 커서가 없는 큐와 큐가 없는 커서가 가능합니다. 이 값은 서로 바꿔 사용할 수 없습니다.

---

[ru](API-UO-IsWaitTargetActive) · [en](API-UO-IsWaitTargetActive-en) · [uk](API-UO-IsWaitTargetActive-uk) · [de](API-UO-IsWaitTargetActive-de) · [fr](API-UO-IsWaitTargetActive-fr) · [it](API-UO-IsWaitTargetActive-it) · [es](API-UO-IsWaitTargetActive-es) · [zh-tw](API-UO-IsWaitTargetActive-zh-tw) · [ja](API-UO-IsWaitTargetActive-ja) · [ko](API-UO-IsWaitTargetActive-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
