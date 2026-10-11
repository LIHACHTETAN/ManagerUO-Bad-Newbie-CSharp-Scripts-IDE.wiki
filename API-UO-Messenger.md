[Українська](API-UO-Messenger) · [Русский](RU-API-UO-Messenger) · [English](EN-API-UO-Messenger) · [Deutsch](DE-API-UO-Messenger) · [Français](FR-API-UO-Messenger) · [Italiano](IT-API-UO-Messenger) · [Español](ES-API-UO-Messenger) · [繁體中文](ZH-TW-API-UO-Messenger) · [日本語](JA-API-UO-Messenger) · [한국어](KO-API-UO-Messenger)

# UO.Messenger

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.Messenger(object? arg0);
```

Створює об'єкт для текстових повідомлень та отримання повідомлень Telegram, Discord або Viber. Наприклад, скрипт може повідомити про закінчення збору ресурсів або перевірити запит зупинки від вказаного користувача. Створення об'єкта ще не підключає робота і нічого не відправляє.

## Параметри

- `provider` - string: "telegram", "discord" або "viber"; регістр не важливий. Інші значення викликають помилку.

## Повернене значення

Object Messenger. Це не bool і не ID. ID повідомлень, відправників і чатів у цьому об'єкті завжди string: порівнюйте їх з рядками, не перетворюйте через Convert.ToInt32/Convert.ToDouble.

## Поведінка

- `Provider() → string`; `Connected() → 1/0` (true/false): постачальник та результат останньої перевірки авторизації. Connected не гарантує доступність Інтернету цієї секунди.
- `Connect(token) → null`: перевіряє токен бота; `ConnectFromFile(path) → null`: читає токен UTF-8 з файлу до 1024 байт. Відносний шлях вважається від поточного папки скрипта. Повторне підключення вимагає Disconnect. Помилки можна перехопити Try/Catch.
- `Disconnect() → null`: припиняє локальний прийом, очищує токен та курсори; об'єкт можна знову підключити. `Dispose() → null`: закриває об'єкт остаточно.
- `SendMessage(text, recipient) → string`: ID прийнятого повідомлення. Параметри - текст і рядковий chat ID Telegram, channel ID Discord або ID передплатника Viber. Ліміти довжини: 4096/2000/7000 відповідно; також Viber JSON ≤30000 байт. Порожній текст заборонено. Discord не створює згадки everyone/ролей.
- `WatchChannel(channelId) → null`: Discord, запам'ятовує поточне останнє повідомлення та читає лише наступні. `WatchChannel(channelId, afterMessageId) → null`: починає після заданого рядкового ID; "0" включає історію. До 32 каналів на об'єкт.
- `Receive(timeoutSeconds) → Array`; `Receive()`: таймойт 0. Діапазон 0..20 секунд; пустий масив означає відсутність доступних текстових повідомлень. Telegram використовує long polling, Discord опитує вибрані канали, Viber читає чергу webhook. Запит може зайняти до 30 секунд.
- Кожен «MessengerMessage»: «`Id()`», «`SenderId()`», «`SenderName()`», «`ChatId()`», «`Text()`» → string. Поста Telegram від каналу може не бути SenderId. Вкладення, нетекстові події та повідомлення Discord від роботів не повертаються.
- `RetryAfter() → int`: скільки секунд чекати після обмеження сервісу. До закінчення цього терміну нові HTTP-запити не виконуються. Надсилання після збою не повторюється автоматично: сервер міг уже прийняти повідомлення.
- `StartReceiver(localPort, publicHttpsUrl) → int`: тільки Viber; порт 1..65535, повертає зайнятий локальний порт. Публічна HTTPS-адреса повинна закінчуватися /viber/ і заздалегідь пересилати POST на 127.0.0.1:порт/viber/ з вихідним тілом та заголовком підпису. Метод реєструє webhook у Viber.
- Потрібен токен бота, не пароль особистого облікового запису. Telegram з існуючим webhook відхиляється без його видалення. Discord вимагає прав читання/надсилання каналу та MESSAGE_CONTENT для доступного тексту; Viber відправляє користувачам, що підписалися.
- Receive зберігає курсор лише після розбору всієї пачки. Telegram/Discord повертають до 100 записів за запит; викликайте Receive знову для наступних пачок. Discord без другого аргументу WatchChannel пропускає стару історію.
- Viber перевіряє HMAC-SHA256 вихідного тіла. Черга - 100 повідомлень, повторні ID зберігаються для останніх 2048 доставок; переповнення дає HTTP 503 для повтору сервісом. Потрібен HTTPS-проксі з Content-Length; chunked-запити на локальному вході відхиляються.
- Токен не записується у профіль, текст помилок та історію аргументів Connect. Використовуйте ConnectFromFile, щоб не зберігати його в змінних скриптах, видимих ​​відладчику. Не публікуйте файли токенів.
- Створюйте об'єкт усередині процедури. Не більше 32 одночасно; Using/Dispose звільняє його раніше. При завершенні, помилці або зупинці скрипту всі його messenger-об'єкти закриваються. Закриття Viber-приймача не видаляє webhook у сервісу.
- Це текстовий інтерфейс: він не виконує отриманий текст як код і не підключає ігрові облікові записи. Умови довіри до відправника ставить сам скрипт.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Telegram: повідомлення після завершення роботи – прямий скрипт

**Параметри та порядок виконання:**

- Покладіть telegram-token.txt поряд зі скриптом, замініть 12345678 на свій chat ID. Приклад відправляє одне повідомлення та повертає рядковий ID; отримання відповіді сервера не підтверджує прочитання людиною.
- Вам потрібні власні налаштування бота. Приклади перевіряються локальними тестовими відповідями; вони не були надіслані реальним користувачам.

```csharp
var bot = UO.Messenger("telegram");
using (var resource = bot)
{
    bot.ConnectFromFile("telegram-token.txt");
    var messageId = bot.SendMessage("Harvest finished", "12345678");
    return messageId;
}
```

### 2. Discord: запит зупинки від вибраного користувача – функція сценарію

**Параметри та порядок виконання:**

- Вкажіть свій канал і ID дозволеного відправника. true означає, що за цю перевірку надійшов текст stop від нього; сам приклад не зупиняє рух. Цей результат можна використовувати за умови власного робочого циклу.
- Вам потрібні власні налаштування бота. Приклади перевіряються локальними тестовими відповідями; вони не були надіслані реальним користувачам.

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

### 3. Завантажити налаштування приймача з JSON-файлу - клас сценарію

**Параметри та порядок виконання:**

- System.Text.Json читає локальний port/publicUrl. Токен зберігається в окремому локальному файлі; реальні відправки не виконуються цим прикладом. Перевіряється довірений SenderId, а не довільний вхідний текст.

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
