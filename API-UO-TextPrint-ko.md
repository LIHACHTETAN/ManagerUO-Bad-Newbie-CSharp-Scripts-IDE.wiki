# UO.TextPrint

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

로컬 텍스트 창에 줄을 추가하고 엽니다.

## 정확한 구문

```text
UO.TextPrint(text:String) -> Unit
```

## 매개변수

- `text` — ToString를 통한 문자 메시지; 전송된 상태로 저장됩니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- 제한이 MaxTextWindowLines=2000이면 이전 줄을 삭제한 다음 text 또는 빈 줄을 추가하고 _textWindowOpen=true를 설정하고 창을 표시합니다. 이것은 저널의 UO.Print도 아니고 서버에 대한 연설도 아닙니다.
- 작업은 로컬 인터페이스/버퍼입니다. 네트워크 메시지나 서버 확인이 없습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. TextPrint

로컬 텍스트 창에 줄을 추가하고 엽니다.

제한이 MaxTextWindowLines=2000이면 이전 줄을 삭제한 다음 text 또는 빈 줄을 추가하고 _textWindowOpen=true를 설정하고 창을 표시합니다. 이것은 저널의 UO.Print도 아니고 서버에 대한 연설도 아닙니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `TextPrint`.

#### 2. TextPrint

제한이 MaxTextWindowLines=2000이면 이전 줄을 삭제한 다음 text 또는 빈 줄을 추가하고 _textWindowOpen=true를 설정하고 창을 표시합니다. 이것은 저널의 UO.Print도 아니고 서버에 대한 연설도 아닙니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `TextPrint`.

작업은 로컬 인터페이스/버퍼입니다. 네트워크 메시지나 서버 확인이 없습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 로컬 텍스트 창에 줄을 추가하고 엽니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 로컬 텍스트 창에 줄을 추가하고 엽니다.

    # 로컬 텍스트 창에 줄을 추가하고 엽니다.
    UO.TextPrint("Example")
End Sub
```

**매개변수 및 실행 설명:**

- 로컬 텍스트 창에 줄을 추가하고 엽니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 로컬 텍스트 창에 줄을 추가하고 엽니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 제한이 MaxTextWindowLines=2000이면 이전 줄을 삭제한 다음 text를 추가하거나 비어 있습니다.
    # 줄에서 _textWindowOpen=true를 설정하고 창을 표시합니다. 이것은 잡지의 UO.Print도 아니고 연설도 아닙니다.
    # 서버.

    # 제한이 MaxTextWindowLines=2000이면 이전 줄을 삭제한 다음 text 또는 빈 줄을 추가하고 _textWindowOpen=true를 설정하고 창을 표시합니다. 이것은 저널의 UO.Print도 아니고 서버에 대한 연설도 아닙니다.
    Dim message = "Line 1"
    UO.TextPrint(message)
    UO.TextPrint("Line 2")
End Sub
```

**매개변수 및 실행 설명:**

- 제한이 MaxTextWindowLines=2000이면 이전 줄을 삭제한 다음 text 또는 빈 줄을 추가하고 _textWindowOpen=true를 설정하고 창을 표시합니다. 이것은 저널의 UO.Print도 아니고 서버에 대한 연설도 아닙니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 로컬 텍스트 창에 줄을 추가하고 엽니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 작업은 로컬 인터페이스/버퍼입니다. 네트워크 메시지 및 서버
    # 확인이 없습니다.

    # 작업은 로컬 인터페이스/버퍼입니다. 네트워크 메시지나 서버 확인이 없습니다.
    UO.TextClear()
    UO.TextPrint("Fresh report")
    UO.TextClose()
End Sub
```

**매개변수 및 실행 설명:**

- 작업은 로컬 인터페이스/버퍼입니다. 네트워크 메시지나 서버 확인이 없습니다.

---

[ru](API-UO-TextPrint) · [en](API-UO-TextPrint-en) · [uk](API-UO-TextPrint-uk) · [de](API-UO-TextPrint-de) · [fr](API-UO-TextPrint-fr) · [it](API-UO-TextPrint-it) · [es](API-UO-TextPrint-es) · [zh-tw](API-UO-TextPrint-zh-tw) · [ja](API-UO-TextPrint-ja) · [ko](API-UO-TextPrint-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
