[Українська](API-UO-Equipt-Integer) · [Русский](RU-API-UO-Equipt-Integer) · [English](EN-API-UO-Equipt-Integer) · [Deutsch](DE-API-UO-Equipt-Integer) · [Français](FR-API-UO-Equipt-Integer) · [Italiano](IT-API-UO-Equipt-Integer) · [Español](ES-API-UO-Equipt-Integer) · [繁體中文](ZH-TW-API-UO-Equipt-Integer) · [日本語](JA-API-UO-Equipt-Integer) · [한국어](KO-API-UO-Equipt-Integer)

# UO.Equipt

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.Equipt(object? arg0, object? arg1);
```

## 매개변수

- `arg0` / 레이어 - 장비 레이어의 정수입니다. 오른손 - 1, 왼쪽 - 2. 실제 아이템 슬롯을 선택하세요.
- `arg1` / type - 아이템의 전체 graphic(예: 단검의 경우 0x0F51). 이것은 serial가 아닙니다. 배낭과 중첩된 컨테이너에 적재된 내용물에서 hue를 검색합니다.

## 반환값

이 C# 양식은 int를 반환합니다. 클라이언트가 복장 요청을 수락한 경우 1, 그렇지 않은 경우 0를 반환합니다. 두 개의 정수(레이어 번호 및 graphic)를 전달합니다. 문자열 값은 다른 런타임 계약을 선택하므로 이 형식에는 적합하지 않습니다. 호출은 서버 확인을 기다리지 않습니다. 문자열 레이어 이름의 경우 [UO.EquipT](KO-API-UO-EquipT)를 사용하면 void가 반환됩니다.

## 동작

- 두 인수가 모두 필요합니다. 먼저 FindType가 배낭에서 항목을 찾은 다음 Equip가 적합성을 확인합니다. 검색은 전체 결과 FindItem/FindCount/GetFoundItems를 업데이트합니다. 일치하는 항목이 여러 개인 경우 검색에 적합한 첫 번째 항목이 선택됩니다. 품질이나 hue, 이름은 별도로 선택하실 수 없습니다.
- 클라이언트는 웨어러블 플래그, 아이템의 실제 레이어(1..29) 및 리프팅 능력을 확인합니다. 항목을 로드해야 합니다. 서버는 착용 허용 여부를 추가로 결정합니다. 수락된 로컬 요청이 성공을 증명하지는 않습니다.
- 항목이 누락된 경우 null 양식에 항목을 찾을 수 없습니다.라는 메시지가 표시됩니다. 숫자 형식은 0을 반환합니다. 색상/serial별로 특정 항목을 선택해야 하는 경우 FindType와 Equip를 구분하여 사용하세요. [UO.Equip](KO-API-UO-Equip)는 찾은 항목의 ID를 가져옵니다.
- 응답을 기다리는 동안 동시에 다른 항목 전송을 시작하지 마십시오. 동작을 끝없이 반복하기보다는 레이어의 변화를 확인해보세요.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. graphic로 단검 장비 요청 - 직접 스크립트

**매개변수와 실행 흐름:**

- 두 인수는 모두 정수입니다(단검의 레이어 1 및 graphic). 1 값은 서버가 아닌 클라이언트가 요청을 수락했음을 확인합니다.

```csharp
int accepted = UO.Equipt(1, 0x0F51);
UO.Print(accepted != 0 ? "Equip request accepted locally" : "Equip request not accepted");
```

### 2. 요청 후 슬롯 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- 기다리는 것은 확인을 대체하지 않습니다. 레이어의 실제 내용을 읽습니다. 스크립트는 전송을 끝없이 반복하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    int accepted = UO.Equipt(1, 0x0F51);
    if (accepted == 0)
        return false;
    await WaitAsync(300);
    int worn = UO.ObjAtLayer(1);
    return worn != 0 && UO.GetType(worn) == 0x0F51;
    return null;
}
```

### 3. 필수아이템이 없을 때만 착용 - 시나리오 수업

**매개변수와 실행 흐름:**

- 먼저 현재 장비를 확인합니다. 한 번의 요청 이후에는 확인 시도가 20번으로 제한됩니다.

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
        return await EnsureDagger();
        return null;
    }

    async Task<bool> EnsureDagger()
    {
        int current = UO.ObjAtLayer(1);
        if (current != 0 && UO.GetType(current) == 0x0F51)
            return true;
        if (UO.Equipt(1, 0x0F51) == 0)
            return false;
        for (int attempt = 0; attempt < 20; attempt++)
        {
            await WaitAsync(100);
            current = UO.ObjAtLayer(1);
            if (current != 0 && UO.GetType(current) == 0x0F51)
                return true;
        }

        return false;
    }
}
```
