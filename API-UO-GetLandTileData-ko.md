# UO.GetLandTileData

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

tiledata에서 확장된 토지 참조 레코드를 읽습니다.

## 정확한 구문

```text
UO.GetLandTileData(Tile:Any) -> Any
```

## 매개변수

- `Tile` — Graphic/type 레코드는 serial가 아니며 셀 내부의 인덱스도 아닙니다. 랜드 테이블은 팀 이름 자체로 선택됩니다.

## 반환값

유효한 graphic에 대한 7 필드의 Array입니다. name(String)를 제외한 모든 필드 Integer:

- `[0] graphic` - graphic/type 레코드.
- `[1] flags` — 하위 32 플래그 비트입니다.
- `[2] name` - tiledata(String)의 이름입니다.
- `[3] texId` - ID 지상 텍스처.
- `[4] wet` - wet가 설치된 경우 1, 그렇지 않은 경우 0입니다.
- `[5] impassable` - impassable이면 1, 그렇지 않으면 0입니다.
- `[6] noDiagonal` - noDiagonal이면 1, 그렇지 않으면 0입니다.

잘못된 graphic의 경우 참조 속성이 없습니다. 짧은 배열 `[переданный graphic, 0, ""]`가 반환됩니다. 속성을 읽기 전에 전체 길이를 확인하세요. 이것은 Pascal record 또는 개체 목록이 아닙니다.

## 동작

- 명령은 tiledata를 읽고 세계에서 이 graphic가 있는 항목이 필요하지 않습니다. 플래그는 리소스를 설명합니다. 결과는 전체 경로 확인을 대체하지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

tiledata에서 확장된 토지 참조 레코드를 읽습니다. 명령은 tiledata를 읽고 세계에서 이 graphic가 있는 항목이 필요하지 않습니다. 플래그는 리소스를 설명합니다. 결과는 전체 경로 확인을 대체하지 않습니다.

```csharp
case "getlandtiledata":
                    return BuildTileData(0, Arg(0));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. BuildTileData

`BuildTileData` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
return BuildTileData(0, Arg(0));
                case "getstatictiledata":
                    return BuildTileData(1, Arg(0));
                case "getlandtilesarray":
                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `BuildTileData`.

#### 3. BuildTileData

`BuildTileData` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
return BuildTileData(1, Arg(0));
                case "getlandtilesarray":
                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `BuildTileData`.

#### 4. BuildTileData

`BuildTileData` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `GetTileFlags`, `GetTileDataName`, `GetTileDataProperties`가 호출됩니다.

```csharp
private InjectionValue BuildTileData(int group, int tileId)
        {
            // Preserve the old [graphic, flags] indexes and append richer data.
            // Land: [graphic, flags, name, texId, wet, impassable, noDiagonal].
            // Static: [graphic, flags, name, weight, layer, count, animId, hue,
            //          lightIndex, height, wet, impassable, surface, foliage,
            //          door, wall, container].
            var values = new List<InjectionValue>
            {
                new InjectionValue(tileId),
                new InjectionValue(unchecked((int)bridge.GetTileFlags(group, tileId))),
                new InjectionValue(bridge.GetTileDataName(group, tileId))
            };
            values.AddRange(bridge.GetTileDataProperties(group, tileId).Select(value => new InjectionValue(value)));
            return new InjectionValue(values.ToArray());
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `BuildTileData`.

#### 5. GetTileFlags

`GetTileFlags` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public long GetTileFlags(int group, int tileId) => Invoke(() =>
        {
            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length)
                return unchecked((long)(ulong)Client.UO.FileManager.TileData.LandData[tileId].Flags);
            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length)
                return unchecked((long)(ulong)Client.UO.FileManager.TileData.StaticData[tileId].Flags);
            return 0L;
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetTileFlags`.

#### 6. GetTileDataName

`GetTileDataName` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public string GetTileDataName(int group, int tileId) => Invoke(() =>
        {
            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length)
                return Client.UO.FileManager.TileData.LandData[tileId].Name ?? string.Empty;
            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length)
                return Client.UO.FileManager.TileData.StaticData[tileId].Name ?? string.Empty;
            return string.Empty;
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetTileDataName`.

#### 7. GetTileDataProperties

`GetTileDataProperties` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int[] GetTileDataProperties(int group, int tileId) => Invoke(() =>
        {
            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length)
            {
                ref LandTiles data = ref Client.UO.FileManager.TileData.LandData[tileId];
                return new[] { (int)data.TexID, data.IsWet ? 1 : 0, data.IsImpassable ? 1 : 0, data.IsNoDiagonal ? 1 : 0 };
            }
            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length)
            {
                ref StaticTiles data = ref Client.UO.FileManager.TileData.StaticData[tileId];
                return new[]
                {
                    (int)data.Weight, (int)data.Layer, data.Count, (int)data.AnimID, (int)data.Hue, (int)data.LightIndex,
                    (int)data.Height, data.IsWet ? 1 : 0, data.IsImpassable ? 1 : 0, data.IsSurface ? 1 : 0,
                    data.IsFoliage ? 1 : 0, data.IsDoor ? 1 : 0, data.IsWall ? 1 : 0, data.IsContainer ? 1 : 0
                };
            }
            return Array.Empty<int>();
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetTileDataProperties`.

외부 명령의 결과: 유효한 graphic에 대한 7 필드의 Array. name(String)를 제외한 모든 필드 Integer:

- `[0] graphic` - graphic/type 레코드.
- `[1] flags` — 하위 32 플래그 비트입니다.
- `[2] name` - tiledata(String)의 이름입니다.
- `[3] texId` - ID 지상 텍스처.
- `[4] wet` - wet가 설치된 경우 1, 그렇지 않은 경우 0입니다.
- `[5] impassable` - impassable이면 1, 그렇지 않으면 0.
- `[6] noDiagonal` - noDiagonal이면 1, 그렇지 않으면 0입니다.

잘못된 graphic의 경우 참조 속성이 없습니다. 짧은 배열 `[переданный graphic, 0, ""]`가 반환됩니다. 속성을 읽기 전에 전체 길이를 확인하세요. 이것은 Pascal record 또는 개체 목록이 아닙니다.


## 예제

### 항목 이름 읽기

```vb
# 항목 이름 읽기
#
# tiledata에서 확장된 토지 참조 레코드를 읽습니다.
#
# 유효한 graphic에 대한 7 필드의 Array입니다. name(String)를 제외한 모든 필드 Integer:
#
# - `[0] graphic` - graphic/type 레코드.
# - `[1] flags` — 하위 32 플래그 비트입니다.
# - `[2] name` - tiledata(String)의 이름입니다.
# - `[3] texId` - ID 지상 텍스처.
# - `[4] wet` - wet가 설치된 경우 1, 그렇지 않은 경우 0입니다.
# - `[5] impassable` - impassable이면 1, 그렇지 않으면 0입니다.
# - `[6] noDiagonal` - noDiagonal이면 1, 그렇지 않으면 0입니다.
#
# 잘못된 graphic의 경우 참조 속성이 없습니다. 짧은 배열 `[переданный graphic, 0, ""]`가 반환됩니다. 속성을 읽기 전에 전체 길이를
# 확인하세요. 이것은 Pascal record 또는 개체 목록이 아닙니다.

SUB Main()
    # Tile — 선택한 테이블의 숫자 graphic입니다.
    # data[2]에는 이름이 포함됩니다. 길이 확인은 유효하지 않은 graphic의 짧은 항목과 전체 항목을 분리합니다.

    # Tile — 선택한 테이블의 숫자 graphic입니다.
    VAR data = UO.GetLandTileData(0x0003)
    IF GetArrayLength(data) = 7 THEN
        UO.Print(data[2])
    ELSE
        UO.Print('Tiledata entry is unavailable')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- Tile — 선택한 테이블의 숫자 graphic입니다.
- data[2]에는 이름이 포함됩니다. 길이 확인은 유효하지 않은 graphic의 짧은 항목과 전체 항목을 분리합니다.

### 개별 부울 플래그를 확인하세요.

```vb
# 개별 부울 플래그를 확인하세요.
#
# tiledata에서 확장된 토지 참조 레코드를 읽습니다.
#
# 유효한 graphic에 대한 7 필드의 Array입니다. name(String)를 제외한 모든 필드 Integer:
#
# - `[0] graphic` - graphic/type 레코드.
# - `[1] flags` — 하위 32 플래그 비트입니다.
# - `[2] name` - tiledata(String)의 이름입니다.
# - `[3] texId` - ID 지상 텍스처.
# - `[4] wet` - wet가 설치된 경우 1, 그렇지 않은 경우 0입니다.
# - `[5] impassable` - impassable이면 1, 그렇지 않으면 0입니다.
# - `[6] noDiagonal` - noDiagonal이면 1, 그렇지 않으면 0입니다.
#
# 잘못된 graphic의 경우 참조 속성이 없습니다. 짧은 배열 `[переданный graphic, 0, ""]`가 반환됩니다. 속성을 읽기 전에 전체 길이를
# 확인하세요. 이것은 Pascal record 또는 개체 목록이 아닙니다.

SUB Main()
    # data[5] - 별도의 필드 impassable: 1=true, 0=false.
    # 이 검사는 셀의 다른 개체나 캐릭터의 능력을 고려하지 않습니다.

    # data[5] - 별도의 필드 impassable: 1=true, 0=false.
    VAR data = UO.GetLandTileData(0x0003)
    IF GetArrayLength(data) = 7 THEN
        IF data[5] THEN
            UO.Print('Impassable flag is set')
        ELSE
            UO.Print('Impassable flag is not set')
        END IF
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- data[5] - 별도의 필드 impassable: 1=true, 0=false.
- 이 검사는 셀의 다른 개체나 캐릭터의 능력을 고려하지 않습니다.

### graphic 및 일반 플래그 마스크 인쇄

```vb
# graphic 및 일반 플래그 마스크 인쇄
#
# tiledata에서 확장된 토지 참조 레코드를 읽습니다.
#
# 유효한 graphic에 대한 7 필드의 Array입니다. name(String)를 제외한 모든 필드 Integer:
#
# - `[0] graphic` - graphic/type 레코드.
# - `[1] flags` — 하위 32 플래그 비트입니다.
# - `[2] name` - tiledata(String)의 이름입니다.
# - `[3] texId` - ID 지상 텍스처.
# - `[4] wet` - wet가 설치된 경우 1, 그렇지 않은 경우 0입니다.
# - `[5] impassable` - impassable이면 1, 그렇지 않으면 0입니다.
# - `[6] noDiagonal` - noDiagonal이면 1, 그렇지 않으면 0입니다.
#
# 잘못된 graphic의 경우 참조 속성이 없습니다. 짧은 배열 `[переданный graphic, 0, ""]`가 반환됩니다. 속성을 읽기 전에 전체 길이를
# 확인하세요. 이것은 Pascal record 또는 개체 목록이 아닙니다.

SUB Main()
    # data[0]는 전송된 graphic를 반복하고, data[1]는 일반 플래그 마스크입니다.
    # 마스크에는 동시에 여러 비트가 포함될 수 있습니다. 그 수치는 serial가 아닙니다.

    # data[0]는 전송된 graphic를 반복하고, data[1]는 일반 플래그 마스크입니다.
    VAR data = UO.GetLandTileData(0x0003)
    IF GetArrayLength(data) = 7 THEN
        UO.Print('Graphic: ' + CStr(data[0]))
        UO.Print('Flags: ' + CStr(data[1]))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- data[0]는 전송된 graphic를 반복하고, data[1]는 일반 플래그 마스크입니다.
- 마스크에는 동시에 여러 비트가 포함될 수 있습니다. 그 수치는 serial가 아닙니다.

---

[ru](API-UO-GetLandTileData) · [en](API-UO-GetLandTileData-en) · [uk](API-UO-GetLandTileData-uk) · [de](API-UO-GetLandTileData-de) · [fr](API-UO-GetLandTileData-fr) · [it](API-UO-GetLandTileData-it) · [es](API-UO-GetLandTileData-es) · [zh-tw](API-UO-GetLandTileData-zh-tw) · [ja](API-UO-GetLandTileData-ja) · [ko](API-UO-GetLandTileData-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
