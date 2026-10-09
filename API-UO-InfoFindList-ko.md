# UO.InfoFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

저장된 AddFindList 정의를 클라이언트의 로컬 로그에 출력합니다. 규칙을 추가하거나 제거한 후 이름, 순서, type 및 hue를 확인하는 데 유용합니다. 월드에서 발견한 아이템은 표시하지 않습니다.

## 정확한 구문

```text
UO.InfoFindList() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit: 반환 값이 없습니다. 변수에 호출을 할당하지 말고 TRUE/1에 대해 테스트하지 마십시오. 정의 상태는 UO.InfoFindList()로 추론할 수 있습니다. 검색 자체는 UO.FindList()를 통해 별도로 시작됩니다.

## 동작

- 인수를 허용하지 않습니다. 현재 runtime의 모든 세트를 한 줄에 인쇄합니다.
- AddFindList가 두 개의 인수로 호출된 경우 list|type|color 항목에는 색상이 없습니다. " | "는 레코드 사이에 사용됩니다. 숫자 리터럴은 10진수 텍스트로 표시됩니다. 순서는 추가에 해당합니다.
- FindList를 실행하지 않으며 FindItem/FindCount를 변경하지 않습니다. 빈 저장소의 경우 빈 문자열이 메시지 채널에 전달됩니다. 이는 명시적인 "목록이 비어 있습니다"라는 메시지가 아닙니다.
- 정의는 지정된 스크립트 상태 runtime에 있습니다. 독립적인 다른 runtime에는 자체 세트가 있습니다. IDE 창을 닫아도 이러한 규칙은 지워지지 않습니다. 이것은 설정 파일이나 전역 게임 개체 목록이 아닙니다.
- AddFindList는 항목을 끝에 추가합니다. 반복은 삭제되지 않습니다. 세트를 다시 프로비저닝하려면 먼저 ClearFindList("name")을 호출하세요. 정의를 변경해도 이미 수신된 FindItem/FindCount/GetFoundItems는 지워지지 않습니다.
- 레코드는 텍스트 필드를 저장합니다. 숫자 리터럴 0x0EED는 "3821"로 저장되고, 문자열 "0x0EED"는 "0x0EED"로 저장됩니다. 검색은 두 옵션을 모두 숫자로 변환하고 DeleteFindList는 저장된 텍스트를 정확하게 비교합니다. 추가 및 삭제 시에도 동일한 양식을 사용하세요.
- FindList의 알 수 없는 이름은 빈 등록 세트가 아닙니다. 엔진은 이를 숫자 유형 목록으로 구문 분석하려고 시도합니다. 숫자가 아닌 이름을 사용하면 변환 오류가 발생합니다. 마지막 항목을 삭제한 후 해당 이름을 검색하기 전에 새 세트를 만드십시오.
- 일반 클라이언트 host에서 이 상태 데이터는 manager.GetPersistentState에서 오며 같은 세계·프로필의 스크립트, 채팅, 매크로가 공유합니다. 한 스크립트의 전용 데이터가 아닙니다. 별도 프로세스나 명시적으로 독립된 InjectionRuntimeState는 다른 상태를 씁니다. 프로필 로드·정리로 상태가 바뀔 수 있으며 저장한 serial은 현재 세계에서 검증해야 합니다.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. ExecuteLegacyManualAlias

AddFindList부터 " | "까지 그룹의 저장된 행을 연결합니다.

수신된 문자는 SystemMessage로 전송됩니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. SystemMessage

systemMessageColor를 사용하여 bridge.Print를 통해 텍스트를 보냅니다.

FontColor는 다른 명령인 UO.UOAMessage에서 사용됩니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `SystemMessage`.

검색 결과를 기계적으로 처리하려면 InfoFindList 텍스트 구문 분석 대신 GetFoundItems를 사용하세요.


## 예제

### 생성된 규칙 확인

```vb
SUB BuildLoot()
    # 우리 세트만 지우면 다시 호출할 때 중복이 방지됩니다.
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    UO.InfoFindList()
END SUB
```

**매개변수 및 실행 설명:**

- 이를 위해 loot|3821|-1 | loot|3962|-1: 3821 = 0x0EED, 3962 = 0x0F7A. 발견된 아이템의 serial가 아닌 type입니다.

### 제거 전과 후의 정의 비교

```vb
SUB Main()
    UO.ClearFindList("check")
    UO.AddFindList("check", 0x0EED, 0)
    UO.AddFindList("check", 0x0EED, 0x0044)
    UO.Print("Before:")
    # 세상에 그런 것이 없더라도 여기서 정의가 도출됩니다.
    UO.InfoFindList()
    UO.DeleteFindList("check", 0x0EED, 0x0044)
    UO.Print("After:")
    UO.InfoFindList()
END SUB
```

**매개변수 및 실행 설명:**

- 출력 Before/After를 사용하면 한 가지 색상만 제거된 것을 확인할 수 있습니다. 다른 명명된 집합이 있는 경우에도 표시됩니다.

### 규칙과 사물의 실제 존재를 구별합니다.

```vb
SUB Main()
    UO.ClearFindList("stock")
    UO.AddFindList("stock", 0x0EED)
    # 먼저 규칙에 대한 설명을 작성한 다음 배낭에서 별도의 검색을 수행합니다.
    UO.InfoFindList()
    VAR first = UO.FindList("stock", "backpack")
    IF first = "" THEN
        UO.Print("Rule exists, but no matching item is loaded")
    ELSE
        UO.Print("Objects: " + CStr(UO.FindCount()))
        UO.Print("Units: " + CStr(UO.FindFullQuantity()))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- stock|3821 선의 존재는 규칙을 확인하지만 금의 존재를 확인하지는 않습니다. 성공적인 검색 후에 수량 serial와 단위 합계를 읽습니다.

---

[ru](API-UO-InfoFindList) · [en](API-UO-InfoFindList-en) · [uk](API-UO-InfoFindList-uk) · [de](API-UO-InfoFindList-de) · [fr](API-UO-InfoFindList-fr) · [it](API-UO-InfoFindList-it) · [es](API-UO-InfoFindList-es) · [zh-tw](API-UO-InfoFindList-zh-tw) · [ja](API-UO-InfoFindList-ja) · [ko](API-UO-InfoFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
