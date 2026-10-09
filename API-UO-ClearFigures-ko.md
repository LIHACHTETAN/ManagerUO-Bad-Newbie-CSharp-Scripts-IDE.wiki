# UO.ClearFigures

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

모든 사용자 정의 지도 모양과 해당 runtime 항목을 삭제합니다.

## 정확한 구문

```text
UO.ClearFigures() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 반환 값이 없습니다.

## 동작

- WorldMapGump.ClearYokoMapFigures 및 state.MapFigures를 지웁니다. 기본 맵과 UserStatics는 변경되지 않습니다.
- ClearYokoMapFigures는 프로세스에서 정적 컬렉션 WorldMapGump를 지운 다음, 명령은 해당 runtime state의 MapFigures를 지웁니다. 이 정리 범위는 호출 스크립트의 이름뿐만 아니라 전체 클라이언트 컬렉션에 의해 결정됩니다.
- 일반 사용자 지도 표시(userMarkers.usr)는 유지됩니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

모든 사용자 정의 지도 모양과 해당 runtime 항목을 삭제합니다. 이 단계에서는 `ClearMapFigures`가 호출됩니다. `MapFigures`의 상태를 읽거나 변경합니다. WorldMapGump.ClearYokoMapFigures 및 state.MapFigures를 청소합니다. 기본 맵과 UserStatics는 변경되지 않습니다. 일반 사용자 지도 표시(userMarkers.usr)는 유지됩니다.

```csharp
case "clearfigures":
                    bridge.ClearMapFigures();
                    state.MapFigures.Clear();
                    return InjectionValue.Unit;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. ClearMapFigures

`ClearMapFigures` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void ClearMapFigures() => Invoke(WorldMapGump.ClearYokoMapFigures);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `ClearMapFigures`.

외부 명령의 결과: Unit - 반환 값이 없습니다.


## 예제

### 상태 지우기

```vb
# 상태 지우기
#
# 모든 사용자 정의 지도 모양과 해당 runtime 항목을 삭제합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 모든 사용자 정의 지도 모양과 해당 runtime 항목을 삭제합니다.

    # 모든 사용자 정의 지도 모양과 해당 runtime 항목을 삭제합니다.
    UO.ClearFigures()
END SUB
```

**매개변수 및 실행 설명:**

- 모든 사용자 정의 지도 모양과 해당 runtime 항목을 삭제합니다.

### 설정 후 지우기

```vb
# 설정 후 지우기
#
# 모든 사용자 정의 지도 모양과 해당 runtime 항목을 삭제합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 현재 지도에 대한 로컬 모양을 만든 다음 모든 사용자 정의 모양을 삭제합니다.

    # 현재 지도에 대한 로컬 모양을 만든 다음 모든 사용자 정의 모양을 삭제합니다.
    DIM figure(9)
    figure[0] = 0
    figure[1] = 0
    figure[2] = UO.GetX()
    figure[3] = UO.GetY()
    figure[4] = figure[2] + 1
    figure[5] = figure[3] + 1
    figure[6] = 0
    figure[7] = 0
    figure[8] = 0
    figure[9] = UO.WorldNum()
    VAR figureId = UO.AddFigure(figure)
    UO.ClearFigures()
END SUB
```

**매개변수 및 실행 설명:**

- 현재 지도에 대한 로컬 모양을 만든 다음 모든 사용자 정의 모양을 삭제합니다.

### 재청소

```vb
# 재청소
#
# 모든 사용자 정의 지도 모양과 해당 runtime 항목을 삭제합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 빈 세트를 지우는 것은 허용되며 새 설정을 생성하지 않습니다.

    # 빈 세트를 지우는 것은 허용되며 새 설정을 생성하지 않습니다.
    UO.ClearFigures()
    UO.ClearFigures()
END SUB
```

**매개변수 및 실행 설명:**

- 빈 세트를 지우는 것은 허용되며 새 설정을 생성하지 않습니다.

---

[ru](API-UO-ClearFigures) · [en](API-UO-ClearFigures-en) · [uk](API-UO-ClearFigures-uk) · [de](API-UO-ClearFigures-de) · [fr](API-UO-ClearFigures-fr) · [it](API-UO-ClearFigures-it) · [es](API-UO-ClearFigures-es) · [zh-tw](API-UO-ClearFigures-zh-tw) · [ja](API-UO-ClearFigures-ja) · [ko](API-UO-ClearFigures-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
