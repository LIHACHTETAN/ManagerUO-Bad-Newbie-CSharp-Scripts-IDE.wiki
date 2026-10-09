# UO.ConsoleEntryUnicodeReply

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

MessageManager.SendServerPromptResponse를 통해 활성 서버 prompt에 텍스트로 응답합니다.

## 정확한 구문

```text
UO.ConsoleEntryUnicodeReply(Text:Any) -> Unit
```

## 매개변수

- `Text` — 문자열로 변환할 값입니다. 빈 문자열이 빈 응답으로 전송됩니다.

## 반환값

Unit - 반환 값이 없습니다.

## 동작

- 두 팀 모두 ReplyServerPrompt로 전송됩니다. 패키지 유형 ASCII/Unicode는 저장된 상태 server prompt를 기반으로 선택됩니다. 명령 이름은 별도의 인코딩을 강제하지 않습니다. 활성 prompt가 없으면 관리자는 응답을 보내지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

MessageManager.SendServerPromptResponse를 통해 활성 서버 prompt에 텍스트로 응답합니다. 이 단계에서는 `ReplyServerPrompt`가 호출됩니다. 두 팀 모두 ReplyServerPrompt로 향합니다. 패키지 유형 ASCII/Unicode는 저장된 상태 server prompt를 기반으로 선택됩니다. 명령 이름은 별도의 인코딩을 강제하지 않습니다. 활성 prompt가 없으면 관리자는 응답을 보내지 않습니다.

```csharp
case "consoleentryunicodereply": bridge.ReplyServerPrompt(Text(0)); return InjectionValue.Unit;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. ReplyServerPrompt

`ReplyServerPrompt` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void ReplyServerPrompt(string text) => Invoke(() => _world.MessageManager.SendServerPromptResponse(text ?? string.Empty));
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `ReplyServerPrompt`.

#### 3. SendServerPromptResponse

`SendServerPromptResponse` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void SendServerPromptResponse(string text)
        {
            if (PromptData.Prompt == ConsolePrompt.ASCII)
            {
                NetClient.Socket.Send_ASCIIPromptResponse(_world, text, text.Length < 1);
            }
            else if (PromptData.Prompt == ConsolePrompt.Unicode)
            {
                NetClient.Socket.Send_UnicodePromptResponse(_world, text, Settings.GlobalSettings.Language, text.Length < 1);
            }

            PromptData = default;
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/MessageManager.cs`; 기능 `SendServerPromptResponse`.

외부 명령의 결과: Unit - 반환 값이 없습니다.


## 예제

### 답장하다 prompt

```vb
# 답장하다 prompt
#
# MessageManager.SendServerPromptResponse를 통해 활성 서버 prompt에 텍스트로 응답합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 전송은 현재 서버 입력 요청을 나타냅니다.

    # 전송은 현재 서버 입력 요청을 나타냅니다.
    UO.ConsoleEntryUnicodeReply('reply')
END SUB
```

**매개변수 및 실행 설명:**

- 전송은 현재 서버 입력 요청을 나타냅니다.

### 빈 답변

```vb
# 빈 답변
#
# MessageManager.SendServerPromptResponse를 통해 활성 서버 prompt에 텍스트로 응답합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 빈 텍스트는 빈 응답으로 관리자에게 전송됩니다.

    # 빈 텍스트는 빈 응답으로 관리자에게 전송됩니다.
    UO.ConsoleEntryUnicodeReply('')
END SUB
```

**매개변수 및 실행 설명:**

- 빈 텍스트는 빈 응답으로 관리자에게 전송됩니다.

### 변수로부터의 응답

```vb
# 변수로부터의 응답
#
# MessageManager.SendServerPromptResponse를 통해 활성 서버 prompt에 텍스트로 응답합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 변수 이름은 선택한 형식 server prompt에 영향을 주지 않습니다.

    # 변수 이름은 선택한 형식 server prompt에 영향을 주지 않습니다.
    VAR reply = 'New item name'
    UO.ConsoleEntryUnicodeReply(reply)
END SUB
```

**매개변수 및 실행 설명:**

- 변수 이름은 선택한 형식 server prompt에 영향을 주지 않습니다.

---

[ru](API-UO-ConsoleEntryUnicodeReply) · [en](API-UO-ConsoleEntryUnicodeReply-en) · [uk](API-UO-ConsoleEntryUnicodeReply-uk) · [de](API-UO-ConsoleEntryUnicodeReply-de) · [fr](API-UO-ConsoleEntryUnicodeReply-fr) · [it](API-UO-ConsoleEntryUnicodeReply-it) · [es](API-UO-ConsoleEntryUnicodeReply-es) · [zh-tw](API-UO-ConsoleEntryUnicodeReply-zh-tw) · [ja](API-UO-ConsoleEntryUnicodeReply-ja) · [ko](API-UO-ConsoleEntryUnicodeReply-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
