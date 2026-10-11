[Українська](API-UO-WaitGump) · [Русский](RU-API-UO-WaitGump) · [English](EN-API-UO-WaitGump) · [Deutsch](DE-API-UO-WaitGump) · [Français](FR-API-UO-WaitGump) · [Italiano](IT-API-UO-WaitGump) · [Español](ES-API-UO-WaitGump) · [繁體中文](ZH-TW-API-UO-WaitGump) · [日本語](JA-API-UO-WaitGump) · [한국어](KO-API-UO-WaitGump)

# UO.WaitGump

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.WaitGump(object? arg0);
void UO.WaitGump(object? arg0, object? arg1);
void UO.WaitGump(object? arg0, object? arg1, object? arg2);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15);
```

버튼에 대한 일련의 일회성 응답을 등록합니다. 스크립트는 즉시 계속 실행됩니다. 창이 없어도 30초 지연이 발생하지 않습니다.

## 매개변수

- `triggerId` - int 버튼ID 또는 숫자 string. 한 줄에는 |를 통한 시퀀스가 ​​포함될 수 있습니다. 또는 쉼표. 2..16 인수가 있는 양식은 순서를 따릅니다. 또한 배열과 중첩 시퀀스도 허용합니다. 등록 전에 모든 ID이 정리됩니다. 빈 시퀀스, 256 이상의 대기 중인 클라이언트 버튼 또는 32 이상의 레벨 중첩은 부분 등록 없이 오류를 발생시킵니다.
- `Value` — 시퀀스 요소: int ButtonID, 숫자 string, |/쉼표가 있는 문자열 또는 이러한 요소의 배열. 순서는 왼쪽에서 오른쪽입니다. 일반적인 경계 및 규칙 triggerId이 적용됩니다. 값은 배열도 허용하는 object? 형식의 유일한 매개변수 이름입니다.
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

## 반환값

void - 아무것도 반환하지 않습니다. 성공도, 새 값도, 서버 확인도 반환되지 않습니다.

## 동작

- 원하는 ButtonID가 있는 실제 활성화 버튼을 찾습니다. 필수 버튼이 없는 페이지 및 창 전환 버튼은 건너뜁니다. 후속 ID는 첫 번째 대기를 우회하지 않습니다. 하나의 마크업 전달의 경우 - 하나의 창에 하나 이상의 응답이 없습니다. 업데이트된 마크업은 동일한 창 개체를 사용할 수 있습니다.
- 동일한 스크립트의 다음 WaitGump는 보류 중인 시퀀스를 완료합니다. 검색은 GumpID에만 국한되지 않습니다. 정확한 선택을 위해 NumGumpButton 또는 SendGumpSelect를 사용하세요. ButtonID=0는 ID 0의 기존 활성화 버튼이 있는 경우에만 작동합니다. 이는 보편적인 폐쇄가 아닙니다.
- 절차가 정상적으로 완료되면 대기 시간이 절약됩니다. 소유자를 취소하거나 그의 이름으로 Terminate을 입력하면 대기 시간이 제거됩니다. TerminateAll는 절차 완료 후 남은 내용을 포함하여 모든 내용을 삭제합니다. 세상을 바꾸면 대기열이 지워집니다. 기대치는 프로필에 저장되지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 하나의 답변 - 직접 스크립트

**매개변수와 실행 흐름:**

- 100 — 응답의 ButtonID입니다. WaitGump는 UseObject 이전에 등록합니다. 추가 실행이 서버가 이미 응답을 수락했다는 의미는 아닙니다.

```csharp
UO.WaitGump(100);
UO.UseObject("0x40001234");
```

### 2. 여러 단계 - 스크립트 기능

**매개변수와 실행 흐름:**

- 7, 22 및 1는 순차 형식의 ButtonID입니다. ID는 순서대로 확인됩니다. 인수 수는 지연을 지정하지 않습니다. 호출은 전체 시퀀스를 기록합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitGump(7, 22, 1);
    UO.UseObject("0x40001234");
    return null;
}
```

### 3. 기대 취소 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 7|22|1 줄은 동일한 순서를 지정합니다. TerminateAll 그런 다음 보류 중인 모든 검프를 지우고 모든 절차를 중지합니다. 이것은 세계적인 행동입니다.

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
        UO.WaitGump("7|22|1");
        UO.TerminateAll();
        return null;
    }
}
```
