# UO.GetTileXYM

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

현재 로드된 게임 카드 셀의 개체 체인에서 일치하는 graphic ID를 읽습니다.

## 정확한 구문

```text
UO.GetTileXYM(x:Any, y:Any, map:Any, tileStart:Any, tileEnd:Any, uoPath:Any) -> Any
```

## 매개변수

- `x` — 셀 Integer의 좌표 X입니다.
- `y` — 셀 Integer의 좌표 Y입니다.
- `map` — 카드번호 World.MapIndex와 일치해야 하며 World.Map가 존재해야 합니다.
- `tileStart` — 하한 활성화 한계 Graphic.
- `tileEnd` — 상한 포함 한도 Graphic. 역방향 범위는 재배열되지 않으며 일치 항목을 생성하지 않습니다.
- `uoPath` — 호환성 설정은 String로 변환되지만 현재 bridge는 이를 사용하지 않고 다른 UO 파일 폴더를 로드하지 않습니다.

## 반환값

플랫 4가 있는 Array Integer [graphic,x,y,z,graphic,x,y,z,...]. 지도 오류는 빈 배열과 메시지를 제공합니다. 일치하는 항목이 없으면 빈 배열이 생성됩니다.

## 동작

- World.Map.GetTile(x,y).TNext를 따라 이동하여 tileStart<=Graphic<=tileEnd를 확인합니다. 개체 유형은 별도로 필터링되지 않습니다. 이는 statics뿐만 아니라 셀 체인입니다.
- 이 명령은 클라이언트에 로드된 형상을 읽습니다. 다른 map/facet의 데이터는 로드되지 않습니다. uoPath 매개변수는 파일을 다운로드하는 데 사용되지 않습니다. 항목 수는 배열/4의 길이와 같습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. GetTileXYM

현재 로드된 게임 카드 셀의 개체 체인에서 일치하는 graphic ID를 읽습니다. 이 단계에서는 `GetTileXYM`가 호출됩니다. World.Map.GetTile(x,y).TNext를 따라 이동하여 tileStart<=Graphic<=tileEnd를 확인합니다. 개체 유형은 별도로 필터링되지 않습니다. 이는 statics뿐만 아니라 셀 체인입니다. 이 명령은 클라이언트에 로드된 형상을 읽습니다. 다른 map/facet의 데이터는 로드되지 않습니다. uoPath 매개변수는 파일을 다운로드하는 데 사용되지 않습니다. 항목 수는 배열/4의 길이와 같습니다.

```csharp
public InjectionValue GetTileXYM(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue tileStart, InjectionValue tileEnd, InjectionValue uoPath)
            => ToArray(bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString()));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetTileXYM`.

#### 2. GetTileXYM

`GetTileXYM` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int[] GetTileXYM(int x, int y, int map, int tileStart, int tileEnd, string uoPath) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
            {
                Error($"UO.GetTileXYM: map {map} is not the currently loaded map {_world.MapIndex}");
                return Array.Empty<int>();
            }
            var result = new List<int>();
            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile.Graphic < tileStart || tile.Graphic > tileEnd)
                    continue;
                result.Add(tile.Graphic);
                result.Add(tile.X);
                result.Add(tile.Y);
                result.Add(tile.Z);
            }
            return result.ToArray();
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetTileXYM`.

외부 명령의 결과: 플랫 4가 있는 Array Integer [graphic,x,y,z,graphic,x,y,z,...]. 지도 오류는 빈 배열과 메시지를 제공합니다. 일치하는 항목이 없으면 빈 배열이 생성됩니다.


## 예제

### 현재 셀의 모든 그래프

```vb
# 현재 셀의 모든 그래프
#
# 현재 로드된 게임 카드 셀의 개체 체인에서 일치하는 graphic ID를 읽습니다.
#
# 플랫 4가 있는 Array Integer [graphic,x,y,z,graphic,x,y,z,...]. 지도 오류는 빈 배열과 메시지를 제공합니다. 일치하는 항목이
# 없으면 빈 배열이 생성됩니다.

SUB Main()
    # 각 항목에는 4개의 Integer가 사용됩니다.

    # 각 항목에는 4개의 Integer가 사용됩니다.
    VAR tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),0,65535,'')
    UO.Print(STR(GetArrayLength(tiles)/4))
END SUB
```

**매개변수 및 실행 설명:**

- 각 항목에는 4개의 Integer가 사용됩니다.

### graphic 및 높이 인쇄

```vb
# graphic 및 높이 인쇄
#
# 현재 로드된 게임 카드 셀의 개체 체인에서 일치하는 graphic ID를 읽습니다.
#
# 플랫 4가 있는 Array Integer [graphic,x,y,z,graphic,x,y,z,...]. 지도 오류는 빈 배열과 메시지를 제공합니다. 일치하는 항목이
# 없으면 빈 배열이 생성됩니다.

SUB Main()
    # 인덱스 i 및 i+3는 한 레코드의 graphic 및 z에 해당합니다.

    # 인덱스 i 및 i+3는 한 레코드의 graphic 및 z에 해당합니다.
    VAR tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),0,65535,'')
    FOR i = 0 TO GetArrayLength(tiles)-1 STEP 4
        UO.Print(STR(tiles[i])+' '+STR(tiles[i+3]))
    NEXT
END SUB
```

**매개변수 및 실행 설명:**

- 인덱스 i 및 i+3는 한 레코드의 graphic 및 z에 해당합니다.

### 역방향 범위

```vb
# 역방향 범위
#
# 현재 로드된 게임 카드 셀의 개체 체인에서 일치하는 graphic ID를 읽습니다.
#
# 플랫 4가 있는 Array Integer [graphic,x,y,z,graphic,x,y,z,...]. 지도 오류는 빈 배열과 메시지를 제공합니다. 일치하는 항목이
# 없으면 빈 배열이 생성됩니다.

SUB Main()
    # 100..99 범위에는 graphic가 포함되지 않으며 빈 배열이 생성됩니다.

    # 100..99 범위에는 graphic가 포함되지 않으며 빈 배열이 생성됩니다.
    VAR tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),100,99,'')
    UO.Print(STR(GetArrayLength(tiles)))
END SUB
```

**매개변수 및 실행 설명:**

- 100..99 범위에는 graphic가 포함되지 않으며 빈 배열이 생성됩니다.

---

[ru](API-UO-GetTileXYM) · [en](API-UO-GetTileXYM-en) · [uk](API-UO-GetTileXYM-uk) · [de](API-UO-GetTileXYM-de) · [fr](API-UO-GetTileXYM-fr) · [it](API-UO-GetTileXYM-it) · [es](API-UO-GetTileXYM-es) · [zh-tw](API-UO-GetTileXYM-zh-tw) · [ja](API-UO-GetTileXYM-ja) · [ko](API-UO-GetTileXYM-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
