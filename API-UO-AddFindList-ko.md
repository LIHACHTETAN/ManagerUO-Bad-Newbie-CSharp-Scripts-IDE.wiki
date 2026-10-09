# UO.AddFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

UO.FindList에 대한 명명된 집합에 type/hue 규칙을 추가합니다. 이 세트를 사용하면 여러 유형의 물체나 신체 mobiles를 반복적으로 검색하고 추가 순서에 따라 유형의 우선순위를 설정할 수 있습니다.

## 정확한 구문

```text
UO.AddFindList(list:Any, type:Any) -> Unit
UO.AddFindList(list:Any, type:Any, color:Any) -> Unit
```

## 매개변수

- `list` — 규칙 세트의 이름(예: "loot")입니다. | 없이 문자열을 전달합니다. 이 문자는 레코드 내에서 구분 기호로 사용됩니다. 이름은 대소문자를 구분하지 않습니다. 이것은 serial 컨테이너나 발견된 항목의 배열이 아닙니다.
- `type` — 아이템의 Graphic/type는 serial가 아닌 body mobile입니다. 일반적으로 Integer 0..65535, 0x0EED 포함; -1 또는 0xFFFF는 검색 시 임의의 type를 의미합니다. 항목당 하나의 값을 제공하십시오. 여러 유형이 별도의 호출로 추가됩니다.
- `color` — RGB가 아닌 물체/몸체의 Hue입니다. Integer 0..65535; 0 - 일반 hue 0, -1 또는 0xFFFF - 모두. AddFindList에서 color를 생략하면 검색 시 모든 hue를 의미합니다.

## 반환값

Unit: 반환 값이 없습니다. 변수에 호출을 할당하지 말고 TRUE/1에 대해 테스트하지 마십시오. 정의 상태는 UO.InfoFindList()로 추론할 수 있습니다. 검색 자체는 UO.FindList()를 통해 별도로 시작됩니다.

## 동작

- 정의는 지정된 스크립트 상태 runtime에 있습니다. 독립적인 다른 runtime에는 자체 세트가 있습니다. IDE 창을 닫아도 이러한 규칙은 지워지지 않습니다. 이것은 설정 파일이나 전역 게임 개체 목록이 아닙니다.
- AddFindList는 항목을 끝에 추가합니다. 반복은 삭제되지 않습니다. 세트를 다시 프로비저닝하려면 먼저 ClearFindList("name")을 호출하세요. 정의를 변경해도 이미 수신된 FindItem/FindCount/GetFoundItems는 지워지지 않습니다.
- 레코드는 텍스트 필드를 저장합니다. 숫자 리터럴 0x0EED는 "3821"로 저장되고, 문자열 "0x0EED"는 "0x0EED"로 저장됩니다. 검색은 두 옵션을 모두 숫자로 변환하고 DeleteFindList는 저장된 텍스트를 정확하게 비교합니다. 추가 및 삭제 시에도 동일한 양식을 사용하세요.
- FindList의 알 수 없는 이름은 빈 등록 세트가 아닙니다. 엔진은 이를 숫자 유형 목록으로 구문 분석하려고 시도합니다. 숫자가 아닌 이름을 사용하면 변환 오류가 발생합니다. 마지막 항목을 삭제한 후 해당 이름을 검색하기 전에 새 세트를 만드십시오.
- 인수는 즉시 저장됩니다. 숫자 type/hue는 FindList에서 확인됩니다. AddFindList는 검색, 아이템 운반 또는 serial를 Ignore에 추가하지 않습니다.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. RegisterLegacyManualAliases

인수의 이름과 유효한 개수를 등록합니다.

이 명령의 모든 형식은 Unit를 반환합니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterLegacyManualAliases`.

#### 2. ExecuteLegacyManualAlias

addfindlist 분기에서는 |를 통해 전송된 필드를 연결합니다. 목록의 끝에 항목을 추가합니다.

현재 runtime의 state.LegacyLists에 있는 AddFindList 그룹과 함께 작동합니다. 게임 패킷을 보내지 않습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

아래 예는 정의의 실제 사용을 보여줍니다. 내부 이름 C#은 BASIC에서 호출되지 않습니다.


## 예제

### 나만의 전리품 세트를 준비하고 결과를 얻으세요

```vb
SUB BuildLoot()
    # 우리 세트만 지우면 다시 호출할 때 중복이 방지됩니다.
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    # ground: 로드된 월드 객체; 2: 반경, -1: 모든 notoriety.
    # FALSE: 첫 번째 금, 그 다음 두 번째 type; maxZ=5; Ignore가 유효합니다.
    VAR first = UO.FindList("loot", ground, 2, -1, FALSE, 5, FALSE)
    IF first = "" THEN
        UO.Print("No matching loot nearby")
        RETURN
    END IF
    VAR items = UO.GetFoundItems()
    FOR EACH item IN items
        UO.Print(UO.GetName(item) + " | stack: " + CStr(UO.FindCount(item)))
    NEXT
END SUB
```

**매개변수 및 실행 설명:**

- 0x0EED - 골드, 0x0F7A - 세트의 두 번째 graphic. 서버 데이터가 다른 경우 graphics를 교체하세요. 전체 BuildLoot 절차는 위에 나와 있습니다.
- FindCount(item)는 특정 스택의 단위 수를 읽습니다. GetFoundItems에는 distinct serial가 포함되어 있습니다. 이 예에서는 전송을 수행하지 않습니다.

### 백팩에서 원하는 색상의 아이템만 검색

```vb
SUB Main()
    UO.ClearFindList("colored")
    # type 및 hue를 항목 값으로 바꾸십시오.
    UO.AddFindList("colored", 0x0EED, 0x0044)
    VAR first = UO.FindList("colored", "backpack")
    IF first <> "" THEN
        UO.AddObject("colored_item", first)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 0x0044 필터 hue; 이것은 serial가 아닙니다. backpack는 배낭의 직접적인 내용물을 검색합니다. AddObject는 선택한 개체를 이 runtime의 이름으로 저장합니다.

### 신체 유형 및 다중 값 notoriety

```vb
SUB Main()
    UO.ClearFindList("watch")
    UO.AddFindList("watch", 0x0190)
    UO.AddFindList("watch", 0x0191)
    # TRUE: 두 개의 body 순서보다 거리가 더 중요합니다.
    VAR nearby = UO.FindList("watch", ground, 12, "5|6", TRUE, 10)
    IF nearby <> "" THEN
        UO.AddObject("watched_mobile", nearby)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 각 항목에서 누락된 color는 모든 hue를 의미합니다. "5|6" 라인은 두 개의 코드 notoriety를 허용합니다. 이 필터는 일반적인 Item를 제외합니다. 검색은 Follow를 공격하거나 실행하지 않습니다.

---

[ru](API-UO-AddFindList) · [en](API-UO-AddFindList-en) · [uk](API-UO-AddFindList-uk) · [de](API-UO-AddFindList-de) · [fr](API-UO-AddFindList-fr) · [it](API-UO-AddFindList-it) · [es](API-UO-AddFindList-es) · [zh-tw](API-UO-AddFindList-zh-tw) · [ja](API-UO-AddFindList-ja) · [ko](API-UO-AddFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
