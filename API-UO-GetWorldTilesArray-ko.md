# UO.GetWorldTilesArray

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

선택한 지역에 확장된 지상 기록, 지상 기록, 로드된 월드 아이템을 읽습니다.

## 정확한 구문

```text
UO.GetWorldTilesArray(minX:Any, minY:Any, maxX:Any, maxY:Any, map:Any) -> Any
```

## 매개변수

- `minX` — 포함된 직사각형의 첫 번째 테두리 X; 0… 65535.
- `minY` — 포함된 직사각형의 첫 번째 테두리 Y; 0… 65535.
- `maxX` — 두 번째 포함된 테두리 X; 두 개의 X 중 더 작은/큰 것이 자동으로 선택됩니다.
- `maxY` — 두 번째 포함된 테두리 Y; 두 개의 Y 중 더 작은/큰 것이 자동으로 선택됩니다.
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

#### 1. GetWorldTilesArray

선택한 지역에 확장된 지상 기록, 지상 기록, 로드된 월드 아이템을 읽습니다.

등록된 양식:
```text
UO.GetWorldTilesArray(minX:Any, minY:Any, maxX:Any, maxY:Any, map:Any) -> Any
```

데이터는 현재 로드된 지도를 참조합니다. 다른 카드나 연결할 수 없는 셀은 빈 배열이 됩니다. 직접 타일 쿼리는 지도 불일치를 추가로 보고할 수 있습니다. GetWorldCell 및 GetWorldTilesArray는 이러한 메시지 없이 즉시 빈 배열을 반환합니다.

테스트된 조각 C#:
```csharp
public InjectionValue GetWorldTilesArray(InjectionValue minX, InjectionValue minY, InjectionValue maxX, InjectionValue maxY, InjectionValue map)
        {
            int firstX = Math.Min(NumberConversions.ToInt(minX), NumberConversions.ToInt(maxX));
            int lastX = Math.Max(NumberConversions.ToInt(minX), NumberConversions.ToInt(maxX));
            int firstY = Math.Min(NumberConversions.ToInt(minY), NumberConversions.ToInt(maxY));
            int lastY = Math.Max(NumberConversions.ToInt(minY), NumberConversions.ToInt(maxY));
            int world = NumberConversions.ToInt(map);
            if (firstX < 0 || firstY < 0 || lastX > ushort.MaxValue || lastY > ushort.MaxValue
                || world < 0 || world > byte.MaxValue)
                throw new NativeSubrutineException("World tile coordinates must be 0..65535 and the map must be 0..255.");
            if (((long)lastX - firstX + 1) * ((long)lastY - firstY + 1) > 1_000_000L)
                throw new NativeSubrutineException("World tile array is limited to 1,000,000 cells per call.");
            // Live world items have no per-result map field. Never combine the
            // current world's items with a request for a different map, or scan
            // every cell only to report the same unloaded-map failure repeatedly.
            if (world != bridge.WorldNumber)
                return new InjectionValue(Array.Empty<InjectionValue>());

            var result = new List<InjectionValue>();
            for (int cellX = firstX; cellX <= lastX; cellX++)
            for (int cellY = firstY; cellY <= lastY; cellY++)
            {
                InjectionValue cell = BuildWorldCell(cellX, cellY, world, false);
                if (cell.Kind == InjectionValueKind.Array)
                    result.AddRange(cell.Array);
            }

            foreach (int serial in bridge.GetWorldItems() ?? Array.Empty<int>())
            {
                int objectX = bridge.GetX(serial);
                int objectY = bridge.GetY(serial);
                if (objectX >= firstX && objectX <= lastX && objectY >= firstY && objectY <= lastY)
                    result.Add(BuildWorldTileRecord("object", serial, bridge.GetGraphics(serial), objectX, objectY,
                        bridge.GetZ(serial), bridge.GetColor(serial), 1));
            }
            return new InjectionValue(result.ToArray());
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetWorldTilesArray`.

#### 2. GetWorldItems

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

배열 인덱스는 0로 시작합니다. 필드를 읽기 전에 GetArrayLength를 확인하십시오. Z는 세계의 높이를 의미합니다. layer는 tiledata 장비의 속성이고, index는 셀 항목의 일련번호입니다.

테스트된 조각 C#:
```csharp
public int[] GetWorldItems() => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && item.OnGround)
            .Select(item => (int)item.Serial).ToArray());
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetWorldItems`.

#### 3. GetX

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

정적 부분은 GetStaticTiles를 사용합니다. 현재 선택에는 Multi/Item도 포함됩니다. 월드 Item는 serial와 함께 "object"로 추가로 존재할 수 있습니다. 각 항목을 고유한 항목으로 취급하지 마십시오.

테스트된 조각 C#:
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetX`.

#### 4. GetY

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

GetWorldTilesArray는 1 000 000 셀의 영역을 제한합니다. 0...65535/map 0...255 외부를 초과하거나 좌표를 지정하면 부분 배열이 아닌 명령 오류가 발생합니다. 빈번한 폴링을 위해서는 작은 영역을 선택하십시오.

테스트된 조각 C#:
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetY`.

#### 5. GetGraphics

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

GetWorldTilesArray는 1 000 000 셀의 영역을 제한합니다. 0...65535/map 0...255 외부를 초과하거나 좌표를 지정하면 부분 배열이 아닌 명령 오류가 발생합니다. 빈번한 폴링을 위해서는 작은 영역을 선택하십시오.

테스트된 조각 C#:
```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetGraphics`.

#### 6. GetZ

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

GetWorldTilesArray는 1 000 000 셀의 영역을 제한합니다. 0...65535/map 0...255 외부를 초과하거나 좌표를 지정하면 부분 배열이 아닌 명령 오류가 발생합니다. 빈번한 폴링을 위해서는 작은 영역을 선택하십시오.

테스트된 조각 C#:
```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetZ`.

#### 7. GetColor

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

GetWorldTilesArray는 1 000 000 셀의 영역을 제한합니다. 0...65535/map 0...255 외부를 초과하거나 좌표를 지정하면 부분 배열이 아닌 명령 오류가 발생합니다. 빈번한 폴링을 위해서는 작은 영역을 선택하십시오.

테스트된 조각 C#:
```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetColor`.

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

    VAR cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum())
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

    VAR cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum())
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

    VAR cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum())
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

[ru](API-UO-GetWorldTilesArray) · [en](API-UO-GetWorldTilesArray-en) · [uk](API-UO-GetWorldTilesArray-uk) · [de](API-UO-GetWorldTilesArray-de) · [fr](API-UO-GetWorldTilesArray-fr) · [it](API-UO-GetWorldTilesArray-it) · [es](API-UO-GetWorldTilesArray-es) · [zh-tw](API-UO-GetWorldTilesArray-zh-tw) · [ja](API-UO-GetWorldTilesArray-ja) · [ko](API-UO-GetWorldTilesArray-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
