# UO.GetMobiles

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

일치하는 로드된 문자/NPC의 ID 배열을 가져옵니다. 스크립트가 여러 대상을 확인하거나, 자체 대상을 선택하거나, 환경을 계산하거나, 작업 전에 자체 조건을 추가해야 할 때 필요합니다.

## 정확한 구문

```text
UO.GetMobiles() -> Any
UO.GetMobiles(distance:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any, includeSelf:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any, includeSelf:Any, aliveOnly:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any, includeSelf:Any, aliveOnly:Any, visibleOnly:Any) -> Any
```

## 매개변수

- `distance` — 포함된 셀의 수평 반경: 5는 거리 0..5를 허용합니다. 거리는 max(abs(dx),abs(dy))이므로 인접한 대각선도 1입니다. 기본적으로 또는 숫자가 음수인 경우 무제한 검색 대신 UO.FindDistance()가 사용됩니다. 0는 동일한 셀 X/Y를 떠납니다. 경로의 길이가 아닙니다. 장애물과 바닥은 이 매개변수로 확인되지 않습니다.
- `notoriety` — 서버로부터 받은 캐릭터 관계 상태 : 0 - 알 수 없음, 1 - Innocent, 2 - Ally, 3 - Gray, 4 - Criminal, 5 - Enemy, 6 - Murderer, 7 - Invulnerable. 숫자는 하나의 상태를 의미합니다. "5|6" 또는 숫자 배열 - 위 항목 중 하나입니다. 옷의 색깔이나 수업의 색깔이 아닙니다. 음수(일반적으로 -1), 0xFFFF, "any", 빈 문자열 또는 빈 배열은 이 필터를 별도로 비활성화합니다. 유효한 숫자가 없는 잘못된 문자열은 누구도 찾을 수 없습니다. 상태 순서에 따라 우선순위가 설정되지 않습니다. 5 필터는 Enemy를 선택하고 NPC/몬스터를 자동으로 선택하지 않습니다. 실제 값은 서버에 따라 다릅니다.
- `body` — Graphic 캐릭터의 몸체/NPC, 특정 캐릭터의 ID 및 착용한 갑옷의 type가 아닙니다. 숫자, hex 문자열, "0x0190|0x0191" 문자열 또는 숫자 배열입니다. 0x0190(400) - 인간 남성; 0x0191 (401) - 여성 인간. 마스크는 두 몸을 하나로 묶습니다. 목록에는 다른 종족, 유령 또는 변신이 자동으로 포함되지 않습니다. [표준 몸체 표](API-human). 음수(기본적으로 -1), 0xFFFF, "any", 빈 문자열 또는 빈 배열(별도) - 모든 본문. 유효한 숫자가 없는 알 수 없는 텍스트는 빈 결과를 생성합니다.
- `maxZ` — Z 월드 단위로 최대 abs(Z 대상 - 캐릭터의 Z)를 포함합니다. 이것은 층수나 셀 X/Y의 수가 아닙니다. Z 플레이어 10가 있는 maxZ=4는 Z가 6..14를 대상으로 할 수 있도록 허용합니다. 0에는 정확히 동일한 높이가 필요합니다. 기본적으로/음수의 경우 UO.FindVertical()가 사용됩니다. 계단에서는 Z와 동일하게 원하는 대상을 제거할 수 있습니다. Z의 작은 차이도 바닥의 접근성을 입증하지 못합니다.
- `nearest` — true/1는 가장 가까운 것부터 가장 먼 것까지 배열을 정렬한 다음, 같으면 serial로 정렬합니다. false/0는 기본적으로 클라이언트 순서를 유지합니다. 이는 추가 반경이나 하나의 개체 선택이 아닙니다.
- `includeSelf` — true/1를 사용하면 다른 모든 필터와 Ignore가 허용하는 경우 self를 활성화할 수 있습니다. false/0는 ​​기본적으로 self를 제외합니다. 포함한다고 해서 결과적으로 self의 존재가 보장되는 것은 아닙니다.
- `aliveOnly` — true/1는 IsDead != 0와 함께 mobiles를 제외합니다. false/0는 기본적으로 이 조건을 추가하지 않습니다. HP를 0과 비교하지 않고, 시체 아이템을 검색하지 않으며, 대상이 소환된 후에도 살아남을 것이라고 보장하지 않습니다.
- `visibleOnly` — true/1에는 ClassicUO의 현재 상태에 따라 IsVisible=1가 필요합니다. false/0는 ​​기본적으로 조건을 추가하지 않습니다. 이는 벽/시선 검사가 아닌 클라이언트에 대한 로드된 객체의 가시성입니다. 기하학적 검사를 위해 좌표가 포함된 별도의 UO.CheckLOS가 있습니다. 서버는 여전히 작업을 거부할 수 있습니다.

## 반환값

Array<Integer> - serial mobiles. 빈 배열은 일치하는 항목이 없음을 의미합니다. targets[0] 전에 GetArrayLength를 확인하세요. body/type도 아니고 전체 HP도 아니고 1/0도 아닙니다. 인수가 없는 형식은 여전히 ​​FindDistance/FindVertical/Ignore를 적용하고 self를 제외합니다.

## 동작

- 지역 검색: 이미 다운로드된 mobiles만 해당됩니다. Ignore가 고려됩니다. self는 이를 지원하는 명령에서 명시적인 includeSelf=true를 제외하고 제외됩니다. 컨테이너와 아이템은 mobiles가 아닙니다.
- 조건이 함께 적용됩니다(AND). body/notoriety 내의 유효한 대안은 OR를 통해 결합됩니다. 검색은 FindItem, FindCount 및 GetFoundItems를 변경하지 않습니다.
- body/notoriety에서 유효한 숫자가 있는 마스크는 정확히 다음을 사용합니다. "any|5"는 여전히 이를 5 값으로 제한합니다. 유효한 숫자 옆에 있는 공백/잘못된 요소는 무시됩니다. 제한 없이 -1를 별도로 전송하십시오. 이 규칙을 classMask에 적용하지 마십시오. 알 수 없는 클래스 이름은 전체 목록을 거부합니다.
- 팀은 세계의 영역을 열지 않으며, 목표를 향해 달리지 않으며, 경로의 통과 가능성을 확인하지 않습니다. 선택과 서버 처리 사이에 세상의 상태가 바뀔 수 있습니다.
- true 및 1의 전송은 플래그 false 및 0에도 동일합니다. 0이 아닌 다른 숫자도 true로 변환되지만 8/9는 별도의 모드가 아닙니다. 클리어 true/false를 사용하세요.
- 0..8 위치 인수가 지원됩니다. classMask 및 color는 이 명령에 없습니다. 여기서 인수 AttackNearest의 순서를 이어받지 마십시오.
- 어레이 - 스냅샷 ID. 대상은 나중에 사라질 수 있습니다. 검색과 작업 사이에 대기 시간이 있었는지 Exists를 다시 확인하세요. 그 자체로는 아무것도 공격하지 않습니다.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. CompactGetMobiles

0..8 인수를 구문 분석합니다. nearest의 기본값은 false입니다.

매개변수 classMask 및 color 없이 필터를 전달합니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactGetMobiles`.

#### 2. FilterMobiles

로드된 mobiles를 반복하고 조건을 적용합니다.

경로를 구축하거나 공격을 보내지 않습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FilterMobiles`.

#### 3. CompactGetMobiles

nearest=true가 거리 및 serial를 기준으로 정렬하면 Integer 값의 배열이 생성됩니다.

빈 검색은 길이가 0인 배열을 반환합니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactGetMobiles`.

이는 지도의 전체 인구에 대한 서버측 요청이 아닌 로컬 객체 목록입니다.


## 예제

### 가장 가까운 동맹을 선택하고 다음을 활성화합니다.

```vb
SUB Main()
    VAR radius = 12
    VAR allyStatus = 2    # Ally; 서버에 의해 할당됩니다.
    VAR anyBody = -1
    VAR maxHeight = 8
    VAR nearestFirst = true
    VAR includeMe = false
    VAR livingOnly = true
    VAR visibleOnly = true
    VAR allies = UO.GetMobiles(radius, allyStatus, anyBody, maxHeight, nearestFirst, includeMe, livingOnly, visibleOnly)
    IF GetArrayLength(allies) = 0 THEN
        RETURN
    END IF
    UO.AddObject("leader", allies[0])
    # 거리 Follow=2는 radius=12 검색과 별도의 설정입니다.
    UO.Follow(allies[0], 2, false)
END SUB
```

**매개변수 및 실행 설명:**

- nearestFirst=true는 allies[0]를 가장 가까운 아군으로 만듭니다. Follow에는 배경 걷기가 포함되어 있습니다. UO.Follow(0)가 정지합니다. 아군의 이름/클래스는 이 명령으로 결정되지 않습니다.

### 위험한 대상의 수를 세고 그 수에 따라 조치를 선택하세요.

```vb
SUB Main()
    # 상태 5/6, 반경 5, 모든 본체, Z에서 4까지의 차이, 정렬 없음/self.
    VAR enemies = UO.GetMobiles(5, "5|6", -1, 4, false, false, true, true)
    VAR count = GetArrayLength(enemies)
    IF count = 1 THEN
        UO.Attack(enemies[0])
    ELSEIF count > 1 THEN
        # 대상이 여러 개인 경우 이 시나리오에서는 공격을 시작하지 않습니다.
        UO.Alarm()
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 여기서는 nearest=false가 적절합니다. 카운터가 중요합니다. GetArrayLength는 스택의 항목 수가 아니라 mobiles의 수입니다. Alarm는 저널에 알림을 인쇄합니다.

### 자신을 포함하여 동일한 셀과 높이에 나열

```vb
SUB Main()
    # X/Y 및 Z를 모두 제한한 후 나머지 문자 수를 계산합니다.
    VAR sameCell = UO.GetMobiles(0, -1, "0x0190|0x0191", 0, false, true, true, false)
    VAR i = 0
    VAR others = 0
    WHILE i < GetArrayLength(sameCell)
        IF sameCell[i] <> UO.GetSerial("self") THEN
            others += 1
        END IF
        i += 1
    WEND
    IF others > 0 THEN
        UO.Alarm()
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- distance=0 - 동일 X/Y, maxZ=0 - 동일 Z. body는 graphic 2개로 제한됩니다. includeSelf=true는 self를 허용하지만 여전히 body 및 aliveOnly에 맞아야 합니다. 이 예에서는 동일한 사각형에 있는 다른 문자를 보고합니다.

---

[ru](API-UO-GetMobiles) · [en](API-UO-GetMobiles-en) · [uk](API-UO-GetMobiles-uk) · [de](API-UO-GetMobiles-de) · [fr](API-UO-GetMobiles-fr) · [it](API-UO-GetMobiles-it) · [es](API-UO-GetMobiles-es) · [zh-tw](API-UO-GetMobiles-zh-tw) · [ja](API-UO-GetMobiles-ja) · [ko](API-UO-GetMobiles-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
