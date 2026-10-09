# UO.IsGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

활성 서버 검프가 하나 이상 있는지 확인합니다.

## 정확한 구문

```text
UO.IsGump() -> Integer
```

## 매개변수

매개변수가 없습니다.

## 반환값

Integer — 1, 목록이 비어 있지 않은 경우; 비어 있는 경우 0. 이는 창 수가 아니라 가용성을 나타내는 표시입니다.

## 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

활성 서버 검프가 하나 이상 있는지 확인합니다.

등록된 양식:
```text
UO.IsGump() -> Integer
```

활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.

테스트된 조각 C#:
```csharp
case "isgump": return new InjectionValue(bridge.GetGumpCount() > 0 ? 1 : 0);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. GetGumpCount

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.

테스트된 조각 C#:
```csharp
public int GetGumpCount() => Invoke(() => ServerGumpsUnsafe().Count);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetGumpCount`.

Integer — 1, 목록이 비어 있지 않은 경우; 비어 있는 경우 0. 이는 창 수가 아니라 가용성을 나타내는 표시입니다.


## 예제

### 조건부 읽기

```vb
# 조건부 읽기
#
# 활성 서버 검프가 하나 이상 있는지 확인합니다.
#
# Integer — 1, 목록이 비어 있지 않은 경우; 비어 있는 경우 0. 이는 창 수가 아니라 가용성을 나타내는 표시입니다.

SUB Main()
    # 논쟁이 없습니다. GetGumpInfo(0)는 첫 번째 요소를 읽고 창이 다음과 같은 경우 빈 배열을 반환할 수 있습니다.
    # 이미 문을 닫았습니다.

    IF UO.IsGump() THEN
        VAR info = UO.GetGumpInfo(0)
        UO.Print(GetArrayLength(info))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 논쟁이 없습니다. GetGumpInfo(0)는 첫 번째 요소를 읽고 창이 이미 닫힌 경우 빈 배열을 반환할 수 있습니다.

### 수량과 가용성을 구별하세요

```vb
# 수량과 가용성을 구별하세요
#
# 활성 서버 검프가 하나 이상 있는지 확인합니다.
#
# Integer — 1, 목록이 비어 있지 않은 경우; 비어 있는 경우 0. 이는 창 수가 아니라 가용성을 나타내는 표시입니다.

SUB Main()
    # 3개의 안정적인 창 present=1, count=3를 사용합니다.

    VAR present = UO.IsGump()
    VAR count = UO.GetGumpsCount()
    UO.Print(STR(present) + '/' + STR(count))
END SUB
```

**매개변수 및 실행 설명:**

- 3개의 안정적인 창 present=1, count=3를 사용합니다.

### 제한된 대기

```vb
# 제한된 대기
#
# 활성 서버 검프가 하나 이상 있는지 확인합니다.
#
# Integer — 1, 목록이 비어 있지 않은 경우; 비어 있는 경우 0. 이는 창 수가 아니라 가용성을 나타내는 표시입니다.

SUB Main()
    # 대략 3000 ms보다 더 이상 기다리지 말고 50 ms마다 확인하십시오. 최종 present 쇼
    # 기다린 후 상태.

    VAR started = Now()
    WHILE UO.IsGump() = 0 AND Now() - started < 3000
        WAIT(50)
    WEND
    VAR present = UO.IsGump()
END SUB
```

**매개변수 및 실행 설명:**

- 대략 3000 ms보다 더 이상 기다리지 말고 50 ms마다 확인하십시오. 최종 present는 대기 후의 상태를 보여줍니다.

---

[ru](API-UO-IsGump) · [en](API-UO-IsGump-en) · [uk](API-UO-IsGump-uk) · [de](API-UO-IsGump-de) · [fr](API-UO-IsGump-fr) · [it](API-UO-IsGump-it) · [es](API-UO-IsGump-es) · [zh-tw](API-UO-IsGump-zh-tw) · [ja](API-UO-IsGump-ja) · [ko](API-UO-IsGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
