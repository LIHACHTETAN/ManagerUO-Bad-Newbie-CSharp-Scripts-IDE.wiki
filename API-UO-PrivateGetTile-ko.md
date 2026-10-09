# UO.PrivateGetTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

로컬 셀의 지정된 범위에서 첫 번째 graphic를 검색합니다.

## 정확한 구문

```text
UO.PrivateGetTile(x:Integer, y:Integer, unknown:Integer, minTile:Integer, maxTile:Integer) -> String
```

## 매개변수

- `x` — Integer 현재 지도의 세계 좌표입니다.
- `y` — Integer 현재 지도의 세계 좌표입니다.
- `unknown` — Integer의 Legacy 매개변수는 구문에 유지되지만 bridge에서는 이를 사용하지 않습니다.
- `minTile` — Integer는 graphic의 경계를 포함합니다. 순서는 자동으로 변경되지 않습니다. minTile>maxTile는 일치하는 항목을 제공하지 않습니다.
- `maxTile` — Integer는 graphic의 경계를 포함합니다. 순서는 자동으로 변경되지 않습니다. minTile>maxTile는 일치하는 항목을 제공하지 않습니다.

## 반환값

첫 번째 적합한 graphic의 String "0xXXXX"; "0x0000" - 일치 항목이 없거나 지도가 로드되지 않았습니다. 실제 graphic=0에도 이 아이디어가 있습니다.

## 동작

- PrivateGetTile는 맵 순서에 따라 모든 셀 객체의 TNext 체인을 순회하고 graphic>=minTile && graphic<=maxTile를 비교합니다. Static만 필터링하지 않으며 hue/높이를 고려하지 않습니다.
- Pathfinder/서버 요청이 없습니다. 정확한 구조화된 형상을 위해서는 GetWorldCell/ReadStaticsXY를 사용하십시오. 누락된 카드의 Guard는 이전 no-match sentinel를 반환합니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. PrivateGetTile

로컬 셀의 지정된 범위에서 첫 번째 graphic를 검색합니다.

PrivateGetTile는 맵 순서에 따라 모든 셀 객체의 TNext 체인을 순회하고 graphic>=minTile && graphic<=maxTile를 비교합니다. Static만 필터링하지 않으며 hue/높이를 고려하지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `PrivateGetTile`.

#### 2. PrivateGetTile

PrivateGetTile는 맵 순서에 따라 모든 셀 객체의 TNext 체인을 순회하고 graphic>=minTile && graphic<=maxTile를 비교합니다. Static만 필터링하지 않으며 hue/높이를 고려하지 않습니다.

첫 번째 적합한 graphic의 String "0xXXXX"; "0x0000" - 일치 항목이 없거나 지도가 로드되지 않았습니다. 실제 graphic=0에도 이 아이디어가 있습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `PrivateGetTile`.

Pathfinder/서버 요청이 없습니다. 정확한 구조화된 형상을 위해서는 GetWorldCell/ReadStaticsXY를 사용하십시오. 누락된 카드의 Guard는 이전 no-match sentinel를 반환합니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 로컬 셀의 지정된 범위에서 첫 번째 graphic를 검색합니다.
#
# 첫 번째 적합한 graphic의 String "0xXXXX"; "0x0000" - 일치 항목이 없거나 지도가 로드되지 않았습니다.
# 실제 graphic=0에도 이런 생각이 있습니다.

Sub Main()
    # 로컬 셀의 지정된 범위에서 첫 번째 graphic를 검색합니다.

    # 로컬 셀의 지정된 범위에서 첫 번째 graphic를 검색합니다.
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535))
End Sub
```

**매개변수 및 실행 설명:**

- 로컬 셀의 지정된 범위에서 첫 번째 graphic를 검색합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 로컬 셀의 지정된 범위에서 첫 번째 graphic를 검색합니다.
#
# 첫 번째 적합한 graphic의 String "0xXXXX"; "0x0000" - 일치 항목이 없거나 지도가 로드되지 않았습니다.
# 실제 graphic=0에도 이런 생각이 있습니다.

Sub Main()
    # PrivateGetTile는 맵 순서대로 모든 셀 객체의 TNext 체인을 순회하고 비교합니다.
    # graphic>=minTile && graphic<=maxTile. Static만 필터링하지 않으며 hue/높이를 고려하지 않습니다.

    # PrivateGetTile는 맵 순서에 따라 모든 셀 객체의 TNext 체인을 순회하고 graphic>=minTile && graphic<=maxTile를 비교합니다. Static만 필터링하지 않으며 hue/높이를 고려하지 않습니다.
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0x0E21, 0x0E21))
End Sub
```

**매개변수 및 실행 설명:**

- PrivateGetTile는 맵 순서에 따라 모든 셀 객체의 TNext 체인을 순회하고 graphic>=minTile && graphic<=maxTile를 비교합니다. Static만 필터링하지 않으며 hue/높이를 고려하지 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 로컬 셀의 지정된 범위에서 첫 번째 graphic를 검색합니다.
#
# 첫 번째 적합한 graphic의 String "0xXXXX"; "0x0000" - 일치 항목이 없거나 지도가 로드되지 않았습니다.
# 실제 graphic=0에도 이런 생각이 있습니다.

Sub Main()
    # Pathfinder/서버 요청이 없습니다. 정확한 구조화된 기하학 사용을 위해
    # GetWorldCell/ReadStaticsXY. 누락된 카드의 Guard는 이전 no-match sentinel를 반환합니다.

    # Pathfinder/서버 요청이 없습니다. 정확한 구조화된 형상을 위해서는 GetWorldCell/ReadStaticsXY를 사용하십시오. 누락된 카드의 Guard는 이전 no-match sentinel를 반환합니다.
    Dim tile = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535)
    If tile <> "0x0000" Then
        UO.Print(tile)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- Pathfinder/서버 요청이 없습니다. 정확한 구조화된 형상을 위해서는 GetWorldCell/ReadStaticsXY를 사용하십시오. 누락된 카드의 Guard는 이전 no-match sentinel를 반환합니다.

---

[ru](API-UO-PrivateGetTile) · [en](API-UO-PrivateGetTile-en) · [uk](API-UO-PrivateGetTile-uk) · [de](API-UO-PrivateGetTile-de) · [fr](API-UO-PrivateGetTile-fr) · [it](API-UO-PrivateGetTile-it) · [es](API-UO-PrivateGetTile-es) · [zh-tw](API-UO-PrivateGetTile-zh-tw) · [ja](API-UO-PrivateGetTile-ja) · [ko](API-UO-PrivateGetTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
