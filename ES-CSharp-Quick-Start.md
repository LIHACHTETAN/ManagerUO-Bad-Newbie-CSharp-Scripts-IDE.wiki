[Українська](CSharp-Quick-Start) · [Русский](RU-CSharp-Quick-Start) · [English](EN-CSharp-Quick-Start) · [Deutsch](DE-CSharp-Quick-Start) · [Français](FR-CSharp-Quick-Start) · [Italiano](IT-CSharp-Quick-Start) · [Español](ES-CSharp-Quick-Start) · [繁體中文](ZH-TW-CSharp-Quick-Start) · [日本語](JA-CSharp-Quick-Start) · [한국어](KO-CSharp-Quick-Start)

# Primer script C#

1. Abra C# Scripts IDE en la edición completa o en la sesión del administrador seleccionado.
2. Crea un archivo y guárdalo con la extensión `.csx`.
3. Verifique el archivo a través de Validar, luego ejecútelo a través de Ejecutar.

```csharp
UO.Print("Hello from C#!");
await WaitAsync(100);
UO.Print($"Position: {UO.GetX()}, {UO.GetY()}");
```

El código se ejecuta de arriba a abajo. No es necesario crear la clase `Program` o el método `Main`. El nombre `Main` en la lista del administrador indica el punto de inicio del archivo.

`UO` se refiere al carácter de la sesión actual. `WaitAsync` realiza una espera cancelable; `Args` contiene argumentos de inicio; `Cancellation` – token de parada.

La pausa preserva el estado de progreso. Al detenerlo, el script finaliza en un punto de ejecución controlado. Cerrar el editor y detener el script son acciones diferentes.

[Ejemplos](ES-Examples-and-Recipes) · [AutoLoad](ES-AutoLoad-and-Macros)
