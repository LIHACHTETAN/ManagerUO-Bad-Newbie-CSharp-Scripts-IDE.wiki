# UO.UnsetDress

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

옷을 벗지 않고 의상 기록을 삭제합니다.

## 정확한 구문

```text
UO.UnsetDress(name:String) -> Unit
```

## 매개변수

- `name` — "travel", "battle" 같은 String 이름이며 대소문자를 구분하지 않습니다. 옷/무기는 별도 저장소라 같은 이름을 쓸 수 있습니다. ID나 파일명이 아닙니다. SetDress만 이름 생략으로 DressSavedSet/EquipDressSet용 별도 기본 세트를 저장합니다.

## 반환값

Unit: 반환값 없음. 독립 호출로 쓰고 대입하거나 TRUE와 비교하지 마세요. 저장/삭제는 기록을 바꾸며 장비는 바꾸지 않습니다.

## 동작

- 옷: 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24; 무기: 1,2. 머리카락, 수염, 배낭, 탈것, 은행 제외.
- 로드되어 자신이 착용한 serial을 저장하며 같은 이름은 덮어씁니다. 빈 슬롯으로 저장하면 복원 시 실제 배낭으로 벗습니다. 완전히 빈 세트는 대상 슬롯의 장비를 벗습니다.
- 세트는 runtime 상태에 속합니다. 파일을 만들지 않으며 다른 프로필/새 runtime으로 전송을 보장하지 않습니다. 전체 클라이언트 상태 저장은 별도 기능입니다.
- 지정 기록만 삭제합니다. 장비, 다른 이름과 다른 종류 세트는 유지됩니다. 없는 기록 재삭제도 허용하며 두 Unset 모두 이름 필수입니다.
- [UO.SetDress](API-UO-SetDress-ko) · [UO.Dress](API-UO-Dress-ko) · [UO.DressSavedSet](API-UO-DressSavedSet-ko) · [UO.SetArm](API-UO-SetArm-ko) · [UO.Arm](API-UO-Arm-ko) · [UO.DressSpeed](API-UO-DressSpeed-ko)
- 일반 클라이언트 host에서 이 상태 데이터는 manager.GetPersistentState에서 오며 같은 세계·프로필의 스크립트, 채팅, 매크로가 공유합니다. 한 스크립트의 전용 데이터가 아닙니다. 별도 프로세스나 명시적으로 독립된 InjectionRuntimeState는 다른 상태를 씁니다. 프로필 로드·정리로 상태가 바뀔 수 있으며 저장한 serial은 현재 세계에서 검증해야 합니다.

### 내부 함수: 호출부터 결과까지

SetEquip이 GetEquips를 읽어 스냅샷을 저장합니다. Equip은 슬롯을 비교하고 EquipSavedItem 또는 정확한 serial의 UnequipItem 결과를 받아 거절을 종합합니다. 전송은 서버 확인이 아닙니다.

#### 1. UnsetDress

옷을 벗지 않고 의상 기록을 삭제합니다.

C# void

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 함수 `UnsetDress`.




## 예제

### 직접 사용

```vb
# 직접 사용
#
# 옷을 벗지 않고 의상 기록을 삭제합니다.
#
# Unit: 반환값 없음. 독립 호출로 쓰고 대입하거나 TRUE와 비교하지 마세요. 저장/삭제는 기록을 바꾸며 장비는 바꾸지 않습니다.

SUB Main()
    # 기록만 삭제하며 장비는 유지합니다.

    UO.UnsetDress("travel")
END SUB
```

**매개변수 및 실행 설명:**

- 기록만 삭제하며 장비는 유지합니다.

### 이름과 요청 모드

```vb
# 이름과 요청 모드
#
# 옷을 벗지 않고 의상 기록을 삭제합니다.
#
# Unit: 반환값 없음. 독립 호출로 쓰고 대입하거나 TRUE와 비교하지 마세요. 저장/삭제는 기록을 바꾸며 장비는 바꾸지 않습니다.

SUB Main()
    # travel/battle을 따로 삭제하고 다른 종류는 유지합니다.

    UO.UnsetDress("travel")
    UO.UnsetDress("battle")
END SUB
```

**매개변수 및 실행 설명:**

- travel/battle을 따로 삭제하고 다른 종류는 유지합니다.

### 완전한 도우미 시나리오

```vb
# 완전한 도우미 시나리오
#
# 옷을 벗지 않고 의상 기록을 삭제합니다.
#
# Unit: 반환값 없음. 독립 호출로 쓰고 대입하거나 TRUE와 비교하지 마세요. 저장/삭제는 기록을 바꾸며 장비는 바꾸지 않습니다.

SUB Main()
    # 완전한 CleanupSets는 자신이 정한 두 이름을 지웁니다. prefix는 이름을 만들며 파일 경로가 아닙니다.

    CleanupSets("mine_")
END SUB

SUB CleanupSets(prefix)
    UO.UnsetDress(prefix + "travel")
    UO.UnsetDress(prefix + "battle")
END SUB
```

**매개변수 및 실행 설명:**

- 완전한 CleanupSets는 자신이 정한 두 이름을 지웁니다. prefix는 이름을 만들며 파일 경로가 아닙니다.

---

[ru](API-UO-UnsetDress) · [en](API-UO-UnsetDress-en) · [uk](API-UO-UnsetDress-uk) · [de](API-UO-UnsetDress-de) · [fr](API-UO-UnsetDress-fr) · [it](API-UO-UnsetDress-it) · [es](API-UO-UnsetDress-es) · [zh-tw](API-UO-UnsetDress-zh-tw) · [ja](API-UO-UnsetDress-ja) · [ko](API-UO-UnsetDress-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
