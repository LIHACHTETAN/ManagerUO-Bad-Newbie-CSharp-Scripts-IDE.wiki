# UO.InfoTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

현재 지도의 토지/정적 개체에 대한 정보를 표시합니다.

## 정확한 구문

```text
UO.InfoTile() -> Unit
UO.InfoTile(x:Any) -> Unit
UO.InfoTile(x:Any, y:Any) -> Unit
```

## 매개변수

- `x` — 세계 좌표 X. 단일 인수 형식에서는 Y가 문자에서 가져옵니다.
- `y` — 세계 좌표 Y. 두 인수는 X/Y를 지정합니다. 이 명령에는 Z 또는 map 매개변수가 없습니다.

## 반환값

Unit - 반환 값이 없습니다. 결과는 serial, graphic/type, 수량 또는 true/false로 할당될 수 없습니다. 정보는 스크립트로 반환되지 않고 인터페이스/로그로 출력됩니다.

## 동작

- 인수가 없는 대화형 명령은 접지/정적 범위를 엽니다. 아이템이나 캐릭터 선택이 거부됩니다. 선택한 타일이 창과 일지에 표시됩니다.
- 인수가 없는 일반 스크립트는 범위가 없는 문자의 X/Y를 읽습니다. 좌표 모양은 지정된 셀의 지면(Land)을 구체적으로 찾습니다. Z의 정적 레이어를 선택하지 않습니다.
- 명령 모드에서는 발견한 토지도 창에 표시됩니다. 일반 스크립트에서는 정보가 로그에 출력됩니다. 배열의 정적 레코드를 읽으려면 GetStaticTileData/GetWorldCell를 사용하세요.
- 지도를 로드해야 합니다. 토지가 없으면 반환된 개체가 없습니다. 메시지가 표시됩니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteLegacyManualAlias

현재 지도의 토지/정적 개체에 대한 정보를 표시합니다.

등록된 양식:
```text
UO.InfoTile() -> Unit
UO.InfoTile(x:Any) -> Unit
UO.InfoTile(x:Any, y:Any) -> Unit
```

인수가 없는 대화형 명령은 접지/정적 범위를 엽니다. 아이템이나 캐릭터 선택이 거부됩니다. 선택한 타일이 창과 일지에 표시됩니다.

테스트된 조각 C#:
```csharp
case "infotile":
                    if (arguments.Length == 0 && bridge.RequestInteractiveTileInfoTarget() != 0)
                        break;
                    SystemMessage(bridge.GetTileInfoText(
                        arguments.Length > 0 ? Arg(0) : bridge.GetX(bridge.Self),
                        arguments.Length > 1 ? Arg(1) : bridge.GetY(bridge.Self),
                        bridge.WorldNumber));
                    break;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

#### 2. RequestInteractiveTileInfoTarget

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

인수가 없는 일반 스크립트는 범위가 없는 문자의 X/Y를 읽습니다. 좌표 형식은 지정된 셀의 지면(Land)을 구체적으로 찾습니다. Z에서 정적 레이어를 선택하지 않습니다.

테스트된 조각 C#:
```csharp
public int RequestInteractiveTileInfoTarget()
        {
            if (!_interactiveCommands)
                return 0;

            return Invoke(() =>
            {
                _world.TargetManager.SetTargeting(selected =>
                {
                    bool valid = selected != null && selected is not Entity;
                    string result = valid
                        ? FormatTileInfo(selected, _world.MapIndex)
                        : "UO.InfoTile: select a land or static map tile, not an item or mobile.";
                    if (valid)
                        OpenInteractiveInfoGump("Basic Tile Information", result);
                    PrintInteractiveResult(result);
                }, 0, TargetType.Neutral);
                PrintInteractiveResult("UO.InfoTile: target a land or static map tile.");
                return 1;
            });
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `RequestInteractiveTileInfoTarget`.

#### 3. GetTileInfoText

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

명령 모드에서는 발견한 토지도 창에 표시됩니다. 일반 스크립트에서는 정보가 로그에 출력됩니다. 배열의 정적 레코드를 읽으려면 GetStaticTileData/GetWorldCell를 사용하세요.

테스트된 조각 C#:
```csharp
public string GetTileInfoText(int x, int y, int map) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
                return $"UO.InfoTile: map {map} is not the currently loaded map {_world.MapIndex}.";

            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile is Land)
                {
                    string result = FormatTileInfo(tile, map);
                    OpenInteractiveInfoGump("Basic Tile Information", result);
                    return result;
                }
            }
            return $"UO.InfoTile: no land tile is available at X={x}, Y={y}, map={map}.";
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetTileInfoText`.

#### 4. GetX

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

지도를 로드해야 합니다. 토지가 없으면 반환된 개체가 없습니다. 메시지가 표시됩니다.

테스트된 조각 C#:
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetX`.

#### 5. GetY

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

지도를 로드해야 합니다. 토지가 없으면 반환된 개체가 없습니다. 메시지가 표시됩니다.

테스트된 조각 C#:
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetY`.

Unit - 반환 값이 없습니다. 결과는 serial, graphic/type, 수량 또는 true/false로 할당될 수 없습니다. 정보는 스크립트로 반환되지 않고 인터페이스/로그로 출력됩니다.


## 예제

### 캐릭터 아래의 땅

```vb
# 캐릭터 아래의 땅
#
# 현재 지도의 토지/정적 개체에 대한 정보를 표시합니다.
#
# Unit - 반환 값이 없습니다. 결과는 serial, graphic/type,
# 수량 또는 true/false. 정보는 스크립트로 반환되지 않고 인터페이스/로그로 출력됩니다.

SUB Main()
    # 논쟁이 없습니다. X/Y 프로시저에서는 문자에서 가져옵니다.
    # 이는 Array나 레이어 번호가 아닌 정보 출력입니다.

    UO.InfoTile()
END SUB
```

**매개변수 및 실행 설명:**

- 논쟁이 없습니다. X/Y 프로시저에서는 문자에서 가져옵니다.
- 이는 Array나 레이어 번호가 아닌 정보 출력입니다.

### 지정된 셀

```vb
# 지정된 셀
#
# 현재 지도의 토지/정적 개체에 대한 정보를 표시합니다.
#
# Unit - 반환 값이 없습니다. 결과는 serial, graphic/type,
# 수량 또는 true/false. 정보는 스크립트로 반환되지 않고 인터페이스/로그로 출력됩니다.

SUB Main()
    # x=1445, y=1690 — 현재 카드의 셀.
    # 명령은 이 셀의 접지를 설명합니다. 정적 개체의 경우 대화형 선택이 필요합니다.
    # API가 정적을 읽는 중입니다.

    UO.InfoTile(1445, 1690)
END SUB
```

**매개변수 및 실행 설명:**

- x=1445, y=1690 — 현재 카드의 셀.
- 명령은 이 셀의 접지를 설명합니다. 정적 객체의 경우 대화형 선택이나 API 읽기 정적이 필요합니다.

### X를 따라 인접한 셀

```vb
# X를 따라 인접한 셀
#
# 현재 지도의 토지/정적 개체에 대한 정보를 표시합니다.
#
# Unit - 반환 값이 없습니다. 결과는 serial, graphic/type,
# 수량 또는 true/false. 정보는 스크립트로 반환되지 않고 인터페이스/로그로 출력됩니다.

SUB Main()
    # x만 전송되었습니다. Y는 캐릭터의 좌표로 유지됩니다.
    # Height 및 map는 인수로 지정되지 않습니다.

    VAR x = UO.GetX() + 1
    UO.InfoTile(x)
END SUB
```

**매개변수 및 실행 설명:**

- x만 전송되었습니다. Y는 캐릭터의 좌표로 유지됩니다.
- Height 및 map는 인수로 지정되지 않습니다.

---

[ru](API-UO-InfoTile) · [en](API-UO-InfoTile-en) · [uk](API-UO-InfoTile-uk) · [de](API-UO-InfoTile-de) · [fr](API-UO-InfoTile-fr) · [it](API-UO-InfoTile-it) · [es](API-UO-InfoTile-es) · [zh-tw](API-UO-InfoTile-zh-tw) · [ja](API-UO-InfoTile-ja) · [ko](API-UO-InfoTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
