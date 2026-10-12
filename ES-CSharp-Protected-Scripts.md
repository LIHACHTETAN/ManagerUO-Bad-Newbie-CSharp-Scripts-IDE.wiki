[Українська](CSharp-Protected-Scripts) · [Русский](RU-CSharp-Protected-Scripts) · [English](EN-CSharp-Protected-Scripts) · [Deutsch](DE-CSharp-Protected-Scripts) · [Français](FR-CSharp-Protected-Scripts) · [Italiano](IT-CSharp-Protected-Scripts) · [Español](ES-CSharp-Protected-Scripts) · [繁體中文](ZH-TW-CSharp-Protected-Scripts) · [日本語](JA-CSharp-Protected-Scripts) · [한국어](KO-CSharp-Protected-Scripts)

# Scripts C# protegidos y contraseña

[Home](ES-Home) · [C# IDE](ES-CSharp-IDE) · [Compilar y descompilar C#](ES-CSharp-Compile-and-Decompile) · [Scripts C# protegidos y contraseña](ES-CSharp-Protected-Scripts)

Guarde `.csx`, `.cs` o `.csproj`, elija Cifrar, confirme la contraseña y guarde `.cse`. Contiene código ejecutable y originales cifrados por separado. Conserve los archivos fuente aparte.

Ejecutar `.cse` no requiere contraseña. Añádalo a AutoLoad o a un conjunto de scripts. El IDE muestra metadatos; pausar, continuar, detener y las rutinas nombradas usan el mismo runtime C#.

Elija Descifrar e introduzca la contraseña correcta para restaurar las fuentes. Cada descifrado la solicita. Una contraseña incorrecta no revela código ni modifica la salida. Para `.csproj` elija una carpeta vacía para proyecto, código, recursos y configuración. Mueva las fuentes externas dentro del proyecto o corrija las referencias antes de cifrar.

La contraseña se usa solo para cifrar y descifrar. Los originales exactos están protegidos; el código ejecutable puede reconstruirse aproximadamente mediante descompilación. No se guardan contraseñas en scripts, ajustes ni registros.
