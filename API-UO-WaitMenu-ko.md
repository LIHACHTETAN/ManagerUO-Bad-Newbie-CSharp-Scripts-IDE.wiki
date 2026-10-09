# UO.WaitMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

일회성 menu hooks를 최대 3개까지 등록합니다.

## 정확한 구문

```text
UO.WaitMenu(MenuCaption:Any, ElementCaption:Any) -> Unit
UO.WaitMenu(prompt1:String, choice1:String, prompt2:String, choice2:String) -> Unit
UO.WaitMenu(prompt1:String, choice1:String, prompt2:String, choice2:String, prompt3:String, choice3:String) -> Unit
UO.WaitMenu(prompt:String, choice:String) -> Unit
```

## 매개변수

- `prompt` — 헤더 템플릿 행 server menu. 쌍은 헤더, 요소 순서대로 전달됩니다.
- `MenuCaption` — 헤더 템플릿 행 server menu. 쌍은 헤더, 요소 순서대로 전달됩니다.
- `prompt1` — 헤더 템플릿 행 server menu. 쌍은 헤더, 요소 순서대로 전달됩니다.
- `prompt2` — 헤더 템플릿 행 server menu. 쌍은 헤더, 요소 순서대로 전달됩니다.
- `prompt3` — 헤더 템플릿 행 server menu. 쌍은 헤더, 요소 순서대로 전달됩니다.
- `choice` — 해당 헤더에 대한 요소 선택 라인입니다. 일반 gump의 ID 버튼이 아닙니다.
- `ElementCaption` — 해당 헤더에 대한 요소 선택 라인입니다. 일반 gump의 ID 버튼이 아닙니다.
- `choice1` — 해당 헤더에 대한 요소 선택 라인입니다. 일반 gump의 ID 버튼이 아닙니다.
- `choice2` — 해당 헤더에 대한 요소 선택 라인입니다. 일반 gump의 ID 버튼이 아닙니다.
- `choice3` — 해당 헤더에 대한 요소 선택 라인입니다. 일반 gump의 ID 버튼이 아닙니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- 각 쌍은 _manager.AddMenuHook(prompt, choice, false)로 전송됩니다. 등록된 양식은 2/4/6 인수입니다. false는 일회용 hook를 나타내고; AutoMenu/2개의 인수 VendorMenu는 ​​상수 hook를 사용합니다.
- 메뉴가 나타날 때까지 스크립트를 차단하지 않습니다. Hook는 관리자가 적절한 메뉴를 사용하여 소비합니다. 서버의 실행 결과는 반환되지 않습니다. 메뉴를 사용하려면 hooks - MenuHookPresent의 경우 WaitingMenu를 사용하세요.
- menu/choice 형식에서 manager는 대소문자를 무시하고 제목에 prompt를 포함한 첫 메뉴를 선택합니다. SessionMenu도 이름에 choice를 포함한 첫 항목을 선택합니다. 빈 문자열은 모두와 일치하며 숫자 텍스트는 이름 일부이지 인덱스가 아닙니다. 성공하면 응답을 보내고 로컬 메뉴를 닫습니다. 일회성 hook은 성공 후에만 지우며 지속 hook은 유지합니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. WaitMenu

일회성 menu hooks를 최대 3개까지 등록합니다.

각 쌍은 _manager.AddMenuHook(prompt, choice, false)로 전송됩니다. 등록된 양식은 2/4/6 인수입니다. false는 일회용 hook를 나타내고; AutoMenu/2개의 인수 VendorMenu는 ​​상수 hook를 사용합니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `WaitMenu`.

#### 2. WaitMenu

각 쌍은 _manager.AddMenuHook(prompt, choice, false)로 전송됩니다. 등록된 양식은 2/4/6 인수입니다. false는 일회용 hook를 나타내고; AutoMenu/2개의 인수 VendorMenu는 ​​상수 hook를 사용합니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `WaitMenu`.

#### 3. ProcessMenuHooks

menu/choice 형식에서 manager는 대소문자를 무시하고 제목에 prompt를 포함한 첫 메뉴를 선택합니다. SessionMenu도 이름에 choice를 포함한 첫 항목을 선택합니다. 빈 문자열은 모두와 일치하며 숫자 텍스트는 이름 일부이지 인덱스가 아닙니다. 성공하면 응답을 보내고 로컬 메뉴를 닫습니다. 일회성 hook은 성공 후에만 지우며 지속 hook은 유지합니다.

menu/choice 형식에서 manager는 대소문자를 무시하고 제목에 prompt를 포함한 첫 메뉴를 선택합니다. SessionMenu도 이름에 choice를 포함한 첫 항목을 선택합니다. 빈 문자열은 모두와 일치하며 숫자 텍스트는 이름 일부이지 인덱스가 아닙니다. 성공하면 응답을 보내고 로컬 메뉴를 닫습니다. 일회성 hook은 성공 후에만 지우며 지속 hook은 유지합니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 기능 `ProcessMenuHooks`.

#### 4. TrySelectYokoItem

menu/choice 형식에서 manager는 대소문자를 무시하고 제목에 prompt를 포함한 첫 메뉴를 선택합니다. SessionMenu도 이름에 choice를 포함한 첫 항목을 선택합니다. 빈 문자열은 모두와 일치하며 숫자 텍스트는 이름 일부이지 인덱스가 아닙니다. 성공하면 응답을 보내고 로컬 메뉴를 닫습니다. 일회성 hook은 성공 후에만 지우며 지속 hook은 유지합니다.

menu/choice 형식에서 manager는 대소문자를 무시하고 제목에 prompt를 포함한 첫 메뉴를 선택합니다. SessionMenu도 이름에 choice를 포함한 첫 항목을 선택합니다. 빈 문자열은 모두와 일치하며 숫자 텍스트는 이름 일부이지 인덱스가 아닙니다. 성공하면 응답을 보내고 로컬 메뉴를 닫습니다. 일회성 hook은 성공 후에만 지우며 지속 hook은 유지합니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; 기능 `TrySelectYokoItem`.

#### 5. Select

menu/choice 형식에서 manager는 대소문자를 무시하고 제목에 prompt를 포함한 첫 메뉴를 선택합니다. SessionMenu도 이름에 choice를 포함한 첫 항목을 선택합니다. 빈 문자열은 모두와 일치하며 숫자 텍스트는 이름 일부이지 인덱스가 아닙니다. 성공하면 응답을 보내고 로컬 메뉴를 닫습니다. 일회성 hook은 성공 후에만 지우며 지속 hook은 유지합니다.

menu/choice 형식에서 manager는 대소문자를 무시하고 제목에 prompt를 포함한 첫 메뉴를 선택합니다. SessionMenu도 이름에 choice를 포함한 첫 항목을 선택합니다. 빈 문자열은 모두와 일치하며 숫자 텍스트는 이름 일부이지 인덱스가 아닙니다. 성공하면 응답을 보내고 로컬 메뉴를 닫습니다. 일회성 hook은 성공 후에만 지우며 지속 hook은 유지합니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; 기능 `Select`.

메뉴가 나타날 때까지 스크립트를 차단하지 않습니다. Hook는 관리자가 적절한 메뉴를 사용하여 소비합니다. 서버의 실행 결과는 반환되지 않습니다. 메뉴를 사용하려면 hooks - MenuHookPresent의 경우 WaitingMenu를 사용하세요.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 일회성 menu hooks를 최대 3개까지 등록합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 일회성 menu hooks를 최대 3개까지 등록합니다.

    # 일회성 menu hooks를 최대 3개까지 등록합니다.
    UO.WaitMenu("Craft", "Tools")
End Sub
```

**매개변수 및 실행 설명:**

- 일회성 menu hooks를 최대 3개까지 등록합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 일회성 menu hooks를 최대 3개까지 등록합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 각 쌍은 _manager.AddMenuHook(prompt, choice, false)로 전송됩니다. 등록 양식 -
    # 2/4/6 인수. false는 일회성 hook를 나타냅니다. AutoMenu/두 개의 인수 VendorMenu
    # 상수 hook를 사용합니다.

    # 각 쌍은 _manager.AddMenuHook(prompt, choice, false)로 전송됩니다. 등록된 양식은 2/4/6 인수입니다. false는 일회용 hook를 나타내고; AutoMenu/2개의 인수 VendorMenu는 ​​상수 hook를 사용합니다.
    UO.WaitMenu("Craft", "Tools", "Tools", "Shovel")
End Sub
```

**매개변수 및 실행 설명:**

- 각 쌍은 _manager.AddMenuHook(prompt, choice, false)로 전송됩니다. 등록된 양식은 2/4/6 인수입니다. false는 일회용 hook를 나타내고; AutoMenu/2개의 인수 VendorMenu는 ​​상수 hook를 사용합니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 일회성 menu hooks를 최대 3개까지 등록합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 메뉴가 나타날 때까지 스크립트를 차단하지 않습니다. Hook는 관리자가 적절한 메뉴를 사용하여 소비합니다.
    # 서버의 실행 결과는 반환되지 않습니다. 메뉴를 가지려면 WaitingMenu를 사용하세요.
    # hooks — MenuHookPresent.

    # 메뉴가 나타날 때까지 스크립트를 차단하지 않습니다. Hook는 관리자가 적절한 메뉴를 사용하여 소비합니다. 서버의 실행 결과는 반환되지 않습니다. 메뉴를 사용하려면 hooks - MenuHookPresent의 경우 WaitingMenu를 사용하세요.
    UO.WaitMenu("Craft", "Tools", "Tools", "Shovel", "Amount", "One")
    UO.Print(UO.MenuHookPresent())
End Sub
```

**매개변수 및 실행 설명:**

- 메뉴가 나타날 때까지 스크립트를 차단하지 않습니다. Hook는 관리자가 적절한 메뉴를 사용하여 소비합니다. 서버의 실행 결과는 반환되지 않습니다. 메뉴를 사용하려면 hooks - MenuHookPresent의 경우 WaitingMenu를 사용하세요.

---

[ru](API-UO-WaitMenu) · [en](API-UO-WaitMenu-en) · [uk](API-UO-WaitMenu-uk) · [de](API-UO-WaitMenu-de) · [fr](API-UO-WaitMenu-fr) · [it](API-UO-WaitMenu-it) · [es](API-UO-WaitMenu-es) · [zh-tw](API-UO-WaitMenu-zh-tw) · [ja](API-UO-WaitMenu-ja) · [ko](API-UO-WaitMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
