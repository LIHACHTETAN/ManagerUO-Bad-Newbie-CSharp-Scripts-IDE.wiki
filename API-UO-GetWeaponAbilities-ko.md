# UO.GetWeaponAbilities

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

Bridge는 Player.Abilities를 읽고 ((byte)value & 0x7F)를 적용하고 양수 ID를 원래 순서로 저장합니다.

## 정확한 구문

```text
UO.GetWeaponAbilities() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

Array 현재 무기의 긍정적인 Integer ID 능력입니다. 높은 플래그 0x80가 제거됩니다. 0 값은 제외됩니다. Player가 없으면 빈 배열입니다.

## 동작

- Bridge는 Player.Abilities를 읽고 ((byte)value & 0x7F)를 적용하고 양수 ID를 원래 순서로 저장합니다. 활성 모드의 사실이나 이름이 아닌 사용 가능한 ID를 반환합니다.
- 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. GetWeaponAbilities

Bridge는 Player.Abilities를 읽고 ((byte)value & 0x7F)를 적용하고 양수 ID를 원래 순서로 저장합니다.

Bridge는 Player.Abilities를 읽고 ((byte)value & 0x7F)를 적용하고 양수 ID를 원래 순서로 저장합니다. 활성 모드의 사실이나 이름이 아닌 사용 가능한 ID를 반환합니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetWeaponAbilities`.

#### 2. GetWeaponAbilities

Bridge는 Player.Abilities를 읽고 ((byte)value & 0x7F)를 적용하고 양수 ID를 원래 순서로 저장합니다. 활성 모드의 사실이나 이름이 아닌 사용 가능한 ID를 반환합니다.

Array 현재 무기의 긍정적인 Integer ID 능력입니다. 높은 플래그 0x80가 제거됩니다. 0 값은 제외됩니다. Player가 없으면 빈 배열입니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetWeaponAbilities`.

현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# Bridge는 Player.Abilities를 읽고, ((byte)value & 0x7F)를 적용하고, 양수 ID를
# 원래 주문.
#
# Array 현재 무기의 긍정적인 Integer ID 능력입니다. 높은 플래그 0x80가 제거됩니다. 제로
# 값은 제외됩니다. Player가 없으면 빈 배열입니다.

Sub Main()
    # Bridge는 Player.Abilities를 읽고, ((byte)value & 0x7F)를 적용하고, 양수 ID를
    # 원래 주문.

    # Bridge는 Player.Abilities를 읽고 ((byte)value & 0x7F)를 적용하고 양수 ID를 원래 순서로 저장합니다.
    Dim abilities = UO.GetWeaponAbilities()
    UO.Print(UO.GetArrayLength(abilities))
End Sub
```

**매개변수 및 실행 설명:**

- Bridge는 Player.Abilities를 읽고 ((byte)value & 0x7F)를 적용하고 양수 ID를 원래 순서로 저장합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# Bridge는 Player.Abilities를 읽고, ((byte)value & 0x7F)를 적용하고, 양수 ID를
# 원래 주문.
#
# Array 현재 무기의 긍정적인 Integer ID 능력입니다. 높은 플래그 0x80가 제거됩니다. 제로
# 값은 제외됩니다. Player가 없으면 빈 배열입니다.

Sub Main()
    # Bridge는 Player.Abilities를 읽고, ((byte)value & 0x7F)를 적용하고, 양수 ID를
    # 원래 주문. 활성 모드의 사실이나 이름이 아닌 사용 가능한 ID를 반환합니다.

    # Bridge는 Player.Abilities를 읽고 ((byte)value & 0x7F)를 적용하고 양수 ID를 원래 순서로 저장합니다. 활성 모드의 사실이나 이름이 아닌 사용 가능한 ID를 반환합니다.
    Dim abilities = UO.GetWeaponAbilities()
    If UO.GetArrayLength(abilities) > 0 Then
        UO.Print(UO.GetAbilityName(abilities[0]))
    End If
End Sub
```

**매개변수 및 실행 설명:**

- Bridge는 Player.Abilities를 읽고 ((byte)value & 0x7F)를 적용하고 양수 ID를 원래 순서로 저장합니다. 활성 모드의 사실이나 이름이 아닌 사용 가능한 ID를 반환합니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# Bridge는 Player.Abilities를 읽고, ((byte)value & 0x7F)를 적용하고, 양수 ID를
# 원래 주문.
#
# Array 현재 무기의 긍정적인 Integer ID 능력입니다. 높은 플래그 0x80가 제거됩니다. 제로
# 값은 제외됩니다. Player가 없으면 빈 배열입니다.

Sub Main()
    # 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 별도의
    # 판독값은 다양한 상태를 볼 수 있습니다.

    # 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.
    Dim before = UO.GetWeaponAbilities()
    UO.Wait(500)
    Dim after = UO.GetWeaponAbilities()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**매개변수 및 실행 설명:**

- 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

---

[ru](API-UO-GetWeaponAbilities) · [en](API-UO-GetWeaponAbilities-en) · [uk](API-UO-GetWeaponAbilities-uk) · [de](API-UO-GetWeaponAbilities-de) · [fr](API-UO-GetWeaponAbilities-fr) · [it](API-UO-GetWeaponAbilities-it) · [es](API-UO-GetWeaponAbilities-es) · [zh-tw](API-UO-GetWeaponAbilities-zh-tw) · [ja](API-UO-GetWeaponAbilities-ja) · [ko](API-UO-GetWeaponAbilities-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
