# UO.MoveBoat

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

보트의 방향과 속도를 요청합니다.

## 정확한 구문

```text
UO.MoveBoat(Direction:Any, Speed:Any) -> Unit
```

## 매개변수

- `Direction` — Integer, 하위 3 비트는 0..7 방향을 설정합니다. N,NE,E,SE,S,SW,W,NW.
- `Speed` — Integer, 0..255로 제한되고 byte로 축소됩니다. 0 - 요청 중지. 셀/초 단위의 속도가 아닌 프로토콜 코드입니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- Bridge.MoveBoat는 BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255))를 호출합니다. 현재 보트 및 제어 권한은 클라이언트/서버에 의해 결정됩니다.
- Pathfinder를 따라 캐릭터를 움직이지 않고, 한 발짝도 기다리지 않고, 보트의 좌표를 반환하지 않습니다. 서버가 요청을 거부할 수 있습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

보트의 방향과 속도를 요청합니다.

Bridge.MoveBoat는 BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255))를 호출합니다. 현재 보트 및 제어 권한은 클라이언트/서버에 의해 결정됩니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. MoveBoat

Bridge.MoveBoat는 BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255))를 호출합니다. 현재 보트 및 제어 권한은 클라이언트/서버에 의해 결정됩니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `MoveBoat`.

Pathfinder를 따라 캐릭터를 움직이지 않고, 한 발짝도 기다리지 않고, 보트의 좌표를 반환하지 않습니다. 서버가 요청을 거부할 수 있습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 보트의 방향과 속도를 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 보트의 방향과 속도를 요청합니다.

    # 보트의 방향과 속도를 요청합니다.
    UO.MoveBoat(0, 1)
End Sub
```

**매개변수 및 실행 설명:**

- 보트의 방향과 속도를 요청합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 보트의 방향과 속도를 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Bridge.MoveBoat는 BoatMovingManager.MoveRequest((Direction)(direction&7)를 호출합니다.
    # clamp(speed,0,255)). 현재 보트 및 제어 권한은 클라이언트/서버에 의해 결정됩니다.

    # Bridge.MoveBoat는 BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255))를 호출합니다. 현재 보트 및 제어 권한은 클라이언트/서버에 의해 결정됩니다.
    UO.MoveBoat(2, 1)
    UO.Wait(500)
    UO.StopBoat()
End Sub
```

**매개변수 및 실행 설명:**

- Bridge.MoveBoat는 BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255))를 호출합니다. 현재 보트 및 제어 권한은 클라이언트/서버에 의해 결정됩니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 보트의 방향과 속도를 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Pathfinder를 따라 캐릭터를 움직이지 않고, 한 발짝도 기다리지 않고, 보트의 좌표를 반환하지 않습니다. 서버
    # 요청을 거부할 수 있습니다.

    # Pathfinder를 따라 캐릭터를 움직이지 않고, 한 발짝도 기다리지 않고, 보트의 좌표를 반환하지 않습니다. 서버가 요청을 거부할 수 있습니다.
    UO.MoveBoat(0, 0)
End Sub
```

**매개변수 및 실행 설명:**

- Pathfinder를 따라 캐릭터를 움직이지 않고, 한 발짝도 기다리지 않고, 보트의 좌표를 반환하지 않습니다. 서버가 요청을 거부할 수 있습니다.

---

[ru](API-UO-MoveBoat) · [en](API-UO-MoveBoat-en) · [uk](API-UO-MoveBoat-uk) · [de](API-UO-MoveBoat-de) · [fr](API-UO-MoveBoat-fr) · [it](API-UO-MoveBoat-it) · [es](API-UO-MoveBoat-es) · [zh-tw](API-UO-MoveBoat-zh-tw) · [ja](API-UO-MoveBoat-ja) · [ko](API-UO-MoveBoat-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
