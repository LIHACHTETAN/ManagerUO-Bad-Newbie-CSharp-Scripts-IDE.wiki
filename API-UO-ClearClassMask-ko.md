# UO.ClearClassMask

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

현재 스크립트 runtime의 하나의 사용자 정의 장비 규칙 또는 모든 규칙을 제거합니다. 세트를 재구성하거나 임시 우선순위를 비활성화하기 전에 유용합니다.

## 정확한 구문

```text
UO.ClearClassMask() -> Integer
UO.ClearClassMask(name:Any) -> Integer
```

## 매개변수

- `name` — SetClassMask에 전달된 선택적 이름입니다. 사례는 중요하지 않습니다. 인수가 없으면 이 runtime에 대한 모든 규칙이 삭제됩니다. 이것은 우선순위 문자열이 아닙니다. 여기서는 "mage|tank"가 허용되지 않습니다. 한 번에 하나씩 제거하거나 인수 없이 호출하세요.

## 반환값

Integer — 삭제된 규칙 수. 1라는 이름은 삭제됨을 의미하며 0는 그러한 규칙이 없었습니다. 부울 플래그가 아닌 인수 없이 0..N를 반환합니다. 따라서 전체 결과를 true가 아닌 > 0와 비교하십시오.

## 동작

- 이미 전송된 공격을 취소하지 않으며 스크립트를 중지하지 않습니다. 캐릭터 장비는 변경되지 않습니다.
- 삭제 후에도 이름은 다음 AttackNearest에 알려지지 않은 상태로 유지됩니다. classMask에서도 제거하거나 다시 등록하십시오. 알 수 없는 이름은 모든 선택을 차단합니다.
- 다른 사람의 runtime 및 해당 규칙은 영향을 받지 않습니다. 클래스가 없는 일반 검색의 경우 빈 필수복 세트보다는 classMask=-1를 사용하세요.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. ClearClassMask

항목을 삭제하거나 잠겨 있는 이 runtime의 사전을 지웁니다.

삭제된 레코드 수를 반환합니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `ClearClassMask`.

이미 진행 중인 선택 규칙의 스냅샷은 변경되지 않습니다. 다음 호출에는 새로운 세트가 표시됩니다.


## 예제

### 임시 클래스를 제거하고 나머지 클래스를 사용하십시오.

```vb
SUB Main()
    UO.SetClassMask("временный", 0x13B2)
    UO.SetClassMask("основной", 0x1415)
    UO.ClearClassMask("временный")
    # 행에는 삭제된 이름이 더 이상 포함되지 않습니다.
    VAR enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "основной", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("main_enemy", enemy)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 제거해도 무기가 바뀌거나 전투가 끝나지는 않습니다. 추가 분류만 변경됩니다.

### 다른 작업에 대한 모든 규칙을 다시 생성

```vb
SUB Main()
    # 이 runtime의 이전 규칙만 삭제한 다음 새 규칙을 만듭니다.
    UO.SetClassMask("старый_набор", 0x13B2)
    VAR removed = UO.ClearClassMask()
    UO.SetClassMask("новый_набор", 0x0F50)
    VAR enemy = UO.AttackNearest(5, 8, -1, 4, true, -1, "новый_набор", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("new_enemy", enemy)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- removed — 삭제된 규칙 수. 클라이언트를 다시 시작하지 않고도 동일한 runtime에 새 세트가 생성됩니다.

### 규칙을 재설정하고 가장 가까운 일반 대상으로 이동하세요.

```vb
SUB Main()
    # 재설정해도 이전 공격이 취소되지는 않습니다. 그것은 미래의 선택에 영향을 미칩니다.
    UO.SetClassMask("по_одежде", 0x13C4)
    UO.ClearClassMask()
    VAR classes = -1 # 의류 필터를 명시적으로 비활성화합니다.
    VAR enemy = UO.AttackNearest(5, 5, -1, 4, true, -1, classes, true, true)
    IF enemy <> 0 THEN
        UO.AddObject("enemy_without_classes", enemy)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 원격 이름을 전달하지 마십시오. 결과는 0입니다. -1는 의류만 비활성화합니다. 다른 필터는 계속 작동합니다.

---

[ru](API-UO-ClearClassMask) · [en](API-UO-ClearClassMask-en) · [uk](API-UO-ClearClassMask-uk) · [de](API-UO-ClearClassMask-de) · [fr](API-UO-ClearClassMask-fr) · [it](API-UO-ClearClassMask-it) · [es](API-UO-ClearClassMask-es) · [zh-tw](API-UO-ClearClassMask-zh-tw) · [ja](API-UO-ClearClassMask-ja) · [ko](API-UO-ClearClassMask-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
