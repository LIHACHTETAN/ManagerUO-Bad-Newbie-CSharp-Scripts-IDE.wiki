[Українська](API-UO-GetWordCount) · [Русский](RU-API-UO-GetWordCount) · [English](EN-API-UO-GetWordCount) · [Deutsch](DE-API-UO-GetWordCount) · [Français](FR-API-UO-GetWordCount) · [Italiano](IT-API-UO-GetWordCount) · [Español](ES-API-UO-GetWordCount) · [繁體中文](ZH-TW-API-UO-GetWordCount) · [日本語](JA-API-UO-GetWordCount) · [한국어](KO-API-UO-GetWordCount)

# UO.GetWordCount

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.GetWordCount(object? arg0);
int UO.GetWordCount(object? arg0, object? arg1);
```

비어 있지 않은 텍스트 필드의 수를 셉니다. 구문 분석하기 전에 좌표 수를 확인하고 목록 열거 범위를 결정할 수 있습니다.

## 매개변수

- `value` — 소스 문자열. 이 기능은 전송된 텍스트를 정확하게 구문 분석합니다. 잡지, 파일, 장비 또는 세계를 자체적으로 읽지 않습니다.
- `delimiter` — 선택적 구분 기호입니다. "" 또는 단일 공백 ​​" "이 없으면 텍스트는 탭과 줄 바꿈을 포함한 유니코드 공백 문자로 구분됩니다. 또 다른 구분 기호는 전체의 정확한 순서입니다. "::"는 모든 콜론이 아니라 연속된 두 개의 콜론을 의미합니다. 빈 부품은 폐기됩니다. 비어 있지 않은 부분은 잘리지 않습니다.

## 반환값

int — 비어 있지 않은 부분의 수. 빈 문자열과 구분된 문자열만 있으면 0가 생성됩니다. 이는 bool이 아닌 카운터입니다. 2도 유효한 결과입니다. 개수 확인 > 0 또는 필요한 정확한 수량을 확인하세요.

## 동작

- 패키지나 게임 작업 없이 로컬에서 작동합니다. GetWord 및 UO.GetWord는 동일한 핸들러를 호출합니다. GetWordCount 및 UO.GetWordCount도 동일합니다. 호출할 때마다 전체 텍스트가 다시 분할됩니다. 루프에서 수량을 미리 저장하십시오. 대규모 반복 구문 분석의 경우 이미 구문 분석된 필드를 배열에 저장하는 것이 좋습니다. 이것은 CSV 파서가 아닙니다. 따옴표는 구분 기호를 보호하지 않으며 빈 열은 손실됩니다.
- GetWord · GetWordCount · IsNumeric

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. UO.GetWordCount - 1 - 직접 스크립트

**매개변수와 실행 흐름:**

- HasPoint는 "1445 1690 0"를 허용합니다. 각각 정확히 세 단어와 숫자 텍스트가 필요하며 1를 반환합니다. 그렇지 않으면 0. 이는 지도의 유효성, 좌표 경계 또는 통행 가능성이 아닌 형식의 확인일 뿐입니다. GetWordCount는 3을 반환하고 bool는 도우미를 반환합니다.
- HasPoint는 IsNumeric 자체가 허용할 수 있는 NaN 및 무한대를 추가로 거부합니다. 분수 유한 숫자가 허용됩니다. 이동 전, 게임 전체 좌표에 대한 별도의 확인이 필요합니다.

```csharp
return HasPoint("1445 1690 0");

dynamic HasPoint(dynamic text)
{
    if (Truth(UO.GetWordCount(text) != 3))
    {
        return 0;
    }
    var i = 0;
    while (Truth(i < 3))
    {
        if (!(Truth(IsNumeric(UO.GetWord(text, i)))))
        {
            return 0;
        }
        var value = Convert.ToString(Convert.ToDouble(UO.GetWord(text, i)));
        if (Truth(value == "NaN") || Truth(value == "Infinity") || Truth(value == "-Infinity"))
        {
            return 0;
        }
        i = i + 1;
    }
    return 1;
}

bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. UO.GetWordCount — 2 — 스크립트 기능

**매개변수와 실행 흐름:**

- JoinPriorities는 "mage||tank|archer|"를 얻습니다. 비어 있지 않은 세 개의 요소를 한 번 계산하고, 인덱스 0..2를 반복하고 "mage > Tank > Archer"를 반환합니다. 시작, 끝 및 반복 | 별도의 우선순위를 만들지 마세요.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    return JoinPriorities("mage||tank|archer|");
    return null;
}

dynamic JoinPriorities(dynamic names)
{
    var count = UO.GetWordCount(names, "|");
    var i = 0;
    var result = "";
    while (Truth(i < count))
    {
        if (Truth(i > 0))
        {
            result = result + " > ";
        }

        result = result + UO.GetWord(names, i, "|");
        i = i + 1;
    }

    return result;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. UO.GetWordCount - 3 - 시나리오 수업

**매개변수와 실행 흐름:**

- CountPlaces는 "Britain::Bank:west::"를 얻습니다. :: 구분 기호는 두 개의 필드를 제공하고 뒤따르는 빈 필드는 제거됩니다. 결과는 2입니다. 단일: Bank:west는 내부에서 텍스트를 분할하지 않습니다. 이는 클라이언트의 도시 목록이 아니라 설정 형식의 예입니다.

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
        return CountPlaces("Britain::Bank:west::");
        return null;
    }

    dynamic CountPlaces(dynamic text)
    {
        return UO.GetWordCount(text, "::");
    }
}
```
