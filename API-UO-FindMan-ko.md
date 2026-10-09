# UO.FindMan

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

notoriety, 거리, 높이, 신체 및 hue로 하나의 serial를 찾습니다. 자동 공격 없이 대상을 미리 선택하는 데 사용됩니다.

## 정확한 구문

```text
UO.FindMan() -> Unit
UO.FindMan(notoriety:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any, body:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any, body:Any, color:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any, body:Any, color:Any, includeSelf:Any) -> Any
```

## 매개변수

- `notoriety` — 서버로부터 받은 캐릭터 관계 상태 : 0 - 알 수 없음, 1 - Innocent, 2 - Ally, 3 - Gray, 4 - Criminal, 5 - Enemy, 6 - Murderer, 7 - Invulnerable. 숫자는 하나의 상태를 의미합니다. "5|6" 또는 숫자 배열 - 위 항목 중 하나입니다. 옷의 색깔이나 수업의 색깔이 아닙니다. 음수(일반적으로 -1), 0xFFFF, "any", 빈 문자열 또는 빈 배열은 이 필터를 별도로 비활성화합니다. 유효한 숫자가 없는 잘못된 문자열은 누구도 찾을 수 없습니다. 상태 순서에 따라 우선순위가 설정되지 않습니다. 5 필터는 Enemy를 선택하고 NPC/몬스터를 자동으로 선택하지 않습니다. 실제 값은 서버에 따라 다릅니다.
- `distance` — 포함된 셀의 수평 반경: 5는 거리 0..5를 허용합니다. 거리는 max(abs(dx),abs(dy))이므로 인접한 대각선도 1입니다. 기본적으로 또는 숫자가 음수인 경우 무제한 검색 대신 UO.FindDistance()가 사용됩니다. 0는 동일한 셀 X/Y를 떠납니다. 경로의 길이가 아닙니다. 장애물과 바닥은 이 매개변수로 확인되지 않습니다.
- `nearest` — 기본적으로 true/1 - 가장 가까운 것, 거리가 같을 경우 더 작은 serial; false/0는 클라이언트 목록에서 가장 먼 것이 아니라 첫 번째입니다.
- `maxZ` — Z 월드 단위로 최대 abs(Z 대상 - 캐릭터의 Z)를 포함합니다. 이것은 층수나 셀 X/Y의 수가 아닙니다. Z 플레이어 10가 있는 maxZ=4는 Z가 6..14를 대상으로 할 수 있도록 허용합니다. 0에는 정확히 동일한 높이가 필요합니다. 기본적으로/음수의 경우 UO.FindVertical()가 사용됩니다. 계단에서는 Z와 동일하게 원하는 대상을 제거할 수 있습니다. Z의 작은 차이도 바닥의 접근성을 입증하지 못합니다.
- `body` — Graphic 캐릭터의 몸체/NPC, 특정 캐릭터의 ID 및 착용한 갑옷의 type가 아닙니다. 숫자, hex 문자열, "0x0190|0x0191" 문자열 또는 숫자 배열입니다. 0x0190(400) - 인간 남성; 0x0191 (401) - 여성 인간. 마스크는 두 몸을 하나로 묶습니다. 목록에는 다른 종족, 유령 또는 변신이 자동으로 포함되지 않습니다. [표준 몸체 표](API-human). 음수(기본적으로 -1), 0xFFFF, "any", 빈 문자열 또는 빈 배열(별도) - 모든 본문. 유효한 숫자가 없는 알 수 없는 텍스트는 빈 결과를 생성합니다.
- `color` — mobile 자체의 Hue: Integer 또는 숫자/hex 문자열. 음수(기본적으로 -1) 및 0xFFFF - 모든 hue; 0는 정확하게 hue 0이며 어떤 값도 아닙니다. notoriety 스트립의 색상이나 의류의 색상이 아닙니다. 이 파라미터는 착용 중인 아이템의 색상을 확인하지 않습니다.
- `includeSelf` — true/1는 다른 필터가 충족되는 경우 self를 허용합니다. false/0는 기본적으로 제외됩니다. Ignore는 self에도 적용됩니다.

## 반환값

결과가 없는 Integer serial 또는 0. id <> 0를 확인하세요. 이것은 Boolean도 아니고 수량도 아닙니다. FindItem/FindCount/GetFoundItems를 변경하지 않으며 공격을 시작하지 않습니다.

## 동작

- 지역 검색: 이미 다운로드된 mobiles만 해당됩니다. Ignore가 고려됩니다. self는 이를 지원하는 명령에서 명시적인 includeSelf=true를 제외하고 제외됩니다. 컨테이너와 아이템은 mobiles가 아닙니다.
- 조건이 함께 적용됩니다(AND). body/notoriety 내의 유효한 대안은 OR를 통해 결합됩니다. 검색은 FindItem, FindCount 및 GetFoundItems를 변경하지 않습니다.
- body/notoriety에서 유효한 숫자가 있는 마스크는 정확히 다음을 사용합니다. "any|5"는 여전히 이를 5 값으로 제한합니다. 유효한 숫자 옆에 있는 공백/잘못된 요소는 무시됩니다. 제한 없이 -1를 별도로 전송하십시오. 이 규칙을 classMask에 적용하지 마십시오. 알 수 없는 클래스 이름은 전체 목록을 거부합니다.
- 팀은 세계의 영역을 열지 않으며, 목표를 향해 달리지 않으며, 경로의 통과 가능성을 확인하지 않습니다. 선택과 서버 처리 사이에 세상의 상태가 바뀔 수 있습니다.
- true 및 1의 전송은 플래그 false 및 0에도 동일합니다. 0이 아닌 다른 숫자도 true로 변환되지만 8/9는 별도의 모드가 아닙니다. 클리어 true/false를 사용하세요.
- 정확한 순서: notoriety, distance, nearest, maxZ, body, color, includeSelf. AttackNearest 및 GetMobiles와 다릅니다.
- classMask, aliveOnly 또는 visibleOnly 매개변수가 없습니다. 필요한 경우 발견된 ID를 별도로 확인하십시오. 모든 살아있는/보이는 것 중에서 선택하려면 가장 가까운 죽은 것이 나머지를 가리지 않도록 GetMobiles를 사용하십시오.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. CompactFindMan

1..7 인수를 구문 분석합니다.

FilterMobiles를 통해 일반 필터를 적용합니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactFindMan`.

#### 2. FilterMobiles

일치하는 mobiles를 반환합니다.

nearest=true이면 거리와 serial로 정렬됩니다. FirstOrDefault는 ID/0를 반환합니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FilterMobiles`.

검색에는 공격의 부작용이 없습니다.


## 예제

### 가장 가까운 동맹국을 찾아 저장하세요

```vb
SUB Main()
    # 검색은 아무것도 공격하지 않습니다. 다음 작업을 위해 결과를 저장합니다.
    VAR ally = UO.FindMan(2, 12)
    IF ally = 0 THEN
        RETURN
    END IF
    UO.AddObject("ally_nearby", ally)
END SUB
```

**매개변수 및 실행 설명:**

- 2 - Ally, 12 - 반경. 나머지: nearest=true, maxZ=FindVertical(), 모든 body/hue, self는 ​​제외됩니다. 팀은 목표물을 저장하기만 하고 공격하지는 않습니다.

### 계속 진행하기 전에 각 조건을 지정하세요.

```vb
SUB Main()
    # 여기서는 nearest가 세 번째입니다. 순서가 AttackNearest와 다릅니다.
    VAR status = 5
    VAR radius = 8
    VAR nearest = true
    VAR height = 4
    VAR bodies = "0x0190|0x0191"
    VAR bodyHue = -1
    VAR includeMe = false
    VAR enemy = UO.FindMan(status, radius, nearest, height, bodies, bodyHue, includeMe)
    IF enemy <> 0 THEN
        IF UO.IsDead(enemy) = 0 THEN
            UO.Attack(enemy)
        END IF
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- IsDead는 별도로 확인되었습니다. body는 몸체를 지정합니다. bodyHue=-1는 hue로 제한하지 않습니다. 이 팀은 의상으로 분류하지 않습니다.

### 특정 hue를 사용하여 첫 번째 mobile를 찾습니다.

```vb
SUB Main()
    VAR chosenHue = 0x0455 # 예 hue 본체; 원하는 값으로 교체하세요.
    VAR mobile = UO.FindMan(-1, 10, false, 8, -1, chosenHue, false)
    IF mobile = 0 THEN
        RETURN
    END IF
    # 검사/추가 스크립트를 위해 저장했으며 공격은 없습니다.
    UO.AddObject("body_hue_match", mobile)
END SUB
```

**매개변수 및 실행 설명:**

- 첫 번째 -1는 notoriety를 비활성화하고 두 번째 -1는 body를 비활성화합니다. 세 번째 위치의 false는 정렬을 끕니다. 마지막 false는 self를 제외합니다. Hue 옷은 검사되지 않습니다.

---

[ru](API-UO-FindMan) · [en](API-UO-FindMan-en) · [uk](API-UO-FindMan-uk) · [de](API-UO-FindMan-de) · [fr](API-UO-FindMan-fr) · [it](API-UO-FindMan-it) · [es](API-UO-FindMan-es) · [zh-tw](API-UO-FindMan-zh-tw) · [ja](API-UO-FindMan-ja) · [ko](API-UO-FindMan-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
