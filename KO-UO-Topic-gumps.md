[Українська](UO-Topic-gumps) · [Русский](RU-UO-Topic-gumps) · [English](EN-UO-Topic-gumps) · [Deutsch](DE-UO-Topic-gumps) · [Français](FR-UO-Topic-gumps) · [Italiano](IT-UO-Topic-gumps) · [Español](ES-UO-Topic-gumps) · [繁體中文](ZH-TW-UO-Topic-gumps) · [日本語](JA-UO-Topic-gumps) · [한국어](KO-UO-Topic-gumps)

# Gump 창

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

서버 창 읽기 및 응답 보내기: 버튼, 확인란, 라디오 버튼 및 필드. ID 창, serial 소유자와 열린 창 인덱스는 서로 바뀔 수 없습니다.

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| GetGump | [UO.GetGump](KO-UO-Topic-gumps#uo-getgump) |
| GetGumpInfo | [UO.GetGumpInfo](KO-UO-Topic-gumps#uo-getgumpinfo) |
| Gump ID / Serial | [UO.GetGumpID](KO-UO-Topic-gumps#uo-getgumpid) · [UO.GetGumpSerial](KO-UO-Topic-gumps#uo-getgumpserial) |
| Text Lines | [UO.GetGumpTextLines](KO-UO-Topic-gumps#uo-getgumptextlines) · [UO.GetGumpFullLines](KO-UO-Topic-gumps#uo-getgumpfulllines) · [UO.GetGumpShortLines](KO-UO-Topic-gumps#uo-getgumpshortlines) |
| Buttons | [UO.GetGumpButtonsDescription](KO-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [UO.NumGumpButton](KO-UO-Topic-gumps#uo-numgumpbutton) |
| CheckBox | [UO.NumGumpCheckBox](KO-UO-Topic-gumps#uo-numgumpcheckbox) · [UO.GumpAutoCheckBox](KO-UO-Topic-gumps#uo-gumpautocheckbox) |
| RadioButton | [UO.NumGumpRadiobutton](KO-UO-Topic-gumps#uo-numgumpradiobutton) · [UO.GumpAutoRadiobutton](KO-UO-Topic-gumps#uo-gumpautoradiobutton) |
| TextEntry | [UO.NumGumpTextEntry](KO-UO-Topic-gumps#uo-numgumptextentry) · [UO.GumpAutoTextEntry](KO-UO-Topic-gumps#uo-gumpautotextentry) |
| WaitGump | [UO.WaitGump](KO-UO-Topic-gumps#uo-waitgump) |
| SelectGump | [UO.SelectGump](KO-UO-Topic-gumps#uo-selectgump) |
| SendGumpSelect | [UO.SendGumpSelect](KO-UO-Topic-gumps#uo-sendgumpselect) |
| Ignore 검스 | [UO.AddGumpIgnoreByID](KO-UO-Topic-gumps#uo-addgumpignorebyid) · [UO.AddGumpIgnoreBySerial](KO-UO-Topic-gumps#uo-addgumpignorebyserial) · [UO.ClearGumpsIgnore](KO-UO-Topic-gumps#uo-cleargumpsignore) |
| Close Gump | [UO.IsGumpCanBeClosed](KO-UO-Topic-gumps#uo-isgumpcanbeclosed) · [UO.CloseClientGump](KO-UO-Topic-gumps#uo-closeclientgump) · [UO.CancelGump](KO-UO-Topic-gumps#uo-cancelgump) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 검프 정보

[UO.GetGump](KO-UO-Topic-gumps#uo-getgump) · [UO.GetGumpID](KO-UO-Topic-gumps#uo-getgumpid) · [UO.GetGumpSerial](KO-UO-Topic-gumps#uo-getgumpserial) · [UO.GetGumpCount](KO-UO-Topic-gumps#uo-getgumpcount) · [UO.GetGumpsCount](KO-UO-Topic-gumps#uo-getgumpscount) · [UO.GetGumpInfo](KO-UO-Topic-gumps#uo-getgumpinfo) · [UO.GetGumpButtonsDescription](KO-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [UO.GetGumpFullLines](KO-UO-Topic-gumps#uo-getgumpfulllines) · [UO.GetGumpShortLines](KO-UO-Topic-gumps#uo-getgumpshortlines) · [UO.GetGumpTextLines](KO-UO-Topic-gumps#uo-getgumptextlines) · [UO.GumpObject](KO-UO-Topic-gumps#uo-gumpobject) · [UO.LastGump](KO-UO-Topic-gumps#uo-lastgump) · [UO.IsGump](KO-UO-Topic-gumps#uo-isgump) · [UO.GumpExists](KO-UO-Topic-gumps#uo-gumpexists) · [UO.IsGumpCanBeClosed](KO-UO-Topic-gumps#uo-isgumpcanbeclosed)

### 응답

[UO.NumGumpButton](KO-UO-Topic-gumps#uo-numgumpbutton) · [UO.NumGumpCheckBox](KO-UO-Topic-gumps#uo-numgumpcheckbox) · [UO.NumGumpRadiobutton](KO-UO-Topic-gumps#uo-numgumpradiobutton) · [UO.NumGumpTextEntry](KO-UO-Topic-gumps#uo-numgumptextentry) · [UO.GumpAutoCheckBox](KO-UO-Topic-gumps#uo-gumpautocheckbox) · [UO.GumpAutoRadiobutton](KO-UO-Topic-gumps#uo-gumpautoradiobutton) · [UO.GumpAutoTextEntry](KO-UO-Topic-gumps#uo-gumpautotextentry) · [UO.WaitGump](KO-UO-Topic-gumps#uo-waitgump) · [UO.WaitGumpCheck](KO-UO-Topic-gumps#uo-waitgumpcheck) · [UO.WaitGumpEntry](KO-UO-Topic-gumps#uo-waitgumpentry) · [UO.SelectGump](KO-UO-Topic-gumps#uo-selectgump) · [UO.SendGumpSelect](KO-UO-Topic-gumps#uo-sendgumpselect) · [UO.SetGump](KO-UO-Topic-gumps#uo-setgump)

### Ignore / 닫기

[UO.AddGumpIgnoreByID](KO-UO-Topic-gumps#uo-addgumpignorebyid) · [UO.AddGumpIgnoreBySerial](KO-UO-Topic-gumps#uo-addgumpignorebyserial) · [UO.ClearGumpsIgnore](KO-UO-Topic-gumps#uo-cleargumpsignore) · [UO.CancelGump](KO-UO-Topic-gumps#uo-cancelgump) · [UO.CloseClientGump](KO-UO-Topic-gumps#uo-closeclientgump)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.GetGumpInfo

[매개변수, 결과 및 모든 시나리오](KO-UO-Topic-gumps#uo-getgumpinfo)

```csharp
var info = UO.GetGumpInfo(0);
if (Truth(ArrayLength(info) == 5))
{
    UO.Print("Serial=" + Hex(info[0]));
    UO.Print("GumpID=" + Hex(info[1]));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.WaitGump

[매개변수, 결과 및 모든 시나리오](KO-UO-Topic-gumps#uo-waitgump)

```csharp
UO.WaitGump(100);
UO.UseObject("0x40001234");
```

## 전체 명령 참조

---

<a name="uo-addgumpignorebyid"></a>
## UO.AddGumpIgnoreByID

[Українська](UO-Topic-gumps#uo-addgumpignorebyid) · [Русский](RU-UO-Topic-gumps#uo-addgumpignorebyid) · [English](EN-UO-Topic-gumps#uo-addgumpignorebyid) · [Deutsch](DE-UO-Topic-gumps#uo-addgumpignorebyid) · [Français](FR-UO-Topic-gumps#uo-addgumpignorebyid) · [Italiano](IT-UO-Topic-gumps#uo-addgumpignorebyid) · [Español](ES-UO-Topic-gumps#uo-addgumpignorebyid) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-addgumpignorebyid) · [日本語](JA-UO-Topic-gumps#uo-addgumpignorebyid) · [한국어](KO-UO-Topic-gumps#uo-addgumpignorebyid)

<a name="uo-addgumpignorebyid-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.AddGumpIgnoreByID(object? id);
```

`UO.GetGumpInfo`에서 사용하는 로컬 예외 목록에 숫자 ID gump를 추가합니다.

<a name="uo-addgumpignorebyid-매개변수"></a>
### 매개변수

- `id`는 `UO.GetGumpInfo`을 반환하는 숫자 ID 검프입니다.

<a name="uo-addgumpignorebyid-반환값"></a>
### 반환값

`void`. ID을 추가해도 창이 닫히거나 서버가 처리했는지 확인하지 않습니다.

<a name="uo-addgumpignorebyid-동작"></a>
### 동작

<a name="uo-addgumpignorebyid-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-addgumpignorebyid-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.AddGumpIgnoreByID");
UO.AddGumpIgnoreByID(123);
```

<a name="uo-addgumpignorebyid-1-uogetgumpinfo-결과에서-id-123로-검프를-제거합니다---직접-스크립트"></a>
#### 1. UO.GetGumpInfo 결과에서 ID 123로 검프를 제거합니다. - 직접 스크립트

**매개변수와 실행 흐름:**

- UO.GetGumpInfo 결과에서 ID 123로 검프를 제거합니다.

```csharp
UO.AddGumpIgnoreByID(123);
```

<a name="uo-addgumpignorebyid-2-예외를-발생시키기-전에-id를-변수에-저장하세요---스크립트-기능"></a>
#### 2. 예외를 발생시키기 전에 ID를 변수에 저장하세요. - 스크립트 기능

**매개변수와 실행 흐름:**

- 예외를 발생시키기 전에 ID를 변수에 저장하세요.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ignoredId = 123;
    UO.AddGumpIgnoreByID(ignoredId);
    return null;
}
```

<a name="uo-addgumpignorebyid-3-id를-추가하세요-각-예외는-getgumpinfo에-영향을-미칩니다---스크립트-클래스"></a>
#### 3. ID를 추가하세요. 각 예외는 GetGumpInfo에 영향을 미칩니다. - 스크립트 클래스

**매개변수와 실행 흐름:**

- ID를 추가하세요. 각 예외는 GetGumpInfo에 영향을 미칩니다.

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
        UO.AddGumpIgnoreByID(123);
        UO.AddGumpIgnoreByID(456);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-addgumpignorebyid-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-addgumpignorebyid-uoaddgumpignorebyidid--uoaddgumpignorebyidany"></a>
#### `UO.AddGumpIgnoreByID(id)` — `UO.AddGumpIgnoreByID(Any)`

**매개변수:** `id` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-2#helper-2a3188f0d83c8372).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "addgumpignorebyid": state.IgnoredGumpIds.Add(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-addgumpignorebyserial"></a>
## UO.AddGumpIgnoreBySerial

[Українська](UO-Topic-gumps#uo-addgumpignorebyserial) · [Русский](RU-UO-Topic-gumps#uo-addgumpignorebyserial) · [English](EN-UO-Topic-gumps#uo-addgumpignorebyserial) · [Deutsch](DE-UO-Topic-gumps#uo-addgumpignorebyserial) · [Français](FR-UO-Topic-gumps#uo-addgumpignorebyserial) · [Italiano](IT-UO-Topic-gumps#uo-addgumpignorebyserial) · [Español](ES-UO-Topic-gumps#uo-addgumpignorebyserial) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-addgumpignorebyserial) · [日本語](JA-UO-Topic-gumps#uo-addgumpignorebyserial) · [한국어](KO-UO-Topic-gumps#uo-addgumpignorebyserial)

<a name="uo-addgumpignorebyserial-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.AddGumpIgnoreBySerial(object? serial);
```

`UO.GetGumpInfo`에서 사용하는 로컬 예외 목록에 serial gump를 추가합니다.

<a name="uo-addgumpignorebyserial-매개변수"></a>
### 매개변수

- `serial`는 `UO.GetGumpInfo`을 반환하는 숫자 serial 검프입니다.

<a name="uo-addgumpignorebyserial-반환값"></a>
### 반환값

`void`. serial을 추가해도 창이 닫히거나 서버가 처리했는지 확인하지 않습니다.

<a name="uo-addgumpignorebyserial-동작"></a>
### 동작

<a name="uo-addgumpignorebyserial-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-addgumpignorebyserial-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.AddGumpIgnoreBySerial");
UO.AddGumpIgnoreBySerial(1073741824);
```

<a name="uo-addgumpignorebyserial-1-결과-uogetgumpinfo에서-serial-1073741824로-검프를-제거합니다---직접-스크립트"></a>
#### 1. 결과 UO.GetGumpInfo에서 serial 1073741824로 검프를 제거합니다. - 직접 스크립트

**매개변수와 실행 흐름:**

- 결과 UO.GetGumpInfo에서 serial 1073741824로 검프를 제거합니다.

```csharp
UO.AddGumpIgnoreBySerial(1073741824);
```

<a name="uo-addgumpignorebyserial-2-변수에서-serial를-전달합니다---스크립트-기능"></a>
#### 2. 변수에서 serial를 전달합니다. - 스크립트 기능

**매개변수와 실행 흐름:**

- 변수에서 serial를 전달합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ignoredSerial = 1073741824;
    UO.AddGumpIgnoreBySerial(ignoredSerial);
    return null;
}
```

<a name="uo-addgumpignorebyserial-3-getgumpinfo-출력에서-두-개의-serial-덩어리를-제거합니다---스크립트-클래스"></a>
#### 3. GetGumpInfo 출력에서 ​​두 개의 serial 덩어리를 제거합니다. - 스크립트 클래스

**매개변수와 실행 흐름:**

- GetGumpInfo 출력에서 ​​두 개의 serial 덩어리를 제거합니다.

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
        UO.AddGumpIgnoreBySerial(1073741824);
        UO.AddGumpIgnoreBySerial(1073741825);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-addgumpignorebyserial-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-addgumpignorebyserial-uoaddgumpignorebyserialserial--uoaddgumpignorebyserialany"></a>
#### `UO.AddGumpIgnoreBySerial(serial)` — `UO.AddGumpIgnoreBySerial(Any)`

**매개변수:** `serial` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-7#helper-7f1675c567b2c112).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "addgumpignorebyserial": state.IgnoredGumpSerials.Add(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-cancelgump"></a>
## UO.CancelGump

[Українська](UO-Topic-gumps#uo-cancelgump) · [Русский](RU-UO-Topic-gumps#uo-cancelgump) · [English](EN-UO-Topic-gumps#uo-cancelgump) · [Deutsch](DE-UO-Topic-gumps#uo-cancelgump) · [Français](FR-UO-Topic-gumps#uo-cancelgump) · [Italiano](IT-UO-Topic-gumps#uo-cancelgump) · [Español](ES-UO-Topic-gumps#uo-cancelgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-cancelgump) · [日本語](JA-UO-Topic-gumps#uo-cancelgump) · [한국어](KO-UO-Topic-gumps#uo-cancelgump)

<a name="uo-cancelgump-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.CancelGump();
void UO.CancelGump(object? gumpId);
```

호환 가능한 리졸버 CloseSimpleGump를 통해 선택한 서버 Gump를 닫습니다.

<a name="uo-cancelgump-매개변수"></a>
### 매개변수

- `gumpId` - 선택사항 int/숫자 값. 리졸버는 먼저 일치하는 서버/로컬 serial를 찾은 다음 서버 검프 인덱스를 찾습니다. 인수가 없으면 -1가 전달되고 마지막 검프가 선택됩니다.

<a name="uo-cancelgump-반환값"></a>
### 반환값

void - 반환 값이 없습니다.

<a name="uo-cancelgump-동작"></a>
### 동작

- gumpId라는 인수는 ID만 검색한다고 보장하지 않습니다. CloseGumpUnsafe 서버 검프의 경우 0 버튼을 보낸 다음 로컬 창을 삭제합니다. Gump가 발견되지 않으면 아무런 조치도 취하지 않습니다. 이는 CancelMenu도 아니고 보류 중인 WaitGump를 지우는 것도 아닙니다.

<a name="uo-cancelgump-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-cancelgump-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.CancelGump");
UO.CancelGump();
```

<a name="uo-cancelgump-1-마지막-검프-닫기---직접-스크립트"></a>
#### 1. 마지막 검프 닫기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없는 양식은 사용 가능한 최신 서버 검프를 선택합니다.

```csharp
UO.CancelGump();
```

<a name="uo-cancelgump-2-알려진-id로-검프를-닫습니다---스크립트-기능"></a>
#### 2. 알려진 ID로 검프를 닫습니다 - 스크립트 기능

**매개변수와 실행 흐름:**

- 첫 번째 검프의 실제 ID가 사용됩니다. 목록은 통화 간에 변경될 수 있습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetGumpID(0);
    if (Truth(id != 0))
    {
        UO.CancelGump(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-cancelgump-3-명시적-마지막-인덱스---스크립트-클래스"></a>
#### 3. 명시적 마지막 인덱스 - 스크립트 클래스

**매개변수와 실행 흐름:**

- -1 값은 리졸버의 마지막 검프를 명시적으로 선택합니다.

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
        UO.CancelGump(-1);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-cancelgump-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-cancelgump-uocancelgump--uocancelgump"></a>
#### `UO.CancelGump()` — `UO.CancelGump()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-9#helper-90d06d1767bfe638).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseSimpleGump`](KO-Runtime-Helpers-5#helper-54e26b70a29761a4): `bridge.CloseSimpleGump(arguments.Length > 0 ? Arg(0) : -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "cancelgump": bridge.CloseSimpleGump(arguments.Length > 0 ? Arg(0) : -1); break;
```

<a name="uo-cancelgump-uocancelgumpgumpid--uocancelgumpany"></a>
#### `UO.CancelGump(gumpId)` — `UO.CancelGump(Any)`

**매개변수:** `gumpId` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-9#helper-90d06d1767bfe638).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseSimpleGump`](KO-Runtime-Helpers-5#helper-54e26b70a29761a4): `bridge.CloseSimpleGump(arguments.Length > 0 ? Arg(0) : -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "cancelgump": bridge.CloseSimpleGump(arguments.Length > 0 ? Arg(0) : -1); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-cleargumpsignore"></a>
## UO.ClearGumpsIgnore

[Українська](UO-Topic-gumps#uo-cleargumpsignore) · [Русский](RU-UO-Topic-gumps#uo-cleargumpsignore) · [English](EN-UO-Topic-gumps#uo-cleargumpsignore) · [Deutsch](DE-UO-Topic-gumps#uo-cleargumpsignore) · [Français](FR-UO-Topic-gumps#uo-cleargumpsignore) · [Italiano](IT-UO-Topic-gumps#uo-cleargumpsignore) · [Español](ES-UO-Topic-gumps#uo-cleargumpsignore) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-cleargumpsignore) · [日本語](JA-UO-Topic-gumps#uo-cleargumpsignore) · [한국어](KO-UO-Topic-gumps#uo-cleargumpsignore)

<a name="uo-cleargumpsignore-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.ClearGumpsIgnore();
```

무시된 gump ID 및 gump serial 런타임 세트를 모두 지웁니다.

<a name="uo-cleargumpsignore-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-cleargumpsignore-반환값"></a>
### 반환값

void - 반환 값이 없습니다.

<a name="uo-cleargumpsignore-동작"></a>
### 동작

- 창문을 닫지 않습니다. 일단 지워지면 GetGumpInfo는 이전에 무시했던 검프의 스냅샷을 다시 반환할 수 있습니다.

<a name="uo-cleargumpsignore-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-cleargumpsignore-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.ClearGumpsIgnore");
UO.ClearGumpsIgnore();
```

<a name="uo-cleargumpsignore-1-상태-지우기---직접-스크립트"></a>
#### 1. 상태 지우기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 무시된 gump ID 및 gump serial 런타임 세트를 모두 지웁니다.

```csharp
UO.ClearGumpsIgnore();
```

<a name="uo-cleargumpsignore-2-설정-후-지우기---스크립트-기능"></a>
#### 2. 설정 후 지우기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 추가된 무시 규칙을 제거합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddGumpIgnoreByID(0x1234);
    UO.ClearGumpsIgnore();
    return null;
}
```

<a name="uo-cleargumpsignore-3-재제거---스크립트-클래스"></a>
#### 3. 재제거 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 빈 세트를 지우는 것은 허용되며 새 설정을 생성하지 않습니다.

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
        UO.ClearGumpsIgnore();
        UO.ClearGumpsIgnore();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-cleargumpsignore-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-cleargumpsignore-uocleargumpsignore--uocleargumpsignore"></a>
#### `UO.ClearGumpsIgnore()` — `UO.ClearGumpsIgnore()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-C#helper-cf53488cc8e74306).

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "cleargumpsignore":

                    state.IgnoredGumpIds.Clear(); state.IgnoredGumpSerials.Clear(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-closeclientgump"></a>
## UO.CloseClientGump

[Українська](UO-Topic-gumps#uo-closeclientgump) · [Русский](RU-UO-Topic-gumps#uo-closeclientgump) · [English](EN-UO-Topic-gumps#uo-closeclientgump) · [Deutsch](DE-UO-Topic-gumps#uo-closeclientgump) · [Français](FR-UO-Topic-gumps#uo-closeclientgump) · [Italiano](IT-UO-Topic-gumps#uo-closeclientgump) · [Español](ES-UO-Topic-gumps#uo-closeclientgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-closeclientgump) · [日本語](JA-UO-Topic-gumps#uo-closeclientgump) · [한국어](KO-UO-Topic-gumps#uo-closeclientgump)

<a name="uo-closeclientgump-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.CloseClientGump(object? id);
```

ServerSerial가 전달된 ID와 일치하는 로컬 서버 검프를 제거합니다.

<a name="uo-closeclientgump-매개변수"></a>
### 매개변수

- `id` - int/숫자 ID ServerSerial와 비교해 볼 때. 이것은 목록 색인도 아니고 로컬 serial도 아닙니다.

<a name="uo-closeclientgump-반환값"></a>
### 반환값

void - 반환 값이 없습니다.

<a name="uo-closeclientgump-동작"></a>
### 동작

- ServerGumpsUnsafe를 반복하고 모든 일치 항목의 스냅샷을 생성하고 Dispose를 호출합니다. 0 버튼이나 양식 결과를 서버로 보내지 않습니다. 일치하는 항목이 없으면 아무것도 변경되지 않습니다.

<a name="uo-closeclientgump-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-closeclientgump-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.CloseClientGump");
UO.CloseClientGump(UO.GetGumpID(0));
```

<a name="uo-closeclientgump-1-id로-첫-번째-검프를-닫습니다---직접-스크립트"></a>
#### 1. ID로 첫 번째 검프를 닫습니다 - 직접 스크립트

**매개변수와 실행 흐름:**

- GetGumpID는 서버 ID를 제공합니다. CloseClientGump는 일치하는 로컬 창을 제거합니다.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    var id = UO.GetGumpID(0);
    UO.CloseClientGump(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-closeclientgump-2-변수의-id---스크립트-기능"></a>
#### 2. 변수의 ID - 스크립트 기능

**매개변수와 실행 흐름:**

- 원하는 서버 검프의 ID를 지정하세요. 일치하는 항목이 허용되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = 0x12345678;
    UO.CloseClientGump(id);
    return null;
}
```

<a name="uo-closeclientgump-3-reclose---스크립트-클래스"></a>
#### 3. Reclose - 스크립트 클래스

**매개변수와 실행 흐름:**

- 첫 번째 Dispose 후 두 번째 닫기는 일반적으로 더 이상 창을 찾지 않습니다.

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
        var id = UO.GetGumpID(0);
        if (Truth(id != 0))
        {
            UO.CloseClientGump(id);
            UO.CloseClientGump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-closeclientgump-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-closeclientgump-uocloseclientgumpid--uocloseclientgumpany"></a>
#### `UO.CloseClientGump(id)` — `UO.CloseClientGump(Any)`

**매개변수:** `id` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-8#helper-85822abf6387f354).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientGump`](KO-Runtime-Helpers-F#helper-fe5fbb7fdda432f9): `bridge.CloseClientGump(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "closeclientgump": bridge.CloseClientGump(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getgump"></a>
## UO.GetGump

[Українська](UO-Topic-gumps#uo-getgump) · [Русский](RU-UO-Topic-gumps#uo-getgump) · [English](EN-UO-Topic-gumps#uo-getgump) · [Deutsch](DE-UO-Topic-gumps#uo-getgump) · [Français](FR-UO-Topic-gumps#uo-getgump) · [Italiano](IT-UO-Topic-gumps#uo-getgump) · [Español](ES-UO-Topic-gumps#uo-getgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgump) · [日本語](JA-UO-Topic-gumps#uo-getgump) · [한국어](KO-UO-Topic-gumps#uo-getgump)

<a name="uo-getgump-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GetGump(object? identifier);
dynamic UO.GetGump(object? gumpId, object? identifier);
dynamic UO.GetGump(object? gumpId, object? identifier, object? key);
```

선택한 서버 Gump의 한 필드를 읽습니다. 창 선택기를 명시적으로 설정할 수 있습니다.

<a name="uo-getgump-매개변수"></a>
### 매개변수

- `gumpId` - (gumpId,식별자) ​​및 (gumpId,식별자, 키) 형식의 첫 번째 int 선택 사항입니다. int 또는 숫자 문자열: 먼저 정확한 GumpID/serial 일치를 찾은 다음 0로 색인을 찾습니다. -1은 이 스크립트에서 선택한 Gump이고, 없으면 현재 목록의 마지막 Gump입니다. 다른 부정적인 int는 32비트 ID를 유지합니다. 이는 NumGump*의 엄격한 GumpIndex와 반대되는 선택기입니다.
- `identifier` - string 대소문자를 구분하지 않습니다. 지원되는 모든 값과 결과 유형은 반품 섹션에 나열되어 있습니다. 알 수 없는 이름은 빈 문자열을 반환합니다.
- `key` - 선택 사항 int, 기본값 - 1. 버튼/텍스트/object/명령의 경우 0로 색인을 생성하세요. 이것은 ID 제어가 아닙니다. 음수 인덱스와 범위를 벗어나면 버튼의 경우 0이 되고 텍스트 필드의 경우 빈 문자열이 표시됩니다. 다른 식별자는 키를 사용하지 않습니다.

<a name="uo-getgump-반환값"></a>
### 반환값

결과 유형은 식별자에 따라 다릅니다. int: Buttonlen — 일반 버튼 수; 버튼 — 인덱스 키별 ButtonID입니다. textlen — 사용 가능한 텍스트 요소 수; injid — 현재 창 인덱스; 회신 — 0 (응답 내역은 저장되지 않습니다); inclient — 발견된 라이브 창의 경우 1, 없는 경우 0; objectcount - 중첩된 컨트롤을 포함한 라이브 컨트롤의 수입니다. string: serial 및 gumpid - 16진수 문자열 0xXXXXXXXX; text — 인덱스 키의 요소 텍스트입니다. object — 컨트롤 유형 이름; 명령 — 컨트롤에 대한 설명(유형, 페이지, ID, 좌표, 크기 및 지원되는 필드) 창이 없으면 숫자 식별자는 0를 제공하고 문자열 식별자는 빈 문자열을 제공합니다. injid=0도 유효한 첫 번째 색인입니다. 0 자체만으로는 창이 없음을 증명하지 않습니다. 이것은 Array나 Pascal TGumpInfo가 아닙니다.

<a name="uo-getgump-동작"></a>
### 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- SelectGump/InfoGump는 현재 런타임에서만 선택한 창을 지정합니다. 선택한 창이 닫히면 현재 목록의 마지막 항목이 사용됩니다. 이는 반드시 가장 최근 항목일 필요는 없습니다.
- textlen/text는 서버 패키지의 원래 문자열 풀이 아닌 사용 가능한 텍스트 컨트롤을 참조합니다. object/command는 라이브 컨트롤의 전체 트리를 나타냅니다. 다른 목록의 인덱스는 혼합될 수 없습니다.
- 각 호출은 현재 상태를 개별적으로 읽습니다. 일치하는 serial, GumpID 및 목록의 경우 GetGumpInfo를 사용하세요.

<a name="uo-getgump-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getgump-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.GetGump("gumpid");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getgump-1-선택한-창의-id-읽기---직접-스크립트"></a>
#### 1. 선택한 창의 ID 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- gumpid 및 serial는 이미 16진수로 형식화된 문자열을 반환합니다. 추가 16진수가 필요하지 않습니다. 빈 줄은 읽을 때 창이 없음을 의미합니다.

```csharp
var id = UO.GetGump("gumpid");
var serial = UO.GetGump("serial");
UO.Print(id + " / " + serial);
```

<a name="uo-getgump-2-buttonid-열거---스크립트-함수"></a>
#### 2. ButtonID 열거 - 스크립트 함수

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

<a name="uo-getgump-3-선택-후-텍스트-읽기---스크립트-클래스"></a>
#### 3. 선택 후 텍스트 읽기 - 스크립트 클래스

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
<a name="uo-getgump-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getgump-uogetgumpidentifier--uogetgumpstring"></a>
#### `UO.GetGump(identifier)` — `UO.GetGump(String)`

**매개변수:** `identifier` (String)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GetGump`](KO-Runtime-Helpers-8#helper-8899db8da108f8f7).
- [`InjectionScript.Runtime.InjectionApiUO.LastGump`](KO-Runtime-Helpers-7#helper-7961ca739090ec56): `LastGump(identifier, -1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetGump(string identifier) => LastGump(identifier, -1);
```

<a name="uo-getgump-uogetgumpgumpid-identifier--uogetgumpintegerstring"></a>
#### `UO.GetGump(gumpId, identifier)` — `UO.GetGump(Integer,String)`

**매개변수:** `gumpId` (Integer/String), `identifier` (String/Integer)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GetGump`](KO-Runtime-Helpers-4#helper-40b8dec6b6ee1ad5).
- [`InjectionScript.Runtime.InjectionApiUO.GetGump`](KO-Runtime-Helpers-9#helper-99db0597cb789c7d): `GetGump(gumpId, identifier, -1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetGump(int gumpId, string identifier) => GetGump(gumpId, identifier, -1);
```

<a name="uo-getgump-uogetgumpgumpid-identifier--uogetgumpstringinteger"></a>
#### `UO.GetGump(gumpId, identifier)` — `UO.GetGump(String,Integer)`

**매개변수:** `gumpId` (Integer/String), `identifier` (String/Integer)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GetGump`](KO-Runtime-Helpers-7#helper-7472c7736b7b8a35).
- [`InjectionScript.Runtime.InjectionApiUO.LastGump`](KO-Runtime-Helpers-7#helper-7961ca739090ec56): `LastGump(identifier, key)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetGump(string identifier, int key) => LastGump(identifier, key);
```

<a name="uo-getgump-uogetgumpgumpid-identifier-key--uogetgumpintegerstringinteger"></a>
#### `UO.GetGump(gumpId, identifier, key)` — `UO.GetGump(Integer,String,Integer)`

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

---

<a name="uo-getgumpbuttonsdescription"></a>
## UO.GetGumpButtonsDescription

[Українська](UO-Topic-gumps#uo-getgumpbuttonsdescription) · [Русский](RU-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [English](EN-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [Français](FR-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [Italiano](IT-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [Español](ES-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [日本語](JA-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [한국어](KO-UO-Topic-gumps#uo-getgumpbuttonsdescription)

<a name="uo-getgumpbuttonsdescription-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GetGumpButtonsDescription(object? gumpIndex);
```

일반 서버 검프 버튼에 대한 설명을 반환합니다.

<a name="uo-getgumpbuttonsdescription-매개변수"></a>
### 매개변수

- `gumpIndex` — 필수 int — 0부터 GetGumpsCount()-1까지 활성 서버 검프의 인덱스입니다. GumpID/serial가 아닙니다. 목록 외부의 음수와 인덱스는 유효하지 않습니다. 창을 열고 닫고 재정렬하면 색인이 변경될 수 있습니다. 행동하기 전에 GetGumpID/GetGumpSerial를 확인하세요.

<a name="uo-getgumpbuttonsdescription-반환값"></a>
### 반환값

Array<string> - 일반 버튼에 대한 설명입니다. [] - 인덱스가 잘못되었거나 일치하는 요소가 없습니다. 행 인덱스는 0로 시작합니다. ID 컨트롤이 아닙니다.

<a name="uo-getgumpbuttonsdescription-동작"></a>
### 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- 각 줄에는 ButtonID, 작업, toPage 및 그래픽이 포함됩니다. 라디오 버튼은 일반 응답 버튼이 아닙니다.
- SilentMode=0이면 비어 있지 않은 결과도 텍스트 창에 추가되어 열립니다. SetSilentMode(1)는 배열만 반환합니다.

<a name="uo-getgumpbuttonsdescription-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getgumpbuttonsdescription-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.GetGumpButtonsDescription(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getgumpbuttonsdescription-1-첫-번째-줄-읽기---직접-스크립트"></a>
#### 1. 첫 번째 줄 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0 — 창 색인. ArrayLength는 라인[0]을 호출하기 전에 라인이 있는지 확인합니다.

```csharp
var lines = UO.GetGumpButtonsDescription(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpbuttonsdescription-2-자동-창-없이-모든-라인을-순회---스크립트-기능"></a>
#### 2. 자동 창 없이 모든 라인을 순회 - 스크립트 기능

**매개변수와 실행 흐름:**

- SetSilentMode(1)는 추가 텍스트 창을 비활성화합니다. 예제에서 명시적인 Print는 여전히 해당 행을 출력합니다.
- i는 배열 인덱스입니다. 해당 설명에서 원하는 버튼/스위치의 ID를 선택하세요.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpButtonsDescription(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpbuttonsdescription-3-마지막으로-열린-서버-창-데이터-읽기---스크립트-클래스"></a>
#### 3. 마지막으로 열린 서버 창 데이터 읽기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 개수는 마지막 창의 인덱스로 변환됩니다. 로드된 서버 Gump에서 데이터를 읽습니다. 로컬 창은 여기에 포함되지 않습니다.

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
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpButtonsDescription(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getgumpbuttonsdescription-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getgumpbuttonsdescription-uogetgumpbuttonsdescriptiongumpindex--uogetgumpbuttonsdescriptionany"></a>
#### `UO.GetGumpButtonsDescription(gumpIndex)` — `UO.GetGumpButtonsDescription(Any)`

**매개변수:** `gumpIndex` (Any)

**결과:** `dynamic` / `Array`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-E#helper-efc928b1f1a7bcd8).
- [`InjectionScript.Runtime.InjectionApiUO.GumpLinesResult`](KO-Runtime-Helpers-0#helper-0ffacfc2b4f045e4): `GumpLinesResult(bridge.GetGumpButtonsDescription(Arg(0)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpButtonsDescription`](KO-Runtime-Helpers-3#helper-352001114b04db6b): `bridge.GetGumpButtonsDescription(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getgumpbuttonsdescription": return GumpLinesResult(bridge.GetGumpButtonsDescription(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getgumpcount"></a>
## UO.GetGumpCount

[Українська](UO-Topic-gumps#uo-getgumpcount) · [Русский](RU-UO-Topic-gumps#uo-getgumpcount) · [English](EN-UO-Topic-gumps#uo-getgumpcount) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpcount) · [Français](FR-UO-Topic-gumps#uo-getgumpcount) · [Italiano](IT-UO-Topic-gumps#uo-getgumpcount) · [Español](ES-UO-Topic-gumps#uo-getgumpcount) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpcount) · [日本語](JA-UO-Topic-gumps#uo-getgumpcount) · [한국어](KO-UO-Topic-gumps#uo-getgumpcount)

<a name="uo-getgumpcount-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetGumpCount();
```

짧은 버전 GetGumpsCount: 활성 서버 검프 수.

<a name="uo-getgumpcount-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-getgumpcount-반환값"></a>
### 반환값

int >= 0 — 마지막 창의 인덱스가 아닌 창 수입니다. 0 — 목록이 비어 있습니다.

<a name="uo-getgumpcount-동작"></a>
### 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.

<a name="uo-getgumpcount-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getgumpcount-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetGumpCount();
UO.Print("GetGumpCount: " + Convert.ToString(result));
```

<a name="uo-getgumpcount-1-서버-창-확인---직접-스크립트"></a>
#### 1. 서버 창 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- 이는 창 인덱스가 아닌 서버 검프 수입니다. 현지 배낭과 지도는 여기에 포함되어 있지 않습니다.

```csharp
int count = UO.GetGumpCount();
UO.Print($"Active server gumps: {count}");
```

<a name="uo-getgumpcount-2-열린-창-id-읽기---스크립트-기능"></a>
#### 2. 열린 창 ID 읽기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 인덱스는 0부터 시작합니다. 통화마다 목록이 바뀔 수 있으므로 읽기 전에 현재 수량을 확인하세요.

```csharp
return  RunScenario();
 object? RunScenario()
{
    int count = UO.GetGumpCount();
    for (int index = 0; index < count; index++)
    {
        if (index >= UO.GetGumpCount())
            break;
        UO.Print($"Gump {index}: ID={UO.GetGumpID(index)}, serial={UO.GetGumpSerial(index)}");
    }

    return null;
}
```

<a name="uo-getgumpcount-3-시간이-지정된-창을-기다립니다---스크립트-클래스"></a>
#### 3. 시간이 지정된 창을 기다립니다 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 대기 시간은 시간 초과로 제한됩니다. 단지 창문이 존재한다고 해서 이것이 꼭 필요한 검프라는 것을 증명하는 것은 아닙니다. 선택하려면 확인하세요 ID.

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
        bool appeared = await WaitForGump(3000);
        UO.Print(appeared ? "A server gump appeared" : "No server gump within the timeout");
        return null;
    }

    async Task<bool> WaitForGump(int timeoutMs)
    {
        var timer = System.Diagnostics.Stopwatch.StartNew();
        while (timer.ElapsedMilliseconds < timeoutMs)
        {
            if (UO.GetGumpCount() > 0)
                return true;
            await WaitAsync(50);
        }

        return false;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getgumpcount-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getgumpcount-uogetgumpcount--uogetgumpcount"></a>
#### `UO.GetGumpCount()` — `UO.GetGumpCount()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GetGumpCount`](KO-Runtime-Helpers-A#helper-a606847703f4d62d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount`](KO-Runtime-Helpers-6#helper-64621b9650b3e924): `bridge.GetGumpCount()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetGumpCount() => bridge.GetGumpCount();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getgumpfulllines"></a>
## UO.GetGumpFullLines

[Українська](UO-Topic-gumps#uo-getgumpfulllines) · [Русский](RU-UO-Topic-gumps#uo-getgumpfulllines) · [English](EN-UO-Topic-gumps#uo-getgumpfulllines) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpfulllines) · [Français](FR-UO-Topic-gumps#uo-getgumpfulllines) · [Italiano](IT-UO-Topic-gumps#uo-getgumpfulllines) · [Español](ES-UO-Topic-gumps#uo-getgumpfulllines) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpfulllines) · [日本語](JA-UO-Topic-gumps#uo-getgumpfulllines) · [한국어](KO-UO-Topic-gumps#uo-getgumpfulllines)

<a name="uo-getgumpfulllines-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GetGumpFullLines(object? gumpIndex);
```

중첩된 서버 검프를 포함하여 모든 살아있는 요소에 대한 설명을 반환합니다.

<a name="uo-getgumpfulllines-매개변수"></a>
### 매개변수

- `gumpIndex` — 필수 int — 0부터 GetGumpsCount()-1까지 활성 서버 검프의 인덱스입니다. GumpID/serial가 아닙니다. 목록 외부의 음수와 인덱스는 유효하지 않습니다. 창을 열고 닫고 재정렬하면 색인이 변경될 수 있습니다. 행동하기 전에 GetGumpID/GetGumpSerial를 확인하세요.

<a name="uo-getgumpfulllines-반환값"></a>
### 반환값

Array<string> - 중첩된 요소를 포함하여 모든 살아있는 요소에 대한 설명입니다. [] - 인덱스가 잘못되었거나 일치하는 요소가 없습니다. 행 인덱스는 0로 시작합니다. ID 컨트롤이 아닙니다.

<a name="uo-getgumpfulllines-동작"></a>
### 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- 현재 제어 트리에 대한 설명: 유형, 페이지, ID, X/Y, 크기 및 지원되는 필드. 이것은 원시 서버 마크업 패키지가 아닙니다.
- SilentMode=0이면 비어 있지 않은 결과도 텍스트 창에 추가되어 열립니다. SetSilentMode(1)는 배열만 반환합니다.

<a name="uo-getgumpfulllines-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getgumpfulllines-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.GetGumpFullLines(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getgumpfulllines-1-첫-번째-줄-읽기---직접-스크립트"></a>
#### 1. 첫 번째 줄 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0 — 창 색인. ArrayLength는 라인[0]을 호출하기 전에 라인이 있는지 확인합니다.

```csharp
var lines = UO.GetGumpFullLines(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpfulllines-2-자동-창-없이-모든-라인을-순회---스크립트-기능"></a>
#### 2. 자동 창 없이 모든 라인을 순회 - 스크립트 기능

**매개변수와 실행 흐름:**

- SetSilentMode(1)는 추가 텍스트 창을 비활성화합니다. 예제에서 명시적인 Print는 여전히 해당 행을 출력합니다.
- i는 배열 인덱스입니다. 해당 설명에서 원하는 버튼/스위치의 ID를 선택하세요.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpFullLines(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpfulllines-3-마지막으로-열린-서버-창-데이터-읽기---스크립트-클래스"></a>
#### 3. 마지막으로 열린 서버 창 데이터 읽기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 개수는 마지막 창의 인덱스로 변환됩니다. 로드된 서버 Gump에서 데이터를 읽습니다. 로컬 창은 여기에 포함되지 않습니다.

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
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpFullLines(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getgumpfulllines-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getgumpfulllines-uogetgumpfulllinesgumpindex--uogetgumpfulllinesany"></a>
#### `UO.GetGumpFullLines(gumpIndex)` — `UO.GetGumpFullLines(Any)`

**매개변수:** `gumpIndex` (Any)

**결과:** `dynamic` / `Array`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-9#helper-98563d7c34c76b81).
- [`InjectionScript.Runtime.InjectionApiUO.GumpLinesResult`](KO-Runtime-Helpers-0#helper-0ffacfc2b4f045e4): `GumpLinesResult(bridge.GetGumpFullLines(Arg(0)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpFullLines`](KO-Runtime-Helpers-B#helper-b325a22fb70e6175): `bridge.GetGumpFullLines(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getgumpfulllines": return GumpLinesResult(bridge.GetGumpFullLines(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getgumpid"></a>
## UO.GetGumpID

[Українська](UO-Topic-gumps#uo-getgumpid) · [Русский](RU-UO-Topic-gumps#uo-getgumpid) · [English](EN-UO-Topic-gumps#uo-getgumpid) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpid) · [Français](FR-UO-Topic-gumps#uo-getgumpid) · [Italiano](IT-UO-Topic-gumps#uo-getgumpid) · [Español](ES-UO-Topic-gumps#uo-getgumpid) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpid) · [日本語](JA-UO-Topic-gumps#uo-getgumpid) · [한국어](KO-UO-Topic-gumps#uo-getgumpid)

<a name="uo-getgumpid-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetGumpID(object? gumpIndex);
```

서버 검프 인덱스에서 GumpID 창 유형 ID를 읽습니다.

<a name="uo-getgumpid-매개변수"></a>
### 매개변수

- `gumpIndex` — 필수 int — 0부터 GetGumpsCount()-1까지 활성 서버 검프의 인덱스입니다. GumpID/serial가 아닙니다. 목록 외부의 음수와 인덱스는 유효하지 않습니다. 창을 열고 닫고 재정렬하면 색인이 변경될 수 있습니다. 행동하기 전에 GetGumpID/GetGumpSerial를 확인하세요.

<a name="uo-getgumpid-반환값"></a>
### 반환값

int — 32 비트 창 유형 식별자 GumpID. 0는 잘못된 색인입니다(serial=0가 창 자체에 있을 수도 있음). 최상위 비트가 설정되면 int는 음수입니다. Hex(값)을 사용하여 표시합니다. 이것은 주제의 type 또는 색인이 아닙니다.

<a name="uo-getgumpid-동작"></a>
### 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- 일치하는 serial/GumpID 쌍의 경우 하나의 GetGumpInfo(info[0] 및 info[1] 필드)를 사용하세요.

<a name="uo-getgumpid-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getgumpid-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetGumpID(0);
UO.Print("GetGumpID: " + Convert.ToString(result));
```

<a name="uo-getgumpid-1-16진수로-id-표시---직접-스크립트"></a>
#### 1. 16진수로 ID 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0은 서버 목록의 첫 번째 색인입니다. 16진수는 음수 int의 비트 표현을 저장합니다.

```csharp
var value = UO.GetGumpID(0);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-getgumpid-2-체크리스트-경계---스크립트-기능"></a>
#### 2. 체크리스트 경계 - 스크립트 기능

**매개변수와 실행 흐름:**

- 변경할 수 없는 목록의 경우 개수는 마지막 인덱스 이후이므로 누락=0입니다. 마지막 유효한 인덱스는 count-1입니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var count = UO.GetGumpsCount();
    var missing = UO.GetGumpID(count);
    UO.Print(Hex(missing));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-getgumpid-3-알려진-id로-열린-창-찾기---스크립트-클래스"></a>
#### 3. 알려진 ID로 열린 창 찾기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 0x999는 ID의 예입니다. 원하는 창의 실제 ID로 바꾸세요. Index, ID 및 serial 소유자는 다른 값입니다.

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
        int wantedId = 0x00000999;
        int count = UO.GetGumpsCount();
        for (int index = 0; index < count; index++)
        {
            if (index >= UO.GetGumpsCount())
                break;
            if (UO.GetGumpID(index) == wantedId)
            {
                UO.Print($"Gump index {index}, serial {UO.GetGumpSerial(index)}");
                return index;
            }
        }

        return -1;
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getgumpid-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getgumpid-uogetgumpidgumpindex--uogetgumpidany"></a>
#### `UO.GetGumpID(gumpIndex)` — `UO.GetGumpID(Any)`

**매개변수:** `gumpIndex` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-9#helper-928dbd5956640094).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpId`](KO-Runtime-Helpers-F#helper-f0d69cebbaf39a63): `bridge.GetGumpId(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getgumpid": return new InjectionValue(bridge.GetGumpId(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getgumpinfo"></a>
## UO.GetGumpInfo

[Українська](UO-Topic-gumps#uo-getgumpinfo) · [Русский](RU-UO-Topic-gumps#uo-getgumpinfo) · [English](EN-UO-Topic-gumps#uo-getgumpinfo) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpinfo) · [Français](FR-UO-Topic-gumps#uo-getgumpinfo) · [Italiano](IT-UO-Topic-gumps#uo-getgumpinfo) · [Español](ES-UO-Topic-gumps#uo-getgumpinfo) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpinfo) · [日本語](JA-UO-Topic-gumps#uo-getgumpinfo) · [한국어](KO-UO-Topic-gumps#uo-getgumpinfo)

<a name="uo-getgumpinfo-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GetGumpInfo(object? gumpIndex);
```

단일 서버 Gump의 식별자 및 요소에 대한 일관된 스냅샷을 반환합니다.

<a name="uo-getgumpinfo-매개변수"></a>
### 매개변수

- `gumpIndex` — 필수 int — 0부터 GetGumpsCount()-1까지 활성 서버 검프의 인덱스입니다. GumpID/serial가 아닙니다. 목록 외부의 음수와 인덱스는 유효하지 않습니다. 창을 열고 닫고 재정렬하면 색인이 변경될 수 있습니다. 행동하기 전에 GetGumpID/GetGumpSerial를 확인하세요.

<a name="uo-getgumpinfo-반환값"></a>
### 반환값

배열 - 정확히 5개의 요소: [0] int serial; [1] int GumpID; [2] 비어 있지 않은 텍스트 배열<string>; [3] 일반 버튼의 배열<string> 설명; [4] 중첩된 요소를 포함하여 모든 살아있는 요소에 대한 배열<string> 설명입니다. 이 스크립트에 의해 유효하지 않거나 닫히거나 무시된 검프는 빈 배열 []을 생성합니다. 최상위 비트가 있는 ID는 음수 int로 표시됩니다. 빈 텍스트 배열 자체가 창이 없다는 의미는 아닙니다.

<a name="uo-getgumpinfo-동작"></a>
### 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- 전체 스냅샷은 하나의 게임 스레드 요청으로 복사됩니다. 반환 후 창을 변경/닫아도 저장된 배열은 변경되지 않습니다.
- 컨트롤 설명은 유형, 페이지, ID, X/Y, 크기를 나타냅니다. 버튼에는 ButtonID, 작업, toPage 및 graphic가 추가로 포함됩니다. 스위치 - ID, 선택됨, 비활성/활성. 텍스트에는 공백과 =가 포함될 수 있습니다. 문자열은 무조건 공백으로 구문 분석할 수 없습니다.
- AddGumpIgnoreByID/AddGumpIgnoreBySerial 현재 스크립트에서 이 읽기 결과만 숨깁니다. ClearGumpsIgnore는 이러한 필터를 제거합니다. GetGumpsCount는 감소하지 않습니다.

<a name="uo-getgumpinfo-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getgumpinfo-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.GetGumpInfo(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getgumpinfo-1-id-둘-다-읽기---직접-스크립트"></a>
#### 1. ID 둘 다 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- GumpIndex=0 — 첫 번째 서버 검프. 길이 검사는 누락된 창 필드에 대한 액세스를 보호합니다.
- info[0] — serial, info[1] — GumpID; 둘 다 동일한 녹음에 속합니다.

```csharp
var info = UO.GetGumpInfo(0);
if (Truth(ArrayLength(info) == 5))
{
    UO.Print("Serial=" + Hex(info[0]));
    UO.Print("GumpID=" + Hex(info[1]));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpinfo-2-실제-buttonid-나열---스크립트-기능"></a>
#### 2. 실제 ButtonID 나열 - 스크립트 기능

**매개변수와 실행 흐름:**

- info[3] — 버튼 설명 배열; 해당 줄의 ButtonID 필드는 응답에 대해 ID를 지정합니다. i는 ButtonID가 아닌 행 인덱스일 뿐입니다.
- 라디오 버튼은 라디오 버튼이며 일반 버튼 목록이 아닌 정보[4]에 나타납니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var info = UO.GetGumpInfo(0);
    if (Truth(ArrayLength(info) == 5))
    {
        var buttons = info[3];
        var i = 0;
        while (Truth(i < ArrayLength(buttons)))
        {
            UO.Print(buttons[i]);
            i = i + 1;
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpinfo-3-닫을-때까지-텍스트-저장---스크립트-클래스"></a>
#### 3. 닫을 때까지 텍스트 저장 - 스크립트 클래스

**매개변수와 실행 흐름:**

- info[2] - 텍스트 사본. 닫는 것은 금지되지 않은 창 NoClose에만 허용됩니다.
- 닫아도 저장된 텍스트는 지워지지 않습니다. 기존 창에는 빈 텍스트 배열도 허용됩니다.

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            var texts = info[2];
            UO.CloseSimpleGump(0);
            if (Truth(ArrayLength(texts) > 0))
            {
                UO.Print(texts[0]);
            }
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getgumpinfo-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getgumpinfo-uogetgumpinfogumpindex--uogetgumpinfoany"></a>
#### `UO.GetGumpInfo(gumpIndex)` — `UO.GetGumpInfo(Any)`

**매개변수:** `gumpIndex` (Any)

**결과:** `dynamic` / `Array`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-8#helper-8eba7024948fb4b2).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpId`](KO-Runtime-Helpers-F#helper-f0d69cebbaf39a63): `bridge.GetGumpId(index)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpSerial`](KO-Runtime-Helpers-6#helper-6fdb3556f671bdc9): `bridge.GetGumpSerial(index)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpTextLines`](KO-Runtime-Helpers-B#helper-be77d177108fe6c2): `bridge.GetGumpTextLines(index)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpButtonsDescription`](KO-Runtime-Helpers-3#helper-352001114b04db6b): `bridge.GetGumpButtonsDescription(index)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpFullLines`](KO-Runtime-Helpers-B#helper-b325a22fb70e6175): `bridge.GetGumpFullLines(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](KO-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(snapshot.Text)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getgumpinfo":

                {

                    int index = Arg(0);

                    GumpSnapshot snapshot;

                    if (bridge is IApiGumpAccess reader)

                        snapshot = reader.ReadGump(index);

                    else

                    {

                        int id = bridge.GetGumpId(index);

                        snapshot = id == 0 ? null : new GumpSnapshot(bridge.GetGumpSerial(index), id,

                            bridge.GetGumpTextLines(index), bridge.GetGumpButtonsDescription(index), bridge.GetGumpFullLines(index));

                    }

                    if (snapshot == null || state.IgnoredGumpIds.Contains(snapshot.Id)

                        || state.IgnoredGumpSerials.Contains(snapshot.Serial))

                        return new InjectionValue(Array.Empty<InjectionValue>());

                    return new InjectionValue(new[]

                    {

                        new InjectionValue(snapshot.Serial), new InjectionValue(snapshot.Id), StringArray(snapshot.Text),

                        StringArray(snapshot.Buttons), StringArray(snapshot.Controls)

                    });

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getgumpserial"></a>
## UO.GetGumpSerial

[Українська](UO-Topic-gumps#uo-getgumpserial) · [Русский](RU-UO-Topic-gumps#uo-getgumpserial) · [English](EN-UO-Topic-gumps#uo-getgumpserial) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpserial) · [Français](FR-UO-Topic-gumps#uo-getgumpserial) · [Italiano](IT-UO-Topic-gumps#uo-getgumpserial) · [Español](ES-UO-Topic-gumps#uo-getgumpserial) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpserial) · [日本語](JA-UO-Topic-gumps#uo-getgumpserial) · [한국어](KO-UO-Topic-gumps#uo-getgumpserial)

<a name="uo-getgumpserial-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetGumpSerial(object? gumpIndex);
```

서버 검프 인덱스로 serial 인스턴스/창 소유자를 읽습니다.

<a name="uo-getgumpserial-매개변수"></a>
### 매개변수

- `gumpIndex` — 필수 int — 0부터 GetGumpsCount()-1까지 활성 서버 검프의 인덱스입니다. GumpID/serial가 아닙니다. 목록 외부의 음수와 인덱스는 유효하지 않습니다. 창을 열고 닫고 재정렬하면 색인이 변경될 수 있습니다. 행동하기 전에 GetGumpID/GetGumpSerial를 확인하세요.

<a name="uo-getgumpserial-반환값"></a>
### 반환값

int는 창 인스턴스/소유자의 32비트 serial입니다. 0는 잘못된 색인입니다(serial=0가 창 자체에 있을 수도 있음). 최상위 비트가 설정되면 int는 음수입니다. Hex(값)을 사용하여 표시합니다. 이것은 주제의 type도 아니고 색인도 아닙니다.

<a name="uo-getgumpserial-동작"></a>
### 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- 일치하는 serial/GumpID 쌍의 경우 하나의 GetGumpInfo(info[0] 및 info[1] 필드)를 사용하세요.

<a name="uo-getgumpserial-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getgumpserial-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetGumpSerial(0);
UO.Print("GetGumpSerial: " + Convert.ToString(result));
```

<a name="uo-getgumpserial-1-16진수로-id-표시---직접-스크립트"></a>
#### 1. 16진수로 ID 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0은 서버 목록의 첫 번째 색인입니다. 16진수는 음수 int의 비트 표현을 저장합니다.

```csharp
var value = UO.GetGumpSerial(0);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-getgumpserial-2-체크리스트-경계---스크립트-기능"></a>
#### 2. 체크리스트 경계 - 스크립트 기능

**매개변수와 실행 흐름:**

- 변경할 수 없는 목록의 경우 개수는 마지막 인덱스 이후이므로 누락=0입니다. 마지막 유효한 인덱스는 count-1입니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var count = UO.GetGumpsCount();
    var missing = UO.GetGumpSerial(count);
    UO.Print(Hex(missing));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-getgumpserial-3-로드된-모든-서버-창의-소유자-표시---스크립트-클래스"></a>
#### 3. 로드된 모든 서버 창의 소유자 표시 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Serial은 서버 창 또는 명령 계약에 따른 소유자가 소유합니다. 검프 인덱스 대신 사용할 수 없습니다.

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
        int count = UO.GetGumpsCount();
        for (int index = 0; index < count; index++)
        {
            if (index >= UO.GetGumpsCount())
                break;
            int serial = UO.GetGumpSerial(index);
            UO.Print($"Window {index}: serial={UO.Int2Hex(serial)}, ID={UO.GetGumpID(index)}");
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getgumpserial-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getgumpserial-uogetgumpserialgumpindex--uogetgumpserialany"></a>
#### `UO.GetGumpSerial(gumpIndex)` — `UO.GetGumpSerial(Any)`

**매개변수:** `gumpIndex` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-2#helper-28cf92173b32bd1e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpSerial`](KO-Runtime-Helpers-6#helper-6fdb3556f671bdc9): `bridge.GetGumpSerial(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getgumpserial": return new InjectionValue(bridge.GetGumpSerial(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getgumpshortlines"></a>
## UO.GetGumpShortLines

[Українська](UO-Topic-gumps#uo-getgumpshortlines) · [Русский](RU-UO-Topic-gumps#uo-getgumpshortlines) · [English](EN-UO-Topic-gumps#uo-getgumpshortlines) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpshortlines) · [Français](FR-UO-Topic-gumps#uo-getgumpshortlines) · [Italiano](IT-UO-Topic-gumps#uo-getgumpshortlines) · [Español](ES-UO-Topic-gumps#uo-getgumpshortlines) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpshortlines) · [日本語](JA-UO-Topic-gumps#uo-getgumpshortlines) · [한국어](KO-UO-Topic-gumps#uo-getgumpshortlines)

<a name="uo-getgumpshortlines-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GetGumpShortLines(object? gumpIndex);
```

서버 Gump의 텍스트 요소 및 버튼에 대한 설명을 반환합니다.

<a name="uo-getgumpshortlines-매개변수"></a>
### 매개변수

- `gumpIndex` — 필수 int — 0부터 GetGumpsCount()-1까지 활성 서버 검프의 인덱스입니다. GumpID/serial가 아닙니다. 목록 외부의 음수와 인덱스는 유효하지 않습니다. 창을 열고 닫고 재정렬하면 색인이 변경될 수 있습니다. 행동하기 전에 GetGumpID/GetGumpSerial를 확인하세요.

<a name="uo-getgumpshortlines-반환값"></a>
### 반환값

Array<string> - 텍스트 요소 및 버튼에 대한 설명입니다. [] - 인덱스가 잘못되었거나 일치하는 요소가 없습니다. 행 인덱스는 0로 시작합니다. ID 컨트롤이 아닙니다.

<a name="uo-getgumpshortlines-동작"></a>
### 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- 짧은 목록에는 텍스트가 없고 버튼 유형이 없는 장식이 제외됩니다. 라디오 버튼이 포함되어 있습니다.
- SilentMode=0이면 비어 있지 않은 결과도 텍스트 창에 추가되어 열립니다. SetSilentMode(1)는 배열만 반환합니다.

<a name="uo-getgumpshortlines-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getgumpshortlines-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.GetGumpShortLines(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getgumpshortlines-1-첫-번째-줄-읽기---직접-스크립트"></a>
#### 1. 첫 번째 줄 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0 — 창 색인. ArrayLength는 라인[0]을 호출하기 전에 라인이 있는지 확인합니다.

```csharp
var lines = UO.GetGumpShortLines(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpshortlines-2-자동-창-없이-모든-라인을-순회---스크립트-기능"></a>
#### 2. 자동 창 없이 모든 라인을 순회 - 스크립트 기능

**매개변수와 실행 흐름:**

- SetSilentMode(1)는 추가 텍스트 창을 비활성화합니다. 예제에서 명시적인 Print는 여전히 해당 행을 출력합니다.
- i는 배열 인덱스입니다. 해당 설명에서 원하는 버튼/스위치의 ID를 선택하세요.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpShortLines(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpshortlines-3-마지막으로-열린-서버-창-데이터-읽기---스크립트-클래스"></a>
#### 3. 마지막으로 열린 서버 창 데이터 읽기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 개수는 마지막 창의 인덱스로 변환됩니다. 로드된 서버 Gump에서 데이터를 읽습니다. 로컬 창은 여기에 포함되지 않습니다.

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
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpShortLines(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getgumpshortlines-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getgumpshortlines-uogetgumpshortlinesgumpindex--uogetgumpshortlinesany"></a>
#### `UO.GetGumpShortLines(gumpIndex)` — `UO.GetGumpShortLines(Any)`

**매개변수:** `gumpIndex` (Any)

**결과:** `dynamic` / `Array`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-E#helper-e6c24ae8d103f910).
- [`InjectionScript.Runtime.InjectionApiUO.GumpLinesResult`](KO-Runtime-Helpers-0#helper-0ffacfc2b4f045e4): `GumpLinesResult(bridge.GetGumpShortLines(Arg(0)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpShortLines`](KO-Runtime-Helpers-C#helper-c945c64a1da5990f): `bridge.GetGumpShortLines(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getgumpshortlines": return GumpLinesResult(bridge.GetGumpShortLines(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getgumptextlines"></a>
## UO.GetGumpTextLines

[Українська](UO-Topic-gumps#uo-getgumptextlines) · [Русский](RU-UO-Topic-gumps#uo-getgumptextlines) · [English](EN-UO-Topic-gumps#uo-getgumptextlines) · [Deutsch](DE-UO-Topic-gumps#uo-getgumptextlines) · [Français](FR-UO-Topic-gumps#uo-getgumptextlines) · [Italiano](IT-UO-Topic-gumps#uo-getgumptextlines) · [Español](ES-UO-Topic-gumps#uo-getgumptextlines) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumptextlines) · [日本語](JA-UO-Topic-gumps#uo-getgumptextlines) · [한국어](KO-UO-Topic-gumps#uo-getgumptextlines)

<a name="uo-getgumptextlines-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GetGumpTextLines(object? gumpIndex);
```

레이블, HTML, 입력 필드 및 서버 검프 스위치 레이블의 비어 있지 않은 텍스트를 반환합니다.

<a name="uo-getgumptextlines-매개변수"></a>
### 매개변수

- `gumpIndex` — 필수 int — 0부터 GetGumpsCount()-1까지 활성 서버 검프의 인덱스입니다. GumpID/serial가 아닙니다. 목록 외부의 음수와 인덱스는 유효하지 않습니다. 창을 열고 닫고 재정렬하면 색인이 변경될 수 있습니다. 행동하기 전에 GetGumpID/GetGumpSerial를 확인하세요.

<a name="uo-getgumptextlines-반환값"></a>
### 반환값

Array<string> — 라벨, HTML, 입력 필드 및 스위치 라벨의 비어 있지 않은 텍스트입니다. [] - 인덱스가 잘못되었거나 일치하는 요소가 없습니다. 행 인덱스는 0로 시작합니다. ID 제어가 아닙니다.

<a name="uo-getgumptextlines-동작"></a>
### 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- 텍스트만; ButtonID, 크기 및 구조는 포함되지 않습니다. 추가로 아무것도 인쇄하지 않습니다.
- GetGumpTextLines는 텍스트 창을 열지 않습니다.

<a name="uo-getgumptextlines-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getgumptextlines-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.GetGumpTextLines(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getgumptextlines-1-첫-번째-줄-읽기---직접-스크립트"></a>
#### 1. 첫 번째 줄 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0 — 창 색인. ArrayLength는 라인[0]을 호출하기 전에 라인이 있는지 확인합니다.

```csharp
var lines = UO.GetGumpTextLines(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumptextlines-2-자동-창-없이-모든-라인을-순회---스크립트-기능"></a>
#### 2. 자동 창 없이 모든 라인을 순회 - 스크립트 기능

**매개변수와 실행 흐름:**

- SetSilentMode(1)는 추가 텍스트 창을 비활성화합니다. 예제에서 명시적인 Print는 여전히 해당 행을 출력합니다.
- i는 배열 인덱스입니다. 해당 설명에서 원하는 버튼/스위치의 ID를 선택하세요.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpTextLines(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumptextlines-3-마지막으로-열린-서버-창-데이터-읽기---스크립트-클래스"></a>
#### 3. 마지막으로 열린 서버 창 데이터 읽기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 개수는 마지막 창의 인덱스로 변환됩니다. 로드된 서버 Gump에서 데이터를 읽습니다. 로컬 창은 여기에 포함되지 않습니다.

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
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpTextLines(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getgumptextlines-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getgumptextlines-uogetgumptextlinesgumpindex--uogetgumptextlinesany"></a>
#### `UO.GetGumpTextLines(gumpIndex)` — `UO.GetGumpTextLines(Any)`

**매개변수:** `gumpIndex` (Any)

**결과:** `dynamic` / `Array`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-E#helper-e929db72c8b3576f).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](KO-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetGumpTextLines(Arg(0)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpTextLines`](KO-Runtime-Helpers-B#helper-be77d177108fe6c2): `bridge.GetGumpTextLines(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getgumptextlines": return StringArray(bridge.GetGumpTextLines(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getgumpscount"></a>
## UO.GetGumpsCount

[Українська](UO-Topic-gumps#uo-getgumpscount) · [Русский](RU-UO-Topic-gumps#uo-getgumpscount) · [English](EN-UO-Topic-gumps#uo-getgumpscount) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpscount) · [Français](FR-UO-Topic-gumps#uo-getgumpscount) · [Italiano](IT-UO-Topic-gumps#uo-getgumpscount) · [Español](ES-UO-Topic-gumps#uo-getgumpscount) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpscount) · [日本語](JA-UO-Topic-gumps#uo-getgumpscount) · [한국어](KO-UO-Topic-gumps#uo-getgumpscount)

<a name="uo-getgumpscount-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GetGumpsCount();
```

활성 서버 검프 수를 반환합니다.

<a name="uo-getgumpscount-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-getgumpscount-반환값"></a>
### 반환값

int >= 0 — 마지막 창의 인덱스가 아닌 창 수입니다. 0 — 목록이 비어 있습니다.

<a name="uo-getgumpscount-동작"></a>
### 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.

<a name="uo-getgumpscount-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getgumpscount-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GetGumpsCount();
UO.Print("GetGumpsCount: " + Convert.ToString(result));
```

<a name="uo-getgumpscount-1-창-확인---직접-스크립트"></a>
#### 1. 창 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- 논쟁이 없습니다. count=0는 현재 목록에 서버 창이 없음을 의미합니다.

```csharp
var count = UO.GetGumpsCount();
if (Truth(count == 0))
{
    UO.Print("No server gumps");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpscount-2-목록-id---스크립트-기능"></a>
#### 2. 목록 ID - 스크립트 기능

**매개변수와 실행 흐름:**

- i는 0의 색인입니다. 결과 ID는 목록의 위치가 아닌 창 유형을 식별합니다.
- 이동 중에 창이 변경되면 목록을 다시 읽어야 합니다. count는 인터페이스를 차단하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var count = UO.GetGumpsCount();
    var i = 0;
    while (Truth(i < count))
    {
        UO.Print(Hex(UO.GetGumpID(i)));
        i = i + 1;
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpscount-3-목록의-마지막-요소-읽기---스크립트-클래스"></a>
#### 3. 목록의 마지막 요소 읽기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- count-1는 현재 목록의 마지막 색인이며 최신 창을 보장하지는 않습니다. 읽기 전에 창이 사라진 경우 정보는 비어 있습니다.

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
        var count = UO.GetGumpsCount();
        if (Truth(count > 0))
        {
            var info = UO.GetGumpInfo(count - 1);
            UO.Print(ArrayLength(info));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getgumpscount-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getgumpscount-uogetgumpscount--uogetgumpscount"></a>
#### `UO.GetGumpsCount()` — `UO.GetGumpsCount()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-3#helper-3787d50e993604b3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount`](KO-Runtime-Helpers-6#helper-64621b9650b3e924): `bridge.GetGumpCount()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getgumpscount": return new InjectionValue(bridge.GetGumpCount());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-gumpautocheckbox"></a>
## UO.GumpAutoCheckBox

[Українська](UO-Topic-gumps#uo-gumpautocheckbox) · [Русский](RU-UO-Topic-gumps#uo-gumpautocheckbox) · [English](EN-UO-Topic-gumps#uo-gumpautocheckbox) · [Deutsch](DE-UO-Topic-gumps#uo-gumpautocheckbox) · [Français](FR-UO-Topic-gumps#uo-gumpautocheckbox) · [Italiano](IT-UO-Topic-gumps#uo-gumpautocheckbox) · [Español](ES-UO-Topic-gumps#uo-gumpautocheckbox) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-gumpautocheckbox) · [日本語](JA-UO-Topic-gumps#uo-gumpautocheckbox) · [한국어](KO-UO-Topic-gumps#uo-gumpautocheckbox)

<a name="uo-gumpautocheckbox-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.GumpAutoCheckBox(object? checkBoxID, object? value);
```

첫 번째 적합한 서버 검프에서 요소의 값을 한 번 설정합니다. 요소가 아직 존재하지 않으면 대기 시간을 저장합니다.

<a name="uo-gumpautocheckbox-매개변수"></a>
### 매개변수

- `checkBoxID` - int - 해당 유형 요소의 정확한 ID. 이것은 인덱스도 아니고 GumpID도 아니고 serial 창이 아닙니다. 0는 첫 번째 요소를 대체하지 않는 일반적인 ID입니다.
- `value` - int - 1 활성화, 0 비활성화. 0이 아닌 숫자 값도 포함됩니다. 0/1를 권장합니다. 라디오 버튼을 선택하면 해당 그룹의 인접한 라디오 버튼이 선택 취소됩니다.

<a name="uo-gumpautocheckbox-반환값"></a>
### 반환값

void - 아무것도 반환하지 않습니다. 성공도, 새 값도, 서버 확인도 반환되지 않습니다.

<a name="uo-gumpautocheckbox-동작"></a>
### 동작

- 먼저 현재 인터페이스 순서로 기존 창을 확인한 다음 새롭거나 업데이트된 서버 레이아웃을 확인합니다. 유형과 ID의 첫 번째 일치에서 한 번 실행됩니다. 특정 창의 경우 색인과 함께 NumGump*를 사용하세요.
- 보류 중인 모든 필드는 자동 버튼 응답 전에 적용됩니다. 하나의 스크립트에서 동일한 유형과 ID를 반복하면 아직 실행되지 않은 값을 대체합니다. 제한 — 1024 보류 중인 클라이언트 필드; 초과하면 스크립트 오류가 발생합니다.
- 절차가 정상적으로 완료되면 대기 시간이 절약됩니다. 소유자를 취소하거나 그의 이름으로 Terminate을 입력하면 대기 시간이 제거됩니다. TerminateAll는 절차 완료 후 남은 내용을 포함하여 모든 내용을 삭제합니다. 세상을 바꾸면 대기열이 지워집니다. 기대치는 프로필에 저장되지 않습니다.

<a name="uo-gumpautocheckbox-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-gumpautocheckbox-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.GumpAutoCheckBox");
UO.GumpAutoCheckBox(33, 1);
```

<a name="uo-gumpautocheckbox-1-즉시-채우기---직접-스크립트"></a>
#### 1. 즉시 채우기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 첫 번째 매개변수 33는 원하는 요소의 예시 ID입니다. InfoGump의 실제 ID로 바꾸세요. 두 번째는 설정할 값입니다. 요소가 없으면 작업은 보류 상태로 유지됩니다.

```csharp
UO.GumpAutoCheckBox(33, 1);
```

<a name="uo-gumpautocheckbox-2-열기-전-채우기---스크립트-기능"></a>
#### 2. 열기 전 채우기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 33는 요소의 ID이고, 100는 확인 ButtonID의 예이며, 0x40001234는 양식을 여는 개체의 serial입니다. 세 가지 값을 모두 자신의 값으로 바꾸십시오. 창이 나중에 도착한 경우에도 답변 전에 필드가 채워집니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GumpAutoCheckBox(33, 1);
    UO.WaitGump(100);
    UO.UseObject("0x40001234");
    return null;
}
```

<a name="uo-gumpautocheckbox-3-보류-중인-값-바꾸기---스크립트-클래스"></a>
#### 3. 보류 중인 값 바꾸기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 두 호출 모두 ID 33를 사용합니다. 요소가 아직 나타나지 않은 경우 마지막 값이 적용됩니다. 창이 이미 열려 있으면 두 변경 사항이 모두 순서대로 즉시 수행됩니다.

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
        UO.GumpAutoCheckBox(33, 1);
        UO.GumpAutoCheckBox(33, 0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-gumpautocheckbox-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-gumpautocheckbox-uogumpautocheckboxcheckboxid-value--uogumpautocheckboxanyany"></a>
#### `UO.GumpAutoCheckBox(checkBoxID, value)` — `UO.GumpAutoCheckBox(Any,Any)`

**매개변수:** `checkBoxID` (Any), `value` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-2#helper-28cfda0722e95f0b).
- [`InjectionScript.Runtime.InjectionApiUO.QueueGumpControl`](KO-Runtime-Helpers-D#helper-dd5498a9e1de6347): `QueueGumpControl("checkbox", Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "gumpautocheckbox": QueueGumpControl("checkbox", Arg(0), Text(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-gumpautoradiobutton"></a>
## UO.GumpAutoRadiobutton

[Українська](UO-Topic-gumps#uo-gumpautoradiobutton) · [Русский](RU-UO-Topic-gumps#uo-gumpautoradiobutton) · [English](EN-UO-Topic-gumps#uo-gumpautoradiobutton) · [Deutsch](DE-UO-Topic-gumps#uo-gumpautoradiobutton) · [Français](FR-UO-Topic-gumps#uo-gumpautoradiobutton) · [Italiano](IT-UO-Topic-gumps#uo-gumpautoradiobutton) · [Español](ES-UO-Topic-gumps#uo-gumpautoradiobutton) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-gumpautoradiobutton) · [日本語](JA-UO-Topic-gumps#uo-gumpautoradiobutton) · [한국어](KO-UO-Topic-gumps#uo-gumpautoradiobutton)

<a name="uo-gumpautoradiobutton-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.GumpAutoRadiobutton(object? radiobuttonID, object? value);
```

첫 번째 적합한 서버 검프에서 요소의 값을 한 번 설정합니다. 요소가 아직 존재하지 않으면 대기 시간을 저장합니다.

<a name="uo-gumpautoradiobutton-매개변수"></a>
### 매개변수

- `radiobuttonID` - int - 해당 유형 요소의 정확한 ID. 이것은 인덱스도 아니고 GumpID도 아니고 serial 창이 아닙니다. 0는 첫 번째 요소를 대체하지 않는 일반적인 ID입니다.
- `value` - int - 1 활성화, 0 비활성화. 0이 아닌 숫자 값도 포함됩니다. 0/1를 권장합니다. 라디오 버튼을 선택하면 해당 그룹의 인접한 라디오 버튼이 선택 취소됩니다.

<a name="uo-gumpautoradiobutton-반환값"></a>
### 반환값

void - 아무것도 반환하지 않습니다. 성공도, 새 값도, 서버 확인도 반환되지 않습니다.

<a name="uo-gumpautoradiobutton-동작"></a>
### 동작

- 먼저 현재 인터페이스 순서로 기존 창을 확인한 다음 새롭거나 업데이트된 서버 레이아웃을 확인합니다. 유형과 ID의 첫 번째 일치에서 한 번 실행됩니다. 특정 창의 경우 색인과 함께 NumGump*를 사용하세요.
- 보류 중인 모든 필드는 자동 버튼 응답 전에 적용됩니다. 하나의 스크립트에서 동일한 유형과 ID를 반복하면 아직 실행되지 않은 값을 대체합니다. 제한 — 1024 보류 중인 클라이언트 필드; 초과하면 스크립트 오류가 발생합니다.
- 절차가 정상적으로 완료되면 대기 시간이 절약됩니다. 소유자를 취소하거나 그의 이름으로 Terminate을 입력하면 대기 시간이 제거됩니다. TerminateAll는 절차 완료 후 남은 내용을 포함하여 모든 내용을 삭제합니다. 세상을 바꾸면 대기열이 지워집니다. 기대치는 프로필에 저장되지 않습니다.

<a name="uo-gumpautoradiobutton-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-gumpautoradiobutton-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.GumpAutoRadiobutton");
UO.GumpAutoRadiobutton(33, 1);
```

<a name="uo-gumpautoradiobutton-1-즉시-채우기---직접-스크립트"></a>
#### 1. 즉시 채우기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 첫 번째 매개변수 33는 원하는 요소의 예시 ID입니다. InfoGump의 실제 ID로 바꾸세요. 두 번째는 설정할 값입니다. 요소가 없으면 작업은 보류 상태로 유지됩니다.

```csharp
UO.GumpAutoRadiobutton(33, 1);
```

<a name="uo-gumpautoradiobutton-2-열기-전-채우기---스크립트-기능"></a>
#### 2. 열기 전 채우기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 33는 요소의 ID이고, 100는 확인 ButtonID의 예이며, 0x40001234는 양식을 여는 개체의 serial입니다. 세 가지 값을 모두 자신의 값으로 바꾸십시오. 창이 나중에 도착한 경우에도 답변 전에 필드가 채워집니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GumpAutoRadiobutton(33, 1);
    UO.WaitGump(100);
    UO.UseObject("0x40001234");
    return null;
}
```

<a name="uo-gumpautoradiobutton-3-보류-중인-값-바꾸기---스크립트-클래스"></a>
#### 3. 보류 중인 값 바꾸기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 두 호출 모두 ID 33를 사용합니다. 요소가 아직 나타나지 않은 경우 마지막 값이 적용됩니다. 창이 이미 열려 있으면 두 변경 사항이 모두 순서대로 즉시 수행됩니다.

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
        UO.GumpAutoRadiobutton(33, 1);
        UO.GumpAutoRadiobutton(33, 0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-gumpautoradiobutton-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-gumpautoradiobutton-uogumpautoradiobuttonradiobuttonid-value--uogumpautoradiobuttonanyany"></a>
#### `UO.GumpAutoRadiobutton(radiobuttonID, value)` — `UO.GumpAutoRadiobutton(Any,Any)`

**매개변수:** `radiobuttonID` (Any), `value` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-F#helper-fd308f0d26dad287).
- [`InjectionScript.Runtime.InjectionApiUO.QueueGumpControl`](KO-Runtime-Helpers-D#helper-dd5498a9e1de6347): `QueueGumpControl("radio", Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "gumpautoradiobutton": QueueGumpControl("radio", Arg(0), Text(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-gumpautotextentry"></a>
## UO.GumpAutoTextEntry

[Українська](UO-Topic-gumps#uo-gumpautotextentry) · [Русский](RU-UO-Topic-gumps#uo-gumpautotextentry) · [English](EN-UO-Topic-gumps#uo-gumpautotextentry) · [Deutsch](DE-UO-Topic-gumps#uo-gumpautotextentry) · [Français](FR-UO-Topic-gumps#uo-gumpautotextentry) · [Italiano](IT-UO-Topic-gumps#uo-gumpautotextentry) · [Español](ES-UO-Topic-gumps#uo-gumpautotextentry) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-gumpautotextentry) · [日本語](JA-UO-Topic-gumps#uo-gumpautotextentry) · [한국어](KO-UO-Topic-gumps#uo-gumpautotextentry)

<a name="uo-gumpautotextentry-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.GumpAutoTextEntry(object? textEntryID, object? value);
```

첫 번째 적합한 서버 검프에서 요소의 값을 한 번 설정합니다. 요소가 아직 존재하지 않으면 대기 시간을 저장합니다.

<a name="uo-gumpautotextentry-매개변수"></a>
### 매개변수

- `textEntryID` - int - 해당 유형 요소의 정확한 ID. 이것은 인덱스도 아니고 GumpID도 아니고 serial 창이 아닙니다. 0는 첫 번째 요소를 대체하지 않는 일반적인 ID입니다.
- `value` - string - 지우기 위한 빈 줄을 포함한 필드 텍스트입니다. 필드 자체의 길이 및 허용되는 문자에 대한 제한은 유지됩니다.

<a name="uo-gumpautotextentry-반환값"></a>
### 반환값

void - 아무것도 반환하지 않습니다. 성공도, 새 값도, 서버 확인도 반환되지 않습니다.

<a name="uo-gumpautotextentry-동작"></a>
### 동작

- 먼저 현재 인터페이스 순서로 기존 창을 확인한 다음 새롭거나 업데이트된 서버 레이아웃을 확인합니다. 유형과 ID의 첫 번째 일치에서 한 번 실행됩니다. 특정 창의 경우 색인과 함께 NumGump*를 사용하세요.
- 보류 중인 모든 필드는 자동 버튼 응답 전에 적용됩니다. 하나의 스크립트에서 동일한 유형과 ID를 반복하면 아직 실행되지 않은 값을 대체합니다. 제한 — 1024 보류 중인 클라이언트 필드; 초과하면 스크립트 오류가 발생합니다.
- 절차가 정상적으로 완료되면 대기 시간이 절약됩니다. 소유자를 취소하거나 그의 이름으로 Terminate을 입력하면 대기 시간이 제거됩니다. TerminateAll는 절차 완료 후 남은 내용을 포함하여 모든 내용을 삭제합니다. 세상을 바꾸면 대기열이 지워집니다. 기대치는 프로필에 저장되지 않습니다.
- 필드로 제한된 텍스트는 단축되거나 거부될 수 있습니다. 발견된 요소는 여전히 일회성 작업을 사용합니다. 이 명령은 버튼 응답을 보내지 않으며 서버를 기다리지 않습니다. 확인하려면 GetGumpInfo/NumGumpTextEntry를 사용하세요.

<a name="uo-gumpautotextentry-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-gumpautotextentry-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.GumpAutoTextEntry");
UO.GumpAutoTextEntry(33, "500");
```

<a name="uo-gumpautotextentry-1-즉시-채우기---직접-스크립트"></a>
#### 1. 즉시 채우기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 첫 번째 매개변수 33는 원하는 요소의 예시 ID입니다. InfoGump의 실제 ID로 바꾸세요. 두 번째는 설정할 값입니다. 요소가 없으면 작업은 보류 상태로 유지됩니다.

```csharp
UO.GumpAutoTextEntry(33, "500");
```

<a name="uo-gumpautotextentry-2-열기-전-채우기---스크립트-기능"></a>
#### 2. 열기 전 채우기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 33는 요소의 ID이고, 100는 확인 ButtonID의 예이며, 0x40001234는 양식을 여는 개체의 serial입니다. 세 가지 값을 모두 자신의 값으로 바꾸십시오. 창이 나중에 도착한 경우에도 답변 전에 필드가 채워집니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GumpAutoTextEntry(33, "500");
    UO.WaitGump(100);
    UO.UseObject("0x40001234");
    return null;
}
```

<a name="uo-gumpautotextentry-3-보류-중인-값-바꾸기---스크립트-클래스"></a>
#### 3. 보류 중인 값 바꾸기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 두 호출 모두 ID 33를 사용합니다. 요소가 아직 나타나지 않은 경우 마지막 값이 적용됩니다. 창이 이미 열려 있으면 두 변경 사항이 모두 순서대로 즉시 수행됩니다.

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
        UO.GumpAutoTextEntry(33, "500");
        UO.GumpAutoTextEntry(33, "");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-gumpautotextentry-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-gumpautotextentry-uogumpautotextentrytextentryid-value--uogumpautotextentryanyany"></a>
#### `UO.GumpAutoTextEntry(textEntryID, value)` — `UO.GumpAutoTextEntry(Any,Any)`

**매개변수:** `textEntryID` (Any), `value` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-B#helper-b811916c34614a7a).
- [`InjectionScript.Runtime.InjectionApiUO.QueueGumpControl`](KO-Runtime-Helpers-D#helper-dd5498a9e1de6347): `QueueGumpControl("textentry", Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "gumpautotextentry": QueueGumpControl("textentry", Arg(0), Text(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-gumpexists"></a>
## UO.GumpExists

[Українська](UO-Topic-gumps#uo-gumpexists) · [Русский](RU-UO-Topic-gumps#uo-gumpexists) · [English](EN-UO-Topic-gumps#uo-gumpexists) · [Deutsch](DE-UO-Topic-gumps#uo-gumpexists) · [Français](FR-UO-Topic-gumps#uo-gumpexists) · [Italiano](IT-UO-Topic-gumps#uo-gumpexists) · [Español](ES-UO-Topic-gumps#uo-gumpexists) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-gumpexists) · [日本語](JA-UO-Topic-gumps#uo-gumpexists) · [한국어](KO-UO-Topic-gumps#uo-gumpexists)

<a name="uo-gumpexists-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.GumpExists(object? id);
int UO.GumpExists(object? firstId, object? secondId);
```

하나의 선택기 또는 정확한 쌍 serial/GumpID를 사용하여 서버 Gump가 있는지 확인합니다.

<a name="uo-gumpexists-매개변수"></a>
### 매개변수

- `id` — 단일 인수 형식: 숫자 serial, GumpID 또는 0가 포함된 인덱스. -1는 여기서 마지막 검프를 선택하지 않습니다.
- `firstId` — 2개 인수 형식: 숫자 32비트 serial(최상위 비트가 있는 음수 int 포함).
- `secondId` — 2인수 형식: 정확한 32비트 GumpID. 0는 와일드카드가 아닌 정확한 숫자입니다. -1만 serial/GumpID/index로 firstId의 단일 인수 확인으로 다시 전환됩니다.

<a name="uo-gumpexists-반환값"></a>
### 반환값

int - 1, 해당 창이 현재 존재하는 경우; 0 그렇지 않으면. 색인, serial 또는 일치 항목 수를 반환하지 않습니다.

<a name="uo-gumpexists-동작"></a>
### 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- 수표는 창을 선택하지 않으며 예약하지도 않습니다. ID 쌍이 전체적으로 확인됩니다. 최상위 비트가 있는 ID은 필터를 비활성화하지 않습니다.

<a name="uo-gumpexists-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-gumpexists-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.GumpExists(0x87654321);
UO.Print("GumpExists: " + Convert.ToString(result));
```

<a name="uo-gumpexists-1-알려진-id-확인---직접-스크립트"></a>
#### 1. 알려진 ID 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0x87654321 — 원하는 GumpID 또는 serial. 하나의 인수는 이러한 공백 ID을 구별하지 않습니다.

```csharp
var exists = UO.GumpExists(0x87654321);
UO.Print(Convert.ToString(exists));
```

<a name="uo-gumpexists-2-정확한-쌍-확인---스크립트-기능"></a>
#### 2. 정확한 쌍 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- 첫 번째 숫자는 serial이고 두 번째 숫자는 GumpID입니다. 둘 다 부호 있는 int에서는 음수이지만 비교에서는 모든 32 비트가 유지됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var exists = UO.GumpExists(0x87654321, 0x98765432);
    if (Truth(exists))
    {
        UO.Print("Matching pair exists");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gumpexists-3-저장된-식별자-확인---스크립트-클래스"></a>
#### 3. 저장된 식별자 확인 - 스크립트 클래스

**매개변수와 실행 흐름:**

- info[0]/info[1]는 동일한 이미지에 속합니다. 존재=1는 현재 쌍이 존재함을 의미합니다. 동일한 쌍으로 다시 열린 창은 이전 창과 다르지 않습니다.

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            var exists = UO.GumpExists(info[0], info[1]);
            UO.Print(Convert.ToString(exists));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-gumpexists-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-gumpexists-uogumpexistsid--uogumpexistsany"></a>
#### `UO.GumpExists(id)` — `UO.GumpExists(Any)`

**매개변수:** `id` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GumpExists`](KO-Runtime-Helpers-D#helper-d270ddca2ddf12db).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GumpExists`](KO-Runtime-Helpers-E#helper-e77a925469838189): `bridge.GumpExists(NumberConversions.ToInt(id), -1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GumpExists(InjectionValue id) => bridge.GumpExists(NumberConversions.ToInt(id), -1);
```

<a name="uo-gumpexists-uogumpexistsfirstid-secondid--uogumpexistsanyany"></a>
#### `UO.GumpExists(firstId, secondId)` — `UO.GumpExists(Any,Any)`

**매개변수:** `firstId` (Any), `secondId` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GumpExists`](KO-Runtime-Helpers-7#helper-77759895f17add8d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GumpExists`](KO-Runtime-Helpers-E#helper-e77a925469838189): `bridge.GumpExists(NumberConversions.ToInt(firstId), NumberConversions.ToInt(secondId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(firstId)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GumpExists(InjectionValue firstId, InjectionValue secondId)

            => bridge.GumpExists(NumberConversions.ToInt(firstId), NumberConversions.ToInt(secondId));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-gumpobject"></a>
## UO.GumpObject

[Українська](UO-Topic-gumps#uo-gumpobject) · [Русский](RU-UO-Topic-gumps#uo-gumpobject) · [English](EN-UO-Topic-gumps#uo-gumpobject) · [Deutsch](DE-UO-Topic-gumps#uo-gumpobject) · [Français](FR-UO-Topic-gumps#uo-gumpobject) · [Italiano](IT-UO-Topic-gumps#uo-gumpobject) · [Español](ES-UO-Topic-gumps#uo-gumpobject) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-gumpobject) · [日本語](JA-UO-Topic-gumps#uo-gumpobject) · [한국어](KO-UO-Topic-gumps#uo-gumpobject)

<a name="uo-gumpobject-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.GumpObject(object? gumpId);
```

후속 호출을 위해 기존 서버 Gump를 선택합니다.

<a name="uo-gumpobject-매개변수"></a>
### 매개변수

- `gumpId` - int: LocalSerial 또는 ServerSerial를 먼저 일치시킨 다음 현재 검프 목록에서 인덱스 0을 찾습니다. ID 버튼이 아닙니다.

<a name="uo-gumpobject-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-gumpobject-동작"></a>
### 동작

- Bridge.SelectGump는 _selectedServerGump를 저장합니다. serial이 일치하지 않으면 0..count-1 인덱스를 사용합니다. 찾을 수 없음 - 선택한 검프가 null가 되고 메시지가 표시됩니다.
- Gump가 열리지 않고 서버에 응답이 전송되지 않습니다. 창이 열리거나 닫힐 때 인덱스가 변경됩니다. 안정적인 선택을 위해 현재 serial/id를 사용하세요.

<a name="uo-gumpobject-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-gumpobject-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.GumpObject");
UO.GumpObject(0);
```

<a name="uo-gumpobject-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 후속 호출을 위해 기존 서버 Gump를 선택합니다.

```csharp
if (Truth(UO.GumpExists(0)))
{
    UO.GumpObject(0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gumpobject-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- Bridge.SelectGump는 _selectedServerGump를 저장합니다. serial이 일치하지 않으면 0..count-1 인덱스를 사용합니다. 찾을 수 없음 - 선택한 검프가 null가 되고 메시지가 표시됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        var serial = UO.GetGumpSerial(0);
        UO.GumpObject(serial);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gumpobject-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Gump가 열리지 않고 서버에 응답이 전송되지 않습니다. 창이 열리거나 닫힐 때 인덱스가 변경됩니다. 안정적인 선택을 위해 현재 serial/id를 사용하세요.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.GumpObject(0);
            UO.Print(UO.LastGump("gumpid"));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-gumpobject-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-gumpobject-uogumpobjectgumpid--uogumpobjectany"></a>
#### `UO.GumpObject(gumpId)` — `UO.GumpObject(Any)`

**매개변수:** `gumpId` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-7#helper-7332653f8ee70df2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectGump`](KO-Runtime-Helpers-7#helper-75060c8b443810f6): `bridge.SelectGump(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "gumpobject": bridge.SelectGump(Arg(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-isgump"></a>
## UO.IsGump

[Українська](UO-Topic-gumps#uo-isgump) · [Русский](RU-UO-Topic-gumps#uo-isgump) · [English](EN-UO-Topic-gumps#uo-isgump) · [Deutsch](DE-UO-Topic-gumps#uo-isgump) · [Français](FR-UO-Topic-gumps#uo-isgump) · [Italiano](IT-UO-Topic-gumps#uo-isgump) · [Español](ES-UO-Topic-gumps#uo-isgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-isgump) · [日本語](JA-UO-Topic-gumps#uo-isgump) · [한국어](KO-UO-Topic-gumps#uo-isgump)

<a name="uo-isgump-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.IsGump();
```

활성 서버 검프가 하나 이상 있는지 확인합니다.

<a name="uo-isgump-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-isgump-반환값"></a>
### 반환값

int — 1, 목록이 비어 있지 않은 경우; 0 비어 있는 경우. 이는 창 수가 아니라 가용성을 나타내는 표시입니다.

<a name="uo-isgump-동작"></a>
### 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.

<a name="uo-isgump-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-isgump-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.IsGump();
UO.Print("IsGump: " + Convert.ToString(result));
```

<a name="uo-isgump-1-조건부-읽기---직접-스크립트"></a>
#### 1. 조건부 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 논쟁이 없습니다. GetGumpInfo(0)는 첫 번째 요소를 읽고 창이 이미 닫혀 있으면 빈 배열을 반환할 수 있습니다.

```csharp
if (Truth(UO.IsGump()))
{
    var info = UO.GetGumpInfo(0);
    UO.Print(ArrayLength(info));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isgump-2-양과-존재를-구별---스크립트-기능"></a>
#### 2. 양과 존재를 구별 - 스크립트 기능

**매개변수와 실행 흐름:**

- 세 개의 안정적인 창이 있는 경우=1, 개수=3.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var present = UO.IsGump();
    var count = UO.GetGumpsCount();
    UO.Print(Convert.ToString(present) + "/" + Convert.ToString(count));
    return null;
}
```

<a name="uo-isgump-3-제한된-대기---스크립트-클래스"></a>
#### 3. 제한된 대기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 약 3000ms 이상 기다리지 말고 50ms마다 확인하세요. 최종 현재는 대기 후의 상태를 보여줍니다.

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
        var started = Now();
        while (Truth(UO.IsGump() == 0) && Truth(Now() - started < 3000))
        {
            await Delay(50);
        }

        var present = UO.IsGump();
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-isgump-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-isgump-uoisgump--uoisgump"></a>
#### `UO.IsGump()` — `UO.IsGump()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-1#helper-1cbb65a27becb975).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount`](KO-Runtime-Helpers-6#helper-64621b9650b3e924): `bridge.GetGumpCount()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "isgump": return new InjectionValue(bridge.GetGumpCount() > 0 ? 1 : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-isgumpcanbeclosed"></a>
## UO.IsGumpCanBeClosed

[Українська](UO-Topic-gumps#uo-isgumpcanbeclosed) · [Русский](RU-UO-Topic-gumps#uo-isgumpcanbeclosed) · [English](EN-UO-Topic-gumps#uo-isgumpcanbeclosed) · [Deutsch](DE-UO-Topic-gumps#uo-isgumpcanbeclosed) · [Français](FR-UO-Topic-gumps#uo-isgumpcanbeclosed) · [Italiano](IT-UO-Topic-gumps#uo-isgumpcanbeclosed) · [Español](ES-UO-Topic-gumps#uo-isgumpcanbeclosed) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-isgumpcanbeclosed) · [日本語](JA-UO-Topic-gumps#uo-isgumpcanbeclosed) · [한국어](KO-UO-Topic-gumps#uo-isgumpcanbeclosed)

<a name="uo-isgumpcanbeclosed-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.IsGumpCanBeClosed(object? gumpIndex);
```

서버 검프의 로컬 마우스 오른쪽 버튼 클릭 닫기가 허용되는지 확인합니다.

<a name="uo-isgumpcanbeclosed-매개변수"></a>
### 매개변수

- `gumpIndex` — 필수 int — 0부터 GetGumpsCount()-1까지 활성 서버 검프의 인덱스입니다. GumpID/serial가 아닙니다. 목록 외부의 음수와 인덱스는 유효하지 않습니다. 창을 열고 닫고 재정렬하면 색인이 변경될 수 있습니다. 행동하기 전에 GetGumpID/GetGumpSerial를 확인하세요.

<a name="uo-isgumpcanbeclosed-반환값"></a>
### 반환값

int — 1, 창이 존재하고 CanCloseWithRightClick가 활성화된 경우; 그렇지 않으면 0. 이는 닫았거나 취소 버튼이 있어서 발생하는 것이 아닙니다.

<a name="uo-isgumpcanbeclosed-동작"></a>
### 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- NoClose는 CloseSimpleGump을 금지합니다. ButtonID를 서버에 보내는 기능은 별도의 작업입니다.

<a name="uo-isgumpcanbeclosed-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-isgumpcanbeclosed-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.IsGumpCanBeClosed(0);
UO.Print("IsGumpCanBeClosed: " + Convert.ToString(result));
```

<a name="uo-isgumpcanbeclosed-1-조건부-닫기---직접-스크립트"></a>
#### 1. 조건부 닫기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0 — 창 색인. 검증과 종결은 서로 다른 과제입니다. 인덱스는 그들 사이에서 변경될 수 있습니다.

```csharp
if (Truth(UO.IsGumpCanBeClosed(0)))
{
    UO.CloseSimpleGump(0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isgumpcanbeclosed-2-닫기-표시-비활성화---스크립트-기능"></a>
#### 2. 닫기 표시 비활성화 - 스크립트 기능

**매개변수와 실행 흐름:**

- 기존 창에서 closable=0는 창이 없는 것이 아니라 창을 닫을 수 없다는 의미입니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        var closable = UO.IsGumpCanBeClosed(0);
        UO.Print(Convert.ToString(closable));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isgumpcanbeclosed-3-잘못된-인덱스---스크립트-클래스"></a>
#### 3. 잘못된 인덱스 - 스크립트 클래스

**매개변수와 실행 흐름:**

- -1는 이 인덱스 명령에 유효하지 않으며 0를 제공합니다. 이것은 마지막 창 선택이 아닙니다.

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
        var result = UO.IsGumpCanBeClosed(-1);
        UO.Print(Convert.ToString(result));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-isgumpcanbeclosed-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-isgumpcanbeclosed-uoisgumpcanbeclosedgumpindex--uoisgumpcanbeclosedany"></a>
#### `UO.IsGumpCanBeClosed(gumpIndex)` — `UO.IsGumpCanBeClosed(Any)`

**매개변수:** `gumpIndex` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-0#helper-0852acc1d32907ac).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsGumpCanBeClosed`](KO-Runtime-Helpers-0#helper-0593190361cf805b): `bridge.IsGumpCanBeClosed(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "isgumpcanbeclosed": return new InjectionValue(bridge.IsGumpCanBeClosed(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-lastgump"></a>
## UO.LastGump

[Українська](UO-Topic-gumps#uo-lastgump) · [Русский](RU-UO-Topic-gumps#uo-lastgump) · [English](EN-UO-Topic-gumps#uo-lastgump) · [Deutsch](DE-UO-Topic-gumps#uo-lastgump) · [Français](FR-UO-Topic-gumps#uo-lastgump) · [Italiano](IT-UO-Topic-gumps#uo-lastgump) · [Español](ES-UO-Topic-gumps#uo-lastgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-lastgump) · [日本語](JA-UO-Topic-gumps#uo-lastgump) · [한국어](KO-UO-Topic-gumps#uo-lastgump)

<a name="uo-lastgump-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.LastGump(object? identifier);
dynamic UO.LastGump(object? identifier, object? key);
```

선택한 서버 Gump의 한 필드를 읽습니다. 이 스크립트에 의해 선택된 창이나 현재 목록의 마지막 요소를 사용합니다.

<a name="uo-lastgump-매개변수"></a>
### 매개변수

- `identifier` - string 대소문자를 구분하지 않습니다. 지원되는 모든 값과 결과 유형은 반품 섹션에 나열되어 있습니다. 알 수 없는 이름은 빈 문자열을 반환합니다.
- `key` - 선택 사항 int, 기본값 - 1. 버튼/텍스트/object/명령의 경우 0로 색인을 생성하세요. 이것은 ID 제어가 아닙니다. 음수 인덱스와 범위를 벗어나면 버튼의 경우 0이 되고 텍스트 필드의 경우 빈 문자열이 표시됩니다. 다른 식별자는 키를 사용하지 않습니다.

<a name="uo-lastgump-반환값"></a>
### 반환값

결과 유형은 식별자에 따라 다릅니다. int: Buttonlen — 일반 버튼 수; 버튼 — 인덱스 키별 ButtonID입니다. textlen — 사용 가능한 텍스트 요소 수; injid — 현재 창 인덱스; 회신 — 0 (응답 내역은 저장되지 않습니다); inclient — 발견된 라이브 창의 경우 1, 없는 경우 0; objectcount - 중첩된 컨트롤을 포함한 라이브 컨트롤의 수입니다. string: serial 및 gumpid - 16진수 문자열 0xXXXXXXXX; text — 인덱스 키의 요소 텍스트입니다. object — 컨트롤 유형 이름; 명령 — 컨트롤에 대한 설명(유형, 페이지, ID, 좌표, 크기 및 지원되는 필드) 창이 없으면 숫자 식별자는 0를 제공하고 문자열 식별자는 빈 문자열을 제공합니다. injid=0도 유효한 첫 번째 색인입니다. 0 자체만으로는 창이 없음을 증명하지 않습니다. 이것은 Array나 Pascal TGumpInfo가 아닙니다.

<a name="uo-lastgump-동작"></a>
### 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- SelectGump/InfoGump는 현재 런타임에서만 선택한 창을 지정합니다. 선택한 창이 닫히면 현재 목록의 마지막 항목이 사용됩니다. 이는 반드시 가장 최근 항목일 필요는 없습니다.
- textlen/text는 서버 패키지의 원래 문자열 풀이 아닌 사용 가능한 텍스트 컨트롤을 참조합니다. object/command는 라이브 컨트롤의 전체 트리를 나타냅니다. 다른 목록의 인덱스는 혼합될 수 없습니다.
- 각 호출은 현재 상태를 개별적으로 읽습니다. 일치하는 serial, GumpID 및 목록의 경우 GetGumpInfo를 사용하세요.

<a name="uo-lastgump-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-lastgump-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.LastGump("gumpid");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-lastgump-1-선택한-창의-id-읽기---직접-스크립트"></a>
#### 1. 선택한 창의 ID 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- gumpid 및 serial는 이미 16진수로 형식화된 문자열을 반환합니다. 추가 16진수가 필요하지 않습니다. 빈 줄은 읽을 때 창이 없음을 의미합니다.

```csharp
var id = UO.LastGump("gumpid");
var serial = UO.LastGump("serial");
UO.Print(id + " / " + serial);
```

<a name="uo-lastgump-2-buttonid-열거---스크립트-함수"></a>
#### 2. ButtonID 열거 - 스크립트 함수

**매개변수와 실행 흐름:**

- Buttonlen — 버튼 수; i는 0부터 count-1까지의 행 인덱스입니다. 버튼 - 그래픽이나 색인이 아닌 답변용 ID입니다. 창을 변경할 때 목록을 다시 읽으십시오.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var count = UO.LastGump("buttonlen");
    var i = 0;
    while (Truth(i < count))
    {
        var button = UO.LastGump("button", i);
        UO.Print(Convert.ToString(button));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-lastgump-3-선택-후-텍스트-읽기---스크립트-클래스"></a>
#### 3. 선택 후 텍스트 읽기 - 스크립트 클래스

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
        if (Truth(UO.LastGump("inclient")))
        {
            var count = UO.LastGump("textlen");
            if (Truth(count > 0))
            {
                UO.Print(UO.LastGump("text", 0));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-lastgump-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-lastgump-uolastgumpidentifier--uolastgumpstring"></a>
#### `UO.LastGump(identifier)` — `UO.LastGump(String)`

**매개변수:** `identifier` (String)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.LastGump`](KO-Runtime-Helpers-4#helper-401e20bd202fb9a7).
- [`InjectionScript.Runtime.InjectionApiUO.LastGump`](KO-Runtime-Helpers-7#helper-7961ca739090ec56): `LastGump(identifier, -1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public InjectionValue LastGump(string identifier) => LastGump(identifier, -1);
```

<a name="uo-lastgump-uolastgumpidentifier-key--uolastgumpstringinteger"></a>
#### `UO.LastGump(identifier, key)` — `UO.LastGump(String,Integer)`

**매개변수:** `identifier` (String), `key` (Integer)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.LastGump`](KO-Runtime-Helpers-7#helper-7961ca739090ec56).
- [`InjectionScript.Runtime.InjectionApiUO.ConvertGumpValue`](KO-Runtime-Helpers-B#helper-b45c2c620d345f06): `ConvertGumpValue(identifier, bridge.GetGumpValue(-1, identifier, key))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpValue`](KO-Runtime-Helpers-1#helper-194482a749b7eca4): `bridge.GetGumpValue(-1, identifier, key)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public InjectionValue LastGump(string identifier, int key) => ConvertGumpValue(identifier, bridge.GetGumpValue(-1, identifier, key));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-numgumpbutton"></a>
## UO.NumGumpButton

[Українська](UO-Topic-gumps#uo-numgumpbutton) · [Русский](RU-UO-Topic-gumps#uo-numgumpbutton) · [English](EN-UO-Topic-gumps#uo-numgumpbutton) · [Deutsch](DE-UO-Topic-gumps#uo-numgumpbutton) · [Français](FR-UO-Topic-gumps#uo-numgumpbutton) · [Italiano](IT-UO-Topic-gumps#uo-numgumpbutton) · [Español](ES-UO-Topic-gumps#uo-numgumpbutton) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-numgumpbutton) · [日本語](JA-UO-Topic-gumps#uo-numgumpbutton) · [한국어](KO-UO-Topic-gumps#uo-numgumpbutton)

<a name="uo-numgumpbutton-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.NumGumpButton(object? gumpIndex, object? value);
```

엄격한 창 인덱스와 정확한 ButtonID를 기반으로 기존 서버 검프 버튼을 활성화합니다.

<a name="uo-numgumpbutton-매개변수"></a>
### 매개변수

- `gumpIndex` — 필수 int — 0부터 GetGumpsCount()-1까지 활성 서버 검프의 인덱스입니다. GumpID/serial가 아닙니다. 목록 외부의 음수와 인덱스는 유효하지 않습니다. 창을 열고 닫고 재정렬하면 색인이 변경될 수 있습니다. 행동하기 전에 GetGumpID/GetGumpSerial를 확인하세요.
- `value` - int - 일반 버튼 설명의 ButtonID입니다. 줄번호도 아니고, graphic 버튼도 아니고, GumpID도 아닙니다.

<a name="uo-numgumpbutton-반환값"></a>
### 반환값

int (bool) - 1, 창과 버튼이 발견되고 로컬 작업이 수행되는 경우; 0 창/버튼이 없는 경우. 페이지를 변경하면 1도 반환됩니다. 이는 서버 처리에 대한 확인이 아닙니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="uo-numgumpbutton-동작"></a>
### 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- SwitchPage 버튼은 페이지를 로컬로 전환합니다. 활성화 버튼을 누르면 검프 응답이 발생합니다. 창문은 보통 닫힙니다. SendGumpSelect와 달리 이 명령에는 컨트롤 트리에 기존 ButtonID가 필요합니다.

<a name="uo-numgumpbutton-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-numgumpbutton-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.NumGumpButton(0, 77);
UO.Print("NumGumpButton: " + Convert.ToString(result));
```

<a name="uo-numgumpbutton-1-잘-알려진-버튼-누르기---직접-스크립트"></a>
#### 1. 잘 알려진 버튼 누르기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0은 창 인덱스이고, 77는 검사기의 ButtonID 예시입니다. 귀하의 양식에는 실제 ID가 필요합니다.

```csharp
var ok = UO.NumGumpButton(0, 77);
if (Truth(ok == 0))
{
    UO.Print("Button not found");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-numgumpbutton-2-창-유형을-먼저-확인하세요---스크립트-기능"></a>
#### 2. 창 유형을 먼저 확인하세요 - 스크립트 기능

**매개변수와 실행 흐름:**

- 0x12345678은 예상되는 GumpID이고, 100는 ButtonID입니다. 이 두 숫자는 서로 다른 공백 ID에 속합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpID(0) == 0x12345678))
    {
        var ok = UO.NumGumpButton(0, 100);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-numgumpbutton-3-버튼-앞의-체크박스-변경---스크립트-클래스"></a>
#### 3. 버튼 앞의 체크박스 변경 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 33 - ID 확인란, 1 - 활성화, 100 - ID 버튼. 확인란 상태는 활성화 버튼에 대한 응답에만 포함됩니다.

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
        if (Truth(UO.NumGumpCheckBox(0, 33, 1)))
        {
            var ok = UO.NumGumpButton(0, 100);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-numgumpbutton-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-numgumpbutton-uonumgumpbuttongumpindex-value--uonumgumpbuttonanyany"></a>
#### `UO.NumGumpButton(gumpIndex, value)` — `UO.NumGumpButton(Any,Any)`

**매개변수:** `gumpIndex` (Any), `value` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-3#helper-3eee58472c3d56a3).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ActivateGumpButton`](KO-Runtime-Helpers-B#helper-b514c45414447071): `bridge.ActivateGumpButton(Arg(0), Arg(1))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "numgumpbutton": return (bridge is IApiGumpAccess buttons

                    ? buttons.ActivateGumpButtonAtIndex(Arg(0), Arg(1)) : bridge.ActivateGumpButton(Arg(0), Arg(1))) != 0 ? InjectionValue.True : InjectionValue.False;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-numgumpcheckbox"></a>
## UO.NumGumpCheckBox

[Українська](UO-Topic-gumps#uo-numgumpcheckbox) · [Русский](RU-UO-Topic-gumps#uo-numgumpcheckbox) · [English](EN-UO-Topic-gumps#uo-numgumpcheckbox) · [Deutsch](DE-UO-Topic-gumps#uo-numgumpcheckbox) · [Français](FR-UO-Topic-gumps#uo-numgumpcheckbox) · [Italiano](IT-UO-Topic-gumps#uo-numgumpcheckbox) · [Español](ES-UO-Topic-gumps#uo-numgumpcheckbox) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-numgumpcheckbox) · [日本語](JA-UO-Topic-gumps#uo-numgumpcheckbox) · [한국어](KO-UO-Topic-gumps#uo-numgumpcheckbox)

<a name="uo-numgumpcheckbox-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.NumGumpCheckBox(object? gumpIndex, object? cbid, object? value);
```

서버 검프의 플래그 상태를 인덱스별로 설정합니다.

<a name="uo-numgumpcheckbox-매개변수"></a>
### 매개변수

- `gumpIndex` — 필수 int — 0부터 GetGumpsCount()-1까지 활성 서버 검프의 인덱스입니다. GumpID/serial가 아닙니다. 목록 외부의 음수와 인덱스는 유효하지 않습니다. 창을 열고 닫고 재정렬하면 색인이 변경될 수 있습니다. 행동하기 전에 GetGumpID/GetGumpSerial를 확인하세요.
- `cbid` - int - 검프 설명의 정확한 ID 요소입니다. 이는 요소의 일련번호가 아닙니다. 누락된 ID는 색인으로 대체되지 않습니다.
- `value` — int — 1 활성화/선택, 0 비활성화. 0이 아닌 숫자 값, true 및 selected도 인식됩니다. 0 및 1를 권장합니다.

<a name="uo-numgumpcheckbox-반환값"></a>
### 반환값

int (bool) — 1, 필요한 요소가 발견되고 최종 값이 지정된 요소와 일치하는 경우; 0 색인이 유효하지 않은 경우 ID/요소 유형이 누락되었거나 필드가 정확한 값을 사용하지 않은 경우입니다. 이미 설정된 값을 재설정해도 성공합니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="uo-numgumpcheckbox-동작"></a>
### 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- 로컬 상태를 변경합니다. 필드와 선택된 라디오 버튼이 전송되고 버튼 응답이 이어집니다.
- 라디오 버튼을 선택하면 동일한 그룹의 인접한 라디오 버튼이 선택 취소됩니다. 일반 확인란은 독립적입니다.

<a name="uo-numgumpcheckbox-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-numgumpcheckbox-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.NumGumpCheckBox(0, 33, 1);
UO.Print("NumGumpCheckBox: " + Convert.ToString(result));
```

<a name="uo-numgumpcheckbox-1-값-설정-및-결과-확인---직접-스크립트"></a>
#### 1. 값 설정 및 결과 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0 — 창 인덱스; 33 — 정확한 CBID; 1 - 새로운 값. 검프에서 33를 ID로 바꾸세요.

```csharp
var ok = UO.NumGumpCheckBox(0, 33, 1);
if (Truth(ok == 0))
{
    UO.Print("Control missing or value rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-numgumpcheckbox-2-값-지우기---스크립트-기능"></a>
#### 2. 값 지우기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 0 필드를 지우거나 선택을 취소합니다. 필드의 새 값이 아닌 변경 성공이 반환됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.NumGumpCheckBox(0, 33, 0);
    UO.Print(Convert.ToString(ok));
    return null;
}
```

<a name="uo-numgumpcheckbox-3-답장-전-채우기---스크립트-클래스"></a>
#### 3. 답장 전 채우기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 100 - 서버 ButtonID 확인 예시; 창문의 ID를 교체해야 합니다. 0 ~ SendGumpSelect(0,100)는 창 인덱스입니다.
- 대답은 검프를 닫고 인덱스를 변경할 수 있습니다. 전송됨은 로컬 전송을 의미하며, 서버에서 확인되지 않은 작업의 결과입니다.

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
        if (Truth(UO.NumGumpCheckBox(0, 33, 1)))
        {
            var sent = UO.SendGumpSelect(0, 100);
            UO.Print(Convert.ToString(sent));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-numgumpcheckbox-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-numgumpcheckbox-uonumgumpcheckboxgumpindex-cbid-value--uonumgumpcheckboxanyanyany"></a>
#### `UO.NumGumpCheckBox(gumpIndex, cbid, value)` — `UO.NumGumpCheckBox(Any,Any,Any)`

**매개변수:** `gumpIndex` (Any), `cbid` (Any), `value` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-7#helper-7784e001c8ba1ba0).
- [`InjectionScript.Runtime.InjectionApiUO.SetIndexedGumpValue`](KO-Runtime-Helpers-4#helper-4a1554e8782dbe71): `SetIndexedGumpValue(Arg(0), "checkbox", Arg(1), Text(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(2)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "numgumpcheckbox": return SetIndexedGumpValue(Arg(0), "checkbox", Arg(1), Text(2));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-numgumpradiobutton"></a>
## UO.NumGumpRadiobutton

[Українська](UO-Topic-gumps#uo-numgumpradiobutton) · [Русский](RU-UO-Topic-gumps#uo-numgumpradiobutton) · [English](EN-UO-Topic-gumps#uo-numgumpradiobutton) · [Deutsch](DE-UO-Topic-gumps#uo-numgumpradiobutton) · [Français](FR-UO-Topic-gumps#uo-numgumpradiobutton) · [Italiano](IT-UO-Topic-gumps#uo-numgumpradiobutton) · [Español](ES-UO-Topic-gumps#uo-numgumpradiobutton) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-numgumpradiobutton) · [日本語](JA-UO-Topic-gumps#uo-numgumpradiobutton) · [한국어](KO-UO-Topic-gumps#uo-numgumpradiobutton)

<a name="uo-numgumpradiobutton-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.NumGumpRadiobutton(object? gumpIndex, object? radiobuttonID, object? value);
```

인덱스별로 서버 검프의 라디오 버튼 상태를 설정합니다.

<a name="uo-numgumpradiobutton-매개변수"></a>
### 매개변수

- `gumpIndex` — 필수 int — 0부터 GetGumpsCount()-1까지 활성 서버 검프의 인덱스입니다. GumpID/serial가 아닙니다. 목록 외부의 음수와 인덱스는 유효하지 않습니다. 창을 열고 닫고 재정렬하면 색인이 변경될 수 있습니다. 행동하기 전에 GetGumpID/GetGumpSerial를 확인하세요.
- `radiobuttonID` - int - 검프 설명의 정확한 ID 요소입니다. 이는 요소의 일련번호가 아닙니다. 누락된 ID는 색인으로 대체되지 않습니다.
- `value` — int — 1 활성화/선택, 0 비활성화. 0이 아닌 숫자 값, true 및 selected도 인식됩니다. 0 및 1를 권장합니다.

<a name="uo-numgumpradiobutton-반환값"></a>
### 반환값

int (bool) — 1, 필요한 요소가 발견되고 최종 값이 지정된 요소와 일치하는 경우; 0 색인이 유효하지 않은 경우 ID/요소 유형이 누락되었거나 필드가 정확한 값을 사용하지 않은 경우입니다. 이미 설정된 값을 재설정해도 성공합니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="uo-numgumpradiobutton-동작"></a>
### 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- 로컬 상태를 변경합니다. 필드와 선택된 라디오 버튼이 전송되고 버튼 응답이 이어집니다.
- 라디오 버튼을 선택하면 동일한 그룹의 인접한 라디오 버튼이 선택 취소됩니다. 일반 확인란은 독립적입니다.

<a name="uo-numgumpradiobutton-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-numgumpradiobutton-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.NumGumpRadiobutton(0, 33, 1);
UO.Print("NumGumpRadiobutton: " + Convert.ToString(result));
```

<a name="uo-numgumpradiobutton-1-값-설정-및-결과-확인---직접-스크립트"></a>
#### 1. 값 설정 및 결과 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0 — 창 인덱스; 33 — 정확한 RadiobuttonID; 1 - 새로운 값. 검프에서 33를 ID로 바꾸세요.

```csharp
var ok = UO.NumGumpRadiobutton(0, 33, 1);
if (Truth(ok == 0))
{
    UO.Print("Control missing or value rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-numgumpradiobutton-2-값-지우기---스크립트-기능"></a>
#### 2. 값 지우기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 0 필드를 지우거나 선택을 취소합니다. 필드의 새 값이 아닌 변경 성공이 반환됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.NumGumpRadiobutton(0, 33, 0);
    UO.Print(Convert.ToString(ok));
    return null;
}
```

<a name="uo-numgumpradiobutton-3-답장-전-채우기---스크립트-클래스"></a>
#### 3. 답장 전 채우기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 100 - 서버 ButtonID 확인 예시; 창문의 ID를 교체해야 합니다. 0 ~ SendGumpSelect(0,100)는 창 인덱스입니다.
- 대답은 검프를 닫고 인덱스를 변경할 수 있습니다. 전송됨은 로컬 전송을 의미하며, 서버에서 확인되지 않은 작업의 결과입니다.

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
        if (Truth(UO.NumGumpRadiobutton(0, 33, 1)))
        {
            var sent = UO.SendGumpSelect(0, 100);
            UO.Print(Convert.ToString(sent));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-numgumpradiobutton-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-numgumpradiobutton-uonumgumpradiobuttongumpindex-radiobuttonid-value--uonumgumpradiobuttonanyanyany"></a>
#### `UO.NumGumpRadiobutton(gumpIndex, radiobuttonID, value)` — `UO.NumGumpRadiobutton(Any,Any,Any)`

**매개변수:** `gumpIndex` (Any), `radiobuttonID` (Any), `value` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-F#helper-f7b8d2ff632f4086).
- [`InjectionScript.Runtime.InjectionApiUO.SetIndexedGumpValue`](KO-Runtime-Helpers-4#helper-4a1554e8782dbe71): `SetIndexedGumpValue(Arg(0), "radio", Arg(1), Text(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(2)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "numgumpradiobutton": return SetIndexedGumpValue(Arg(0), "radio", Arg(1), Text(2));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-numgumptextentry"></a>
## UO.NumGumpTextEntry

[Українська](UO-Topic-gumps#uo-numgumptextentry) · [Русский](RU-UO-Topic-gumps#uo-numgumptextentry) · [English](EN-UO-Topic-gumps#uo-numgumptextentry) · [Deutsch](DE-UO-Topic-gumps#uo-numgumptextentry) · [Français](FR-UO-Topic-gumps#uo-numgumptextentry) · [Italiano](IT-UO-Topic-gumps#uo-numgumptextentry) · [Español](ES-UO-Topic-gumps#uo-numgumptextentry) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-numgumptextentry) · [日本語](JA-UO-Topic-gumps#uo-numgumptextentry) · [한국어](KO-UO-Topic-gumps#uo-numgumptextentry)

<a name="uo-numgumptextentry-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.NumGumpTextEntry(object? gumpIndex, object? textEntryID, object? value);
```

서버 검프의 입력 필드 텍스트를 인덱스별로 설정합니다.

<a name="uo-numgumptextentry-매개변수"></a>
### 매개변수

- `gumpIndex` — 필수 int — 0부터 GetGumpsCount()-1까지 활성 서버 검프의 인덱스입니다. GumpID/serial가 아닙니다. 목록 외부의 음수와 인덱스는 유효하지 않습니다. 창을 열고 닫고 재정렬하면 색인이 변경될 수 있습니다. 행동하기 전에 GetGumpID/GetGumpSerial를 확인하세요.
- `textEntryID` - int - 검프 설명의 정확한 ID 요소입니다. 이는 요소의 일련번호가 아닙니다. 누락된 ID는 색인으로 대체되지 않습니다.
- `value` - string - 새 텍스트. 빈 문자열은 필드를 지웁니다. 필드 자체의 길이/문자 제한은 유지됩니다.

<a name="uo-numgumptextentry-반환값"></a>
### 반환값

int (bool) — 1, 필요한 요소가 발견되고 최종 값이 지정된 요소와 일치하는 경우; 0 색인이 유효하지 않은 경우 ID/요소 유형이 누락되었거나 필드가 정확한 값을 사용하지 않은 경우입니다. 이미 설정된 값을 재설정해도 성공합니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="uo-numgumptextentry-동작"></a>
### 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- 로컬 상태를 변경합니다. 필드와 선택된 라디오 버튼이 전송되고 버튼 응답이 이어집니다.
- 라디오 버튼을 선택하면 동일한 그룹의 인접한 라디오 버튼이 선택 취소됩니다. 일반 확인란은 독립적입니다.

<a name="uo-numgumptextentry-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-numgumptextentry-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.NumGumpTextEntry(0, 33, "500");
UO.Print("NumGumpTextEntry: " + Convert.ToString(result));
```

<a name="uo-numgumptextentry-1-값-설정-및-결과-확인---직접-스크립트"></a>
#### 1. 값 설정 및 결과 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0 — 창 인덱스; 33 — 정확한 TextEntryID; '500'는 새로운 값입니다. 검프에서 33를 ID로 바꾸세요.

```csharp
var ok = UO.NumGumpTextEntry(0, 33, "500");
if (Truth(ok == 0))
{
    UO.Print("Control missing or value rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-numgumptextentry-2-값-지우기---스크립트-기능"></a>
#### 2. 값 지우기 - 스크립트 기능

**매개변수와 실행 흐름:**

- ''는 필드를 지우거나 선택을 취소합니다. 필드의 새 값이 아닌 변경 성공이 반환됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.NumGumpTextEntry(0, 33, "");
    UO.Print(Convert.ToString(ok));
    return null;
}
```

<a name="uo-numgumptextentry-3-답장-전-채우기---스크립트-클래스"></a>
#### 3. 답장 전 채우기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 100 - 서버 ButtonID 확인 예시; 창문의 ID를 교체해야 합니다. 0 ~ SendGumpSelect(0,100)는 창 인덱스입니다.
- 대답은 검프를 닫고 인덱스를 변경할 수 있습니다. 전송됨은 로컬 전송을 의미하며, 서버에서 확인되지 않은 작업의 결과입니다.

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
        if (Truth(UO.NumGumpTextEntry(0, 33, "500")))
        {
            var sent = UO.SendGumpSelect(0, 100);
            UO.Print(Convert.ToString(sent));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-numgumptextentry-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-numgumptextentry-uonumgumptextentrygumpindex-textentryid-value--uonumgumptextentryanyanyany"></a>
#### `UO.NumGumpTextEntry(gumpIndex, textEntryID, value)` — `UO.NumGumpTextEntry(Any,Any,Any)`

**매개변수:** `gumpIndex` (Any), `textEntryID` (Any), `value` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-5#helper-52edb019b57501d2).
- [`InjectionScript.Runtime.InjectionApiUO.SetIndexedGumpValue`](KO-Runtime-Helpers-4#helper-4a1554e8782dbe71): `SetIndexedGumpValue(Arg(0), "textentry", Arg(1), Text(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(2)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "numgumptextentry": return SetIndexedGumpValue(Arg(0), "textentry", Arg(1), Text(2));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-selectgump"></a>
## UO.SelectGump

[Українська](UO-Topic-gumps#uo-selectgump) · [Русский](RU-UO-Topic-gumps#uo-selectgump) · [English](EN-UO-Topic-gumps#uo-selectgump) · [Deutsch](DE-UO-Topic-gumps#uo-selectgump) · [Français](FR-UO-Topic-gumps#uo-selectgump) · [Italiano](IT-UO-Topic-gumps#uo-selectgump) · [Español](ES-UO-Topic-gumps#uo-selectgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-selectgump) · [日本語](JA-UO-Topic-gumps#uo-selectgump) · [한국어](KO-UO-Topic-gumps#uo-selectgump)

<a name="uo-selectgump-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SelectGump(object? id);
```

후속 호출을 위해 기존 서버 Gump를 선택합니다.

<a name="uo-selectgump-매개변수"></a>
### 매개변수

- `id` - int: LocalSerial 또는 ServerSerial를 먼저 일치시킨 다음 현재 검프 목록에서 인덱스 0을 찾습니다. ID 버튼이 아닙니다.

<a name="uo-selectgump-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-selectgump-동작"></a>
### 동작

- Bridge.SelectGump는 _selectedServerGump를 저장합니다. serial이 일치하지 않으면 0..count-1 인덱스를 사용합니다. 찾을 수 없음 - 선택한 검프가 null가 되고 메시지가 표시됩니다.
- Gump가 열리지 않고 서버에 응답이 전송되지 않습니다. 창이 열리거나 닫힐 때 인덱스가 변경됩니다. 안정적인 선택을 위해 현재 serial/id를 사용하세요.

<a name="uo-selectgump-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-selectgump-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SelectGump");
UO.SelectGump(0);
```

<a name="uo-selectgump-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 후속 호출을 위해 기존 서버 Gump를 선택합니다.

```csharp
if (Truth(UO.GumpExists(0)))
{
    UO.SelectGump(0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-selectgump-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- Bridge.SelectGump는 _selectedServerGump를 저장합니다. serial이 일치하지 않으면 0..count-1 인덱스를 사용합니다. 찾을 수 없음 - 선택한 검프가 null가 되고 메시지가 표시됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        var serial = UO.GetGumpSerial(0);
        UO.SelectGump(serial);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-selectgump-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Gump가 열리지 않고 서버에 응답이 전송되지 않습니다. 창이 열리거나 닫힐 때 인덱스가 변경됩니다. 안정적인 선택을 위해 현재 serial/id를 사용하세요.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.SelectGump(0);
            UO.Print(UO.LastGump("gumpid"));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-selectgump-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-selectgump-uoselectgumpid--uoselectgumpany"></a>
#### `UO.SelectGump(id)` — `UO.SelectGump(Any)`

**매개변수:** `id` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SelectGump`](KO-Runtime-Helpers-0#helper-00f440995d134e92).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectGump`](KO-Runtime-Helpers-7#helper-75060c8b443810f6): `bridge.SelectGump(NumberConversions.ToInt(id))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SelectGump(InjectionValue id) => bridge.SelectGump(NumberConversions.ToInt(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-sendgumpselect"></a>
## UO.SendGumpSelect

[Українська](UO-Topic-gumps#uo-sendgumpselect) · [Русский](RU-UO-Topic-gumps#uo-sendgumpselect) · [English](EN-UO-Topic-gumps#uo-sendgumpselect) · [Deutsch](DE-UO-Topic-gumps#uo-sendgumpselect) · [Français](FR-UO-Topic-gumps#uo-sendgumpselect) · [Italiano](IT-UO-Topic-gumps#uo-sendgumpselect) · [Español](ES-UO-Topic-gumps#uo-sendgumpselect) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-sendgumpselect) · [日本語](JA-UO-Topic-gumps#uo-sendgumpselect) · [한국어](KO-UO-Topic-gumps#uo-sendgumpselect)

<a name="uo-sendgumpselect-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.SendGumpSelect(object? triggerId);
int UO.SendGumpSelect(object? gumpIndex, object? triggerId);
int UO.SendGumpSelect(object? serial, object? gumpId, object? triggerId);
int UO.SendGumpSelect(object? serial, object? gumpId, object? triggerId, object? timeout);
```

선택한 서버 Gump의 ButtonID를 보냅니다.

<a name="uo-sendgumpselect-매개변수"></a>
### 매개변수

- `triggerId` - int 또는 숫자 문자열 - 서버 ButtonID. 0는 일반적으로 닫기/거부를 의미하지만 정확한 동작은 서버에 의해 결정됩니다. 트리에 표시되는 ButtonID는 필요하지 않습니다.
- `gumpIndex` — 필수 int — 0부터 GetGumpsCount()-1까지 활성 서버 검프의 인덱스입니다. GumpID/serial이 아닙니다. 목록 외부의 음수와 인덱스는 유효하지 않습니다. 창을 열고 닫고 재정렬하면 색인이 변경될 수 있습니다. 행동하기 전에 GetGumpID/GetGumpSerial를 확인하세요. 두 개의 인수 형식(gumpIndex, triggerId)에서만 사용됩니다.
- `serial` — 3/4 인수 형식에서 숫자 32비트 serial가 사용됩니다. 0 또는 -1는 필터 serial를 비활성화합니다. 최상위 비트의 음수를 포함한 나머지 숫자는 정확하게 비교됩니다.
- `gumpId` — 3/4 인수 형식에서 숫자 32 비트 GumpID입니다. 0 또는 -1는 GumpID 필터를 비활성화합니다. 16진수 문자열이 허용됩니다. 여기에는 이름 AddObject이 허용되지 않습니다.
- `timeout` — 선택적인 네 번째 인수, int 일치하는 ID 쌍을 기다리는 데 걸리는 시간(밀리초)입니다. 기본적으로 0는 즉각적인 시도 1회입니다. 부정은 0로 제한됩니다. 간격 20ms를 다시 확인하세요.

<a name="uo-sendgumpselect-반환값"></a>
### 반환값

int — 1, 라이브 서버 Gump가 발견되고 응답이 호출되는 경우; 0 시간 초과가 만료되기 전에 창을 찾지 못한 경우. 선택한 ID를 반환하지 않으며 서버가 결과를 확인할 때까지 기다리지 않습니다.

<a name="uo-sendgumpselect-동작"></a>
### 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- 한 인수는 이 스크립트에서 이전에 선택한 검프를 선택합니다. 닫혀 있거나 선택되지 않은 경우 - 현재 목록의 마지막 요소입니다. 두 개의 인수가 엄격한 인덱스를 지정합니다. 3/4 - 필터가 있는 ID 쌍.
- 응답 선택 및 호출은 하나의 게임 스레드 요청에서 발생합니다. 절차를 중지하면 대기가 취소됩니다. 직접적인 서버 응답과 페이지 변경을 혼동하지 마십시오. SwitchPage 버튼에는 NumGumpButton이 필요합니다.

<a name="uo-sendgumpselect-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-sendgumpselect-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.SendGumpSelect(100);
UO.Print("SendGumpSelect: " + Convert.ToString(result));
```

<a name="uo-sendgumpselect-1-선택한-창에-답장---직접-스크립트"></a>
#### 1. 선택한 창에 답장 - 직접 스크립트

**매개변수와 실행 흐름:**

- SelectGump 유형/serial 0x12345678을 선택하거나 부재를 신고합니다. 100 - 버튼ID.
- 더 이상 선택된 창이 없으면 단일 인수 형식은 사용 가능한 마지막 창을 사용합니다. 엄격한 신원 확인을 위해 ID 두 개가 포함된 양식을 사용하세요.

```csharp
UO.SelectGump(0x12345678);
var sent = UO.SendGumpSelect(100);
UO.Print(Convert.ToString(sent));
```

<a name="uo-sendgumpselect-2-첫-번째-목록-항목에-응답---스크립트-기능"></a>
#### 2. 첫 번째 목록 항목에 응답 - 스크립트 기능

**매개변수와 실행 흐름:**

- 0 — 인덱스, 100 — 버튼ID. 이것은 serial=0도 아니고 GumpID=100도 아닙니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var sent = UO.SendGumpSelect(0, 100);
    if (Truth(sent == 0))
    {
        UO.Print("No gump at index zero");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-sendgumpselect-3-스냅샷에서-창에-구체적으로-응답---스크립트-클래스"></a>
#### 3. 스냅샷에서 창에 구체적으로 응답 - 스크립트 클래스

**매개변수와 실행 흐름:**

- info[0] - serial, info[1] - GumpID, 100 - ButtonID. 인덱스를 변경해도 응답이 다른 유형/소유자로 리디렉션되지 않습니다.
- Serial/GumpID 값 ​​0/-1은 제한되지 않은 필터입니다. 동일한 쌍은 다시 열린 인스턴스를 구별하지 않습니다.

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            var sent = UO.SendGumpSelect(info[0], info[1], 100);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-sendgumpselect-4-특정-유형을-기대합니다---직접-스크립트"></a>
#### 4. 특정 유형을 기대합니다 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0 필터 serial를 비활성화합니다. 0x87654321 — 최상위 비트가 있는 정확한 ID; 100 — 버튼; 2000 — 최대 대기 시간(ms) 무조건적인 와일드카드로 사용되지 않습니다.

```csharp
var sent = UO.SendGumpSelect(0, 0x87654321, 100, 2000);
UO.Print(Convert.ToString(sent));
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-sendgumpselect-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-sendgumpselect-uosendgumpselecttriggerid--uosendgumpselectinteger"></a>
#### `UO.SendGumpSelect(triggerId)` — `UO.SendGumpSelect(Integer)`

**매개변수:** `triggerId` (Integer/String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`](KO-Runtime-Helpers-9#helper-9c12b0ec9806a1ed).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect`](KO-Runtime-Helpers-8#helper-8489c61cbb8d66e4): `bridge.SendGumpSelect(triggerId)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(int triggerId) => bridge.SendGumpSelect(triggerId);
```

<a name="uo-sendgumpselect-uosendgumpselecttriggerid--uosendgumpselectstring"></a>
#### `UO.SendGumpSelect(triggerId)` — `UO.SendGumpSelect(String)`

**매개변수:** `triggerId` (Integer/String)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`](KO-Runtime-Helpers-E#helper-ec27a642e69c34a0).
- [`InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`](KO-Runtime-Helpers-9#helper-9c12b0ec9806a1ed): `SendGumpSelect(NumberConversions.ToInt(triggerId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(triggerId)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(string triggerId) => SendGumpSelect(NumberConversions.ToInt(triggerId));
```

<a name="uo-sendgumpselect-uosendgumpselectgumpindex-triggerid--uosendgumpselectanyany"></a>
#### `UO.SendGumpSelect(gumpIndex, triggerId)` — `UO.SendGumpSelect(Any,Any)`

**매개변수:** `gumpIndex` (Any), `triggerId` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`](KO-Runtime-Helpers-8#helper-8f96978554de3410).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect`](KO-Runtime-Helpers-7#helper-7f6262f238ee69ed): `bridge.SendGumpSelect(NumberConversions.ToInt(gumpIndex), NumberConversions.ToInt(triggerId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(gumpIndex)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(InjectionValue gumpIndex, InjectionValue triggerId)

            => bridge.SendGumpSelect(NumberConversions.ToInt(gumpIndex), NumberConversions.ToInt(triggerId));
```

<a name="uo-sendgumpselect-uosendgumpselectserial-gumpid-triggerid--uosendgumpselectanyanyany"></a>
#### `UO.SendGumpSelect(serial, gumpId, triggerId)` — `UO.SendGumpSelect(Any,Any,Any)`

**매개변수:** `serial` (Any), `gumpId` (Any), `triggerId` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`](KO-Runtime-Helpers-0#helper-0a794b39fdce483e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect`](KO-Runtime-Helpers-1#helper-1e8f154c5b817182): `bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId), NumberConversions.ToInt(triggerId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(serial)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId)

            => bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId), NumberConversions.ToInt(triggerId));
```

<a name="uo-sendgumpselect-uosendgumpselectserial-gumpid-triggerid-timeout--uosendgumpselectanyanyanyany"></a>
#### `UO.SendGumpSelect(serial, gumpId, triggerId, timeout)` — `UO.SendGumpSelect(Any,Any,Any,Any)`

**매개변수:** `serial` (Any), `gumpId` (Any), `triggerId` (Any), `timeout` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`](KO-Runtime-Helpers-3#helper-31e45ff9f13dd58b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect`](KO-Runtime-Helpers-9#helper-9cd4f4dd5e0d5de4): `bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId), NumberConversions.ToInt(triggerId), Math.Max(0, NumberConversions.ToInt(timeout)))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(serial)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId, InjectionValue timeout)

            => bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId),

                NumberConversions.ToInt(triggerId), Math.Max(0, NumberConversions.ToInt(timeout)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setgump"></a>
## UO.SetGump

[Українська](UO-Topic-gumps#uo-setgump) · [Русский](RU-UO-Topic-gumps#uo-setgump) · [English](EN-UO-Topic-gumps#uo-setgump) · [Deutsch](DE-UO-Topic-gumps#uo-setgump) · [Français](FR-UO-Topic-gumps#uo-setgump) · [Italiano](IT-UO-Topic-gumps#uo-setgump) · [Español](ES-UO-Topic-gumps#uo-setgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-setgump) · [日本語](JA-UO-Topic-gumps#uo-setgump) · [한국어](KO-UO-Topic-gumps#uo-setgump)

<a name="uo-setgump-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetGump(object? identifier, object? key, object? stateValue);
void UO.SetGump(object? gumpId, object? identifier, object? key, object? stateValue);
```

기존 서버 검프의 필드를 변경합니다.

<a name="uo-setgump-매개변수"></a>
### 매개변수

- `gumpId` - 4개의 인수 형식만 해당: serial/id 또는 0 검프 인덱스. 세 가지 용도로 사용되는 형태 -1 - 선택/마지막 검프.
- `identifier` — 문자열 "checkbox", "radio" 또는 "textentry", 대소문자는 중요하지 않습니다. 지원되지 않는 이름은 필드를 변경하지 않습니다.
- `key` - int: 먼저 LocalSerial/ID 요소, 그 다음에는 지정된 종류의 요소 중 인덱스가 0입니다. 요소 없음 - 오류 메시지입니다.
- `stateValue` — 체크박스/라디오의 경우: "checked", "true" 대소문자를 구분하지 않거나 0이 아닌 인식된 int 포함; 다른 하나는 꺼집니다. 텍스트 입력의 경우 - ToString까지의 모든 텍스트입니다.

<a name="uo-setgump-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-setgump-동작"></a>
### 동작

- SetGumpValue 전화 TrySetGumpValue; 0를 사용하면 메시지가 표시됩니다. 이미 존재하는 Gump의 로컬 필드를 변경하고 새 창을 기다리는 후크를 등록하지 않습니다.
- 체크박스/텍스트 항목을 변경해도 서버 자체에 응답이 전송되지 않습니다. 전화를 받으려면 SendGumpSelect/WaitGump 버튼을 선택하세요. 라디오 버튼은 별도의 보기에서 처리됩니다.

<a name="uo-setgump-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-setgump-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetGump");
UO.SetGump("checkbox", 0, 1);
```

<a name="uo-setgump-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 기존 서버 검프의 필드를 변경합니다.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.SetGump("checkbox", 0, 1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setgump-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- SetGumpValue 전화 TrySetGumpValue; 0를 사용하면 메시지가 표시됩니다. 이미 존재하는 Gump의 로컬 필드를 변경하고 새 창을 기다리는 후크를 등록하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.SetGump(0, "textentry", 0, "Example");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setgump-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 체크박스/텍스트 항목을 변경해도 서버 자체에 응답이 전송되지 않습니다. 전화를 받으려면 SendGumpSelect/WaitGump 버튼을 선택하세요. 라디오 버튼은 별도의 보기에서 처리됩니다.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.SetGump("radio", 0, "true");
            UO.SetGump("checkbox", 0, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setgump-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-setgump-uosetgumpidentifier-key-statevalue--uosetgumpanyanyany"></a>
#### `UO.SetGump(identifier, key, stateValue)` — `UO.SetGump(Any,Any,Any)`

**매개변수:** `identifier` (Any), `key` (Any), `stateValue` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SetGump`](KO-Runtime-Helpers-F#helper-f593fce9237202cf).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](KO-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, identifier.ToString(), NumberConversions.ToInt(key), stateValue.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#helper-62aab63838058ca3): `identifier.ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(key)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SetGump(InjectionValue identifier, InjectionValue key, InjectionValue stateValue)

            => bridge.SetGumpValue(-1, identifier.ToString(), NumberConversions.ToInt(key), stateValue.ToString());
```

<a name="uo-setgump-uosetgumpgumpid-identifier-key-statevalue--uosetgumpanyanyanyany"></a>
#### `UO.SetGump(gumpId, identifier, key, stateValue)` — `UO.SetGump(Any,Any,Any,Any)`

**매개변수:** `gumpId` (Any), `identifier` (Any), `key` (Any), `stateValue` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SetGump`](KO-Runtime-Helpers-A#helper-ac989b0985111711).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](KO-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(NumberConversions.ToInt(gumpId), identifier.ToString(), NumberConversions.ToInt(key), stateValue.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(gumpId)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#helper-62aab63838058ca3): `identifier.ToString()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SetGump(InjectionValue gumpId, InjectionValue identifier, InjectionValue key, InjectionValue stateValue)

            => bridge.SetGumpValue(NumberConversions.ToInt(gumpId), identifier.ToString(), NumberConversions.ToInt(key), stateValue.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waitgump"></a>
## UO.WaitGump

[Українська](UO-Topic-gumps#uo-waitgump) · [Русский](RU-UO-Topic-gumps#uo-waitgump) · [English](EN-UO-Topic-gumps#uo-waitgump) · [Deutsch](DE-UO-Topic-gumps#uo-waitgump) · [Français](FR-UO-Topic-gumps#uo-waitgump) · [Italiano](IT-UO-Topic-gumps#uo-waitgump) · [Español](ES-UO-Topic-gumps#uo-waitgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-waitgump) · [日本語](JA-UO-Topic-gumps#uo-waitgump) · [한국어](KO-UO-Topic-gumps#uo-waitgump)

<a name="uo-waitgump-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.WaitGump(object? value);
void UO.WaitGump(object? trigger1, object? trigger2);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9, object? trigger10);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9, object? trigger10, object? trigger11);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9, object? trigger10, object? trigger11, object? trigger12);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9, object? trigger10, object? trigger11, object? trigger12, object? trigger13);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9, object? trigger10, object? trigger11, object? trigger12, object? trigger13, object? trigger14);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9, object? trigger10, object? trigger11, object? trigger12, object? trigger13, object? trigger14, object? trigger15);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9, object? trigger10, object? trigger11, object? trigger12, object? trigger13, object? trigger14, object? trigger15, object? trigger16);
```

버튼에 대한 일련의 일회성 응답을 등록합니다. 스크립트는 즉시 계속 실행됩니다. 창이 없어도 30초 지연이 발생하지 않습니다.

<a name="uo-waitgump-매개변수"></a>
### 매개변수

- `value` — 시퀀스 요소: int ButtonID, 숫자 string, |/쉼표가 있는 문자열 또는 이러한 요소의 배열. 순서는 왼쪽에서 오른쪽입니다. 일반적인 경계 및 규칙 triggerId이 적용됩니다. 값은 배열도 허용하는 object? 형식의 유일한 매개변수 이름입니다.
- `trigger1` — 시퀀스 요소: int ButtonID, 숫자 string, |/쉼표가 있는 문자열 또는 이러한 요소의 배열. 순서는 왼쪽에서 오른쪽입니다. 일반적인 경계 및 규칙 triggerId이 적용됩니다. 값은 배열도 허용하는 object? 형식의 유일한 매개변수 이름입니다.
- `trigger2` — 시퀀스 요소: int ButtonID, 숫자 string, |/쉼표가 있는 문자열 또는 이러한 요소의 배열. 순서는 왼쪽에서 오른쪽입니다. 일반적인 경계 및 규칙 triggerId이 적용됩니다. 값은 배열도 허용하는 object? 형식의 유일한 매개변수 이름입니다.
- `trigger3` — 시퀀스 요소: int ButtonID, 숫자 string, |/쉼표가 있는 문자열 또는 이러한 요소의 배열. 순서는 왼쪽에서 오른쪽입니다. 일반적인 경계 및 규칙 triggerId이 적용됩니다. 값은 배열도 허용하는 object? 형식의 유일한 매개변수 이름입니다.
- `trigger4` — 시퀀스 요소: int ButtonID, 숫자 string, |/쉼표가 있는 문자열 또는 이러한 요소의 배열. 순서는 왼쪽에서 오른쪽입니다. 일반적인 경계 및 규칙 triggerId이 적용됩니다. 값은 배열도 허용하는 object? 형식의 유일한 매개변수 이름입니다.
- `trigger5` — 시퀀스 요소: int ButtonID, 숫자 string, |/쉼표가 있는 문자열 또는 이러한 요소의 배열. 순서는 왼쪽에서 오른쪽입니다. 일반적인 경계 및 규칙 triggerId이 적용됩니다. 값은 배열도 허용하는 object? 형식의 유일한 매개변수 이름입니다.
- `trigger6` — 시퀀스 요소: int ButtonID, 숫자 string, |/쉼표가 있는 문자열 또는 이러한 요소의 배열. 순서는 왼쪽에서 오른쪽입니다. 일반적인 경계 및 규칙 triggerId이 적용됩니다. 값은 배열도 허용하는 object? 형식의 유일한 매개변수 이름입니다.
- `trigger7` — 시퀀스 요소: int ButtonID, 숫자 string, |/쉼표가 있는 문자열 또는 이러한 요소의 배열. 순서는 왼쪽에서 오른쪽입니다. 일반적인 경계 및 규칙 triggerId이 적용됩니다. 값은 배열도 허용하는 object? 형식의 유일한 매개변수 이름입니다.
- `trigger8` — 시퀀스 요소: int ButtonID, 숫자 string, |/쉼표가 있는 문자열 또는 이러한 요소의 배열. 순서는 왼쪽에서 오른쪽입니다. 일반적인 경계 및 규칙 triggerId이 적용됩니다. 값은 배열도 허용하는 object? 형식의 유일한 매개변수 이름입니다.
- `trigger9` — 시퀀스 요소: int ButtonID, 숫자 string, |/쉼표가 있는 문자열 또는 이러한 요소의 배열. 순서는 왼쪽에서 오른쪽입니다. 일반적인 경계 및 규칙 triggerId이 적용됩니다. 값은 배열도 허용하는 object? 형식의 유일한 매개변수 이름입니다.
- `trigger10` — 시퀀스 요소: int ButtonID, 숫자 string, |/쉼표가 있는 문자열 또는 이러한 요소의 배열. 순서는 왼쪽에서 오른쪽입니다. 일반적인 경계 및 규칙 triggerId이 적용됩니다. 값은 배열도 허용하는 object? 형식의 유일한 매개변수 이름입니다.
- `trigger11` — 시퀀스 요소: int ButtonID, 숫자 string, |/쉼표가 있는 문자열 또는 이러한 요소의 배열. 순서는 왼쪽에서 오른쪽입니다. 일반적인 경계 및 규칙 triggerId이 적용됩니다. 값은 배열도 허용하는 object? 형식의 유일한 매개변수 이름입니다.
- `trigger12` — 시퀀스 요소: int ButtonID, 숫자 string, |/쉼표가 있는 문자열 또는 이러한 요소의 배열. 순서는 왼쪽에서 오른쪽입니다. 일반적인 경계 및 규칙 triggerId이 적용됩니다. 값은 배열도 허용하는 object? 형식의 유일한 매개변수 이름입니다.
- `trigger13` — 시퀀스 요소: int ButtonID, 숫자 string, |/쉼표가 있는 문자열 또는 이러한 요소의 배열. 순서는 왼쪽에서 오른쪽입니다. 일반적인 경계 및 규칙 triggerId이 적용됩니다. 값은 배열도 허용하는 object? 형식의 유일한 매개변수 이름입니다.
- `trigger14` — 시퀀스 요소: int ButtonID, 숫자 string, |/쉼표가 있는 문자열 또는 이러한 요소의 배열. 순서는 왼쪽에서 오른쪽입니다. 일반적인 경계 및 규칙 triggerId이 적용됩니다. 값은 배열도 허용하는 object? 형식의 유일한 매개변수 이름입니다.
- `trigger15` — 시퀀스 요소: int ButtonID, 숫자 string, |/쉼표가 있는 문자열 또는 이러한 요소의 배열. 순서는 왼쪽에서 오른쪽입니다. 일반적인 경계 및 규칙 triggerId이 적용됩니다. 값은 배열도 허용하는 object? 형식의 유일한 매개변수 이름입니다.
- `trigger16` — 시퀀스 요소: int ButtonID, 숫자 string, |/쉼표가 있는 문자열 또는 이러한 요소의 배열. 순서는 왼쪽에서 오른쪽입니다. 일반적인 경계 및 규칙 triggerId이 적용됩니다. 값은 배열도 허용하는 object? 형식의 유일한 매개변수 이름입니다.

<a name="uo-waitgump-반환값"></a>
### 반환값

void - 아무것도 반환하지 않습니다. 성공도, 새 값도, 서버 확인도 반환되지 않습니다.

<a name="uo-waitgump-동작"></a>
### 동작

- 원하는 ButtonID가 있는 실제 활성화 버튼을 찾습니다. 필수 버튼이 없는 페이지 및 창 전환 버튼은 건너뜁니다. 후속 ID는 첫 번째 대기를 우회하지 않습니다. 하나의 마크업 전달의 경우 - 하나의 창에 하나 이상의 응답이 없습니다. 업데이트된 마크업은 동일한 창 개체를 사용할 수 있습니다.
- 동일한 스크립트의 다음 WaitGump는 보류 중인 시퀀스를 완료합니다. 검색은 GumpID에만 국한되지 않습니다. 정확한 선택을 위해 NumGumpButton 또는 SendGumpSelect를 사용하세요. ButtonID=0는 ID 0의 기존 활성화 버튼이 있는 경우에만 작동합니다. 이는 보편적인 폐쇄가 아닙니다.
- 절차가 정상적으로 완료되면 대기 시간이 절약됩니다. 소유자를 취소하거나 그의 이름으로 Terminate을 입력하면 대기 시간이 제거됩니다. TerminateAll는 절차 완료 후 남은 내용을 포함하여 모든 내용을 삭제합니다. 세상을 바꾸면 대기열이 지워집니다. 기대치는 프로필에 저장되지 않습니다.

<a name="uo-waitgump-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-waitgump-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.WaitGump");
UO.WaitGump(100);
```

<a name="uo-waitgump-1-하나의-답변---직접-스크립트"></a>
#### 1. 하나의 답변 - 직접 스크립트

**매개변수와 실행 흐름:**

- 100 — 응답의 ButtonID입니다. WaitGump는 UseObject 이전에 등록합니다. 추가 실행이 서버가 이미 응답을 수락했다는 의미는 아닙니다.

```csharp
UO.WaitGump(100);
UO.UseObject("0x40001234");
```

<a name="uo-waitgump-2-여러-단계---스크립트-기능"></a>
#### 2. 여러 단계 - 스크립트 기능

**매개변수와 실행 흐름:**

- 7, 22 및 1는 순차 형식의 ButtonID입니다. ID는 순서대로 확인됩니다. 인수 수는 지연을 지정하지 않습니다. 호출은 전체 시퀀스를 기록합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitGump(7, 22, 1);
    UO.UseObject("0x40001234");
    return null;
}
```

<a name="uo-waitgump-3-기대-취소---스크립트-클래스"></a>
#### 3. 기대 취소 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 7|22|1 줄은 동일한 순서를 지정합니다. TerminateAll 그런 다음 보류 중인 모든 검프를 지우고 모든 절차를 중지합니다. 이것은 세계적인 행동입니다.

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
        UO.WaitGump("7|22|1");
        UO.TerminateAll();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waitgump-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-waitgump-uowaitgumpvalue--uowaitgumpany"></a>
#### `UO.WaitGump(value)` — `UO.WaitGump(Any)`

**매개변수:** `value` (Any/Integer/String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-8#helper-867410bb7b937c11).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](KO-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(arguments)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "waitgump": CompactWaitGump(arguments); return InjectionValue.Unit;
```

<a name="uo-waitgump-uowaitgumpvalue--uowaitgumpinteger"></a>
#### `UO.WaitGump(value)` — `UO.WaitGump(Integer)`

**매개변수:** `value` (Any/Integer/String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitGump`](KO-Runtime-Helpers-2#helper-2405752653d8f98a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitGumpSelect`](KO-Runtime-Helpers-D#helper-d350bc2bf683581e): `bridge.WaitGumpSelect(triggerId, 30_000)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void WaitGump(int triggerId)

        {

            if (bridge is IApiGumpAutomation automation) automation.QueueGumpButtons(new[] { triggerId });

            else bridge.WaitGumpSelect(triggerId, 30_000);

        }
```

<a name="uo-waitgump-uowaitgumpvalue--uowaitgumpstring"></a>
#### `UO.WaitGump(value)` — `UO.WaitGump(String)`

**매개변수:** `value` (Any/Integer/String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitGump`](KO-Runtime-Helpers-D#helper-df4f6aff12c81042).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](KO-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(chain)`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitGump`](KO-Runtime-Helpers-2#helper-2405752653d8f98a): `WaitGump(NumberConversions.ToInt(triggerId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(triggerId)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void WaitGump(string triggerId)

        {

            string text = (triggerId ?? string.Empty).Trim();

            if (text.Contains('|') || text.Contains(','))

            {

                InjectionValue[] chain = text.Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)

                    .Select(value => new InjectionValue(value.Trim())).ToArray();

                CompactWaitGump(chain);

                return;

            }

            WaitGump(NumberConversions.ToInt(triggerId));

        }
```

<a name="uo-waitgump-uowaitgumptrigger1-trigger2--uowaitgumpanyany"></a>
#### `UO.WaitGump(trigger1, trigger2)` — `UO.WaitGump(Any,Any)`

**매개변수:** `trigger1` (Any), `trigger2` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](Runtime-Helpers-4.md#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](KO-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waitgump-uowaitgumptrigger1-trigger2-trigger3--uowaitgumpanyanyany"></a>
#### `UO.WaitGump(trigger1, trigger2, trigger3)` — `UO.WaitGump(Any,Any,Any)`

**매개변수:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](Runtime-Helpers-4.md#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](KO-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waitgump-uowaitgumptrigger1-trigger2-trigger3-trigger4--uowaitgumpanyanyanyany"></a>
#### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4)` — `UO.WaitGump(Any,Any,Any,Any)`

**매개변수:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](Runtime-Helpers-4.md#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](KO-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waitgump-uowaitgumptrigger1-trigger2-trigger3-trigger4-trigger5--uowaitgumpanyanyanyanyany"></a>
#### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5)` — `UO.WaitGump(Any,Any,Any,Any,Any)`

**매개변수:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](Runtime-Helpers-4.md#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](KO-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waitgump-uowaitgumptrigger1-trigger2-trigger3-trigger4-trigger5-trigger6--uowaitgumpanyanyanyanyanyany"></a>
#### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any)`

**매개변수:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](Runtime-Helpers-4.md#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](KO-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waitgump-uowaitgumptrigger1-trigger2-trigger3-trigger4-trigger5-trigger6-trigger7--uowaitgumpanyanyanyanyanyanyany"></a>
#### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](Runtime-Helpers-4.md#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](KO-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waitgump-uowaitgumptrigger1-trigger2-trigger3-trigger4-trigger5-trigger6-trigger7-trigger8--uowaitgumpanyanyanyanyanyanyanyany"></a>
#### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](Runtime-Helpers-4.md#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](KO-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waitgump-uowaitgumptrigger1-trigger2-trigger3-trigger4-trigger5-trigger6-trigger7-trigger8-trigger9--uowaitgumpanyanyanyanyanyanyanyanyany"></a>
#### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](Runtime-Helpers-4.md#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](KO-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waitgump-uowaitgumptrigger1-trigger2-trigger3-trigger4-trigger5-trigger6-trigger7-trigger8-trigger9-trigger10--uowaitgumpanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9, trigger10)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any), `trigger10` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](Runtime-Helpers-4.md#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](KO-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waitgump-uowaitgumptrigger1-trigger2-trigger3-trigger4-trigger5-trigger6-trigger7-trigger8-trigger9-trigger10-trigger11--uowaitgumpanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9, trigger10, trigger11)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any), `trigger10` (Any), `trigger11` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](Runtime-Helpers-4.md#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](KO-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waitgump-uowaitgumptrigger1-trigger2-trigger3-trigger4-trigger5-trigger6-trigger7-trigger8-trigger9-trigger10-trigger11-trigger12--uowaitgumpanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9, trigger10, trigger11, trigger12)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any), `trigger10` (Any), `trigger11` (Any), `trigger12` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](Runtime-Helpers-4.md#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](KO-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waitgump-uowaitgumptrigger1-trigger2-trigger3-trigger4-trigger5-trigger6-trigger7-trigger8-trigger9-trigger10-trigger11-trigger12-trigger13--uowaitgumpanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9, trigger10, trigger11, trigger12, trigger13)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any), `trigger10` (Any), `trigger11` (Any), `trigger12` (Any), `trigger13` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](Runtime-Helpers-4.md#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](KO-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waitgump-uowaitgumptrigger1-trigger2-trigger3-trigger4-trigger5-trigger6-trigger7-trigger8-trigger9-trigger10-trigger11-trigger12-trigger13-trigger14--uowaitgumpanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9, trigger10, trigger11, trigger12, trigger13, trigger14)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any), `trigger10` (Any), `trigger11` (Any), `trigger12` (Any), `trigger13` (Any), `trigger14` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](Runtime-Helpers-4.md#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](KO-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waitgump-uowaitgumptrigger1-trigger2-trigger3-trigger4-trigger5-trigger6-trigger7-trigger8-trigger9-trigger10-trigger11-trigger12-trigger13-trigger14-trigger15--uowaitgumpanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9, trigger10, trigger11, trigger12, trigger13, trigger14, trigger15)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any), `trigger10` (Any), `trigger11` (Any), `trigger12` (Any), `trigger13` (Any), `trigger14` (Any), `trigger15` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](Runtime-Helpers-4.md#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](KO-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<a name="uo-waitgump-uowaitgumptrigger1-trigger2-trigger3-trigger4-trigger5-trigger6-trigger7-trigger8-trigger9-trigger10-trigger11-trigger12-trigger13-trigger14-trigger15-trigger16--uowaitgumpanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9, trigger10, trigger11, trigger12, trigger13, trigger14, trigger15, trigger16)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any), `trigger10` (Any), `trigger11` (Any), `trigger12` (Any), `trigger13` (Any), `trigger14` (Any), `trigger15` (Any), `trigger16` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](Runtime-Helpers-4.md#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](KO-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waitgumpcheck"></a>
## UO.WaitGumpCheck

[Українська](UO-Topic-gumps#uo-waitgumpcheck) · [Русский](RU-UO-Topic-gumps#uo-waitgumpcheck) · [English](EN-UO-Topic-gumps#uo-waitgumpcheck) · [Deutsch](DE-UO-Topic-gumps#uo-waitgumpcheck) · [Français](FR-UO-Topic-gumps#uo-waitgumpcheck) · [Italiano](IT-UO-Topic-gumps#uo-waitgumpcheck) · [Español](ES-UO-Topic-gumps#uo-waitgumpcheck) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-waitgumpcheck) · [日本語](JA-UO-Topic-gumps#uo-waitgumpcheck) · [한국어](KO-UO-Topic-gumps#uo-waitgumpcheck)

<a name="uo-waitgumpcheck-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.WaitGumpCheck(object? index, object? state);
void UO.WaitGumpCheck(object? index, object? state, object? index2, object? state2);
void UO.WaitGumpCheck(object? index, object? state, object? index2, object? state2, object? index3, object? state3);
```

현재 검프의 체크박스 필드를 최대 3개까지 변경합니다.

<a name="uo-waitgumpcheck-매개변수"></a>
### 매개변수

- `index` — int ID 요소 또는 SetGump와 같은 0 인덱스입니다. 인수는 선택자, 값 쌍으로 제공됩니다.
- `index2` — int ID 요소 또는 SetGump와 같은 0 인덱스입니다. 인수는 선택자, 값 쌍으로 제공됩니다.
- `index3` — int ID 요소 또는 SetGump와 같은 0 인덱스입니다. 인수는 선택자, 값 쌍으로 제공됩니다.
- `state` — ToString까지의 필드 값입니다. 확인란에는 "선택됨"/"true"/0이 아닌 숫자가 포함됩니다. textentry는 텍스트를 허용합니다.
- `state2` — ToString까지의 필드 값입니다. 확인란에는 "선택됨"/"true"/0이 아닌 숫자가 포함됩니다. textentry는 텍스트를 허용합니다.
- `state3` — ToString까지의 필드 값입니다. 확인란에는 "선택됨"/"true"/0이 아닌 숫자가 포함됩니다. textentry는 텍스트를 허용합니다.

<a name="uo-waitgumpcheck-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-waitgumpcheck-동작"></a>
### 동작

- ExecuteLegacyManualAlias는 쌍으로 인수를 검토하고 각 인수에 대해 SetGumpValue(-1, "checkbox", selector, value)를 호출합니다. 등록된 모든 양식은 2, 4 또는 6 인수입니다.
- UO.Wait라는 이름은 대기를 의미하지 않습니다. 차단도 없고 향후 검프를 위한 대기열도 없습니다. 필드가 누락되면 오류가 표시됩니다. 버튼 응답이 전송되지 않습니다.

<a name="uo-waitgumpcheck-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-waitgumpcheck-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.WaitGumpCheck");
UO.WaitGumpCheck(0, 1);
```

<a name="uo-waitgumpcheck-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 현재 검프의 체크박스 필드를 최대 3개까지 변경합니다.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.WaitGumpCheck(0, 1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitgumpcheck-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteLegacyManualAlias는 쌍으로 인수를 검토하고 각 인수에 대해 SetGumpValue(-1, "checkbox", selector, value)를 호출합니다. 등록된 모든 양식은 2, 4 또는 6 인수입니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.WaitGumpCheck(0, 1, 1, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitgumpcheck-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- UO.Wait라는 이름은 대기를 의미하지 않습니다. 차단도 없고 향후 검프를 위한 대기열도 없습니다. 필드가 누락되면 오류가 표시됩니다. 버튼 응답이 전송되지 않습니다.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.WaitGumpCheck(0, 1, 1, 0, 2, 1);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waitgumpcheck-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-waitgumpcheck-uowaitgumpcheckindex-state--uowaitgumpcheckanyany"></a>
#### `UO.WaitGumpCheck(index, state)` — `UO.WaitGumpCheck(Any,Any)`

**매개변수:** `index` (Any), `state` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-B#helper-b7ec0a930ff0afa7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](KO-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "waitgumpcheck":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1));

                    break;
```

<a name="uo-waitgumpcheck-uowaitgumpcheckindex-state-index2-state2--uowaitgumpcheckanyanyanyany"></a>
#### `UO.WaitGumpCheck(index, state, index2, state2)` — `UO.WaitGumpCheck(Any,Any,Any,Any)`

**매개변수:** `index` (Any), `state` (Any), `index2` (Any), `state2` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-B#helper-b7ec0a930ff0afa7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](KO-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "waitgumpcheck":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1));

                    break;
```

<a name="uo-waitgumpcheck-uowaitgumpcheckindex-state-index2-state2-index3-state3--uowaitgumpcheckanyanyanyanyanyany"></a>
#### `UO.WaitGumpCheck(index, state, index2, state2, index3, state3)` — `UO.WaitGumpCheck(Any,Any,Any,Any,Any,Any)`

**매개변수:** `index` (Any), `state` (Any), `index2` (Any), `state2` (Any), `index3` (Any), `state3` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-B#helper-b7ec0a930ff0afa7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](KO-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "waitgumpcheck":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waitgumpentry"></a>
## UO.WaitGumpEntry

[Українська](UO-Topic-gumps#uo-waitgumpentry) · [Русский](RU-UO-Topic-gumps#uo-waitgumpentry) · [English](EN-UO-Topic-gumps#uo-waitgumpentry) · [Deutsch](DE-UO-Topic-gumps#uo-waitgumpentry) · [Français](FR-UO-Topic-gumps#uo-waitgumpentry) · [Italiano](IT-UO-Topic-gumps#uo-waitgumpentry) · [Español](ES-UO-Topic-gumps#uo-waitgumpentry) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-waitgumpentry) · [日本語](JA-UO-Topic-gumps#uo-waitgumpentry) · [한국어](KO-UO-Topic-gumps#uo-waitgumpentry)

<a name="uo-waitgumpentry-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.WaitGumpEntry(object? index, object? text);
void UO.WaitGumpEntry(object? index, object? text, object? index2, object? text2);
void UO.WaitGumpEntry(object? index, object? text, object? index2, object? text2, object? index3, object? text3);
```

현재 검프의 텍스트 입력 필드를 최대 3개까지 변경합니다.

<a name="uo-waitgumpentry-매개변수"></a>
### 매개변수

- `index` — int ID 요소 또는 SetGump와 같은 0 인덱스입니다. 인수는 선택자, 값 쌍으로 제공됩니다.
- `index2` — int ID 요소 또는 SetGump와 같은 0 인덱스입니다. 인수는 선택자, 값 쌍으로 제공됩니다.
- `index3` — int ID 요소 또는 SetGump와 같은 0 인덱스입니다. 인수는 선택자, 값 쌍으로 제공됩니다.
- `text` — ToString까지의 필드 값입니다. 확인란에는 "선택됨"/"true"/0이 아닌 숫자가 포함됩니다. textentry는 텍스트를 허용합니다.
- `text2` — ToString까지의 필드 값입니다. 확인란에는 "선택됨"/"true"/0이 아닌 숫자가 포함됩니다. textentry는 텍스트를 허용합니다.
- `text3` — ToString까지의 필드 값입니다. 확인란에는 "선택됨"/"true"/0이 아닌 숫자가 포함됩니다. textentry는 텍스트를 허용합니다.

<a name="uo-waitgumpentry-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-waitgumpentry-동작"></a>
### 동작

- ExecuteLegacyManualAlias는 쌍으로 인수를 검토하고 각각에 대해 SetGumpValue(-1, "textentry", selector, value)를 호출합니다. 등록된 모든 양식은 2, 4 또는 6 인수입니다.
- UO.Wait라는 이름은 대기를 의미하지 않습니다. 차단도 없고 향후 검프를 위한 대기열도 없습니다. 필드가 누락되면 오류가 표시됩니다. 버튼 응답이 전송되지 않습니다.

<a name="uo-waitgumpentry-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-waitgumpentry-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.WaitGumpEntry");
UO.WaitGumpEntry(0, "Example");
```

<a name="uo-waitgumpentry-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 현재 검프의 텍스트 입력 필드를 최대 3개까지 변경합니다.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.WaitGumpEntry(0, "Example");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitgumpentry-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteLegacyManualAlias는 쌍으로 인수를 검토하고 각각에 대해 SetGumpValue(-1, "textentry", selector, value)를 호출합니다. 등록된 모든 양식은 2, 4 또는 6 인수입니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.WaitGumpEntry(0, "First", 1, "Second");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitgumpentry-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- UO.Wait라는 이름은 대기를 의미하지 않습니다. 차단도 없고 향후 검프를 위한 대기열도 없습니다. 필드가 누락되면 오류가 표시됩니다. 버튼 응답이 전송되지 않습니다.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.WaitGumpEntry(0, "First", 1, "Second", 2, "Third");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waitgumpentry-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-waitgumpentry-uowaitgumpentryindex-text--uowaitgumpentryanyany"></a>
#### `UO.WaitGumpEntry(index, text)` — `UO.WaitGumpEntry(Any,Any)`

**매개변수:** `index` (Any), `text` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-1#helper-13f003c9fc271734).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](KO-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "waitgumpentry":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1));

                    break;
```

<a name="uo-waitgumpentry-uowaitgumpentryindex-text-index2-text2--uowaitgumpentryanyanyanyany"></a>
#### `UO.WaitGumpEntry(index, text, index2, text2)` — `UO.WaitGumpEntry(Any,Any,Any,Any)`

**매개변수:** `index` (Any), `text` (Any), `index2` (Any), `text2` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-1#helper-13f003c9fc271734).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](KO-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "waitgumpentry":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1));

                    break;
```

<a name="uo-waitgumpentry-uowaitgumpentryindex-text-index2-text2-index3-text3--uowaitgumpentryanyanyanyanyanyany"></a>
#### `UO.WaitGumpEntry(index, text, index2, text2, index3, text3)` — `UO.WaitGumpEntry(Any,Any,Any,Any,Any,Any)`

**매개변수:** `index` (Any), `text` (Any), `index2` (Any), `text2` (Any), `index3` (Any), `text3` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-1#helper-13f003c9fc271734).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](KO-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "waitgumpentry":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
