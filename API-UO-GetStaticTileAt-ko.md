# UO.GetStaticTileAt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

선택한 셀의 지면 위에 있는 단일 레코드의 확장 레코드를 반환합니다.

## 정확한 구문

```text
UO.GetStaticTileAt(x:Any, y:Any, index:Any) -> Any
UO.GetStaticTileAt(x:Any, y:Any, map:Any, index:Any) -> Any
```

## 매개변수

- `x` — 현재 로드된 지도의 X 셀; 검프 내부 위치가 아닌 세계 좌표입니다.
- `y` — 현재 로드된 지도의 Y 셀; 검프 내부 위치가 아닌 세계 좌표입니다.
- `map` — 카드번호. 이 인수가 선택한 양식에 없으면 현재 맵이 사용됩니다. 실제 클라이언트는 현재 로드된 지도에서만 타일을 읽습니다.
- `index` — 결과의 레코드 일련번호는 0로 시작하는 GetStaticTiles입니다. 이것은 graphic도 아니고 Z도 아니며 장비 레이어도 아닙니다. 3 인수 형식에서는 index가 세 번째입니다. 4 인수 map 세 번째, index 네 번째 형식입니다.

## 반환값

하나의 레코드에 대한 11 필드의 Array; 인덱스는 0로 시작합니다.

- `[0] kind` - String: "land", "static" 또는 "object".
- `[1] serial` - Integer: serial 동적 아이템; land/static의 경우 0와 같습니다.
- `[2] graphic` - Integer: type 그래픽.
- `[3] x`, `[4] y` - Integer: 셀의 세계 좌표.
- `[5] z` - Integer: 월드 베이스 높이.
- `[6] hue` - Integer: 색상, 지상 0 근처.
- `[7] flags` - Integer: 하위 32 플래그 비트 tiledata.
- `[8] name` - String: tiledata의 이름입니다.
- `[9] layer` - Integer: tiledata의 장비 레이어, 지상 0 근처; 정적 인덱스가 아닙니다.
- `[10] height` - Integer: tiledata에서 지상 0 근처의 graphic 높이; 좌표 Z가 아닙니다.

빈 `[]` 어레이는 항목이 없거나 액세스할 수 없는 카드/셀을 의미합니다. GetStaticTileAt의 경우 음수/너무 큰 index는 `[]`도 제공합니다. 인덱스 오버플로는 다른 사람의 항목을 선택하지 않습니다.

## 동작

- 데이터는 현재 로드된 지도를 참조합니다. 다른 카드나 연결할 수 없는 셀은 빈 배열이 됩니다. 직접 타일 쿼리는 지도 불일치를 추가로 보고할 수 있습니다. GetWorldCell 및 GetWorldTilesArray는 이러한 메시지 없이 즉시 빈 배열을 반환합니다.
- 배열 인덱스는 0로 시작합니다. 필드를 읽기 전에 GetArrayLength를 확인하십시오. Z는 세계의 높이를 의미합니다. layer는 tiledata 장비의 속성이고, index는 셀 항목의 일련번호입니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. GetStaticTileAt

선택한 셀의 지면 위에 있는 단일 레코드의 확장 레코드를 반환합니다. 데이터는 현재 로드된 지도를 참조합니다. 다른 카드나 연결할 수 없는 셀은 빈 배열이 됩니다. 직접 타일 쿼리는 지도 불일치를 추가로 보고할 수 있습니다. GetWorldCell 및 GetWorldTilesArray는 이러한 메시지 없이 즉시 빈 배열을 반환합니다. 배열 인덱스는 0로 시작합니다. 필드를 읽기 전에 GetArrayLength를 확인하십시오. Z는 세계의 높이를 의미합니다. layer는 tiledata 장비의 속성이고, index는 셀 항목의 일련번호입니다.

```csharp
public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue index)
            => GetStaticTileAt(x, y, new InjectionValue(bridge.WorldNumber), index);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetStaticTileAt`.

#### 2. GetStaticTileAt

`GetStaticTileAt` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `GetStaticTiles`가 호출됩니다.

```csharp
public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue index)
        {
            int cellX = NumberConversions.ToInt(x);
            int cellY = NumberConversions.ToInt(y);
            int[] statics = bridge.GetStaticTiles(cellX, cellY, NumberConversions.ToInt(map)) ?? Array.Empty<int>();
            int tileIndex = NumberConversions.ToInt(index);
            if (tileIndex < 0 || tileIndex >= statics.Length / 3)
                return new InjectionValue(Array.Empty<InjectionValue>());
            int offset = tileIndex * 3;
            return offset + 2 < statics.Length
                ? BuildWorldTileRecord("static", 0, statics[offset], cellX, cellY, statics[offset + 1], statics[offset + 2], 1)
                : new InjectionValue(Array.Empty<InjectionValue>());
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetStaticTileAt`.

#### 3. GetStaticTiles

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

외부 명령의 결과: 한 레코드의 11 필드에서 Array; 인덱스는 0로 시작합니다.

- `[0] kind` - String: "land", "static" 또는 "object".
- `[1] serial` - Integer: serial 동적 아이템; land/static의 경우 0와 같습니다.
- `[2] graphic` - Integer: type 그래픽.
- `[3] x`, `[4] y` - Integer: 셀의 세계 좌표.
- `[5] z` - Integer: 월드 베이스 높이.
- `[6] hue` - Integer: 색상, 지상 0 근처.
- `[7] flags` - Integer: 하위 32 플래그 비트 tiledata.
- `[8] name` - String: tiledata의 이름입니다.
- `[9] layer` - Integer: tiledata의 장비 레이어, 지상 0 근처; 정적 인덱스가 아닙니다.
- `[10] height` - Integer: tiledata에서 지상 0 근처의 graphic 높이; 좌표 Z가 아닙니다.

빈 `[]` 어레이는 항목이 없거나 액세스할 수 없는 카드/셀을 의미합니다. GetStaticTileAt의 경우 음수/너무 큰 index는 `[]`도 제공합니다. 인덱스 오버플로는 다른 사람의 항목을 선택하지 않습니다.


## 예제

### type, Z 및 레이어를 별도로 읽고

```vb
# type, Z 및 레이어를 별도로 읽고
#
# 선택한 셀의 지면 위에 있는 단일 레코드의 확장 레코드를 반환합니다.
#
# 하나의 레코드에 대한 11 필드의 Array; 인덱스는 0로 시작합니다.
#
# - `[0] kind` - String: "land", "static" 또는 "object".
# - `[1] serial` - Integer: serial 동적 아이템; land/static의 경우 0와 같습니다.
# - `[2] graphic` - Integer: type 그래픽.
# - `[3] x`, `[4] y` - Integer: 셀의 세계 좌표.
# - `[5] z` - Integer: 월드 베이스 높이.
# - `[6] hue` - Integer: 색상, 지상 0 근처.
# - `[7] flags` - Integer: 하위 32 플래그 비트 tiledata.
# - `[8] name` - String: tiledata의 이름입니다.
# - `[9] layer` - Integer: tiledata의 장비 레이어, 지상 0 근처; 정적 인덱스가 아닙니다.
# - `[10] height` - Integer: tiledata에서 지상 0 근처의 graphic 높이; 좌표 Z가 아닙니다.
#
# 빈 `[]` 어레이는 항목이 없거나 액세스할 수 없는 카드/셀을 의미합니다. GetStaticTileAt의 경우 음수/너무 큰 index는 `[]`도 제공합니다. 인덱스
# 오버플로는 다른 사람의 항목을 선택하지 않습니다.

SUB Main()
    # x/y — 문자 위치; 카드가 내려지고 자동으로 선택됩니다. GetStaticTileAt의 경우 index=0는 첫 번째 항목을 의미합니다.
    # [2], [5], [9] 필드는 서로 다른 의미를 갖습니다. 모두 11의 길이를 확인한 후에만 읽혀집니다.

    # x/y — 문자 위치; 카드가 내려지고 자동으로 선택됩니다. GetStaticTileAt의 경우 index=0는 첫 번째 항목을 의미합니다.
    VAR tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0)
    IF GetArrayLength(tile) = 11 THEN
        UO.Print('Type: ' + CStr(tile[2]))
        UO.Print('World Z: ' + CStr(tile[5]))
        UO.Print('Equipment layer: ' + CStr(tile[9]))
    ELSE
        UO.Print('Tile is unavailable')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- x/y — 문자 위치; 카드가 내려지고 자동으로 선택됩니다. GetStaticTileAt의 경우 index=0는 첫 번째 항목을 의미합니다.
- [2], [5], [9] 필드는 서로 다른 의미를 갖습니다. 모두 11의 길이를 확인한 후에만 읽혀집니다.

### 이름과 키 가져오기 graphic

```vb
# 이름과 키 가져오기 graphic
#
# 선택한 셀의 지면 위에 있는 단일 레코드의 확장 레코드를 반환합니다.
#
# 하나의 레코드에 대한 11 필드의 Array; 인덱스는 0로 시작합니다.
#
# - `[0] kind` - String: "land", "static" 또는 "object".
# - `[1] serial` - Integer: serial 동적 아이템; land/static의 경우 0와 같습니다.
# - `[2] graphic` - Integer: type 그래픽.
# - `[3] x`, `[4] y` - Integer: 셀의 세계 좌표.
# - `[5] z` - Integer: 월드 베이스 높이.
# - `[6] hue` - Integer: 색상, 지상 0 근처.
# - `[7] flags` - Integer: 하위 32 플래그 비트 tiledata.
# - `[8] name` - String: tiledata의 이름입니다.
# - `[9] layer` - Integer: tiledata의 장비 레이어, 지상 0 근처; 정적 인덱스가 아닙니다.
# - `[10] height` - Integer: tiledata에서 지상 0 근처의 graphic 높이; 좌표 Z가 아닙니다.
#
# 빈 `[]` 어레이는 항목이 없거나 액세스할 수 없는 카드/셀을 의미합니다. GetStaticTileAt의 경우 음수/너무 큰 index는 `[]`도 제공합니다. 인덱스
# 오버플로는 다른 사람의 항목을 선택하지 않습니다.

SUB Main()
    # 동일한 좌표가 사용됩니다. GetStaticTileAt는 index=0를 읽습니다.
    # tile[8]는 이름 문자열이고, tile[10]는 Z 베이스가 아닌 tiledata의 높이 치수입니다.

    # 동일한 좌표가 사용됩니다. GetStaticTileAt는 index=0를 읽습니다.
    VAR tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0)
    IF GetArrayLength(tile) = 11 THEN
        UO.Print(tile[8])
        UO.Print('Graphic height: ' + CStr(tile[10]))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 동일한 좌표가 사용됩니다. GetStaticTileAt는 index=0를 읽습니다.
- tile[8]는 이름 문자열이고, tile[10]는 Z 베이스가 아닌 tiledata의 높이 치수입니다.

### type 및 좌표를 사용하여 타겟 준비

```vb
# type 및 좌표를 사용하여 타겟 준비
#
# 선택한 셀의 지면 위에 있는 단일 레코드의 확장 레코드를 반환합니다.
#
# 하나의 레코드에 대한 11 필드의 Array; 인덱스는 0로 시작합니다.
#
# - `[0] kind` - String: "land", "static" 또는 "object".
# - `[1] serial` - Integer: serial 동적 아이템; land/static의 경우 0와 같습니다.
# - `[2] graphic` - Integer: type 그래픽.
# - `[3] x`, `[4] y` - Integer: 셀의 세계 좌표.
# - `[5] z` - Integer: 월드 베이스 높이.
# - `[6] hue` - Integer: 색상, 지상 0 근처.
# - `[7] flags` - Integer: 하위 32 플래그 비트 tiledata.
# - `[8] name` - String: tiledata의 이름입니다.
# - `[9] layer` - Integer: tiledata의 장비 레이어, 지상 0 근처; 정적 인덱스가 아닙니다.
# - `[10] height` - Integer: tiledata에서 지상 0 근처의 graphic 높이; 좌표 Z가 아닙니다.
#
# 빈 `[]` 어레이는 항목이 없거나 액세스할 수 없는 카드/셀을 의미합니다. GetStaticTileAt의 경우 음수/너무 큰 index는 `[]`도 제공합니다. 인덱스
# 오버플로는 다른 사람의 항목을 선택하지 않습니다.

SUB Main()
    # WaitTargetTile는 2…5 필드에서 graphic, x, y, z를 수신합니다.
    # 이것은 단지 다음 target를 위한 준비일 뿐입니다. 이 예는 도구나 주문을 발동시키지 않습니다. 정적에 대한 serial=0는 항목의 ID로 전달되어서는 안 됩니다.

    # WaitTargetTile는 2…5 필드에서 graphic, x, y, z를 수신합니다.
    VAR tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0)
    IF GetArrayLength(tile) = 11 THEN
        UO.WaitTargetTile(tile[2], tile[3], tile[4], tile[5])
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- WaitTargetTile는 2…5 필드에서 graphic, x, y, z를 수신합니다.
- 이것은 단지 다음 target를 위한 준비일 뿐입니다. 이 예는 도구나 주문을 발동시키지 않습니다. 정적에 대한 serial=0는 항목의 ID로 전달되어서는 안 됩니다.

---

[ru](API-UO-GetStaticTileAt) · [en](API-UO-GetStaticTileAt-en) · [uk](API-UO-GetStaticTileAt-uk) · [de](API-UO-GetStaticTileAt-de) · [fr](API-UO-GetStaticTileAt-fr) · [it](API-UO-GetStaticTileAt-it) · [es](API-UO-GetStaticTileAt-es) · [zh-tw](API-UO-GetStaticTileAt-zh-tw) · [ja](API-UO-GetStaticTileAt-ja) · [ko](API-UO-GetStaticTileAt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
