# UO.SetShowZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

로컬 플래그 showZ runtime를 변경합니다.

## 정확한 구문

```text
UO.SetShowZ(stateValue:Any) -> Unit
```

## 매개변수

- `stateValue` — 0가 꺼집니다. 0이 아닌 모든 정수가 포함됩니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- showZ에는 NumberConversions.ToInt 뒤에 0 또는 1의 값이 할당됩니다. 이 함수 자체는 좌표를 변경하지 않으며 패킷을 보내지도 않습니다.
- 현재 runtime의 compatibility 스토리지입니다. private mulPath/showZ 프로젝트에는 소비자가 없습니다. 변경 사항은 assets를 재설정하거나 고도 표시를 변경하지 않습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. SetShowZ

로컬 플래그 showZ runtime를 변경합니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `SetShowZ`.

현재 runtime의 compatibility 스토리지입니다. private mulPath/showZ 프로젝트에는 소비자가 없습니다. 변경 사항은 assets를 재설정하거나 고도 표시를 변경하지 않습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 로컬 플래그 showZ runtime를 변경합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 로컬 플래그 showZ runtime를 변경합니다.

    # 로컬 플래그 showZ runtime를 변경합니다.
    UO.SetShowZ(1)
End Sub
```

**매개변수 및 실행 설명:**

- 로컬 플래그 showZ runtime를 변경합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 로컬 플래그 showZ runtime를 변경합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # showZ에는 NumberConversions.ToInt 뒤에 0 또는 1의 값이 할당됩니다. 이 기능 자체는 그렇지 않습니다.
    # 좌표를 변경하고 패킷을 보내지 않습니다.

    # showZ에는 NumberConversions.ToInt 뒤에 0 또는 1의 값이 할당됩니다. 이 함수 자체는 좌표를 변경하지 않으며 패킷을 보내지도 않습니다.
    UO.SetShowZ(0)
End Sub
```

**매개변수 및 실행 설명:**

- showZ에는 NumberConversions.ToInt 뒤에 0 또는 1의 값이 할당됩니다. 이 함수 자체는 좌표를 변경하지 않으며 패킷을 보내지도 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 로컬 플래그 showZ runtime를 변경합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 현재 runtime의 compatibility 스토리지입니다. private 프로젝트에는 소비자가 없습니다.
    # mulPath/showZ; 변경 사항은 assets를 재설정하거나 고도 표시를 변경하지 않습니다.

    # 현재 runtime의 compatibility 스토리지입니다. private mulPath/showZ 프로젝트에는 소비자가 없습니다. 변경 사항은 assets를 재설정하거나 고도 표시를 변경하지 않습니다.
    ApplyValue(1)
End Sub

Sub ApplyValue(value)
    # value는 숨겨진 개체 검색 없이 전송됩니다.
    UO.SetShowZ(value)
End Sub
```

**매개변수 및 실행 설명:**

- 현재 runtime의 compatibility 스토리지입니다. private mulPath/showZ 프로젝트에는 소비자가 없습니다. 변경 사항은 assets를 재설정하거나 고도 표시를 변경하지 않습니다.

---

[ru](API-UO-SetShowZ) · [en](API-UO-SetShowZ-en) · [uk](API-UO-SetShowZ-uk) · [de](API-UO-SetShowZ-de) · [fr](API-UO-SetShowZ-fr) · [it](API-UO-SetShowZ-it) · [es](API-UO-SetShowZ-es) · [zh-tw](API-UO-SetShowZ-zh-tw) · [ja](API-UO-SetShowZ-ja) · [ko](API-UO-SetShowZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
