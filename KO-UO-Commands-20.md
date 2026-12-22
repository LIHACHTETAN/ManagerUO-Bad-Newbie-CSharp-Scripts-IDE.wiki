# UO 명령 20

<a name="entry-api-uo-messenger"></a>

[Українська](UO-Commands-23#entry-api-uo-messenger) · [Русский](RU-UO-Commands-23#entry-api-uo-messenger) · [English](EN-UO-Commands-18#entry-api-uo-messenger) · [Deutsch](DE-UO-Commands-19#entry-api-uo-messenger) · [Français](FR-UO-Commands-19#entry-api-uo-messenger) · [Italiano](IT-UO-Commands-19#entry-api-uo-messenger) · [Español](ES-UO-Commands-19#entry-api-uo-messenger) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-messenger) · [日本語](JA-UO-Commands-21#entry-api-uo-messenger) · [한국어](KO-UO-Commands-20#entry-api-uo-messenger)

<a name="entry-api-uo-messenger-uomessenger"></a>
## UO.Messenger

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-messenger-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.Messenger(object? provider);
```

문자 알림 및 Telegram, Discord 또는 Viber 메시지 수신을 위한 개체를 생성합니다. 예를 들어 스크립트는 리소스 수집 종료를 알리거나 미리 지정된 사용자의 중지 요청을 확인할 수 있습니다. 개체를 생성해도 아직 봇에 연결되지 않으며 아무 것도 보내지 않습니다.

<a name="entry-api-uo-messenger-매개변수"></a>
### 매개변수

- `provider` - string: "전보", "디스코드" 또는 "바이버"; 경우는 중요하지 않습니다. 다른 값은 오류를 발생시킵니다.

<a name="entry-api-uo-messenger-반환값"></a>
### 반환값

개체 Messenger. 이것은 bool도 아니고 ID도 아닙니다. ID 이 개체의 메시지, 보낸 사람 및 채팅은 항상 string입니다. 문자열과 비교하고 Convert.ToInt32/Convert.ToDouble를 통해 변환하지 마세요.

<a name="entry-api-uo-messenger-동작"></a>
### 동작

- `Provider() → string`; `Connected() → 1/0` (true/false) : 벤더 및 최종 승인 확인 결과. Connected는 현재 인터넷 가용성을 보장하지 않습니다.
- `Connect(token) → null`: 봇 토큰을 확인합니다. `ConnectFromFile(path) → null`: 파일에서 최대 1024 바이트까지 UTF-8 토큰을 읽습니다. 상대 경로는 현재 스크립트 폴더에서 계산됩니다. 다시 연결하려면 Disconnect가 필요합니다. Try/Catch를 통해 오류를 포착할 수 있습니다.
- `Disconnect() → null`: 로컬 수신을 중지하고 토큰과 커서를 지웁니다. 개체를 다시 연결할 수 있습니다. `Dispose() → null`: 개체를 완전히 닫습니다.
- `SendMessage(text, recipient) → string`: ID 메시지를 받았습니다. 매개변수 - 텍스트 및 문자열 채팅 ID 텔레그램, 채널 ID Discord 또는 ID Viber 가입자. 길이 제한: 각각 4096/2000/7000; 또한 Viber JSON ≤30000 바이트입니다. 빈 텍스트는 금지됩니다. Discord는 모든 사람/역할에 대한 언급을 생성하지 않습니다.
- `WatchChannel(channelId) → null`: Discord는 현재 마지막 메시지를 기억하고 다음 메시지만 읽습니다. `WatchChannel(channelId, afterMessageId) → null`: 주어진 문자열 ID 다음에 시작합니다. '0'에는 기록이 포함됩니다. 개체당 최대 32 채널.
- `Receive(timeoutSeconds) → Array`; `Receive()`: 0 시간 초과. 범위 0..20 초; 빈 배열은 사용 가능한 문자 메시지가 없음을 의미합니다. Telegram은 long 폴링을 사용하고, Discord는 선택한 채널을 폴링하고, Viber는 웹훅 대기열을 읽습니다. 네트워크 요청에는 최대 30초가 소요될 수 있습니다.
- 각 MessengerMessage: `Id()`, `SenderId()`, `SenderName()`, `ChatId()`, `Text()` → string. 채널의 텔레그램 게시물에는 SenderId이 없을 수 있습니다. 첨부 파일, 텍스트가 아닌 이벤트, 봇의 Discord 메시지는 반환되지 않습니다.
- `RetryAfter() → int`: 서비스 제한 후 대기 시간(초)입니다. 이 기간이 만료되기 전에는 새로운 HTTP 요청이 실행되지 않습니다. 실패 후 전송은 자동으로 반복되지 않습니다. 서버가 이미 메시지를 받았을 수도 있습니다.
- `StartReceiver(localPort, publicHttpsUrl) → int`: Viber 전용; port 1..65535, 사용 중인 로컬 포트를 반환합니다. 공개 HTTPS-주소는 /viber/로 끝나고 미리 원래 본문과 서명 헤더를 사용하여 POST를 127.0.0.1:port/viber/로 전달해야 합니다. 이 메서드는 Viber에 웹훅을 등록합니다.
- 개인 계정 비밀번호가 아닌 봇 토큰이 필요합니다. 기존 웹훅이 있는 텔레그램은 제거하지 않고 거부됩니다. Discord에는 채널 읽기/전송 권한이 필요하며 액세스 가능한 텍스트를 위해서는 MESSAGE_CONTENT가 필요합니다. Viber는 구독한 사용자에게 보냅니다.
- 수신은 전체 스택을 구문 분석한 후에만 커서를 저장합니다. Telegram/Discord는 요청당 최대 100 항목을 반환합니다. 후속 패킷에 대해 다시 수신을 호출하십시오. 두 번째 논쟁이 없는 불일치 WatchChannel는 이전 이야기를 건너뜁니다.
- Viber는 소스 본문의 HMAC-SHA256을 확인합니다. 대기열 - 100 메시지, 반복되는 ID는 마지막 2048 전달에 대해 저장됩니다. 오버플로는 서비스별 재시도를 위해 HTTP 503를 제공합니다. Content-Length가 있는 HTTPS 프록시가 필요합니다. 로컬 입력에 대한 청크 요청은 거부됩니다.
- 토큰은 Connect 프로필, 오류 텍스트 또는 인수 기록에 기록되지 않습니다. 디버거에 표시되는 스크립트 변수에 저장하지 않으려면 ConnectFromFile를 사용하세요. 토큰 파일을 게시하지 마십시오.
- 프로시저 내부에 개체를 만듭니다. 동시에 32 이하; /Dispose를 사용하면 더 일찍 해제됩니다. 스크립트가 완료되거나 실패하거나 중지되면 모든 메신저 개체가 닫힙니다. Viber 수신기를 닫아도 서비스에서 웹훅이 삭제되지는 않습니다.
- 이것은 텍스트 인터페이스입니다. 수신된 텍스트를 코드로 실행하지 않으며 게임 계정을 연결하지 않습니다. 보낸 사람을 신뢰하기 위한 조건은 스크립트 자체에서 설정됩니다.

<a name="entry-api-uo-messenger-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-messenger-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

```csharp
dynamic messenger = UO.Messenger("telegram");
UO.Print(messenger.Provider());
messenger.Dispose();
```

<a name="entry-api-uo-messenger-1-텔레그램-작업-완료-후-알림---직접-스크립트"></a>
#### 1. 텔레그램: 작업 완료 후 알림 - 직접 스크립트

**매개변수와 실행 흐름:**

- telegram-token.txt를 스크립트 옆에 놓고 12345678를 채팅 ID로 바꾸세요. 이 예에서는 하나의 알림을 보내고 ID 문자열을 반환합니다. 서버 응답을 수신한다고 해서 사람이 읽은 내용을 확인하는 것은 아닙니다.
- 자신만의 봇 설정이 필요합니다. 예제는 로컬 테스트 답변으로 테스트됩니다. 실제 사용자에게 전송되지 않았습니다.

```csharp
var bot = UO.Messenger("telegram");
using (var resource = bot)
{
    bot.ConnectFromFile("telegram-token.txt");
    var messageId = bot.SendMessage("Harvest finished", "12345678");
    return messageId;
}
```

<a name="entry-api-uo-messenger-2-discord-선택한-사용자의-요청-중지---스크립트-기능"></a>
#### 2. Discord: 선택한 사용자의 요청 중지 - 스크립트 기능

**매개변수와 실행 흐름:**

- 채널과 ID 허용된 발신자를 입력하세요. true 이 수표가 그 사람으로부터 문자 중지를 받았다는 의미입니다. 예제 자체는 움직임을 멈추지 않습니다. 이 결과는 귀하의 듀티 사이클 조건에서 사용될 수 있습니다.
- 자신만의 봇 설정이 필요합니다. 예제는 로컬 테스트 답변으로 테스트됩니다. 실제 사용자에게 전송되지 않았습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bot = UO.Messenger("discord");
    using (var resource = bot)
    {
        bot.ConnectFromFile("discord-token.txt");
        bot.WatchChannel("123456789012345678");
        var messages = bot.Receive(5);
        foreach (var message in messages)
        {
            if (Truth(message.SenderId() == "987654321098765432") && Truth(Convert.ToString(TrimText(message.Text())) == "stop"))
            {
                return true;
            }
        }

        return false;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

<a name="entry-api-uo-messenger-3-json-파일에서-수신기-설정-로드---스크립트-클래스"></a>
#### 3. JSON 파일에서 수신기 설정 로드 - 스크립트 클래스

**매개변수와 실행 흐름:**

- System.Text.Json은 로컬 포트/publicUrl를 읽습니다. 토큰은 별도의 로컬 파일에 저장됩니다. 이 예에서는 실제 디스패치가 수행되지 않습니다. 임의의 수신 텍스트가 아닌 신뢰할 수 있는 SenderId이 확인되었습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var settingsDocument = System.Text.Json.JsonDocument.Parse(System.IO.File.ReadAllText("viber-settings.json"));
        using (settingsDocument)
        {
            var settings = settingsDocument.RootElement;
            var bot = UO.Messenger("viber");
            using (var resource = bot)
            {
                bot.ConnectFromFile("viber-token.txt");
                bot.StartReceiver(settings.GetProperty("port").GetInt32(), settings.GetProperty("publicUrl").GetString());
                var messages = bot.Receive(5);
                foreach (var message in messages)
                {
                    if (Truth(message.SenderId() == "trusted-subscriber-id"))
                    {
                        return message.Text();
                    }
                }

                return "";
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-messenger-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-messenger-uomessengerprovider--uomessengerstring"></a>
#### `UO.Messenger(provider)` — `UO.Messenger(String)`

**매개변수:** `provider` (String)

**결과:** `dynamic` / `Object`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionRuntime.CreateMessenger`](KO-Runtime-Helpers-E#helper-e67c5ad95c8134c0).

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private InjectionObject CreateMessenger(string provider)
        {
            var owner=NativeScriptResourceScope.Current??throw new StatementFailedException("Create messenger objects inside an active C# script execution.");owner.Checkpoint();
            var client=MessengerFactory!=null?MessengerFactory(provider,()=>owner.Cancellation,owner.Checkpoint):new Messaging.MessengerClient(provider,()=>owner.Cancellation,owner.Checkpoint);
            var resource=new MessengerObject(client,owner.Forget,file=>Path.GetFullPath(Path.Combine(paths.ScriptPath??string.Empty,file)));owner.Track(resource);return resource;
        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-mobilecanberenamed"></a>

[Українська](UO-Commands-23#entry-api-uo-mobilecanberenamed) · [Русский](RU-UO-Commands-23#entry-api-uo-mobilecanberenamed) · [English](EN-UO-Commands-18#entry-api-uo-mobilecanberenamed) · [Deutsch](DE-UO-Commands-19#entry-api-uo-mobilecanberenamed) · [Français](FR-UO-Commands-20#entry-api-uo-mobilecanberenamed) · [Italiano](IT-UO-Commands-19#entry-api-uo-mobilecanberenamed) · [Español](ES-UO-Commands-19#entry-api-uo-mobilecanberenamed) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-mobilecanberenamed) · [日本語](JA-UO-Commands-21#entry-api-uo-mobilecanberenamed) · [한국어](KO-UO-Commands-20#entry-api-uo-mobilecanberenamed)

<a name="entry-api-uo-mobilecanberenamed-uomobilecanberenamed"></a>
## UO.MobileCanBeRenamed

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-mobilecanberenamed-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.MobileCanBeRenamed(object? mobID);
```

mobile 이름을 바꿀 수 있는 클라이언트의 알려진 표시를 확인합니다.

<a name="entry-api-uo-mobilecanberenamed-매개변수"></a>
### 매개변수

- `mobID` — 특정 개체의 필수 serial/ID: int, 16진수 문자열 또는 별칭 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 또는 이름 AddObject. 이것은 graphic/type이 아닙니다. 지정되지 않은 이름은 0로 해석됩니다. 이 명령은 새 대상을 열지 않습니다. 인수는 필수입니다. 직접 self를 통과하세요.

<a name="entry-api-uo-mobilecanberenamed-반환값"></a>
### 반환값

int 1 - 로드됨 mobile에는 IsRenamable 속성이 있습니다. int 0 - 속성이 누락되었거나 개체가 mobile가 아니거나 알 수 없거나 삭제되었습니다. 예를 들어 애완동물에 대한 마지막 서버 권한입니다. 이 명령은 개체의 이름을 바꾸지 않으며 후속 요청이 서버에서 수락된다는 것을 보장하지 않습니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-mobilecanberenamed-동작"></a>
### 동작

- 로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동할 필요도 없습니다.
- 결과는 읽는 순간을 가리킨다. UO.Wait 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.
- 예를 들어 애완동물에 대한 마지막 서버 권한입니다. 이 명령은 개체의 이름을 바꾸지 않으며 후속 요청이 서버에서 수락된다는 것을 보장하지 않습니다.

<a name="entry-api-uo-mobilecanberenamed-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-mobilecanberenamed-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.MobileCanBeRenamed("self");
UO.Print("MobileCanBeRenamed: " + Convert.ToString(result));
```

<a name="entry-api-uo-mobilecanberenamed-1-자신의-상태를-확인하세요---직접-스크립트"></a>
#### 1. 자신의 상태를 확인하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- self 인수는 해당 문자를 명시적으로 선택합니다. 상태 - 1/0에만 해당됩니다.
- 예를 들어 애완동물에 대한 마지막 서버 권한입니다. 이 명령은 개체의 이름을 바꾸지 않으며 후속 요청이 서버에서 수락된다는 것을 보장하지 않습니다.

```csharp
var state = UO.MobileCanBeRenamed("self");
if (Truth(state))
{
    UO.Print("Rename permission flag is present");
}
else
{
    UO.Print("Rename permission flag is absent");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-mobilecanberenamed-2-선택됨-확인-mobile---스크립트-기능"></a>
#### 2. 선택됨 확인 mobile - 스크립트 기능

**매개변수와 실행 흐름:**

- IsNpc 제목 및 알 수 없는 개체는 제외됩니다. target은 변경되는 lasttarget에 대한 실시간 참조가 아닌 단일 serial을 저장합니다.
- 결과는 IsRenamable 필드를 참조합니다. 클라이언트가 적절한 상태를 수신한 후에만 데이터가 업데이트됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.MobileCanBeRenamed(target);
        UO.Print("Selected mobile state 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-mobilecanberenamed-3-일시-중지-전과-후의-상태-비교---스크립트-클래스"></a>
#### 3. 일시 중지 전과 후의 상태 비교 - 스크립트 클래스

**매개변수와 실행 흐름:**

- UO.Wait(500) — 밀리초 단위로 일시 중지됩니다. 이후에는 mobile이 여전히 존재하는지 별도로 확인합니다.
- 두 이미지가 비교됩니다. 중간 변경 사항이 누락될 수 있으며 이는 서버 이벤트에 대한 지속적인 구독이 아닙니다.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.IsNPC(target)))
        {
            var before = UO.MobileCanBeRenamed(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.MobileCanBeRenamed(target);
                if (Truth(before != after))
                {
                    UO.Print("Flag changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
                }
            }
            else
            {
                UO.Print("Mobile left the local world");
            }
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-mobilecanberenamed-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-mobilecanberenamed-uomobilecanberenamedmobid--uomobilecanberenamedany"></a>
#### `UO.MobileCanBeRenamed(mobID)` — `UO.MobileCanBeRenamed(Any)`

**매개변수:** `mobID` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-4#helper-4af8e6f6754d7046).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CanChangeName`](KO-Runtime-Helpers-4#helper-44335a6fff696da5): `bridge.CanChangeName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "mobilecanberenamed": return new InjectionValue(bridge.CanChangeName(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-morph"></a>

[Українська](UO-Commands-23#entry-api-uo-morph) · [Русский](RU-UO-Commands-23#entry-api-uo-morph) · [English](EN-UO-Commands-18#entry-api-uo-morph) · [Deutsch](DE-UO-Commands-19#entry-api-uo-morph) · [Français](FR-UO-Commands-20#entry-api-uo-morph) · [Italiano](IT-UO-Commands-19#entry-api-uo-morph) · [Español](ES-UO-Commands-19#entry-api-uo-morph) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-morph) · [日本語](JA-UO-Commands-21#entry-api-uo-morph) · [한국어](KO-UO-Commands-20#entry-api-uo-morph)

<a name="entry-api-uo-morph-uomorph"></a>
## UO.Morph

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-morph-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Morph(object? @type);
```

현재 캐릭터의 graphic를 로컬에서 변경합니다.

<a name="entry-api-uo-morph-매개변수"></a>
### 매개변수

- `type` - int body graphic 또는 ResolveType로 해결된 문자열 type. 0는 첫 번째 Morph에 저장된 graphic을 복원합니다. 0이 아닌 숫자는 ushort로 줄어듭니다.

<a name="entry-api-uo-morph-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-morph-동작"></a>
### 동작

- Bridge.Morph 플레이어가 없으면 아무 것도 변경되지 않습니다. 처음 호출되면 _originalGraphic을 저장한 다음 Player.Graphic에 할당합니다. 플레이어가 없어도 런타임 업데이트 ticksAnim=Timer.
- 이는 서버 변신이나 종족/사용 가능 스킬의 변화가 아닌 로컬 모습입니다. ushort 외부의 값은 이 브리지 기능으로 확인되지 않으며 16 비트로 감소됩니다.

<a name="entry-api-uo-morph-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-morph-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.Morph");
UO.Morph("0x0190");
```

<a name="entry-api-uo-morph-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 현재 캐릭터의 graphic를 로컬에서 변경합니다.

```csharp
UO.Morph("0x0190");
```

<a name="entry-api-uo-morph-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- Bridge.Morph 플레이어가 없으면 아무 것도 변경되지 않습니다. 처음 호출되면 _originalGraphic을 저장한 다음 Player.Graphic에 할당합니다. 플레이어가 없어도 런타임 업데이트 ticksAnim=Timer.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Morph(0);
    return null;
}
```

<a name="entry-api-uo-morph-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이는 서버 변신이나 종족/사용 가능 스킬의 변화가 아닌 로컬 모습입니다. ushort 외부의 값은 이 브리지 기능으로 확인되지 않으며 16 비트로 감소됩니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.Morph("0x0190");
        UO.Wait(500);
        UO.Morph(0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-morph-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-morph-uomorphtype--uomorphinteger"></a>
#### `UO.Morph(type)` — `UO.Morph(Integer)`

**매개변수:** `type` (Integer/String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Morph`](KO-Runtime-Helpers-6#helper-602327d3972ac4dc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Morph`](KO-Runtime-Helpers-1#helper-1cd0af3bc01b64c1): `bridge.Morph(type)`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](KO-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void Morph(int type)

        {

            bridge.Morph(type);

            ticksAnim = Timer();

        }
```

<a name="entry-api-uo-morph-uomorphtype--uomorphstring"></a>
#### `UO.Morph(type)` — `UO.Morph(String)`

**매개변수:** `type` (Integer/String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Morph`](KO-Runtime-Helpers-5#helper-5a9beab88b0c9f6f).
- [`InjectionScript.Runtime.InjectionApiUO.Morph`](KO-Runtime-Helpers-6#helper-602327d3972ac4dc): `Morph(ResolveType(type))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1): `ResolveType(type)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void Morph(string type) => Morph(ResolveType(type));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-moveboat"></a>

[Українська](UO-Commands-23#entry-api-uo-moveboat) · [Русский](RU-UO-Commands-23#entry-api-uo-moveboat) · [English](EN-UO-Commands-18#entry-api-uo-moveboat) · [Deutsch](DE-UO-Commands-19#entry-api-uo-moveboat) · [Français](FR-UO-Commands-20#entry-api-uo-moveboat) · [Italiano](IT-UO-Commands-19#entry-api-uo-moveboat) · [Español](ES-UO-Commands-19#entry-api-uo-moveboat) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-moveboat) · [日本語](JA-UO-Commands-21#entry-api-uo-moveboat) · [한국어](KO-UO-Commands-20#entry-api-uo-moveboat)

<a name="entry-api-uo-moveboat-uomoveboat"></a>
## UO.MoveBoat

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-moveboat-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.MoveBoat(object? direction, object? speed);
```

보트의 방향과 속도를 요청합니다.

<a name="entry-api-uo-moveboat-매개변수"></a>
### 매개변수

- `direction` - int, 낮은 3 비트는 방향을 설정합니다. 0..7: N,NE,E,SE,S,SW,W,NW.
- `speed` - int, 0..255로 제한되고 byte로 축소됩니다. 0—중지 요청. 셀/초 단위의 속도가 아닌 프로토콜 코드입니다.

<a name="entry-api-uo-moveboat-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-moveboat-동작"></a>
### 동작

- Bridge.MoveBoat는 BoatMovingManager.MoveRequest((Direction)(방향&7), 클램프(속도,0,255))를 호출합니다. 현재 보트 및 제어 권한은 클라이언트/서버에 의해 결정됩니다.
- 패스파인더를 통해 캐릭터를 이동하지 않고, 발걸음을 기다리지 않으며, 보트 좌표를 반환하지 않습니다. 서버가 요청을 거부할 수 있습니다.

<a name="entry-api-uo-moveboat-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-moveboat-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.MoveBoat");
UO.MoveBoat(0, 1);
```

<a name="entry-api-uo-moveboat-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 보트의 방향과 속도를 요청합니다.

```csharp
UO.MoveBoat(0, 1);
```

<a name="entry-api-uo-moveboat-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- Bridge.MoveBoat는 BoatMovingManager.MoveRequest((Direction)(방향&7), 클램프(속도,0,255))를 호출합니다. 현재 보트 및 제어 권한은 클라이언트/서버에 의해 결정됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.MoveBoat(2, 1);
    UO.Wait(500);
    UO.StopBoat();
    return null;
}
```

<a name="entry-api-uo-moveboat-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 패스파인더를 통해 캐릭터를 이동하지 않고, 발걸음을 기다리지 않으며, 보트 좌표를 반환하지 않습니다. 서버가 요청을 거부할 수 있습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.MoveBoat(0, 0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-moveboat-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-moveboat-uomoveboatdirection-speed--uomoveboatanyany"></a>
#### `UO.MoveBoat(direction, speed)` — `UO.MoveBoat(Any,Any)`

**매개변수:** `direction` (Any), `speed` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-7#helper-7779ba0956bfcc20).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveBoat`](KO-Runtime-Helpers-3#helper-325b0fc7a7004202): `bridge.MoveBoat(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "moveboat": bridge.MoveBoat(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-moveitem"></a>

[Українська](UO-Commands-23#entry-api-uo-moveitem) · [Русский](RU-UO-Commands-23#entry-api-uo-moveitem) · [English](EN-UO-Commands-18#entry-api-uo-moveitem) · [Deutsch](DE-UO-Commands-19#entry-api-uo-moveitem) · [Français](FR-UO-Commands-20#entry-api-uo-moveitem) · [Italiano](IT-UO-Commands-19#entry-api-uo-moveitem) · [Español](ES-UO-Commands-19#entry-api-uo-moveitem) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-moveitem) · [日本語](JA-UO-Commands-21#entry-api-uo-moveitem) · [한국어](KO-UO-Commands-20#entry-api-uo-moveitem)

<a name="entry-api-uo-moveitem-uomoveitem"></a>
## UO.MoveItem

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-moveitem-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.MoveItem(object? id);
int UO.MoveItem(object? id, object? amount);
int UO.MoveItem(object? id, object? amount, object? targetContainer);
int UO.MoveItem(object? item, object? amount, object? container, object? x);
int UO.MoveItem(object? item, object? amount, object? container, object? x, object? y);
int UO.MoveItem(object? id, object? amount, object? targetContainer, object? x, object? y, object? z);
int UO.MoveItem(object? item, object? amount, object? container, object? x, object? y, object? z, object? timeout);
int UO.MoveItem(object? item, object? amount, object? container, object? x, object? y, object? z, object? timeout, object? waitConfirmation);
```

serial로 하나의 특정 아이템/스택을 운반합니다. 포획하여 컨테이너나 땅에 떨어뜨립니다.

<a name="entry-api-uo-moveitem-매개변수"></a>
### 매개변수

- `id` — 특정 항목/문자의 일련번호: 숫자, 16진수/10진수 문자열, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus 또는 저장된 이름 AddObject. 이것은 type이 아닙니다. 개체를 로드해야 합니다. 작업 전에 Exists를 확인하세요.
- `item` — 특정 항목/문자의 일련번호: 숫자, 16진수/10진수 문자열, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus 또는 저장된 이름 AddObject. 이것은 type이 아닙니다. 개체를 로드해야 합니다. 작업 전에 Exists를 확인하세요.
- `amount` — 한 스택 안에 있는 단위 수입니다. 0 또는 음수 값은 전체 스택을 의미합니다. 긍정적인 것은 사용 가능한 수량에 의해 제한됩니다. MassMove를 제한하는 것은 스택 수가 아닙니다. 기본값은 0입니다.
- `targetContainer` — 컨테이너의 일련번호 또는 세트 이름 AddObject; backpack/self/my 배낭을 선택하고, receiving/catchbag - SetCatchBag를 선택하고, 배낭이 없으면 배낭을 선택합니다. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus는 올바른 컨테이너로 확인되면 유효합니다. ground 또는 0는 토지를 명시적으로 선택합니다. -1—동일한 배낭 선택기. 알 수 없거나 지정되지 않은 이름으로 인해 항목이 캡처되기 전에 오류가 발생합니다. 목적지 인수가 없으면 배낭이 사용됩니다.
- `container` — 컨테이너의 일련번호 또는 세트 이름 AddObject; backpack/self/my 배낭을 선택하고, receiving/catchbag - SetCatchBag를 선택하고, 배낭이 없으면 배낭을 선택합니다. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus는 올바른 컨테이너로 확인되면 유효합니다. ground 또는 0는 토지를 명시적으로 선택합니다. -1—동일한 배낭 선택기. 알 수 없거나 지정되지 않은 이름으로 인해 항목이 캡처되기 전에 오류가 발생합니다. 목적지 인수가 없으면 배낭이 사용됩니다.
- `x` — 컨테이너 포함 — 검프에 X, 기본값 65535(자동). 지상에 있을 때 - 월드 X, 기본 캐릭터 X.
- `y` - Y 검프 또는 세계 Y; 기본값은 컨테이너의 경우 65535, 랜드의 경우 Y 문자입니다.
- `z` — 기본적으로 컨테이너의 높이는 0 또는 지면에 있는 캐릭터의 Z입니다.
- `timeout` — 일곱 번째 인수: 최대 대기 시간(ms), 기본값 1000; 음수 값은 0와 같습니다. 여덟 번째 waitConfirmation=true에만 사용됩니다.
- `waitConfirmation` — 여덟 번째 인수: true/1에는 관찰된 세계 변화에 대한 기대가 포함됩니다. false/0(기본값)은 요청 전송 결과를 반환합니다.

<a name="entry-api-uo-moveitem-반환값"></a>
### 반환값

int 1 — 클라이언트가 캡처 및 재설정 요청을 수락했습니다. 0—요청을 완료할 수 없습니다. waitConfirmation=true 경우 컨테이너/좌표의 관찰 가능한 변경 또는 원래 스택의 감소가 추가로 필요합니다. 이는 새로운 스택의 serial도 아니고 전송된 아이템의 개수도 아닙니다. 서버 운영을 거부할 수 있습니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-moveitem-동작"></a>
### 동작

- 1부터 8까지의 모든 인수 길이가 지원됩니다. x가 주어지면 y/z를 생략할 수 있습니다. 설명된 기본값이 사용됩니다.
- 알려진 대상 이름은 캡처 전에 확인됩니다. 접지의 경우 명시적으로 ground/0를 사용하세요. 이름에 오타가 있어도 해당 항목을 바닥에 던져서는 안 됩니다.
- 아이템은 상자, 가방 또는 배낭에 있을 수 있습니다. ground는 원래 컨테이너에 관계없이 지상에 목적지를 설정합니다. 첫 번째 인수는 가슴이나 type가 아닌 항목 자체의 serial을 지정합니다. 팀은 태클 자체를 수행합니다. 먼저 마우스로 항목을 잡을 필요가 없습니다.
- DropCheckCoord가 켜지면 2셀을 넘어 땅에 투기가 거부됩니다. 서버는 추가로 공간 가용성을 확인합니다. X/Y - 검프 픽셀이 아닌 셀을 매핑합니다. Z—네거티브를 포함한 선택한 표면의 높이. 컨테이너의 경우 X/Y는 여전히 용기 내부의 장소를 의미합니다.
- 확인을 기다리는 것은 클라이언트 세계의 상태를 사용합니다. 부분 스택의 경우 수량 감소, 전체의 경우 컨테이너, 지상의 경우 또 다른 X/Y/Z. 컨테이너 내부에서 검프의 정확한 위치는 이러한 예상으로 확인되지 않습니다. 스택이 사라지거나 병합되면 확인이 복잡해질 수 있습니다.
- 이는 별도의 거래 ID 확인이 아닙니다. 항목이 이미 동일한 컨테이너에 있는 경우 컨테이너를 일치한다고 해서 Gump 내에서 새로운 이동이 증명되지는 않습니다.

<a name="entry-api-uo-moveitem-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-moveitem-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.MoveItem("lasttarget");
UO.Print("MoveItem: " + Convert.ToString(result));
```

<a name="entry-api-uo-moveitem-1-배낭-속-아이템-전체가-다이렉트-스크립트입니다"></a>
#### 1. 배낭 속 아이템 전체가 다이렉트 스크립트입니다

**매개변수와 실행 흐름:**

- 전리품 - 이름 AddObject; 금액이 누락되었으며 0과 같습니다. 목적지는 배낭입니다.
- 특정 유형의 모든 항목이 아닌 하나의 항목/스택이 전송됩니다.

```csharp
var ok = UO.MoveItem("loot");
UO.Print("Move request: " + Convert.ToString(ok));
```

<a name="entry-api-uo-moveitem-2-특정-가슴-위치에-대한-스택의-일부---스크립트-기능"></a>
#### 2. 특정 가슴 위치에 대한 스택의 일부 - 스크립트 기능

**매개변수와 실행 흐름:**

- amount=10 한 스택의 단위, chest는 컨테이너의 이름, x/y=60/70, 검프 내부, z=0.
- 수량에 MassMove에서 채택한 "10스택" 값이 없습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.MoveItem("loot", 10, "chest", 60, 70, 0);
    return null;
}
```

<a name="entry-api-uo-moveitem-3-캐릭터-아래-토지는-시나리오-클래스입니다"></a>
#### 3. 캐릭터 아래 토지는 시나리오 클래스입니다.

**매개변수와 실행 흐름:**

- ground는 토지를 명시적으로 선택합니다. 누락된 X/Y/Z는 캐릭터에서 가져옵니다.
- 다른 지점의 경우 범위와 DropCheckCoord를 고려하여 세계 좌표를 전달합니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var ok = UO.MoveItem("loot", 0, "ground");
        return null;
    }
}
```

<a name="entry-api-uo-moveitem-4-가슴부터-캐릭터-옆-땅바닥까지---직접-대본"></a>
#### 4. 가슴부터 캐릭터 옆 땅바닥까지 - 직접 대본

**매개변수와 실행 흐름:**

- ground_item - 선택한 아이템을 열린 상자에 serial 저장합니다. 원래 상자는 별도의 매개변수로 전달되지 않습니다. amount=0는 전체 스택을 가져옵니다. 예를 들어, 10는 이 스택의 최대 10개 단위를 차지합니다.
- ground는 토지를 명확하게 선택합니다. x/y — 문자로부터 X를 따라 한 셀에 있는 셀의 절대 좌표입니다. z는 문자에서 따온 것이며 인접한 표면의 높이가 같은 경우에 적합합니다. 계단, 테이블, 기타 바닥에 원하는 표면의 실제 Z를 설정하세요.
- sent=1는 클라이언트가 요청을 보내는 것을 의미합니다. 여덟 번째 매개변수가 없으면 서버 확인이 예상되지 않습니다. 0 값은 요청이 실패했음을 의미합니다. 이것은 숫자 플래그입니다 int 1/0: check sent != 0 또는 sent == 0; bool와의 비교는 유효하지 않습니다.
- 발에서 직접 재설정하려면 UO.MoveItem('ground_item', 0, 'ground')이면 충분합니다. 세 좌표는 모두 캐릭터에서 가져옵니다. 상자 안에 배치하려면 ground 대신 serial/상자 이름과 검프 좌표를 지정하세요.

```csharp
UO.AddObject("ground_item");
var x = UO.GetX() + 1;
var y = UO.GetY();
var z = UO.GetZ();
var sent = UO.MoveItem("ground_item", 0, "ground", x, y, z);
if (Truth(sent == 1))
{
    UO.Print("Ground move request sent");
}
else
{
    UO.Print("Ground move request was not sent");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-moveitem-5-관찰-가능한-확인-요청---스크립트-기능"></a>
#### 5. 관찰 가능한 확인 요청 - 스크립트 기능

**매개변수와 실행 흐름:**

- waitConfirmation=true이므로 timeout=1500ms가 사용됩니다. x/y=-1 — 자동 배치.
- 0는 이미 전송된 요청에 대한 시간 초과를 나타낼 수 있습니다. 맹목적으로 전송을 반복하지 마십시오. 먼저 상품의 현재 상태를 확인해주세요.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.MoveItem("loot", 0, "backpack", -1, -1, 0, 1500, true);
    if (Truth(ok == 0))
    {
        UO.Print("Move was rejected or not confirmed");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-moveitem-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-moveitem-uomoveitemid--uomoveitemany"></a>
#### `UO.MoveItem(id)` — `UO.MoveItem(Any)`

**매개변수:** `id` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](KO-Runtime-Helpers-8#helper-868ad4e4b2e9184f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](KO-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id })`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id)

            => CompactMoveItem(new[] { id });
```

<a name="entry-api-uo-moveitem-uomoveitemid-amount--uomoveitemanyany"></a>
#### `UO.MoveItem(id, amount)` — `UO.MoveItem(Any,Any)`

**매개변수:** `id` (Any), `amount` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](KO-Runtime-Helpers-4#helper-401eee3cd0f92b94).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](KO-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id, amount })`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id, InjectionValue amount)

            => CompactMoveItem(new[] { id, amount });
```

<a name="entry-api-uo-moveitem-uomoveitemid-amount-targetcontainer--uomoveitemanyanyany"></a>
#### `UO.MoveItem(id, amount, targetContainer)` — `UO.MoveItem(Any,Any,Any)`

**매개변수:** `id` (Any), `amount` (Any), `targetContainer` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](KO-Runtime-Helpers-8#helper-8a3ec2864d6ecb61).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](KO-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id, amount, targetContainer })`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer)

            => CompactMoveItem(new[] { id, amount, targetContainer });
```

<a name="entry-api-uo-moveitem-uomoveitemitem-amount-container-x--uomoveitemanyanyanyany"></a>
#### `UO.MoveItem(item, amount, container, x)` — `UO.MoveItem(Any,Any,Any,Any)`

**매개변수:** `item` (Any), `amount` (Any), `container` (Any), `x` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveItem]`](KO-Runtime-Helpers-B#helper-bb8ce0ee4e4aaca7).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](KO-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveItem(values))
```

<a name="entry-api-uo-moveitem-uomoveitemitem-amount-container-x-y--uomoveitemanyanyanyanyany"></a>
#### `UO.MoveItem(item, amount, container, x, y)` — `UO.MoveItem(Any,Any,Any,Any,Any)`

**매개변수:** `item` (Any), `amount` (Any), `container` (Any), `x` (Any), `y` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveItem]`](KO-Runtime-Helpers-B#helper-bb8ce0ee4e4aaca7).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](KO-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveItem(values))
```

<a name="entry-api-uo-moveitem-uomoveitemid-amount-targetcontainer-x-y-z--uomoveitemanyanyanyanyanyany"></a>
#### `UO.MoveItem(id, amount, targetContainer, x, y, z)` — `UO.MoveItem(Any,Any,Any,Any,Any,Any)`

**매개변수:** `id` (Any), `amount` (Any), `targetContainer` (Any), `x` (Any), `y` (Any), `z` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](KO-Runtime-Helpers-C#helper-c6ff602978ef5c0f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](KO-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id, amount, targetContainer, x, y, z })`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer, InjectionValue x, InjectionValue y, InjectionValue z)

            => CompactMoveItem(new[] { id, amount, targetContainer, x, y, z });
```

<a name="entry-api-uo-moveitem-uomoveitemitem-amount-container-x-y-z-timeout--uomoveitemanyanyanyanyanyanyany"></a>
#### `UO.MoveItem(item, amount, container, x, y, z, timeout)` — `UO.MoveItem(Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `item` (Any), `amount` (Any), `container` (Any), `x` (Any), `y` (Any), `z` (Any), `timeout` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveItem]`](KO-Runtime-Helpers-B#helper-bb8ce0ee4e4aaca7).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](KO-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveItem(values))
```

<a name="entry-api-uo-moveitem-uomoveitemitem-amount-container-x-y-z-timeout-waitconfirmation--uomoveitemanyanyanyanyanyanyanyany"></a>
#### `UO.MoveItem(item, amount, container, x, y, z, timeout, waitConfirmation)` — `UO.MoveItem(Any,Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `item` (Any), `amount` (Any), `container` (Any), `x` (Any), `y` (Any), `z` (Any), `timeout` (Any), `waitConfirmation` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveItem]`](KO-Runtime-Helpers-B#helper-bb8ce0ee4e4aaca7).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](KO-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveItem(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-moveitems"></a>

[Українська](UO-Commands-23#entry-api-uo-moveitems) · [Русский](RU-UO-Commands-23#entry-api-uo-moveitems) · [English](EN-UO-Commands-18#entry-api-uo-moveitems) · [Deutsch](DE-UO-Commands-19#entry-api-uo-moveitems) · [Français](FR-UO-Commands-20#entry-api-uo-moveitems) · [Italiano](IT-UO-Commands-19#entry-api-uo-moveitems) · [Español](ES-UO-Commands-19#entry-api-uo-moveitems) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-moveitems) · [日本語](JA-UO-Commands-21#entry-api-uo-moveitems) · [한국어](KO-UO-Commands-20#entry-api-uo-moveitems)

<a name="entry-api-uo-moveitems-uomoveitems"></a>
## UO.MoveItems

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-moveitems-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.MoveItems(object? container, object? itemsType, object? itemsColor, object? moveIntoID, object? x, object? y, object? z, object? delayMS);
```

모든 적합한 품목을 한 컨테이너에서 다른 컨테이너로 또는 지상으로 직접 옮깁니다. 항목은 graphic 및 hue에 의해 선택됩니다. 각 스택은 완전히 전송됩니다. 이것은 물건을 옮기는 것이지 캐릭터 걷기나 MassMove의 대화형 활성화가 아닙니다.

<a name="entry-api-uo-moveitems-매개변수"></a>
### 매개변수

- `container` — backpack, "backpack", 이름 AddObject 또는 hex-ID와 같은 소스 컨테이너의 일련 번호입니다. 콘텐츠가 이미 다운로드되어 있어야 합니다. 0은 유효한 출처가 아닙니다. ground는 캐릭터 주변의 사물을 선택하지 않습니다. 배낭의 경우 self 대신 backpack를 사용하세요.
- `itemsType` - 그래픽 항목(예: 0x0EED) - 금. ID 사물도 아니고 mobile 몸도 아닙니다. 음수 또는 0xFFFF - 모든 유형. 배열/유형 마스크는 허용되지 않습니다.
- `itemsColor` — Hue 것들. -1(또는 기타 음수) 및 0xFFFF - 모두; 0 - hue 0에만 해당됩니다. serial도 아니고 악명도 아닙니다.
- `moveIntoID` — 대상 컨테이너 또는 개체 별칭의 일련 번호입니다. 배낭용 - backpack. 토지의 경우 - 숫자 0 (또한 ground/"ground"/UO.Ground()). 소스와 대상이 달라야 합니다. - 이 명령에서 1는 backpack의 약자가 아닙니다. Self - serial mobile 배낭을 자동으로 교체하는 대신.
- `x` — 0이 아닌 컨테이너의 경우 검프 내부의 위치입니다. -1,-1 배치는 서버에 맡기세요. 지상 - 세계 좌표 0..65535, 둘 다 필수이며 음수가 아닙니다. 게임 세계의 화면 픽셀도 아니고 경로의 끝점도 아닙니다.
- `y` — 0이 아닌 컨테이너의 경우 검프 내부의 위치입니다. -1,-1 배치는 서버에 맡기세요. 지상 - 세계 좌표 0..65535, 둘 다 필수이며 음수가 아닙니다. 게임 세계의 화면 픽셀도 아니고 경로의 끝점도 아닙니다.
- `z` — 지상에 배치했을 때 세계의 높이. 사이트의 실제 고도를 사용합니다(프로토콜 범위 -128..127). 컨테이너 예시에서는 0를 표시하세요. 이것은 장비 레이어 인덱스가 아닙니다.
- `delayMS` — 승인된 요청 간의 지연 시간(밀리초)입니다. 실제로는 max(GrabDelay, max(0, DelayMS)); 마지막 전송이 전송된 후에도 대기 시간이 있습니다. 350는 350 항목을 의미하지 않으며 350ms 안에 확인을 보장하지 않습니다.

<a name="entry-api-uo-moveitems-반환값"></a>
### 반환값

등록 object? 하나 이상의 전송 요청이 승인되면 실제로는 int 1/true를 반환하고, 그렇지 않으면 0/false를 반환합니다. 이는 항목 수나 모든 경기가 이월된다는 보장이 아닙니다. 서버가 응답한 후 내용을 확인하세요. 긴급 취소는 절차를 중단하며 false를 반환할 필요가 없습니다.

<a name="entry-api-uo-moveitems-동작"></a>
### 동작

- 8개의 인수가 모두 필요합니다. 원래 컨테이너의 직계 하위 목록은 한 번 생성됩니다. 재귀 순회가 없습니다. 가방이 목록에 포함되면 포장을 풀지 않고 내용물과 함께 하나의 항목으로 이동됩니다.
- 각 경기의 현재 스택 전체를 가져옵니다. 항목 또는 단위 수에 대한 제한은 이 명령으로 설정되지 않습니다. 이러한 시나리오는 [UO.MassMove](KO-UO-Commands-19#entry-api-uo-massmove)를 참조하세요. Ignore는 이 샘플의 추가 필터로 사용되지 않습니다.
- 각 작업 전에 항목이 여전히 원래 컨테이너에 있는지 다시 확인합니다. 컨테이너 자체/하위 항목을 중첩하는 것을 금지하고 항목을 사용할 수 없으면 건너뛰게 될 수 있습니다. 대기열은 트랜잭션이 아닙니다. 이미 제출된 작업은 롤백되지 않습니다.
- 소스=0인 경우 동일한 소스/대상 또는 음수 X/Y 접지는 0를 반환하고 오류를 보고합니다. 서버는 해상도, 범위, 용량 및 최종 결과를 결정합니다. 들어 올려진 물건과 동시에 다른 작업을 수행하지 마십시오.

<a name="entry-api-uo-moveitems-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-moveitems-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.MoveItems("lasttarget", 0x0EED, -1, "backpack", -1, -1, 0, 350);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-moveitems-1-선택한-상자에서-배낭으로-금을-모으십시오---직접-스크립트"></a>
#### 1. 선택한 상자에서 배낭으로 금을 모으십시오 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0x0EED - type 골드; -1 ~ ItemsColor - 모든 hue. -1,-1 이후 backpack는 지면이 아닌 검프에서의 자동 위치입니다. 350 ms - GrabDelay을 고려한 최소 원하는 지연입니다. 모든 직선 더미의 금은 전체로 간주됩니다.

```csharp
var source = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(source == 0) || Truth(source == UO.Backpack()) || !(Truth(UO.Exists(source))))
{
    return null;
}
var sent = UO.MoveItems(source, 0x0EED, -1, "backpack", -1, -1, 0, 350);
if (Truth(Truth(sent) == false))
{
    UO.Print("No gold transfer request was accepted");
}

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-moveitems-2-가슴-검프의-지정된-위치에-붕대를-놓습니다---스크립트-기능"></a>
#### 2. 가슴 검프의 지정된 위치에 붕대를 놓습니다 - 스크립트 기능

**매개변수와 실행 흐름:**

- 0x0E21 - 인체가 아닌 붕대. backpack는 소스이고, 대상은 가슴의 serial입니다. 모든 경기는 한 점으로 진행됩니다 30,40; 서버는 스택을 병합하거나 위치를 조정할 수 있습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var destination = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(destination == 0) || Truth(destination == UO.Backpack()) || !(Truth(UO.Exists(destination))))
    {
        return null;
    }

    var sent = UO.MoveItems("backpack", 0x0E21, -1, destination, 30, 40, 0, 350);
    if (Truth(sent != 0))
    {
        UO.Print("Transfer requested; verify the destination contents");
    }

    return null;
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-moveitems-3-선택한-type의-모든-직선-스택을-바닥에-나란히-놓습니다---시나리오-클래스"></a>
#### 3. 선택한 type의 모든 직선 스택을 바닥에 나란히 놓습니다. - 시나리오 클래스

**매개변수와 실행 흐름:**

- itemType는 수량이 아닌 유형을 지정합니다. 모든 직선 스택은 배낭에 들어 있습니다. X+1/Y/Z는 동일한 높이에 있는 인접 지점의 예입니다. 경사면/벽의 경우 올바른 좌표를 선택하세요. 0 월드 모드에는 할당이 필요합니다. true는 수락된 요청에 대해서만 말하고, 출시된 배낭에 대해서는 말하지 않습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (!(Truth(DropTypeBesideMe(0x0EED))))
        {
            UO.Print("No ground drop request was accepted");
        }

        return null;
    }

    dynamic DropTypeBesideMe(dynamic itemType)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return false;
        }

        var x = UO.GetX() + 1;
        var y = UO.GetY();
        var z = UO.GetZ();
        return UO.MoveItems("backpack", itemType, -1, 0, x, y, z, 350);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-moveitems-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-moveitems-uomoveitemscontainer-itemstype-itemscolor-moveintoid-x-y-z-delayms--uomoveitemsanyanyanyanyanyanyanyany"></a>
#### `UO.MoveItems(container, itemsType, itemsColor, moveIntoID, x, y, z, delayMS)` — `UO.MoveItems(Any,Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `container` (Any), `itemsType` (Any), `itemsColor` (Any), `moveIntoID` (Any), `x` (Any), `y` (Any), `z` (Any), `delayMS` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-4#helper-4bd96a4eb4b62879).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItems`](KO-Runtime-Helpers-7#helper-7261a5608a571268): `bridge.MoveItems(Arg(0), ResolveType(arguments[1]), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "moveitems": return new InjectionValue(bridge.MoveItems(Arg(0), ResolveType(arguments[1]), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-moveoff"></a>

<a name="entry-api-uo-moveoff-uomoveoff"></a>
## UO.MoveOff

[Українська](UO-Topic-movement#uo-moveoff) · [Русский](RU-UO-Topic-movement#uo-moveoff) · [English](EN-UO-Topic-movement#uo-moveoff) · [Deutsch](DE-UO-Topic-movement#uo-moveoff) · [Français](FR-UO-Topic-movement#uo-moveoff) · [Italiano](IT-UO-Topic-movement#uo-moveoff) · [Español](ES-UO-Topic-movement#uo-moveoff) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moveoff) · [日本語](JA-UO-Topic-movement#uo-moveoff) · [한국어](KO-UO-Topic-movement#uo-moveoff)

<a name="entry-api-uo-moveoff-uo-moveoff-c-시그니처"></a>
<a name="entry-api-uo-moveoff-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.MoveOff();
```


<a name="entry-api-uo-moveoff-uo-moveoff-매개변수"></a>
<a name="entry-api-uo-moveoff-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-moveoff-uo-moveoff-반환값"></a>
<a name="entry-api-uo-moveoff-반환값"></a>
### 반환값

void - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false 또는 걸음 수가 아닙니다.

<a name="entry-api-uo-moveoff-uo-moveoff-동작"></a>
<a name="entry-api-uo-moveoff-동작"></a>
### 동작

- 런타임 상태에서 MoveEnabled 플래그를 변경합니다. 이것은 범용 문자 잠금이 아닙니다: MoveXYZ, Step 및 마우스는 이 플래그로 제어되지 않습니다.
- MoveOff는 이미 실행 중인 Pathfinder를 중지하지 않습니다. MoverStop이 필요합니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="entry-api-uo-moveoff-uo-moveoff-독립-실행-c-스크립트"></a>
<a name="entry-api-uo-moveoff-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-moveoff-uo-moveoff-간단한-예제"></a>
<a name="entry-api-uo-moveoff-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.MoveOff");
UO.MoveOff();
```

<a name="entry-api-uo-moveoff-uo-moveoff-1-주요-단계-해결-방법-변경---직접-스크립트"></a>
<a name="entry-api-uo-moveoff-1-주요-단계-해결-방법-변경---직접-스크립트"></a>
#### 1. 주요 단계 해결 방법 변경 - 직접 스크립트

**매개변수와 실행 흐름:**

- 논쟁이 없습니다.

```csharp
UO.MoveOff();
```

<a name="entry-api-uo-moveoff-uo-moveoff-3-단계를-끄고-자동-경로를-별도로-제거---스크립트-클래스"></a>
<a name="entry-api-uo-moveoff-3-단계를-끄고-자동-경로를-별도로-제거---스크립트-클래스"></a>
#### 3. 단계를 끄고 자동 경로를 별도로 제거 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 두 팀은 서로 다른 이동 메커니즘을 제어합니다.
- Move()는 자동 경로를 읽습니다. MoveEnabled 테스트라고 생각하지 마세요.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.MoveOff();
        UO.MoverStop();
        UO.Print(Convert.ToString(UO.Move()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-moveoff-uo-moveoff-명령-구현"></a>
<a name="entry-api-uo-moveoff-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-moveoff-uo-moveoff-uomoveoff--uomoveoff"></a>
<a name="entry-api-uo-moveoff-uomoveoff--uomoveoff"></a>
#### `UO.MoveOff()` — `UO.MoveOff()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveOff`](KO-Runtime-Helpers-E#helper-ea8c1cf03da978bf).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnableMove`](KO-Runtime-Helpers-4#helper-4522f6fec946a11c): `bridge.EnableMove(false)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void MoveOff() => bridge.EnableMove(false);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-moveoff-uo-moveon"></a>


<a name="entry-api-uo-moveon"></a>

<a name="entry-api-uo-moveon-uomoveon"></a>
## UO.MoveOn

[Українська](UO-Topic-movement#uo-moveon) · [Русский](RU-UO-Topic-movement#uo-moveon) · [English](EN-UO-Topic-movement#uo-moveon) · [Deutsch](DE-UO-Topic-movement#uo-moveon) · [Français](FR-UO-Topic-movement#uo-moveon) · [Italiano](IT-UO-Topic-movement#uo-moveon) · [Español](ES-UO-Topic-movement#uo-moveon) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moveon) · [日本語](JA-UO-Topic-movement#uo-moveon) · [한국어](KO-UO-Topic-movement#uo-moveon)

<a name="entry-api-uo-moveon-uo-moveon-c-시그니처"></a>
<a name="entry-api-uo-moveon-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.MoveOn();
```


<a name="entry-api-uo-moveon-uo-moveon-매개변수"></a>
<a name="entry-api-uo-moveon-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-moveon-uo-moveon-반환값"></a>
<a name="entry-api-uo-moveon-반환값"></a>
### 반환값

void - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false 또는 걸음 수가 아닙니다.

<a name="entry-api-uo-moveon-uo-moveon-동작"></a>
<a name="entry-api-uo-moveon-동작"></a>
### 동작

- 런타임 상태에서 MoveEnabled 플래그를 변경합니다. 이것은 범용 문자 잠금이 아닙니다: MoveXYZ, Step 및 마우스는 이 플래그로 제어되지 않습니다.
- MoveOff는 이미 실행 중인 Pathfinder를 중지하지 않습니다. MoverStop이 필요합니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="entry-api-uo-moveon-uo-moveon-독립-실행-c-스크립트"></a>
<a name="entry-api-uo-moveon-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-moveon-uo-moveon-간단한-예제"></a>
<a name="entry-api-uo-moveon-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.MoveOn");
UO.MoveOn();
```

<a name="entry-api-uo-moveon-uo-moveon-1-주요-단계-해결-방법-변경---직접-스크립트"></a>
<a name="entry-api-uo-moveon-1-주요-단계-해결-방법-변경---직접-스크립트"></a>
#### 1. 주요 단계 해결 방법 변경 - 직접 스크립트

**매개변수와 실행 흐름:**

- 논쟁이 없습니다.

```csharp
UO.MoveOn();
```

<a name="entry-api-uo-moveon-uo-moveon-명령-구현"></a>
<a name="entry-api-uo-moveon-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-moveon-uo-moveon-uomoveon--uomoveon"></a>
<a name="entry-api-uo-moveon-uomoveon--uomoveon"></a>
#### `UO.MoveOn()` — `UO.MoveOn()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveOn`](KO-Runtime-Helpers-3#helper-390b4557b5fb67a5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnableMove`](KO-Runtime-Helpers-4#helper-4522f6fec946a11c): `bridge.EnableMove(true)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void MoveOn() => bridge.EnableMove(true);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-moveon-uo-movexy"></a>


<a name="entry-api-uo-moverstop"></a>

<a name="entry-api-uo-moverstop-uomoverstop"></a>
## UO.MoverStop

[Українська](UO-Topic-movement#uo-moverstop) · [Русский](RU-UO-Topic-movement#uo-moverstop) · [English](EN-UO-Topic-movement#uo-moverstop) · [Deutsch](DE-UO-Topic-movement#uo-moverstop) · [Français](FR-UO-Topic-movement#uo-moverstop) · [Italiano](IT-UO-Topic-movement#uo-moverstop) · [Español](ES-UO-Topic-movement#uo-moverstop) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moverstop) · [日本語](JA-UO-Topic-movement#uo-moverstop) · [한국어](KO-UO-Topic-movement#uo-moverstop)

<a name="entry-api-uo-moverstop-uo-moverstop-c-시그니처"></a>
<a name="entry-api-uo-moverstop-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.MoverStop();
```

Pathfinder의 자동 경로를 중지합니다.

<a name="entry-api-uo-moverstop-uo-moverstop-매개변수"></a>
<a name="entry-api-uo-moverstop-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-moverstop-uo-moverstop-반환값"></a>
<a name="entry-api-uo-moverstop-반환값"></a>
### 반환값

void - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false 또는 걸음 수가 아닙니다.

<a name="entry-api-uo-moverstop-uo-moverstop-동작"></a>
<a name="entry-api-uo-moverstop-동작"></a>
### 동작

- 로컬 자동 이동을 제거합니다. 이미 전송된 단계와 서버 확인은 회수되지 않습니다.
- 이는 TerminateAll이 아닙니다. 나머지 스크립트 줄과 기타 절차의 실행이 계속됩니다.

<a name="entry-api-uo-moverstop-uo-moverstop-독립-실행-c-스크립트"></a>
<a name="entry-api-uo-moverstop-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-moverstop-uo-moverstop-간단한-예제"></a>
<a name="entry-api-uo-moverstop-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.MoverStop");
UO.MoverStop();
```

<a name="entry-api-uo-moverstop-uo-moverstop-1-경로-제거---직접-스크립트"></a>
<a name="entry-api-uo-moverstop-1-경로-제거---직접-스크립트"></a>
#### 1. 경로 제거 - 직접 스크립트

**매개변수와 실행 흐름:**

- 논쟁이 없습니다.
- 이 명령은 성공 코드를 반환하지 않습니다.

```csharp
UO.MoverStop();
```

<a name="entry-api-uo-moverstop-uo-moverstop-2-경로가-활성화된-경우에만-중지---스크립트-기능"></a>
<a name="entry-api-uo-moverstop-2-경로가-활성화된-경우에만-중지---스크립트-기능"></a>
#### 2. 경로가 활성화된 경우에만 중지 - 스크립트 기능

**매개변수와 실행 흐름:**

- Move()는 자동 이동을 읽습니다.
- Print — 로컬 스크립트 메시지; 서버 확인이 아닙니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Move()))
    {
        UO.MoverStop();
        UO.Print("Route stopped");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-moverstop-uo-moverstop-3-움직임을-멈추고-위치-확인---스크립트-클래스"></a>
<a name="entry-api-uo-moverstop-3-움직임을-멈추고-위치-확인---스크립트-클래스"></a>
#### 3. 움직임을 멈추고 위치 확인 - 스크립트 클래스

**매개변수와 실행 흐름:**

- UO.Wait=100 ms를 사용하면 클라이언트가 다음 이벤트를 처리할 수 있습니다.
- 정지 후 좌표는 별도로 읽혀집니다. 지연이 있다고 해서 모든 네트워크 승인 수신이 보장되는 것은 아닙니다.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        UO.MoverStop();
        await Delay(100);
        UO.Print(Convert.ToString(UO.GetX()) + "," + Convert.ToString(UO.GetY()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-moverstop-uo-moverstop-명령-구현"></a>
<a name="entry-api-uo-moverstop-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-moverstop-uo-moverstop-uomoverstop--uomoverstop"></a>
<a name="entry-api-uo-moverstop-uomoverstop--uomoverstop"></a>
#### `UO.MoverStop()` — `UO.MoverStop()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-C#helper-cb77bbb81037f93d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopMoving`](KO-Runtime-Helpers-F#helper-f8d64fb3c413a3c5): `bridge.StopMoving()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "moverstop": bridge.StopMoving(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-moverstop-uo-moving"></a>


<a name="entry-api-uo-moving"></a>

<a name="entry-api-uo-moving-uomoving"></a>
## UO.Moving

[Українська](UO-Topic-movement#uo-moving) · [Русский](RU-UO-Topic-movement#uo-moving) · [English](EN-UO-Topic-movement#uo-moving) · [Deutsch](DE-UO-Topic-movement#uo-moving) · [Français](FR-UO-Topic-movement#uo-moving) · [Italiano](IT-UO-Topic-movement#uo-moving) · [Español](ES-UO-Topic-movement#uo-moving) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moving) · [日本語](JA-UO-Topic-movement#uo-moving) · [한국어](KO-UO-Topic-movement#uo-moving)

<a name="entry-api-uo-moving-uo-moving-c-시그니처"></a>
<a name="entry-api-uo-moving-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Moving();
```

클라이언트 지도에서 캐릭터의 현재 이동 상태를 읽습니다.

<a name="entry-api-uo-moving-uo-moving-매개변수"></a>
<a name="entry-api-uo-moving-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-moving-uo-moving-반환값"></a>
<a name="entry-api-uo-moving-반환값"></a>
### 반환값

정수를 반환합니다. `1`은 다른 칸으로 이동 중임을 뜻합니다. `0`은 정지, 제자리 방향 전환 또는 경로 계산 대기를 뜻합니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-moving-uo-moving-동작"></a>
<a name="entry-api-uo-moving-동작"></a>
### 동작

- 이미 수신된 로컬 데이터를 읽습니다. 요청은 공개 상태가 아니며 서버가 업데이트를 보내도록 강제하지 않습니다. 사망, 맵 전환 또는 객체 삭제 후 두 호출 사이에 값이 변경될 수 있습니다.
- C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-moving-uo-moving-독립-실행-c-스크립트"></a>
<a name="entry-api-uo-moving-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-moving-uo-moving-간단한-예제"></a>
<a name="entry-api-uo-moving-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Moving();
UO.Print("Moving: " + Convert.ToString(result));
```

<a name="entry-api-uo-moving-uo-moving-1-자신의-상태를-확인하세요---직접-스크립트"></a>
<a name="entry-api-uo-moving-1-자신의-상태를-확인하세요---직접-스크립트"></a>
#### 1. 자신의 상태를 확인하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- 빈 괄호는 self로 읽습니다. 활성 — 숫자 1 또는 0; 메시지 텍스트는 분기 처리의 예입니다.
- 정수를 반환합니다. `1`은 다른 칸으로 이동 중임을 뜻합니다. `0`은 정지, 제자리 방향 전환 또는 경로 계산 대기를 뜻합니다.

```csharp
var active = UO.Moving();
if (Truth(active))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-moving-uo-moving-2-문자의-존재-여부를-확인하는-것은-스크립트의-기능입니다"></a>
<a name="entry-api-uo-moving-2-문자의-존재-여부를-확인하는-것은-스크립트의-기능입니다"></a>
#### 2. 문자의 존재 여부를 확인하는 것은 스크립트의 기능입니다.

**매개변수와 실행 흐름:**

- 명령에는 개체 인수가 없습니다. Exists(self) 이후에도 자체 상태만 읽습니다.
- Exists(self)는 요청된 플래그와 별도로 플레이어의 로드를 확인합니다. 세상은 수표 사이에 바뀔 수 있습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("self")))
    {
        var state = UO.Moving();
        UO.Print("State 1/0: " + Convert.ToString(state));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-moving-uo-moving-3-무기한-기다리지-않고-상태-변경-알림---스크립트-클래스"></a>
<a name="entry-api-uo-moving-3-무기한-기다리지-않고-상태-변경-알림---스크립트-클래스"></a>
#### 3. 무기한 기다리지 않고 상태 변경 알림 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 인수가 없는 두 호출은 self; UO.Wait(500) - 0.5초 동안 멈춥니다.
- 두 개의 플래그 스냅샷이 비교됩니다. 샷 간의 전환을 건너뛸 수 있습니다. 모든 서버 이벤트를 구독하는 것은 아닙니다.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.Moving();
        await Delay(500);
        var after = UO.Moving();
        if (Truth(before != after))
        {
            UO.Print("State changed from " + Convert.ToString(before) + " to " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-moving-uo-moving-명령-구현"></a>
<a name="entry-api-uo-moving-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-moving-uo-moving-uomoving--uomoving"></a>
<a name="entry-api-uo-moving-uomoving--uomoving"></a>
#### `UO.Moving()` — `UO.Moving()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Moving]`](KO-Runtime-Helpers-F#helper-f340681abf4115e4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMoving`](KO-Runtime-Helpers-F#helper-f441b7694ce5c2a7): `bridge.IsMoving()`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.IsMoving()
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

[UO.LimitMove](KO-API-UO-LimitMove) — 이동 거리 제한. UO.LimitMove는 목적지 거리를 제한합니다. 기본값은 2000이고 0은 무제한입니다. 숨겨진 4096걸음/노드 및 10000노드 제한은 없습니다. 작업은 중단 가능한 단위로 나뉩니다. GetPathArray는 moveThroughNPC 체력 기준과 moveOpenDoor를 따릅니다.


<a name="entry-api-uo-msg"></a>

[Українська](UO-Commands-23#entry-api-uo-msg) · [Русский](RU-UO-Commands-23#entry-api-uo-msg) · [English](EN-UO-Commands-18#entry-api-uo-msg) · [Deutsch](DE-UO-Commands-19#entry-api-uo-msg) · [Français](FR-UO-Commands-20#entry-api-uo-msg) · [Italiano](IT-UO-Commands-19#entry-api-uo-msg) · [Español](ES-UO-Commands-19#entry-api-uo-msg) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-msg) · [日本語](JA-UO-Commands-21#entry-api-uo-msg) · [한국어](KO-UO-Commands-20#entry-api-uo-msg)

<a name="entry-api-uo-msg-uomsg"></a>
## UO.Msg

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-msg-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Msg(object? message);
```

스크립트 진행 또는 중지 조건에 대한 로컬 메시지를 표시합니다. 보시다시피 다른 플레이어는 아닙니다.

<a name="entry-api-uo-msg-매개변수"></a>
### 매개변수

<a name="entry-api-uo-msg-반환값"></a>
### 반환값

반환 유형이 `void`인 메서드에 대한 호출은 독립 실행형 문 C#로 작성됩니다. 결과를 할당하거나 확인할 수 없습니다. 명세서를 작성한다고 해서 게임 서버의 확인이 이루어지는 것은 아닙니다.

<a name="entry-api-uo-msg-동작"></a>
### 동작

- 메시지는 게임창 좌측하단과 로컬로그로 이동합니다. 출력 IDE에서 사본을 사용할 수 있습니다. 관리자의 일반 로그에서 스크립트 메시지 필터를 활성화하면 게임 창 없이 항목을 사용할 수 있습니다. 서버 시스템 메시지 필터는 그러한 레코드를 선택하지 않습니다. 네트워크 음성 패킷이 전송되지 않습니다. 머리 위의 비문에는 UO.CharPrint이 있습니다.
- `UO.Print`는 게임 메시지 로그에 새 항목을 추가합니다. 먼저 원하는 검색 문자열/결과를 읽거나 저장한 다음 진단 메시지를 기록합니다. 빠른 루프에서는 모든 반복이 아닌 변경 사항이 발생할 때 메시지를 기록합니다.
- 색상이 없으면 hue 0x03B2가 사용됩니다. UO.Print(text, color)는 텍스트를 먼저 받아들입니다. UO.ColorPrint(color, text) – 색상 우선.
- 서버 이름이나 네트워크 메시지와의 유사성에도 불구하고 이 명령은 로컬 텍스트만 인쇄합니다. 전 세계와 대화하려면 UO.Say를 사용하세요.
- [UO.Print](KO-UO-Commands-21#entry-api-uo-print) · [UO.CharPrint](KO-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](KO-UO-Commands-22#entry-api-uo-say) · [UO.ConColor](KO-UO-Commands-04#entry-api-uo-concolor)

<a name="entry-api-uo-msg-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-msg-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문이며 반환 값이 없습니다(`void`). 메시지 내용은 호출에 직접 표시됩니다.

```csharp
UO.Msg("Hello from C#");
```

<a name="entry-api-uo-msg-1-간략한-보고서---직접-스크립트"></a>
#### 1. 간략한 보고서 - 직접 스크립트

**매개변수와 실행 흐름:**

- 처리됨=12 — 이미 처리된 항목의 데모 수입니다. Convert.ToString를 문자열로 변환합니다. 이 예에서는 숫자만 보고합니다. 객체 자체를 전송하지는 않습니다.

```csharp
var processed = 12;
UO.Msg("Processed item entries: " + Convert.ToString(processed));
```

<a name="entry-api-uo-msg-2-과부하-경고---스크립트-기능"></a>
#### 2. 과부하 경고 - 스크립트 기능

**매개변수와 실행 흐름:**

- 캐릭터의 무게와 최대값을 읽어옵니다. 0/알 수 없는 최대값은 과부하로 간주되지 않습니다. 무게가 최대값보다 크면 한 줄이 인쇄되고 Main이 끝납니다. 물건은 버리지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.Msg("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-msg-3-중량-변경만-보고---스크립트-클래스"></a>
#### 3. 중량 변경만 보고 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Main은 가중치를 기억하고 1000 밀리초를 기다린 후 완전히 선언된 ReportWeight를 호출합니다. 보조자는 무게가 변경된 경우에만 인쇄하고 다음 점검을 위해 새 무게를 반환합니다. 그 자체로는 무한 루프를 생성하지 않습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.Msg("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-msg-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-msg-uomsgmessage--uomsgstring"></a>
#### `UO.Msg(message)` — `UO.Msg(String)`

**매개변수:** `message` (String)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Msg`](KO-Runtime-Helpers-0#helper-0153fb60b97570b9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerPrint`](KO-Runtime-Helpers-A#helper-a346bde8beea23df): `bridge.ServerPrint(message)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void Msg(string message) => bridge.ServerPrint(message);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-name"></a>

[Українська](UO-Commands-23#entry-api-uo-name) · [Русский](RU-UO-Commands-23#entry-api-uo-name) · [English](EN-UO-Commands-18#entry-api-uo-name) · [Deutsch](DE-UO-Commands-19#entry-api-uo-name) · [Français](FR-UO-Commands-20#entry-api-uo-name) · [Italiano](IT-UO-Commands-19#entry-api-uo-name) · [Español](ES-UO-Commands-19#entry-api-uo-name) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-name) · [日本語](JA-UO-Commands-21#entry-api-uo-name) · [한국어](KO-UO-Commands-20#entry-api-uo-name)

<a name="entry-api-uo-name-uoname"></a>
## UO.Name

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-name-c-시그니처"></a>
### C# 시그니처

```csharp
string UO.Name();
```

캐릭터의 이름을 읽습니다.

<a name="entry-api-uo-name-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-name-반환값"></a>
### 반환값

string은 클라이언트에게 알려진 이름입니다. 빈 문자열은 비어 있거나 알 수 없는 값 또는 객체가 없음을 의미합니다. serial 또는 프로필 경로가 아닙니다. 게임 이름/제목은 언어 IDE로 번역되지 않습니다.

<a name="entry-api-uo-name-동작"></a>
### 동작

- 이미 수신된 로컬 데이터를 읽습니다. 요청은 공개 상태가 아니며 서버가 업데이트를 보내도록 강제하지 않습니다. 사망, 맵 전환 또는 객체 삭제 후 두 호출 사이에 값이 변경될 수 있습니다.
- C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-name-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-name-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Name();
UO.Print("Name: " + Convert.ToString(result));
```

<a name="entry-api-uo-name-1-로그인-후-텍스트-표시---직접-스크립트"></a>
#### 1. 로그인 후 텍스트 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 매개변수 없음: self를 읽습니다.
- 빈 문자열은 명시적으로 처리됩니다. 이것은 "0" 텍스트가 아닙니다.

```csharp
var text = UO.Name();
if (Truth(text != ""))
{
    UO.Print(text);
}
else
{
    UO.Print("Text is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-name-2-로그-메시지에-텍스트-추가---스크립트-기능"></a>
#### 2. 로그 메시지에 텍스트 추가 - 스크립트 기능

**매개변수와 실행 흐름:**

- 당신의 캐릭터가 읽혀지고, 그 값은 라인으로 저장됩니다.
- + 연산자는 문자열을 결합합니다. 이 결과에는 Convert.ToString가 필요하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Name();
    UO.Print("Player имя: " + text);
    return null;
}
```

<a name="entry-api-uo-name-3-두-스냅샷-비교---시나리오-클래스"></a>
#### 3. 두 스냅샷 비교 - 시나리오 클래스

**매개변수와 실행 흐름:**

- 두 호출 모두 self를 참조합니다. UO.Wait는 일시 정지 1000ms를 설정합니다.
- 그 차이는 데이터를 업데이트하거나 세상을 떠나는 것을 의미할 수 있습니다. 이 예에서는 이름이나 제목을 변경하지 않습니다.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var previous = UO.Name();
        await Delay(1000);
        var current = UO.Name();
        if (Truth(previous != current))
        {
            UO.Print("Updated text: " + current);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-name-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-name-uoname--uoname"></a>
#### `UO.Name()` — `UO.Name()`

**매개변수:** 매개변수가 없습니다.

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Name]`](KO-Runtime-Helpers-3#helper-32330721e3724d05).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](KO-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetName(bridge.Self)
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddText`](KO-Runtime-Helpers-6#helper-69230d5b0add3341).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-notoriety"></a>

[Українська](UO-Commands-23#entry-api-uo-notoriety) · [Русский](RU-UO-Commands-24#entry-api-uo-notoriety) · [English](EN-UO-Commands-18#entry-api-uo-notoriety) · [Deutsch](DE-UO-Commands-19#entry-api-uo-notoriety) · [Français](FR-UO-Commands-20#entry-api-uo-notoriety) · [Italiano](IT-UO-Commands-19#entry-api-uo-notoriety) · [Español](ES-UO-Commands-19#entry-api-uo-notoriety) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-notoriety) · [日本語](JA-UO-Commands-21#entry-api-uo-notoriety) · [한국어](KO-UO-Commands-20#entry-api-uo-notoriety)

<a name="entry-api-uo-notoriety-uonotoriety"></a>
## UO.Notoriety

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-notoriety-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Notoriety();
```

클라이언트 모델에서 캐릭터의 평판을 읽습니다.

<a name="entry-api-uo-notoriety-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-notoriety-반환값"></a>
### 반환값

int — 0=알 수 없음, 1=무죄, 2=동맹, 3=회색, 4=범죄자, 5=적, 6=살인자, 7=무적입니다. 이는 hue, 카르마 또는 명성이 아닌 상태 코드입니다. 알 수 없음 mobile는 0을 제공합니다.

<a name="entry-api-uo-notoriety-동작"></a>
### 동작

- 이미 수신된 로컬 데이터를 읽습니다. 요청은 공개 상태가 아니며 서버가 업데이트를 보내도록 강제하지 않습니다. 사망, 맵 전환 또는 객체 삭제 후 두 호출 사이에 값이 변경될 수 있습니다.
- C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-notoriety-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-notoriety-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Notoriety();
UO.Print("Notoriety: " + Convert.ToString(result));
```

<a name="entry-api-uo-notoriety-1-캐릭터의-현재-값-표시---직접-스크립트"></a>
#### 1. 캐릭터의 현재 값 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없는 호출은 self를 참조합니다. 캐릭터의 평판은 가치로 저장됩니다.
- Convert.ToString는 출력할 숫자를 변환하며 결과의 의미를 변경하지 않습니다.

```csharp
var value = UO.Notoriety();
UO.Print("Notoriety: " + Convert.ToString(value));
```

<a name="entry-api-uo-notoriety-2-응용-프로그램-유효성-검사에-값-사용---스크립트-기능"></a>
#### 2. 응용 프로그램 유효성 검사에 값 사용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 인수 없이 값을 한 번 읽습니다. 캐릭터의 평판은 표시된 계산이나 조건에 사용됩니다.
- 숫자 임계값은 스크립트 조건의 예이며 새로운 클라이언트 제한이 아닙니다. 필드에는 위에 설명된 서버 단위 및 제한 사항이 저장됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Notoriety();
    if (Truth(value == 3) || Truth(value == 4))
    {
        UO.Print("Gray or criminal notoriety");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-notoriety-3-1초만에-변화를-지켜보세요---스크립트-클래스"></a>
#### 3. 1초만에 변화를 지켜보세요 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 인수가 없는 두 호출 모두 현재 값을 읽습니다. UO.Wait(1000)는 샷 사이에 밀리초 단위로 일시 중지를 제공합니다.
- 비교되는 변화는 캐릭터의 평판입니다. 예는 세상의 어떤 것도 바꾸지 않으며 끝없이 기다리지도 않습니다. 이 초 내의 이벤트가 누락될 수 있습니다.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.Notoriety();
        await Delay(1000);
        var after = UO.Notoriety();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-notoriety-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-notoriety-uonotoriety--uonotoriety"></a>
#### `UO.Notoriety()` — `UO.Notoriety()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Notoriety]`](KO-Runtime-Helpers-3#helper-3f96de6c201325eb).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](KO-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetNotoriety(bridge.Self)
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-numgumpbutton"></a>

[Українська](UO-Commands-23#entry-api-uo-numgumpbutton) · [Русский](RU-UO-Commands-24#entry-api-uo-numgumpbutton) · [English](EN-UO-Commands-18#entry-api-uo-numgumpbutton) · [Deutsch](DE-UO-Commands-19#entry-api-uo-numgumpbutton) · [Français](FR-UO-Commands-20#entry-api-uo-numgumpbutton) · [Italiano](IT-UO-Commands-19#entry-api-uo-numgumpbutton) · [Español](ES-UO-Commands-19#entry-api-uo-numgumpbutton) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-numgumpbutton) · [日本語](JA-UO-Commands-21#entry-api-uo-numgumpbutton) · [한국어](KO-UO-Commands-20#entry-api-uo-numgumpbutton)

<a name="entry-api-uo-numgumpbutton-uonumgumpbutton"></a>
## UO.NumGumpButton

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-numgumpbutton-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.NumGumpButton(object? gumpIndex, object? value);
```

엄격한 창 인덱스와 정확한 ButtonID를 기반으로 기존 서버 검프 버튼을 활성화합니다.

<a name="entry-api-uo-numgumpbutton-매개변수"></a>
### 매개변수

- `gumpIndex` — 필수 int — 0부터 GetGumpsCount()-1까지 활성 서버 검프의 인덱스입니다. GumpID/serial가 아닙니다. 목록 외부의 음수와 인덱스는 유효하지 않습니다. 창을 열고 닫고 재정렬하면 색인이 변경될 수 있습니다. 행동하기 전에 GetGumpID/GetGumpSerial를 확인하세요.
- `value` - int - 일반 버튼 설명의 ButtonID입니다. 줄번호도 아니고, graphic 버튼도 아니고, GumpID도 아닙니다.

<a name="entry-api-uo-numgumpbutton-반환값"></a>
### 반환값

int (bool) - 1, 창과 버튼이 발견되고 로컬 작업이 수행되는 경우; 0 창/버튼이 없는 경우. 페이지를 변경하면 1도 반환됩니다. 이는 서버 처리에 대한 확인이 아닙니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-numgumpbutton-동작"></a>
### 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- SwitchPage 버튼은 페이지를 로컬로 전환합니다. 활성화 버튼을 누르면 검프 응답이 발생합니다. 창문은 보통 닫힙니다. SendGumpSelect와 달리 이 명령에는 컨트롤 트리에 기존 ButtonID가 필요합니다.

<a name="entry-api-uo-numgumpbutton-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-numgumpbutton-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.NumGumpButton(0, 77);
UO.Print("NumGumpButton: " + Convert.ToString(result));
```

<a name="entry-api-uo-numgumpbutton-1-잘-알려진-버튼-누르기---직접-스크립트"></a>
#### 1. 잘 알려진 버튼 누르기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0은 창 인덱스이고, 77는 검사기의 ButtonID 예시입니다. 귀하의 양식에는 실제 ID가 필요합니다.

```csharp
var ok = UO.NumGumpButton(0, 77);
if (Truth(ok == 0))
{
    UO.Print("Button not found");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-numgumpbutton-2-창-유형을-먼저-확인하세요---스크립트-기능"></a>
#### 2. 창 유형을 먼저 확인하세요 - 스크립트 기능

**매개변수와 실행 흐름:**

- 0x12345678은 예상되는 GumpID이고, 100는 ButtonID입니다. 이 두 숫자는 서로 다른 공백 ID에 속합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpID(0) == 0x12345678))
    {
        var ok = UO.NumGumpButton(0, 100);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-numgumpbutton-3-버튼-앞의-체크박스-변경---스크립트-클래스"></a>
#### 3. 버튼 앞의 체크박스 변경 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 33 - ID 확인란, 1 - 활성화, 100 - ID 버튼. 확인란 상태는 활성화 버튼에 대한 응답에만 포함됩니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (Truth(UO.NumGumpCheckBox(0, 33, 1)))
        {
            var ok = UO.NumGumpButton(0, 100);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-numgumpbutton-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-numgumpbutton-uonumgumpbuttongumpindex-value--uonumgumpbuttonanyany"></a>
#### `UO.NumGumpButton(gumpIndex, value)` — `UO.NumGumpButton(Any,Any)`

**매개변수:** `gumpIndex` (Any), `value` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-3#helper-3eee58472c3d56a3).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ActivateGumpButton`](KO-Runtime-Helpers-B#helper-b514c45414447071): `bridge.ActivateGumpButton(Arg(0), Arg(1))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "numgumpbutton": return (bridge is IApiGumpAccess buttons

                    ? buttons.ActivateGumpButtonAtIndex(Arg(0), Arg(1)) : bridge.ActivateGumpButton(Arg(0), Arg(1))) != 0 ? InjectionValue.True : InjectionValue.False;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-numgumpcheckbox"></a>

[Українська](UO-Commands-23#entry-api-uo-numgumpcheckbox) · [Русский](RU-UO-Commands-24#entry-api-uo-numgumpcheckbox) · [English](EN-UO-Commands-18#entry-api-uo-numgumpcheckbox) · [Deutsch](DE-UO-Commands-20#entry-api-uo-numgumpcheckbox) · [Français](FR-UO-Commands-20#entry-api-uo-numgumpcheckbox) · [Italiano](IT-UO-Commands-19#entry-api-uo-numgumpcheckbox) · [Español](ES-UO-Commands-19#entry-api-uo-numgumpcheckbox) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-numgumpcheckbox) · [日本語](JA-UO-Commands-21#entry-api-uo-numgumpcheckbox) · [한국어](KO-UO-Commands-20#entry-api-uo-numgumpcheckbox)

<a name="entry-api-uo-numgumpcheckbox-uonumgumpcheckbox"></a>
## UO.NumGumpCheckBox

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-numgumpcheckbox-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.NumGumpCheckBox(object? gumpIndex, object? cbid, object? value);
```

서버 검프의 플래그 상태를 인덱스별로 설정합니다.

<a name="entry-api-uo-numgumpcheckbox-매개변수"></a>
### 매개변수

- `gumpIndex` — 필수 int — 0부터 GetGumpsCount()-1까지 활성 서버 검프의 인덱스입니다. GumpID/serial가 아닙니다. 목록 외부의 음수와 인덱스는 유효하지 않습니다. 창을 열고 닫고 재정렬하면 색인이 변경될 수 있습니다. 행동하기 전에 GetGumpID/GetGumpSerial를 확인하세요.
- `cbid` - int - 검프 설명의 정확한 ID 요소입니다. 이는 요소의 일련번호가 아닙니다. 누락된 ID는 색인으로 대체되지 않습니다.
- `value` — int — 1 활성화/선택, 0 비활성화. 0이 아닌 숫자 값, true 및 selected도 인식됩니다. 0 및 1를 권장합니다.

<a name="entry-api-uo-numgumpcheckbox-반환값"></a>
### 반환값

int (bool) — 1, 필요한 요소가 발견되고 최종 값이 지정된 요소와 일치하는 경우; 0 색인이 유효하지 않은 경우 ID/요소 유형이 누락되었거나 필드가 정확한 값을 사용하지 않은 경우입니다. 이미 설정된 값을 재설정해도 성공합니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-numgumpcheckbox-동작"></a>
### 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- 로컬 상태를 변경합니다. 필드와 선택된 라디오 버튼이 전송되고 버튼 응답이 이어집니다.
- 라디오 버튼을 선택하면 동일한 그룹의 인접한 라디오 버튼이 선택 취소됩니다. 일반 확인란은 독립적입니다.

<a name="entry-api-uo-numgumpcheckbox-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-numgumpcheckbox-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.NumGumpCheckBox(0, 33, 1);
UO.Print("NumGumpCheckBox: " + Convert.ToString(result));
```

<a name="entry-api-uo-numgumpcheckbox-1-값-설정-및-결과-확인---직접-스크립트"></a>
#### 1. 값 설정 및 결과 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0 — 창 인덱스; 33 — 정확한 CBID; 1 - 새로운 값. 검프에서 33를 ID로 바꾸세요.

```csharp
var ok = UO.NumGumpCheckBox(0, 33, 1);
if (Truth(ok == 0))
{
    UO.Print("Control missing or value rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-numgumpcheckbox-2-값-지우기---스크립트-기능"></a>
#### 2. 값 지우기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 0 필드를 지우거나 선택을 취소합니다. 필드의 새 값이 아닌 변경 성공이 반환됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.NumGumpCheckBox(0, 33, 0);
    UO.Print(Convert.ToString(ok));
    return null;
}
```

<a name="entry-api-uo-numgumpcheckbox-3-답장-전-채우기---스크립트-클래스"></a>
#### 3. 답장 전 채우기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 100 - 서버 ButtonID 확인 예시; 창문의 ID를 교체해야 합니다. 0 ~ SendGumpSelect(0,100)는 창 인덱스입니다.
- 대답은 검프를 닫고 인덱스를 변경할 수 있습니다. 전송됨은 로컬 전송을 의미하며, 서버에서 확인되지 않은 작업의 결과입니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (Truth(UO.NumGumpCheckBox(0, 33, 1)))
        {
            var sent = UO.SendGumpSelect(0, 100);
            UO.Print(Convert.ToString(sent));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-numgumpcheckbox-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-numgumpcheckbox-uonumgumpcheckboxgumpindex-cbid-value--uonumgumpcheckboxanyanyany"></a>
#### `UO.NumGumpCheckBox(gumpIndex, cbid, value)` — `UO.NumGumpCheckBox(Any,Any,Any)`

**매개변수:** `gumpIndex` (Any), `cbid` (Any), `value` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-7#helper-7784e001c8ba1ba0).
- [`InjectionScript.Runtime.InjectionApiUO.SetIndexedGumpValue`](KO-Runtime-Helpers-4#helper-4a1554e8782dbe71): `SetIndexedGumpValue(Arg(0), "checkbox", Arg(1), Text(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(2)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "numgumpcheckbox": return SetIndexedGumpValue(Arg(0), "checkbox", Arg(1), Text(2));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-numgumpradiobutton"></a>

[Українська](UO-Commands-24#entry-api-uo-numgumpradiobutton) · [Русский](RU-UO-Commands-24#entry-api-uo-numgumpradiobutton) · [English](EN-UO-Commands-18#entry-api-uo-numgumpradiobutton) · [Deutsch](DE-UO-Commands-20#entry-api-uo-numgumpradiobutton) · [Français](FR-UO-Commands-20#entry-api-uo-numgumpradiobutton) · [Italiano](IT-UO-Commands-19#entry-api-uo-numgumpradiobutton) · [Español](ES-UO-Commands-19#entry-api-uo-numgumpradiobutton) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-numgumpradiobutton) · [日本語](JA-UO-Commands-21#entry-api-uo-numgumpradiobutton) · [한국어](KO-UO-Commands-20#entry-api-uo-numgumpradiobutton)

<a name="entry-api-uo-numgumpradiobutton-uonumgumpradiobutton"></a>
## UO.NumGumpRadiobutton

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-numgumpradiobutton-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.NumGumpRadiobutton(object? gumpIndex, object? radiobuttonID, object? value);
```

인덱스별로 서버 검프의 라디오 버튼 상태를 설정합니다.

<a name="entry-api-uo-numgumpradiobutton-매개변수"></a>
### 매개변수

- `gumpIndex` — 필수 int — 0부터 GetGumpsCount()-1까지 활성 서버 검프의 인덱스입니다. GumpID/serial가 아닙니다. 목록 외부의 음수와 인덱스는 유효하지 않습니다. 창을 열고 닫고 재정렬하면 색인이 변경될 수 있습니다. 행동하기 전에 GetGumpID/GetGumpSerial를 확인하세요.
- `radiobuttonID` - int - 검프 설명의 정확한 ID 요소입니다. 이는 요소의 일련번호가 아닙니다. 누락된 ID는 색인으로 대체되지 않습니다.
- `value` — int — 1 활성화/선택, 0 비활성화. 0이 아닌 숫자 값, true 및 selected도 인식됩니다. 0 및 1를 권장합니다.

<a name="entry-api-uo-numgumpradiobutton-반환값"></a>
### 반환값

int (bool) — 1, 필요한 요소가 발견되고 최종 값이 지정된 요소와 일치하는 경우; 0 색인이 유효하지 않은 경우 ID/요소 유형이 누락되었거나 필드가 정확한 값을 사용하지 않은 경우입니다. 이미 설정된 값을 재설정해도 성공합니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-numgumpradiobutton-동작"></a>
### 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- 로컬 상태를 변경합니다. 필드와 선택된 라디오 버튼이 전송되고 버튼 응답이 이어집니다.
- 라디오 버튼을 선택하면 동일한 그룹의 인접한 라디오 버튼이 선택 취소됩니다. 일반 확인란은 독립적입니다.

<a name="entry-api-uo-numgumpradiobutton-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-numgumpradiobutton-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.NumGumpRadiobutton(0, 33, 1);
UO.Print("NumGumpRadiobutton: " + Convert.ToString(result));
```

<a name="entry-api-uo-numgumpradiobutton-1-값-설정-및-결과-확인---직접-스크립트"></a>
#### 1. 값 설정 및 결과 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0 — 창 인덱스; 33 — 정확한 RadiobuttonID; 1 - 새로운 값. 검프에서 33를 ID로 바꾸세요.

```csharp
var ok = UO.NumGumpRadiobutton(0, 33, 1);
if (Truth(ok == 0))
{
    UO.Print("Control missing or value rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-numgumpradiobutton-2-값-지우기---스크립트-기능"></a>
#### 2. 값 지우기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 0 필드를 지우거나 선택을 취소합니다. 필드의 새 값이 아닌 변경 성공이 반환됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.NumGumpRadiobutton(0, 33, 0);
    UO.Print(Convert.ToString(ok));
    return null;
}
```

<a name="entry-api-uo-numgumpradiobutton-3-답장-전-채우기---스크립트-클래스"></a>
#### 3. 답장 전 채우기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 100 - 서버 ButtonID 확인 예시; 창문의 ID를 교체해야 합니다. 0 ~ SendGumpSelect(0,100)는 창 인덱스입니다.
- 대답은 검프를 닫고 인덱스를 변경할 수 있습니다. 전송됨은 로컬 전송을 의미하며, 서버에서 확인되지 않은 작업의 결과입니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (Truth(UO.NumGumpRadiobutton(0, 33, 1)))
        {
            var sent = UO.SendGumpSelect(0, 100);
            UO.Print(Convert.ToString(sent));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-numgumpradiobutton-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-numgumpradiobutton-uonumgumpradiobuttongumpindex-radiobuttonid-value--uonumgumpradiobuttonanyanyany"></a>
#### `UO.NumGumpRadiobutton(gumpIndex, radiobuttonID, value)` — `UO.NumGumpRadiobutton(Any,Any,Any)`

**매개변수:** `gumpIndex` (Any), `radiobuttonID` (Any), `value` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-F#helper-f7b8d2ff632f4086).
- [`InjectionScript.Runtime.InjectionApiUO.SetIndexedGumpValue`](KO-Runtime-Helpers-4#helper-4a1554e8782dbe71): `SetIndexedGumpValue(Arg(0), "radio", Arg(1), Text(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(2)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "numgumpradiobutton": return SetIndexedGumpValue(Arg(0), "radio", Arg(1), Text(2));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-numgumptextentry"></a>

[Українська](UO-Commands-24#entry-api-uo-numgumptextentry) · [Русский](RU-UO-Commands-24#entry-api-uo-numgumptextentry) · [English](EN-UO-Commands-18#entry-api-uo-numgumptextentry) · [Deutsch](DE-UO-Commands-20#entry-api-uo-numgumptextentry) · [Français](FR-UO-Commands-20#entry-api-uo-numgumptextentry) · [Italiano](IT-UO-Commands-19#entry-api-uo-numgumptextentry) · [Español](ES-UO-Commands-19#entry-api-uo-numgumptextentry) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-numgumptextentry) · [日本語](JA-UO-Commands-21#entry-api-uo-numgumptextentry) · [한국어](KO-UO-Commands-20#entry-api-uo-numgumptextentry)

<a name="entry-api-uo-numgumptextentry-uonumgumptextentry"></a>
## UO.NumGumpTextEntry

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-numgumptextentry-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.NumGumpTextEntry(object? gumpIndex, object? textEntryID, object? value);
```

서버 검프의 입력 필드 텍스트를 인덱스별로 설정합니다.

<a name="entry-api-uo-numgumptextentry-매개변수"></a>
### 매개변수

- `gumpIndex` — 필수 int — 0부터 GetGumpsCount()-1까지 활성 서버 검프의 인덱스입니다. GumpID/serial가 아닙니다. 목록 외부의 음수와 인덱스는 유효하지 않습니다. 창을 열고 닫고 재정렬하면 색인이 변경될 수 있습니다. 행동하기 전에 GetGumpID/GetGumpSerial를 확인하세요.
- `textEntryID` - int - 검프 설명의 정확한 ID 요소입니다. 이는 요소의 일련번호가 아닙니다. 누락된 ID는 색인으로 대체되지 않습니다.
- `value` - string - 새 텍스트. 빈 문자열은 필드를 지웁니다. 필드 자체의 길이/문자 제한은 유지됩니다.

<a name="entry-api-uo-numgumptextentry-반환값"></a>
### 반환값

int (bool) — 1, 필요한 요소가 발견되고 최종 값이 지정된 요소와 일치하는 경우; 0 색인이 유효하지 않은 경우 ID/요소 유형이 누락되었거나 필드가 정확한 값을 사용하지 않은 경우입니다. 이미 설정된 값을 재설정해도 성공합니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-numgumptextentry-동작"></a>
### 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- 로컬 상태를 변경합니다. 필드와 선택된 라디오 버튼이 전송되고 버튼 응답이 이어집니다.
- 라디오 버튼을 선택하면 동일한 그룹의 인접한 라디오 버튼이 선택 취소됩니다. 일반 확인란은 독립적입니다.

<a name="entry-api-uo-numgumptextentry-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-numgumptextentry-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.NumGumpTextEntry(0, 33, "500");
UO.Print("NumGumpTextEntry: " + Convert.ToString(result));
```

<a name="entry-api-uo-numgumptextentry-1-값-설정-및-결과-확인---직접-스크립트"></a>
#### 1. 값 설정 및 결과 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0 — 창 인덱스; 33 — 정확한 TextEntryID; '500'는 새로운 값입니다. 검프에서 33를 ID로 바꾸세요.

```csharp
var ok = UO.NumGumpTextEntry(0, 33, "500");
if (Truth(ok == 0))
{
    UO.Print("Control missing or value rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-numgumptextentry-2-값-지우기---스크립트-기능"></a>
#### 2. 값 지우기 - 스크립트 기능

**매개변수와 실행 흐름:**

- ''는 필드를 지우거나 선택을 취소합니다. 필드의 새 값이 아닌 변경 성공이 반환됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.NumGumpTextEntry(0, 33, "");
    UO.Print(Convert.ToString(ok));
    return null;
}
```

<a name="entry-api-uo-numgumptextentry-3-답장-전-채우기---스크립트-클래스"></a>
#### 3. 답장 전 채우기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 100 - 서버 ButtonID 확인 예시; 창문의 ID를 교체해야 합니다. 0 ~ SendGumpSelect(0,100)는 창 인덱스입니다.
- 대답은 검프를 닫고 인덱스를 변경할 수 있습니다. 전송됨은 로컬 전송을 의미하며, 서버에서 확인되지 않은 작업의 결과입니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (Truth(UO.NumGumpTextEntry(0, 33, "500")))
        {
            var sent = UO.SendGumpSelect(0, 100);
            UO.Print(Convert.ToString(sent));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-numgumptextentry-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-numgumptextentry-uonumgumptextentrygumpindex-textentryid-value--uonumgumptextentryanyanyany"></a>
#### `UO.NumGumpTextEntry(gumpIndex, textEntryID, value)` — `UO.NumGumpTextEntry(Any,Any,Any)`

**매개변수:** `gumpIndex` (Any), `textEntryID` (Any), `value` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-5#helper-52edb019b57501d2).
- [`InjectionScript.Runtime.InjectionApiUO.SetIndexedGumpValue`](KO-Runtime-Helpers-4#helper-4a1554e8782dbe71): `SetIndexedGumpValue(Arg(0), "textentry", Arg(1), Text(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(2)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "numgumptextentry": return SetIndexedGumpValue(Arg(0), "textentry", Arg(1), Text(2));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-objatlayer"></a>

[Українська](UO-Commands-24#entry-api-uo-objatlayer) · [Русский](RU-UO-Commands-24#entry-api-uo-objatlayer) · [English](EN-UO-Commands-18#entry-api-uo-objatlayer) · [Deutsch](DE-UO-Commands-20#entry-api-uo-objatlayer) · [Français](FR-UO-Commands-20#entry-api-uo-objatlayer) · [Italiano](IT-UO-Commands-19#entry-api-uo-objatlayer) · [Español](ES-UO-Commands-19#entry-api-uo-objatlayer) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-objatlayer) · [日本語](JA-UO-Commands-21#entry-api-uo-objatlayer) · [한국어](KO-UO-Commands-20#entry-api-uo-objatlayer)

<a name="entry-api-uo-objatlayer-uoobjatlayer"></a>
## UO.ObjAtLayer

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-objatlayer-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.ObjAtLayer(object? layer);
```

자신의 캐릭터 장비 중 지정된 레이어에 있는 아이템을 찾습니다.

<a name="entry-api-uo-objatlayer-매개변수"></a>
### 매개변수

- `layer` — 하나의 필수 인수: 레이어 번호 1..29 또는 아래 목록의 문자열 이름. 숫자 0 및 이름 Invalid는 0를 제공합니다. 이름의 대소문자 및 후행 공백은 무시됩니다. 알 수 없는 문자열 이름으로 인해 스크립트 오류가 발생합니다. 숫자 문자열 "1"은 숫자 1를 대체하지 않습니다.

<a name="entry-api-uo-objatlayer-반환값"></a>
### 반환값

숫자 형식은 항목의 경우 int - serial를 반환하고, 비어 있거나 유효하지 않은 레이어의 경우 0를 반환합니다. 항목이 발견되면 문자열 형식은 "0x40001001" 형식의 string를 반환하고, 그렇지 않으면 int 0를 반환합니다. 이는 레이어 번호, graphic/type 또는 수량이 아닌 항목의 ID입니다. 메타데이터 object? 문자열 형식은 두 가지 가능한 결과 유형을 반영합니다.

<a name="entry-api-uo-objatlayer-동작"></a>
### 동작

- 로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동할 필요도 없습니다.
- 결과는 읽는 순간을 가리킨다. UO.Wait 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.
- 장비 데이터 self를 확인합니다. 팀에서는 가방을 개봉하거나, 물품을 올려 놓거나, 검사 요청을 보내지 않습니다.
- 1..29 외부의 숫자는 모듈로 변환 없이 0 256를 제공합니다. 예를 들어 257는 오른손을 선택할 수 없습니다.
- 지원되는 모든 숫자 레이어 및 문자열 이름:
- 1 OneHanded/Rhand/RightHand; 2 TwoHanded/Lhand/LeftHand; 3 Shoes; 4 Pants; 5 Shirt; 6 Helmet/Hat; 7 Gloves; 8 Ring; 9 Talisman; 10 Necklace/Neck.
- 11 Hair; 12 Waist; 13 Torso; 14 Bracelet/Brace; 15 Face; 16 Beard; 17 Tunic; 18 Earrings/Ear; 19 Arms; 20 Cloak.
- 21 Backpack/Bpack/BackpackLayer; 22 Robe; 23 Skirt; 24 Legs; 25 Mount; 26 ShopBuyRestock/Rstk; 27 ShopBuy/NRstk; 28 ShopSell/Sell; 29 Bank.

<a name="entry-api-uo-objatlayer-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-objatlayer-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

```csharp
object? item = UO.ObjAtLayer("Rhand");
if (item is string serial) UO.Print("Equipped serial: " + serial);
else UO.Print("The layer is empty");
```

<a name="entry-api-uo-objatlayer-1-레이어-이름별로-오른쪽에-있는-항목---직접-스크립트"></a>
#### 1. 레이어 이름별로 오른쪽에 있는 항목 - 직접 스크립트

**매개변수와 실행 흐름:**

- Rhand는 레이어 1를 선택합니다. 성공하면 hand는 16진수 문자열입니다. 없는 경우 숫자 0.
- Convert.ToString를 사용하면 두 가지 가능한 유형을 모두 출력할 수 있습니다. 결과는 무기의 graphic로 간주할 수 없습니다.

```csharp
object? hand = UO.ObjAtLayer("Rhand");
if (hand is string serial)
{
    UO.Print("Right hand serial: " + serial);
}
else
{
    UO.Print("Right hand is empty or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-objatlayer-2-번호-레이어-및-항목-속성---스크립트-기능"></a>
#### 2. 번호 레이어 및 항목 속성 - 스크립트 기능

**매개변수와 실행 흐름:**

- 숫자 2는 TwoHanded를 선택합니다. 이 양식은 항상 int를 반환합니다.
- Exists는 항목의 속성을 읽을 수 있는지 확인합니다. GetGraphic는 별도의 type를 반환합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.ObjAtLayer(2);
    if (Truth(UO.Exists(item)))
    {
        UO.Print("Two-handed layer serial: " + Convert.ToString(item));
        UO.Print("Graphic: " + UO.GetGraphic(item));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-objatlayer-3-배낭을-가져오고-잘못된-레이어가-있는지-확인하세요---스크립트-클래스"></a>
#### 3. 배낭을 가져오고 잘못된 레이어가 있는지 확인하세요 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 21—레이어 Backpack; 결과적으로 장비를 적재하기 전에는 0가 가능합니다.
- 257는 목록 외부에 있으며 항상 0을 제공합니다. 이는 1 레이어에 대한 대체 지정이 아닙니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var bag = UO.ObjAtLayer(21);
        var invalid = UO.ObjAtLayer(257);
        UO.Print("Backpack serial: " + Convert.ToString(bag));
        UO.Print("Invalid layer: " + Convert.ToString(invalid));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-objatlayer-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-objatlayer-uoobjatlayerlayer--uoobjatlayerany"></a>
#### `UO.ObjAtLayer(layer)` — `UO.ObjAtLayer(Any)`

**매개변수:** `layer` (Any/String)

**결과:** `dynamic` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-2#helper-28339a76fe87e261).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(ObjAtLayer(Text(0)))`.
- [`InjectionScript.Runtime.InjectionApiUO.ObjAtLayer`](KO-Runtime-Helpers-E#helper-e3833f35f4752c8a): `ObjAtLayer(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayer`](KO-Runtime-Helpers-D#helper-dc85d6b7f60a5bbd): `bridge.ObjAtLayer(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "objatlayer":

                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String

                        ? GetObject(ObjAtLayer(Text(0))) : bridge.ObjAtLayer(Arg(0)));
```

<a name="entry-api-uo-objatlayer-uoobjatlayerlayer--uoobjatlayerstring"></a>
#### `UO.ObjAtLayer(layer)` — `UO.ObjAtLayer(String)`

**매개변수:** `layer` (Any/String)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ObjAtLayer`](KO-Runtime-Helpers-E#helper-e3833f35f4752c8a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayer`](KO-Runtime-Helpers-D#helper-dc85d6b7f60a5bbd): `bridge.ObjAtLayer(ConvertLayer(layer))`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertLayer`](KO-Runtime-Helpers-6#helper-690790caec713dac): `ConvertLayer(layer)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public InjectionValue ObjAtLayer(string layer)

        {

            var id = bridge.ObjAtLayer(ConvertLayer(layer));

            if (id == 0)

                return InjectionValue.Zero;



            return new InjectionValue("0x" + id.ToString("X8"));

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-objatlayerex"></a>

[Українська](UO-Commands-24#entry-api-uo-objatlayerex) · [Русский](RU-UO-Commands-24#entry-api-uo-objatlayerex) · [English](EN-UO-Commands-18#entry-api-uo-objatlayerex) · [Deutsch](DE-UO-Commands-20#entry-api-uo-objatlayerex) · [Français](FR-UO-Commands-20#entry-api-uo-objatlayerex) · [Italiano](IT-UO-Commands-19#entry-api-uo-objatlayerex) · [Español](ES-UO-Commands-20#entry-api-uo-objatlayerex) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-objatlayerex) · [日本語](JA-UO-Commands-21#entry-api-uo-objatlayerex) · [한국어](KO-UO-Commands-20#entry-api-uo-objatlayerex)

<a name="entry-api-uo-objatlayerex-uoobjatlayerex"></a>
## UO.ObjAtLayerEx

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-objatlayerex-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.ObjAtLayerEx(object? layerType, object? playerID);
```

지정된 로드된 캐릭터에 대해 지정된 레이어의 항목/컨테이너를 읽습니다.

<a name="entry-api-uo-objatlayerex-매개변수"></a>
### 매개변수

- `layerType` — 레이어의 숫자 번호 1..29. 26 또는 "0x1A"와 같은 정수 또는 숫자 문자열을 허용합니다. 문자열 이름 Rhand/ShopBuyRestock 및 베어 레이어 상수는 여기서 숫자로 변환되지 않습니다. 숫자를 사용하세요.
- `playerID` — 문자 일련/mobile, 숫자, 16진수 문자열 또는 "self"/"lasttarget"와 같은 확인 가능한 개체 이름입니다. 아이템의 그래픽/type 또는 용기 자체의 ID는 적합하지 않습니다.

<a name="entry-api-uo-objatlayerex-반환값"></a>
### 반환값

int: 레이어에 있는 항목/컨테이너의 serial 또는 0 레이어가 비어 있거나 알 수 없는 경우 번호가 유효하지 않거나 로드된 모바일이 없습니다. 이는 bool 또는 레이어 번호가 아닙니다.

<a name="entry-api-uo-objatlayerex-동작"></a>
### 동작

- 읽기는 대상, 구매, 컨테이너 개봉 및 네트워크 요청 없이 로컬입니다.
- 1..29 범위가 확인됩니다. 부적절한 문자열 매개변수를 변환하면 오류가 발생할 수 있습니다. 숫자 대신 임의의 레이어 이름을 전달하면 안 됩니다.
- 문자열 레이어 이름이 있는 사용자 정의 문자에는 별도의 UO.ObjAtLayer을 사용할 수 있습니다. 레이어를 정적 인덱스 또는 검프 좌표인 world Z와 혼동하지 마세요.

<a name="entry-api-uo-objatlayerex-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-objatlayerex-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.ObjAtLayerEx(26, UO.GetSerial("lasttarget"));
UO.Print("ObjAtLayerEx: " + Convert.ToString(result));
```

<a name="entry-api-uo-objatlayerex-1-스토어-컨테이너-수신-및-제품-나열---직접-스크립트"></a>
#### 1. 스토어 컨테이너 수신 및 제품 나열 - 직접 스크립트

**매개변수와 실행 흐름:**

- LayerType=26; 플레이어ID=공급업체; 상점 — serial 컨테이너. GetContent의 경우 레이어 번호가 아닌 상점이 전달됩니다.
- 배열은 0부터 길이에서 1를 뺀 길이까지 인덱싱됩니다. 각 요소는 serial입니다. 빈 배열은 로드된 직접 요소가 없음을 의미합니다. 구매가 완료되지 않았습니다.

```csharp
var vendor = UO.GetSerial("lasttarget");
if (Truth(vendor == "0x00000000"))
{
    UO.Print("Vendor not selected");
    return null;
}
var shop = UO.ObjAtLayerEx(26, vendor);
if (Truth(shop == 0))
{
    UO.Print("ShopBuyRestock container is not loaded");
    return null;
}
UO.Print("Shop container ID: " + Convert.ToString(shop));
var items = UO.GetContent(shop);
var i = 0;
while (Truth(i < ArrayLength(items)))
{
    var item = items[i];
    UO.Print(UO.GetName(item) + " | ID: " + Convert.ToString(item));
    UO.Print("Graphic: " + Convert.ToString(UO.GetType(item)));
    i = i + 1;
}
UO.Print("Loaded entries: " + Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-objatlayerex-2-원하는-graphic-상품을-선택하고-수량계산---스크립트-기능"></a>
#### 2. 원하는 graphic 상품을 선택하고 수량계산 - 스크립트 기능

**매개변수와 실행 흐름:**

- wantedType는 graphic이고, 아이템은 개별 아이템의 ID입니다. 스택은 레코드/스택 수를 계산합니다. 단위는 숫자를 추가합니다.
- 이는 향후 구매 시 보장되는 잔액이 아니라 이미 받은 수량을 읽는 것입니다. 여기에는 지정된 가격이 없습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var vendor = UO.GetSerial("lasttarget");
    if (Truth(vendor == "0x00000000"))
    {
        UO.Print("Vendor not selected");
        return null;
    }

    var shop = UO.ObjAtLayerEx(26, vendor);
    if (Truth(shop == 0))
    {
        UO.Print("Shop layer is not loaded");
        return null;
    }

    var wantedType = 0x1766;
    var stacks = 0;
    var units = 0;
    var items = UO.GetContent(shop);
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        var item = items[i];
        if (Truth(UO.GetType(item) == wantedType))
        {
            stacks = stacks + 1;
            units = units + UO.GetQuantity(item);
        }

        i = i + 1;
    }

    UO.Print("Stacks: " + Convert.ToString(stacks) + " | Units: " + Convert.ToString(units));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-objatlayerex-3-전체-절차를-통해-3개의-스토어-레이어-비교---스크립트-클래스"></a>
#### 3. 전체 절차를 통해 3개의 스토어 레이어 비교 - 스크립트 클래스

**매개변수와 실행 흐름:**

- ShowVendorLayer 전체가 선언됩니다. 공급업체 - ID NPC, layerNumber - 26/27/28, 캡션 - 서명만 가능합니다.
- 컨테이너가 클라이언트에 알려지지 않았을 수 있습니다. 0는 GetContent 이전에 확인됩니다. 명시적인 GetContent(0)은 지상에 있는 항목을 요청하는 것을 의미하지만 여기서는 필요하지 않습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var vendor = UO.GetSerial("lasttarget");
        if (Truth(vendor == "0x00000000"))
        {
            UO.Print("Vendor not selected");
            return null;
        }

        ShowVendorLayer(vendor, 26, "ShopBuyRestock / Rstk");
        ShowVendorLayer(vendor, 27, "ShopBuy / NRstk");
        ShowVendorLayer(vendor, 28, "ShopSell / Sell");
        return null;
    }

    void ShowVendorLayer(dynamic vendor, dynamic layerNumber, dynamic caption)
    {
        var container = UO.ObjAtLayerEx(layerNumber, vendor);
        if (Truth(container == 0))
        {
            UO.Print(caption + ": not loaded");
            return;
        }

        var items = UO.GetContent(container);
        UO.Print(caption + " | Container ID: " + Convert.ToString(container));
        UO.Print("Loaded entries: " + Convert.ToString(ArrayLength(items)));
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-objatlayerex-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-objatlayerex-uoobjatlayerexlayertype-playerid--uoobjatlayerexanyany"></a>
#### `UO.ObjAtLayerEx(layerType, playerID)` — `UO.ObjAtLayerEx(Any,Any)`

**매개변수:** `layerType` (Any), `playerID` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-7#helper-7a35ccd56cf11be0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayerEx`](KO-Runtime-Helpers-4#helper-4c0cced5e4e97076): `bridge.ObjAtLayerEx(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "objatlayerex": return new InjectionValue(bridge.ObjAtLayerEx(Arg(0), Arg(1)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-obstaclelookahead"></a>

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead"></a>
<a name="entry-api-uo-obstaclelookahead-uoobstaclelookahead"></a>
## UO.ObstacleLookAhead

[진입점 구현](KO-Runtime-Entry-Points#entry-uo-obstaclelookahead)

[Українська](UO-Topic-gameplay-settings#uo-obstaclelookahead) · [English](EN-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Русский](RU-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Français](FR-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Italiano](IT-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Español](ES-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [日本語](JA-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [한국어](KO-UO-Topic-gameplay-settings#uo-obstaclelookahead)

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-signatures"></a>
<a name="entry-api-uo-obstaclelookahead-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.ObstacleLookAhead();
void UO.ObstacleLookAhead(int value);
```

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-purpose"></a>
<a name="entry-api-uo-obstaclelookahead-목적"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 경로 앞부분 확인.

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-parameters"></a>
<a name="entry-api-uo-obstaclelookahead-매개변수"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `int` | 경로 앞부분 확인. 월드 타일. 값은 0…5 범위로 제한됩니다. |

매개변수가 없습니다. → getter.

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-returns"></a>
<a name="entry-api-uo-obstaclelookahead-반환값"></a>
### 반환값

`int` — 현재 값입니다. 읽기는 동작을 시작하지 않습니다. 설정 메서드는 값을 반환하지 않습니다.

기본값: `3`.

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-ownership"></a>
<a name="entry-api-uo-obstaclelookahead-적용-범위"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-behavior"></a>
<a name="entry-api-uo-obstaclelookahead-실제-동작"></a>
### 실제 동작

Step은 실행별 제한된 장애물 회피 계획기를 사용합니다. 검색은 작은 단위로 나누어 수행하고 예산 0은 우회 검색을 끕니다. 앞부분 확인이 0이어도 다음 타일은 검사합니다. MoveTo 경로에는 별도의 명시적 인수가 있습니다.

`InjectionRuntimeState.ObstacleLookAhead → BackNewbieNavigationRoute.IsClearAhead`.

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-examples"></a>
<a name="entry-api-uo-obstaclelookahead-독립-실행-예제"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
int current = UO.ObstacleLookAhead();
UO.Print("ObstacleLookAhead: " + current);
```

```csharp
UO.AutoNavigateAroundObstacles(true);
UO.ObstacleLookAhead(5);
UO.Print("Look-ahead: " + UO.ObstacleLookAhead());
UO.Print("Step result: " + UO.Step(2, false));
```

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-chat"></a>
<a name="entry-api-uo-obstaclelookahead-채팅에서-실행"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,ObstacleLookAhead
,ObstacleLookAhead 5
```

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-related"></a>
<a name="entry-api-uo-obstaclelookahead-관련-명령"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.AutoNavigateAroundObstacles](KO-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [UO.ObstacleScanDistance](KO-UO-Topic-gameplay-settings#uo-obstaclescandistance)


<a name="entry-api-uo-obstaclescandistance"></a>

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance"></a>
<a name="entry-api-uo-obstaclescandistance-uoobstaclescandistance"></a>
## UO.ObstacleScanDistance

[진입점 구현](KO-Runtime-Entry-Points#entry-uo-obstaclescandistance)

[Українська](UO-Topic-gameplay-settings#uo-obstaclescandistance) · [English](EN-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Русский](RU-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Français](FR-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Italiano](IT-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Español](ES-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [日本語](JA-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [한국어](KO-UO-Topic-gameplay-settings#uo-obstaclescandistance)

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-signatures"></a>
<a name="entry-api-uo-obstaclescandistance-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.ObstacleScanDistance();
void UO.ObstacleScanDistance(int value);
```

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-purpose"></a>
<a name="entry-api-uo-obstaclescandistance-목적"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 측면 우회 범위.

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-parameters"></a>
<a name="entry-api-uo-obstaclescandistance-매개변수"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `int` | 측면 우회 범위. 월드 타일. 값은 0…5 범위로 제한됩니다. |

매개변수가 없습니다. → getter.

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-returns"></a>
<a name="entry-api-uo-obstaclescandistance-반환값"></a>
### 반환값

`int` — 현재 값입니다. 읽기는 동작을 시작하지 않습니다. 설정 메서드는 값을 반환하지 않습니다.

기본값: `2`.

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-ownership"></a>
<a name="entry-api-uo-obstaclescandistance-적용-범위"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-behavior"></a>
<a name="entry-api-uo-obstaclescandistance-실제-동작"></a>
### 실제 동작

Step은 실행별 제한된 장애물 회피 계획기를 사용합니다. 검색은 작은 단위로 나누어 수행하고 예산 0은 우회 검색을 끕니다. 앞부분 확인이 0이어도 다음 타일은 검사합니다. MoveTo 경로에는 별도의 명시적 인수가 있습니다.

`InjectionRuntimeState.ObstacleScanDistance → bounded Step detour planner`.

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-examples"></a>
<a name="entry-api-uo-obstaclescandistance-독립-실행-예제"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
int current = UO.ObstacleScanDistance();
UO.Print("ObstacleScanDistance: " + current);
```

```csharp
UO.AutoNavigateAroundObstacles(true);
UO.ObstacleScanDistance(0);
UO.Print("No detour search: " + UO.ObstacleScanDistance());
UO.ObstacleScanDistance(3);
UO.Print("Lateral budget: " + UO.ObstacleScanDistance());
```

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-chat"></a>
<a name="entry-api-uo-obstaclescandistance-채팅에서-실행"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,ObstacleScanDistance
,ObstacleScanDistance 3
```

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-related"></a>
<a name="entry-api-uo-obstaclescandistance-관련-명령"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.AutoNavigateAroundObstacles](KO-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [UO.ObstacleLookAhead](KO-UO-Topic-gameplay-settings#uo-obstaclelookahead)


<a name="entry-api-uo-online"></a>

[Українська](UO-Commands-24#entry-api-uo-online) · [Русский](RU-UO-Commands-24#entry-api-uo-online) · [English](EN-UO-Commands-18#entry-api-uo-online) · [Deutsch](DE-UO-Commands-20#entry-api-uo-online) · [Français](FR-UO-Commands-20#entry-api-uo-online) · [Italiano](IT-UO-Commands-20#entry-api-uo-online) · [Español](ES-UO-Commands-20#entry-api-uo-online) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-online) · [日本語](JA-UO-Commands-22#entry-api-uo-online) · [한국어](KO-UO-Commands-20#entry-api-uo-online)

<a name="entry-api-uo-online-uoonline"></a>
## UO.Online

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-online-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Online();
```

현재 세션이 게임 세계에 있는지, 게임 연결이 열려 있는지 확인합니다. 캐릭터 행동 전이나 입장 대기 중에 사용하세요.

<a name="entry-api-uo-online-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-online-반환값"></a>
### 반환값

int. 1 - 플레이어, 로드된 카드 및 활성 게임 소켓이 동시에 있습니다. 그렇지 않으면 0. 열린 클라이언트 창, 캐릭터 목록 또는 로그인 단계의 TCP 연결은 1를 의미하지 않습니다. 숫자 플래그 int: 1(조건 충족), 0(조건 충족되지 않음). 이는 숫자 플래그입니다. C#에서 결과를 확인하세요!= 0 또는 결과 == 0입니다. int와 true/false 및 if(결과)를 직접 비교하는 것은 허용되지 않습니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-online-동작"></a>
### 동작

- 매개변수가 없습니다: serial, type, 캐릭터 이름 및 IP는 전송할 수 없습니다. UO.Online(), UO.Connected(), UO.IsOnline()도 같은 것을 확인하세요. 이는 다른 관리자 프로필이 아닌 해당 세션 소유자의 상태입니다.
- 이 명령은 로컬 상태만 읽습니다. 핑을 보내지 않고, 연결하지 않고, 일시 중지하지 않으며, 인터넷 가용성을 확인하지 않습니다. 읽은 후 연결이 변경될 수 있습니다. 1는 다음 작업의 성공을 보장하지 않습니다.
- UO.Wait에는 밀리초가 걸립니다. 연결이 끊어지면 자동 일시 중지하고 예제 실행을 수동으로 일시 중지합니다. 시간 초과 확인은 일시 중지가 제거된 후에만 계속됩니다. 이러한 명령은 일시 중지를 해제하지 않으며 자동 재연결을 활성화하지 않습니다.

<a name="entry-api-uo-online-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-online-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Online();
UO.Print("Online: " + Convert.ToString(result));
```

<a name="entry-api-uo-online-1-게임-스킬을-오프라인으로-수행하지-마세요---직접-스크립트"></a>
#### 1. 게임 스킬을 오프라인으로 수행하지 마세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- false는 0와 동일합니다. return은 Main을 UseSkill로 종료합니다. 스킬 이름인 UseSkill의 유일한 매개변수는 하이드입니다. 1를 사용하면 스크립트는 스킬 사용만을 요청합니다. 결과는 캐릭터와 서버의 상태에 따라 달라집니다.
- 이 명령은 로컬 상태만 읽습니다. 핑을 보내지 않고, 연결하지 않고, 일시 중지하지 않으며, 인터넷 가용성을 확인하지 않습니다. 읽은 후 연결이 변경될 수 있습니다. 1는 다음 작업의 성공을 보장하지 않습니다.

```csharp
if (Truth(Truth(UO.Online()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-online-2-연결이-없을-때-연결-요청---스크립트-기능"></a>
#### 2. 연결이 없을 때 연결 요청 - 스크립트 기능

**매개변수와 실행 흐름:**

- 0과의 비교는 자동 재연결 설정이 아닌 현재 연결 상태를 확인합니다. 인수가 없는 Connect는 저장된 설정을 사용하고 로그인이 완료될 때까지 기다리지 않습니다. 이미 시작된 로그인 중에 명령을 반복해도 두 번째 세션이 생성되어서는 안 됩니다.
- 이 명령은 로컬 상태만 읽습니다. 핑을 보내지 않고, 연결하지 않고, 일시 중지하지 않으며, 인터넷 가용성을 확인하지 않습니다. 읽은 후 연결이 변경될 수 있습니다. 1는 다음 작업의 성공을 보장하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Online() == 0))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-online-3-시간-제한으로-세상이-준비될-때까지-기다리기---시나리오-수업"></a>
#### 3. 시간 제한으로 세상이 준비될 때까지 기다리기 - 시나리오 수업

**매개변수와 실행 흐름:**

- WaitForWorld(timeoutMs)는 내장 명령이 아닌 완전히 표시된 사용자 정의 함수입니다. 5000 — 예산(밀리초), UO.Wait(50) — 확인 간격. 음수 값은 false를 제공합니다. 0 기성 세계만 허용됩니다. Timer는 초를 측정하므로 그 차이에 1000을 곱합니다. 자동 일시중지는 미리 꺼야 하며, 그렇지 않으면 기본 종료됩니다. 이 함수는 Connect를 호출하지 않으며 시간이 만료되어도 시작된 입력을 취소하지 않습니다.
- 이 명령은 로컬 상태만 읽습니다. 핑을 보내지 않고, 연결하지 않고, 일시 중지하지 않으며, 인터넷 가용성을 확인하지 않습니다. 읽은 후 연결이 변경될 수 있습니다. 1는 다음 작업의 성공을 보장하지 않습니다.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
        {
            return null;
        }

        if (Truth(await WaitForWorld(5000)))
        {
            UO.UseSkill("Hiding");
        }

        return null;
    }

    async Task<dynamic> WaitForWorld(dynamic timeoutMs)
    {
        if (Truth(timeoutMs < 0))
        {
            return false;
        }

        var started = Environment.TickCount;
        while (!(Truth(UO.Online())))
        {
            if (Truth((Environment.TickCount - started) * 1000.0 >= timeoutMs))
            {
                return false;
            }

            await Delay(50);
        }

        return true;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-online-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-online-uoonline--uoonline"></a>
#### `UO.Online()` — `UO.Online()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Online]`](KO-Runtime-Helpers-C#helper-ca87f1a438835003).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](KO-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.IsOnline()
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-opendoor"></a>

<a name="entry-api-uo-opendoor-uoopendoor"></a>
## UO.OpenDoor

[Українська](UO-Topic-movement-Part-2#uo-opendoor) · [Русский](RU-UO-Topic-movement-Part-2#uo-opendoor) · [English](EN-UO-Topic-movement-Part-2#uo-opendoor) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-opendoor) · [Français](FR-UO-Topic-movement-Part-2#uo-opendoor) · [Italiano](IT-UO-Topic-movement-Part-2#uo-opendoor) · [Español](ES-UO-Topic-movement-Part-2#uo-opendoor) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-opendoor) · [日本語](JA-UO-Topic-movement-Part-2#uo-opendoor) · [한국어](KO-UO-Topic-movement-Part-2#uo-opendoor)

<a name="entry-api-uo-opendoor-uo-opendoor-c-시그니처"></a>
<a name="entry-api-uo-opendoor-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.OpenDoor();
```

캐릭터에게 문을 열어달라고 요청합니다.

<a name="entry-api-uo-opendoor-uo-opendoor-매개변수"></a>
<a name="entry-api-uo-opendoor-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-opendoor-uo-opendoor-반환값"></a>
<a name="entry-api-uo-opendoor-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-opendoor-uo-opendoor-동작"></a>
<a name="entry-api-uo-opendoor-동작"></a>
### 동작

- OpenDoor는 Invoke를 통해 GameActions.OpenDoor를 호출합니다. 직렬 도어는 허용되지 않습니다. 검색 및 발견 규칙은 GameActions/server에 속합니다.
- 예제에서 UO.Wait는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

<a name="entry-api-uo-opendoor-uo-opendoor-독립-실행-c-스크립트"></a>
<a name="entry-api-uo-opendoor-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-opendoor-uo-opendoor-간단한-예제"></a>
<a name="entry-api-uo-opendoor-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.OpenDoor");
UO.OpenDoor();
```

<a name="entry-api-uo-opendoor-uo-opendoor-1-직접-통화---직접-스크립트"></a>
<a name="entry-api-uo-opendoor-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 캐릭터에게 문을 열어달라고 요청합니다.

```csharp
UO.OpenDoor();
```

<a name="entry-api-uo-opendoor-uo-opendoor-2-명시적-옵션---스크립트-기능"></a>
<a name="entry-api-uo-opendoor-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- OpenDoor는 Invoke를 통해 GameActions.OpenDoor를 호출합니다. 직렬 도어는 허용되지 않습니다. 검색 및 발견 규칙은 GameActions/server에 속합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.OpenDoor();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-opendoor-uo-opendoor-3-전체-도우미-기능---스크립트-클래스"></a>
<a name="entry-api-uo-opendoor-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 예제에서 UO.Wait는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.OpenDoor();
        UO.Wait(250);
        UO.Print("Door request sent");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-opendoor-uo-opendoor-명령-구현"></a>
<a name="entry-api-uo-opendoor-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-opendoor-uo-opendoor-uoopendoor--uoopendoor"></a>
<a name="entry-api-uo-opendoor-uoopendoor--uoopendoor"></a>
#### `UO.OpenDoor()` — `UO.OpenDoor()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-C#helper-c0d3da23d94e3998).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenDoor`](KO-Runtime-Helpers-D#helper-ddf8ee58689cc375): `bridge.OpenDoor()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "opendoor": bridge.OpenDoor(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---


<a name="entry-api-uo-paralyzed"></a>

[Українська](UO-Commands-24#entry-api-uo-paralyzed) · [Русский](RU-UO-Commands-24#entry-api-uo-paralyzed) · [English](EN-UO-Commands-19#entry-api-uo-paralyzed) · [Deutsch](DE-UO-Commands-20#entry-api-uo-paralyzed) · [Français](FR-UO-Commands-20#entry-api-uo-paralyzed) · [Italiano](IT-UO-Commands-20#entry-api-uo-paralyzed) · [Español](ES-UO-Commands-20#entry-api-uo-paralyzed) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-paralyzed) · [日本語](JA-UO-Commands-22#entry-api-uo-paralyzed) · [한국어](KO-UO-Commands-20#entry-api-uo-paralyzed)

<a name="entry-api-uo-paralyzed-uoparalyzed"></a>
## UO.Paralyzed

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-paralyzed-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Paralyzed();
int UO.Paralyzed(object? value);
```

클라이언트에 알려진 캐릭터의 마비 플래그를 확인합니다.

<a name="entry-api-uo-paralyzed-매개변수"></a>
### 매개변수

- `value` - 선택 사항 serial/ID mobile: 숫자, 16진수 문자열, self, lasttarget 또는 기타 표준 개체 이름 또는 AddObject 이름. 이것은 graphic/type이 아닙니다. 인수가 없으면 self가 사용됩니다. 알 수 없는 이름은 0에서 해결됩니다. 타겟이 열리지 않습니다.

<a name="entry-api-uo-paralyzed-반환값"></a>
### 반환값

숫자 플래그 int: 1 (조건 충족) - 로드됨 mobile에는 플래그 IsParalyzed이 있습니다. 0 (조건이 충족되지 않음) - 플래그 없음, mobile 알 수 없음, 삭제되었거나 개체가 항목입니다. 이는 마비 시간이 아니며 0 결과로 이동 능력을 보장하지 않습니다.

<a name="entry-api-uo-paralyzed-동작"></a>
### 동작

- 마비 플래그를 확인하려면 Paralyzed를 사용하세요. Is/Get, GetParalisa, Frozen 및 GetLocked 옵션은 동일한 플래그를 읽습니다.
- 이 명령은 로컬 데이터만 읽습니다. 마비를 적용하거나 제거하지 않으며, 마비가 끝날 때까지 기다리지 않으며, 서버에 업데이트 요청을 보내지 않습니다.
- 이 명령의 결과는 int 유형입니다. if (value != 0) 또는 if (value == 0)를 사용하세요. true/false 및 C#의 if (값)과의 직접 비교는 허용되지 않습니다. 값은 수량이나 ID이 아닌 플래그의 의미를 유지합니다.

<a name="entry-api-uo-paralyzed-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-paralyzed-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Paralyzed();
UO.Print("Paralyzed: " + Convert.ToString(result));
```

<a name="entry-api-uo-paralyzed-1-true---직접-스크립트를-통해-자신을-테스트해-보세요"></a>
#### 1. true - 직접 스크립트를 통해 자신을 테스트해 보세요.

**매개변수와 실행 흐름:**

- 빈 괄호는 self를 선택합니다. 상태는 플래그의 하나의 스냅샷을 저장합니다. true은 수치상수 1입니다.
- false 결과는 벽, 체력 부족 또는 기타 정지 이유를 배제하지 않습니다.

```csharp
var state = UO.Paralyzed();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-paralyzed-2-선택됨-확인-mobile---스크립트-기능"></a>
#### 2. 선택됨 확인 mobile - 스크립트 기능

**매개변수와 실행 흐름:**

- target은 마지막 타겟의 16진수 문자열 serial을 저장합니다. IsNpc는 플레이어를 포함하여 로드된 mobile인지 확인합니다.
- 인수가 포함된 명령은 대상을 읽습니다. 그녀는 새로운 캐릭터를 선택하거나 변경하지 않습니다 lasttarget.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.Paralyzed(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-paralyzed-3-마비가-제거될-때까지-제한된-대기---시나리오-수업"></a>
#### 3. 마비가 제거될 때까지 제한된 대기 - 시나리오 수업

**매개변수와 실행 흐름:**

- 100ms 동안 10 이상 일시 중지되지 않습니다. 인수 없이 호출할 때마다 self를 다시 읽습니다.
- 루프 후에는 self 존재 여부를 별도로 확인합니다. 이는 약 1초 동안의 관찰과 명령 실행을 합한 것이며 마비가 완전히 제거된다는 보장은 없습니다.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var attempts = 0;
        while (Truth(Truth(UO.Paralyzed()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.Paralyzed()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-paralyzed-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-paralyzed-uoparalyzed--uoparalyzed"></a>
#### `UO.Paralyzed()` — `UO.Paralyzed()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-5#helper-54eaf71af84ac0d0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](KO-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "paralyzed": return new InjectionValue(bridge.GetLocked(bridge.Self));
```

<a name="entry-api-uo-paralyzed-uoparalyzedvalue--uoparalyzedany"></a>
#### `UO.Paralyzed(value)` — `UO.Paralyzed(Any)`

**매개변수:** `value` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Paralyzed]`](KO-Runtime-Helpers-A#helper-ae0a936722d56b88).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](KO-Runtime-Helpers-3#helper-3af2b32770c25baa).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](KO-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](KO-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-partyacceptinvite"></a>

[Українська](UO-Commands-24#entry-api-uo-partyacceptinvite) · [Русский](RU-UO-Commands-24#entry-api-uo-partyacceptinvite) · [English](EN-UO-Commands-19#entry-api-uo-partyacceptinvite) · [Deutsch](DE-UO-Commands-20#entry-api-uo-partyacceptinvite) · [Français](FR-UO-Commands-20#entry-api-uo-partyacceptinvite) · [Italiano](IT-UO-Commands-20#entry-api-uo-partyacceptinvite) · [Español](ES-UO-Commands-20#entry-api-uo-partyacceptinvite) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-partyacceptinvite) · [日本語](JA-UO-Commands-22#entry-api-uo-partyacceptinvite) · [한국어](KO-UO-Commands-20#entry-api-uo-partyacceptinvite)

<a name="entry-api-uo-partyacceptinvite-uopartyacceptinvite"></a>
## UO.PartyAcceptInvite

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-partyacceptinvite-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.PartyAcceptInvite();
```

저장된 그룹 초대를 수락합니다.

<a name="entry-api-uo-partyacceptinvite-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-partyacceptinvite-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-partyacceptinvite-동작"></a>
### 동작

- PartyAcceptInvite Party.Inviter가 0이 아닌 경우 RequestPartyAccept를 보내고 로컬에서 Leader=Inviter를 할당하고 Inviter를 지웁니다. 초대가 없으면 아무 조치도 없습니다.
- 예제에서 UO.Wait는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

<a name="entry-api-uo-partyacceptinvite-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-partyacceptinvite-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.PartyAcceptInvite");
UO.PartyAcceptInvite();
```

<a name="entry-api-uo-partyacceptinvite-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 저장된 그룹 초대를 수락합니다.

```csharp
UO.PartyAcceptInvite();
```

<a name="entry-api-uo-partyacceptinvite-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- PartyAcceptInvite Party.Inviter가 0이 아닌 경우 RequestPartyAccept를 보내고 로컬에서 Leader=Inviter를 할당하고 Inviter를 지웁니다. 초대가 없으면 아무 조치도 없습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.PartyAcceptInvite();
    UO.Print(UO.InParty());
    return null;
}
```

<a name="entry-api-uo-partyacceptinvite-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 예제에서 UO.Wait는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.PartyAcceptInvite();
        UO.Wait(500);
        UO.Print(UO.GetArrayLength(UO.PartyMembersList()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-partyacceptinvite-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-partyacceptinvite-uopartyacceptinvite--uopartyacceptinvite"></a>
#### `UO.PartyAcceptInvite()` — `UO.PartyAcceptInvite()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-7#helper-7e84cbf9516be394).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyAcceptInvite`](KO-Runtime-Helpers-2#helper-27205c40bd7c2bd4): `bridge.PartyAcceptInvite()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "partyacceptinvite": bridge.PartyAcceptInvite(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-partycanlootme"></a>

[Українська](UO-Commands-24#entry-api-uo-partycanlootme) · [Русский](RU-UO-Commands-24#entry-api-uo-partycanlootme) · [English](EN-UO-Commands-19#entry-api-uo-partycanlootme) · [Deutsch](DE-UO-Commands-20#entry-api-uo-partycanlootme) · [Français](FR-UO-Commands-20#entry-api-uo-partycanlootme) · [Italiano](IT-UO-Commands-20#entry-api-uo-partycanlootme) · [Español](ES-UO-Commands-20#entry-api-uo-partycanlootme) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-partycanlootme) · [日本語](JA-UO-Commands-22#entry-api-uo-partycanlootme) · [한국어](KO-UO-Commands-20#entry-api-uo-partycanlootme)

<a name="entry-api-uo-partycanlootme-uopartycanlootme"></a>
## UO.PartyCanLootMe

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-partycanlootme-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.PartyCanLootMe(object? value);
```

파티원이 시체에서 아이템을 제거할 수 있는지 여부를 변경합니다.

<a name="entry-api-uo-partycanlootme-매개변수"></a>
### 매개변수

- `value` - 0가 꺼집니다. 0이 아닌 모든 정수가 포함됩니다.

<a name="entry-api-uo-partycanlootme-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-partycanlootme-동작"></a>
### 동작

- PartyCanLoot는 로컬에서 Party.CanLoot를 설정하고 RequestPartyLootState(활성화)를 호출합니다. 0이 아닌 값이 켜지고, 0가 꺼집니다. 서버는 여전히 규칙을 확인합니다.
- Bridge는 게임 스트림에 대한 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

<a name="entry-api-uo-partycanlootme-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-partycanlootme-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.PartyCanLootMe");
UO.PartyCanLootMe(1);
```

<a name="entry-api-uo-partycanlootme-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 파티원이 시체에서 아이템을 제거할 수 있는지 여부를 변경합니다.

```csharp
UO.PartyCanLootMe(1);
```

<a name="entry-api-uo-partycanlootme-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- PartyCanLoot는 로컬에서 Party.CanLoot를 설정하고 RequestPartyLootState(활성화)를 호출합니다. 0이 아닌 값이 켜지고, 0가 꺼집니다. 서버는 여전히 규칙을 확인합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.PartyCanLootMe(0);
    return null;
}
```

<a name="entry-api-uo-partycanlootme-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Bridge는 게임 스트림에 대한 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        ApplyMode(1);
        return null;
    }

    void ApplyMode(dynamic mode)
    {
        UO.PartyCanLootMe(mode);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-partycanlootme-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-partycanlootme-uopartycanlootmevalue--uopartycanlootmeany"></a>
#### `UO.PartyCanLootMe(value)` — `UO.PartyCanLootMe(Any)`

**매개변수:** `value` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-8#helper-8e3b20d44576e177).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyCanLoot`](KO-Runtime-Helpers-1#helper-1f2ec060ab360d7d): `bridge.PartyCanLoot(Arg(0) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "partycanlootme": bridge.PartyCanLoot(Arg(0) != 0); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-partydeclineinvite"></a>

[Українська](UO-Commands-24#entry-api-uo-partydeclineinvite) · [Русский](RU-UO-Commands-24#entry-api-uo-partydeclineinvite) · [English](EN-UO-Commands-19#entry-api-uo-partydeclineinvite) · [Deutsch](DE-UO-Commands-20#entry-api-uo-partydeclineinvite) · [Français](FR-UO-Commands-20#entry-api-uo-partydeclineinvite) · [Italiano](IT-UO-Commands-20#entry-api-uo-partydeclineinvite) · [Español](ES-UO-Commands-20#entry-api-uo-partydeclineinvite) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-partydeclineinvite) · [日本語](JA-UO-Commands-22#entry-api-uo-partydeclineinvite) · [한국어](KO-UO-Commands-20#entry-api-uo-partydeclineinvite)

<a name="entry-api-uo-partydeclineinvite-uopartydeclineinvite"></a>
## UO.PartyDeclineInvite

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-partydeclineinvite-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.PartyDeclineInvite();
```

저장된 그룹 초대를 거절합니다.

<a name="entry-api-uo-partydeclineinvite-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-partydeclineinvite-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-partydeclineinvite-동작"></a>
### 동작

- PartyDeclineInvite Party.Inviter가 0이 아니면 Send_PartyDecline을 보내고 Inviter를 지웁니다. 초대가 없으면 아무 조치도 없습니다.
- 예제에서 UO.Wait는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

<a name="entry-api-uo-partydeclineinvite-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-partydeclineinvite-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.PartyDeclineInvite");
UO.PartyDeclineInvite();
```

<a name="entry-api-uo-partydeclineinvite-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 저장된 그룹 초대를 거절합니다.

```csharp
UO.PartyDeclineInvite();
```

<a name="entry-api-uo-partydeclineinvite-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- PartyDeclineInvite Party.Inviter가 0이 아니면 Send_PartyDecline을 보내고 Inviter를 지웁니다. 초대가 없으면 아무 조치도 없습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.PartyDeclineInvite();
    UO.Print(UO.InParty());
    return null;
}
```

<a name="entry-api-uo-partydeclineinvite-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 예제에서 UO.Wait는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.PartyDeclineInvite();
        UO.Wait(500);
        UO.Print(UO.GetArrayLength(UO.PartyMembersList()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-partydeclineinvite-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-partydeclineinvite-uopartydeclineinvite--uopartydeclineinvite"></a>
#### `UO.PartyDeclineInvite()` — `UO.PartyDeclineInvite()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-7#helper-7ce7397bff30c9c4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyDeclineInvite`](KO-Runtime-Helpers-4#helper-4dd2b45d8ec7b8b8): `bridge.PartyDeclineInvite()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "partydeclineinvite": bridge.PartyDeclineInvite(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-partyleave"></a>

[Українська](UO-Commands-24#entry-api-uo-partyleave) · [Русский](RU-UO-Commands-24#entry-api-uo-partyleave) · [English](EN-UO-Commands-19#entry-api-uo-partyleave) · [Deutsch](DE-UO-Commands-20#entry-api-uo-partyleave) · [Français](FR-UO-Commands-20#entry-api-uo-partyleave) · [Italiano](IT-UO-Commands-20#entry-api-uo-partyleave) · [Español](ES-UO-Commands-20#entry-api-uo-partyleave) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-partyleave) · [日本語](JA-UO-Commands-22#entry-api-uo-partyleave) · [한국어](KO-UO-Commands-20#entry-api-uo-partyleave)

<a name="entry-api-uo-partyleave-uopartyleave"></a>
## UO.PartyLeave

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-partyleave-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.PartyLeave();
```

현재 캐릭터에게 그룹 탈퇴를 요청합니다.

<a name="entry-api-uo-partyleave-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-partyleave-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-partyleave-동작"></a>
### 동작

- PartyLeave 플레이어가 있으면 GameActions.RequestPartyQuit(_world.Player)를 호출합니다. 플레이어가 없으면 아무 것도 보내지 않습니다.
- 예제에서 UO.Wait는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

<a name="entry-api-uo-partyleave-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-partyleave-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.PartyLeave");
UO.PartyLeave();
```

<a name="entry-api-uo-partyleave-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 현재 캐릭터에게 그룹 탈퇴를 요청합니다.

```csharp
UO.PartyLeave();
```

<a name="entry-api-uo-partyleave-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- PartyLeave 플레이어가 있으면 GameActions.RequestPartyQuit(_world.Player)를 호출합니다. 플레이어가 없으면 아무 것도 보내지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.InParty()))
    {
        UO.PartyLeave();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-partyleave-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 예제에서 UO.Wait는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.PartyLeave();
        UO.Wait(500);
        UO.Print(UO.InParty());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-partyleave-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-partyleave-uopartyleave--uopartyleave"></a>
#### `UO.PartyLeave()` — `UO.PartyLeave()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-7#helper-7753cf59007b65e8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyLeave`](KO-Runtime-Helpers-E#helper-ec77b11e3257b27d): `bridge.PartyLeave()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "partyleave": bridge.PartyLeave(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-partymemberslist"></a>

[Українська](UO-Commands-24#entry-api-uo-partymemberslist) · [Русский](RU-UO-Commands-24#entry-api-uo-partymemberslist) · [English](EN-UO-Commands-19#entry-api-uo-partymemberslist) · [Deutsch](DE-UO-Commands-20#entry-api-uo-partymemberslist) · [Français](FR-UO-Commands-20#entry-api-uo-partymemberslist) · [Italiano](IT-UO-Commands-20#entry-api-uo-partymemberslist) · [Español](ES-UO-Commands-20#entry-api-uo-partymemberslist) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-partymemberslist) · [日本語](JA-UO-Commands-22#entry-api-uo-partymemberslist) · [한국어](KO-UO-Commands-20#entry-api-uo-partymemberslist)

<a name="entry-api-uo-partymemberslist-uopartymemberslist"></a>
## UO.PartyMembersList

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-partymemberslist-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.PartyMembersList();
```

Bridge는 비어 있지 않은 Party.Members 항목을 필터링하고 목록 순서대로 serial 저장합니다.

<a name="entry-api-uo-partymemberslist-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-partymemberslist-반환값"></a>
### 반환값

로컬 Party.Members의 int serial 멤버 배열. 빈 항목/일련번호=0는 제외됩니다. 배열이 비어 있을 수 있습니다.

<a name="entry-api-uo-partymemberslist-동작"></a>
### 동작

- Bridge는 비어 있지 않은 Party.Members 항목을 필터링하고 목록 순서대로 serial 저장합니다. 호출은 서버에서 그룹을 업데이트하지 않으며 구성원을 초대하지 않습니다.
- 현재 로컬 상태를 읽습니다. 패키지, 대상 또는 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

<a name="entry-api-uo-partymemberslist-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-partymemberslist-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.PartyMembersList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-partymemberslist-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- Bridge는 비어 있지 않은 Party.Members 항목을 필터링하고 목록 순서대로 serial 저장합니다.

```csharp
var members = UO.PartyMembersList();
UO.Print(UO.GetArrayLength(members));
```

<a name="entry-api-uo-partymemberslist-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- Bridge는 비어 있지 않은 Party.Members 항목을 필터링하고 목록 순서대로 serial 저장합니다. 호출은 서버에서 그룹을 업데이트하지 않으며 구성원을 초대하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var members = UO.PartyMembersList();
    if (Truth(UO.GetArrayLength(members) > 0))
    {
        UO.Print(Hex(members[0]));
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-partymemberslist-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 현재 로컬 상태를 읽습니다. 패키지, 대상 또는 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var before = UO.PartyMembersList();
        UO.Wait(500);
        var after = UO.PartyMembersList();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-partymemberslist-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-partymemberslist-uopartymemberslist--uopartymemberslist"></a>
#### `UO.PartyMembersList()` — `UO.PartyMembersList()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-F#helper-f57d4a0c8a2f4e9d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyMembersList`](KO-Runtime-Helpers-E#helper-e7392d5628e42c16): `bridge.PartyMembersList()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "partymemberslist":

                    return new InjectionValue(bridge.PartyMembersList().Select(serial => new InjectionValue(serial)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


