# UO.GetIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

Ignore를 통해 serial 필터에 추가된 특정 ID를 표시합니다. 이미 처리되어 재검색에서 제외된 항목을 확인하는데 도움이 됩니다. AddIgnoreList의 명명된 규칙 type/hue는 이 배열에 포함되지 않습니다.

## 정확한 구문

```text
UO.GetIgnoreList() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

Array<Integer> — Ignore 목록의 serial(숫자 오름차순 ID). 목록이 비어 있으면 Array를 비우세요. ID는 더 이상 세상에 존재하지 않을 수 있습니다. 이는 표시되는 항목 목록이 아닌 검색 규칙입니다.

## 동작

- 클라이언트가 이미 다운로드한 데이터를 읽습니다. 이 명령은 전체 서버에서 컨테이너를 열거나 항목을 이동하거나 개체를 다운로드하지 않습니다.
- Array는 0의 인덱스가 포함된 배열입니다. VAR에 저장하고, 접속 전 GetArrayLength를 확인하세요. 스냅샷을 찍은 후 요소가 세계에서 사라질 수 있습니다. 조치를 취하기 전에 Exists(serial)를 확인하세요.
- 클라이언트에서 세트는 프로필 스크립트의 일반 상태에 속합니다. 배열은 다음의 복사본입니다. IgnoreOff(serial)는 하나의 예외를 지우고, IgnoreReset는 모든 serial를 지웁니다. 선택한 type/hue 규칙은 비활성화되지 않습니다. SelectIgnoreList, DeleteIgnoreList 또는 ClearIgnoreList가 필요합니다. 인수가 없는 GetContent/GetEquipment 및 GetWorldItems는 이 필터 자체를 적용하지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

Ignore를 통해 serial 필터에 추가된 특정 ID를 표시합니다. 이미 처리되어 재검색에서 제외된 항목을 확인하는데 도움이 됩니다. AddIgnoreList의 명명된 규칙 type/hue는 이 배열에 포함되지 않습니다. 이 단계에서는 `GetIgnoreList`가 호출됩니다. 클라이언트가 이미 다운로드한 데이터를 읽습니다. 이 명령은 전체 서버에서 컨테이너를 열거나 항목을 이동하거나 개체를 다운로드하지 않습니다. Array는 ​​0의 인덱스가 포함된 배열입니다. VAR에 저장하고, 접속하기 전에 GetArrayLength를 확인하세요. 스냅샷을 찍은 후 세계에서 요소가 사라질 수 있습니다. 조치를 취하기 전에 Exists(serial)를 확인하세요. 클라이언트에서 세트는 프로필 스크립트의 일반 상태에 속합니다. 배열은 복사본입니다. IgnoreOff(serial)는 하나의 예외를 지우고, IgnoreReset는 모든 serial를 지웁니다. 선택한 type/hue 규칙은 비활성화되지 않습니다. SelectIgnoreList, DeleteIgnoreList 또는 ClearIgnoreList가 필요합니다. 인수가 없는 GetContent/GetEquipment 및 GetWorldItems는 이 필터 자체를 적용하지 않습니다.

```csharp
case "getignorelist":
                    return new InjectionValue(bridge.GetIgnoreList().Select(value => new InjectionValue(value)).ToArray());
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. GetIgnoreList

`GetIgnoreList` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. `IgnoredSerials`의 상태를 읽거나 변경합니다.

```csharp
public int[] GetIgnoreList() => State.IgnoredSerials.OrderBy(serial => serial).ToArray();
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetIgnoreList`.

외부 명령의 결과: Array<Integer> - Ignore 목록의 serial(숫자 오름차순 ID). 목록이 비어 있으면 Array를 비우세요. ID는 더 이상 세상에 존재하지 않을 수 있습니다. 이는 표시되는 항목 목록이 아닌 검색 규칙입니다.


## 예제

### 목록 크기 가져오기

```vb
# 목록 크기 가져오기
#
# Ignore를 통해 serial 필터에 추가된 특정 ID를 표시합니다. 이미 처리되어 재검색에서 제외된 항목을 확인하는데 도움이 됩니다. AddIgnoreList의
# 명명된 규칙 type/hue는 이 배열에 포함되지 않습니다.
#
# Array<Integer> — Ignore 목록의 serial(숫자 오름차순 ID). 목록이 비어 있으면 Array를 비우세요. ID는 더 이상 세상에 존재하지 않을 수
# 있습니다. 이는 표시되는 항목 목록이 아닌 검색 규칙입니다.

SUB Main()
    # 매개변수가 없습니다. 명백한 serial 예외의 스냅샷을 읽습니다. 빈 배열이 명명된 규칙 type/hue가 없다는 의미는 아닙니다.
    # 길이 - 레코드 수/ID. 이는 스택에 있는 Amount의 합이 아닙니다. 빈 목록은 0를 제공합니다.

    # 매개변수가 없습니다. 명백한 serial 예외의 스냅샷을 읽습니다. 빈 배열이 명명된 규칙 type/hue가 없다는 의미는 아닙니다.
    VAR items = UO.GetIgnoreList()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**매개변수 및 실행 설명:**

- 매개변수가 없습니다. 명백한 serial 예외의 스냅샷을 읽습니다. 빈 배열이 명명된 규칙 type/hue가 없다는 의미는 아닙니다.
- 길이 - 레코드 수/ID. 이는 스택에 있는 Amount의 합이 아닙니다. 빈 목록은 0를 제공합니다.

### 발견된 모든 ID 우회

```vb
# 발견된 모든 ID 우회
#
# Ignore를 통해 serial 필터에 추가된 특정 ID를 표시합니다. 이미 처리되어 재검색에서 제외된 항목을 확인하는데 도움이 됩니다. AddIgnoreList의
# 명명된 규칙 type/hue는 이 배열에 포함되지 않습니다.
#
# Array<Integer> — Ignore 목록의 serial(숫자 오름차순 ID). 목록이 비어 있으면 Array를 비우세요. ID는 더 이상 세상에 존재하지 않을 수
# 있습니다. 이는 표시되는 항목 목록이 아닌 검색 규칙입니다.

SUB Main()
    # 매개변수가 없습니다. 명백한 serial 예외의 스냅샷을 읽습니다. 빈 배열이 명명된 규칙 type/hue가 없다는 의미는 아닙니다.
    # items[i] - 숫자 serial. Hex는 출력에만 사용됩니다. 루프는 마지막 인덱스에 액세스하지 않습니다.

    # 매개변수가 없습니다. 명백한 serial 예외의 스냅샷을 읽습니다. 빈 배열이 명명된 규칙 type/hue가 없다는 의미는 아닙니다.
    VAR items = UO.GetIgnoreList()
    VAR i = 0
    WHILE i < GetArrayLength(items)
        UO.Print('0x' + Hex(items[i]))
        i = i + 1
    WEND
END SUB
```

**매개변수 및 실행 설명:**

- 매개변수가 없습니다. 명백한 serial 예외의 스냅샷을 읽습니다. 빈 배열이 명명된 규칙 type/hue가 없다는 의미는 아닙니다.
- items[i] - 숫자 serial. Hex는 출력에만 사용됩니다. 루프는 마지막 인덱스에 액세스하지 않습니다.

### 읽기 전에 첫 번째 항목을 확인하세요.

```vb
# 읽기 전에 첫 번째 항목을 확인하세요.
#
# Ignore를 통해 serial 필터에 추가된 특정 ID를 표시합니다. 이미 처리되어 재검색에서 제외된 항목을 확인하는데 도움이 됩니다. AddIgnoreList의
# 명명된 규칙 type/hue는 이 배열에 포함되지 않습니다.
#
# Array<Integer> — Ignore 목록의 serial(숫자 오름차순 ID). 목록이 비어 있으면 Array를 비우세요. ID는 더 이상 세상에 존재하지 않을 수
# 있습니다. 이는 표시되는 항목 목록이 아닌 검색 규칙입니다.

SUB Main()
    # 매개변수가 없습니다. 명백한 serial 예외의 스냅샷을 읽습니다. 빈 배열이 명명된 규칙 type/hue가 없다는 의미는 아닙니다.
    # 두 가지 다른 사항, 즉 스냅샷의 기록과 현재 개체의 존재 여부를 확인합니다. 명시적인 정렬이 없는 순서는 친밀함을 의미하지 않습니다.

    # 매개변수가 없습니다. 명백한 serial 예외의 스냅샷을 읽습니다. 빈 배열이 명명된 규칙 type/hue가 없다는 의미는 아닙니다.
    VAR items = UO.GetIgnoreList()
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

- 매개변수가 없습니다. 명백한 serial 예외의 스냅샷을 읽습니다. 빈 배열이 명명된 규칙 type/hue가 없다는 의미는 아닙니다.
- 두 가지 다른 사항, 즉 스냅샷의 기록과 현재 개체의 존재 여부를 확인합니다. 명시적인 정렬이 없는 순서는 친밀함을 의미하지 않습니다.

---

[ru](API-UO-GetIgnoreList) · [en](API-UO-GetIgnoreList-en) · [uk](API-UO-GetIgnoreList-uk) · [de](API-UO-GetIgnoreList-de) · [fr](API-UO-GetIgnoreList-fr) · [it](API-UO-GetIgnoreList-it) · [es](API-UO-GetIgnoreList-es) · [zh-tw](API-UO-GetIgnoreList-zh-tw) · [ja](API-UO-GetIgnoreList-ja) · [ko](API-UO-GetIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
