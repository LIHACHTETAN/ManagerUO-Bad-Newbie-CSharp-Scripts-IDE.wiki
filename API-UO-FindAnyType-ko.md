# UO.FindAnyType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

주어진 graphic 몸체 중 하나를 사용하여 가장 가까운 로드된 mobile를 찾습니다. 특정 유형의 생물을 검색하는 데 사용됩니다. 이 팀은 상자나 땅에 있는 아이템을 찾지 않습니다. 아이템을 찾으려면 FindType/FindList가 필요합니다.

## 정확한 구문

```text
UO.FindAnyType(distance:Any, type:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any, type29:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any, type29:Any, type30:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any, type29:Any, type30:Any, type31:Any) -> Integer
```

## 매개변수

- `distance` — 포함된 셀의 수평 반경: 5는 거리 0..5를 허용합니다. 거리는 max(abs(dx),abs(dy))이므로 인접한 대각선도 1입니다. 기본적으로 또는 숫자가 음수인 경우 무제한 검색 대신 UO.FindDistance()가 사용됩니다. 0는 동일한 셀 X/Y를 떠납니다. 경로의 길이가 아닙니다. 장애물과 바닥은 이 매개변수로 확인되지 않습니다.
- `type` — Graphic 본체 mobile, serial 및 graphic 품목이 아닙니다. 숫자 0..65534 또는 hex 문자열(예: 0x003B) 여러 값은 OR(숫자 5, 문자열 "5|6" 또는 숫자/숫자 문자열의 평면 배열)로 결합됩니다. 평면 배열과 개별 인수를 혼합할 수 있습니다. 값의 순서는 우선순위를 부여하지 않습니다. 숫자가 아닌 토큰은 제외됩니다. 완전히 잘못된 마스크는 아무것도 찾지 못합니다. 중첩 배열은 숫자가 아니며 잘못된 요소로 무시됩니다. 다차원 마스크는 지원되지 않습니다.
- `type2` — 옵션 추가 마스크 type; type와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `type3` — 옵션 추가 마스크 type; type와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `type4` — 옵션 추가 마스크 type; type와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `type5` — 옵션 추가 마스크 type; type와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `type6` — 옵션 추가 마스크 type; type와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `type7` — 옵션 추가 마스크 type; type와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `type8` — 옵션 추가 마스크 type; type와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `type9` — 옵션 추가 마스크 type; type와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `type10` — 옵션 추가 마스크 type; type와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `type11` — 옵션 추가 마스크 type; type와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `type12` — 옵션 추가 마스크 type; type와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `type13` — 옵션 추가 마스크 type; type와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `type14` — 옵션 추가 마스크 type; type와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `type15` — 옵션 추가 마스크 type; type와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `type16` — 옵션 추가 마스크 type; type와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `type17` — 옵션 추가 마스크 type; type와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `type18` — 옵션 추가 마스크 type; type와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `type19` — 옵션 추가 마스크 type; type와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `type20` — 옵션 추가 마스크 type; type와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `type21` — 옵션 추가 마스크 type; type와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `type22` — 옵션 추가 마스크 type; type와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `type23` — 옵션 추가 마스크 type; type와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `type24` — 옵션 추가 마스크 type; type와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `type25` — 옵션 추가 마스크 type; type와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `type26` — 옵션 추가 마스크 type; type와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `type27` — 옵션 추가 마스크 type; type와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `type28` — 옵션 추가 마스크 type; type와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `type29` — 옵션 추가 마스크 type; type와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `type30` — 옵션 추가 마스크 type; type와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.
- `type31` — 옵션 추가 마스크 type; type와 같은 모양. OR를 통해 이전 것들과 결합되며, 별도의 반경, hue, Z 또는 우선 순위를 설정하지 않습니다.

## 반환값

선택된 mobile 또는 0 중 Integer - serial(적합한 것이 없는 경우) 이는 graphic/type가 아닌 ID, 발견된 객체 수 또는 TRUE/FALSE입니다. IF found <> 0 THEN, found = TRUE가 아닙니다. 일단 발견되면 ID는 UO.AddObject, UO.Attack 또는 UO.Follow로 전달될 수 있지만 각 게임 작업은 별도로 호출됩니다.

## 동작

- 검색에서는 클라이언트가 이미 다운로드한 mobiles만 읽습니다. 파기된 기록과 Ignore는 제외됩니다. 호출 자체는 target를 열지 않으며, 공격하지도 않고, 대상으로 이동하지도 않으며, 서버에 원격 개체를 요청하지도 않습니다.
- 거리는 경로 길이가 아닌 기하학적 max(abs(dx),abs(dy))입니다. 근접성이 있다고 해서 벽이 없거나 다른 층에 대한 접근성이 보장되는 것은 아닙니다. 반품 시 상태가 변경될 수 있습니다.
- 생명, 스텔스, 시야는 자동으로 확인되지 않습니다. 중요하다면 aliveOnly/visibleOnly와 함께 GetMobiles를 사용하거나 자체 검사를 사용하세요. 서버의 Enemy 상태로 인해 NPC가 적합하지 않습니다.
- FindItem, FindCount 또는 GetFoundItems를 변경하지 않습니다. 이러한 필드에는 이전 다른 명령의 결과가 포함될 수 있습니다. 반환된 ID를 직접 사용하세요.
- 2에서 32 인수: distance 및 31에서 type를 마스크합니다. 평면 배열을 사용하면 더 많은 값을 전달할 수 있습니다. type 이후의 각 후속 값은 여전히 ​​hue 또는 notoriety가 아닌 body/type입니다.
- 이 팀에는 Z, notoriety, 플레이어 종족 또는 의상 클래스 필터가 없습니다. Self는 제외되지 않습니다. 자신의 graphic가 마스크에 포함되어 있고 self가 Ignore에 없으면 0 거리에서 자신의 serial를 얻을 수 있습니다.
- 가장 가까운 것을 선택합니다. 더 작은 serial에서는 동일한 거리가 허용됩니다. -1/any/0xFFFF/구체적인 유형이 없는 빈 마스크는 0를 제공합니다. 이 명령에는 명시적인 type가 하나 이상 필요합니다. 특정 type에 가까운 wildcard는 무시됩니다.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. RegisterCompactSearchApi

정확한 인수 수와 매개변수 이름을 기록합니다.

옵션은 비슷한 이름을 가진 다른 명령에 대한 옵션이 되지 않습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterCompactSearchApi`.

#### 2. FindAnyType

요청 마스크와 제약 조건을 준비합니다.

처음으로 일치하는 serial 또는 Integer 0를 반환합니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindAnyType`.

#### 3. ParseIntMask

스칼라 및 플랫 마스크 요소를 정수 세트로 변환합니다.

완전히 잘못된 마스크는 일치하지 않는 마커를 받습니다. 중첩된 배열은 0가 되지 않습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseIntMask`.

#### 4. CombineMask

개별 플랫 마스크를 단일 값 배열로 확장합니다.

body/hue 쌍을 만들지 않습니다. 인수 수는 등록에 따라 제한됩니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CombineMask`.

#### 5. GetMobiles

self를 포함하여 로드되고 삭제되지 않은 mobiles의 serial를 반환합니다.

FindAnyType는 Ignore, 반경 및 graphic를 확인한 다음 거리 및 serial를 기준으로 정렬합니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetMobiles`.

예제에서는 미리 만들어진 프로시저와 완전한 사용자 정의 기능을 보여줍니다. 내부 C# 메소드는 BASIC와 별도로 호출되지 않습니다.


## 예제

### 원하는 유형의 가장 가까운 생물을 저장하십시오

```vb
SUB Main()
    # 서버의 생명체 본체에서 0x003B를 graphic로 교체하세요.
    VAR creature = UO.FindAnyType(10, 0x003B)
    IF creature <> 0 THEN
        UO.AddObject("creature", creature)
        UO.Print("Distance: " + CStr(UO.GetDistance(creature)))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 0x003B - ID가 아닌 body입니다. 발견된 특정 mobile의 creature - ID를 반환합니다. 팀은 Z, 건강 또는 공격성을 확인하지 않습니다.

### 뷰 배열 및 추가 뷰

```vb
SUB Main()
    DIM bodies[0]
    bodies[0] = 0x003B
    VAR creature = UO.FindAnyType(18, bodies, 0x000C)
    # 나중에 마스크가 변경되면 자신의 ID로부터 보호하세요.
    IF creature <> 0 AndAlso creature <> ASC(UO.GetSerial("self"), 0) THEN
        UO.AddObject("observed_creature", creature)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- bodies와 별도의 0x000C가 결합됩니다. self가 발견되면 이 예에서는 해당 작업을 건너뜁니다. 그는 다음 후보자를 찾고 있지 않습니다. 쿼리 자체에서 self를 제외하려면 해당 GetMobiles 필터를 사용하세요.

### 가장 가까운 원하는 뷰까지의 거리를 반환합니다.

```vb
SUB Main()
    VAR distance = DistanceToBody(0x003B, 8)
    # -1는 여기서 도우미이지 FindAnyType의 반환이 아닙니다.
    IF distance >= 0 AndAlso distance <= 3 THEN
        UO.Print("Creature is within three cells")
    END IF
END SUB

FUNCTION DistanceToBody(body, radius)
    VAR found = UO.FindAnyType(radius, body)
    IF found = 0 THEN
        RETURN -1
    END IF
    RETURN UO.GetDistance(found)
END FUNCTION
```

**매개변수 및 실행 설명:**

- body - graphic, radius - 검색 제한 X/Y. 어시스턴트는 거리 또는 자체 코드 -1를 반환합니다. UO.FindAnyType 자체는 serial 또는 0를 반환합니다.

---

[ru](API-UO-FindAnyType) · [en](API-UO-FindAnyType-en) · [uk](API-UO-FindAnyType-uk) · [de](API-UO-FindAnyType-de) · [fr](API-UO-FindAnyType-fr) · [it](API-UO-FindAnyType-it) · [es](API-UO-FindAnyType-es) · [zh-tw](API-UO-FindAnyType-zh-tw) · [ja](API-UO-FindAnyType-ja) · [ko](API-UO-FindAnyType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
