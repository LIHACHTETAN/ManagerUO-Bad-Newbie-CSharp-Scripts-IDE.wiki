# UO.GetStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

지정된 mobile에 서버 상태 요청을 보냅니다.

## 정확한 구문

```text
UO.GetStatus(id:Integer) -> Unit
UO.GetStatus(id:String) -> Unit
```

## 매개변수

- `id` — Serial 개체 또는 지원되는 이름 self/backpack/lasttarget/저장된 개체; 숫자 문자열과 0x 문자열은 runtime에서 허용됩니다.

## 반환값

Unit - 반환 값이 없습니다.

## 동작

- String-form은 GetObject를 통해 이름을 확인합니다. Integer 형식은 serial를 직접 전송합니다. Bridge는 GameActions.RequestMobileStatus(world,serial,true)를 호출합니다. 명령은 데이터를 반환하지 않으며 응답을 기다리지 않습니다. 월드 업데이트 이후 GetHP/GetMaxHP 및 기타 getters를 별도로 읽어보세요.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. GetStatus

지정된 mobile에 서버 상태 요청을 보냅니다. String-form은 GetObject를 통해 이름을 확인합니다. Integer 형식은 serial를 직접 전송합니다. Bridge는 GameActions.RequestMobileStatus(world,serial,true)를 호출합니다. 명령은 데이터를 반환하지 않으며 응답을 기다리지 않습니다. 월드 업데이트 이후 GetHP/GetMaxHP 및 기타 getters를 별도로 읽어보세요.

```csharp
public void GetStatus(string id) => GetStatus(GetObject(id));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetStatus`.

#### 2. GetStatus

`GetStatus` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `GetStatus`가 호출됩니다.

```csharp
public void GetStatus(int id) => bridge.GetStatus(id);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetStatus`.

#### 3. GetStatus

`GetStatus` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void GetStatus(int id)
        {
            Invoke(() => GameActions.RequestMobileStatus(_world, (uint)id, true));
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetStatus`.

외부 명령의 결과: Unit - 반환 값이 없습니다.


## 예제

### 귀하의 상태를 요청하세요

```vb
# 귀하의 상태를 요청하세요
#
# 지정된 mobile에 서버 상태 요청을 보냅니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 상태 요청은 응답을 기다리지 않고 전송됩니다.

    # 상태 요청은 응답을 기다리지 않고 전송됩니다.
    UO.GetStatus('self')
END SUB
```

**매개변수 및 실행 설명:**

- 상태 요청은 응답을 기다리지 않고 전송됩니다.

### serial 요청

```vb
# serial 요청
#
# 지정된 mobile에 서버 상태 요청을 보냅니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # Integer 양식은 동일한 요청을 보냅니다.

    # Integer 양식은 동일한 요청을 보냅니다.
    VAR id = UO.Self()
    UO.GetStatus(id)
END SUB
```

**매개변수 및 실행 설명:**

- Integer 양식은 동일한 요청을 보냅니다.

### 휴식 후 독서

```vb
# 휴식 후 독서
#
# 지정된 mobile에 서버 상태 요청을 보냅니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 일시 중지가 새로운 답변을 보장하지는 않습니다. getters는 현재 로컬 모델을 반환합니다.

    # 일시 중지가 새로운 답변을 보장하지는 않습니다. getters는 현재 로컬 모델을 반환합니다.
    UO.GetStatus('self')
    WAIT(500)
    UO.Print(STR(UO.GetHP())+'/'+STR(UO.GetMaxHP()))
END SUB
```

**매개변수 및 실행 설명:**

- 일시 중지가 새로운 답변을 보장하지는 않습니다. getters는 현재 로컬 모델을 반환합니다.

---

[ru](API-UO-GetStatus) · [en](API-UO-GetStatus-en) · [uk](API-UO-GetStatus-uk) · [de](API-UO-GetStatus-de) · [fr](API-UO-GetStatus-fr) · [it](API-UO-GetStatus-it) · [es](API-UO-GetStatus-es) · [zh-tw](API-UO-GetStatus-zh-tw) · [ja](API-UO-GetStatus-ja) · [ko](API-UO-GetStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
