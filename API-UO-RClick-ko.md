# UO.RClick

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

단일 마우스 클릭을 합성합니다: 오른쪽 버튼.

## 정확한 구문

```text
UO.RClick(x:Integer, y:Integer) -> Unit
```

## 매개변수

- `x` — 세계 좌표가 아닌 창 픽셀 ClassicUO의 Integer X입니다.
- `y` — 세계 좌표가 아닌 창 픽셀 ClassicUO의 Integer Y입니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- Bridge는 WarpMouse(x,y)를 호출하고 Mouse.Position 및 SDL_WarpMouseInWindow를 업데이트한 다음 MouseButton down/up를 한 번 업데이트합니다. 두 번 클릭 사이에는 일시 중지가 없습니다.
- 입력 포커스가 있는 열린 그래픽 창 ClassicUO가 필요합니다. 그렇지 않으면 RequireGameInput가 InvalidOperationException를 발생시킵니다. user32 mouse_event는 Windows에서 사용할 수 있습니다. 점 아래의 버튼/개체는 현재 인터페이스에 따라 다릅니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. RClick

단일 마우스 클릭을 합성합니다: 오른쪽 버튼.

Bridge는 WarpMouse(x,y)를 호출하고 Mouse.Position 및 SDL_WarpMouseInWindow를 업데이트한 다음 MouseButton down/up를 한 번 업데이트합니다. 두 번 클릭 사이에는 일시 중지가 없습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `RClick`.

#### 2. RClick

Bridge는 WarpMouse(x,y)를 호출하고 Mouse.Position 및 SDL_WarpMouseInWindow를 업데이트한 다음 MouseButton down/up를 한 번 업데이트합니다. 두 번 클릭 사이에는 일시 중지가 없습니다.

입력 포커스가 있는 열린 그래픽 창 ClassicUO가 필요합니다. 그렇지 않으면 RequireGameInput가 InvalidOperationException를 발생시킵니다. user32 mouse_event는 Windows에서 사용할 수 있습니다. 점 아래의 버튼/개체는 현재 인터페이스에 따라 다릅니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `RClick`.

#### 3. WarpMouse

입력 포커스가 있는 열린 그래픽 창 ClassicUO가 필요합니다. 그렇지 않으면 RequireGameInput가 InvalidOperationException를 발생시킵니다. user32 mouse_event는 Windows에서 사용할 수 있습니다. 점 아래의 버튼/개체는 현재 인터페이스에 따라 다릅니다.

입력 포커스가 있는 열린 그래픽 창 ClassicUO가 필요합니다. 그렇지 않으면 RequireGameInput가 InvalidOperationException를 발생시킵니다. user32 mouse_event는 Windows에서 사용할 수 있습니다. 점 아래의 버튼/개체는 현재 인터페이스에 따라 다릅니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `WarpMouse`.

#### 4. RequireGameInput

입력 포커스가 있는 열린 그래픽 창 ClassicUO가 필요합니다. 그렇지 않으면 RequireGameInput가 InvalidOperationException를 발생시킵니다. user32 mouse_event는 Windows에서 사용할 수 있습니다. 점 아래의 버튼/개체는 현재 인터페이스에 따라 다릅니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `RequireGameInput`.

입력 포커스가 있는 열린 그래픽 창 ClassicUO가 필요합니다. 그렇지 않으면 RequireGameInput가 InvalidOperationException를 발생시킵니다. user32 mouse_event는 Windows에서 사용할 수 있습니다. 점 아래의 버튼/개체는 현재 인터페이스에 따라 다릅니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 단일 마우스 클릭을 합성합니다: 오른쪽 버튼.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 단일 마우스 클릭을 합성합니다: 오른쪽 버튼.

    # 단일 마우스 클릭을 합성합니다: 오른쪽 버튼.
    UO.RClick(100, 100)
End Sub
```

**매개변수 및 실행 설명:**

- 단일 마우스 클릭을 합성합니다: 오른쪽 버튼.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 단일 마우스 클릭을 합성합니다: 오른쪽 버튼.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Bridge는 WarpMouse(x,y)를 호출하고 Mouse.Position 및 SDL_WarpMouseInWindow를 업데이트한 다음 하나를 업데이트합니다.
    # 번 MouseButton down/up. 두 번 클릭 사이에는 일시 중지가 없습니다.

    # Bridge는 WarpMouse(x,y)를 호출하고 Mouse.Position 및 SDL_WarpMouseInWindow를 업데이트한 다음 MouseButton down/up를 한 번 업데이트합니다. 두 번 클릭 사이에는 일시 중지가 없습니다.
    Dim x = 120
    Dim y = 140
    UO.RClick(x, y)
End Sub
```

**매개변수 및 실행 설명:**

- Bridge는 WarpMouse(x,y)를 호출하고 Mouse.Position 및 SDL_WarpMouseInWindow를 업데이트한 다음 MouseButton down/up를 한 번 업데이트합니다. 두 번 클릭 사이에는 일시 중지가 없습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 단일 마우스 클릭을 합성합니다: 오른쪽 버튼.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 입력 포커스가 있는 열린 그래픽 창 ClassicUO가 필요합니다. 그렇지 않으면 RequireGameInput가 발생합니다.
    # InvalidOperationException. user32 mouse_event는 Windows에서 사용할 수 있습니다. 점 아래 버튼/개체
    # 현재 인터페이스에 따라 다릅니다.

    # 입력 포커스가 있는 열린 그래픽 창 ClassicUO가 필요합니다. 그렇지 않으면 RequireGameInput가 InvalidOperationException를 발생시킵니다. user32 mouse_event는 Windows에서 사용할 수 있습니다. 점 아래의 버튼/개체는 현재 인터페이스에 따라 다릅니다.
    ClickAt(100, 100)
End Sub

Sub ClickAt(x, y)
    # x/y - 창 픽셀, 적절한 지점 설정
    UO.RClick(x, y)
End Sub
```

**매개변수 및 실행 설명:**

- 입력 포커스가 있는 열린 그래픽 창 ClassicUO가 필요합니다. 그렇지 않으면 RequireGameInput가 InvalidOperationException를 발생시킵니다. user32 mouse_event는 Windows에서 사용할 수 있습니다. 점 아래의 버튼/개체는 현재 인터페이스에 따라 다릅니다.

---

[ru](API-UO-RClick) · [en](API-UO-RClick-en) · [uk](API-UO-RClick-uk) · [de](API-UO-RClick-de) · [fr](API-UO-RClick-fr) · [it](API-UO-RClick-it) · [es](API-UO-RClick-es) · [zh-tw](API-UO-RClick-zh-tw) · [ja](API-UO-RClick-ja) · [ko](API-UO-RClick-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
