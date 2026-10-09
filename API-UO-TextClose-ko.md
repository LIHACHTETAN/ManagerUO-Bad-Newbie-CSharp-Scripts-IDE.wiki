# UO.TextClose

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

로컬 텍스트 창을 닫고 버퍼를 저장합니다.

## 정확한 구문

```text
UO.TextClose() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- 기존 YokoTextWindowGump의 _textWindowOpen=false 및 Dispose를 지정합니다. _textWindow 목록은 지워지지 않습니다. TextOpen는 해당 라인을 다시 표시합니다.
- 작업은 로컬 인터페이스/버퍼입니다. 네트워크 메시지나 서버 확인이 없습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. TextClose

로컬 텍스트 창을 닫고 버퍼를 저장합니다.

기존 YokoTextWindowGump의 _textWindowOpen=false 및 Dispose를 지정합니다. _textWindow 목록은 지워지지 않습니다. TextOpen는 해당 라인을 다시 표시합니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `TextClose`.

#### 2. TextClose

기존 YokoTextWindowGump의 _textWindowOpen=false 및 Dispose를 지정합니다. _textWindow 목록은 지워지지 않습니다. TextOpen는 해당 라인을 다시 표시합니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `TextClose`.

작업은 로컬 인터페이스/버퍼입니다. 네트워크 메시지나 서버 확인이 없습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 로컬 텍스트 창을 닫고 버퍼를 저장합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 로컬 텍스트 창을 닫고 버퍼를 저장합니다.

    # 로컬 텍스트 창을 닫고 버퍼를 저장합니다.
    UO.TextClose()
End Sub
```

**매개변수 및 실행 설명:**

- 로컬 텍스트 창을 닫고 버퍼를 저장합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 로컬 텍스트 창을 닫고 버퍼를 저장합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 기존 YokoTextWindowGump의 _textWindowOpen=false 및 Dispose를 지정합니다. _textWindow 목록이 아님
    # 삭제됨; TextOpen는 해당 라인을 다시 표시합니다.

    # 기존 YokoTextWindowGump의 _textWindowOpen=false 및 Dispose를 지정합니다. _textWindow 목록은 지워지지 않습니다. TextOpen는 해당 라인을 다시 표시합니다.
    UO.TextPrint("Retained line")
    UO.TextClose()
End Sub
```

**매개변수 및 실행 설명:**

- 기존 YokoTextWindowGump의 _textWindowOpen=false 및 Dispose를 지정합니다. _textWindow 목록은 지워지지 않습니다. TextOpen는 해당 라인을 다시 표시합니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 로컬 텍스트 창을 닫고 버퍼를 저장합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 작업은 로컬 인터페이스/버퍼입니다. 네트워크 메시지 및 서버
    # 확인이 없습니다.

    # 작업은 로컬 인터페이스/버퍼입니다. 네트워크 메시지나 서버 확인이 없습니다.
    UO.TextPrint("Retained line")
    UO.TextClose()
    UO.Wait(250)
    UO.TextOpen()
End Sub
```

**매개변수 및 실행 설명:**

- 작업은 로컬 인터페이스/버퍼입니다. 네트워크 메시지나 서버 확인이 없습니다.

---

[ru](API-UO-TextClose) · [en](API-UO-TextClose-en) · [uk](API-UO-TextClose-uk) · [de](API-UO-TextClose-de) · [fr](API-UO-TextClose-fr) · [it](API-UO-TextClose-it) · [es](API-UO-TextClose-es) · [zh-tw](API-UO-TextClose-zh-tw) · [ja](API-UO-TextClose-ja) · [ko](API-UO-TextClose-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
