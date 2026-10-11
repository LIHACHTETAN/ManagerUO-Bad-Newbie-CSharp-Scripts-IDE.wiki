[Українська](API-UO-SetEasyUO) · [Русский](RU-API-UO-SetEasyUO) · [English](EN-API-UO-SetEasyUO) · [Deutsch](DE-API-UO-SetEasyUO) · [Français](FR-API-UO-SetEasyUO) · [Italiano](IT-API-UO-SetEasyUO) · [Español](ES-API-UO-SetEasyUO) · [繁體中文](ZH-TW-API-UO-SetEasyUO) · [日本語](JA-API-UO-SetEasyUO) · [한국어](KO-API-UO-SetEasyUO)

# UO.SetEasyUO

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.SetEasyUO(object? arg0, object? arg1);
```

Windows 레지스트리 EasyUO에 문자열 값을 씁니다.

## 매개변수

- `number` — int 값 번호, *-접두사 없이 double 형식.
- `value` — ToString을 통한 텍스트; 전송된 상태로 저장됩니다.

## 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- Windows에서는 쓰기 권한 SetValue(decimalNumber,value,RegistryValueKind.string)이 있는 HKCU\Software\EasyUO를 열거나 생성합니다. 다른 OS에서는 메시지를 표시하고 기록하지 않습니다.
- 이는 현재 사용자 레지스트리의 외부 영구 항목이며, 범위가 지정된 전역 런타임이 아니며 게임 serial도 아닙니다. 이 기능은 레지스트리 액세스 오류를 숨기지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- Windows 레지스트리 EasyUO에 문자열 값을 씁니다.

```csharp
UO.SetEasyUO(9001, "manual-example");
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- Windows에서는 쓰기 권한 SetValue(decimalNumber,value,RegistryValueKind.String)이 있는 HKCU\Software\EasyUO를 열거나 생성합니다. 다른 OS에서는 메시지를 표시하고 기록하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetEasyUO(9001, "");
    return null;
}
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이는 현재 사용자 레지스트리의 외부 영구 항목이며, 범위가 지정된 전역 런타임이 아니며 게임 serial도 아닙니다. 이 기능은 레지스트리 액세스 오류를 숨기지 않습니다.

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
        UO.SetEasyUO(9001, "manual-example");
        UO.Print(UO.GetEasyUO(9001));
        return null;
    }
}
```
