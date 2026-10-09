# UO.GetName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

클라이언트가 알고 있는 아이템이나 캐릭터의 이름을 읽습니다.

## 정확한 구문

```text
UO.GetName() -> String
UO.GetName(ObjID:Any) -> Any
UO.GetName(id:Integer) -> String
UO.GetName(id:String) -> String
```

## 매개변수

- `id` — graphic/type가 아닌 Serial/ID 개체입니다. 숫자, hex-문자열, 표준 이름 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse 또는 이름 AddObject. 별칭을 설정해야 합니다. 존재 여부는 Exists로 확인됩니다. 인수가 없는 등록 양식은 self를 사용합니다.
- `ObjID` — graphic/type가 아닌 Serial/ID 개체입니다. 숫자, hex-문자열, 표준 이름 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse 또는 이름 AddObject. 별칭을 설정해야 합니다. 존재 여부는 Exists로 확인됩니다. 인수가 없는 등록 양식은 self를 사용합니다.

## 반환값

String는 객체의 이름입니다. 알 수 없는 개체 또는 아직 획득되지 않은 이름의 경우 빈 문자열 ""가 생성됩니다. 이는 serial나 type 또는 tooltip의 전체 속성 목록이 아닙니다.

## 동작

- 클라이언트에 이미 알려진 최신 데이터를 읽습니다. 업데이트 요청이 서버로 전송되지 않습니다.
- 알 수 없는 개체와 아직 검색되지 않은 속성은 null/빈 값을 가질 수 있습니다. Exists 및 특정 동작의 조건을 확인하세요.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. GetName

클라이언트가 알고 있는 아이템이나 캐릭터의 이름을 읽습니다. 이 단계에서는 `GetName`, `GetGraphics`, `GetColor`, `GetLayer`, `ContainerOf`가 호출됩니다. 클라이언트에 이미 알려진 최신 데이터를 읽습니다. 업데이트 요청이 서버로 전송되지 않습니다. 알 수 없는 개체와 아직 검색되지 않은 속성은 null/빈 값을 가질 수 있습니다. Exists와 특정 동작의 조건을 확인하세요.

```csharp
return GetName("self");

            return "UNKNOWN";
        }

        public string GetName() => GetName("self");
        public string GetName(string id) => GetName(GetObject(id));
        public string GetName(int id) => bridge.GetName(id);

        public string GetGraphics() => GetGraphics(bridge.Self);
        public string GetGraphics(string id) => GetGraphics(GetObject(id));
        public string GetGraphics(int id) => $"0x{bridge.GetGraphics(id):X4}";

        public string GetColor() => GetColor(new InjectionValue(bridge.Self));
        public string GetColor(InjectionValue id) => NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)));
        public string GetLayer() => GetLayer(new InjectionValue(bridge.Self));
        public string GetLayer(InjectionValue id) => ConvertLayer(bridge.GetLayer(GetObject(id)));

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
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetName`.

#### 2. GetName

`GetName` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public string GetName() => GetName("self");
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetName`.

#### 3. GetName

`GetName` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public string GetName(string id) => GetName(GetObject(id));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetName`.

#### 4. GetName

`GetName` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `GetName`가 호출됩니다.

```csharp
public string GetName(int id) => bridge.GetName(id);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetName`.

#### 5. ExecuteClientApiCompatibility

`ExecuteClientApiCompatibility` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `GetName`가 호출됩니다.

```csharp
case "getname":
                case "charname": return new InjectionValue(bridge.GetName(Arg(0, bridge.Self)));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 6. GetName

`GetName` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `Get`가 호출됩니다.

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetName`.

#### 7. GetGraphics

`GetGraphics` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetGraphics`.

#### 8. GetColor

`GetColor` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetColor`.

#### 9. GetLayer

`GetLayer` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetLayer(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Layer : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetLayer`.

#### 10. ContainerOf

`ContainerOf` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int ContainerOf(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Container : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `ContainerOf`.

외부 명령의 결과: String - 개체 이름. 알 수 없는 개체 또는 아직 획득되지 않은 이름의 경우 빈 문자열 ""가 생성됩니다. 이는 serial나 type 또는 tooltip의 전체 속성 목록이 아닙니다.


## 예제

### 캐릭터 이름 인쇄

```vb
# 캐릭터 이름 인쇄
#
# 클라이언트가 알고 있는 아이템이나 캐릭터의 이름을 읽습니다.
#
# String는 객체의 이름입니다. 알 수 없는 개체 또는 아직 획득되지 않은 이름의 경우 빈 문자열 ""가 생성됩니다. 이는 serial나 type 또는 tooltip의
# 전체 속성 목록이 아닙니다.

SUB Main()
    # 인수가 없으면 self가 사용됩니다.
    # 결과는 이름 텍스트이며 직접 표시할 수 있습니다.

    # 인수가 없으면 self가 사용됩니다.
    VAR name = UO.GetName()
    UO.Print(name)
END SUB
```

**매개변수 및 실행 설명:**

- 인수가 없으면 self가 사용됩니다.
- 결과는 이름 텍스트이며 직접 표시할 수 있습니다.

### 프로세스 알 수 없는 대상 이름

```vb
# 프로세스 알 수 없는 대상 이름
#
# 클라이언트가 알고 있는 아이템이나 캐릭터의 이름을 읽습니다.
#
# String는 객체의 이름입니다. 알 수 없는 개체 또는 아직 획득되지 않은 이름의 경우 빈 문자열 ""가 생성됩니다. 이는 serial나 type 또는 tooltip의
# 전체 속성 목록이 아닙니다.

SUB Main()
    # lasttarget — 객체 별칭. GetName는 새로운 target를 열지 않습니다.
    # 빈 이름은 개체가 없다는 것을 증명하지 않습니다. 첫째, serial에 대한 정보는 이름 없이 올 수 있습니다.

    # lasttarget — 객체 별칭. GetName는 새로운 target를 열지 않습니다.
    VAR name = UO.GetName('lasttarget')
    IF name = '' THEN
        UO.Print('Name is not available')
    ELSE
        UO.Print('Target: ' + name)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- lasttarget — 객체 별칭. GetName는 새로운 target를 열지 않습니다.
- 빈 이름은 개체가 없다는 것을 증명하지 않습니다. 첫째, serial에 대한 정보는 이름 없이 올 수 있습니다.

### 이름 대소문자를 구분하지 않고 비교

```vb
# 이름 대소문자를 구분하지 않고 비교
#
# 클라이언트가 알고 있는 아이템이나 캐릭터의 이름을 읽습니다.
#
# String는 객체의 이름입니다. 알 수 없는 개체 또는 아직 획득되지 않은 이름의 경우 빈 문자열 ""가 생성됩니다. 이는 serial나 type 또는 tooltip의
# 전체 속성 목록이 아닙니다.

SUB Main()
    # LCASE는 비교를 위해 문자열을 소문자로 변환합니다.
    # 이름은 서버에 의해 설정되며 현지화될 수 있습니다. 그래픽 유형별로 선택하려면 FindType/GetGraphic를 사용하십시오.

    # LCASE는 비교를 위해 문자열을 소문자로 변환합니다.
    VAR name = UO.GetName('lastobject')
    IF LCASE(name) = 'gold' THEN
        UO.Print('Known name matches')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- LCASE는 비교를 위해 문자열을 소문자로 변환합니다.
- 이름은 서버에 의해 설정되며 현지화될 수 있습니다. 그래픽 유형별로 선택하려면 FindType/GetGraphic를 사용하십시오.

---

[ru](API-UO-GetName) · [en](API-UO-GetName-en) · [uk](API-UO-GetName-uk) · [de](API-UO-GetName-de) · [fr](API-UO-GetName-fr) · [it](API-UO-GetName-it) · [es](API-UO-GetName-es) · [zh-tw](API-UO-GetName-zh-tw) · [ja](API-UO-GetName-ja) · [ko](API-UO-GetName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
