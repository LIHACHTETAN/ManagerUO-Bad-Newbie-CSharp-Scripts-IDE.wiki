# UO.IsMovable

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

선택 규칙 Classic UO에 따라 알려진 항목의 이식성의 로컬 징후를 확인합니다.

## 정확한 구문

```text
UO.IsMovable(ObjID:Any) -> Integer
```

## 매개변수

- `ObjID` — 특정 개체의 필수 serial/ID: Integer, hex-문자열 또는 별칭 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 또는 이름 AddObject. 이것은 graphic/type가 아닙니다. 지정되지 않은 이름은 0로 확인됩니다. 이 명령은 새로운 target를 열지 않습니다.

## 반환값

Integer 1 - 아이템이 제거되지 않았고, multi가 아니며, 지상 아이템에 대한 로컬 중량/Movable 규칙에 의해 차단되지 않았습니다. Integer 0 - mobile, multi, 알 수 없는/제거된 아이템 또는 지상에 있는 아이템이 차단되었습니다. 1는 Drag/MoveItem의 성공을 보장하지 않습니다. 범위, 액세스, 커서 상태 및 최종 서버 결정은 별도로 확인됩니다.

논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

## 동작

- 로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동하는 일도 없습니다.
- 결과는 읽는 순간을 가리킨다. WAIT 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.
- 지상에서는 항목의 기록 가중치 tiledata가 90보다 크고 서버 플래그 Movable가 누락된 경우 항목이 잠긴 것으로 간주됩니다. 무게 90 이하에는 이 플래그가 필요하지 않습니다.
- 컨테이너 내부에서는 바닥에 있는 물건을 막는 규칙이 적용되지 않습니다. 여기서 tiledata의 가중치는 서비스 속성이지 GetQuantity도 아니고 현재 캐릭터의 가중치도 아닙니다.
- 다른 고객 문서에는 무게 설명이 다를 수 있습니다. 이 클라이언트의 실제 규칙 GameActions.PickUp는 여기에 설명되어 있습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

선택 규칙 Classic UO에 따라 알려진 항목의 이식성의 로컬 징후를 확인합니다.

등록된 양식:
```text
UO.IsMovable(ObjID:Any) -> Integer
```

로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동하는 일도 없습니다.

테스트된 조각 C#:
```csharp
case "ismovable": return new InjectionValue(bridge.IsMovable(Arg(0)));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. IsMovable

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

결과는 읽는 순간을 가리킨다. WAIT 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.

테스트된 조각 C#:
```csharp
public int IsMovable(int id) => Invoke(() =>
            _world.Items.Get(unchecked((uint)id)) is Item item
            && !item.IsDestroyed && !item.IsMulti
            && (!item.OnGround || !item.IsLocked) ? 1 : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `IsMovable`.

Integer 1 - 아이템이 제거되지 않았고, multi가 아니며, 지상 아이템에 대한 로컬 중량/Movable 규칙에 의해 차단되지 않았습니다. Integer 0 - mobile, multi, 알 수 없는/제거된 아이템 또는 지상에 있는 아이템이 차단되었습니다. 1는 Drag/MoveItem의 성공을 보장하지 않습니다. 범위, 액세스, 커서 상태 및 최종 서버 결정은 별도로 확인됩니다.


## 예제

### 이동하지 않고 마지막 항목 확인

```vb
# 이동하지 않고 마지막 항목 확인
#
# 선택 규칙 Classic UO에 따라 알려진 항목의 이식성의 로컬 징후를 확인합니다.
#
# Integer 1 - 항목이 삭제되지 않고 multi가 아니며 로컬 가중치 규칙/Movable에 의해 차단되지 않습니다.
# 지상에 있는 물체. Integer 0 - mobile, multi, 알 수 없음/제거된 항목 또는
# 바닥에 막힌 물체. 1는 Drag/MoveItem의 성공을 보장하지 않습니다: 범위, 액세스,
# 커서 상태와 서버의 최종 결정은 별도로 확인됩니다.

SUB Main()
    # item - 마지막으로 사용한 아이템의 serial입니다. 숫자 movable는 수량이 아닙니다.
    # 이 예제에서는 아무것도 선택하지 않으며 서버에 아무것도 보내지 않습니다.

    VAR item = UO.GetSerial('lastobject')
    VAR movable = UO.IsMovable(item)
    UO.Print('Locally movable 1/0: ' + STR(movable))
END SUB
```

**매개변수 및 실행 설명:**

- item - 마지막으로 사용한 아이템의 serial입니다. 숫자 movable는 수량이 아닙니다.
- 이 예제에서는 아무것도 선택하지 않으며 서버에 아무것도 보내지 않습니다.

### 부호와 거리를 별도로 추정

```vb
# 부호와 거리를 별도로 추정
#
# 선택 규칙 Classic UO에 따라 알려진 항목의 이식성의 로컬 징후를 확인합니다.
#
# Integer 1 - 항목이 삭제되지 않고 multi가 아니며 로컬 가중치 규칙/Movable에 의해 차단되지 않습니다.
# 지상에 있는 물체. Integer 0 - mobile, multi, 알 수 없음/제거된 항목 또는
# 바닥에 막힌 물체. 1는 Drag/MoveItem의 성공을 보장하지 않습니다: 범위, 액세스,
# 커서 상태와 서버의 최종 결정은 별도로 확인됩니다.

SUB Main()
    # 지상에 있는 아이템의 경우 GetDistance는 클라이언트의 알려진 범위를 보여줍니다.
    # movable=1를 사용해도 객체가 너무 멀리 떨어져 있을 수 있습니다. 긍정적인 결과는 아니다
    # 전송을 위한 서버 권한입니다.

    VAR item = UO.GetSerial('lasttarget')
    IF UO.Exists(item) THEN
        VAR movable = UO.IsMovable(item)
        VAR distance = UO.GetDistance(item)
        UO.Print('Movable: ' + STR(movable))
        UO.Print('Distance: ' + STR(distance))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 지상에 있는 아이템의 경우 GetDistance는 클라이언트의 알려진 범위를 보여줍니다.
- movable=1를 사용해도 객체가 너무 멀리 떨어져 있을 수 있습니다. 긍정적인 결과는 서버의 전송 권한을 의미하지 않습니다.

### 발견된 전체 스택 확인

```vb
# 발견된 전체 스택 확인
#
# 선택 규칙 Classic UO에 따라 알려진 항목의 이식성의 로컬 징후를 확인합니다.
#
# Integer 1 - 항목이 삭제되지 않고 multi가 아니며 로컬 가중치 규칙/Movable에 의해 차단되지 않습니다.
# 지상에 있는 물체. Integer 0 - mobile, multi, 알 수 없음/제거된 항목 또는
# 바닥에 막힌 물체. 1는 Drag/MoveItem의 성공을 보장하지 않습니다: 범위, 액세스,
# 커서 상태와 서버의 최종 결정은 별도로 확인됩니다.

SUB Main()
    # FindType는 배낭에서 원하는 색상의 serial 금 하나를 선택합니다.
    # IsMovable는 전체 항목을 확인합니다. GetQuantity는 1의 수를 별도로 읽습니다. 결과
    # IsMovable는 이 카운터를 대체하지 않습니다.

    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        IF UO.IsMovable(item) THEN
            VAR units = UO.GetQuantity(item)
            UO.Print('Selected stack units: ' + STR(units))
        END IF
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- FindType는 배낭에서 원하는 색상의 serial 금 하나를 선택합니다.
- IsMovable는 전체 항목을 확인합니다. GetQuantity는 1의 수를 별도로 읽습니다. 결과 IsMovable는 이 카운터를 대체하지 않습니다.

---

[ru](API-UO-IsMovable) · [en](API-UO-IsMovable-en) · [uk](API-UO-IsMovable-uk) · [de](API-UO-IsMovable-de) · [fr](API-UO-IsMovable-fr) · [it](API-UO-IsMovable-it) · [es](API-UO-IsMovable-es) · [zh-tw](API-UO-IsMovable-zh-tw) · [ja](API-UO-IsMovable-ja) · [ko](API-UO-IsMovable-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
