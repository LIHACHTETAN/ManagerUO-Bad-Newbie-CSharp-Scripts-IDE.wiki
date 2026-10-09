# UO.AddIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

검색 시 건너뛰어야 하는 항목의 명명된 세트를 준비합니다. 예를 들어 금색을 선택하지 않거나 특정 색상의 항목을 선택하지 마세요. 규칙은 type 및 hue에 의해 설정되므로 나중에 나타나는 개체를 포함하여 모든 적합한 개체에 적용됩니다. 설정 후 SelectIgnoreList를 통해 다이얼링을 활성화합니다.

## 정확한 구문

```text
UO.AddIgnoreList(list:Any, type:Any) -> Unit
UO.AddIgnoreList(list:Any, type:Any, color:Any) -> Unit
```

## 매개변수

- `list` — 비어 있지 않은 임의의 이름(예: "loot_skip"). 이름은 대소문자를 구분하지 않습니다. 이는 아이템의 이름도 아니고, 컨테이너의 serial도 아니고, FindList의 이름도 아닙니다.
- `type` — Graphic/type 아이템 또는 body mobile. 예를 들어 0x0EED는 금, 0x0191는 여성 인체입니다. 숫자 또는 숫자 문자열("0x0EED", "3821"); -1/기타 네거티브/0xFFFF - 모든 type. 65535보다 큰 값은 허용되지 않습니다. type가 여러 개인 경우 여러 규칙을 추가하세요.
- `color` — Hue: 0 - 도색되지 않은 경우만, 0x0044 - 정확한 색상의 예; 부정 또는 0xFFFF - 모두. 65535보다 큰 값은 허용되지 않습니다. Add에서 기본값은 -1입니다. 하나의 규칙 내의 Type 및 hue는 AND 조건으로 연결됩니다. 다른 규칙 - 또는.

## 반환값

Unit - 값이 없습니다. VAR result = 및 =True를 확인하지 않고 별도의 줄로 사용합니다. 이 명령은 로컬 필터를 변경합니다. 항목 수를 반환하지 않으며 서버에 아무 것도 보내지 않습니다.

## 동작

- 현재 선택된 목록에 관계없이 FIRST 인수로 지정된 목록에 추가합니다. 반복되는 수치적으로 동일한 쌍은 중복되지 않습니다.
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

### 지상에서 검색할 때 모든 금 더미를 건너뜁니다.

```vb
SUB Main()
    UO.AddIgnoreList("loot_skip", 0x0EED)
    UO.SelectIgnoreList("loot_skip")
    # 우리는 특정 금이 아닌 나머지 type를 찾고 있습니다.
    VAR item = UO.FindType(-1, -1, "ground")
    IF item = "" THEN
        UO.Print("No unignored ground object found")
        RETURN
    END IF
    UO.AddObject("next_loot", item)
END SUB
```

**매개변수 및 실행 설명:**

- loot_skip는 세트의 이름입니다. 생략된 color는 모든 hue를 의미합니다. FindType는 hex - 문자열 ID 또는 빈 문자열을 반환합니다. 여기서 결과는 next_loot 아래에 저장되고 항목은 이동되지 않습니다. 토지를 검색하면 mobile도 찾을 수 있습니다.

### 가운의 한 가지 색상만 제외

```vb
SUB Main()
    # 0x1F03 - graphic 로브; 0x0044는 보호된 색상의 예입니다. Robu는 또 다른 hue 검색을 허용합니다. 이는 잘 알려진 ID를 통한 직접적인 MoveItem가 아닌 필터링 검색을 통한 선택으로부터 보호합니다.
    UO.AddIgnoreList("keep_colored", 0x1F03, 0x0044)
    UO.SelectIgnoreList("keep_colored")
    VAR robe = UO.FindType(0x1F03, -1, "backpack")
    IF robe <> "" THEN
        UO.AddObject("candidate_robe", robe)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 0x1F03 - graphic 로브; 0x0044는 보호된 색상의 예입니다. Robu는 또 다른 hue 검색을 허용합니다. 이는 잘 알려진 ID를 통한 직접적인 MoveItem가 아닌 필터링 검색을 통한 선택으로부터 보호합니다.

### 두 개의 독립적인 집합을 만들고 하나를 포함

```vb
SUB Main()
    UO.AddIgnoreList("skip_gold", 0x0EED)
    UO.AddIgnoreList("skip_robes", 0x1F03)
    UO.SelectIgnoreList("skip_gold")
    # 현재는 금만 제외되었습니다. 이것은 두 목록의 합집합이 아닙니다.
    UO.SelectIgnoreList("skip_robes")
    # 이제 로브는 제외됩니다. 금 필터는 더 이상 활성화되지 않습니다.
END SUB
```

**매개변수 및 실행 설명:**

- 규칙은 두 목록 모두에 저장됩니다. 금과 로브를 동시에 제외하려면 type를 하나의 목록에 추가하세요.

---

[ru](API-UO-AddIgnoreList) · [en](API-UO-AddIgnoreList-en) · [uk](API-UO-AddIgnoreList-uk) · [de](API-UO-AddIgnoreList-de) · [fr](API-UO-AddIgnoreList-fr) · [it](API-UO-AddIgnoreList-it) · [es](API-UO-AddIgnoreList-es) · [zh-tw](API-UO-AddIgnoreList-zh-tw) · [ja](API-UO-AddIgnoreList-ja) · [ko](API-UO-AddIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
