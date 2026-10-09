# UO.GListPosValue

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

위치로 값을 읽습니다. 저장한 graphic 등에 사용합니다.

## 정확한 구문

```text
UO.GListPosValue(index:Integer) -> Any
```

## 매개변수

- `index` — 0부터 GListSize()-1까지의 Integer입니다. serial, graphic, 스택 수량이 아닙니다.

## 반환값

Any: 저장한 형식의 값입니다. 잘못된 인덱스는 Integer 0이며 실제 0도 유효하므로 범위를 확인하세요.

## 동작

- 목록은 한 runtime 인스턴스에 속합니다. 별도 스크립트 실행은 별도 목록을 사용합니다. 파일에 쓰거나 프로필 저장 상태에 포함하지 않으며 새 runtime은 빈 목록으로 시작합니다. VAR/Dim 및 UO.SetGlobal과 별개입니다.
- 새 이름은 끝에 추가됩니다. 같은 이름을 쓰면 원래 위치에서 값과 대소문자를 교체합니다. 읽기는 삭제하지 않습니다. 고정 인덱스가 필요한 순회 중에는 비우거나 추가하지 마세요.
- 로컬 연산이며 패킷, 아이템 검색, 대기가 없습니다. Set/Get은 선형 검색이므로 큰 집합에는 Dictionary를 권장합니다. 이 계열에는 단일 키 삭제 명령이 없고 Clear는 모두 삭제합니다.

### 내부 함수: 호출부터 결과까지

위치로 값을 읽습니다. 저장한 graphic 등에 사용합니다.

#### 1. GListPosValue

GListPosValue는 같은 범위를 검사해 Value 또는 InjectionValue.Zero를 반환합니다.

Any: 저장한 형식의 값입니다. 잘못된 인덱스는 Integer 0이며 실제 0도 유효하므로 범위를 확인하세요.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 함수 `GListPosValue`.

목록은 한 runtime 인스턴스에 속합니다. 별도 스크립트 실행은 별도 목록을 사용합니다. 파일에 쓰거나 프로필 저장 상태에 포함하지 않으며 새 runtime은 빈 목록으로 시작합니다. VAR/Dim 및 UO.SetGlobal과 별개입니다.


## 예제

### GListPosValue — 1

```vb
# GListPosValue — 1
#
# 위치로 값을 읽습니다. 저장한 graphic 등에 사용합니다.
#
# Any: 저장한 형식의 값입니다. 잘못된 인덱스는 Integer 0이며 실제 0도 유효하므로 범위를 확인하세요.

SUB Main()
    # 인덱스 1은 둘째 규칙 gold입니다. 먼저 범위를 확인합니다.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR index = 1
    IF index >= 0 AND index < UO.GListSize() THEN
        VAR graphic = UO.GListPosValue(index)
        UO.Print("Second rule graphic: " + CStr(graphic))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 인덱스 1은 둘째 규칙 gold입니다. 먼저 범위를 확인합니다.

### GListPosValue — 2

```vb
# GListPosValue — 2
#
# 위치로 값을 읽습니다. 저장한 graphic 등에 사용합니다.
#
# Any: 저장한 형식의 값입니다. 잘못된 인덱스는 Integer 0이며 실제 0도 유효하므로 범위를 확인하세요.

SUB Main()
    # 반복은 규칙 안의 graphic을 찾습니다. 월드 아이템을 검색하거나 게임 요청을 보내지 않습니다.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR total = UO.GListSize()
    VAR i = 0
    WHILE i < total
        VAR graphic = UO.GListPosValue(i)
        IF graphic = 0x0E21 THEN
            UO.Print("Bandage rule at index " + CStr(i))
        END IF
        i = i + 1
    WEND
END SUB
```

**매개변수 및 실행 설명:**

- 반복은 규칙 안의 graphic을 찾습니다. 월드 아이템을 검색하거나 게임 요청을 보내지 않습니다.

### GListPosValue — 3

```vb
# GListPosValue — 3
#
# 위치로 값을 읽습니다. 저장한 graphic 등에 사용합니다.
#
# Any: 저장한 형식의 값입니다. 잘못된 인덱스는 Integer 0이며 실제 0도 유효하므로 범위를 확인하세요.

SUB Main()
    # 인덱스 0이 존재하므로 0은 유효한 카운터이며 부재를 뜻하지 않습니다.

    UO.GListClear()
    UO.GListSet("processed", 0)
    VAR index = 0
    IF index < UO.GListSize() THEN
        VAR count = UO.GListPosValue(index)
        UO.Print("Valid zero count: " + CStr(count))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 인덱스 0이 존재하므로 0은 유효한 카운터이며 부재를 뜻하지 않습니다.

---

[ru](API-UO-GListPosValue) · [en](API-UO-GListPosValue-en) · [uk](API-UO-GListPosValue-uk) · [de](API-UO-GListPosValue-de) · [fr](API-UO-GListPosValue-fr) · [it](API-UO-GListPosValue-it) · [es](API-UO-GListPosValue-es) · [zh-tw](API-UO-GListPosValue-zh-tw) · [ja](API-UO-GListPosValue-ja) · [ko](API-UO-GListPosValue-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
