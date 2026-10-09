# UO.GetGumpButtonsDescription

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

일반 서버 검프 버튼에 대한 설명을 반환합니다.

## 정확한 구문

```text
UO.GetGumpButtonsDescription(GumpIndex:Any) -> Array
```

## 매개변수

- `GumpIndex` — 필수 Integer는 0에서 GetGumpsCount()-1까지 활성 서버 검프의 인덱스입니다. 이것은 GumpID/serial가 아닙니다. 목록 외부의 음수와 인덱스는 유효하지 않습니다. 창을 열고 닫고 재정렬하면 색인이 변경될 수 있습니다. 진행하기 전에 GetGumpID/GetGumpSerial를 확인하세요.

## 반환값

Array<String> - 일반 버튼에 대한 설명입니다. [] - 인덱스가 잘못되었거나 일치하는 요소가 없습니다. 행 인덱스는 0로 시작합니다. ID 제어가 아닙니다.

## 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- 각 줄에는 ButtonID, action, toPage 및 그래픽이 포함되어 있습니다. 라디오 버튼은 일반 응답 버튼이 아닙니다.
- SilentMode=0이면 비어 있지 않은 결과도 텍스트 창에 추가되어 열립니다. SetSilentMode(1)는 배열만 반환합니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

일반 서버 검프 버튼에 대한 설명을 반환합니다. 이 단계에서는 `GetGumpButtonsDescription`가 호출됩니다. 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다. 각 라인에는 ButtonID, action, toPage 및 그래픽이 포함됩니다. 라디오 버튼은 일반 응답 버튼이 아닙니다. SilentMode=0이면 비어 있지 않은 결과도 텍스트 창에 추가되어 열립니다. SetSilentMode(1)는 배열만 반환합니다.

```csharp
case "getgumpbuttonsdescription": return GumpLinesResult(bridge.GetGumpButtonsDescription(Arg(0)));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. GumpLinesResult

`GumpLinesResult` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `TextPrint`, `TextOpen`가 호출됩니다. `SilentMode`의 상태를 읽거나 변경합니다.

```csharp
private InjectionValue GumpLinesResult(string[] lines)
        {
            if (lines == null)
                lines = Array.Empty<string>();

            if (state.SilentMode == 0 && lines.Length > 0)
            {
                foreach (string line in lines)
                    bridge.TextPrint(line ?? string.Empty);
                bridge.TextOpen();
            }

            return StringArray(lines);
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GumpLinesResult`.

#### 3. GetGumpButtonsDescription

`GetGumpButtonsDescription` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public string[] GetGumpButtonsDescription(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump)
                .Where(IsButtonControl).Select(DescribeControl).ToArray();
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetGumpButtonsDescription`.

#### 4. TextPrint

`TextPrint` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void TextPrint(string text)
        {
            if (_textWindow.Count >= MaxTextWindowLines)
                _textWindow.RemoveRange(0,
                    _textWindow.Count - MaxTextWindowLines + 1);
            _textWindow.Add(text ?? string.Empty);
            _textWindowOpen = true;
            Invoke(() =>
            {
                YokoTextWindowGump.Show(_world, _textWindow);
                ReportStatus($"UO.TextPrint: {_textWindow.Count} line(s) visible");
            });
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `TextPrint`.

#### 5. TextOpen

`TextOpen` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void TextOpen()
        {
            _textWindowOpen = true;
            Invoke(() =>
            {
                YokoTextWindowGump.Show(_world, _textWindow);
                ReportStatus("UO.TextOpen: text window is visible");
            });
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `TextOpen`.

외부 명령의 결과: Array<String> - 일반 버튼에 대한 설명입니다. [] - 인덱스가 잘못되었거나 일치하는 요소가 없습니다. 행 인덱스는 0로 시작합니다. ID 제어가 아닙니다.


## 예제

### 첫 번째 줄 읽기

```vb
# 첫 번째 줄 읽기
#
# 일반 서버 검프 버튼에 대한 설명을 반환합니다.
#
# Array<String> - 일반 버튼에 대한 설명입니다. [] - 인덱스가 잘못되었거나 일치하는 요소가 없습니다. 행 인덱스는 0로 시작합니다. ID 제어가 아닙니다.

SUB Main()
    # 0 — 창 인덱스. GetArrayLength는 lines[0]를 호출하기 전에 문자열이 있는지 확인합니다.

    # 0 — 창 인덱스. GetArrayLength는 lines[0]를 호출하기 전에 문자열이 있는지 확인합니다.
    VAR lines = UO.GetGumpButtonsDescription(0)
    IF GetArrayLength(lines) > 0 THEN
        UO.Print(lines[0])
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 0 — 창 인덱스. GetArrayLength는 lines[0]를 호출하기 전에 문자열이 있는지 확인합니다.

### 자동 창 없이 모든 라인을 순회

```vb
# 자동 창 없이 모든 라인을 순회
#
# 일반 서버 검프 버튼에 대한 설명을 반환합니다.
#
# Array<String> - 일반 버튼에 대한 설명입니다. [] - 인덱스가 잘못되었거나 일치하는 요소가 없습니다. 행 인덱스는 0로 시작합니다. ID 제어가 아닙니다.

SUB Main()
    # SetSilentMode(1)는 추가 텍스트 창을 비활성화합니다. 예제의 명시적 Print는 여전히 문자열을 출력합니다.
    # i — 배열 인덱스; 해당 설명에서 원하는 버튼/스위치의 ID를 가져옵니다.

    # SetSilentMode(1)는 추가 텍스트 창을 비활성화합니다. 예제의 명시적 Print는 여전히 문자열을 출력합니다.
    UO.SetSilentMode(1)
    VAR lines = UO.GetGumpButtonsDescription(0)
    VAR i = 0
    WHILE i < GetArrayLength(lines)
        UO.Print(lines[i])
        i = i + 1
    WEND
END SUB
```

**매개변수 및 실행 설명:**

- SetSilentMode(1)는 추가 텍스트 창을 비활성화합니다. 예제의 명시적 Print는 여전히 문자열을 출력합니다.
- i — 배열 인덱스; 해당 설명에서 원하는 버튼/스위치의 ID를 가져옵니다.

### 하나의 스냅샷에서 동일한 데이터 읽기

```vb
# 하나의 스냅샷에서 동일한 데이터 읽기
#
# 일반 서버 검프 버튼에 대한 설명을 반환합니다.
#
# Array<String> - 일반 버튼에 대한 설명입니다. [] - 인덱스가 잘못되었거나 일치하는 요소가 없습니다. 행 인덱스는 0로 시작합니다. ID 제어가 아닙니다.

SUB Main()
    # GetGumpInfo는 일치하는 ID와 3개의 배열을 반환합니다. [4] 필드에는 전체 설명이 포함되어 있습니다. [2] - 텍스트, [3] - 버튼.

    # GetGumpInfo는 일치하는 ID와 3개의 배열을 반환합니다. [4] 필드에는 전체 설명이 포함되어 있습니다. [2] - 텍스트, [3] - 버튼.
    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR texts = info[2]
        VAR buttons = info[3]
        VAR controls = info[4]
        UO.Print(STR(GetArrayLength(controls)))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- GetGumpInfo는 일치하는 ID와 3개의 배열을 반환합니다. [4] 필드에는 전체 설명이 포함되어 있습니다. [2] - 텍스트, [3] - 버튼.

---

[ru](API-UO-GetGumpButtonsDescription) · [en](API-UO-GetGumpButtonsDescription-en) · [uk](API-UO-GetGumpButtonsDescription-uk) · [de](API-UO-GetGumpButtonsDescription-de) · [fr](API-UO-GetGumpButtonsDescription-fr) · [it](API-UO-GetGumpButtonsDescription-it) · [es](API-UO-GetGumpButtonsDescription-es) · [zh-tw](API-UO-GetGumpButtonsDescription-zh-tw) · [ja](API-UO-GetGumpButtonsDescription-ja) · [ko](API-UO-GetGumpButtonsDescription-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
