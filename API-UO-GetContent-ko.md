# UO.GetContent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

컨테이너나 지상에 적재된 물품의 내용물을 직접 읽어냅니다.

## 정확한 구문

```text
UO.GetContent(ID:Any) -> Any
```

## 매개변수

- `ID` — 특정 개체의 Serial/ID: Integer, 십진수/hex 문자열 또는 설정된 별칭 self, backpack, lasttarget, lastobject 또는 이름 AddObject. 이것은 graphic/type가 아닙니다. my/backpack 라인은 백팩을 선택합니다. 명시적인 0, "0" 또는 "ground" 랜드만 선택합니다. 알 수 없는 별칭, 누락된 배낭, 음수 ID 또는 부적절한 값 유형으로 인해 빈 배열이 생성됩니다.

## 반환값

Array<Integer> - 각 직계 하위 항목의 serial입니다. ground/0의 경우 - 컨테이너 외부 품목; 일반적인 접지 표시 0 및 0xFFFFFFFF가 모두 고려됩니다. 항목이 없으면 빈 Array가 반환됩니다. 목록에는 type가 아닌 ID가 포함되어 있으며 레이어가 없습니다.

## 동작

- 클라이언트가 이미 다운로드한 데이터를 읽습니다. 이 명령은 전체 서버에서 컨테이너를 열거나 항목을 이동하거나 개체를 다운로드하지 않습니다.
- Array는 0의 인덱스가 포함된 배열입니다. VAR에 저장하고, 접속 전 GetArrayLength를 확인하세요. 스냅샷을 찍은 후 요소가 세계에서 사라질 수 있습니다. 조치를 취하기 전에 Exists(serial)를 확인하세요.
- 중첩된 백의 재귀적 순회, 거리별 정렬, Ignore 또는 FindDistance/FindVertical 필터는 없습니다. 일반 FindType의 스냅샷은 변경되지 않습니다.
- 열지 않은 상자는 비어 있는 것처럼 보일 수 있습니다. 수신된 데이터가 없다고 해서 서버가 비어 있다는 의미는 아닙니다. 먼저 열린 용기를 사용하고 내용물이 나올 때까지 기다립니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

컨테이너나 지상에 적재된 물품의 내용물을 직접 읽어냅니다. 이 단계에서는 `GetEquipment`, `GetContent`가 호출됩니다. 클라이언트가 이미 다운로드한 데이터를 읽습니다. 이 명령은 전체 서버에서 컨테이너를 열거나 항목을 이동하거나 개체를 다운로드하지 않습니다. Array는 0의 인덱스가 포함된 배열입니다. VAR에 저장하고, 접속하기 전에 GetArrayLength를 확인하세요. 스냅샷을 찍은 후 요소가 세계에서 사라질 수 있습니다. 조치를 취하기 전에 Exists(serial)를 확인하세요. 중첩된 백의 재귀적 순회, 거리별 정렬, Ignore 또는 FindDistance/FindVertical 필터는 없습니다. 일반 FindType의 사진은 변하지 않습니다. 열지 않은 상자는 비어 있는 것처럼 보일 수 있습니다. 수신된 데이터가 없다고 해서 서버가 비어 있다는 의미는 아닙니다. 먼저 열린 용기를 사용하고 내용물이 나올 때까지 기다립니다.

```csharp
case "getcontent":
                case "getequipment":
                {
                    InjectionValue selection = arguments[0];
                    bool ground = false, explicitZero;
                    int container;
                    if (selection.Kind == InjectionValueKind.String)
                    {
                        string text = Text(0).Trim();
                        ground = text.Equals("ground", StringComparison.OrdinalIgnoreCase);
                        explicitZero = NumberConversions.TryStr2Int(text, out int literal) && literal == 0;
                        container = ground ? 0 : text.Equals("my", StringComparison.OrdinalIgnoreCase)
                            ? bridge.Backpack : GetObject(text);
                    }
                    else
                    {
                        if (selection.Kind != InjectionValueKind.Integer && selection.Kind != InjectionValueKind.Decimal)
                            return new InjectionValue(Array.Empty<InjectionValue>());
                        container = Arg(0);
                        explicitZero = selection.Kind == InjectionValueKind.Integer ? selection.Integer == 0 : selection.Decimal == 0d;
                    }
                    // Only an explicit ground/zero selector may query world items.
                    if (container < 0 || container == 0 && !ground && !explicitZero)
                        return new InjectionValue(Array.Empty<InjectionValue>());
                    bool equipment = name.Equals("GetEquipment", StringComparison.OrdinalIgnoreCase);
                    int[] items = equipment
                        ? container == 0 ? Array.Empty<int>() : bridge.GetEquipment(container)
                        : bridge.GetContent(container);
                    return new InjectionValue(items.Select(serial => new InjectionValue(serial)).ToArray());
                }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. GetObject

`GetObject` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
private int GetObject(InjectionValue name)
        {
            if (TryGetObject(name, out int id))
                return id;
            return -1;
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetObject`.

#### 3. GetObject

`GetObject` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetObject(string name)
        {
            if (!TryGetObject(name, out int id))
                return 0;

            return id;
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetObject`.

#### 4. GetObject

`GetObject` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
return GetObject(id);
        }

        private int ConvertClientSearchContainer(InjectionValue value)
        {
            int container;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetObject`.

#### 5. GetObject

`GetObject` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetObject(string id)
        {
            if (Objects.TryGet(id, out var value))
                return value;

            if (NumberConversions.TryStr2Int(id, out value))
                return value;

            return 0;
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionRuntime.cs`; 기능 `GetObject`.

#### 6. GetEquipment

`GetEquipment` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int[] GetEquipment(int mobileId) => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && item.Container == (uint)mobileId && item.Layer != Layer.Invalid)
            .Select(item => (int)item.Serial).ToArray());
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetEquipment`.

#### 7. GetContent

`GetContent` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int[] GetContent(int containerId) => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && (containerId == 0 ? item.OnGround : item.Container == (uint)containerId))
            .Select(item => (int)item.Serial).ToArray());
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetContent`.

외부 명령의 결과는 다음과 같습니다. Array<Integer> - 각 직계 하위 항목의 serial. ground/0의 경우 - 컨테이너 외부 품목; 일반적인 접지 표시 0 및 0xFFFFFFFF가 모두 고려됩니다. 항목이 없으면 빈 Array가 반환됩니다. 목록에는 type가 아닌 ID가 포함되어 있으며 레이어가 없습니다.


## 예제

### 목록 크기 가져오기

```vb
# 목록 크기 가져오기
#
# 컨테이너나 지상에 적재된 물품의 내용물을 직접 읽어냅니다.
#
# Array<Integer> - 각 직계 하위 항목의 serial입니다. ground/0의 경우 - 컨테이너 외부 품목; 일반적인 접지 표시 0 및 0xFFFFFFFF가
# 모두 고려됩니다. 항목이 없으면 빈 Array가 반환됩니다. 목록에는 type가 아닌 ID가 포함되어 있으며 레이어가 없습니다.

SUB Main()
    # ID="backpack" - 현재 캐릭터의 배낭, 직접 중첩된 아이템만 해당됩니다.
    # 길이 - 레코드 수/ID. 이는 스택에 있는 Amount의 합이 아닙니다. 빈 목록은 0를 제공합니다.

    # ID="backpack" - 현재 캐릭터의 배낭, 직접 중첩된 아이템만 해당됩니다.
    VAR items = UO.GetContent('backpack')
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**매개변수 및 실행 설명:**

- ID="backpack" - 현재 캐릭터의 배낭, 직접 중첩된 아이템만 해당됩니다.
- 길이 - 레코드 수/ID. 이는 스택에 있는 Amount의 합이 아닙니다. 빈 목록은 0를 제공합니다.

### 발견된 모든 ID 우회

```vb
# 발견된 모든 ID 우회
#
# 컨테이너나 지상에 적재된 물품의 내용물을 직접 읽어냅니다.
#
# Array<Integer> - 각 직계 하위 항목의 serial입니다. ground/0의 경우 - 컨테이너 외부 품목; 일반적인 접지 표시 0 및 0xFFFFFFFF가
# 모두 고려됩니다. 항목이 없으면 빈 Array가 반환됩니다. 목록에는 type가 아닌 ID가 포함되어 있으며 레이어가 없습니다.

SUB Main()
    # ID="backpack" - 현재 캐릭터의 배낭, 직접 중첩된 아이템만 해당됩니다.
    # items[i] - 숫자 serial. Hex는 출력에만 사용됩니다. 루프는 마지막 인덱스에 액세스하지 않습니다.

    # ID="backpack" - 현재 캐릭터의 배낭, 직접 중첩된 아이템만 해당됩니다.
    VAR items = UO.GetContent('backpack')
    VAR i = 0
    WHILE i < GetArrayLength(items)
        UO.Print('0x' + Hex(items[i]))
        i = i + 1
    WEND
END SUB
```

**매개변수 및 실행 설명:**

- ID="backpack" - 현재 캐릭터의 배낭, 직접 중첩된 아이템만 해당됩니다.
- items[i] - 숫자 serial. Hex는 출력에만 사용됩니다. 루프는 마지막 인덱스에 액세스하지 않습니다.

### 읽기 전에 첫 번째 항목을 확인하세요.

```vb
# 읽기 전에 첫 번째 항목을 확인하세요.
#
# 컨테이너나 지상에 적재된 물품의 내용물을 직접 읽어냅니다.
#
# Array<Integer> - 각 직계 하위 항목의 serial입니다. ground/0의 경우 - 컨테이너 외부 품목; 일반적인 접지 표시 0 및 0xFFFFFFFF가
# 모두 고려됩니다. 항목이 없으면 빈 Array가 반환됩니다. 목록에는 type가 아닌 ID가 포함되어 있으며 레이어가 없습니다.

SUB Main()
    # ID="backpack" - 현재 캐릭터의 배낭, 직접 중첩된 아이템만 해당됩니다.
    # 두 가지 다른 사항, 즉 스냅샷의 기록과 현재 개체의 존재 여부를 확인합니다. 명시적인 정렬이 없는 순서는 친밀함을 의미하지 않습니다.

    # ID="backpack" - 현재 캐릭터의 배낭, 직접 중첩된 아이템만 해당됩니다.
    VAR items = UO.GetContent('backpack')
    IF GetArrayLength(items) > 0 THEN
        VAR first = items[0]
        IF UO.Exists(first) THEN
            UO.Print(UO.GetName(first))
        END IF
    ELSE
        UO.Print('Empty list')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- ID="backpack" - 현재 캐릭터의 배낭, 직접 중첩된 아이템만 해당됩니다.
- 두 가지 다른 사항, 즉 스냅샷의 기록과 현재 개체의 존재 여부를 확인합니다. 명시적인 정렬이 없는 순서는 친밀함을 의미하지 않습니다.

### 다운로드한 토지 아이템 모두 가져오기

```vb
# 다운로드한 토지 아이템 모두 가져오기
#
# 컨테이너나 지상에 적재된 물품의 내용물을 직접 읽어냅니다.
#
# Array<Integer> - 각 직계 하위 항목의 serial입니다. ground/0의 경우 - 컨테이너 외부 품목; 일반적인 접지 표시 0 및 0xFFFFFFFF가
# 모두 고려됩니다. 항목이 없으면 빈 Array가 반환됩니다. 목록에는 type가 아닌 ID가 포함되어 있으며 레이어가 없습니다.

SUB Main()
    # ID="ground"는 토지를 명확하게 선택합니다. NPC/players는 이 목록에 포함되지 않습니다.
    # 여기서 검색 반경은 FindDistance로 제한되지 않습니다. 필터 type 및 거리에는 GetWorldItems(type,color,distance)가 있습니다.

    # ID="ground"는 토지를 명확하게 선택합니다. NPC/players는 이 목록에 포함되지 않습니다.
    VAR groundItems = UO.GetContent('ground')
    UO.Print(STR(GetArrayLength(groundItems)))
END SUB
```

**매개변수 및 실행 설명:**

- ID="ground"는 토지를 명확하게 선택합니다. NPC/players는 이 목록에 포함되지 않습니다.
- 여기서 검색 반경은 FindDistance로 제한되지 않습니다. 필터 type 및 거리에는 GetWorldItems(type,color,distance)가 있습니다.

---

[ru](API-UO-GetContent) · [en](API-UO-GetContent-en) · [uk](API-UO-GetContent-uk) · [de](API-UO-GetContent-de) · [fr](API-UO-GetContent-fr) · [it](API-UO-GetContent-it) · [es](API-UO-GetContent-es) · [zh-tw](API-UO-GetContent-zh-tw) · [ja](API-UO-GetContent-ja) · [ko](API-UO-GetContent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
