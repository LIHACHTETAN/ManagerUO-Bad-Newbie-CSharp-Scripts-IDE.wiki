# UO.Drop

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

기본적으로 지정된 아이템을 캐릭터 아래의 지면으로 완전히 전송합니다.

## 정확한 구문

```text
UO.Drop(ObjID:Any, Count:Any, X:Any, Y:Any, Z:Any) -> Any
UO.Drop(object:Any) -> Integer
UO.Drop(object:Any, count:Any) -> Integer
UO.Drop(object:Any, count:Any, destination:Any) -> Integer
```

## 매개변수

- `object` — 특정 항목/문자의 Serial: 숫자, hex/십진수 문자열, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus 또는 저장된 이름 AddObject. 이것은 type가 아닙니다. 개체를 로드해야 합니다. 진행하기 전에 Exists를 확인하시기 바랍니다.
- `ObjID` — 특정 항목/문자의 Serial: 숫자, hex/십진수 문자열, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus 또는 저장된 이름 AddObject. 이것은 type가 아닙니다. 개체를 로드해야 합니다. 진행하기 전에 Exists를 확인하시기 바랍니다.
- `count` — 하나의 스택 안에 있는 단위 수입니다. 0 또는 음수 값은 전체 스택을 의미합니다. 긍정적인 것은 사용 가능한 수량에 의해 제한됩니다. MassMove를 제한하는 것은 스택 수가 아닙니다. count가 없는 짧은 형식은 0와 같습니다.
- `Count` — 하나의 스택 안에 있는 단위 수입니다. 0 또는 음수 값은 전체 스택을 의미합니다. 긍정적인 것은 사용 가능한 수량에 의해 제한됩니다. MassMove를 제한하는 것은 스택 수가 아닙니다. count가 없는 짧은 형식은 0와 같습니다.
- `destination` — 세 개의 인수가 있는 형식에서만 가능: Serial 컨테이너 또는 세트 이름 AddObject; backpack/self/my 배낭 receiving/catchbag - SetCatchBag를 선택하고 배낭은 없습니다. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus는 올바른 컨테이너로 확인될 때 유효합니다. ground 또는 0는 토지를 명확하게 선택합니다. -1는 이전 백팩 셀렉터입니다. 알 수 없거나 지정되지 않은 이름으로 인해 항목이 캡처되기 전에 오류가 발생합니다. 목적지 인수가 없으면 배낭이 사용됩니다.
- `X` — 5개의 인수 형식으로만 가능: 지구상의 세계 X 목적지.
- `Y` — 5개 인수 형식의 경우 월드 Y입니다.
- `Z` — 5개 인수 형식의 월드 높이입니다.

## 반환값

Integer 1 - 클라이언트가 전체 전송 요청을 수락했습니다. 0 - 실패했습니다. 5개 인수 호환 형식에는 Any라는 메타데이터가 있지만 실제로는 Integer 1/0도 반환합니다. 이는 이전에 수행한 DragItem로 재설정하는 것이 아닙니다. 이를 위해 DropItem를 사용하세요.

논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

## 동작

- 1, 2, 3 및 5 인수를 사용하여 등록된 양식입니다. 인수가 4개 있는 형식은 없습니다.
- Drop(item)는 전체 스택을 그 아래의 땅으로 옮깁니다. Drop(item,count)는 단위를 지정합니다. Drop(item,count,destination)는 컨테이너를 허용합니다.
- Drop(item,count,X,Y,Z)는 항상 토지를 의미합니다. 검프 좌표가 있는 컨테이너의 경우 MoveItem를 사용하세요.
- 리프팅 제한, DropCheckCoord 및 서버 점검이 적용됩니다. 팀에서는 별도의 배송 확인을 기다리지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteLegacyManualAlias

기본적으로 지정된 아이템을 캐릭터 아래의 지면으로 완전히 전송합니다. 1, 2, 3 및 5 인수를 사용하여 등록된 양식입니다. 인수가 4개 있는 형식은 없습니다. Drop(item)는 전체 스택을 그 아래의 땅으로 옮깁니다. Drop(item,count)는 단위를 지정합니다. Drop(item,count,destination)는 컨테이너를 허용합니다. Drop(item,count,X,Y,Z)는 항상 토지를 의미합니다. 검프 좌표가 있는 컨테이너의 경우 MoveItem를 사용하세요. 리프팅 제한 사항, DropCheckCoord 및 서버 점검이 적용됩니다. 팀에서는 별도의 배송 확인을 기다리지 않습니다.

```csharp
case "drop":
                    if (arguments.Length > 0)
                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")));
                    return InjectionValue.False;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

#### 2. ExecuteClientApiCompatibility

`ExecuteClientApiCompatibility` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
case "drop": return new InjectionValue(MoveItemChecked(Arg(0), Arg(1), 0, Arg(2), Arg(3), Arg(4)) ? 1 : 0);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 3. MoveItemChecked

`MoveItemChecked` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `GetX`, `GetY`, `MoveItem`가 호출됩니다. `DropCheckCoord`의 상태를 읽거나 변경합니다.

```csharp
private bool MoveItemChecked(int id, int amount, int targetContainer, int x, int y, int z)
        {
            if (id == 0)
                return false;
            if (targetContainer == 0 && state.DropCheckCoord != 0)
            {
                int playerX = bridge.GetX(bridge.Self);
                int playerY = bridge.GetY(bridge.Self);
                if (Math.Max(Math.Abs(x - playerX), Math.Abs(y - playerY)) > 2)
                {
                    SystemMessage("Drop cancelled: destination is more than 2 tiles away (DropCheckCoord is enabled).");
                    return false;
                }
            }

            return bridge.MoveItem(id, amount, targetContainer, x, y, z) != 0;
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `MoveItemChecked`.

#### 4. GetX

`GetX` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetX`.

#### 5. GetY

`GetY` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetY`.

#### 6. MoveItem

`MoveItem` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
return MoveItem(id, amount, destination);
        }
        public int MoveItem(int id, int amount, int targetContainerId)
        {
            bool moved = Invoke(() =>
            {
                // Keep the implicit grab-bag default for bridge callers, but never
                // silently redirect an explicitly requested missing destination.
                int destination = targetContainerId;
                if (destination == 0)
                    destination = (int)(ProfileManager.CurrentProfile?.GrabBagSerial ?? 0);
                if (destination == 0)
                    destination = (int)(_world.Player?.FindItemByLayer(Layer.Backpack)?.Serial ?? 0);
                return destination != 0 && TryMoveItemRequest(id, amount, destination, -1, -1, 0);
            }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `MoveItem`.

#### 7. MoveItem

`MoveItem` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. `GrabDelay`의 상태를 읽거나 변경합니다.

```csharp
public int MoveItem(int id, int amount, int targetContainerId)
        {
            bool moved = Invoke(() =>
            {
                // Keep the implicit grab-bag default for bridge callers, but never
                // silently redirect an explicitly requested missing destination.
                int destination = targetContainerId;
                if (destination == 0)
                    destination = (int)(ProfileManager.CurrentProfile?.GrabBagSerial ?? 0);
                if (destination == 0)
                    destination = (int)(_world.Player?.FindItemByLayer(Layer.Backpack)?.Serial ?? 0);
                return destination != 0 && TryMoveItemRequest(id, amount, destination, -1, -1, 0);
            });
            if (moved && State.GrabDelay > 0)
            {
                Wait(State.GrabDelay);
            }
            return moved ? 1 : 0;
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `MoveItem`.

#### 8. MoveItem

`MoveItem` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. `GrabDelay`의 상태를 읽거나 변경합니다.

```csharp
public int MoveItem(int id, int amount, int targetContainerId, int x, int y, int z)
        {
            bool moved = Invoke(() => TryMoveItemRequest(id, amount, targetContainerId, x, y, z));
            if (moved && State.GrabDelay > 0)
            {
                Wait(State.GrabDelay);
            }
            return moved ? 1 : 0;
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `MoveItem`.

외부 명령의 결과: Integer 1 - 전체 전송 요청이 클라이언트에 의해 승인되었습니다. 0 - 실패했습니다. 5개 인수 호환 형식에는 Any라는 메타데이터가 있지만 실제로는 Integer 1/0도 반환합니다. 이는 이전에 수행한 DragItem로 재설정하는 것이 아닙니다. 이를 위해 DropItem를 사용하세요.


## 예제

### 전체 스택이 당신의 발 아래에 있습니다

```vb
# 전체 스택이 당신의 발 아래에 있습니다
#
# 기본적으로 지정된 아이템을 캐릭터 아래의 지면으로 완전히 전송합니다.
#
# Integer 1 - 클라이언트가 전체 전송 요청을 수락했습니다. 0 - 실패했습니다. 5개 인수 호환 형식에는 Any라는 메타데이터가 있지만 실제로는 Integer
# 1/0도 반환합니다. 이는 이전에 수행한 DragItem로 재설정하는 것이 아닙니다. 이를 위해 DropItem를 사용하세요.
#
# 논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF
# result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에
# 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

SUB Main()
    # 기본적으로 AddObject, count=0를 통해 object=loot.
    # 목적지 - 지상에 있는 캐릭터의 현재 지점입니다.

    # 기본적으로 AddObject, count=0를 통해 object=loot.
    VAR ok = UO.Drop('loot')
END SUB
```

**매개변수 및 실행 설명:**

- 기본적으로 AddObject, count=0를 통해 object=loot.
- 목적지 - 지상에 있는 캐릭터의 현재 지점입니다.

### 배낭에 5개 단위

```vb
# 배낭에 5개 단위
#
# 기본적으로 지정된 아이템을 캐릭터 아래의 지면으로 완전히 전송합니다.
#
# Integer 1 - 클라이언트가 전체 전송 요청을 수락했습니다. 0 - 실패했습니다. 5개 인수 호환 형식에는 Any라는 메타데이터가 있지만 실제로는 Integer
# 1/0도 반환합니다. 이는 이전에 수행한 DragItem로 재설정하는 것이 아닙니다. 이를 위해 DropItem를 사용하세요.
#
# 논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF
# result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에
# 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

SUB Main()
    # 하나의 스택의 count=5 단위; destination=backpack.
    # 여기서 세 번째 인수는 X가 아닌 컨테이너입니다.

    # 하나의 스택의 count=5 단위; destination=backpack.
    VAR ok = UO.Drop('loot', 5, 'backpack')
END SUB
```

**매개변수 및 실행 설명:**

- 하나의 스택의 count=5 단위; destination=backpack.
- 여기서 세 번째 인수는 X가 아닌 컨테이너입니다.

### 지상의 명확한 지점

```vb
# 지상의 명확한 지점
#
# 기본적으로 지정된 아이템을 캐릭터 아래의 지면으로 완전히 전송합니다.
#
# Integer 1 - 클라이언트가 전체 전송 요청을 수락했습니다. 0 - 실패했습니다. 5개 인수 호환 형식에는 Any라는 메타데이터가 있지만 실제로는 Integer
# 1/0도 반환합니다. 이는 이전에 수행한 DragItem로 재설정하는 것이 아닙니다. 이를 위해 DropItem를 사용하세요.
#
# 논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF
# result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에
# 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

SUB Main()
    # ObjID를 serial로 교체하세요. Count=0 전체 스택; X/Y/Z=1445/1690/0.
    # 이 형식의 경우 세 번째 값은 X입니다. 예비 Drag는 필요하지 않습니다.

    # ObjID를 serial로 교체하세요. Count=0 전체 스택; X/Y/Z=1445/1690/0.
    VAR ok = UO.Drop(0x40001234, 0, 1445, 1690, 0)
END SUB
```

**매개변수 및 실행 설명:**

- ObjID를 serial로 교체하세요. Count=0 전체 스택; X/Y/Z=1445/1690/0.
- 이 형식의 경우 세 번째 값은 X입니다. 예비 Drag는 필요하지 않습니다.

---

[ru](API-UO-Drop) · [en](API-UO-Drop-en) · [uk](API-UO-Drop-uk) · [de](API-UO-Drop-de) · [fr](API-UO-Drop-fr) · [it](API-UO-Drop-it) · [es](API-UO-Drop-es) · [zh-tw](API-UO-Drop-zh-tw) · [ja](API-UO-Drop-ja) · [ko](API-UO-Drop-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
