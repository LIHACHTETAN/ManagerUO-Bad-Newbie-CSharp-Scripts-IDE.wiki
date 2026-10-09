# UO.Morph

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

현재 문자의 graphic를 로컬로 변경합니다.

## 정확한 구문

```text
UO.Morph(type:Integer) -> Unit
UO.Morph(type:String) -> Unit
```

## 매개변수

- `type` — Integer body graphic 또는 문자열 type는 ResolveType에 의해 확인됩니다. 0는 첫 번째 Morph 중에 저장된 graphic를 복원합니다. 0이 아닌 숫자는 ushort로 감소됩니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- Player가 없는 Bridge.Morph는 아무것도 변경하지 않습니다. 첫 번째 호출은 _originalGraphic를 저장한 다음 Player.Graphic를 할당합니다. Runtime는 Player가 누락된 경우에도 ticksAnim=Timer를 업데이트합니다.
- 이는 서버 변신이나 종족/사용 가능 스킬의 변경이 아닌 로컬 모습입니다. ushort 외부의 값은 이 bridge 함수로 확인되지 않으며 16 비트로 캐스팅됩니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. Morph

현재 문자의 graphic를 로컬로 변경합니다.

Player가 없는 Bridge.Morph는 아무것도 변경하지 않습니다. 첫 번째 호출은 _originalGraphic를 저장한 다음 Player.Graphic를 할당합니다. Runtime는 Player가 누락된 경우에도 ticksAnim=Timer를 업데이트합니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Morph`.

#### 2. Morph

Player가 없는 Bridge.Morph는 아무것도 변경하지 않습니다. 첫 번째 호출은 _originalGraphic를 저장한 다음 Player.Graphic를 할당합니다. Runtime는 Player가 누락된 경우에도 ticksAnim=Timer를 업데이트합니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `Morph`.

이는 서버 변신이나 종족/사용 가능 스킬의 변경이 아닌 로컬 모습입니다. ushort 외부의 값은 이 bridge 함수로 확인되지 않으며 16 비트로 캐스팅됩니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 현재 문자의 graphic를 로컬로 변경합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 현재 문자의 graphic를 로컬로 변경합니다.

    # 현재 문자의 graphic를 로컬로 변경합니다.
    UO.Morph("0x0190")
End Sub
```

**매개변수 및 실행 설명:**

- 현재 문자의 graphic를 로컬로 변경합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 현재 문자의 graphic를 로컬로 변경합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Player가 없는 Bridge.Morph는 아무것도 변경하지 않습니다. 처음 호출되면 _originalGraphic를 저장한 다음
    # Player.Graphic를 할당합니다. Runtime는 Player가 누락된 경우에도 ticksAnim=Timer를 업데이트합니다.

    # Player가 없는 Bridge.Morph는 아무것도 변경하지 않습니다. 첫 번째 호출은 _originalGraphic를 저장한 다음 Player.Graphic를 할당합니다. Runtime는 Player가 누락된 경우에도 ticksAnim=Timer를 업데이트합니다.
    UO.Morph(0)
End Sub
```

**매개변수 및 실행 설명:**

- Player가 없는 Bridge.Morph는 아무것도 변경하지 않습니다. 첫 번째 호출은 _originalGraphic를 저장한 다음 Player.Graphic를 할당합니다. Runtime는 Player가 누락된 경우에도 ticksAnim=Timer를 업데이트합니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 현재 문자의 graphic를 로컬로 변경합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 이는 서버 변신이나 종족/사용 가능 스킬의 변경이 아닌 로컬 모습입니다.
    # ushort 외부의 값은 이 bridge 함수로 확인되지 않으며 16 비트로 캐스팅됩니다.

    # 이는 서버 변신이나 종족/사용 가능 스킬의 변경이 아닌 로컬 모습입니다. ushort 외부의 값은 이 bridge 함수로 확인되지 않으며 16 비트로 캐스팅됩니다.
    UO.Morph("0x0190")
    UO.Wait(500)
    UO.Morph(0)
End Sub
```

**매개변수 및 실행 설명:**

- 이는 서버 변신이나 종족/사용 가능 스킬의 변경이 아닌 로컬 모습입니다. ushort 외부의 값은 이 bridge 함수로 확인되지 않으며 16 비트로 캐스팅됩니다.

---

[ru](API-UO-Morph) · [en](API-UO-Morph-en) · [uk](API-UO-Morph-uk) · [de](API-UO-Morph-de) · [fr](API-UO-Morph-fr) · [it](API-UO-Morph-it) · [es](API-UO-Morph-es) · [zh-tw](API-UO-Morph-zh-tw) · [ja](API-UO-Morph-ja) · [ko](API-UO-Morph-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
