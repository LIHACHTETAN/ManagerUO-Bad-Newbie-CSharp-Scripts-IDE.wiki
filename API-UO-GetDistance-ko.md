# UO.GetDistance

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

최대 차이 X/Y를 기준으로 셀 내 거리를 측정합니다. 이는 길찾기가 없는 기하학적 추정입니다.

## 정확한 구문

```text
UO.GetDistance(ObjID:Any) -> Any
UO.GetDistance(id1:Any, x2:Any, y2:Any) -> Integer
UO.GetDistance(id:Integer) -> Integer
UO.GetDistance(id:String) -> Integer
UO.GetDistance(x1:Integer, y1:Integer, x2:Integer, y2:Integer) -> Integer
UO.GetDistance(x:Integer, y:Integer) -> Integer
```

## 매개변수

- `id` — 하나의 인수: serial 또는 로드된 객체의 별칭, 얻고자 하는 거리.
- `ObjID` — 하나의 인수: serial 또는 로드된 객체의 별칭, 얻고자 하는 거리.
- `x` — 두 가지 인수: 세계 목적지. 시작은 GetX(self), GetY(self) 입니다.
- `y` — 두 가지 인수: 세계 목적지. 시작은 GetX(self), GetY(self) 입니다.
- `id1` — 좌표가 원점 역할을 하는 개체의 serial/별명 세 개의 인수가 있는 형식입니다.
- `x1` — 4인수 형식에서는 원점이 좌표입니다. 이 양식에는 개체가 필요하지 않습니다.
- `y1` — 4인수 형식에서는 원점이 좌표입니다. 이 양식에는 개체가 필요하지 않습니다.
- `x2` — 3/4개의 인수가 있는 형식에서는 끝 좌표가 사용됩니다. 두 번째 개체의 serial와 혼동하지 마십시오.
- `y2` — 3/4개의 인수가 있는 형식에서는 끝 좌표가 사용됩니다. 두 번째 개체의 serial와 혼동하지 마십시오.

## 반환값

Integer - max(abs(x2-x1), abs(y2-y1)): 인접한 셀에 대한 수평, 수직 및 대각선의 거리는 1입니다. Z 높이와 장애물은 고려되지 않습니다. 알 수 없는 serial의 경우 단일 인수 형식은 0를 반환합니다. 문자가 없는 기존 객체의 경우 - 65535. 알 수 없는 id1의 경우 3인수 형식은 (0,0)를 사용하므로 먼저 Exists(id1)를 확인하세요.

## 동작

- 단일 객체 형태는 현재 범위 중심 World.RangeSize와 움직이는 몹의 단계 대기열의 마지막 위치를 사용합니다. 운전 중에는 결과가 GetX/GetY를 통한 계산과 다를 수 있습니다.
- 좌표 양식은 전달된 숫자와 함께 작동합니다. 게임 좌표의 경우 0..65535 범위를 사용합니다. Integer 극단값 및 델타 오버플로는 좌표를 지원하지 않습니다.
- 팀은 목표가 달성될 것이라고 약속하지 않습니다. 이동하려면 MoveXY/NewMoveXY가 필요하고 그 결과를 확인해야 합니다. 벽은 실제 경로를 더 길게 만들 수 있습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. GetDistance

최대 차이 X/Y를 기준으로 셀 내 거리를 측정합니다. 이는 길찾기가 없는 기하학적 추정입니다. 단일 객체 형태는 현재 범위 중심 World.RangeSize와 움직이는 몹의 단계 대기열의 마지막 위치를 사용합니다. 운전 중에는 결과가 GetX/GetY를 통한 계산과 다를 수 있습니다. 좌표 양식은 전달된 숫자와 함께 작동합니다. 게임 좌표의 경우 0..65535 범위를 사용합니다. 극단값 Integer 및 차이 오버플로는 좌표를 지원하지 않습니다. 팀은 목표가 달성될 것이라고 약속하지 않습니다. 이동하려면 MoveXY/NewMoveXY가 필요하고 그 결과를 확인해야 합니다. 벽은 실제 경로를 더 길게 만들 수 있습니다.

```csharp
public int GetDistance(string id) => GetDistance(GetObject(id));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetDistance`.

#### 2. GetDistance

`GetDistance` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `GetDistance`가 호출됩니다.

```csharp
public int GetDistance(int id) => bridge.GetDistance(id);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetDistance`.

#### 3. GetDistance

`GetDistance` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `GetX`, `GetY`가 호출됩니다.

```csharp
public int GetDistance(int x, int y) => GetDistance(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), x, y);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetDistance`.

#### 4. GetDistance

`GetDistance` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetDistance(int x1, int y1, int x2, int y2)
        {
            int dx = Math.Abs(x1 - x2);
            int dy = Math.Abs(y1 - y2);

            return Math.Max(dx, dy);
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetDistance`.

#### 5. GetDistance

`GetDistance` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `GetX`, `GetY`가 호출됩니다.

```csharp
public int GetDistance(InjectionValue id1, InjectionValue x2, InjectionValue y2)
        {
            var obj1 = GetObject(id1);
            int x1 = bridge.GetX(obj1);
            int y1 = bridge.GetY(obj1);

            return GetDistance(x1, y1, NumberConversions.ToInt(x2), NumberConversions.ToInt(y2));
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetDistance`.

#### 6. GetDistance

`GetDistance` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `GetHP`, `GetMaxHP`, `GetNotoriety`가 호출됩니다.

```csharp
return GetDistance(x1, y1, NumberConversions.ToInt(x2), NumberConversions.ToInt(y2));
        }

        public int GetHP() => GetHP("self");
        public int GetHP(string id) => GetHP(GetObject(id));
        public int GetHP(int id) => bridge.GetHP(id);

        public int GetMaxHP() => GetMaxHP("self");
        public int GetMaxHP(string id) => GetMaxHP(GetObject(id));
        public int GetMaxHP(int id) => bridge.GetMaxHP(id);

        public int GetNotoriety(string id) => GetNotoriety(GetObject(id));
        public int GetNotoriety(int id) => bridge.GetNotoriety(id);

        private string GetInfo(string arg)
        {
            if (arg.Equals("character", StringComparison.Ordinal))
                return GetName("self");
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetDistance`.

#### 7. ExecuteClientApiCompatibility

`ExecuteClientApiCompatibility` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `GetDistance`가 호출됩니다.

```csharp
case "getdistance": return new InjectionValue(bridge.GetDistance(Arg(0)));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 8. GetDistance

`GetDistance` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetDistance(int id) => WithEntity(id, e => e.Distance);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetDistance`.

#### 9. GetX

`GetX` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetX`.

#### 10. GetY

`GetY` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetY`.

#### 11. GetHP

`GetHP` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetHP`.

#### 12. GetMaxHP

`GetMaxHP` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetMaxHP`.

#### 13. GetNotoriety

`GetNotoriety` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `Get`가 호출됩니다.

```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetNotoriety`.

외부 명령의 결과: Integer - max(abs(x2-x1), abs(y2-y1)): 인접 셀에 대한 수평, 수직 및 대각선의 거리는 1의 거리를 갖습니다. Z 높이와 장애물은 고려되지 않습니다. 알 수 없는 serial의 경우 단일 인수 형식은 0를 반환합니다. 문자가 없는 기존 객체의 경우 - 65535. 알 수 없는 id1의 경우 3인수 형식은 (0,0)를 사용하므로 먼저 Exists(id1)를 확인하세요.


## 예제

### 목표 범위 확인

```vb
# 목표 범위 확인
#
# 최대 차이 X/Y를 기준으로 셀 내 거리를 측정합니다. 이는 길찾기가 없는 기하학적 추정입니다.
#
# Integer - max(abs(x2-x1), abs(y2-y1)): 인접한 셀에 대한 수평, 수직 및 대각선의 거리는 1입니다. Z 높이와 장애물은 고려되지 않습니다.
# 알 수 없는 serial의 경우 단일 인수 형식은 0를 반환합니다. 문자가 없는 기존 객체의 경우 - 65535. 알 수 없는 id1의 경우 3인수 형식은 (0,0)를
# 사용하므로 먼저 Exists(id1)를 확인하세요.

SUB Main()
    # target - type가 아닌 serial입니다. Exists 검사는 알 수 없는 물체의 영점이 가까운 대상으로 오인되는 것을 방지합니다.
    # distance<=2는 X/Y에 대해 범위를 확인합니다. 가시성과 통행성은 별도로 확인됩니다.

    # target - type가 아닌 serial입니다. Exists 검사는 알 수 없는 물체의 영점이 가까운 대상으로 오인되는 것을 방지합니다.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        VAR distance = UO.GetDistance(target)
        IF distance <= 2 THEN
            UO.Print('Target is within two tiles')
        END IF
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- target - type가 아닌 serial입니다. Exists 검사는 알 수 없는 물체의 영점이 가까운 대상으로 오인되는 것을 방지합니다.
- distance<=2는 X/Y에 대해 범위를 확인합니다. 가시성과 통행성은 별도로 확인됩니다.

### 두 점 사이의 거리

```vb
# 두 점 사이의 거리
#
# 최대 차이 X/Y를 기준으로 셀 내 거리를 측정합니다. 이는 길찾기가 없는 기하학적 추정입니다.
#
# Integer - max(abs(x2-x1), abs(y2-y1)): 인접한 셀에 대한 수평, 수직 및 대각선의 거리는 1입니다. Z 높이와 장애물은 고려되지 않습니다.
# 알 수 없는 serial의 경우 단일 인수 형식은 0를 반환합니다. 문자가 없는 기존 객체의 경우 - 65535. 알 수 없는 id1의 경우 3인수 형식은 (0,0)를
# 사용하므로 먼저 Exists(id1)를 확인하세요.

SUB Main()
    # x1=100, y1=200, x2=103, y2=204. 차이점은 3와 4입니다.
    # 결과는 7도 아니고 유클리드 5도 아닌 4입니다.

    # x1=100, y1=200, x2=103, y2=204. 차이점은 3와 4입니다.
    VAR distance = UO.GetDistance(100, 200, 103, 204)
    UO.Print(STR(distance))
END SUB
```

**매개변수 및 실행 설명:**

- x1=100, y1=200, x2=103, y2=204. 차이점은 3와 4입니다.
- 결과는 7도 아니고 유클리드 5도 아닌 4입니다.

### 사물과 캐릭터에서 시작하세요

```vb
# 사물과 캐릭터에서 시작하세요
#
# 최대 차이 X/Y를 기준으로 셀 내 거리를 측정합니다. 이는 길찾기가 없는 기하학적 추정입니다.
#
# Integer - max(abs(x2-x1), abs(y2-y1)): 인접한 셀에 대한 수평, 수직 및 대각선의 거리는 1입니다. Z 높이와 장애물은 고려되지 않습니다.
# 알 수 없는 serial의 경우 단일 인수 형식은 0를 반환합니다. 문자가 없는 기존 객체의 경우 - 65535. 알 수 없는 id1의 경우 3인수 형식은 (0,0)를
# 사용하므로 먼저 Exists(id1)를 확인하세요.

SUB Main()
    # 두 인수 x/y는 self의 현재 위치를 사용합니다. 세 개의 인수 id1/x2/y2를 사용하면 시작 개체를 명시적으로 지정할 수 있습니다.
    # 일정한 위치에서는 두 수량 모두 3와 같습니다. 좌표는 지도 경계 내에 있어야 합니다.

    # 두 인수 x/y는 self의 현재 위치를 사용합니다. 세 개의 인수 id1/x2/y2를 사용하면 시작 개체를 명시적으로 지정할 수 있습니다.
    VAR x = UO.GetX() + 3
    VAR y = UO.GetY() + 1
    VAR fromSelf = UO.GetDistance(x, y)
    VAR fromObject = UO.GetDistance('self', x, y)
    UO.Print(STR(fromSelf) + ' / ' + STR(fromObject))
END SUB
```

**매개변수 및 실행 설명:**

- 두 인수 x/y는 self의 현재 위치를 사용합니다. 세 개의 인수 id1/x2/y2를 사용하면 시작 개체를 명시적으로 지정할 수 있습니다.
- 일정한 위치에서는 두 수량 모두 3와 같습니다. 좌표는 지도 경계 내에 있어야 합니다.

---

[ru](API-UO-GetDistance) · [en](API-UO-GetDistance-en) · [uk](API-UO-GetDistance-uk) · [de](API-UO-GetDistance-de) · [fr](API-UO-GetDistance-fr) · [it](API-UO-GetDistance-it) · [es](API-UO-GetDistance-es) · [zh-tw](API-UO-GetDistance-zh-tw) · [ja](API-UO-GetDistance-ja) · [ko](API-UO-GetDistance-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
