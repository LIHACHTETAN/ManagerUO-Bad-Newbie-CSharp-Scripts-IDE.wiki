# UO.GListClear

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

다음 작업 전에 임시 목록 전체를 비웁니다.

## 정확한 구문

```text
UO.GListClear() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit: 반환값 없음. 이후 Size는 0입니다.

## 동작

- 목록은 한 runtime 인스턴스에 속합니다. 별도 스크립트 실행은 별도 목록을 사용합니다. 파일에 쓰거나 프로필 저장 상태에 포함하지 않으며 새 runtime은 빈 목록으로 시작합니다. VAR/Dim 및 UO.SetGlobal과 별개입니다.
- 새 이름은 끝에 추가됩니다. 같은 이름을 쓰면 원래 위치에서 값과 대소문자를 교체합니다. 읽기는 삭제하지 않습니다. 고정 인덱스가 필요한 순회 중에는 비우거나 추가하지 마세요.
- 로컬 연산이며 패킷, 아이템 검색, 대기가 없습니다. Set/Get은 선형 검색이므로 큰 집합에는 Dictionary를 권장합니다. 이 계열에는 단일 키 삭제 명령이 없고 Clear는 모두 삭제합니다.

### 내부 함수: 호출부터 결과까지

다음 작업 전에 임시 목록 전체를 비웁니다.

#### 1. GListClear

GListClear는 private globalList의 Clear를 호출합니다.

Unit: 반환값 없음. 이후 Size는 0입니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 함수 `GListClear`.

목록은 한 runtime 인스턴스에 속합니다. 별도 스크립트 실행은 별도 목록을 사용합니다. 파일에 쓰거나 프로필 저장 상태에 포함하지 않으며 새 runtime은 빈 목록으로 시작합니다. VAR/Dim 및 UO.SetGlobal과 별개입니다.


## 예제

### GListClear — 1

```vb
# GListClear — 1
#
# 다음 작업 전에 임시 목록 전체를 비웁니다.
#
# Unit: 반환값 없음. 이후 Size는 0입니다.

SUB Main()
    # Clear는 두 규칙을 지우고 Size로 빈 상태를 확인합니다. 아이템은 그대로입니다.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    UO.GListClear()
    IF UO.GListSize() = 0 THEN
        UO.Print("Batch rules cleared")
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- Clear는 두 규칙을 지우고 Size로 빈 상태를 확인합니다. 아이템은 그대로입니다.

### GListClear — 2

```vb
# GListClear — 2
#
# 다음 작업 전에 임시 목록 전체를 비웁니다.
#
# Unit: 반환값 없음. 이후 Size는 0입니다.

SUB Main()
    # 비운 뒤 graphic 0x19B9인 ore만 추가합니다.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    UO.GListClear()
    UO.GListSet("ore", 0x19B9)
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

- 비운 뒤 graphic 0x19B9인 ore만 추가합니다.

### GListClear — 3

```vb
# GListClear — 3
#
# 다음 작업 전에 임시 목록 전체를 비웁니다.
#
# Unit: 반환값 없음. 이후 Size는 0입니다.

SUB Main()
    # retained에 복사한 정수는 비운 뒤에도 남고 목록은 0개가 됩니다.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR retained = UO.GListGet("bandage")
    UO.GListClear()
    UO.Print("Retained graphic: " + CStr(retained))
    UO.Print("Remaining entries: " + CStr(UO.GListSize()))
END SUB
```

**매개변수 및 실행 설명:**

- retained에 복사한 정수는 비운 뒤에도 남고 목록은 0개가 됩니다.

---

[ru](API-UO-GListClear) · [en](API-UO-GListClear-en) · [uk](API-UO-GListClear-uk) · [de](API-UO-GListClear-de) · [fr](API-UO-GListClear-fr) · [it](API-UO-GListClear-it) · [es](API-UO-GListClear-es) · [zh-tw](API-UO-GListClear-zh-tw) · [ja](API-UO-GListClear-ja) · [ko](API-UO-GListClear-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
