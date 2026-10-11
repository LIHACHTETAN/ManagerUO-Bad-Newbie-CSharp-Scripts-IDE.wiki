[Українська](API-UO-GetWord) · [Русский](RU-API-UO-GetWord) · [English](EN-API-UO-GetWord) · [Deutsch](DE-API-UO-GetWord) · [Français](FR-API-UO-GetWord) · [Italiano](IT-API-UO-GetWord) · [Español](ES-API-UO-GetWord) · [繁體中文](ZH-TW-API-UO-GetWord) · [日本語](JA-API-UO-GetWord) · [한국어](KO-API-UO-GetWord)

# UO.GetWord

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
string UO.GetWord(object? arg0, object? arg1);
string UO.GetWord(object? arg0, object? arg1, object? arg2);
```

텍스트에서 단일 단어나 필드를 가져옵니다. 좌표, 우선순위 목록 또는 저장된 스크립트 설정을 구문 분석하는 데 유용합니다.

## 매개변수

- `value` — 소스 문자열. 이 기능은 전송된 텍스트를 정확하게 구문 분석합니다. 잡지, 파일, 장비 또는 세계를 자체적으로 읽지 않습니다.
- `wordIndex` — 0 단어의 전체 인덱스: 0가 첫 번째이고, 1가 두 번째입니다. 음수 인덱스와 단어 수 이상의 인덱스는 빈 문자열을 반환합니다.
- `delimiter` — 선택적 구분 기호입니다. "" 또는 단일 공백 ​​" "이 없으면 텍스트는 탭과 줄 바꿈을 포함한 유니코드 공백 문자로 구분됩니다. 또 다른 구분 기호는 전체의 정확한 순서입니다. "::"는 모든 콜론이 아니라 연속된 두 개의 콜론을 의미합니다. 빈 부품은 폐기됩니다. 비어 있지 않은 부분은 잘리지 않습니다.

## 반환값

string — 비어 있지 않은 부분을 선택하거나 색인이 없는 경우 ""입니다. ID, type 또는 숫자가 아닌 텍스트입니다. 숫자의 경우 IsNumeric를 별도로 확인하고 값을 변환하세요.

## 동작

- 패키지나 게임 작업 없이 로컬에서 작동합니다. GetWord 및 UO.GetWord는 동일한 핸들러를 호출합니다. GetWordCount 및 UO.GetWordCount도 동일합니다. 호출할 때마다 전체 텍스트가 다시 분할됩니다. 루프에서 수량을 미리 저장하십시오. 대규모 반복 구문 분석의 경우 이미 구문 분석된 필드를 배열에 저장하는 것이 좋습니다. 이것은 CSV 파서가 아닙니다. 따옴표는 구분 기호를 보호하지 않으며 빈 열은 손실됩니다.
- GetWord · GetWordCount · IsNumeric

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. UO.GetWord - 1 - 직접 스크립트

**매개변수와 실행 흐름:**

- ReadX는 "move 1445 1690" 문자열을 받습니다. 세 단어와 이름 이동을 테스트합니다. 색인 1는 X를 선택합니다. IsNumeric는 텍스트를 확인하고 변환합니다. ToInt32은 1445을 반환합니다. 이것은 설정에 대한 분석일 뿐입니다. 캐릭터가 움직이지 않습니다. 양식이 올바르지 않으면 -1가 반환됩니다.
- ReadX에서는 또한 Convert.ToInt32 전에 0..65535 범위의 전체 X가 필요합니다. NaN, 무한대 및 분수 X는 거부됩니다. Y는 여기서 테스트되지 않았습니다.

```csharp
return ReadX("move   1445 1690");

dynamic ReadX(dynamic text)
{
    if (Truth(UO.GetWordCount(text) != 3))
    {
        return -1;
    }
    if (Truth(UO.GetWord(text, 0) != "move"))
    {
        return -1;
    }
    var xText = UO.GetWord(text, 1);
    if (!(Truth(IsNumeric(xText))))
    {
        return -1;
    }
    var x = Convert.ToDouble(xText);
    if (Truth(Convert.ToString(x) == "NaN") || Truth(x < 0) || Truth(x > 65535))
    {
        return -1;
    }
    if (Truth(x != Math.Truncate(x)))
    {
        return -1;
    }
    return Convert.ToInt32(x);
}

bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. UO.GetWord — 2 — 스크립트 기능

**매개변수와 실행 흐름:**

- PriorityAt는 "mage||tank|archer|" 목록을 얻습니다. 그리고 인덱스=1. 구분자 | 빈 요소를 버리므로 결과는 탱크입니다. 이름은 임의적입니다. 여기서는 ClassMask을 등록하거나 옷을 확인하지 않습니다. 계산하고 선택할 때 동일한 분할 규칙을 사용하십시오.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    return PriorityAt("mage||tank|archer|", 1);
    return null;
}

dynamic PriorityAt(dynamic names, dynamic index)
{
    return UO.GetWord(names, index, "|");
}
```

### 3. UO.GetWord - 3 - 시나리오 수업

**매개변수와 실행 흐름:**

- ReadPlace는 "Britain::Bank:west"를 정확한 구분 기호 ::로 나눕니다. 인덱스 1는 Bank:west를 반환하며 내부 단일 콜론은 그대로 둡니다. 비어 있지 않은 부분이 정확히 두 개가 아닌 경우 도우미는 ""를 반환합니다. 부품 주위의 공간은 보존됩니다.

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
        return ReadPlace("Britain::Bank:west");
        return null;
    }

    dynamic ReadPlace(dynamic text)
    {
        if (Truth(UO.GetWordCount(text, "::") != 2))
        {
            return "";
        }

        return UO.GetWord(text, 1, "::");
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
