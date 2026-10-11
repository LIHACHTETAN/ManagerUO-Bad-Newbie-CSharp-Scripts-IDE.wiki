[Українська](API-UO-Info) · [Русский](RU-API-UO-Info) · [English](EN-API-UO-Info) · [Deutsch](DE-API-UO-Info) · [Français](FR-API-UO-Info) · [Italiano](IT-API-UO-Info) · [Español](ES-API-UO-Info) · [繁體中文](ZH-TW-API-UO-Info) · [日本語](JA-API-UO-Info) · [한국어](KO-API-UO-Info)

# UO.Info

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.Info();
void UO.Info(object? arg0);
```

로드된 아이템이나 캐릭터에 대한 정보를 표시합니다: serial, graphic/type, 색상, 객체의 좌표 및 속성.

## 매개변수

- `object` — 특정 항목/문자의 일련번호: 숫자, 16진수/10진수 문자열, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus 또는 저장된 이름 AddObject. 이것은 type이 아닙니다. 개체를 로드해야 합니다. 작업 전에 Exists를 확인하세요. 인수 없는 형식의 일반 절차에서는 lasttarget를 사용합니다. 대화형 명령은 마우스로 개체를 선택하라는 메시지를 표시합니다.

## 반환값

void - 반환 값이 없습니다. 결과는 serial, graphic/type, 수량 또는 true/false로 할당될 수 없습니다. 정보는 스크립트로 반환되지 않고 인터페이스/로그로 출력됩니다.

## 동작

- 개체 유형에 따라 추가 필드가 결정됩니다. 항목에는 컨테이너, 레이어, 금액이 있습니다. 캐릭터는 HP/Mana/Stamina, 악명 및 기타 상태를 갖습니다. 접근할 수 없는 개체는 다른 개체에 대한 정보가 아닌 메시지를 제공합니다.
- Info는 객체를 나타냅니다. InfoGump/InfoGumps - 서버 창으로, InfoTile - 지상/고정으로.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 스크립트에서 자신에 대한 정보 - 직접 스크립트

**매개변수와 실행 흐름:**

- object=self - 자신의 캐릭터.
- 텍스트가 저널로 출력됩니다. Info에는 반환 문자열이 없습니다.

```csharp
UO.Info("self");
```

### 2. 명명된 개체 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- 가슴은 AddObject를 통해 지정되어야 합니다. 가슴의 serial 입니다.
- Exists는 누락된 개체에 대한 정보를 요청하는 것을 방지합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("chest")))
    {
        UO.Info("chest");
    }
    else
    {
        UO.Print("Chest is not loaded");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 마지막 타겟과 별도의 독서 type - 시나리오 수업

**매개변수와 실행 흐름:**

- 이 절차에서 Info()는 lasttarget을 선택합니다.
- GetGraphic는 숫자 graphic/type를 별도로 반환합니다. Info 자체는 아무것도 반환하지 않습니다.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            UO.Info();
            var graphic = UO.GetGraphic("lasttarget");
            UO.Print(UO.Int2Hex(graphic));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
