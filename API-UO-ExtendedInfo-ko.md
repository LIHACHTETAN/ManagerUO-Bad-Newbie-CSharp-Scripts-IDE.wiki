# UO.ExtendedInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

현재 클라이언트 연결 구성의 4개 필드를 반환합니다.

## 정확한 구문

```text
UO.ExtendedInfo() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String, GameServerPort:Integer].

## 동작

- 필드의 순서는 고정되어 있습니다. ClientPath 및 CurrentProfilePath는 클라이언트 경로입니다. GameServerAddress 및 GameServerPort는 전역 Settings.GlobalSettings.IP/Port를 읽습니다. 이는 실제 peer 관리자 세션을 확인하지 않고 구성된 주소입니다. 목록에는 비밀번호가 포함되어 있지 않으며 서버에 정보를 묻는 메시지를 표시하지 않습니다. 프로필/연결을 선택하기 전에 공백 값이 가능합니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

현재 클라이언트 연결 구성의 4개 필드를 반환합니다. 필드의 순서는 고정되어 있습니다. ClientPath 및 CurrentProfilePath는 클라이언트 경로입니다. GameServerAddress 및 GameServerPort는 전역 Settings.GlobalSettings.IP/Port를 읽습니다. 이는 실제 peer 관리자 세션을 확인하지 않고 구성된 주소입니다. 목록에는 비밀번호가 포함되어 있지 않으며 서버에 정보를 묻는 메시지를 표시하지 않습니다. 프로필/연결을 선택하기 전에 공백 값이 가능합니다.

```csharp
case "extendedinfo":
                    return new InjectionValue(new[] { new InjectionValue(bridge.ClientPath), new InjectionValue(bridge.CurrentProfilePath), new InjectionValue(bridge.GameServerAddress), new InjectionValue(bridge.GameServerPort) });
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

외부 명령 결과: Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String, GameServerPort:Integer].


## 예제

### 출력 필드

```vb
# 출력 필드
#
# 현재 클라이언트 연결 구성의 4개 필드를 반환합니다.
#
# Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String,
# GameServerPort:Integer].

SUB Main()
    # 배열에는 혼합 유형이 포함되어 있으므로 CStr가 사용됩니다.

    # 배열에는 혼합 유형이 포함되어 있으므로 CStr가 사용됩니다.
    VAR info = UO.ExtendedInfo()
    FOR i = 0 TO GetArrayLength(info)-1
        UO.Print(CStr(info[i]))
    NEXT
END SUB
```

**매개변수 및 실행 설명:**

- 배열에는 혼합 유형이 포함되어 있으므로 CStr가 사용됩니다.

### 주소 및 포트 인쇄

```vb
# 주소 및 포트 인쇄
#
# 현재 클라이언트 연결 구성의 4개 필드를 반환합니다.
#
# Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String,
# GameServerPort:Integer].

SUB Main()
    # 인덱스 2 및 3 - 주소 및 포트.

    # 인덱스 2 및 3 - 주소 및 포트.
    VAR info = UO.ExtendedInfo()
    UO.Print(CStr(info[2])+':'+CStr(info[3]))
END SUB
```

**매개변수 및 실행 설명:**

- 인덱스 2 및 3 - 주소 및 포트.

### 프로필 경로 읽기

```vb
# 프로필 경로 읽기
#
# 현재 클라이언트 연결 구성의 4개 필드를 반환합니다.
#
# Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String,
# GameServerPort:Integer].

SUB Main()
    # 1 인덱스는 ClientPath가 아니라 CurrentProfilePath입니다.

    # 1 인덱스는 ClientPath가 아니라 CurrentProfilePath입니다.
    VAR info = UO.ExtendedInfo()
    VAR path = info[1]
    UO.Print(path)
END SUB
```

**매개변수 및 실행 설명:**

- 1 인덱스는 ClientPath가 아니라 CurrentProfilePath입니다.

---

[ru](API-UO-ExtendedInfo) · [en](API-UO-ExtendedInfo-en) · [uk](API-UO-ExtendedInfo-uk) · [de](API-UO-ExtendedInfo-de) · [fr](API-UO-ExtendedInfo-fr) · [it](API-UO-ExtendedInfo-it) · [es](API-UO-ExtendedInfo-es) · [zh-tw](API-UO-ExtendedInfo-zh-tw) · [ja](API-UO-ExtendedInfo-ja) · [ko](API-UO-ExtendedInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
