# UO.SetClassMask

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

classMask에 대한 사용자 정의 장비 클래스를 UO.AttackNearest로 생성하거나 대체합니다. 이름과 graphic/type 항목을 선택합니다. 내장된 직책은 필요하지 않습니다.

## 정확한 구문

```text
UO.SetClassMask(name:Any, required:Any) -> Integer
UO.SetClassMask(name:Any, required:Any, forbidden:Any) -> Integer
```

## 매개변수

- `name` — 이름이 포함된 비어 있지 않은 문자열(예: "DTMH", "my_group", "archer_with_shield") 대소문자는 중요하지 않으며 가장자리 주변의 공백은 제거됩니다. | , ; 금지됨: 우선순위 구분 기호입니다. any/all/-1는 필터를 비활성화하기 위해 예약되어 있습니다.
- `required` — 하나의 type, 대체 배열 또는 필수 그룹 배열. 각 그룹은 type 또는 평면 배열입니다. 각 그룹에서 최소한 한 가지가 필요합니다. 빈 필수 그룹은 허용되지 않습니다. 각 type는 Integer/숫자/hex-문자열 1..65534입니다. 그룹 배열보다 더 깊게 중첩되는 것은 허용되지 않습니다. 이것은 serial나 body 문자가 아닌 graphic 것입니다.
- `forbidden` — 선택적 type 또는 잘못된 유형의 평면 배열입니다. 기본적으로 금지된 품목은 없습니다. 빈 배열도 허용됩니다. 그러한 품목을 착용하면 규칙이 일치하지 않습니다. 동일한 경계 1..65534; -1/any는 여기에서 허용되지 않습니다. 필수 그룹에 대한 모든 대안을 완전히 금지하는 것은 불가능합니다.

## 반환값

Integer 1 - 규칙이 확인되고 기록되었습니다. 잘못된 유형/이름/빈 필수 그룹/불일치로 인해 TRY/CATCH에서 포착할 수 있는 스크립트 오류가 발생합니다. 이전 규칙이 그대로 유지됩니다. serial 또는 발견된 문자를 반환하지 않으며 공격을 시작하지 않습니다.

## 동작

- 이름은 서버 직업이 아닌 커스텀 라벨입니다. DTMH, my_group 또는 다른 단어로 규칙을 호출할 수 있습니다. 엔진은 서버의 스킬/클래스를 캐릭터 이름으로 결정하지 않습니다.
- required에서 하나의 type 또는 평면 배열은 목록에서 적어도 하나를 의미합니다. 그룹 배열이란 각 그룹에서 최소한 하나의 항목이 필요함을 의미합니다. 예를 들어, [leather, staves]에는 가죽과 지팡이가 필요합니다. 이는 대안 세트이며 나열된 옷장 전체를 착용해야 하는 요구 사항은 아닙니다.
- forbidden에서 장착된 모든 아이템은 required가 완료된 경우에도 이 규칙에서 캐릭터를 제외합니다. 가죽과 금지된 chain는 가죽 규칙을 통과하지 못합니다. 다른 규칙은 계속 테스트됩니다.
- 백팩 21를 제외하고 레이어 1..24에 착용된 로드된 아이템만 고려됩니다. 배낭/가슴, 마운트 25, 상점 26..28 및 은행 29의 내용물은 의류로 간주되지 않습니다. graphic/type를 비교합니다. serial, 이름 및 hue 항목은 여기서 사용되지 않습니다.
- 적절한 장비가 로드되지 않으면 목록이 일치하지 않습니다. 서버가 아직 장비를 전송하지 않은 경우 로컬 데이터에 금지 항목이 없다고 해서 서버에 해당 항목이 없음을 증명하는 것은 아닙니다. 클라이언트는 숨겨진 데이터를 추측하지 않습니다.
- 규칙은 해당 기능과 Include를 포함하여 하나의 runtime 스크립트에 속합니다. 다른 독립적인 실행으로 전송되지 않으며 프로필에 저장되지 않습니다. 다시 시작할 때 일반 설정 절차 등을 통해 다시 정의하십시오. 반복되는 SetClassMask는 새 데이터가 완전히 검증된 후에만 규칙을 동일한 이름으로 대체합니다.
- 배열은 등록 중에 복사됩니다. 원래 배열을 변경해도 규칙은 변경되지 않습니다. SetClassMask를 반복하세요. 여러 일치 규칙은 classMask의 이름 순서에 따라 결정됩니다. 표준 서버 의류 테이블은 없습니다.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. ReadClassName

이름과 예약된 구분 기호를 확인합니다.

고정된 직업에 대한 사전은 없습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `ReadClassName`.

#### 2. ReadEquipmentGroup

유형을 확인하고 별도의 세트 graphic를 생성합니다.

스크립트 배열은 호출된 후에 규칙을 변경하지 않습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `ReadEquipmentGroup`.

#### 3. SetClassMask

불일치를 확인하고 사전 잠금 아래의 규칙을 원자적으로 대체합니다.

1를 반환합니다. 오류가 있으면 교체가 없습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `SetClassMask`.

규칙은 네트워크 패킷 및 기록 프로필 설정 없이 InjectionApiUO 인스턴스에 저장됩니다.


## 예제

### DTMH: chain가 없는 나만의 피부

```vb
FUNCTION Gear(ParamArray values())
    # 게임 내에서 검색하지 않고 전달된 값의 배열을 반환합니다.
    RETURN values
END FUNCTION

SUB Main()
    VAR myLeather = Gear(0x13C4, 0x13C7)
    VAR forbiddenChain = Gear(0x13BF, 0x13C0)
    # 나열된 가죽 제품 중 하나; 금지된 단일 chain가 아닙니다.
    UO.SetClassMask("DTMH", myLeather, forbiddenChain)
    VAR enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "DTMH", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("leather_enemy", enemy)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- DTMH - 그냥 당신의 이름입니다. myLeather/forbiddenChain의 값은 예시입니다. 서버의 실제 graphic로 교체/보충하세요. 플랫 목록은 완전한 세트가 아닌 OR를 의미합니다.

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

### DIM를 통한 필수 유형 전체 세트

```vb
SUB Main()
    # 두 개의 별도 그룹: 나열된 두 가지 유형을 모두 착용해야 합니다.
    DIM required[1]
    DIM torso[0]
    DIM weapon[0]
    torso[0] = 0x13C4
    weapon[0] = 0x0DF0
    required[0] = torso
    required[1] = weapon
    UO.SetClassMask("мой_комплект", required)
    # 배낭에 있는 물건이 적합하지 않습니다. Hue 사항은 고려되지 않습니다.
    VAR enemy = UO.AttackNearest(5, 6, -1, 4, true, -1, "мой_комплект", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("outfit_enemy", enemy)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- DIM required[1]는 인덱스 0 및 1를 사용하여 두 개의 요소를 생성합니다. 두 개의 중첩 그룹에는 torso 및 weapon가 필요합니다. flat [torsoType,weaponType]는 torso 또는 weapon를 의미합니다.

### 다음 공격 전에 규칙에 따라 옷을 갈아입으세요.

```vb
SUB Main()
    DIM allowed[0]
    allowed[0] = 0x13B2
    UO.SetClassMask("приоритетный", allowed)
    # 이제 우리는 또 다른 graphic를 찾고 싶습니다. 단지 배열을 변경하는 것만으로는 충분하지 않습니다.
    allowed[0] = 0x0F50
    UO.SetClassMask("приоритетный", allowed)
    VAR enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "приоритетный", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("updated_outfit", enemy)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 재등록하면 규칙 사본이 대체됩니다. 이전 이름은 동일하게 유지되므로 우선순위 행을 다시 작성할 필요가 없습니다.

---

[ru](API-UO-SetClassMask) · [en](API-UO-SetClassMask-en) · [uk](API-UO-SetClassMask-uk) · [de](API-UO-SetClassMask-de) · [fr](API-UO-SetClassMask-fr) · [it](API-UO-SetClassMask-it) · [es](API-UO-SetClassMask-es) · [zh-tw](API-UO-SetClassMask-zh-tw) · [ja](API-UO-SetClassMask-ja) · [ko](API-UO-SetClassMask-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
