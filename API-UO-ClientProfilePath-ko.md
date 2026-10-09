# UO.ClientProfilePath

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

현재 클라이언트 프로필 디렉터리를 반환합니다.

## 정확한 구문

```text
UO.ClientProfilePath() -> String
```

## 매개변수

매개변수가 없습니다.

## 반환값

String — 디렉터리 경로입니다. 이것은 Boolean도 아니고 배열도 아니고 ID도 아닙니다. 빈 경로는 값을 사용할 수 없음을 의미합니다. 기본 현재 작업 폴더로 사용하지 마십시오.

## 동작

- ProfileManager.ProfilePath 읽기; 프로필이 아직 선택되지 않은 경우 빈 문자열이 반환됩니다. 통화 자체는 프로필을 생성하지 않으며 설정을 전송하지 않습니다.
- 이 명령은 경로를 읽기만 하고 아무것도 열거나 생성하거나 저장하지 않습니다. 후행 구분 기호를 가정하면 안 됩니다. example helper는 필요한 경우 이를 추가합니다.
- 이름은 게임/클라이언트 API이고 철자는 UO입니다. ClientPath는 클라이언트 디렉터리를 반환하고, ClientProfilePath는 활성 프로필 디렉터리를 반환합니다.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

ClientProfilePath 분기를 선택하고 bridge.CurrentProfilePath를 읽습니다.

String 값으로 InjectionValue의 경로를 래핑합니다. 네트워크 요청이 없습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

ProfileManager.ProfilePath 읽기; 프로필이 아직 선택되지 않은 경우 빈 문자열이 반환됩니다. 통화 자체는 프로필을 생성하지 않으며 설정을 전송하지 않습니다.


## 예제

### 경로를 읽어보세요

```vb
# 경로를 읽어보세요
#
# 현재 클라이언트 프로필 디렉터리를 반환합니다.
#
# String — 디렉터리 경로입니다. 이것은 Boolean도 아니고 배열도 아니고 ID도 아닙니다. 빈 경로는 값을 사용할 수 없음을 의미합니다. 기본 현재 작업 폴더로
# 사용하지 마십시오.

SUB Main()
    # 논쟁이 없습니다. folder - 문자열; 빈 값은 별도로 처리됩니다.

    # 논쟁이 없습니다. folder - 문자열; 빈 값은 별도로 처리됩니다.
    VAR folder = UO.ClientProfilePath()
    IF folder = "" THEN
        UO.Print("Folder is not available")
        RETURN
    END IF
    UO.Print(folder)
END SUB
```

**매개변수 및 실행 설명:**

- 논쟁이 없습니다. folder - 문자열; 빈 값은 별도로 처리됩니다.

### 클라이언트 폴더를 프로필 폴더와 비교

```vb
# 클라이언트 폴더를 프로필 폴더와 비교
#
# 현재 클라이언트 프로필 디렉터리를 반환합니다.
#
# String — 디렉터리 경로입니다. 이것은 Boolean도 아니고 배열도 아니고 ID도 아닙니다. 빈 경로는 값을 사용할 수 없음을 의미합니다. 기본 현재 작업 폴더로
# 사용하지 마십시오.

SUB Main()
    # 이러한 폴더는 다른 목적을 가지고 있습니다. 스크립트는 구성이나 프로필을 변경하지 않고 두 줄을 모두 출력합니다.

    # 이러한 폴더는 다른 목적을 가지고 있습니다. 스크립트는 구성이나 프로필을 변경하지 않고 두 줄을 모두 출력합니다.
    VAR client = UO.ClientPath()
    VAR profile = UO.ClientProfilePath()
    UO.Print("Client: " + client)
    IF profile = "" THEN
        UO.Print("No current profile")
    ELSE
        UO.Print("Profile: " + profile)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 이러한 폴더는 다른 목적을 가지고 있습니다. 스크립트는 구성이나 프로필을 변경하지 않고 두 줄을 모두 출력합니다.

### 파일 경로를 구축하는 전체 기능

```vb
# 파일 경로를 구축하는 전체 기능
#
# 현재 클라이언트 프로필 디렉터리를 반환합니다.
#
# String — 디렉터리 경로입니다. 이것은 Boolean도 아니고 배열도 아니고 ID도 아닙니다. 빈 경로는 값을 사용할 수 없음을 의미합니다. 기본 현재 작업 폴더로
# 사용하지 마십시오.

SUB Main()
    # ChildPath는 전체적으로 표시됩니다. folder는 결과 디렉터리이고 leaf는 파일 이름입니다. 이는 범용 경로 정규화가 아닌 특정 이름에 대한 문자열
    # 연결입니다.
    # 파일이 생성되거나 읽혀지지 않습니다. 먼저 결과 문자열을 확인할 수 있습니다.

    VAR folder = UO.ClientProfilePath()
    VAR filePath = ChildPath(folder, "sample.json")
    IF filePath <> "" THEN
        UO.Print("Example path: " + filePath)
    END IF
END SUB

FUNCTION ChildPath(folder, leaf)
    # 사용자 고유의 파일 이름(예: sample.json)만 가능합니다.
    IF folder = "" THEN
        RETURN ""
    END IF
    VAR last = Right(folder, 1)
    IF last = "/" OR last = "\" THEN
        RETURN folder + leaf
    END IF
    RETURN folder + "/" + leaf
END FUNCTION
```

**매개변수 및 실행 설명:**

- ChildPath는 전체적으로 표시됩니다. folder는 결과 디렉터리이고 leaf는 파일 이름입니다. 이는 범용 경로 정규화가 아닌 특정 이름에 대한 문자열 연결입니다.
- 파일이 생성되거나 읽혀지지 않습니다. 먼저 결과 문자열을 확인할 수 있습니다.

---

[ru](API-UO-ClientProfilePath) · [en](API-UO-ClientProfilePath-en) · [uk](API-UO-ClientProfilePath-uk) · [de](API-UO-ClientProfilePath-de) · [fr](API-UO-ClientProfilePath-fr) · [it](API-UO-ClientProfilePath-it) · [es](API-UO-ClientProfilePath-es) · [zh-tw](API-UO-ClientProfilePath-zh-tw) · [ja](API-UO-ClientProfilePath-ja) · [ko](API-UO-ClientProfilePath-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
