# UO.AttackNearest

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

하나의 적합한 전투 대상을 선택하고 이를 공격 처리자에게 전달합니다. 필터는 허용되는 문자를 제한합니다. custom classMask는 장비와 클래스 우선순위를 설정하고, nearest는 클래스 내 선택입니다.

## 정확한 구문

```text
UO.AttackNearest(notoriety:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any, classMask:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any, classMask:Any, aliveOnly:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any, classMask:Any, aliveOnly:Any, visibleOnly:Any) -> Integer
```

## 매개변수

- `notoriety` — 서버로부터 받은 캐릭터 관계 상태 : 0 - 알 수 없음, 1 - Innocent, 2 - Ally, 3 - Gray, 4 - Criminal, 5 - Enemy, 6 - Murderer, 7 - Invulnerable. 숫자는 하나의 상태를 의미합니다. "5|6" 또는 숫자 배열 - 위 항목 중 하나입니다. 옷의 색깔이나 수업의 색깔이 아닙니다. 음수(일반적으로 -1), 0xFFFF, "any", 빈 문자열 또는 빈 배열은 이 필터를 별도로 비활성화합니다. 유효한 숫자가 없는 잘못된 문자열은 누구도 찾을 수 없습니다. 상태 순서에 따라 우선순위가 설정되지 않습니다. 5 필터는 Enemy를 선택하고 NPC/몬스터를 자동으로 선택하지 않습니다. 실제 값은 서버에 따라 다릅니다.
- `distance` — 포함된 셀의 수평 반경: 5는 거리 0..5를 허용합니다. 거리는 max(abs(dx),abs(dy))이므로 인접한 대각선도 1입니다. 기본적으로 또는 숫자가 음수인 경우 무제한 검색 대신 UO.FindDistance()가 사용됩니다. 0는 동일한 셀 X/Y를 떠납니다. 경로의 길이가 아닙니다. 장애물과 바닥은 이 매개변수로 확인되지 않습니다.
- `body` — Graphic 캐릭터의 몸체/NPC, 특정 캐릭터의 ID 및 착용한 갑옷의 type가 아닙니다. 숫자, hex 문자열, "0x0190|0x0191" 문자열 또는 숫자 배열입니다. 0x0190(400) - 인간 남성; 0x0191 (401) - 여성 인간. 마스크는 두 몸을 하나로 묶습니다. 목록에는 다른 종족, 유령 또는 변신이 자동으로 포함되지 않습니다. [표준 몸체 표](API-human). 음수(기본적으로 -1), 0xFFFF, "any", 빈 문자열 또는 빈 배열(별도) - 모든 본문. 유효한 숫자가 없는 알 수 없는 텍스트는 빈 결과를 생성합니다.
- `maxZ` — Z 월드 단위로 최대 abs(Z 대상 - 캐릭터의 Z)를 포함합니다. 이것은 층수나 셀 X/Y의 수가 아닙니다. Z 플레이어 10가 있는 maxZ=4는 Z가 6..14를 대상으로 할 수 있도록 허용합니다. 0에는 정확히 동일한 높이가 필요합니다. 기본적으로/음수의 경우 UO.FindVertical()가 사용됩니다. 계단에서는 Z와 동일하게 원하는 대상을 제거할 수 있습니다. Z의 작은 차이도 바닥의 접근성을 입증하지 못합니다.
- `nearest` — true/1의 기본값은 가장 가까운 일치 문자입니다. 더 작은 serial에 의해 동일한 거리가 허용됩니다. false/0는 클라이언트 목록의 순서대로 첫 번째 적합한 개체를 저장하고 가장 먼 개체를 선택하지 않습니다. classMask를 사용하면 클래스 우선순위가 먼저 적용된 다음 클래스 내 거리가 적용됩니다.
- `color` — mobile 자체의 Hue: Integer 또는 숫자/hex 문자열. 음수(기본적으로 -1) 및 0xFFFF - 모든 hue; 0는 정확하게 hue 0이며 어떤 값도 아닙니다. notoriety 스트립의 색상이나 의류의 색상이 아닙니다. 이 파라미터는 착용 중인 아이템의 색상을 확인하지 않습니다.
- `classMask` — 동일한 스크립트 runtime에서 UO.SetClassMask에 의해 사전 정의된 규칙의 이름입니다. 예를 들어, "DTMH|hunter|spare" - 왼쪽에서 오른쪽으로 우선순위가 지정됩니다. 문자열 배열도 허용됩니다. 모든 이름, 대소문자는 중요하지 않습니다. 줄 구분 기호: |, 쉼표 또는 ;. 목록 내의 알 수 없는 이름/빈 요소는 전체 선택을 선택 취소합니다. 결과 0, 공격 없음. 이는 숫자 비트마스크가 아닙니다. 7는 세 가지 클래스를 의미하지 않습니다. 누락된 인수인 -1, "-1", "any", "all" 또는 빈 문자열은 클래스 필터를 별도로 비활성화합니다. Mage/Tank/Archer는 내장되어 있지 않습니다. 이러한 규칙을 등록하지 않으면 일치하는 항목이 없습니다.
- `aliveOnly` — true/1는 IsDead != 0와 함께 mobiles를 제외합니다. false/0는 기본적으로 이 조건을 추가하지 않습니다. HP를 0과 비교하지 않고, 시체 아이템을 검색하지 않으며, 대상이 소환된 후에도 살아남을 것이라고 보장하지 않습니다.
- `visibleOnly` — true/1에는 ClassicUO의 현재 상태에 따라 IsVisible=1가 필요합니다. false/0는 ​​기본적으로 조건을 추가하지 않습니다. 이는 벽/시선 검사가 아닌 클라이언트에 대한 로드된 객체의 가시성입니다. 기하학적 검사를 위해 좌표가 포함된 별도의 UO.CheckLOS가 있습니다. 서버는 여전히 작업을 거부할 수 있습니다.

## 반환값

선택한 mobile의 Integer - serial 또는 적합한 대상이 없거나 classMask가 유효하지 않은 경우 0입니다. 이것은 1/0 플래그도 아니고, body/type도 아니고, 타격의 거리나 확인도 아닙니다. enemy <> 0를 확인하세요. enemy = true는 ID를 1와 비교하며 여기서는 올바르지 않습니다. ID가 0이 아닌 경우 ClassicUO 처리기는 여전히 Innocent 공격에 대한 확인을 표시할 수 있습니다. 서버가 작업을 거부할 수 있습니다.

## 동작

- 지역 검색: 이미 다운로드된 mobiles만 해당됩니다. Ignore가 고려됩니다. self는 이를 지원하는 명령에서 명시적인 includeSelf=true를 제외하고 제외됩니다. 컨테이너와 아이템은 mobiles가 아닙니다.
- 조건이 함께 적용됩니다(AND). body/notoriety 내의 유효한 대안은 OR를 통해 결합됩니다. 검색은 FindItem, FindCount 및 GetFoundItems를 변경하지 않습니다.
- body/notoriety에서 유효한 숫자가 있는 마스크는 정확히 다음을 사용합니다. "any|5"는 여전히 이를 5 값으로 제한합니다. 유효한 숫자 옆에 있는 공백/잘못된 요소는 무시됩니다. 제한 없이 -1를 별도로 전송하십시오. 이 규칙을 classMask에 적용하지 마십시오. 알 수 없는 클래스 이름은 전체 목록을 거부합니다.
- 팀은 세계의 영역을 열지 않으며, 목표를 향해 달리지 않으며, 경로의 통과 가능성을 확인하지 않습니다. 선택과 서버 처리 사이에 세상의 상태가 바뀔 수 있습니다.
- true 및 1의 전송은 플래그 false 및 0에도 동일합니다. 0이 아닌 다른 숫자도 true로 변환되지만 8/9는 별도의 모드가 아닙니다. 클리어 true/false를 사용하세요.
- 이름은 서버 직업이 아닌 커스텀 라벨입니다. DTMH, my_group 또는 다른 단어로 규칙을 호출할 수 있습니다. 엔진은 서버의 스킬/클래스를 캐릭터 이름으로 결정하지 않습니다.
- required에서 하나의 type 또는 평면 배열은 목록에서 적어도 하나를 의미합니다. 그룹 배열이란 각 그룹에서 최소한 하나의 항목이 필요함을 의미합니다. 예를 들어, [leather, staves]에는 가죽과 지팡이가 필요합니다. 이는 대안 세트이며 나열된 옷장 전체를 착용해야 하는 요구 사항은 아닙니다.
- forbidden에서 장착된 모든 아이템은 required가 완료된 경우에도 이 규칙에서 캐릭터를 제외합니다. 가죽과 금지된 chain는 가죽 규칙을 통과하지 못합니다. 다른 규칙은 계속 테스트됩니다.
- 백팩 21를 제외하고 레이어 1..24에 착용된 로드된 아이템만 고려됩니다. 배낭/가슴, 마운트 25, 상점 26..28 및 은행 29의 내용물은 의류로 간주되지 않습니다. graphic/type를 비교합니다. serial, 이름 및 hue 항목은 여기서 사용되지 않습니다.
- 적절한 장비가 로드되지 않으면 목록이 일치하지 않습니다. 서버가 아직 장비를 전송하지 않은 경우 로컬 데이터에 금지 항목이 없다고 해서 서버에 해당 항목이 없음을 증명하는 것은 아닙니다. 클라이언트는 숨겨진 데이터를 추측하지 않습니다.
- 규칙은 해당 기능과 Include를 포함하여 하나의 runtime 스크립트에 속합니다. 다른 독립적인 실행으로 전송되지 않으며 프로필에 저장되지 않습니다. 다시 시작할 때 일반 설정 절차 등을 통해 다시 정의하십시오. 반복되는 SetClassMask는 새 데이터가 완전히 검증된 후에만 규칙을 동일한 이름으로 대체합니다.
- 배열은 등록 중에 복사됩니다. 원래 배열을 변경해도 규칙은 변경되지 않습니다. SetClassMask를 반복하세요. 여러 일치 규칙은 classMask의 이름 순서에 따라 결정됩니다. 표준 서버 의류 테이블은 없습니다.
- 1..9 위치 인수가 지원됩니다. 꼬리를 건너뛸 수 있습니다. classMask를 지정하려면 처음 6개의 인수를 전달해야 합니다. 각 위치의 의미를 보려면 VAR라는 이름을 사용하세요.
- 하나의 대상이 선택되고 공격이 한 번 전송됩니다. 이것은 자동 전투 주기가 아닙니다. classMask가 없으면 장비 필터 및 항목 읽기가 수행되지 않습니다.
- 먼저 일반 필터를 사용한 다음 왼쪽에서 오른쪽으로 우선순위를 지정한 다음 nearest를 선택합니다. nearest=false는 여전히 클래스 우선순위를 유지하지만 첫 번째로 일치하는 클래스 내에서 클라이언트 목록의 첫 번째 mobile를 선택합니다.
- 이름/직위에서 하위 문자열을 검색하려는 이전 시도가 장비 규칙으로 대체되었습니다. 그러한 스크립트를 명시적인 SetClassMask로 이동하십시오. 캐릭터의 이름은 더 이상 그를 특정 클래스로 식별하지 않습니다.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. CompactAttackNearest

9개의 위치 값과 해당 기본값을 구문 분석합니다.

자체 전투 주기를 생성하지 않습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactAttackNearest`.

#### 2. TryResolveClassRules

모든 이름을 규칙 스냅샷으로 한 번 확인합니다. 알 수 없는 이름은 전체 목록을 거부합니다.

빈 필터로 대체하거나 이름 mobile로 검색할 수 없습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `TryResolveClassRules`.

#### 3. FilterMobiles

self/Ignore 제외; distance, notoriety, body, maxZ, color, aliveOnly, visibleOnly를 확인합니다.

필터는 클래스 우선순위까지 적용됩니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FilterMobiles`.

#### 4. GetWornTypes

게임 스트림에서 한 번의 호출로 착용된 아이템의 graphic를 제거합니다.

세상의 모든 아이템이 아닌 하나의 mobile 장비를 통과합니다. 서버에 아무것도 요청하지 않습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetWornTypes`.

#### 5. SelectClassCandidate

후보자를 한 번 통과합니다: 낮은 클래스 번호, 그 다음 거리 및 serial.

목록을 완전히 정렬할 필요는 없습니다. nearest=false이면 클래스 내부의 첫 번째 항목이 저장됩니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `SelectClassCandidate`.

#### 6. Attack

잠재적인 범죄 공격에 대한 일상적인 확인을 포함하여 GameActions.Attack를 호출합니다.

반환된 ID는 성공적인 공격이 아닌 대상 선택을 의미합니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Attack`.

비용은 적재된 후보자 수, 소지품 및 규칙에 따라 다릅니다. 장비에 대한 새로운 스레드, 대기 또는 네트워크 폴링이 없습니다.


## 예제

### 5개 셀에서 가장 가까운 Enemy: 약식

```vb
SUB Main()
    # 5 = Enemy x notoriety; 두 번째 5 = 반경, 이들은 서로 다른 매개변수입니다.
    VAR enemy = UO.AttackNearest(5, 5)
    IF enemy = 0 THEN
        # 이 경우에는 공격이 발생하지 않았습니다.
        RETURN
    END IF
    # 다음 스크립트 작업을 위해 이미 선택된 대상의 ID를 기억합니다.
    UO.AddObject("combat_target", enemy)
END SUB
```

**매개변수 및 실행 설명:**

- body=-1, maxZ=FindVertical(), nearest=true, color=-1, classMask 비활성화됨, aliveOnly=false, visibleOnly=false. 죽은 사람을 제외하려면 아래 전체 양식을 사용하세요.

### 주어진 몸체와 동일한 높이만: 클래스가 없는 모든 플래그

```vb
SUB Main()
    # 각 변수는 아래 하나의 통화 위치에 해당합니다.
    VAR status = "5|6"          # 5번째/6번째 항목이 아닌 Enemy 또는 Murderer입니다.
    VAR radius = 8              # 반경 8 셀, 지연 없음.
    VAR bodies = "0x0190|0x0191" # 이 두 개의 body만 있습니다. 갑옷 종류가 아닙니다.
    VAR heightTolerance = 0     # 대상의 Z는 플레이어의 Z와 일치해야 합니다.
    VAR chooseNearest = true    # 가장 가까운 필터링.
    VAR bodyHue = -1            # Hue 본체는 제한되지 않습니다. 0는 hue 0를 의미합니다.
    VAR equipmentClasses = -1   # 의류/직업 우선순위 필터가 없습니다.
    VAR requireAlive = true
    VAR requireVisible = true
    VAR enemy = UO.AttackNearest(status, radius, bodies, heightTolerance, chooseNearest, bodyHue, equipmentClasses, requireAlive, requireVisible)
    IF enemy <> 0 THEN
        UO.AddObject("enemy_same_height", enemy)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- maxZ=0는 엄격한 높이 비교에 유용하지만 계단에서 대상을 잘라낼 수 있습니다. visibleOnly는 벽을 확인하지 않습니다. 9개의 인수가 모두 서명되었습니다. true가 아닌 ID를 반환합니다.

### 당신의 이름, 당신의 물건 및 공격 순서

```vb
FUNCTION Gear(ParamArray values())
    # 게임 내에서 검색하지 않고 전달된 값의 배열을 반환합니다.
    RETURN values
END FUNCTION

SUB Main()
    # 대략적인 graphic/type입니다. Info/GetType를 사용하여 항목을 확인하세요.
    # 목록에는 허용된 유형만 포함되며 이는 serial 항목이 아닙니다.
    VAR leather = Gear(0x13C4, 0x13C7)
    VAR staves = Gear(0x0DF0, 0x0E81)
    VAR chain = Gear(0x13BF, 0x13C0)
    VAR plate = Gear(0x1415, 0x1411)
    VAR bows = Gear(0x13B2, 0x0F50)
    # DTMH: leather의 항목 하나와 staves의 항목 하나; chain는 금지되어 있습니다.
    UO.SetClassMask("DTMH", Gear(leather, staves), chain)
    # 사냥꾼: bows의 아이템 1개; 우리는 다른 것을 제한하지 않습니다.
    UO.SetClassMask("охотник", bows)
    # 무겁다(heavy): 적어도 하나의 나열된 접시 물건.
    UO.SetClassMask("тяжёлый", plate)

    VAR notoriety = "5|6"     # Enemy 또는 Murderer.
    VAR distance = 12         # 최대 12 셀 X/Y 포함.
    VAR body = -1             # human뿐만 아니라 모든 신체.
    VAR maxZ = 8              # 높이 차이는 8 단위 Z보다 크지 않습니다.
    VAR nearest = true        # 가장 가까운 INSIDE 첫 번째 수업.
    VAR color = -1            # hue 신체, hue의 옷은 필터링되지 않습니다.
    VAR classMask = "DTMH|тяжёлый|охотник"
    VAR aliveOnly = true      # 우리는 죽은 mobiles를 제거합니다.
    VAR visibleOnly = true    # 클라이언트에게 표시됩니다. 이것은 CheckLOS가 아닙니다.
    VAR enemy = UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask, aliveOnly, visibleOnly)
    IF enemy = 0 THEN
        UO.Print("No matching enemy; no attack sent")
        RETURN
    END IF
    # AttackNearest는 이미 대상을 공격 처리기로 보냈습니다. 두 번째 Attack는 필요하지 않습니다.
    UO.AddObject("selected_enemy", enemy)
END SUB
```

**매개변수 및 실행 설명:**

- DTMH가 먼저 선택됩니다. 적합한 DTMH가 없는 경우에만 무겁고 사냥꾼입니다. 10 셀의 DTMH는 2 셀의 헤비보다 우선순위가 높습니다. 순서를 바꾸려면 classMask 줄을 변경하세요. 두 개의 DTMH 중에서 가장 가까운 것이 선택됩니다.
- Gear는 별도의 명령 UO가 아닌 완전히 축소된 사용자 기능 BASIC입니다. Gear(leather, staves)의 두 어레이는 두 개의 필수 그룹을 형성합니다. leather에 유형을 추가하면 대안이 확장됩니다. 두 개의 가죽 아이템을 착용할 필요가 없습니다.

### nearest=false: 목록의 첫 번째, 가장 먼 것이 아님

```vb
SUB Main()
    # 거리별로 주문할 필요가 없습니다. 우리는 살아 있고 눈에 보이는 Enemy를 요구합니다.
    VAR sortByDistance = false
    VAR target = UO.AttackNearest(5, 10, -1, 4, sortByDistance, -1, -1, true, true)
    IF target = 0 THEN
        RETURN
    END IF
    UO.AddObject("current_enemy", target)
END SUB
```

**매개변수 및 실행 설명:**

- 10 - 반경, 4 - 허용되는 차이 Z, 플래그 뒤의 -1는 모두 color 및 classMask를 비활성화합니다. 월드 업데이트 간 클라이언트 목록의 순서는 보장되지 않습니다. 예측 가능한 근접성을 위해서는 true를 사용하세요.

### 사용자 정의 그룹 재정렬

```vb
FUNCTION Gear(ParamArray values())
    # 게임 내에서 검색하지 않고 전달된 값의 배열을 반환합니다.
    RETURN values
END FUNCTION

SUB Main()
    # 대략적인 graphic/type입니다. Info/GetType를 사용하여 항목을 확인하세요.
    # 목록에는 허용된 유형만 포함되며 이는 serial 항목이 아닙니다.
    VAR leather = Gear(0x13C4, 0x13C7)
    VAR staves = Gear(0x0DF0, 0x0E81)
    VAR chain = Gear(0x13BF, 0x13C0)
    VAR plate = Gear(0x1415, 0x1411)
    VAR bows = Gear(0x13B2, 0x0F50)
    # DTMH: leather의 항목 하나와 staves의 항목 하나; chain는 금지되어 있습니다.
    UO.SetClassMask("DTMH", Gear(leather, staves), chain)
    # 사냥꾼: bows의 아이템 1개; 우리는 다른 것을 제한하지 않습니다.
    UO.SetClassMask("охотник", bows)
    # 무겁다(heavy): 적어도 하나의 나열된 접시 물건.
    UO.SetClassMask("тяжёлый", plate)

    # 같은 옷이지만 이제는 DTMH보다 헌터가 더 중요합니다.
    VAR priority = "охотник|DTMH|тяжёлый"
    VAR enemy = UO.AttackNearest(5, 12, -1, 8, true, -1, priority, true, true)
    IF enemy <> 0 THEN
        UO.AddObject("priority_enemy", enemy)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 라벨의 순서만 변경됩니다. 새 의류 테이블이나 이름을 클라이언트에 추가할 필요가 없습니다. fallback가 무거워지는 것을 방지하려면 priority에서 제거하세요.

---

[ru](API-UO-AttackNearest) · [en](API-UO-AttackNearest-en) · [uk](API-UO-AttackNearest-uk) · [de](API-UO-AttackNearest-de) · [fr](API-UO-AttackNearest-fr) · [it](API-UO-AttackNearest-it) · [es](API-UO-AttackNearest-es) · [zh-tw](API-UO-AttackNearest-zh-tw) · [ja](API-UO-AttackNearest-ja) · [ko](API-UO-AttackNearest-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
