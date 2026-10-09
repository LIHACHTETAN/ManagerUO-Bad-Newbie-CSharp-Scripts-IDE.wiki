# UO.GetMultis

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

클라이언트가 homes/multi로 인식하는 로드된 개체 목록입니다.

## 정확한 구문

```text
UO.GetMultis() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

Array<Integer> - IsHouse가 1를 반환하는 serial 월드 아이템입니다. 그러한 객체가 없으면 Array를 비우세요. 이것은 그래픽 구성 요소 목록도 아니고 좌표 목록도 아니고 서버의 모든 주택 목록도 아닌 ID 주택입니다.

## 동작

- 클라이언트가 이미 다운로드한 데이터를 읽습니다. 이 명령은 전체 서버에서 컨테이너를 열거나 항목을 이동하거나 개체를 다운로드하지 않습니다.
- Array는 0의 인덱스가 포함된 배열입니다. VAR에 저장하고, 접속 전 GetArrayLength를 확인하세요. 스냅샷을 찍은 후 요소가 세계에서 사라질 수 있습니다. 조치를 취하기 전에 Exists(serial)를 확인하세요.
- 로드된 월드 아이템에서 데이터를 읽습니다. 한 집의 구성 요소에는 GetMultiAllParts(serial)를 사용합니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

클라이언트가 home/multi로 인식하는 로드된 개체 목록입니다. 이 단계에서는 `GetWorldItems`, `IsHouse`가 호출됩니다. 클라이언트가 이미 다운로드한 데이터를 읽습니다. 이 명령은 전체 서버에서 컨테이너를 열거나 항목을 이동하거나 개체를 다운로드하지 않습니다. Array는 0의 인덱스가 포함된 배열입니다. VAR에 저장하고, 접속 전 GetArrayLength를 확인하세요. 스냅샷을 찍은 후 요소가 세계에서 사라질 수 있습니다. 조치를 취하기 전에 Exists(serial)를 확인하세요. 로드된 월드 아이템에서 데이터를 읽습니다. 한 집의 구성 요소에는 GetMultiAllParts(serial)를 사용하십시오.

```csharp
case "getmultis":
                    return new InjectionValue(bridge.GetWorldItems().Where(id => bridge.IsHouse(id) != 0).Select(id => new InjectionValue(id)).ToArray());
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. GetWorldItems

`GetWorldItems` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int[] GetWorldItems() => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && item.OnGround)
            .Select(item => (int)item.Serial).ToArray());
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetWorldItems`.

#### 3. IsHouse

`IsHouse` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `Get`가 호출됩니다.

```csharp
public int IsHouse(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.IsMulti == true ? 1 : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `IsHouse`.

외부 명령의 결과: Array<Integer> - IsHouse가 1를 반환하는 serial 월드 개체입니다. 그러한 객체가 없으면 Array를 비우세요. 이것은 그래픽 구성 요소 목록도 아니고 좌표 목록도 아니고 서버의 모든 주택 목록도 아닌 ID 주택입니다.


## 예제

### 목록 크기 가져오기

```vb
# 목록 크기 가져오기
#
# 클라이언트가 homes/multi로 인식하는 로드된 개체 목록입니다.
#
# Array<Integer> - IsHouse가 1를 반환하는 serial 월드 아이템입니다. 그러한 객체가 없으면 Array를 비우세요. 이것은 그래픽 구성 요소 목록도
# 아니고 좌표 목록도 아니고 서버의 모든 주택 목록도 아닌 ID 주택입니다.

SUB Main()
    # 매개변수가 없습니다. 주택/multi의 로드된 항목이 선택됩니다.
    # 길이 - 레코드 수/ID. 이는 스택에 있는 Amount의 합이 아닙니다. 빈 목록은 0를 제공합니다.

    # 매개변수가 없습니다. 주택/multi의 로드된 항목이 선택됩니다.
    VAR items = UO.GetMultis()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**매개변수 및 실행 설명:**

- 매개변수가 없습니다. 주택/multi의 로드된 항목이 선택됩니다.
- 길이 - 레코드 수/ID. 이는 스택에 있는 Amount의 합이 아닙니다. 빈 목록은 0를 제공합니다.

### 발견된 모든 ID 우회

```vb
# 발견된 모든 ID 우회
#
# 클라이언트가 homes/multi로 인식하는 로드된 개체 목록입니다.
#
# Array<Integer> - IsHouse가 1를 반환하는 serial 월드 아이템입니다. 그러한 객체가 없으면 Array를 비우세요. 이것은 그래픽 구성 요소 목록도
# 아니고 좌표 목록도 아니고 서버의 모든 주택 목록도 아닌 ID 주택입니다.

SUB Main()
    # 매개변수가 없습니다. 주택/multi의 로드된 항목이 선택됩니다.
    # items[i] - 숫자 serial. Hex는 출력에만 사용됩니다. 루프는 마지막 인덱스에 액세스하지 않습니다.

    # 매개변수가 없습니다. 주택/multi의 로드된 항목이 선택됩니다.
    VAR items = UO.GetMultis()
    VAR i = 0
    WHILE i < GetArrayLength(items)
        UO.Print('0x' + Hex(items[i]))
        i = i + 1
    WEND
END SUB
```

**매개변수 및 실행 설명:**

- 매개변수가 없습니다. 주택/multi의 로드된 항목이 선택됩니다.
- items[i] - 숫자 serial. Hex는 출력에만 사용됩니다. 루프는 마지막 인덱스에 액세스하지 않습니다.

### 읽기 전에 첫 번째 항목을 확인하세요.

```vb
# 읽기 전에 첫 번째 항목을 확인하세요.
#
# 클라이언트가 homes/multi로 인식하는 로드된 개체 목록입니다.
#
# Array<Integer> - IsHouse가 1를 반환하는 serial 월드 아이템입니다. 그러한 객체가 없으면 Array를 비우세요. 이것은 그래픽 구성 요소 목록도
# 아니고 좌표 목록도 아니고 서버의 모든 주택 목록도 아닌 ID 주택입니다.

SUB Main()
    # 매개변수가 없습니다. 주택/multi의 로드된 항목이 선택됩니다.
    # 두 가지 다른 사항, 즉 스냅샷의 기록과 현재 개체의 존재 여부를 확인합니다. 명시적인 정렬이 없는 순서는 친밀함을 의미하지 않습니다.

    # 매개변수가 없습니다. 주택/multi의 로드된 항목이 선택됩니다.
    VAR items = UO.GetMultis()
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

- 매개변수가 없습니다. 주택/multi의 로드된 항목이 선택됩니다.
- 두 가지 다른 사항, 즉 스냅샷의 기록과 현재 개체의 존재 여부를 확인합니다. 명시적인 정렬이 없는 순서는 친밀함을 의미하지 않습니다.

---

[ru](API-UO-GetMultis) · [en](API-UO-GetMultis-en) · [uk](API-UO-GetMultis-uk) · [de](API-UO-GetMultis-de) · [fr](API-UO-GetMultis-fr) · [it](API-UO-GetMultis-it) · [es](API-UO-GetMultis-es) · [zh-tw](API-UO-GetMultis-zh-tw) · [ja](API-UO-GetMultis-ja) · [ko](API-UO-GetMultis-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
