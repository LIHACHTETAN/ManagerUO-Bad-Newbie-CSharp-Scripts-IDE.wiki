# UO.CircleTrans

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

활성 프로필의 투명도 원 설정을 읽거나 변경합니다.

## 정확한 구문

```text
UO.CircleTrans() -> Integer
UO.CircleTrans(enabled:Integer) -> Unit
```

## 매개변수

- `enabled` — Integer: 0는 비활성화되고 0이 아닌 값은 활성화됩니다. 인수가 없으면 설정은 읽기 전용입니다.

## 반환값

인수 없음 Integer 1/0; 인수가 있는 형식은 Unit를 반환합니다.

## 동작

- 프로필 없이 읽으면 0가 제공됩니다. 프로필이 없는 항목은 오류를 인쇄합니다. 프로파일이 있으면 UseCircleOfTransparency를 변경하고 프로파일을 저장합니다. 이는 클라이언트의 시각적 사용자 정의입니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. CircleTrans

활성 프로필의 투명도 원 설정을 읽거나 변경합니다. 이 단계에서는 `CircleTrans`가 호출됩니다. 프로필 없이 읽으면 0가 제공됩니다. 프로필이 없는 항목은 오류를 인쇄합니다. 프로파일이 있으면 UseCircleOfTransparency를 변경하고 프로파일을 저장합니다. 이는 클라이언트의 시각적 사용자 정의입니다.

```csharp
public int CircleTrans() => bridge.CircleTrans();
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `CircleTrans`.

#### 2. CircleTrans

`CircleTrans` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `CircleTrans`가 호출됩니다.

```csharp
public void CircleTrans(int enabled) => bridge.CircleTrans(enabled);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `CircleTrans`.

#### 3. CircleTrans

`CircleTrans` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int CircleTrans() => Invoke(() => ProfileManager.CurrentProfile?.UseCircleOfTransparency == true ? 1 : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `CircleTrans`.

#### 4. CircleTrans

`CircleTrans` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void CircleTrans(int enabled) => Invoke(() =>
        {
            if (ProfileManager.CurrentProfile == null)
            {
                Error("UO.CircleTrans: no active profile");
                return;
            }
            ProfileManager.CurrentProfile.UseCircleOfTransparency = enabled != 0;
            ProfileManager.SaveCurrentProfile();
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `CircleTrans`.

외부 명령의 결과: 인수 없음 Integer 1/0; 인수가 있는 형식은 Unit를 반환합니다.


## 예제

### 설정 읽기

```vb
# 설정 읽기
#
# 활성 프로필의 투명도 원 설정을 읽거나 변경합니다.
#
# 인수 없음 Integer 1/0; 인수가 있는 형식은 Unit를 반환합니다.

SUB Main()
    # 읽어도 프로필은 변경되지 않습니다.

    # 읽어도 프로필은 변경되지 않습니다.
    VAR enabled = UO.CircleTrans()
    UO.Print(STR(enabled))
END SUB
```

**매개변수 및 실행 설명:**

- 읽어도 프로필은 변경되지 않습니다.

### 투명성 활성화

```vb
# 투명성 활성화
#
# 활성 프로필의 투명도 원 설정을 읽거나 변경합니다.
#
# 인수 없음 Integer 1/0; 인수가 있는 형식은 Unit를 반환합니다.

SUB Main()
    # 녹음 시 투명도 원이 켜진 상태로 유지됩니다.

    # 녹음 시 투명도 원이 켜진 상태로 유지됩니다.
    UO.CircleTrans(1)
END SUB
```

**매개변수 및 실행 설명:**

- 녹음 시 투명도 원이 켜진 상태로 유지됩니다.

### 이전 값 복원

```vb
# 이전 값 복원
#
# 활성 프로필의 투명도 원 설정을 읽거나 변경합니다.
#
# 인수 없음 Integer 1/0; 인수가 있는 형식은 Unit를 반환합니다.

SUB Main()
    # 임시 설정 변경 후 저장된 플래그가 복원됩니다.

    # 임시 설정 변경 후 저장된 플래그가 복원됩니다.
    VAR previous = UO.CircleTrans()
    UO.CircleTrans(0)
    UO.CircleTrans(previous)
END SUB
```

**매개변수 및 실행 설명:**

- 임시 설정 변경 후 저장된 플래그가 복원됩니다.

---

[ru](API-UO-CircleTrans) · [en](API-UO-CircleTrans-en) · [uk](API-UO-CircleTrans-uk) · [de](API-UO-CircleTrans-de) · [fr](API-UO-CircleTrans-fr) · [it](API-UO-CircleTrans-it) · [es](API-UO-CircleTrans-es) · [zh-tw](API-UO-CircleTrans-zh-tw) · [ja](API-UO-CircleTrans-ja) · [ko](API-UO-CircleTrans-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
