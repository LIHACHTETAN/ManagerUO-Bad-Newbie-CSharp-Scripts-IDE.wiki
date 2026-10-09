# UO.MoverStop

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

자동 경로 Pathfinder를 중지합니다.

## 정확한 구문

```text
UO.MoverStop() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. 이것은 true/false도 아니고 단계 수도 아닙니다.

## 동작

- 로컬 자동 이동을 제거합니다. 이미 전송된 단계와 서버 확인은 회수되지 않습니다.
- 이것은 TerminateAll가 아닙니다. 스크립트의 나머지 줄과 기타 절차가 계속 실행됩니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

자동 경로 Pathfinder를 중지합니다.

등록된 양식:
```text
UO.MoverStop() -> Unit
```

로컬 자동 이동을 제거합니다. 이미 전송된 단계와 서버 확인은 회수되지 않습니다.

테스트된 조각 C#:
```csharp
case "moverstop": bridge.StopMoving(); return InjectionValue.Unit;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. StopMoving

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

이것은 TerminateAll가 아닙니다. 스크립트의 나머지 줄과 기타 절차가 계속 실행됩니다.

테스트된 조각 C#:
```csharp
public void StopMoving() => Invoke(() =>
        {
            _manager.StopFollowing();
            _world.Player?.Pathfinder.StopAutoWalk();
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `StopMoving`.

Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. 이것은 true/false도 아니고 단계 수도 아닙니다.


## 예제

### 경로 삭제

```vb
# 경로 삭제
#
# 자동 경로 Pathfinder를 중지합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. 이것은 true/false도 아니고 숫자도 아닙니다.
# 단계.

SUB Main()
    # 논쟁이 없습니다.
    # 이 명령은 성공 코드를 반환하지 않습니다.

    UO.MoverStop()
END SUB
```

**매개변수 및 실행 설명:**

- 논쟁이 없습니다.
- 이 명령은 성공 코드를 반환하지 않습니다.

### 경로가 활성화된 경우에만 중지

```vb
# 경로가 활성화된 경우에만 중지
#
# 자동 경로 Pathfinder를 중지합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. 이것은 true/false도 아니고 숫자도 아닙니다.
# 단계.

SUB Main()
    # Move()는 자동 움직임을 읽습니다.
    # Print — 로컬 스크립트 메시지; 서버 확인이 아닙니다.

    IF UO.Move() THEN
        UO.MoverStop()
        UO.Print('Route stopped')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- Move()는 자동 움직임을 읽습니다.
- Print — 로컬 스크립트 메시지; 서버 확인이 아닙니다.

### 움직임을 멈추고 위치를 확인하세요

```vb
# 움직임을 멈추고 위치를 확인하세요
#
# 자동 경로 Pathfinder를 중지합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. 이것은 true/false도 아니고 숫자도 아닙니다.
# 단계.

SUB Main()
    # WAIT=100 ms를 사용하면 클라이언트가 다음 이벤트를 처리할 수 있습니다.
    # 정지 후 좌표는 별도로 읽혀집니다. 지연이 모든 네트워크의 수신을 보장하지는 않습니다.
    # 확인.

    UO.MoverStop()
    WAIT(100)
    UO.Print(STR(UO.GetX()) + ',' + STR(UO.GetY()))
END SUB
```

**매개변수 및 실행 설명:**

- WAIT=100 ms를 사용하면 클라이언트가 다음 이벤트를 처리할 수 있습니다.
- 정지 후 좌표는 별도로 읽혀집니다. 지연이 있다고 해서 모든 네트워크 승인 수신이 보장되는 것은 아닙니다.

---

[ru](API-UO-MoverStop) · [en](API-UO-MoverStop-en) · [uk](API-UO-MoverStop-uk) · [de](API-UO-MoverStop-de) · [fr](API-UO-MoverStop-fr) · [it](API-UO-MoverStop-it) · [es](API-UO-MoverStop-es) · [zh-tw](API-UO-MoverStop-zh-tw) · [ja](API-UO-MoverStop-ja) · [ko](API-UO-MoverStop-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
