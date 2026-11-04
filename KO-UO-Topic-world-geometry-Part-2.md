[Українська](UO-Topic-world-geometry-Part-2) · [Русский](RU-UO-Topic-world-geometry-Part-2) · [English](EN-UO-Topic-world-geometry-Part-2) · [Deutsch](DE-UO-Topic-world-geometry-Part-2) · [Français](FR-UO-Topic-world-geometry-Part-2) · [Italiano](IT-UO-Topic-world-geometry-Part-2) · [Español](ES-UO-Topic-world-geometry-Part-2) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2) · [日本語](JA-UO-Topic-world-geometry-Part-2) · [한국어](KO-UO-Topic-world-geometry-Part-2)

# 세계와 기하학 — 2

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## 참조 구성

[1](KO-UO-Topic-world-geometry) · [2](KO-UO-Topic-world-geometry-Part-2)

## 전체 명령 참조

---

<a name="uo-getz"></a>
## UO.GetZ

[Українська](UO-Topic-world-geometry-Part-2#uogetz) · [Русский](RU-UO-Topic-world-geometry-Part-2#uogetz) · [English](EN-UO-Topic-world-geometry-Part-2#uogetz) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uogetz) · [Français](FR-UO-Topic-world-geometry-Part-2#uogetz) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uogetz) · [Español](ES-UO-Topic-world-geometry-Part-2#uogetz) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uogetz) · [日本語](JA-UO-Topic-world-geometry-Part-2#uogetz) · [한국어](KO-UO-Topic-world-geometry-Part-2#uogetz)

<a name="uo-getz-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetZ();
int UO.GetZ(object? id);
```

로드된 개체 또는 현재 문자의 Z 필드를 읽습니다.

<a name="uo-getz-매개변수"></a>
### 매개변수

- `id`는 graphic/type가 아니라 객체의 Serial/ID입니다. 숫자, 16진수 문자열, 표준 이름 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse 또는 이름 AddObject. 별칭을 설정해야 합니다. 존재 여부는 Exists로 확인합니다. 인수가 없는 등록 양식은 self을 사용합니다.

<a name="uo-getz-반환값"></a>
### 반환값

int — Z의 높이. 알 수 없는 객체의 경우 0가 반환됩니다. 0도 유효한 좌표입니다. 높이는 음수일 수 있습니다. 이것은 장비 레이어나 정적 인덱스가 아닙니다.

<a name="uo-getz-동작"></a>
### 동작

- 클라이언트에 이미 알려진 최신 데이터를 읽습니다. 업데이트 요청이 서버로 전송되지 않습니다.
- 알 수 없는 개체와 아직 검색되지 않은 속성은 null/빈 값을 가질 수 있습니다. Exists와 특정 동작의 조건을 확인하세요.
- 지상에 있는 캐릭터나 물체의 경우 이는 세계 좌표입니다. 컨테이너 내부의 항목은 검프 내부의 X/Y 위치를 가집니다. 명령은 이를 소유자의 세계 좌표로 변환하지 않습니다.
- 물체의 현재 좌표를 읽어옵니다. 보류 중인 단계는 이 명령에 의해 경로 계산으로 변환되지 않습니다.

<a name="uo-getz-예시-csx"></a>
### 예시 .csx

```csharp
int z = UO.GetZ();
UO.Print($"Z = {z}");
```

<a name="uo-getz-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getz-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetZ();
UO.Print("GetZ: " + Convert.ToString(result));
```

<a name="uo-getz-1-좌표-읽기---직접-스크립트"></a>
#### 1. 좌표 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없는 형식은 현재 문자인 self를 선택합니다.
- 위치에는 serial이 아닌 Z 높이가 포함되어 있습니다.

```csharp
var position = UO.GetZ();
UO.Print("Z: " + Convert.ToString(position));
```

<a name="uo-getz-2-선택한-캐릭터와-비교---스크립트-기능"></a>
#### 2. 선택한 캐릭터와 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- lasttarget는 지면에 로드된 캐릭터나 아이템을 나타내야 합니다.
- 델타 - 한 축을 따른 차이입니다. 경로의 길이가 아닙니다. 값은 음수일 수 있습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var other = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(other)))
    {
        var delta = UO.GetZ(other) - UO.GetZ();
        UO.Print("Difference: " + Convert.ToString(delta));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getz-3-포인트를-기억하고-나중에-비교하세요---스크립트-클래스"></a>
#### 3. 포인트를 기억하고 나중에 비교하세요 - 스크립트 클래스

**매개변수와 실행 흐름:**

- id="self"는 문자 선택의 명시적인 형식입니다. UO.Wait=500 밀리초.
- 비교에는 Z축의 변화만 표시됩니다. 여기서는 다른 축을 변경하거나 회전하는 것을 고려하지 않습니다.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.GetZ("self");
        await Delay(500);
        var after = UO.GetZ("self");
        if (Truth(before != after))
        {
            UO.Print("Coordinate changed");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getz-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getz-uogetz--uogetz"></a>
#### `UO.GetZ()` — `UO.GetZ()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](KO-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuogetz).
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](KO-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuogetz): `GetZ("self")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetZ() => GetZ("self");
```

<a name="uo-getz-uogetzid--uogetzany"></a>
#### `UO.GetZ(id)` — `UO.GetZ(Any)`

**매개변수:** `id` (Any/Integer/String)

**결과:** `int` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](KO-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetz): `bridge.GetZ(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getz": return new InjectionValue(bridge.GetZ(Arg(0, bridge.Self)));
```

<a name="uo-getz-uogetzid--uogetzinteger"></a>
#### `UO.GetZ(id)` — `UO.GetZ(Integer)`

**매개변수:** `id` (Any/Integer/String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](KO-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuogetz-1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](KO-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetz): `bridge.GetZ(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetZ(int id) => bridge.GetZ(id);
```

<a name="uo-getz-uogetzid--uogetzstring"></a>
#### `UO.GetZ(id)` — `UO.GetZ(String)`

**매개변수:** `id` (Any/Integer/String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](KO-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuogetz).
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](KO-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuogetz-1): `GetZ(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuogetobject): `GetObject(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetZ(string id) => GetZ(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-isminetile"></a>
## UO.IsMineTile

[Українська](UO-Topic-world-geometry-Part-2#uoisminetile) · [Русский](RU-UO-Topic-world-geometry-Part-2#uoisminetile) · [English](EN-UO-Topic-world-geometry-Part-2#uoisminetile) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uoisminetile) · [Français](FR-UO-Topic-world-geometry-Part-2#uoisminetile) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uoisminetile) · [Español](ES-UO-Topic-world-geometry-Part-2#uoisminetile) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uoisminetile) · [日本語](JA-UO-Topic-world-geometry-Part-2#uoisminetile) · [한국어](KO-UO-Topic-world-geometry-Part-2#uoisminetile)

<a name="uo-isminetile-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.IsMineTile(object? x, object? y);
```

로컬 지도 데이터와 비교하여 셀의 특성을 확인합니다.

<a name="uo-isminetile-매개변수"></a>
### 매개변수

- `x` — 현재 카드의 int X 셀; 화면 픽셀이 아닌 세계 좌표.
- `y` — 현재 카드의 int Y 셀; 화면 픽셀이 아닌 세계 좌표.

<a name="uo-isminetile-반환값"></a>
### 반환값

숫자 플래그 int: 1 — 조건과 일치하는 개체가 발견되었습니다. 0 - 그러한 물체가 없거나 셀/카드에 접근할 수 없습니다.

<a name="uo-isminetile-동작"></a>
### 동작

- AnyTileAt는 로드된 셀의 TNext 체인을 우회합니다. 조건 IsMineTile: StaticFilters.IsRock 또는 동굴, 산 또는 바위가 포함된 이름의 정적/다중, 대소문자를 구분하지 않습니다.
- 검사에서는 로컬 타일 데이터/필터를 설명합니다. 채굴된 자원의 가용성, 국가 간 능력, 채굴 범위 또는 서버 권한을 약속하지 않습니다.

<a name="uo-isminetile-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-isminetile-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.IsMineTile(UO.GetX(), UO.GetY());
UO.Print("IsMineTile: " + Convert.ToString(result));
```

<a name="uo-isminetile-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 로컬 지도 데이터와 비교하여 셀의 특성을 확인합니다.

```csharp
UO.Print(UO.IsMineTile(UO.GetX(), UO.GetY()));
```

<a name="uo-isminetile-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- AnyTileAt는 로드된 셀의 TNext 체인을 우회합니다. 조건 IsMineTile: StaticFilters.IsRock 또는 동굴, 산 또는 바위가 포함된 이름의 정적/다중, 대소문자를 구분하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsMineTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isminetile-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 검사에서는 로컬 타일 데이터/필터를 설명합니다. 채굴된 자원의 가용성, 국가 간 능력, 채굴 범위 또는 서버 권한을 약속하지 않습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var before = UO.IsMineTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsMineTile(x, y));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-isminetile-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-isminetile-uoisminetilex-y--uoisminetileanyany"></a>
#### `UO.IsMineTile(x, y)` — `UO.IsMineTile(Any,Any)`

**매개변수:** `x` (Any), `y` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.IsMineTile`](KO-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoisminetile).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMineTile`](KO-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeisminetile): `bridge.IsMineTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(x)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int IsMineTile(InjectionValue x, InjectionValue y) => bridge.IsMineTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-istreetile"></a>
## UO.IsTreeTile

[Українська](UO-Topic-world-geometry-Part-2#uoistreetile) · [Русский](RU-UO-Topic-world-geometry-Part-2#uoistreetile) · [English](EN-UO-Topic-world-geometry-Part-2#uoistreetile) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uoistreetile) · [Français](FR-UO-Topic-world-geometry-Part-2#uoistreetile) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uoistreetile) · [Español](ES-UO-Topic-world-geometry-Part-2#uoistreetile) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uoistreetile) · [日本語](JA-UO-Topic-world-geometry-Part-2#uoistreetile) · [한국어](KO-UO-Topic-world-geometry-Part-2#uoistreetile)

<a name="uo-istreetile-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.IsTreeTile(object? x, object? y);
```

로컬 지도 데이터와 비교하여 셀의 특성을 확인합니다.

<a name="uo-istreetile-매개변수"></a>
### 매개변수

- `x` — 현재 카드의 int X 셀; 화면 픽셀이 아닌 세계 좌표.
- `y` — 현재 카드의 int Y 셀; 화면 픽셀이 아닌 세계 좌표.

<a name="uo-istreetile-반환값"></a>
### 반환값

숫자 플래그 int: 1 — 조건과 일치하는 개체가 발견되었습니다. 0 - 그러한 물체가 없거나 셀/카드에 접근할 수 없습니다.

<a name="uo-istreetile-동작"></a>
### 동작

- AnyTileAt는 로드된 셀의 TNext 체인을 우회합니다. 조건 IsTreeTile: StaticFilters.IsTree에 의해 인식되는 정적/다중.
- 검사에서는 로컬 타일 데이터/필터를 설명합니다. 채굴된 자원의 가용성, 국가 간 능력, 채굴 범위 또는 서버 권한을 약속하지 않습니다.

<a name="uo-istreetile-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-istreetile-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.IsTreeTile(UO.GetX(), UO.GetY());
UO.Print("IsTreeTile: " + Convert.ToString(result));
```

<a name="uo-istreetile-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 로컬 지도 데이터와 비교하여 셀의 특성을 확인합니다.

```csharp
UO.Print(UO.IsTreeTile(UO.GetX(), UO.GetY()));
```

<a name="uo-istreetile-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- AnyTileAt는 로드된 셀의 TNext 체인을 우회합니다. 조건 IsTreeTile: StaticFilters.IsTree에 의해 인식되는 정적/다중.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsTreeTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-istreetile-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 검사에서는 로컬 타일 데이터/필터를 설명합니다. 채굴된 자원의 가용성, 국가 간 능력, 채굴 범위 또는 서버 권한을 약속하지 않습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var before = UO.IsTreeTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsTreeTile(x, y));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-istreetile-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-istreetile-uoistreetilex-y--uoistreetileanyany"></a>
#### `UO.IsTreeTile(x, y)` — `UO.IsTreeTile(Any,Any)`

**매개변수:** `x` (Any), `y` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.IsTreeTile`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoistreetile).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTreeTile`](KO-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgeistreetile): `bridge.IsTreeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(x)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int IsTreeTile(InjectionValue x, InjectionValue y) => bridge.IsTreeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-iswatertile"></a>
## UO.IsWaterTile

[Українська](UO-Topic-world-geometry-Part-2#uoiswatertile) · [Русский](RU-UO-Topic-world-geometry-Part-2#uoiswatertile) · [English](EN-UO-Topic-world-geometry-Part-2#uoiswatertile) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uoiswatertile) · [Français](FR-UO-Topic-world-geometry-Part-2#uoiswatertile) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uoiswatertile) · [Español](ES-UO-Topic-world-geometry-Part-2#uoiswatertile) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uoiswatertile) · [日本語](JA-UO-Topic-world-geometry-Part-2#uoiswatertile) · [한국어](KO-UO-Topic-world-geometry-Part-2#uoiswatertile)

<a name="uo-iswatertile-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.IsWaterTile(object? x, object? y);
```

로컬 지도 데이터와 비교하여 셀의 특성을 확인합니다.

<a name="uo-iswatertile-매개변수"></a>
### 매개변수

- `x` — 현재 카드의 int X 셀; 화면 픽셀이 아닌 세계 좌표.
- `y` — 현재 카드의 int Y 셀; 화면 픽셀이 아닌 세계 좌표.

<a name="uo-iswatertile-반환값"></a>
### 반환값

숫자 플래그 int: 1 — 조건과 일치하는 개체가 발견되었습니다. 0 - 그러한 물체가 없거나 셀/카드에 접근할 수 없습니다.

<a name="uo-iswatertile-동작"></a>
### 동작

- AnyTileAt는 로드된 셀의 TNext 체인을 우회합니다. 조건 IsWaterTile: TileData.IsWet 또는 유효한 정적 graphic 및 플래그 IsWet가 있는 물체에 착륙합니다.
- 검사에서는 로컬 타일 데이터/필터를 설명합니다. 채굴된 자원의 가용성, 국가 간 능력, 채굴 범위 또는 서버 권한을 약속하지 않습니다.

<a name="uo-iswatertile-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-iswatertile-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.IsWaterTile(UO.GetX(), UO.GetY());
UO.Print("IsWaterTile: " + Convert.ToString(result));
```

<a name="uo-iswatertile-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 로컬 지도 데이터와 비교하여 셀의 특성을 확인합니다.

```csharp
UO.Print(UO.IsWaterTile(UO.GetX(), UO.GetY()));
```

<a name="uo-iswatertile-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- AnyTileAt는 로드된 셀의 TNext 체인을 우회합니다. 조건 IsWaterTile: TileData.IsWet 또는 유효한 정적 graphic 및 플래그 IsWet가 있는 물체에 착륙합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsWaterTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-iswatertile-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 검사에서는 로컬 타일 데이터/필터를 설명합니다. 채굴된 자원의 가용성, 국가 간 능력, 채굴 범위 또는 서버 권한을 약속하지 않습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var before = UO.IsWaterTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsWaterTile(x, y));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-iswatertile-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-iswatertile-uoiswatertilex-y--uoiswatertileanyany"></a>
#### `UO.IsWaterTile(x, y)` — `UO.IsWaterTile(Any,Any)`

**매개변수:** `x` (Any), `y` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.IsWaterTile`](KO-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoiswatertile).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsWaterTile`](KO-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeiswatertile): `bridge.IsWaterTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(x)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int IsWaterTile(InjectionValue x, InjectionValue y) => bridge.IsWaterTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-isworldcellpassable"></a>
## UO.IsWorldCellPassable

[Українська](UO-Topic-world-geometry-Part-2#uoisworldcellpassable) · [Русский](RU-UO-Topic-world-geometry-Part-2#uoisworldcellpassable) · [English](EN-UO-Topic-world-geometry-Part-2#uoisworldcellpassable) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uoisworldcellpassable) · [Français](FR-UO-Topic-world-geometry-Part-2#uoisworldcellpassable) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uoisworldcellpassable) · [Español](ES-UO-Topic-world-geometry-Part-2#uoisworldcellpassable) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uoisworldcellpassable) · [日本語](JA-UO-Topic-world-geometry-Part-2#uoisworldcellpassable) · [한국어](KO-UO-Topic-world-geometry-Part-2#uoisworldcellpassable)

<a name="uo-isworldcellpassable-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.IsWorldCellPassable(object? currX, object? currY, object? currZ, object? destX, object? destY, object? destZ, object? worldNum);
```

인접한 월드 셀로의 전환 하나를 확인하고 높이와 함께 통과 가능한 플래그를 반환합니다.

<a name="uo-isworldcellpassable-매개변수"></a>
### 매개변수

- `currX` — 소스 셀의 필수 세계 X 좌표입니다. 로드된 지도 내의 정수 0..65535; 이것은 검프 좌표가 아닙니다.
- `currY` — 소스 셀의 필수 세계 Y 좌표입니다. 로드된 지도 내의 정수 0..65535; 이것은 검프 좌표가 아닙니다.
- `currZ` — 필수 초기 높이 −128..127. 이것은 층수가 아닌 세계의 높이입니다. 잘못된 높이는 거부되고 잘리지 않습니다.
- `destX` — 대상 셀의 필수 세계 X 좌표입니다. 로드된 지도 내의 정수 0..65535; 이것은 검프 좌표가 아닙니다.
- `destY` — 대상 셀의 필수 세계 Y 좌표입니다. 로드된 지도 내의 정수 0..65535; 이것은 검프 좌표가 아닙니다.
- `destZ` - 필수 입력 예비 Z, 일반적으로 CurrZ. 이는 var가 아닙니다. 변수가 변경되지 않고 필요한 층을 설정하지 않습니다. 결과[1]에서 계산된 높이를 읽어옵니다. 이 다리는 항상 높이를 반환합니다. Pascal 형식과의 호환성을 위해서는 인수가 필요합니다.
- `worldNum` — 필수 카드 번호: UO.WorldNum(). 알려진 치수가 있는 현재 지도만 확인됩니다. 다른 지도는 로드되지 않습니다.

<a name="uo-isworldcellpassable-반환값"></a>
### 반환값

2개의 배열 int: [0] - 통과 가능성, 1(조건 충족), 0(조건 충족 안 됨); [1] - Z을 계산했습니다. 첫 번째 요소만 논리적입니다. 배열 자체는 true와 비교할 수 없습니다. 높이 0/음수는 허용됩니다. [0]=0의 경우 높이는 도달 가능성을 증명하지 않습니다. 인수를 거부하면 [0, CurrZ]가 반환됩니다.

<a name="uo-isworldcellpassable-동작"></a>
### 동작

- 움직임, 문 열림, 십자선 또는 네트워크 패킷이 없습니다. 기존 로컬 지오메트리를 읽습니다. 서버는 나중에 단계를 거부할 수 있습니다. 두 요청이 서로 다른 상태를 볼 수 있습니다.
- 인접한 셀이 허용됩니다(X/Y 차이는 1 이하). 더 먼 대상, 지도 너머, 캐릭터/카드 부재 및 IsDestroyed 계산 전 거부를 제공합니다. 전체 경로를 확인하려면 GetPathArray 또는 NewMoveXY를 사용하세요.
- 동일 유효 X/Y는 충돌 검사 없이 [1, CurrZ]를 제공합니다. 단계가 필요하지 않습니다. 이것은 새장에서 탈출하는 능력을 테스트하는 것이 아닙니다. 캐릭터의 상태와 현재 패스파인더 규칙은 인접한 단계에 영향을 미칩니다. 로드된 형상이 없으면 거부될 수 있습니다.

<a name="uo-isworldcellpassable-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-isworldcellpassable-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.IsWorldCellPassable(UO.GetX(), UO.GetY(), UO.GetZ(), UO.GetX() + 1, UO.GetY(), UO.GetZ(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-isworldcellpassable-1-동쪽-셀-확인---직접-스크립트"></a>
#### 1. 동쪽 셀 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- x/y/z는 시작 위치, x+1/y는 인접 셀, 여섯 번째 매개변수 z는 예비 Z, 마지막 매개변수는 현재 카드입니다. 결과[1]를 사용하기 전에 결과[0]를 확인합니다.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var result = UO.IsWorldCellPassable(x,y,z,x+1,y,z,UO.WorldNum());
if (Truth(Truth(result[0]) == true))
{
    UO.Print("Passable, Z=" + Convert.ToString(result[1]));
}
else
{
    UO.Print("Blocked");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isworldcellpassable-2-입력-인수를-변경하지-않고-z-읽기---스크립트-기능"></a>
#### 2. 입력 인수를 변경하지 않고 Z 읽기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 호출 후에도 proposedZ는 0로 유지됩니다. targetZ은 인수가 아닌 결과[1]에서 가져옵니다. 실패 시 예제에서는 높이에 대해 추론하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    var proposedZ = 0;
    var result = UO.IsWorldCellPassable(x, y, z, x, y + 1, proposedZ, UO.WorldNum());
    if (Truth(result[0] == 1))
    {
        var targetZ = result[1];
        UO.Print("Input=" + Convert.ToString(proposedZ) + "; result=" + Convert.ToString(targetZ));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isworldcellpassable-3-전체-기능-iscellopen---스크립트-클래스"></a>
#### 3. 전체 기능 IsCellOpen - 스크립트 클래스

**매개변수와 실행 흐름:**

- Main 아래의 전체 도우미는 소스 X/Y/Z, 대상 X/Y 및 맵을 허용합니다. 필요한 여섯 번째 인수를 추가하고 배열이 아닌 int 1/0만 반환합니다. 따라서 IsCellOpen의 결과는 true와 비교할 수 있습니다. 코드는 문자를 이동하지 않습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var openCell = IsCellOpen(x, y, UO.GetZ(), x + 1, y + 1, UO.WorldNum());
        if (Truth(Truth(openCell) == true))
        {
            UO.Print("Diagonal cell is locally passable");
        }

        return null;
    }

    dynamic IsCellOpen(dynamic x, dynamic y, dynamic z, dynamic toX, dynamic toY, dynamic map)
    {
        var cellResult = UO.IsWorldCellPassable(x, y, z, toX, toY, z, map);
        if (Truth(ArrayLength(cellResult) != 2))
        {
            return 0;
        }

        return cellResult[0];
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-isworldcellpassable-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-isworldcellpassable-uoisworldcellpassablecurrx-curry-currz-destx-desty-destz-worldnum--uoisworldcellpassableanyanyanyanyanyanyany"></a>
#### `UO.IsWorldCellPassable(currX, currY, currZ, destX, destY, destZ, worldNum)` — `UO.IsWorldCellPassable(Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `currX` (Any), `currY` (Any), `currZ` (Any), `destX` (Any), `destY` (Any), `destZ` (Any), `worldNum` (Any)

**결과:** `dynamic` / `Array`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-21).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(5)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckWorldStep`](KO-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgecheckworldstep): `bridge.CheckWorldStep(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(6))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "isworldcellpassable":

                {

                    int destinationZFallback = Arg(5);

                    int[] step = bridge.CheckWorldStep(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(6));

                    int passable = step.Length > 0 ? step[0] : 0;

                    int destinationZ = step.Length > 1 ? step[1] : destinationZFallback;

                    return new InjectionValue(new[] { new InjectionValue(passable), new InjectionValue(destinationZ) });

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-losoptions"></a>
## UO.LOSOptions

[Українська](UO-Topic-world-geometry-Part-2#uolosoptions) · [Русский](RU-UO-Topic-world-geometry-Part-2#uolosoptions) · [English](EN-UO-Topic-world-geometry-Part-2#uolosoptions) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uolosoptions) · [Français](FR-UO-Topic-world-geometry-Part-2#uolosoptions) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uolosoptions) · [Español](ES-UO-Topic-world-geometry-Part-2#uolosoptions) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uolosoptions) · [日本語](JA-UO-Topic-world-geometry-Part-2#uolosoptions) · [한국어](KO-UO-Topic-world-geometry-Part-2#uolosoptions)

<a name="uo-losoptions-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.LOSOptions();
dynamic UO.LOSOptions(object? value);
```

로컬 매개변수 마스크 LOS 런타임을 읽거나 저장합니다.

<a name="uo-losoptions-매개변수"></a>
### 매개변수

- `value` - 선택사항 int; 인수 없음 읽기 전용. 이 스레드에서는 범위와 개별 비트가 확인되지 않습니다. 보조 byte(값 & 0xFF)은 알고리즘 1..4을 선택합니다. CheckLosCell의 부 byte의 다른 값은 3 알고리즘을 사용합니다. 알고리즘 1/2는 벽 및 통행 불가능을 차단하고, 3는 NoShoot를 추가로 차단하고, 4는 0x200로만 NoShoot를 활성화하고 0x400로만 창 장애물을 허용합니다. 비트 0x100는 선택한 알고리즘에 대해 각 대각선 빔 단계의 양쪽 측면 셀을 추가로 확인합니다. value=0는 추가 CheckLosCell/대각선 검사를 비활성화하지만 BadLocations 및 CheckWorldStep는 그대로 유지됩니다. 예를 들어 4+0x100+0x200+0x400는 세 개의 플래그로 사용자 정의를 선택합니다. setter는 정규화된 알고리즘이 아닌 원본 int을 유지합니다.

<a name="uo-losoptions-반환값"></a>
### 반환값

int - 상태.LosOptions 녹화 가능 후. 이는 bool가 아닌 매개변수 코드/마스크이며 가시성 검사 결과도 아닙니다.

<a name="uo-losoptions-동작"></a>
### 동작

- ExecuteClientApiCompatibility는 상태를 할당합니다. LosOptions 인수가 주어지면 동일한 필드를 반환합니다. 호출은 CheckLOS를 실행하지 않으며 벽을 확인하지 않습니다.
- 설정은 런타임에 속합니다. 서버 가시성을 보장하지 않으며 장애물을 통과하는 방법도 아닙니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.
- 사소한 byte(값 & 0xFF)은 알고리즘 1..4을 선택합니다. CheckLosCell의 부 byte의 다른 값은 3 알고리즘을 사용합니다. 알고리즘 1/2는 벽 및 통행 불가능을 차단하고, 3는 추가로 NoShoot, 4는 0x200에서만 NoShoot를 활성화하고 0x400에서만 창 장애물을 허용합니다. 비트 0x100는 선택한 알고리즘에 대해 각 대각선 빔 단계의 양쪽 측면 셀을 추가로 확인합니다. value=0는 추가 CheckLosCell/대각선 검사를 비활성화하지만 BadLocations 및 CheckWorldStep는 그대로 유지됩니다. 예를 들어 4+0x100+0x200+0x400는 세 개의 플래그로 사용자 정의를 선택합니다. setter는 정규화된 알고리즘이 아닌 원본 int을 유지합니다.
- 0이 아닌 길이의 빔은 현재 로드된 _world.Map/World.Map만 읽습니다. CheckWorldStep를 통해 WorldNum == _world.MapIndex 및 라이브 Player.Pathfinder가 필요합니다. 다른 패싯은 로드되거나 요청되지 않습니다. 지도/캐릭터/패스파인더가 없거나 해당 단계를 사용할 수 없습니다. - 0. 동일한 X/Y를 제외하면 전체 세포 주기를 건너뜁니다. 0..65535의 X/Y, 0..255의 WorldNum 및 abs(Zfrom-Zto)<=20는 로드된 카드가 없거나 다른 카드 번호를 사용해도 1를 반환합니다. 이는 기하학이나 도달 가능성에 대한 증거가 아닙니다. 결과는 LOS 서버 솔루션이 아닌 로컬입니다.
- CheckLosCell는 한 셀의 로드된 Land/Static/Multi/Item을 우회합니다. ABS(rayZ-land.Z)<=20에 있는 통과할 수 없는 토지 블록. 정적/다중/항목 플래그는 범위 타일에서만 유효합니다.Z-2 .. 타일.Z+max(1,Height)+2; 허용되는 사용자 정의 창은 Wall/Impassable/NoShoot가 선택될 때까지 건너뜁니다. 빔 X/Y는 Bresenham을 사용하며 최대 4096 단계입니다. Z는 표면 CheckWorldStep에서 가져오며 Zto에 보간되지 않고 최종 높이 공차는 20입니다.

<a name="uo-losoptions-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-losoptions-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.LOSOptions();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-losoptions-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 로컬 매개변수 마스크 LOS 런타임을 읽거나 저장합니다.

```csharp
UO.Print(UO.LOSOptions());
```

<a name="uo-losoptions-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteClientApiCompatibility는 상태를 할당합니다. LosOptions 인수가 주어지면 동일한 필드를 반환합니다. 호출은 CheckLOS를 실행하지 않으며 벽을 확인하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var before = UO.LOSOptions();
    UO.Print(UO.LOSOptions(0));
    UO.LOSOptions(before);
    return null;
}
```

<a name="uo-losoptions-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 설정은 런타임에 속합니다. 서버 가시성을 보장하지 않으며 장애물을 통과하는 방법도 아닙니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var original = UO.LOSOptions();
        UO.LOSOptions(original);
        UO.Print(Convert.ToString(UO.LOSOptions() == original));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-losoptions-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-losoptions-uolosoptions--uolosoptions"></a>
#### `UO.LOSOptions()` — `UO.LOSOptions()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-20).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "losoptions": if (arguments.Length > 0) state.LosOptions = Arg(0); return new InjectionValue(state.LosOptions);
```

<a name="uo-losoptions-uolosoptionsvalue--uolosoptionsany"></a>
#### `UO.LOSOptions(value)` — `UO.LOSOptions(Any)`

**매개변수:** `value` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-20).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "losoptions": if (arguments.Length > 0) state.LosOptions = Arg(0); return new InjectionValue(state.LosOptions);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-privategettile"></a>
## UO.PrivateGetTile

[Українська](UO-Topic-world-geometry-Part-2#uoprivategettile) · [Русский](RU-UO-Topic-world-geometry-Part-2#uoprivategettile) · [English](EN-UO-Topic-world-geometry-Part-2#uoprivategettile) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uoprivategettile) · [Français](FR-UO-Topic-world-geometry-Part-2#uoprivategettile) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uoprivategettile) · [Español](ES-UO-Topic-world-geometry-Part-2#uoprivategettile) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uoprivategettile) · [日本語](JA-UO-Topic-world-geometry-Part-2#uoprivategettile) · [한국어](KO-UO-Topic-world-geometry-Part-2#uoprivategettile)

<a name="uo-privategettile-c-시그니처"></a>
### C# 시그니처

```csharp
string UO.PrivateGetTile(object? x, object? y, object? unknown, object? minTile, object? maxTile);
```

로컬 셀에서 주어진 범위의 첫 번째 graphic를 검색합니다.

<a name="uo-privategettile-매개변수"></a>
### 매개변수

- `x` — int 현재 지도의 세계 좌표입니다.
- `y` — int 현재 지도의 세계 좌표입니다.
- `unknown` — 레거시 매개변수 int는 구문에 보존되지만 브리지에서는 이를 사용하지 않습니다.
- `minTile` - int 포함 경계 graphic. 순서는 자동으로 변경되지 않습니다. minTile>maxTile가 일치하지 않습니다.
- `maxTile` - int 포함 경계 graphic. 순서는 자동으로 변경되지 않습니다. minTile>maxTile가 일치하지 않습니다.

<a name="uo-privategettile-반환값"></a>
### 반환값

string 첫 번째 일치 graphic의 "0xXXXX"; "0x0000" - 일치 항목이 없거나 지도가 로드되지 않았습니다. 실제 graphic=0에도 이 표현이 있습니다.

<a name="uo-privategettile-동작"></a>
### 동작

- PrivateGetTile는 맵 순서에 따라 모든 셀 객체의 TNext 체인을 순회하고 graphic>=minTile && graphic<=maxTile를 비교합니다. 정적만 필터링하지 않고 hue/높이를 고려하지 않습니다.
- 패스파인더/서버 요청이 없습니다. 정확한 구조화된 기하학을 위해서는 GetWorldCell/ReadStaticsXY를 사용하세요. 누락된 카드의 가드는 이전의 일치하지 않는 파수꾼을 반환합니다.

<a name="uo-privategettile-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-privategettile-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535);
UO.Print("PrivateGetTile: " + Convert.ToString(result));
```

<a name="uo-privategettile-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 로컬 셀에서 주어진 범위의 첫 번째 graphic를 검색합니다.

```csharp
UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535));
```

<a name="uo-privategettile-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- PrivateGetTile는 맵 순서에 따라 모든 셀 객체의 TNext 체인을 순회하고 graphic>=minTile && graphic<=maxTile를 비교합니다. 정적만 필터링하지 않고 hue/높이를 고려하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0x0E21, 0x0E21));
    return null;
}
```

<a name="uo-privategettile-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 패스파인더/서버 요청이 없습니다. 정확한 구조화된 기하학을 위해서는 GetWorldCell/ReadStaticsXY를 사용하세요. 누락된 카드의 가드는 이전의 일치하지 않는 파수꾼을 반환합니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var tile = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535);
        if (Truth(tile != "0x0000"))
        {
            UO.Print(tile);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-privategettile-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-privategettile-uoprivategettilex-y-unknown-mintile-maxtile--uoprivategettileintegerintegerintegerintegerinteger"></a>
#### `UO.PrivateGetTile(x, y, unknown, minTile, maxTile)` — `UO.PrivateGetTile(Integer,Integer,Integer,Integer,Integer)`

**매개변수:** `x` (Integer), `y` (Integer), `unknown` (Integer), `minTile` (Integer), `maxTile` (Integer)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.PrivateGetTile`](KO-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoprivategettile).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrivateGetTile`](KO-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeprivategettile): `bridge.PrivateGetTile(x, y, unknown, minTile, maxTile)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string PrivateGetTile(int x, int y, int unknown, int minTile, int maxTile)

            => bridge.PrivateGetTile(x, y, unknown, minTile, maxTile);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-readstaticsxy"></a>
## UO.ReadStaticsXY

[Українська](UO-Topic-world-geometry-Part-2#uoreadstaticsxy) · [Русский](RU-UO-Topic-world-geometry-Part-2#uoreadstaticsxy) · [English](EN-UO-Topic-world-geometry-Part-2#uoreadstaticsxy) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uoreadstaticsxy) · [Français](FR-UO-Topic-world-geometry-Part-2#uoreadstaticsxy) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uoreadstaticsxy) · [Español](ES-UO-Topic-world-geometry-Part-2#uoreadstaticsxy) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uoreadstaticsxy) · [日本語](JA-UO-Topic-world-geometry-Part-2#uoreadstaticsxy) · [한국어](KO-UO-Topic-world-geometry-Part-2#uoreadstaticsxy)

<a name="uo-readstaticsxy-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.ReadStaticsXY(object? x, object? y, object? worldNum);
```

셀에 있는 현재 카드의 플랫 정적 레코드를 읽습니다.

<a name="uo-readstaticsxy-매개변수"></a>
### 매개변수

- `x` — 셀의 int 세계 좌표입니다.
- `y` — 셀의 int 세계 좌표입니다.
- `worldNum` — int 현재 카드 번호. 다른 맵은 로드되지 않고 빈 배열을 제공합니다.

<a name="uo-readstaticsxy-반환값"></a>
### 반환값

배열 int, 삼중 [graphic, Z, hue, graphic, Z, hue, ...]. 맵/불일치 없음 WorldNum은 빈 배열입니다.

<a name="uo-readstaticsxy-동작"></a>
### 동작

- Bridge.GetStaticTiles에는 셀의 TNext 체인의 Static, Multi 및 Item이 포함됩니다. 토지는 제외됩니다. 이는 파스칼 레코드나 중첩된 세 요소 레코드의 배열이 아닙니다.
- 레코드 수 = ArrayLength(결과)/3. 다운로드한 데이터만 읽습니다. 서버에 알 수 없는 형상에 대한 요청이 없습니다.

<a name="uo-readstaticsxy-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-readstaticsxy-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-readstaticsxy-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 셀에 있는 현재 카드의 플랫 정적 레코드를 읽습니다.

```csharp
var records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(UO.GetArrayLength(records) / 3);
```

<a name="uo-readstaticsxy-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- Bridge.GetStaticTiles에는 셀의 TNext 체인의 Static, Multi 및 Item이 포함됩니다. 토지는 제외됩니다. 이는 파스칼 레코드나 중첩된 세 요소 레코드의 배열이 아닙니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum());
    if (Truth(UO.GetArrayLength(records) >= 3))
    {
        UO.Print(records[0]);
        UO.Print(records[1]);
        UO.Print(records[2]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-readstaticsxy-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 레코드 수 = ArrayLength(결과)/3. 다운로드한 데이터만 읽습니다. 서버에 알 수 없는 형상에 대한 요청이 없습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var map = UO.WorldNum();
        var records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), map);
        var i = 0;
        while (Truth(i + 2 < UO.GetArrayLength(records)))
        {
            UO.Print(Convert.ToString(records[i]) + " " + Convert.ToString(records[i + 1]) + " " + Convert.ToString(records[i + 2]));
            i = i + 3;
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-readstaticsxy-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-readstaticsxy-uoreadstaticsxyx-y-worldnum--uoreadstaticsxyanyanyany"></a>
#### `UO.ReadStaticsXY(x, y, worldNum)` — `UO.ReadStaticsXY(Any,Any,Any)`

**매개변수:** `x` (Any), `y` (Any), `worldNum` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-15).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](KO-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgegetstatictiles): `bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "readstaticsxy":

                    return new InjectionValue(bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2)).Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-removeuserstatic"></a>
## UO.RemoveUserStatic

[Українська](UO-Topic-world-geometry-Part-2#uoremoveuserstatic) · [Русский](RU-UO-Topic-world-geometry-Part-2#uoremoveuserstatic) · [English](EN-UO-Topic-world-geometry-Part-2#uoremoveuserstatic) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uoremoveuserstatic) · [Français](FR-UO-Topic-world-geometry-Part-2#uoremoveuserstatic) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uoremoveuserstatic) · [Español](ES-UO-Topic-world-geometry-Part-2#uoremoveuserstatic) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uoremoveuserstatic) · [日本語](JA-UO-Topic-world-geometry-Part-2#uoremoveuserstatic) · [한국어](KO-UO-Topic-world-geometry-Part-2#uoremoveuserstatic)

<a name="uo-removeuserstatic-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.RemoveUserStatic(object? id);
```

ID에서 사용자 정적 레코드를 삭제합니다.

<a name="uo-removeuserstatic-매개변수"></a>
### 매개변수

- `id` - int ID, AddUserStatic 반환; graphic/type가 아닙니다.

<a name="uo-removeuserstatic-반환값"></a>
### 반환값

숫자 플래그 int: 1 - 기록이 삭제되었습니다. 0 - ID가 누락되었습니다.

<a name="uo-removeuserstatic-동작"></a>
### 동작

- 첫 번째 상태.UserStatics.제거; 삭제가 성공한 경우에만 bridge.RemoveUserStatic(id)가 호출됩니다. 표준 정적 지도 파일에는 삭제가 적용되지 않습니다.
- 로컬 사용자 정의 형상이 현재 상태에서 제거됩니다. 서버 아이템 및 기타 ID 아이템은 변경되지 않습니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="uo-removeuserstatic-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-removeuserstatic-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.RemoveUserStatic(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-removeuserstatic-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- ID에서 사용자 정적 레코드를 삭제합니다.

```csharp
UO.Print(UO.RemoveUserStatic(1));
```

<a name="uo-removeuserstatic-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 첫 번째 상태.UserStatics.제거; 삭제가 성공한 경우에만 bridge.RemoveUserStatic(id)가 호출됩니다. 표준 정적 지도 파일에는 삭제가 적용되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.UserStaticExists(1)))
    {
        UO.Print(UO.RemoveUserStatic(1));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-removeuserstatic-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 로컬 사용자 정의 형상이 현재 상태에서 제거됩니다. 서버 아이템 및 기타 ID 아이템은 변경되지 않습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var records = UO.GetUserStatics();
        if (Truth(UO.GetArrayLength(records) > 0))
        {
            var id = records[0][0];
            UO.Print(UO.RemoveUserStatic(id));
            UO.Print(UO.UserStaticExists(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-removeuserstatic-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-removeuserstatic-uoremoveuserstaticid--uoremoveuserstaticany"></a>
#### `UO.RemoveUserStatic(id)` — `UO.RemoveUserStatic(Any)`

**매개변수:** `id` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-14).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RemoveUserStatic`](KO-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgeremoveuserstatic): `bridge.RemoveUserStatic(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "removeuserstatic":

                {

                    int id = Arg(0);

                    bool removed = state.UserStatics.Remove(id);

                    if (removed) bridge.RemoveUserStatic(id);

                    return new InjectionValue(removed ? 1 : 0);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-userstaticexists"></a>
## UO.UserStaticExists

[Українська](UO-Topic-world-geometry-Part-2#uouserstaticexists) · [Русский](RU-UO-Topic-world-geometry-Part-2#uouserstaticexists) · [English](EN-UO-Topic-world-geometry-Part-2#uouserstaticexists) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uouserstaticexists) · [Français](FR-UO-Topic-world-geometry-Part-2#uouserstaticexists) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uouserstaticexists) · [Español](ES-UO-Topic-world-geometry-Part-2#uouserstaticexists) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uouserstaticexists) · [日本語](JA-UO-Topic-world-geometry-Part-2#uouserstaticexists) · [한국어](KO-UO-Topic-world-geometry-Part-2#uouserstaticexists)

<a name="uo-userstaticexists-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.UserStaticExists(object? id);
```

사용자 정적 레코드에 ID가 있는지 확인합니다.

<a name="uo-userstaticexists-매개변수"></a>
### 매개변수

- `id` — int ID AddUserStatic; graphic/type도 아니고 serial도 아닙니다.

<a name="uo-userstaticexists-반환값"></a>
### 반환값

숫자 플래그 int: 1 - 키가 있는 상태입니다. UserStatics, 0 - 없음.

<a name="uo-userstaticexists-동작"></a>
### 동작

- 런타임 사전에서는 ContainsKey만 확인됩니다. 지도상의 객체 가시성, 교량 객체의 성공적인 생성 및 서버 월드는 확인되지 않습니다.
- 현재 로컬 상태를 읽습니다. 패키지, 대상 또는 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="uo-userstaticexists-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-userstaticexists-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.UserStaticExists(1);
UO.Print("UserStaticExists: " + Convert.ToString(result));
```

<a name="uo-userstaticexists-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 사용자 정적 레코드에 ID가 있는지 확인합니다.

```csharp
UO.Print(UO.UserStaticExists(1));
```

<a name="uo-userstaticexists-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 런타임 사전에서는 ContainsKey만 확인됩니다. 지도상의 객체 가시성, 교량 객체의 성공적인 생성 및 서버 월드는 확인되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.UserStaticExists(1)))
    {
        UO.Print(UO.GetUserStatic(1));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-userstaticexists-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 현재 로컬 상태를 읽습니다. 패키지, 대상 또는 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var records = UO.GetUserStatics();
        if (Truth(UO.GetArrayLength(records) > 0))
        {
            UO.Print(UO.UserStaticExists(records[0][0]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-userstaticexists-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-userstaticexists-uouserstaticexistsid--uouserstaticexistsany"></a>
#### `UO.UserStaticExists(id)` — `UO.UserStaticExists(Any)`

**매개변수:** `id` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.UserStaticExists`](KO-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuouserstaticexists).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int UserStaticExists(InjectionValue id)

            => state.UserStatics.ContainsKey(NumberConversions.ToInt(id)) ? 1 : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-worldnum"></a>
## UO.WorldNum

[Українська](UO-Topic-world-geometry-Part-2#uoworldnum) · [Русский](RU-UO-Topic-world-geometry-Part-2#uoworldnum) · [English](EN-UO-Topic-world-geometry-Part-2#uoworldnum) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uoworldnum) · [Français](FR-UO-Topic-world-geometry-Part-2#uoworldnum) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uoworldnum) · [Español](ES-UO-Topic-world-geometry-Part-2#uoworldnum) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uoworldnum) · [日本語](JA-UO-Topic-world-geometry-Part-2#uoworldnum) · [한국어](KO-UO-Topic-world-geometry-Part-2#uoworldnum)

<a name="uo-worldnum-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.WorldNum();
```

클라이언트 모델에서 현재 카드 번호를 읽습니다.

<a name="uo-worldnum-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-worldnum-반환값"></a>
### 반환값

int — 클라이언트의 현재 카드 색인, 일반적으로 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas, 4=Tokuno, 5=Ter Mur. 사용자 서버는 다른 카드 세트를 사용할 수 있습니다. 0는 오류 징후가 아닌 본격적인 지도입니다.

<a name="uo-worldnum-동작"></a>
### 동작

- 이미 수신된 로컬 데이터를 읽습니다. 요청은 공개 상태가 아니며 서버가 업데이트를 보내도록 강제하지 않습니다. 사망, 맵 전환 또는 객체 삭제 후 두 호출 사이에 값이 변경될 수 있습니다.
- C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-worldnum-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-worldnum-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.WorldNum();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-worldnum-1-캐릭터의-현재-값-표시---직접-스크립트"></a>
#### 1. 캐릭터의 현재 값 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없는 호출은 self를 참조합니다. 현재 카드 번호가 값에 저장됩니다.
- Convert.ToString는 출력할 숫자를 변환하며 결과의 의미를 변경하지 않습니다.

```csharp
var value = UO.WorldNum();
UO.Print("WorldNum: " + Convert.ToString(value));
```

<a name="uo-worldnum-2-응용-프로그램-유효성-검사에-값-사용---스크립트-기능"></a>
#### 2. 응용 프로그램 유효성 검사에 값 사용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 인수 없이 값을 한 번 읽습니다. 표시된 계산이나 조건에는 현재 카드 번호가 사용됩니다.
- 숫자 임계값은 스크립트 조건의 예이며 새로운 클라이언트 제한이 아닙니다. 필드에는 위에 설명된 서버 단위 및 제한 사항이 저장됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.WorldNum();
    var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), value);
    UO.Print("Land record length: " + Convert.ToString(ArrayLength(land)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-worldnum-3-1초만에-변화를-지켜보세요---스크립트-클래스"></a>
#### 3. 1초만에 변화를 지켜보세요 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 인수가 없는 두 호출 모두 현재 값을 읽습니다. UO.Wait(1000)는 샷 사이에 밀리초 단위로 일시 중지를 제공합니다.
- 비교되는 변경 사항은 현재 카드의 번호입니다. 예는 세상의 어떤 것도 바꾸지 않으며 끝없이 기다리지도 않습니다. 이 초 내의 이벤트가 누락될 수 있습니다.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.WorldNum();
        await Delay(1000);
        var after = UO.WorldNum();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-worldnum-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-worldnum-uoworldnum--uoworldnum"></a>
#### `UO.WorldNum()` — `UO.WorldNum()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-23).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](KO-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeworldnumber): `bridge.WorldNumber`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "worldnum": return new InjectionValue(bridge.WorldNumber);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-x"></a>
## UO.X

[Українська](UO-Topic-world-geometry-Part-2#uox) · [Русский](RU-UO-Topic-world-geometry-Part-2#uox) · [English](EN-UO-Topic-world-geometry-Part-2#uox) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uox) · [Français](FR-UO-Topic-world-geometry-Part-2#uox) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uox) · [Español](ES-UO-Topic-world-geometry-Part-2#uox) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uox) · [日本語](JA-UO-Topic-world-geometry-Part-2#uox) · [한국어](KO-UO-Topic-world-geometry-Part-2#uox)

<a name="uo-x-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.X();
```

클라이언트 모델에서 X 좌표를 읽습니다.

<a name="uo-x-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-x-반환값"></a>
### 반환값

int — 로드된 객체의 좌표 X. 캐릭터/월드 아이템의 경우 이는 월드 셀입니다. 가방에 들어 있는 품목의 경우 이는 컨테이너 내부의 좌표입니다. 알 수 없는 개체는 0을 제공하지만 X=0도 허용됩니다.

<a name="uo-x-동작"></a>
### 동작

- 이미 수신된 로컬 데이터를 읽습니다. 요청은 공개 상태가 아니며 서버가 업데이트를 보내도록 강제하지 않습니다. 사망, 맵 전환 또는 객체 삭제 후 두 호출 사이에 값이 변경될 수 있습니다.
- C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-x-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-x-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.X();
UO.Print("X: " + Convert.ToString(result));
```

<a name="uo-x-1-캐릭터의-현재-값-표시---직접-스크립트"></a>
#### 1. 캐릭터의 현재 값 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없는 호출은 self를 참조합니다. x 좌표는 value에 저장됩니다.
- Convert.ToString는 출력할 숫자를 변환하며 결과의 의미를 변경하지 않습니다.

```csharp
var value = UO.X();
UO.Print("X: " + Convert.ToString(value));
```

<a name="uo-x-2-응용-프로그램-유효성-검사에-값-사용---스크립트-기능"></a>
#### 2. 응용 프로그램 유효성 검사에 값 사용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 인수 없이 값을 한 번 읽습니다. x 좌표는 표시된 계산 또는 조건에 사용됩니다.
- 숫자 임계값은 스크립트 조건의 예이며 새로운 클라이언트 제한이 아닙니다. 필드에는 위에 설명된 서버 단위 및 제한 사항이 저장됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.X();
    UO.Print("Two tiles east would be X=" + Convert.ToString(value + 2));
    return null;
}
```

<a name="uo-x-3-1초만에-변화를-지켜보세요---스크립트-클래스"></a>
#### 3. 1초만에 변화를 지켜보세요 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 인수가 없는 두 호출 모두 현재 값을 읽습니다. UO.Wait(1000)는 샷 사이에 밀리초 단위로 일시 중지를 제공합니다.
- 변경 사항은 X 좌표와 비교됩니다. 이 예는 세상의 어떤 것도 바꾸지 않으며 무한정 기다리지 않습니다. 이 초 내의 이벤트가 누락될 수 있습니다.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.X();
        await Delay(1000);
        var after = UO.X();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-x-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-x-uox--uox"></a>
#### `UO.X()` — `UO.X()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [X]`](KO-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoregistercharactergetteraliases-x).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](KO-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgegetx): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetX(bridge.Self)
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoregistercharactergetteraliasesaddinteger).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-y"></a>
## UO.Y

[Українська](UO-Topic-world-geometry-Part-2#uoy) · [Русский](RU-UO-Topic-world-geometry-Part-2#uoy) · [English](EN-UO-Topic-world-geometry-Part-2#uoy) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uoy) · [Français](FR-UO-Topic-world-geometry-Part-2#uoy) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uoy) · [Español](ES-UO-Topic-world-geometry-Part-2#uoy) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uoy) · [日本語](JA-UO-Topic-world-geometry-Part-2#uoy) · [한국어](KO-UO-Topic-world-geometry-Part-2#uoy)

<a name="uo-y-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Y();
```

클라이언트 모델에서 Y 좌표를 읽습니다.

<a name="uo-y-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-y-반환값"></a>
### 반환값

int — 로드된 객체의 Y 좌표입니다. 캐릭터/월드 아이템의 경우 월드 셀이고, 가방에 있는 아이템의 경우 컨테이너 내부 위치입니다. 알 수 없는 개체는 0를 제공합니다.

<a name="uo-y-동작"></a>
### 동작

- 이미 수신된 로컬 데이터를 읽습니다. 요청은 공개 상태가 아니며 서버가 업데이트를 보내도록 강제하지 않습니다. 사망, 맵 전환 또는 객체 삭제 후 두 호출 사이에 값이 변경될 수 있습니다.
- C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-y-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-y-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Y();
UO.Print("Y: " + Convert.ToString(result));
```

<a name="uo-y-1-캐릭터의-현재-값-표시---직접-스크립트"></a>
#### 1. 캐릭터의 현재 값 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없는 호출은 self를 참조합니다. y 좌표는 값에 저장됩니다.
- Convert.ToString는 출력할 숫자를 변환하며 결과의 의미를 변경하지 않습니다.

```csharp
var value = UO.Y();
UO.Print("Y: " + Convert.ToString(value));
```

<a name="uo-y-2-응용-프로그램-유효성-검사에-값-사용---스크립트-기능"></a>
#### 2. 응용 프로그램 유효성 검사에 값 사용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 인수 없이 값을 한 번 읽습니다. y 좌표는 표시된 계산 또는 조건에 사용됩니다.
- 숫자 임계값은 스크립트 조건의 예이며 새로운 클라이언트 제한이 아닙니다. 필드에는 위에 설명된 서버 단위 및 제한 사항이 저장됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Y();
    UO.Print("Two tiles south would be Y=" + Convert.ToString(value + 2));
    return null;
}
```

<a name="uo-y-3-1초만에-변화를-지켜보세요---스크립트-클래스"></a>
#### 3. 1초만에 변화를 지켜보세요 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 인수가 없는 두 호출 모두 현재 값을 읽습니다. UO.Wait(1000)는 샷 사이에 밀리초 단위로 일시 중지를 제공합니다.
- 변경 사항은 Y 좌표와 비교됩니다. 이 예는 세상의 어떤 것도 바꾸지 않으며 무한정 기다리지 않습니다. 이 초 내의 이벤트가 누락될 수 있습니다.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.Y();
        await Delay(1000);
        var after = UO.Y();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-y-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-y-uoy--uoy"></a>
#### `UO.Y()` — `UO.Y()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Y]`](KO-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoregistercharactergetteraliases-y).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](KO-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgegety): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetY(bridge.Self)
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoregistercharactergetteraliasesaddinteger).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-z"></a>
## UO.Z

[Українська](UO-Topic-world-geometry-Part-2#uoz) · [Русский](RU-UO-Topic-world-geometry-Part-2#uoz) · [English](EN-UO-Topic-world-geometry-Part-2#uoz) · [Deutsch](DE-UO-Topic-world-geometry-Part-2#uoz) · [Français](FR-UO-Topic-world-geometry-Part-2#uoz) · [Italiano](IT-UO-Topic-world-geometry-Part-2#uoz) · [Español](ES-UO-Topic-world-geometry-Part-2#uoz) · [繁體中文](ZH-TW-UO-Topic-world-geometry-Part-2#uoz) · [日本語](JA-UO-Topic-world-geometry-Part-2#uoz) · [한국어](KO-UO-Topic-world-geometry-Part-2#uoz)

<a name="uo-z-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Z();
```

클라이언트 모델에서 Z 높이를 읽습니다.

<a name="uo-z-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-z-반환값"></a>
### 반환값

int는 월드 단위로 나타낸 객체의 높이이며 일반적으로 -128..127입니다. 이것은 층수나 장비의 레이어가 아닙니다. 0는 실제 높이일 수도 있고 물체가 없는 결과일 수도 있습니다.

<a name="uo-z-동작"></a>
### 동작

- 이미 수신된 로컬 데이터를 읽습니다. 요청은 공개 상태가 아니며 서버가 업데이트를 보내도록 강제하지 않습니다. 사망, 맵 전환 또는 객체 삭제 후 두 호출 사이에 값이 변경될 수 있습니다.
- C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-z-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-z-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Z();
UO.Print("Z: " + Convert.ToString(result));
```

<a name="uo-z-1-캐릭터의-현재-값-표시---직접-스크립트"></a>
#### 1. 캐릭터의 현재 값 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없는 호출은 self를 참조합니다. z 높이는 값에 저장됩니다.
- Convert.ToString는 출력할 숫자를 변환하며 결과의 의미를 변경하지 않습니다.

```csharp
var value = UO.Z();
UO.Print("Z: " + Convert.ToString(value));
```

<a name="uo-z-2-응용-프로그램-유효성-검사에-값-사용---스크립트-기능"></a>
#### 2. 응용 프로그램 유효성 검사에 값 사용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 인수 없이 값을 한 번 읽습니다. z 높이는 표시된 계산 또는 조건에 사용됩니다.
- 숫자 임계값은 스크립트 조건의 예이며 새로운 클라이언트 제한이 아닙니다. 필드에는 위에 설명된 서버 단위 및 제한 사항이 저장됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Z();
    var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
    if (Truth(ArrayLength(land) >= 3))
    {
        UO.Print("Height above land: " + Convert.ToString(value - land[1]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-z-3-1초만에-변화를-지켜보세요---스크립트-클래스"></a>
#### 3. 1초만에 변화를 지켜보세요 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 인수가 없는 두 호출 모두 현재 값을 읽습니다. UO.Wait(1000)는 샷 사이에 밀리초 단위로 일시 중지를 제공합니다.
- 비교된 변경 사항은 높이 Z입니다. 예는 세상의 어떤 것도 바꾸지 않으며 끝없이 기다리지도 않습니다. 이 초 내의 이벤트가 누락될 수 있습니다.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.Z();
        await Delay(1000);
        var after = UO.Z();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-z-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-z-uoz--uoz"></a>
#### `UO.Z()` — `UO.Z()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Z]`](KO-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoregistercharactergetteraliases-z).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](KO-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetz): `bridge.GetZ(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetZ(bridge.Self)
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoregistercharactergetteraliasesaddinteger).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
