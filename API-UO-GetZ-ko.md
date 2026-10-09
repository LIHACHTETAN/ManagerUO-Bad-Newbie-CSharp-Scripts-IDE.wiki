# UO.GetZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

로드된 개체 또는 현재 문자의 Z 필드를 읽습니다.

## 정확한 구문

```text
UO.GetZ() -> Integer
UO.GetZ(ObjID:Any) -> Any
UO.GetZ(id:Integer) -> Integer
UO.GetZ(id:String) -> Integer
```

## 매개변수

- `id` — graphic/type가 아닌 Serial/ID 개체입니다. 숫자, hex-문자열, 표준 이름 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse 또는 이름 AddObject. 별칭을 설정해야 합니다. 존재 여부는 Exists로 확인됩니다. 인수가 없는 등록 양식은 self를 사용합니다.
- `ObjID` — graphic/type가 아닌 Serial/ID 개체입니다. 숫자, hex-문자열, 표준 이름 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse 또는 이름 AddObject. 별칭을 설정해야 합니다. 존재 여부는 Exists로 확인됩니다. 인수가 없는 등록 양식은 self를 사용합니다.

## 반환값

Integer — Z의 높이. 알 수 없는 객체의 경우 0가 반환됩니다. 0도 유효한 좌표입니다. 높이는 음수일 수 있습니다. 이것은 장비 레이어나 정적 인덱스가 아닙니다.

## 동작

- 클라이언트에 이미 알려진 최신 데이터를 읽습니다. 업데이트 요청이 서버로 전송되지 않습니다.
- 알 수 없는 개체와 아직 검색되지 않은 속성은 null/빈 값을 가질 수 있습니다. Exists 및 특정 동작의 조건을 확인하세요.
- 지상에 있는 캐릭터나 물체의 경우 이는 세계 좌표입니다. 컨테이너 X/Y 내부의 항목에는 검프 내부 위치가 지정됩니다. 명령은 이를 소유자의 세계 좌표로 변환하지 않습니다.
- 물체의 현재 좌표를 읽어옵니다. 확인 대기 단계는 이 명령에 의해 경로 계산으로 변환되지 않습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. GetZ

로드된 개체 또는 현재 문자의 Z 필드를 읽습니다.

등록된 양식:
```text
UO.GetZ() -> Integer
UO.GetZ(id:String) -> Integer
UO.GetZ(id:Integer) -> Integer
UO.GetZ(ObjID:Any) -> Any
```

클라이언트에 이미 알려진 최신 데이터를 읽습니다. 업데이트 요청이 서버로 전송되지 않습니다.

테스트된 조각 C#:
```csharp
public int GetZ() => GetZ("self");
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetZ`.

#### 2. GetZ

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

알 수 없는 개체와 아직 검색되지 않은 속성은 null/빈 값을 가질 수 있습니다. Exists와 특정 동작의 조건을 확인하세요.

테스트된 조각 C#:
```csharp
public int GetZ(string id) => GetZ(GetObject(id));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetZ`.

#### 3. GetZ

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

지상에 있는 캐릭터나 물체의 경우 이는 세계 좌표입니다. 컨테이너 X/Y 내부의 항목에는 검프 내부 위치가 지정됩니다. 명령은 이를 소유자의 세계 좌표로 변환하지 않습니다.

테스트된 조각 C#:
```csharp
public int GetZ(int id) => bridge.GetZ(id);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetZ`.

#### 4. ExecuteClientApiCompatibility

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

물체의 현재 좌표를 읽어옵니다. 확인 대기 단계는 이 명령에 의해 경로 계산으로 변환되지 않습니다.

테스트된 조각 C#:
```csharp
case "getz": return new InjectionValue(bridge.GetZ(Arg(0, bridge.Self)));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 5. GetZ

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

물체의 현재 좌표를 읽어옵니다. 확인 대기 단계는 이 명령에 의해 경로 계산으로 변환되지 않습니다.

테스트된 조각 C#:
```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetZ`.

Integer — Z의 높이. 알 수 없는 객체의 경우 0가 반환됩니다. 0도 유효한 좌표입니다. 높이는 음수일 수 있습니다. 이것은 장비 레이어나 정적 인덱스가 아닙니다.


## 예제

### 좌표를 읽어보세요

```vb
# 좌표를 읽어보세요
#
# 로드된 개체 또는 현재 문자의 Z 필드를 읽습니다.
#
# Integer — Z의 높이. 알 수 없는 객체의 경우 0가 반환됩니다. 제로도 허용됩니다
# 좌표. 높이는 음수일 수 있습니다. 이것은 장비 레이어나 정적 인덱스가 아닙니다.

SUB Main()
    # 인수가 없는 형식은 현재 문자인 self를 선택합니다.
    # position에는 serial가 아닌 Z의 높이가 포함됩니다.

    VAR position = UO.GetZ()
    UO.Print('Z: ' + STR(position))
END SUB
```

**매개변수 및 실행 설명:**

- 인수가 없는 형식은 현재 문자인 self를 선택합니다.
- position에는 serial가 아닌 Z의 높이가 포함됩니다.

### 선택한 캐릭터와 비교

```vb
# 선택한 캐릭터와 비교
#
# 로드된 개체 또는 현재 문자의 Z 필드를 읽습니다.
#
# Integer — Z의 높이. 알 수 없는 객체의 경우 0가 반환됩니다. 제로도 허용됩니다
# 좌표. 높이는 음수일 수 있습니다. 이것은 장비 레이어나 정적 인덱스가 아닙니다.

SUB Main()
    # lasttarget는 로드된 캐릭터나 지상에 있는 아이템을 가리켜야 합니다.
    # delta - 한 축을 따른 차이. 경로의 길이가 아닙니다. 그 가치는
    # 부정적인.

    VAR other = UO.GetSerial('lasttarget')
    IF UO.Exists(other) THEN
        VAR delta = UO.GetZ(other) - UO.GetZ()
        UO.Print('Difference: ' + STR(delta))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- lasttarget는 로드된 캐릭터나 지상에 있는 아이템을 가리켜야 합니다.
- delta - 한 축을 따른 차이. 경로의 길이가 아닙니다. 값은 음수일 수 있습니다.

### 요점을 기억하고 나중에 비교해 보세요

```vb
# 요점을 기억하고 나중에 비교해 보세요
#
# 로드된 개체 또는 현재 문자의 Z 필드를 읽습니다.
#
# Integer — Z의 높이. 알 수 없는 객체의 경우 0가 반환됩니다. 제로도 허용됩니다
# 좌표. 높이는 음수일 수 있습니다. 이것은 장비 레이어나 정적 인덱스가 아닙니다.

SUB Main()
    # id="self"는 문자 선택의 명시적 형식입니다. WAIT=500 밀리초.
    # 비교에는 Z 축의 변경 사항만 표시됩니다. 다른 축을 변경하거나 여기에서 회전하는 것은 불가능합니다.
    # 고려됩니다.

    VAR before = UO.GetZ('self')
    WAIT(500)
    VAR after = UO.GetZ('self')
    IF before <> after THEN
        UO.Print('Coordinate changed')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- id="self"는 문자 선택의 명시적 형식입니다. WAIT=500 밀리초.
- 비교에는 Z 축의 변경 사항만 표시됩니다. 여기서는 다른 축을 변경하거나 회전하는 것을 고려하지 않습니다.

---

[ru](API-UO-GetZ) · [en](API-UO-GetZ-en) · [uk](API-UO-GetZ-uk) · [de](API-UO-GetZ-de) · [fr](API-UO-GetZ-fr) · [it](API-UO-GetZ-it) · [es](API-UO-GetZ-es) · [zh-tw](API-UO-GetZ-zh-tw) · [ja](API-UO-GetZ-ja) · [ko](API-UO-GetZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
