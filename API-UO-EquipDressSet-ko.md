# UO.EquipDressSet

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

DressSavedSet의 별칭으로 같은 기본 세트를 복원합니다.

## 정확한 구문

```text
UO.EquipDressSet() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

실제 Integer Boolean: 1 = TRUE는 모든 필요한 요청의 로컬 수락 또는 이미 일치, 0 = FALSE는 세트 없음, 연결 없음 또는 거절입니다. Any 등록은 이 Integer를 허용합니다. ID, 수량, 서버 확인이 아닙니다.

논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

## 동작

- 옷: 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24; 무기: 1,2. 머리카락, 수염, 배낭, 탈것, 은행 제외.
- 로드되어 자신이 착용한 serial을 저장하며 같은 이름은 덮어씁니다. 빈 슬롯으로 저장하면 복원 시 실제 배낭으로 벗습니다. 완전히 빈 세트는 대상 슬롯의 장비를 벗습니다.
- 세트는 runtime 상태에 속합니다. 파일을 만들지 않으며 다른 프로필/새 runtime으로 전송을 보장하지 않습니다. 전체 클라이언트 상태 저장은 별도 기능입니다.
- 이미 맞는 ID는 use/pickup 없이 건너뜁니다. 사라진 물건을 비슷한 type으로 대체하지 않습니다. 실패해도 이전 작업을 되돌리지 않고 나머지를 시도합니다. 연결, 로드된 물건, 벗을 실제 배낭이 필요합니다.
- UO.Set("equipfordress", 0): 아이템 사용, 초기 모드; 0 아님: pickup/equip. 양쪽 모두 착용 슬롯을 확인하고 이미 입은 물건을 재사용으로 전환하지 않습니다. 수락 후 DressSpeed, 벗을 때 DropDelay도 적용됩니다.
- Dress/Arm은 거절 시에도 Unit입니다. 수락 메시지는 서버 확인이 아닙니다. 후속 작업이 의존하면 제한된 시간으로 실제 슬롯을 확인하세요.
- [UO.SetDress](API-UO-SetDress-ko) · [UO.Dress](API-UO-Dress-ko) · [UO.DressSavedSet](API-UO-DressSavedSet-ko) · [UO.SetArm](API-UO-SetArm-ko) · [UO.Arm](API-UO-Arm-ko) · [UO.DressSpeed](API-UO-DressSpeed-ko)

### 내부 함수: 호출부터 결과까지

SetEquip이 GetEquips를 읽어 스냅샷을 저장합니다. Equip은 슬롯을 비교하고 EquipSavedItem 또는 정확한 serial의 UnequipItem 결과를 받아 거절을 종합합니다. 전송은 서버 확인이 아닙니다.

#### 1. Equip

DressSavedSet의 별칭으로 같은 기본 세트를 복원합니다.

실제 Integer Boolean: 1 = TRUE는 모든 필요한 요청의 로컬 수락 또는 이미 일치, 0 = FALSE는 세트 없음, 연결 없음 또는 거절입니다. Any 등록은 이 Integer를 허용합니다. ID, 수량, 서버 확인이 아닙니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 함수 `Equip`.

#### 2. EquipSavedItem

UO.Set("equipfordress", 0): 아이템 사용, 초기 모드; 0 아님: pickup/equip. 양쪽 모두 착용 슬롯을 확인하고 이미 입은 물건을 재사용으로 전환하지 않습니다. 수락 후 DressSpeed, 벗을 때 DropDelay도 적용됩니다.

Integer Boolean: 1 = TRUE는 로컬 수락, 0 = FALSE는 거부입니다. 서버 확인이나 ID, 개수가 아닙니다. 서버가 나중에 거부할 수 있으므로 응답 후 실제 장비를 확인하세요.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 함수 `EquipSavedItem`.

#### 3. UnequipItem

이미 맞는 ID는 use/pickup 없이 건너뜁니다. 사라진 물건을 비슷한 type으로 대체하지 않습니다. 실패해도 이전 작업을 되돌리지 않고 나머지를 시도합니다. 연결, 로드된 물건, 벗을 실제 배낭이 필요합니다.

Integer Boolean: 1 = TRUE는 로컬 수락, 0 = FALSE는 거부입니다. 서버 확인이나 ID, 개수가 아닙니다. 서버가 나중에 거부할 수 있으므로 응답 후 실제 장비를 확인하세요.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 함수 `UnequipItem`.




## 예제

### 직접 사용

```vb
# 직접 사용
#
# DressSavedSet의 별칭으로 같은 기본 세트를 복원합니다.
#
# 실제 Integer Boolean: 1 = TRUE는 모든 필요한 요청의 로컬 수락 또는 이미 일치, 0 = FALSE는 세트 없음, 연결 없음 또는 거절입니다. Any
# 등록은 이 Integer를 허용합니다. ID, 수량, 서버 확인이 아닙니다.
#
# 논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF
# result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에
# 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

SUB Main()
    # 같은 runtime에서 미리 저장해야 합니다. 매번 복원 직전 저장하면 현재 장비로 목표를 덮어씁니다.

    RETURN UO.EquipDressSet()
END SUB
```

**매개변수 및 실행 설명:**

- 같은 runtime에서 미리 저장해야 합니다. 매번 복원 직전 저장하면 현재 장비로 목표를 덮어씁니다.

### 이름과 요청 모드

```vb
# 이름과 요청 모드
#
# DressSavedSet의 별칭으로 같은 기본 세트를 복원합니다.
#
# 실제 Integer Boolean: 1 = TRUE는 모든 필요한 요청의 로컬 수락 또는 이미 일치, 0 = FALSE는 세트 없음, 연결 없음 또는 거절입니다. Any
# 등록은 이 Integer를 허용합니다. ID, 수량, 서버 확인이 아닙니다.
#
# 논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF
# result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에
# 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

SUB Main()
    # 0이 아닌 equipfordress는 pickup/equip, 350은 DressSpeed 밀리초입니다. 설정은 남고 서버가 최종 결정합니다.

    UO.Set("equipfordress", 1)
    UO.DressSpeed(350)
    RETURN UO.EquipDressSet()
END SUB
```

**매개변수 및 실행 설명:**

- 0이 아닌 equipfordress는 pickup/equip, 350은 DressSpeed 밀리초입니다. 설정은 남고 서버가 최종 결정합니다.

### 완전한 도우미 시나리오

```vb
# 완전한 도우미 시나리오
#
# DressSavedSet의 별칭으로 같은 기본 세트를 복원합니다.
#
# 실제 Integer Boolean: 1 = TRUE는 모든 필요한 요청의 로컬 수락 또는 이미 일치, 0 = FALSE는 세트 없음, 연결 없음 또는 거절입니다. Any
# 등록은 이 Integer를 허용합니다. ID, 수량, 서버 확인이 아닙니다.
#
# 논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF
# result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에
# 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

SUB Main()
    # lasttarget은 저장 세트에 속한 물건이어야 합니다. 3은 신발, 1은 오른손입니다. AwaitSlot은 100ms 간격으로 최대20회 확인하고 요청을 재발행하지
    # 않습니다. 이 물건 하나만 확인합니다.

    VAR expected = ASC(UO.GetSerial("lasttarget"), 0)
    IF expected = 0 THEN
        RETURN 0
    END IF
    IF NOT UO.EquipDressSet() THEN
        RETURN 0
    END IF
    RETURN AwaitSlot(3, expected)
END SUB

FUNCTION AwaitSlot(layer, expected)
    FOR attempt = 1 TO 20
        IF UO.ObjAtLayerEx(layer, UO.Self()) = expected THEN
            RETURN 1
        END IF
        UO.Wait(100)
    NEXT
    RETURN 0
END FUNCTION
```

**매개변수 및 실행 설명:**

- lasttarget은 저장 세트에 속한 물건이어야 합니다. 3은 신발, 1은 오른손입니다. AwaitSlot은 100ms 간격으로 최대20회 확인하고 요청을 재발행하지 않습니다. 이 물건 하나만 확인합니다.

---

[ru](API-UO-EquipDressSet) · [en](API-UO-EquipDressSet-en) · [uk](API-UO-EquipDressSet-uk) · [de](API-UO-EquipDressSet-de) · [fr](API-UO-EquipDressSet-fr) · [it](API-UO-EquipDressSet-it) · [es](API-UO-EquipDressSet-es) · [zh-tw](API-UO-EquipDressSet-zh-tw) · [ja](API-UO-EquipDressSet-ja) · [ko](API-UO-EquipDressSet-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
