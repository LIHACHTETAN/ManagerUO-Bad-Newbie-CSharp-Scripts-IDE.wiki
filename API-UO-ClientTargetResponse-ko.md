# UO.ClientTargetResponse

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

마지막 로컬 ClientRequest*의 결과를 배열에 복사합니다.

## 정확한 구문

```text
UO.ClientTargetResponse() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

5개의 Integer 중 Array: [0]=serial 객체(지면 근처/정적 0), [1]=graphic/type, [2]=X, [3]=Y, [4]=Z. 선택 전, 새 요청으로 재설정된 후, 취소 또는 부적절한 선택 시 빈 배열이 반환됩니다. hue, map, 정적 레이어 인덱스 및 land/static 속성이 누락되었습니다. 이것은 명명된 필드가 있는 개체가 아닙니다.

## 동작

- 읽기는 결과를 소비하지 않으며 다시 읽을 수 있습니다. 새로운 ClientRequest*가 이를 대체합니다.
- 인덱스에 액세스하기 전에 항상 GetArrayLength(result)=5를 확인하세요.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

마지막 로컬 ClientRequest*의 결과를 배열에 복사합니다. 이 단계에서는 `ClientTargetResponse`가 호출됩니다. 읽기는 결과를 소비하지 않으며 다시 읽을 수 있습니다. 새로운 ClientRequest*가 이를 대체합니다. 인덱스에 액세스하기 전에 항상 GetArrayLength(result)=5를 확인하세요.

```csharp
case "clienttargetresponse":
                    return new InjectionValue(bridge.ClientTargetResponse().Select(value => new InjectionValue(value)).ToArray());
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. ClientTargetResponse

`ClientTargetResponse` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int[] ClientTargetResponse() => _clientTargetResponse.ToArray();
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `ClientTargetResponse`.

외부 명령의 결과: 5개 Integer 중 Array: [0]=serial 객체(지면 근처/정적 0), [1]=graphic/type, [2]=X, [3]=Y, [4]=Z. 선택 전, 새 요청으로 재설정된 후, 취소 또는 부적절한 선택 시 빈 배열이 반환됩니다. hue, map, 정적 레이어 인덱스 및 land/static 속성이 누락되었습니다. 이것은 명명된 필드가 있는 개체가 아닙니다.


## 예제

### 아이템이나 캐릭터를 선택하세요

```vb
# 아이템이나 캐릭터를 선택하세요
#
# 마지막 로컬 ClientRequest*의 결과를 배열에 복사합니다.
#
# 5개의 Integer 중 Array: [0]=serial 객체(지면 근처/정적 0), [1]=graphic/type, [2]=X, [3]=Y, [4]=Z. 선택 전, 새
# 요청으로 재설정된 후, 취소 또는 부적절한 선택 시 빈 배열이 반환됩니다. hue, map, 정적 레이어 인덱스 및 land/static 속성이 누락되었습니다. 이것은
# 명명된 필드가 있는 개체가 아닙니다.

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
# 마지막 로컬 ClientRequest*의 결과를 배열에 복사합니다.
#
# 5개의 Integer 중 Array: [0]=serial 객체(지면 근처/정적 0), [1]=graphic/type, [2]=X, [3]=Y, [4]=Z. 선택 전, 새
# 요청으로 재설정된 후, 취소 또는 부적절한 선택 시 빈 배열이 반환됩니다. hue, map, 정적 레이어 인덱스 및 land/static 속성이 누락되었습니다. 이것은
# 명명된 필드가 있는 개체가 아닙니다.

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
# 마지막 로컬 ClientRequest*의 결과를 배열에 복사합니다.
#
# 5개의 Integer 중 Array: [0]=serial 객체(지면 근처/정적 0), [1]=graphic/type, [2]=X, [3]=Y, [4]=Z. 선택 전, 새
# 요청으로 재설정된 후, 취소 또는 부적절한 선택 시 빈 배열이 반환됩니다. hue, map, 정적 레이어 인덱스 및 land/static 속성이 누락되었습니다. 이것은
# 명명된 필드가 있는 개체가 아닙니다.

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

[ru](API-UO-ClientTargetResponse) · [en](API-UO-ClientTargetResponse-en) · [uk](API-UO-ClientTargetResponse-uk) · [de](API-UO-ClientTargetResponse-de) · [fr](API-UO-ClientTargetResponse-fr) · [it](API-UO-ClientTargetResponse-it) · [es](API-UO-ClientTargetResponse-es) · [zh-tw](API-UO-ClientTargetResponse-zh-tw) · [ja](API-UO-ClientTargetResponse-ja) · [ko](API-UO-ClientTargetResponse-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
