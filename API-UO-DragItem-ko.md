# UO.DragItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

특정 항목을 선택하고 이 runtime에 대해 DropItem를 기억합니다.

## 정확한 구문

```text
UO.DragItem(ObjID:Any, Count:Any) -> Any
```

## 매개변수

- `ObjID` — 특정 항목/문자의 Serial: 숫자, hex/십진수 문자열, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus 또는 저장된 이름 AddObject. 이것은 type가 아닙니다. 개체를 로드해야 합니다. 진행하기 전에 Exists를 확인하시기 바랍니다.
- `Count` — 하나의 스택 안에 있는 단위 수입니다. 0 또는 음수 값은 전체 스택을 의미합니다. 긍정적인 것은 사용 가능한 수량에 의해 제한됩니다. MassMove를 제한하는 것은 스택 수가 아닙니다.

## 반환값

Integer 1 — 클라이언트가 상승을 수락했습니다. 0 - 항목을 찾을 수 없거나 PickUp가 실패했습니다. Any 호환성 메타데이터는 임의의 결과 유형을 의미하지 않습니다. 이것은 serial가 아닙니다.

논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

## 동작

- 두 인수가 모두 필요합니다. 확인을 기다리는 기능이 내장되어 있지 않습니다. Drag(id,amount,timeout) 형식은 로컬 Picking의 기대치를 추가합니다.
- 성공적인 캡처 후 DropItem 작업을 완료하세요. 마우스로 수동으로 집어든 항목은 해당 runtime의 DragItem 메모리를 설정하지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

특정 항목을 선택하고 이 runtime에 대해 DropItem를 기억합니다. 이 단계에서는 `DragItem`가 호출됩니다. 두 인수가 모두 필요합니다. 확인을 기다리는 기능이 내장되어 있지 않습니다. Drag(id,amount,timeout) 형식은 로컬 Picking의 기대치를 추가합니다. 성공적인 캡처 후 DropItem 작업을 완료하세요. 마우스로 수동으로 집어든 항목은 해당 runtime의 DragItem 메모리를 설정하지 않습니다.

```csharp
case "dragitem": return new InjectionValue(bridge.DragItem(Arg(0), Arg(1)));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. DragItem

`DragItem` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int DragItem(int id, int amount)
        {
            bool picked = Invoke(() =>
            {
                Item item = _world.Items.Get((uint)id);
                if (item == null) return false;
                ushort moveAmount = amount <= 0 ? item.Amount : (ushort)Math.Min(item.Amount, amount);
                return GameActions.PickUp(_world, item.Serial, 0, 0, moveAmount);
            });
            _draggedItem = picked ? id : 0;
            return picked ? 1 : 0;
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `DragItem`.

외부 명령의 결과: Integer 1 - 클라이언트가 상승을 수락했습니다. 0 - 항목을 찾을 수 없거나 PickUp가 실패했습니다. Any 호환성 메타데이터는 임의의 결과 유형을 의미하지 않습니다. 이것은 serial가 아닙니다.


## 예제

### 전체 스택 올리기

```vb
# 전체 스택 올리기
#
# 특정 항목을 선택하고 이 runtime에 대해 DropItem를 기억합니다.
#
# Integer 1 — 클라이언트가 상승을 수락했습니다. 0 - 항목을 찾을 수 없거나 PickUp가 실패했습니다. Any 호환성 메타데이터는 임의의 결과 유형을 의미하지
# 않습니다. 이것은 serial가 아닙니다.
#
# 논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF
# result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에
# 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

SUB Main()
    # ObjID=loot ~ AddObject, Count=0 - 전체 스택.
    # 두 번째 팀은 동일한 주운 아이템을 떨어뜨립니다.

    # ObjID=loot ~ AddObject, Count=0 - 전체 스택.
    IF UO.DragItem('loot', 0) THEN
        VAR ok = UO.DropItem('backpack', -1, -1, 0)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- ObjID=loot ~ AddObject, Count=0 - 전체 스택.
- 두 번째 팀은 동일한 주운 아이템을 떨어뜨립니다.

### 5개 유닛 키우기

```vb
# 5개 유닛 키우기
#
# 특정 항목을 선택하고 이 runtime에 대해 DropItem를 기억합니다.
#
# Integer 1 — 클라이언트가 상승을 수락했습니다. 0 - 항목을 찾을 수 없거나 PickUp가 실패했습니다. Any 호환성 메타데이터는 임의의 결과 유형을 의미하지
# 않습니다. 이것은 serial가 아닙니다.
#
# 논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF
# result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에
# 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

SUB Main()
    # ObjID를 serial로 교체하세요. Count=5는 동일한 스택의 단위를 나타냅니다.
    # 44/55 위치는 배낭 검프 내부에 있습니다.

    # ObjID를 serial로 교체하세요. Count=5는 동일한 스택의 단위를 나타냅니다.
    IF UO.DragItem(0x40001234, 5) THEN
        VAR ok = UO.DropItem('backpack', 44, 55, 0)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- ObjID를 serial로 교체하세요. Count=5는 동일한 스택의 단위를 나타냅니다.
- 44/55 위치는 배낭 검프 내부에 있습니다.

### 실패한 캡처 표시

```vb
# 실패한 캡처 표시
#
# 특정 항목을 선택하고 이 runtime에 대해 DropItem를 기억합니다.
#
# Integer 1 — 클라이언트가 상승을 수락했습니다. 0 - 항목을 찾을 수 없거나 PickUp가 실패했습니다. Any 호환성 메타데이터는 임의의 결과 유형을 의미하지
# 않습니다. 이것은 serial가 아닙니다.
#
# 논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF
# result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에
# 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

SUB Main()
    # picked — Integer 1/0.
    # 캡처가 실패한 후에는 DropItem를 호출하지 마세요. 커서가 다른 활동에 속할 수 있습니다.

    # picked — Integer 1/0.
    VAR picked = UO.DragItem('loot', 0)
    IF picked = 0 THEN
        UO.Print('Item was not picked up')
    ELSE
        VAR ok = UO.DropItem('backpack', -1, -1, 0)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- picked — Integer 1/0.
- 캡처가 실패한 후에는 DropItem를 호출하지 마세요. 커서가 다른 활동에 속할 수 있습니다.

---

[ru](API-UO-DragItem) · [en](API-UO-DragItem-en) · [uk](API-UO-DragItem-uk) · [de](API-UO-DragItem-de) · [fr](API-UO-DragItem-fr) · [it](API-UO-DragItem-it) · [es](API-UO-DragItem-es) · [zh-tw](API-UO-DragItem-zh-tw) · [ja](API-UO-DragItem-ja) · [ko](API-UO-DragItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
