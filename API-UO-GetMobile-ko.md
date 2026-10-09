# UO.GetMobile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

ID 속성의 간략한 기록을 수집합니다.

## 정확한 구문

```text
UO.GetMobile(ID:Any) -> Any
```

## 매개변수

- `ID` — 특정 개체의 Serial/ID: Integer, 십진수/hex 문자열 또는 설정된 별칭 self, backpack, lasttarget, lastobject 또는 이름 AddObject. 이것은 graphic/type가 아닙니다.

## 반환값

9 필드의 Array: [0] Integer serial, [1] String 이름, [2] Integer X, [3] Integer Y, [4] Integer Z, [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8] Integer 방향 0..7. 알 수 없는 ID의 경우 배열에는 9 필드도 있습니다. 전달된 ID가 저장되고 이름은 비어 있으며 사용할 수 없는 숫자 속성은 0와 같습니다. 이것은 완전한 Pascal record TMobile가 아닙니다.

## 동작

- 클라이언트가 이미 다운로드한 데이터를 읽습니다. 이 명령은 전체 서버에서 컨테이너를 열거나 항목을 이동하거나 개체를 다운로드하지 않습니다.
- Array는 0의 인덱스가 포함된 배열입니다. VAR에 저장하고, 접속 전 GetArrayLength를 확인하세요. 스냅샷을 찍은 후 요소가 세계에서 사라질 수 있습니다. 조치를 취하기 전에 Exists(serial)를 확인하세요.
- 9개의 필드가 있다고 해서 캐릭터의 존재가 확인되는 것은 아닙니다. Exists를 사용하세요. 명령 자체는 ID가 Mobile에 속하는지 확인하지 않습니다. 항목의 이름/좌표 및 0개의 문자 속성이 반환될 수 있습니다.
- 다른 캐릭터의 HP/MaxHP는 서버에서 보내는 스케일에 따라 달라집니다. Z - 장비 레이어가 아닌 높이입니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

ID 속성의 간략한 기록을 수집합니다. 이 단계에서는 `GetName`, `GetX`, `GetY`, `GetZ`, `GetHP`, `GetMaxHP`, `GetNotoriety`, `GetDir`가 호출됩니다. 클라이언트가 이미 다운로드한 데이터를 읽습니다. 이 명령은 전체 서버에서 컨테이너를 열거나 항목을 이동하거나 개체를 다운로드하지 않습니다. Array는 0의 인덱스가 포함된 배열입니다. VAR에 저장하고, 접속 전 GetArrayLength를 확인하세요. 스냅샷을 찍은 후 요소가 세계에서 사라질 수 있습니다. 조치를 취하기 전에 Exists(serial)를 확인하세요. 9개의 필드가 있다고 해서 캐릭터의 존재가 확인되는 것은 아닙니다. Exists를 사용하세요. 팀 자체에서는 ID가 Mobile에 속하는지 확인하지 않습니다. 항목의 이름/좌표 및 0개의 문자 속성이 반환될 수 있습니다. 다른 캐릭터의 HP/MaxHP는 서버에서 보내는 스케일에 따라 달라집니다. Z - 장비 레이어가 아닌 높이입니다.

```csharp
case "getmobile":
                {
                    int id = Arg(0);
                    return new InjectionValue(new[]
                    {
                        new InjectionValue(id), new InjectionValue(bridge.GetName(id)), new InjectionValue(bridge.GetX(id)),
                        new InjectionValue(bridge.GetY(id)), new InjectionValue(bridge.GetZ(id)), new InjectionValue(bridge.GetHP(id)),
                        new InjectionValue(bridge.GetMaxHP(id)), new InjectionValue(bridge.GetNotoriety(id)), new InjectionValue(bridge.GetDir(id))
                    });
                }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. GetName

`GetName` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `Get`가 호출됩니다.

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetName`.

#### 3. GetX

`GetX` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetX`.

#### 4. GetY

`GetY` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetY`.

#### 5. GetZ

`GetZ` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetZ`.

#### 6. GetHP

`GetHP` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetHP`.

#### 7. GetMaxHP

`GetMaxHP` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetMaxHP`.

#### 8. GetNotoriety

`GetNotoriety` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `Get`가 호출됩니다.

```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetNotoriety`.

#### 9. GetDir

`GetDir` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `Get`가 호출됩니다.

```csharp
public int GetDir(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetDir`.

외부 명령의 결과: 9 필드의 Array: [0] Integer serial, [1] String 이름, [2] Integer X, [3] Integer Y, [4] Integer Z, [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8] Integer 방향 0..7. 알 수 없는 ID의 경우 배열에는 9 필드도 있습니다. 전달된 ID가 저장되고 이름은 비어 있으며 사용할 수 없는 숫자 속성은 0와 같습니다. 이것은 완전한 Pascal record TMobile가 아닙니다.


## 예제

### 캐릭터의 이름과 건강 상태를 읽어보세요

```vb
# 캐릭터의 이름과 건강 상태를 읽어보세요
#
# ID 속성의 간략한 기록을 수집합니다.
#
# 9 필드의 Array: [0] Integer serial, [1] String 이름, [2] Integer X, [3] Integer Y, [4] Integer Z,
# [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8] Integer 방향 0..7. 알 수 없는 ID의 경우
# 배열에는 9 필드도 있습니다. 전달된 ID가 저장되고 이름은 비어 있으며 사용할 수 없는 숫자 속성은 0와 같습니다. 이것은 완전한 Pascal record
# TMobile가 아닙니다.

SUB Main()
    # ID=self. [1]는 이름이고, [5]/[6]는 Mana가 아닌 현재 및 최대 HP입니다.
    # 배열에는 9개의 필드가 고정되어 있습니다. 세계에 들어가기 전 빈 이름과 0/0가 가능합니다.

    # ID=self. [1]는 이름이고, [5]/[6]는 Mana가 아닌 현재 및 최대 HP입니다.
    VAR mobile = UO.GetMobile('self')
    UO.Print(mobile[1] + ': ' + STR(mobile[5]) + '/' + STR(mobile[6]))
END SUB
```

**매개변수 및 실행 설명:**

- ID=self. [1]는 이름이고, [5]/[6]는 Mana가 아닌 현재 및 최대 HP입니다.
- 배열에는 9개의 필드가 고정되어 있습니다. 세계에 들어가기 전 빈 이름과 0/0가 가능합니다.

### 선택한 캐릭터의 좌표 읽기

```vb
# 선택한 캐릭터의 좌표 읽기
#
# ID 속성의 간략한 기록을 수집합니다.
#
# 9 필드의 Array: [0] Integer serial, [1] String 이름, [2] Integer X, [3] Integer Y, [4] Integer Z,
# [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8] Integer 방향 0..7. 알 수 없는 ID의 경우
# 배열에는 9 필드도 있습니다. 전달된 ID가 저장되고 이름은 비어 있으며 사용할 수 없는 숫자 속성은 0와 같습니다. 이것은 완전한 Pascal record
# TMobile가 아닙니다.

SUB Main()
    # lasttarget는 문자를 가리켜야 합니다. [2]/[3]/[4] - 세계의 X/Y/Z.
    # 먼저, 물체의 존재 여부를 확인합니다. target가 가방에 있는 아이템인 경우 좌표는 해당 아이템의 검프를 참조합니다.

    # lasttarget는 문자를 가리켜야 합니다. [2]/[3]/[4] - 세계의 X/Y/Z.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        VAR mobile = UO.GetMobile(target)
        UO.Print(STR(mobile[2]) + ',' + STR(mobile[3]) + ',' + STR(mobile[4]))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- lasttarget는 문자를 가리켜야 합니다. [2]/[3]/[4] - 세계의 X/Y/Z.
- 먼저, 물체의 존재 여부를 확인합니다. target가 가방에 있는 아이템인 경우 좌표는 해당 아이템의 검프를 참조합니다.

### 선택한 Mobile의 상태를 확인하세요.

```vb
# 선택한 Mobile의 상태를 확인하세요.
#
# ID 속성의 간략한 기록을 수집합니다.
#
# 9 필드의 Array: [0] Integer serial, [1] String 이름, [2] Integer X, [3] Integer Y, [4] Integer Z,
# [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8] Integer 방향 0..7. 알 수 없는 ID의 경우
# 배열에는 9 필드도 있습니다. 전달된 ID가 저장되고 이름은 비어 있으며 사용할 수 없는 숫자 속성은 0와 같습니다. 이것은 완전한 Pascal record
# TMobile가 아닙니다.

SUB Main()
    # [7]는 notoriety의 값이고, [8]는 0..7의 방향입니다. type 필드가 없습니다.
    # 이 명령은 알려진 데이터를 읽지만 캐릭터를 지시하거나 전투 모드를 전환하지는 않습니다.

    # [7]는 notoriety의 값이고, [8]는 0..7의 방향입니다. type 필드가 없습니다.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        VAR mobile = UO.GetMobile(target)
        UO.Print('Notoriety: ' + STR(mobile[7]))
        UO.Print('Direction: ' + STR(mobile[8]))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- [7]는 notoriety의 값이고, [8]는 0..7의 방향입니다. type 필드가 없습니다.
- 이 명령은 알려진 데이터를 읽지만 캐릭터를 지시하거나 전투 모드를 전환하지는 않습니다.

---

[ru](API-UO-GetMobile) · [en](API-UO-GetMobile-en) · [uk](API-UO-GetMobile-uk) · [de](API-UO-GetMobile-de) · [fr](API-UO-GetMobile-fr) · [it](API-UO-GetMobile-it) · [es](API-UO-GetMobile-es) · [zh-tw](API-UO-GetMobile-zh-tw) · [ja](API-UO-GetMobile-ja) · [ko](API-UO-GetMobile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
