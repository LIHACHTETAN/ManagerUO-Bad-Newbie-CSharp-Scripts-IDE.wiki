# UO.TextClear

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

로컬 텍스트 창의 버퍼를 지웁니다.

## 정확한 구문

```text
UO.TextClear() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- _textWindow를 청소합니다. 창이 열려 있으면 빈 목록으로 다시 표시합니다. 닫힌 창은 닫힌 상태로 유지됩니다. 클라이언트 로그는 지워지지 않습니다.
- 작업은 로컬 인터페이스/버퍼입니다. 네트워크 메시지나 서버 확인이 없습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. TextClear

로컬 텍스트 창의 버퍼를 지웁니다.

_textWindow를 청소합니다. 창이 열려 있으면 빈 목록으로 다시 표시합니다. 닫힌 창은 닫힌 상태로 유지됩니다. 클라이언트 로그는 지워지지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `TextClear`.

#### 2. TextClear

_textWindow를 청소합니다. 창이 열려 있으면 빈 목록으로 다시 표시합니다. 닫힌 창은 닫힌 상태로 유지됩니다. 클라이언트 로그는 지워지지 않습니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `TextClear`.

작업은 로컬 인터페이스/버퍼입니다. 네트워크 메시지나 서버 확인이 없습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 로컬 텍스트 창의 버퍼를 지웁니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 로컬 텍스트 창의 버퍼를 지웁니다.

    # 로컬 텍스트 창의 버퍼를 지웁니다.
    UO.TextClear()
End Sub
```

**매개변수 및 실행 설명:**

- 로컬 텍스트 창의 버퍼를 지웁니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 로컬 텍스트 창의 버퍼를 지웁니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # _textWindow를 청소합니다. 창이 열려 있으면 빈 목록으로 다시 표시합니다. 휴무
    # 창문은 계속 닫혀있습니다. 클라이언트 로그는 지워지지 않습니다.

    # _textWindow를 청소합니다. 창이 열려 있으면 빈 목록으로 다시 표시합니다. 닫힌 창은 닫힌 상태로 유지됩니다. 클라이언트 로그는 지워지지 않습니다.
    UO.TextPrint("Old line")
    UO.TextClear()
End Sub
```

**매개변수 및 실행 설명:**

- _textWindow를 청소합니다. 창이 열려 있으면 빈 목록으로 다시 표시합니다. 닫힌 창은 닫힌 상태로 유지됩니다. 클라이언트 로그는 지워지지 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 로컬 텍스트 창의 버퍼를 지웁니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 작업은 로컬 인터페이스/버퍼입니다. 네트워크 메시지 및 서버
    # 확인이 없습니다.

    # 작업은 로컬 인터페이스/버퍼입니다. 네트워크 메시지나 서버 확인이 없습니다.
    UO.TextClose()
    UO.TextClear()
    UO.TextOpen()
End Sub
```

**매개변수 및 실행 설명:**

- 작업은 로컬 인터페이스/버퍼입니다. 네트워크 메시지나 서버 확인이 없습니다.

---

[ru](API-UO-TextClear) · [en](API-UO-TextClear-en) · [uk](API-UO-TextClear-uk) · [de](API-UO-TextClear-de) · [fr](API-UO-TextClear-fr) · [it](API-UO-TextClear-it) · [es](API-UO-TextClear-es) · [zh-tw](API-UO-TextClear-zh-tw) · [ja](API-UO-TextClear-ja) · [ko](API-UO-TextClear-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
