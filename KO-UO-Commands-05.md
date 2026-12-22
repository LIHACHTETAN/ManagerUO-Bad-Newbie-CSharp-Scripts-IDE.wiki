# UO 명령 5

<a name="entry-api-uo-convertintegertoflags"></a>

[Українська](UO-Commands-05#entry-api-uo-convertintegertoflags) · [Русский](RU-UO-Commands-05#entry-api-uo-convertintegertoflags) · [English](EN-UO-Commands-04#entry-api-uo-convertintegertoflags) · [Deutsch](DE-UO-Commands-04#entry-api-uo-convertintegertoflags) · [Français](FR-UO-Commands-04#entry-api-uo-convertintegertoflags) · [Italiano](IT-UO-Commands-04#entry-api-uo-convertintegertoflags) · [Español](ES-UO-Commands-04#entry-api-uo-convertintegertoflags) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-convertintegertoflags) · [日本語](JA-UO-Commands-05#entry-api-uo-convertintegertoflags) · [한국어](KO-UO-Commands-05#entry-api-uo-convertintegertoflags)

<a name="entry-api-uo-convertintegertoflags-uoconvertintegertoflags"></a>
## UO.ConvertIntegerToFlags

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-convertintegertoflags-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.ConvertIntegerToFlags(object? group, object? value);
```

타일 ​​플래그의 숫자 마스크를 열거형 이름 배열 TileFlag로 구문 분석합니다.

<a name="entry-api-uo-convertintegertoflags-매개변수"></a>
### 매개변수

- `group` - int: 1 또는 2만 변환을 활성화합니다. 다른 값을 사용하면 빈 배열이 생성됩니다.
- `value` — Arg가 부호 있는 32비트 int로 변환한 다음 브리지 결과를 ulong로 변환하는 마스크입니다. 높은 64 비트 플래그의 경우 이 형식은 전체 마스크를 유지하지 않습니다.

<a name="entry-api-uo-convertintegertoflags-반환값"></a>
### 반환값

비트가 마스크에 완전히 존재하는 0이 아닌 TileFlag라는 문자열 배열입니다. 마스크 0는 빈 배열을 생성합니다.

<a name="entry-api-uo-convertintegertoflags-동작"></a>
### 동작

- 그룹 1 및 2는 다른 디렉터리가 아닌 동일한 Enum.GetValues<TileFlag>을 사용합니다. 이는 로컬 마스크 변환입니다. 타일 ​​데이터는 요청되지 않습니다.
- API-등록은 object?를 사용하지만 Arg(1) 디스패처는 int를 보냅니다. 음수 int는 ulong로 캐스팅될 때 부호 확장됩니다. GetTileFlags 또한 서명된 하위 32 비트만 반환합니다. int: 이 호환 쌍은 전체 64 비트 타일 데이터 계약을 제공하지 않습니다.

<a name="entry-api-uo-convertintegertoflags-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-convertintegertoflags-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.ConvertIntegerToFlags(1, 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-convertintegertoflags-1-null-마스크---직접-스크립트"></a>
#### 1. Null 마스크 - 직접 스크립트

**매개변수와 실행 흐름:**

- 마스크 0에는 0이 아닌 플래그가 없습니다.

```csharp
var flags = UO.ConvertIntegerToFlags(1,0);
UO.Print(Convert.ToString(ArrayLength(flags)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-convertintegertoflags-2-낮은-비트-마스크---스크립트-기능"></a>
#### 2. 낮은 비트 마스크 - 스크립트 기능

**매개변수와 실행 흐름:**

- 배열에는 선택한 마스크의 실제 이름 TileFlag이 포함됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var flags = UO.ConvertIntegerToFlags(2, 1);
    for (int i = (int)(0); i <= ArrayLength(flags) - 1; i += (int)(1))
    {
        UO.Print(flags[i]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-convertintegertoflags-3-잘못된-그룹---스크립트-클래스"></a>
#### 3. 잘못된 그룹 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 그룹 0은 이 명령에서 허용되지 않으며 빈 배열을 반환합니다.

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
        var flags = UO.ConvertIntegerToFlags(0, 1);
        UO.Print(Convert.ToString(ArrayLength(flags)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-convertintegertoflags-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-convertintegertoflags-uoconvertintegertoflagsgroup-value--uoconvertintegertoflagsanyany"></a>
#### `UO.ConvertIntegerToFlags(group, value)` — `UO.ConvertIntegerToFlags(Any,Any)`

**매개변수:** `group` (Any), `value` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-0#helper-065d99dba11b5a67).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConvertTileFlags`](KO-Runtime-Helpers-4#helper-4f3ffd1ca16b0ca3): `bridge.ConvertTileFlags(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "convertintegertoflags":

                    return new InjectionValue(bridge.ConvertTileFlags(Arg(0), Arg(1))

                        .Select(flag => new InjectionValue(flag)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-count"></a>

[Українська](UO-Commands-05#entry-api-uo-count) · [Русский](RU-UO-Commands-05#entry-api-uo-count) · [English](EN-UO-Commands-04#entry-api-uo-count) · [Deutsch](DE-UO-Commands-04#entry-api-uo-count) · [Français](FR-UO-Commands-05#entry-api-uo-count) · [Italiano](IT-UO-Commands-04#entry-api-uo-count) · [Español](ES-UO-Commands-04#entry-api-uo-count) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-count) · [日本語](JA-UO-Commands-05#entry-api-uo-count) · [한국어](KO-UO-Commands-05#entry-api-uo-count)

<a name="entry-api-uo-count-uocount"></a>
## UO.Count

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-count-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Count(object? @type);
int UO.Count(object? @type, object? color);
int UO.Count(object? @type, object? color, object? container);
```

검색을 수행하고 찾은 항목의 단위를 요약합니다.

<a name="entry-api-uo-count-매개변수"></a>
### 매개변수

- `type` - 항목의 그래픽/type(예: 0x0EED), serial 아님. -1 또는 0xFFFF - 모든 type.
- `color` — 항목의 색상; -1 또는 0xFFFF - 모든 색상. Count(type) 및 CountGround(type)에서 기본값은 1입니다.
- `container` - Count(type,color,container): my 또는 숫자 -1 - 루트 소유자가 self인 모든 항목(장비 및 중첩 가방 포함) backpack/serial — 지정된 컨테이너의 콘텐츠가 재귀적입니다. UO.Ground(), 명시적 0/"0", ground 또는 1 - 지상에 있는 아이템과 모바일. CountEx에서 숫자 -1 및 0xFFFFFFFF도 지면을 의미하지만 콘크리트 serial는 직접적인 내용만 의미합니다. CountEx는 backpack을 취하고 이름은 AddObject로 지정합니다. 알 수 없는 이름으로 인해 스크립트 오류가 발생합니다. 호출하기 전에 결과 serial를 확인하세요. 명시적인 null은 누락된 컨테이너가 아닌 접지를 선택합니다.

<a name="entry-api-uo-count-반환값"></a>
### 반환값

int — 발견된 항목의 최대 합계(1, Amount); 모든 모바일에는 1가 추가됩니다. 0 일치하는 항목이 없습니다. 이는 스택 수가 아니라 유닛 수입니다. FindItem, FindCount, FindFullQuantity, GetFoundItems가 동시에 업데이트됩니다.

<a name="entry-api-uo-count-동작"></a>
### 동작

- Count는 하나 또는 두 개의 인수를 사용하여 장비 및 중첩된 가방을 포함하여 self가 소유한 항목을 검색합니다. CountGround는 일치하는 모바일을 포함하여 항상 토지를 검색하지만 self는 제외합니다.
- Count(type,color,serial)는 중첩된 백을 우회하고, CountEx(type,color,serial) - 직접 콘텐츠만 사용합니다. 제약 조건 FindDistance/FindVertical는 토지에 적용됩니다. Ignore 발견된 물체에 적용됩니다.
- 결과는 이미 받은 컨테이너의 내용물에 따라 달라집니다. 전체 인벤토리에 대한 자동 열기 또는 서버 요청은 없습니다.

<a name="entry-api-uo-count-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-count-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Count(0x0EED, -1, "backpack");
UO.Print("Count: " + Convert.ToString(result));
```

<a name="entry-api-uo-count-1-금-단위-계산---직접-스크립트"></a>
#### 1. 금 단위 계산 - 직접 스크립트

**매개변수와 실행 흐름:**

- type=0x0EED, 색상=-1. 지역 - 배낭; 재귀성 차이 Count/CountEx를 고려하세요.
- 1000 dast 단위=1000에서 한 발, 1가 아님.

```csharp
var units = UO.Count(0x0EED, -1, "backpack");
UO.Print("Units: " + Convert.ToString(units));
```

<a name="entry-api-uo-count-2-단위-및-개체-수를-별도로-표시---스크립트-기능"></a>
#### 2. 단위 및 개체 수를 별도로 표시 - 스크립트 기능

**매개변수와 실행 흐름:**

- FindCount는 Count 직후, 다른 검색 전에 읽혀집니다.
- 50 두 개의 스택은 2 아이템과 100 유닛을 생산합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var units = UO.Count(0x0EED, -1, "backpack");
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

<a name="entry-api-uo-count-3-수량이-충분한-경우에만-계속-진행---시나리오-수업"></a>
#### 3. 수량이 충분한 경우에만 계속 진행 - 시나리오 수업

**매개변수와 실행 흐름:**

- 100는 이 예에서 단위 임계값입니다.
- 이는 상품 예약이 아닌 스냅샷 확인입니다. 검토 후 전송 사이에 수량은 변경될 수 있습니다.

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
        var units = UO.Count(0x0EED, -1, "backpack");
        if (Truth(units >= 100))
        {
            UO.Print("Enough units known to the client");
        }
        else
        {
            UO.Print("Not enough known units");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-count-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-count-uocounttype--uocountany"></a>
#### `UO.Count(type)` — `UO.Count(Any)`

**매개변수:** `type` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Count`](KO-Runtime-Helpers-6#helper-65026387df1d63d1).
- [`InjectionScript.Runtime.InjectionApiUO.Count`](KO-Runtime-Helpers-7#helper-73a4608ab82c8f8d): `Count(ResolveType(type), -1, -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Count(InjectionValue type) 

            => Count(ResolveType(type), -1, -1);
```

<a name="entry-api-uo-count-uocounttype-color--uocountanyany"></a>
#### `UO.Count(type, color)` — `UO.Count(Any,Any)`

**매개변수:** `type` (Any), `color` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Count`](KO-Runtime-Helpers-8#helper-86286c7d9d442e61).
- [`InjectionScript.Runtime.InjectionApiUO.Count`](KO-Runtime-Helpers-7#helper-73a4608ab82c8f8d): `Count(ResolveType(type), NumberConversions.ToInt(color), 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Count(InjectionValue type, InjectionValue color) 

            => Count(ResolveType(type), NumberConversions.ToInt(color), 0);
```

<a name="entry-api-uo-count-uocounttype-color-container--uocountanyanyany"></a>
#### `UO.Count(type, color, container)` — `UO.Count(Any,Any,Any)`

**매개변수:** `type` (Any), `color` (Any), `container` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Count`](KO-Runtime-Helpers-3#helper-3a9452d01780895a).
- [`InjectionScript.Runtime.InjectionApiUO.Count`](KO-Runtime-Helpers-7#helper-73a4608ab82c8f8d): `Count(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](KO-Runtime-Helpers-E#helper-e8f71ea40db7e56e): `ConvertContainer(container)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Count(InjectionValue type, InjectionValue color, InjectionValue container)

            => Count(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-countground"></a>

[Українська](UO-Commands-05#entry-api-uo-countground) · [Русский](RU-UO-Commands-05#entry-api-uo-countground) · [English](EN-UO-Commands-04#entry-api-uo-countground) · [Deutsch](DE-UO-Commands-04#entry-api-uo-countground) · [Français](FR-UO-Commands-05#entry-api-uo-countground) · [Italiano](IT-UO-Commands-04#entry-api-uo-countground) · [Español](ES-UO-Commands-04#entry-api-uo-countground) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-countground) · [日本語](JA-UO-Commands-05#entry-api-uo-countground) · [한국어](KO-UO-Commands-05#entry-api-uo-countground)

<a name="entry-api-uo-countground-uocountground"></a>
## UO.CountGround

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-countground-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.CountGround(object? @type);
int UO.CountGround(object? @type, object? color);
```

검색을 수행하고 찾은 항목의 단위를 요약합니다.

<a name="entry-api-uo-countground-매개변수"></a>
### 매개변수

- `type` - 항목의 그래픽/type(예: 0x0EED), serial 아님. -1 또는 0xFFFF - 모든 type.
- `color` — 항목의 색상; -1 또는 0xFFFF - 모든 색상. Count(type) 및 CountGround(type)에서 기본값은 1입니다.

<a name="entry-api-uo-countground-반환값"></a>
### 반환값

int — 발견된 항목의 최대 합계(1, Amount); 모든 모바일에는 1가 추가됩니다. 0 일치하는 항목이 없습니다. 이는 스택 수가 아니라 유닛 수입니다. FindItem, FindCount, FindFullQuantity, GetFoundItems가 동시에 업데이트됩니다.

<a name="entry-api-uo-countground-동작"></a>
### 동작

- Count는 하나 또는 두 개의 인수를 사용하여 장비 및 중첩된 가방을 포함하여 self가 소유한 항목을 검색합니다. CountGround는 일치하는 모바일을 포함하여 항상 토지를 검색하지만 self는 제외합니다.
- Count(type,color,serial)는 중첩된 백을 우회하고, CountEx(type,color,serial) - 직접 콘텐츠만 사용합니다. 제약 조건 FindDistance/FindVertical는 토지에 적용됩니다. Ignore 발견된 물체에 적용됩니다.
- 결과는 이미 받은 컨테이너의 내용물에 따라 달라집니다. 전체 인벤토리에 대한 자동 열기 또는 서버 요청은 없습니다.

<a name="entry-api-uo-countground-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-countground-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.CountGround(0x0EED, -1);
UO.Print("CountGround: " + Convert.ToString(result));
```

<a name="entry-api-uo-countground-1-금-단위-계산---직접-스크립트"></a>
#### 1. 금 단위 계산 - 직접 스크립트

**매개변수와 실행 흐름:**

- type=0x0EED, 색상=-1. 지역은 캐릭터 옆의 토지입니다.
- 1000 dast 단위=1000에서 한 발, 1가 아님.

```csharp
var units = UO.CountGround(0x0EED, -1);
UO.Print("Units: " + Convert.ToString(units));
```

<a name="entry-api-uo-countground-2-단위-및-개체-수를-별도로-표시---스크립트-기능"></a>
#### 2. 단위 및 개체 수를 별도로 표시 - 스크립트 기능

**매개변수와 실행 흐름:**

- FindCount는 Count 직후, 다른 검색 전에 읽혀집니다.
- 50 두 개의 스택은 2 아이템과 100 유닛을 생산합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var units = UO.CountGround(0x0EED, -1);
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

<a name="entry-api-uo-countground-3-수량이-충분한-경우에만-계속-진행---시나리오-수업"></a>
#### 3. 수량이 충분한 경우에만 계속 진행 - 시나리오 수업

**매개변수와 실행 흐름:**

- 100는 이 예에서 단위 임계값입니다.
- 이는 상품 예약이 아닌 스냅샷 확인입니다. 검토 후 전송 사이에 수량은 변경될 수 있습니다.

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
        var units = UO.CountGround(0x0EED, -1);
        if (Truth(units >= 100))
        {
            UO.Print("Enough units known to the client");
        }
        else
        {
            UO.Print("Not enough known units");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-countground-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-countground-uocountgroundtype--uocountgroundany"></a>
#### `UO.CountGround(type)` — `UO.CountGround(Any)`

**매개변수:** `type` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.CountGround`](KO-Runtime-Helpers-E#helper-e0d32a58ab49360d).
- [`InjectionScript.Runtime.InjectionApiUO.CountGround`](KO-Runtime-Helpers-E#helper-e87bdd60496176ca): `CountGround(type, new InjectionValue(-1))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int CountGround(InjectionValue type)

            => CountGround(type, new InjectionValue(-1));
```

<a name="entry-api-uo-countground-uocountgroundtype-color--uocountgroundanyany"></a>
#### `UO.CountGround(type, color)` — `UO.CountGround(Any,Any)`

**매개변수:** `type` (Any), `color` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.CountGround`](KO-Runtime-Helpers-E#helper-e87bdd60496176ca).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Count`](KO-Runtime-Helpers-B#helper-b5c773b691289aa8): `bridge.Count(ResolveType(type), NumberConversions.ToInt(color), 1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int CountGround(InjectionValue type, InjectionValue color)

            => bridge.Count(ResolveType(type), NumberConversions.ToInt(color), 1);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-date"></a>

[Українська](UO-Commands-05#entry-api-uo-date) · [Русский](RU-UO-Commands-05#entry-api-uo-date) · [English](EN-UO-Commands-04#entry-api-uo-date) · [Deutsch](DE-UO-Commands-05#entry-api-uo-date) · [Français](FR-UO-Commands-05#entry-api-uo-date) · [Italiano](IT-UO-Commands-05#entry-api-uo-date) · [Español](ES-UO-Commands-05#entry-api-uo-date) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-date) · [日本語](JA-UO-Commands-05#entry-api-uo-date) · [한국어](KO-UO-Commands-05#entry-api-uo-date)

<a name="entry-api-uo-date-uodate"></a>
## UO.Date

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-date-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Date();
```

숫자 YYMMDD를 사용하여 컴퓨터의 현지 달력 날짜를 읽습니다. 일련의 일일 활동 이름을 지정하거나 날짜 변경을 감지하는 데 유용합니다.

<a name="entry-api-uo-date-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-date-반환값"></a>
### 반환값

int YYMMDD: 2026-09-30 -> 260930. 구분 기호나 선행 0이 저장되어 있지 않습니다. 기간도 아니고 Unix 시간도 아니고 true/false도 아닙니다.

<a name="entry-api-uo-date-동작"></a>
### 동작

- 매개변수도 없고 인수가 포함된 형식도 없습니다. 빈 괄호는 시간만 읽습니다. 호출은 기다리지 않고 타이머를 시작하거나 게임에 패킷을 보내지 않습니다.
- RealTimeSource.이제 DateTime로 표시됩니다.이제: UTC가 아닌 컴퓨터의 현지 날짜/시간, 샤드 시간 및 게임 시계가 아닙니다. 시간대, 일광 절약 시간 및 수동 시계 변경이 결과에 영향을 미칩니다. 각 통화는 다른 순간을 포착합니다.
- 연도의 마지막 두 자리만 유지됩니다. 2000-01-01 및 2100-01-01 모두 101를 제공합니다. 세기가 달라도 다르지 않습니다. 개별 통화 Date 및 Time는 자정 반대편에 도착할 수 있습니다.
- 지연을 계산하기 위해 달력 코드를 빼지 마십시오. Timer()와 한 번의 실행에 대한 두 개의 표시를 사용하십시오. 달력 시계가 뒤로 돌아갈 수 있습니다.

<a name="entry-api-uo-date-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-date-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Date();
UO.Print("Date: " + Convert.ToString(result));
```

<a name="entry-api-uo-date-1-일일-자원-수집-시리즈-이름-지정---직접-스크립트"></a>
#### 1. 일일 자원 수집 시리즈 이름 지정 - 직접 스크립트

**매개변수와 실행 흐름:**

- 매개변수 없이 호출한 결과는 한 번만 저장됩니다. sessionLabel는 Harvest-260930와 같은 문자열입니다. Print 이름만 표시됩니다. 파일이 생성되지 않으며 리소스 수집이 시작되지 않습니다.

```csharp
var dateStamp = UO.Date();
var sessionLabel = "harvest-" + Convert.ToString(dateStamp);
UO.Print(sessionLabel);
```

<a name="entry-api-uo-date-2-현지-날짜가-변경되면-시리즈-종료---스크립트-기능"></a>
#### 2. 현지 날짜가 변경되면 시리즈 종료 - 스크립트 기능

**매개변수와 실행 흐름:**

- originalDate는 원래 날짜를 저장합니다. Timer는 관찰을 60초로 제한하고, UO.Wait(1000)는 대략 초당 한 번씩 확인합니다. 날짜 변경으로 메인이 종료됩니다. 이 예에서는 자정까지 무기한 기다리지 않으며 서버에서 날짜가 변경되었다고 주장하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var originalDate = UO.Date();
    var started = Environment.TickCount;
    while (Truth(Environment.TickCount - started < 60.0))
    {
        if (Truth(UO.Date() != originalDate))
        {
            UO.Print("Local date changed; end this batch");
            return null;
        }

        await Delay(1000);
    }

    UO.Print("No date change observed within one minute");
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-date-3-연도-월-일-선택---스크립트-클래스"></a>
#### 3. 연도, 월, 일 선택 - 스크립트 클래스

**매개변수와 실행 흐름:**

- MonthPart(스탬프)는 전체가 표시됩니다. 구분은 반올림되고 MOD 100는 월을 추출합니다. 일 — 마지막 두 자리; shortYear—불완전한 연도. 260930의 경우 26, 9, 30을 얻습니다.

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
        var stamp = UO.Date();
        var month = MonthPart(stamp);
        var day = stamp % 100;
        var shortYear = stamp / 10000;
        UO.Print(Convert.ToString(shortYear) + "/" + Convert.ToString(month) + "/" + Convert.ToString(day));
        return null;
    }

    dynamic MonthPart(dynamic stamp)
    {
        return stamp / 100 % 100;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-date-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-date-uodate--uodate"></a>
#### `UO.Date()` — `UO.Date()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Date`](KO-Runtime-Helpers-7#helper-7f10b330acaf02c0).

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Date()

        {

            var now = timeSource.Now;

            return (now.Year % 100) * 10000 + now.Month * 100 + now.Day;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dead"></a>

[Українська](UO-Commands-05#entry-api-uo-dead) · [Русский](RU-UO-Commands-05#entry-api-uo-dead) · [English](EN-UO-Commands-04#entry-api-uo-dead) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dead) · [Français](FR-UO-Commands-05#entry-api-uo-dead) · [Italiano](IT-UO-Commands-05#entry-api-uo-dead) · [Español](ES-UO-Commands-05#entry-api-uo-dead) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-dead) · [日本語](JA-UO-Commands-05#entry-api-uo-dead) · [한국어](KO-UO-Commands-05#entry-api-uo-dead)

<a name="entry-api-uo-dead-uodead"></a>
## UO.Dead

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-dead-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Dead();
int UO.Dead(object? id);
```

캐릭터 사망을 확인합니다.

<a name="entry-api-uo-dead-매개변수"></a>
### 매개변수

- `id` — 표시된 형식의 선택적 개체: serial 숫자/16진수 문자열, self, lasttarget 또는 등록된 이름 AddObject. 이것은 type가 아닙니다. 논쟁 없이 self을 읽으세요. 일부 형식의 알 수 없는 텍스트로 인해 변환 오류가 발생합니다. 전화하기 전에 이름을 확인하세요.

<a name="entry-api-uo-dead-반환값"></a>
### 반환값

숫자 플래그 int: 1(조건 충족), 0(조건 충족 안 됨). 이것은 숫자 플래그입니다: C#에서 결과를 확인하세요!= 0 또는 결과 == 0. int와 true/false 및 if(결과)를 직접 비교하는 것은 허용되지 않습니다. 1 - mobile에는 IsDead이 있고, 0에는 부호가 없거나 mobile가 없습니다. HP=0 그 자체가 죽음을 의미하는 것은 아닙니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-dead-동작"></a>
### 동작

- 로컬 모델을 읽습니다. 대상을 열지 않고, 상태를 요청하지 않으며, 플래그를 변경하지 않으며, 패킷을 보내지 않습니다. 삭제된 개체는 해당 항목이 사전에서 삭제되기 전에도 누락된 것으로 간주됩니다.
- 결과는 별도의 독서입니다. Exists와 다음 도전 사이에 세상이 바뀔 수도 있습니다. 여러 쿼리는 원자성 스냅샷을 형성하지 않습니다.

<a name="entry-api-uo-dead-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-dead-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Dead();
UO.Print("Dead: " + Convert.ToString(result));
```

<a name="entry-api-uo-dead-1-자신의-상태를-확인하세요---직접-스크립트"></a>
#### 1. 자신의 상태를 확인하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- 빈 괄호는 self로 읽습니다. active는 결과를 한 번 저장합니다. true 및 false는 두 개의 분기를 정의합니다. Print 예시 메시지만 표시됩니다.

```csharp
var active = UO.Dead();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dead-2-선택한-개체-및-전체-기능-readstate---스크립트-기능"></a>
#### 2. 선택한 개체 및 전체 기능 ReadState - 스크립트 기능

**매개변수와 실행 흐름:**

- lasttarget – 이전에 선택한 개체. Exists는 존재 여부를 확인합니다. obj가 유일한 매개변수 ReadState입니다. 이 함수는 수정 없이 명령 결과를 반환합니다. 해당 정의는 복사된 코드에 포함되어 있습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.Dead(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dead-3-05초-만에-변경-사항-확인---스크립트-클래스"></a>
#### 3. 0.5초 만에 변경 사항 확인 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 인수가 없는 두 번의 호출은 self, UO.Wait(500)를 읽고 500 밀리초를 설정합니다. 두 이미지가 비교됩니다. 중간 전환을 건너뛸 수 있습니다. 끝없는 기다림은 없습니다.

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
        var before = UO.Dead();
        await Delay(500);
        var after = UO.Dead();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dead-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-dead-uodead--uodead"></a>
#### `UO.Dead()` — `UO.Dead()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Dead`](KO-Runtime-Helpers-0#helper-073c12548d615b55).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead`](KO-Runtime-Helpers-C#helper-c9210c4308db32c5): `bridge.Dead()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Dead() => bridge.Dead();
```

<a name="entry-api-uo-dead-uodeadid--uodeadany"></a>
#### `UO.Dead(id)` — `UO.Dead(Any)`

**매개변수:** `id` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Dead`](KO-Runtime-Helpers-F#helper-fdb6ac45845269ee).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.Dead`](KO-Runtime-Helpers-0#helper-073c12548d615b55): `Dead()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsDead`](KO-Runtime-Helpers-C#helper-cb32827cbd39bb26): `bridge.IsDead(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Dead(InjectionValue id)

        {

            int serial = GetObject(id);

            if (serial == bridge.Self)

                return Dead();

            return serial > 0 ? bridge.IsDead(serial) : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-deletefindlist"></a>

[Українська](UO-Commands-05#entry-api-uo-deletefindlist) · [Русский](RU-UO-Commands-05#entry-api-uo-deletefindlist) · [English](EN-UO-Commands-04#entry-api-uo-deletefindlist) · [Deutsch](DE-UO-Commands-05#entry-api-uo-deletefindlist) · [Français](FR-UO-Commands-05#entry-api-uo-deletefindlist) · [Italiano](IT-UO-Commands-05#entry-api-uo-deletefindlist) · [Español](ES-UO-Commands-05#entry-api-uo-deletefindlist) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-deletefindlist) · [日本語](JA-UO-Commands-05#entry-api-uo-deletefindlist) · [한국어](KO-UO-Commands-05#entry-api-uo-deletefindlist)

<a name="entry-api-uo-deletefindlist-uodeletefindlist"></a>
## UO.DeleteFindList

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-deletefindlist-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.DeleteFindList(object? list);
void UO.DeleteFindList(object? list, object? @type);
void UO.DeleteFindList(object? list, object? @type, object? color);
```

지정된 목록, list/type 또는 list/type/color 접두사와 일치하는 모든 정의를 제거합니다. 설정된 규칙의 나머지 부분을 유지하면서 한 가지 유형의 항목 또는 특정 hue를 제거할 수 있습니다.

<a name="entry-api-uo-deletefindlist-매개변수"></a>
### 매개변수

- `list` — 규칙 세트의 이름(예: "loot") | 없이 문자열을 전달합니다. 이 문자는 레코드 내에서 구분 기호로 사용됩니다. 이름은 대소문자를 구분하지 않습니다. 이는 serial 컨테이너나 발견된 항목의 배열이 아닙니다.
- `type` - 아이템의 그래픽/type 또는 body mobile(serial 아님). 일반적으로 int 0..65535(0x0EED 포함); -1 또는 0xFFFF는 검색 시 type를 의미합니다. 항목당 하나의 값을 제공하십시오. 여러 유형이 별도의 호출로 추가됩니다. 삭제하려면 필드 텍스트를 비교합니다. 건너뛰면 모든 이름 항목이 삭제됩니다.
- `color` — RGB이 아닌 물체/몸체의 색상입니다. int 0..65535; 0 - 일반 hue 0, -1 또는 0xFFFF - 모두. AddFindList에서 색상을 건너뛰는 것은 검색 시 hue를 의미합니다. 삭제의 경우 와일드카드가 아닌 리터럴 필드입니다. -1는 -1가 명시적으로 저장된 항목만 삭제합니다. 색상을 생략하면 hue에 관계없이 모든 목록/type 항목이 제거됩니다.

<a name="entry-api-uo-deletefindlist-반환값"></a>
### 반환값

void: 반환 값이 없습니다. 호출을 변수에 할당하지 말고 true/1에서 테스트하지 마세요. 정의 상태는 UO.InfoFindList()로 출력될 수 있습니다. 검색 자체는 UO.FindList()을 통해 별도로 시작됩니다.

<a name="entry-api-uo-deletefindlist-동작"></a>
### 동작

- 정의는 지정된 스크립트 런타임 상태에 있습니다. 독립적인 다른 런타임에는 자체 세트가 있습니다. IDE 창을 닫아도 이러한 규칙은 지워지지 않습니다. 이것은 설정 파일이나 전역 게임 개체 목록이 아닙니다.
- AddFindList 항목을 끝에 추가합니다. 반복은 삭제되지 않습니다. 키트를 다시 프로비저닝하려면 먼저 ClearFindList("name")으로 전화하세요. 정의를 변경해도 이미 수신된 FindItem/FindCount/GetFoundItems는 지워지지 않습니다.
- 레코드는 텍스트 필드를 저장합니다. 숫자 리터럴 0x0EED은 "3821"로 저장되고, 문자열 "0x0EED"은 "0x0EED"로 저장됩니다. 검색은 두 옵션을 모두 숫자로 변환하고 DeleteFindList는 저장된 텍스트를 비교합니다. 추가 및 삭제 시에도 동일한 양식을 사용하세요.
- FindList의 알 수 없는 이름은 빈 등록 세트가 아닙니다. 엔진은 이를 숫자 유형 목록으로 구문 분석하려고 시도합니다. 숫자가 아닌 이름을 사용하면 변환 오류가 발생합니다. 마지막 항목을 삭제한 후 해당 이름을 검색하기 전에 새 세트를 만드십시오.
- DeleteFindList(list,type,-1)는 2개 매개변수 레코드를 삭제하지 않습니다. AddFindList(list,type): 세 번째 필드가 없습니다. 일치하는 중복 항목은 모두 삭제됩니다. 존재하지 않는 일치는 아무것도 변경하지 않습니다.

<a name="entry-api-uo-deletefindlist-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-deletefindlist-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.AddFindList("simple_loot", 0x0EED);
UO.Print("Calling UO.DeleteFindList");
UO.DeleteFindList("simple_loot");
```

<a name="entry-api-uo-deletefindlist-1-동일한-유형의-모든-색상-제외---직접-스크립트"></a>
#### 1. 동일한 유형의 모든 색상 제외 - 직접 스크립트

**매개변수와 실행 흐름:**

- 두 개의 인수는 두 개의 골드 항목(모든 hue 및 hue 0x0044)을 모두 제거합니다.

```csharp
UO.ClearFindList("loot");
UO.AddFindList("loot", 0x0EED, -1);
UO.AddFindList("loot", 0x0EED, 0x0044);
UO.AddFindList("loot", 0x0F7A);
UO.DeleteFindList("loot", 0x0EED);
var found = UO.FindList("loot", "backpack");
if (Truth(found != ""))
{
    UO.AddObject("remaining_supply", found);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-deletefindlist-2-하나만-제거-hue---스크립트-기능"></a>
#### 2. 하나만 제거 hue - 스크립트 기능

**매개변수와 실행 흐름:**

- 세 가지 인수: 색상, graphic 금색, 특정 hue. 남은 것은 hue 0뿐입니다. 다른 세트에서는 이 graphic가 제거되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearFindList("colors");
    UO.AddFindList("colors", 0x0EED, 0);
    UO.AddFindList("colors", 0x0EED, 0x0044);
    UO.DeleteFindList("colors", 0x0EED, 0x0044);
    UO.InfoFindList();
    return null;
}
```

<a name="entry-api-uo-deletefindlist-3-전체-세트-제거-및-교체-생성---스크립트-클래스"></a>
#### 3. 전체 세트 제거 및 교체 생성 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 하나의 인수는 모든 이전 항목을 제거합니다. 규칙이 "0x0190" 줄로 지정된 경우 동일한 줄로 삭제하거나 이름별로 세트를 삭제하세요.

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
        UO.AddFindList("old", 0x0190);
        UO.AddFindList("old", 0x0191);
        UO.DeleteFindList("OLD");
        UO.AddFindList("new_watch", 0x0190, -1);
        UO.AddFindList("new_watch", 0x0191, -1);
        UO.InfoFindList();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-deletefindlist-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-deletefindlist-uodeletefindlistlist--uodeletefindlistany"></a>
#### `UO.DeleteFindList(list)` — `UO.DeleteFindList(Any)`

**매개변수:** `list` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-7#helper-7ac371d6ed6165e8).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](KO-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.LegacyListEntryMatches`](KO-Runtime-Helpers-5#helper-5f48c993d7580aa5): `LegacyListEntryMatches(value, arguments)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "deletefindlist":

                    LegacyList("AddFindList").RemoveAll(value => LegacyListEntryMatches(value,

                        arguments));

                    break;
```

<a name="entry-api-uo-deletefindlist-uodeletefindlistlist-type--uodeletefindlistanyany"></a>
#### `UO.DeleteFindList(list, type)` — `UO.DeleteFindList(Any,Any)`

**매개변수:** `list` (Any), `type` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-7#helper-7ac371d6ed6165e8).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](KO-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.LegacyListEntryMatches`](KO-Runtime-Helpers-5#helper-5f48c993d7580aa5): `LegacyListEntryMatches(value, arguments)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "deletefindlist":

                    LegacyList("AddFindList").RemoveAll(value => LegacyListEntryMatches(value,

                        arguments));

                    break;
```

<a name="entry-api-uo-deletefindlist-uodeletefindlistlist-type-color--uodeletefindlistanyanyany"></a>
#### `UO.DeleteFindList(list, type, color)` — `UO.DeleteFindList(Any,Any,Any)`

**매개변수:** `list` (Any), `type` (Any), `color` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-7#helper-7ac371d6ed6165e8).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](KO-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.LegacyListEntryMatches`](KO-Runtime-Helpers-5#helper-5f48c993d7580aa5): `LegacyListEntryMatches(value, arguments)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "deletefindlist":

                    LegacyList("AddFindList").RemoveAll(value => LegacyListEntryMatches(value,

                        arguments));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-deleteignorelist"></a>

[Українська](UO-Commands-06#entry-api-uo-deleteignorelist) · [Русский](RU-UO-Commands-06#entry-api-uo-deleteignorelist) · [English](EN-UO-Commands-04#entry-api-uo-deleteignorelist) · [Deutsch](DE-UO-Commands-05#entry-api-uo-deleteignorelist) · [Français](FR-UO-Commands-05#entry-api-uo-deleteignorelist) · [Italiano](IT-UO-Commands-05#entry-api-uo-deleteignorelist) · [Español](ES-UO-Commands-05#entry-api-uo-deleteignorelist) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-deleteignorelist) · [日本語](JA-UO-Commands-05#entry-api-uo-deleteignorelist) · [한국어](KO-UO-Commands-05#entry-api-uo-deleteignorelist)

<a name="entry-api-uo-deleteignorelist-uodeleteignorelist"></a>
## UO.DeleteIgnoreList

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-deleteignorelist-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.DeleteIgnoreList(object? list);
void UO.DeleteIgnoreList(object? list, object? @type);
void UO.DeleteIgnoreList(object? list, object? @type, object? color);
```

전체 명명된 필터 또는 그 안에 있는 선택된 규칙을 제거합니다. 다른 예외는 유지하면서 특정 type 또는 hue를 검색에 다시 허용해야 할 때 사용하세요.

<a name="entry-api-uo-deleteignorelist-매개변수"></a>
### 매개변수

- `list` — 비어 있지 않은 임의의 이름(예: "loot_skip") 이름은 대소문자를 구분하지 않습니다. 이는 아이템의 이름도, serial 컨테이너의 이름도, FindList의 이름도 아닙니다.
- `type` - 아이템의 그래픽/type 또는 body mobile. 예를 들어 0x0EED은 금, 0x0191은 여성 인체입니다. 숫자 또는 숫자 문자열("0x0EED", "3821"); -1/기타 부정/0xFFFF - 모든 type. 65535보다 큰 값은 허용되지 않습니다. 여러 type의 경우 여러 규칙을 추가하세요. 전송되지 않은 경우 전체 목록을 삭제하십시오. 색상 없이 전달되는 경우 모든 규칙은 정확히 이 type입니다.
- `color` - 색조: 0 - 무색만, 0x0044 - 정확한 색상의 예; 부정 또는 0xFFFF - 모두. 65535보다 큰 값은 허용되지 않습니다. 추가에서 기본값은 1입니다. 하나의 규칙 내에서 유형과 hue은 AND 조건으로 연결됩니다. 다른 규칙 - 또는. 삭제 시 정확한 규칙 마스크를 설정합니다. -1는 모든 개별 색상이 아닌 "모든 색상" 규칙을 제거합니다.

<a name="entry-api-uo-deleteignorelist-반환값"></a>
### 반환값

void - 값이 없습니다. var 결과 = 및 확인 =true 없이 별도의 줄에 사용하세요. 이 명령은 로컬 필터를 변경합니다. 항목 수를 반환하지 않으며 서버에 아무 것도 보내지 않습니다.

<a name="entry-api-uo-deleteignorelist-동작"></a>
### 동작

- 숫자 3821와 문자열 "0x0EED"는 하나의 type을 나타냅니다. 존재하지 않는 규칙을 삭제해도 아무 것도 변경되지 않습니다. 목록 자체를 삭제하더라도 선택한 목록의 이름은 유지됩니다. 텅 비게 됩니다.
- 명명된 목록에는 graphic/type + hue 규칙이 포함되어 있고 일반 Ignore에는 특정 serial 규칙이 포함되어 있습니다. 이들은 서로 다른 필터입니다. 검색이 지원되면 결합됩니다. 개체는 계속 표시되고 직접 UseObject/MoveItem에 액세스할 수 있습니다. 이는 Hide 또는 행위 금지가 아닙니다.
- 목록 이름은 대소문자를 구분하지 않습니다. 가장자리 공간이 제거됩니다. 하나의 명명된 목록이 활성화되어 있으며 초기에는 기본값입니다. AddIgnoreList는 자동으로 선택되지 않습니다. SelectIgnoreList("")은 명명된 필터만 비활성화합니다.
- 규칙은 추가된 후에 업로드된 항목을 포함하여 새로운 검색에 적용됩니다. 이미 수신된 배열과 이전 결과 FindCount는 새로운 검색이 이루어질 때까지 다시 계산되지 않습니다. 모든 것을 제외하려는 경우가 아니면 -1,-1 규칙이 있는 목록을 선택하지 마세요.
- 필터는 FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx 및 확장 선택 항목 GetMobiles, GetWorldItems, UseType을 고려합니다. WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true(제공된 경우)는 serial 및 type/hue를 모두 우회합니다. 인수가 없는 전체 열거형 GetContent/GetEquipment, GetWorldItems() 및 동사 FindMobile(human,near,...) 는 이러한 규칙을 사용하지 않습니다.
- GetIgnoreList는 명시적으로 추가된 serial만 반환합니다. 명명된 목록의 행은 이 배열에 포함되지 않습니다. IgnoreReset는 전체 serial 필터를 지우고, IgnoreOff(serial)는 하나의 serial-예외를 제거합니다. 명명된 규칙은 유지됩니다. 인수가 없는 ClearIgnoreList()는 두 보기를 모두 지웁니다.
- 상태는 클라이언트 프로필 스크립트의 일반 상태에 속합니다. 변경 사항은 이 상태의 다른 스크립트에 영향을 미칩니다. 설정은 저장된 스냅샷에 포함됩니다. 규칙을 변경한 후 다른 스크립트는 이미 이전에 찍은 스냅샷으로 검색을 수행할 수 있습니다. 다음 검색에서는 업데이트가 표시됩니다.

<a name="entry-api-uo-deleteignorelist-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-deleteignorelist-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.AddIgnoreList("simple_skip", 0x0EED);
UO.Print("Calling UO.DeleteIgnoreList");
UO.DeleteIgnoreList("simple_skip");
```

<a name="entry-api-uo-deleteignorelist-1-전체-세트-삭제---직접-스크립트"></a>
#### 1. 전체 세트 삭제 - 직접 스크립트

**매개변수와 실행 흐름:**

- 임시만 삭제됩니다. 다른 목록과 Ignore(serial)는 유지됩니다.

```csharp
UO.AddIgnoreList("temporary", 0x0EED);
UO.SelectIgnoreList("temporary");
UO.DeleteIgnoreList("temporary");
var gold = UO.FindType(0x0EED, -1, "ground");
```

<a name="entry-api-uo-deleteignorelist-2-하나의-type-모든-색상-허용---스크립트-기능"></a>
#### 2. 하나의 type 모든 색상 허용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 두 로브 규칙이 모두 제거되었지만 황금 규칙은 그대로 유지됩니다. 일반 규칙 -1,type-다른 유형이 추가되더라도 자체적으로 제거되지는 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddIgnoreList("sort", 0x1F03, 0);
    UO.AddIgnoreList("sort", 0x1F03, 0x0044);
    UO.AddIgnoreList("sort", 0x0EED);
    UO.DeleteIgnoreList("sort", 0x1F03);
    UO.SelectIgnoreList("sort");
    return null;
}
```

<a name="entry-api-uo-deleteignorelist-3-정확한-색상-규칙만-제거---스크립트-클래스"></a>
#### 3. 정확한 색상 규칙만 제거 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 68 = 0x0044: 숫자 형태는 동일합니다. 염색되지 않은 로브는 제외됩니다. hue=-1와 함께 type에 대한 규칙도 있는 경우 색상 68는 계속 제외됩니다.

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
        UO.AddIgnoreList("robes", 0x1F03, 0);
        UO.AddIgnoreList("robes", 0x1F03, 0x0044);
        UO.DeleteIgnoreList("robes", "0x1F03", 68);
        UO.SelectIgnoreList("robes");
        var robe = UO.FindType(0x1F03, 0x0044, "backpack");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-deleteignorelist-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-deleteignorelist-uodeleteignorelistlist--uodeleteignorelistany"></a>
#### `UO.DeleteIgnoreList(list)` — `UO.DeleteIgnoreList(Any)`

**매개변수:** `list` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-9#helper-9925f5907d19db9c).
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Remove`](KO-Runtime-Helpers-0#helper-01fdb791c0805bea): `state.IgnoreTypeLists.Remove(Text(0), arguments.Length > 1 ? ResolveType(arguments[1]) : (int?)null, arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : (int?)null)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[2])`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "deleteignorelist":

                    state.IgnoreTypeLists.Remove(Text(0), arguments.Length > 1 ? ResolveType(arguments[1]) : (int?)null,

                        arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : (int?)null);

                    break;
```

<a name="entry-api-uo-deleteignorelist-uodeleteignorelistlist-type--uodeleteignorelistanyany"></a>
#### `UO.DeleteIgnoreList(list, type)` — `UO.DeleteIgnoreList(Any,Any)`

**매개변수:** `list` (Any), `type` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-9#helper-9925f5907d19db9c).
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Remove`](KO-Runtime-Helpers-0#helper-01fdb791c0805bea): `state.IgnoreTypeLists.Remove(Text(0), arguments.Length > 1 ? ResolveType(arguments[1]) : (int?)null, arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : (int?)null)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[2])`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "deleteignorelist":

                    state.IgnoreTypeLists.Remove(Text(0), arguments.Length > 1 ? ResolveType(arguments[1]) : (int?)null,

                        arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : (int?)null);

                    break;
```

<a name="entry-api-uo-deleteignorelist-uodeleteignorelistlist-type-color--uodeleteignorelistanyanyany"></a>
#### `UO.DeleteIgnoreList(list, type, color)` — `UO.DeleteIgnoreList(Any,Any,Any)`

**매개변수:** `list` (Any), `type` (Any), `color` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-9#helper-9925f5907d19db9c).
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Remove`](KO-Runtime-Helpers-0#helper-01fdb791c0805bea): `state.IgnoreTypeLists.Remove(Text(0), arguments.Length > 1 ? ResolveType(arguments[1]) : (int?)null, arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : (int?)null)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[2])`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "deleteignorelist":

                    state.IgnoreTypeLists.Remove(Text(0), arguments.Length > 1 ? ResolveType(arguments[1]) : (int?)null,

                        arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : (int?)null);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-deletejournal"></a>

[Українська](UO-Commands-06#entry-api-uo-deletejournal) · [Русский](RU-UO-Commands-06#entry-api-uo-deletejournal) · [English](EN-UO-Commands-04#entry-api-uo-deletejournal) · [Deutsch](DE-UO-Commands-05#entry-api-uo-deletejournal) · [Français](FR-UO-Commands-05#entry-api-uo-deletejournal) · [Italiano](IT-UO-Commands-05#entry-api-uo-deletejournal) · [Español](ES-UO-Commands-05#entry-api-uo-deletejournal) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-deletejournal) · [日本語](JA-UO-Commands-05#entry-api-uo-deletejournal) · [한국어](KO-UO-Commands-05#entry-api-uo-deletejournal)

<a name="entry-api-uo-deletejournal-uodeletejournal"></a>
## UO.DeleteJournal

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-deletejournal-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.DeleteJournal();
void UO.DeleteJournal(object? text);
```

공유 로컬 로그에서 줄을 제거합니다.

<a name="entry-api-uo-deletejournal-매개변수"></a>
### 매개변수

- `text` — |를 통해 검색된 하위 문자열 또는 여러 대안(예: 성공|실패). 각 대안의 가장자리에 있는 공백은 제거되고, 빈 대안은 건너뜁니다. 이는 정규식이 아닌 일반 텍스트입니다. 비어 있지 않은 템플릿을 사용하세요. DeleteJournal에만 해당하는 선택 사항: 전송 시 일치하는 문자열이 대소문자를 구분하지 않고 제거됩니다. 인수가 없으면 전체 버퍼가 삭제됩니다.

<a name="entry-api-uo-deletejournal-반환값"></a>
### 반환값

void - 반환 값이 없습니다. 삭제된 행 수를 반환하지 않습니다. 적중 횟수 카운터와 현재 스크립트 선택이 재설정됩니다.

<a name="entry-api-uo-deletejournal-동작"></a>
### 동작

- 공유 버퍼는 모든 스크립트에서 사용할 수 있습니다. 삭제된 줄은 더 이상 존재하지 않습니다. 이전에 다른 스크립트에 의해 저장된 스냅샷은 남아 있을 수 있지만 해당 인덱스는 -1가 됩니다.
- 텍스트 필터가 없으면 시스템을 포함하여 전체 Classic UO 버퍼가 지워집니다. 로컬 로그 파일과 서버 메시지는 삭제되지 않습니다.

<a name="entry-api-uo-deletejournal-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-deletejournal-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.DeleteJournal");
UO.DeleteJournal();
```

<a name="entry-api-uo-deletejournal-1-선택한-로그-영역-지우기---직접-스크립트"></a>
#### 1. 선택한 로그 영역 지우기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 논쟁이 없습니다. 공유 버퍼의 모든 라인이 삭제됩니다.
- 마지막 검색 카운터는 0가 됩니다. Print는 삭제 후 새 행을 추가할 수 있습니다.

```csharp
UO.DeleteJournal();
var count = UO.LineCount();
UO.Print("Search matches after clear: " + Convert.ToString(count));
```

<a name="entry-api-uo-deletejournal-2-대기-전-지우기---스크립트-기능"></a>
#### 2. 대기 전 지우기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 타임스탬프가 저장되기 전에 지워집니다. 1000 - 밀리초 단위로 대기가 제한됩니다.
- 일반적으로 타임스탬프는 오래된 메시지를 제외하는 데 충분합니다. 정리는 다른 스크립트에도 영향을 미칩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.DeleteJournal();
    var started = Now();
    var found = UO.WaitJournalLine(started, "notice", 1000);
    UO.Print(Convert.ToString(found));
    return null;
}
```

<a name="entry-api-uo-deletejournal-3-선택한-항목-재설정-확인---스크립트-클래스"></a>
#### 3. 선택한 항목 재설정 확인 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 현재 스크립트 index=-1를 통해 정리한 후, 버퍼의 일부만 삭제된 경우에도 마찬가지입니다.
- 텍스트 변수는 이전에 읽은 복사본을 저장하며 GetFoundedText는 이미 지워졌습니다.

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
        var text = UO.Journal(0);
        UO.DeleteJournal();
        var index = UO.LineIndex();
        UO.Print(Convert.ToString(index));
        return null;
    }
}
```

<a name="entry-api-uo-deletejournal-4-일치하는-텍스트만-제거---직접-스크립트"></a>
#### 4. 일치하는 텍스트만 제거 - 직접 스크립트

**매개변수와 실행 흐름:**

- text에는 두 개의 하위 문자열이 포함되어 있습니다. 그 중 어떤 줄이라도 대소문자를 고려하지 않고 삭제됩니다. 나머지 메시지는 남아 있습니다.
- 삭제 후 일치하는 새 메시지가 없는 경우found=0입니다. 이 구현의 빈 패턴은 모든 문자열과 일치합니다.

```csharp
UO.DeleteJournal("notice|warning");
var found = UO.InJournal("notice|warning", -1);
UO.Print(Convert.ToString(found));
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-deletejournal-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-deletejournal-uodeletejournal--uodeletejournal"></a>
#### `UO.DeleteJournal()` — `UO.DeleteJournal()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.DeleteJournal`](KO-Runtime-Helpers-9#helper-9e196c36580c027b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DeleteJournal`](KO-Runtime-Helpers-F#helper-fda6a446931d9cc3): `bridge.DeleteJournal()`.
- [`InjectionScript.Runtime.InjectionApiUO.SelectJournalEntry`](KO-Runtime-Helpers-F#helper-f235666fb4823fd4): `SelectJournalEntry(null)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void DeleteJournal()

        {

            bridge.DeleteJournal();

            SelectJournalEntry(null);

        }
```

<a name="entry-api-uo-deletejournal-uodeletejournaltext--uodeletejournalany"></a>
#### `UO.DeleteJournal(text)` — `UO.DeleteJournal(Any)`

**매개변수:** `text` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.DeleteJournal`](KO-Runtime-Helpers-7#helper-71e8848d1c868570).
- [`InjectionScript.Runtime.InjectionApiUO.DeleteJournal`](KO-Runtime-Helpers-6#helper-64562784cdf6cc56): `DeleteJournal((string)text)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void DeleteJournal(InjectionValue text) => DeleteJournal((string)text);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-deleteobject"></a>

[Українська](UO-Commands-06#entry-api-uo-deleteobject) · [Русский](RU-UO-Commands-06#entry-api-uo-deleteobject) · [English](EN-UO-Commands-04#entry-api-uo-deleteobject) · [Deutsch](DE-UO-Commands-05#entry-api-uo-deleteobject) · [Français](FR-UO-Commands-05#entry-api-uo-deleteobject) · [Italiano](IT-UO-Commands-05#entry-api-uo-deleteobject) · [Español](ES-UO-Commands-05#entry-api-uo-deleteobject) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-deleteobject) · [日本語](JA-UO-Commands-05#entry-api-uo-deleteobject) · [한국어](KO-UO-Commands-05#entry-api-uo-deleteobject)

<a name="entry-api-uo-deleteobject-uodeleteobject"></a>
## UO.DeleteObject

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-deleteobject-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.DeleteObject(object? name);
```

런타임 테이블에서 저장된 개체 이름을 제거합니다.

<a name="entry-api-uo-deleteobject-매개변수"></a>
### 매개변수

- `name` - string 개체 테이블의 이름입니다. 이 항목만 삭제됩니다.

<a name="entry-api-uo-deleteobject-반환값"></a>
### 반환값

void - 반환 값이 없습니다.

<a name="entry-api-uo-deleteobject-동작"></a>
### 동작

- 이름이 발견되면 항목을 삭제하고 확인 메시지를 인쇄합니다. 이름이 없으면 찾을 수 없다는 메시지를 인쇄합니다. 서버 개체와 해당 내용은 삭제되지 않습니다.

<a name="entry-api-uo-deleteobject-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-deleteobject-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.DeleteObject");
UO.DeleteObject("temporary");
```

<a name="entry-api-uo-deleteobject-1-생성된-이름-삭제---직접-스크립트"></a>
#### 1. 생성된 이름 삭제 - 직접 스크립트

**매개변수와 실행 흐름:**

- 해당 캐릭터의 serial와의 임시 연결만 해제됩니다.

```csharp
UO.AddObject("temporary",UO.Self());
UO.DeleteObject("temporary");
```

<a name="entry-api-uo-deleteobject-2-이름-누락---스크립트-기능"></a>
#### 2. 이름 누락 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이름이 누락되면 진단 메시지가 나타납니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.DeleteObject("missing-example-name");
    return null;
}
```

<a name="entry-api-uo-deleteobject-3-변수에-이름-저장---스크립트-클래스"></a>
#### 3. 변수에 이름 저장 - 스크립트 클래스

**매개변수와 실행 흐름:**

- string 변수는 삭제할 정확한 항목을 지정합니다.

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
        var name = "temporary";
        UO.AddObject(name, UO.Self());
        UO.DeleteObject(name);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-deleteobject-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-deleteobject-uodeleteobjectname--uodeleteobjectstring"></a>
#### `UO.DeleteObject(name)` — `UO.DeleteObject(String)`

**매개변수:** `name` (String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.DeleteObject`](KO-Runtime-Helpers-6#helper-685209be526cb232).
- [`InjectionScript.Runtime.State.RuntimeDictionary.TryGet`](KO-Runtime-Helpers-1#helper-13a639ed21dbbdd3): `objects.TryGet(name, out int value)`.
- [`InjectionScript.Runtime.State.RuntimeDictionary.Remove`](KO-Runtime-Helpers-C#helper-c398e54996674988): `objects.Remove(name)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"Object {name} has been deleted")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void DeleteObject(string name)

        {

            if (objects.TryGet(name, out int value))

            {

                objects.Remove(name);

                SystemMessage($"Object {name} has been deleted");

            }

            else

                SystemMessage($"Object {name} not found");

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dex"></a>

[Українська](UO-Commands-06#entry-api-uo-dex) · [Русский](RU-UO-Commands-06#entry-api-uo-dex) · [English](EN-UO-Commands-04#entry-api-uo-dex) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dex) · [Français](FR-UO-Commands-05#entry-api-uo-dex) · [Italiano](IT-UO-Commands-05#entry-api-uo-dex) · [Español](ES-UO-Commands-05#entry-api-uo-dex) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-dex) · [日本語](JA-UO-Commands-05#entry-api-uo-dex) · [한국어](KO-UO-Commands-05#entry-api-uo-dex)

<a name="entry-api-uo-dex-uodex"></a>
## UO.Dex

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-dex-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Dex();
```

캐릭터의 현재 민첩성(Dexterity, DEX)을 읽어옵니다.

<a name="entry-api-uo-dex-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-dex-반환값"></a>
### 반환값

int — 클라이언트 모델의 현재 통계 포인트, 0..65535; 백분율, ID, 스킬, 잠금 모드 또는 bool가 아닙니다. 0는 누락/삭제된 문자 또는 접근할 수 없는 객체를 의미하기도 합니다. == true가 아닌 수치 요구 사항과 비교하십시오. 이는 스텟 한도나 수정 없이 보장된 기본 값이 아닙니다.

<a name="entry-api-uo-dex-동작"></a>
### 동작

- 이 명령은 인수를 사용하지 않습니다. 위의 정확한 서명을 사용하세요.
- Player를 읽습니다.Dexterity Player가 존재하고 파괴되지 않은 경우; 그렇지 않으면 0. 존재하는 죽은 캐릭터는 제거된 개체가 아닙니다. 스텟은 HP, 마나, 체력으로 계산되지 않습니다.
- GetStr/GetInt/GetDex ObjID를 수락합니다. PlayerMobile 데이터는 self에서만 사용할 수 있습니다. 다른 serial - 0의 경우, 로드된 mobile의 경우에도 마찬가지입니다. 다른 사람의 특성은 대체되거나 추측되지 않습니다.
- Invoke는 스크립트로 대기를 취소하는 기능을 통해 게임 스트림에서 읽기를 수행합니다. 상태를 쿼리하지 않으며, 대상을 열지 않으며, 패킷을 보내지 않으며, 특성을 변경하지 않으며 지연을 추가하지 않습니다.
- 호출할 때마다 로컬 데이터를 새로 읽습니다. 변수는 스냅샷을 저장합니다. 개별 읽기는 다른 서버 업데이트를 받을 수 있습니다. 0이 아닌 결과는 연결을 테스트하지 않습니다. 0은 값일 수도 있고 데이터가 없을 수도 있습니다.
- C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요. `UO.Dex()`, `UO.Dexterity()`, `UO.GetDex()`, `UO.GetDexterity()`.

<a name="entry-api-uo-dex-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-dex-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Dex();
UO.Print("Dex: " + Convert.ToString(result));
```

<a name="entry-api-uo-dex-1-포인트-읽기-및-표시---직접-스크립트"></a>
#### 1. 포인트 읽기 및 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- value는 숫자 결과를 저장합니다. 변환합니다.ToString 잡지용으로 포맷합니다. 논쟁이나 캐릭터 행동이 없습니다.

```csharp
var value = UO.Dex();
UO.Print("Dexterity: " + Convert.ToString(value));
```

<a name="entry-api-uo-dex-2-두-이미지-비교---스크립트-기능"></a>
#### 2. 두 이미지 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- 별도의 1000 ms 전후; UO.Wait 예시에 추가되었습니다. Change=after-before는 양수, 0 또는 음수일 수 있습니다. 그 자체로는 모든 중간 업데이트와 월드 종료를 구분하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Dex();
    await Delay(1000);
    var after = UO.Dex();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-dex-3-완전한-요구사항-검증-기능---스크립트-클래스"></a>
#### 3. 완전한 요구사항 검증 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 최소=80는 클라이언트 제한이 아닌 요구 사항의 예입니다. AttributeAtLeast(최소)는 누락된 문자를 거부하고 특성을 한 번 읽고 bool를 반환합니다: true 또는 >= 최소인 경우 false. 논리적 의미는 특성 자체가 아닌 비교에 의해 부여됩니다.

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
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.Dex();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dex-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-dex-uodex--uodex"></a>
#### `UO.Dex()` — `UO.Dex()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-3#helper-370b10fb1e8f9df6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](KO-Runtime-Helpers-F#helper-f76f5f03e7989549): `bridge.Dexterity`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "dex": return new InjectionValue(bridge.Dexterity);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dexterity"></a>

[Українська](UO-Commands-06#entry-api-uo-dexterity) · [Русский](RU-UO-Commands-06#entry-api-uo-dexterity) · [English](EN-UO-Commands-04#entry-api-uo-dexterity) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dexterity) · [Français](FR-UO-Commands-05#entry-api-uo-dexterity) · [Italiano](IT-UO-Commands-05#entry-api-uo-dexterity) · [Español](ES-UO-Commands-05#entry-api-uo-dexterity) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-dexterity) · [日本語](JA-UO-Commands-05#entry-api-uo-dexterity) · [한국어](KO-UO-Commands-05#entry-api-uo-dexterity)

<a name="entry-api-uo-dexterity-uodexterity"></a>
## UO.Dexterity

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-dexterity-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Dexterity();
```

캐릭터의 현재 민첩성(Dexterity, DEX)을 읽어옵니다.

<a name="entry-api-uo-dexterity-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-dexterity-반환값"></a>
### 반환값

int — 클라이언트 모델의 현재 통계 포인트, 0..65535; 백분율, ID, 스킬, 잠금 모드 또는 bool가 아닙니다. 0는 누락/삭제된 문자 또는 접근할 수 없는 객체를 의미하기도 합니다. == true가 아닌 수치 요구 사항과 비교하십시오. 이는 스텟 한도나 수정 없이 보장된 기본 값이 아닙니다.

<a name="entry-api-uo-dexterity-동작"></a>
### 동작

- 이 명령은 인수를 사용하지 않습니다. 위의 정확한 서명을 사용하세요.
- Player를 읽습니다.Dexterity Player가 존재하고 파괴되지 않은 경우; 그렇지 않으면 0. 존재하는 죽은 캐릭터는 제거된 개체가 아닙니다. 스텟은 HP, 마나, 체력으로 계산되지 않습니다.
- GetStr/GetInt/GetDex ObjID를 수락합니다. PlayerMobile 데이터는 self에서만 사용할 수 있습니다. 다른 serial - 0의 경우, 로드된 mobile의 경우에도 마찬가지입니다. 다른 사람의 특성은 대체되거나 추측되지 않습니다.
- Invoke는 스크립트로 대기를 취소하는 기능을 통해 게임 스트림에서 읽기를 수행합니다. 상태를 쿼리하지 않으며, 대상을 열지 않으며, 패킷을 보내지 않으며, 특성을 변경하지 않으며 지연을 추가하지 않습니다.
- 호출할 때마다 로컬 데이터를 새로 읽습니다. 변수는 스냅샷을 저장합니다. 개별 읽기는 다른 서버 업데이트를 받을 수 있습니다. 0이 아닌 결과는 연결을 테스트하지 않습니다. 0은 값일 수도 있고 데이터가 없을 수도 있습니다.
- C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요. `UO.Dex()`, `UO.Dexterity()`, `UO.GetDex()`, `UO.GetDexterity()`.

<a name="entry-api-uo-dexterity-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-dexterity-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Dexterity();
UO.Print("Dexterity: " + Convert.ToString(result));
```

<a name="entry-api-uo-dexterity-1-포인트-읽기-및-표시---직접-스크립트"></a>
#### 1. 포인트 읽기 및 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- value는 숫자 결과를 저장합니다. 변환합니다.ToString 잡지용으로 포맷합니다. 논쟁이나 캐릭터 행동이 없습니다.

```csharp
var value = UO.Dexterity();
UO.Print("Dexterity: " + Convert.ToString(value));
```

<a name="entry-api-uo-dexterity-2-두-이미지-비교---스크립트-기능"></a>
#### 2. 두 이미지 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- 별도의 1000 ms 전후; UO.Wait 예시에 추가되었습니다. Change=after-before는 양수, 0 또는 음수일 수 있습니다. 그 자체로는 모든 중간 업데이트와 월드 종료를 구분하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Dexterity();
    await Delay(1000);
    var after = UO.Dexterity();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-dexterity-3-완전한-요구사항-검증-기능---스크립트-클래스"></a>
#### 3. 완전한 요구사항 검증 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 최소=80는 클라이언트 제한이 아닌 요구 사항의 예입니다. AttributeAtLeast(최소)는 누락된 문자를 거부하고 특성을 한 번 읽고 bool를 반환합니다: true 또는 >= 최소인 경우 false. 논리적 의미는 특성 자체가 아닌 비교에 의해 부여됩니다.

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
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.Dexterity();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dexterity-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-dexterity-uodexterity--uodexterity"></a>
#### `UO.Dexterity()` — `UO.Dexterity()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Dexterity]`](KO-Runtime-Helpers-1#helper-15de8bcbcf0cc470).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](KO-Runtime-Helpers-F#helper-f76f5f03e7989549): `bridge.Dexterity`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.Dexterity
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dir"></a>

<a name="entry-api-uo-dir-uodir"></a>
## UO.Dir

[Українська](UO-Topic-movement#uo-dir) · [Русский](RU-UO-Topic-movement#uo-dir) · [English](EN-UO-Topic-movement#uo-dir) · [Deutsch](DE-UO-Topic-movement#uo-dir) · [Français](FR-UO-Topic-movement#uo-dir) · [Italiano](IT-UO-Topic-movement#uo-dir) · [Español](ES-UO-Topic-movement#uo-dir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-dir) · [日本語](JA-UO-Topic-movement#uo-dir) · [한국어](KO-UO-Topic-movement#uo-dir)

<a name="entry-api-uo-dir-uo-dir-c-시그니처"></a>
<a name="entry-api-uo-dir-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Dir();
```

클라이언트 모델에서 캐릭터 방향을 읽습니다.

<a name="entry-api-uo-dir-uo-dir-매개변수"></a>
<a name="entry-api-uo-dir-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-dir-uo-dir-반환값"></a>
<a name="entry-api-uo-dir-반환값"></a>
### 반환값

int — 실행 비트가 없는 방향 mobile: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. 알 수 없는 경우 mobile는 북쪽을 의미하는 0를 반환합니다.

<a name="entry-api-uo-dir-uo-dir-동작"></a>
<a name="entry-api-uo-dir-동작"></a>
### 동작

- 이미 수신된 로컬 데이터를 읽습니다. 요청은 공개 상태가 아니며 서버가 업데이트를 보내도록 강제하지 않습니다. 사망, 맵 전환 또는 객체 삭제 후 두 호출 사이에 값이 변경될 수 있습니다.
- C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-dir-uo-dir-독립-실행-c-스크립트"></a>
<a name="entry-api-uo-dir-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-dir-uo-dir-간단한-예제"></a>
<a name="entry-api-uo-dir-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Dir();
UO.Print("Dir: " + Convert.ToString(result));
```

<a name="entry-api-uo-dir-uo-dir-1-캐릭터의-현재-값-표시---직접-스크립트"></a>
<a name="entry-api-uo-dir-1-캐릭터의-현재-값-표시---직접-스크립트"></a>
#### 1. 캐릭터의 현재 값 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없는 호출은 self를 참조합니다. 캐릭터의 방향은 값에 저장됩니다.
- Convert.ToString는 출력할 숫자를 변환하며 결과의 의미를 변경하지 않습니다.

```csharp
var value = UO.Dir();
UO.Print("Dir: " + Convert.ToString(value));
```

<a name="entry-api-uo-dir-uo-dir-2-응용-프로그램-유효성-검사에-값-사용---스크립트-기능"></a>
<a name="entry-api-uo-dir-2-응용-프로그램-유효성-검사에-값-사용---스크립트-기능"></a>
#### 2. 응용 프로그램 유효성 검사에 값 사용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 인수 없이 값을 한 번 읽습니다. 문자의 방향은 표시된 계산이나 조건에 사용됩니다.
- 숫자 임계값은 스크립트 조건의 예이며 새로운 클라이언트 제한이 아닙니다. 필드에는 위에 설명된 서버 단위 및 제한 사항이 저장됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Dir();
    if (Truth(value == 2))
    {
        UO.Print("Facing east");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dir-uo-dir-3-1초만에-변화를-지켜보세요---스크립트-클래스"></a>
<a name="entry-api-uo-dir-3-1초만에-변화를-지켜보세요---스크립트-클래스"></a>
#### 3. 1초만에 변화를 지켜보세요 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 인수가 없는 두 호출 모두 현재 값을 읽습니다. UO.Wait(1000)는 샷 사이에 밀리초 단위로 일시 중지를 제공합니다.
- 비교 변경: 문자 방향. 예는 세상의 어떤 것도 바꾸지 않으며 끝없이 기다리지도 않습니다. 이 초 내의 이벤트가 누락될 수 있습니다.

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
        var before = UO.Dir();
        await Delay(1000);
        var after = UO.Dir();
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
<a name="entry-api-uo-dir-uo-dir-명령-구현"></a>
<a name="entry-api-uo-dir-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-dir-uo-dir-uodir--uodir"></a>
<a name="entry-api-uo-dir-uodir--uodir"></a>
#### `UO.Dir()` — `UO.Dir()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Dir]`](KO-Runtime-Helpers-3#helper-313e2091bc968b14).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](KO-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetDir(bridge.Self)
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-dir-uo-direction"></a>


<a name="entry-api-uo-direction"></a>

<a name="entry-api-uo-direction-uodirection"></a>
## UO.Direction

[Українська](UO-Topic-movement#uo-direction) · [Русский](RU-UO-Topic-movement#uo-direction) · [English](EN-UO-Topic-movement#uo-direction) · [Deutsch](DE-UO-Topic-movement#uo-direction) · [Français](FR-UO-Topic-movement#uo-direction) · [Italiano](IT-UO-Topic-movement#uo-direction) · [Español](ES-UO-Topic-movement#uo-direction) · [繁體中文](ZH-TW-UO-Topic-movement#uo-direction) · [日本語](JA-UO-Topic-movement#uo-direction) · [한국어](KO-UO-Topic-movement#uo-direction)

<a name="entry-api-uo-direction-uo-direction-c-시그니처"></a>
<a name="entry-api-uo-direction-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Direction();
```

클라이언트 모델에서 캐릭터 방향을 읽습니다.

<a name="entry-api-uo-direction-uo-direction-매개변수"></a>
<a name="entry-api-uo-direction-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-direction-uo-direction-반환값"></a>
<a name="entry-api-uo-direction-반환값"></a>
### 반환값

int — 실행 비트가 없는 방향 mobile: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. 알 수 없는 경우 mobile는 북쪽을 의미하는 0를 반환합니다.

<a name="entry-api-uo-direction-uo-direction-동작"></a>
<a name="entry-api-uo-direction-동작"></a>
### 동작

- 이미 수신된 로컬 데이터를 읽습니다. 요청은 공개 상태가 아니며 서버가 업데이트를 보내도록 강제하지 않습니다. 사망, 맵 전환 또는 객체 삭제 후 두 호출 사이에 값이 변경될 수 있습니다.
- C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-direction-uo-direction-독립-실행-c-스크립트"></a>
<a name="entry-api-uo-direction-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-direction-uo-direction-간단한-예제"></a>
<a name="entry-api-uo-direction-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Direction();
UO.Print("Direction: " + Convert.ToString(result));
```

<a name="entry-api-uo-direction-uo-direction-1-캐릭터의-현재-값-표시---직접-스크립트"></a>
<a name="entry-api-uo-direction-1-캐릭터의-현재-값-표시---직접-스크립트"></a>
#### 1. 캐릭터의 현재 값 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없는 호출은 self를 참조합니다. 캐릭터의 방향은 값에 저장됩니다.
- Convert.ToString는 출력할 숫자를 변환하며 결과의 의미를 변경하지 않습니다.

```csharp
var value = UO.Direction();
UO.Print("Direction: " + Convert.ToString(value));
```

<a name="entry-api-uo-direction-uo-direction-2-응용-프로그램-유효성-검사에-값-사용---스크립트-기능"></a>
<a name="entry-api-uo-direction-2-응용-프로그램-유효성-검사에-값-사용---스크립트-기능"></a>
#### 2. 응용 프로그램 유효성 검사에 값 사용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 인수 없이 값을 한 번 읽습니다. 문자의 방향은 표시된 계산이나 조건에 사용됩니다.
- 숫자 임계값은 스크립트 조건의 예이며 새로운 클라이언트 제한이 아닙니다. 필드에는 위에 설명된 서버 단위 및 제한 사항이 저장됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Direction();
    if (Truth(value == 2))
    {
        UO.Print("Facing east");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-direction-uo-direction-3-1초만에-변화를-지켜보세요---스크립트-클래스"></a>
<a name="entry-api-uo-direction-3-1초만에-변화를-지켜보세요---스크립트-클래스"></a>
#### 3. 1초만에 변화를 지켜보세요 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 인수가 없는 두 호출 모두 현재 값을 읽습니다. UO.Wait(1000)는 샷 사이에 밀리초 단위로 일시 중지를 제공합니다.
- 비교 변경: 문자 방향. 예는 세상의 어떤 것도 바꾸지 않으며 끝없이 기다리지도 않습니다. 이 초 내의 이벤트가 누락될 수 있습니다.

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
        var before = UO.Direction();
        await Delay(1000);
        var after = UO.Direction();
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
<a name="entry-api-uo-direction-uo-direction-명령-구현"></a>
<a name="entry-api-uo-direction-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-direction-uo-direction-uodirection--uodirection"></a>
<a name="entry-api-uo-direction-uodirection--uodirection"></a>
#### `UO.Direction()` — `UO.Direction()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Direction]`](KO-Runtime-Helpers-2#helper-28f4310893d7bccc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](KO-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetDir(bridge.Self)
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---


<a name="entry-api-uo-disarm"></a>

[Українська](UO-Commands-06#entry-api-uo-disarm) · [Русский](RU-UO-Commands-06#entry-api-uo-disarm) · [English](EN-UO-Commands-05#entry-api-uo-disarm) · [Deutsch](DE-UO-Commands-05#entry-api-uo-disarm) · [Français](FR-UO-Commands-05#entry-api-uo-disarm) · [Italiano](IT-UO-Commands-05#entry-api-uo-disarm) · [Español](ES-UO-Commands-05#entry-api-uo-disarm) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-disarm) · [日本語](JA-UO-Commands-05#entry-api-uo-disarm) · [한국어](KO-UO-Commands-05#entry-api-uo-disarm)

<a name="entry-api-uo-disarm-uodisarm"></a>
## UO.Disarm

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-disarm-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Disarm();
```

손에서 무기와 방패를 제거합니다: 레이어 1 및 2. 의류에 영향을 미치지 않습니다.

<a name="entry-api-uo-disarm-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-disarm-반환값"></a>
### 반환값

숫자 플래그 int: 1 (조건 충족) - 로컬 작업 허용, 0 (조건 충족 안 됨) - 거부. 이는 서버 확인도 아니고 ID도 아니고, 수량도 아닙니다. 나중에 서버가 실패할 수 있습니다. 답변 후 실제 장비를 확인하세요.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-disarm-동작"></a>
### 동작

- 로드된 항목과 자유로운 손 드래그가 필요합니다. 제거할 때는 실제 배낭 self가 필요하며 예비 배낭 GrabBag은 사용되지 않습니다. 알 수 없거나 파손되었거나 부적합한 품목은 거부됩니다. 다른 사람의 항목은 UnequipItems를 통해 제거할 수 없습니다. 세트는 원자성 트랜잭션이 아닙니다.
- EquipItems/UnequipItems는 승인된 작업 이후 다음 요소 이전에 DressSpeed를 적용합니다. Disarm/Undress - 각 점유 레이어 다음. 출금은 캐리가 허용되는 경우 DropDelay를 추가로 존중합니다. 다른 런타임의 동일한 설정은 변경되지 않습니다. 가속은 서버 제한을 ​​무시하지 않습니다.
- 잘못된 호출 형식, 알 수 없는 레이어 이름 또는 숫자로 변환할 수 없는 값으로 인해 0 대신 스크립트 오류가 발생할 수 있습니다. 장비 스냅샷에는 이미 로드된 데이터만 포함됩니다. 어시스턴트에서는 ChangeAndConfirm 레이어=1가 오른손입니다. 또 다른 점은 실제 레이어를 전달하는 것입니다.
- 배열의 경우 1는 나열된 모든 작업이 허용됨을 의미합니다. 거부하는 경우 0가 반환됩니다. 나머지 요소는 계속 처리되며 롤백은 없습니다. 빈 배열은 아무런 작업 없이 1를 생성합니다. Disarm/Undress 필요한 레이어가 이미 비어 있는 경우에도 1를 제공합니다. 부분적인 실패는 0를 제공합니다.
- [UO.EquipItems](KO-UO-Commands-06#entry-api-uo-equipitems) · [UO.UnequipItems](KO-UO-Commands-26#entry-api-uo-unequipitems) · [UO.DressSpeed](KO-UO-Commands-05#entry-api-uo-dressspeed) · [UO.DropDelay](KO-UO-Commands-05#entry-api-uo-dropdelay) · [UO.ObjAtLayerEx](KO-UO-Commands-20#entry-api-uo-objatlayerex)

<a name="entry-api-uo-disarm-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-disarm-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Disarm();
UO.Print("Disarm: " + Convert.ToString(result));
```

<a name="entry-api-uo-disarm-1-disarm---하나의-선택된-항목-또는-레이어---직접-스크립트"></a>
#### 1. Disarm - 하나의 선택된 항목 또는 레이어 - 직접 스크립트

**매개변수와 실행 흐름:**

- 먼저, 게임에서 적절한 항목을 선택하세요: lasttarget - ID. Equip/WearItem 예에서 1 레이어에는 보조 무기가 필요합니다. Unequip(1)는 오른손을 제거합니다. Disarm/Undress 자체 고정 레이어를 사용하여 작동합니다. 거절 후에는 자동 재생이 되지 않습니다.

```csharp
return UO.Disarm();
```

<a name="entry-api-uo-disarm-2-disarm---두-개의-항목을-저장하고-id---스크립트-기능"></a>
#### 2. Disarm - 두 개의 항목을 저장하고 ID - 스크립트 기능

**매개변수와 실행 흐름:**

- 장착 방법에 있어서 0x0F5E는 검의 예시이고, 0x1B76는 방패의 예시입니다. FindType는 배낭에 로드된 항목 중에서 해당 항목을 찾고, ASC는 반환된 16진수-ID를 변환합니다. 제거하려면 현재 레이어를 읽어야 합니다. 필요한 항목을 사용할 수 없으면 스크립트가 종료됩니다. 배열은 두 개의 ID를 저장합니다. 각 항목은 완전히 전송됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var first = UO.ObjAtLayerEx(1, UO.Self());
    var second = UO.ObjAtLayerEx(2, UO.Self());
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    return UO.Disarm();
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-disarm-3-disarm---대기가-제한된-전체-기능---스크립트-클래스"></a>
#### 3. Disarm - 대기가 제한된 전체 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- ChangeAndConfirm는 명령을 한 번 실행합니다. 그런 다음 100ms의 일시 중지를 통해 최대 20회까지 실제 상태를 확인합니다. 1 - 검사 결과 예상 상태가 확인되었습니다. 0 - 실패 또는 만료된 대기입니다. 이는 새로운 내장 명령이 아닌 도우미의 결과입니다. 작업 자체를 호출하는 데에도 시간이 걸릴 수 있습니다.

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
        return ChangeAndConfirm();
        return null;
    }

    dynamic ChangeAndConfirm()
    {
        if (!(Truth(UO.Disarm())))
        {
            return 0;
        }

        dynamic[] layers = new dynamic[checked((int)(1) + 1)];
        layers[0] = 1;
        layers[1] = 2;
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            dynamic empty = true;
            for (int i = (int)(0); i <= ArrayLength(layers) - 1; i += (int)(1))
            {
                if (Truth(UO.ObjAtLayerEx(layers[i], UO.Self()) != 0))
                {
                    empty = false;
                }
            }

            if (Truth(empty))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-disarm-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-disarm-uodisarm--uodisarm"></a>
#### `UO.Disarm()` — `UO.Disarm()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Disarm`](KO-Runtime-Helpers-B#helper-b6fdeabdeb9dfb7a).
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](KO-Runtime-Helpers-6#helper-656f4979bb61a402): `Unequip(weaponLayers, "Weapons disarmed.")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Disarm()

            => Unequip(weaponLayers, "Weapons disarmed.");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dist"></a>

[Українська](UO-Commands-06#entry-api-uo-dist) · [Русский](RU-UO-Commands-06#entry-api-uo-dist) · [English](EN-UO-Commands-05#entry-api-uo-dist) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dist) · [Français](FR-UO-Commands-05#entry-api-uo-dist) · [Italiano](IT-UO-Commands-05#entry-api-uo-dist) · [Español](ES-UO-Commands-05#entry-api-uo-dist) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-dist) · [日本語](JA-UO-Commands-05#entry-api-uo-dist) · [한국어](KO-UO-Commands-05#entry-api-uo-dist)

<a name="entry-api-uo-dist-uodist"></a>
## UO.Dist

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-dist-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Dist(object? xfrom, object? yfrom, object? xto, object? yto);
```

두 월드 포인트 사이의 셀 거리(절대 차이 X 및 Y 중 가장 큰 값)를 계산합니다.

<a name="entry-api-uo-dist-매개변수"></a>
### 매개변수

- `xfrom` — 시작점의 X 좌표입니다.
- `yfrom` — 시작점의 Y 좌표입니다.
- `xto` — X 할당 좌표입니다.
- `yto` — Y 할당 좌표입니다.

<a name="entry-api-uo-dist-반환값"></a>
### 반환값

int — 셀 내 거리, 유효한 좌표의 경우 음수가 아닙니다. 0는 동일한 XY, 1 - 하나의 셀을 의미합니다. 이는 성공의 신호가 아니라 수량입니다. 별도의 비교 거리 <= 2는 bool true 또는 false를 반환합니다. 거리 자체는 int로 유지됩니다.

<a name="entry-api-uo-dist-동작"></a>
### 동작

- 좌표만 계산합니다. 배치 없음, 대기 없음, 지도 로드 없음, 장애물 확인 없음, Z 없음, 세계 지도 없음. 팀은 통과 가능한 경로를 찾지 않으며 목표 달성을 보장하지 않습니다. 점은 동일한 좌표계에 속해야 합니다. 장애물을 피하면 경로가 길어질 수 있습니다.
- 네 가지 매개변수가 모두 필요합니다. 문서화된 범위 0..65535의 세계 좌표 int를 보냅니다. object? 서명에 있는 항목의 ID가 아닌 범용 어댑터를 나타냅니다. 이 명령에는 기본값이 없으며 가슴 내부의 좌표, 다섯 번째 Z 및 하나의 개체로 과부하가 발생합니다.
- 공식: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). 점을 다시 정렬해도 결과는 동일합니다. 이것은 유클리드 거리도 아니고, 차이의 합도 아니고, 장애물을 돌 때의 걸음 수도 아닙니다.

<a name="entry-api-uo-dist-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-dist-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Dist(100, 100, 103, 104);
UO.Print("Dist: " + Convert.ToString(result));
```

<a name="entry-api-uo-dist-1-직접-계산---직접-스크립트"></a>
#### 1. 직접 계산 - 직접 스크립트

**매개변수와 실행 흐름:**

- (100,100)에서 (103,104)까지: 절대 차이는 3 및 4이며 최대 4입니다. 주요 수익은 int 4입니다.
- int — 셀 내 거리, 유효한 좌표의 경우 음수가 아닙니다. 0는 동일한 XY, 1 - 하나의 셀을 의미합니다. 이는 성공의 신호가 아니라 수량입니다. 별도의 비교 거리 <= 2는 bool true 또는 false를 반환합니다. 거리 자체는 int로 유지됩니다.
- 공식: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). 점을 다시 정렬해도 결과는 동일합니다. 이것은 유클리드 거리도 아니고, 차이의 합도 아니고, 장애물을 돌 때의 걸음 수도 아닙니다.

```csharp
return UO.Dist(100,100,103,104);
```

<a name="entry-api-uo-dist-2-결과를-올바르게-확인하는-것은-스크립트의-기능입니다"></a>
#### 2. 결과를 올바르게 확인하는 것은 스크립트의 기능입니다.

**매개변수와 실행 흐름:**

- (100,100)에서 (101,99)까지의 거리는 1입니다. 거리<=2를 별도로 비교하면 true=1가 됩니다. Main은 "1:1"를 반환합니다. 첫 번째 단위는 거리이고 두 번째 단위는 비교의 논리적 결과입니다.
- int — 셀 내 거리, 유효한 좌표의 경우 음수가 아닙니다. 0는 동일한 XY, 1 - 하나의 셀을 의미합니다. 이는 성공의 신호가 아니라 수량입니다. 별도의 비교 거리 <= 2는 bool true 또는 false를 반환합니다. 거리 자체는 int로 유지됩니다.
- 공식: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). 점을 다시 정렬해도 결과는 동일합니다. 이것은 유클리드 거리도 아니고, 차이의 합도 아니고, 장애물을 돌 때의 걸음 수도 아닙니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var distance = UO.Dist(100, 100, 101, 99);
    var close = distance <= 2;
    return Convert.ToString(distance) + ":" + Convert.ToString(close);
    return null;
}
```

<a name="entry-api-uo-dist-3-전체-스크립트-구문-분석---스크립트-클래스"></a>
#### 3. 전체 스크립트 구문 분석 - 스크립트 클래스

**매개변수와 실행 흐름:**

- UO.Dist는 4를 반환합니다. RebuildTileDistance는 Abs를 통해 차이를 계산하고 비교한 후 더 큰 값을 반환하며 4도 마찬가지입니다. 메인은 "4:4"를 반환합니다. 보조자는 예제에 완전히 표시되며 다른 엔진 명령이 아닙니다.
- int — 셀 내 거리, 유효한 좌표의 경우 음수가 아닙니다. 0는 동일한 XY, 1 - 하나의 셀을 의미합니다. 이는 성공의 신호가 아니라 수량입니다. 별도의 비교 거리 <= 2는 bool true 또는 false를 반환합니다. 거리 자체는 int로 유지됩니다.
- 공식: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). 점을 다시 정렬해도 결과는 동일합니다. 이것은 유클리드 거리도 아니고, 차이의 합도 아니고, 장애물을 돌 때의 걸음 수도 아닙니다.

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
        var actual = UO.Dist(100, 100, 103, 104);
        var rebuilt = RebuildTileDistance(100, 100, 103, 104);
        return Convert.ToString(actual) + ":" + Convert.ToString(rebuilt);
        return null;
    }

    dynamic RebuildTileDistance(dynamic Xfrom, dynamic Yfrom, dynamic Xto, dynamic Yto)
    {
        var dx = Math.Abs(Xto - Xfrom);
        var dy = Math.Abs(Yto - Yfrom);
        if (Truth(dx > dy))
        {
            return dx;
        }

        return dy;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dist-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-dist-uodistxfrom-yfrom-xto-yto--uodistanyanyanyany"></a>
#### `UO.Dist(xfrom, yfrom, xto, yto)` — `UO.Dist(Any,Any,Any,Any)`

**매개변수:** `xfrom` (Any), `yfrom` (Any), `xto` (Any), `yto` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-6#helper-65b6dee44d64cb21).
- [`InjectionScript.Runtime.InjectionApiUO.GetDistance`](KO-Runtime-Helpers-8#helper-8ed60f2ac11541bb): `GetDistance(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](KO-Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(Arg(0))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "dist": return new InjectionValue(arguments.Length >= 4

                    ? GetDistance(Arg(0), Arg(1), Arg(2), Arg(3))

                    : bridge.GetDistance(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-drag"></a>

[Українська](UO-Commands-06#entry-api-uo-drag) · [Русский](RU-UO-Commands-06#entry-api-uo-drag) · [English](EN-UO-Commands-05#entry-api-uo-drag) · [Deutsch](DE-UO-Commands-05#entry-api-uo-drag) · [Français](FR-UO-Commands-05#entry-api-uo-drag) · [Italiano](IT-UO-Commands-05#entry-api-uo-drag) · [Español](ES-UO-Commands-05#entry-api-uo-drag) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-drag) · [日本語](JA-UO-Commands-05#entry-api-uo-drag) · [한국어](KO-UO-Commands-05#entry-api-uo-drag)

<a name="entry-api-uo-drag-uodrag"></a>
## UO.Drag

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-drag-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Drag(object? id);
int UO.Drag(object? id, object? amount);
int UO.Drag(object? id, object? amount, object? timeout);
void UO.Drag(object? fromX, object? fromY, object? toX, object? toY);
```

특정 항목을 커서로 올립니다. 별도의 4개 인수 형식은 Windows 창에서 마우스를 드래그합니다.

<a name="entry-api-uo-drag-매개변수"></a>
### 매개변수

- `id` — 특정 항목/문자의 일련번호: 숫자, 16진수/10진수 문자열, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus 또는 저장된 이름 AddObject. 이것은 type이 아닙니다. 개체를 로드해야 합니다. 작업 전에 Exists를 확인하세요.
- `amount` — 한 스택 안에 있는 단위 수입니다. 0 또는 음수 값은 전체 스택을 의미합니다. 긍정적인 것은 사용 가능한 수량에 의해 제한됩니다. MassMove를 제한하는 것은 스택 수가 아닙니다. 없으면 0와 같습니다.
- `timeout` - 선택적인 세 번째 인수: 지정된 밀리초 수까지 관찰 가능 Picking을 기다립니다. 기본값은 0입니다. 음수 값은 0와 같습니다.
- `fromX` - 4개의 int 형식만 해당: 클라이언트 창 픽셀에서 마우스의 초기 X.
- `fromY` — 클라이언트 창 픽셀에 있는 마우스의 초기 Y입니다.
- `toX` — 마우스의 끝 X(픽셀 단위)입니다.
- `toY` — 마우스의 끝 Y(픽셀 단위)입니다.

<a name="entry-api-uo-drag-반환값"></a>
### 반환값

1..3 인수 int: 1 — 클라이언트가 리프트 요청을 수락했습니다(시간 초과>0 사용 중인 커서도 관찰됨). 0 - 리프트가 거부되었거나 시간 초과가 만료되었습니다. 4개의 인수 사용 null: 반환 값이 없습니다. ID 아이템이 아닙니다.

<a name="entry-api-uo-drag-동작"></a>
### 동작

- 게임 전송의 경우 선호되는 형식은 id[,amount[,timeout]] 뒤에 DropItem 또는 단일 MoveItem이 오는 형식입니다.
- fromX/fromY/toX/toY 형식은 Windows 마우스 이벤트(이동, 누르기, 이동, 놓기)를 사용합니다. 서버 확인이 없으며 창의 실제 내용/초점에 따라 달라집니다.
- 사용 중인 커서는 대상으로의 성공적인 전송과 같지 않습니다. 캡처와 릴리스는 별도의 작업입니다.

<a name="entry-api-uo-drag-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-drag-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Drag("lasttarget");
UO.Print("Drag: " + Convert.ToString(result));
```

<a name="entry-api-uo-drag-1-전체-스택을-집어-배낭에-넣습니다---직접-스크립트"></a>
#### 1. 전체 스택을 집어 배낭에 넣습니다 - 직접 스크립트

**매개변수와 실행 흐름:**

- 전리품 - serial부터 AddObject까지. amount=0는 전체 스택을 의미합니다. -1/-1 검프의 자동 위치를 설정합니다.
- DropItem는 동일한 런타임 캡처를 완료합니다. 하나는 서버의 확인이 아니라 요청이 전송되었음을 의미합니다.

```csharp
if (Truth(UO.Drag("loot", 0)))
{
    var dropped = UO.DropItem("backpack", -1, -1, 0);
    UO.Print("Drop request: " + Convert.ToString(dropped));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-drag-2-제한된-대기로-스택에-참여---스크립트-기능"></a>
#### 2. 제한된 대기로 스택에 참여 - 스크립트 기능

**매개변수와 실행 흐름:**

- amount=10 — 한 스택의 최대 10개 단위; 시간 초과=500ms.
- 44/55 - 지도가 아닌 배낭 내부의 좌표입니다. 항목을 가져올 수 없으면 DropItem가 호출되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Drag("loot", 10, 500)))
    {
        var dropped = UO.DropItem("backpack", 44, 55, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-drag-3-그립-전-바쁜-손-확인---스크립트-수업"></a>
#### 3. 그립 전 바쁜 손 확인 - 스크립트 수업

**매개변수와 실행 흐름:**

- 하나의 인수 Drag는 전체 스택을 의미하며 시간 초과=0입니다.
- Picking 클라이언트의 공유 커서를 확인합니다. 동시에 두 개의 독립적인 마이그레이션을 실행하지 마십시오.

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
        if (Truth(UO.Picking() == 0))
        {
            if (Truth(UO.Drag("loot")))
            {
                var dropped = UO.DropItem("backpack", -1, -1, 0);
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-drag-4-4개의-마우스-좌표---직접-스크립트"></a>
#### 4. 4개의 마우스 좌표 - 직접 스크립트

**매개변수와 실행 흐름:**

- 창 픽셀은 시작(100,120), 끝(260,180)입니다. serial, 금액 또는 시간 초과가 없습니다.
- 원하는 요소가 이 위치에 있을 때만 사용하십시오. 객체의 경우 serial로 주소를 지정하는 것이 더 안정적입니다.

```csharp
UO.Drag(100, 120, 260, 180);
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-drag-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-drag-uodragid--uodragany"></a>
#### `UO.Drag(id)` — `UO.Drag(Any)`

**매개변수:** `id` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](KO-Runtime-Helpers-0#helper-0022a330bcac4c5c).
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](KO-Runtime-Helpers-F#helper-f319dd5066d7e4f9): `Drag(id, InjectionValue.Zero, InjectionValue.Zero)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Drag(InjectionValue id) => Drag(id, InjectionValue.Zero, InjectionValue.Zero);
```

<a name="entry-api-uo-drag-uodragid-amount--uodraganyany"></a>
#### `UO.Drag(id, amount)` — `UO.Drag(Any,Any)`

**매개변수:** `id` (Any), `amount` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](KO-Runtime-Helpers-5#helper-550a8aec63d29d04).
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](KO-Runtime-Helpers-F#helper-f319dd5066d7e4f9): `Drag(id, amount, InjectionValue.Zero)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Drag(InjectionValue id, InjectionValue amount) => Drag(id, amount, InjectionValue.Zero);
```

<a name="entry-api-uo-drag-uodragid-amount-timeout--uodraganyanyany"></a>
#### `UO.Drag(id, amount, timeout)` — `UO.Drag(Any,Any,Any)`

**매개변수:** `id` (Any), `amount` (Any), `timeout` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](KO-Runtime-Helpers-F#helper-f319dd5066d7e4f9).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(amount)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DragItem`](KO-Runtime-Helpers-A#helper-a70cca2f6104a730): `bridge.DragItem(serial, requestedAmount)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Picking`](KO-Runtime-Helpers-A#helper-a3ba5525b22895dd): `bridge.Picking()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](KO-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(10)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"UO.Drag: item pickup was not observable within {timeoutMs} ms.")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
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

<a name="entry-api-uo-drag-uodragfromx-fromy-tox-toy--uodragintegerintegerintegerinteger"></a>
#### `UO.Drag(fromX, fromY, toX, toY)` — `UO.Drag(Integer,Integer,Integer,Integer)`

**매개변수:** `fromX` (Integer), `fromY` (Integer), `toX` (Integer), `toY` (Integer)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](KO-Runtime-Helpers-1#helper-17fa6cdb215a19e2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Drag`](KO-Runtime-Helpers-A#helper-ae6f7f3f0ae62883): `bridge.Drag(fromX, fromY, toX, toY)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void Drag(int fromX, int fromY, int toX, int toY) => bridge.Drag(fromX, fromY, toX, toY);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dragitem"></a>

[Українська](UO-Commands-06#entry-api-uo-dragitem) · [Русский](RU-UO-Commands-06#entry-api-uo-dragitem) · [English](EN-UO-Commands-05#entry-api-uo-dragitem) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dragitem) · [Français](FR-UO-Commands-05#entry-api-uo-dragitem) · [Italiano](IT-UO-Commands-05#entry-api-uo-dragitem) · [Español](ES-UO-Commands-05#entry-api-uo-dragitem) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dragitem) · [日本語](JA-UO-Commands-05#entry-api-uo-dragitem) · [한국어](KO-UO-Commands-05#entry-api-uo-dragitem)

<a name="entry-api-uo-dragitem-uodragitem"></a>
## UO.DragItem

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-dragitem-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.DragItem(object? objID, object? count);
```

특정 항목을 선택하고 이번 런타임 동안 DropItem 동안 기억합니다.

<a name="entry-api-uo-dragitem-매개변수"></a>
### 매개변수

- `objID` — 특정 항목/문자의 일련번호: 숫자, 16진수/10진수 문자열, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus 또는 저장된 이름 AddObject. 이것은 type이 아닙니다. 개체를 로드해야 합니다. 작업 전에 Exists를 확인하세요.
- `count` — 한 스택 안에 있는 단위 수입니다. 0 또는 음수 값은 전체 스택을 의미합니다. 긍정적인 것은 사용 가능한 수량에 의해 제한됩니다. MassMove를 제한하는 것은 스택 수가 아닙니다.

<a name="entry-api-uo-dragitem-반환값"></a>
### 반환값

int 1 — 클라이언트가 상승을 수락했습니다. 0 - 항목을 찾을 수 없거나 PickUp 거부되었습니다. 호환성 메타데이터 object? 임의의 결과 유형을 의미하지는 않습니다. 이것은 serial가 아닙니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-dragitem-동작"></a>
### 동작

- 두 인수가 모두 필요합니다. 확인을 기다리는 내장 기능은 없습니다. Drag(id,amount,timeout) 형식은 로컬 Picking에 대한 대기 시간을 추가합니다.
- 성공적인 캡처 후 작업 DropItem을 완료하세요. 마우스로 수동으로 선택한 항목은 이 런타임의 DragItem 메모리를 설정하지 않습니다.

<a name="entry-api-uo-dragitem-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-dragitem-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.DragItem("lasttarget", 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-dragitem-1-전체-스택-올리기---직접-스크립트"></a>
#### 1. 전체 스택 올리기 - 직접 스크립트

**매개변수와 실행 흐름:**

- ObjID=loot via AddObject, Count=0는 전체 스택입니다.
- 두 번째 팀은 동일한 주운 아이템을 떨어뜨립니다.

```csharp
if (Truth(UO.DragItem("loot", 0)))
{
    var ok = UO.DropItem("backpack", -1, -1, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dragitem-2-다섯-유닛-키우기---스크립트-기능"></a>
#### 2. 다섯 유닛 키우기 - 스크립트 기능

**매개변수와 실행 흐름:**

- ObjID를 serial로 바꾸세요. Count=5는 동일한 스택의 단위를 나타냅니다.
- 위치 44/55는 백팩 검프 내부입니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.DragItem(0x40001234, 5)))
    {
        var ok = UO.DropItem("backpack", 44, 55, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dragitem-3-실패한-캡처-표시---스크립트-클래스"></a>
#### 3. 실패한 캡처 표시 - 스크립트 클래스

**매개변수와 실행 흐름:**

- picked — int 1/0.
- 캡처가 실패한 후에는 DropItem를 호출하지 마세요. 커서가 다른 활동에 속할 수 있습니다.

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
        var picked = UO.DragItem("loot", 0);
        if (Truth(picked == 0))
        {
            UO.Print("Item was not picked up");
        }
        else
        {
            var ok = UO.DropItem("backpack", -1, -1, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dragitem-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-dragitem-uodragitemobjid-count--uodragitemanyany"></a>
#### `UO.DragItem(objID, count)` — `UO.DragItem(Any,Any)`

**매개변수:** `objID` (Any), `count` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-3#helper-302da9162eb9d8ad).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DragItem`](KO-Runtime-Helpers-A#helper-a70cca2f6104a730): `bridge.DragItem(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "dragitem": return new InjectionValue(bridge.DragItem(Arg(0), Arg(1)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dress"></a>

[Українська](UO-Commands-06#entry-api-uo-dress) · [Русский](RU-UO-Commands-06#entry-api-uo-dress) · [English](EN-UO-Commands-05#entry-api-uo-dress) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dress) · [Français](FR-UO-Commands-05#entry-api-uo-dress) · [Italiano](IT-UO-Commands-05#entry-api-uo-dress) · [Español](ES-UO-Commands-05#entry-api-uo-dress) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dress) · [日本語](JA-UO-Commands-05#entry-api-uo-dress) · [한국어](KO-UO-Commands-05#entry-api-uo-dress)

<a name="entry-api-uo-dress-uodress"></a>
## UO.Dress

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-dress-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Dress(object? name);
```

이전에 저장한 이름의 의류 세트를 복원합니다.

<a name="entry-api-uo-dress-매개변수"></a>
### 매개변수

- `name` — "travel" 또는 "battle"과 같은 세트의 문자열 이름입니다. 이름은 대소문자를 구분합니다. 의류와 무기 세트는 별도로 저장됩니다. 둘 다에 동일한 이름이 허용됩니다. 이것은 ID 사물이나 파일 이름이 아닙니다. SetDress만 이름이 없는 것을 허용합니다. 그런 다음 DressSavedSet/EquipDressSet에 대해 별도의 세트가 기록됩니다.

<a name="entry-api-uo-dress-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 결과를 할당하거나 true와 비교하지 마세요. 저장하고 삭제하면 장비가 변경되는 것이 아니라 항목이 변경됩니다.

<a name="entry-api-uo-dress-동작"></a>
### 동작

- 의류: 레이어드 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. 무기: 1 및 2만 해당. 머리카락, 수염, 배낭, 동물, 은행은 이 세트에 포함되지 않습니다.
- 이미 로드된 특정 serial 항목은 자체 레이어에 기록됩니다. 동일한 이름을 다시 저장하면 항목이 대체됩니다. 빈 레이어도 의미가 있습니다. 복원되면 해당 점유 레이어가 자체 백팩으로 해제됩니다. 따라서 저장된 완전히 비어 있는 세트는 해당 레이어에서 항목을 제거합니다.
- 세트는 런타임 상태로 저장됩니다. 호출 자체는 파일을 생성하지 않으며 세트가 다른 프로필이나 새 런타임으로 전송된다는 것을 보장하지 않습니다. 먼저 원하는 세트를 사용된 상태로 저장합니다. 클라이언트의 일반 상태를 로드/저장하는 것은 별도의 메커니즘입니다.
- 현재와 ​​저장된 ID 사이의 정확한 일치는 다시 사용되거나 발생하지 않고 건너뜁니다. 누락된 항목은 유사한 type로 대체되지 않습니다. 한 작업이 실패해도 성공한 작업이 취소되지 않으며 다른 작업의 시도를 방해하지 않습니다. 자동 롤백은 없습니다. 연결과 로드된 내용이 필요합니다. 제거하면 실제 배낭이 사용됩니다.
- UO.Set("equipfordress", 0)는 아이템 사용 요청을 선택합니다(초기 모드). 0이 아닌 값 - 픽업/장착. 두 모드 모두에서 원하는 웨어러블 레이어를 확인합니다. 이미 착용한 아이템은 반복 사용으로 전환할 수 없습니다. DressSpeed은 요청 수락 이후 유효하며, 철회는 DropDelay를 추가로 존중합니다.
- Dress 및 Arm는 실패 시에도 void를 반환합니다. 요청이 수락되었다는 메시지는 서버의 확인을 의미하지 않습니다. 착용에 따라 계속 진행하려면 기대치가 제한된 실제 레이어를 확인하세요.
- [UO.SetDress](KO-UO-Commands-23#entry-api-uo-setdress) · [UO.Dress](KO-UO-Commands-05#entry-api-uo-dress) · [UO.DressSavedSet](KO-UO-Commands-05#entry-api-uo-dresssavedset) · [UO.SetArm](KO-UO-Commands-23#entry-api-uo-setarm) · [UO.Arm](KO-UO-Commands-01#entry-api-uo-arm) · [UO.DressSpeed](KO-UO-Commands-05#entry-api-uo-dressspeed)

<a name="entry-api-uo-dress-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-dress-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.Dress");
UO.Dress("travel");
```

<a name="entry-api-uo-dress-1-직접-사용---직접-스크립트"></a>
#### 1. 직접 사용 - 직접 스크립트

**매개변수와 실행 흐름:**

- 필수 세트는 동일한 런타임 상태에서 이전에 저장되어야 합니다. 각 복원 직전에 SetDress/SetArm를 호출하지 마세요. 이렇게 하면 현재 항목으로 대상을 덮어쓰게 됩니다.

```csharp
UO.Dress("travel");
```

<a name="entry-api-uo-dress-2-이름-및-쿼리-모드---스크립트-기능"></a>
#### 2. 이름 및 쿼리 모드 - 스크립트 기능

**매개변수와 실행 흐름:**

- 0이 아닌 장비는 픽업/장비를 선택합니다. 350 — 밀리초 DressSpeed. 이러한 설정은 예제 이후 런타임에도 유지됩니다. 제거 및 착용은 서버에서 결정됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Set("equipfordress", 1);
    UO.DressSpeed(350);
    UO.Dress("travel");
    return null;
}
```

<a name="entry-api-uo-dress-3-완전한-도우미-스크립트---스크립트-클래스"></a>
#### 3. 완전한 도우미 스크립트 - 스크립트 클래스

**매개변수와 실행 흐름:**

- lasttarget — ID 이전에 저장된 세트에 포함되어야 하는 항목입니다. 컨트롤 레이어 3는 신발을 의미하고, 1는 오른손을 의미합니다. AwaitSlot는 100 ms 일시 중지를 통해 최대 20 검사를 수행하고 명령을 반복하지 않습니다. 이는 전체 세트가 아닌 선택한 항목만 확인합니다.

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
        var expected = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(expected == 0))
        {
            return 0;
        }

        UO.Dress("travel");
        return AwaitSlot(3, expected);
        return null;
    }

    dynamic AwaitSlot(dynamic layer, dynamic expected)
    {
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == expected))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dress-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-dress-uodressname--uodressstring"></a>
#### `UO.Dress(name)` — `UO.Dress(String)`

**매개변수:** `name` (String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Dress`](KO-Runtime-Helpers-B#helper-b3be775c9379309e).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](KO-Runtime-Helpers-2#helper-22a9a43fecdb5dc9): `Equip(name, dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void Dress(string name)

            => Equip(name, dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dresssavedset"></a>

[Українська](UO-Commands-06#entry-api-uo-dresssavedset) · [Русский](RU-UO-Commands-06#entry-api-uo-dresssavedset) · [English](EN-UO-Commands-05#entry-api-uo-dresssavedset) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dresssavedset) · [Français](FR-UO-Commands-05#entry-api-uo-dresssavedset) · [Italiano](IT-UO-Commands-05#entry-api-uo-dresssavedset) · [Español](ES-UO-Commands-05#entry-api-uo-dresssavedset) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dresssavedset) · [日本語](JA-UO-Commands-06#entry-api-uo-dresssavedset) · [한국어](KO-UO-Commands-05#entry-api-uo-dresssavedset)

<a name="entry-api-uo-dresssavedset-uodresssavedset"></a>
## UO.DressSavedSet

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-dresssavedset-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.DressSavedSet();
```

이름 없이 UO.SetDress()를 호출하여 저장한 옷 세트를 복원합니다.

<a name="entry-api-uo-dresssavedset-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-dresssavedset-반환값"></a>
### 반환값

실제로 숫자 플래그 int: 1 (조건 충족) - 필요한 모든 요청이 로컬에서 승인되었거나 필요한 레이어가 이미 일치했습니다. 0 (조건이 충족되지 않음) - 전화 걸기, 연결 없음 또는 하나 이상의 요청이 거부되었습니다. 등록 object? 이것을 허용합니다 int. 이는 ID, 착용 아이템 개수, 서버 확인이 아닙니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-dresssavedset-동작"></a>
### 동작

- 의류: 레이어드 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. 무기: 1 및 2만 해당. 머리카락, 수염, 배낭, 동물, 은행은 이 세트에 포함되지 않습니다.
- 이미 로드된 특정 serial 항목은 자체 레이어에 기록됩니다. 동일한 이름을 다시 저장하면 항목이 대체됩니다. 빈 레이어도 의미가 있습니다. 복원되면 해당 점유 레이어가 자체 백팩으로 해제됩니다. 따라서 저장된 완전히 비어 있는 세트는 해당 레이어에서 항목을 제거합니다.
- 세트는 런타임 상태로 저장됩니다. 호출 자체는 파일을 생성하지 않으며 세트가 다른 프로필이나 새 런타임으로 전송된다는 것을 보장하지 않습니다. 먼저 원하는 세트를 사용된 상태로 저장합니다. 클라이언트의 일반 상태를 로드/저장하는 것은 별도의 메커니즘입니다.
- 현재와 ​​저장된 ID 사이의 정확한 일치는 다시 사용되거나 발생하지 않고 건너뜁니다. 누락된 항목은 유사한 type로 대체되지 않습니다. 한 작업이 실패해도 성공한 작업이 취소되지 않으며 다른 작업의 시도를 방해하지 않습니다. 자동 롤백은 없습니다. 연결과 로드된 내용이 필요합니다. 제거하면 실제 배낭이 사용됩니다.
- UO.Set("equipfordress", 0)는 아이템 사용 요청을 선택합니다(초기 모드). 0이 아닌 값 - 픽업/장착. 두 모드 모두에서 원하는 웨어러블 레이어를 확인합니다. 이미 착용한 아이템은 반복 사용으로 전환할 수 없습니다. DressSpeed은 요청 수락 이후 유효하며, 철회는 DropDelay를 추가로 존중합니다.
- Dress 및 Arm는 실패 시에도 null를 반환합니다. 요청이 수락되었다는 메시지는 서버의 확인을 의미하지 않습니다. 착용에 따라 계속 진행하려면 기대치가 제한된 실제 레이어를 확인하세요.
- [UO.SetDress](KO-UO-Commands-23#entry-api-uo-setdress) · [UO.Dress](KO-UO-Commands-05#entry-api-uo-dress) · [UO.DressSavedSet](KO-UO-Commands-05#entry-api-uo-dresssavedset) · [UO.SetArm](KO-UO-Commands-23#entry-api-uo-setarm) · [UO.Arm](KO-UO-Commands-01#entry-api-uo-arm) · [UO.DressSpeed](KO-UO-Commands-05#entry-api-uo-dressspeed)

<a name="entry-api-uo-dresssavedset-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-dresssavedset-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.DressSavedSet();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-dresssavedset-1-직접-사용---직접-스크립트"></a>
#### 1. 직접 사용 - 직접 스크립트

**매개변수와 실행 흐름:**

- 필수 세트는 동일한 런타임 상태에서 이전에 저장되어야 합니다. 각 복원 직전에 SetDress/SetArm를 호출하지 마세요. 이렇게 하면 현재 항목으로 대상을 덮어쓰게 됩니다.

```csharp
return UO.DressSavedSet();
```

<a name="entry-api-uo-dresssavedset-2-이름-및-쿼리-모드---스크립트-기능"></a>
#### 2. 이름 및 쿼리 모드 - 스크립트 기능

**매개변수와 실행 흐름:**

- 0이 아닌 장비는 픽업/장비를 선택합니다. 350 — 밀리초 DressSpeed. 이러한 설정은 예제 이후 런타임에도 유지됩니다. 제거 및 착용은 서버에서 결정됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Set("equipfordress", 1);
    UO.DressSpeed(350);
    return UO.DressSavedSet();
    return null;
}
```

<a name="entry-api-uo-dresssavedset-3-완전한-도우미-스크립트---스크립트-클래스"></a>
#### 3. 완전한 도우미 스크립트 - 스크립트 클래스

**매개변수와 실행 흐름:**

- lasttarget — ID 이전에 저장된 세트에 포함되어야 하는 항목입니다. 컨트롤 레이어 3는 신발을 의미하고, 1는 오른손을 의미합니다. AwaitSlot는 100 ms 일시 중지를 통해 최대 20 검사를 수행하고 명령을 반복하지 않습니다. 이는 전체 세트가 아닌 선택한 항목만 확인합니다.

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
        var expected = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(expected == 0))
        {
            return 0;
        }

        if (!(Truth(UO.DressSavedSet())))
        {
            return 0;
        }

        return AwaitSlot(3, expected);
        return null;
    }

    dynamic AwaitSlot(dynamic layer, dynamic expected)
    {
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == expected))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dresssavedset-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-dresssavedset-uodresssavedset--uodresssavedset"></a>
#### `UO.DressSavedSet()` — `UO.DressSavedSet()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-5#helper-574baa3a98f5d093).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](KO-Runtime-Helpers-2#helper-22a9a43fecdb5dc9): `Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "dresssavedset":

                case "equipdressset": return new InjectionValue(Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress."));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dressspeed"></a>

[Українська](UO-Commands-06#entry-api-uo-dressspeed) · [Русский](RU-UO-Commands-06#entry-api-uo-dressspeed) · [English](EN-UO-Commands-05#entry-api-uo-dressspeed) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dressspeed) · [Français](FR-UO-Commands-05#entry-api-uo-dressspeed) · [Italiano](IT-UO-Commands-05#entry-api-uo-dressspeed) · [Español](ES-UO-Commands-05#entry-api-uo-dressspeed) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dressspeed) · [日本語](JA-UO-Commands-06#entry-api-uo-dressspeed) · [한국어](KO-UO-Commands-05#entry-api-uo-dressspeed)

<a name="entry-api-uo-dressspeed-uodressspeed"></a>
## UO.DressSpeed

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-dressspeed-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.DressSpeed();
dynamic UO.DressSpeed(object? value);
```

현재 런타임에서 옷 입기/벗기 작업 사이의 일시 중지를 읽거나 설정합니다. 서버 규칙에 대해 일련의 작업을 너무 빨리 보내는 것을 방지하는 데 도움이 됩니다.

<a name="entry-api-uo-dressspeed-매개변수"></a>
### 매개변수

- `value` - 선택적인 밀리초입니다. 논쟁 없이 - 읽기; 인수를 사용하면 값이 10..10000로 제한됩니다. 지연이 아직 설정되지 않은 경우 런타임의 초기 값은 0일 수 있습니다. 이 명령을 사용하여 0를 쓸 수 없습니다.

<a name="entry-api-uo-dressspeed-반환값"></a>
### 반환값

인수 없음: int, 현재 밀리초. 인수 포함: null, 반환 값 없음; 그런 다음 UO.DressSpeed()를 별도로 읽으십시오. 이것은 bool가 아닙니다.

<a name="entry-api-uo-dressspeed-동작"></a>
### 동작

- EquipItems/UnequipItems는 승인된 작업 이후 다음 요소 이전에 DressSpeed를 적용합니다. Disarm/Undress - 각 점유 레이어 다음. 출금은 캐리가 허용되는 경우 DropDelay를 추가로 존중합니다. 다른 런타임의 동일한 설정은 변경되지 않습니다. 가속은 서버 제한을 ​​무시하지 않습니다.
- [UO.EquipItems](KO-UO-Commands-06#entry-api-uo-equipitems) · [UO.UnequipItems](KO-UO-Commands-26#entry-api-uo-unequipitems) · [UO.DressSpeed](KO-UO-Commands-05#entry-api-uo-dressspeed) · [UO.DropDelay](KO-UO-Commands-05#entry-api-uo-dropdelay) · [UO.ObjAtLayerEx](KO-UO-Commands-20#entry-api-uo-objatlayerex)

<a name="entry-api-uo-dressspeed-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-dressspeed-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.DressSpeed();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-dressspeed-1-dressspeed---1---직접-스크립트"></a>
#### 1. DressSpeed - 1 - 직접 스크립트

**매개변수와 실행 흐름:**

- 현재 일시 정지를 읽고 다음 세트의 최소값을 선택하십시오. 0는 아직 설정되지 않은 지연을 의미합니다.

```csharp
var delay = UO.DressSpeed();
if (Truth(delay < 350))
{
    UO.DressSpeed(350);
}
return UO.DressSpeed();

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dressspeed-2-dressspeed--2--스크립트-기능"></a>
#### 2. DressSpeed — 2 — 스크립트 기능

**매개변수와 실행 흐름:**

- 350 ms 로 설정하고 저장된 값을 별도로 확인합니다. setter의 결과를 변수에 할당할 수 없습니다. setter는 단위를 반환합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.DressSpeed(350);
    return UO.DressSpeed();
    return null;
}
```

<a name="entry-api-uo-dressspeed-3-dressspeed---3---시나리오-수업"></a>
#### 3. DressSpeed - 3 - 시나리오 수업

**매개변수와 실행 흐름:**

- ConfigureDressDelay는 스크립트 설정을 수락합니다. 15000는 10000ms로 제한됩니다. 도우미는 실제 저장된 밀리초를 반환합니다.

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
        return ConfigureDressDelay(15000);
        return null;
    }

    dynamic ConfigureDressDelay(dynamic requested)
    {
        UO.DressSpeed(requested);
        return UO.DressSpeed();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dressspeed-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-dressspeed-uodressspeed--uodressspeed"></a>
#### `UO.DressSpeed()` — `UO.DressSpeed()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-1#helper-1a961101dc47b0c6).
- [`InjectionScript.Runtime.InjectionApiUO.SetDressSpeed`](KO-Runtime-Helpers-C#helper-c1620738aec3f638): `SetDressSpeed(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "dressspeed":

                    if (arguments.Length > 0) { SetDressSpeed(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(state.DressSpeed);
```

<a name="entry-api-uo-dressspeed-uodressspeedvalue--uodressspeedany"></a>
#### `UO.DressSpeed(value)` — `UO.DressSpeed(Any)`

**매개변수:** `value` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-1#helper-1a961101dc47b0c6).
- [`InjectionScript.Runtime.InjectionApiUO.SetDressSpeed`](KO-Runtime-Helpers-C#helper-c1620738aec3f638): `SetDressSpeed(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "dressspeed":

                    if (arguments.Length > 0) { SetDressSpeed(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(state.DressSpeed);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-drop"></a>

[Українська](UO-Commands-06#entry-api-uo-drop) · [Русский](RU-UO-Commands-06#entry-api-uo-drop) · [English](EN-UO-Commands-05#entry-api-uo-drop) · [Deutsch](DE-UO-Commands-05#entry-api-uo-drop) · [Français](FR-UO-Commands-05#entry-api-uo-drop) · [Italiano](IT-UO-Commands-05#entry-api-uo-drop) · [Español](ES-UO-Commands-05#entry-api-uo-drop) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-drop) · [日本語](JA-UO-Commands-06#entry-api-uo-drop) · [한국어](KO-UO-Commands-05#entry-api-uo-drop)

<a name="entry-api-uo-drop-uodrop"></a>
## UO.Drop

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-drop-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Drop(object? @object);
int UO.Drop(object? @object, object? count);
int UO.Drop(object? @object, object? count, object? destination);
dynamic UO.Drop(object? objID, object? count, object? x, object? y, object? z);
```

기본적으로 지정된 아이템을 캐릭터 아래의 지면으로 완전히 전송합니다.

<a name="entry-api-uo-drop-매개변수"></a>
### 매개변수

- `object` — 특정 항목/문자의 일련번호: 숫자, 16진수/10진수 문자열, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus 또는 저장된 이름 AddObject. 이것은 type이 아닙니다. 개체를 로드해야 합니다. 작업 전에 Exists를 확인하세요.
- `objID` — 특정 항목/문자의 일련번호: 숫자, 16진수/10진수 문자열, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus 또는 저장된 이름 AddObject. 이것은 type이 아닙니다. 개체를 로드해야 합니다. 작업 전에 Exists를 확인하세요.
- `count` — 한 스택 안에 있는 단위 수입니다. 0 또는 음수 값은 전체 스택을 의미합니다. 긍정적인 것은 사용 가능한 수량에 의해 제한됩니다. MassMove를 제한하는 것은 스택 수가 아닙니다. 셀 수 없는 짧은 형식은 0입니다.
- `destination` - 세 개의 인수가 있는 형식으로만 사용: 컨테이너의 일련번호 또는 세트 이름 AddObject; backpack/self/my 배낭을 선택하고, receiving/catchbag - SetCatchBag를 선택하고, 배낭이 없으면 배낭을 선택합니다. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus는 올바른 컨테이너로 확인되면 유효합니다. ground 또는 0는 토지를 명시적으로 선택합니다. -1—동일한 배낭 선택기. 알 수 없거나 지정되지 않은 이름으로 인해 항목이 캡처되기 전에 오류가 발생합니다. 목적지 인수가 없으면 배낭이 사용됩니다.
- `x` - 5개의 인수 형식으로만 사용됩니다: 세계 X 지구상의 목적지.
- `y` — 5개 인수 형식의 경우 World Y입니다.
- `z` — 5개 인수 형식의 표준 높이입니다.

<a name="entry-api-uo-drop-반환값"></a>
### 반환값

int 1—클라이언트가 전체 전송 요청을 수락했습니다. 0 - 실패했습니다. 5개 인수 호환 형식에는 object?라는 메타데이터가 있지만 실제로는 int 1/0도 반환합니다. 이는 이전에 수행한 DragItem의 재설정이 아닙니다. DropItem를 사용하세요.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-drop-동작"></a>
### 동작

- 1, 2, 3 및 5 인수가 포함된 양식이 등록됩니다. 인수가 4개 있는 형식은 없습니다.
- Drop(item)은 전체 스택을 그 아래의 땅으로 옮깁니다. Drop(item,count)는 단위를 지정합니다. Drop(item,count,destination) 은 컨테이너를 허용합니다.
- Drop(item,count,X,Y,Z)는 항상 토지를 의미합니다. 검프 좌표가 있는 컨테이너의 경우 MoveItem를 사용하세요.
- 리프팅, DropCheckCoord 및 서버 점검 제한이 적용됩니다. 팀에서는 별도의 배송 확인을 기다리지 않습니다.

<a name="entry-api-uo-drop-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-drop-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Drop("lasttarget");
UO.Print("Drop: " + Convert.ToString(result));
```

<a name="entry-api-uo-drop-1-전체-스택이-당신의-발-아래에-있습니다---직접-스크립트"></a>
#### 1. 전체 스택이 당신의 발 아래에 있습니다 - 직접 스크립트

**매개변수와 실행 흐름:**

- object=AddObject를 통한 전리품, 기본적으로 개수=0.
- 목적지 - 캐릭터가 현재 지상에 있는 지점입니다.

```csharp
var ok = UO.Drop("loot");
```

<a name="entry-api-uo-drop-2-배낭에-5개-유닛---스크립트-기능"></a>
#### 2. 배낭에 5개 유닛 - 스크립트 기능

**매개변수와 실행 흐름:**

- count=5 한 스택의 단위; 목적지=backpack.
- 여기서 세 번째 인수는 X가 아닌 컨테이너입니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.Drop("loot", 5, "backpack");
    return null;
}
```

<a name="entry-api-uo-drop-3-지상의-명시적-지점---시나리오-클래스"></a>
#### 3. 지상의 명시적 지점 - 시나리오 클래스

**매개변수와 실행 흐름:**

- ObjID를 serial로 바꾸세요. Count=0 전체 스택; X/Y/Z=1445/1690/0.
- 이 형식의 경우 세 번째 값은 X입니다. 예비 Drag는 필요하지 않습니다.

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
        var ok = UO.Drop(0x40001234, 0, 1445, 1690, 0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-drop-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-drop-uodropobject--uodropany"></a>
#### `UO.Drop(object)` — `UO.Drop(Any)`

**매개변수:** `object` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-A#helper-a6261e0cd4f823c2).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](KO-Runtime-Helpers-8#helper-8a3ec2864d6ecb61): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground"))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "drop":

                    if (arguments.Length > 0)

                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")));

                    return InjectionValue.False;
```

<a name="entry-api-uo-drop-uodropobject-count--uodropanyany"></a>
#### `UO.Drop(object, count)` — `UO.Drop(Any,Any)`

**매개변수:** `object` (Any), `count` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-A#helper-a6261e0cd4f823c2).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](KO-Runtime-Helpers-8#helper-8a3ec2864d6ecb61): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground"))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "drop":

                    if (arguments.Length > 0)

                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")));

                    return InjectionValue.False;
```

<a name="entry-api-uo-drop-uodropobject-count-destination--uodropanyanyany"></a>
#### `UO.Drop(object, count, destination)` — `UO.Drop(Any,Any,Any)`

**매개변수:** `object` (Any), `count` (Any), `destination` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-A#helper-a6261e0cd4f823c2).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](KO-Runtime-Helpers-8#helper-8a3ec2864d6ecb61): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground"))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "drop":

                    if (arguments.Length > 0)

                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")));

                    return InjectionValue.False;
```

<a name="entry-api-uo-drop-uodropobjid-count-x-y-z--uodropanyanyanyanyany"></a>
#### `UO.Drop(objID, count, x, y, z)` — `UO.Drop(Any,Any,Any,Any,Any)`

**매개변수:** `objID` (Any), `count` (Any), `x` (Any), `y` (Any), `z` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-A#helper-ab2cb9723154b58e).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItemChecked`](KO-Runtime-Helpers-6#helper-657b552e86f9f9cf): `MoveItemChecked(Arg(0), Arg(1), 0, Arg(2), Arg(3), Arg(4))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "drop": return new InjectionValue(MoveItemChecked(Arg(0), Arg(1), 0, Arg(2), Arg(3), Arg(4)) ? 1 : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dropcheckcoord"></a>

[Українська](UO-Commands-06#entry-api-uo-dropcheckcoord) · [Русский](RU-UO-Commands-06#entry-api-uo-dropcheckcoord) · [English](EN-UO-Commands-05#entry-api-uo-dropcheckcoord) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dropcheckcoord) · [Français](FR-UO-Commands-05#entry-api-uo-dropcheckcoord) · [Italiano](IT-UO-Commands-05#entry-api-uo-dropcheckcoord) · [Español](ES-UO-Commands-05#entry-api-uo-dropcheckcoord) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dropcheckcoord) · [日本語](JA-UO-Commands-06#entry-api-uo-dropcheckcoord) · [한국어](KO-UO-Commands-05#entry-api-uo-dropcheckcoord)

<a name="entry-api-uo-dropcheckcoord-uodropcheckcoord"></a>
## UO.DropCheckCoord

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-dropcheckcoord-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.DropCheckCoord();
dynamic UO.DropCheckCoord(object? value);
```

아이템을 땅에 떨어뜨릴 때 좌표 범위 확인을 읽거나 변경합니다.

<a name="entry-api-uo-dropcheckcoord-매개변수"></a>
### 매개변수

- `value` — 선택 값: 0 비활성화, 0이 아닌 int 활성화. 인수가 없으면 상태는 읽기만 됩니다.

<a name="entry-api-uo-dropcheckcoord-반환값"></a>
### 반환값

int 0/1 — 가능한 녹화 후 현재 상태; 두 형식 모두 숫자를 반환합니다.

<a name="entry-api-uo-dropcheckcoord-동작"></a>
### 동작

- MoveItemChecked 지면에 할당되고 플래그가 켜지면 캐릭터로부터 2 셀보다 큰 체비쇼프 X/Y 거리를 거부합니다. 확인은 좌표를 변경하지 않으며 서버 전송 권한을 확인하지 않습니다. 컨테이너 할당은 이 플래그로 제한되지 않습니다.

<a name="entry-api-uo-dropcheckcoord-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-dropcheckcoord-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.DropCheckCoord();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-dropcheckcoord-1-플래그-읽기---직접-스크립트"></a>
#### 1. 플래그 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 읽기는 현재 표준화된 설정을 반환합니다.

```csharp
var enabled = UO.DropCheckCoord();
UO.Print(Convert.ToString(enabled));
```

<a name="entry-api-uo-dropcheckcoord-2-범위-보호-활성화---스크립트-기능"></a>
#### 2. 범위 보호 활성화 - 스크립트 기능

**매개변수와 실행 흐름:**

- MoveItemChecked를 통한 지상 이동은 이제 두 개의 사각형으로 제한됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var enabled = UO.DropCheckCoord(1);
    UO.Print(Convert.ToString(enabled));
    return null;
}
```

<a name="entry-api-uo-dropcheckcoord-3-복원-설정---스크립트-클래스"></a>
#### 3. 복원 설정 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 원래 값은 명시적으로 저장되고 복원됩니다.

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
        var old = UO.DropCheckCoord();
        var temporary = UO.DropCheckCoord(0);
        var restored = UO.DropCheckCoord(old);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dropcheckcoord-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-dropcheckcoord-uodropcheckcoord--uodropcheckcoord"></a>
#### `UO.DropCheckCoord()` — `UO.DropCheckCoord()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-9#helper-960c8b7162dd468f).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "dropcheckcoord":

                    if (arguments.Length > 0) state.DropCheckCoord = Arg(0) != 0 ? 1 : 0;

                    return new InjectionValue(state.DropCheckCoord);
```

<a name="entry-api-uo-dropcheckcoord-uodropcheckcoordvalue--uodropcheckcoordany"></a>
#### `UO.DropCheckCoord(value)` — `UO.DropCheckCoord(Any)`

**매개변수:** `value` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-9#helper-960c8b7162dd468f).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "dropcheckcoord":

                    if (arguments.Length > 0) state.DropCheckCoord = Arg(0) != 0 ? 1 : 0;

                    return new InjectionValue(state.DropCheckCoord);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dropdelay"></a>

[Українська](UO-Commands-06#entry-api-uo-dropdelay) · [Русский](RU-UO-Commands-06#entry-api-uo-dropdelay) · [English](EN-UO-Commands-05#entry-api-uo-dropdelay) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dropdelay) · [Français](FR-UO-Commands-05#entry-api-uo-dropdelay) · [Italiano](IT-UO-Commands-05#entry-api-uo-dropdelay) · [Español](ES-UO-Commands-05#entry-api-uo-dropdelay) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dropdelay) · [日本語](JA-UO-Commands-06#entry-api-uo-dropdelay) · [한국어](KO-UO-Commands-05#entry-api-uo-dropdelay)

<a name="entry-api-uo-dropdelay-uodropdelay"></a>
## UO.DropDelay

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-dropdelay-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.DropDelay();
dynamic UO.DropDelay(object? value);
```

아이템 전송에 사용되는 GrabDelay 런타임 지연을 읽거나 변경합니다.

<a name="entry-api-uo-dropdelay-매개변수"></a>
### 매개변수

- `value` — 밀리초 단위의 선택적 지연; 한계를 50..10000로 제한합니다.

<a name="entry-api-uo-dropdelay-반환값"></a>
### 반환값

인수 int가 없고 현재 GrabDelay가 있습니다. 두 양식 모두의 메타데이터에 object?가 포함되어 있지만 항목 양식은 null를 반환합니다.

<a name="entry-api-uo-dropdelay-동작"></a>
### 동작

- SetDropDelay 및 GetDropDelay는 상태를 사용합니다. GrabDelay. 이 설정은 서버에서 전송 완료를 확인하는 대신 클라이언트 전송 지연을 지정합니다.

<a name="entry-api-uo-dropdelay-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-dropdelay-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.DropDelay();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-dropdelay-1-읽기-지연---직접-스크립트"></a>
#### 1. 읽기 지연 - 직접 스크립트

**매개변수와 실행 흐름:**

- 읽기는 밀리초를 반환합니다.

```csharp
var ms = UO.DropDelay();
UO.Print(Convert.ToString(ms));
```

<a name="entry-api-uo-dropdelay-2-지연-설정---스크립트-기능"></a>
#### 2. 지연 설정 - 스크립트 기능

**매개변수와 실행 흐름:**

- 항목은 250 ms를 설정합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.DropDelay(250);
    return null;
}
```

<a name="entry-api-uo-dropdelay-3-테두리-하단---스크립트-클래스"></a>
#### 3. 테두리 하단 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 0은 50 ms로 제한되며, 이후에는 이전 값으로 복원됩니다.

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
        var previous = UO.DropDelay();
        UO.DropDelay(0);
        UO.Print(Convert.ToString(UO.DropDelay()));
        UO.DropDelay(previous);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dropdelay-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-dropdelay-uodropdelay--uodropdelay"></a>
#### `UO.DropDelay()` — `UO.DropDelay()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-D#helper-df1c1690ada1d527).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetDropDelay`](KO-Runtime-Helpers-A#helper-accff4580fc00941): `bridge.SetDropDelay(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDropDelay`](KO-Runtime-Helpers-6#helper-6cb9ba66923a2017): `bridge.GetDropDelay()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "dropdelay":

                    if (arguments.Length > 0) { bridge.SetDropDelay(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetDropDelay());
```

<a name="entry-api-uo-dropdelay-uodropdelayvalue--uodropdelayany"></a>
#### `UO.DropDelay(value)` — `UO.DropDelay(Any)`

**매개변수:** `value` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-D#helper-df1c1690ada1d527).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetDropDelay`](KO-Runtime-Helpers-A#helper-accff4580fc00941): `bridge.SetDropDelay(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDropDelay`](KO-Runtime-Helpers-6#helper-6cb9ba66923a2017): `bridge.GetDropDelay()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "dropdelay":

                    if (arguments.Length > 0) { bridge.SetDropDelay(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetDropDelay());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-drophere"></a>

[Українська](UO-Commands-06#entry-api-uo-drophere) · [Русский](RU-UO-Commands-06#entry-api-uo-drophere) · [English](EN-UO-Commands-05#entry-api-uo-drophere) · [Deutsch](DE-UO-Commands-05#entry-api-uo-drophere) · [Français](FR-UO-Commands-05#entry-api-uo-drophere) · [Italiano](IT-UO-Commands-05#entry-api-uo-drophere) · [Español](ES-UO-Commands-05#entry-api-uo-drophere) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-drophere) · [日本語](JA-UO-Commands-06#entry-api-uo-drophere) · [한국어](KO-UO-Commands-05#entry-api-uo-drophere)

<a name="entry-api-uo-drophere-uodrophere"></a>
## UO.DropHere

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-drophere-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.DropHere(object? @object);
```

지정된 아이템/스택 전체를 캐릭터의 현재 지점에 있는 지면으로 옮깁니다.

<a name="entry-api-uo-drophere-매개변수"></a>
### 매개변수

- `object` — 특정 항목/문자의 일련번호: 숫자, 16진수/10진수 문자열, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus 또는 저장된 이름 AddObject. 이것은 type이 아닙니다. 개체를 로드해야 합니다. 작업 전에 Exists를 확인하세요.

<a name="entry-api-uo-drophere-반환값"></a>
### 반환값

int 1 — 클라이언트가 전송 요청을 수락했습니다. 0 - 완료되지 않았습니다. 이는 serial이나 서버 확인이 아닙니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-drophere-동작"></a>
### 동작

- 정확히 하나의 인수로 양식이 등록되었습니다. 스택의 일부에는 Drop(item,count) 또는 MoveItem를 사용하세요.
- X/Y/Z는 챌린지 중에 캐릭터에서 가져옵니다. 사전 DragItem가 필요하지 않습니다.

<a name="entry-api-uo-drophere-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-drophere-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.DropHere(UO.LastTarget());
UO.Print("DropHere: " + Convert.ToString(result));
```

<a name="entry-api-uo-drophere-1-알려진-항목-던지기---직접-스크립트"></a>
#### 1. 알려진 항목 던지기 - 직접 스크립트

**매개변수와 실행 흐름:**

- object - serial, 실제로 대체합니다.
- 전체 스택이 캐릭터로 전송됩니다.

```csharp
var ok = UO.DropHere(0x40001234);
```

<a name="entry-api-uo-drophere-2-저장된-이름-사용---스크립트-기능"></a>
#### 2. 저장된 이름 사용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 전리품은 AddObject를 통해 지정됩니다.
- Exists는 서버 권한보다는 가용성을 확인하여 이전합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("loot")))
    {
        var ok = UO.DropHere("loot");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-drophere-3-클라이언트-오류-처리---스크립트-클래스"></a>
#### 3. 클라이언트 오류 처리 - 스크립트 클래스

**매개변수와 실행 흐름:**

- ok — int 1/0.
- 서버 결과를 확인하려면 아이템의 위치와 용기를 별도로 확인하세요.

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
        var ok = UO.DropHere("loot");
        if (Truth(ok == 0))
        {
            UO.Print("Drop request was not accepted");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-drophere-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-drophere-uodrophereobject--uodrophereany"></a>
#### `UO.DropHere(object)` — `UO.DropHere(Any)`

**매개변수:** `object` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-9#helper-9209528cf2afebe5).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](KO-Runtime-Helpers-C#helper-c6ff602978ef5c0f): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ()))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](KO-Runtime-Helpers-3#helper-387ce7e60dc28bc5): `GetX()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](KO-Runtime-Helpers-2#helper-20df63e0a5a77e91): `GetY()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](KO-Runtime-Helpers-7#helper-7c2c437d03dd3523): `GetZ()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "drophere":

                    if (arguments.Length > 0)

                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ())));

                    return InjectionValue.False;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dropitem"></a>

[Українська](UO-Commands-06#entry-api-uo-dropitem) · [Русский](RU-UO-Commands-06#entry-api-uo-dropitem) · [English](EN-UO-Commands-05#entry-api-uo-dropitem) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dropitem) · [Français](FR-UO-Commands-05#entry-api-uo-dropitem) · [Italiano](IT-UO-Commands-05#entry-api-uo-dropitem) · [Español](ES-UO-Commands-05#entry-api-uo-dropitem) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dropitem) · [日本語](JA-UO-Commands-06#entry-api-uo-dropitem) · [한국어](KO-UO-Commands-05#entry-api-uo-dropitem)

<a name="entry-api-uo-dropitem-uodropitem"></a>
## UO.DropItem

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-dropitem-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.DropItem(object? moveIntoID, object? x, object? y, object? z);
```

동일한 런타임에서 이전에 Drag/DragItem로 선택한 항목을 재설정합니다.

<a name="entry-api-uo-dropitem-매개변수"></a>
### 매개변수

- `moveIntoID` — 직렬 대상, backpack 또는 세트 이름 AddObject. 숫자 0는 지구를 의미합니다. self 대신 backpack 사용: 이 하위 수준 인수는 self를 캐릭터의 serial로 해석합니다.
- `x` — 용기의 경우 — 검프 안에 넣습니다(-1/65535 자동). 지구를 위해 - 세계 X.
- `y` — 용기의 경우 — 검프 안에 넣습니다(-1/65535 자동). 지구를 위해 - 세계 Y.
- `z` — 높이 재설정; 컨테이너에서는 일반적으로 0, 지상에서는 실제 Z 지점입니다.

<a name="entry-api-uo-dropitem-반환값"></a>
### 반환값

int 1 - 재설정이 전송되었으며 커서가 삭제됨으로 표시됩니다. 0 - 성공하지 못했습니다. DragItem, 커서가 변경되었거나 액세스할 수 없거나 할당이 유효하지 않습니다. 메타데이터 object? 호환성은 이 결과를 변경하지 않습니다. 수량도 아니고 serial도 아닙니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-dropitem-동작"></a>
### 동작

- 네 가지 인수가 모두 필요합니다. 이 옵션은 항목을 다시 가져오지 않습니다. Drop 및 MoveItem는 serial를 완전히 이월합니다.
- 보유하고 있는 것이 이번 런타임에 기억된 항목인지 확인합니다. 다른 사람이 가져가거나 손으로 가져간 물건을 실수로 떨어뜨리면 안 됩니다.
- 전송 후에는 캡처 메모리가 지워집니다. GrabDelay를 설정하면 스크립트 흐름에 일시 중지가 추가됩니다. 반납 후 서버 장애가 발생할 수 있습니다.

<a name="entry-api-uo-dropitem-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-dropitem-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.DropItem("backpack", -1, -1, 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-dropitem-1-자동-배낭-공간---직접-스크립트"></a>
#### 1. 자동 배낭 공간 - 직접 스크립트

**매개변수와 실행 흐름:**

- MoveIntoID=backpack, X/Y=-1, Z=0.
- 성공적인 캡처는 릴리스 전에 확인됩니다.

```csharp
if (Truth(UO.DragItem("loot", 0)))
{
    var ok = UO.DropItem("backpack", -1, -1, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dropitem-2-가슴-안쪽-공간---스크립트-기능"></a>
#### 2. 가슴 안쪽 공간 - 스크립트 기능

**매개변수와 실행 흐름:**

- 가슴은 AddObject를 통해 지정됩니다. X=60/Y=70 — 검프의 좌표입니다.
- amount=10는 Drag을 의미하며, DropItem는 자체 수량이 없습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Drag("loot", 10)))
    {
        var ok = UO.DropItem("chest", 60, 70, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dropitem-3-캐릭터-아래-바닥에-놓기---시나리오-클래스"></a>
#### 3. 캐릭터 아래 바닥에 놓기 - 시나리오 클래스

**매개변수와 실행 흐름:**

- MoveIntoID=0 토지를 명확하게 선택합니다.
- X/Y/Z는 컨테이너의 좌표가 아닌 월드 포인트입니다.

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
        var z = UO.GetZ();
        if (Truth(UO.DragItem("loot", 0)))
        {
            var ok = UO.DropItem(0, x, y, z);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dropitem-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-dropitem-uodropitemmoveintoid-x-y-z--uodropitemanyanyanyany"></a>
#### `UO.DropItem(moveIntoID, x, y, z)` — `UO.DropItem(Any,Any,Any,Any)`

**매개변수:** `moveIntoID` (Any), `x` (Any), `y` (Any), `z` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-3#helper-37f9ac3837ce0734).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DropDraggedItem`](KO-Runtime-Helpers-C#helper-c21f36c9e1bc73f4): `bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "dropitem": return new InjectionValue(bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dump"></a>

[Українська](UO-Commands-06#entry-api-uo-dump) · [Русский](RU-UO-Commands-06#entry-api-uo-dump) · [English](EN-UO-Commands-05#entry-api-uo-dump) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dump) · [Français](FR-UO-Commands-05#entry-api-uo-dump) · [Italiano](IT-UO-Commands-05#entry-api-uo-dump) · [Español](ES-UO-Commands-05#entry-api-uo-dump) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dump) · [日本語](JA-UO-Commands-06#entry-api-uo-dump) · [한국어](KO-UO-Commands-05#entry-api-uo-dump)

<a name="entry-api-uo-dump-uodump"></a>
## UO.Dump

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-dump-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Dump();
void UO.Dump(object? @object);
```

클라이언트에 알려진 개체의 진단 스냅샷을 인쇄합니다.

<a name="entry-api-uo-dump-매개변수"></a>
### 매개변수

- `object` - 선택사항 serial/링크. 인수가 없으면 bridge.LastTarget가 사용됩니다.

<a name="entry-api-uo-dump-반환값"></a>
### 반환값

void - 반환 값이 없습니다.

<a name="entry-api-uo-dump-동작"></a>
### 동작

- 메시지에는 serial(0xXXXXXXXX), 이름, graphic/type, hue 및 X/Y/Z가 포함됩니다. 필드는 로컬 모델에서 읽혀집니다. 누락된 객체는 빈 이름과 null 필드를 제공합니다. 이 명령은 최신 서버 속성을 요청하지 않습니다.

<a name="entry-api-uo-dump-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-dump-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.Dump");
UO.Dump();
```

<a name="entry-api-uo-dump-1-마지막-대상의-스냅샷---직접-스크립트"></a>
#### 1. 마지막 대상의 스냅샷 - 직접 스크립트

**매개변수와 실행 흐름:**

- 누락된 인수는 LastTarget를 의미합니다.

```csharp
UO.Dump();
```

<a name="entry-api-uo-dump-2-셀프샷---스크립트-기능"></a>
#### 2. 셀프샷 - 스크립트 기능

**매개변수와 실행 흐름:**

- 모든 필드는 자신의 캐릭터에 따라 다릅니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Dump("self");
    return null;
}
```

<a name="entry-api-uo-dump-3-검사된-개체의-스냅샷---스크립트-클래스"></a>
#### 3. 검사된 개체의 스냅샷 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Exists 테스트는 필드가 0인 객체에서 누락된 모델을 분리합니다.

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
        var id = UO.LastTarget();
        if (Truth(UO.Exists(id)))
        {
            UO.Dump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dump-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-dump-uodump--uodump"></a>
#### `UO.Dump()` — `UO.Dump()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-5#helper-5878b956269590c4).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](KO-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](KO-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](KO-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](KO-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](KO-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](KO-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](KO-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "dump":

                {

                    int id = Arg(0, bridge.LastTarget);

                    SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}");

                    break;

                }
```

<a name="entry-api-uo-dump-uodumpobject--uodumpany"></a>
#### `UO.Dump(object)` — `UO.Dump(Any)`

**매개변수:** `object` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-5#helper-5878b956269590c4).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](KO-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](KO-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](KO-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](KO-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](KO-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](KO-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](KO-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "dump":

                {

                    int id = Arg(0, bridge.LastTarget);

                    SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}");

                    break;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


