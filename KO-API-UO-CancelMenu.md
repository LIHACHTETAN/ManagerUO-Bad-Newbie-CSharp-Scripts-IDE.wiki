[Українська](API-UO-CancelMenu) · [Русский](RU-API-UO-CancelMenu) · [English](EN-API-UO-CancelMenu) · [Deutsch](DE-API-UO-CancelMenu) · [Français](FR-API-UO-CancelMenu) · [Italiano](IT-API-UO-CancelMenu) · [Español](ES-API-UO-CancelMenu) · [繁體中文](ZH-TW-API-UO-CancelMenu) · [日本語](JA-API-UO-CancelMenu) · [한국어](KO-API-UO-CancelMenu)

# UO.CancelMenu

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.CancelMenu();
```

이전 클라이언트 서버 메뉴에서 등록된 모든 자동 후크를 제거합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

void - 반환 값이 없습니다.

## 동작

- ClearMenuHooks 관리자에게 전화를 겁니다. AutoMenu 및 WaitMenu를 포함한 단일 및 영구 선택 규칙이 제거됩니다. 이 명령은 이미 열려 있는 메뉴를 닫지 않습니다. CloseMenu가 이를 위해 사용됩니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.CancelMenu");
UO.CancelMenu();
```

### 1. 모든 후크 제거 - 직접 스크립트

**매개변수와 실행 흐름:**

- 제거는 전체 클라이언트 메뉴 후크 세트에 적용됩니다.

```csharp
UO.CancelMenu();
```

### 2. 작업 제한 AutoMenu - 스크립트 기능

**매개변수와 실행 흐름:**

- 후크는 즉시 제거됩니다. 미래에 일치하는 메뉴는 더 이상 자동으로 선택되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AutoMenu("Choose material", "Iron");
    UO.CancelMenu();
    return null;
}
```

### 3. 자동 선택을 중지하고 메뉴 닫기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 첫 번째 명령은 후크를 제거합니다. 두 번째는 열려 있는 이전 메뉴를 별도로 취소합니다.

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
        UO.CancelMenu();
        UO.CloseMenu();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

### `UO.CancelMenu()` — `UO.CancelMenu()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-6#helper-6b8a413e6e01e9de).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMenuHooks`](KO-Runtime-Helpers-4#helper-4093f957f4a9f620): `bridge.ClearMenuHooks()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "cancelmenu": bridge.ClearMenuHooks(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
