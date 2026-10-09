# UO.MFGI

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

현재 검색 결과 목록을 인쇄합니다.

## 정확한 구문

```text
UO.MFGI() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- ExecuteLegacyManualAlias는 GetFoundItems를 읽고 각 serial의 형식을 0xXXXXXXXX로 지정하고 줄을 구분 기호 " | "로 연결합니다. 새로운 검색은 수행되지 않습니다. 빈 목록은 빈 문자열을 제공합니다.
- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteLegacyManualAlias

현재 검색 결과 목록을 인쇄합니다.

ExecuteLegacyManualAlias는 GetFoundItems를 읽고 각 serial의 형식을 0xXXXXXXXX로 지정하고 줄을 구분 기호 " | "로 연결합니다. 새로운 검색은 수행되지 않습니다. 빈 목록은 빈 문자열을 제공합니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

#### 2. GetFoundItems

ExecuteLegacyManualAlias는 GetFoundItems를 읽고 각 serial의 형식을 0xXXXXXXXX로 지정하고 줄을 구분 기호 " | "로 연결합니다. 새로운 검색은 수행되지 않습니다. 빈 목록은 빈 문자열을 제공합니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetFoundItems`.

지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 현재 검색 결과 목록을 인쇄합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 현재 검색 결과 목록을 인쇄합니다.

    # 현재 검색 결과 목록을 인쇄합니다.
    UO.MFGI()
End Sub
```

**매개변수 및 실행 설명:**

- 현재 검색 결과 목록을 인쇄합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 현재 검색 결과 목록을 인쇄합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # ExecuteLegacyManualAlias는 GetFoundItems를 읽고 각 serial를 0xXXXXXXXX로 형식화합니다.
    # 구분 기호 " | "를 사용하여 줄을 연결합니다. 새로운 검색은 수행되지 않습니다. 빈 목록은 비어 있음을 제공합니다.
    # 라인.

    # ExecuteLegacyManualAlias는 GetFoundItems를 읽고 각 serial의 형식을 0xXXXXXXXX로 지정하고 줄을 구분 기호 " | "로 연결합니다. 새로운 검색은 수행되지 않습니다. 빈 목록은 빈 문자열을 제공합니다.
    UO.FindType("0x0E21")
    UO.MFGI()
End Sub
```

**매개변수 및 실행 설명:**

- ExecuteLegacyManualAlias는 GetFoundItems를 읽고 각 serial의 형식을 0xXXXXXXXX로 지정하고 줄을 구분 기호 " | "로 연결합니다. 새로운 검색은 수행되지 않습니다. 빈 목록은 빈 문자열을 제공합니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 현재 검색 결과 목록을 인쇄합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 지정된 로컬 데이터만 수정하거나 표시합니다. 서버 확인은 이쪽으로부터
    # 팀이 없습니다.

    # 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.
    UO.MFGI()
    UO.Print(UO.GetArrayLength(UO.GetFoundItems()))
End Sub
```

**매개변수 및 실행 설명:**

- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

---

[ru](API-UO-MFGI) · [en](API-UO-MFGI-en) · [uk](API-UO-MFGI-uk) · [de](API-UO-MFGI-de) · [fr](API-UO-MFGI-fr) · [it](API-UO-MFGI-it) · [es](API-UO-MFGI-es) · [zh-tw](API-UO-MFGI-zh-tw) · [ja](API-UO-MFGI-ja) · [ko](API-UO-MFGI-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
