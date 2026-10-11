[Українська](API-UO-GetNotoriety) · [Русский](RU-API-UO-GetNotoriety) · [English](EN-API-UO-GetNotoriety) · [Deutsch](DE-API-UO-GetNotoriety) · [Français](FR-API-UO-GetNotoriety) · [Italiano](IT-API-UO-GetNotoriety) · [Español](ES-API-UO-GetNotoriety) · [繁體中文](ZH-TW-API-UO-GetNotoriety) · [日本語](JA-API-UO-GetNotoriety) · [한국어](KO-API-UO-GetNotoriety)

# UO.GetNotoriety

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.GetNotoriety();
int UO.GetNotoriety(object? arg0);
```

클라이언트 모델에서 캐릭터의 평판을 읽습니다.

## 매개변수

- `id` — 지정된 단일 매개변수 형식의 선택적 개체: serial 숫자/16진수 문자열, "self", "lasttarget" 또는 이름 AddObject. 이것은 graphic/type이 아닙니다. 논쟁이 없으면 자신의 성격이 읽혀집니다. 다른 객체를 읽기 전에 UO.Exists를 확인하세요. 알 수 없는 이름은 범위를 열지 않습니다.
- `ObjID` — 지정된 단일 매개변수 형식의 선택적 개체: serial 숫자/16진수 문자열, "self", "lasttarget" 또는 이름 AddObject. 이것은 graphic/type이 아닙니다. 논쟁이 없으면 자신의 성격이 읽혀집니다. 다른 객체를 읽기 전에 UO.Exists를 확인하세요. 알 수 없는 이름은 범위를 열지 않습니다.

## 반환값

int — 0=알 수 없음, 1=무죄, 2=동맹, 3=회색, 4=범죄자, 5=적, 6=살인자, 7=무적입니다. 이는 hue, 카르마 또는 명성이 아닌 상태 코드입니다. 알 수 없음 mobile는 0을 제공합니다.

## 동작

- 이미 수신된 로컬 데이터를 읽습니다. 요청은 공개 상태가 아니며 서버가 업데이트를 보내도록 강제하지 않습니다. 사망, 맵 전환 또는 객체 삭제 후 두 호출 사이에 값이 변경될 수 있습니다.
- 이는 읽기 기능입니다. 결과를 변수에 할당하면 스냅샷이 저장됩니다. 캐릭터의 특성은 바뀌지 않습니다. 이름은 대소문자를 구분하지 않습니다. 필요한 수의 인수와 함께 표시된 형식을 정확하게 사용하십시오.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 캐릭터의 현재 값 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없는 호출은 self를 참조합니다. 캐릭터의 평판은 가치로 저장됩니다.
- Convert.ToString는 출력할 숫자를 변환하며 결과의 의미를 변경하지 않습니다.

```csharp
var value = UO.GetNotoriety();
UO.Print("GetNotoriety: " + Convert.ToString(value));
```

### 2. 응용 프로그램 유효성 검사에 값 사용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 인수 없이 값을 한 번 읽습니다. 캐릭터의 평판은 표시된 계산이나 조건에 사용됩니다.
- 숫자 임계값은 스크립트 조건의 예이며 새로운 클라이언트 제한이 아닙니다. 필드에는 위에 설명된 서버 단위 및 제한 사항이 저장됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetNotoriety();
    if (Truth(value == 3) || Truth(value == 4))
    {
        UO.Print("Gray or criminal notoriety");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 선택한 객체의 속성 읽기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 단일 인수는 개체 lasttarget를 선택합니다. 해당 serial는 클라이언트에 알려져야 합니다. 그래픽/type는 여기로 전송되지 않습니다.
- Exists가 양수인 경우에도 다른 객체의 데이터를 알 수 없을 수 있습니다. 가방 속 아이템의 좌표는 월드 포인트가 아닌 컨테이너의 위치를 ​​구합니다.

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
            var targetValue = UO.GetNotoriety("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(targetValue));
        }
        else
        {
            UO.Print("Target is not loaded");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
