[Українська](API-UO-UOSayColor) · [Русский](RU-API-UO-UOSayColor) · [English](EN-API-UO-UOSayColor) · [Deutsch](DE-API-UO-UOSayColor) · [Français](FR-API-UO-UOSayColor) · [Italiano](IT-API-UO-UOSayColor) · [Español](ES-API-UO-UOSayColor) · [繁體中文](ZH-TW-API-UO-UOSayColor) · [日本語](JA-API-UO-UOSayColor) · [한국어](KO-API-UO-UOSayColor)

# UO.UOSayColor

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.UOSayColor(object? arg0, object? arg1);
```

캐릭터의 일반적인 말을 서버에 보냅니다. 예를 들어 은행원에게 주소를 보내거나 애완동물에게 명령을 보냅니다.

## 매개변수

- `Color` - UO hue, RGB 아님. 숫자 또는 16진수 문자열. 브리지는 낮은 16 비트를 사용합니다. graphic/type와 혼동하지 마세요. 예시에서는 0x0044가 선택된 hue입니다. 프로토콜 버전 2.0.0 이상의 경우 클라이언트는 유니코드 음성을 보냅니다. 나이가 많은 사람의 경우 - ASCII 연설. SayU이라는 이름은 이전 프로토콜을 유니코드로 강제 지정하지 않습니다. 뚜렷한 색상이 없으면 프로필의 SpeechHue가 촬영됩니다. UO.UOSayColor의 0xFFFF도 이 색상을 선택합니다. 텍스트가 서버로 전송되지만 스크립트는 이를 코드로 실행하지 않습니다.

## 반환값

반환 유형이 `void`인 메서드에 대한 호출은 독립 실행형 문 C#로 작성됩니다. 결과를 할당하거나 확인할 수 없습니다. 명세서를 작성한다고 해서 게임 서버의 확인이 이루어지는 것은 아닙니다.

## 동작

- 프로토콜 버전 2.0.0 이상의 경우 클라이언트는 유니코드 음성을 보냅니다. 나이가 많은 사람의 경우 - ASCII 연설. SayU라는 이름은 이전 프로토콜을 유니코드로 강제하지 않습니다. 명시적인 색상이 없으면 프로필의 SpeechHue이 촬영됩니다. UO.UOSayColor의 0xFFFF도 이 색상을 선택합니다. 텍스트가 서버로 전송되지만 스크립트는 이를 코드로 실행하지 않습니다.
- [UO.Print](KO-API-UO-Print) · [UO.CharPrint](KO-API-UO-CharPrint) · [UO.Say](KO-API-UO-Say) · [UO.ConColor](KO-API-UO-ConColor)

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 은행원에게 문의 - 직접 스크립트

**매개변수와 실행 흐름:**

- Connected는 발송 전 확인됩니다. 은행은 이름 API이 아니라 한 줄의 연설입니다. 은행을 개설하려면 일반적으로 근처에 적합한 NPC이 필요합니다. 서버가 다른 문구를 사용하는 경우 이를 바꾸십시오.

```csharp
if (Truth(UO.Connected()))
{
    UO.UOSayColor("bank", 0x0044);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 이름으로 선택한 애완동물에게 명령 - 스크립트 기능

**매개변수와 실행 흐름:**

- petName는 애완동물의 이름입니다. 여기서는 Shadow입니다. 한 줄로 구성됩니다. Shadow follow me. 캐릭터를 움직이는 UO.Follow이 아닌 펫이 따라오도록 하는 명령입니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.UOSayColor(petName + " follow me", 0x0044);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 과부하가 걸린 경우에만 은행에 문의 - 스크립트 클래스

**매개변수와 실행 흐름:**

- RequestBankIfHeavy 연결과 안정적인 양수 최대 중량을 확인합니다. 과부하가 걸린 경우에만 뱅크를 보내고 전송된 요청의 표시로 1를 반환합니다. 0—요청이 전송되지 않았습니다. 이 결과는 음성 명령이 아닌 보조자에게 속합니다.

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
        return RequestBankIfHeavy();
        return null;
    }

    dynamic RequestBankIfHeavy()
    {
        if (!(Truth(UO.Connected())))
        {
            return 0;
        }

        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0) || Truth(UO.Weight() < maximum))
        {
            return 0;
        }

        UO.UOSayColor("bank", 0x0044);
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
