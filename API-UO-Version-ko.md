# UO.Version

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

제품 이름과 버전 runtime를 인쇄합니다.

## 정확한 구문

```text
UO.Version() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- ExecuteLegacyManualAlias는 SystemMessage를 통해 bridge.RuntimeProductName 및 bridge.RuntimeProductVersion를 출력합니다. 이는 반환된 버전 번호가 아닌 로그 문자열입니다.
- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteLegacyManualAlias

제품 이름과 버전 runtime를 인쇄합니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 제품 이름과 버전 runtime를 인쇄합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 제품 이름과 버전 runtime를 인쇄합니다.

    # 제품 이름과 버전 runtime를 인쇄합니다.
    UO.Version()
End Sub
```

**매개변수 및 실행 설명:**

- 제품 이름과 버전 runtime를 인쇄합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 제품 이름과 버전 runtime를 인쇄합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # ExecuteLegacyManualAlias는 bridge.RuntimeProductName 및 bridge.RuntimeProductVersion를 출력합니다.
    # SystemMessage를 통해. 이는 반환된 버전 번호가 아닌 로그 문자열입니다.

    # ExecuteLegacyManualAlias는 SystemMessage를 통해 bridge.RuntimeProductName 및 bridge.RuntimeProductVersion를 출력합니다. 이는 반환된 버전 번호가 아닌 로그 문자열입니다.
    UO.Version()
    UO.Help()
End Sub
```

**매개변수 및 실행 설명:**

- ExecuteLegacyManualAlias는 SystemMessage를 통해 bridge.RuntimeProductName 및 bridge.RuntimeProductVersion를 출력합니다. 이는 반환된 버전 번호가 아닌 로그 문자열입니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 제품 이름과 버전 runtime를 인쇄합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 지정된 로컬 데이터만 수정하거나 표시합니다. 서버 확인은 이쪽으로부터
    # 팀이 없습니다.

    # 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.
    UO.Version()
    UO.Print(UO.GetUserCodepage())
End Sub
```

**매개변수 및 실행 설명:**

- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

---

[ru](API-UO-Version) · [en](API-UO-Version-en) · [uk](API-UO-Version-uk) · [de](API-UO-Version-de) · [fr](API-UO-Version-fr) · [it](API-UO-Version-it) · [es](API-UO-Version-es) · [zh-tw](API-UO-Version-zh-tw) · [ja](API-UO-Version-ja) · [ko](API-UO-Version-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
