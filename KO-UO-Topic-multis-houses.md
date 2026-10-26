[Українська](UO-Topic-multis-houses) · [Русский](RU-UO-Topic-multis-houses) · [English](EN-UO-Topic-multis-houses) · [Deutsch](DE-UO-Topic-multis-houses) · [Français](FR-UO-Topic-multis-houses) · [Italiano](IT-UO-Topic-multis-houses) · [Español](ES-UO-Topic-multis-houses) · [繁體中文](ZH-TW-UO-Topic-multis-houses) · [日本語](JA-UO-Topic-multis-houses) · [한국어](KO-UO-Topic-multis-houses)

# 멀티 & 하우스

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

세계의 복합 개체: 집과 기타 여러 가지, 지도에서의 해당 부분 및 위치.

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| GetMultis | [UO.GetMultis](KO-UO-Topic-multis-houses#uogetmultis-1) |
| Multi Parts | [UO.GetMultiAllParts](KO-UO-Topic-multis-houses#uogetmultiallparts-1) |
| Parts at Position | [UO.GetMultiPartsAtPosition](KO-UO-Topic-multis-houses#uogetmultipartsatposition) |
| IsHouse | [UO.IsHouse](KO-UO-Topic-multis-houses#uoishouse) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 멀티/하우스

[UO.GetMultis](KO-UO-Topic-multis-houses#uogetmultis-1) · [UO.GetMultiAllParts](KO-UO-Topic-multis-houses#uogetmultiallparts-1) · [UO.GetMultiPartsAtPosition](KO-UO-Topic-multis-houses#uogetmultipartsatposition) · [UO.IsHouse](KO-UO-Topic-multis-houses#uoishouse)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.GetMultis

[매개변수, 결과 및 모든 시나리오](KO-UO-Topic-multis-houses#uogetmultis-1)

```csharp
var items = UO.GetMultis();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### UO.GetMultiAllParts

[매개변수, 결과 및 모든 시나리오](KO-UO-Topic-multis-houses#uogetmultiallparts-1)

```csharp
var houses = UO.GetMultis();
if (Truth(ArrayLength(houses) == 0))
{
    return null;
}
var parts = UO.GetMultiAllParts(houses[0]);
UO.Print(Convert.ToString(ArrayLength(parts)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

## 전체 명령 참조

---

<a name="uo-getmultiallparts"></a>
## UO.GetMultiAllParts

[Українська](UO-Topic-multis-houses#uogetmultiallparts-1) · [Русский](RU-UO-Topic-multis-houses#uogetmultiallparts-1) · [English](EN-UO-Topic-multis-houses#uogetmultiallparts-1) · [Deutsch](DE-UO-Topic-multis-houses#uogetmultiallparts-1) · [Français](FR-UO-Topic-multis-houses#uogetmultiallparts-1) · [Italiano](IT-UO-Topic-multis-houses#uogetmultiallparts-1) · [Español](ES-UO-Topic-multis-houses#uogetmultiallparts-1) · [繁體中文](ZH-TW-UO-Topic-multis-houses#uogetmultiallparts-1) · [日本語](JA-UO-Topic-multis-houses#uogetmultiallparts-1) · [한국어](KO-UO-Topic-multis-houses#uogetmultiallparts-1)

<a name="uo-getmultiallparts-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GetMultiAllParts(object? multiID);
```

한 집의 구성 요소에 대한 기록을 읽습니다.

<a name="uo-getmultiallparts-매개변수"></a>
### 매개변수

- `multiID` — 특정 객체의 일련번호/ID: int, 10진수/16진수 문자열 또는 별칭 설정 self, backpack, lasttarget, lastobject 또는 이름 AddObject. 이것은 graphic/type이 아닙니다. HouseManager에는 집에 ID가 로드되어 있어야 합니다.

<a name="uo-getmultiallparts-반환값"></a>
### 반환값

배열<배열<int>>. 각 줄에는 9 필드가 포함됩니다: [0] graphic/type 구성요소, [1] hue, [2] world X, [3] world Y, [4] 세계 Z, [5] multiOffsetX - 다중의 오프셋 X, [6] multiOffsetY - 오프셋 Y, [7] multiOffsetZ - 오프셋 Z, [8] multiSerial - serial 집에서. 구성요소 없음 - 빈 배열. 그래픽이 ID가 아닙니다. 개별 정적 구성 요소에는 여기에 자체 serial이 없습니다.

<a name="uo-getmultiallparts-동작"></a>
### 동작

- 클라이언트가 이미 다운로드한 데이터를 읽습니다. 이 명령은 전체 서버에서 컨테이너를 열거나 항목을 이동하거나 개체를 다운로드하지 않습니다.
- 배열 - 0부터 시작하는 인덱스가 있는 배열입니다. var에 저장하고, ArrayLength를 확인한 후 접속하세요. 스냅샷을 찍은 후 요소가 세계에서 사라질 수 있습니다. 조치를 취하기 전에 Exists(serial)를 확인하세요.
- 알려진 삭제되지 않은 구성 요소 HouseManager가 반환됩니다. 별도의 정적 지도와 토지는 이 목록에 포함되지 않습니다. 행은 스냅샷입니다. 고정 순서 또는 Z 정렬은 약속되지 않습니다.

<a name="uo-getmultiallparts-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getmultiallparts-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

```csharp
var multis = (object?[])UO.GetMultis();
if (multis.Length > 0) {
    var parts = (object?[])UO.GetMultiAllParts(multis[0]);
    UO.Print("Parts: " + parts.Length);
}
```

<a name="uo-getmultiallparts-1-구성요소-계산---직접-스크립트"></a>
#### 1. 구성요소 계산 - 직접 스크립트

**매개변수와 실행 흐름:**

- 먼저, 로드된 주택을 선택합니다.
- 길이는 높이나 주택 수가 아닌 구성요소의 수입니다.

```csharp
var houses = UO.GetMultis();
if (Truth(ArrayLength(houses) == 0))
{
    return null;
}
var parts = UO.GetMultiAllParts(houses[0]);
UO.Print(Convert.ToString(ArrayLength(parts)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmultiallparts-2-graphic-읽기-및-첫-번째-구성요소-위치---스크립트-기능"></a>
#### 2. graphic 읽기 및 첫 번째 구성요소 위치 - 스크립트 기능

**매개변수와 실행 흐름:**

- parts[0]는 배열의 첫 번째 줄입니다. 그녀의 [0] - type, [2]/[3]/[4] - 세계 X/Y/Z.
- 대신 인덱스 [5]/[6]/[7]에는 상대 오프셋이 포함됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var houses = UO.GetMultis();
    if (Truth(ArrayLength(houses) == 0))
    {
        return null;
    }

    var parts = UO.GetMultiAllParts(houses[0]);
    if (Truth(ArrayLength(parts) > 0))
    {
        var part = parts[0];
        UO.Print("Type: 0x" + Hex(part[0]));
        UO.Print(Convert.ToString(part[2]) + "," + Convert.ToString(part[3]) + "," + Convert.ToString(part[4]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmultiallparts-3-트래버스-구성-요소-및-출력-소유자---스크립트-클래스"></a>
#### 3. 트래버스 구성 요소 및 출력 소유자 - 스크립트 클래스

**매개변수와 실행 흐름:**

- [8]는 집에서 serial이고, [7]는 Z 구성요소의 오프셋입니다.
- 집에서 serial가 예상되는 명령에 부분[0]을 전달하지 마세요. 이는 별도의 구성요소의 graphic입니다.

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
        var houses = UO.GetMultis();
        if (Truth(ArrayLength(houses) == 0))
        {
            return null;
        }

        var parts = UO.GetMultiAllParts(houses[0]);
        var i = 0;
        while (Truth(i < ArrayLength(parts)))
        {
            var part = parts[i];
            UO.Print("Multi: 0x" + Hex(part[8]) + ", offset Z: " + Convert.ToString(part[7]));
            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmultiallparts-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getmultiallparts-uogetmultiallpartsmultiid--uogetmultiallpartsany"></a>
#### `UO.GetMultiAllParts(multiID)` — `UO.GetMultiAllParts(Any)`

**매개변수:** `multiID` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-A#helper-a77295c6341adaf1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMultiAllParts`](KO-Runtime-Helpers-B#helper-b43c0e81f545fcfc): `bridge.GetMultiAllParts(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getmultiallparts":

                    return new InjectionValue((bridge.GetMultiAllParts(Arg(0)) ?? Array.Empty<int[]>())

                        .Select(part => new InjectionValue((part ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray())).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getmultipartsatposition"></a>
## UO.GetMultiPartsAtPosition

[Українська](UO-Topic-multis-houses#uogetmultipartsatposition) · [Русский](RU-UO-Topic-multis-houses#uogetmultipartsatposition) · [English](EN-UO-Topic-multis-houses#uogetmultipartsatposition) · [Deutsch](DE-UO-Topic-multis-houses#uogetmultipartsatposition) · [Français](FR-UO-Topic-multis-houses#uogetmultipartsatposition) · [Italiano](IT-UO-Topic-multis-houses#uogetmultipartsatposition) · [Español](ES-UO-Topic-multis-houses#uogetmultipartsatposition) · [繁體中文](ZH-TW-UO-Topic-multis-houses#uogetmultipartsatposition) · [日本語](JA-UO-Topic-multis-houses#uogetmultipartsatposition) · [한국어](KO-UO-Topic-multis-houses#uogetmultipartsatposition)

<a name="uo-getmultipartsatposition-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GetMultiPartsAtPosition(object? x, object? y);
```

지정된 월드 셀에 있는 주택의 구성 요소를 읽습니다.

<a name="uo-getmultipartsatposition-매개변수"></a>
### 매개변수

- `x` — 집 내부 오프셋이 아닌 현재 지도 셀의 세계 X 좌표입니다.
- `y` — 셀의 세계 좌표 Y. 모든 Z 높이에서 이 셀에 로드된 모든 주택의 구성 요소가 반환됩니다.

<a name="uo-getmultipartsatposition-반환값"></a>
### 반환값

배열<배열<int>>. 각 줄에는 9 필드가 포함됩니다: [0] graphic/type 구성요소, [1] hue, [2] world X, [3] world Y, [4] 세계 Z, [5] multiOffsetX - 다중의 오프셋 X, [6] multiOffsetY - 오프셋 Y, [7] multiOffsetZ - 오프셋 Z, [8] multiSerial - serial 집에서. 구성요소 없음 - 빈 배열. 그래픽이 ID가 아닙니다. 개별 정적 구성 요소에는 여기에 자체 serial이 없습니다.

<a name="uo-getmultipartsatposition-동작"></a>
### 동작

- 클라이언트가 이미 다운로드한 데이터를 읽습니다. 이 명령은 전체 서버에서 컨테이너를 열거나 항목을 이동하거나 개체를 다운로드하지 않습니다.
- 배열 - 0부터 시작하는 인덱스가 있는 배열입니다. var에 저장하고, ArrayLength를 확인한 후 접속하세요. 스냅샷을 찍은 후 요소가 세계에서 사라질 수 있습니다. 조치를 취하기 전에 Exists(serial)를 확인하세요.
- 알려진 삭제되지 않은 구성 요소 HouseManager가 반환됩니다. 별도의 정적 지도와 토지는 이 목록에 포함되지 않습니다. 행은 스냅샷입니다. 고정 순서 또는 Z 정렬은 약속되지 않습니다.

<a name="uo-getmultipartsatposition-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getmultipartsatposition-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getmultipartsatposition-1-구성요소-계산---직접-스크립트"></a>
#### 1. 구성요소 계산 - 직접 스크립트

**매개변수와 실행 흐름:**

- X/Y - 캐릭터의 현재 위치.
- 길이는 높이나 주택 수가 아닌 구성요소의 수입니다.

```csharp
var parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY());
UO.Print(Convert.ToString(ArrayLength(parts)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getmultipartsatposition-2-graphic-읽기-및-첫-번째-구성요소-위치---스크립트-기능"></a>
#### 2. graphic 읽기 및 첫 번째 구성요소 위치 - 스크립트 기능

**매개변수와 실행 흐름:**

- parts[0]는 배열의 첫 번째 줄입니다. 그녀의 [0] - type, [2]/[3]/[4] - 세계 X/Y/Z.
- 대신 인덱스 [5]/[6]/[7]에는 상대 오프셋이 포함됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY());
    if (Truth(ArrayLength(parts) > 0))
    {
        var part = parts[0];
        UO.Print("Type: 0x" + Hex(part[0]));
        UO.Print(Convert.ToString(part[2]) + "," + Convert.ToString(part[3]) + "," + Convert.ToString(part[4]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmultipartsatposition-3-트래버스-구성-요소-및-출력-소유자---스크립트-클래스"></a>
#### 3. 트래버스 구성 요소 및 출력 소유자 - 스크립트 클래스

**매개변수와 실행 흐름:**

- [8]는 집에서 serial이고, [7]는 Z 구성요소의 오프셋입니다.
- 집에서 serial가 예상되는 명령에 부분[0]을 전달하지 마세요. 이는 별도의 구성요소의 graphic입니다.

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
        var parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY());
        var i = 0;
        while (Truth(i < ArrayLength(parts)))
        {
            var part = parts[i];
            UO.Print("Multi: 0x" + Hex(part[8]) + ", offset Z: " + Convert.ToString(part[7]));
            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmultipartsatposition-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getmultipartsatposition-uogetmultipartsatpositionx-y--uogetmultipartsatpositionanyany"></a>
#### `UO.GetMultiPartsAtPosition(x, y)` — `UO.GetMultiPartsAtPosition(Any,Any)`

**매개변수:** `x` (Any), `y` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-A#helper-a5a455f20bc891e5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMultiPartsAtPosition`](KO-Runtime-Helpers-D#helper-db7518b811eda830): `bridge.GetMultiPartsAtPosition(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getmultipartsatposition":

                    return new InjectionValue((bridge.GetMultiPartsAtPosition(Arg(0), Arg(1)) ?? Array.Empty<int[]>())

                        .Select(part => new InjectionValue((part ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray())).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getmultis"></a>
## UO.GetMultis

[Українська](UO-Topic-multis-houses#uogetmultis-1) · [Русский](RU-UO-Topic-multis-houses#uogetmultis-1) · [English](EN-UO-Topic-multis-houses#uogetmultis-1) · [Deutsch](DE-UO-Topic-multis-houses#uogetmultis-1) · [Français](FR-UO-Topic-multis-houses#uogetmultis-1) · [Italiano](IT-UO-Topic-multis-houses#uogetmultis-1) · [Español](ES-UO-Topic-multis-houses#uogetmultis-1) · [繁體中文](ZH-TW-UO-Topic-multis-houses#uogetmultis-1) · [日本語](JA-UO-Topic-multis-houses#uogetmultis-1) · [한국어](KO-UO-Topic-multis-houses#uogetmultis-1)

<a name="uo-getmultis-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GetMultis();
```

클라이언트가 홈/멀티로 인식한 로드된 개체 목록입니다.

<a name="uo-getmultis-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-getmultis-반환값"></a>
### 반환값

배열<int>은 IsHouse가 1를 반환하는 월드 아이템의 serial입니다. 그러한 객체가 없으면 빈 배열입니다. 이것은 ID 주택이며 그래픽 구성 요소 목록도 아니고 좌표 목록도 아니며 서버의 모든 주택 목록도 아닙니다.

<a name="uo-getmultis-동작"></a>
### 동작

- 클라이언트가 이미 다운로드한 데이터를 읽습니다. 이 명령은 전체 서버에서 컨테이너를 열거나 항목을 이동하거나 개체를 다운로드하지 않습니다.
- 배열 - 0부터 시작하는 인덱스가 있는 배열입니다. var에 저장하고, ArrayLength를 확인한 후 접속하세요. 스냅샷을 찍은 후 요소가 세계에서 사라질 수 있습니다. 조치를 취하기 전에 Exists(serial)를 확인하세요.
- 로드된 월드 아이템에서 데이터를 읽습니다. 한 집의 구성 요소에는 GetMultiAllParts(serial)를 사용하세요.

<a name="uo-getmultis-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getmultis-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.GetMultis();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getmultis-1-목록-크기-가져오기---직접-스크립트"></a>
#### 1. 목록 크기 가져오기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 매개변수가 없습니다. 로드된 하우스/멀티 아이템이 선택됩니다.
- 길이 - 레코드 수/ID. 이것은 스택의 양이 아닙니다. 빈 목록은 0을 제공합니다.

```csharp
var items = UO.GetMultis();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getmultis-2-발견된-모든-항목-탐색-id---스크립트-기능"></a>
#### 2. 발견된 모든 항목 탐색 ID - 스크립트 기능

**매개변수와 실행 흐름:**

- 매개변수가 없습니다. 로드된 하우스/멀티 아이템이 선택됩니다.
- items[i] — 숫자 serial. 16진수는 출력에만 사용됩니다. 루프는 마지막 인덱스에 액세스하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetMultis();
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmultis-3-읽기-전에-첫-번째-기록을-확인하세요---스크립트-수업"></a>
#### 3. 읽기 전에 첫 번째 기록을 확인하세요 - 스크립트 수업

**매개변수와 실행 흐름:**

- 매개변수가 없습니다. 로드된 하우스/멀티 아이템이 선택됩니다.
- 두 가지 다른 사항, 즉 스냅샷의 기록과 현재 개체의 존재 여부를 확인합니다. 명시적인 정렬이 없는 순서는 친밀함을 의미하지 않습니다.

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
        var items = UO.GetMultis();
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmultis-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getmultis-uogetmultis--uogetmultis"></a>
#### `UO.GetMultis()` — `UO.GetMultis()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-B#helper-b365aecac816c8c2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`](KO-Runtime-Helpers-2#helper-23d42981a758d0ff): `bridge.GetWorldItems()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsHouse`](KO-Runtime-Helpers-8#helper-83a7a9a92f5dce8e): `bridge.IsHouse(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getmultis":

                    return new InjectionValue(bridge.GetWorldItems().Where(id => bridge.IsHouse(id) != 0).Select(id => new InjectionValue(id)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-ishouse"></a>
## UO.IsHouse

[Українська](UO-Topic-multis-houses#uoishouse) · [Русский](RU-UO-Topic-multis-houses#uoishouse) · [English](EN-UO-Topic-multis-houses#uoishouse) · [Deutsch](DE-UO-Topic-multis-houses#uoishouse) · [Français](FR-UO-Topic-multis-houses#uoishouse) · [Italiano](IT-UO-Topic-multis-houses#uoishouse) · [Español](ES-UO-Topic-multis-houses#uoishouse) · [繁體中文](ZH-TW-UO-Topic-multis-houses#uoishouse) · [日本語](JA-UO-Topic-multis-houses#uoishouse) · [한국어](KO-UO-Topic-multis-houses#uoishouse)

<a name="uo-ishouse-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.IsHouse(object? objID);
```

로드된 개체(집, 배 또는 기타 다중 타일 구조)에 대한 다중 플래그를 확인합니다.

<a name="uo-ishouse-매개변수"></a>
### 매개변수

- `objID` — 특정 개체의 필수 serial/ID: int, 16진수 문자열 또는 별칭 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 또는 이름 AddObject. 이것은 graphic/type이 아닙니다. 지정되지 않은 이름은 0로 해석됩니다. 이 명령은 새 대상을 열지 않습니다.

<a name="uo-ishouse-반환값"></a>
### 반환값

int 1 - IsMulti 속성을 가진 아이템. int 0 - 일반 개체, mobile, 알 수 없거나 원격 개체입니다. 이름은 결과를 주택으로 제한하지 않습니다. 배는 1도 제공할 수 있습니다. 팀은 집주인, 지역 또는 지역을 반환하지 않습니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="uo-ishouse-동작"></a>
### 동작

- 로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동할 필요도 없습니다.
- 결과는 읽는 순간을 가리킨다. UO.Wait 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.

<a name="uo-ishouse-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-ishouse-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.IsHouse(UO.GetSerial("lasttarget"));
UO.Print("IsHouse: " + Convert.ToString(result));
```

<a name="uo-ishouse-1-선택한-디자인-확인---다이렉트-스크립트"></a>
#### 1. 선택한 디자인 확인 - 다이렉트 스크립트

**매개변수와 실행 흐름:**

- 타겟은 개별 벽의 graphic이 아닌 다중 객체의 serial를 포함해야 합니다.
- 1는 클래스 멀티를 의미합니다. 이는 해당 구조물이 주거용 건물이라는 증거가 아닙니다.

```csharp
var target = UO.GetSerial("lasttarget");
if (Truth(UO.IsHouse(target)))
{
    UO.Print("Loaded multi structure");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ishouse-2-멀티와-일반-아이템-분리---스크립트-기능"></a>
#### 2. 멀티와 일반 아이템 분리 - 스크립트 기능

**매개변수와 실행 흐름:**

- 먼저 존재 여부를 확인한 다음 mobile를 제거합니다.
- Exists가 없는 0은 일반 개체가 아니라 개체가 없음을 의미할 수 있습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(target)))
    {
        if (Truth(UO.IsNPC(target) == 0))
        {
            if (Truth(UO.IsHouse(target)))
            {
                UO.Print("Multi");
            }
            else
            {
                UO.Print("Ordinary item");
            }
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ishouse-3-캐릭터의-위치와-집-개체를-혼동하지-마세요---시나리오-클래스"></a>
#### 3. 캐릭터의 위치와 집 개체를 혼동하지 마세요 - 시나리오 클래스

**매개변수와 실행 흐름:**

- self는 mobile이므로 집 안에서도 첫 번째 결과는 0입니다.
- 구문을 테스트하려면 자체 serial를 전달하세요. 팀은 캐릭터 주변의 집을 찾고 있지 않습니다.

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
        var selfIsMulti = UO.IsHouse("self");
        var selectedIsMulti = UO.IsHouse("lasttarget");
        UO.Print("Self: " + Convert.ToString(selfIsMulti));
        UO.Print("Selected object: " + Convert.ToString(selectedIsMulti));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-ishouse-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-ishouse-uoishouseobjid--uoishouseany"></a>
#### `UO.IsHouse(objID)` — `UO.IsHouse(Any)`

**매개변수:** `objID` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-3#helper-31ceefd5d2745d00).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsHouse`](KO-Runtime-Helpers-8#helper-83a7a9a92f5dce8e): `bridge.IsHouse(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "ishouse": return new InjectionValue(bridge.IsHouse(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
