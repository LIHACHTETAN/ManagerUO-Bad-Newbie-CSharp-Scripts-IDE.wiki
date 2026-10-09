# UO.VendorMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

판매자를 이용하거나 영구 menu hook를 등록합니다.

## 정확한 구문

```text
UO.VendorMenu(menu:Any, choice:Any) -> Unit
UO.VendorMenu(vendor:Any) -> Unit
```

## 매개변수

- `vendor` — 인수가 하나인 양식: 판매자 객체의 serial/별칭.
- `menu` — 두 개의 인수(제목과 요소 menu, 둘 다 텍스트)가 있는 양식입니다. 이것은 다른 작업입니다. 첫 번째 인수는 serial가 아닙니다.
- `choice` — 두 개의 인수(제목과 요소 menu, 둘 다 텍스트)가 있는 양식입니다. 이것은 다른 작업입니다. 첫 번째 인수는 serial가 아닙니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- 한 인수는 bridge.UseObject를 호출합니다. 두 인수는 bridge.AddMenuHook(menu,choice,true)를 호출합니다. 여기서 true는 hook 반복 가능을 의미합니다.
- 자동으로 구매하거나 판매하지 않습니다. 메뉴 열기 및 선택은 서버에 의해 결정됩니다. 등록된 hook는 취소될 때까지 다음 해당 메뉴에 유효합니다.
- menu/choice 형식에서 manager는 대소문자를 무시하고 제목에 prompt를 포함한 첫 메뉴를 선택합니다. SessionMenu도 이름에 choice를 포함한 첫 항목을 선택합니다. 빈 문자열은 모두와 일치하며 숫자 텍스트는 이름 일부이지 인덱스가 아닙니다. 성공하면 응답을 보내고 로컬 메뉴를 닫습니다. 일회성 hook은 성공 후에만 지우며 지속 hook은 유지합니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteLegacyManualAlias

판매자를 이용하거나 영구 menu hook를 등록합니다.

한 인수는 bridge.UseObject를 호출합니다. 두 인수는 bridge.AddMenuHook(menu,choice,true)를 호출합니다. 여기서 true는 hook 반복 가능을 의미합니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

#### 2. AddMenuHook

한 인수는 bridge.UseObject를 호출합니다. 두 인수는 bridge.AddMenuHook(menu,choice,true)를 호출합니다. 여기서 true는 hook 반복 가능을 의미합니다.

자동으로 구매하거나 판매하지 않습니다. 메뉴 열기 및 선택은 서버에 의해 결정됩니다. 등록된 hook는 취소될 때까지 다음 해당 메뉴에 유효합니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `AddMenuHook`.

#### 3. UseObject

자동으로 구매하거나 판매하지 않습니다. 메뉴 열기 및 선택은 서버에 의해 결정됩니다. 등록된 hook는 취소될 때까지 다음 해당 메뉴에 유효합니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `UseObject`.

#### 4. ProcessMenuHooks

menu/choice 형식에서 manager는 대소문자를 무시하고 제목에 prompt를 포함한 첫 메뉴를 선택합니다. SessionMenu도 이름에 choice를 포함한 첫 항목을 선택합니다. 빈 문자열은 모두와 일치하며 숫자 텍스트는 이름 일부이지 인덱스가 아닙니다. 성공하면 응답을 보내고 로컬 메뉴를 닫습니다. 일회성 hook은 성공 후에만 지우며 지속 hook은 유지합니다.

menu/choice 형식에서 manager는 대소문자를 무시하고 제목에 prompt를 포함한 첫 메뉴를 선택합니다. SessionMenu도 이름에 choice를 포함한 첫 항목을 선택합니다. 빈 문자열은 모두와 일치하며 숫자 텍스트는 이름 일부이지 인덱스가 아닙니다. 성공하면 응답을 보내고 로컬 메뉴를 닫습니다. 일회성 hook은 성공 후에만 지우며 지속 hook은 유지합니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 기능 `ProcessMenuHooks`.

#### 5. TrySelectYokoItem

menu/choice 형식에서 manager는 대소문자를 무시하고 제목에 prompt를 포함한 첫 메뉴를 선택합니다. SessionMenu도 이름에 choice를 포함한 첫 항목을 선택합니다. 빈 문자열은 모두와 일치하며 숫자 텍스트는 이름 일부이지 인덱스가 아닙니다. 성공하면 응답을 보내고 로컬 메뉴를 닫습니다. 일회성 hook은 성공 후에만 지우며 지속 hook은 유지합니다.

menu/choice 형식에서 manager는 대소문자를 무시하고 제목에 prompt를 포함한 첫 메뉴를 선택합니다. SessionMenu도 이름에 choice를 포함한 첫 항목을 선택합니다. 빈 문자열은 모두와 일치하며 숫자 텍스트는 이름 일부이지 인덱스가 아닙니다. 성공하면 응답을 보내고 로컬 메뉴를 닫습니다. 일회성 hook은 성공 후에만 지우며 지속 hook은 유지합니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; 기능 `TrySelectYokoItem`.

#### 6. Select

menu/choice 형식에서 manager는 대소문자를 무시하고 제목에 prompt를 포함한 첫 메뉴를 선택합니다. SessionMenu도 이름에 choice를 포함한 첫 항목을 선택합니다. 빈 문자열은 모두와 일치하며 숫자 텍스트는 이름 일부이지 인덱스가 아닙니다. 성공하면 응답을 보내고 로컬 메뉴를 닫습니다. 일회성 hook은 성공 후에만 지우며 지속 hook은 유지합니다.

menu/choice 형식에서 manager는 대소문자를 무시하고 제목에 prompt를 포함한 첫 메뉴를 선택합니다. SessionMenu도 이름에 choice를 포함한 첫 항목을 선택합니다. 빈 문자열은 모두와 일치하며 숫자 텍스트는 이름 일부이지 인덱스가 아닙니다. 성공하면 응답을 보내고 로컬 메뉴를 닫습니다. 일회성 hook은 성공 후에만 지우며 지속 hook은 유지합니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; 기능 `Select`.

자동으로 구매하거나 판매하지 않습니다. 메뉴 열기 및 선택은 서버에 의해 결정됩니다. 등록된 hook는 취소될 때까지 다음 해당 메뉴에 유효합니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 판매자를 이용하거나 영구 menu hook를 등록합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 판매자를 이용하거나 영구 menu hook를 등록합니다.

    # 판매자를 이용하거나 영구 menu hook를 등록합니다.
    If UO.Exists("lasttarget") Then
        UO.VendorMenu("lasttarget")
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 판매자를 이용하거나 영구 menu hook를 등록합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 판매자를 이용하거나 영구 menu hook를 등록합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 한 인수는 bridge.UseObject를 호출합니다. 두 개의 인수 호출
    # bridge.AddMenuHook(menu,choice,true), 여기서 true는 반복 가능한 hook를 의미합니다.

    # 한 인수는 bridge.UseObject를 호출합니다. 두 인수는 bridge.AddMenuHook(menu,choice,true)를 호출합니다. 여기서 true는 hook 반복 가능을 의미합니다.
    UO.VendorMenu("Vendor", "Buy")
End Sub
```

**매개변수 및 실행 설명:**

- 한 인수는 bridge.UseObject를 호출합니다. 두 인수는 bridge.AddMenuHook(menu,choice,true)를 호출합니다. 여기서 true는 hook 반복 가능을 의미합니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 판매자를 이용하거나 영구 menu hook를 등록합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 자동으로 구매하거나 판매하지 않습니다. 메뉴 열기 및 선택은 서버에 의해 결정됩니다.
    # 등록된 hook는 취소될 때까지 다음 해당 메뉴에 유효합니다.

    # 자동으로 구매하거나 판매하지 않습니다. 메뉴 열기 및 선택은 서버에 의해 결정됩니다. 등록된 hook는 취소될 때까지 다음 해당 메뉴에 유효합니다.
    UO.VendorMenu("Vendor", "Buy")
    UO.Print(UO.MenuHookPresent())
    UO.CancelMenu()
End Sub
```

**매개변수 및 실행 설명:**

- 자동으로 구매하거나 판매하지 않습니다. 메뉴 열기 및 선택은 서버에 의해 결정됩니다. 등록된 hook는 취소될 때까지 다음 해당 메뉴에 유효합니다.

---

[ru](API-UO-VendorMenu) · [en](API-UO-VendorMenu-en) · [uk](API-UO-VendorMenu-uk) · [de](API-UO-VendorMenu-de) · [fr](API-UO-VendorMenu-fr) · [it](API-UO-VendorMenu-it) · [es](API-UO-VendorMenu-es) · [zh-tw](API-UO-VendorMenu-zh-tw) · [ja](API-UO-VendorMenu-ja) · [ko](API-UO-VendorMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
