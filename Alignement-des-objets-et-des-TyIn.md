# Méthode

* Chaque objet et TyIn doit faire l'objet d'un ticket spécifique qui détaille son alignement, cf. [Issues](../issues/).
* Une fois validés, les alignements sont reportés dans l'espace d'alignement d'OntoME : https://ontome.net/namespace/80

# Objets

## Les objets dans le modèle symogih.org

- Dans le modèle symogih.org utilisé par la BHP, les objets sont les différentes grandes classes de persistent item. On les retrouve dans le menu "Objets" et "Gazeteer" (objets localisés) de la BHP.
- Les objets n'ont pas directement d'instance, celles-ci sont en fait des "types" (en langue symogih.org) des objets. Ainsi, un être humain est un "Acteur individuel" de type "Être humain".
- Dans la plupart des cas, les objets ne sont pas forcément cohérents ontologiquement (ce n'était pas le but recherché). On privilégiera ainsi non pas d'aligner les objets mais leurs types, que l'on peut considérer comme des sous-classes. Ainsi, on alignera les [êtres humains](../../issues/10) et non les acteurs individuels (qui comprennent aussi les personnages de fiction).
- Mais certains objets pourraient être alignés directement et typés (en langue CIDOC CRM), voir ci-dessous.

## Objets alignés directement
### Bibl
Les références bibliographiques n'ayant pas de type, on les alignera directement. Cf. [Issue #22](../../issues/22)
### DiOb
Les types d'objets numériques étant de vrais "types", il serait préférable de les considérer ainsi et d'utiliser un seul alignement pour tous ces objets en les typant. Cf. [Issue #27](../../issues/27)
### DoUn
Les types d'unités documentaires étant de vrais "types", il serait préférable de les considérer ainsi et d'utiliser un seul alignement pour tous ces objets en les typant.
### ReAd
Les types d'adresses de la ressource étant de vrais "types", il serait préférable de les considérer ainsi et d'utiliser un seul alignement pour tous ces objets en les typant. Cf. [Issue #29](../../issues/29).
### NaPl
Les types de lieux étant de vrais "types", il serait préférable de les considérer ainsi et d'utiliser un seul alignement pour tous ces objets en les typant. Cf. [Issue #30](../../issues/30).

## Travail préliminaire

* Ajouter des types aux instances qui n'en ont pas : [Issue #26](../../issues/26)
