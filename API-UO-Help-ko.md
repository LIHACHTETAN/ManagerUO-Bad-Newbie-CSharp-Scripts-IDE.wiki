# UO.Help

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

Basic IDE에 대한 로컬 힌트를 표시합니다.

## 정확한 구문

```text
UO.Help() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- ExecuteLegacyManualAlias는 UO.*, 구성된 채팅 접두사 및 Options > Basic IDE > Manual에 대한 줄을 SystemMessage를 통해 인쇄합니다. 도움 요청은 서버로 전송되지 않습니다.
- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteLegacyManualAlias

Basic IDE에 대한 로컬 힌트를 표시합니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# Basic IDE에 대한 로컬 힌트를 표시합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Basic IDE에 대한 로컬 힌트를 표시합니다.

    # Basic IDE에 대한 로컬 힌트를 표시합니다.
    UO.Help()
End Sub
```

**매개변수 및 실행 설명:**

- Basic IDE에 대한 로컬 힌트를 표시합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# Basic IDE에 대한 로컬 힌트를 표시합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # ExecuteLegacyManualAlias는 UO.*, 구성된 채팅 접두사 및 Options > Basic에 대한 줄을 인쇄합니다.
    # IDE > SystemMessage를 통한 Manual. 도움 요청은 서버로 전송되지 않습니다.

    # ExecuteLegacyManualAlias는 UO.*, 구성된 채팅 접두사 및 Options > Basic IDE > Manual에 대한 줄을 SystemMessage를 통해 인쇄합니다. 도움 요청은 서버로 전송되지 않습니다.
    UO.Help()
    UO.OpenIDE()
End Sub
```

**매개변수 및 실행 설명:**

- ExecuteLegacyManualAlias는 UO.*, 구성된 채팅 접두사 및 Options > Basic IDE > Manual에 대한 줄을 SystemMessage를 통해 인쇄합니다. 도움 요청은 서버로 전송되지 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# Basic IDE에 대한 로컬 힌트를 표시합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 지정된 로컬 데이터만 수정하거나 표시합니다. 서버 확인은 이쪽으로부터
    # 팀이 없습니다.

    # 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.
    UO.Help()
    UO.Print("Options > Basic IDE > Manual")
End Sub
```

**매개변수 및 실행 설명:**

- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

---

[ru](API-UO-Help) · [en](API-UO-Help-en) · [uk](API-UO-Help-uk) · [de](API-UO-Help-de) · [fr](API-UO-Help-fr) · [it](API-UO-Help-it) · [es](API-UO-Help-es) · [zh-tw](API-UO-Help-zh-tw) · [ja](API-UO-Help-ja) · [ko](API-UO-Help-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
