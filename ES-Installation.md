[Українська](Installation) · [Русский](RU-Installation) · [English](EN-Installation) · [Deutsch](DE-Installation) · [Français](FR-Installation) · [Italiano](IT-Installation) · [Español](ES-Installation) · [繁體中文](ZH-TW-Installation) · [日本語](JA-Installation) · [한국어](KO-Installation)

# Instalación

[ManagerUO V70.0.2 Rev 14](ES-Rev14-Guide)

Plataforma de destino: Windows x64. Desempaquete todo el paquete en un directorio de escritura separado. Los datos del juego Ultima Online se suministran por separado.

| Catálogo | Destino |
| --- | --- |
| `ManagerUO` | Carpeta de la versión instalada o portátil con Manager, Full Client y el IDE de scripts C# |
| `Project_Manager` | Fuentes del administrador y SessionHost |
| `Project_Full` | Fuentes de la edición completa |

Los programas portátiles usan .NET 10 Desktop Runtime x64 instalado. Manager requiere Microsoft Edge WebView2 Runtime y el IDE de C# también utiliza Node.js. El instalador completo de Manager UO incluye instaladores separados para estos componentes y Visual C++ Redistributable x64.

En la carpeta `ManagerUO`, ejecuta `ClassicUO.Manager.exe` para gestionar perfiles. Manager detecta automáticamente el Full Client incluido. Para jugar en modo independiente, ejecuta `ClassicUO.exe`.

`ClassicUO.SessionHost.exe`, `ClassicUO.SessionTools.exe`, `ClassicUO.CompilerHost.exe` y sus bibliotecas compartidas se encuentran junto a los dos ejecutables. El editor `Theia` y el manual `API Manual` están en subcarpetas.
