# UO.ContainerOf

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

항목의 직계 상위 항목을 읽습니다.

## 정확한 구문

```text
UO.ContainerOf(name:Any) -> String
```

## 매개변수

- `name` — 특정 개체의 Serial/ID: Integer, 십진수/hex 문자열 또는 설정된 별칭 self, backpack, lasttarget, lastobject 또는 이름 AddObject. 이것은 graphic/type가 아닙니다.

## 반환값

컨테이너/캐릭터 소유자의 "0x40001234" - serial 형식의 String입니다. 지상에 있는 아이템의 경우 "0x00000000" 또는 "0xFFFFFFFF"입니다. 알 수 없는 이름/객체 또는 Mobile - "0x00000000"의 경우. 이는 컨테이너의 graphic도 아니고 아이템 자체의 ID도 아니며 중첩된 가방의 루트 소유자도 아닙니다.

## 동작

- 재귀 순회 및 서버 액세스 없이 로컬 항목의 Container 필드를 읽습니다. null 결과를 해석하기 전에 Exists를 확인하세요. Ground는 두 가지 유효한 표현을 사용합니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ContainerOf

항목의 직계 상위 항목을 읽습니다. 이 단계에서는 `ContainerOf`가 호출됩니다. 재귀 순회 및 서버 액세스 없이 로컬 항목의 Container 필드를 읽습니다. null 결과를 해석하기 전에 Exists를 확인하세요. Ground는 두 가지 유효한 표현을 사용합니다.

```csharp
public string ContainerOf(InjectionValue name)
        {
            if (TryGetObject(name, out int id))
            {
                var containerId = bridge.ContainerOf(id);
                if (containerId < 0)
                    return "0xFFFFFFFF";

                return $"0x{containerId:X8}";
            }

            return "0x00000000";
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ContainerOf`.

#### 2. ContainerOf

`ContainerOf` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int ContainerOf(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Container : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `ContainerOf`.

외부 명령의 결과: 컨테이너/소유자 문자의 "0x40001234" - serial 형식의 String. 지상에 있는 아이템의 경우 "0x00000000" 또는 "0xFFFFFFFF"입니다. 알 수 없는 이름/객체 또는 Mobile - "0x00000000"의 경우. 이는 컨테이너의 graphic도 아니고 아이템 자체의 ID도 아니며 중첩된 가방의 루트 소유자도 아닙니다.


## 예제

### 물품의 용기를 알아보세요

```vb
# 물품의 용기를 알아보세요
#
# 항목의 직계 상위 항목을 읽습니다.
#
# 컨테이너/캐릭터 소유자의 "0x40001234" - serial 형식의 String입니다. 지상에 있는 아이템의 경우 "0x00000000" 또는
# "0xFFFFFFFF"입니다. 알 수 없는 이름/객체 또는 Mobile - "0x00000000"의 경우. 이는 컨테이너의 graphic도 아니고 아이템 자체의 ID도
# 아니며 중첩된 가방의 루트 소유자도 아닙니다.

SUB Main()
    # item - 발견된 스택의 serial입니다. type=0x0EED는 FindType로만 전송됩니다.
    # parent는 배낭을 담고 있는 캐릭터가 아닌 배낭 자체를 의미합니다.

    # item - 발견된 스택의 serial입니다. type=0x0EED는 FindType로만 전송됩니다.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR parent = UO.ContainerOf(item)
        UO.Print(CStr(parent))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- item - 발견된 스택의 serial입니다. type=0x0EED는 FindType로만 전송됩니다.
- parent는 배낭을 담고 있는 캐릭터가 아닌 배낭 자체를 의미합니다.

### 배낭의 주인을 찾아보세요

```vb
# 배낭의 주인을 찾아보세요
#
# 항목의 직계 상위 항목을 읽습니다.
#
# 컨테이너/캐릭터 소유자의 "0x40001234" - serial 형식의 String입니다. 지상에 있는 아이템의 경우 "0x00000000" 또는
# "0xFFFFFFFF"입니다. 알 수 없는 이름/객체 또는 Mobile - "0x00000000"의 경우. 이는 컨테이너의 graphic도 아니고 아이템 자체의 ID도
# 아니며 중첩된 가방의 루트 소유자도 아닙니다.

SUB Main()
    # 논쟁은 배낭 자체입니다.
    # 장착된 배낭의 부모는 serial 캐릭터가 됩니다.

    # 논쟁은 배낭 자체입니다.
    VAR bag = UO.GetSerial('backpack')
    IF UO.Exists(bag) THEN
        UO.Print(CStr(UO.ContainerOf(bag)))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 논쟁은 배낭 자체입니다.
- 장착된 배낭의 부모는 serial 캐릭터가 됩니다.

### 지상에 있는 물건을 확인하세요

```vb
# 지상에 있는 물건을 확인하세요
#
# 항목의 직계 상위 항목을 읽습니다.
#
# 컨테이너/캐릭터 소유자의 "0x40001234" - serial 형식의 String입니다. 지상에 있는 아이템의 경우 "0x00000000" 또는
# "0xFFFFFFFF"입니다. 알 수 없는 이름/객체 또는 Mobile - "0x00000000"의 경우. 이는 컨테이너의 graphic도 아니고 아이템 자체의 ID도
# 아니며 중첩된 가방의 루트 소유자도 아닙니다.

SUB Main()
    # GetContent("ground")는 컨테이너 외부에 ID 아이템을 제공합니다.
    # 토지에 대한 두 표현 모두 유효합니다. Exists가 없는 하나의 null 부모만으로는 객체의 위치를 ​​추론하기에 충분하지 않습니다.

    # GetContent("ground")는 컨테이너 외부에 ID 아이템을 제공합니다.
    VAR items = UO.GetContent('ground')
    IF GetArrayLength(items) > 0 THEN
        VAR item = items[0]
        IF UO.Exists(item) THEN
            UO.Print(CStr(UO.ContainerOf(item)))
        END IF
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- GetContent("ground")는 컨테이너 외부에 ID 아이템을 제공합니다.
- 토지에 대한 두 표현 모두 유효합니다. Exists가 없는 하나의 null 부모만으로는 객체의 위치를 ​​추론하기에 충분하지 않습니다.

---

[ru](API-UO-ContainerOf) · [en](API-UO-ContainerOf-en) · [uk](API-UO-ContainerOf-uk) · [de](API-UO-ContainerOf-de) · [fr](API-UO-ContainerOf-fr) · [it](API-UO-ContainerOf-it) · [es](API-UO-ContainerOf-es) · [zh-tw](API-UO-ContainerOf-zh-tw) · [ja](API-UO-ContainerOf-ja) · [ko](API-UO-ContainerOf-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
