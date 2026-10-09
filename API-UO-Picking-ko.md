# UO.Picking

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

클라이언트의 커서가 주운 아이템에 의해 점유되어 있는지 확인합니다.

## 정확한 구문

```text
UO.Picking() -> Integer
```

## 매개변수

매개변수가 없습니다.

## 반환값

Integer 1 — ItemHold.Enabled가 설치되었습니다. 0 - 설치되지 않았습니다. 이는 ID 또는 서버 전달 확인이 아닌 클라이언트 상태입니다. 마우스나 다른 스크립트로 선택한 개체가 고려됩니다.

논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

## 동작

- 독서는 물건을 집거나 떨어뜨리는 것이 아닙니다.
- 직접 전송하려면 Drag/DragItem 결과도 확인하세요. 다른 사람의 바쁜 커서가 원하는 항목을 성공적으로 가져왔다는 의미는 아닙니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. Picking

클라이언트의 커서가 주운 아이템에 의해 점유되어 있는지 확인합니다.

등록된 양식:
```text
UO.Picking() -> Integer
```

독서는 물건을 집거나 떨어뜨리는 것이 아닙니다.

테스트된 조각 C#:
```csharp
public int Picking() => bridge.Picking();
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Picking`.

#### 2. Picking

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

직접 전송하려면 Drag/DragItem 결과도 확인하세요. 다른 사람의 바쁜 커서가 원하는 항목을 성공적으로 가져왔다는 의미는 아닙니다.

테스트된 조각 C#:
```csharp
public int Picking() => Invoke(() => Client.UO.World.ItemHold.Enabled ? 1 : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `Picking`.

Integer 1 — ItemHold.Enabled가 설치되었습니다. 0 - 설치되지 않았습니다. 이는 ID 또는 서버 전달 확인이 아닌 클라이언트 상태입니다. 마우스나 다른 스크립트로 선택한 개체가 고려됩니다.


## 예제

### 상태 표시

```vb
# 상태 표시
#
# 클라이언트의 커서가 주운 아이템에 의해 점유되어 있는지 확인합니다.
#
# Integer 1 — ItemHold.Enabled가 설치되었습니다. 0 - 설치되지 않았습니다. 이것은 ID도 아니고 클라이언트의 상태도 아닙니다.
# 서버 배송 확인. 마우스나 다른 스크립트로 선택한 개체가 고려됩니다.

SUB Main()
    # 논쟁이 없습니다.
    # 1 또는 0를 출력합니다.

    UO.Print(STR(UO.Picking()))
END SUB
```

**매개변수 및 실행 설명:**

- 논쟁이 없습니다.
- 1 또는 0를 출력합니다.

### 잡기 전에 손을 확인하십시오.

```vb
# 잡기 전에 손을 확인하십시오.
#
# 클라이언트의 커서가 주운 아이템에 의해 점유되어 있는지 확인합니다.
#
# Integer 1 — ItemHold.Enabled가 설치되었습니다. 0 - 설치되지 않았습니다. 이것은 ID도 아니고 클라이언트의 상태도 아닙니다.
# 서버 배송 확인. 마우스나 다른 스크립트로 선택한 개체가 고려됩니다.

SUB Main()
    # 하나의 인수 Drag는 전체 스택을 의미하며 timeout=0입니다.
    # Picking는 클라이언트의 공유 커서를 확인합니다. 동시에 두 개의 독립적인 마이그레이션을 실행하지 마십시오.

    IF UO.Picking() = 0 THEN
        IF UO.Drag('loot') THEN
            VAR dropped = UO.DropItem('backpack', -1, -1, 0)
        END IF
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 하나의 인수 Drag는 전체 스택을 의미하며 timeout=0입니다.
- Picking는 클라이언트의 공유 커서를 확인합니다. 동시에 두 개의 독립적인 마이그레이션을 실행하지 마십시오.

### 제한이 있는 자유 커서를 기다립니다.

```vb
# 제한이 있는 자유 커서를 기다립니다.
#
# 클라이언트의 커서가 주운 아이템에 의해 점유되어 있는지 확인합니다.
#
# Integer 1 — ItemHold.Enabled가 설치되었습니다. 0 - 설치되지 않았습니다. 이것은 ID도 아니고 클라이언트의 상태도 아닙니다.
# 서버 배송 확인. 마우스나 다른 스크립트로 선택한 개체가 고려됩니다.

SUB Main()
    # 검사는 50 ms의 일시 중지를 통해 최대 20회 반복됩니다.
    # 이 명령은 커서를 해제하거나 다른 사람의 이동을 취소하지 않습니다.

    VAR tries = 0
    WHILE UO.Picking() AND tries < 20
        WAIT(50)
        tries = tries + 1
    WEND
    IF UO.Picking() THEN
        UO.Print('Cursor is still occupied')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 검사는 50 ms의 일시 중지를 통해 최대 20회 반복됩니다.
- 이 명령은 커서를 해제하거나 다른 사람의 이동을 취소하지 않습니다.

---

[ru](API-UO-Picking) · [en](API-UO-Picking-en) · [uk](API-UO-Picking-uk) · [de](API-UO-Picking-de) · [fr](API-UO-Picking-fr) · [it](API-UO-Picking-it) · [es](API-UO-Picking-es) · [zh-tw](API-UO-Picking-zh-tw) · [ja](API-UO-Picking-ja) · [ko](API-UO-Picking-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
