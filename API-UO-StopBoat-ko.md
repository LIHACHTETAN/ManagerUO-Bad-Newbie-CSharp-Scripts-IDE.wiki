# UO.StopBoat

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

보트의 이동을 중지하도록 요청합니다.

## 정확한 구문

```text
UO.StopBoat() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- StopBoat는 Player.Direction 방향(또는 Player가 없는 North) 및 speed=0 방향으로 BoatMovingManager.MoveRequest를 호출합니다. 요청은 보트의 서버 위치를 반환하지 않습니다.
- 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

보트의 이동을 중지하도록 요청합니다.

StopBoat는 Player.Direction 방향(또는 Player가 없는 North) 및 speed=0 방향으로 BoatMovingManager.MoveRequest를 호출합니다. 요청은 보트의 서버 위치를 반환하지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. StopBoat

StopBoat는 Player.Direction 방향(또는 Player가 없는 North) 및 speed=0 방향으로 BoatMovingManager.MoveRequest를 호출합니다. 요청은 보트의 서버 위치를 반환하지 않습니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `StopBoat`.

예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 보트의 이동을 중지하도록 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 보트의 이동을 중지하도록 요청합니다.

    # 보트의 이동을 중지하도록 요청합니다.
    UO.StopBoat()
End Sub
```

**매개변수 및 실행 설명:**

- 보트의 이동을 중지하도록 요청합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 보트의 이동을 중지하도록 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # StopBoat는 Player.Direction 방향으로 BoatMovingManager.MoveRequest를 호출합니다(또는 방향이 없는 North).
    # Player) 및 speed=0. 요청은 보트의 서버 위치를 반환하지 않습니다.

    # StopBoat는 Player.Direction 방향(또는 Player가 없는 North) 및 speed=0 방향으로 BoatMovingManager.MoveRequest를 호출합니다. 요청은 보트의 서버 위치를 반환하지 않습니다.
    If UO.IsOnline() Then
        UO.StopBoat()
    End If
End Sub
```

**매개변수 및 실행 설명:**

- StopBoat는 Player.Direction 방향(또는 Player가 없는 North) 및 speed=0 방향으로 BoatMovingManager.MoveRequest를 호출합니다. 요청은 보트의 서버 위치를 반환하지 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 보트의 이동을 중지하도록 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 요청이 완료되었음을 증명하는 것은 아닙니다.
    # 서버.

    # 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.
    UO.StopBoat()
    UO.Wait(250)
    UO.Print(UO.GetX())
End Sub
```

**매개변수 및 실행 설명:**

- 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

---

[ru](API-UO-StopBoat) · [en](API-UO-StopBoat-en) · [uk](API-UO-StopBoat-uk) · [de](API-UO-StopBoat-de) · [fr](API-UO-StopBoat-fr) · [it](API-UO-StopBoat-it) · [es](API-UO-StopBoat-es) · [zh-tw](API-UO-StopBoat-zh-tw) · [ja](API-UO-StopBoat-ja) · [ko](API-UO-StopBoat-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
