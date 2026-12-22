[Українська](Manager-Workspace-and-Journals) · [Русский](RU-Manager-Workspace-and-Journals) · [English](EN-Manager-Workspace-and-Journals) · [Deutsch](DE-Manager-Workspace-and-Journals) · [Français](FR-Manager-Workspace-and-Journals) · [Italiano](IT-Manager-Workspace-and-Journals) · [Español](ES-Manager-Workspace-and-Journals) · [繁體中文](ZH-TW-Manager-Workspace-and-Journals) · [日本語](JA-Manager-Workspace-and-Journals) · [한국어](KO-Manager-Workspace-and-Journals)

# Manager : fenêtres, journaux et carte

Manager et Full_Client partagent une session de jeu. Fermer la fenêtre du jeu ne termine pas la session. Les fenêtres, panneaux sélectionnés, filtres et brouillons sont enregistrés dans Game Manager. Un brouillon restauré n’est jamais envoyé automatiquement.

Le chat du jeu affiche les messages du serveur, la parole, les cris, le groupe, la guilde, l’alliance, les chuchotements, les emotes, les sorts, le chat MJ et le chat mondial. Les cases déterminent les catégories visibles. Le chat mondial affiche le canal et l’expéditeur.

Le journal des scripts réunit la sortie, le débogage et les erreurs d’exécution, dont `UO.Print`, `UO.AddToSystemJournal` et `UO.AddToSystemJournalEx`. Il affiche les messages d’une session de scripts active même si le personnage est hors ligne. Les diagnostics du code inachevé se trouvent dans IDE Problems.

Dans le champ de message de Manager, `/`, `\` et `|` envoient le texte au groupe, à la guilde et à l’alliance. Par exemple, `/2 salut` envoie un message privé au deuxième membre du groupe. Le personnage sélectionné doit être en jeu pour envoyer un message.

Définissez le nombre de dernières lignes par journal, par exemple 50 ou 100. Les nouvelles lignes remplacent les plus anciennes. 0 désactive cette réduction ; la limite de protection est de 2000 lignes par personnage. La vue de tous les personnages affiche aussi les N dernières lignes, tandis que leurs historiques restent séparés. Les réglages survivent au redémarrage ; aucune commande n’efface le journal du jeu.

La carte de Manager affiche uniquement le dernier lieu de mort de chaque personnage. La mort suivante remplace le point précédent. Changer de profil ou de couche et redémarrer ne restaure pas les anciennes marques.

```csharp
UO.Print("Script started");
UO.AddToSystemJournal("Script journal message");
```

[Home](FR-Home) · [C#](FR-CSharp-Language-Manual) · [UO API](FR-UO-API-by-Topic)

<a name="manager-bad-newbie-defaults"></a>
## Panneau BadNewbie : paramètres indépendants

Le panneau BadNewbie est disponible dans la barre latérale et l’espace de travail de Manager et peut être détaché. Le profil choisi dispose de 22 paramètres indépendants, dont ViewRange, AutoCloseDoors et IgnoreStaminaCheck. La modification et l’enregistrement restent possibles hors ligne ou avec le module désactivé.

Ce sont les valeurs par défaut du moteur pour les prochains lancements, distinctes du Profile graphique du client. Les scripts déjà actifs conservent leurs valeurs. Le statut indique une application immédiate ou différée. Les révisions et mises à jour entre fenêtres protègent les données récentes et celles des autres profils.

Fichier portable : `Game Manager/BadNewbie/<profileGuidN>.json`. Au démarrage, seul un fichier enregistré existant remplace les valeurs par défaut ; sinon le moteur garde ses propres valeurs. Voir les [paramètres d’exécution](FR-Script-Gameplay-Settings).
