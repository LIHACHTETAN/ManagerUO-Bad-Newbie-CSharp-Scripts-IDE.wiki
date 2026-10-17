[Українська](Settings-and-Profiles) · [Русский](RU-Settings-and-Profiles) · [English](EN-Settings-and-Profiles) · [Deutsch](DE-Settings-and-Profiles) · [Français](FR-Settings-and-Profiles) · [Italiano](IT-Settings-and-Profiles) · [Español](ES-Settings-and-Profiles) · [繁體中文](ZH-TW-Settings-and-Profiles) · [日本語](JA-Settings-and-Profiles) · [한국어](KO-Settings-and-Profiles)

# Paramètres et profils


## Zone de sauvegarde

Certains paramètres sont globaux pour l'installation et d'autres sont stockés dans le profil du personnage.

### Profil de personnage

- fichier AutoLoad sélectionné ;
- signatures locales d'objets ;
- la plupart des paramètres de l'interface de jeu ;
- disposition et paramètres d’un personnage spécifique.

### Paramètres globaux

- limite FPS et paramètres généraux d'installation associés ;
- paramètres qui doivent être enregistrés lors du changement de profil.

## Appliquer

Sur les pages de paramètres, **Appliquer** devrait :

1. lire l'état actuel des champs et des cases à cocher ;
2. appliquer les paramètres au client actif ;
3. notez-les dans la zone de profil appropriée ;
4. ne réinitialisez pas les cases à cocher lors de la réouverture de la page.

## Correctifs importants

- Les indicateurs expérimentaux sont enregistrés après l'application ;
- FPS ne revient pas spontanément à 60 après le redémarrage ;
- la désactivation du déplacement automatique du clic arrête une continuation déjà planifiée ;
- la désactivation des raccourcis clavier standard UO ne supprime pas les affectations personnalisées ;
- Auto Open Doors utilise une porte serial spécifique et limite les demandes répétées.

## Sauvegarde

Avant la mise à jour, copiez le répertoire des paramètres et vos propres scripts. Ne publiez pas votre profil sans l'effacer : il peut contenir le nom du personnage, l'adresse du serveur, les chemins et les macros personnalisées.

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [API](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes)

<!-- MANAGER-PORTABLE -->
<a name="manager-data"></a>
## Manager : suppression et données locales

Sélectionnez une fiche puis Supprimer le profil, ou un groupe puis Supprimer. La confirmation nomme l’élément. Supprimer un groupe supprime aussi ses profils ; les fichiers de scripts restent sur disque.

Arrêtez d’abord les sessions actives. Manager refuse de supprimer un profil ou son groupe tant que ses sessions fonctionnent. Annuler conserve les données.

Le dossier Game Manager voisin de Manager contient les profils, paramètres, dispositions, données WebView2 et nouveaux identifiants. Credentials conserve les mots de passe chiffrés par Windows DPAPI. Un autre compte Windows ou ordinateur nécessite une nouvelle saisie. Les anciennes entrées Windows Credential Manager restent lisibles jusqu’à leur remplacement.

[Modes de commande et IDE hors ligne](FR-Command-Modes-and-Offline-IDE)

## FPS et images sans traces

La fenêtre de jeu ouverte depuis Manager utilise la limite FPS choisie sans pause supplémentaire après chaque image. Réglez les FPS dans les options du client puis cliquez sur Apply. La réduction des FPS lorsque la fenêtre est inactive est une option distincte. Le nombre choisi est un plafond ; les performances réelles dépendent de la scène, de l’ordinateur et du pilote graphique.

Les tampons de couleur, de profondeur et de stencil du monde sont effacés avant chaque image. Cela évite de conserver les anciennes ombres et traces dans les zones découvertes après un déplacement de caméra. Fermer la fenêtre de jeu conserve la session et les scripts en cours.

## Ensembles de scripts enregistrés

Les fichiers enregistrés restent visibles dans la liste principale de Manager avant la connexion et après son redémarrage. Le libellé d’ensemble enregistré signifie que le fichier est conservé mais non chargé dans la session actuelle ; ce n’est pas un état d’exécution. Les fichiers chargés affichent leur état réel sans lignes en double.

Une fois connecté, le bouton de chargement ajoute l’ensemble enregistré à la session actuelle sans exécuter automatiquement ses procédures. L’ordre des fichiers et les options de démarrage automatique sont conservés. Le démarrage automatique s’applique à une nouvelle connexion, pas à la simple ouverture ou au redémarrage de Manager.

Décharger un fichier de la session ne le supprime pas de l’ensemble enregistré. Pour ne plus le charger à l’avenir, retirez-le dans l’éditeur d’ensemble et enregistrez la modification.
