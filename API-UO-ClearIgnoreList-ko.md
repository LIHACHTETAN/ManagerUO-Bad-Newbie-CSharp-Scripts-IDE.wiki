# UO.ClearIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

검색 예외를 재설정합니다. 이름으로 - 단 하나의 세트 type/hue. 인수 없음 - 모든 명명된 집합과 모든 serial가 Ignore를 통해 추가되었습니다. 깨끗한 규칙으로 새로운 정렬을 시작하는 것이 유용합니다.

## 정확한 구문

```text
UO.ClearIgnoreList() -> Unit
UO.ClearIgnoreList(list:Any) -> Unit
```

## 매개변수

- `list` — 비어 있지 않은 임의의 이름(예: "loot_skip"). 이름은 대소문자를 구분하지 않습니다. 이는 아이템의 이름도 아니고, 컨테이너의 serial도 아니고, FindList의 이름도 아닙니다. 선택 과목. 이 항목이 없다는 것은 활성 목록뿐만 아니라 일반적인 재설정을 의미합니다.

## 반환값

Unit - 값이 없습니다. VAR result = 및 =True를 확인하지 않고 별도의 줄로 사용합니다. 이 명령은 로컬 필터를 변경합니다. 항목 수를 반환하지 않으며 서버에 아무 것도 보내지 않습니다.

## 동작

- ClearIgnoreList("name")는 결과적으로 DeleteIgnoreList("name")와 동일합니다. 여기서는 빈 문자열이 허용되지 않습니다. 삭제하지 않고 비활성화하려면 SelectIgnoreList("")를 사용하세요.
- 명명된 목록에는 graphic/type + hue 규칙이 포함되어 있고 일반 목록 Ignore에는 특정 serial가 포함되어 있습니다. 이들은 서로 다른 필터입니다. 검색이 지원되면 결합됩니다. 객체는 UseObject/MoveItem에 직접 표시되고 액세스 가능한 상태로 유지됩니다. 이것은 Hide가 아니며 행동 금지도 아닙니다.
- 목록 이름은 대소문자를 구분하지 않습니다. 가장자리 공간이 제거됩니다. 처음에는 default라는 하나의 명명된 목록이 활성화됩니다. AddIgnoreList는 자동으로 선택하지 않습니다. SelectIgnoreList("")는 명명된 필터만 비활성화합니다.
- 규칙은 추가된 후에 업로드된 항목을 포함하여 새로운 검색에 적용됩니다. 이미 수신된 배열과 이전 결과 FindCount는 새로운 검색이 이루어질 때까지 다시 계산되지 않습니다. 모든 것을 제외하려는 경우가 아니면 -1,-1 규칙이 있는 목록을 선택하지 마십시오.
- 필터는 FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx 및 확장 선택 GetMobiles, GetWorldItems, UseType, WaitTarget를 고려합니다. Attack/AttackNearest/FindMan. includeIgnored=True가 제공되는 경우 serial 및 type/hue를 모두 우회합니다. 인수가 없는 전체 열거형 GetContent/GetEquipment, GetWorldItems() 및 구두 FindMobile(human,near,...)는 이러한 규칙을 사용하지 않습니다.
- GetIgnoreList는 명시적으로 추가된 serial만 반환합니다. 명명된 목록의 행은 이 배열에 포함되지 않습니다. IgnoreReset는 전체 serial 필터를 지우고, IgnoreOff(serial)는 하나의 serial 예외를 지웁니다. 명명된 규칙은 유지됩니다. 인수가 없는 ClearIgnoreList()는 두 보기를 모두 지웁니다.
- 상태는 클라이언트 프로필 스크립트의 일반 상태에 속합니다. 변경 사항은 이 상태의 다른 스크립트에 영향을 미칩니다. 설정은 저장된 스냅샷에 포함됩니다. 규칙을 변경한 후 다른 스크립트는 이미 이전에 찍은 스냅샷으로 검색을 수행할 수 있습니다. 다음 검색에서는 업데이트가 표시됩니다.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. ExecuteLegacyManualAlias

목록 이름과 숫자 인수를 구문 분석합니다. Add/Remove/Clear를 호출하거나 SelectedIgnoreList를 변경합니다.

Unit: 값이 없습니다. 서버에 쿼리하지 않으며 항목을 이동하지 않습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. FilterFor

검색은 선택한 목록의 변경 불가능한 스냅샷을 한 번 가져옵니다.

새 항목을 로드할 때 serial 세트가 늘어나지 않습니다. 이름이 비어 있으면 명명된 필터가 비활성화됩니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs`; функция `FilterFor`.

#### 3. Matches

정확한 type/hue 및 type/hue의 마스크를 확인합니다.

각 개체의 문자열을 구문 분석하지 않고 숫자 쌍을 확인합니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs`; функция `Matches`.

#### 4. FindType

선택한 목록의 규칙을 serial 필터 및 기타 검색 조건과 결합합니다.

제외된 개체는 새 결과/카운터에 포함되지 않습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindType`.

#### 5. FindList

선택한 FindList의 행에 동일한 명명된 필터의 스냅샷을 적용합니다.

includeIgnored 모드는 명명된 규칙과 serial 예외를 모두 우회합니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindList`.

예제에서는 목록 구성과 목록 포함 및 검색을 구분합니다. 목록의 이름은 임의적입니다. 0x0EED는 별도의 스택의 ID가 아닌 금의 graphic입니다.


## 예제

### 임시 세트를 지우고 나머지는 유지합니다.

```vb
SUB Main()
    # temporary가 제거되고, keep는 계속해서 로브를 제외합니다. 일반 목록 serial는 지워지지 않습니다.
    UO.AddIgnoreList("temporary", 0x0EED)
    UO.AddIgnoreList("keep", 0x1F03)
    UO.ClearIgnoreList("temporary")
    UO.SelectIgnoreList("keep")
END SUB
```

**매개변수 및 실행 설명:**

- temporary가 제거되고, keep는 계속해서 로브를 제외합니다. 일반 목록 serial는 지워지지 않습니다.

### 이전 예외 없이 검색 시작

```vb
SUB Main()
    # 인수가 없으면 두 가지 유형의 예외가 모두 발생합니다. 이전 변수/배열은 지워지지 않습니다. 새로운 FindType는 결과를 재생성합니다.
    UO.ClearIgnoreList()
    VAR item = UO.FindType(0x0EED, -1, "ground")
    IF item <> "" THEN
        UO.AddObject("fresh_gold", item)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 인수가 없으면 두 가지 유형의 예외가 모두 발생합니다. 이전 변수/배열은 지워지지 않습니다. 새로운 FindType는 결과를 재생성합니다.

### 세트의 내용 바꾸기

```vb
SUB Main()
    # 이전 sorting 규칙은 새 규칙이 추가되기 전에 제거되었습니다. 모든 금색과 로브의 0x0044 색상만 추가되었습니다. 별도의 명령 사이에서 다른 스크립트가 중간 상태를 볼 수 있습니다.
    UO.ClearIgnoreList("sorting")
    UO.AddIgnoreList("sorting", 0x0EED)
    UO.AddIgnoreList("sorting", 0x1F03, 0x0044)
    UO.SelectIgnoreList("sorting")
END SUB
```

**매개변수 및 실행 설명:**

- 이전 sorting 규칙은 새 규칙이 추가되기 전에 제거되었습니다. 모든 금색과 로브의 0x0044 색상만 추가되었습니다. 별도의 명령 사이에서 다른 스크립트가 중간 상태를 볼 수 있습니다.

---

[ru](API-UO-ClearIgnoreList) · [en](API-UO-ClearIgnoreList-en) · [uk](API-UO-ClearIgnoreList-uk) · [de](API-UO-ClearIgnoreList-de) · [fr](API-UO-ClearIgnoreList-fr) · [it](API-UO-ClearIgnoreList-it) · [es](API-UO-ClearIgnoreList-es) · [zh-tw](API-UO-ClearIgnoreList-zh-tw) · [ja](API-UO-ClearIgnoreList-ja) · [ko](API-UO-ClearIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
