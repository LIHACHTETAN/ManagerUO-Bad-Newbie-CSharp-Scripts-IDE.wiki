# UO.UseType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

원하는 graphic/type 중 하나의 항목을 찾아 적용합니다. 예를 들어, 배낭에서 물약을 마시거나, 근처에 있는 배낭을 열거나, 선택한 상자의 아이템을 사용합니다. 이 명령은 캐릭터를 검색하거나 이동하지 않습니다. 항목에 범위가 필요한 경우 대상을 별도로 준비해야 합니다.

## 정확한 구문

```text
UO.UseType(ObjType:Any, Color:Any) -> Any
UO.UseType(type:Any, color:Any, container:Any) -> Integer
UO.UseType(type:Any, color:Any, container:Any, distance:Any) -> Integer
UO.UseType(type:Any, color:Any, container:Any, distance:Any, nearest:Any) -> Integer
UO.UseType(type:Any, color:Any, container:Any, distance:Any, nearest:Any, maxZ:Any) -> Integer
UO.UseType(type:Integer) -> Integer
UO.UseType(type:Integer, color:Integer) -> Integer
UO.UseType(type:Integer, color:String) -> Integer
UO.UseType(type:String) -> Integer
UO.UseType(type:String, color:Integer) -> Integer
UO.UseType(type:String, color:String) -> Integer
```

## 매개변수

- `type` — Graphic 항목: 숫자 또는 hex-문자열; 예를 들어 0x0F0C는 일종의 치유 물약이고 0x0E75는 ​​배낭입니다. serial 또는 body 문자가 아닙니다. 음수 또는 0xFFFF는 모든 type를 허용합니다. 의미 있는 행동을 위해서는 정확한 graphic가 더 좋습니다.
- `ObjType` — Graphic 항목: 숫자 또는 hex-문자열; 예를 들어 0x0F0C는 일종의 치유 물약이고 0x0E75는 ​​배낭입니다. serial 또는 body 문자가 아닙니다. 음수 또는 0xFFFF는 모든 type를 허용합니다. 의미 있는 행동을 위해서는 정확한 graphic가 더 좋습니다.
- `color` — Hue 항목, 기본 -1(모든 것). 음수 또는 0xFFFF는 필터를 제거합니다. 0는 도색되지 않은 항목을 선택합니다. notoriety도 아니고 텍스트 색상도 아닙니다.
- `Color` — Hue 항목, 기본 -1(모든 것). 음수 또는 0xFFFF는 필터를 제거합니다. 0는 도색되지 않은 항목을 선택합니다. notoriety도 아니고 텍스트 색상도 아닙니다.
- `container` — 기본 -1: 배낭과 적재된 하위 컨테이너. "my"는 같은 의미입니다. 컨테이너의 "backpack" 또는 명시적인 serial는 재귀 순회 루트를 정의합니다. ground/"ground"/UO.Ground(), 숫자 0/1는 세계의 객체만을 나타냅니다. Self는 backpack의 동의어가 아닙니다. 명시적인 배낭을 사용하십시오. 알 수 없거나 null인 개체 별칭은 배낭으로 해결될 수 있습니다. 먼저 Exists를 통해 전송된 컨테이너를 확인하세요.
- `distance` — 경로 길이가 아닌 최대 기하학적 범위 X/Y. 기본적으로 또는 음수 인수 - FindDistance. 0는 동일한 셀을 의미합니다. 컨테이너에 담긴 품목의 경우 클라이언트는 소유자와의 거리를 고려합니다.
- `nearest` — 기본 TRUE: 가장 가까운 것을 선택합니다. 동일할 경우 작은 것이 serial입니다. FALSE: 정렬하지 않고 순회했을 때 가장 먼저 발견된 것. 항목 수나 실행 모드가 아닙니다.
- `maxZ` — 월드 높이 Z와 캐릭터 사이의 최대 절대 차이입니다. 기본적으로 또는 음수 인수 - FindVertical. 0에는 동일한 Z가 필요합니다. 가방에 들어 있는 아이템의 경우, 바닥에 있는 외부 용기의 높이 또는 소유자 캐릭터가 사용됩니다. 내부 검프 좌표는 월드 좌표로 간주되지 않습니다. 이는 보행 가능성이나 시선 확인이 아닌 높이 필터입니다.

## 반환값

Integer - UseObject가 호출되는 항목의 serial; 일치하는 항목이 없는 경우 0입니다. ReturnKind Any에 등록하더라도 실제로 숫자가 반환됩니다. 이는 TRUE/FALSE 또는 서버 사용 확인이 아닙니다. used = TRUE가 아니라 used <> 0를 확인하세요. 효과가 성공하려면 상태, 내용, 로그에 대한 별도의 확인이 필요합니다.

## 동작

- 1에서 6 인수까지. 범위를 설정하려면 color 및 container도 지정합니다. maxZ를 지정하려면 6개 위치를 모두 채우십시오. 배열 type, 마스크 | 이 명령에서는 추가 목표를 허용하지 않습니다.
- Integer/String가 있는 일반 형식과 확장 형식은 CompactUseType를 사용합니다. items, Ignore, 거리 및 높이만 사용됩니다. 컨테이너는 이미 로드된 콘텐츠를 반복적으로 탐색합니다. 로딩 컨테이너는 자동으로 열리지 않습니다. FindItem/FindCount/GetFoundItems는 ​​이 분기에서 업데이트되지 않습니다.
- 공유 소유자 및 컨테이너의 높이는 각 스택에 대한 순회 반복을 피하기 위해 호출당 한 번 계산됩니다. 원형 또는 지나치게 깊은 컨테이너 체인(루트가 없는 128 링크)은 높이 일치로 사용되지 않습니다.
- 두 Any의 공유 호환 등록은 유지됩니다. 배낭을 통해 FindType를 사용하여 bridge.UseType로 호출을 라우팅하고 Find*를 업데이트하고 첫 번째 결과를 선택합니다. 예측 가능하고 간결한 형식을 위해서는 부적절한 값 유형의 암시적 변환보다는 Integer/String를 사용하세요.
- UseObject는 시전 동작을 보내지만 명령은 target, 치유, 음주, 창 열기 또는 서버 장애를 기다리지 않습니다. 검색 범위는 서버에서 허용하는 사용 범위를 확장하지 않습니다.
- 일치하는 항목이 없으면 압축 형식은 메시지를 인쇄하고 0를 반환합니다. 문자/연결이 없는 경우 결과는 행위 허가로 간주되어서는 안 됩니다. 정확한 ID를 얻으려면 [UO.UseObject](API-UO-UseObject-ko)를 사용하세요.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. CompactUseType

매개변수를 변환하고, 항목을 가져오고, 필터 type/hue/Ignore/distance/Z를 적용합니다.

하나의 serial를 선택하고 UseObject를 호출합니다. Find*가 채워지지 않습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactUseType`.

#### 2. EnumerateUseTypeItems

ground에 대해 GetWorldItems를 사용하거나 재생 보호 기능을 사용하여 루트 및 중첩 항목의 GetContent를 우회합니다.

클라이언트 데이터만; contents는 누락된 항목을 요청하지 않습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `EnumerateUseTypeItems`.

#### 3. ResolveUseTypeWorldHeight

ContainerOf를 외부 컨테이너 또는 mobile로 올라가서 자신의 세계 Z를 읽습니다.

공통 루트는 호출마다 캐시됩니다. 루프와 너무 깊은 체인은 허용되지 않습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ResolveUseTypeWorldHeight`.

#### 4. UseType

일반 호환 형식 Any/Any는 backpack에서 FindType의 첫 번째 결과를 적용합니다.

serial/0를 반환하고 Find*를 업데이트합니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `UseType`.

예제에서는 간결한 형식의 정확한 숫자 인수를 사용합니다. 아이템을 선택하는 것과 게임 효과를 확인하는 것은 서로 다른 단계입니다.


## 예제

### 배낭에 있는 치유 물약을 사용하세요

```vb
SUB Main()
    IF NOT UO.Connected() OrElse UO.Dead() THEN
        RETURN
    END IF
    # 유일한 매개변수는 type입니다. 어떤 색상이든 루트는 백팩입니다.
    VAR used = UO.UseType(0x0F0C)
    IF used = 0 THEN
        UO.Print("No matching healing potion in the loaded backpack")
    ELSE
        # used — 회복된 체력량이 아닌, 사용한 아이템의 ID입니다.
        UO.Print("Potion use requested; check health and the game message")
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 0x0F0C는 표준 유형의 치유 물약의 예입니다. 서버는 캐릭터 상태, 지연 시간 또는 자체 규칙으로 인해 해당 작업을 거부할 수 있습니다. 색상 및 범위는 별도로 지정되지 않습니다. defaults가 적용됩니다.

### 두 셀 내 지상에서 가장 가까운 배낭을 엽니다.

```vb
SUB Main()
    # type, hue, ground, radius, nearest, maxZ.
    VAR bag = UO.UseType(0x0E75, -1, ground, 2, TRUE, 4)
    IF bag <> 0 THEN
        UO.AddObject("nearby_bag", bag)
    ELSE
        UO.Print("No suitable ground backpack within the selected bounds")
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 0x0E75 - type 배낭, -1 - 모든 hue, ground - 세계 개체. 2 - 셀 X/Y, TRUE - 가장 가까운 셀, 4 - 차이 Z. bag - ID를 반환합니다. 콘텐츠에 대한 액세스는 서버에 의해 결정됩니다. 팀은 배낭을 줍지 않습니다.

### 미리 선택된 컨테이너의 아이템 사용

```vb
FUNCTION UseFromNamedSupply(itemType)
    VAR source = ASC(UO.GetSerial("supply"), 0)
    IF source = 0 OrElse NOT UO.Exists(source) THEN
        RETURN 0
    END IF
    # 내용물을 적재하려면 용기를 미리 개봉해야 합니다.
    # 0 - 정확한 hue, 2 - 반경, FALSE - 정렬 없음, 16 - 공차 Z.
    RETURN UO.UseType(itemType, 0, source, 2, FALSE, 16)
END FUNCTION

SUB Main()
    # 시작하기 전에 원하는 컨테이너를 선택하고 게임에서 엽니다.
    VAR source = ASC(UO.GetSerial("lasttarget"), 0)
    IF source = 0 OrElse NOT UO.Exists(source) THEN
        RETURN
    END IF
    UO.AddObject("supply", source)
    VAR used = UseFromNamedSupply(0x0F0C)
    IF used = 0 THEN
        UO.Print("Supply item was not found with these filters")
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- itemType - graphic 사물, source - 별도의 serial 컨테이너입니다. 도우미는 UseType와 동일한 serial/0를 반환합니다. 발견된 아이템이라도 서버에 의해 다른 사람이나 원격 컨테이너에서 사용되는 것이 금지될 수 있습니다.

---

[ru](API-UO-UseType) · [en](API-UO-UseType-en) · [uk](API-UO-UseType-uk) · [de](API-UO-UseType-de) · [fr](API-UO-UseType-fr) · [it](API-UO-UseType-it) · [es](API-UO-UseType-es) · [zh-tw](API-UO-UseType-zh-tw) · [ja](API-UO-UseType-ja) · [ko](API-UO-UseType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
