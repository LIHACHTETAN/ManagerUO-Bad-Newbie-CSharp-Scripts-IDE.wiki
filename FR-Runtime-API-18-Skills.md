[Українська](Runtime-API-18-Skills) · [Русский](RU-Runtime-API-18-Skills) · [English](EN-Runtime-API-18-Skills) · [Deutsch](DE-Runtime-API-18-Skills) · [Français](FR-Runtime-API-18-Skills) · [Italiano](IT-Runtime-API-18-Skills) · [Español](ES-Runtime-API-18-Skills) · [繁體中文](ZH-TW-Runtime-API-18-Skills) · [日本語](JA-Runtime-API-18-Skills) · [한국어](KO-Runtime-API-18-Skills)

# Runtime API - Compétences

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Chaque équipe ouvre une carte avec des signatures C#, des paramètres et plusieurs exemples indépendants.

<a id="api-uo-getskillcap"></a>
### [UO.GetSkillCap](FR-UO-Topic-skills#uo-getskillcap)

[Compétences](FR-UO-Topic-skills)

Lit la limite de compétences reçue du serveur.


<a id="api-uo-getskillcurrentvalue"></a>
### [UO.GetSkillCurrentValue](FR-UO-Topic-skills#uo-getskillcurrentvalue)

[Compétences](FR-UO-Topic-skills)

Lit la valeur effective de la compétence avec les modificateurs.


<a id="api-uo-getskilllockstate"></a>
### [UO.GetSkillLockState](FR-UO-Topic-skills#uo-getskilllockstate)

[Compétences](FR-UO-Topic-skills)

Lit le mode de changement de compétence locale.


<a id="api-uo-getskillvalue"></a>
### [UO.GetSkillValue](FR-UO-Topic-skills#uo-getskillvalue)

[Compétences](FR-UO-Topic-skills)

Lit la valeur de base de la compétence sans modificateurs.


<a id="api-uo-setskilllockstate"></a>
### [UO.SetSkillLockState](FR-UO-Topic-skills#uo-setskilllockstate)

[Compétences](FR-UO-Topic-skills)

Demande un changement en mode compétence.


<a id="api-uo-skilllockstate"></a>
### [UO.SkillLockState](FR-UO-Topic-skills#uo-skilllockstate)

[Compétences](FR-UO-Topic-skills)

Demande un changement en mode compétence.


<a id="api-uo-skillval"></a>
### [UO.SkillVal](FR-UO-Topic-skills#uo-skillval)

[Compétences](FR-UO-Topic-skills)

Lit la valeur héritée d'une compétence ou son mode/croissance.


<a id="api-uo-ticksskill"></a>
### [UO.TicksSkill](FR-UO-Topic-skills#uo-ticksskill)

[Compétences](FR-UO-Topic-skills)

Lit la marque enregistrée TicksSkill.


<a id="api-uo-useskill"></a>
### [UO.UseSkill](FR-UO-Topic-skills#uo-useskill)

[Compétences](FR-UO-Topic-skills)

Demande au serveur d'utiliser la compétence par son nom. Exactement un paramètre : skillName. UO.UseSkill("Hiding") essaie de cacher son propre personnage. Si la compétence a besoin d'une cible, sélectionnez-la avec le viseur du jeu ou à l'avance avec une commande séparée WaitTargetObject.
