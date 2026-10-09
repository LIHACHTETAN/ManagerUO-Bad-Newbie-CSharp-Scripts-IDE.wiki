# UO.WaitForClientTargetResponse

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

로컬 선택 ClientRequestObjectTarget/ClientRequestTileTarget가 완료될 때까지 기다립니다.

## 정확한 구문

```text
UO.WaitForClientTargetResponse(MaxWaitTimeMS:Any) -> Any
```

## 매개변수

- `MaxWaitTimeMS` — 최대 시간(밀리초)입니다. 0 및 음수 값은 무기한 기다리지 않고 한 번의 확인을 제공합니다.

## 반환값

Integer 1 - 취소를 포함하여 응답이 이미 수신되었습니다. 0 - 시간 초과가 만료되었습니다. 1의 경우에도 ClientTargetResponse의 길이를 확인하세요. 0를 사용하면 커서 자체가 자동으로 닫히지 않습니다.

논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

## 동작

- 대기는 최대 25 ms 간격으로 스크립트 스레드에서 발생하며 스크립트를 중지하면 중단됩니다.
- 이전 ClientRequest*가 없으면 새 선택이 시작되지 않습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

로컬 선택 ClientRequestObjectTarget/ClientRequestTileTarget가 완료될 때까지 기다립니다.

등록된 양식:
```text
UO.WaitForClientTargetResponse(MaxWaitTimeMS:Any) -> Any
```

대기는 최대 25 ms 간격으로 스크립트 스레드에서 발생하며 스크립트를 중지하면 중단됩니다.

테스트된 조각 C#:
```csharp
case "waitforclienttargetresponse": return new InjectionValue(bridge.WaitForClientTargetResponse(Arg(0)));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. WaitForClientTargetResponse

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

이전 ClientRequest*가 없으면 새로운 선택이 시작되지 않습니다.

테스트된 조각 C#:
```csharp
public int WaitForClientTargetResponse(int maxWaitMs)
        {
            DateTime deadline = DateTime.UtcNow.AddMilliseconds(Math.Max(0, maxWaitMs));
            do
            {
                if (_clientTargetResponsePresent) return 1;
                if (DateTime.UtcNow >= deadline) return 0;
                Wait(Math.Min(25, Math.Max(1, maxWaitMs)));
            } while (true);
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `WaitForClientTargetResponse`.

Integer 1 - 취소를 포함하여 응답이 이미 수신되었습니다. 0 - 시간 초과가 만료되었습니다. 1의 경우에도 ClientTargetResponse의 길이를 확인하세요. 0를 사용하면 커서 자체가 자동으로 닫히지 않습니다.


## 예제

### 아이템이나 캐릭터를 선택하세요

```vb
# 아이템이나 캐릭터를 선택하세요
#
# 로컬 선택 ClientRequestObjectTarget/ClientRequestTileTarget가 완료될 때까지 기다립니다.
#
# Integer 1 - 취소를 포함하여 응답이 이미 수신되었습니다. 0 - 시간 초과가 만료되었습니다. 1를 사용하면 모두 동일합니다
# 길이 ClientTargetResponse를 확인하세요. 0를 사용하면 커서 자체가 자동으로 닫히지 않습니다.

SUB Main()
    # 5000 — 클릭 대기 시간 초과(밀리초). 새 쿼리는 이전 결과를 재설정합니다.
    # 5개 필드의 배열은 선택한 개체를 나타냅니다. result[0] - type가 아닌 serial입니다.

    UO.ClientRequestObjectTarget()
    IF UO.WaitForClientTargetResponse(5000) THEN
        VAR result = UO.ClientTargetResponse()
        IF GetArrayLength(result) = 5 THEN
            UO.Print('Serial: ' + UO.Int2Hex(result[0]))
        ELSE
            UO.Print('Selection cancelled')
        END IF
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 5000 — 클릭 대기 시간 초과(밀리초). 새 쿼리는 이전 결과를 재설정합니다.
- 5개 필드의 배열은 선택한 개체를 나타냅니다. result[0] - type가 아닌 serial입니다.

### 선택한 타일의 좌표 읽기

```vb
# 선택한 타일의 좌표 읽기
#
# 로컬 선택 ClientRequestObjectTarget/ClientRequestTileTarget가 완료될 때까지 기다립니다.
#
# Integer 1 - 취소를 포함하여 응답이 이미 수신되었습니다. 0 - 시간 초과가 만료되었습니다. 1를 사용하면 모두 동일합니다
# 길이 ClientTargetResponse를 확인하세요. 0를 사용하면 커서 자체가 자동으로 닫히지 않습니다.

SUB Main()
    # result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. 월드 타일 serial result[0]는 0와 같습니다.
    # 유형, 좌표 및 serial는 별도의 필드입니다. 이 배열에는 정적 레이어 인덱스가 없습니다.

    UO.ClientRequestTileTarget()
    IF UO.WaitForClientTargetResponse(5000) THEN
        VAR result = UO.ClientTargetResponse()
        IF GetArrayLength(result) = 5 THEN
            UO.Print('Type: ' + UO.Int2Hex(result[1]))
            UO.Print(STR(result[2]) + ',' + STR(result[3]) + ',' + STR(result[4]))
        END IF
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. 월드 타일 serial result[0]는 0와 같습니다.
- 유형, 좌표 및 serial는 별도의 필드입니다. 이 배열에는 정적 레이어 인덱스가 없습니다.

### 취소는 응답이지만 객체는 아닙니다.

```vb
# 취소는 응답이지만 객체는 아닙니다.
#
# 로컬 선택 ClientRequestObjectTarget/ClientRequestTileTarget가 완료될 때까지 기다립니다.
#
# Integer 1 - 취소를 포함하여 응답이 이미 수신되었습니다. 0 - 시간 초과가 만료되었습니다. 1를 사용하면 모두 동일합니다
# 길이 ClientTargetResponse를 확인하세요. 0를 사용하면 커서 자체가 자동으로 닫히지 않습니다.

SUB Main()
    # CancelTarget는 로컬 선택을 취소합니다. callback는 빈 결과를 반환합니다.
    # ClientTargetResponsePresent는 1를 제공하지만 배열의 길이는 0입니다. 없이 result[0]에 액세스하지 마십시오.
    # 길이 확인.

    UO.ClientRequestObjectTarget()
    UO.CancelTarget()
    IF UO.ClientTargetResponsePresent() THEN
        VAR result = UO.ClientTargetResponse()
        UO.Print('Fields: ' + STR(GetArrayLength(result)))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- CancelTarget는 로컬 선택을 취소합니다. callback는 빈 결과를 반환합니다.
- ClientTargetResponsePresent는 1를 제공하지만 배열의 길이는 0입니다. 길이를 확인하지 않고 result[0]에 액세스하지 마십시오.

---

[ru](API-UO-WaitForClientTargetResponse) · [en](API-UO-WaitForClientTargetResponse-en) · [uk](API-UO-WaitForClientTargetResponse-uk) · [de](API-UO-WaitForClientTargetResponse-de) · [fr](API-UO-WaitForClientTargetResponse-fr) · [it](API-UO-WaitForClientTargetResponse-it) · [es](API-UO-WaitForClientTargetResponse-es) · [zh-tw](API-UO-WaitForClientTargetResponse-zh-tw) · [ja](API-UO-WaitForClientTargetResponse-ja) · [ko](API-UO-WaitForClientTargetResponse-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
