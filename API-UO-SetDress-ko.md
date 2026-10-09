# UO.SetDress

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

현재 입은 옷과 방어구를 기록합니다.

## 정확한 구문

```text
UO.SetDress() -> Unit
UO.SetDress(name:String) -> Unit
```

## 매개변수

- `name` — "travel", "battle" 같은 String 이름이며 대소문자를 구분하지 않습니다. 옷/무기는 별도 저장소라 같은 이름을 쓸 수 있습니다. ID나 파일명이 아닙니다. SetDress만 이름 생략으로 DressSavedSet/EquipDressSet용 별도 기본 세트를 저장합니다.

## 반환값

Unit: 반환값 없음. 독립 호출로 쓰고 대입하거나 TRUE와 비교하지 마세요. 저장/삭제는 기록을 바꾸며 장비는 바꾸지 않습니다.

## 동작

- 옷: 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24; 무기: 1,2. 머리카락, 수염, 배낭, 탈것, 은행 제외.
- 로드되어 자신이 착용한 serial을 저장하며 같은 이름은 덮어씁니다. 빈 슬롯으로 저장하면 복원 시 실제 배낭으로 벗습니다. 완전히 빈 세트는 대상 슬롯의 장비를 벗습니다.
- 세트는 runtime 상태에 속합니다. 파일을 만들지 않으며 다른 프로필/새 runtime으로 전송을 보장하지 않습니다. 전체 클라이언트 상태 저장은 별도 기능입니다.
- [UO.SetDress](API-UO-SetDress-ko) · [UO.Dress](API-UO-Dress-ko) · [UO.DressSavedSet](API-UO-DressSavedSet-ko) · [UO.SetArm](API-UO-SetArm-ko) · [UO.Arm](API-UO-Arm-ko) · [UO.DressSpeed](API-UO-DressSpeed-ko)
- 일반 클라이언트 host에서 이 상태 데이터는 manager.GetPersistentState에서 오며 같은 세계·프로필의 스크립트, 채팅, 매크로가 공유합니다. 한 스크립트의 전용 데이터가 아닙니다. 별도 프로세스나 명시적으로 독립된 InjectionRuntimeState는 다른 상태를 씁니다. 프로필 로드·정리로 상태가 바뀔 수 있으며 저장한 serial은 현재 세계에서 검증해야 합니다.

### 내부 함수: 호출부터 결과까지

SetEquip이 GetEquips를 읽어 스냅샷을 저장합니다. Equip은 슬롯을 비교하고 EquipSavedItem 또는 정확한 serial의 UnequipItem 결과를 받아 거절을 종합합니다. 전송은 서버 확인이 아닙니다.

#### 1. SetEquip

현재 입은 옷과 방어구를 기록합니다.

C# void

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 함수 `SetEquip`.




## 예제

### 직접 사용

```vb
# 직접 사용
#
# 현재 입은 옷과 방어구를 기록합니다.
#
# Unit: 반환값 없음. 독립 호출로 쓰고 대입하거나 TRUE와 비교하지 마세요. 저장/삭제는 기록을 바꾸며 장비는 바꾸지 않습니다.

SUB Main()
    # 원하는 물건을 이미 입고 있어야 합니다. 배낭의 물건을 입히는 호출이 아닙니다.

    UO.SetDress("travel")
END SUB
```

**매개변수 및 실행 설명:**

- 원하는 물건을 이미 입고 있어야 합니다. 배낭의 물건을 입히는 호출이 아닙니다.

### 이름과 요청 모드

```vb
# 이름과 요청 모드
#
# 현재 입은 옷과 방어구를 기록합니다.
#
# Unit: 반환값 없음. 독립 호출로 쓰고 대입하거나 TRUE와 비교하지 마세요. 저장/삭제는 기록을 바꾸며 장비는 바꾸지 않습니다.

SUB Main()
    # 별도 저장소에 같은 이름 사용. SetDress()는 기본 세트를 별도로 저장하며 이름 있는 기록을 선택하지 않습니다.

    UO.SetArm("battle")
    UO.SetDress("battle")
    UO.SetDress()
END SUB
```

**매개변수 및 실행 설명:**

- 별도 저장소에 같은 이름 사용. SetDress()는 기본 세트를 별도로 저장하며 이름 있는 기록을 선택하지 않습니다.

### 완전한 도우미 시나리오

```vb
# 완전한 도우미 시나리오
#
# 현재 입은 옷과 방어구를 기록합니다.
#
# Unit: 반환값 없음. 독립 호출로 쓰고 대입하거나 TRUE와 비교하지 마세요. 저장/삭제는 기록을 바꾸며 장비는 바꾸지 않습니다.

SUB Main()
    # SaveIfReady는 3(신발) 또는 1(오른손)을 확인하며 비어 있으면 덮어쓰지 않습니다. 1/0은 도우미의 결과입니다.

    RETURN SaveIfReady("travel")
END SUB

FUNCTION SaveIfReady(name)
    IF UO.ObjAtLayerEx(3, UO.Self()) = 0 THEN
        RETURN 0
    END IF
    UO.SetDress(name)
    RETURN 1
END FUNCTION
```

**매개변수 및 실행 설명:**

- SaveIfReady는 3(신발) 또는 1(오른손)을 확인하며 비어 있으면 덮어쓰지 않습니다. 1/0은 도우미의 결과입니다.

---

[ru](API-UO-SetDress) · [en](API-UO-SetDress-en) · [uk](API-UO-SetDress-uk) · [de](API-UO-SetDress-de) · [fr](API-UO-SetDress-fr) · [it](API-UO-SetDress-it) · [es](API-UO-SetDress-es) · [zh-tw](API-UO-SetDress-zh-tw) · [ja](API-UO-SetDress-ja) · [ko](API-UO-SetDress-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
