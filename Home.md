# ClassicUO — Українське керівництво

Готується **V52.0.13**: [перевірені зміни API та приклади](V52-Runtime-API). Реліз і повний переклад довідника ще не завершені.

[API 51.0.1: команди та приклади](Runtime-API-Manual) · [Сценарії](Runtime-API-Usage)

<!-- LOCALIZED-NAVIGATION:START -->
## Швидкий старт

- [Головна](Manual-UA)
- [Про проєкт](Manual-UA)
- [Встановлення](UA-Installation)
- [Редакції та склад](Manual-UA)
- [Мови](Languages)

## ClassicUO / Bad Newbie

- [Можливості Bad Newbie](UA-Bad-Newbie)
- [Шрифти та кольори](UA-Bad-Newbie)
- [Hover Cards та Info Bar](UA-Bad-Newbie)
- [Каст і рух](UA-Bad-Newbie)
- [Локалізація](UA-Bad-Newbie)
- [Налаштування та профілі](UA-Bad-Newbie)

## Age of Power

- [Огляд світу](UA-Age-of-Power)
- [Консольні команди](UA-Age-of-Power-Console-Commands)
- [Квести та NPC](UA-Age-of-Power-Quests)
- [Крафт — зміст](UA-Age-of-Power-Crafting)
- [Каталог предметів: ресурси, навички та інструменти](UA-Item-Guide-Age-of-Power)
- [Ресурси та способи отримання](UA-Age-of-Power-Resources)

## Yoko Injection

- [Runtime](UA-Yoko)
- [Yoko IDE](UA-Yoko)
- [Швидкий старт скриптів](UA-Yoko)
- [AutoLoad та макроси](UA-AutoLoad)
- [API Manual та Inspector](UA-API-Manual)
- [Повний Runtime API](Runtime-API-Manual)
- [Алфавітний покажчик API](Runtime-API-Alphabetical-Index)
- [Аудит Runtime API](Runtime-API-Audit)

## Розробка та публікація

- [Архітектура](UA-Build-and-Testing)
- [Складання з вихідного коду](UA-Build-and-Testing)
- [Тестування](UA-Build-and-Testing)
- [Усунення проблем](UA-Troubleshooting)
- [FAQ](UA-Troubleshooting)
- [Безпека та правила](UA-Troubleshooting)
- [Порядок завантаження файлів](UA-Build-and-Testing)
- [Публікація Wiki](UA-Build-and-Testing)
<!-- LOCALIZED-NAVIGATION:END -->

![ClassicUO Age of Power — Київ, воїн і українська символіка](images/wiki-hero-kyiv-warrior.png)

## Докладні розділи українською

- [Встановлення](UA-Installation)
- [Налаштування Bad Newbie](UA-Bad-Newbie)
- [Огляд Age of Power](UA-Age-of-Power)
- [Консольні команди сервера](UA-Age-of-Power-Console-Commands)
- [Квести](UA-Age-of-Power-Quests)
- [Крафт](UA-Age-of-Power-Crafting)
- [Ресурси](UA-Age-of-Power-Resources)
- [Yoko Injection Runtime та IDE](UA-Yoko)
- [AutoLoad та макроси](UA-AutoLoad)
- [API Manual та Inspector](UA-API-Manual)
- [Складання й тестування](UA-Build-and-Testing)
- [Усунення проблем](UA-Troubleshooting)

## Про збірку

**ClassicUO — Bad Newbie & Yoko Injection Edition** — неофіційна збірка для Windows x64. Вона поєднує ClassicUO, розширені налаштування Bad Newbie, Yoko Injection Runtime, окреме вікно IDE на Eclipse Theia та API Manual, що створюється з фактичної реєстрації Runtime.

Ігрові дані Ultima Online до пакета не входять. Проєкт не є офіційним продуктом Electronic Arts, Broadsword, Ultima Online або команди ClassicUO.

## Склад пакета

- `client` — готовий повний клієнт із Yoko;
- `project` — вихідний код повної редакції;
- `client-without-yoko` — готовий клієнт лише з Bad Newbie;
- `project-without-yoko` — вихідний код без Yoko;
- `open-font-pack` — необов’язкові шрифти з відкритими ліцензіями;
- `verification` — звіти складання та тестів.

## Встановлення

1. Розпакуйте архів збірки в окрему папку з правом запису.
2. Виберіть `client` або `client-without-yoko`.
3. Запустіть `ClassicUO.exe`.
4. Вкажіть каталог легально отриманих даних Ultima Online.
5. Налаштуйте сервер та обліковий запис.

Порівняйте SHA-256 архіву зі значенням у сусідньому файлі `.sha256.txt`.

## Bad Newbie

Відкрийте **Options → Bad Newbie**. Доступні:

- дальність видимості та лінія території;
- обхід перешкод із запасом до п’яти додаткових клітин;
- окремі індикатори касту для свого персонажа, інших гравців і NPC/монстрів;
- довжина індикатора `0–200` пікселів, де `0` приховує його;
- незалежні шрифт, розмір і колір для інтерфейсу, журналу, чату, overhead, імен, шкоди, tooltip, hover-карток і підписів касту;
- власні `.ttf` та `.otf` із папки `Fonts`;
- картки наведення для персонажів, предметів, backpack, вкладених контейнерів, екіпірування та тайлів;
- Info Bar, AutoLoot, AutoBuy і AutoSell.

Якщо ввімкнено **Use original game/source color**, зміна шрифту зберігає початковий динамічний UO hue та не робить текст чорним.

Hover-картка показує лише доступні клієнтові дані: серверну назву, локальний підпис, serial, graphic/body/tile ID, hue, кількість, координати, контейнер, layer та отримані властивості. Приховані серверні значення не вигадуються.

## Yoko Runtime

Точка входу Yoko BASIC:

```vb
SUB Main()
    UO.Print('Yoko запущено')
END SUB
```

Після відкриття або зміни одразу індексується весь файл. Прокручувати документ донизу не потрібно. Кілька скриптів можуть працювати паралельно та мають незалежні стани.

У довгих циклах використовуйте `UO.Wait(...)`, щоб інтерфейс клієнта залишався чутливим.

## Yoko IDE

Використовується **Eclipse Theia** з Monaco. Є Explorer, Editor, Outline, Problems, Output, Debug Console, API Inspector, Variables, Watch, Call Stack і API Manual.

Кольори стану: зелений — працює, жовтий — пауза, чорний/звичайний колір теми — вибраний зупинений скрипт.

| Дія | Клавіша |
| --- | --- |
| Запуск поточного скрипта | `F5` |
| Запуск `SUB Main` без налагодження | `Ctrl+F5` |
| Почати налагодження | `F4` |
| Перевірити синтаксис | `F6` |
| Пауза/продовження | `F7` |
| Continue | `F8` |
| Breakpoint | `F9` |
| Step Over | `F10` |
| Step Into | `F11` |
| Step Out | `Shift+F11` |
| Stop | `Shift+F5` |
| Restart Debugging | `Ctrl+Shift+F5` |
| Документація символу | `Ctrl+F1` |

Поточний рядок підсвічується. Покрокові команди доступні, коли налагоджувач зупинився на інструкції.

## AutoLoad і макроси

AutoLoad-файли лежать у корені `Autoload`, звичайні скрипти — у `Autoload\Scripts`. Підтримуються `.sc`, `.inj`, `.bas` і `.txt`.

Активний файл вибирається в **Options → Yoko Injection** та зберігається окремо для кожного персонажа. Під час входу запускається лише `SUB Main()` вибраного AutoLoad.

У **Options → Macros → Classic**:

- **Yoko Auto Load** показує процедури вибраного AutoLoad та прив’язує їх до клавіш;
- **Yoko Example** зберігає повний скрипт `SUB Main() ... END SUB` у звичайному профілі макросів.

Новий безіменний файл IDE зберігається в `Autoload\Scripts`, а відкритий файл — за початковим шляхом.

## API Manual

Єдиним джерелом істини є реєстрація Runtime. Manual містить реальні сигнатури, параметри, значення за замовчуванням, return/effect, допустимі значення, маршрут даних і приклади Yoko. Користувацькі `SUB` та `FUNCTION` залишаються в Outline.

Аудит API: відсутніх, незареєстрованих, дубльованих або помилкових записів і прикладів — `0`.

## Типові проблеми

- Порожній API Manual: перевірте повний `client` і не змішуйте його зі старими файлами IDE.
- `Already running: Main`: зупиніть активний екземпляр перед новим запуском.
- F10/F11 неактивні: запустіть Debug і зупиніться на breakpoint.
- Клієнт зависає: додайте `UO.Wait(...)` у цикли.
- Немає індикатора NPC: перевірте окремий флажок, довжину, видимість і серверні події.

Перед автоматизацією перевірте правила свого сервера. Не публікуйте логіни, паролі, особисті профілі, журнали та ігрові дані.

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
