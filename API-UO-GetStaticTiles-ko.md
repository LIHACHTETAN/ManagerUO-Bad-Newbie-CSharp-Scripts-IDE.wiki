# UO.GetStaticTiles

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

현재 지도의 한 셀에 있는 지상 항목을 읽습니다.

## 정확한 구문

```text
UO.GetStaticTiles(x:Any, y:Any, map:Any) -> Any
```

## 매개변수

- `x` — 현재 로드된 지도의 X 셀; 검프 내부 위치가 아닌 세계 좌표입니다.
- `y` — 현재 로드된 지도의 Y 셀; 검프 내부 위치가 아닌 세계 좌표입니다.
- `map` — 카드번호. 이 인수가 선택한 양식에 없으면 현재 맵이 사용됩니다. 실제 클라이언트는 현재 로드된 지도에서만 타일을 읽습니다.

## 반환값

Array는 Integer-삼중 `[graphic0, z0, hue0, graphic1, z1, hue1, …]`의 플랫 시퀀스입니다. 항목 수는 배열의 길이 / 3와 같습니다. i 항목의 경우 graphic는 ​​`[i*3]`에 있고, Z는 `[i*3+1]`에 있고, hue는 `[i*3+2]`에 있습니다. 빈 배열은 항목이 없거나 접근할 수 없는 카드/셀을 의미합니다. Serial 및 레이어 번호는 여기에 반환되지 않습니다.

## 동작

- 데이터는 현재 로드된 지도를 참조합니다. 다른 카드나 연결할 수 없는 셀은 빈 배열이 됩니다. 직접 타일 쿼리는 지도 불일치를 추가로 보고할 수 있습니다. GetWorldCell 및 GetWorldTilesArray는 이러한 메시지 없이 즉시 빈 배열을 반환합니다.
- 배열 인덱스는 0로 시작합니다. 필드를 읽기 전에 GetArrayLength를 확인하십시오. Z는 세계의 높이를 의미합니다. layer는 tiledata 장비의 속성이고, index는 셀 항목의 일련번호입니다.
- 현재 bridge는 셀 체인에 Static, Multi 및 월드 Item를 나열합니다. 명령 이름은 결과를 statics.mul 레코드로만 제한하지 않습니다. 체인 순서는 Z별 정렬을 보장하지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. GetStaticTiles

현재 지도의 한 셀에 있는 지상 항목을 읽습니다. 이 단계에서는 `GetStaticTiles`가 호출됩니다. 데이터는 현재 로드된 지도를 참조합니다. 다른 카드나 연결할 수 없는 셀은 빈 배열이 됩니다. 직접 타일 쿼리는 지도 불일치를 추가로 보고할 수 있습니다. GetWorldCell 및 GetWorldTilesArray는 이러한 메시지 없이 즉시 빈 배열을 반환합니다. 배열 인덱스는 0로 시작합니다. 필드를 읽기 전에 GetArrayLength를 확인하십시오. Z는 세계의 높이를 의미합니다. layer는 tiledata 장비의 속성이고, index는 ​​셀 항목의 일련번호입니다. 현재 bridge는 셀 체인에 Static, Multi 및 월드 Item를 나열합니다. 명령 이름은 결과를 statics.mul 레코드로만 제한하지 않습니다. 체인 순서는 Z별 정렬을 보장하지 않습니다.

```csharp
public InjectionValue GetStaticTiles(InjectionValue x, InjectionValue y, InjectionValue map)
            => ToArray(bridge.GetStaticTiles(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetStaticTiles`.

#### 2. GetStaticTiles

`GetStaticTiles` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int[] GetStaticTiles(int x, int y, int map) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
            {
                Error($"UO.GetStaticTiles: map {map} is not the currently loaded map {_world.MapIndex}");
                return Array.Empty<int>();
            }
            var result = new List<int>();
            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile is Static or Multi or Item)
                {
                    result.Add(tile.Graphic);
                    result.Add(tile.Z);
                    result.Add(tile.Hue);
                }
            }
            return result.ToArray();
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetStaticTiles`.

외부 명령의 결과: Array는 Integer-3배 `[graphic0, z0, hue0, graphic1, z1, hue1, …]`의 플랫 시퀀스입니다. 항목 수는 배열의 길이 / 3와 같습니다. i 항목의 경우 graphic는 ​​`[i*3]`에 있고, Z는 `[i*3+1]`에 있고, hue는 `[i*3+2]`에 있습니다. 빈 배열은 항목이 없거나 접근할 수 없는 카드/셀을 의미합니다. Serial 및 레이어 번호는 여기에 반환되지 않습니다.


## 예제

### 셀 항목 개수 계산

```vb
# 셀 항목 개수 계산
#
# 현재 지도의 한 셀에 있는 지상 항목을 읽습니다.
#
# Array는 Integer-삼중 `[graphic0, z0, hue0, graphic1, z1, hue1, …]`의 플랫 시퀀스입니다. 항목 수는 배열의 길이 / 3와
# 같습니다. i 항목의 경우 graphic는 ​​`[i*3]`에 있고, Z는 `[i*3+1]`에 있고, hue는 `[i*3+2]`에 있습니다. 빈 배열은 항목이 없거나
# 접근할 수 없는 카드/셀을 의미합니다. Serial 및 레이어 번호는 여기에 반환되지 않습니다.

SUB Main()
    # x/y/map 현재 셀을 선택합니다.
    # 배열의 길이는 필드 수입니다. 3로 나누면 레코드 수가 나옵니다.

    # x/y/map 현재 셀을 선택합니다.
    VAR tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum())
    VAR count = GetArrayLength(tiles) / 3
    UO.Print('Tile records: ' + CStr(count))
END SUB
```

**매개변수 및 실행 설명:**

- x/y/map 현재 셀을 선택합니다.
- 배열의 길이는 필드 수입니다. 3로 나누면 레코드 수가 나옵니다.

### graphic와 모든 레코드의 높이를 반복합니다.

```vb
# graphic와 모든 레코드의 높이를 반복합니다.
#
# 현재 지도의 한 셀에 있는 지상 항목을 읽습니다.
#
# Array는 Integer-삼중 `[graphic0, z0, hue0, graphic1, z1, hue1, …]`의 플랫 시퀀스입니다. 항목 수는 배열의 길이 / 3와
# 같습니다. i 항목의 경우 graphic는 ​​`[i*3]`에 있고, Z는 `[i*3+1]`에 있고, hue는 `[i*3+2]`에 있습니다. 빈 배열은 항목이 없거나
# 접근할 수 없는 카드/셀을 의미합니다. Serial 및 레이어 번호는 여기에 반환되지 않습니다.

SUB Main()
    # offset는 3만큼 증가하는 다음 트리플의 첫 번째 필드 인덱스입니다.
    # offset+2 검사는 전체 레코드 읽기를 보호합니다.

    # offset는 3만큼 증가하는 다음 트리플의 첫 번째 필드 인덱스입니다.
    VAR tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum())
    VAR offset = 0
    WHILE offset + 2 < GetArrayLength(tiles)
        UO.Print('Type: ' + CStr(tiles[offset]) + ', Z: ' + CStr(tiles[offset + 1]))
        offset = offset + 3
    WEND
END SUB
```

**매개변수 및 실행 설명:**

- offset는 3만큼 증가하는 다음 트리플의 첫 번째 필드 인덱스입니다.
- offset+2 검사는 전체 레코드 읽기를 보호합니다.

### hue 첫 번째 항목 읽기

```vb
# hue 첫 번째 항목 읽기
#
# 현재 지도의 한 셀에 있는 지상 항목을 읽습니다.
#
# Array는 Integer-삼중 `[graphic0, z0, hue0, graphic1, z1, hue1, …]`의 플랫 시퀀스입니다. 항목 수는 배열의 길이 / 3와
# 같습니다. i 항목의 경우 graphic는 ​​`[i*3]`에 있고, Z는 `[i*3+1]`에 있고, hue는 `[i*3+2]`에 있습니다. 빈 배열은 항목이 없거나
# 접근할 수 없는 카드/셀을 의미합니다. Serial 및 레이어 번호는 여기에 반환되지 않습니다.

SUB Main()
    # x+1는 인접한 셀을 선택합니다.
    # tiles[2] — 첫 번째 레코드의 색상입니다. 이것은 세 번째 타일이 아닙니다.

    # x+1는 인접한 셀을 선택합니다.
    VAR tiles = UO.GetStaticTiles(UO.GetX() + 1, UO.GetY(), UO.WorldNum())
    IF GetArrayLength(tiles) >= 3 THEN
        VAR hue = tiles[2]
        UO.Print('First tile hue: ' + CStr(hue))
    ELSE
        UO.Print('No tile records')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- x+1는 인접한 셀을 선택합니다.
- tiles[2] — 첫 번째 레코드의 색상입니다. 이것은 세 번째 타일이 아닙니다.

---

[ru](API-UO-GetStaticTiles) · [en](API-UO-GetStaticTiles-en) · [uk](API-UO-GetStaticTiles-uk) · [de](API-UO-GetStaticTiles-de) · [fr](API-UO-GetStaticTiles-fr) · [it](API-UO-GetStaticTiles-it) · [es](API-UO-GetStaticTiles-es) · [zh-tw](API-UO-GetStaticTiles-zh-tw) · [ja](API-UO-GetStaticTiles-ja) · [ko](API-UO-GetStaticTiles-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
