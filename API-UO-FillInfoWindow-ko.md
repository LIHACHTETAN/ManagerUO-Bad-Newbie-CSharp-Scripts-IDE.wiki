# UO.FillInfoWindow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

텍스트 창에 한 줄을 추가하여 표시합니다.

## 정확한 구문

```text
UO.FillInfoWindow(S:Any) -> Unit
```

## 매개변수

- `S` — 문자열 텍스트; 값은 String로 변환됩니다.

## 반환값

Unit - 반환 값이 없습니다.

## 동작

- 이전에 누적된 행은 MaxTextWindowLines 한도까지 유지됩니다.
- TextPrint는 줄을 추가하고 YokoTextWindowGump 자체를 표시합니다. TextOpen는 열린 상태를 보장합니다. 버퍼가 오버플로되면 가장 오래된 줄이 삭제됩니다. 이것은 서버 gump나 UO.GetInfo가 아닌 별도의 텍스트 창입니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

텍스트 창에 한 줄을 추가하여 표시합니다. 이 단계에서는 `TextPrint`, `TextOpen`가 호출됩니다. 이전에 누적된 행은 MaxTextWindowLines 한도까지 유지됩니다. TextPrint는 줄을 추가하고 YokoTextWindowGump 자체를 표시합니다. TextOpen는 열린 상태를 보장합니다. 버퍼가 오버플로되면 가장 오래된 줄이 삭제됩니다. 이것은 서버 gump나 UO.GetInfo가 아닌 별도의 텍스트 창입니다.

```csharp
case "fillinfowindow":
                    bridge.TextPrint(Text(0));
                    bridge.TextOpen();
                    return InjectionValue.Unit;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. TextPrint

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

#### 3. TextOpen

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

외부 명령의 결과: Unit - 반환 값이 없습니다.


## 예제

### 라인 표시

```vb
# 라인 표시
#
# 텍스트 창에 한 줄을 추가하여 표시합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 텍스트가 클라이언트 텍스트 창으로 전송됩니다.

    # 텍스트가 클라이언트 텍스트 창으로 전송됩니다.
    UO.FillInfoWindow('Status ready')
END SUB
```

**매개변수 및 실행 설명:**

- 텍스트가 클라이언트 텍스트 창으로 전송됩니다.

### 변수의 텍스트

```vb
# 변수의 텍스트
#
# 텍스트 창에 한 줄을 추가하여 표시합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 라인은 로컬 전류 HP로 구성됩니다.

    # 라인은 로컬 전류 HP로 구성됩니다.
    VAR status = 'HP: '+STR(UO.GetHP())
    UO.FillInfoWindow(status)
END SUB
```

**매개변수 및 실행 설명:**

- 라인은 로컬 전류 HP로 구성됩니다.

### 연속된 두 줄

```vb
# 연속된 두 줄
#
# 텍스트 창에 한 줄을 추가하여 표시합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 두 번째 명령은 first 뒤에 second를 추가합니다.

    # 두 번째 명령은 first 뒤에 second를 추가합니다.
    UO.FillInfoWindow('first')
    UO.FillInfoWindow('second')
END SUB
```

**매개변수 및 실행 설명:**

- 두 번째 명령은 first 뒤에 second를 추가합니다.

---

[ru](API-UO-FillInfoWindow) · [en](API-UO-FillInfoWindow-en) · [uk](API-UO-FillInfoWindow-uk) · [de](API-UO-FillInfoWindow-de) · [fr](API-UO-FillInfoWindow-fr) · [it](API-UO-FillInfoWindow-it) · [es](API-UO-FillInfoWindow-es) · [zh-tw](API-UO-FillInfoWindow-zh-tw) · [ja](API-UO-FillInfoWindow-ja) · [ko](API-UO-FillInfoWindow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
