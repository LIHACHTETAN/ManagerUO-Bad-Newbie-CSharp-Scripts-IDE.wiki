# UO.UpdateFigure

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

기존 지역 지도 그림의 설명을 대체합니다.

## 정확한 구문

```text
UO.UpdateFigure(FigureID:Any, figure:Any) -> Any
```

## 매개변수

- `FigureID` — Integer ID부터 state.MapFigures까지, AddFigure의 결과입니다. 알 수 없는 ID는 0를 제공합니다.
- `figure` — Array 또는 |이 포함된 문자열: [kind,coord,x1,y1,x2,y2,brushColor,brushStyle,color,worldNum,text]. 최소 첫 번째 9 숫자 필드. worldNum는 기본적으로 현재 카드이고, text는 기본적으로 비어 있습니다.
- `figure[0] (kind)` — kind는 0..4, coord는 0..1이며 FigureID는 양수여야 합니다. 이 범위를 벗어나면 WorldMapGump.SetYokoMapFigure가 0을 반환합니다.
- `figure[1] (coord)` — kind는 0..4, coord는 0..1이며 FigureID는 양수여야 합니다. 이 범위를 벗어나면 WorldMapGump.SetYokoMapFigure가 0을 반환합니다.

## 반환값

Integer Boolean: 1 - 구문 분석이 성공했고 bridge.SetMapFigure가 0이 아닌 결과를 반환한 후 레코드가 업데이트되었습니다. 0 - ID 없음, 구조/숫자 텍스트 필드 오류 또는 bridge가 실패했습니다.

## 동작

- TryMapFigureArg는 Array 또는 |String를 허용합니다. 첫 번째 9 필드가 변환됩니다. 숫자 텍스트는 TryStr2Int로 확인됩니다. 지원되지 않는 보기/짧은 표기법 - 0, 기타 보기 변환 오류로 인해 스크립트가 중단될 수 있습니다.
- bridge가 실패하면 기존 runtime 레코드가 교체되지 않습니다. 성공하면 SerializeMapFigure가 10 숫자 필드 및 텍스트와 함께 저장됩니다. 그림은 로컬에만 해당되며 서버 항목에는 해당되지 않습니다.
- kind: 0 선, 1 타원(윤곽32구간), 2 사각형 윤곽, 3 화살표, 4 텍스트입니다. coord=0은 세계 좌표를 지도로 변환하고 coord=1은 그리기 영역 기준 픽셀입니다. x1/y1과 x2/y2는 끝점·경계이며 세계 화살표에서 x2=y2=0이면 Player에서 x1/y1로 향합니다. color는 0x00BBGGRR(낮은 바이트 빨강)이며 윤곽에 사용합니다. brushColor/brushStyle은 저장만 하고 렌더링에 사용하지 않아 채우기는 없습니다. worldNum<0은 모든 지도, 그 외에는 지정한 지도에만 표시합니다. 텍스트는 첫 점(다른 도형은3픽셀 이동)에 지도 글꼴로 그리며 윤곽 색을 사용하지 않습니다.
- WorldMapGump는 프로세스 내부의 static 사전에 도형을 저장합니다. 같은 세계·프로필의 스크립트, 채팅, 매크로는 GetPersistentState와 ID 카운터를 공유하며 별도 Manager 프로세스는 도형을 공유하지 않습니다. World.Clear/YokoScripts.Clear와 프로필 상태 로드는 사전을 지우거나 복원하지 않고 UserStatics만 복원합니다. 따라서 같은 프로세스에서 세계·프로필을 바꿔도 worldNum 조건에 따라 도형이 남고 새 상태가 기존 ID를 재사용할 수 있습니다. ClearFigures는 도형과 현재 상태 기록을 명시적으로 지웁니다. 성공은 데이터 저장·삭제이며 표시 확인은 아닙니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

기존 지역 지도 그림의 설명을 대체합니다.

TryMapFigureArg는 Array 또는 |String를 허용합니다. 첫 번째 9 필드가 변환됩니다. 숫자 텍스트는 TryStr2Int로 확인됩니다. 지원되지 않는 보기/짧은 표기법 - 0, 기타 보기 변환 오류로 인해 스크립트가 중단될 수 있습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. TryMapFigureArg

TryMapFigureArg는 Array 또는 |String를 허용합니다. 첫 번째 9 필드가 변환됩니다. 숫자 텍스트는 TryStr2Int로 확인됩니다. 지원되지 않는 보기/짧은 표기법 - 0, 기타 보기 변환 오류로 인해 스크립트가 중단될 수 있습니다.

bridge가 실패하면 기존 runtime 레코드가 교체되지 않습니다. 성공하면 SerializeMapFigure가 10 숫자 필드 및 텍스트와 함께 저장됩니다. 그림은 로컬에만 해당되며 서버 항목에는 해당되지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `TryMapFigureArg`.

#### 3. SetMapFigure

bridge가 실패하면 기존 runtime 레코드가 교체되지 않습니다. 성공하면 SerializeMapFigure가 10 숫자 필드 및 텍스트와 함께 저장됩니다. 그림은 로컬에만 해당되며 서버 항목에는 해당되지 않습니다.

Integer Boolean: 1 - 구문 분석이 성공했고 bridge.SetMapFigure가 0이 아닌 결과를 반환한 후 레코드가 업데이트되었습니다. 0 - ID 없음, 구조/숫자 텍스트 필드 오류 또는 bridge가 실패했습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `SetMapFigure`.

#### 4. DrawYokoMapFigures

kind: 0 선, 1 타원(윤곽32구간), 2 사각형 윤곽, 3 화살표, 4 텍스트입니다. coord=0은 세계 좌표를 지도로 변환하고 coord=1은 그리기 영역 기준 픽셀입니다. x1/y1과 x2/y2는 끝점·경계이며 세계 화살표에서 x2=y2=0이면 Player에서 x1/y1로 향합니다. color는 0x00BBGGRR(낮은 바이트 빨강)이며 윤곽에 사용합니다. brushColor/brushStyle은 저장만 하고 렌더링에 사용하지 않아 채우기는 없습니다. worldNum<0은 모든 지도, 그 외에는 지정한 지도에만 표시합니다. 텍스트는 첫 점(다른 도형은3픽셀 이동)에 지도 글꼴로 그리며 윤곽 색을 사용하지 않습니다.

kind: 0 선, 1 타원(윤곽32구간), 2 사각형 윤곽, 3 화살표, 4 텍스트입니다. coord=0은 세계 좌표를 지도로 변환하고 coord=1은 그리기 영역 기준 픽셀입니다. x1/y1과 x2/y2는 끝점·경계이며 세계 화살표에서 x2=y2=0이면 Player에서 x1/y1로 향합니다. color는 0x00BBGGRR(낮은 바이트 빨강)이며 윤곽에 사용합니다. brushColor/brushStyle은 저장만 하고 렌더링에 사용하지 않아 채우기는 없습니다. worldNum<0은 모든 지도, 그 외에는 지정한 지도에만 표시합니다. 텍스트는 첫 점(다른 도형은3픽셀 이동)에 지도 글꼴로 그리며 윤곽 색을 사용하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs`; 기능 `DrawYokoMapFigures`.

#### 5. YokoFigureColor

kind: 0 선, 1 타원(윤곽32구간), 2 사각형 윤곽, 3 화살표, 4 텍스트입니다. coord=0은 세계 좌표를 지도로 변환하고 coord=1은 그리기 영역 기준 픽셀입니다. x1/y1과 x2/y2는 끝점·경계이며 세계 화살표에서 x2=y2=0이면 Player에서 x1/y1로 향합니다. color는 0x00BBGGRR(낮은 바이트 빨강)이며 윤곽에 사용합니다. brushColor/brushStyle은 저장만 하고 렌더링에 사용하지 않아 채우기는 없습니다. worldNum<0은 모든 지도, 그 외에는 지정한 지도에만 표시합니다. 텍스트는 첫 점(다른 도형은3픽셀 이동)에 지도 글꼴로 그리며 윤곽 색을 사용하지 않습니다.

kind: 0 선, 1 타원(윤곽32구간), 2 사각형 윤곽, 3 화살표, 4 텍스트입니다. coord=0은 세계 좌표를 지도로 변환하고 coord=1은 그리기 영역 기준 픽셀입니다. x1/y1과 x2/y2는 끝점·경계이며 세계 화살표에서 x2=y2=0이면 Player에서 x1/y1로 향합니다. color는 0x00BBGGRR(낮은 바이트 빨강)이며 윤곽에 사용합니다. brushColor/brushStyle은 저장만 하고 렌더링에 사용하지 않아 채우기는 없습니다. worldNum<0은 모든 지도, 그 외에는 지정한 지도에만 표시합니다. 텍스트는 첫 점(다른 도형은3픽셀 이동)에 지도 글꼴로 그리며 윤곽 색을 사용하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs`; 기능 `YokoFigureColor`.

#### 6. GetPersistentState

WorldMapGump는 프로세스 내부의 static 사전에 도형을 저장합니다. 같은 세계·프로필의 스크립트, 채팅, 매크로는 GetPersistentState와 ID 카운터를 공유하며 별도 Manager 프로세스는 도형을 공유하지 않습니다. World.Clear/YokoScripts.Clear와 프로필 상태 로드는 사전을 지우거나 복원하지 않고 UserStatics만 복원합니다. 따라서 같은 프로세스에서 세계·프로필을 바꿔도 worldNum 조건에 따라 도형이 남고 새 상태가 기존 ID를 재사용할 수 있습니다. ClearFigures는 도형과 현재 상태 기록을 명시적으로 지웁니다. 성공은 데이터 저장·삭제이며 표시 확인은 아닙니다.

WorldMapGump는 프로세스 내부의 static 사전에 도형을 저장합니다. 같은 세계·프로필의 스크립트, 채팅, 매크로는 GetPersistentState와 ID 카운터를 공유하며 별도 Manager 프로세스는 도형을 공유하지 않습니다. World.Clear/YokoScripts.Clear와 프로필 상태 로드는 사전을 지우거나 복원하지 않고 UserStatics만 복원합니다. 따라서 같은 프로세스에서 세계·프로필을 바꿔도 worldNum 조건에 따라 도형이 남고 새 상태가 기존 ID를 재사용할 수 있습니다. ClearFigures는 도형과 현재 상태 기록을 명시적으로 지웁니다. 성공은 데이터 저장·삭제이며 표시 확인은 아닙니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 기능 `GetPersistentState`.

#### 7. SetYokoMapFigure

kind는 0..4, coord는 0..1이며 FigureID는 양수여야 합니다. 이 범위를 벗어나면 WorldMapGump.SetYokoMapFigure가 0을 반환합니다.

kind는 0..4, coord는 0..1이며 FigureID는 양수여야 합니다. 이 범위를 벗어나면 WorldMapGump.SetYokoMapFigure가 0을 반환합니다.

프로젝트 소스: `src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs`; 기능 `SetYokoMapFigure`.

bridge가 실패하면 기존 runtime 레코드가 교체되지 않습니다. 성공하면 SerializeMapFigure가 10 숫자 필드 및 텍스트와 함께 저장됩니다. 그림은 로컬에만 해당되며 서버 항목에는 해당되지 않습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 기존 지역 지도 그림의 설명을 대체합니다.
#
# Integer Boolean: 1 - 구문 분석이 성공했고 bridge.SetMapFigure가 0이 아닌 결과를 반환했습니다.
# 항목이 업데이트된 이유 0 - ID 없음, 구조/숫자 텍스트 필드 오류 또는 bridge
# 거절했습니다.

Sub Main()
    # 기존 지역 지도 그림의 설명을 대체합니다.

    # 기존 지역 지도 그림의 설명을 대체합니다.
    Dim figure(8)
    figure[0] = 0
    figure[1] = 0
    figure[2] = 100
    figure[3] = 100
    figure[4] = 101
    figure[5] = 101
    figure[6] = 0
    figure[7] = 0
    figure[8] = 0
    UO.Print(UO.UpdateFigure(1, figure))
End Sub
```

**매개변수 및 실행 설명:**

- 기존 지역 지도 그림의 설명을 대체합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 기존 지역 지도 그림의 설명을 대체합니다.
#
# Integer Boolean: 1 - 구문 분석이 성공했고 bridge.SetMapFigure가 0이 아닌 결과를 반환했습니다.
# 항목이 업데이트된 이유 0 - ID 없음, 구조/숫자 텍스트 필드 오류 또는 bridge
# 거절했습니다.

Sub Main()
    # TryMapFigureArg는 Array 또는 |String를 허용합니다. 첫 번째 9 필드가 변환됩니다. 숫자 텍스트
    # TryStr2Int가 확인되었습니다. 지원되지 않는 보기/짧은 항목 - 0, 변환 오류
    # 다른 유형은 스크립트를 중단할 수 있습니다.

    # TryMapFigureArg는 Array 또는 |String를 허용합니다. 첫 번째 9 필드가 변환됩니다. 숫자 텍스트는 TryStr2Int로 확인됩니다. 지원되지 않는 보기/짧은 표기법 - 0, 기타 보기 변환 오류로 인해 스크립트가 중단될 수 있습니다.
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
        UO.Print(UO.UpdateFigure(id, figure))
        UO.RemoveFigure(id)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- TryMapFigureArg는 Array 또는 |String를 허용합니다. 첫 번째 9 필드가 변환됩니다. 숫자 텍스트는 TryStr2Int로 확인됩니다. 지원되지 않는 보기/짧은 표기법 - 0, 기타 보기 변환 오류로 인해 스크립트가 중단될 수 있습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 기존 지역 지도 그림의 설명을 대체합니다.
#
# Integer Boolean: 1 - 구문 분석이 성공했고 bridge.SetMapFigure가 0이 아닌 결과를 반환했습니다.
# 항목이 업데이트된 이유 0 - ID 없음, 구조/숫자 텍스트 필드 오류 또는 bridge
# 거절했습니다.

Sub Main()
    # bridge가 실패하면 기존 runtime 레코드가 교체되지 않습니다. 성공하면 저장됨
    # 10 숫자 필드와 텍스트가 포함된 SerializeMapFigure. 그림은 서버 측이 아닌 로컬 전용입니다.
    # 주제.

    # bridge가 실패하면 기존 runtime 레코드가 교체되지 않습니다. 성공하면 SerializeMapFigure가 10 숫자 필드 및 텍스트와 함께 저장됩니다. 그림은 로컬에만 해당되며 서버 항목에는 해당되지 않습니다.
    Dim figure = "0|0|100|100|101|101|0|0|0"
    UO.Print(UO.UpdateFigure(1, figure))
End Sub
```

**매개변수 및 실행 설명:**

- bridge가 실패하면 기존 runtime 레코드가 교체되지 않습니다. 성공하면 SerializeMapFigure가 10 숫자 필드 및 텍스트와 함께 저장됩니다. 그림은 로컬에만 해당되며 서버 항목에는 해당되지 않습니다.

---

[ru](API-UO-UpdateFigure) · [en](API-UO-UpdateFigure-en) · [uk](API-UO-UpdateFigure-uk) · [de](API-UO-UpdateFigure-de) · [fr](API-UO-UpdateFigure-fr) · [it](API-UO-UpdateFigure-it) · [es](API-UO-UpdateFigure-es) · [zh-tw](API-UO-UpdateFigure-zh-tw) · [ja](API-UO-UpdateFigure-ja) · [ko](API-UO-UpdateFigure-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
