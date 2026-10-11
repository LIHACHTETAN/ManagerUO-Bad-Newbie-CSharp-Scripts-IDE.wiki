[Українська](API-UO-MakeFakeItem) · [Русский](RU-API-UO-MakeFakeItem) · [English](EN-API-UO-MakeFakeItem) · [Deutsch](DE-API-UO-MakeFakeItem) · [Français](FR-API-UO-MakeFakeItem) · [Italiano](IT-API-UO-MakeFakeItem) · [Español](ES-API-UO-MakeFakeItem) · [繁體中文](ZH-TW-API-UO-MakeFakeItem) · [日本語](JA-API-UO-MakeFakeItem) · [한국어](KO-API-UO-MakeFakeItem)

# UO.MakeFakeItem

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.MakeFakeItem(object? arg0);
void UO.MakeFakeItem(object? arg0, object? arg1);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

로컬 클라이언트 항목만 생성하거나 수정합니다.

## 매개변수

- `type` - 필수 graphic 1..65535; 이름이 지정되지 않은 type부터 ResolveType까지: 이 레거시 브랜치는 Arg/int를 사용합니다.
- `serial` - 선택사항 serial 항목입니다. 0(기본값)은 0x7FFEFFFF 주변의 로컬 범위에서 무료 ID를 할당합니다. 명시적 항목 serial는 이미 로드된 항목과 일치하고 로컬 모델을 변경할 수 있습니다.
- `count` - 선택 수량, 기본값 1. 양성이 아닌 것은 1가 됩니다. 최대 65535.
- `color` - 선택 사항 hue, 기본값 0; 0..65535로 제한됩니다.
- `x` — 선택적 세계 좌표, 기본값 self; 부정적인 것들은 self를 사용한 다음 0..65535로 제한합니다. Z는 항상 현재 플레이어입니다.Z.
- `y` — 선택적 세계 좌표, 기본값 self; 부정적인 것들은 self를 사용한 다음 0..65535로 제한합니다. Z는 항상 현재 플레이어입니다.Z.

## 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- CreateFakeItem에는 플레이어가 필요하며 유효한 graphic/item serial이 필요합니다. GetOrCreateItem은 로컬 모델을 반환합니다. 컨테이너에 있으면 연결을 삭제합니다. ground 컨테이너 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true 할당, IsDamageable=false 및 IsMulti=false.
- Legacy 명령은 반환된 serial를 삭제합니다. 0가 오류 메시지를 표시하는 경우. 서버는 아이템을 생성하지 않습니다. 액션은 실제 아이템, 전리품 또는 양도 권한을 제공하지 않습니다. 예를 들어 serial=0를 그대로 둡니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 로컬 클라이언트 항목만 생성하거나 수정합니다.

```csharp
UO.MakeFakeItem(0x0E21);
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- CreateFakeItem에는 플레이어가 필요하며 유효한 graphic/item serial이 필요합니다. GetOrCreateItem은 로컬 모델을 반환합니다. 컨테이너에 있으면 연결을 삭제합니다. ground 컨테이너 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true 할당, IsDamageable=false 및 IsMulti=false.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MakeFakeItem(0x0E21, 0, 5, 0);
    return null;
}
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Legacy 명령은 반환된 serial를 삭제합니다. 0가 오류 메시지를 표시하는 경우. 서버는 아이템을 생성하지 않습니다. 액션은 실제 아이템, 전리품 또는 양도 권한을 제공하지 않습니다. 예를 들어 serial=0를 그대로 둡니다.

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
        UO.MakeFakeItem(0x0E21, 0, 1, 0, UO.GetX(), UO.GetY());
        return null;
    }
}
```
