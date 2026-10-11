[Українська](API-UO-VendorMenu) · [Русский](RU-API-UO-VendorMenu) · [English](EN-API-UO-VendorMenu) · [Deutsch](DE-API-UO-VendorMenu) · [Français](FR-API-UO-VendorMenu) · [Italiano](IT-API-UO-VendorMenu) · [Español](ES-API-UO-VendorMenu) · [繁體中文](ZH-TW-API-UO-VendorMenu) · [日本語](JA-API-UO-VendorMenu) · [한국어](KO-API-UO-VendorMenu)

# UO.VendorMenu

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.VendorMenu(object? arg0);
void UO.VendorMenu(object? arg0, object? arg1);
```

판매자를 이용하거나 영구 메뉴훅을 등록합니다.

## 매개변수

- `vendor` — 하나의 인수가 있는 양식: serial/판매자 개체의 별칭.
- `menu` — 제목과 메뉴 요소라는 두 개의 인수가 모두 텍스트로 포함된 양식입니다. 이것은 다른 작업입니다. 첫 번째 인수는 serial이 아닙니다.
- `choice` — 제목과 메뉴 요소라는 두 개의 인수가 모두 텍스트로 포함된 양식입니다. 이것은 다른 작업입니다. 첫 번째 인수는 serial이 아닙니다.

## 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- 하나의 인수는 브리지를 호출합니다.UseObject. 두 인수는 bridge.AddMenuHook(menu,choice,true)를 호출합니다. 여기서 true는 반복 가능한 후크를 의미합니다.
- 자동으로 구매하거나 판매하지 않습니다. 메뉴 열기 및 선택은 서버에 의해 결정됩니다. 등록된 후크는 취소될 때까지 일치하는 다음 메뉴에서 작동합니다.
- 메뉴/선택 양식의 경우 관리자는 제목에 대소문자를 구분하지 않는 프롬프트가 포함된 첫 번째 메뉴를 선택합니다. SessionMenu는 이름에 choice가 포함되어 있고 대소문자를 구분하지 않는 첫 번째 항목을 선택합니다. 빈 텍스트는 누구에게나 적합합니다. 숫자 텍스트는 색인이 아닌 이름의 일부입니다. 성공적으로 선택하면 응답이 전송되고 로컬 메뉴가 닫힙니다. 일회성 후크는 선택한 후에만 삭제됩니다. 영구 후크가 남아 있습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 판매자를 이용하거나 영구 메뉴훅을 등록합니다.

```csharp
if (Truth(UO.Exists("lasttarget")))
{
    UO.VendorMenu("lasttarget");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 하나의 인수는 브리지를 호출합니다.UseObject. 두 인수는 bridge.AddMenuHook(menu,choice,true)를 호출합니다. 여기서 true는 반복 가능한 후크를 의미합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.VendorMenu("Vendor", "Buy");
    return null;
}
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 자동으로 구매하거나 판매하지 않습니다. 메뉴 열기 및 선택은 서버에 의해 결정됩니다. 등록된 후크는 취소될 때까지 일치하는 다음 메뉴에서 작동합니다.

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
        UO.VendorMenu("Vendor", "Buy");
        UO.Print(UO.MenuHookPresent());
        UO.CancelMenu();
        return null;
    }
}
```
