# UO.RemoveFigure

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

ID로 지역 지도 그림을 삭제합니다.

## 정확한 구문

```text
UO.RemoveFigure(FigureID:Any) -> Any
```

## 매개변수

- `FigureID` — Integer ID, AddFigure에서 반환됨. 이것은 아이템의 serial도 아니고, ID gump 아이템도 아닙니다.

## 반환값

Integer — bridge.RemoveMapFigure의 결과: 멀리 있는 인물의 존재를 기반으로 한 1/0. Runtime 레코드는 bridge의 결과에 관계없이 삭제됩니다.

## 동작

- 먼저 bridge.RemoveMapFigure를 호출한 다음 state.MapFigures.Remove(id)를 호출한 다음 bridge 결과를 반환합니다. 알 수 없음 ID는 모양을 생성하지 않으며 서버 작업을 트리거하지 않습니다.
- 지도의 지역적 모습은 세계의 대상이 아니다. 다른 모양과 서버 형상은 변경되지 않습니다.
- WorldMapGump는 프로세스 내부의 static 사전에 도형을 저장합니다. 같은 세계·프로필의 스크립트, 채팅, 매크로는 GetPersistentState와 ID 카운터를 공유하며 별도 Manager 프로세스는 도형을 공유하지 않습니다. World.Clear/YokoScripts.Clear와 프로필 상태 로드는 사전을 지우거나 복원하지 않고 UserStatics만 복원합니다. 따라서 같은 프로세스에서 세계·프로필을 바꿔도 worldNum 조건에 따라 도형이 남고 새 상태가 기존 ID를 재사용할 수 있습니다. ClearFigures는 도형과 현재 상태 기록을 명시적으로 지웁니다. 성공은 데이터 저장·삭제이며 표시 확인은 아닙니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

ID로 지역 지도 그림을 삭제합니다.

먼저 bridge.RemoveMapFigure를 호출한 다음 state.MapFigures.Remove(id)를 호출한 다음 bridge 결과를 반환합니다. 알 수 없음 ID는 모양을 생성하지 않으며 서버 작업을 트리거하지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. RemoveMapFigure

먼저 bridge.RemoveMapFigure를 호출한 다음 state.MapFigures.Remove(id)를 호출한 다음 bridge 결과를 반환합니다. 알 수 없음 ID는 모양을 생성하지 않으며 서버 작업을 트리거하지 않습니다.

Integer — bridge.RemoveMapFigure의 결과: 멀리 있는 인물의 존재를 기반으로 한 1/0. Runtime 레코드는 bridge의 결과에 관계없이 삭제됩니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `RemoveMapFigure`.

#### 3. GetPersistentState

WorldMapGump는 프로세스 내부의 static 사전에 도형을 저장합니다. 같은 세계·프로필의 스크립트, 채팅, 매크로는 GetPersistentState와 ID 카운터를 공유하며 별도 Manager 프로세스는 도형을 공유하지 않습니다. World.Clear/YokoScripts.Clear와 프로필 상태 로드는 사전을 지우거나 복원하지 않고 UserStatics만 복원합니다. 따라서 같은 프로세스에서 세계·프로필을 바꿔도 worldNum 조건에 따라 도형이 남고 새 상태가 기존 ID를 재사용할 수 있습니다. ClearFigures는 도형과 현재 상태 기록을 명시적으로 지웁니다. 성공은 데이터 저장·삭제이며 표시 확인은 아닙니다.

WorldMapGump는 프로세스 내부의 static 사전에 도형을 저장합니다. 같은 세계·프로필의 스크립트, 채팅, 매크로는 GetPersistentState와 ID 카운터를 공유하며 별도 Manager 프로세스는 도형을 공유하지 않습니다. World.Clear/YokoScripts.Clear와 프로필 상태 로드는 사전을 지우거나 복원하지 않고 UserStatics만 복원합니다. 따라서 같은 프로세스에서 세계·프로필을 바꿔도 worldNum 조건에 따라 도형이 남고 새 상태가 기존 ID를 재사용할 수 있습니다. ClearFigures는 도형과 현재 상태 기록을 명시적으로 지웁니다. 성공은 데이터 저장·삭제이며 표시 확인은 아닙니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 기능 `GetPersistentState`.

지도의 지역적 모습은 세계의 대상이 아니다. 다른 모양과 서버 형상은 변경되지 않습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# ID로 지역 지도 그림을 삭제합니다.
#
# Integer — bridge.RemoveMapFigure의 결과: 멀리 있는 인물의 존재를 기반으로 한 1/0. Runtime-레코드
# bridge의 결과와 관계없이 삭제됩니다.

Sub Main()
    # ID로 지역 지도 그림을 삭제합니다.

    # ID로 지역 지도 그림을 삭제합니다.
    UO.Print(UO.RemoveFigure(1))
End Sub
```

**매개변수 및 실행 설명:**

- ID로 지역 지도 그림을 삭제합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# ID로 지역 지도 그림을 삭제합니다.
#
# Integer — bridge.RemoveMapFigure의 결과: 멀리 있는 인물의 존재를 기반으로 한 1/0. Runtime-레코드
# bridge의 결과와 관계없이 삭제됩니다.

Sub Main()
    # 먼저 bridge.RemoveMapFigure를 호출한 다음 state.MapFigures.Remove(id)를 호출한 다음 반환합니다.
    # bridge-결과. 알 수 없음 ID는 모양을 생성하지 않으며 서버 작업을 트리거하지 않습니다.

    # 먼저 bridge.RemoveMapFigure를 호출한 다음 state.MapFigures.Remove(id)를 호출한 다음 bridge 결과를 반환합니다. 알 수 없음 ID는 모양을 생성하지 않으며 서버 작업을 트리거하지 않습니다.
    Dim figure(10)
    figure[0] = 0
    figure[1] = 0
    figure[2] = UO.GetX()
    figure[3] = UO.GetY()
    figure[4] = UO.GetX() + 1
    figure[5] = UO.GetY() + 1
    figure[6] = 0
    figure[7] = 0
    figure[8] = 0
    figure[9] = UO.WorldNum()
    figure[10] = "Example"
    Dim id = UO.AddFigure(figure)
    If id > 0 Then
        UO.Print(UO.RemoveFigure(id))
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 먼저 bridge.RemoveMapFigure를 호출한 다음 state.MapFigures.Remove(id)를 호출한 다음 bridge 결과를 반환합니다. 알 수 없음 ID는 모양을 생성하지 않으며 서버 작업을 트리거하지 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# ID로 지역 지도 그림을 삭제합니다.
#
# Integer — bridge.RemoveMapFigure의 결과: 멀리 있는 인물의 존재를 기반으로 한 1/0. Runtime-레코드
# bridge의 결과와 관계없이 삭제됩니다.

Sub Main()
    # 지도의 지역적 모습은 세계의 대상이 아니다. 다른 모양과 서버 기하학은 그렇지 않습니다.
    # 변화하고 있습니다.

    # 지도의 지역적 모습은 세계의 대상이 아니다. 다른 모양과 서버 형상은 변경되지 않습니다.
    Dim id = 1
    Dim first = UO.RemoveFigure(id)
    Dim second = UO.RemoveFigure(id)
    UO.Print(STR(first) & " " & STR(second))
End Sub
```

**매개변수 및 실행 설명:**

- 지도의 지역적 모습은 세계의 대상이 아니다. 다른 모양과 서버 형상은 변경되지 않습니다.

---

[ru](API-UO-RemoveFigure) · [en](API-UO-RemoveFigure-en) · [uk](API-UO-RemoveFigure-uk) · [de](API-UO-RemoveFigure-de) · [fr](API-UO-RemoveFigure-fr) · [it](API-UO-RemoveFigure-it) · [es](API-UO-RemoveFigure-es) · [zh-tw](API-UO-RemoveFigure-zh-tw) · [ja](API-UO-RemoveFigure-ja) · [ko](API-UO-RemoveFigure-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
