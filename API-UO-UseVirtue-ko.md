# UO.UseVirtue

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

미덕의 적용을 요청합니다.

## 정확한 구문

```text
UO.UseVirtue(VirtueName:Any) -> Any
```

## 매개변수

- `VirtueName` — honor/sacrifice/valor/compassion/honesty/humility/justice/spirituality 이름은 대/소문자를 구분하지 않으며 공백이 제거되거나 decimal-text ID 1..8입니다.

## 반환값

Integer Boolean: 1 - Send_InvokeVirtueRequest를 통해 전송된 유효한 ID 1..8; 0 - 알 수 없는 이름/잘못된 ID. 이는 서버 효과를 확인하는 것이 아닙니다.

## 동작

- 이름은 ID에 해당합니다: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing 이 함수는 0x 변환이 아닌 int.TryParse를 사용합니다.
- 팀 자체에서는 후속 목표를 설정하거나 미덕 포인트/가용성을 확인하지 않습니다. 이는 서버에 의해 결정됩니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

미덕의 적용을 요청합니다.

이름은 ID에 해당합니다: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing 이 함수는 0x 변환이 아닌 int.TryParse를 사용합니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. UseVirtue

이름은 ID에 해당합니다: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing 이 함수는 0x 변환이 아닌 int.TryParse를 사용합니다.

Integer Boolean: 1 - Send_InvokeVirtueRequest를 통해 전송된 유효한 ID 1..8; 0 - 알 수 없는 이름/잘못된 ID. 이는 서버 효과를 확인하는 것이 아닙니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `UseVirtue`.

팀 자체에서는 후속 목표를 설정하거나 미덕 포인트/가용성을 확인하지 않습니다. 이는 서버에 의해 결정됩니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 미덕의 적용을 요청합니다.
#
# Integer Boolean: 1 - Send_InvokeVirtueRequest를 통해 전송된 유효한 ID 1..8; 0 —
# 알 수 없는 이름/잘못된 ID. 이는 서버 효과를 확인하는 것이 아닙니다.

Sub Main()
    # 미덕의 적용을 요청합니다.

    # 미덕의 적용을 요청합니다.
    UO.Print(UO.UseVirtue("Honor"))
End Sub
```

**매개변수 및 실행 설명:**

- 미덕의 적용을 요청합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 미덕의 적용을 요청합니다.
#
# Integer Boolean: 1 - Send_InvokeVirtueRequest를 통해 전송된 유효한 ID 1..8; 0 —
# 알 수 없는 이름/잘못된 ID. 이는 서버 효과를 확인하는 것이 아닙니다.

Sub Main()
    # 이름은 ID에 해당합니다: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6,
    # Justice=7, Spirituality=8. Numeric parsing 이 함수는 int.TryParse를 사용합니다.
    # 0x 변환.

    # 이름은 ID에 해당합니다: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing 이 함수는 0x 변환이 아닌 int.TryParse를 사용합니다.
    UO.Print(UO.UseVirtue("1"))
End Sub
```

**매개변수 및 실행 설명:**

- 이름은 ID에 해당합니다: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing 이 함수는 0x 변환이 아닌 int.TryParse를 사용합니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 미덕의 적용을 요청합니다.
#
# Integer Boolean: 1 - Send_InvokeVirtueRequest를 통해 전송된 유효한 ID 1..8; 0 —
# 알 수 없는 이름/잘못된 ID. 이는 서버 효과를 확인하는 것이 아닙니다.

Sub Main()
    # 팀 자체에서는 후속 목표를 설정하거나 미덕 포인트/가용성을 확인하지 않습니다. 이것은
    # 서버를 정의합니다.

    # 팀 자체에서는 후속 목표를 설정하거나 미덕 포인트/가용성을 확인하지 않습니다. 이는 서버에 의해 결정됩니다.
    Dim accepted = UO.UseVirtue("Honor")
    If accepted Then
        UO.Print("Virtue request sent")
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 팀 자체에서는 후속 목표를 설정하거나 미덕 포인트/가용성을 확인하지 않습니다. 이는 서버에 의해 결정됩니다.

---

[ru](API-UO-UseVirtue) · [en](API-UO-UseVirtue-en) · [uk](API-UO-UseVirtue-uk) · [de](API-UO-UseVirtue-de) · [fr](API-UO-UseVirtue-fr) · [it](API-UO-UseVirtue-it) · [es](API-UO-UseVirtue-es) · [zh-tw](API-UO-UseVirtue-zh-tw) · [ja](API-UO-UseVirtue-ja) · [ko](API-UO-UseVirtue-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
