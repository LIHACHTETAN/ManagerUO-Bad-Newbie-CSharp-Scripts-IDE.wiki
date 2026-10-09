# UO.ClearInfoWindow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

클라이언트 텍스트 창의 줄을 지웁니다.

## 정확한 구문

```text
UO.ClearInfoWindow() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 반환 값이 없습니다.

## 동작

- TextClear는 버퍼를 지웁니다. 창이 열려 있으면 빈 내용으로 업데이트합니다. 창이 반드시 닫히는 것은 아닙니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

클라이언트 텍스트 창의 줄을 지웁니다. 이 단계에서는 `TextClear`가 호출됩니다. TextClear는 버퍼를 지웁니다. 창이 열려 있으면 빈 내용으로 업데이트합니다. 창이 반드시 닫히는 것은 아닙니다.

```csharp
case "clearinfowindow": bridge.TextClear(); return InjectionValue.Unit;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. TextClear

`TextClear` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void TextClear()
        {
            _textWindow.Clear();
            if (_textWindowOpen)
                Invoke(() => YokoTextWindowGump.Show(_world, _textWindow));
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `TextClear`.

외부 명령의 결과: Unit - 반환 값이 없습니다.


## 예제

### 상태 지우기

```vb
# 상태 지우기
#
# 클라이언트 텍스트 창의 줄을 지웁니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 클라이언트 텍스트 창의 줄을 지웁니다.

    # 클라이언트 텍스트 창의 줄을 지웁니다.
    UO.ClearInfoWindow()
END SUB
```

**매개변수 및 실행 설명:**

- 클라이언트 텍스트 창의 줄을 지웁니다.

### 설정 후 지우기

```vb
# 설정 후 지우기
#
# 클라이언트 텍스트 창의 줄을 지웁니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 이전에 추가한 텍스트 창 줄을 지웁니다.

    # 이전에 추가한 텍스트 창 줄을 지웁니다.
    UO.FillInfoWindow('status')
    UO.ClearInfoWindow()
END SUB
```

**매개변수 및 실행 설명:**

- 이전에 추가한 텍스트 창 줄을 지웁니다.

### 재청소

```vb
# 재청소
#
# 클라이언트 텍스트 창의 줄을 지웁니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 빈 세트를 지우는 것은 허용되며 새 설정을 생성하지 않습니다.

    # 빈 세트를 지우는 것은 허용되며 새 설정을 생성하지 않습니다.
    UO.ClearInfoWindow()
    UO.ClearInfoWindow()
END SUB
```

**매개변수 및 실행 설명:**

- 빈 세트를 지우는 것은 허용되며 새 설정을 생성하지 않습니다.

---

[ru](API-UO-ClearInfoWindow) · [en](API-UO-ClearInfoWindow-en) · [uk](API-UO-ClearInfoWindow-uk) · [de](API-UO-ClearInfoWindow-de) · [fr](API-UO-ClearInfoWindow-fr) · [it](API-UO-ClearInfoWindow-it) · [es](API-UO-ClearInfoWindow-es) · [zh-tw](API-UO-ClearInfoWindow-zh-tw) · [ja](API-UO-ClearInfoWindow-ja) · [ko](API-UO-ClearInfoWindow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
