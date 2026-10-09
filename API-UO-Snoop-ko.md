# UO.Snoop

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

일반적으로 열도록 요청하는 컨테이너/객체를 사용합니다.

## 정확한 구문

```text
UO.Snoop() -> Unit
UO.Snoop(container:Any) -> Unit
```

## 매개변수

- `container` — 선택적 serial/별칭. 기본값은 bridge.LastTarget입니다. 이 명령은 IsContainer 또는 소속을 확인하지 않습니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- ExecuteLegacyManualAlias는 bridge.UseObject(Arg(0,bridge.LastTarget))를 호출합니다. 이는 일반 double-click 요청이며 Snooping 기술에 대한 별도의 클라이언트 알고리즘이 아닙니다.
- Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteLegacyManualAlias

일반적으로 열도록 요청하는 컨테이너/객체를 사용합니다.

ExecuteLegacyManualAlias는 bridge.UseObject(Arg(0,bridge.LastTarget))를 호출합니다. 이는 일반 double-click 요청이며 Snooping 기술에 대한 별도의 클라이언트 알고리즘이 아닙니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

#### 2. UseObject

ExecuteLegacyManualAlias는 bridge.UseObject(Arg(0,bridge.LastTarget))를 호출합니다. 이는 일반 double-click 요청이며 Snooping 기술에 대한 별도의 클라이언트 알고리즘이 아닙니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `UseObject`.

Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 일반적으로 열도록 요청하는 컨테이너/객체를 사용합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 일반적으로 열도록 요청하는 컨테이너/객체를 사용합니다.

    # 일반적으로 열도록 요청하는 컨테이너/객체를 사용합니다.
    UO.Snoop()
End Sub
```

**매개변수 및 실행 설명:**

- 일반적으로 열도록 요청하는 컨테이너/객체를 사용합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 일반적으로 열도록 요청하는 컨테이너/객체를 사용합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # ExecuteLegacyManualAlias는 bridge.UseObject(Arg(0,bridge.LastTarget))를 호출합니다. 이것은 정상입니다
    # double-click는 Snooping 기술에 대한 별도의 클라이언트 알고리즘이 아닌 요청입니다.

    # ExecuteLegacyManualAlias는 bridge.UseObject(Arg(0,bridge.LastTarget))를 호출합니다. 이는 일반 double-click 요청이며 Snooping 기술에 대한 별도의 클라이언트 알고리즘이 아닙니다.
    If UO.IsContainer("lasttarget") Then
        UO.Snoop("lasttarget")
    End If
End Sub
```

**매개변수 및 실행 설명:**

- ExecuteLegacyManualAlias는 bridge.UseObject(Arg(0,bridge.LastTarget))를 호출합니다. 이는 일반 double-click 요청이며 Snooping 기술에 대한 별도의 클라이언트 알고리즘이 아닙니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 일반적으로 열도록 요청하는 컨테이너/객체를 사용합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 내장 대기
    # 확인이 없습니다.

    # Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.Snoop(id)
        UO.Wait(500)
        UO.Print(UO.GetContent(id))
    End If
End Sub
```

**매개변수 및 실행 설명:**

- Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

---

[ru](API-UO-Snoop) · [en](API-UO-Snoop-en) · [uk](API-UO-Snoop-uk) · [de](API-UO-Snoop-de) · [fr](API-UO-Snoop-fr) · [it](API-UO-Snoop-it) · [es](API-UO-Snoop-es) · [zh-tw](API-UO-Snoop-zh-tw) · [ja](API-UO-Snoop-ja) · [ko](API-UO-Snoop-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
