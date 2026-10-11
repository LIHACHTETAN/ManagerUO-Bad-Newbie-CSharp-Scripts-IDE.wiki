[Українська](AutoLoad-and-Macros) · [Русский](RU-AutoLoad-and-Macros) · [English](EN-AutoLoad-and-Macros) · [Deutsch](DE-AutoLoad-and-Macros) · [Français](FR-AutoLoad-and-Macros) · [Italiano](IT-AutoLoad-and-Macros) · [Español](ES-AutoLoad-and-Macros) · [繁體中文](ZH-TW-AutoLoad-and-Macros) · [日本語](JA-AutoLoad-and-Macros) · [한국어](KO-AutoLoad-and-Macros)

# AutoLoad e direttore

Gli script di lavoro hanno l'estensione `.csx`.

```text
Full_Client/
  Autoload/
    Autoload.csx
    Scripts/
      Hello.csx
      Position.csx
```

Nel client completo autonomo, il AutoLoad selezionato viene salvato nel profilo del personaggio. Nel gestore, l'elenco degli Script è memorizzato in un profilo specifico. L'aggiunta di un file all'editor non lo scrive di per sé nel set di esecuzione successivo.

Lo script viene eseguito nella sessione a cui appartiene il profilo. Chiudendo la visualizzazione del gioco o IDE non dovresti confondere lo stato dei diversi personaggi.

## Esempio AutoLoad

```csharp
UO.Print("AutoLoad started");
await WaitAsync(100);
```

Lo script termina dopo l'ultima istruzione. Per salvare l'esecuzione in background, scrivere un ciclo con condizioni di attesa e terminazione. Arrestare un profilo e Stop ne annullano l'esecuzione.
