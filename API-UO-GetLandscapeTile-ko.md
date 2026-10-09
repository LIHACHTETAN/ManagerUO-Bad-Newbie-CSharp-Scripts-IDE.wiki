# UO.GetLandscapeTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

현재 카드의 한 셀의 토지를 읽습니다.

## 정확한 구문

```text
UO.GetLandscapeTile(x:Any, y:Any, map:Any) -> Any
```

## 매개변수

- `x` — 현재 로드된 지도의 X 셀; 검프 내부 위치가 아닌 세계 좌표입니다.
- `y` — 현재 로드된 지도의 Y 셀; 검프 내부 위치가 아닌 세계 좌표입니다.
- `map` — 카드번호. 이 인수가 선택한 양식에 없으면 현재 맵이 사용됩니다. 실제 클라이언트는 현재 로드된 지도에서만 타일을 읽습니다.

## 반환값

3개의 Integer 중 Array: `[0] graphic` - type 대지; `[1] z` - 지구의 세계 고도; `[2] flags` — tiledata 플래그의 하위 32 비트입니다. 카드/타일을 사용할 수 없거나 토지가 없는 경우 빈 배열 `[]`가 반환됩니다. 이것은 세 개의 타일 목록이 아닌 단순한 기록입니다.

## 동작

- 데이터는 현재 로드된 지도를 참조합니다. 다른 카드나 연결할 수 없는 셀은 빈 배열이 됩니다. 직접 타일 쿼리는 지도 불일치를 추가로 보고할 수 있습니다. GetWorldCell 및 GetWorldTilesArray는 이러한 메시지 없이 즉시 빈 배열을 반환합니다.
- 배열 인덱스는 0로 시작합니다. 필드를 읽기 전에 GetArrayLength를 확인하십시오. Z는 세계의 높이를 의미합니다. layer는 tiledata 장비의 속성이고, index는 셀 항목의 일련번호입니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. GetLandscapeTile

현재 카드의 한 셀의 토지를 읽습니다. 이 단계에서는 `GetLandscapeTile`가 호출됩니다. 데이터는 현재 로드된 지도를 참조합니다. 다른 카드나 연결할 수 없는 셀은 빈 배열이 됩니다. 직접 타일 쿼리는 지도 불일치를 추가로 보고할 수 있습니다. GetWorldCell 및 GetWorldTilesArray는 이러한 메시지 없이 즉시 빈 배열을 반환합니다. 배열 인덱스는 0로 시작합니다. 필드를 읽기 전에 GetArrayLength를 확인하십시오. Z는 세계의 높이를 의미합니다. layer는 tiledata 장비의 속성이고, index는 ​​셀 항목의 일련번호입니다.

```csharp
public InjectionValue GetLandscapeTile(InjectionValue x, InjectionValue y, InjectionValue map)
            => ToArray(bridge.GetLandscapeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetLandscapeTile`.

#### 2. GetLandscapeTile

`GetLandscapeTile` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int[] GetLandscapeTile(int x, int y, int map) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
            {
                Error($"UO.GetLandscapeTile: map {map} is not the currently loaded map {_world.MapIndex}");
                return Array.Empty<int>();
            }
            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile is Land land)
                    return new[] { (int)land.Graphic, (int)land.Z, unchecked((int)(ulong)land.TileData.Flags) };
            }
            return Array.Empty<int>();
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetLandscapeTile`.

외부 팀의 결과: Integer 3개 중 Array: `[0] graphic` - type 대지; `[1] z` - 지구의 세계 고도; `[2] flags` — tiledata 플래그의 하위 32 비트입니다. 카드/타일을 사용할 수 없거나 토지가 없는 경우 빈 배열 `[]`가 반환됩니다. 이것은 세 개의 타일 목록이 아닌 단순한 기록입니다.


## 예제

### 캐릭터 아래의 땅을 보여주세요

```vb
# 캐릭터 아래의 땅을 보여주세요
#
# 현재 카드의 한 셀의 토지를 읽습니다.
#
# 3개의 Integer 중 Array: `[0] graphic` - type 대지; `[1] z` - 지구의 세계 고도; `[2] flags` — tiledata 플래그의
# 하위 32 비트입니다. 카드/타일을 사용할 수 없거나 토지가 없는 경우 빈 배열 `[]`가 반환됩니다. 이것은 세 개의 타일 목록이 아닌 단순한 기록입니다.

SUB Main()
    # x/y는 캐릭터의 위치에서 가져옵니다. map=WorldNum()는 현재 카드를 선택합니다.
    # 인덱싱하기 전에 세 개의 필드가 있는지 확인합니다. land[0] - graphic, land[1] - Z.

    # x/y는 캐릭터의 위치에서 가져옵니다. map=WorldNum()는 현재 카드를 선택합니다.
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        UO.Print('Graphic: ' + CStr(land[0]))
        UO.Print('Ground Z: ' + CStr(land[1]))
    ELSE
        UO.Print('Land is unavailable')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- x/y는 캐릭터의 위치에서 가져옵니다. map=WorldNum()는 현재 카드를 선택합니다.
- 인덱싱하기 전에 세 개의 필드가 있는지 확인합니다. land[0] - graphic, land[1] - Z.

### 인접한 셀의 높이 비교

```vb
# 인접한 셀의 높이 비교
#
# 현재 카드의 한 셀의 토지를 읽습니다.
#
# 3개의 Integer 중 Array: `[0] graphic` - type 대지; `[1] z` - 지구의 세계 고도; `[2] flags` — tiledata 플래그의
# 하위 32 비트입니다. 카드/타일을 사용할 수 없거나 토지가 없는 경우 빈 배열 `[]`가 반환됩니다. 이것은 세 개의 타일 목록이 아닌 단순한 기록입니다.

SUB Main()
    # x+1는 이웃 셀이고, y 및 map는 보존됩니다.
    # deltaZ는 토지와 캐릭터를 비교합니다. 이것은 통과성 테스트가 아닙니다. 브리지와 정적 장치는 별도로 계산됩니다.

    # x+1는 이웃 셀이고, y 및 map는 보존됩니다.
    VAR land = UO.GetLandscapeTile(UO.GetX() + 1, UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR deltaZ = land[1] - UO.GetZ()
        UO.Print('Ground height difference: ' + CStr(deltaZ))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- x+1는 이웃 셀이고, y 및 map는 보존됩니다.
- deltaZ는 토지와 캐릭터를 비교합니다. 이것은 통과성 테스트가 아닙니다. 브리지와 정적 장치는 별도로 계산됩니다.

### 발견한 땅의 이름을 읽어보세요

```vb
# 발견한 땅의 이름을 읽어보세요
#
# 현재 카드의 한 셀의 토지를 읽습니다.
#
# 3개의 Integer 중 Array: `[0] graphic` - type 대지; `[1] z` - 지구의 세계 고도; `[2] flags` — tiledata 플래그의
# 하위 32 비트입니다. 카드/타일을 사용할 수 없거나 토지가 없는 경우 빈 배열 `[]`가 반환됩니다. 이것은 세 개의 타일 목록이 아닌 단순한 기록입니다.

SUB Main()
    # group=0는 토지를 선택합니다. land[0] - graphic.
    # GetTileName는 텍스트를 반환하고 GetLandscapeTile는 배열을 반환합니다.

    # group=0는 토지를 선택합니다. land[0] - graphic.
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR name = UO.GetTileName(0, land[0])
        UO.Print(name)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- group=0는 토지를 선택합니다. land[0] - graphic.
- GetTileName는 텍스트를 반환하고 GetLandscapeTile는 배열을 반환합니다.

---

[ru](API-UO-GetLandscapeTile) · [en](API-UO-GetLandscapeTile-en) · [uk](API-UO-GetLandscapeTile-uk) · [de](API-UO-GetLandscapeTile-de) · [fr](API-UO-GetLandscapeTile-fr) · [it](API-UO-GetLandscapeTile-it) · [es](API-UO-GetLandscapeTile-es) · [zh-tw](API-UO-GetLandscapeTile-zh-tw) · [ja](API-UO-GetLandscapeTile-ja) · [ko](API-UO-GetLandscapeTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
