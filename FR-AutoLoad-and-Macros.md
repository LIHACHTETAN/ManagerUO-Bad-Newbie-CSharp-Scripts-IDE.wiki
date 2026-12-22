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

<a name="autoload-launch-rules"></a>
## Règles de lancement AutoLoad

Un lancement normal ou AutoLoad peut réutiliser une version compilée et vérifiée si le code et les dépendances sont inchangés. Enregistrez le fichier après modification pour utiliser le nouveau code au prochain lancement depuis le disque.

Les trois cases du profil Manager et des options C# Scripts IDE du client Full contrôlent les lancements AutoLoad pour le personnage sélectionné. Les lancements depuis le panneau des scripts ou le bouton Run de l’éditeur utilisent leurs propres réglages d’exécution.

- **Une seule procédure AutoLoad à la fois.** Tant qu’une procédure AutoLoad du personnage se prépare, s’exécute, est en pause ou s’arrête, les nouveaux lancements AutoLoad sont ignorés.
- **Une seule procédure AutoLoad nommée par fichier.** Tant qu’une procédure nommée se prépare, s’exécute, est en pause ou s’arrête, un autre lancement AutoLoad nommé du même fichier est ignoré. Les procédures de fichiers différents peuvent s’exécuter ensemble si la première case est décochée.
- **Ignorer les relances de la même procédure.** Cette case est cochée par défaut. Elle ignore les nouvelles demandes pendant la préparation du même fichier et de la même procédure. Une relance simultanée d’une procédure en cours, en pause ou en arrêt est ignorée quel que soit l’état de cette case.

Lorsque les deux premières cases sont décochées, des procédures nommées différentes d’un même fichier peuvent s’exécuter ensemble. Une demande ignorée est abandonnée immédiatement. Appuyez à nouveau sur le raccourci ou le bouton quand la procédure ou le fichier est libre. Pour arrêter une procédure, utilisez Stop ou [`UO.Terminate`](FR-UO-Commands-25#entry-api-uo-terminate).

## Exemple AutoLoad

```csharp
UO.Print("AutoLoad started");
await WaitAsync(100);
```

Le script se termine après la dernière instruction. Pour enregistrer l'exécution en arrière-plan, écrivez une boucle avec des conditions d'attente et de fin. Arrêter un profil et Stop annulent son exécution.

## Enregistrer et recharger

Enregistrer ne redémarre pas un script actif. Le prochain lancement du fichier depuis Manager et les commandes de l’AutoLoad sélectionné lisent le code enregistré sur disque. Run dans l’éditeur utilise le texte actuel du document.

Reload arrête uniquement les exécutions précédentes de l’AutoLoad sélectionné et attend leur nettoyage. La fenêtre de jeu et Manager restent réactifs. Un nouveau clic indique que l’opération est en cours. Les autres fichiers et profils continuent.

Si le code précédent ne se termine pas en 15 secondes, une erreur remplace Loading. Transmettez Cancellation aux attentes asynchrones, laissez le nettoyage finir, puis réessayez Reload. La nouvelle exécution ne chevauche pas l’ancienne. Les erreurs de compilation incluent les diagnostics ; après correction, enregistrez et réessayez Reload.

```csharp
await Task.Delay(100, Cancellation);
```
