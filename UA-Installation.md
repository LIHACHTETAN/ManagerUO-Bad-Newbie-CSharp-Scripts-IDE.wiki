# Встановлення

<!-- LOCALIZED-NAVIGATION:START -->
**Навігація:**
- [Посібник](Manual-UA)
- [Встановлення](UA-Installation)
- [Bad Newbie](UA-Bad-Newbie)
- [Yoko Runtime та IDE](UA-Yoko)
- [AutoLoad та макроси](UA-AutoLoad)
- [API Manual](UA-API-Manual)
- [Повний Runtime API](Runtime-API-Manual)
- [Складання й тестування](UA-Build-and-Testing)
- [Усунення проблем](UA-Troubleshooting)
- [Мови](Languages)

**Age of Power:**
- [Огляд](UA-Age-of-Power)
- [Команди сервера](UA-Age-of-Power-Console-Commands)
- [Квести](UA-Age-of-Power-Quests)
- [Крафт](UA-Age-of-Power-Crafting)
- [Ресурси](UA-Age-of-Power-Resources)
- [Каталог предметів](UA-Item-Guide-Age-of-Power)
<!-- LOCALIZED-NAVIGATION:END -->

## Вимоги

- Windows x64;
- розпакований архів збірки;
- легально отримані ігрові дані Ultima Online;
- дані доступу до потрібного ігрового сервера.

Готовий клієнт зібраний як Windows NativeAOT-застосунок. Для звичайного запуску готового клієнта .NET SDK встановлювати не потрібно.

## Вибір редакції

Пакет містить дві редакції клієнта:

- `client` — Bad Newbie разом із Yoko Injection Runtime, IDE та API Manual;
- `client-without-yoko` — Bad Newbie без інтерфейсу й Runtime Yoko.

Їм відповідають вихідні коди `project` та `project-without-yoko`. Додаткові приватні для клієнта шрифти містяться в `open-font-pack`, а звіти складання й тестів — у `verification`.

## Встановлення готового клієнта

1. Розпакуйте весь архів в окремий каталог із правом запису. Не запускайте програму безпосередньо з ZIP.
2. Відкрийте `client` або `client-without-yoko`.
3. Запустіть `ClassicUO.exe`, не відокремлюючи його від сусідніх бібліотек і каталогів payload.
4. Якщо з’явиться запит, укажіть каталог із даними Ultima Online.
5. Звичайним способом налаштуйте адресу сервера, порт, обліковий запис і профіль.

Ігрові дані не входять до цього проєкту. Вибраний набір даних має відповідати серверу.

## Перевірка завантаженого архіву

Порівняйте SHA-256 архіву зі значенням у файлі `.sha256.txt`, опублікованому поруч:

```powershell
Get-FileHash .\ClassicUO-BadNewbie-YokoInjection.zip -Algorithm SHA256
```

Показане значення має збігатися повністю. Точна назва ZIP може відрізнятися.

## Перший запуск Yoko

У повній редакції:

1. відкрийте **Options → Yoko Injection**;
2. виберіть AutoLoad-файл для поточного персонажа й натисніть **Apply**;
3. відкрийте Yoko IDE;
4. створіть або відкрийте скрипт із `SUB Main()`;
5. перевірте його клавішею `F6`;
6. запустіть поточний скрипт через `F5` або `SUB Main()` без налагоджувача через `Ctrl+F5`.

Докладніше: [Yoko Runtime та IDE](UA-Yoko) і [AutoLoad та макроси](UA-AutoLoad).

## Оновлення наявного клієнта

Перед заміною зробіть резервну копію власних профілів, AutoLoad-файлів, `Autoload\Scripts` і користувацьких `Fonts`. Розпаковуйте новий пакет у чистий каталог і повертайте лише особисті дані. Не копіюйте поверх нього старі виконувані файли, розширення IDE або згенеровані залежності — змішування може повернути помилки попередньої збірки.

<!-- LOCALIZED-NAVIGATION:START -->
**Навігація:**
- [Посібник](Manual-UA)
- [Встановлення](UA-Installation)
- [Bad Newbie](UA-Bad-Newbie)
- [Yoko Runtime та IDE](UA-Yoko)
- [AutoLoad та макроси](UA-AutoLoad)
- [API Manual](UA-API-Manual)
- [Повний Runtime API](Runtime-API-Manual)
- [Складання й тестування](UA-Build-and-Testing)
- [Усунення проблем](UA-Troubleshooting)
- [Мови](Languages)

**Age of Power:**
- [Огляд](UA-Age-of-Power)
- [Команди сервера](UA-Age-of-Power-Console-Commands)
- [Квести](UA-Age-of-Power-Quests)
- [Крафт](UA-Age-of-Power-Crafting)
- [Ресурси](UA-Age-of-Power-Resources)
- [Каталог предметів](UA-Item-Guide-Age-of-Power)
<!-- LOCALIZED-NAVIGATION:END -->
