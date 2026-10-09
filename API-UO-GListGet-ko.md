# UO.GListGet

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

이름으로 임시 규칙이나 카운터를 읽습니다.

## 정확한 구문

```text
UO.GListGet(nameValue:Any) -> Any
```

## 매개변수

- `nameValue` — Any는 문자열로 변환됩니다. 대소문자를 구분하지 않아 bandage와 BANDAGE는 같은 키입니다. 빈 이름도 허용되지만 비어 있지 않은 이름을 권장합니다.

## 반환값

Any: 저장한 값과 형식입니다. 키가 없으면 Integer 0이므로 저장된 0과 결과만으로 구별할 수 없습니다.

## 동작

- 목록은 한 runtime 인스턴스에 속합니다. 별도 스크립트 실행은 별도 목록을 사용합니다. 파일에 쓰거나 프로필 저장 상태에 포함하지 않으며 새 runtime은 빈 목록으로 시작합니다. VAR/Dim 및 UO.SetGlobal과 별개입니다.
- 새 이름은 끝에 추가됩니다. 같은 이름을 쓰면 원래 위치에서 값과 대소문자를 교체합니다. 읽기는 삭제하지 않습니다. 고정 인덱스가 필요한 순회 중에는 비우거나 추가하지 마세요.
- 로컬 연산이며 패킷, 아이템 검색, 대기가 없습니다. Set/Get은 선형 검색이므로 큰 집합에는 Dictionary를 권장합니다. 이 계열에는 단일 키 삭제 명령이 없고 Clear는 모두 삭제합니다.

### 내부 함수: 호출부터 결과까지

이름으로 임시 규칙이나 카운터를 읽습니다.

#### 1. GListGet

GListGet: 이름 검색 후 Value 또는 InjectionValue.Zero.

Any: 저장한 값과 형식입니다. 키가 없으면 Integer 0이므로 저장된 0과 결과만으로 구별할 수 없습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 함수 `GListGet`.

목록은 한 runtime 인스턴스에 속합니다. 별도 스크립트 실행은 별도 목록을 사용합니다. 파일에 쓰거나 프로필 저장 상태에 포함하지 않으며 새 runtime은 빈 목록으로 시작합니다. VAR/Dim 및 UO.SetGlobal과 별개입니다.


## 예제

### GListGet — 1

```vb
# GListGet — 1
#
# 이름으로 임시 규칙이나 카운터를 읽습니다.
#
# Any: 저장한 값과 형식입니다. 키가 없으면 Integer 0이므로 저장된 0과 결과만으로 구별할 수 없습니다.

SUB Main()
    # BANDAGE로 bandage를 찾습니다. 0x0E21은 붕대 graphic이며 serial이 아닙니다.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR graphic = UO.GListGet("BANDAGE")
    IF graphic = 0x0E21 THEN
        UO.Print("Bandage rule selected")
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- BANDAGE로 bandage를 찾습니다. 0x0E21은 붕대 graphic이며 serial이 아닙니다.

### GListGet — 2

```vb
# GListGet — 2
#
# 이름으로 임시 규칙이나 카운터를 읽습니다.
#
# Any: 저장한 값과 형식입니다. 키가 없으면 Integer 0이므로 저장된 0과 결과만으로 구별할 수 없습니다.

SUB Main()
    # 완전한 HasEntry 함수는 ASCII 이름을 순회해 저장된 0과 키 부재를 구별합니다.

    UO.GListClear()
    UO.GListSet("processed", 0)
    IF HasEntry("processed") THEN
        VAR count = UO.GListGet("processed")
        UO.Print("Recorded count: " + CStr(count))
    END IF
    IF NOT HasEntry("missing") THEN
        UO.Print("No entry named missing")
    END IF
END SUB

FUNCTION HasEntry(name)
    VAR i = 0
    WHILE i < UO.GListSize()
        IF UCase(UO.GListPosName(i)) = UCase(name) THEN
            RETURN TRUE
        END IF
        i = i + 1
    WEND
    RETURN FALSE
END FUNCTION
```

**매개변수 및 실행 설명:**

- 완전한 HasEntry 함수는 ASCII 이름을 순회해 저장된 0과 키 부재를 구별합니다.

### GListGet — 3

```vb
# GListGet — 3
#
# 이름으로 임시 규칙이나 카운터를 읽습니다.
#
# Any: 저장한 값과 형식입니다. 키가 없으면 Integer 0이므로 저장된 0과 결과만으로 구별할 수 없습니다.

SUB Main()
    # delay는 밀리초입니다. 50–5000 범위를 확인하여 WAIT(350)을 수행합니다.

    UO.GListClear()
    UO.GListSet("delay", 350)
    VAR delayMs = UO.GListGet("delay")
    IF delayMs >= 50 AND delayMs <= 5000 THEN
        WAIT(delayMs)
    ELSE
        UO.Print("Delay outside the accepted range")
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- delay는 밀리초입니다. 50–5000 범위를 확인하여 WAIT(350)을 수행합니다.

---

[ru](API-UO-GListGet) · [en](API-UO-GListGet-en) · [uk](API-UO-GListGet-uk) · [de](API-UO-GListGet-de) · [fr](API-UO-GListGet-fr) · [it](API-UO-GListGet-it) · [es](API-UO-GListGet-es) · [zh-tw](API-UO-GListGet-zh-tw) · [ja](API-UO-GListGet-ja) · [ko](API-UO-GListGet-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
