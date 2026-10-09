# UO.GetUserCodepage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

프로필 설정을 읽지 않고 Encoding.Default.CodePage를 반환합니다.

## 정확한 구문

```text
UO.GetUserCodepage() -> Integer
```

## 매개변수

매개변수가 없습니다.

## 반환값

Integer - 현재 프로세스의 Encoding.Default.CodePage입니다. 이는 선택한 UO 음성 인코딩이 아닌 .NET 인코딩입니다.

## 동작

- 프로필 설정을 읽지 않고 Encoding.Default.CodePage를 반환합니다. 값은 환경에 따라 다릅니다. .NET; Windows ANSI는 보장된 것으로 간주될 수 없습니다.
- 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. GetUserCodepage

프로필 설정을 읽지 않고 Encoding.Default.CodePage를 반환합니다.

Integer - 현재 프로세스의 Encoding.Default.CodePage입니다. 이는 선택한 UO 음성 인코딩이 아닌 .NET 인코딩입니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetUserCodepage`.

현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 프로필 설정을 읽지 않고 Encoding.Default.CodePage를 반환합니다.
#
# Integer - 현재 프로세스의 Encoding.Default.CodePage입니다. 이것은 선택한 인코딩이 아닌 .NET 인코딩입니다.
# 음성 인코딩 UO.

Sub Main()
    # 프로필 설정을 읽지 않고 Encoding.Default.CodePage를 반환합니다.

    # 프로필 설정을 읽지 않고 Encoding.Default.CodePage를 반환합니다.
    UO.Print(UO.GetUserCodepage())
End Sub
```

**매개변수 및 실행 설명:**

- 프로필 설정을 읽지 않고 Encoding.Default.CodePage를 반환합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 프로필 설정을 읽지 않고 Encoding.Default.CodePage를 반환합니다.
#
# Integer - 현재 프로세스의 Encoding.Default.CodePage입니다. 이것은 선택한 인코딩이 아닌 .NET 인코딩입니다.
# 음성 인코딩 UO.

Sub Main()
    # 프로필 설정을 읽지 않고 Encoding.Default.CodePage를 반환합니다. 가치는 환경에 따라 다름
    # .NET; Windows ANSI는 보장된 것으로 간주될 수 없습니다.

    # 프로필 설정을 읽지 않고 Encoding.Default.CodePage를 반환합니다. 값은 환경에 따라 다릅니다. .NET; Windows ANSI는 보장된 것으로 간주될 수 없습니다.
    Dim codepage = UO.GetUserCodepage()
    If codepage = 65001 Then
        UO.Print("UTF-8")
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 프로필 설정을 읽지 않고 Encoding.Default.CodePage를 반환합니다. 값은 환경에 따라 다릅니다. .NET; Windows ANSI는 보장된 것으로 간주될 수 없습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 프로필 설정을 읽지 않고 Encoding.Default.CodePage를 반환합니다.
#
# Integer - 현재 프로세스의 Encoding.Default.CodePage입니다. 이것은 선택한 인코딩이 아닌 .NET 인코딩입니다.
# 음성 인코딩 UO.

Sub Main()
    # 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 별도의
    # 판독값은 다양한 상태를 볼 수 있습니다.

    # 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.
    Dim before = UO.GetUserCodepage()
    UO.Wait(500)
    Dim after = UO.GetUserCodepage()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**매개변수 및 실행 설명:**

- 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

---

[ru](API-UO-GetUserCodepage) · [en](API-UO-GetUserCodepage-en) · [uk](API-UO-GetUserCodepage-uk) · [de](API-UO-GetUserCodepage-de) · [fr](API-UO-GetUserCodepage-fr) · [it](API-UO-GetUserCodepage-it) · [es](API-UO-GetUserCodepage-es) · [zh-tw](API-UO-GetUserCodepage-zh-tw) · [ja](API-UO-GetUserCodepage-ja) · [ko](API-UO-GetUserCodepage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
