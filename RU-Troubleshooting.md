[Українська](Troubleshooting) · [Русский](RU-Troubleshooting) · [English](EN-Troubleshooting) · [Deutsch](DE-Troubleshooting) · [Français](FR-Troubleshooting) · [Italiano](IT-Troubleshooting) · [Español](ES-Troubleshooting) · [繁體中文](ZH-TW-Troubleshooting) · [日本語](JA-Troubleshooting) · [한국어](KO-Troubleshooting)

# Устранение проблем

## Файл не запускается

Сохраните его как `.csx`, выполните Validate и исправьте диагностику Roslyn. Код запускается сверху вниз; класс `Program` не нужен.

## Нет подсказок

Используйте C# Scripts IDE подключённой полной сессии. Проверьте, что файл распознан как C#-скрипт. Подсказки поступают из Roslyn через мост сессии.

## Остановка ожидает завершения операции

Используйте `WaitAsync` и передавайте `Cancellation` в асинхронные операции. Произвольный блокирующий сторонний вызов не обязан поддерживать отмену.

## Менеджер и автономный клиент отличаются

Проверьте выбранный профиль, сессию и каталоги установки. Не смешивайте исполняемые файлы разных сборок. [Состав](RU-Installation)
