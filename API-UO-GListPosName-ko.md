# UO.GListPosName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

위치로 항목 이름을 읽어 규칙을 순회합니다.

## 정확한 구문

```text
UO.GListPosName(index:Integer) -> String
```

## 매개변수

- `index` — 0부터 GListSize()-1까지의 Integer입니다. serial, graphic, 스택 수량이 아닙니다.

## 반환값

String: 마지막에 저장한 대소문자의 이름입니다. 잘못된 인덱스나 빈 키는 ""입니다.

## 동작

- 목록은 한 runtime 인스턴스에 속합니다. 별도 스크립트 실행은 별도 목록을 사용합니다. 파일에 쓰거나 프로필 저장 상태에 포함하지 않으며 새 runtime은 빈 목록으로 시작합니다. VAR/Dim 및 UO.SetGlobal과 별개입니다.
- 새 이름은 끝에 추가됩니다. 같은 이름을 쓰면 원래 위치에서 값과 대소문자를 교체합니다. 읽기는 삭제하지 않습니다. 고정 인덱스가 필요한 순회 중에는 비우거나 추가하지 마세요.
- 로컬 연산이며 패킷, 아이템 검색, 대기가 없습니다. Set/Get은 선형 검색이므로 큰 집합에는 Dictionary를 권장합니다. 이 계열에는 단일 키 삭제 명령이 없고 Clear는 모두 삭제합니다.

### 내부 함수: 호출부터 결과까지

위치로 항목 이름을 읽어 규칙을 순회합니다.

#### 1. GListPosName

GListPosName은 0 <= index < Count이면 Key, 아니면 String.Empty입니다.

String: 마지막에 저장한 대소문자의 이름입니다. 잘못된 인덱스나 빈 키는 ""입니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 함수 `GListPosName`.

목록은 한 runtime 인스턴스에 속합니다. 별도 스크립트 실행은 별도 목록을 사용합니다. 파일에 쓰거나 프로필 저장 상태에 포함하지 않으며 새 runtime은 빈 목록으로 시작합니다. VAR/Dim 및 UO.SetGlobal과 별개입니다.


## 예제

### GListPosName — 1

```vb
# GListPosName — 1
#
# 위치로 항목 이름을 읽어 규칙을 순회합니다.
#
# String: 마지막에 저장한 대소문자의 이름입니다. 잘못된 인덱스나 빈 키는 ""입니다.

SUB Main()
    # 인덱스 0은 첫 규칙입니다. 먼저 비어 있지 않은지 확인합니다.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    IF UO.GListSize() > 0 THEN
        VAR first = UO.GListPosName(0)
        UO.Print("First rule: " + first)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 인덱스 0은 첫 규칙입니다. 먼저 비어 있지 않은지 확인합니다.

### GListPosName — 2

```vb
# GListPosName — 2
#
# 위치로 항목 이름을 읽어 규칙을 순회합니다.
#
# String: 마지막에 저장한 대소문자의 이름입니다. 잘못된 인덱스나 빈 키는 ""입니다.

SUB Main()
    # HasEntry는 저장된 0 카운터에 TRUE, 없는 이름에 FALSE를 반환합니다.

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

- HasEntry는 저장된 0 카운터에 TRUE, 없는 이름에 FALSE를 반환합니다.

### GListPosName — 3

```vb
# GListPosName — 3
#
# 위치로 항목 이름을 읽어 규칙을 순회합니다.
#
# String: 마지막에 저장한 대소문자의 이름입니다. 잘못된 인덱스나 빈 키는 ""입니다.

SUB Main()
    # 첫 이름의 표기는 BANDAGE로 바뀌고 gold는 둘째로 유지됩니다.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    UO.GListSet("BANDAGE", 0x0E21)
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

- 첫 이름의 표기는 BANDAGE로 바뀌고 gold는 둘째로 유지됩니다.

---

[ru](API-UO-GListPosName) · [en](API-UO-GListPosName-en) · [uk](API-UO-GListPosName-uk) · [de](API-UO-GListPosName-de) · [fr](API-UO-GListPosName-fr) · [it](API-UO-GListPosName-it) · [es](API-UO-GListPosName-es) · [zh-tw](API-UO-GListPosName-zh-tw) · [ja](API-UO-GListPosName-ja) · [ko](API-UO-GListPosName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
