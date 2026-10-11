[Українська](API-UO-Inj2EUO) · [Русский](RU-API-UO-Inj2EUO) · [English](EN-API-UO-Inj2EUO) · [Deutsch](DE-API-UO-Inj2EUO) · [Français](FR-API-UO-Inj2EUO) · [Italiano](IT-API-UO-Inj2EUO) · [Español](ES-API-UO-Inj2EUO) · [繁體中文](ZH-TW-API-UO-Inj2EUO) · [日本語](JA-API-UO-Inj2EUO) · [한국어](KO-API-UO-Inj2EUO)

# UO.Inj2EUO

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
string UO.Inj2EUO(object? arg0);
```

EasyUO의 경우 32비트 숫자 serial를 문자 A..Z로 인코딩합니다.

## 매개변수

- `serialValue` — NumberConversions.ToInt까지의 숫자, 비트가 보존된 부호 없는 uint. 별칭의 경우 먼저 GetSerial/Hex2Int를 얻으세요.

## 반환값

string는 A=0..Z=25인 일반적인 기본 숫자 26입니다. 0은 "A"를 제공합니다. 이는 16진수나 개체 이름이 아닙니다.

## 동작

- 알고리즘은 문자 A + 값 % 26를 왼쪽에 삽입하고 uint를 26로 0으로 나눕니다. 이는 Excel A1 열 번호가 아닌 프로젝트 자체 변환입니다.
- EUO2Inj는 16진수 문자열로 역변환을 수행합니다. 인코딩은 객체를 생성하지 않으며 클라이언트에서 객체를 요청하지도 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- EasyUO의 경우 32비트 숫자 serial를 문자 A..Z로 인코딩합니다.

```csharp
UO.Print(UO.Inj2EUO(0));
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 알고리즘은 문자 A + 값 % 26를 왼쪽에 삽입하고 uint를 26로 0으로 나눕니다. 이는 Excel A1 열 번호가 아닌 프로젝트 자체 변환입니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.Inj2EUO(26));
    UO.Print(UO.Inj2EUO(25));
    return null;
}
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- EUO2Inj는 16진수 문자열로 역변환을 수행합니다. 인코딩은 객체를 생성하지 않으며 클라이언트에서 객체를 요청하지도 않습니다.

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
        var value = UO.Hex2Int("0x40001234");
        var encoded = UO.Inj2EUO(value);
        UO.Print(encoded);
        UO.Print(UO.EUO2Inj(encoded));
        return null;
    }
}
```
