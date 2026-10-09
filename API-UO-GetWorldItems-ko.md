# UO.GetWorldItems

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

월드 아이템 또는 선택한 컨테이너의 배열 ID를 반환합니다.

## 정확한 구문

```text
UO.GetWorldItems() -> Any
UO.GetWorldItems(type:Any) -> Any
UO.GetWorldItems(type:Any, color:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any, maxZ:Any) -> Any
```

## 매개변수

- `type` — 필터링된 형식의 첫 번째 인수: graphic/type, -1 또는 0xFFFF - 모두. 이것은 serial가 아닙니다. 모든 인수가 없으면 필터링하지 않고 별도의 형식을 사용합니다.
- `color` — Hue; 기본 -1, 모든 색상. 0xFFFF는 모든 hue도 허용합니다.
- `distance` — X/Y에 따른 셀의 반경입니다. 음수 값 또는 부재는 FindDistance를 사용합니다. 0는 동일한 셀을 의미합니다. 컨테이너의 경우 내부 X/Y가 아닌 컨테이너까지의 거리가 확인됩니다.
- `container` — 기본값은 지구입니다. ground, 숫자 0/1 및 해당 문자열 - 접지. backpack, my 및 숫자 -1는 배낭의 직접적인 내용입니다. 컨테이너의 Serial/hex-문자열/별칭 - 직접적인 내용. self는 상위가 문자인 항목을 선택합니다. 알 수 없는 이름과 사라진 배낭은 땅이 아닌 빈 배열을 제공합니다.
- `nearest` — 기본값은 FALSE입니다. TRUE는 거리를 기준으로 정렬한 다음 숫자 serial를 기준으로 정렬합니다. 하나의 컨테이너에 대해 모든 결과의 거리는 동일합니다.
- `maxZ` — self에 대한 허용 높이 차이. 음수 값 또는 부재는 FindVertical를 사용합니다. 0에는 동일한 높이가 필요합니다. 컨테이너에서는 컨테이너 자체의 높이를 사용합니다.

## 반환값

Array<Integer> - serial/ID 항목(type, 좌표 또는 Amount 아님) 일치하는 항목이 없는 빈 Array입니다. GetWorldItems()는 Ignore/범위/높이 없이 컨테이너 외부에 로드된 모든 항목을 반환합니다. GetWorldItems(type,...)는 나열된 필터와 Ignore를 사용합니다. NPC/players는 어떤 형태로도 포함되지 않습니다.

## 동작

- 클라이언트가 이미 다운로드한 데이터를 읽습니다. 이 명령은 전체 서버에서 컨테이너를 열거나 항목을 이동하거나 개체를 다운로드하지 않습니다.
- Array는 0의 인덱스가 포함된 배열입니다. VAR에 저장하고, 접속 전 GetArrayLength를 확인하세요. 스냅샷을 찍은 후 요소가 세계에서 사라질 수 있습니다. 조치를 취하기 전에 Exists(serial)를 확인하세요.
- FindItem/FindCount/GetFoundItems 이미지는 변경되지 않습니다. 팀은 용기를 개봉하거나 동봉된 가방을 통과하지 않습니다.
- 제한을 비활성화하려면 -1만으로는 충분하지 않습니다. 이는 무한 반경이 아니라 현재 설정을 선택하는 것입니다. 원하는 음수가 아닌 distance/maxZ를 지정하거나 로드된 모든 토지 항목에 대해 인수 없는 형식을 사용합니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

월드 아이템 또는 선택한 컨테이너의 배열 ID를 반환합니다.

등록된 양식:
```text
UO.GetWorldItems() -> Any
UO.GetWorldItems(type:Any) -> Any
UO.GetWorldItems(type:Any, color:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any, maxZ:Any) -> Any
```

클라이언트가 이미 다운로드한 데이터를 읽습니다. 이 명령은 전체 서버에서 컨테이너를 열거나 항목을 이동하거나 개체를 다운로드하지 않습니다.

테스트된 조각 C#:
```csharp
case "getworlditems":
                    return new InjectionValue(bridge.GetWorldItems().Select(serial => new InjectionValue(serial)).ToArray());
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. RegisterCompactSearchApi

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

Array는 0의 인덱스가 포함된 배열입니다. VAR에 저장하고, 접속하기 전에 GetArrayLength를 확인하세요. 스냅샷을 찍은 후 세계에서 요소가 사라질 수 있습니다. 조치를 취하기 전에 Exists(serial)를 확인하세요.

테스트된 조각 C#:
```csharp
                string[] names = { "type", "color", "distance", "container", "nearest", "maxZ" };
                targetMetadata.Add(new NativeSubrutineDefinition("UO.GetWorldItems", capturedArity,
                    values => CompactGetWorldItems(values), names.Take(capturedArity).ToArray(), null));
            }

```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `RegisterCompactSearchApi`.

#### 3. GetWorldItems

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

FindItem/FindCount/GetFoundItems 이미지는 변경되지 않습니다. 팀은 용기를 개봉하거나 동봉된 가방을 통과하지 않습니다.

테스트된 조각 C#:
```csharp
public int[] GetWorldItems() => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && item.OnGround)
            .Select(item => (int)item.Serial).ToArray());
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetWorldItems`.

#### 4. GetFindVertical

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

제한을 비활성화하려면 -1만으로는 충분하지 않습니다. 이는 무한 반경이 아닌 현재 설정의 선택입니다. 원하는 음수가 아닌 distance/maxZ를 지정하거나 로드된 모든 토지 항목에 대해 인수 없는 형식을 사용합니다.

테스트된 조각 C#:
```csharp
public int GetFindVertical() => State.FindVertical;
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetFindVertical`.

Array<Integer> - serial/ID 항목(type, 좌표 또는 Amount 아님) 일치하는 항목이 없는 빈 Array입니다. GetWorldItems()는 Ignore/범위/높이 없이 컨테이너 외부에 로드된 모든 항목을 반환합니다. GetWorldItems(type,...)는 나열된 필터와 Ignore를 사용합니다. NPC/players는 어떤 형태로도 포함되지 않습니다.


## 예제

### 적재된 모든 토지 항목을 계산합니다.

```vb
# 적재된 모든 토지 항목을 계산합니다.
#
# 월드 아이템 또는 선택한 컨테이너의 배열 ID를 반환합니다.
#
# Array<Integer> - serial/ID 항목(type, 좌표 또는 Amount 아님) 없는 빈 Array
# 우연의 일치. GetWorldItems()는 컨테이너 외부에 로드된 모든 항목을 반환합니다.
# Ignore/범위/고도; GetWorldItems(type,...)는 나열된 필터와 Ignore를 사용합니다.
# NPC/players는 어떤 형태로도 포함되지 않습니다.

SUB Main()
    # 매개변수 없음: 필터가 없는 특수 형식입니다.
    # 결과가 모든 맵이나 서버 항목을 의미하는 것은 아닙니다. Ignore는 여기에 적용되지 않습니다.

    VAR items = UO.GetWorldItems()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**매개변수 및 실행 설명:**

- 매개변수 없음: 필터가 없는 특수 형식입니다.
- 결과가 모든 맵이나 서버 항목을 의미하는 것은 아닙니다. Ignore는 여기에 적용되지 않습니다.

### 원하는 유형과 색상의 가장 가까운 스택을 찾으십시오.

```vb
# 원하는 유형과 색상의 가장 가까운 스택을 찾으십시오.
#
# 월드 아이템 또는 선택한 컨테이너의 배열 ID를 반환합니다.
#
# Array<Integer> - serial/ID 항목(type, 좌표 또는 Amount 아님) 없는 빈 Array
# 우연의 일치. GetWorldItems()는 컨테이너 외부에 로드된 모든 항목을 반환합니다.
# Ignore/범위/고도; GetWorldItems(type,...)는 나열된 필터와 Ignore를 사용합니다.
# NPC/players는 어떤 형태로도 포함되지 않습니다.

SUB Main()
    # type=0x0EED - 금, color=-1 - 모두; distance=5, container=ground, nearest=TRUE, maxZ=3.
    # 첫 번째 항목은 가장 가까운 무시할 수 없는 항목입니다. 거리는 벽을 확인하지 않거나
    # 환승 가능.

    VAR items = UO.GetWorldItems(0x0EED, -1, 5, 'ground', TRUE, 3)
    IF GetArrayLength(items) > 0 THEN
        VAR item = items[0]
        IF UO.Exists(item) THEN
            UO.Print('Nearest ID: 0x' + Hex(item))
        END IF
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- type=0x0EED - 금, color=-1 - 모두; distance=5, container=ground, nearest=TRUE, maxZ=3.
- 첫 번째 항목은 가장 가까운 무시할 수 없는 항목입니다. 거리는 벽을 확인하거나 접근성을 전달하지 않습니다.

### 배낭의 내용을 직접 계산

```vb
# 배낭의 내용을 직접 계산
#
# 월드 아이템 또는 선택한 컨테이너의 배열 ID를 반환합니다.
#
# Array<Integer> - serial/ID 항목(type, 좌표 또는 Amount 아님) 없는 빈 Array
# 우연의 일치. GetWorldItems()는 컨테이너 외부에 로드된 모든 항목을 반환합니다.
# Ignore/범위/고도; GetWorldItems(type,...)는 나열된 필터와 Ignore를 사용합니다.
# NPC/players는 어떤 형태로도 포함되지 않습니다.

SUB Main()
    # 모든 type/color; my는 배낭을 선택합니다. 거리 20와 차이 Z 255는 컨테이너를 나타냅니다.
    # FALSE는 원래 순서를 유지합니다.
    # 직선 items는 계산되지만 스택에 있는 직선이나 중첩된 가방의 내용은 계산되지 않습니다. 배낭 없이
    # 빈 Array를 반환합니다.

    VAR items = UO.GetWorldItems(-1, -1, 20, 'my', FALSE, 255)
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**매개변수 및 실행 설명:**

- 모든 type/color; my는 배낭을 선택합니다. 거리 20와 차이 Z 255는 컨테이너를 나타냅니다. FALSE는 원래 순서를 유지합니다.
- 직선 items는 계산되지만 스택에 있는 직선이나 중첩된 가방의 내용은 계산되지 않습니다. 배낭이 없으면 빈 Array가 반환됩니다.

---

[ru](API-UO-GetWorldItems) · [en](API-UO-GetWorldItems-en) · [uk](API-UO-GetWorldItems-uk) · [de](API-UO-GetWorldItems-de) · [fr](API-UO-GetWorldItems-fr) · [it](API-UO-GetWorldItems-it) · [es](API-UO-GetWorldItems-es) · [zh-tw](API-UO-GetWorldItems-zh-tw) · [ja](API-UO-GetWorldItems-ja) · [ko](API-UO-GetWorldItems-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
