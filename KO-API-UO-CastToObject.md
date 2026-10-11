[Українська](API-UO-CastToObject) · [Русский](RU-API-UO-CastToObject) · [English](EN-API-UO-CastToObject) · [Deutsch](DE-API-UO-CastToObject) · [Français](FR-API-UO-CastToObject) · [Italiano](IT-API-UO-CastToObject) · [Español](ES-API-UO-CastToObject) · [繁體中文](ZH-TW-API-UO-CastToObject) · [日本語](JA-API-UO-CastToObject) · [한국어](KO-API-UO-CastToObject)

# UO.CastToObject

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.CastToObject(object? arg0, object? arg1);
```

대기 중인 대상을 배치하고 이름이나 숫자 ID로 주문을 보냅니다.

## 매개변수

- `SpellName` - string 공백 대신 밑줄을 포함한 주문 이름 또는 브리지의 경우 숫자 ID.Cast.
- `ObjID` — self/backpack/lasttarget/저장된 객체의 객체 일련번호 또는 지원되는 이름입니다. 숫자 문자열과 0x 문자열은 런타임에 의해 해결됩니다.

## 반환값

int/boolean 결과 1 — 클라이언트가 Cast 요청을 수락했습니다. 0 — 요청이 거부되었습니다. 주문의 성공 여부는 서버에서 확인되지 않습니다.

## 동작

- 문자열 형식은 CastAtTarget를 거칩니다. 숫자 형식에서는 WaitTargetObject을 입력한 다음 브리지Cast를 입력합니다. Cast가 실패하면 보류 중인 대상이 취소됩니다. 승인되면 ticksSpell가 업데이트됩니다.
- Bridge는 비양성 spellId, 연결 없음 및 데드 문자를 거부합니다. 타이머는 캐스트의 끝이 아니라 전송을 표시합니다. 개체에 대한 영향의 결과는 서버에 따라 다릅니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 자신을 대접하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- Heal은 self를 다음 서버 커서의 대상으로 만듭니다.

```csharp
var accepted = UO.CastToObject("Heal", "self");
UO.Print(Convert.ToString(accepted));
```

### 2. 숫자 ID - 스크립트 기능

**매개변수와 실행 흐름:**

- 숫자 형식은 ID 4를 클라이언트에 전달합니다. 1는 요청을 보내는 것을 의미합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var accepted = UO.CastToObject(4, UO.Self());
    UO.Print(Convert.ToString(accepted));
    return null;
}
```

### 3. 선택한 개체 확인 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 로컬 존재 확인은 누락된 lasttarget 사용을 방지하는 데 도움이 됩니다.

## 주문 / 주문

[주문/주문](KO-Spell-Catalog)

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
        var target = UO.LastTarget();
        if (Truth(UO.Exists(target)))
        {
            var accepted = UO.CastToObject("Greater Heal", target);
            UO.Print(Convert.ToString(accepted));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
