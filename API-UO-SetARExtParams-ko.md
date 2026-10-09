# UO.SetARExtParams

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

같은 계정으로 다음 로그인에 사용할 서버 목록 항목과 캐릭터를 지정합니다.

## 정확한 구문

```text
UO.SetARExtParams() -> Unit
UO.SetARExtParams(ShardName:Any) -> Unit
UO.SetARExtParams(ShardName:Any, CharName:Any) -> Unit
UO.SetARExtParams(ShardName:Any, CharName:Any, UseAtEveryConnect:Any) -> Unit
```

## 매개변수

- `ShardName` — 선택적인 서버 표시 이름이며 IP나 포트가 아닙니다. 비어 있거나 생략하면 현재 ShardName을 쓰고 앞뒤 공백은 제거합니다.
- `CharName` — 선택적인 기존 캐릭터 이름입니다. 비어 있거나 생략하면 알려진 self 이름을 씁니다. 슬롯 번호나 serial이 아니며 비어 있지 않은 이름이 프로필 슬롯보다 우선합니다.
- `UseAtEveryConnect` — 선택적 플래그: 기본 FALSE/0은 한 번의 성공한 로그인, TRUE/1 또는 다른 0이 아닌 정수는 이 세션의 다음 로그인에도 선택을 유지합니다.

## 반환값

Unit: 반환값이 없습니다. 다음 로그인을 설정할 뿐 접속 성공이나 캐릭터 존재를 확인하지 않습니다.

## 동작

- 관리자의 일회성 선택은 네트워크 시도 실패에도 유지되며 월드 진입 성공 후에만 소모됩니다. 다음에는 프로필 설정을 사용합니다. 지속 선택은 변경하거나 세션 소유자가 종료될 때까지 유효하고 프로필 파일을 변경하지 않습니다. 로그인 중 새로 설정한 선택은 다음 로그인을 위해 보존됩니다.
- 독립 그래픽 클라이언트는 서버를 LastServerName에 저장하고 캐릭터는 LastCharacterManager로 처리합니다. 성공한 로그인은 마지막 캐릭터도 기억하므로 일회성이 이전 캐릭터로 자동 복귀한다는 뜻은 아닙니다. 지속 override는 현재 프로세스에서 유효합니다.
- 자동 재접속을 켜거나 연결을 끊지 않습니다. SetARStatus, Connect, Disconnect는 별도 호출입니다. 이름은 서버 목록에 있어야 하며 대소문자를 구분하지 않습니다. 관리자에서 캐릭터 자동 진입을 끄면 수동 선택이 필요합니다. 오프라인에서는 self가 불명확할 수 있으므로 이름을 지정하세요. 계정, 암호, IP, 포트, Encryption은 바뀌지 않으며 현재 이름을 알 수 없는 빈 값으로 이전 선택을 지우지 않습니다.

### 내부 함수: 호출부터 결과까지

같은 계정으로 다음 로그인에 사용할 서버 목록 항목과 캐릭터를 지정합니다.

#### 1. ExecuteClientApiCompatibility

선택적인 서버 표시 이름이며 IP나 포트가 아닙니다. 비어 있거나 생략하면 현재 ShardName을 쓰고 앞뒤 공백은 제거합니다. 선택적인 기존 캐릭터 이름입니다. 비어 있거나 생략하면 알려진 self 이름을 씁니다. 슬롯 번호나 serial이 아니며 비어 있지 않은 이름이 프로필 슬롯보다 우선합니다. 선택적 플래그: 기본 FALSE/0은 한 번의 성공한 로그인, TRUE/1 또는 다른 0이 아닌 정수는 이 세션의 다음 로그인에도 선택을 유지합니다.

Unit: 반환값이 없습니다. 다음 로그인을 설정할 뿐 접속 성공이나 캐릭터 존재를 확인하지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 함수 `ExecuteClientApiCompatibility`.

#### 2. SetReconnectSelection

관리자의 일회성 선택은 네트워크 시도 실패에도 유지되며 월드 진입 성공 후에만 소모됩니다. 다음에는 프로필 설정을 사용합니다. 지속 선택은 변경하거나 세션 소유자가 종료될 때까지 유효하고 프로필 파일을 변경하지 않습니다. 로그인 중 새로 설정한 선택은 다음 로그인을 위해 보존됩니다. 독립 그래픽 클라이언트는 서버를 LastServerName에 저장하고 캐릭터는 LastCharacterManager로 처리합니다. 성공한 로그인은 마지막 캐릭터도 기억하므로 일회성이 이전 캐릭터로 자동 복귀한다는 뜻은 아닙니다. 지속 override는 현재 프로세스에서 유효합니다.

자동 재접속을 켜거나 연결을 끊지 않습니다. SetARStatus, Connect, Disconnect는 별도 호출입니다. 이름은 서버 목록에 있어야 하며 대소문자를 구분하지 않습니다. 관리자에서 캐릭터 자동 진입을 끄면 수동 선택이 필요합니다. 오프라인에서는 self가 불명확할 수 있으므로 이름을 지정하세요. 계정, 암호, IP, 포트, Encryption은 바뀌지 않으며 현재 이름을 알 수 없는 빈 값으로 이전 선택을 지우지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 함수 `SetReconnectSelection`.

#### 3. BeginAttempt

관리자의 일회성 선택은 네트워크 시도 실패에도 유지되며 월드 진입 성공 후에만 소모됩니다. 다음에는 프로필 설정을 사용합니다. 지속 선택은 변경하거나 세션 소유자가 종료될 때까지 유효하고 프로필 파일을 변경하지 않습니다. 로그인 중 새로 설정한 선택은 다음 로그인을 위해 보존됩니다.

선택적인 기존 캐릭터 이름입니다. 비어 있거나 생략하면 알려진 self 이름을 씁니다. 슬롯 번호나 serial이 아니며 비어 있지 않은 이름이 프로필 슬롯보다 우선합니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Sessions/SessionReconnectSelection.cs`; 함수 `BeginAttempt`.

#### 4. CompleteLogin

관리자의 일회성 선택은 네트워크 시도 실패에도 유지되며 월드 진입 성공 후에만 소모됩니다. 다음에는 프로필 설정을 사용합니다. 지속 선택은 변경하거나 세션 소유자가 종료될 때까지 유효하고 프로필 파일을 변경하지 않습니다. 로그인 중 새로 설정한 선택은 다음 로그인을 위해 보존됩니다.

Unit: 반환값이 없습니다. 다음 로그인을 설정할 뿐 접속 성공이나 캐릭터 존재를 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Sessions/SessionReconnectSelection.cs`; 함수 `CompleteLogin`.

자동 재접속을 켜거나 연결을 끊지 않습니다. SetARStatus, Connect, Disconnect는 별도 호출입니다. 이름은 서버 목록에 있어야 하며 대소문자를 구분하지 않습니다. 관리자에서 캐릭터 자동 진입을 끄면 수동 선택이 필요합니다. 오프라인에서는 self가 불명확할 수 있으므로 이름을 지정하세요. 계정, 암호, IP, 포트, Encryption은 바뀌지 않으며 현재 이름을 알 수 없는 빈 값으로 이전 선택을 지우지 않습니다.


## 예제

### SetARExtParams — 1

```vb
# SetARExtParams — 1
#
# 같은 계정으로 다음 로그인에 사용할 서버 목록 항목과 캐릭터를 지정합니다.
#
# Unit: 반환값이 없습니다. 다음 로그인을 설정할 뿐 접속 성공이나 캐릭터 존재를 확인하지 않습니다.

SUB Main()
    # 예제 1은 온라인에서만 실행합니다. 빈 문자열은 현재 이름, TRUE는 유지, SetARStatus(TRUE)는 자동 재접속 활성화입니다. 즉시 재접속하지는 않습니다.

    If Not UO.Connected() Then
        Return
    End If
    UO.SetARExtParams("", "", TRUE)
    UO.SetARStatus(TRUE)
END SUB
```

**매개변수 및 실행 설명:**

- 예제 1은 온라인에서만 실행합니다. 빈 문자열은 현재 이름, TRUE는 유지, SetARStatus(TRUE)는 자동 재접속 활성화입니다. 즉시 재접속하지는 않습니다.

### SetARExtParams — 2

```vb
# SetARExtParams — 2
#
# 같은 계정으로 다음 로그인에 사용할 서버 목록 항목과 캐릭터를 지정합니다.
#
# Unit: 반환값이 없습니다. 다음 로그인을 설정할 뿐 접속 성공이나 캐릭터 존재를 확인하지 않습니다.

SUB Main()
    # 예제 2는 실제 GetCharsListForShard에서 Example Character를 찾습니다. 인덱스는 0부터, LCase는 대소문자 차이를 없앱니다.
    # FALSE는 한 번의 성공한 로그인이며 이후 자동 재접속을 켜고 Disconnect를 호출합니다. 이름을 바꾸세요. 없으면 연결을 유지합니다. 자동 일시정지는 재접속까지
    # RETURN을 늦출 수 있습니다.

    If Not UO.Connected() Then
        Return
    End If
    Dim wanted = "Example Character"
    Dim names = UO.GetCharsListForShard()
    Dim i = 0
    While i < GetArrayLength(names)
        If LCase(names[i]) = LCase(wanted) Then
            UO.SetARExtParams("", names[i], FALSE)
            UO.SetARStatus(TRUE)
            UO.Disconnect()
            Return
        End If
        i += 1
    Wend
END SUB
```

**매개변수 및 실행 설명:**

- 예제 2는 실제 GetCharsListForShard에서 Example Character를 찾습니다. 인덱스는 0부터, LCase는 대소문자 차이를 없앱니다. FALSE는 한 번의 성공한 로그인이며 이후 자동 재접속을 켜고 Disconnect를 호출합니다. 이름을 바꾸세요. 없으면 연결을 유지합니다. 자동 일시정지는 재접속까지 RETURN을 늦출 수 있습니다.

### SetARExtParams — 3

```vb
# SetARExtParams — 3
#
# 같은 계정으로 다음 로그인에 사용할 서버 목록 항목과 캐릭터를 지정합니다.
#
# Unit: 반환값이 없습니다. 다음 로그인을 설정할 뿐 접속 성공이나 캐릭터 존재를 확인하지 않습니다.

SUB Main()
    # 예제 3은 실행 중인 오프라인 스크립트용입니다. Example Shard와 Example Character를 바꾸세요. TRUE는 선택 유지,
    # SetARStatus(FALSE)는 자동 재시도 해제이며 Connect는 저장된 계정 정보로 한 번 로그인 요청을 합니다. 월드 준비를 기다리지 않습니다. 자동 일시정지
    # 중인 스크립트는 먼저 재개해야 합니다.

    If UO.Connected() Then
        Return
    End If
    UO.SetARExtParams("Example Shard", "Example Character", TRUE)
    UO.SetARStatus(FALSE)
    UO.Connect()
END SUB
```

**매개변수 및 실행 설명:**

- 예제 3은 실행 중인 오프라인 스크립트용입니다. Example Shard와 Example Character를 바꾸세요. TRUE는 선택 유지, SetARStatus(FALSE)는 자동 재시도 해제이며 Connect는 저장된 계정 정보로 한 번 로그인 요청을 합니다. 월드 준비를 기다리지 않습니다. 자동 일시정지 중인 스크립트는 먼저 재개해야 합니다.

---

[ru](API-UO-SetARExtParams) · [en](API-UO-SetARExtParams-en) · [uk](API-UO-SetARExtParams-uk) · [de](API-UO-SetARExtParams-de) · [fr](API-UO-SetARExtParams-fr) · [it](API-UO-SetARExtParams-it) · [es](API-UO-SetARExtParams-es) · [zh-tw](API-UO-SetARExtParams-zh-tw) · [ja](API-UO-SetARExtParams-ja) · [ko](API-UO-SetARExtParams-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
