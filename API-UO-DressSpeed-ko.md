# UO.DressSpeed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

이 runtime의 장비 작업 간격을 읽거나 설정하여 서버 규칙에 맞게 요청을 보냅니다.

## 정확한 구문

```text
UO.DressSpeed() -> Any
UO.DressSpeed(value:Any) -> Any
```

## 매개변수

- `value` — 선택적 밀리초. 생략하면 읽고, 지정하면 10..10000으로 제한합니다. 처음 설정 전에는 0일 수 있지만 이 명령으로 0을 쓸 수는 없습니다.

## 반환값

인수 없음: Integer, 현재 밀리초. 인수 있음: Unit, 반환값 없음. 이후 UO.DressSpeed()를 별도로 읽으세요. Boolean이 아닙니다.

## 동작

- EquipItems/UnequipItems는 수락된 작업 뒤 다음 요소 전에 DressSpeed를 적용하고 Disarm/Undress는 사용 중인 슬롯마다 적용합니다. 수락된 벗기는 DropDelay도 따릅니다. 다른 runtime은 바뀌지 않으며 짧은 간격이 서버 규칙을 우회하지 않습니다.
- [UO.EquipItems](API-UO-EquipItems-ko) · [UO.UnequipItems](API-UO-UnequipItems-ko) · [UO.DressSpeed](API-UO-DressSpeed-ko) · [UO.DropDelay](API-UO-DropDelay-ko) · [UO.ObjAtLayerEx](API-UO-ObjAtLayerEx-ko)

### 내부 함수: 호출부터 결과까지

EquipItems/UnequipItems는 수락된 작업 뒤 다음 요소 전에 DressSpeed를 적용하고 Disarm/Undress는 사용 중인 슬롯마다 적용합니다. 수락된 벗기는 DropDelay도 따릅니다. 다른 runtime은 바뀌지 않으며 짧은 간격이 서버 규칙을 우회하지 않습니다.

#### 1. SetDressSpeed

선택적 밀리초. 생략하면 읽고, 지정하면 10..10000으로 제한합니다. 처음 설정 전에는 0일 수 있지만 이 명령으로 0을 쓸 수는 없습니다.

C# void: 반환값 없음.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 함수 `SetDressSpeed`.




## 예제

### DressSpeed — 1

```vb
# DressSpeed — 1
#
# 이 runtime의 장비 작업 간격을 읽거나 설정하여 서버 규칙에 맞게 요청을 보냅니다.
#
# 인수 없음: Integer, 현재 밀리초. 인수 있음: Unit, 반환값 없음. 이후 UO.DressSpeed()를 별도로 읽으세요. Boolean이 아닙니다.

SUB Main()
    # 현재 간격을 읽고 다음 세트의 최솟값을 선택합니다. 0은 아직 설정되지 않음입니다.

    VAR delay = UO.DressSpeed()
    IF delay < 350 THEN
        UO.DressSpeed(350)
    END IF
    RETURN UO.DressSpeed()
END SUB
```

**매개변수 및 실행 설명:**

- 현재 간격을 읽고 다음 세트의 최솟값을 선택합니다. 0은 아직 설정되지 않음입니다.

### DressSpeed — 2

```vb
# DressSpeed — 2
#
# 이 runtime의 장비 작업 간격을 읽거나 설정하여 서버 규칙에 맞게 요청을 보냅니다.
#
# 인수 없음: Integer, 현재 밀리초. 인수 있음: Unit, 반환값 없음. 이후 UO.DressSpeed()를 별도로 읽으세요. Boolean이 아닙니다.

SUB Main()
    # 350밀리초를 설정하고 따로 읽습니다. Setter는 Unit을 반환하므로 결과를 대입하지 않습니다.

    UO.DressSpeed(350)
    RETURN UO.DressSpeed()
END SUB
```

**매개변수 및 실행 설명:**

- 350밀리초를 설정하고 따로 읽습니다. Setter는 Unit을 반환하므로 결과를 대입하지 않습니다.

### DressSpeed — 3

```vb
# DressSpeed — 3
#
# 이 runtime의 장비 작업 간격을 읽거나 설정하여 서버 규칙에 맞게 요청을 보냅니다.
#
# 인수 없음: Integer, 현재 밀리초. 인수 있음: Unit, 반환값 없음. 이후 UO.DressSpeed()를 별도로 읽으세요. Boolean이 아닙니다.

SUB Main()
    # ConfigureDressDelay는 스크립트 설정을 받습니다. 15000은 10000밀리초로 제한되고 실제 저장값을 반환합니다.

    RETURN ConfigureDressDelay(15000)
END SUB

FUNCTION ConfigureDressDelay(requested)
    UO.DressSpeed(requested)
    RETURN UO.DressSpeed()
END FUNCTION
```

**매개변수 및 실행 설명:**

- ConfigureDressDelay는 스크립트 설정을 받습니다. 15000은 10000밀리초로 제한되고 실제 저장값을 반환합니다.

---

[ru](API-UO-DressSpeed) · [en](API-UO-DressSpeed-en) · [uk](API-UO-DressSpeed-uk) · [de](API-UO-DressSpeed-de) · [fr](API-UO-DressSpeed-fr) · [it](API-UO-DressSpeed-it) · [es](API-UO-DressSpeed-es) · [zh-tw](API-UO-DressSpeed-zh-tw) · [ja](API-UO-DressSpeed-ja) · [ko](API-UO-DressSpeed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
