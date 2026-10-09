# UO.GListSet

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

이름 있는 값을 임시 목록에 저장합니다. 전리품 규칙의 graphic이나 처리 횟수에 사용합니다.

## 정확한 구문

```text
UO.GListSet(nameValue:Any, value:Any) -> Unit
```

## 매개변수

- `nameValue` — Any는 문자열로 변환됩니다. 대소문자를 구분하지 않아 bandage와 BANDAGE는 같은 키입니다. 빈 이름도 허용되지만 비어 있지 않은 이름을 권장합니다.
- `value` — Any는 BASIC 값과 형식을 유지합니다. graphic/카운터는 Integer, 모드는 String 등입니다. 게임 아이템을 생성하지 않습니다.

## 반환값

Unit: 반환값이 없습니다.

## 동작

- 목록은 한 runtime 인스턴스에 속합니다. 별도 스크립트 실행은 별도 목록을 사용합니다. 파일에 쓰거나 프로필 저장 상태에 포함하지 않으며 새 runtime은 빈 목록으로 시작합니다. VAR/Dim 및 UO.SetGlobal과 별개입니다.
- 새 이름은 끝에 추가됩니다. 같은 이름을 쓰면 원래 위치에서 값과 대소문자를 교체합니다. 읽기는 삭제하지 않습니다. 고정 인덱스가 필요한 순회 중에는 비우거나 추가하지 마세요.
- 로컬 연산이며 패킷, 아이템 검색, 대기가 없습니다. Set/Get은 선형 검색이므로 큰 집합에는 Dictionary를 권장합니다. 이 계열에는 단일 키 삭제 명령이 없고 Clear는 모두 삭제합니다.

### 내부 함수: 호출부터 결과까지

이름 있는 값을 임시 목록에 저장합니다. 전리품 규칙의 graphic이나 처리 횟수에 사용합니다.

#### 1. GListSet

GListSet: 이름 ToString, FindIndex/OrdinalIgnoreCase, 쌍 교체 또는 Add.

Unit: 반환값이 없습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 함수 `GListSet`.

목록은 한 runtime 인스턴스에 속합니다. 별도 스크립트 실행은 별도 목록을 사용합니다. 파일에 쓰거나 프로필 저장 상태에 포함하지 않으며 새 runtime은 빈 목록으로 시작합니다. VAR/Dim 및 UO.SetGlobal과 별개입니다.


## 예제

### GListSet — 1

```vb
# GListSet — 1
#
# 이름 있는 값을 임시 목록에 저장합니다. 전리품 규칙의 graphic이나 처리 횟수에 사용합니다.
#
# Unit: 반환값이 없습니다.

SUB Main()
    # bandage/gold는 규칙 이름이며 숫자는 graphic입니다. BANDAGE는 첫 항목을 교체하며 셋째를 만들지 않습니다.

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

- bandage/gold는 규칙 이름이며 숫자는 graphic입니다. BANDAGE는 첫 항목을 교체하며 셋째를 만들지 않습니다.

### GListSet — 2

```vb
# GListSet — 2
#
# 이름 있는 값을 임시 목록에 저장합니다. 전리품 규칙의 graphic이나 처리 횟수에 사용합니다.
#
# Unit: 반환값이 없습니다.

SUB Main()
    # processed는 세 번 반복해 0에서 3이 됩니다. 아이템은 이동하지 않습니다.

    UO.GListClear()
    UO.GListSet("processed", 0)
    FOR VAR i = 1 TO 3
        UO.GListSet("processed", UO.GListGet("processed") + 1)
    NEXT
    UO.Print("Recorded count: " + CStr(UO.GListGet("processed")))
END SUB
```

**매개변수 및 실행 설명:**

- processed는 세 번 반복해 0에서 3이 됩니다. 아이템은 이동하지 않습니다.

### GListSet — 3

```vb
# GListSet — 3
#
# 이름 있는 값을 임시 목록에 저장합니다. 전리품 규칙의 graphic이나 처리 횟수에 사용합니다.
#
# Unit: 반환값이 없습니다.

SUB Main()
    # mode는 문자열, limit는 숫자 2입니다. 조건으로 분기를 선택하고 두 번으로 제한합니다.

    UO.GListClear()
    UO.GListSet("mode", "inspect")
    UO.GListSet("limit", 2)
    IF UO.GListGet("mode") = "inspect" THEN
        FOR VAR i = 1 TO UO.GListGet("limit")
            UO.Print("Inspect batch: " + CStr(i))
        NEXT
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- mode는 문자열, limit는 숫자 2입니다. 조건으로 분기를 선택하고 두 번으로 제한합니다.

---

[ru](API-UO-GListSet) · [en](API-UO-GListSet-en) · [uk](API-UO-GListSet-uk) · [de](API-UO-GListSet-de) · [fr](API-UO-GListSet-fr) · [it](API-UO-GListSet-it) · [es](API-UO-GListSet-es) · [zh-tw](API-UO-GListSet-zh-tw) · [ja](API-UO-GListSet-ja) · [ko](API-UO-GListSet-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
