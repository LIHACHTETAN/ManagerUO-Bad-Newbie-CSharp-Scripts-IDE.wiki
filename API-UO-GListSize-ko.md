# UO.GListSize

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

빈 목록 확인이나 순회 범위에 사용할 항목 수를 읽습니다.

## 정확한 구문

```text
UO.GListSize() -> Integer
```

## 매개변수

매개변수가 없습니다.

## 반환값

Integer >= 0: 고유 이름 수이며 아이템 수나 스택 단위 수가 아닙니다.

## 동작

- 목록은 한 runtime 인스턴스에 속합니다. 별도 스크립트 실행은 별도 목록을 사용합니다. 파일에 쓰거나 프로필 저장 상태에 포함하지 않으며 새 runtime은 빈 목록으로 시작합니다. VAR/Dim 및 UO.SetGlobal과 별개입니다.
- 새 이름은 끝에 추가됩니다. 같은 이름을 쓰면 원래 위치에서 값과 대소문자를 교체합니다. 읽기는 삭제하지 않습니다. 고정 인덱스가 필요한 순회 중에는 비우거나 추가하지 마세요.
- 로컬 연산이며 패킷, 아이템 검색, 대기가 없습니다. Set/Get은 선형 검색이므로 큰 집합에는 Dictionary를 권장합니다. 이 계열에는 단일 키 삭제 명령이 없고 Clear는 모두 삭제합니다.

### 내부 함수: 호출부터 결과까지

빈 목록 확인이나 순회 범위에 사용할 항목 수를 읽습니다.

#### 1. GListSize

GListSize는 globalList.Count를 읽습니다.

Integer >= 0: 고유 이름 수이며 아이템 수나 스택 단위 수가 아닙니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 함수 `GListSize`.

목록은 한 runtime 인스턴스에 속합니다. 별도 스크립트 실행은 별도 목록을 사용합니다. 파일에 쓰거나 프로필 저장 상태에 포함하지 않으며 새 runtime은 빈 목록으로 시작합니다. VAR/Dim 및 UO.SetGlobal과 별개입니다.


## 예제

### GListSize — 1

```vb
# GListSize — 1
#
# 빈 목록 확인이나 순회 범위에 사용할 항목 수를 읽습니다.
#
# Integer >= 0: 고유 이름 수이며 아이템 수나 스택 단위 수가 아닙니다.

SUB Main()
    # 빈 목록은 규칙 처리 전에 프로시저를 끝냅니다.

    UO.GListClear()
    IF UO.GListSize() = 0 THEN
        UO.Print("No batch rules; stop here")
        RETURN
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 빈 목록은 규칙 처리 전에 프로시저를 끝냅니다.

### GListSize — 2

```vb
# GListSize — 2
#
# 빈 목록 확인이나 순회 범위에 사용할 항목 수를 읽습니다.
#
# Integer >= 0: 고유 이름 수이며 아이템 수나 스택 단위 수가 아닙니다.

SUB Main()
    # 인덱스 0과 1만 유효하며 i < Size는 2를 읽지 않게 합니다.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR i = 0
    WHILE i < UO.GListSize()
        VAR name = UO.GListPosName(i)
        VAR graphic = UO.GListPosValue(i)
        UO.Print(name + " | graphic: " + CStr(graphic))
        i = i + 1
    WEND
END SUB
```

**매개변수 및 실행 설명:**

- 인덱스 0과 1만 유효하며 i < Size는 2를 읽지 않게 합니다.

### GListSize — 3

```vb
# GListSize — 3
#
# 빈 목록 확인이나 순회 범위에 사용할 항목 수를 읽습니다.
#
# Integer >= 0: 고유 이름 수이며 아이템 수나 스택 단위 수가 아닙니다.

SUB Main()
    # BANDAGE를 교체해도 Size는 2입니다.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR before = UO.GListSize()
    UO.GListSet("BANDAGE", 0x0E21)
    IF UO.GListSize() = before THEN
        UO.Print("Existing rule updated without an extra entry")
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- BANDAGE를 교체해도 Size는 2입니다.

---

[ru](API-UO-GListSize) · [en](API-UO-GListSize-en) · [uk](API-UO-GListSize-uk) · [de](API-UO-GListSize-de) · [fr](API-UO-GListSize-fr) · [it](API-UO-GListSize-it) · [es](API-UO-GListSize-es) · [zh-tw](API-UO-GListSize-zh-tw) · [ja](API-UO-GListSize-ja) · [ko](API-UO-GListSize-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
