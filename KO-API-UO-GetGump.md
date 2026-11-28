[Українська](API-UO-GetGump) · [Русский](RU-API-UO-GetGump) · [English](EN-API-UO-GetGump) · [Deutsch](DE-API-UO-GetGump) · [Français](FR-API-UO-GetGump) · [Italiano](IT-API-UO-GetGump) · [Español](ES-API-UO-GetGump) · [繁體中文](ZH-TW-API-UO-GetGump) · [日本語](JA-API-UO-GetGump) · [한국어](KO-API-UO-GetGump)

# UO.GetGump

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GetGump(object? identifier);
dynamic UO.GetGump(object? gumpId, object? identifier);
dynamic UO.GetGump(object? gumpId, object? identifier, object? key);
```

선택한 서버 Gump의 한 필드를 읽습니다. 창 선택기를 명시적으로 설정할 수 있습니다.

## 매개변수

- `gumpId` - (gumpId,식별자) ​​및 (gumpId,식별자, 키) 형식의 첫 번째 int 선택 사항입니다. int 또는 숫자 문자열: 먼저 정확한 GumpID/serial 일치를 찾은 다음 0로 색인을 찾습니다. -1은 이 스크립트에서 선택한 Gump이고, 없으면 현재 목록의 마지막 Gump입니다. 다른 부정적인 int는 32비트 ID를 유지합니다. 이는 NumGump*의 엄격한 GumpIndex와 반대되는 선택기입니다.
- `identifier` - string 대소문자를 구분하지 않습니다. 지원되는 모든 값과 결과 유형은 반품 섹션에 나열되어 있습니다. 알 수 없는 이름은 빈 문자열을 반환합니다.
- `key` - 선택 사항 int, 기본값 - 1. 버튼/텍스트/object/명령의 경우 0로 색인을 생성하세요. 이것은 ID 제어가 아닙니다. 음수 인덱스와 범위를 벗어나면 버튼의 경우 0이 되고 텍스트 필드의 경우 빈 문자열이 표시됩니다. 다른 식별자는 키를 사용하지 않습니다.

## 반환값

결과 유형은 식별자에 따라 다릅니다. int: Buttonlen — 일반 버튼 수; 버튼 — 인덱스 키별 ButtonID입니다. textlen — 사용 가능한 텍스트 요소 수; injid — 현재 창 인덱스; 회신 — 0 (응답 내역은 저장되지 않습니다); inclient — 발견된 라이브 창의 경우 1, 없는 경우 0; objectcount - 중첩된 컨트롤을 포함한 라이브 컨트롤의 수입니다. string: serial 및 gumpid - 16진수 문자열 0xXXXXXXXX; text — 인덱스 키의 요소 텍스트입니다. object — 컨트롤 유형 이름; 명령 — 컨트롤에 대한 설명(유형, 페이지, ID, 좌표, 크기 및 지원되는 필드) 창이 없으면 숫자 식별자는 0를 제공하고 문자열 식별자는 빈 문자열을 제공합니다. injid=0도 유효한 첫 번째 색인입니다. 0 자체만으로는 창이 없음을 증명하지 않습니다. 이것은 Array나 Pascal TGumpInfo가 아닙니다.

## 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- SelectGump/InfoGump는 현재 런타임에서만 선택한 창을 지정합니다. 선택한 창이 닫히면 현재 목록의 마지막 항목이 사용됩니다. 이는 반드시 가장 최근 항목일 필요는 없습니다.
- textlen/text는 서버 패키지의 원래 문자열 풀이 아닌 사용 가능한 텍스트 컨트롤을 참조합니다. object/command는 라이브 컨트롤의 전체 트리를 나타냅니다. 다른 목록의 인덱스는 혼합될 수 없습니다.
- 각 호출은 현재 상태를 개별적으로 읽습니다. 일치하는 serial, GumpID 및 목록의 경우 GetGumpInfo를 사용하세요.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.GetGump("gumpid");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

### 1. 선택한 창의 ID 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- gumpid 및 serial는 이미 16진수로 형식화된 문자열을 반환합니다. 추가 16진수가 필요하지 않습니다. 빈 줄은 읽을 때 창이 없음을 의미합니다.

```csharp
var id = UO.GetGump("gumpid");
var serial = UO.GetGump("serial");
UO.Print(id + " / " + serial);
```

### 2. ButtonID 열거 - 스크립트 함수

**매개변수와 실행 흐름:**

- Buttonlen — 버튼 수; i는 0부터 count-1까지의 행 인덱스입니다. 버튼 - 그래픽이나 색인이 아닌 답변용 ID입니다. 창을 변경할 때 목록을 다시 읽으십시오.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var count = UO.GetGump("buttonlen");
    var i = 0;
    while (Truth(i < count))
    {
        var button = UO.GetGump("button", i);
        UO.Print(Convert.ToString(button));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 선택 후 텍스트 읽기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 0x12345678는 GumpID/serial의 예입니다. ID를 원하는 형식으로 바꾸세요. key=0인 텍스트는 사용 가능한 첫 번째 텍스트 컨트롤을 읽습니다. 이것은 버튼과 다른 목록입니다.
- SelectGump는 지정된 창이 없다고 보고하지만 후속 읽기를 차단하지 않습니다. 필요한 경우 반환된 gumpid를 별도로 확인하세요.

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
        UO.SelectGump(0x12345678);
        if (Truth(UO.GetGump("inclient")))
        {
            var count = UO.GetGump("textlen");
            if (Truth(count > 0))
            {
                UO.Print(UO.GetGump("text", 0));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

### `UO.GetGump(identifier)` — `UO.GetGump(String)`

**매개변수:** `identifier` (String)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GetGump`](KO-Runtime-Helpers-8#helper-8899db8da108f8f7).
- [`InjectionScript.Runtime.InjectionApiUO.LastGump`](KO-Runtime-Helpers-7#helper-7961ca739090ec56): `LastGump(identifier, -1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetGump(string identifier) => LastGump(identifier, -1);
```

### `UO.GetGump(gumpId, identifier)` — `UO.GetGump(Integer,String)`

**매개변수:** `gumpId` (Integer/String), `identifier` (String/Integer)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GetGump`](KO-Runtime-Helpers-4#helper-40b8dec6b6ee1ad5).
- [`InjectionScript.Runtime.InjectionApiUO.GetGump`](KO-Runtime-Helpers-9#helper-99db0597cb789c7d): `GetGump(gumpId, identifier, -1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetGump(int gumpId, string identifier) => GetGump(gumpId, identifier, -1);
```

### `UO.GetGump(gumpId, identifier)` — `UO.GetGump(String,Integer)`

**매개변수:** `gumpId` (Integer/String), `identifier` (String/Integer)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GetGump`](KO-Runtime-Helpers-7#helper-7472c7736b7b8a35).
- [`InjectionScript.Runtime.InjectionApiUO.LastGump`](KO-Runtime-Helpers-7#helper-7961ca739090ec56): `LastGump(identifier, key)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetGump(string identifier, int key) => LastGump(identifier, key);
```

### `UO.GetGump(gumpId, identifier, key)` — `UO.GetGump(Integer,String,Integer)`

**매개변수:** `gumpId` (Integer), `identifier` (String), `key` (Integer)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GetGump`](KO-Runtime-Helpers-9#helper-99db0597cb789c7d).
- [`InjectionScript.Runtime.InjectionApiUO.ConvertGumpValue`](KO-Runtime-Helpers-B#helper-b45c2c620d345f06): `ConvertGumpValue(identifier, bridge.GetGumpValue(gumpId, identifier, key))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpValue`](KO-Runtime-Helpers-1#helper-194482a749b7eca4): `bridge.GetGumpValue(gumpId, identifier, key)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetGump(int gumpId, string identifier, int key)

            => ConvertGumpValue(identifier, bridge.GetGumpValue(gumpId, identifier, key));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
