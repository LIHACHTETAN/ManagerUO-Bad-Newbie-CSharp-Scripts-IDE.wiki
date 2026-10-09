# UO.GameServerIPString

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

클라이언트의 전역 설정에서 구성된 서버 주소를 읽습니다.

## 정확한 구문

```text
UO.GameServerIPString() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

String - Settings.GlobalSettings.IP 또는 값이 없는 경우 빈 문자열입니다.

## 동작

- 현재 bridge의 GameServerAddress는 전역 설정 IP를 읽습니다. 이는 DNS/네트워크 요청이 아니며 실제 peer의 주소를 확인하는 것도 아닙니다. 관리자 세션은 자체 연결 매개변수를 가질 수 있습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

클라이언트의 전역 설정에서 구성된 서버 주소를 읽습니다. 현재 bridge의 GameServerAddress는 전역 설정 IP를 읽습니다. 이는 DNS/네트워크 요청이 아니며 실제 peer의 주소를 확인하는 것도 아닙니다. 관리자 세션은 자체 연결 매개변수를 가질 수 있습니다.

```csharp
case "gameserveripstring": return new InjectionValue(bridge.GameServerAddress);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

외부 명령의 결과: String - Settings.GlobalSettings.IP 또는 값이 없는 경우 빈 문자열.


## 예제

### 주소 읽기

```vb
# 주소 읽기
#
# 클라이언트의 전역 설정에서 구성된 서버 주소를 읽습니다.
#
# String - Settings.GlobalSettings.IP 또는 값이 없는 경우 빈 문자열입니다.

SUB Main()
    # 현재 전역 설정 IP를 반환합니다.

    # 현재 전역 설정 IP를 반환합니다.
    VAR address = UO.GameServerIPString()
    UO.Print(address)
END SUB
```

**매개변수 및 실행 설명:**

- 현재 전역 설정 IP를 반환합니다.

### 빈 주소 확인

```vb
# 빈 주소 확인
#
# 클라이언트의 전역 설정에서 구성된 서버 주소를 읽습니다.
#
# String - Settings.GlobalSettings.IP 또는 값이 없는 경우 빈 문자열입니다.

SUB Main()
    # 공백 값은 구성이 없음을 나타내며 측정된 네트워크 오류가 아님을 나타냅니다.

    # 공백 값은 구성이 없음을 나타내며 측정된 네트워크 오류가 아님을 나타냅니다.
    VAR address = UO.GameServerIPString()
    IF Len(address) = 0 THEN
        UO.Print('no configured address')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 공백 값은 구성이 없음을 나타내며 측정된 네트워크 오류가 아님을 나타냅니다.

### 사진 저장

```vb
# 사진 저장
#
# 클라이언트의 전역 설정에서 구성된 서버 주소를 읽습니다.
#
# String - Settings.GlobalSettings.IP 또는 값이 없는 경우 빈 문자열입니다.

SUB Main()
    # 변수는 첫 번째 호출에서 얻은 문자열을 저장합니다.

    # 변수는 첫 번째 호출에서 얻은 문자열을 저장합니다.
    VAR address = UO.GameServerIPString()
    WAIT(100)
    UO.Print(address)
END SUB
```

**매개변수 및 실행 설명:**

- 변수는 첫 번째 호출에서 얻은 문자열을 저장합니다.

---

[ru](API-UO-GameServerIPString) · [en](API-UO-GameServerIPString-en) · [uk](API-UO-GameServerIPString-uk) · [de](API-UO-GameServerIPString-de) · [fr](API-UO-GameServerIPString-fr) · [it](API-UO-GameServerIPString-it) · [es](API-UO-GameServerIPString-es) · [zh-tw](API-UO-GameServerIPString-zh-tw) · [ja](API-UO-GameServerIPString-ja) · [ko](API-UO-GameServerIPString-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
