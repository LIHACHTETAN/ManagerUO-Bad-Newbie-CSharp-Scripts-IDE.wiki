# UO.DeleteFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

지정된 접두사 list, list/type 또는 list/type/color와 일치하는 모든 정의를 제거합니다. 설정된 규칙의 나머지 부분을 유지하면서 한 가지 유형의 항목 또는 특정 hue를 제거할 수 있습니다.

## 정확한 구문

```text
UO.DeleteFindList(list:Any) -> Unit
UO.DeleteFindList(list:Any, type:Any) -> Unit
UO.DeleteFindList(list:Any, type:Any, color:Any) -> Unit
```

## 매개변수

- `list` — 규칙 세트의 이름(예: "loot")입니다. | 없이 문자열을 전달합니다. 이 문자는 레코드 내에서 구분 기호로 사용됩니다. 이름은 대소문자를 구분하지 않습니다. 이것은 serial 컨테이너나 발견된 항목의 배열이 아닙니다.
- `type` — 아이템의 Graphic/type는 serial가 아닌 body mobile입니다. 일반적으로 Integer 0..65535, 0x0EED 포함; -1 또는 0xFFFF는 검색 시 임의의 type를 의미합니다. 항목당 하나의 값을 제공하십시오. 여러 유형이 별도의 호출로 추가됩니다. 삭제하려면 필드 텍스트를 비교합니다. 건너뛰면 모든 이름 항목이 삭제됩니다.
- `color` — RGB가 아닌 물체/몸체의 Hue입니다. Integer 0..65535; 0 - 일반 hue 0, -1 또는 0xFFFF - 모두. AddFindList에서 color를 생략하면 검색 시 모든 hue를 의미합니다. 삭제의 경우 이는 wildcard가 아닌 리터럴 필드입니다. -1는 -1가 명시적으로 저장된 레코드만 삭제합니다. color를 건너뛰면 hue에 관계없이 모든 list/type 항목이 삭제됩니다.

## 반환값

Unit: 반환 값이 없습니다. 변수에 호출을 할당하지 말고 TRUE/1에 대해 테스트하지 마십시오. 정의 상태는 UO.InfoFindList()로 추론할 수 있습니다. 검색 자체는 UO.FindList()를 통해 별도로 시작됩니다.

## 동작

- 정의는 지정된 스크립트 상태 runtime에 있습니다. 독립적인 다른 runtime에는 자체 세트가 있습니다. IDE 창을 닫아도 이러한 규칙은 지워지지 않습니다. 이것은 설정 파일이나 전역 게임 개체 목록이 아닙니다.
- AddFindList는 항목을 끝에 추가합니다. 반복은 삭제되지 않습니다. 세트를 다시 프로비저닝하려면 먼저 ClearFindList("name")을 호출하세요. 정의를 변경해도 이미 수신된 FindItem/FindCount/GetFoundItems는 지워지지 않습니다.
- 레코드는 텍스트 필드를 저장합니다. 숫자 리터럴 0x0EED는 "3821"로 저장되고, 문자열 "0x0EED"는 "0x0EED"로 저장됩니다. 검색은 두 옵션을 모두 숫자로 변환하고 DeleteFindList는 저장된 텍스트를 정확하게 비교합니다. 추가 및 삭제 시에도 동일한 양식을 사용하세요.
- FindList의 알 수 없는 이름은 빈 등록 세트가 아닙니다. 엔진은 이를 숫자 유형 목록으로 구문 분석하려고 시도합니다. 숫자가 아닌 이름을 사용하면 변환 오류가 발생합니다. 마지막 항목을 삭제한 후 해당 이름을 검색하기 전에 새 세트를 만드십시오.
- DeleteFindList(list,type,-1)는 2개 매개변수 레코드 AddFindList(list,type)를 삭제하지 않습니다. 세 번째 필드가 없습니다. 일치하는 중복 항목은 모두 삭제됩니다. 존재하지 않는 일치는 아무것도 변경하지 않습니다.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. ExecuteLegacyManualAlias

deletefindlist 분기에서는 AddFindList 그룹에 대해 RemoveAll를 호출합니다.

마지막 검색 결과에는 영향을 주지 않습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. LegacyListEntryMatches

저장된 항목을 |로 분할합니다. 전달된 인수 수만큼 첫 번째 필드를 비교합니다.

대소문자를 구분하지 않는 문자열 비교; 숫자 표현은 정규화되지 않습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `LegacyListEntryMatches`.

규칙은 삭제되지만 객체는 발견되지 않습니다. 항목을 이동하려면 별도의 호출이 필요합니다.


## 예제

### 같은 종류의 모든 색상을 제거

```vb
SUB Main()
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0EED, 0x0044)
    UO.AddFindList("loot", 0x0F7A)
    UO.DeleteFindList("loot", 0x0EED)
    # loot는 0x0F7A로 유지됩니다. 이름으로 검색하는 것은 여전히 ​​유효합니다.
    VAR found = UO.FindList("loot", "backpack")
    IF found <> "" THEN
        UO.AddObject("remaining_supply", found)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 두 개의 인수는 hue 및 hue 0x0044라는 금색 항목을 모두 제거합니다.

### hue 하나만 제거

```vb
SUB Main()
    UO.ClearFindList("colors")
    UO.AddFindList("colors", 0x0EED, 0)
    UO.AddFindList("colors", 0x0EED, 0x0044)
    # hue 0x0044 규칙만 삭제하고 hue 0 규칙은 그대로 둡니다.
    UO.DeleteFindList("colors", 0x0EED, 0x0044)
    UO.InfoFindList()
END SUB
```

**매개변수 및 실행 설명:**

- 세 가지 인수: colors, graphic 금, 특정 hue. hue 0만 남습니다. 다른 세트에서는 graphic가 삭제되지 않습니다.

### 전체 세트를 삭제하고 대체 세트 만들기

```vb
SUB Main()
    UO.AddFindList("old", 0x0190)
    UO.AddFindList("old", 0x0191)
    UO.DeleteFindList("OLD")
    # 우리는 더 이상 FindList("old")라고 부르지 않습니다. 이것은 이미 알려지지 않은 이름입니다.
    UO.AddFindList("new_watch", 0x0190, -1)
    UO.AddFindList("new_watch", 0x0191, -1)
    UO.InfoFindList()
END SUB
```

**매개변수 및 실행 설명:**

- 하나의 인수는 모든 old 항목을 삭제합니다. 규칙이 "0x0190" 라인으로 지정된 경우 동일한 라인으로 삭제하거나 이름으로 세트를 삭제하십시오.

---

[ru](API-UO-DeleteFindList) · [en](API-UO-DeleteFindList-en) · [uk](API-UO-DeleteFindList-uk) · [de](API-UO-DeleteFindList-de) · [fr](API-UO-DeleteFindList-fr) · [it](API-UO-DeleteFindList-it) · [es](API-UO-DeleteFindList-es) · [zh-tw](API-UO-DeleteFindList-zh-tw) · [ja](API-UO-DeleteFindList-ja) · [ko](API-UO-DeleteFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
