# UO.TextOpen

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

로컬 텍스트 창을 엽니다.

## 정확한 구문

```text
UO.TextOpen() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- _textWindowOpen=true를 저장하고 현재 _textWindow로 YokoTextWindowGump.Show를 호출합니다. 버퍼는 지워지지 않습니다. 다시 열면 누적된 행이 표시됩니다.
- 작업은 로컬 인터페이스/버퍼입니다. 네트워크 메시지나 서버 확인이 없습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. TextOpen

로컬 텍스트 창을 엽니다.

_textWindowOpen=true를 저장하고 현재 _textWindow로 YokoTextWindowGump.Show를 호출합니다. 버퍼는 지워지지 않습니다. 다시 열면 누적된 행이 표시됩니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `TextOpen`.

#### 2. TextOpen

_textWindowOpen=true를 저장하고 현재 _textWindow로 YokoTextWindowGump.Show를 호출합니다. 버퍼는 지워지지 않습니다. 다시 열면 누적된 행이 표시됩니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `TextOpen`.

작업은 로컬 인터페이스/버퍼입니다. 네트워크 메시지나 서버 확인이 없습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 로컬 텍스트 창을 엽니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 로컬 텍스트 창을 엽니다.

    # 로컬 텍스트 창을 엽니다.
    UO.TextOpen()
End Sub
```

**매개변수 및 실행 설명:**

- 로컬 텍스트 창을 엽니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 로컬 텍스트 창을 엽니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # _textWindowOpen=true를 저장하고 현재 _textWindow로 YokoTextWindowGump.Show를 호출합니다. 버퍼
    # 청소되지 않았습니다. 다시 열면 누적된 행이 표시됩니다.

    # _textWindowOpen=true를 저장하고 현재 _textWindow로 YokoTextWindowGump.Show를 호출합니다. 버퍼는 지워지지 않습니다. 다시 열면 누적된 행이 표시됩니다.
    UO.TextPrint("Example")
    UO.TextOpen()
End Sub
```

**매개변수 및 실행 설명:**

- _textWindowOpen=true를 저장하고 현재 _textWindow로 YokoTextWindowGump.Show를 호출합니다. 버퍼는 지워지지 않습니다. 다시 열면 누적된 행이 표시됩니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 로컬 텍스트 창을 엽니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 작업은 로컬 인터페이스/버퍼입니다. 네트워크 메시지 및 서버
    # 확인이 없습니다.

    # 작업은 로컬 인터페이스/버퍼입니다. 네트워크 메시지나 서버 확인이 없습니다.
    UO.TextOpen()
    UO.Wait(500)
    UO.TextClose()
End Sub
```

**매개변수 및 실행 설명:**

- 작업은 로컬 인터페이스/버퍼입니다. 네트워크 메시지나 서버 확인이 없습니다.

---

[ru](API-UO-TextOpen) · [en](API-UO-TextOpen-en) · [uk](API-UO-TextOpen-uk) · [de](API-UO-TextOpen-de) · [fr](API-UO-TextOpen-fr) · [it](API-UO-TextOpen-it) · [es](API-UO-TextOpen-es) · [zh-tw](API-UO-TextOpen-zh-tw) · [ja](API-UO-TextOpen-ja) · [ko](API-UO-TextOpen-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
