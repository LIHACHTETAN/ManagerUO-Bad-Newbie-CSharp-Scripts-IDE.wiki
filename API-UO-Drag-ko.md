# UO.Drag

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

특정 항목을 커서로 올립니다. 별도의 4개 인수 형식은 Windows 창에서 마우스를 드래그합니다.

## 정확한 구문

```text
UO.Drag(fromX:Integer, fromY:Integer, toX:Integer, toY:Integer) -> Unit
UO.Drag(id:Any) -> Integer
UO.Drag(id:Any, amount:Any) -> Integer
UO.Drag(id:Any, amount:Any, timeout:Any) -> Integer
```

## 매개변수

- `id` — 특정 항목/문자의 Serial: 숫자, hex/십진수 문자열, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus 또는 저장된 이름 AddObject. 이것은 type가 아닙니다. 개체를 로드해야 합니다. 진행하기 전에 Exists를 확인하시기 바랍니다.
- `amount` — 하나의 스택 안에 있는 단위 수입니다. 0 또는 음수 값은 전체 스택을 의미합니다. 긍정적인 것은 사용 가능한 수량에 의해 제한됩니다. MassMove를 제한하는 것은 스택 수가 아닙니다. 없으면 0와 같습니다.
- `timeout` — 선택적 세 번째 인수: 지정된 밀리초 수까지 관찰 가능한 Picking를 기다립니다. 기본 0. 음수 값은 0와 같습니다.
- `fromX` — 4개의 Integer 형식만 해당: 클라이언트 창의 픽셀에 있는 마우스의 초기 X입니다.
- `fromY` — 클라이언트 창 픽셀의 초기 마우스 Y입니다.
- `toX` — 마우스의 최종 X(픽셀 단위)입니다.
- `toY` — 마우스의 최종 Y(픽셀 단위)입니다.

## 반환값

1..3 인수 Integer: 1 - 리프트 요청이 클라이언트에 의해 승인되었습니다(timeout>0를 사용하면 사용 중인 커서도 관찰되었습니다). 0 - 리프트가 거부되었거나 시간 초과가 만료되었습니다. 4개의 인수 Unit 사용: 반환 값이 없습니다. 이것은 ID 품목이 아닙니다.

## 동작

- 게임 전송의 경우 선호되는 형식은 id[,amount[,timeout]] 및 후속 DropItem 또는 단일 MoveItem입니다.
- fromX/fromY/toX/toY 형식은 Windows 마우스 이벤트(이동, 누르기, 이동, 놓기)를 사용합니다. 서버 확인이 없으며 창의 실제 내용/초점에 따라 달라집니다.
- 사용 중인 커서는 대상으로의 성공적인 전송과 같지 않습니다. 캡처와 릴리스는 별도의 작업입니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. Drag

특정 항목을 커서로 올립니다. 별도의 4개 인수 형식은 Windows 창에서 마우스를 드래그합니다. 게임 전송의 경우 선호되는 형식은 id[,amount[,timeout]] 및 후속 DropItem 또는 단일 MoveItem입니다. fromX/fromY/toX/toY 형식은 Windows 마우스 이벤트(이동, 누르기, 이동, 놓기)를 사용합니다. 서버 확인이 없으며 창의 실제 내용/초점에 따라 달라집니다. 사용 중인 커서는 대상으로의 성공적인 전송과 같지 않습니다. 캡처와 릴리스는 별도의 작업입니다.

```csharp
public int Drag(InjectionValue id) => Drag(id, InjectionValue.Zero, InjectionValue.Zero);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Drag`.

#### 2. Drag

`Drag` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int Drag(InjectionValue id, InjectionValue amount) => Drag(id, amount, InjectionValue.Zero);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Drag`.

#### 3. Drag

`Drag` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `DragItem`, `Picking`, `Wait`가 호출됩니다.

```csharp
public int Drag(InjectionValue id, InjectionValue amount, InjectionValue timeout)
        {
            int serial = GetObject(id);
            if (serial == 0)
                return 0;
            int requestedAmount = NumberConversions.ToInt(amount);
            int timeoutMs = Math.Max(0, NumberConversions.ToInt(timeout));
            int result = bridge.DragItem(serial, requestedAmount);
            if (result == 0 || timeoutMs <= 0)
                return result;

            DateTime deadline = DateTime.UtcNow.AddMilliseconds(timeoutMs);
            do
            {
                if (bridge.Picking() != 0)
                    return 1;
                if (DateTime.UtcNow >= deadline)
                    break;
                bridge.Wait(10);
            }
            while (true);

            SystemMessage($"UO.Drag: item pickup was not observable within {timeoutMs} ms.");
            return 0;
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Drag`.

#### 4. Drag

`Drag` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `Drag`가 호출됩니다.

```csharp
public void Drag(int fromX, int fromY, int toX, int toY) => bridge.Drag(fromX, fromY, toX, toY);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Drag`.

#### 5. DragItem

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

#### 6. Picking

`Picking` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int Picking() => Invoke(() => Client.UO.World.ItemHold.Enabled ? 1 : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `Picking`.

#### 7. Wait

`Wait` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void Wait(int ms)
        {
            if (ms <= 0)
            {
                _cancellationToken.ThrowIfCancellationRequested();
                return;
            }

            if (_cancellationToken.WaitHandle.WaitOne(ms))
            {
                _cancellationToken.ThrowIfCancellationRequested();
            }
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `Wait`.

#### 8. Drag

`Drag` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void Drag(int fromX, int fromY, int toX, int toY) => Invoke(() =>
        {
            WarpMouse(fromX, fromY);
            mouse_event(0x0002, 0, 0, 0, UIntPtr.Zero);
            try { WarpMouse(toX, toY); }
            finally { mouse_event(0x0004, 0, 0, 0, UIntPtr.Zero); }
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `Drag`.

외부 명령의 결과: 1..3 인수 Integer: 1 - 리프트 요청이 클라이언트에 의해 승인되었습니다(timeout>0를 사용하면 사용 중인 커서도 관찰되었습니다). 0 - 리프트가 거부되었거나 시간 초과가 만료되었습니다. 4개의 인수 Unit 사용: 반환 값이 없습니다. 이것은 ID 품목이 아닙니다.


## 예제

### 전체 스택을 집어 배낭에 넣습니다.

```vb
# 전체 스택을 집어 배낭에 넣습니다.
#
# 특정 항목을 커서로 올립니다. 별도의 4개 인수 형식은 Windows 창에서 마우스를 드래그합니다.
#
# 1..3 인수 Integer: 1 - 리프트 요청이 클라이언트에 의해 승인되었습니다(timeout>0를 사용하면 사용 중인 커서도 관찰되었습니다). 0 - 리프트가
# 거부되었거나 시간 초과가 만료되었습니다. 4개의 인수 Unit 사용: 반환 값이 없습니다. 이것은 ID 품목이 아닙니다.

SUB Main()
    # loot - AddObject를 통한 serial. amount=0는 전체 스택을 의미합니다. -1/-1는 검프에서 자동 위치를 설정합니다.
    # DropItem는 동일한 runtime의 캡처를 완료합니다. 하나는 서버의 확인이 아니라 요청이 전송되었음을 의미합니다.

    # loot - AddObject를 통한 serial. amount=0는 전체 스택을 의미합니다. -1/-1는 검프에서 자동 위치를 설정합니다.
    IF UO.Drag('loot', 0) THEN
        VAR dropped = UO.DropItem('backpack', -1, -1, 0)
        UO.Print('Drop request: ' + STR(dropped))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- loot - AddObject를 통한 serial. amount=0는 전체 스택을 의미합니다. -1/-1는 검프에서 자동 위치를 설정합니다.
- DropItem는 동일한 runtime의 캡처를 완료합니다. 하나는 서버의 확인이 아니라 요청이 전송되었음을 의미합니다.

### 제한된 대기 시간으로 스택에 참여

```vb
# 제한된 대기 시간으로 스택에 참여
#
# 특정 항목을 커서로 올립니다. 별도의 4개 인수 형식은 Windows 창에서 마우스를 드래그합니다.
#
# 1..3 인수 Integer: 1 - 리프트 요청이 클라이언트에 의해 승인되었습니다(timeout>0를 사용하면 사용 중인 커서도 관찰되었습니다). 0 - 리프트가
# 거부되었거나 시간 초과가 만료되었습니다. 4개의 인수 Unit 사용: 반환 값이 없습니다. 이것은 ID 품목이 아닙니다.

SUB Main()
    # amount=10 - 하나의 스택으로 최대 10개 단위; timeout=500 ms.
    # 44/55 - 지도가 아닌 배낭 내부의 좌표입니다. 항목을 가져올 수 없으면 DropItem가 호출되지 않습니다.

    # amount=10 - 하나의 스택으로 최대 10개 단위; timeout=500 ms.
    IF UO.Drag('loot', 10, 500) THEN
        VAR dropped = UO.DropItem('backpack', 44, 55, 0)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- amount=10 - 하나의 스택으로 최대 10개 단위; timeout=500 ms.
- 44/55 - 지도가 아닌 배낭 내부의 좌표입니다. 항목을 가져올 수 없으면 DropItem가 호출되지 않습니다.

### 잡기 전에 손을 확인하십시오.

```vb
# 잡기 전에 손을 확인하십시오.
#
# 특정 항목을 커서로 올립니다. 별도의 4개 인수 형식은 Windows 창에서 마우스를 드래그합니다.
#
# 1..3 인수 Integer: 1 - 리프트 요청이 클라이언트에 의해 승인되었습니다(timeout>0를 사용하면 사용 중인 커서도 관찰되었습니다). 0 - 리프트가
# 거부되었거나 시간 초과가 만료되었습니다. 4개의 인수 Unit 사용: 반환 값이 없습니다. 이것은 ID 품목이 아닙니다.

SUB Main()
    # 하나의 인수 Drag는 전체 스택을 의미하며 timeout=0입니다.
    # Picking는 클라이언트의 공유 커서를 확인합니다. 동시에 두 개의 독립적인 마이그레이션을 실행하지 마십시오.

    # 하나의 인수 Drag는 전체 스택을 의미하며 timeout=0입니다.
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

### 4개의 마우스 좌표

```vb
# 4개의 마우스 좌표
#
# 특정 항목을 커서로 올립니다. 별도의 4개 인수 형식은 Windows 창에서 마우스를 드래그합니다.
#
# 1..3 인수 Integer: 1 - 리프트 요청이 클라이언트에 의해 승인되었습니다(timeout>0를 사용하면 사용 중인 커서도 관찰되었습니다). 0 - 리프트가
# 거부되었거나 시간 초과가 만료되었습니다. 4개의 인수 Unit 사용: 반환 값이 없습니다. 이것은 ID 품목이 아닙니다.

SUB Main()
    # 창 픽셀은 시작(100,120), 끝(260,180)입니다. serial, amount 또는 timeout가 없습니다.
    # 필수 요소가 이러한 위치에 있는 경우에만 사용하십시오. 품목의 경우 serial로 주소를 지정하는 것이 더 안정적입니다.

    # 창 픽셀은 시작(100,120), 끝(260,180)입니다. serial, amount 또는 timeout가 없습니다.
    UO.Drag(100, 120, 260, 180)
END SUB
```

**매개변수 및 실행 설명:**

- 창 픽셀은 시작(100,120), 끝(260,180)입니다. serial, amount 또는 timeout가 없습니다.
- 필수 요소가 이러한 위치에 있는 경우에만 사용하십시오. 품목의 경우 serial로 주소를 지정하는 것이 더 안정적입니다.

---

[ru](API-UO-Drag) · [en](API-UO-Drag-en) · [uk](API-UO-Drag-uk) · [de](API-UO-Drag-de) · [fr](API-UO-Drag-fr) · [it](API-UO-Drag-it) · [es](API-UO-Drag-es) · [zh-tw](API-UO-Drag-zh-tw) · [ja](API-UO-Drag-ja) · [ko](API-UO-Drag-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
