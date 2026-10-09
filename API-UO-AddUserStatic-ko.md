# UO.AddUserStatic

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

로컬 스크립트 상태에 사용자 정의 정적 항목을 추가합니다. 숫자 graphic는 pathfinder로 장애물을 로컬에서 확인하는 데 사용됩니다. 개체가 서버에 생성되지 않습니다. 번호가 지정되지 않은 텍스트가 있는 2개의 인수 호출은 legacy 값을 유지하고 pathfinder에 정적을 추가하지 않습니다.

## 정확한 구문

```text
UO.AddUserStatic(StaticItem:Any, WorldNum:Any) -> Any
UO.AddUserStatic(graphic:Any, x:Any, y:Any, z:Any, hue:Any, map:Any) -> Integer
```

## 매개변수

- `StaticItem` — 숫자 graphic 또는 legacy 텍스트 값입니다.
- `WorldNum` — 녹화 또는 로컬 정적을 위한 지도 인덱스입니다.
- `graphic` — `0`에서 `65535`까지의 ID 정적입니다.
- `z` — 높이. pathfinder에 추가하면 값이 signed byte 범위로 제한됩니다.
- `hue` — hue; 추가되면 `0`에서 `65535`까지의 범위로 제한됩니다.
- `map` — 지도 색인; 관리자 처리의 경우 범위는 `0`–`255`로 제한됩니다.
- `x` — 세계 X 사용자 통계; Integer. 관리자는 현재 로드된 지도 내의 좌표를 수락합니다.
- `y` — 세계 Y 사용자 통계; Integer. 관리자는 현재 로드된 지도 내의 좌표를 수락합니다.

## 반환값

긍정적인 ID 항목이 생성되었습니다. 6개 매개변수 형식의 경우 음수 `graphic`, `x`, `y` 또는 `map`와 `65535` 위의 `graphic`는 `-1`가 됩니다. ID는 `UO.UserStaticExists`, `UO.RemoveUserStatic`로 전달되거나 legacy 항목을 확인/삭제하는 데 사용될 수 있습니다. 반환된 ID 자체는 정적이 서버에 표시되거나 적용되는지 확인하지 않습니다.

## 동작

- - `UO.AddUserStatic('tree', 0)` - `tree`는 숫자가 아니기 때문에 원래 값 쌍을 runtime 상태의 legacy 레코드로 저장합니다. pathfinder는 그것을 사용하지 않습니다.
- 숫자 graphic를 사용한 2개 매개변수 호출은 이 graphic의 정적을 캐릭터의 `z` 및 hue `0`를 사용하여 캐릭터의 현재 좌표에 추가합니다.
- 6개의 매개변수 호출은 주어진 graphic, 좌표, 높이, hue 및 지도를 사용하여 정적을 추가합니다. Pathfinding는 활성 카드에서만 클라이언트 tiledata의 graphic 플래그에 따라 이를 고려합니다.

이러한 항목은 스크립트 클라이언트에 로컬입니다. 게임 개체를 생성하거나 네트워크를 요청하거나 shard의 데이터를 변경하지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

로컬 스크립트 상태에 사용자 정의 정적 항목을 추가합니다. 숫자 graphic는 pathfinder에 의한 로컬 장애물 확인에 사용됩니다. 개체가 서버에 생성되지 않습니다. 번호가 지정되지 않은 텍스트가 있는 2개의 인수 호출은 legacy 값을 유지하고 pathfinder에 정적을 추가하지 않습니다. 이 단계에서는 `GetX`, `GetY`, `GetZ`가 호출됩니다. `NextUserStaticId`, `UserStatics`의 상태를 읽거나 변경합니다. 오류 분기에서는 NativeSubrutineException가 발생합니다. 조건은 코드에 제공됩니다. - `UO.AddUserStatic('tree', 0)` - `tree`는 숫자가 아니기 때문에 원래 값 쌍을 runtime 상태의 legacy 레코드로 저장합니다. pathfinder는 그것을 사용하지 않습니다.
- 숫자 graphic를 사용한 2개 매개변수 호출은 이 graphic의 정적을 캐릭터의 `z` 및 hue `0`를 사용하여 캐릭터의 현재 좌표에 추가합니다.
- 6개의 매개변수 호출은 주어진 graphic, 좌표, 높이, hue 및 지도를 사용하여 정적을 추가합니다. Pathfinding는 활성 카드에서만 클라이언트 tiledata의 graphic 플래그에 따라 이를 고려합니다.

이러한 항목은 스크립트 클라이언트에 로컬입니다. 게임 개체를 생성하거나 네트워크를 요청하거나 shard의 데이터를 변경하지 않습니다.

```csharp
case "adduserstatic":
                {
                    int map = Arg(1, bridge.WorldNumber);
                    if (arguments[0].Kind != InjectionValueKind.Array)
                    {
                        int graphic = 0;
                        if (arguments[0].Kind == InjectionValueKind.String &&
                            !NumberConversions.TryStr2Int(arguments[0].String, out graphic))
                        {
                            int legacyId = state.NextUserStaticId++;
                            state.UserStatics[legacyId] = Text(0) + "|" + Text(1);
                            return new InjectionValue(legacyId);
                        }
                        graphic = arguments[0].Kind == InjectionValueKind.String
                            ? graphic
                            : NumberConversions.ToInt(arguments[0]);
                        return new InjectionValue(AddUserStatic(graphic, bridge.GetX(bridge.Self), bridge.GetY(bridge.Self),
                            bridge.GetZ(bridge.Self), 0, map));
                    }
                    if (arguments[0].Array.Length < 4)
                        throw new NativeSubrutineException("AddUserStatic expects [graphic,x,y,z,color] and world number, or graphic,x,y,z,color,world.");
                    InjectionValue[] item = arguments[0].Array;
                    return new InjectionValue(AddUserStatic(
                        NumberConversions.ToInt(item[0]), NumberConversions.ToInt(item[1]), NumberConversions.ToInt(item[2]),
                        NumberConversions.ToInt(item[3]), item.Length > 4 ? NumberConversions.ToInt(item[4]) : 0, map));
                }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. Register

`Register` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.UserStaticExists", (Func<InjectionValue, int>)UserStaticExists));
            metadata.Add(new NativeSubrutineDefinition("UO.AddUserStatic", 6, values => new InjectionValue(AddUserStatic(
                    NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]),
                    NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5]))),
                new[] { "graphic", "x", "y", "z", "hue", "map" },
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Register`.

#### 3. AddUserStatic

`AddUserStatic` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `AddUserStatic`가 호출됩니다. `NextUserStaticId`, `UserStatics`의 상태를 읽거나 변경합니다.

```csharp
private int AddUserStatic(int graphic, int x, int y, int z, int hue, int map)
        {
            if (graphic < 0 || graphic > ushort.MaxValue || x < 0 || y < 0 || map < 0)
                return -1;
            int id = state.NextUserStaticId++;
            state.UserStatics[id] = string.Join("|", graphic, x, y, z, hue, map);
            bridge.AddUserStatic(id, graphic, x, y, z, hue, map);
            return id;
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `AddUserStatic`.

#### 4. AddUserStatic

`AddUserStatic` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
internal void AddUserStatic(int id, int graphic, int x, int y, int z, int hue, int map)
        {
            if (id <= 0 || graphic < 0 || graphic > ushort.MaxValue || x < 0 || x > ushort.MaxValue
                || y < 0 || y > ushort.MaxValue || map < 0 || map > byte.MaxValue)
                return;
            _userStatics[id] = new UserStaticInfo(id, (ushort)graphic, (ushort)x, (ushort)y,
                (sbyte)Math.Clamp(z, sbyte.MinValue, sbyte.MaxValue), (ushort)Math.Clamp(hue, 0, ushort.MaxValue), (byte)map);
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 기능 `AddUserStatic`.

#### 5. GetX

`GetX` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetX`.

#### 6. GetY

`GetY` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetY`.

#### 7. GetZ

`GetZ` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetZ`.

#### 8. AddUserStatic

`AddUserStatic` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `AddUserStatic`가 호출됩니다.

```csharp
public void AddUserStatic(int id, int graphic, int x, int y, int z, int hue, int map) =>
            Invoke(() => _manager.AddUserStatic(id, graphic, x, y, z, hue, map));
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `AddUserStatic`.

외부 명령의 결과: 생성된 레코드의 양수 ID입니다. 6개 매개변수 형식의 경우 음수 `graphic`, `x`, `y` 또는 `map`와 `65535` 위의 `graphic`는 `-1`가 됩니다. ID는 `UO.UserStaticExists`, `UO.RemoveUserStatic`로 전달되거나 legacy 항목을 확인/삭제하는 데 사용될 수 있습니다. 반환된 ID 자체는 정적이 서버에 표시되거나 적용되는지 확인하지 않습니다.


## 예제

### 쌍을 legacy 데이터로 저장합니다. 텍스트 StaticItem는 pathfinder에 대한 장애물을 생성하지 않습니다.

```vb
# 쌍을 legacy 데이터로 저장합니다. 텍스트 StaticItem는 pathfinder에 대한 장애물을 생성하지 않습니다.
#
# 로컬 스크립트 상태에 사용자 정의 정적 항목을 추가합니다. 숫자 graphic는 pathfinder로 장애물을 로컬에서 확인하는 데 사용됩니다. 개체가 서버에 생성되지
# 않습니다. 번호가 지정되지 않은 텍스트가 있는 2개의 인수 호출은 legacy 값을 유지하고 pathfinder에 정적을 추가하지 않습니다.
#
# 긍정적인 ID 항목이 생성되었습니다. 6개 매개변수 형식의 경우 음수 `graphic`, `x`, `y` 또는 `map`와 `65535` 위의 `graphic`는
# `-1`가 됩니다. ID는 `UO.UserStaticExists`, `UO.RemoveUserStatic`로 전달되거나 legacy 항목을 확인/삭제하는 데 사용될 수
# 있습니다. 반환된 ID 자체는 정적이 서버에 표시되거나 적용되는지 확인하지 않습니다.

SUB Main()
    # 쌍을 legacy 데이터로 저장합니다. 텍스트 StaticItem는 pathfinder에 대한 장애물을 생성하지 않습니다.

    # 쌍을 legacy 데이터로 저장합니다. 텍스트 StaticItem는 pathfinder에 대한 장애물을 생성하지 않습니다.
    VAR legacyId = UO.AddUserStatic('tree', 0)
    UO.Print(CStr(legacyId))
END SUB
```

**매개변수 및 실행 설명:**

- 쌍을 legacy 데이터로 저장합니다. 텍스트 StaticItem는 pathfinder에 대한 장애물을 생성하지 않습니다.

### 현재 지도의 캐릭터 위치에 숫자 graphic가 추가됩니다.

```vb
# 현재 지도의 캐릭터 위치에 숫자 graphic가 추가됩니다.
#
# 로컬 스크립트 상태에 사용자 정의 정적 항목을 추가합니다. 숫자 graphic는 pathfinder로 장애물을 로컬에서 확인하는 데 사용됩니다. 개체가 서버에 생성되지
# 않습니다. 번호가 지정되지 않은 텍스트가 있는 2개의 인수 호출은 legacy 값을 유지하고 pathfinder에 정적을 추가하지 않습니다.
#
# 긍정적인 ID 항목이 생성되었습니다. 6개 매개변수 형식의 경우 음수 `graphic`, `x`, `y` 또는 `map`와 `65535` 위의 `graphic`는
# `-1`가 됩니다. ID는 `UO.UserStaticExists`, `UO.RemoveUserStatic`로 전달되거나 legacy 항목을 확인/삭제하는 데 사용될 수
# 있습니다. 반환된 ID 자체는 정적이 서버에 표시되거나 적용되는지 확인하지 않습니다.

SUB Main()
    # 현재 지도의 캐릭터 위치에 숫자 graphic가 추가됩니다.

    # 현재 지도의 캐릭터 위치에 숫자 graphic가 추가됩니다.
    VAR staticId = UO.AddUserStatic(0x0CCA, UO.GetWorldNum())
    UO.Print(CStr(staticId))
END SUB
```

**매개변수 및 실행 설명:**

- 현재 지도의 캐릭터 위치에 숫자 graphic가 추가됩니다.

### 지정된 위치와 지정된 맵에 로컬 static graphic를 명시적으로 추가합니다.

```vb
# 지정된 위치와 지정된 맵에 로컬 static graphic를 명시적으로 추가합니다.
#
# 로컬 스크립트 상태에 사용자 정의 정적 항목을 추가합니다. 숫자 graphic는 pathfinder로 장애물을 로컬에서 확인하는 데 사용됩니다. 개체가 서버에 생성되지
# 않습니다. 번호가 지정되지 않은 텍스트가 있는 2개의 인수 호출은 legacy 값을 유지하고 pathfinder에 정적을 추가하지 않습니다.
#
# 긍정적인 ID 항목이 생성되었습니다. 6개 매개변수 형식의 경우 음수 `graphic`, `x`, `y` 또는 `map`와 `65535` 위의 `graphic`는
# `-1`가 됩니다. ID는 `UO.UserStaticExists`, `UO.RemoveUserStatic`로 전달되거나 legacy 항목을 확인/삭제하는 데 사용될 수
# 있습니다. 반환된 ID 자체는 정적이 서버에 표시되거나 적용되는지 확인하지 않습니다.

SUB Main()
    # 지정된 위치와 지정된 맵에 로컬 static graphic를 명시적으로 추가합니다.

    # 지정된 위치와 지정된 맵에 로컬 static graphic를 명시적으로 추가합니다.
    VAR staticId = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.GetWorldNum())
    UO.Print(CStr(staticId))
END SUB
```

**매개변수 및 실행 설명:**

- 지정된 위치와 지정된 맵에 로컬 static graphic를 명시적으로 추가합니다.

---

[ru](API-UO-AddUserStatic) · [en](API-UO-AddUserStatic-en) · [uk](API-UO-AddUserStatic-uk) · [de](API-UO-AddUserStatic-de) · [fr](API-UO-AddUserStatic-fr) · [it](API-UO-AddUserStatic-it) · [es](API-UO-AddUserStatic-es) · [zh-tw](API-UO-AddUserStatic-zh-tw) · [ja](API-UO-AddUserStatic-ja) · [ko](API-UO-AddUserStatic-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
