# UO.CountEx

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

검색을 수행하고 찾은 항목의 단위를 요약합니다.

## 정확한 구문

```text
UO.CountEx(ObjType:Any, Color:Any, Container:Any) -> Integer
```

## 매개변수

- `type` — serial가 아닌 아이템(예: 0x0EED)의 Graphic/type입니다. -1 또는 0xFFFF - 모든 type.
- `ObjType` — serial가 아닌 아이템(예: 0x0EED)의 Graphic/type입니다. -1 또는 0xFFFF - 모든 type.
- `color` — Hue 항목; -1 또는 0xFFFF - 모든 색상. Count(type) 및 CountGround(type)에서 기본값은 -1입니다.
- `Color` — Hue 항목; -1 또는 0xFFFF - 모든 색상. Count(type) 및 CountGround(type)에서 기본값은 -1입니다.
- `container` — Count(type,color,container): my 또는 숫자 -1 - 루트 소유자가 self인 모든 항목(장비 및 중첩 가방 포함) backpack/serial — 지정된 컨테이너의 내용은 재귀적입니다. UO.Ground(), 명시적 0/"0", ground 또는 1 - 지상에 있는 아이템 및 Mobile. CountEx에서 숫자 -1 및 0xFFFFFFFF도 지면을 의미하고, 구체적인 serial는 직접적인 내용만을 의미합니다. CountEx는 backpack를 수용하고 AddObject라는 이름을 지정합니다. 알 수 없는 이름으로 인해 스크립트 오류가 발생합니다. 호출하기 전에 수신된 serial를 확인하십시오. 명시적 null은 누락된 컨테이너가 아닌 접지를 선택합니다.
- `Container` — Count(type,color,container): my 또는 숫자 -1 - 루트 소유자가 self인 모든 항목(장비 및 중첩 가방 포함) backpack/serial — 지정된 컨테이너의 내용은 재귀적입니다. UO.Ground(), 명시적 0/"0", ground 또는 1 - 지상에 있는 아이템 및 Mobile. CountEx에서 숫자 -1 및 0xFFFFFFFF도 지면을 의미하고, 구체적인 serial는 직접적인 내용만을 의미합니다. CountEx는 backpack를 수용하고 AddObject라는 이름을 지정합니다. 알 수 없는 이름으로 인해 스크립트 오류가 발생합니다. 호출하기 전에 수신된 serial를 확인하십시오. 명시적 null은 누락된 컨테이너가 아닌 접지를 선택합니다.

## 반환값

Integer - 발견된 항목의 max(1, Amount)의 합계입니다. 각 Mobile는 1를 추가합니다. 0 일치하는 항목이 없습니다. 이는 스택 수가 아니라 유닛 수입니다. FindItem, FindCount, FindFullQuantity 및 GetFoundItems는 ​​동시에 업데이트됩니다.

## 동작

- Count는 하나 또는 두 개의 인수를 사용하여 장비 및 중첩된 가방을 포함하여 self가 소유한 항목을 검색합니다. CountGround는 일치하는 Mobile를 포함하여 항상 토지를 검색하지만 self는 제외합니다.
- Count(type,color,serial)는 중첩된 백, CountEx(type,color,serial)를 우회하며 직접 콘텐츠만 우회합니다. 토지에는 FindDistance/FindVertical 제한 사항이 적용됩니다. 발견된 객체에는 Ignore가 적용됩니다.
- 결과는 이미 받은 컨테이너의 내용물에 따라 달라집니다. 전체 인벤토리에 대한 자동 열기 또는 서버 요청은 없습니다.
- 여기서 Basic CountEx는 Count와 동일한 방식으로 전체 검색 결과를 대체합니다. 이는 검색 필드가 복원되는 Stealth CountEx 도움말과 다릅니다. 이전 ID 배열이 여전히 필요한 경우 계산하기 전에 UO.GetFoundItems()를 저장하십시오.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

검색을 수행하고 찾은 항목의 단위를 요약합니다. 이 단계에서는 `FindType`, `FindFullQuantity`가 호출됩니다. Count는 하나 또는 두 개의 인수를 사용하여 장비 및 중첩된 가방을 포함하여 self가 소유한 항목을 검색합니다. CountGround는 일치하는 Mobile를 포함하여 항상 토지를 검색하지만 self는 제외합니다. Count(type,color,serial)는 중첩된 백, CountEx(type,color,serial) - 직접 콘텐츠만 우회합니다. FindDistance/FindVertical 제한은 토지에 적용됩니다. Ignore는 ​​발견된 개체에 적용됩니다. 결과는 이미 받은 컨테이너의 내용물에 따라 달라집니다. 전체 인벤토리에 대한 자동 열기 또는 서버 요청은 없습니다. 이 Basic에서는 CountEx가 Count와 동일한 방식으로 전체 검색 결과를 대체합니다. 이는 검색 필드가 복원되는 Stealth CountEx 도움말과 다릅니다. 이전 ID 배열이 여전히 필요한 경우 계산하기 전에 UO.GetFoundItems()를 저장하십시오.

```csharp
case "countex":
                    bridge.FindType(ResolveType(arguments[0]), Arg(1), StealthContainer(2), -1, false);
                    return new InjectionValue(bridge.FindFullQuantity());
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. ResolveType

`ResolveType` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
private int ResolveType(string type) => ResolveType(new InjectionValue(type));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ResolveType`.

#### 3. ResolveType

`ResolveType` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. `Types`의 상태를 읽거나 변경합니다.

```csharp
private int ResolveType(InjectionValue type)
        {
            if (type.Kind == InjectionValueKind.String && state.Types.TryGet(type.String, out int graphic))
                return graphic;
            return NumberConversions.ToInt(type);
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ResolveType`.

#### 4. ResolveType

`ResolveType` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `IsTargeting`, `GetWaitTargetQueue`, `CancelTarget`가 호출됩니다.

```csharp
targetTypeValue,
                ResolveType(type),
                NumberConversions.ToInt(x),
                NumberConversions.ToInt(y),
                NumberConversions.ToInt(z)
            );
        }

        public int IsTargeting() => bridge.IsTargeting();

        public void CancelTarget()
        {
            var waitTargetQueue = bridge.GetWaitTargetQueue();
            if (waitTargetQueue.Length > 0 || bridge.IsTargeting() != 0)
            {
                bridge.CancelTarget();
                SystemMessage("Targeting cancelled");
            }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ResolveType`.

#### 5. FindType

`FindType` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. `IgnoreTypeLists`, `SelectedIgnoreList`의 상태를 읽거나 변경합니다.

```csharp
public int FindType(int type, int color, int containerId, int range, bool recursive)
        {
            return Invoke(() =>
            {
                ResetFindResults();
                IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList);
                int effectiveRange = ResolveFindRange(range);

                foreach (Item item in _world.Items.Values)
                {
                    if (!MatchesFindIdentity(item, type, color, ignoredTypes)
                        || !MatchesFindContainer(item, containerId, effectiveRange, recursive))
                    {
                        continue;
                    }

                    RegisterFound(item);
                }

                // Mobiles (players, NPCs and monsters) live in World.Mobiles rather
                // than World.Items. Basic treats a mobile as a ground/world object,
                // so include it whenever FindType searches the ground.
                if (IsGroundFindContainer(containerId))
                {
                    foreach (Mobile mobile in _world.Mobiles.Values)
                    {
                        if (!MatchesFindMobile(mobile, type, color, effectiveRange, ignoredTypes))
                        {
                            continue;
                        }

                        RegisterFound(mobile);
                    }
                }

                return _findItem;
            });
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `FindType`.

#### 6. FindFullQuantity

`FindFullQuantity` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int FindFullQuantity() => _findFullQuantity;
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `FindFullQuantity`.

#### 7. IsTargeting

`IsTargeting` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int IsTargeting() => Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `IsTargeting`.

#### 8. GetWaitTargetQueue

`GetWaitTargetQueue` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `GetPendingTargetSerials`가 호출됩니다.

```csharp
public int[] GetWaitTargetQueue() => _manager.GetPendingTargetSerials();
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetWaitTargetQueue`.

#### 9. CancelTarget

`CancelTarget` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `ClearPendingTargets`가 호출됩니다.

```csharp
public void CancelTarget() => Invoke(() =>
        {
            _manager.ClearPendingTargets();
            _world.TargetManager.CancelTarget();
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `CancelTarget`.

외부 명령의 결과: Integer - 발견된 항목의 max(1, Amount)의 합계입니다. 각 Mobile는 1를 추가합니다. 0 일치하는 항목이 없습니다. 이는 스택 수가 아니라 유닛 수입니다. FindItem, FindCount, FindFullQuantity 및 GetFoundItems는 ​​동시에 업데이트됩니다.


## 예제

### 금의 단위 계산

```vb
# 금의 단위 계산
#
# 검색을 수행하고 찾은 항목의 단위를 요약합니다.
#
# Integer - 발견된 항목의 max(1, Amount)의 합계입니다. 각 Mobile는 1를 추가합니다. 0 일치하는 항목이 없습니다. 이는 스택 수가 아니라 유닛
# 수입니다. FindItem, FindCount, FindFullQuantity 및 GetFoundItems는 ​​동시에 업데이트됩니다.

SUB Main()
    # type=0x0EED, color=-1. 지역 - 배낭; 재귀성 Count/CountEx의 차이를 고려하세요.
    # 1000의 하나의 스택은 1가 아닌 units=1000를 제공합니다.

    # type=0x0EED, color=-1. 지역 - 배낭; 재귀성 Count/CountEx의 차이를 고려하세요.
    VAR units = UO.CountEx(0x0EED, -1, 'backpack')
    UO.Print('Units: ' + STR(units))
END SUB
```

**매개변수 및 실행 설명:**

- type=0x0EED, color=-1. 지역 - 배낭; 재귀성 Count/CountEx의 차이를 고려하세요.
- 1000의 하나의 스택은 1가 아닌 units=1000를 제공합니다.

### 단위와 개체 수를 별도로 표시

```vb
# 단위와 개체 수를 별도로 표시
#
# 검색을 수행하고 찾은 항목의 단위를 요약합니다.
#
# Integer - 발견된 항목의 max(1, Amount)의 합계입니다. 각 Mobile는 1를 추가합니다. 0 일치하는 항목이 없습니다. 이는 스택 수가 아니라 유닛
# 수입니다. FindItem, FindCount, FindFullQuantity 및 GetFoundItems는 ​​동시에 업데이트됩니다.

SUB Main()
    # FindCount는 다른 검색 전에 Count 직후에 읽혀집니다.
    # 50의 두 스택은 2 items 및 100 units를 생성합니다.

    # FindCount는 다른 검색 전에 Count 직후에 읽혀집니다.
    VAR units = UO.CountEx(0x0EED, -1, 'backpack')
    VAR items = UO.FindCount()
    UO.Print(STR(items) + ' items, ' + STR(units) + ' units')
END SUB
```

**매개변수 및 실행 설명:**

- FindCount는 다른 검색 전에 Count 직후에 읽혀집니다.
- 50의 두 스택은 2 items 및 100 units를 생성합니다.

### 수량이 충분한 경우에만 계속하세요.

```vb
# 수량이 충분한 경우에만 계속하세요.
#
# 검색을 수행하고 찾은 항목의 단위를 요약합니다.
#
# Integer - 발견된 항목의 max(1, Amount)의 합계입니다. 각 Mobile는 1를 추가합니다. 0 일치하는 항목이 없습니다. 이는 스택 수가 아니라 유닛
# 수입니다. FindItem, FindCount, FindFullQuantity 및 GetFoundItems는 ​​동시에 업데이트됩니다.

SUB Main()
    # 100는 이 예에서 단위 임계값입니다.
    # 이는 상품 예약이 아닌 스냅샷 확인입니다. 검토 후 전송 시 수량은 변경될 수 있습니다.

    # 100는 이 예에서 단위 임계값입니다.
    VAR units = UO.CountEx(0x0EED, -1, 'backpack')
    IF units >= 100 THEN
        UO.Print('Enough units known to the client')
    ELSE
        UO.Print('Not enough known units')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 100는 이 예에서 단위 임계값입니다.
- 이는 상품 예약이 아닌 스냅샷 확인입니다. 검토 후 전송 시 수량은 변경될 수 있습니다.

---

[ru](API-UO-CountEx) · [en](API-UO-CountEx-en) · [uk](API-UO-CountEx-uk) · [de](API-UO-CountEx-de) · [fr](API-UO-CountEx-fr) · [it](API-UO-CountEx-it) · [es](API-UO-CountEx-es) · [zh-tw](API-UO-CountEx-zh-tw) · [ja](API-UO-CountEx-ja) · [ko](API-UO-CountEx-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
