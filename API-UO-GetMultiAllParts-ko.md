# UO.GetMultiAllParts

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

한 집의 구성 요소에 대한 기록을 읽습니다.

## 정확한 구문

```text
UO.GetMultiAllParts(MultiID:Any) -> Any
```

## 매개변수

- `MultiID` — 특정 개체의 Serial/ID: Integer, 십진수/hex 문자열 또는 설정된 별칭 self, backpack, lasttarget, lastobject 또는 이름 AddObject. 이것은 graphic/type가 아닙니다. HouseManager에는 집에 ID가 로드되어 있어야 합니다.

## 반환값

Array<Array<Integer>>. 각 줄에는 9 필드가 포함됩니다. [0] graphic/type 구성 요소, [1] hue, [2] 세계 X, [3] 세계 Y, [4] 세계 Z, [5] multiOffsetX - multi에서 X의 오프셋, [6] multiOffsetY - Y의 오프셋, [7] multiOffsetZ - Z의 오프셋, [8] multiSerial - 집에서 serial. 구성 요소 없음 - 비어 있는 Array. Graphic는 ID가 아닙니다. 개별 정적 구성 요소에는 여기에 자체 serial가 없습니다.

## 동작

- 클라이언트가 이미 다운로드한 데이터를 읽습니다. 이 명령은 전체 서버에서 컨테이너를 열거나 항목을 이동하거나 개체를 다운로드하지 않습니다.
- Array는 0의 인덱스가 포함된 배열입니다. VAR에 저장하고, 접속 전 GetArrayLength를 확인하세요. 스냅샷을 찍은 후 요소가 세계에서 사라질 수 있습니다. 조치를 취하기 전에 Exists(serial)를 확인하세요.
- 알려진 삭제되지 않은 구성 요소 HouseManager가 반환됩니다. 별도의 고정 카드와 land는 이 목록에 포함되지 않습니다. 행은 스냅샷입니다. Z에 의한 고정 순서 또는 정렬은 약속되지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

한 집의 구성 요소에 대한 기록을 읽습니다. 이 단계에서는 `GetMultiAllParts`가 호출됩니다. 클라이언트가 이미 다운로드한 데이터를 읽습니다. 이 명령은 전체 서버에서 컨테이너를 열거나 항목을 이동하거나 개체를 다운로드하지 않습니다. Array는 0의 인덱스가 포함된 배열입니다. VAR에 저장하고, 접속하기 전에 GetArrayLength를 확인하세요. 스냅샷을 찍은 후 세계에서 요소가 사라질 수 있습니다. 조치를 취하기 전에 Exists(serial)를 확인하세요. 알려진 삭제되지 않은 HouseManager 구성 요소가 반환됩니다. 별도의 고정 카드와 land는 ​​이 목록에 포함되지 않습니다. 행은 스냅샷입니다. Z에 의한 고정 순서 또는 정렬은 약속되지 않습니다.

```csharp
case "getmultiallparts":
                    return new InjectionValue((bridge.GetMultiAllParts(Arg(0)) ?? Array.Empty<int[]>())
                        .Select(part => new InjectionValue((part ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray())).ToArray());
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. GetMultiAllParts

`GetMultiAllParts` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int[][] GetMultiAllParts(int multiId) => Invoke(() =>
        {
            if (!_world.HouseManager.TryGetHouse(unchecked((uint)multiId), out House house))
                return Array.Empty<int[]>();

            return house.Components
                .Where(component => component != null && !component.IsDestroyed)
                .Select(component => new[]
                {
                    (int)component.Graphic,
                    (int)component.Hue,
                    (int)component.X,
                    (int)component.Y,
                    (int)component.Z,
                    component.MultiOffsetX,
                    component.MultiOffsetY,
                    component.MultiOffsetZ,
                    multiId
                })
                .ToArray();
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetMultiAllParts`.

외부 명령의 결과: Array<Array<Integer>>. 각 줄에는 9 필드가 포함됩니다. [0] graphic/type 구성 요소, [1] hue, [2] 세계 X, [3] 세계 Y, [4] 세계 Z, [5] multiOffsetX - multi에서 X의 오프셋, [6] multiOffsetY - Y의 오프셋, [7] multiOffsetZ - Z의 오프셋, [8] multiSerial - 집에서 serial. 구성 요소 없음 - 비어 있는 Array. Graphic는 ID가 아닙니다. 개별 정적 구성 요소에는 여기에 자체 serial가 없습니다.


## 예제

### 구성요소 계산

```vb
# 구성요소 계산
#
# 한 집의 구성 요소에 대한 기록을 읽습니다.
#
# Array<Array<Integer>>. 각 줄에는 9 필드가 포함됩니다. [0] graphic/type 구성 요소, [1] hue, [2] 세계 X, [3] 세계 Y,
# [4] 세계 Z, [5] multiOffsetX - multi에서 X의 오프셋, [6] multiOffsetY - Y의 오프셋, [7] multiOffsetZ - Z의
# 오프셋, [8] multiSerial - 집에서 serial. 구성 요소 없음 - 비어 있는 Array. Graphic는 ID가 아닙니다. 개별 정적 구성 요소에는
# 여기에 자체 serial가 없습니다.

SUB Main()
    # 먼저, 로드된 주택을 선택합니다.
    # 길이는 높이나 주택 수가 아닌 구성요소의 수입니다.

    # 먼저, 로드된 주택을 선택합니다.
    VAR houses = UO.GetMultis()
    IF GetArrayLength(houses) = 0 THEN
        RETURN
    END IF
    VAR parts = UO.GetMultiAllParts(houses[0])
    UO.Print(STR(GetArrayLength(parts)))
END SUB
```

**매개변수 및 실행 설명:**

- 먼저, 로드된 주택을 선택합니다.
- 길이는 높이나 주택 수가 아닌 구성요소의 수입니다.

### graphic와 첫 번째 구성요소의 위치를 읽습니다.

```vb
# graphic와 첫 번째 구성요소의 위치를 읽습니다.
#
# 한 집의 구성 요소에 대한 기록을 읽습니다.
#
# Array<Array<Integer>>. 각 줄에는 9 필드가 포함됩니다. [0] graphic/type 구성 요소, [1] hue, [2] 세계 X, [3] 세계 Y,
# [4] 세계 Z, [5] multiOffsetX - multi에서 X의 오프셋, [6] multiOffsetY - Y의 오프셋, [7] multiOffsetZ - Z의
# 오프셋, [8] multiSerial - 집에서 serial. 구성 요소 없음 - 비어 있는 Array. Graphic는 ID가 아닙니다. 개별 정적 구성 요소에는
# 여기에 자체 serial가 없습니다.

SUB Main()
    # parts[0]는 배열의 첫 번째 행입니다. 그녀의 [0] - type, [2]/[3]/[4] - 세계 X/Y/Z.
    # 대신 인덱스 [5]/[6]/[7]에는 상대 오프셋이 포함됩니다.

    # parts[0]는 배열의 첫 번째 행입니다. 그녀의 [0] - type, [2]/[3]/[4] - 세계 X/Y/Z.
    VAR houses = UO.GetMultis()
    IF GetArrayLength(houses) = 0 THEN
        RETURN
    END IF
    VAR parts = UO.GetMultiAllParts(houses[0])
    IF GetArrayLength(parts) > 0 THEN
        VAR part = parts[0]
        UO.Print('Type: 0x' + Hex(part[0]))
        UO.Print(STR(part[2]) + ',' + STR(part[3]) + ',' + STR(part[4]))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- parts[0]는 배열의 첫 번째 행입니다. 그녀의 [0] - type, [2]/[3]/[4] - 세계 X/Y/Z.
- 대신 인덱스 [5]/[6]/[7]에는 상대 오프셋이 포함됩니다.

### 구성요소 우회 및 소유자 추론

```vb
# 구성요소 우회 및 소유자 추론
#
# 한 집의 구성 요소에 대한 기록을 읽습니다.
#
# Array<Array<Integer>>. 각 줄에는 9 필드가 포함됩니다. [0] graphic/type 구성 요소, [1] hue, [2] 세계 X, [3] 세계 Y,
# [4] 세계 Z, [5] multiOffsetX - multi에서 X의 오프셋, [6] multiOffsetY - Y의 오프셋, [7] multiOffsetZ - Z의
# 오프셋, [8] multiSerial - 집에서 serial. 구성 요소 없음 - 비어 있는 Array. Graphic는 ID가 아닙니다. 개별 정적 구성 요소에는
# 여기에 자체 serial가 없습니다.

SUB Main()
    # [8] - 집에서는 serial, [7] - Z 구성 요소를 오프셋합니다.
    # 집에서 serial를 예상하는 명령에 part[0]를 전달하지 마십시오. 이는 별도 구성 요소의 graphic입니다.

    # [8] - 집에서는 serial, [7] - Z 구성 요소를 오프셋합니다.
    VAR houses = UO.GetMultis()
    IF GetArrayLength(houses) = 0 THEN
        RETURN
    END IF
    VAR parts = UO.GetMultiAllParts(houses[0])
    VAR i = 0
    WHILE i < GetArrayLength(parts)
        VAR part = parts[i]
        UO.Print('Multi: 0x' + Hex(part[8]) + ', offset Z: ' + STR(part[7]))
        i = i + 1
    WEND
END SUB
```

**매개변수 및 실행 설명:**

- [8] - 집에서는 serial, [7] - Z 구성 요소를 오프셋합니다.
- 집에서 serial를 예상하는 명령에 part[0]를 전달하지 마십시오. 이는 별도 구성 요소의 graphic입니다.

---

[ru](API-UO-GetMultiAllParts) · [en](API-UO-GetMultiAllParts-en) · [uk](API-UO-GetMultiAllParts-uk) · [de](API-UO-GetMultiAllParts-de) · [fr](API-UO-GetMultiAllParts-fr) · [it](API-UO-GetMultiAllParts-it) · [es](API-UO-GetMultiAllParts-es) · [zh-tw](API-UO-GetMultiAllParts-zh-tw) · [ja](API-UO-GetMultiAllParts-ja) · [ko](API-UO-GetMultiAllParts-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
