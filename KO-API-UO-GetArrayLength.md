[Українська](API-UO-GetArrayLength) · [Русский](RU-API-UO-GetArrayLength) · [English](EN-API-UO-GetArrayLength) · [Deutsch](DE-API-UO-GetArrayLength) · [Français](FR-API-UO-GetArrayLength) · [Italiano](IT-API-UO-GetArrayLength) · [Español](ES-API-UO-GetArrayLength) · [繁體中文](ZH-TW-API-UO-GetArrayLength) · [日本語](JA-API-UO-GetArrayLength) · [한국어](KO-API-UO-GetArrayLength)

# UO.GetArrayLength

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GetArrayLength(object? arg0);
```

제한된 반복과 안전한 인덱스 읽기를 위해 즉시 배열 셀을 계산합니다.

## 매개변수

## 반환값

int >= 0. 빈 배열과 다른 종류의 값은 0를 제공합니다. 결과만으로는 유형을 확인할 수 없습니다. 이는 bool도 아니고 마지막 지수도 아닌 수량입니다.

## 동작

- 로컬 확인: 서버에 요청을 보내지 않고 항목을 이동하거나 배열을 수정하지 않습니다. 예시에는 실시간 인벤토리가 아닌 교육 데이터가 포함되어 있습니다.
- 값 유형을 확인하고 순회 또는 합산 없이 Array.Length를 읽습니다. 변수 값(2)을 선언하면 빈 셀을 포함하여 인덱스 0..2라는 세 개의 셀이 생성됩니다.
- 중첩된 요소는 재귀적으로 계산되지 않습니다. 문자열의 경우 Len이 있고 목록/사전의 경우 Count이 있습니다. UO.GetArrayLength는 동일한 로컬 검사에 대해 호환되는 이름입니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 제한된 목록에서 수량 추가 - 직접 스크립트

**매개변수와 실행 흐름:**

- 변수 금액(2)을 선언하면 세 개의 항목이 생성됩니다. 루프는 인덱스 0..2를 반복하고 150를 반환합니다. 수량은 ArrayLength가 아닌 주기에 따라 추가됩니다.
- 로컬 확인: 서버에 요청을 보내지 않고 항목을 이동하거나 배열을 수정하지 않습니다. 예시에는 실시간 인벤토리가 아닌 교육 데이터가 포함되어 있습니다.

```csharp
dynamic[] amounts = new dynamic[checked((int)(2) + 1)];
amounts[0] = 50;
amounts[1] = 75;
amounts[2] = 25;
var total = 0;
for (int index = (int)(0); index <= UO.GetArrayLength(amounts) - 1; index += (int)(1))
{
    total += amounts[index];
}
return total;
```

### 2. 포인트와 좌표 필드를 별도로 계산 - 스크립트 기능

**매개변수와 실행 흐름:**

- 경로에는 2개의 배열 포인트가 있으며 각각 3개의 좌표 셀이 있습니다. 결과는 6이 아닌 2|3입니다. 캐릭터가 움직이지 않습니다.
- 로컬 확인: 서버에 요청을 보내지 않고 항목을 이동하거나 배열을 수정하지 않습니다. 예시에는 실시간 인벤토리가 아닌 교육 데이터가 포함되어 있습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] first = new dynamic[checked((int)(2) + 1)];
    first[0] = 100;
    first[1] = 200;
    first[2] = 0;
    dynamic[] second = new dynamic[checked((int)(2) + 1)];
    second[0] = 101;
    second[1] = 200;
    second[2] = 0;
    dynamic[] route = new dynamic[checked((int)(1) + 1)];
    route[0] = first;
    route[1] = second;
    return Convert.ToString(UO.GetArrayLength(route)) + "|" + Convert.ToString(UO.GetArrayLength(route[0]));
    return null;
}
```

### 3. 첫 번째 인덱스 확인 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이 줄은 0; Main은 인덱스에 액세스하기 전에 경로를 반환하지 않습니다. 검사는 빈 배열에도 적합하지만 이러한 경우를 구분하지 않습니다.
- 로컬 확인: 서버에 요청을 보내지 않고 항목을 이동하거나 배열을 수정하지 않습니다. 예시에는 실시간 인벤토리가 아닌 교육 데이터가 포함되어 있습니다.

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
        var route = "not an array";
        if (Truth(UO.GetArrayLength(route) == 0))
        {
            return "no route";
        }

        return route[0];
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
