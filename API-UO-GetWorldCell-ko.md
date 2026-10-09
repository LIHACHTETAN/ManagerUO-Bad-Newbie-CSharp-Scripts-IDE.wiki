# UO.GetWorldCell

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

선택한 지역에 확장된 지상 기록, 지상 기록, 로드된 월드 아이템을 읽습니다.

## 정확한 구문

```text
UO.GetWorldCell(x:Any, y:Any) -> Any
UO.GetWorldCell(x:Any, y:Any, map:Any) -> Any
```

## 매개변수

- `x` — 현재 로드된 지도의 X 셀; 검프 내부 위치가 아닌 세계 좌표입니다.
- `y` — 현재 로드된 지도의 Y 셀; 검프 내부 위치가 아닌 세계 좌표입니다.
- `map` — 카드번호. 이 인수가 선택한 양식에 없으면 현재 맵이 사용됩니다. 실제 클라이언트는 현재 로드된 지도에서만 타일을 읽습니다.

## 반환값

Array 레코드. 각 result[i] 요소의 형식은 다음과 같습니다.

한 레코드의 11 필드의 Array; 인덱스는 0로 시작합니다.

- `[0] kind` - String: "land", "static" 또는 "object".
- `[1] serial` - Integer: serial 동적 아이템; land/static의 경우 0와 같습니다.
- `[2] graphic` - Integer: type 그래픽.
- `[3] x`, `[4] y` - Integer: 셀의 세계 좌표.
- `[5] z` - Integer: 월드 베이스 높이.
- `[6] hue` - Integer: 색상, 지상 0 근처.
- `[7] flags` - Integer: 하위 32 플래그 비트 tiledata.
- `[8] name` - String: tiledata의 이름입니다.
- `[9] layer` - Integer: tiledata의 장비 레이어, 지상 0 근처; 정적 인덱스가 아닙니다.
- `[10] height` - Integer: tiledata에서 높이 graphic, 지상 0 근처; Z를 조정하지 않습니다.

GetArrayLength(result) - 셀 수나 경로 단계 수가 아닌 레코드 수입니다. 결과가 비어 있을 수 있습니다. 하나의 x/y에는 서로 다른 Z가 포함된 여러 항목이 있을 수 있습니다. "object" 항목에는 serial가 있습니다. 항목 "static"에는 적합한 serial가 없습니다.

## 동작

- 데이터는 현재 로드된 지도를 참조합니다. 다른 카드나 연결할 수 없는 셀은 빈 배열이 됩니다. 직접 타일 쿼리는 지도 불일치를 추가로 보고할 수 있습니다. GetWorldCell 및 GetWorldTilesArray는 이러한 메시지 없이 즉시 빈 배열을 반환합니다.
- 배열 인덱스는 0로 시작합니다. 필드를 읽기 전에 GetArrayLength를 확인하십시오. Z는 세계의 높이를 의미합니다. layer는 tiledata 장비의 속성이고, index는 셀 항목의 일련번호입니다.
- 정적 부분은 GetStaticTiles를 사용합니다. 현재 선택에는 Multi/Item도 포함됩니다. World Item는 serial와 함께 "object"로 추가로 존재할 수 있습니다. 각 항목을 고유한 항목으로 취급하지 마십시오.
- GetWorldTilesArray는 1 000 000 셀의 영역을 제한합니다. 0...65535/map 0...255 외부를 초과하거나 좌표를 지정하면 부분 배열이 아닌 명령 오류가 발생합니다. 빈번한 폴링을 위해서는 작은 영역을 선택하십시오.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. GetWorldCell

선택한 지역에 확장된 지상 기록, 지상 기록, 로드된 월드 아이템을 읽습니다.

등록된 양식:
```text
UO.GetWorldCell(x:Any, y:Any) -> Any
UO.GetWorldCell(x:Any, y:Any, map:Any) -> Any
```

데이터는 현재 로드된 지도를 참조합니다. 다른 카드나 연결할 수 없는 셀은 빈 배열이 됩니다. 직접 타일 쿼리는 지도 불일치를 추가로 보고할 수 있습니다. GetWorldCell 및 GetWorldTilesArray는 이러한 메시지 없이 즉시 빈 배열을 반환합니다.

테스트된 조각 C#:
```csharp
public InjectionValue GetWorldCell(InjectionValue x, InjectionValue y)
            => GetWorldCell(x, y, new InjectionValue(bridge.WorldNumber));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetWorldCell`.

#### 2. GetWorldCell

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

배열 인덱스는 0로 시작합니다. 필드를 읽기 전에 GetArrayLength를 확인하십시오. Z는 세계의 높이를 의미합니다. layer는 tiledata 장비의 속성이고, index는 셀 항목의 일련번호입니다.

테스트된 조각 C#:
```csharp
public InjectionValue GetWorldCell(InjectionValue x, InjectionValue y, InjectionValue map)
            => BuildWorldCell(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), true);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetWorldCell`.

Array 레코드. 각 result[i] 요소의 형식은 다음과 같습니다.

한 레코드의 11 필드의 Array; 인덱스는 0로 시작합니다.

- `[0] kind` - String: "land", "static" 또는 "object".
- `[1] serial` - Integer: serial 동적 아이템; land/static의 경우 0와 같습니다.
- `[2] graphic` - Integer: type 그래픽.
- `[3] x`, `[4] y` - Integer: 셀의 세계 좌표.
- `[5] z` - Integer: 월드 베이스 높이.
- `[6] hue` - Integer: 색상, 지상 0 근처.
- `[7] flags` - Integer: 하위 32 플래그 비트 tiledata.
- `[8] name` - String: tiledata의 이름입니다.
- `[9] layer` - Integer: tiledata의 장비 레이어, 지상 0 근처; 정적 인덱스가 아닙니다.
- `[10] height` - Integer: tiledata에서 높이 graphic, 지상 0 근처; Z를 조정하지 않습니다.

GetArrayLength(result) - 셀 수나 경로 단계 수가 아닌 레코드 수입니다. 결과가 비어 있을 수 있습니다. 하나의 x/y에는 서로 다른 Z가 포함된 여러 항목이 있을 수 있습니다. "object" 항목에는 serial가 있습니다. 항목 "static"에는 적합한 serial가 없습니다.


## 예제

### 기록 수 계산 및 나열

```vb
# 기록 수 계산 및 나열
#
# 확장된 지상 기록, 지상 기록 및 로드된 세계 항목을 읽습니다.
# 선택된 지역.
#
# Array 레코드. result[i]의 각 요소는 다음 형식을 갖습니다.
#
# 한 레코드의 11 필드에서 Array; 인덱스는 0로 시작합니다.
#
# - `[0] kind` - String: "land", "static" 또는 "object".
# - `[1] serial` - Integer: serial 동적 아이템; land/static의 경우 0와 같습니다.
# - `[2] graphic` - Integer: type 그래픽.
# - `[3] x`, `[4] y` - Integer: 셀의 세계 좌표.
# - `[5] z` - Integer: 세계의 베이스 높이.
# - `[6] hue` - Integer: 색상, 지면 근처 0.
# - `[7] flags` - Integer: tiledata 플래그의 하위 32 비트입니다.
# - `[8] name` - String: tiledata의 이름입니다.
# - `[9] layer` - Integer: tiledata의 장비 레이어, 지상 0 근처; 정적 인덱스가 아닙니다.
# - `[10] height` - Integer: tiledata에서 높이 graphic, 지면 근처 0; 좌표 Z가 아닙니다.
#
# GetArrayLength(result) - 셀 수나 경로 단계 수가 아닌 레코드 수입니다. 결과
# 비어 있을 수 있습니다. 하나의 x/y는 서로 다른 Z를 가진 여러 레코드를 가질 수 있습니다. 항목 "object"
# serial가 있습니다. 항목 "static"에 적합한 serial가 없습니다.

SUB Main()
    # GetWorldCell는 하나의 셀을 읽습니다. 이 예에서 GetWorldTilesArray는 정사각형 3×3를 다음과 같이 읽습니다.
    # 경계가 포함되었습니다.
    # cells[i]는 중첩 배열입니다. tile[0] - 카테고리, [2] - graphic, [5] - Z.

    VAR cells = UO.GetWorldCell(UO.GetX(), UO.GetY())
    VAR i = 0
    WHILE i < GetArrayLength(cells)
        VAR tile = cells[i]
        UO.Print(tile[0] + ': ' + CStr(tile[2]) + ', Z=' + CStr(tile[5]))
        i = i + 1
    WEND
END SUB
```

**매개변수 및 실행 설명:**

- GetWorldCell는 하나의 셀을 읽습니다. 이 예에서 GetWorldTilesArray는 테두리가 활성화된 정사각형 3×3를 읽습니다.
- cells[i]는 중첩 배열입니다. tile[0] - 카테고리, [2] - graphic, [5] - Z.

### serial 항목이 있는 항목만 표시

```vb
# serial 항목이 있는 항목만 표시
#
# 확장된 지상 기록, 지상 기록 및 로드된 세계 항목을 읽습니다.
# 선택된 지역.
#
# Array 레코드. result[i]의 각 요소는 다음 형식을 갖습니다.
#
# 한 레코드의 11 필드에서 Array; 인덱스는 0로 시작합니다.
#
# - `[0] kind` - String: "land", "static" 또는 "object".
# - `[1] serial` - Integer: serial 동적 아이템; land/static의 경우 0와 같습니다.
# - `[2] graphic` - Integer: type 그래픽.
# - `[3] x`, `[4] y` - Integer: 셀의 세계 좌표.
# - `[5] z` - Integer: 세계의 베이스 높이.
# - `[6] hue` - Integer: 색상, 지면 근처 0.
# - `[7] flags` - Integer: tiledata 플래그의 하위 32 비트입니다.
# - `[8] name` - String: tiledata의 이름입니다.
# - `[9] layer` - Integer: tiledata의 장비 레이어, 지상 0 근처; 정적 인덱스가 아닙니다.
# - `[10] height` - Integer: tiledata에서 높이 graphic, 지면 근처 0; 좌표 Z가 아닙니다.
#
# GetArrayLength(result) - 셀 수나 경로 단계 수가 아닌 레코드 수입니다. 결과
# 비어 있을 수 있습니다. 하나의 x/y는 서로 다른 Z를 가진 여러 레코드를 가질 수 있습니다. 항목 "object"
# serial가 있습니다. 항목 "static"에 적합한 serial가 없습니다.

SUB Main()
    # 영역은 컨테이너가 아닌 좌표로 선택됩니다.
    # kind="object"를 확인하면 직렬 항목이 접지/정적 항목과 분리됩니다. [1]에는 serial가 포함되어 있습니다.

    VAR cells = UO.GetWorldCell(UO.GetX(), UO.GetY())
    VAR i = 0
    WHILE i < GetArrayLength(cells)
        VAR tile = cells[i]
        IF tile[0] = 'object' THEN
            UO.Print('Object serial: ' + CStr(tile[1]))
        END IF
        i = i + 1
    WEND
END SUB
```

**매개변수 및 실행 설명:**

- 영역은 컨테이너가 아닌 좌표로 선택됩니다.
- kind="object"를 확인하면 직렬 항목이 접지/정적 항목과 분리됩니다. [1]에는 serial가 포함되어 있습니다.

### 문자 높이에서 항목 선택

```vb
# 문자 높이에서 항목 선택
#
# 확장된 지상 기록, 지상 기록 및 로드된 세계 항목을 읽습니다.
# 선택된 지역.
#
# Array 레코드. result[i]의 각 요소는 다음 형식을 갖습니다.
#
# 한 레코드의 11 필드에서 Array; 인덱스는 0로 시작합니다.
#
# - `[0] kind` - String: "land", "static" 또는 "object".
# - `[1] serial` - Integer: serial 동적 아이템; land/static의 경우 0와 같습니다.
# - `[2] graphic` - Integer: type 그래픽.
# - `[3] x`, `[4] y` - Integer: 셀의 세계 좌표.
# - `[5] z` - Integer: 세계의 베이스 높이.
# - `[6] hue` - Integer: 색상, 지면 근처 0.
# - `[7] flags` - Integer: tiledata 플래그의 하위 32 비트입니다.
# - `[8] name` - String: tiledata의 이름입니다.
# - `[9] layer` - Integer: tiledata의 장비 레이어, 지상 0 근처; 정적 인덱스가 아닙니다.
# - `[10] height` - Integer: tiledata에서 높이 graphic, 지면 근처 0; 좌표 Z가 아닙니다.
#
# GetArrayLength(result) - 셀 수나 경로 단계 수가 아닌 레코드 수입니다. 결과
# 비어 있을 수 있습니다. 하나의 x/y는 서로 다른 Z를 가진 여러 레코드를 가질 수 있습니다. 항목 "object"
# serial가 있습니다. 항목 "static"에 적합한 serial가 없습니다.

SUB Main()
    # tile[5] 및 GetZ()는 동일한 표준 높이 단위로 비교됩니다.
    # Z 등식은 베이스를 필터링하지만 전체 층이 통과 가능하거나 일치한다는 의미는 아닙니다.

    VAR cells = UO.GetWorldCell(UO.GetX(), UO.GetY())
    VAR i = 0
    WHILE i < GetArrayLength(cells)
        VAR tile = cells[i]
        IF tile[5] = UO.GetZ() THEN
            UO.Print(tile[8])
        END IF
        i = i + 1
    WEND
END SUB
```

**매개변수 및 실행 설명:**

- tile[5] 및 GetZ()는 동일한 표준 높이 단위로 비교됩니다.
- Z 등식은 베이스를 필터링하지만 전체 층이 통과 가능하거나 일치한다는 의미는 아닙니다.

---

[ru](API-UO-GetWorldCell) · [en](API-UO-GetWorldCell-en) · [uk](API-UO-GetWorldCell-uk) · [de](API-UO-GetWorldCell-de) · [fr](API-UO-GetWorldCell-fr) · [it](API-UO-GetWorldCell-it) · [es](API-UO-GetWorldCell-es) · [zh-tw](API-UO-GetWorldCell-zh-tw) · [ja](API-UO-GetWorldCell-ja) · [ko](API-UO-GetWorldCell-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
