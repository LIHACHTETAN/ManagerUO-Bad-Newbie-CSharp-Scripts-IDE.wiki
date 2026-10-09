# UO.FilterWeather

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

클라이언트 날씨 필터를 활성화하거나 비활성화합니다.

## 정확한 구문

```text
UO.FilterWeather() -> Unit
UO.FilterWeather(enabled:Any) -> Unit
```

## 매개변수

- `enabled` — 선택 값: 인수가 없으면 필터가 활성화됩니다. 0가 꺼지고 0이 아닌 Integer가 켜집니다.

## 반환값

Unit - 반환 값이 없습니다.

## 동작

- 정규화된 플래그를 runtime state에 쓰고 이를 관리자에게 전달합니다. 필터는 클라이언트의 처리에 영향을 미칩니다. 서버 이벤트와 기타 로그 설정은 별도로 유지됩니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteLegacyManualAlias

클라이언트 날씨 필터를 활성화하거나 비활성화합니다. 이 단계에서는 `SetWeatherFilter`가 호출됩니다. `WeatherFilter`의 상태를 읽거나 변경합니다. 정규화된 플래그를 runtime state에 쓰고 이를 관리자에게 전달합니다. 필터는 클라이언트의 처리에 영향을 미칩니다. 서버 이벤트와 기타 로그 설정은 별도로 유지됩니다.

```csharp
case "filterweather": state.WeatherFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetWeatherFilter(state.WeatherFilter); break;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

#### 2. SetWeatherFilter

`SetWeatherFilter` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `SetWeatherFilter`가 호출됩니다.

```csharp
public void SetWeatherFilter(int enabled) => Invoke(() => _manager.SetWeatherFilter(enabled != 0));
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `SetWeatherFilter`.

외부 명령의 결과: Unit - 반환 값이 없습니다.


## 예제

### 인수 없이 활성화

```vb
# 인수 없이 활성화
#
# 클라이언트 날씨 필터를 활성화하거나 비활성화합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 인수 수가 0이면 읽기가 아닌 포함을 의미합니다.

    # 인수 수가 0이면 읽기가 아닌 포함을 의미합니다.
    UO.FilterWeather()
END SUB
```

**매개변수 및 실행 설명:**

- 인수 수가 0이면 읽기가 아닌 포함을 의미합니다.

### 끄다

```vb
# 끄다
#
# 클라이언트 날씨 필터를 활성화하거나 비활성화합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 명시적 0는 클라이언트 필터를 끕니다.

    # 명시적 0는 클라이언트 필터를 끕니다.
    UO.FilterWeather(0)
END SUB
```

**매개변수 및 실행 설명:**

- 명시적 0는 클라이언트 필터를 끕니다.

### 켰다가 끄세요

```vb
# 켰다가 끄세요
#
# 클라이언트 날씨 필터를 활성화하거나 비활성화합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 필터가 켜지고 명확하게 꺼진 상태로 돌아갑니다.

    # 필터가 켜지고 명확하게 꺼진 상태로 돌아갑니다.
    UO.FilterWeather(1)
    UO.FilterWeather(0)
END SUB
```

**매개변수 및 실행 설명:**

- 필터가 켜지고 명확하게 꺼진 상태로 돌아갑니다.

---

[ru](API-UO-FilterWeather) · [en](API-UO-FilterWeather-en) · [uk](API-UO-FilterWeather-uk) · [de](API-UO-FilterWeather-de) · [fr](API-UO-FilterWeather-fr) · [it](API-UO-FilterWeather-it) · [es](API-UO-FilterWeather-es) · [zh-tw](API-UO-FilterWeather-zh-tw) · [ja](API-UO-FilterWeather-ja) · [ko](API-UO-FilterWeather-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
