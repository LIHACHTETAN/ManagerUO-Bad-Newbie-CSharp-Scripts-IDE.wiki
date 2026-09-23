# UO.ProxyIP

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Proxy](UO-Topic-proxy)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

연결 전에 경로를 확인하도록 현재 프로필의 프록시 호스트를 읽습니다.

## 정확한 구문

```text
UO.ProxyIP() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

String: 설정된 프록시 IP 또는 DNS 호스트 이름입니다. 직접 연결은 빈 문자열입니다. DNS를 조회하지 않으며 게임 서버 주소도 아닙니다.

## 동작

- 인수가 없습니다. 오프라인에서도 해당 세션의 설정을 읽습니다. 프록시를 켜거나 끄거나 접촉하지 않고 재연결하거나 인증 정보를 노출하지 않습니다. 관리 프록시 없는 독립 Full은 직접 연결 값을 반환합니다. 연결 설정 변경은 프로필 수정 후 세션을 재시작해야 적용되며 로그인과 게임 통신이 같은 설정을 씁니다.

### 내부 함수: 호출부터 결과까지

인수가 없습니다. 오프라인에서도 해당 세션의 설정을 읽습니다. 프록시를 켜거나 끄거나 접촉하지 않고 재연결하거나 인증 정보를 노출하지 않습니다. 관리 프록시 없는 독립 Full은 직접 연결 값을 반환합니다. 연결 설정 변경은 프로필 수정 후 세션을 재시작해야 적용되며 로그인과 게임 통신이 같은 설정을 씁니다.

#### 1. ExecuteLegacyManualAlias

연결 전에 경로를 확인하도록 현재 프로필의 프록시 호스트를 읽습니다.

String: 설정된 프록시 IP 또는 DNS 호스트 이름입니다. 직접 연결은 빈 문자열입니다. DNS를 조회하지 않으며 게임 서버 주소도 아닙니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 함수 `ExecuteLegacyManualAlias`.

#### 2. ProxyAddress

인수가 없습니다. 오프라인에서도 해당 세션의 설정을 읽습니다. 프록시를 켜거나 끄거나 접촉하지 않고 재연결하거나 인증 정보를 노출하지 않습니다. 관리 프록시 없는 독립 Full은 직접 연결 값을 반환합니다. 연결 설정 변경은 프로필 수정 후 세션을 재시작해야 적용되며 로그인과 게임 통신이 같은 설정을 씁니다.

String: 설정된 프록시 IP 또는 DNS 호스트 이름입니다. 직접 연결은 빈 문자열입니다. DNS를 조회하지 않으며 게임 서버 주소도 아닙니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 함수 `ProxyAddress`.




## 예제

### UO.ProxyIP — 1

```vb
# UO.ProxyIP — 1
#
# 연결 전에 경로를 확인하도록 현재 프로필의 프록시 호스트를 읽습니다.
#
# String: 설정된 프록시 IP 또는 DNS 호스트 이름입니다. 직접 연결은 빈 문자열입니다. DNS를 조회하지 않으며 게임 서버 주소도 아닙니다.

SUB Main()
    # Main은 현재 설정을 반환합니다. proxy.example.invalid:1080이면 "proxy.example.invalid", 1080, UseProxy =
    # 1입니다. 직접 연결이면 "", 0, 0입니다. 예시 도메인은 실제 프록시가 아닌 자리표시자입니다.

    RETURN UO.ProxyIP()
END SUB
```

**매개변수 및 실행 설명:**

- Main은 현재 설정을 반환합니다. proxy.example.invalid:1080이면 "proxy.example.invalid", 1080, UseProxy = 1입니다. 직접 연결이면 "", 0, 0입니다. 예시 도메인은 실제 프록시가 아닌 자리표시자입니다.

### UO.ProxyIP — 2

```vb
# UO.ProxyIP — 2
#
# 연결 전에 경로를 확인하도록 현재 프로필의 프록시 호스트를 읽습니다.
#
# String: 설정된 프록시 IP 또는 DNS 호스트 이름입니다. 직접 연결은 빈 문자열입니다. DNS를 조회하지 않으며 게임 서버 주소도 아닙니다.

SUB Main()
    # 목록에는 정확히 일치해야 하는 허용 이름 두 개가 있습니다. UseProxy가 참일 때만 반복문이 검사해 일치하면 1, 아니면 0입니다. 이름을 바꾸어 쓰세요. 원격
    # 프록시 신원 검증은 아닙니다.

    DIM allowed[1]
    allowed[0] = "proxy.example.invalid"
    allowed[1] = "127.0.0.1"
    IF UO.UseProxy() THEN
        VAR index = 0
        WHILE index < GetArrayLength(allowed)
            IF UO.ProxyIP() = allowed[index] THEN
                RETURN 1
            END IF
            index = index + 1
        WEND
    END IF
    RETURN 0
END SUB
```

**매개변수 및 실행 설명:**

- 목록에는 정확히 일치해야 하는 허용 이름 두 개가 있습니다. UseProxy가 참일 때만 반복문이 검사해 일치하면 1, 아니면 0입니다. 이름을 바꾸어 쓰세요. 원격 프록시 신원 검증은 아닙니다.

### UO.ProxyIP — 3

```vb
# UO.ProxyIP — 3
#
# 연결 전에 경로를 확인하도록 현재 프로필의 프록시 호스트를 읽습니다.
#
# String: 설정된 프록시 IP 또는 DNS 호스트 이름입니다. 직접 연결은 빈 문자열입니다. DNS를 조회하지 않으며 게임 서버 주소도 아닙니다.

SUB Main()
    # RequireRoute는 address="proxy.example.invalid", port=1080을 받아 세 설정을 모두 확인한 뒤 UO.Connect를 호출합니다.
    # 다르면 연결하지 않고 0, 일치하면 연결을 요청하고 1입니다. 로그인 성공을 뜻하지 않으므로 자리표시자를 바꾸고 UO.Connected를 따로 확인하세요.

    RETURN RequireRoute("proxy.example.invalid",1080)
END SUB

SUB RequireRoute(address,port)
    IF NOT UO.UseProxy() THEN
        RETURN 0
    END IF
    IF UO.ProxyIP() <> address OR UO.ProxyPort() <> port THEN
        RETURN 0
    END IF
    UO.Connect()
    RETURN 1
END SUB
```

**매개변수 및 실행 설명:**

- RequireRoute는 address="proxy.example.invalid", port=1080을 받아 세 설정을 모두 확인한 뒤 UO.Connect를 호출합니다. 다르면 연결하지 않고 0, 일치하면 연결을 요청하고 1입니다. 로그인 성공을 뜻하지 않으므로 자리표시자를 바꾸고 UO.Connected를 따로 확인하세요.

[Русский](API-UO-ProxyIP) · [English](API-UO-ProxyIP-en) · [Українська](API-UO-ProxyIP-uk) · [Français](API-UO-ProxyIP-fr) · [Deutsch](API-UO-ProxyIP-de) · [Italiano](API-UO-ProxyIP-it) · [Español](API-UO-ProxyIP-es) · [繁體中文](API-UO-ProxyIP-zh-tw) · [日本語](API-UO-ProxyIP-ja) · [한국어](API-UO-ProxyIP-ko)
