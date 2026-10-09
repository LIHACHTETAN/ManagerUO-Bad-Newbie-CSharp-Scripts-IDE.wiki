# UO.GetFindedList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

마지막 일반 검색의 목록 ID의 복사본을 만듭니다.

## 정확한 구문

```text
UO.GetFindedList(UserList:Any) -> Any
```

## 매개변수

- `UserList` — 필수 호환성 인수입니다. 현재 구현에서는 채워지거나 수정되지 않습니다. 목록은 명령의 결과로 반환됩니다. 0를 전송할 수 있습니다. 인수가 없는 형식의 경우 GetFoundItems를 사용하세요.

## 반환값

Array<Integer>는 마지막 검색 순서대로 별도의 배열 serial/ID입니다. 일치하는 항목이 없으면 Array를 비우세요. graphic, hue 또는 Amount를 포함하지 않습니다. 반환된 배열을 변경해도 저장된 검색 목록은 편집되지 않습니다.

## 동작

- 클라이언트가 이미 다운로드한 데이터를 읽습니다. 이 명령은 전체 서버에서 컨테이너를 열거나 항목을 이동하거나 개체를 다운로드하지 않습니다.
- Array는 0의 인덱스가 포함된 배열입니다. VAR에 저장하고, 접속 전 GetArrayLength를 확인하세요. 스냅샷을 찍은 후 요소가 세계에서 사라질 수 있습니다. 조치를 취하기 전에 Exists(serial)를 확인하세요.
- 데이터는 이 스크립트의 마지막 일반 검색에 속합니다. 1–5 인수를 사용하는 FindType, FindTypeEx, Count/CountEx/CountGround는 결과를 바꿉니다. 이 스냅샷을 변경하는 데는 고급 필터링된 문자 명령이 필요하지 않습니다.
- 일치하는 항목이 없는 새 검색은 FindItem, FindCount 및 FindFullQuantity를 재설정하고 GetFoundItems를 지웁니다. 결과를 읽는 것만으로는 새로운 검색이 실행되지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

마지막 일반 검색의 목록 ID의 복사본을 만듭니다. 이 단계에서는 `GetFoundItems`가 호출됩니다. 클라이언트가 이미 다운로드한 데이터를 읽습니다. 이 명령은 전체 서버에서 컨테이너를 열거나 항목을 이동하거나 개체를 다운로드하지 않습니다. Array는 0의 인덱스가 포함된 배열입니다. VAR에 저장하고, 접속하기 전에 GetArrayLength를 확인하세요. 스냅샷을 찍은 후 요소가 세계에서 사라질 수 있습니다. 조치를 취하기 전에 Exists(serial)를 확인하세요. 데이터는 이 스크립트의 마지막 일반 검색에 속합니다. 1–5 인수를 사용하는 FindType, FindTypeEx, Count/CountEx/CountGround는 결과를 바꿉니다. 이 스냅샷을 변경하는 데는 고급 필터링된 문자 명령이 필요하지 않습니다. 일치하는 항목이 없는 새 검색은 FindItem, FindCount 및 FindFullQuantity를 재설정하고 GetFoundItems를 지웁니다. 결과를 읽는 것만으로는 새로운 검색이 실행되지 않습니다.

```csharp
case "getfindedlist":
                    return new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray());
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. GetFoundItems

`GetFoundItems` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int[] GetFoundItems() => _foundItems.ToArray();
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetFoundItems`.

외부 명령의 결과: Array<Integer> - 마지막 검색 순서대로 별도의 배열 serial/ID. 일치하는 항목이 없으면 Array를 비우세요. graphic, hue 또는 Amount를 포함하지 않습니다. 반환된 배열을 변경해도 저장된 검색 목록은 편집되지 않습니다.


## 예제

### 목록 크기 가져오기

```vb
# 목록 크기 가져오기
#
# 마지막 일반 검색의 목록 ID의 복사본을 만듭니다.
#
# Array<Integer>는 마지막 검색 순서대로 별도의 배열 serial/ID입니다. 일치하는 항목이 없으면 Array를 비우세요. graphic, hue 또는
# Amount를 포함하지 않습니다. 반환된 배열을 변경해도 저장된 검색 목록은 편집되지 않습니다.

SUB Main()
    # 배낭에 들어가는 금색의 일반적인 FindType는 미리 제작되어 있습니다. UserList=0는 출력 매개변수가 아닙니다.
    # 길이 - 레코드 수/ID. 이는 스택에 있는 Amount의 합이 아닙니다. 빈 목록은 0를 제공합니다.

    # 배낭에 들어가는 금색의 일반적인 FindType는 미리 제작되어 있습니다. UserList=0는 출력 매개변수가 아닙니다.
    VAR found = UO.FindType(0x0EED, -1, 'backpack')
    VAR items = UO.GetFindedList(0)
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**매개변수 및 실행 설명:**

- 배낭에 들어가는 금색의 일반적인 FindType는 미리 제작되어 있습니다. UserList=0는 출력 매개변수가 아닙니다.
- 길이 - 레코드 수/ID. 이는 스택에 있는 Amount의 합이 아닙니다. 빈 목록은 0를 제공합니다.

### 발견된 모든 ID 우회

```vb
# 발견된 모든 ID 우회
#
# 마지막 일반 검색의 목록 ID의 복사본을 만듭니다.
#
# Array<Integer>는 마지막 검색 순서대로 별도의 배열 serial/ID입니다. 일치하는 항목이 없으면 Array를 비우세요. graphic, hue 또는
# Amount를 포함하지 않습니다. 반환된 배열을 변경해도 저장된 검색 목록은 편집되지 않습니다.

SUB Main()
    # 배낭에 들어가는 금색의 일반적인 FindType는 미리 제작되어 있습니다. UserList=0는 출력 매개변수가 아닙니다.
    # items[i] - 숫자 serial. Hex는 출력에만 사용됩니다. 루프는 마지막 인덱스에 액세스하지 않습니다.

    # 배낭에 들어가는 금색의 일반적인 FindType는 미리 제작되어 있습니다. UserList=0는 출력 매개변수가 아닙니다.
    VAR found = UO.FindType(0x0EED, -1, 'backpack')
    VAR items = UO.GetFindedList(0)
    VAR i = 0
    WHILE i < GetArrayLength(items)
        UO.Print('0x' + Hex(items[i]))
        i = i + 1
    WEND
END SUB
```

**매개변수 및 실행 설명:**

- 배낭에 들어가는 금색의 일반적인 FindType는 미리 제작되어 있습니다. UserList=0는 출력 매개변수가 아닙니다.
- items[i] - 숫자 serial. Hex는 출력에만 사용됩니다. 루프는 마지막 인덱스에 액세스하지 않습니다.

### 읽기 전에 첫 번째 항목을 확인하세요.

```vb
# 읽기 전에 첫 번째 항목을 확인하세요.
#
# 마지막 일반 검색의 목록 ID의 복사본을 만듭니다.
#
# Array<Integer>는 마지막 검색 순서대로 별도의 배열 serial/ID입니다. 일치하는 항목이 없으면 Array를 비우세요. graphic, hue 또는
# Amount를 포함하지 않습니다. 반환된 배열을 변경해도 저장된 검색 목록은 편집되지 않습니다.

SUB Main()
    # 배낭에 들어가는 금색의 일반적인 FindType는 미리 제작되어 있습니다. UserList=0는 출력 매개변수가 아닙니다.
    # 두 가지 다른 사항, 즉 스냅샷의 기록과 현재 개체의 존재 여부를 확인합니다. 명시적인 정렬이 없는 순서는 친밀함을 의미하지 않습니다.

    # 배낭에 들어가는 금색의 일반적인 FindType는 미리 제작되어 있습니다. UserList=0는 출력 매개변수가 아닙니다.
    VAR found = UO.FindType(0x0EED, -1, 'backpack')
    VAR items = UO.GetFindedList(0)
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

- 배낭에 들어가는 금색의 일반적인 FindType는 미리 제작되어 있습니다. UserList=0는 출력 매개변수가 아닙니다.
- 두 가지 다른 사항, 즉 스냅샷의 기록과 현재 개체의 존재 여부를 확인합니다. 명시적인 정렬이 없는 순서는 친밀함을 의미하지 않습니다.

---

[ru](API-UO-GetFindedList) · [en](API-UO-GetFindedList-en) · [uk](API-UO-GetFindedList-uk) · [de](API-UO-GetFindedList-de) · [fr](API-UO-GetFindedList-fr) · [it](API-UO-GetFindedList-it) · [es](API-UO-GetFindedList-es) · [zh-tw](API-UO-GetFindedList-zh-tw) · [ja](API-UO-GetFindedList-ja) · [ko](API-UO-GetFindedList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
