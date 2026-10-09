# UO.FindMobile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

결합 문자열 필터를 사용하여 가장 가까운 로드된 캐릭터/생물을 찾습니다. 플레이어 자신은 제외됩니다.

## 정확한 구문

```text
UO.FindMobile() -> Integer
UO.FindMobile(stateFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any, verticalFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any, verticalFilter:Any, directionFilter:Any, kindFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any, verticalFilter:Any, directionOrKind:Any) -> Integer
```

## 매개변수

- `stateFilter` — 보통 all / alive / dead; 선택 과목. 구현의 모든 인수는 필터 문자열이므로 하나의 인수에 여러 단어를 결합하는 것이 허용됩니다.
- `rangeFilter` — 일반적으로 all / near (0..4) / medium (5..9) / far (10에서 전체 반경까지). 이 위치에서는 숫자 반경이 허용되지 않습니다. 일반 제한은 UO.FindDistance(value)를 통해 변경됩니다.
- `verticalFilter` — all / above / below. above: candidate.Z > self.Z, below: candidate.Z < self.Z. 이것은 바닥이나 수치 공차 Z가 아닙니다.
- `directionOrKind` — 4개의 인수가 있는 형식의 네 번째 위치: all, north/south/east/west 또는 human/npc/mob. 복합 문자열일 수 있습니다.
- `directionFilter` — 5개의 인수가 있는 형식의 네 번째 위치: all 또는 비교 X/Y north/south/east/west. 이는 보는 방향이 아닌 self를 기준으로 한 위치입니다.
- `kindFilter` — 다섯 번째 위치: all / human / npc / mob. human에는 남성 및 여성 신체가 포함됩니다. 0x0190 - 남성 인간, 0x0191 - 여성 인간, 표준 엘프/가고일 및 유령 신체가 포함됩니다. 전체 목록: [human](API-human). npc - IsNpc 및 human; mob - IsNpc 및 human가 아닙니다. monster 및 female라는 단어는 허용되지 않습니다.

## 반환값

Integer: 하나의 mobile 중 serial이거나 일치하는 항목이 없는 경우 0입니다. 이것은 수량도 아니고 배열도 아니고 type도 아니고 Boolean도 아닙니다. found <> 0를 확인하면 결과가 있음을 의미합니다. 비교 found = TRUE는 ​​ID를 1와 비교하지만 여기서는 올바르지 않습니다.

## 동작

- UO.FindMobile: 0 ~ 5 인수에 적용됩니다. 누락된 꼬리 인수는 all입니다. 각 인수에는 공백, 탭, 쉼표, 세미콜론, |로 구분된 한 단어 또는 여러 단어가 포함될 수 있습니다. 또는 +. 모든 조건은 AND를 통해 결합됩니다. 기호 | 여기서는 OR를 의미하지 않습니다.
- 검색에서는 로드된 mobiles만 보고 self는 제외하며 거리를 max(1, UO.FindDistance())로 제한합니다. 거리는 max(abs(dx), abs(dy)) 규칙에 따라 측정됩니다. 대각선 정사각형은 1로 계산됩니다. 움직이는 물체의 경우 거리는 단계 대기열을 고려할 수 있으며 X/Y/Z 비교는 현재 좌표를 읽습니다.
- 적합한 것 중에서 가장 가까운 것이 선택됩니다. 동일한 거리에서 - 더 작은 serial. true/false, 개수 또는 배열이 아닌 Integer serial 또는 0를 반환합니다.
- UO.FindMobile는 FindItem/FindCount/GetFoundItems를 변경하지 않으며 Ignore 및 UO.FindVertical를 적용하지 않으며 가시성, 통행성 또는 시선을 확인하지 않습니다. 이동하지 않으며 target를 선택하거나 원격 개체를 로드하지 않습니다.
- 숫자 반경/Z/방향, 단어 monster, northeast, northwest, southeast, southwest는 필터가 아닙니다. 후보자 확인 시 알 수 없는 단어로 인해 오류가 발생합니다. 후보자가 없을 경우 이 섹션은 실행되지 않을 수 있습니다. 대각선 영역의 경우 north east 등을 결합합니다. 수치 검증을 위해서는 발견된 객체의 속성이나 UO.GetMobiles()를 사용하세요.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. AddFilterValue

괄호 없이 bare 이름을 읽는 것을 등록합니다.

이름을 소문자로 쓴 String를 반환합니다. 이는 실행할 프로시저가 아니라 선택기 문자열입니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `AddFilterValue`.

#### 2. FindMobile

all 값으로 누락된 인수를 완성합니다. mobiles 목록을 가져오고 self 및 FindDistance를 좌표합니다.

수평 경계 너머의 self 및 후보를 제거합니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindMobile`.

#### 3. ExpandMobileFilters

지원되는 구분 기호를 사용하여 문자열을 분할합니다.

빈 문자열은 all로 대체됩니다. 하나의 후보자를 테스트하기 위해 일련의 단어를 반환합니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExpandMobileFilters`.

#### 4. MatchesMobileFilters

상태, 거리, Z, X/Y 및 체형을 확인합니다.

각 후보자는 모든 단어를 만족해야 합니다. above/below는 높이를 엄격하게 비교하며, near/medium/far에는 고정된 경계가 있습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `MatchesMobileFilters`.

#### 5. FindMobile

FindMobile는 거리 기준으로 표준 정렬 LINQ를 사용하고 serial 기준으로 ThenBy를 사용합니다.

FirstOrDefault는 첫 번째 serial를 가져옵니다. 빈 샘플은 Integer 0를 제공합니다. 이는 BASIC 명령이 아닌 표준 C# 작업입니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindMobile`.

검색 순서는 아래의 전체 FindAndDescribe 도우미에서 볼 수 있습니다. 이는 모든 내부 메소드에 대한 액세스를 약속하는 것이 아니라 실제 명령을 둘러싼 사용자 정의 래퍼입니다.


## 예제

### 검색 및 결과 확인

```vb
SUB Main()
    # 객체의 높이는 캐릭터의 Z보다 엄격하게 큽니다. Z와 동일하면 적합하지 않습니다.
    VAR found = UO.FindMobile(all, all, above)
    IF found = 0 THEN
        UO.Print("No matching mobile")
        RETURN
    END IF
    # found는 graphic/type가 아닌 ID이며 부울 값도 아닙니다.
    UO.Print("ID: " + CStr(found) + " | Name: " + UO.GetName(found))
    UO.Print("Z: " + CStr(UO.GetZ(found)) + " | Self Z: " + CStr(UO.GetZ(self)))
END SUB
```

**매개변수 및 실행 설명:**

- all, all, above에 의해 전송됨: 물체의 높이는 캐릭터의 Z보다 엄격하게 큽니다. Z와 동일하면 적합하지 않습니다.
- 0는 속성을 읽기 전에 처리됩니다. Print는 ID, 이름 및 높이를 표시합니다. 게임 작업이 실행되지 않습니다.

### 조건을 시간 반경과 결합

```vb
SUB Main()
    # FindMobile에 공통되는 반경; 스크립트 설정을 저장합니다.
    VAR previous = UO.FindDistance()
    TRY
        UO.FindDistance(18)
        VAR found = UO.FindMobile(alive, near, all, all, mob)
        IF found <> 0 THEN
            UO.Print("Match: " + CStr(found))
            UO.Print("Distance: " + CStr(UO.GetDistance(found)))
        ELSE
            UO.Print("No match in the loaded area")
        END IF
    FINALLY
        UO.FindDistance(previous)
    END TRY
END SUB
```

**매개변수 및 실행 설명:**

- 18 - 외부 제한; alive, near, all, all, mob는 동시 조건을 설정합니다. near는 10부터 4, medium - 5..9, far -까지의 범위를 유지합니다.
- Finally는 정상 완료 또는 처리된 오류 시 이전 반경을 반환합니다. 스크립트는 월드 로딩을 ​​확장하지 않습니다.

### 복합 필터를 위한 완벽한 기능

```vb
SUB Main()
    # 공간은 AND를 통해 조건을 결합합니다.
    VAR id = FindAndDescribe("north east")
    UO.Print("Returned ID: " + CStr(id))
END SUB

FUNCTION FindAndDescribe(filters)
    # filters는 문자열입니다(예: "north east").
    VAR id = UO.FindMobile(filters)
    IF id = 0 THEN
        UO.Print("Nothing matched: " + filters)
        RETURN 0
    END IF
    UO.Print(UO.GetName(id) + " | " + CStr(id))
    RETURN id
END FUNCTION
```

**매개변수 및 실행 설명:**

- "north east" 문자열이 helper로 전송됩니다. 이는 하나의 요청에 대한 여러 조건이며 서로 다른 목표에 대한 순차적 검색이 아닙니다.
- FindAndDescribe 전체가 선언되었습니다. target 또는 문자를 변경하지 않고 ID/0를 반환합니다.

### 생물을 찾아 정확한 거리를 별도로 확인하세요

```vb
SUB Main()
    # 이 챌린지는 가장 가까운 살아있는 비인간 NPC를 검색합니다.
    VAR found = UO.FindMobile(alive, all, all, all, mob)
    IF found = 0 THEN
        UO.Print("No loaded creature")
        RETURN
    END IF
    # 숫자 2는 문자열 필터 FindMobile가 아니라 조건 BASIC입니다.
    IF UO.GetDistance(found) <= 2 THEN
        UO.Print("Creature within two tiles: " + CStr(found))
    ELSE
        UO.Print("Nearest creature is farther away")
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- alive/all/all/all/mob - 5개의 지원 위치. 가장 가까운 결과를 얻은 후 거리 2를 확인합니다.
- 이러한 스크립트는 생물의 경로를 확인하지 않으며 움직이지 않습니다.

---

[ru](API-UO-FindMobile) · [en](API-UO-FindMobile-en) · [uk](API-UO-FindMobile-uk) · [de](API-UO-FindMobile-de) · [fr](API-UO-FindMobile-fr) · [it](API-UO-FindMobile-it) · [es](API-UO-FindMobile-es) · [zh-tw](API-UO-FindMobile-zh-tw) · [ja](API-UO-FindMobile-ja) · [ko](API-UO-FindMobile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
