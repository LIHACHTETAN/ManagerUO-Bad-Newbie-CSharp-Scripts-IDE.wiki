[Українська](API-UO-Sound) · [Русский](RU-API-UO-Sound) · [English](EN-API-UO-Sound) · [Deutsch](DE-API-UO-Sound) · [Français](FR-API-UO-Sound) · [Italiano](IT-API-UO-Sound) · [Español](ES-API-UO-Sound) · [繁體中文](ZH-TW-API-UO-Sound) · [日本語](JA-API-UO-Sound) · [한국어](KO-API-UO-Sound)

# UO.Sound

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.Sound(object? arg0);
```

클라이언트 리소스의 ID에서 사운드를 재생합니다.

## 매개변수

- `soundId` - int ID 음원 UO; WAV로의 경로나 기간이 아닙니다.

## 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- ExecuteLegacyManualAlias는 bridge.PlaySound를 호출합니다. 여기서 RequireGameView("PlaySound").Audio.PlaySound(sound)는 게임 스레드에서 실행됩니다.
- 오디오가 포함된 열린 그래픽 창이 필요합니다. 누락된 오류 GUI로 인해 통화가 종료될 수 있습니다. 이 void 명령은 재생 결과를 반환하지 않습니다. 로컬 파일의 경우 PlayWav을 사용하세요.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 클라이언트 리소스의 ID에서 사운드를 재생합니다.

```csharp
UO.Sound(0x0040);
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteLegacyManualAlias는 bridge.PlaySound를 호출합니다. 여기서 RequireGameView("PlaySound").Audio.PlaySound(sound)는 게임 스레드에서 실행됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var soundId = 0x0040;
    UO.Sound(soundId);
    return null;
}
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 오디오가 포함된 열린 그래픽 창이 필요합니다. 누락된 오류 GUI로 인해 통화가 종료될 수 있습니다. 이 단위 명령은 재생 결과를 반환하지 않습니다. 로컬 파일의 경우 PlayWav을 사용하세요.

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
        UO.Sound(0x0040);
        UO.Wait(250);
        UO.Print("Sound request made");
        return null;
    }
}
```
