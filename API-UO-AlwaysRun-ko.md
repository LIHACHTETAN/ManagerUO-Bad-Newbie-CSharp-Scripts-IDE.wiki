# UO.AlwaysRun

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

현재 프로필 ClassicUO의 지속적인 실행 설정을 읽거나 변경합니다.

## 정확한 구문

```text
UO.AlwaysRun() -> Integer
UO.AlwaysRun(enabled:Integer) -> Unit
```

## 매개변수

- `enabled` — `0`는 지속적인 실행을 비활성화합니다. 0이 아닌 값이면 켜집니다.

## 반환값

인수가 없는 양식은 설정이 활성화된 경우 `1`를 반환하고, 그렇지 않으면 `0`를 반환합니다. 인수가 있는 양식은 `Unit`를 반환합니다.

## 동작

- 현재 프로필에서 값을 읽습니다. 설치 시 `AlwaysRun`가 변경되고 현재 프로필이 저장됩니다. 활성 프로필이 없으면 getter는 `0`를 반환하고 setter는 클라이언트 로그에 오류를 보고하고 설정을 변경하지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. AlwaysRun

현재 ClassicUO 프로필의 지속적인 실행 설정을 읽거나 변경합니다. 이 단계에서는 `AlwaysRun`가 호출됩니다. 현재 프로필에서 값을 읽습니다. 설치 시 `AlwaysRun`가 변경되고 현재 프로필이 저장됩니다. 활성 프로필이 없으면 getter는 `0`를 반환하고 setter는 클라이언트 로그에 오류를 보고하고 설정을 변경하지 않습니다.

```csharp
public int AlwaysRun() => bridge.AlwaysRun();
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `AlwaysRun`.

#### 2. AlwaysRun

`AlwaysRun` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `AlwaysRun`가 호출됩니다.

```csharp
public void AlwaysRun(int enabled) => bridge.AlwaysRun(enabled);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `AlwaysRun`.

#### 3. AlwaysRun

`AlwaysRun` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int AlwaysRun() => Invoke(() => ProfileManager.CurrentProfile?.AlwaysRun == true ? 1 : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `AlwaysRun`.

#### 4. AlwaysRun

`AlwaysRun` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void AlwaysRun(int enabled) => Invoke(() =>
        {
            if (ProfileManager.CurrentProfile == null)
            {
                Error("UO.AlwaysRun: no active profile");
                return;
            }

            ProfileManager.CurrentProfile.AlwaysRun = enabled != 0;
            ProfileManager.SaveCurrentProfile();
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `AlwaysRun`.

외부 명령 요약: 인수가 없는 양식은 설정이 활성화된 경우 `1`를 반환하고, 그렇지 않으면 `0`를 반환합니다. 인수가 있는 양식은 `Unit`를 반환합니다.


## 예제

### 설정을 읽으십시오. 1는 지속적인 실행이 활성화되었음을 의미합니다.

```vb
# 설정을 읽으십시오. 1는 지속적인 실행이 활성화되었음을 의미합니다.
#
# 현재 프로필 ClassicUO의 지속적인 실행 설정을 읽거나 변경합니다.
#
# 인수가 없는 양식은 설정이 활성화된 경우 `1`를 반환하고, 그렇지 않으면 `0`를 반환합니다. 인수가 있는 양식은 `Unit`를 반환합니다.

SUB Main()
    # 설정을 읽으십시오. 1는 지속적인 실행이 활성화되었음을 의미합니다.

    # 설정을 읽으십시오. 1는 지속적인 실행이 활성화되었음을 의미합니다.
    VAR isAlwaysRunning = UO.AlwaysRun()
    UO.Print(CStr(isAlwaysRunning))
END SUB
```

**매개변수 및 실행 설명:**

- 설정을 읽으십시오. 1는 지속적인 실행이 활성화되었음을 의미합니다.

### 지속적인 실행을 활성화하고 현재 프로필 설정을 저장합니다.

```vb
# 지속적인 실행을 활성화하고 현재 프로필 설정을 저장합니다.
#
# 현재 프로필 ClassicUO의 지속적인 실행 설정을 읽거나 변경합니다.
#
# 인수가 없는 양식은 설정이 활성화된 경우 `1`를 반환하고, 그렇지 않으면 `0`를 반환합니다. 인수가 있는 양식은 `Unit`를 반환합니다.

SUB Main()
    # 지속적인 실행을 활성화하고 현재 프로필 설정을 저장합니다.

    # 지속적인 실행을 활성화하고 현재 프로필 설정을 저장합니다.
    UO.AlwaysRun(1)
END SUB
```

**매개변수 및 실행 설명:**

- 지속적인 실행을 활성화하고 현재 프로필 설정을 저장합니다.

### 현재 활성화되어 있는 경우에만 지속적인 실행을 비활성화하십시오.

```vb
# 현재 활성화되어 있는 경우에만 지속적인 실행을 비활성화하십시오.
#
# 현재 프로필 ClassicUO의 지속적인 실행 설정을 읽거나 변경합니다.
#
# 인수가 없는 양식은 설정이 활성화된 경우 `1`를 반환하고, 그렇지 않으면 `0`를 반환합니다. 인수가 있는 양식은 `Unit`를 반환합니다.

SUB Main()
    # 현재 활성화되어 있는 경우에만 지속적인 실행을 비활성화하십시오.

    # 현재 활성화되어 있는 경우에만 지속적인 실행을 비활성화하십시오.
    IF UO.AlwaysRun() <> 0 THEN
        UO.AlwaysRun(0)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 현재 활성화되어 있는 경우에만 지속적인 실행을 비활성화하십시오.

---

[ru](API-UO-AlwaysRun) · [en](API-UO-AlwaysRun-en) · [uk](API-UO-AlwaysRun-uk) · [de](API-UO-AlwaysRun-de) · [fr](API-UO-AlwaysRun-fr) · [it](API-UO-AlwaysRun-it) · [es](API-UO-AlwaysRun-es) · [zh-tw](API-UO-AlwaysRun-zh-tw) · [ja](API-UO-AlwaysRun-ja) · [ko](API-UO-AlwaysRun-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
