# UO.MoveOff

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

호환되는 PMove 주요 단계를 비활성화합니다.

## 정확한 구문

```text
UO.MoveOff() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. 이것은 true/false도 아니고 단계 수도 아닙니다.

## 동작

- runtime 상태에서 MoveEnabled 플래그를 변경합니다. 이것은 범용 문자 잠금이 아닙니다. NewMoveXY, MoveXYZ, Step 및 마우스는 이 플래그로 제어되지 않습니다.
- MoveOff는 이미 실행 중인 Pathfinder를 중지하지 않습니다. MoverStop가 필요합니다.
- 일반 클라이언트 host에서 이 상태 데이터는 manager.GetPersistentState에서 오며 같은 세계·프로필의 스크립트, 채팅, 매크로가 공유합니다. 한 스크립트의 전용 데이터가 아닙니다. 별도 프로세스나 명시적으로 독립된 InjectionRuntimeState는 다른 상태를 씁니다. 프로필 로드·정리로 상태가 바뀔 수 있으며 저장한 serial은 현재 세계에서 검증해야 합니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. MoveOff

호환되는 PMove 주요 단계를 비활성화합니다.

등록된 양식:
```text
UO.MoveOff() -> Unit
```

runtime 상태에서 MoveEnabled 플래그를 변경합니다. 이것은 범용 문자 잠금이 아닙니다. NewMoveXY, MoveXYZ, Step 및 마우스는 이 플래그로 제어되지 않습니다.

테스트된 조각 C#:
```csharp
public void MoveOff() => bridge.EnableMove(false);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `MoveOff`.

#### 2. EnableMove

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

MoveOff는 이미 실행 중인 Pathfinder를 중지하지 않습니다. MoverStop가 필요합니다.

테스트된 조각 C#:
```csharp
public void EnableMove(bool enabled) => State.MoveEnabled = enabled;
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `EnableMove`.

Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. 이것은 true/false도 아니고 단계 수도 아닙니다.


## 예제

### 주요 단계의 해결 방법 변경

```vb
# 주요 단계의 해결 방법 변경
#
# 호환되는 PMove 주요 단계를 비활성화합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. 이것은 true/false도 아니고 숫자도 아닙니다.
# 단계.

SUB Main()
    # 논쟁이 없습니다.
    # PMove 플래그는 반환 값 없이 변경됩니다.

    UO.MoveOff()
END SUB
```

**매개변수 및 실행 설명:**

- 논쟁이 없습니다.
- PMove 플래그는 반환 값 없이 변경됩니다.

### 다음 PMove를 명시적으로 허용합니다.

```vb
# 다음 PMove를 명시적으로 허용합니다.
#
# 호환되는 PMove 주요 단계를 비활성화합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. 이것은 true/false도 아니고 숫자도 아닙니다.
# 단계.

SUB Main()
    # MoveOn에는 PMove 이전의 주요 단계가 포함되어 있습니다. MoveOff는 정상 완료 후 종료됩니다.
    # 이는 순차적 명령입니다. 비활성화된 플래그는 모든 절차에 대한 비상 정지를 의미하지 않습니다.

    UO.MoveOn()
    UO.PMove(UO.GetX() + 1, UO.GetY())
    UO.MoveOff()
END SUB
```

**매개변수 및 실행 설명:**

- MoveOn에는 PMove 이전의 주요 단계가 포함되어 있습니다. MoveOff는 정상 완료 후 종료됩니다.
- 이는 순차적 명령입니다. 비활성화된 플래그는 모든 절차에 대한 비상 정지를 의미하지 않습니다.

### 단계를 끄고 자동 경로를 별도로 제거합니다.

```vb
# 단계를 끄고 자동 경로를 별도로 제거합니다.
#
# 호환되는 PMove 주요 단계를 비활성화합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. 이것은 true/false도 아니고 숫자도 아닙니다.
# 단계.

SUB Main()
    # 두 팀은 서로 다른 이동 메커니즘을 제어합니다.
    # Move()는 자동 경로를 읽습니다. MoveEnabled의 테스트라고 생각하지 마십시오.

    UO.MoveOff()
    UO.MoverStop()
    UO.Print(STR(UO.Move()))
END SUB
```

**매개변수 및 실행 설명:**

- 두 팀은 서로 다른 이동 메커니즘을 제어합니다.
- Move()는 자동 경로를 읽습니다. MoveEnabled의 테스트라고 생각하지 마십시오.

---

[ru](API-UO-MoveOff) · [en](API-UO-MoveOff-en) · [uk](API-UO-MoveOff-uk) · [de](API-UO-MoveOff-de) · [fr](API-UO-MoveOff-fr) · [it](API-UO-MoveOff-it) · [es](API-UO-MoveOff-es) · [zh-tw](API-UO-MoveOff-zh-tw) · [ja](API-UO-MoveOff-ja) · [ko](API-UO-MoveOff-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
