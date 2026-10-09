# UO.ClearFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

현재 runtime의 하나의 명명된 검색 세트 또는 모든 AddFindList 세트의 정의를 제거합니다. 규칙이 쌓이는 것을 방지하기 위해 필터를 재구성하기 전에 사용됩니다.

## 정확한 구문

```text
UO.ClearFindList() -> Unit
UO.ClearFindList(list:Any) -> Unit
```

## 매개변수

- `list` — 규칙 세트의 이름(예: "loot")입니다. | 없이 문자열을 전달합니다. 이 문자는 레코드 내에서 구분 기호로 사용됩니다. 이름은 대소문자를 구분하지 않습니다. 이것은 serial 컨테이너나 발견된 항목의 배열이 아닙니다. 인수가 누락되면 해당 runtime의 모든 AddFindList 정의가 제거됩니다.

## 반환값

Unit: 반환 값이 없습니다. 변수에 호출을 할당하지 말고 TRUE/1에 대해 테스트하지 마십시오. 정의 상태는 UO.InfoFindList()로 추론할 수 있습니다. 검색 자체는 UO.FindList()를 통해 별도로 시작됩니다.

## 동작

- 정의는 지정된 스크립트 상태 runtime에 있습니다. 독립적인 다른 runtime에는 자체 세트가 있습니다. IDE 창을 닫아도 이러한 규칙은 지워지지 않습니다. 이것은 설정 파일이나 전역 게임 개체 목록이 아닙니다.
- AddFindList는 항목을 끝에 추가합니다. 반복은 삭제되지 않습니다. 세트를 다시 프로비저닝하려면 먼저 ClearFindList("name")을 호출하세요. 정의를 변경해도 이미 수신된 FindItem/FindCount/GetFoundItems는 지워지지 않습니다.
- 레코드는 텍스트 필드를 저장합니다. 숫자 리터럴 0x0EED는 "3821"로 저장되고, 문자열 "0x0EED"는 "0x0EED"로 저장됩니다. 검색은 두 옵션을 모두 숫자로 변환하고 DeleteFindList는 저장된 텍스트를 정확하게 비교합니다. 추가 및 삭제 시에도 동일한 양식을 사용하세요.
- FindList의 알 수 없는 이름은 빈 등록 세트가 아닙니다. 엔진은 이를 숫자 유형 목록으로 구문 분석하려고 시도합니다. 숫자가 아닌 이름을 사용하면 변환 오류가 발생합니다. 마지막 항목을 삭제한 후 해당 이름을 검색하기 전에 새 세트를 만드십시오.
- 존재하지 않는 이름은 안전합니다. 아무것도 삭제되지 않습니다. 이 명령은 게임 아이템을 제거하거나 Ignore를 지우거나 이동을 취소하지 않습니다.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. RegisterLegacyManualAliases

인수의 이름과 유효한 개수를 등록합니다.

이 명령의 모든 형식은 Unit를 반환합니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterLegacyManualAliases`.

#### 2. ExecuteLegacyManualAlias

인수 없이 전체 그룹의 Clear를 실행합니다. list를 사용하면 일치하는 첫 번째 필드가 있는 행을 삭제합니다.

현재 runtime의 state.LegacyLists에 있는 AddFindList 그룹과 함께 작동합니다. 게임 패킷을 보내지 않습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

아래 예는 정의의 실제 사용을 보여줍니다. 내부 이름 C#은 BASIC에서 호출되지 않습니다.


## 예제

### 한 세트 재구성

```vb
SUB BuildLoot()
    # 우리 세트만 지우면 다시 호출할 때 중복이 방지됩니다.
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    # 두 번째 호출은 두 개를 더 추가하는 대신 동일한 규칙을 대체합니다.
    BuildLoot()
    UO.InfoFindList()
END SUB
```

**매개변수 및 실행 설명:**

- BuildLoot 내부에서는 loot만 클리어됩니다. 이 스크립트의 다른 명명된 세트는 보존됩니다.

### 계절세트 교체, 여유분 유지

```vb
SUB Main()
    UO.AddFindList("reserve", 0x0EED)
    UO.AddFindList("season", 0x0F7A)
    # 이름은 대소문자를 구분하지 않고 비교됩니다. reserve가 저장되었습니다.
    UO.ClearFindList("SEASON")
    UO.AddFindList("season", 0x0EED, 0x0044)
    UO.InfoFindList()
END SUB
```

**매개변수 및 실행 설명:**

- SEASON 레지스터는 중요하지 않습니다. reserve는 남아 있습니다. season에는 이제 새로운 type/hue만 있습니다. 정리 후 기록이 먼저 추가된 후 이름으로 검색이 허용됩니다.

### 새 스크립트 모드 전 전체 재설정

```vb
SUB Main()
    UO.AddFindList("old_loot", 0x0EED)
    UO.AddFindList("old_watch", 0x0190)
    UO.AddFindList("old_watch", 0x0191)
    # 인수 없음: 의도적으로 두 세트를 모두 제거합니다.
    UO.ClearFindList()
    UO.AddFindList("current", 0x0F7A, -1)
    VAR found = UO.FindList("current", "backpack")
    IF found <> "" THEN
        UO.AddObject("current_supply", found)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- ClearFindList()는 현재 runtime의 모든 정의에 영향을 미치므로 일반적으로 자체 이름이 지정된 형식이 라이브러리 프로시저에 더 좋습니다.

---

[ru](API-UO-ClearFindList) · [en](API-UO-ClearFindList-en) · [uk](API-UO-ClearFindList-uk) · [de](API-UO-ClearFindList-de) · [fr](API-UO-ClearFindList-fr) · [it](API-UO-ClearFindList-it) · [es](API-UO-ClearFindList-es) · [zh-tw](API-UO-ClearFindList-zh-tw) · [ja](API-UO-ClearFindList-ja) · [ko](API-UO-ClearFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
