[Українська](API-UO-Messenger) · [Русский](RU-API-UO-Messenger) · [English](EN-API-UO-Messenger) · [Deutsch](DE-API-UO-Messenger) · [Français](FR-API-UO-Messenger) · [Italiano](IT-API-UO-Messenger) · [Español](ES-API-UO-Messenger) · [繁體中文](ZH-TW-API-UO-Messenger) · [日本語](JA-API-UO-Messenger) · [한국어](KO-API-UO-Messenger)

# UO.Messenger

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.Messenger(object? arg0);
```

문자 알림 및 Telegram, Discord 또는 Viber 메시지 수신을 위한 개체를 생성합니다. 예를 들어 스크립트는 리소스 수집 종료를 알리거나 미리 지정된 사용자의 중지 요청을 확인할 수 있습니다. 개체를 생성해도 아직 봇에 연결되지 않으며 아무 것도 보내지 않습니다.

## 매개변수

- `provider` - string: "전보", "디스코드" 또는 "바이버"; 경우는 중요하지 않습니다. 다른 값은 오류를 발생시킵니다.

## 반환값

개체 Messenger. 이것은 bool도 아니고 ID도 아닙니다. ID 이 개체의 메시지, 보낸 사람 및 채팅은 항상 string입니다. 문자열과 비교하고 Convert.ToInt32/Convert.ToDouble를 통해 변환하지 마세요.

## 동작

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

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 텔레그램: 작업 완료 후 알림 - 직접 스크립트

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

### 2. Discord: 선택한 사용자의 요청 중지 - 스크립트 기능

**매개변수와 실행 흐름:**

- 채널과 ID 허용된 발신자를 입력하세요. true 이 수표가 그 사람으로부터 문자 중지를 받았다는 의미입니다. 예제 자체는 움직임을 멈추지 않습니다. 이 결과는 귀하의 듀티 사이클 조건에서 사용될 수 있습니다.
- 자신만의 봇 설정이 필요합니다. 예제는 로컬 테스트 답변으로 테스트됩니다. 실제 사용자에게 전송되지 않았습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

### 3. JSON 파일에서 수신기 설정 로드 - 스크립트 클래스

**매개변수와 실행 흐름:**

- System.Text.Json은 로컬 포트/publicUrl를 읽습니다. 토큰은 별도의 로컬 파일에 저장됩니다. 이 예에서는 실제 디스패치가 수행되지 않습니다. 임의의 수신 텍스트가 아닌 신뢰할 수 있는 SenderId이 확인되었습니다.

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
