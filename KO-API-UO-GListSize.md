[Українська](API-UO-GListSize) · [Русский](RU-API-UO-GListSize) · [English](EN-API-UO-GListSize) · [Deutsch](DE-API-UO-GListSize) · [Français](FR-API-UO-GListSize) · [Italiano](IT-API-UO-GListSize) · [Español](ES-API-UO-GListSize) · [繁體中文](ZH-TW-API-UO-GListSize) · [日本語](JA-API-UO-GListSize) · [한국어](KO-API-UO-GListSize)

# UO.GListSize

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.GListSize();
```

비어 있는지 확인하거나 무차별 대입을 제한하기 위해 임시 목록에서 명명된 항목의 수를 계산합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

int >= 0 — 스택에 있는 아이템이나 유닛의 수가 아니라 고유한 이름의 수입니다.

## 동작

- 목록은 런타임 인스턴스에 속합니다. 다른 스크립트 실행에는 자체 목록이 있습니다. GList는 공유된 프로필 간 저장소가 아닙니다. 이러한 명령은 파일을 쓰지 않으며 저장된 프로필 상태로 들어가지 않습니다. 새 런타임은 빈 목록을 가져옵니다. 또한 var/변수 선언도 아니고 UO.SetGlobal도 아닙니다.
- 새 이름이 끝에 추가됩니다. 대소문자를 구분하지 않는 이름을 반복하면 원래 위치에서 이름의 의미와 철자가 대체됩니다. 읽어도 아무것도 삭제되지 않습니다. 안정적인 색인이 필요한 경우 검색 도중에 레코드를 삭제하거나 추가할 수 없습니다.
- 작업은 로컬에서 수행됩니다. 패킷이 없고 개체 검색이 없으며 대기 시간이 없습니다. Set/이름을 순차적으로 검색합니다. 더 큰 세트의 경우 사전을 사용하십시오. 이 계열에서 하나의 키를 삭제하기 위한 별도의 명령은 없습니다. 지우기는 모든 항목을 지웁니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. GListSize - 1 - 직접 스크립트

**매개변수와 실행 흐름:**

- 빈 세트는 규칙이 처리되기 전에 절차를 중지합니다.

```csharp
UO.GListClear();
if (Truth(UO.GListSize() == 0))
{
    UO.Print("No batch rules; stop here");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. GListSize — 2 — 스크립트 기능

**매개변수와 실행 흐름:**

- 두 규칙은 인덱스 0 및 1에 대해 반복됩니다. i < Size 조건은 인덱스 2에 대한 액세스를 허용하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        var name = UO.GListPosName(i);
        var graphic = UO.GListPosValue(i);
        UO.Print(name + " | graphic: " + Convert.ToString(graphic));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. GListSize - 3 - 시나리오 수업

**매개변수와 실행 흐름:**

- 대체 BANDAGE는 이름 수를 늘리지 않습니다. 전후 크기는 2입니다.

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
        UO.GListClear();
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        var before = UO.GListSize();
        UO.GListSet("BANDAGE", 0x0E21);
        if (Truth(UO.GListSize() == before))
        {
            UO.Print("Existing rule updated without an extra entry");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
