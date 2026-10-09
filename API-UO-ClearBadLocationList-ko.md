# UO.ClearBadLocationList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

SetBadLocation에 의해 저장된 모든 쌍을 삭제합니다.

## 정확한 구문

```text
UO.ClearBadLocationList() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. 이것은 true/false도 아니고 단계 수도 아닙니다.

## 동작

- 서버의 지도, 캐릭터, 장애물은 변경되지 않습니다. 애플리케이션 목록 runtime만 삭제됩니다.
- 이미 수신된 경로 배열과 운행 경로 금지 스냅샷은 변경되지 않습니다. 새로운 결과를 얻으려면 경로 요청을 반복하거나 이동을 다시 시작하세요. SetBadObject 목록은 별도로 삭제됩니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

SetBadLocation에 의해 저장된 모든 쌍을 삭제합니다. `BadLocations`의 상태를 읽거나 변경합니다. 서버의 지도, 캐릭터, 장애물은 변경되지 않습니다. 애플리케이션 목록 runtime만 삭제됩니다. 이미 수신된 경로 배열과 운행 경로 금지 스냅샷은 변경되지 않습니다. 새로운 결과를 얻으려면 경로 요청을 반복하거나 이동을 다시 시작하세요. SetBadObject 목록은 별도로 삭제됩니다.

```csharp
case "clearbadlocationlist": state.BadLocations.Clear(); return InjectionValue.Unit;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

외부 명령의 결과: Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. 이것은 true/false도 아니고 단계 수도 아닙니다.


## 예제

### 목록 지우기

```vb
# 목록 지우기
#
# SetBadLocation에 의해 저장된 모든 쌍을 삭제합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. 이것은 true/false도 아니고 단계 수도 아닙니다.

SUB Main()
    # 매개변수가 없습니다.
    # 반환 값이 없습니다.

    # 매개변수가 없습니다.
    UO.ClearBadLocationList()
END SUB
```

**매개변수 및 실행 설명:**

- 매개변수가 없습니다.
- 반환 값이 없습니다.

### 새로운 금지 세트 시작

```vb
# 새로운 금지 세트 시작
#
# SetBadLocation에 의해 저장된 모든 쌍을 삭제합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. 이것은 true/false도 아니고 단계 수도 아닙니다.

SUB Main()
    # 먼저 이전 쌍이 삭제된 다음 새 쌍이 추가됩니다.
    # 이는 물리적 장애물이나 클라이언트 카드 변경이 아닙니다.

    # 먼저 이전 쌍이 삭제된 다음 새 쌍이 추가됩니다.
    UO.ClearBadLocationList()
    UO.SetBadLocation(1445, 1690)
END SUB
```

**매개변수 및 실행 설명:**

- 먼저 이전 쌍이 삭제된 다음 새 쌍이 추가됩니다.
- 이는 물리적 장애물이나 클라이언트 카드 변경이 아닙니다.

### 청소 후 계산 반복

```vb
# 청소 후 계산 반복
#
# SetBadLocation에 의해 저장된 모든 쌍을 삭제합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. 이것은 true/false도 아니고 단계 수도 아닙니다.

SUB Main()
    # 목표는 동쪽으로 4개 셀, 즉 Optimized=TRUE, Accuracy=0입니다.
    # 삭제 후 빈 배열은 일반적인 장애물이나 검색 제한으로 인해 발생할 수 있습니다.

    # 목표는 동쪽으로 4개 셀, 즉 Optimized=TRUE, Accuracy=0입니다.
    UO.ClearBadLocationList()
    VAR path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), TRUE, 0)
    IF GetArrayLength(path) == 0 THEN
        UO.Print("No complete path under current constraints")
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 목표는 동쪽으로 4개 셀, 즉 Optimized=TRUE, Accuracy=0입니다.
- 삭제 후 빈 배열은 일반적인 장애물이나 검색 제한으로 인해 발생할 수 있습니다.

---

[ru](API-UO-ClearBadLocationList) · [en](API-UO-ClearBadLocationList-en) · [uk](API-UO-ClearBadLocationList-uk) · [de](API-UO-ClearBadLocationList-de) · [fr](API-UO-ClearBadLocationList-fr) · [it](API-UO-ClearBadLocationList-it) · [es](API-UO-ClearBadLocationList-es) · [zh-tw](API-UO-ClearBadLocationList-zh-tw) · [ja](API-UO-ClearBadLocationList-ja) · [ko](API-UO-ClearBadLocationList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
