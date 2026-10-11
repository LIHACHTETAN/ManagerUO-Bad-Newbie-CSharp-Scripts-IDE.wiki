[Українська](API-UO-Snap) · [Русский](RU-API-UO-Snap) · [English](EN-API-UO-Snap) · [Deutsch](DE-API-UO-Snap) · [Français](FR-API-UO-Snap) · [Italiano](IT-API-UO-Snap) · [Español](ES-API-UO-Snap) · [繁體中文](ZH-TW-API-UO-Snap) · [日本語](JA-API-UO-Snap) · [한국어](KO-API-UO-Snap)

# UO.Snap

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.Snap();
int UO.Snap(object? arg0);
int UO.Snap(object? arg0, object? arg1);
int UO.Snap(object? arg0, object? arg1, object? arg2);
```

클라이언트 그래픽 창의 스냅샷을 저장합니다.

## 매개변수

- `name` — 선택적 파일 이름. .jpg/.jpeg는 JPEG를 선택하고, 기타/없음은 PNG를 선택합니다. 이름의 디렉토리가 제거됩니다. 기본 이름만 사용됩니다.
- `file` — 선택적 파일 이름. .jpg/.jpeg는 JPEG를 선택하고, 기타/없음은 PNG를 선택합니다. 이름의 디렉토리가 제거됩니다. 기본 이름만 사용됩니다.
- `quality` — 선택 사항 int, 기본값은 100, 1..100로 제한됩니다. JPEG에 영향을 미칩니다. PNG는 손실 품질을 사용하지 않습니다.
- `includeUI` - 선택 사항 bool, 기본값 true. false는 UI 없이 세계/조명을 그립니다.

## 반환값

숫자 플래그 int: 1 - 이미지 파일이 저장됨, 0 - 캡처/쓰기 오류. 그래픽 창이 없으면 RequireGameView는 TakeScreenshot 이전에 오류를 발생시킵니다.

## 동작

- TakeScreenshot는 ExecutablePath/Data/Client/Screenshots에 기록하고, 잘못된 이름 문자를 삭제하고, 비어 있는 경우 자동으로 날짜별로 이름을 선택하고, 기존 파일이 있는 경우 _2/_3을 추가합니다. 임의의 절대 경로는 사용되지 않습니다.
- UI를 사용하면 백버퍼를 읽습니다. UI 없이 RenderTarget2D를 만들고 세상을 렌더링합니다. JPEG는 복원을 통해 FNA_GRAPHICS_JPEG_SAVE_QUALITY를 임시로 설정합니다. PNG SaveAsPng. TakeScreenshot 내부의 오류는 기록되어 0로 표시됩니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 클라이언트 그래픽 창의 스냅샷을 저장합니다.

```csharp
UO.Print(UO.Snap());
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- TakeScreenshot는 ExecutablePath/Data/Client/Screenshots에 기록하고, 잘못된 이름 문자를 삭제하고, 비어 있는 경우 자동으로 날짜별로 이름을 선택하고, 기존 파일이 있는 경우 _2/_3을 추가합니다. 임의의 절대 경로는 사용되지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.Snap("manual-example.jpg", 85));
    return null;
}
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- UI를 사용하면 백버퍼를 읽습니다. UI 없이 RenderTarget2D를 만들고 세상을 렌더링합니다. JPEG는 복원을 통해 FNA_GRAPHICS_JPEG_SAVE_QUALITY를 임시로 설정합니다. PNG SaveAsPng. TakeScreenshot 내부의 오류는 기록되어 0로 표시됩니다.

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
        UO.Print(UO.Snap("manual-world.png", 100, false));
        return null;
    }
}
```
