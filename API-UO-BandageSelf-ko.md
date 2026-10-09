# UO.BandageSelf

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

캐릭터를 wait-target로 배치하고 배낭에서 선택한 `0x0E21` 유형의 붕대를 사용합니다. 작업은 클라이언트에 의해 전송되고 서버에 의해 비동기적으로 실행됩니다.

## 정확한 구문

```text
UO.BandageSelf() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

`Unit`. 이 메서드는 치료 상태를 반환하지 않으며 붕대 감기가 완료될 때까지 기다리지 않습니다.

## 동작

- Runtime는 대상을 `Self`로 설정한 다음 배낭에서 hue와 가장 가깝게 일치하는 `0x0E21` 유형 항목을 검색하여 사용합니다. 붕대가 발견되지 않으면 검색 결과가 시스템 로그에 보고됩니다. 검색 결과는 호출 스크립트로 반환되지 않습니다. 캐릭터의 서버 상태에 따라 치료 가능성과 결과가 달라집니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. BandageSelf

캐릭터를 wait-target로 배치하고 배낭에서 선택한 `0x0E21` 유형의 붕대를 사용합니다. 작업은 클라이언트에 의해 전송되고 서버에 의해 비동기적으로 실행됩니다. Runtime는 대상을 `Self`로 설정한 다음 배낭에서 `0x0E21` 유형의 hue와 가장 가깝게 일치하는 항목을 검색하여 사용합니다. 붕대가 발견되지 않으면 검색 결과가 시스템 로그에 보고됩니다. 검색 결과는 호출 스크립트로 반환되지 않습니다. 캐릭터의 서버 상태에 따라 치료 가능성과 결과가 달라집니다.

```csharp
public void BandageSelf()
        {
            var foundBandages = FindType(new InjectionValue(0x0e21), new InjectionValue(0), new InjectionValue("my"));
            if (foundBandages != string.Empty)
            {
                WaitTargetSelf();
                UseObject(foundBandages);
            }
            else
                SystemMessage("No bandages found.");
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `BandageSelf`.

외부 명령 결과: `Unit`. 이 메서드는 치료 상태를 반환하지 않으며 붕대 감기가 완료될 때까지 기다리지 않습니다.


## 예제

### 배낭에 있는 붕대를 한 번 자신에게 사용하세요.

```vb
# 배낭에 있는 붕대를 한 번 자신에게 사용하세요.
#
# 캐릭터를 wait-target로 배치하고 배낭에서 선택한 `0x0E21` 유형의 붕대를 사용합니다. 작업은 클라이언트에 의해 전송되고 서버에 의해 비동기적으로
# 실행됩니다.
#
# `Unit`. 이 메서드는 치료 상태를 반환하지 않으며 붕대 감기가 완료될 때까지 기다리지 않습니다.

SUB Main()
    # 배낭에 있는 붕대를 한 번 자신에게 사용하세요.

    # 배낭에 있는 붕대를 한 번 자신에게 사용하세요.
    UO.BandageSelf()
END SUB
```

**매개변수 및 실행 설명:**

- 배낭에 있는 붕대를 한 번 자신에게 사용하세요.

### 먼저 연결을 확인한 다음 작업을 전달합니다. 통화는 치료가 끝날 때까지 기다리지 않습니다.

```vb
# 먼저 연결을 확인한 다음 작업을 전달합니다. 통화는 치료가 끝날 때까지 기다리지 않습니다.
#
# 캐릭터를 wait-target로 배치하고 배낭에서 선택한 `0x0E21` 유형의 붕대를 사용합니다. 작업은 클라이언트에 의해 전송되고 서버에 의해 비동기적으로
# 실행됩니다.
#
# `Unit`. 이 메서드는 치료 상태를 반환하지 않으며 붕대 감기가 완료될 때까지 기다리지 않습니다.

SUB Main()
    # 먼저 연결을 확인한 다음 작업을 전달합니다. 통화는 치료가 끝날 때까지 기다리지 않습니다.

    # 먼저 연결을 확인한 다음 작업을 전달합니다. 통화는 치료가 끝날 때까지 기다리지 않습니다.
    IF UO.Connected THEN
        UO.BandageSelf()
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 먼저 연결을 확인한 다음 작업을 전달합니다. 통화는 치료가 끝날 때까지 기다리지 않습니다.

### 이 시술에서는 붕대 사용만 보고할 뿐 치료 성공 여부는 보고하지 않습니다.

```vb
# 이 시술에서는 붕대 사용만 보고할 뿐 치료 성공 여부는 보고하지 않습니다.
#
# 캐릭터를 wait-target로 배치하고 배낭에서 선택한 `0x0E21` 유형의 붕대를 사용합니다. 작업은 클라이언트에 의해 전송되고 서버에 의해 비동기적으로
# 실행됩니다.
#
# `Unit`. 이 메서드는 치료 상태를 반환하지 않으며 붕대 감기가 완료될 때까지 기다리지 않습니다.

SUB ApplyBandage()
    # 이 시술에서는 붕대 사용만 보고할 뿐 치료 성공 여부는 보고하지 않습니다.
    UO.BandageSelf()
END SUB

SUB Main()
    # 이 시술에서는 붕대 사용만 보고할 뿐 치료 성공 여부는 보고하지 않습니다.

    ApplyBandage()
END SUB
```

**매개변수 및 실행 설명:**

- 이 시술에서는 붕대 사용만 보고할 뿐 치료 성공 여부는 보고하지 않습니다.

---

[ru](API-UO-BandageSelf) · [en](API-UO-BandageSelf-en) · [uk](API-UO-BandageSelf-uk) · [de](API-UO-BandageSelf-de) · [fr](API-UO-BandageSelf-fr) · [it](API-UO-BandageSelf-it) · [es](API-UO-BandageSelf-es) · [zh-tw](API-UO-BandageSelf-zh-tw) · [ja](API-UO-BandageSelf-ja) · [ko](API-UO-BandageSelf-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
