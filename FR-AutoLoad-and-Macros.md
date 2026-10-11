[Українська](AutoLoad-and-Macros) · [Русский](RU-AutoLoad-and-Macros) · [English](EN-AutoLoad-and-Macros) · [Deutsch](DE-AutoLoad-and-Macros) · [Français](FR-AutoLoad-and-Macros) · [Italiano](IT-AutoLoad-and-Macros) · [Español](ES-AutoLoad-and-Macros) · [繁體中文](ZH-TW-AutoLoad-and-Macros) · [日本語](JA-AutoLoad-and-Macros) · [한국어](KO-AutoLoad-and-Macros)

# AutoLoad et gérant

Les scripts de travail ont l'extension `.csx`.

```text
Full_Client/
  Autoload/
    Autoload.csx
    Scripts/
      Hello.csx
      Position.csx
```

Dans le client complet autonome, le AutoLoad sélectionné est enregistré dans le profil du personnage. Dans le gestionnaire, la liste des Scripts est stockée dans un profil spécifique. L'ajout d'un fichier à l'éditeur ne l'écrit pas en soi dans l'ensemble d'exécution suivant.

Le script est exécuté dans la session à laquelle appartient le profil. La fermeture de la vue du jeu ou de IDE ne doit pas mélanger l'état des différents personnages.

## Exemple AutoLoad

```csharp
UO.Print("AutoLoad started");
await WaitAsync(100);
```

Le script se termine après la dernière instruction. Pour enregistrer l'exécution en arrière-plan, écrivez une boucle avec des conditions d'attente et de fin. Arrêter un profil et Stop annulent son exécution.
