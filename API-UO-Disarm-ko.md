# UO.Disarm

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

손 슬롯 1, 2의 무기와 방패를 벗고 의복은 유지합니다.

## 정확한 구문

```text
UO.Disarm() -> Integer
```

## 매개변수

매개변수가 없습니다.

## 반환값

Integer Boolean: 1 = TRUE는 로컬 수락, 0 = FALSE는 거부입니다. 서버 확인이나 ID, 개수가 아닙니다. 서버가 나중에 거부할 수 있으므로 응답 후 실제 장비를 확인하세요.

논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

## 동작

- 로드된 아이템과 빈 드래그 손이 필요합니다. 벗기는 self의 실제 배낭을 요구하며 GrabBag으로 대체하지 않습니다. 없거나 파괴되거나 부적합한 아이템은 실패합니다. UnequipItems는 다른 사람 장비를 벗기지 않습니다. 일괄 작업은 원자적 트랜잭션이 아닙니다.
- EquipItems/UnequipItems는 수락된 작업 뒤 다음 요소 전에 DressSpeed를 적용하고 Disarm/Undress는 사용 중인 슬롯마다 적용합니다. 수락된 벗기는 DropDelay도 따릅니다. 다른 runtime은 바뀌지 않으며 짧은 간격이 서버 규칙을 우회하지 않습니다.
- 잘못된 인수 개수, 알 수 없는 슬롯 이름, 변환할 수 없는 값은 0 대신 스크립트 오류를 낼 수 있습니다. 장비 스냅샷에는 로드된 데이터만 있습니다. ChangeAndConfirm의 layer=1은 오른손이며 다른 아이템은 실제 슬롯을 전달하세요.
- 배열에서 1은 모든 작업 수락, 하나라도 거부되면 0입니다. 나머지는 계속 처리하며 되돌리지 않습니다. 빈 배열은 동작 없이 1입니다. Disarm/Undress는 해당 슬롯이 이미 비어 있어도 1, 부분 실패는 0입니다.
- [UO.EquipItems](API-UO-EquipItems-ko) · [UO.UnequipItems](API-UO-UnequipItems-ko) · [UO.DressSpeed](API-UO-DressSpeed-ko) · [UO.DropDelay](API-UO-DropDelay-ko) · [UO.ObjAtLayerEx](API-UO-ObjAtLayerEx-ko)

### 내부 함수: 호출부터 결과까지

Runtime이 ID를 해석해 bridge를 호출합니다. 아이템, 슬롯, 소유자 확인과 전송은 게임 스레드에서 실행합니다. EquipItem은 ItemData.Layer를 읽고 GetLayer는 현재 슬롯을 유지합니다. UnequipExpected는 정확한 self serial과 배낭을 확인합니다. PickUp 실패로 다른 손에 든 아이템을 버리지 않습니다.

#### 1. Unequip

손 슬롯 1, 2의 무기와 방패를 벗고 의복은 유지합니다.

Integer Boolean: 1 = TRUE는 로컬 수락, 0 = FALSE는 거부입니다. 서버 확인이나 ID, 개수가 아닙니다. 서버가 나중에 거부할 수 있으므로 응답 후 실제 장비를 확인하세요.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 함수 `Unequip`.

#### 2. UnequipExpected

Runtime이 ID를 해석해 bridge를 호출합니다. 아이템, 슬롯, 소유자 확인과 전송은 게임 스레드에서 실행합니다. EquipItem은 ItemData.Layer를 읽고 GetLayer는 현재 슬롯을 유지합니다. UnequipExpected는 정확한 self serial과 배낭을 확인합니다. PickUp 실패로 다른 손에 든 아이템을 버리지 않습니다.

Integer Boolean: 1 = TRUE는 로컬 수락, 0 = FALSE는 거부입니다. 서버 확인이나 ID, 개수가 아닙니다. 서버가 나중에 거부할 수 있으므로 응답 후 실제 장비를 확인하세요.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 함수 `UnequipExpected`.

#### 3. PickUp

이 경로의 PickUp은 전체 수량을 받아 드래그 손, 캐릭터 상태와 아이템을 확인한 뒤 집기 요청을 보냅니다. 일반 마우스 경로에서는 스택 분할 창이 열릴 수도 있습니다.

C# bool: true는 로컬 수락(일반 마우스 경로에서는 분할 창 표시 가능), false는 거절입니다. 서버 확인이 아닙니다.

프로젝트 소스: `src/ClassicUO.Client/Game/GameActions.cs`; 함수 `PickUp`.

#### 4. DropItem

DropItem은 든 serial과 목적지를 확인하고 이동 요청을 보낸 뒤 ItemHold.Dropped를 설정합니다. TryMoveItemRequest가 결과를 확인하고 UnequipExpected가 1/0 응답에 사용합니다.

C# void: 반환값 없음.

프로젝트 소스: `src/ClassicUO.Client/Game/GameActions.cs`; 함수 `DropItem`.




## 예제

### Disarm — 아이템 하나 또는 슬롯

```vb
# Disarm — 아이템 하나 또는 슬롯
#
# 손 슬롯 1, 2의 무기와 방패를 벗고 의복은 유지합니다.
#
# Integer Boolean: 1 = TRUE는 로컬 수락, 0 = FALSE는 거부입니다. 서버 확인이나 ID, 개수가 아닙니다. 서버가 나중에 거부할 수 있으므로
# 응답 후 실제 장비를 확인하세요.
#
# 논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF
# result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에
# 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

SUB Main()
    # 먼저 게임에서 적절한 아이템을 선택하면 lasttarget이 그 ID입니다. Equip/WearItem의 1은 오른손 무기가 필요합니다. Unequip(1)은 오른손을
    # 벗기며 Disarm/Undress는 고정 슬롯입니다. 거부 후 자동 재시도하지 않습니다.

    RETURN UO.Disarm()
END SUB
```

**매개변수 및 실행 설명:**

- 먼저 게임에서 적절한 아이템을 선택하면 lasttarget이 그 ID입니다. Equip/WearItem의 1은 오른손 무기가 필요합니다. Unequip(1)은 오른손을 벗기며 Disarm/Undress는 고정 슬롯입니다. 거부 후 자동 재시도하지 않습니다.

### Disarm — 두 아이템과 저장한 ID

```vb
# Disarm — 두 아이템과 저장한 ID
#
# 손 슬롯 1, 2의 무기와 방패를 벗고 의복은 유지합니다.
#
# Integer Boolean: 1 = TRUE는 로컬 수락, 0 = FALSE는 거부입니다. 서버 확인이나 ID, 개수가 아닙니다. 서버가 나중에 거부할 수 있으므로
# 응답 후 실제 장비를 확인하세요.
#
# 논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF
# result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에
# 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

SUB Main()
    # 0x0F5E는 예시 검, 0x1B76은 예시 방패입니다. FindType은 로드된 배낭을 검색하고 ASC는 16진수 ID를 변환합니다. 벗기는 자신의 현재 슬롯을
    # 읽습니다. 필요한 아이템이 없으면 종료합니다. 배열은 두 ID를 담고 각 아이템을 통째로 이동합니다.

    VAR first = UO.ObjAtLayerEx(1, UO.Self())
    VAR second = UO.ObjAtLayerEx(2, UO.Self())
    IF first = 0 OrElse second = 0 THEN
        RETURN 0
    END IF
    UO.AddObject("saved_first", first)
    UO.AddObject("saved_second", second)
    RETURN UO.Disarm()
END SUB
```

**매개변수 및 실행 설명:**

- 0x0F5E는 예시 검, 0x1B76은 예시 방패입니다. FindType은 로드된 배낭을 검색하고 ASC는 16진수 ID를 변환합니다. 벗기는 자신의 현재 슬롯을 읽습니다. 필요한 아이템이 없으면 종료합니다. 배열은 두 ID를 담고 각 아이템을 통째로 이동합니다.

### Disarm — 제한된 확인 대기의 전체 함수

```vb
# Disarm — 제한된 확인 대기의 전체 함수
#
# 손 슬롯 1, 2의 무기와 방패를 벗고 의복은 유지합니다.
#
# Integer Boolean: 1 = TRUE는 로컬 수락, 0 = FALSE는 거부입니다. 서버 확인이나 ID, 개수가 아닙니다. 서버가 나중에 거부할 수 있으므로
# 응답 후 실제 장비를 확인하세요.
#
# 논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF
# result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에
# 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

SUB Main()
    # ChangeAndConfirm은 명령을 한 번 호출하고 100밀리초 간격으로 최대 20번 실제 상태를 확인합니다. 1은 원하는 상태 확인, 0은 거부 또는 시간
    # 초과입니다. 도우미의 결과이지 새 내장 명령이 아닙니다. 작업 호출 자체도 시간이 걸릴 수 있습니다.

    RETURN ChangeAndConfirm()
END SUB

FUNCTION ChangeAndConfirm()
    IF NOT UO.Disarm() THEN
        RETURN 0
    END IF
    DIM layers[1]
    layers[0] = 1
    layers[1] = 2
    FOR attempt = 1 TO 20
        VAR empty = TRUE
        FOR i = 0 TO GetArrayLength(layers) - 1
            IF UO.ObjAtLayerEx(layers[i], UO.Self()) <> 0 THEN
                empty = FALSE
            END IF
        NEXT
        IF empty THEN
            RETURN 1
        END IF
        UO.Wait(100)
    NEXT
    RETURN 0
END FUNCTION
```

**매개변수 및 실행 설명:**

- ChangeAndConfirm은 명령을 한 번 호출하고 100밀리초 간격으로 최대 20번 실제 상태를 확인합니다. 1은 원하는 상태 확인, 0은 거부 또는 시간 초과입니다. 도우미의 결과이지 새 내장 명령이 아닙니다. 작업 호출 자체도 시간이 걸릴 수 있습니다.

---

[ru](API-UO-Disarm) · [en](API-UO-Disarm-en) · [uk](API-UO-Disarm-uk) · [de](API-UO-Disarm-de) · [fr](API-UO-Disarm-fr) · [it](API-UO-Disarm-it) · [es](API-UO-Disarm-es) · [zh-tw](API-UO-Disarm-zh-tw) · [ja](API-UO-Disarm-ja) · [ko](API-UO-Disarm-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
