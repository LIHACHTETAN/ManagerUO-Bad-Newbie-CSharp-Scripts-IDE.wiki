# UO.WaitGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

일회성 버튼 응답을 순서대로 등록합니다. 스크립트는 즉시 계속되며 창이 없어도 30초 동안 멈추지 않습니다.

## 정확한 구문

```text
UO.WaitGump(Value:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any, trigger16:Any) -> Unit
UO.WaitGump(triggerId:Integer) -> Unit
UO.WaitGump(triggerId:String) -> Unit
```

## 매개변수

- `triggerId` — Integer ButtonID 또는 숫자 String입니다. 한 문자열에 | 또는 쉼표로 순서를 지정할 수 있습니다. 2..16개 인수 형식에서는 배열과 중첩 순서도 허용됩니다. 등록 전에 모든 ID를 해석합니다. 빈 순서, 클라이언트 전체에서 대기 버튼 256개 초과, 중첩 32단계 초과는 부분 등록 없이 오류를 냅니다.
- `Value` — 순서 요소: Integer ButtonID, 숫자 String, |/쉼표로 구분한 문자열 또는 해당 요소의 Array입니다. 왼쪽부터 triggerId의 제한과 규칙을 적용합니다. Value는 단일 Any 매개변수 이름이며 배열도 받습니다.
- `trigger1` — 순서 요소: Integer ButtonID, 숫자 String, |/쉼표로 구분한 문자열 또는 해당 요소의 Array입니다. 왼쪽부터 triggerId의 제한과 규칙을 적용합니다. Value는 단일 Any 매개변수 이름이며 배열도 받습니다.
- `trigger2` — 순서 요소: Integer ButtonID, 숫자 String, |/쉼표로 구분한 문자열 또는 해당 요소의 Array입니다. 왼쪽부터 triggerId의 제한과 규칙을 적용합니다. Value는 단일 Any 매개변수 이름이며 배열도 받습니다.
- `trigger3` — 순서 요소: Integer ButtonID, 숫자 String, |/쉼표로 구분한 문자열 또는 해당 요소의 Array입니다. 왼쪽부터 triggerId의 제한과 규칙을 적용합니다. Value는 단일 Any 매개변수 이름이며 배열도 받습니다.
- `trigger4` — 순서 요소: Integer ButtonID, 숫자 String, |/쉼표로 구분한 문자열 또는 해당 요소의 Array입니다. 왼쪽부터 triggerId의 제한과 규칙을 적용합니다. Value는 단일 Any 매개변수 이름이며 배열도 받습니다.
- `trigger5` — 순서 요소: Integer ButtonID, 숫자 String, |/쉼표로 구분한 문자열 또는 해당 요소의 Array입니다. 왼쪽부터 triggerId의 제한과 규칙을 적용합니다. Value는 단일 Any 매개변수 이름이며 배열도 받습니다.
- `trigger6` — 순서 요소: Integer ButtonID, 숫자 String, |/쉼표로 구분한 문자열 또는 해당 요소의 Array입니다. 왼쪽부터 triggerId의 제한과 규칙을 적용합니다. Value는 단일 Any 매개변수 이름이며 배열도 받습니다.
- `trigger7` — 순서 요소: Integer ButtonID, 숫자 String, |/쉼표로 구분한 문자열 또는 해당 요소의 Array입니다. 왼쪽부터 triggerId의 제한과 규칙을 적용합니다. Value는 단일 Any 매개변수 이름이며 배열도 받습니다.
- `trigger8` — 순서 요소: Integer ButtonID, 숫자 String, |/쉼표로 구분한 문자열 또는 해당 요소의 Array입니다. 왼쪽부터 triggerId의 제한과 규칙을 적용합니다. Value는 단일 Any 매개변수 이름이며 배열도 받습니다.
- `trigger9` — 순서 요소: Integer ButtonID, 숫자 String, |/쉼표로 구분한 문자열 또는 해당 요소의 Array입니다. 왼쪽부터 triggerId의 제한과 규칙을 적용합니다. Value는 단일 Any 매개변수 이름이며 배열도 받습니다.
- `trigger10` — 순서 요소: Integer ButtonID, 숫자 String, |/쉼표로 구분한 문자열 또는 해당 요소의 Array입니다. 왼쪽부터 triggerId의 제한과 규칙을 적용합니다. Value는 단일 Any 매개변수 이름이며 배열도 받습니다.
- `trigger11` — 순서 요소: Integer ButtonID, 숫자 String, |/쉼표로 구분한 문자열 또는 해당 요소의 Array입니다. 왼쪽부터 triggerId의 제한과 규칙을 적용합니다. Value는 단일 Any 매개변수 이름이며 배열도 받습니다.
- `trigger12` — 순서 요소: Integer ButtonID, 숫자 String, |/쉼표로 구분한 문자열 또는 해당 요소의 Array입니다. 왼쪽부터 triggerId의 제한과 규칙을 적용합니다. Value는 단일 Any 매개변수 이름이며 배열도 받습니다.
- `trigger13` — 순서 요소: Integer ButtonID, 숫자 String, |/쉼표로 구분한 문자열 또는 해당 요소의 Array입니다. 왼쪽부터 triggerId의 제한과 규칙을 적용합니다. Value는 단일 Any 매개변수 이름이며 배열도 받습니다.
- `trigger14` — 순서 요소: Integer ButtonID, 숫자 String, |/쉼표로 구분한 문자열 또는 해당 요소의 Array입니다. 왼쪽부터 triggerId의 제한과 규칙을 적용합니다. Value는 단일 Any 매개변수 이름이며 배열도 받습니다.
- `trigger15` — 순서 요소: Integer ButtonID, 숫자 String, |/쉼표로 구분한 문자열 또는 해당 요소의 Array입니다. 왼쪽부터 triggerId의 제한과 규칙을 적용합니다. Value는 단일 Any 매개변수 이름이며 배열도 받습니다.
- `trigger16` — 순서 요소: Integer ButtonID, 숫자 String, |/쉼표로 구분한 문자열 또는 해당 요소의 Array입니다. 왼쪽부터 triggerId의 제한과 규칙을 적용합니다. Value는 단일 Any 매개변수 이름이며 배열도 받습니다.

## 반환값

Unit — 반환값이 없습니다. 성공 여부, 새 값, 서버 확인 중 어느 것도 반환하지 않습니다.

## 동작

- 해당 ButtonID를 가진 실제 Activate 버튼이 필요합니다. 페이지 전환과 일치하지 않는 창은 건너뜁니다. 뒤의 ID가 첫 대기 ID보다 먼저 실행되지 않습니다. 레이아웃 수신마다 창당 최대 한 번 응답합니다. 재구성 시 같은 창 오브젝트를 사용할 수 있습니다.
- 같은 스크립트의 다음 WaitGump는 기존 대기 순서에 추가됩니다. GumpID로 제한하지 않으므로 정확한 선택에는 NumGumpButton 또는 SendGumpSelect를 사용하세요. ButtonID=0도 실제 ID 0의 Activate 버튼이 필요하며 모든 창을 닫는 지정이 아닙니다.
- 프로시저가 정상 종료되어도 대기 작업은 남습니다. 소유자 취소 또는 이름을 지정한 Terminate는 해당 작업을 지웁니다. TerminateAll은 종료된 프로시저가 남긴 작업도 모두 지웁니다. 월드 변경 시에도 큐를 비웁니다. 프로필에는 저장하지 않습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. WaitGump

버튼에 대한 일련의 일회성 응답을 등록합니다. 스크립트는 즉시 계속 실행됩니다. 창이 없어도 30초 지연이 발생하지 않습니다.

등록된 양식:
```text
UO.WaitGump(triggerId:Integer) -> Unit
UO.WaitGump(triggerId:String) -> Unit
UO.WaitGump(Value:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any, trigger16:Any) -> Unit
```

원하는 ButtonID를 사용하여 실제 버튼 Activate를 검색합니다. 필수 버튼이 없는 페이지 및 창 전환 버튼은 건너뜁니다. 후속 ID는 첫 번째 대기를 우회하지 않습니다. 하나의 마크업 전달의 경우 - 하나의 창에 하나 이상의 응답이 없습니다. 업데이트된 마크업은 동일한 창 개체를 사용할 수 있습니다.

테스트된 조각 C#:
```csharp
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

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `WaitGump`.

#### 2. WaitGump

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

동일한 스크립트의 다음 WaitGump는 보류 중인 시퀀스를 완료합니다. 검색은 GumpID로 제한되지 않습니다. 정확한 선택을 위해 NumGumpButton 또는 SendGumpSelect를 사용하세요. ButtonID=0는 ID 0가 있는 기존 버튼 Activate에서만 작동합니다. 이는 보편적인 폐쇄가 아닙니다.

테스트된 조각 C#:
```csharp
public void WaitGump(int triggerId)
        {
            if (bridge is IApiGumpAutomation automation) automation.QueueGumpButtons(new[] { triggerId });
            else bridge.WaitGumpSelect(triggerId, 30_000);
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `WaitGump`.

#### 3. ExecuteClientApiCompatibility

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

절차가 정상적으로 완료되면 대기 시간이 절약됩니다. 그의 이름으로 소유자 또는 Terminate를 취소하면 그의 기대가 사라집니다. TerminateAll는 절차 완료 후 남은 것을 포함하여 모든 것을 삭제합니다. 세상을 바꾸면 대기열이 지워집니다. 기대치는 프로필에 저장되지 않습니다.

테스트된 조각 C#:
```csharp
case "waitgump": CompactWaitGump(arguments); return InjectionValue.Unit;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 4. Register

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

절차가 정상적으로 완료되면 대기 시간이 절약됩니다. 그의 이름으로 소유자 또는 Terminate를 취소하면 그의 기대가 사라집니다. TerminateAll는 절차 완료 후 남은 것을 포함하여 모든 것을 삭제합니다. 세상을 바꾸면 대기열이 지워집니다. 기대치는 프로필에 저장되지 않습니다.

테스트된 조각 C#:
```csharp

            metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", (Action<int>)WaitGump));
            metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", (Action<string>)WaitGump));
            for (int arity = 2; arity <= 16; arity++)
            {
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Register`.

#### 5. Register

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

절차가 정상적으로 완료되면 대기 시간이 절약됩니다. 그의 이름으로 소유자 또는 Terminate를 취소하면 그의 기대가 사라집니다. TerminateAll는 절차 완료 후 남은 것을 포함하여 모든 것을 삭제합니다. 세상을 바꾸면 대기열이 지워집니다. 기대치는 프로필에 저장되지 않습니다.

테스트된 조각 C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", (Action<int>)WaitGump));
            metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", (Action<string>)WaitGump));
            for (int arity = 2; arity <= 16; arity++)
            {
                int capturedArity = arity;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Register`.

#### 6. Register

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

절차가 정상적으로 완료되면 대기 시간이 절약됩니다. 그의 이름으로 소유자 또는 Terminate를 취소하면 그의 기대가 사라집니다. TerminateAll는 절차 완료 후 남은 것을 포함하여 모든 것을 삭제합니다. 세상을 바꾸면 대기열이 지워집니다. 기대치는 프로필에 저장되지 않습니다.

테스트된 조각 C#:
```csharp
                string[] names = Enumerable.Range(1, capturedArity).Select(i => $"trigger{i}").ToArray();
                metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", capturedArity,
                    values =>
                    {
                        CompactWaitGump(values);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Register`.

#### 7. CompactWaitGump

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

절차가 정상적으로 완료되면 대기 시간이 절약됩니다. 그의 이름으로 소유자 또는 Terminate를 취소하면 그의 기대가 사라집니다. TerminateAll는 절차 완료 후 남은 것을 포함하여 모든 것을 삭제합니다. 세상을 바꾸면 대기열이 지워집니다. 기대치는 프로필에 저장되지 않습니다.

테스트된 조각 C#:
```csharp
private int CompactWaitGump(InjectionValue[] values)
        {
            if (values == null || values.Length == 0)
                throw new NativeSubrutineException("UO.WaitGump requires at least one trigger/button id.");

            if (bridge is IApiGumpAutomation automation)
            {
                var buttons = new List<int>();
                CollectGumpButtons(values, buttons);
                automation.QueueGumpButtons(buttons.ToArray());
                return 1;
            }

            foreach (InjectionValue value in values)
            {
                if (value.Kind == InjectionValueKind.Array)
                {
                    if (CompactWaitGump(value.Array) == 0)
                        return 0;
                    continue;
                }

                if (value.Kind == InjectionValueKind.String
                    && ((value.String ?? string.Empty).Contains('|') || (value.String ?? string.Empty).Contains(',')))
                {
                    InjectionValue[] nested = (value.String ?? string.Empty)
                        .Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)
                        .Select(part => new InjectionValue(part.Trim())).ToArray();
                    if (CompactWaitGump(nested) == 0)
                        return 0;
                    continue;
                }

                int triggerId = NumberConversions.ToInt(value);
                if (bridge.WaitGumpSelect(triggerId, 30_000) == 0)
                    return 0;
            }
            return 1;
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `CompactWaitGump`.

#### 8. WaitGumpSelect

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

절차가 정상적으로 완료되면 대기 시간이 절약됩니다. 그의 이름으로 소유자 또는 Terminate를 취소하면 그의 기대가 사라집니다. TerminateAll는 절차 완료 후 남은 것을 포함하여 모든 것을 삭제합니다. 세상을 바꾸면 대기열이 지워집니다. 기대치는 프로필에 저장되지 않습니다.

테스트된 조각 C#:
```csharp
public int WaitGumpSelect(int triggerId, int timeoutMs)
        {
            HashSet<Gump> existing = Invoke(() => ServerGumpsUnsafe().ToHashSet());
            DateTime timeout = DateTime.UtcNow.AddMilliseconds(Math.Max(0, timeoutMs));
            do
            {
                int sent = Invoke(() => SendGumpButtonUnsafe(ServerGumpsUnsafe().FirstOrDefault(g => !existing.Contains(g)), triggerId, string.Empty));
                if (sent != 0)
                    return 1;
                if (DateTime.UtcNow >= timeout)
                    break;
                Wait(50);
            }
            while (true);
            Error($"UO.WaitGump: timeout waiting to select button {triggerId}");
            return 0;
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `WaitGumpSelect`.

Unit - 아무것도 반환하지 않습니다. 성공, 새 값, 서버 확인도 반환되지 않습니다.


## 예제

### 한 번 응답

```vb
# 한 번 응답
#
# 일회성 버튼 응답을 순서대로 등록합니다. 스크립트는 즉시 계속되며 창이 없어도 30초 동안 멈추지 않습니다.
#
# Unit — 반환값이 없습니다. 성공 여부, 새 값, 서버 확인 중 어느 것도 반환하지 않습니다.

SUB Main()
    # 100은 응답 ButtonID입니다. WaitGump는 UseObject 전에 등록합니다. 스크립트가 계속된다고 서버가 응답을 확인했다는 뜻은 아닙니다.

    UO.WaitGump(100)
    UO.UseObject('0x40001234')
END SUB
```

**매개변수 및 실행 설명:**

- 100은 응답 ButtonID입니다. WaitGump는 UseObject 전에 등록합니다. 스크립트가 계속된다고 서버가 응답을 확인했다는 뜻은 아닙니다.

### 여러 단계

```vb
# 여러 단계
#
# 일회성 버튼 응답을 순서대로 등록합니다. 스크립트는 즉시 계속되며 창이 없어도 30초 동안 멈추지 않습니다.
#
# Unit — 반환값이 없습니다. 성공 여부, 새 값, 서버 확인 중 어느 것도 반환하지 않습니다.

SUB Main()
    # 7, 22, 1은 연속된 양식의 ButtonID이며 이 순서로 확인합니다. 인수 개수는 지연 시간이 아니며 호출이 전체 순서를 등록합니다.

    UO.WaitGump(7,22,1)
    UO.UseObject('0x40001234')
END SUB
```

**매개변수 및 실행 설명:**

- 7, 22, 1은 연속된 양식의 ButtonID이며 이 순서로 확인합니다. 인수 개수는 지연 시간이 아니며 호출이 전체 순서를 등록합니다.

### 대기 취소

```vb
# 대기 취소
#
# 일회성 버튼 응답을 순서대로 등록합니다. 스크립트는 즉시 계속되며 창이 없어도 30초 동안 멈추지 않습니다.
#
# Unit — 반환값이 없습니다. 성공 여부, 새 값, 서버 확인 중 어느 것도 반환하지 않습니다.

SUB Main()
    # 7|22|1 문자열은 같은 순서를 지정합니다. 이후 TerminateAll은 모든 검프 대기 작업을 지우고 모든 프로시저를 중지합니다. 전체에 적용됩니다.

    UO.WaitGump('7|22|1')
    UO.TerminateAll()
END SUB
```

**매개변수 및 실행 설명:**

- 7|22|1 문자열은 같은 순서를 지정합니다. 이후 TerminateAll은 모든 검프 대기 작업을 지우고 모든 프로시저를 중지합니다. 전체에 적용됩니다.

---

[ru](API-UO-WaitGump) · [en](API-UO-WaitGump-en) · [uk](API-UO-WaitGump-uk) · [de](API-UO-WaitGump-de) · [fr](API-UO-WaitGump-fr) · [it](API-UO-WaitGump-it) · [es](API-UO-WaitGump-es) · [zh-tw](API-UO-WaitGump-zh-tw) · [ja](API-UO-WaitGump-ja) · [ko](API-UO-WaitGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
