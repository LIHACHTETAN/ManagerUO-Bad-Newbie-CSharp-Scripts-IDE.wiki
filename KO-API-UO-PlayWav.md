[Українська](API-UO-PlayWav) · [Русский](RU-API-UO-PlayWav) · [English](EN-API-UO-PlayWav) · [Deutsch](DE-API-UO-PlayWav) · [Français](FR-API-UO-PlayWav) · [Italiano](IT-API-UO-PlayWav) · [Español](ES-API-UO-PlayWav) · [繁體中文](ZH-TW-API-UO-PlayWav) · [日本語](JA-API-UO-PlayWav) · [한국어](KO-API-UO-PlayWav)

# UO.PlayWav

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.PlayWav(object? arg0);
```

로컬 오디오 파일을 재생합니다.

## 매개변수

- `file` — 오디오 파일의 경로입니다. 절대 경로는 유지되고 상대 경로는 CUOEEnviroment.ExecutablePath에서 확인됩니다. 확장자 자체는 확인되지 않습니다. 파일은 SoundEffect.FromStream로 표시됩니다.
- `FileName` — 오디오 파일의 경로입니다. 절대 경로는 유지되고 상대 경로는 CUOEEnviroment.ExecutablePath에서 확인됩니다. 확장자 자체는 확인되지 않습니다. 파일은 SoundEffect.FromStream로 표시됩니다.

## 반환값

숫자 플래그 int: 1 - sound.Play() 허용, 0 - 파일 없음, 재생 실패 또는 오류 발생. 이것이 재생의 끝이 아닙니다.

## 동작

- Bridge는 읽기 위해 파일을 열고, SoundEffect.FromStream를 디코딩하고, 수신된 사운드를 제한된 _sounds 목록에 저장하고, 제한에 도달하면 오래된 사운드를 삭제/폐기합니다.
- 파일/오류가 없으면 메시지가 표시되고 결과는 0입니다. 이 명령은 사운드가 끝날 때까지 기다리지 않으며 파일을 서버로 전송하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 로컬 오디오 파일을 재생합니다.

```csharp
UO.Print(UO.PlayWav("alert.wav"));
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- Bridge는 읽기 위해 파일을 열고, SoundEffect.FromStream를 디코딩하고, 수신된 사운드를 제한된 _sounds 목록에 저장하고, 제한에 도달하면 오래된 사운드를 삭제/폐기합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.PlayWav("C:\\UO Sounds\\alert.wav"));
    return null;
}
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 파일/오류가 없으면 메시지가 표시되고 결과는 0입니다. 이 명령은 사운드가 끝날 때까지 기다리지 않으며 파일을 서버로 전송하지 않습니다.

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
        var accepted = UO.PlayWav("alert.wav");
        if (Truth(accepted == 0))
        {
            UO.Print("Audio file could not be played");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
