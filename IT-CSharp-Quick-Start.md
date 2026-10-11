[Українська](CSharp-Quick-Start) · [Русский](RU-CSharp-Quick-Start) · [English](EN-CSharp-Quick-Start) · [Deutsch](DE-CSharp-Quick-Start) · [Français](FR-CSharp-Quick-Start) · [Italiano](IT-CSharp-Quick-Start) · [Español](ES-CSharp-Quick-Start) · [繁體中文](ZH-TW-CSharp-Quick-Start) · [日本語](JA-CSharp-Quick-Start) · [한국어](KO-CSharp-Quick-Start)

# Primo script C#

1. Apri C# Scripts IDE nell'edizione completa o nella sessione del manager selezionato.
2. Crea un file e salvalo con l'estensione `.csx`.
3. Controllare il file tramite Convalida, quindi eseguirlo tramite Esegui.

```csharp
UO.Print("Hello from C#!");
await WaitAsync(100);
UO.Print($"Position: {UO.GetX()}, {UO.GetY()}");
```

Il codice viene eseguito dall'alto verso il basso. Non è necessario creare la classe `Program` o il metodo `Main`. Il nome `Main` nell'elenco dei gestori indica il punto di avvio del file.

`UO` si riferisce al carattere della sessione corrente. `WaitAsync` esegue un'attesa annullabile; `Args` contiene argomenti di avvio; `Cancellation` – gettone di arresto.

La pausa preserva lo stato di avanzamento. L'arresto termina lo script in un punto di esecuzione controllato. Chiudere l'editor e interrompere lo script sono azioni diverse.

[Esempi](IT-Examples-and-Recipes) · [AutoLoad](IT-AutoLoad-and-Macros)
