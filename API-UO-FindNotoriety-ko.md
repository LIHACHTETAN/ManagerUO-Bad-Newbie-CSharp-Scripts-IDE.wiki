# UO.FindNotoriety

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

다른 mobile, 하나의 body/type 및 허용된 notoriety를 찾습니다. 올바른 태도를 지닌 특정 성격이 필요할 때 적합합니다. 고급 모양을 사용하면 반경, 높이 및 hue를 제한할 수 있습니다. 이것은 공격이 아닌 개체 선택일 뿐입니다.

## 정확한 구문

```text
UO.FindNotoriety(type:Any, notoriety:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any, maxZ:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any, maxZ:Any, color:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any, maxZ:Any, color:Any, container:Any) -> Any
```

## 매개변수

- `type` — 하나의 숫자 본문 graphic 또는 hex-문자열; 착용한 아이템의 serial도 아니고 type도 아니고 배열도 아닙니다. 0x0190(400) - 남성 인간, 0x0191(401) - 여성 인간; 이들은 다른 정밀 필터입니다. 두 개의 body에는 별도의 호출이 필요하거나 마스크가 있는 GetMobiles가 필요합니다. -1 또는 0xFFFF - 모든 신체.
- `notoriety` — 서버로부터 받은 캐릭터 관계 상태 : 0 - 알 수 없음, 1 - Innocent, 2 - Ally, 3 - Gray, 4 - Criminal, 5 - Enemy, 6 - Murderer, 7 - Invulnerable. 숫자는 하나의 상태를 의미합니다. "5|6" 또는 숫자 배열 - 위 항목 중 하나입니다. 옷의 색깔이나 수업의 색깔이 아닙니다. 음수(일반적으로 -1), 0xFFFF, "any", 빈 문자열 또는 빈 배열은 이 필터를 별도로 비활성화합니다. 유효한 숫자가 없는 잘못된 문자열은 누구도 찾을 수 없습니다. 상태 순서에 따라 우선순위가 설정되지 않습니다. 5 필터는 Enemy를 선택하고 NPC/몬스터를 자동으로 선택하지 않습니다. 실제 값은 서버에 따라 다릅니다. 여러 값은 OR(숫자 5, 문자열 "5|6" 또는 숫자/숫자 문자열의 평면 배열)로 결합됩니다. 평면 배열과 개별 인수를 혼합할 수 있습니다. 값의 순서는 우선순위를 부여하지 않습니다. 숫자가 아닌 토큰은 제외됩니다. 완전히 잘못된 마스크는 아무것도 찾지 못합니다. 중첩 배열은 숫자가 아니며 잘못된 요소로 무시됩니다. 다차원 마스크는 지원되지 않습니다. 두 인수 숫자 형식의 특징: 음수 코드만 필터를 비활성화하고 숫자 0xFFFF는 리터럴 코드로 간주되며 일반적으로 누구도 찾지 않습니다.
- `distance` — 포함된 셀의 수평 반경: 5는 거리 0..5를 허용합니다. 거리는 max(abs(dx),abs(dy))이므로 인접한 대각선도 1입니다. 기본적으로 또는 숫자가 음수인 경우 무제한 검색 대신 UO.FindDistance()가 사용됩니다. 0는 동일한 셀 X/Y를 떠납니다. 경로의 길이가 아닙니다. 장애물과 바닥은 이 매개변수로 확인되지 않습니다.
- `nearest` — FALSE/0 기본값: 세계 목록 순서에서 첫 번째 일치, 가장 가깝거나 더 작은 ID가 보장되지 않습니다. TRUE/1: 가장 가깝고 같을 경우 더 작은 serial.
- `maxZ` — Z 월드 단위로 최대 abs(Z 대상 - 캐릭터의 Z)를 포함합니다. 이것은 층수나 셀 X/Y의 수가 아닙니다. Z 플레이어 10가 있는 maxZ=4는 Z가 6..14를 대상으로 할 수 있도록 허용합니다. 0에는 정확히 동일한 높이가 필요합니다. 기본적으로/음수의 경우 UO.FindVertical()가 사용됩니다. 계단에서는 Z와 동일하게 원하는 대상을 제거할 수 있습니다. Z의 작은 차이도 바닥의 접근성을 입증하지 못합니다.
- `color` — mobile 자체의 Hue: Integer 또는 숫자/hex 문자열. 음수(기본적으로 -1) 및 0xFFFF - 모든 hue; 0는 정확하게 hue 0이며 어떤 값도 아닙니다. notoriety 스트립의 색상이나 의류의 색상이 아닙니다. 이 파라미터는 착용 중인 아이템의 색상을 확인하지 않습니다.
- `container` — 기본적으로 없음: world. 지정된 경우 ground/"ground"/UO.Ground(), 숫자 0/1 및 -1/"my"는 이 특정 명령에서 호환되는 세계 지정으로 허용됩니다. 명시적인 serial 컨테이너 또는 "backpack"는 0를 반환합니다. 컨테이너 내부에는 mobiles가 없습니다. 사물 검색을 추가하지 않습니다.

## 반환값

선택된 mobile 또는 0 중 Integer - serial(적합한 것이 없는 경우) 이는 graphic/type가 아닌 ID, 발견된 객체 수 또는 TRUE/FALSE입니다. IF found <> 0 THEN, found = TRUE가 아닙니다. 일단 발견되면 ID는 UO.AddObject, UO.Attack 또는 UO.Follow로 전달될 수 있지만 각 게임 작업은 별도로 호출됩니다.

## 동작

- 검색에서는 클라이언트가 이미 다운로드한 mobiles만 읽습니다. 파기된 기록과 Ignore는 제외됩니다. 호출 자체는 target를 열지 않으며, 공격하지도 않고, 대상으로 이동하지도 않으며, 서버에 원격 개체를 요청하지도 않습니다.
- 거리는 경로 길이가 아닌 기하학적 max(abs(dx),abs(dy))입니다. 근접성이 있다고 해서 벽이 없거나 다른 층에 대한 접근성이 보장되는 것은 아닙니다. 반품 시 상태가 변경될 수 있습니다.
- 생명, 스텔스, 시야는 자동으로 확인되지 않습니다. 중요하다면 aliveOnly/visibleOnly와 함께 GetMobiles를 사용하거나 자체 검사를 사용하세요. 서버의 Enemy 상태로 인해 NPC가 적합하지 않습니다.
- 2에서 7 인수까지. maxZ를 전송하려면 이전 distance 및 nearest를 지정해야 합니다. 이 명령에서 여러 notoriety의 경우 두 번째 인수에 단일 "5|6" 마스크 또는 플랫 배열을 사용합니다. 세 번째 인수는 두 번째 상태가 아닌 distance입니다.
- 형식의 중요한 차이점은 두 개의 NUMERIC 인수 notoriety가 bridge.FindNotoriety를 호출하고 이전 FindItem/FindCount/GetFoundItems를 재설정하고 모든 일치 항목을 기록한다는 것입니다. 두 개의 STRING/ARAY 인수와 3..7 인수가 있는 모든 양식은 이전 Find* 필드를 유지하면서 ID만 반환합니다. 확장 쿼리의 결과로 FindCount를 읽지 마십시오.
- 모든 형식에서는 self 및 Ignore가 제외되며 Z 제한을 사용합니다. 실시간/가시적 필터가 있으며 시야가 확보되지 않습니다. 일치하는 항목이 0를 반환하지 않습니다. 읽을 수 없는 type/distance/maxZ/color로 인해 변환 오류가 발생합니다.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. RegisterCompactSearchApi

정확한 인수 수와 매개변수 이름을 기록합니다.

옵션은 비슷한 이름을 가진 다른 명령에 대한 옵션이 되지 않습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterCompactSearchApi`.

#### 2. CompactFindNotoriety

요청 마스크와 제약 조건을 준비합니다.

처음으로 일치하는 serial 또는 Integer 0를 반환합니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactFindNotoriety`.

#### 3. ParseIntMask

스칼라 및 플랫 마스크 요소를 정수 세트로 변환합니다.

완전히 잘못된 마스크는 일치하지 않는 마커를 받습니다. 중첩된 배열은 0가 되지 않습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseIntMask`.

#### 4. FindNotoriety

두 개의 숫자 인수의 경우 notoriety는 Find*를 재설정하고 일치하는 모든 mobiles를 등록합니다.

발견된 첫 번째 ID를 반환합니다. FindDistance 및 FindVertical를 고려합니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindNotoriety`.

#### 5. FindFilteredMobileSerial

notoriety 문자열/배열 또는 확장 형식은 FilterMobiles 및 선택적 데이터 정렬을 사용합니다.

전체 Find* 결과를 변경하지 않고 ID/0를 반환합니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindFilteredMobileSerial`.

예제에서는 미리 만들어진 프로시저와 완전한 사용자 정의 기능을 보여줍니다. 내부 C# 메소드는 BASIC와 별도로 호출되지 않습니다.


## 예제

### 평판 Enemy를 가진 남성과 여성을 계산

```vb
SUB Main()
    # 숫자 notoriety=5: 호출할 때마다 Find*가 다시 채워집니다.
    VAR man = UO.FindNotoriety(0x0190, 5)
    VAR menCount = UO.FindCount()
    # 두 번째 검색 전에 첫 번째 수량을 저장합니다.
    VAR woman = UO.FindNotoriety(0x0191, 5)
    VAR womenCount = UO.FindCount()
    UO.Print("Male humans: " + CStr(menCount))
    UO.Print("Female humans: " + CStr(womenCount))
    UO.Print("Total humans: " + CStr(menCount + womenCount))
END SUB
```

**매개변수 및 실행 설명:**

- 0x0190(400)는 남성 인체이고, 0x0191(401)는 여성 인체입니다. 5-Enemy. 각 전화는 하나의 body에 의해 응답됩니다. 0x0190|0x0191 문자열은 이 위치에서 지원되지 않습니다. 현재 FindDistance/FindVertical가 사용됩니다.
- 두 번째 호출 이후 FindItem/FindCount/GetFoundItems는 여성의 신체만을 나타냅니다. 첫 번째 수량은 menCount에 저장됩니다. 반품된 man/woman - 수량이 아닌 첫 번째 serial 또는 0입니다. 이러한 몸체를 가진 NPC도 결과에 포함될 수 있습니다. 이 두 body에는 유령과 기타 종족이 포함되지 않습니다.

### 두 가지 높이 제한 상태 중 더 가깝습니다.

```vb
SUB Main()
    # 모든 body; Enemy/Murderer; 반경 12; 가장 가까운; |dZ|<=4.
    VAR found = UO.FindNotoriety(-1, "5|6", 12, TRUE, 4, -1, ground)
    IF found <> 0 THEN
        UO.AddObject("near_enemy", found)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 첫 번째 매개변수의 -1는 임의의 몸체입니다. 여섯 번째 -1-모든 hue. ground - 평화. 이 양식 이후에는 FindCount가 업데이트되지 않았습니다. found를 사용하세요.

### 두 번째 매개변수의 상태 배열

```vb
SUB Main()
    DIM allowed[1]
    allowed[0] = 5
    allowed[1] = 6
    VAR found = UO.FindNotoriety(0x0191, allowed)
    # 이 옵션은 ID를 반환하지만 일반 세트 Find*를 대체하지는 않습니다.
    IF found <> 0 THEN
        UO.AddObject("allowed_mobile", found)
        UO.Print("Selected ID: " + CStr(found))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 배열에는 두 개의 코드가 포함되어 있습니다. 누락된 꼬리 인수는 현재 반경/Z, nearest=FALSE 및 모든 hue를 의미합니다. 이것은 UO.FindNotoriety(type,5,6) 항목이 아닙니다. 여기서 6는 반경입니다.

---

[ru](API-UO-FindNotoriety) · [en](API-UO-FindNotoriety-en) · [uk](API-UO-FindNotoriety-uk) · [de](API-UO-FindNotoriety-de) · [fr](API-UO-FindNotoriety-fr) · [it](API-UO-FindNotoriety-it) · [es](API-UO-FindNotoriety-es) · [zh-tw](API-UO-FindNotoriety-zh-tw) · [ja](API-UO-FindNotoriety-ja) · [ko](API-UO-FindNotoriety-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
