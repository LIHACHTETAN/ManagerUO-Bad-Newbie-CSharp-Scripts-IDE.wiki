# UO.DeleteIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

전체 명명된 필터 또는 그 안에 있는 선택된 규칙을 제거합니다. 다른 제외 항목을 유지하면서 특정 type 또는 hue를 검색에 다시 허용해야 하는 경우에 사용합니다.

## 정확한 구문

```text
UO.DeleteIgnoreList(list:Any) -> Unit
UO.DeleteIgnoreList(list:Any, type:Any) -> Unit
UO.DeleteIgnoreList(list:Any, type:Any, color:Any) -> Unit
```

## 매개변수

- `list` — 비어 있지 않은 임의의 이름(예: "loot_skip"). 이름은 대소문자를 구분하지 않습니다. 이는 아이템의 이름도 아니고, 컨테이너의 serial도 아니고, FindList의 이름도 아닙니다.
- `type` — Graphic/type 아이템 또는 body mobile. 예를 들어 0x0EED는 금, 0x0191는 여성 인체입니다. 숫자 또는 숫자 문자열("0x0EED", "3821"); -1/기타 네거티브/0xFFFF - 모든 type. 65535보다 큰 값은 허용되지 않습니다. type가 여러 개인 경우 여러 규칙을 추가하세요. 전송되지 않은 경우 전체 목록을 삭제하십시오. color 없이 전송되는 경우 - 이 특정 type의 모든 규칙.
- `color` — Hue: 0 - 도색되지 않은 경우만, 0x0044 - 정확한 색상의 예; 부정 또는 0xFFFF - 모두. 65535보다 큰 값은 허용되지 않습니다. Add에서 기본값은 -1입니다. 하나의 규칙 내의 Type 및 hue는 AND 조건으로 연결됩니다. 다른 규칙 - 또는. 삭제 시 정확한 규칙 마스크를 설정합니다. -1는 모든 개별 색상이 아닌 "모든 색상" 규칙을 제거합니다.

## 반환값

Unit - 값이 없습니다. VAR result = 및 =True를 확인하지 않고 별도의 줄로 사용합니다. 이 명령은 로컬 필터를 변경합니다. 항목 수를 반환하지 않으며 서버에 아무 것도 보내지 않습니다.

## 동작

- 숫자 3821와 문자열 "0x0EED"는 하나의 type를 나타냅니다. 존재하지 않는 규칙을 삭제해도 아무 것도 변경되지 않습니다. 목록 자체를 삭제하더라도 선택한 목록의 이름은 유지됩니다. 텅 비게 됩니다.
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

### 전체 세트 삭제

```vb
SUB Main()
    UO.AddIgnoreList("temporary", 0x0EED)
    UO.SelectIgnoreList("temporary")
    UO.DeleteIgnoreList("temporary")
    VAR gold = UO.FindType(0x0EED, -1, "ground")
    # 이제 결과는 세계와 일반적인 serial 예외에 따라 달라집니다.
END SUB
```

**매개변수 및 실행 설명:**

- temporary만 삭제됩니다. 다른 목록과 Ignore(serial)는 유지됩니다.

### 하나의 type의 모든 색상을 허용합니다

```vb
SUB Main()
    # 두 로브 규칙이 모두 제거되었지만 황금률은 그대로 유지됩니다. 다른 유형의 일반 규칙 -1,type-any가 추가되더라도 자체적으로 삭제되지는 않습니다.
    UO.AddIgnoreList("sort", 0x1F03, 0)
    UO.AddIgnoreList("sort", 0x1F03, 0x0044)
    UO.AddIgnoreList("sort", 0x0EED)
    UO.DeleteIgnoreList("sort", 0x1F03)
    UO.SelectIgnoreList("sort")
END SUB
```

**매개변수 및 실행 설명:**

- 두 로브 규칙이 모두 제거되었지만 황금률은 그대로 유지됩니다. 다른 유형의 일반 규칙 -1,type-any가 추가되더라도 자체적으로 삭제되지는 않습니다.

### 정확한 색상 규칙만 제거

```vb
SUB Main()
    # 68 = 0x0044: 숫자 형식이 동일합니다. 염색되지 않은 로브는 제외됩니다. hue=-1인 이 type에 대한 규칙도 있는 경우 색상 68는 계속 제외됩니다.
    UO.AddIgnoreList("robes", 0x1F03, 0)
    UO.AddIgnoreList("robes", 0x1F03, 0x0044)
    UO.DeleteIgnoreList("robes", "0x1F03", 68)
    UO.SelectIgnoreList("robes")
    VAR robe = UO.FindType(0x1F03, 0x0044, "backpack")
END SUB
```

**매개변수 및 실행 설명:**

- 68 = 0x0044: 숫자 형식이 동일합니다. 염색되지 않은 로브는 제외됩니다. hue=-1인 이 type에 대한 규칙도 있는 경우 색상 68는 계속 제외됩니다.

---

[ru](API-UO-DeleteIgnoreList) · [en](API-UO-DeleteIgnoreList-en) · [uk](API-UO-DeleteIgnoreList-uk) · [de](API-UO-DeleteIgnoreList-de) · [fr](API-UO-DeleteIgnoreList-fr) · [it](API-UO-DeleteIgnoreList-it) · [es](API-UO-DeleteIgnoreList-es) · [zh-tw](API-UO-DeleteIgnoreList-zh-tw) · [ja](API-UO-DeleteIgnoreList-ja) · [ko](API-UO-DeleteIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
