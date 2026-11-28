[Українська](API-UO-TargetToTile) · [Русский](RU-API-UO-TargetToTile) · [English](EN-API-UO-TargetToTile) · [Deutsch](DE-API-UO-TargetToTile) · [Français](FR-API-UO-TargetToTile) · [Italiano](IT-API-UO-TargetToTile) · [Español](ES-API-UO-TargetToTile) · [繁體中文](ZH-TW-API-UO-TargetToTile) · [日本語](JA-API-UO-TargetToTile) · [한국어](KO-API-UO-TargetToTile)

# UO.TargetToTile

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.TargetToTile(object? tile, object? x, object? y, object? z);
```

타일 ​​좌표를 사용하여 이미 활성화된 서버 대상에 즉시 응답합니다.

## 매개변수

- `tile` - 그래픽/type 타일, 0..65535, serial 아님. 0은 지정된 그래픽이 없는 좌표 대상을 나타냅니다.
- `x` — 현재 지도의 세계 X 좌표 0..65535. 이는 화면 픽셀이나 검프 좌표가 아닙니다.
- `y` — 현재 지도의 세계 Y 좌표 0..65535.
- `z` - 네트워크 대상 사용을 위한 게임 포인트 높이 -128..127. 이것은 바닥이나 장비의 층이 아닙니다.

## 반환값

void - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false, serial 또는 type로 사용하지 마세요. 메타데이터 object? 호환되는 양식의 경우 실제 결과는 변경되지 않습니다 void.

## 동작

- 활성 서버 커서가 없으면 아무 작업도 수행하지 않으며 지연된 응답을 생성하지 않습니다. 사전 준비는 WaitTargetObject/WaitTargetTile/WaitTargetXYZ를 사용하세요.
- 로컬 ClientRequest* 및 기타 콜백 사이트는 이 명령으로 처리되지 않습니다.
- graphic=0인 대상에는 십자선이 필요합니다. 물체 시력은지면을 받아들이지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.TargetToTile");
UO.TargetToTile(0x0CCA, 1445, 1690, 0);
```

### 1. 열린 시야에 답장 - 직접 스크립트

**매개변수와 실행 흐름:**

- 매개변수는 실제 점의 예를 제공합니다. 좌표와 graphic를 원하는 값으로 바꿉니다.
- 향후 범위 대기열에는 아무것도 추가되지 않습니다.

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToTile(0x0CCA, 1445, 1690, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 먼저 시력을 기다립니다 - 스크립트 기능

**매개변수와 실행 흐름:**

- 3000 — 최대 대기 시간(밀리초); 시야를 요청한 작업은 이전에 수행되어야 합니다.
- 이 명령은 시야가 나타난 후에만 호출됩니다. 게임 작업은 서버 오류로 끝날 수 있습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.WaitForTarget(3000)))
    {
        UO.TargetToTile(0x0CCA, 1445, 1690, 0);
    }
    else
    {
        UO.Print("Target timeout");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 지연된 응답 확인 - 스크립트 클래스

**매개변수와 실행 흐름:**

- CancelTarget 기존 사이트를 닫고 대기열을 지웁니다.
- 새로운 범위가 없으면 도전은 기대를 불러일으키지 않습니다. 다른 스크립트가 변경하지 않는 한 대기열 출력은 0로 유지됩니다.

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
        UO.CancelTarget();
        UO.TargetToTile(0x0CCA, 1445, 1690, 0);
        UO.Print("Queued: " + Convert.ToString(UO.IsWaitTargetActive()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

### `UO.TargetToTile(tile, x, y, z)` — `UO.TargetToTile(Any,Any,Any,Any)`

**매개변수:** `tile` (Any), `x` (Any), `y` (Any), `z` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-2#helper-24ad0fd53c70d6a9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetToTile`](KO-Runtime-Helpers-7#helper-78aa6e9faffa305f): `bridge.TargetToTile(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "targettotile":

                    bridge.TargetToTile(Arg(0), Arg(1), Arg(2), Arg(3)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
