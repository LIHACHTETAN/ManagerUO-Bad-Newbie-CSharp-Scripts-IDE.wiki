# UO.Resend

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

세계를 다시 동기화하라는 요청을 보냅니다.

## 정확한 구문

```text
UO.Resend() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- Resync는 게임 스트림에서 NetClient.Socket.Send_Resync를 보냅니다. 이는 재연결이나 데이터 수신 확인이 아닌 업데이트 요청입니다.
- 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

세계를 다시 동기화하라는 요청을 보냅니다.

Resync는 게임 스트림에서 NetClient.Socket.Send_Resync를 보냅니다. 이는 재연결이나 데이터 수신 확인이 아닌 업데이트 요청입니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. Resync

Resync는 게임 스트림에서 NetClient.Socket.Send_Resync를 보냅니다. 이는 재연결이나 데이터 수신 확인이 아닌 업데이트 요청입니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `Resync`.

예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 세계를 다시 동기화하라는 요청을 보냅니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 세계를 다시 동기화하라는 요청을 보냅니다.

    # 세계를 다시 동기화하라는 요청을 보냅니다.
    UO.Resend()
End Sub
```

**매개변수 및 실행 설명:**

- 세계를 다시 동기화하라는 요청을 보냅니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 세계를 다시 동기화하라는 요청을 보냅니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Resync는 게임 스트림에서 NetClient.Socket.Send_Resync를 보냅니다. 업데이트 요청이 아닌
    # 재접속 및 데이터 수신 확인 실패.

    # Resync는 게임 스트림에서 NetClient.Socket.Send_Resync를 보냅니다. 이는 재연결이나 데이터 수신 확인이 아닌 업데이트 요청입니다.
    If UO.IsOnline() Then
        UO.Resend()
    End If
End Sub
```

**매개변수 및 실행 설명:**

- Resync는 게임 스트림에서 NetClient.Socket.Send_Resync를 보냅니다. 이는 재연결이나 데이터 수신 확인이 아닌 업데이트 요청입니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 세계를 다시 동기화하라는 요청을 보냅니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 요청이 완료되었음을 증명하는 것은 아닙니다.
    # 서버.

    # 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.
    UO.Resend()
    UO.Wait(500)
    UO.Print(UO.GetX())
End Sub
```

**매개변수 및 실행 설명:**

- 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

---

[ru](API-UO-Resend) · [en](API-UO-Resend-en) · [uk](API-UO-Resend-uk) · [de](API-UO-Resend-de) · [fr](API-UO-Resend-fr) · [it](API-UO-Resend-it) · [es](API-UO-Resend-es) · [zh-tw](API-UO-Resend-zh-tw) · [ja](API-UO-Resend-ja) · [ko](API-UO-Resend-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
