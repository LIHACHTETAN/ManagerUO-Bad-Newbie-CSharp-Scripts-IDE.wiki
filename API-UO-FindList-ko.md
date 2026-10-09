# UO.FindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

여러 type/hue에서 다운로드한 항목 또는 mobiles를 검색합니다. 첫 번째 serial를 문자열로 반환하고 FindItem, FindCount 및 GetFoundItems에 대해 정렬된 전체 결과를 저장합니다.

## 정확한 구문

```text
UO.FindList(list:Any) -> String
UO.FindList(list:Any, container:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any, nearest:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, includeIgnored:Any) -> String
```

## 매개변수

- `list` — 비어 있지 않은 세트 이름 AddFindList; 또는 숫자 type의 평면 배열; 또는 "0x0EED|0x0F7A"와 같이 |, 쉼표, 세미콜론 또는 공백으로 구분된 유형의 문자열입니다. 배열/문자열 유형은 hue를 사용합니다. 배열 내의 [type,hue] 쌍은 지원되지 않습니다. hue의 경우 명명된 세트를 만듭니다. 항목의 순서에 따라 우선순위가 결정됩니다. 아이템의 Graphic/type는 serial가 아닌 body mobile입니다. 일반적으로 Integer 0..65535, 0x0EED 포함; -1 또는 0xFFFF는 검색 시 type를 의미합니다. 항목당 하나의 값을 제공하십시오. 여러 유형이 별도의 호출로 추가됩니다.
- `container` — 기본 -1: 루트 컨테이너가 문자인 아이템(중첩된 가방 및 장비 포함) "my" = -1. ground, "ground", UO.Ground(), 숫자 0 또는 1는 세계를 선택합니다(self를 제외하고 지상에 있는 항목과 mobiles). 컨테이너 "backpack" 또는 serial >1 재귀 없이 직접 콘텐츠만 검색합니다. 개체 별칭은 serial로 확인됩니다. 잘못된 별칭으로 인해 0가 발생할 수 있으므로 미리 GetSerial로 확인하세요.
- `distance` — max(abs(dx),abs(dy))에 따른 셀의 음수가 아닌 반경; 대각선 - 하나의 셀. ground 검색에 영향을 미칩니다. 컨테이너의 직접적인 내용물은 거리에 의해 제한되지 않습니다. 기본적으로 음수 인수를 사용하면 UO.FindDistance()가 사용됩니다. 0 - 동일한 X/Y.
- `notoriety` — 기본 -1, 모든 코드. 하나의 숫자, 문자열 "5|6" 또는 숫자의 단순 배열은 허용되는 코드 mobiles를 지정합니다. 이 필터를 사용하면 Items가 제외됩니다. 코드: 0 알 수 없음, 1 innocent, 2 ally, 3 gray, 4 criminal, 5 enemy, 6 murderer, 7 invulnerable; 관계의 의미는 서버에 의해 결정됩니다. 특정 코드가 없는 빈 마스크/any/-1는 제한되지 않습니다. wildcard와 코드를 혼합하는 경우 특정 코드에는 제한이 남아 있습니다. 숫자가 아닌 토큰은 유효한 토큰 옆에서 무시됩니다. 잘못된 토큰으로만 구성된 마스크는 아무것도 찾지 못합니다.
- `nearest` — 기본값은 FALSE입니다. FALSE/0: 우선 순위를 먼저 list에 쓰고 그 다음 낮은 우선 순위 serial를 씁니다. TRUE/1: 거리 우선, 녹화 우선 순위, serial 순입니다. 추가 필터가 아닌 주문입니다.
- `maxZ` — Z와 문자 포함 사이에 허용되는 절대 차이가 있습니다. 기본적으로 또는 인수가 음수인 경우 UO.FindVertical()가 사용됩니다. 0는 동일한 Z만 허용합니다. 명시적인 serial 컨테이너 >1의 경우 로드된 컨테이너의 Z를 가져옵니다(아무것도 없으면 Z 항목). 다른 모드의 경우 - Z 후보. gump에 있는 사물의 좌표는 세계의 높이가 아닙니다.
- `includeIgnored` — 기본적으로 특정 runtime의 Ignore에서 FALSE: serial가 제외됩니다. TRUE/1는 이 검색에만 포함되며 Ignore는 삭제되지 않습니다.

## 반환값

String: 첫 번째 결과의 hex-serial(예: "0x40000011") 또는 일치하는 항목이 없는 경우 빈 문자열 ""입니다. 이는 type가 아닌 ID이며, 수량은 Boolean가 아닙니다. result <> "", result = TRUE를 확인하세요. 비어 있지 않은 일반적인 요청의 경우 FindItem는 동일한 ID를 숫자, FindCount() - distinct 객체의 수, GetFoundItems() - 숫자 serial의 배열로 저장합니다.

## 동작

- 1 ~ 7 위치 인수; 꼬리만 건너뛸 수 있습니다. maxZ를 지정하려면 앞의 인수를 명시적으로 전달하세요. 검색은 로컬로 로드된 상태를 기반으로 동기식으로 수행됩니다. 즉, 컨테이너를 열지 않고, 콘텐츠를 로드하지 않고, 시선/가용성을 확인하지 않고, 공격하지 않습니다.
- 여러 규칙과 일치하더라도 각 개체는 한 번만 포함됩니다. 우선순위는 일치하는 첫 번째 항목입니다. 알 수 없는 이름은 유형 문자열로 구문 분석을 시도합니다. 읽을 수 없는 type/hue로 인해 변환 오류가 발생합니다.
- 비어 있지 않은 쿼리는 선택하기 전에 이전 FindItem/FindCount/GetFoundItems를 지웁니다. 일치하는 항목이 없으면 빈 결과가 남습니다. 예외: 빈 배열 또는 빈 문자열 list는 검색을 호출하기 전에 ""를 반환하고 이전 결과를 유지합니다. 그러한 호출 후에 FindCount를 새로운 결과로 간주하지 마십시오.
- AddFindList/ClearFindList/DeleteFindList의 정의를 변경해도 이미 찾은 세트는 변경되지 않습니다. 이 runtime의 또 다른 검색은 FindItem와 전체 배열을 대체하므로 중첩 검색 전에 GetFoundItems를 저장합니다.
- 정의는 지정된 스크립트 상태 runtime에 있습니다. 독립적인 다른 runtime에는 자체 세트가 있습니다. IDE 창을 닫아도 이러한 규칙은 지워지지 않습니다. 이것은 설정 파일이나 전역 게임 개체 목록이 아닙니다.
- AddFindList는 항목을 끝에 추가합니다. 반복은 삭제되지 않습니다. 세트를 다시 프로비저닝하려면 먼저 ClearFindList("name")을 호출하세요. 정의를 변경해도 이미 수신된 FindItem/FindCount/GetFoundItems는 지워지지 않습니다.
- 레코드는 텍스트 필드를 저장합니다. 숫자 리터럴 0x0EED는 "3821"로 저장되고, 문자열 "0x0EED"는 "0x0EED"로 저장됩니다. 검색은 두 옵션을 모두 숫자로 변환하고 DeleteFindList는 저장된 텍스트를 정확하게 비교합니다. 추가 및 삭제 시에도 동일한 양식을 사용하세요.
- FindList의 알 수 없는 이름은 빈 등록 세트가 아닙니다. 엔진은 이를 숫자 유형 목록으로 구문 분석하려고 시도합니다. 숫자가 아닌 이름을 사용하면 변환 오류가 발생합니다. 마지막 항목을 삭제한 후 해당 이름을 검색하기 전에 새 세트를 만드십시오.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. CompactFindList

명명된 목록을 확인하거나 유형을 구문 분석하고 defaults를 대체합니다. 컨테이너와 마스크 notoriety를 변환합니다.

개별 어레이 type/hue 및 모든 제한 사항을 bridge.FindList로 전송합니다. serial는 hex 문자열로 변환됩니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactFindList`.

#### 2. ParseIntMask

허용된 코드를 수집합니다. invalid-only 마스크는 특수 네거티브 마커를 수신합니다.

이 표시는 무제한 검색이 아니라 일치 항목이 없음을 나타내야 합니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseIntMask`.

#### 3. FindList

이전 결과를 재설정하고 type/hue, 컨테이너, Ignore, 거리, Z 및 notoriety를 확인합니다.

로드된 객체만 선택합니다. invalid-only 마스크는 즉시 빈 결과를 남깁니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindList`.

#### 4. MatchesFindContainer

자신의 재고 루트, 땅, 특정 컨테이너의 직접 내용물을 구별합니다.

ground 모드에서는 반경이 적용됩니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `MatchesFindContainer`.

#### 5. RegisterFound

정렬 후 일치하는 serial와 단위 수를 전체 결과에 씁니다.

첫 번째 serial는 반환 값을 지정합니다. 중복 개체는 추가되지 않습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `RegisterFound`.

아래 BASIC 도우미는 결과의 설정 및 사용을 보여줍니다. 전 세계 내부 컬렉션의 순회는 클라이언트 내에 남아 있습니다.


## 예제

### 우선순위에 따라 리소스를 선택하고 스택 하나를 이동합니다.

```vb
SUB BuildLoot()
    # 우리 세트만 지우면 다시 호출할 때 중복이 방지됩니다.
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    VAR item = UO.FindList("loot", ground, 2, -1, FALSE, 5)
    IF item = "" THEN
        RETURN
    END IF
    # count=0: 선택한 전체 스택. 서버는 전송 가능성을 확인합니다.
    VAR accepted = UO.MoveItem(item, 0, "backpack")
    IF accepted = 0 THEN
        UO.Print("Move was not accepted")
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- FALSE에서는 더 먼 거리에서도 금이 두 번째 type보다 우선합니다. 반경 2 및 maxZ=5는 후보를 제한합니다. 그들은 물건을 집을 권리를 보장하지 않습니다.
- 이것은 실제 게임 동작입니다. 발견된 첫 번째 개체만 전송됩니다. MoveItem 결과는 서버가 전체 이동을 확인했다는 의미는 아닙니다.

### 두 notoriety 중 가장 가까운 mobile를 저장합니다.

```vb
SUB Main()
    # 명명된 목록이 없는 유형의 문자열(모든 hue)
    VAR target = UO.FindList("0x0190|0x0191", ground, 12, "5|6", TRUE, 10, FALSE)
    IF target <> "" THEN
        UO.AddObject("candidate", target)
        UO.Print("Candidate: " + UO.GetName(target))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 7개의 매개변수: 두 개의 body, 세계, 반경 12, 코드 5 또는 6, 가장 가까운 것부터, 차이 Z가 10 이하, 무시되고 제외됩니다. 선택과 저장만 있습니다. 공격 스크립트는 적절한 조건을 별도로 확인해야 합니다.

### 배열에서 여러 유형의 주식 개수 계산

```vb
SUB Main()
    DIM types[1]
    types[0] = 0x0EED
    types[1] = 0x0F7A
    VAR first = UO.FindList(types, "backpack")
    VAR total = 0
    IF first <> "" THEN
        VAR items = UO.GetFoundItems()
        FOR EACH item IN items
            # ID -> 이 특정 스택의 수량입니다.
            total += UO.FindCount(item)
        NEXT
    END IF
    IF total < 100 THEN
        UO.Print("Stock below limit: " + CStr(total))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- DIM types[1]는 이 엔진에서 인덱스 0 및 1를 생성합니다. 스택 수가 아닌 두 유형의 단위를 합산합니다. backpack는 직접적인 콘텐츠로 제한됩니다. 삽입된 가방은 여기에 포함되지 않습니다.

---

[ru](API-UO-FindList) · [en](API-UO-FindList-en) · [uk](API-UO-FindList-uk) · [de](API-UO-FindList-de) · [fr](API-UO-FindList-fr) · [it](API-UO-FindList-it) · [es](API-UO-FindList-es) · [zh-tw](API-UO-FindList-zh-tw) · [ja](API-UO-FindList-ja) · [ko](API-UO-FindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
