# UO.SetARStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

자동 재연결을 활성화하거나 비활성화합니다.

## 정확한 구문

```text
UO.SetARStatus(Value:Any) -> Unit
```

## 매개변수

- `Value` — 0가 꺼집니다. 0이 아닌 모든 정수가 포함됩니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- Bridge.SetAutoReconnect는 자동 재연결 설정을 변경합니다. 값은 enabled != 0로 해석됩니다. 서버에 즉시 로그인/로그아웃되지 않습니다.
- 클라이언트 설정을 변경합니다. 이 값은 연결 테스트의 결과가 아니며 서버의 처리를 확인하지 않습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

자동 재연결을 활성화하거나 비활성화합니다.

Bridge.SetAutoReconnect는 자동 재연결 설정을 변경합니다. 값은 enabled != 0로 해석됩니다. 서버에 즉시 로그인/로그아웃되지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. SetAutoReconnect

Bridge.SetAutoReconnect는 자동 재연결 설정을 변경합니다. 값은 enabled != 0로 해석됩니다. 서버에 즉시 로그인/로그아웃되지 않습니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `SetAutoReconnect`.

클라이언트 설정을 변경합니다. 이 값은 연결 테스트의 결과가 아니며 서버의 처리를 확인하지 않습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 자동 재연결을 활성화하거나 비활성화합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 자동 재연결을 활성화하거나 비활성화합니다.

    # 자동 재연결을 활성화하거나 비활성화합니다.
    UO.SetARStatus(1)
End Sub
```

**매개변수 및 실행 설명:**

- 자동 재연결을 활성화하거나 비활성화합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 자동 재연결을 활성화하거나 비활성화합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Bridge.SetAutoReconnect는 자동 재연결 설정을 변경합니다. 뜻이 해석됩니다
    # enabled != 0로; 서버에 즉시 로그인/로그아웃되지 않습니다.

    # Bridge.SetAutoReconnect는 자동 재연결 설정을 변경합니다. 값은 enabled != 0로 해석됩니다. 서버에 즉시 로그인/로그아웃되지 않습니다.
    UO.SetARStatus(0)
End Sub
```

**매개변수 및 실행 설명:**

- Bridge.SetAutoReconnect는 자동 재연결 설정을 변경합니다. 값은 enabled != 0로 해석됩니다. 서버에 즉시 로그인/로그아웃되지 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 자동 재연결을 활성화하거나 비활성화합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 클라이언트 설정을 변경합니다. 값은 연결 테스트의 결과가 아니며
    # 서버의 처리를 확인합니다.

    # 클라이언트 설정을 변경합니다. 이 값은 연결 테스트의 결과가 아니며 서버의 처리를 확인하지 않습니다.
    ApplyMode(1)
End Sub

Sub ApplyMode(mode)
    # mode는 별도의 인수로 전달됩니다.
    UO.SetARStatus(mode)
End Sub
```

**매개변수 및 실행 설명:**

- 클라이언트 설정을 변경합니다. 이 값은 연결 테스트의 결과가 아니며 서버의 처리를 확인하지 않습니다.

---

[ru](API-UO-SetARStatus) · [en](API-UO-SetARStatus-en) · [uk](API-UO-SetARStatus-uk) · [de](API-UO-SetARStatus-de) · [fr](API-UO-SetARStatus-fr) · [it](API-UO-SetARStatus-it) · [es](API-UO-SetARStatus-es) · [zh-tw](API-UO-SetARStatus-zh-tw) · [ja](API-UO-SetARStatus-ja) · [ko](API-UO-SetARStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
