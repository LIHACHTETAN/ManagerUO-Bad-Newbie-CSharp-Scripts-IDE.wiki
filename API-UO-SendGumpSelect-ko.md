# UO.SendGumpSelect

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

선택한 서버 Gump에 대해 ButtonID를 보냅니다.

## 정확한 구문

```text
UO.SendGumpSelect(gumpIndex:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any, timeout:Any) -> Integer
UO.SendGumpSelect(triggerId:Integer) -> Integer
UO.SendGumpSelect(triggerId:String) -> Integer
```

## 매개변수

- `triggerId` — Integer 또는 숫자 문자열 - 서버 ButtonID. 0는 일반적으로 종료/실패를 의미하지만 정확한 조치는 서버에 의해 결정됩니다. 트리에 보이는 ButtonID는 필요하지 않습니다.
- `gumpIndex` — 필수 Integer는 0에서 GetGumpsCount()-1까지 활성 서버 검프의 인덱스입니다. 이것은 GumpID/serial가 아닙니다. 목록 외부의 음수와 인덱스는 유효하지 않습니다. 창을 열고 닫고 재정렬하면 색인이 변경될 수 있습니다. 진행하기 전에 GetGumpID/GetGumpSerial를 확인하세요. 두 개의 인수 형식(gumpIndex, triggerId)에만 사용됩니다.
- `serial` — 3/4 인수 형식 - 숫자 32 비트 serial. 0 또는 -1는 serial 필터를 비활성화합니다. 최상위 비트의 음수를 포함한 나머지 숫자는 정확하게 비교됩니다.
- `gumpId` — 3/4 인수 형식 - 숫자 32 비트 GumpID. 0 또는 -1는 GumpID 필터를 비활성화합니다. Hex 문자열이 허용됩니다. 여기서는 AddObject라는 이름을 사용할 수 없습니다.
- `timeout` — 선택적 네 번째 인수인 Integer는 일치하는 ID 쌍을 기다리는 데 걸리는 시간입니다. 기본적으로 0는 한 번의 즉각적인 시도입니다. 음수는 0로 제한됩니다. 재테스트 간격 20 ms.

## 반환값

Integer - 1, 라이브 서버 Gump가 발견되고 응답이 호출되는 경우; 제한 시간이 만료되기 전에 창을 찾을 수 없는 경우 0입니다. 선택한 ID를 반환하지 않으며 서버가 결과를 확인할 때까지 기다리지 않습니다.

## 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- 한 인수는 이 스크립트에서 이전에 선택한 검프를 선택합니다. 닫혀 있거나 선택되지 않은 경우 - 현재 목록의 마지막 요소입니다. 두 개의 인수가 엄격한 인덱스를 지정합니다. 3/4 - 필터가 있는 ID 쌍.
- 응답 선택 및 호출은 하나의 게임 스레드 요청에서 발생합니다. 절차를 중지하면 대기가 취소됩니다. 페이지 변경과 직접 서버 응답을 혼동하지 마십시오. SwitchPage 버튼에는 NumGumpButton가 필요합니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. SendGumpSelect

선택한 서버 Gump에 대해 ButtonID를 보냅니다.

등록된 양식:
```text
UO.SendGumpSelect(triggerId:Integer) -> Integer
UO.SendGumpSelect(triggerId:String) -> Integer
UO.SendGumpSelect(gumpIndex:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any, timeout:Any) -> Integer
```

활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.

테스트된 조각 C#:
```csharp
public int SendGumpSelect(string triggerId) => SendGumpSelect(NumberConversions.ToInt(triggerId));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `SendGumpSelect`.

#### 2. SendGumpSelect

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

한 인수는 이 스크립트에서 이전에 선택한 검프를 선택합니다. 닫혀 있거나 선택되지 않은 경우 - 현재 목록의 마지막 요소입니다. 두 개의 인수가 엄격한 인덱스를 지정합니다. 3/4 - 필터가 있는 ID 쌍.

테스트된 조각 C#:
```csharp
public int SendGumpSelect(int triggerId) => bridge.SendGumpSelect(triggerId);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `SendGumpSelect`.

#### 3. SendGumpSelect

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

응답 선택 및 호출은 하나의 게임 스레드 요청에서 발생합니다. 절차를 중지하면 대기가 취소됩니다. 직접적인 서버 응답을 페이지 변경과 혼동하지 마십시오. SwitchPage 버튼에는 NumGumpButton가 필요합니다.

테스트된 조각 C#:
```csharp
public int SendGumpSelect(InjectionValue gumpIndex, InjectionValue triggerId)
            => bridge.SendGumpSelect(NumberConversions.ToInt(gumpIndex), NumberConversions.ToInt(triggerId));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `SendGumpSelect`.

#### 4. SendGumpSelect

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

응답 선택 및 호출은 하나의 게임 스레드 요청에서 발생합니다. 절차를 중지하면 대기가 취소됩니다. 직접적인 서버 응답을 페이지 변경과 혼동하지 마십시오. SwitchPage 버튼에는 NumGumpButton가 필요합니다.

테스트된 조각 C#:
```csharp
public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId)
            => bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId), NumberConversions.ToInt(triggerId));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `SendGumpSelect`.

#### 5. SendGumpSelect

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

응답 선택 및 호출은 하나의 게임 스레드 요청에서 발생합니다. 절차를 중지하면 대기가 취소됩니다. 직접적인 서버 응답을 페이지 변경과 혼동하지 마십시오. SwitchPage 버튼에는 NumGumpButton가 필요합니다.

테스트된 조각 C#:
```csharp
public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId, InjectionValue timeout)
            => bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId),
                NumberConversions.ToInt(triggerId), Math.Max(0, NumberConversions.ToInt(timeout)));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `SendGumpSelect`.

#### 6. SendGumpSelect

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

응답 선택 및 호출은 하나의 게임 스레드 요청에서 발생합니다. 절차를 중지하면 대기가 취소됩니다. 직접적인 서버 응답을 페이지 변경과 혼동하지 마십시오. SwitchPage 버튼에는 NumGumpButton가 필요합니다.

테스트된 조각 C#:
```csharp
public int SendGumpSelect(int triggerId) => Invoke(() =>
        {
            Gump gump = _selectedServerGump != null && !_selectedServerGump.IsDisposed
                ? _selectedServerGump : ServerGumpsUnsafe().LastOrDefault();
            return SendGumpButtonUnsafe(gump, triggerId, "no active server gump");
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `SendGumpSelect`.

#### 7. SendGumpSelect

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

응답 선택 및 호출은 하나의 게임 스레드 요청에서 발생합니다. 절차를 중지하면 대기가 취소됩니다. 직접적인 서버 응답을 페이지 변경과 혼동하지 마십시오. SwitchPage 버튼에는 NumGumpButton가 필요합니다.

테스트된 조각 C#:
```csharp
public int SendGumpSelect(int gumpIndex, int triggerId) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(gumpIndex);
            return SendGumpButtonUnsafe(gump, triggerId, $"gump index {gumpIndex} was not found");
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `SendGumpSelect`.

#### 8. SendGumpSelect

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

응답 선택 및 호출은 하나의 게임 스레드 요청에서 발생합니다. 절차를 중지하면 대기가 취소됩니다. 직접적인 서버 응답을 페이지 변경과 혼동하지 마십시오. SwitchPage 버튼에는 NumGumpButton가 필요합니다.

테스트된 조각 C#:
```csharp
public int SendGumpSelect(int serial, int gumpId, int triggerId)
            => SendGumpSelect(serial, gumpId, triggerId, 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `SendGumpSelect`.

#### 9. SendGumpSelect

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

응답 선택 및 호출은 하나의 게임 스레드 요청에서 발생합니다. 절차를 중지하면 대기가 취소됩니다. 직접적인 서버 응답을 페이지 변경과 혼동하지 마십시오. SwitchPage 버튼에는 NumGumpButton가 필요합니다.

테스트된 조각 C#:
```csharp
public int SendGumpSelect(int serial, int gumpId, int triggerId, int timeoutMs)
        {
            DateTime deadline = DateTime.UtcNow.AddMilliseconds(Math.Max(0, timeoutMs));
            do
            {
                int sent = Invoke(() => SendGumpButtonUnsafe(ServerGumpsUnsafe().LastOrDefault(item =>
                    (serial is 0 or -1 || item.LocalSerial == unchecked((uint)serial))
                    && (gumpId is 0 or -1 || item.ServerSerial == unchecked((uint)gumpId))), triggerId, string.Empty));
                if (sent != 0)
                    return sent;
                if (DateTime.UtcNow >= deadline)
                    break;
                Wait(20);
            }
            while (true);

            Error($"UO.SendGumpSelect: gump serial=0x{serial:X8}, id=0x{gumpId:X8} was not found");
            return 0;
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `SendGumpSelect`.

Integer - 1, 라이브 서버 Gump가 발견되고 응답이 호출되는 경우; 제한 시간이 만료되기 전에 창을 찾을 수 없는 경우 0입니다. 선택한 ID를 반환하지 않으며 서버가 결과를 확인할 때까지 기다리지 않습니다.


## 예제

### 선택한 창에 답장하기

```vb
# 선택한 창에 답장하기
#
# 선택한 서버 Gump에 대해 ButtonID를 보냅니다.
#
# Integer - 1, 라이브 서버 검프가 발견되고 응답이 호출되는 경우; 창을 찾을 수 없는 경우 0
# 기다림이 끝나기 전에. 선택한 ID를 반환하지 않으며 서버가 결과를 확인할 때까지 기다리지 않습니다.

SUB Main()
    # SelectGump는 유형/serial 0x12345678를 선택하거나 부재를 보고합니다. 100-ButtonID.
    # 더 이상 선택된 창이 없으면 단일 인수 형식은 사용 가능한 마지막 창을 사용합니다. 에 대한
    # 엄격한 식별을 위해 두 개의 ID가 포함된 형식을 사용합니다.

    UO.SelectGump(0x12345678)
    VAR sent = UO.SendGumpSelect(100)
    UO.Print(STR(sent))
END SUB
```

**매개변수 및 실행 설명:**

- SelectGump는 유형/serial 0x12345678를 선택하거나 부재를 보고합니다. 100-ButtonID.
- 더 이상 선택된 창이 없으면 단일 인수 형식은 사용 가능한 마지막 창을 사용합니다. 엄격한 식별을 위해 두 개의 ID가 포함된 양식을 사용합니다.

### 목록의 첫 번째 항목에 답장

```vb
# 목록의 첫 번째 항목에 답장
#
# 선택한 서버 Gump에 대해 ButtonID를 보냅니다.
#
# Integer - 1, 라이브 서버 검프가 발견되고 응답이 호출되는 경우; 창을 찾을 수 없는 경우 0
# 기다림이 끝나기 전에. 선택한 ID를 반환하지 않으며 서버가 결과를 확인할 때까지 기다리지 않습니다.

SUB Main()
    # 0 - 인덱스, 100 - ButtonID. 이는 serial=0도 아니고 GumpID=100도 아닙니다.

    VAR sent = UO.SendGumpSelect(0, 100)
    IF sent = 0 THEN
        UO.Print('No gump at index zero')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 0 - 인덱스, 100 - ButtonID. 이는 serial=0도 아니고 GumpID=100도 아닙니다.

### 사진의 창에 구체적으로 답장하세요.

```vb
# 사진의 창에 구체적으로 답장하세요.
#
# 선택한 서버 Gump에 대해 ButtonID를 보냅니다.
#
# Integer - 1, 라이브 서버 검프가 발견되고 응답이 호출되는 경우; 창을 찾을 수 없는 경우 0
# 기다림이 끝나기 전에. 선택한 ID를 반환하지 않으며 서버가 결과를 확인할 때까지 기다리지 않습니다.

SUB Main()
    # info[0] - serial, info[1] - GumpID, 100 - ButtonID. 인덱스를 변경해도 응답이 리디렉션되지 않습니다.
    # 다른 유형/소유자에게.
    # 값이 0/-1인 Serial/GumpID는 제한이 없는 필터입니다. 동일한 쌍은 그렇지 않습니다.
    # 다시 열린 인스턴스를 구별합니다.

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR sent = UO.SendGumpSelect(info[0], info[1], 100)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- info[0] - serial, info[1] - GumpID, 100 - ButtonID. 인덱스를 변경해도 응답이 다른 유형/소유자로 리디렉션되지 않습니다.
- 값이 0/-1인 Serial/GumpID는 제한이 없는 필터입니다. 동일한 쌍은 다시 열린 인스턴스를 구별하지 않습니다.

### 특정 유형을 예상합니다.

```vb
# 특정 유형을 예상합니다.
#
# 선택한 서버 Gump에 대해 ButtonID를 보냅니다.
#
# Integer - 1, 라이브 서버 검프가 발견되고 응답이 호출되는 경우; 창을 찾을 수 없는 경우 0
# 기다림이 끝나기 전에. 선택한 ID를 반환하지 않으며 서버가 결과를 확인할 때까지 기다리지 않습니다.

SUB Main()
    # 0는 serial 필터를 비활성화합니다. 0x87654321 — 최상위 비트가 있는 정확한 ID입니다. 100 - 버튼; 2000 —
    # 최대 대기 시간(ms) 무조건 wildcard로 사용되지 않습니다.

    VAR sent = UO.SendGumpSelect(0, 0x87654321, 100, 2000)
    UO.Print(STR(sent))
END SUB
```

**매개변수 및 실행 설명:**

- 0는 필터 serial를 비활성화합니다. 0x87654321 - 최상위 비트가 있는 정확한 ID입니다. 100 - 버튼; 2000 — 최대 대기 시간(ms) 무조건 wildcard로 사용되지 않습니다.

---

[ru](API-UO-SendGumpSelect) · [en](API-UO-SendGumpSelect-en) · [uk](API-UO-SendGumpSelect-uk) · [de](API-UO-SendGumpSelect-de) · [fr](API-UO-SendGumpSelect-fr) · [it](API-UO-SendGumpSelect-it) · [es](API-UO-SendGumpSelect-es) · [zh-tw](API-UO-SendGumpSelect-zh-tw) · [ja](API-UO-SendGumpSelect-ja) · [ko](API-UO-SendGumpSelect-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
