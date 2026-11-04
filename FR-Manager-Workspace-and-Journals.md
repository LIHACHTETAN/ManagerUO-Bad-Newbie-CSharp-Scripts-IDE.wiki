[Українська](Manager-Workspace-and-Journals) · [Русский](RU-Manager-Workspace-and-Journals) · [English](EN-Manager-Workspace-and-Journals) · [Deutsch](DE-Manager-Workspace-and-Journals) · [Français](FR-Manager-Workspace-and-Journals) · [Italiano](IT-Manager-Workspace-and-Journals) · [Español](ES-Manager-Workspace-and-Journals) · [繁體中文](ZH-TW-Manager-Workspace-and-Journals) · [日本語](JA-Manager-Workspace-and-Journals) · [한국어](KO-Manager-Workspace-and-Journals)

# Manager : fenêtres, journaux et carte

Manager, Full_Client et Client partagent une session de jeu. Fermer la fenêtre du jeu ne termine pas la session. Les fenêtres, panneaux sélectionnés, filtres et brouillons sont enregistrés dans Game Manager. Un brouillon restauré n’est jamais envoyé automatiquement.

Le chat du jeu contient les messages du serveur, la parole, les cris, le groupe, la guilde et l’alliance, avec des cases par catégorie. Le journal des scripts réunit sortie, débogage et erreurs d’exécution, dont UO.Print, UO.AddToSystemJournal et UO.AddToSystemJournalEx. Les diagnostics du code inachevé restent dans IDE Problems pendant la saisie.

Définissez le nombre de dernières lignes par journal, par exemple 50 ou 100. Les nouvelles lignes remplacent les plus anciennes. 0 désactive cette réduction ; la limite de protection est de 2000 lignes par personnage. La vue de tous les personnages affiche aussi les N dernières lignes, tandis que leurs historiques restent séparés. Les réglages survivent au redémarrage ; aucune commande n’efface le journal du jeu.

La carte de Manager affiche uniquement le dernier lieu de mort de chaque personnage. La mort suivante remplace le point précédent. Changer de profil ou de couche et redémarrer ne restaure pas les anciennes marques.

```csharp
UO.Print("Script started");
UO.AddToSystemJournal("Script journal message");
```

[Home](FR-Home) · [C#](FR-CSharp-Language-Manual) · [UO API](FR-UO-API-by-Topic)
