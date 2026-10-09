# UO.DropItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

동일한 runtime에서 Drag/DragItem가 이전에 성공적으로 가져온 항목을 재설정합니다.

## 정확한 구문

```text
UO.DropItem(MoveIntoID:Any, X:Any, Y:Any, Z:Any) -> Any
```

## 매개변수

- `MoveIntoID` — 대상 Serial, backpack 또는 세트 이름 AddObject. 숫자 0는 ​​지구를 의미합니다. self 대신 backpack 사용: 이 하위 수준 인수는 self를 serial 문자로 확인합니다.
- `X` — 컨테이너의 경우 - 검프 내부 위치(자동으로 -1/65535) 지구를 위해 - 세계 X.
- `Y` — 컨테이너의 경우 - 검프 내부 위치(자동으로 -1/65535) 지구를 위해 - 세계 Y.
- `Z` — 낙하 높이; 컨테이너에서는 일반적으로 0, 지상의 실제 지점은 Z입니다.

## 반환값

Integer 1 - 재설정이 전송되었으며 커서가 Dropped로 표시됩니다. 0 - 성공적인 DragItem가 없었거나 커서가 변경되었거나 사용할 수 없거나 할당이 유효하지 않습니다. Any 호환성 메타데이터는 이 결과를 변경하지 않습니다. 이것은 수량이나 serial가 아닙니다.

논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

## 동작

- 네 가지 인수가 모두 필요합니다. 이 옵션은 항목을 다시 가져오지 않습니다. Drop 및 MoveItem는 serial를 통해 완전한 전송을 수행합니다.
- 보유하고 있는 것이 이 runtime에 의해 기억된 객체인지 확인된다. 다른 사람이 가져가거나 손으로 가져간 물건을 실수로 떨어뜨리면 안 됩니다.
- 전송 후에는 캡처 메모리가 지워집니다. GrabDelay를 설정하면 스크립트 흐름에 일시 중지가 추가됩니다. 반납 후 서버 장애가 발생할 수 있습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

동일한 runtime에서 Drag/DragItem가 이전에 성공적으로 가져온 항목을 재설정합니다. 이 단계에서는 `DropDraggedItem`가 호출됩니다. 네 가지 인수가 모두 필요합니다. 이 옵션은 항목을 다시 가져오지 않습니다. Drop 및 MoveItem는 serial를 통해 완전한 전송을 수행합니다. 쥐고 있는 것이 이 runtime에 의해 기억된 객체인지 확인된다. 다른 사람이 가져가거나 손으로 가져간 물건을 실수로 떨어뜨리면 안 됩니다. 전송 후에는 캡처 메모리가 지워집니다. 설치된 GrabDelay는 스크립트 흐름에 일시 중지를 추가합니다. 반납 후 서버 장애가 발생할 수 있습니다.

```csharp
case "dropitem": return new InjectionValue(bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3)));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. DropDraggedItem

`DropDraggedItem` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `Get`가 호출됩니다. `GrabDelay`의 상태를 읽거나 변경합니다.

```csharp
public int DropDraggedItem(int targetContainerId, int x, int y, int z)
        {
            int item = _draggedItem;
            if (item == 0)
            {
                Error("UO.DropItem: DragItem must successfully pick up an item first.");
                return 0;
            }
            bool dropped = Invoke(() =>
            {
                var hold = Client.UO?.World?.ItemHold;
                if (hold == null || !hold.Enabled || hold.Serial != (uint)item || hold.IsFixedPosition
                    || targetContainerId == item
                    || (targetContainerId > 0 && _world.Get((uint)targetContainerId) == null))
                    return false;
                GameActions.DropItem((uint)item, x, y, z, (uint)Math.Max(0, targetContainerId));
                return hold.Dropped;
            });
            if (dropped) _draggedItem = 0;
            if (dropped && State.GrabDelay > 0)
                Wait(State.GrabDelay);
            return dropped ? 1 : 0;
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `DropDraggedItem`.

외부 명령의 결과: Integer 1 - 재설정이 전송되고 커서가 Dropped로 표시됩니다. 0 - 성공적인 DragItem가 없었거나 커서가 변경되었거나 사용할 수 없거나 할당이 유효하지 않습니다. Any 호환성 메타데이터는 이 결과를 변경하지 않습니다. 이것은 수량이나 serial가 아닙니다.


## 예제

### 배낭에 자동 배치

```vb
# 배낭에 자동 배치
#
# 동일한 runtime에서 Drag/DragItem가 이전에 성공적으로 가져온 항목을 재설정합니다.
#
# Integer 1 - 재설정이 전송되었으며 커서가 Dropped로 표시됩니다. 0 - 성공적인 DragItem가 없었거나 커서가 변경되었거나 사용할 수 없거나 할당이
# 유효하지 않습니다. Any 호환성 메타데이터는 이 결과를 변경하지 않습니다. 이것은 수량이나 serial가 아닙니다.
#
# 논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF
# result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에
# 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

SUB Main()
    # MoveIntoID=backpack, X/Y=-1, Z=0.
    # 성공적인 캡처는 릴리스 전에 확인됩니다.

    # MoveIntoID=backpack, X/Y=-1, Z=0.
    IF UO.DragItem('loot', 0) THEN
        VAR ok = UO.DropItem('backpack', -1, -1, 0)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- MoveIntoID=backpack, X/Y=-1, Z=0.
- 성공적인 캡처는 릴리스 전에 확인됩니다.

### 가슴 안쪽 공간

```vb
# 가슴 안쪽 공간
#
# 동일한 runtime에서 Drag/DragItem가 이전에 성공적으로 가져온 항목을 재설정합니다.
#
# Integer 1 - 재설정이 전송되었으며 커서가 Dropped로 표시됩니다. 0 - 성공적인 DragItem가 없었거나 커서가 변경되었거나 사용할 수 없거나 할당이
# 유효하지 않습니다. Any 호환성 메타데이터는 이 결과를 변경하지 않습니다. 이것은 수량이나 serial가 아닙니다.
#
# 논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF
# result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에
# 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

SUB Main()
    # chest는 AddObject를 통해 지정됩니다. X=60/Y=70 - 검프의 좌표입니다.
    # amount=10는 Drag를 나타내며, DropItem는 자체 수량이 없습니다.

    # chest는 AddObject를 통해 지정됩니다. X=60/Y=70 - 검프의 좌표입니다.
    IF UO.Drag('loot', 10) THEN
        VAR ok = UO.DropItem('chest', 60, 70, 0)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- chest는 AddObject를 통해 지정됩니다. X=60/Y=70 - 검프의 좌표입니다.
- amount=10는 Drag를 나타내며, DropItem는 자체 수량이 없습니다.

### 캐릭터 아래 바닥에 놓기

```vb
# 캐릭터 아래 바닥에 놓기
#
# 동일한 runtime에서 Drag/DragItem가 이전에 성공적으로 가져온 항목을 재설정합니다.
#
# Integer 1 - 재설정이 전송되었으며 커서가 Dropped로 표시됩니다. 0 - 성공적인 DragItem가 없었거나 커서가 변경되었거나 사용할 수 없거나 할당이
# 유효하지 않습니다. Any 호환성 메타데이터는 이 결과를 변경하지 않습니다. 이것은 수량이나 serial가 아닙니다.
#
# 논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF
# result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에
# 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

SUB Main()
    # MoveIntoID=0는 분명히 토지를 선택합니다.
    # X/Y/Z는 컨테이너 좌표가 아닌 월드 포인트입니다.

    # MoveIntoID=0는 분명히 토지를 선택합니다.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    IF UO.DragItem('loot', 0) THEN
        VAR ok = UO.DropItem(0, x, y, z)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- MoveIntoID=0는 분명히 토지를 선택합니다.
- X/Y/Z는 컨테이너 좌표가 아닌 월드 포인트입니다.

---

[ru](API-UO-DropItem) · [en](API-UO-DropItem-en) · [uk](API-UO-DropItem-uk) · [de](API-UO-DropItem-de) · [fr](API-UO-DropItem-fr) · [it](API-UO-DropItem-it) · [es](API-UO-DropItem-es) · [zh-tw](API-UO-DropItem-zh-tw) · [ja](API-UO-DropItem-ja) · [ko](API-UO-DropItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
