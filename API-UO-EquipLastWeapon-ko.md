# UO.EquipLastWeapon

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

마지막으로 저장된 오른손, 왼손 아이템의 재장착을 요청합니다.

## 정확한 구문

```text
UO.EquipLastWeapon() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 반환 값이 없습니다.

## 동작

- Bridge는 _lastRightHand 및 _lastLeftHand를 저장합니다. 0이 아닌 오른쪽 serial는 Equip(OneHanded)로 전송되고, 0이 아닌 왼쪽은 Equip(TwoHanded)로 전송됩니다. 빈 항목은 건너뜁니다. 이는 서버에 의한 원자 확인 복구가 아닌 두 가지 가능한 요청입니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

마지막으로 저장된 오른손, 왼손 아이템의 재장착을 요청합니다. 이 단계에서는 `EquipLastWeapon`가 호출됩니다. Bridge는 _lastRightHand 및 _lastLeftHand를 저장합니다. 0이 아닌 오른쪽 serial는 Equip(OneHanded)로 전송되고, 0이 아닌 왼쪽은 Equip(TwoHanded)로 전송됩니다. 빈 항목은 건너뜁니다. 이는 서버에 의한 원자 확인 복구가 아닌 두 가지 가능한 요청입니다.

```csharp
case "equiplastweapon": bridge.EquipLastWeapon(); return InjectionValue.Unit;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. EquipLastWeapon

`EquipLastWeapon` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void EquipLastWeapon()
        {
            if (_lastRightHand != 0) Equip((int)Layer.OneHanded, _lastRightHand);
            if (_lastLeftHand != 0) Equip((int)Layer.TwoHanded, _lastLeftHand);
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `EquipLastWeapon`.

외부 명령의 결과: Unit - 반환 값이 없습니다.


## 예제

### 무기 복원

```vb
# 무기 복원
#
# 마지막으로 저장된 오른손, 왼손 아이템의 재장착을 요청합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 저장된 bridge serial 손만 사용됩니다.

    # 저장된 bridge serial 손만 사용됩니다.
    UO.EquipLastWeapon()
END SUB
```

**매개변수 및 실행 설명:**

- 저장된 bridge serial 손만 사용됩니다.

### 연결이 있는 경우

```vb
# 연결이 있는 경우
#
# 마지막으로 저장된 오른손, 왼손 아이템의 재장착을 요청합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 요청이 전송되기 전에 연결 테스트가 수행됩니다.

    # 요청이 전송되기 전에 연결 테스트가 수행됩니다.
    IF UO.Connected THEN
        UO.EquipLastWeapon()
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 요청이 전송되기 전에 연결 테스트가 수행됩니다.

### 복구 절차

```vb
# 복구 절차
#
# 마지막으로 저장된 오른손, 왼손 아이템의 재장착을 요청합니다.
#
# Unit - 반환 값이 없습니다.

SUB RestoreWeapons()
    # 장비 확인을 반환하지 않습니다.
    UO.EquipLastWeapon()
END SUB

SUB Main()
    # 완전히 선언된 helper는 한 세트의 손이 복원되도록 합니다.

    RestoreWeapons()
END SUB
```

**매개변수 및 실행 설명:**

- 완전히 선언된 helper는 한 세트의 손이 복원되도록 합니다.

---

[ru](API-UO-EquipLastWeapon) · [en](API-UO-EquipLastWeapon-en) · [uk](API-UO-EquipLastWeapon-uk) · [de](API-UO-EquipLastWeapon-de) · [fr](API-UO-EquipLastWeapon-fr) · [it](API-UO-EquipLastWeapon-it) · [es](API-UO-EquipLastWeapon-es) · [zh-tw](API-UO-EquipLastWeapon-zh-tw) · [ja](API-UO-EquipLastWeapon-ja) · [ko](API-UO-EquipLastWeapon-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
