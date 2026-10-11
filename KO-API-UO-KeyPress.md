[Українська](API-UO-KeyPress) · [Русский](RU-API-UO-KeyPress) · [English](EN-API-UO-KeyPress) · [Deutsch](DE-API-UO-KeyPress) · [Français](FR-API-UO-KeyPress) · [Italiano](IT-API-UO-KeyPress) · [Español](ES-API-UO-KeyPress) · [繁體中文](ZH-TW-API-UO-KeyPress) · [日本語](JA-API-UO-KeyPress) · [한국어](KO-API-UO-KeyPress)

# UO.KeyPress

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.KeyPress(object? arg0);
void UO.KeyPress(object? arg0, object? arg1);
void UO.KeyPress(object? arg0, object? arg1, object? arg2);
```

하나 이상의 가상 키 누르기를 합성합니다.

## 매개변수

- `key` - int 가상 키 Windows, byte로 축소되었습니다. 문자열도 아니고 ID 대상도 아닙니다.
- `count` — 선택적 반복 횟수, 기본값 1. 0/음수 - 누르거나 기다리지 않습니다.
- `delay` - 마지막 버튼을 포함하여 각 버튼을 누른 후 밀리초 동안 일시 중지할 수 있습니다. 기본값은 105입니다. 브리지를 통해 전송됩니다.Wait 이 기능에 의한 추가 제한은 없습니다.

## 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- Press는 모든 양식을 KeyPress로 전달합니다. KeyPress 루프 카운트 실행>0: 브리지.KeyPress(키), 브리지.Wait(지연), 카운트--. Bridge는 user32 keybd_event를 다운/업으로 보냅니다.
- 입력 포커스가 있는 개방형 그래픽 ClassicUO이 필요합니다. 그렇지 않으면 RequireGameInput에서 오류가 발생합니다. 클릭은 현재 인터페이스/매크로를 처리하며 서버 명령의 결과는 반환되지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 하나 이상의 가상 키 누르기를 합성합니다.

```csharp
UO.KeyPress(0x70);
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- Press는 모든 양식을 KeyPress로 전달합니다. KeyPress 루프 카운트 실행>0: 브리지.KeyPress(키), 브리지.Wait(지연), 카운트--. Bridge는 user32 keybd_event를 다운/업으로 보냅니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.KeyPress(0x70, 2, 250);
    return null;
}
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 입력 포커스가 있는 개방형 그래픽 ClassicUO이 필요합니다. 그렇지 않으면 RequireGameInput에서 오류가 발생합니다. 클릭은 현재 인터페이스/매크로를 처리하며 서버 명령의 결과는 반환되지 않습니다.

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
        UO.KeyPress(0x70, 0);
        UO.Print("Zero count sends no key");
        return null;
    }
}
```
