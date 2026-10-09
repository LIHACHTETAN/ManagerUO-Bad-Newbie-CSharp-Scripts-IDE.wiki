# UO.ClientTargetResponsePresent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

마지막 로컬 선택 요청에 대한 응답이 수신되었는지 확인합니다.

## 정확한 구문

```text
UO.ClientTargetResponsePresent() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

Integer 1 - callback가 취소를 포함하여 이미 응답했습니다. 0 - 새로운 선택이 아직 완료되지 않았습니다. 1 값은 객체의 존재를 보장하지 않습니다. 취소되면 ClientTargetResponse는 빈 Array를 반환합니다.

논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

## 동작

- 서버 시야가 있음을 의미하지 않으며 WaitTarget 대기열을 설명하지 않습니다.
- 결과를 읽어도 이 플래그는 지워지지 않습니다. 다음 ClientRequest*에 의해 재설정됩니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

마지막 로컬 선택 요청에 대한 응답이 수신되었는지 확인합니다. 이 단계에서는 `ClientTargetResponsePresent`가 호출됩니다. 서버 시야가 있음을 의미하지 않으며 WaitTarget 대기열을 설명하지 않습니다. 결과를 읽어도 이 플래그는 지워지지 않습니다. 다음 ClientRequest*에 의해 재설정됩니다.

```csharp
case "clienttargetresponsepresent": return new InjectionValue(bridge.ClientTargetResponsePresent());
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. ClientTargetResponsePresent

`ClientTargetResponsePresent` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int ClientTargetResponsePresent() => _clientTargetResponsePresent ? 1 : 0;
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `ClientTargetResponsePresent`.

외부 명령의 결과: Integer 1 - callback가 취소를 포함하여 이미 응답했습니다. 0 - 새로운 선택이 아직 완료되지 않았습니다. 1 값은 객체의 존재를 보장하지 않습니다. 취소되면 ClientTargetResponse는 빈 Array를 반환합니다.


## 예제

### 아이템이나 캐릭터를 선택하세요

```vb
# 아이템이나 캐릭터를 선택하세요
#
# 마지막 로컬 선택 요청에 대한 응답이 수신되었는지 확인합니다.
#
# Integer 1 - callback가 취소를 포함하여 이미 응답했습니다. 0 - 새로운 선택이 아직 완료되지 않았습니다. 1 값은 객체의 존재를 보장하지 않습니다.
# 취소되면 ClientTargetResponse는 빈 Array를 반환합니다.
#
# 논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF
# result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에
# 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

SUB Main()
    # 5000 — 클릭 대기 시간 초과(밀리초). 새 쿼리는 이전 결과를 재설정합니다.
    # 5개 필드의 배열은 선택한 개체를 나타냅니다. result[0] - type가 아닌 serial입니다.

    # 5000 — 클릭 대기 시간 초과(밀리초). 새 쿼리는 이전 결과를 재설정합니다.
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
# 마지막 로컬 선택 요청에 대한 응답이 수신되었는지 확인합니다.
#
# Integer 1 - callback가 취소를 포함하여 이미 응답했습니다. 0 - 새로운 선택이 아직 완료되지 않았습니다. 1 값은 객체의 존재를 보장하지 않습니다.
# 취소되면 ClientTargetResponse는 빈 Array를 반환합니다.
#
# 논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF
# result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에
# 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

SUB Main()
    # result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. 월드 타일 serial result[0]는 0와 같습니다.
    # 유형, 좌표 및 serial는 별도의 필드입니다. 이 배열에는 정적 레이어 인덱스가 없습니다.

    # result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. 월드 타일 serial result[0]는 0와 같습니다.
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
# 마지막 로컬 선택 요청에 대한 응답이 수신되었는지 확인합니다.
#
# Integer 1 - callback가 취소를 포함하여 이미 응답했습니다. 0 - 새로운 선택이 아직 완료되지 않았습니다. 1 값은 객체의 존재를 보장하지 않습니다.
# 취소되면 ClientTargetResponse는 빈 Array를 반환합니다.
#
# 논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF
# result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에
# 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

SUB Main()
    # CancelTarget는 로컬 선택을 취소합니다. callback는 빈 결과를 반환합니다.
    # ClientTargetResponsePresent는 1를 제공하지만 배열의 길이는 0입니다. 길이를 확인하지 않고 result[0]에 액세스하지 마십시오.

    # CancelTarget는 로컬 선택을 취소합니다. callback는 빈 결과를 반환합니다.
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

[ru](API-UO-ClientTargetResponsePresent) · [en](API-UO-ClientTargetResponsePresent-en) · [uk](API-UO-ClientTargetResponsePresent-uk) · [de](API-UO-ClientTargetResponsePresent-de) · [fr](API-UO-ClientTargetResponsePresent-fr) · [it](API-UO-ClientTargetResponsePresent-it) · [es](API-UO-ClientTargetResponsePresent-es) · [zh-tw](API-UO-ClientTargetResponsePresent-zh-tw) · [ja](API-UO-ClientTargetResponsePresent-ja) · [ko](API-UO-ClientTargetResponsePresent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
