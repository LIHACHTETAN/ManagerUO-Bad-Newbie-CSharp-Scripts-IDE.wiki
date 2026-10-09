# UO.Shop

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

지역 무역 라인 목록을 인쇄합니다.

## 정확한 구문

```text
UO.Shop() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- ExecuteLegacyManualAlias는 bridge.GetShopList를 읽고 " | "를 통해 SystemMessage에 대해 줄을 연결합니다. 판매자 메뉴가 열리지 않으며, 매수/매도가 이루어지지 않습니다.
- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteLegacyManualAlias

지역 무역 라인 목록을 인쇄합니다.

ExecuteLegacyManualAlias는 bridge.GetShopList를 읽고 " | "를 통해 SystemMessage에 대해 줄을 연결합니다. 판매자 메뉴가 열리지 않으며, 매수/매도가 이루어지지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

#### 2. GetShopList

ExecuteLegacyManualAlias는 bridge.GetShopList를 읽고 " | "를 통해 SystemMessage에 대해 줄을 연결합니다. 판매자 메뉴가 열리지 않으며, 매수/매도가 이루어지지 않습니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetShopList`.

지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 지역 무역 라인 목록을 인쇄합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 지역 무역 라인 목록을 인쇄합니다.

    # 지역 무역 라인 목록을 인쇄합니다.
    UO.Shop()
End Sub
```

**매개변수 및 실행 설명:**

- 지역 무역 라인 목록을 인쇄합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 지역 무역 라인 목록을 인쇄합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # ExecuteLegacyManualAlias는 bridge.GetShopList를 읽고 " | "를 통해 행을 연결합니다.
    # SystemMessage. 판매자 메뉴가 열리지 않으며, 매수/매도가 이루어지지 않습니다.

    # ExecuteLegacyManualAlias는 bridge.GetShopList를 읽고 " | "를 통해 SystemMessage에 대해 줄을 연결합니다. 판매자 메뉴가 열리지 않으며, 매수/매도가 이루어지지 않습니다.
    UO.Shop()
    UO.Print(UO.GetArrayLength(UO.GetShopList()))
End Sub
```

**매개변수 및 실행 설명:**

- ExecuteLegacyManualAlias는 bridge.GetShopList를 읽고 " | "를 통해 SystemMessage에 대해 줄을 연결합니다. 판매자 메뉴가 열리지 않으며, 매수/매도가 이루어지지 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 지역 무역 라인 목록을 인쇄합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 지정된 로컬 데이터만 수정하거나 표시합니다. 서버 확인은 이쪽으로부터
    # 팀이 없습니다.

    # 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.
    UO.Shop()
    UO.TextOpen()
    UO.TextPrint("Shop list was printed in the journal")
End Sub
```

**매개변수 및 실행 설명:**

- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

---

[ru](API-UO-Shop) · [en](API-UO-Shop-en) · [uk](API-UO-Shop-uk) · [de](API-UO-Shop-de) · [fr](API-UO-Shop-fr) · [it](API-UO-Shop-it) · [es](API-UO-Shop-es) · [zh-tw](API-UO-Shop-zh-tw) · [ja](API-UO-Shop-ja) · [ko](API-UO-Shop-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
