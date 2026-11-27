[Українська](Troubleshooting) · [Русский](RU-Troubleshooting) · [English](EN-Troubleshooting) · [Deutsch](DE-Troubleshooting) · [Français](FR-Troubleshooting) · [Italiano](IT-Troubleshooting) · [Español](ES-Troubleshooting) · [繁體中文](ZH-TW-Troubleshooting) · [日本語](JA-Troubleshooting) · [한국어](KO-Troubleshooting)

# Solución de problemas

[Sesiones de juego y reconexión](ES-Sessions-and-Reconnect) · [Códigos de error y solución de problemas](ES-Errors)

## El archivo no se ejecutará

Guárdelo como `.csx`, ejecute Validar y corrija el diagnóstico de Roslyn. El código va de arriba a abajo; la clase `Program` no es necesaria.

## Sin pistas

Abre el archivo como script de C# en C# Scripts IDE. Roslyn ofrece sugerencias y validación también en el editor sin conexión de Manager.

## Deja de esperar a que se complete la operación.

Utilice `WaitAsync` y pase `Cancellation` a operaciones asincrónicas. No se requiere un bloqueo arbitrario de una llamada de terceros para respaldar la cancelación.

## El administrador y el cliente independiente son diferentes

Verifique los directorios de perfil, sesión e instalación seleccionados. No mezcle archivos ejecutables de diferentes ensamblados. [Composición](ES-Installation)
