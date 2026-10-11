[Українська](API-UO-GetTooltipRec) · [Русский](RU-API-UO-GetTooltipRec) · [English](EN-API-UO-GetTooltipRec) · [Deutsch](DE-API-UO-GetTooltipRec) · [Français](FR-API-UO-GetTooltipRec) · [Italiano](IT-API-UO-GetTooltipRec) · [Español](ES-API-UO-GetTooltipRec) · [繁體中文](ZH-TW-API-UO-GetTooltipRec) · [日本語](JA-API-UO-GetTooltipRec) · [한국어](KO-API-UO-GetTooltipRec)

# UO.GetTooltipRec

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GetTooltipRec(object? arg0);
```

구조화된 속성을 읽습니다: cliloc ID 및 각 항목의 매개변수 OPL.

## 매개변수

- `ObjID` — 필수 serial/ID 객체. type도 아니고 cliloc도 아닙니다. int, 10진수/16진수 문자열, self, backpack, lasttarget, finditem 또는 이름 AddObject를 허용합니다. 0는 개체가 없음을 의미합니다.

## 반환값

Array<Array>는 속성 행의 단일 스냅샷입니다. 각 줄은 [clilocID:int, 매개변수:Array<string>]과 같습니다. rows[i][0]는 현지화된 메시지의 수이고,rows[i][1]는 매개변수의 배열입니다. ArrayLength(행) — 속성 수; ArrayLength(parameters) — 하나의 속성에 대한 매개변수 수입니다. ObjID=0이거나 수신된 레코드가 없는 경우 빈 배열입니다. 이것은 ID 항목 목록이나 완성된 텍스트가 아닙니다.

## 동작

- 캐시 항목이 즉시 반환됩니다. OPL가 누락된 경우 최대 120ms 동안 대기하면서 속성이 쿼리됩니다. 프로시저를 취소하면 대기가 중단됩니다. 알려진 빈 OPL는 기대를 유발하지 않습니다.
- ClilocLoader와 같이 초기 서비스 탭을 건너뜁니다. 빈 내부 매개변수는 위치를 저장합니다. #번호는 이후 현지화를 위해 문자열로 저장됩니다. 알 수 없는 매개변수는 빈 배열을 생성합니다.
- 반환된 배열을 변경해도 클라이언트의 캐시는 변경되지 않습니다. 텍스트 사용의 경우 GetTooltip/GetCliloc; 한 줄을 번역하려면 - GetClilocByID(clilocID, 매개변수).

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 모든 부동산 번호 보기 - 직접 스크립트

**매개변수와 실행 흐름:**

- ObjID=lasttarget — 개체. 행에는 속성이 포함되어 있으며 i는 0의 인덱스입니다. row[0]는 serial이 아니라 cliloc입니다.
- 빈 배열에서 루프가 실패합니다. 각 레코드는 한 번 처리됩니다.

```csharp
var rows = UO.GetTooltipRec("lasttarget");
var i = 0;
while (Truth(i < ArrayLength(rows)))
{
    var row = rows[i];
    UO.Print("Cliloc: " + Convert.ToString(row[0]));
    i = i + 1;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 매개변수를 사용하여 각 레코드 번역 - 스크립트 기능

**매개변수와 실행 흐름:**

- GetClilocByID는 clilocID=행[0] 및 대체 배열=행[1]을 받습니다.
- 매개변수는 순서대로 유지됩니다. 매개변수 배열 대신 전체 행을 전달하지 마세요.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var rows = UO.GetTooltipRec("lasttarget");
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        var text = UO.GetClilocByID(row[0], row[1]);
        UO.Print(text);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 알려진 속성의 숫자 매개변수 가져오기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 원함 - ID 속성의 예; 원하는 cliloc으로 교체하세요. args[0]는 첫 번째 매개변수이며 처음에는 string입니다.
- Val 이전에 매개변수 개수와 숫자 형식을 확인합니다. 매개변수는 텍스트 또는 #cliloc 링크일 수 있습니다.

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
        var rows = UO.GetTooltipRec("lasttarget");
        var wanted = 1060401;
        var i = 0;
        while (Truth(i < ArrayLength(rows)))
        {
            var row = rows[i];
            var args = row[1];
            if (Truth(row[0] == wanted) && Truth(ArrayLength(args) > 0))
            {
                if (Truth(IsNumeric(args[0])))
                {
                    UO.Print("Value: " + Convert.ToString(Val(args[0])));
                }
            }

            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
}
```
