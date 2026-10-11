[Українська](Troubleshooting) · [Русский](RU-Troubleshooting) · [English](EN-Troubleshooting) · [Deutsch](DE-Troubleshooting) · [Français](FR-Troubleshooting) · [Italiano](IT-Troubleshooting) · [Español](ES-Troubleshooting) · [繁體中文](ZH-TW-Troubleshooting) · [日本語](JA-Troubleshooting) · [한국어](KO-Troubleshooting)

# Усунення проблем

## Файл не запускається

Збережіть його як `.csx`, виконайте Validate та виправте діагностику Roslyn. Код запускається зверху донизу; клас `Program` не потрібний.

## Немає підказок

Використовуйте C# Scripts IDE повної сесії. Перевірте, чи файл розпізнаний як C#-скрипт. Підказки надходять із Roslyn через міст сесії.

## Зупинка чекає на завершення операції

Використовуйте `WaitAsync` та передавайте `Cancellation` в асинхронні операції. Довільний блокуючий сторонній виклик не повинен підтримувати скасування.

## Менеджер та автономний клієнт відрізняються

Перевірте вибраний профіль, сесію та каталоги інсталяції. Не змішуйте файли різних збірок, що виконуються. [Склад](Installation)
