# UO.SetDefault

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

runtime 상태에 alias serial라는 이름을 저장합니다.

## 정확한 구문

```text
UO.SetDefault(name:Any, object:Any) -> Unit
```

## 매개변수

- `name` — alias라는 이름은 텍스트로, 대소문자는 Objects 사전에 의해 처리됩니다.
- `object` — Arg/GetObject를 통한 Serial/별칭. 이름과 serial 순서대로 갑니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- ExecuteLegacyManualAlias는 state.Objects.Set(Text(0),Arg(1))를 호출합니다. 대화식 선택은 없습니다. serial의 존재는 확인되지 않았습니다.
- 이는 프로필을 재설정하거나 defaults의 모든 설정을 변경하는 것이 아니라 개체 이름을 기록하는 것입니다. 후속 호출에서는 alias가 다시 활성화됩니다.
- 일반 클라이언트 host에서 이 상태 데이터는 manager.GetPersistentState에서 오며 같은 세계·프로필의 스크립트, 채팅, 매크로가 공유합니다. 한 스크립트의 전용 데이터가 아닙니다. 별도 프로세스나 명시적으로 독립된 InjectionRuntimeState는 다른 상태를 씁니다. 프로필 로드·정리로 상태가 바뀔 수 있으며 저장한 serial은 현재 세계에서 검증해야 합니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteLegacyManualAlias

runtime 상태에 alias serial라는 이름을 저장합니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

이는 프로필을 재설정하거나 defaults의 모든 설정을 변경하는 것이 아니라 개체 이름을 기록하는 것입니다. 후속 호출에서는 alias가 다시 활성화됩니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# runtime 상태에 alias serial라는 이름을 저장합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # runtime 상태에 alias serial라는 이름을 저장합니다.

    # runtime 상태에 alias serial라는 이름을 저장합니다.
    UO.SetDefault("manualObject", UO.Self())
End Sub
```

**매개변수 및 실행 설명:**

- runtime 상태에 alias serial라는 이름을 저장합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# runtime 상태에 alias serial라는 이름을 저장합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # ExecuteLegacyManualAlias는 state.Objects.Set(Text(0),Arg(1))를 호출합니다. 대화형 선택
    # 아니; serial의 존재는 확인되지 않습니다.

    # ExecuteLegacyManualAlias는 state.Objects.Set(Text(0),Arg(1))를 호출합니다. 대화식 선택은 없습니다. serial의 존재는 확인되지 않았습니다.
    UO.SetDefault("manualBag", UO.Backpack())
    UO.Print(UO.GetSerial("manualBag"))
End Sub
```

**매개변수 및 실행 설명:**

- ExecuteLegacyManualAlias는 state.Objects.Set(Text(0),Arg(1))를 호출합니다. 대화식 선택은 없습니다. serial의 존재는 확인되지 않았습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# runtime 상태에 alias serial라는 이름을 저장합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 이는 프로필을 재설정하거나 defaults의 모든 설정을 변경하는 것이 아니라 개체 이름을 기록하는 것입니다. 언제
    # alias에 대한 후속 호출이 다시 활성화됩니다.

    # 이는 프로필을 재설정하거나 defaults의 모든 설정을 변경하는 것이 아니라 개체 이름을 기록하는 것입니다. 후속 호출에서는 alias가 다시 활성화됩니다.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.SetDefault("manualTarget", id)
        UO.Print(UO.GetName("manualTarget"))
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 이는 프로필을 재설정하거나 defaults의 모든 설정을 변경하는 것이 아니라 개체 이름을 기록하는 것입니다. 후속 호출에서는 alias가 다시 활성화됩니다.

---

[ru](API-UO-SetDefault) · [en](API-UO-SetDefault-en) · [uk](API-UO-SetDefault-uk) · [de](API-UO-SetDefault-de) · [fr](API-UO-SetDefault-fr) · [it](API-UO-SetDefault-it) · [es](API-UO-SetDefault-es) · [zh-tw](API-UO-SetDefault-zh-tw) · [ja](API-UO-SetDefault-ja) · [ko](API-UO-SetDefault-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
