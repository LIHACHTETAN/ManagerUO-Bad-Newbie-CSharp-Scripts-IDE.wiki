# ClassicUO — Руководство на русском языке

[Все языки](Languages) · [Главная Wiki](Home)

## О сборке

**ClassicUO — Bad Newbie & Yoko Injection Edition** — неофициальная расширенная сборка ClassicUO для Windows x64. Она включает настройки Bad Newbie, Yoko Injection Runtime, отдельное окно IDE на Eclipse Theia и API Manual, построенный по фактической регистрации Runtime.

Игровые данные Ultima Online в комплект не входят.

## Быстрая навигация

- [Установка](Installation)
- [Редакции и состав архива](Editions-and-Package-Layout)
- [Bad Newbie](Bad-Newbie-Features)
- [Шрифты и цвета](Typography-and-Fonts)
- [Hover Cards и Info Bar](Hover-Cards-and-Info-Bar)
- [Индикаторы каста и движение](Cast-Indicators-and-Movement)
- [Обзор Age of Power](Age-of-Power)
- [Консольные команды сервера](Age-of-Power-Console-Commands)
- [Квесты](Age-of-Power-Quests)
- [Крафт](Age-of-Power-Crafting)
- [Ресурсы](Age-of-Power-Resources)
- [Yoko Runtime](Yoko-Injection-Runtime)
- [Yoko IDE](Yoko-IDE)
- [AutoLoad и макросы](AutoLoad-and-Macros)
- [API Manual](API-Manual-and-Inspector)
- [Сборка и тестирование](Build-from-Source)
- [Устранение неполадок](Troubleshooting)

## Первый Yoko-скрипт

```vb
SUB Main()
    UO.Print('Yoko запущен')
END SUB
```

Точка входа — `SUB Main()`. Весь файл индексируется сразу; прокручивать документ до конца не нужно.

## Основные клавиши IDE

| Действие | Клавиша |
| --- | --- |
| Запустить текущий скрипт | `F5` |
| Запустить `SUB Main` без отладки | `Ctrl+F5` |
| Начать отладку | `F4` |
| Проверить синтаксис | `F6` |
| Пауза/продолжение | `F7` |
| Continue | `F8` |
| Breakpoint | `F9` |
| Step Over | `F10` |
| Step Into | `F11` |
| Step Out | `Shift+F11` |
| Stop | `Shift+F5` |

## Безопасность

Перед использованием автоматизации проверьте правила игрового сервера. Не загружайте на GitHub логины, пароли, личные профили, журналы, закрытые скрипты и игровые данные.
