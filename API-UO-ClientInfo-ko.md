# UO.ClientInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

실행 중인 클라이언트에 대한 간략한 정보를 읽습니다.

## 정확한 구문

```text
UO.ClientInfo() -> Array
```

## 매개변수

매개변수가 없습니다.

## 반환값

세 개의 String 중 Array: [0] - 제품 이름, [1] - 실행 중인 클라이언트 버전, [2] - 클라이언트 디렉터리. 인덱스는 0로 시작합니다. 이것은 JSON 문자열이나 사전이 아닙니다.

## 동작

- RuntimeProductName, RuntimeProductVersion 및 ClientPath에서 데이터를 읽습니다. 이 명령은 아무것도 변경하지 않으며 서버에 아무것도 보내지 않습니다.
- 일반 도우미 함수에서 색인을 생성하기 전에 GetArrayLength를 사용하세요. 클라이언트 정보를 캐릭터 능력치나 서버 버전과 혼동하지 마세요.
- 현재 클라이언트 ClassicUO에 대한 정보를 읽습니다.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

bridge의 세 가지 속성을 지정된 순서대로 읽습니다.

세 개의 문자열 InjectionValue로 구성된 새로운 배열을 만듭니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

이 기능은 설치된 플러그인, 컴퓨터 하드웨어 또는 사용 가능한 스크립트를 나열하지 않습니다.


## 예제

### 세 필드 모두 읽기

```vb
# 세 필드 모두 읽기
#
# 실행 중인 클라이언트에 대한 간략한 정보를 읽습니다.
#
# 세 개의 String 중 Array: [0] - 제품 이름, [1] - 실행 중인 클라이언트 버전, [2] - 클라이언트 디렉터리. 인덱스는 0로 시작합니다. 이것은
# JSON 문자열이나 사전이 아닙니다.

SUB Main()
    # 0 - 제품, 1 - 버전, 2 - 카탈로그. 버전 값은 시작 시 가져옵니다. 이 예에서는 수정되지 않았습니다.

    # 0 - 제품, 1 - 버전, 2 - 카탈로그. 버전 값은 시작 시 가져옵니다. 이 예에서는 수정되지 않았습니다.
    VAR info = UO.ClientInfo()
    UO.Print("Product: " + info[0])
    UO.Print("Client version: " + info[1])
    UO.Print("Client folder: " + info[2])
END SUB
```

**매개변수 및 실행 설명:**

- 0 - 제품, 1 - 버전, 2 - 카탈로그. 버전 값은 시작 시 가져옵니다. 이 예에서는 수정되지 않았습니다.

### 배열을 통한 루프

```vb
# 배열을 통한 루프
#
# 실행 중인 클라이언트에 대한 간략한 정보를 읽습니다.
#
# 세 개의 String 중 Array: [0] - 제품 이름, [1] - 실행 중인 클라이언트 버전, [2] - 클라이언트 디렉터리. 인덱스는 0로 시작합니다. 이것은
# JSON 문자열이나 사전이 아닙니다.

SUB Main()
    # GetArrayLength는 필드 수를 반환합니다. 마지막 유효한 인덱스는 길이에서 1를 뺀 값과 같습니다.

    # GetArrayLength는 필드 수를 반환합니다. 마지막 유효한 인덱스는 길이에서 1를 뺀 값과 같습니다.
    VAR info = UO.ClientInfo()
    VAR i = 0
    WHILE i < GetArrayLength(info)
        UO.Print(CStr(i) + ": " + info[i])
        i = i + 1
    WEND
END SUB
```

**매개변수 및 실행 설명:**

- GetArrayLength는 필드 수를 반환합니다. 마지막 유효한 인덱스는 길이에서 1를 뺀 값과 같습니다.

### 클라이언트 서명 획득의 모든 기능

```vb
# 클라이언트 서명 획득의 모든 기능
#
# 실행 중인 클라이언트에 대한 간략한 정보를 읽습니다.
#
# 세 개의 String 중 Array: [0] - 제품 이름, [1] - 실행 중인 클라이언트 버전, [2] - 클라이언트 디렉터리. 인덱스는 0로 시작합니다. 이것은
# JSON 문자열이나 사전이 아닙니다.

SUB Main()
    # ClientCaption는 제목 및 버전 문자열을 반환합니다. 원래 배열은 변경되지 않습니다.

    # ClientCaption는 제목 및 버전 문자열을 반환합니다. 원래 배열은 변경되지 않습니다.
    UO.Print(ClientCaption())
END SUB

FUNCTION ClientCaption()
    VAR info = UO.ClientInfo()
    IF GetArrayLength(info) < 2 THEN
        RETURN "Client information unavailable"
    END IF
    RETURN info[0] + " / " + info[1]
END FUNCTION
```

**매개변수 및 실행 설명:**

- ClientCaption는 제목 및 버전 문자열을 반환합니다. 원래 배열은 변경되지 않습니다.

---

[ru](API-UO-ClientInfo) · [en](API-UO-ClientInfo-en) · [uk](API-UO-ClientInfo-uk) · [de](API-UO-ClientInfo-de) · [fr](API-UO-ClientInfo-fr) · [it](API-UO-ClientInfo-it) · [es](API-UO-ClientInfo-es) · [zh-tw](API-UO-ClientInfo-zh-tw) · [ja](API-UO-ClientInfo-ja) · [ko](API-UO-ClientInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
