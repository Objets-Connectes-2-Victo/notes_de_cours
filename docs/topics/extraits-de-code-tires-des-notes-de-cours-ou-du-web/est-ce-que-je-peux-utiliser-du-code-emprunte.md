---
title: "Est-ce que je peux utiliser du code emprunté?"
---

# Est-ce que je peux utiliser du code emprunté?

Au fur et à mesure que vous progresserez dans votre formation, de nombreux exemples et extraits de code vous seront présentés.

Dans les notes de cours, des extraits de code sont parfois présentés pour illustrer un propos. Il s'agit d'exemples qui pourraient convenir à vos besoins... ou pas!

D'autres fois, il s'agit d'un algorithme ou d'un squelette qui assure que le code soit robuste, sécuritaire, performant, convivial, fonctionnel et clair.

Intéressant! Ce serait dommage de réinventer la roue.

Que ce soit un extrait de code, un algorithme ou un squelette, si vous l'utilisez dans votre programme, on parlera de *code emprunté*, terme tiré du document « Comment réutiliser correctement du code source dans un cours de programmation » par Christopher Fuhrman et Frédérick Henri de l'École de Technologie Supérieure (ÉTS)<sup>[1](https://www.etsmtl.ca/docs/etudes/citer-pas-plagier/documents/programmation-plagiat-ets)</sup>.

La question qui tue : est-ce que vous avez le droit d'utiliser dans vos programmes du code emprunté des notes de cours?

La réponse est « ça dépend ».

## Présentation PowerPoint

Les concepts présentés sur cette fiche sont repris et complétés dans la [présentation PowerPoint adoptée par le département d'informatique du cégep de Victoriaville en 2022](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/CodeEmprunte-Qui-Quand-Comment-InfoCegepVicto-2022.ppsx).

## Conditions à respecter

C'est l'enseignante ou l'enseignant qui décide s'il est permis d'utiliser dans vos programmes le code emprunté des notes de cours.

Pour ma part, vous avez ma permission.

Dans le cas où vous avez la permission d'utiliser du code emprunté des notes de cours, vous devez absolument respecter ces conditions :

- Citer vos sources en précisant l'auteur et/ou l'URL où le code a été trouvé. La technique est expliquée [un peu plus bas](#citer) .
- Comprendre chacune des lignes de code. Vous devez être prêt en tout temps à expliquer votre code à votre prof.
- Au besoin, adapter le code emprunté à votre situation. Sans une adaptation adéquate, le code risque de ne pas répondre à votre besoin.

## Citer la source du code emprunté {#citer}

Il y a plusieurs buts à la citation des sources :

- D'abord, ceci permet de rendre à César ce qui est à César.
- Ensuite, il sera plus facile de retrouver le code original et d'en comprendre le contexte (« Ah, oui! C'est de là que m'était venue cette idée! »).
- De plus, si vous omettez de citer vos sources, vous pourriez être accusés de plagiat.

### Fonction empruntée

Lorsqu'une fonction complète est empruntée, la source peut être citée dans le commentaire de documentation de la fonction.

- Lorsque le code est utilisé tel quel, il faut ajouter la mention « Source » suivie de l'URL. Vous devez conserver le nom de l'auteur original.
- Si vous avez adapté le code, la mention sera « Inspiré de » suivie de l'URL. Vous pouvez à ce moment indiquer votre nom comme nom d'auteur.

```php title="PHP"
/**
* Vérifie si l'usager est authentifié.
*
* Utilisation : if !authentifier('$usager, $passecrypte) { (affiche le formulaire...) }
* Suppositions critiques : Le formulaire doit avoir un champ nommé usager et un champ nommé motdepasse.
*                          Le mot de passe doit être crypté dans la BD à l'aide de password_hash ('...', PASSWORD_DEFAULT ).
*                          La variable de session usager sera initialisée si l'authentification fonctionne.
*
* @param string $usager Code d'usager
* @param string $motDePasse Mot de passe crypté avec password_hash ('...', PASSWORD_DEFAULT )
*
* @author Sébastien Trottier <trottier.sebastien@cegepvicto.ca>
* Inspiré de https://...
* @return Boolean true si code d'usager et mot de passe valides, false si non valides
*
*/
function authentifier(string $usager, string $motDePasse) : bool {
...
}
```

### Extrait de code emprunté {#extrait}

Si le code emprunté n'est pas une fonction complète, la citation peut être réalisée à l'aide d'un simple commentaire dans le code.

Dans leur document intitulé « Comment réutiliser correctement du code source dans un cours de programmation »<sup>[1](https://www.etsmtl.ca/docs/etudes/citer-pas-plagier/documents/programmation-plagiat-ets)</sup>, Christopher Fuhrman et Frédérick Henri de l'École de Technologie Supérieure (ÉTS) proposent une façon claire de citer les sources dans un programme.

Cette technique offre l'avantage d'identifier clairement quelle partie du code a été empruntée, ce qui est essentiel dans le cas où le code emprunté n'est pas une fonction complète.

Ici encore, la citation parlera de « Source » lorsque le code est utilisé tel quel et de « Inspiré de » lorsque le code a été modifié.

```php title="PHP"
// gestion des erreurs
// Code emprunté. Source : https://apical.xyz/fiches/reutiliser_des_parties_de_code/fichier_configuration_inc
if (DEVEL === true) {
// gère et affiche tous les niveaux d'erreurs en mode développement
error_reporting(E_ALL);
ini_set('display_errors', '1');
}
else {
// en mode production, ne gère pas certains niveaux pour des raisons de performance
// même pour les niveaux gérés, aucun message ne sera affiché pour des raisons de sécurité
error_reporting(E_ALL & ~E_STRICT & ~E_DEPRECATED);
ini_set('display_errors', '0');
}// Fin du code emprunté
```

## Code emprunté en provenance d'autres sites Web

Pendant que vous coderez, vous aurez probablement besoin d'effectuer des recherches sur le Web afin de trouver comment réaliser telle ou telle tâche.

Est-il permis d'utiliser du code en provenance d'Internet dans vos programmes?

Ici, la réponse est plus nuancée et elle dépend grandement du contexte.

Par exemple, si vous êtes dans un cours d'algorithmie et que vous trouvez un algorithme qui répond à ce qui a été demandé, eh bien non, vous ne pouvez pas l'utiliser. Le but d'un tel cours est que vous développiez vos compétences en algorithmie donc l'utilisation d'un algorithme tout fait n'est pas autorisée.

Dans d'autres cas, il faut vérifier avec votre enseignante ou enseignant.

Pour ma part, dans les cours de Web, je permet l'utilisation de courts extraits.

Les conditions citées plus haut s'appliquent toujours : vous devez citer la source, comprendre chacune des lignes de code et adapter le code emprunté à vos besoins.

Par exemple :

```php title="PHP"
// version PHP (ligne inspirée de https://www.php.net/manual/fr/function.phpversion.php)
$versionMajeurePHP = intval(explode('.',PHP_VERSION)[0]);
```

## Code emprunté en provenance de la documentation officielle d'un logiciel, d'un langage ou d'une technologie

Si le code emprunté est tiré d'une documentation officielle, la nécessité de citer la source fera appel à votre jugement.

Si c'est évident que c'est LA façon d'utiliser telle ou telle fonctionnalité, le code sera considéré comme une utilisation naturelle et la source n'aura pas à être citée.

Dans le cas où il y a un peu plus de « tricottage », comme c'est le cas dans l'exemple précédent, il faut citer la source. Après tout, votre code a été inspiré d'un extrait que vous n'avez pas écrit.

En cas de doute, citez votre source.

Dans tous les cas, il est toujours nécessaire de comprendre le code et de l'adapter à votre besoin.

## Droits de réutilisation de code stipulés par une licence

Il existe une autre figure de cas : le code que vous désirez utiliser est protégé par une licence de droits, par exemple GPLv3 (GNU General Public License, version 3), GPLv2, Apache 2.0, BSD (Berkeley Software Distribution), MIT.

Je n'entrerai pas ici dans les [détails de ces droits](https://www.freecodecamp.org/news/how-open-source-licenses-work-and-how-to-add-them-to-your-projects-34310c3cf94/). Sachez simplement que certaines licences vous obligent par exemple à rendre votre code public s'il utilise le code protégé ou encore à documenter les modifications apportées au code emprunté.

Vous aurez plus d'information à ce chapitre dans des cours de fin de formation.

Pour l'instant, retenez que lorsque vous trouvez du code sur le Web, vous devez vérifier si ses droits sont stipulés par une licence. Par exemple, sur GitHub, la personne qui publie du code peut spécifier quelle licence s'applique à ce code.

![Licence spécifie sur GitHub](https://infocegepvicto.apical.xyz/medias/fr/ContenuFormation/GitHub-Licence.png)

## Votre propre code tiré de travaux des sessions passées

Saviez-vous qu'il est possible de s'auto-plagier?

Selon l'UQAM[<sup>2</sup>](https://r18.uqam.ca/7-faq/13-qu-est-ce-que-l-autoplagiat.html#:~:text=QU%27EST%2DCE%20QUE%20L%27AUTOPLAGIAT), l'autoplagiat :

> C'est lorsqu’une étudiante ou un étudiant remet un travail, ou une partie de travail, qui a déjà été soumis à un enseignant pour évaluation. Autrement dit, c'est refiler le même travail dans deux cours différents.

La Politique Départementale d'Évaluation des Apprentissages (PDEA) du département d'informatique du Cégep de Victoriaville fait d'ailleurs référence à l'autoplagiat.

> 9.1. Toute tricherie, plagiat ou autoplagiat partiel ou complet entraînera la note de 0 pour le travail concerné. Le cas sera rapporté au comité de plagiat du département.
>
> 9.2. Est reconnu comme plagiat  
> - (...)  
> - f) Présentation à différents cours ou dans un même cours d’un même travail sans l’autorisation préalable de l’enseignante ou de l’enseignant.

Afin d'éviter l'autoplagiat, vous devez obtenir la permission de l'enseignante ou de l'enseignant avant de réutiliser une partie du code que vous avez vous-même écrit ou co-écrit et qui a déjà été évalué.

De plus, vous devez vous citer.

## Source

1. Christopher Fuhrman et Frédérick Henri, « Comment réutiliser correctement du code source dans un cours de programmation ». École de Technologie Supérieure. [https://www.etsmtl.ca/docs/etudes/citer-pas-plagier/documents/programmation-plagiat-ets](https://www.etsmtl.ca/docs/etudes/citer-pas-plagier/documents/programmation-plagiat-ets)

2. « Tricherie et intégrité académique - Qu'est-ce que l'autoplagiat? ». UQAM. [https://r18.uqam.ca/7-faq/13-qu-est-ce-que-l-autoplagiat.html](https://r18.uqam.ca/7-faq/13-qu-est-ce-que-l-autoplagiat.html#:~:text=QU%27EST%2DCE%20QUE%20L%27AUTOPLAGIAT)

## Pour plus d'information

« Programmation et plagiat ». École de Technologie Supérieure. [https://cours.etsmtl.ca/log725/private/notes/plagiat.pdf](https://cours.etsmtl.ca/log725/private/notes/plagiat.pdf)

« How open source licenses work and how to add them to your projects ». freeCodeCamp. [https://www.freecodecamp.org/news/how-open-source-licenses-work-and-how-to-add-them-to-your-projects-34310c3cf94/](https://www.freecodecamp.org/news/how-open-source-licenses-work-and-how-to-add-them-to-your-projects-34310c3cf94/)
