# Documentation

* [Ancienne documentation (forum)](http://forum.dataforhistory.org/forum/49)
* [Synthèse des choix épistémologiques](https://ontome.net/namespace/11)
* [Atelier données FAIR, 10 novembre 2020](http://phn-wiki.ish-lyon.cnrs.fr/doku.php?id=fairdata:seances_atelier_fair#novembre_2020)
* [SDHSS top-level ontology : classes et propriétés principales](http://phn-wiki.ish-lyon.cnrs.fr/lib/exe/detail.php?id=fairdata%3Aseances_atelier_fair&media=fairdata:histdmi_draft_new.jpg) [Obsolète ?]
* _Descriptions and Situations_ appliqué aux relations sociales
    * La partie 'Conceptual model' de l'article est particulièrement éclairante :
Mika Peter, Aldo Gangemi, « Descriptions of social relations », in Proceedings of the 1st Workshop on Friend of a Friend, Social Networking and the Semantic Web (Galway, 2004), https://www.w3.org/2001/sw/Europe/events/foaf-galway/papers/fp/descriptions_of_social_relations/
    * La partie 3 de cet article est aussi fondamentale pour la compréhension de l'approche appliquée ici:
Masolo C. et al., « Social Roles and their Descriptions. », in Principles of Knowledge Representation and Reasoning: Proceedings of the Ninth International Conference (KR2004), Whistler, Canada, June 2-5, 2004, 2004, 267‑77, http://www.aaai.org/Library/KR/2004/kr04-029.php
    * [Diapos 38, 39-40, 50](http://phn-wiki.ish-lyon.cnrs.fr/lib/exe/fetch.php?media=fairdata:beretta_historical_epistemology_and_foundational_ontologies_sherd.pdf)

# Méthode (2019)

* Faire un tour de toutes les classes d'objets pour vérifier si l'alignement proposé est pertinent avant d'aligner les types d'information.
* Conserver et mettre à jour l'espace de noms symogih qui exprime le modèle des données tel qu'il est dans la BHP (miroir). Si un type d'information ou de contenu est créé dans la BHP, il est ajouté dans cet espace de noms.
* Dans Geovistory, ou tout autre système qui produit des instances à partir d'OntoME, le modèle de données du projet symogih (tel qu'il est défini dans son espace de noms) sera exprimé par un profil combinant différents espaces de noms et non le seul espace de noms symogih.
* Créer ce profil et lui ajouter les classes et propriétés appartenant au CIDOC CRM et à ses extensions et à Data for History (qui contient les classes d'utilisation générale qui explicitent des classes du CIDOC CRM).
* Si des classes et propriétés manquent, créer un espace de noms propre pour accueillir ces nouvelles classes et propriétés [http://ontome.dataforhistory.org/namespace/80]. Ces classes et propriétés seront ajoutées au profil utilisé dans Geovistory. Les classes et propriétés créées dans cet espace pourront éventuellement être transférées dans l'espace Data for History.
* Par exemple : il n'est peut être pas nécessaire de créer une classe "Naissance" dans le nouvel espace, la classe "Birth" étant susceptible d'être utilisée (relation hiérachique ou d'équivalence). Par contre, il pourrait être utile de créer une classe "Vêture", aucune classe ni du CIDOC CRM ni de Data for History n'exprimant l'intention de cette classe.
* Cet espace de noms "nouveau" est créé dans un nouveau projet "symogih.org". Le projet BHP symogih qui contient l'espace de noms "miroir" de la BHP est déplacé en tant que sous-projet du nouveau projet.
* Privilégier les équivalences aux relations hiérarchiques dans l'alignement et introduire une nouvelle propriété de relation qui serait "équivalence imparfaite" [à réflechir]
* Après ce travail général, chaque projet pourra créer son propre profil en utilisant les classes et propriétés présentes dans OntoME.
* Éviter de créer des classes "sans instance". Une classe publiée dans OntoME est virtuellement utilisable.
* Il est important de distinguer le modèle des instances. Des instances pourraient avoir été créées sans considérer la notice du TyIn et ne pas être en adéquation avec l'alignement proposé pour le modèle. Si l'erreur provient du producteur, il faudra lui proposer de corriger ses données. Si l'erreur provient d'une notice imprécise ou pouvant prêter à confusion (TyIn7 par ex), il est envisageable de diviser un TyIn en plusieurs classes reflétant les instances.

# État des lieux juin 2020

* Les objets et types d'information ont été importés et nettoyés dans l'espace de noms de symogih.org : https://ontome.net/namespace/2
* Les relations d'alignement seront créées dans l'espace de noms d'alignement : https://ontome.net/namespace/80
* Les range des types d'informations ont été complétés et mis à jour.
* Les rôles des types d'information ont été doublés si les ranges prévus n'étaient pas regroupables en une classe immédiatement supérieure (par exemple pour Info et AbOb en range).

# Espaces de noms
## Espaces de noms d'alignement
| Préfixe | Espace de noms                                                                               |
|---------|----------------------------------------------------------------------------------------------|
| sym     | [Ontologie symogih.org](https://ontome.net/namespace/2)                                      |
| symcrm  | [Alignement de symogih.org vers le CIDOC CRM](https://ontome.net/namespace/80)               |

## Espaces de noms de référence
| Préfixe | Espace de noms                                                                               |
|---------|----------------------------------------------------------------------------------------------|
| crm     | [CIDOC CRM 6.2](https://ontome.net/namespace/1)                                              |
| crmba   | [CRMba 1.4](https://ontome.net/namespace/114)                                                |
| crmdig  | [CRMdig 3.2](https://ontome.net/namespace/47)                                                |
| frbroo  | [FRBRoo 2.4](https://ontome.net/namespace/6)                                                 |
| sdh     | [SDHSS Top-level ongoing](https://ontome.net/namespace/3)                                    |
| sdh-so  | [SDHSS Social, legal and economic life ongoing](https://ontome.net/namespace/112)            |
| sdh-sls | [SDHSS Social Life – Specific Aspects](https://ontome.net/namespace/160)                     |
| sdh-int | [SDHSS Intelectual and literary life ongoing](https://ontome.net/namespace/74)               |
| crm-sup | [SDHSS CRM Supplement for controlled vocabularies ongoing](https://ontome.net/namespace/110) |

# Scénarios comme exemple d'application du modèle

## La carrière d'un dirigeant d'entreprise 

## La carrière d'un professeur des Universités

Exemple de Charles Appleton :
* http://siprojuris.symogih.org/siprojuris/enseignant/44315
* https://bhp.ish-lyon.cnrs.fr/informations.php?concat_key=Actr44315  

* Il soutient son doctorat en 1871 : https://bhp.ish-lyon.cnrs.fr/informations.php?action=display&id=116099
    * TyIn145 : Passage d'un examen -> événement physico-social, dimension spatiale

* Il obtient la qualité de Docteur en droit en 1871 : https://bhp.ish-lyon.cnrs.fr/informations.php?action=display&id=116473
    * TyIn11 : Obtenir une qualité -> événement social

Proposition : 
* TyIn145 subClassOf E65 Creation (E7 et E63)
* TyIn11 subClassOf C2 Social Event
* TyIn145 P43_is_setting_for TyIn11
   
Passage d'un examen est une Creation dans la mesure où cette sous-classe d'Activity produit un objet conceptuel de classe propositional object: la proposition créé est que "Charles est désormais docteur".<br>
Confome au CRM -> l'objet propositionnel produit et qui devient valide dans les représentations.

## Enseigner comme activité et comme qualité

* Il obtient la qualité d'Agrégé des facultés de droit en 1875 : https://bhp.ish-lyon.cnrs.fr/informations.php?action=display&id=115413
    * TyIn11 : Obtenir une qualité

* Qualité (obtenir une): Licencié en droit, par : Faculté de droit de Rennes                                   

* Audibert, Adrien, Charles - Passage d'un examen
* Appleton, Charles - Passage d'un examen
* Appleton, Charles - Qualité (obtenir une): Docteur en droit
* Appleton, Charles - Qualité (obtenir une): Agrégé des facultés de droit (sans mention de spécialité)
* Appleton, Charles - Enseigne : –, auprès de : Faculté de droit de Rennes
* Appleton, Charles - Enseigne : Droit romain, auprès de : Faculté de droit de Lyon
* Appleton, Charles - Enseigne : Droit romain, auprès de : Faculté de droit de Lyon
* Appleton, Charles - Enseigne : Droit des gens, auprès de : Faculté de droit de Lyon
* Appleton, Charles - Enseigne : Pandectes, auprès de : Faculté de droit de Lyon
* Appleton, Charles - Enseigne : Éléments du droit constitutionnel, auprès de : Faculté de droit de Lyon
* Josserand, Louis, Etienne - Passage d'un examen
* Appleton, Charles - Enseigne : Épigraphie juridique, auprès de : Faculté de droit de Lyon

###  L'exemple de 'Galilée'

* Un mathématicien et astrologue exerce à la maison une activité d'enseignement (C4 Phase avec un type ou sous-classe spécifique).
* Comme il commence à acquérir un certain renom, l'Université décide de lui créer un chaire (classes ... ?).

# Relations n'apparaissant pas dans les TyIn ou les TyCo

## Table information_role

### Associated_object_identification_certainty

Cette colonne est utilisée pour évaluer l'identification de l'objet associé à l'information via le rôle. Actuellement, trois valeurs sont utilisées : 
1. Certaine
1. Probable
1. Incertaine
Cette implantation ne définit pas explicitement qui a proposé cette évaluation (on peut envisager qu'il s'agit du créateur ou du modificateur mais sans en être assuré), ni durant quelle période elle est jugée valable.

Alignement

Deux voies pourraient être envisageables :

La première serait d'utiliser C7 Individual State of Mind (celui du chercheur qui a évalué la qualité de l'identification : 
* le triplet correspondant au rôle (équivalent à un rdf:statement) peut être considéré comme un E89 Propositional Object, il serait le range de P4 has content
* le  chercheur qui a proposé l'évaluation serait associé apr P21 has state of mind et serait le domaine de cette propriété.
* concernant la valeur de l'évaluation : on pourrait utiliser P22 has quality avec C28 Quantifialble Quality. Mais ceci pose une question : qu'entendre par Quantifiable quality ? La scope note ne propose qu'une définition très générable. Faut-il entendre que cette qualité ne peut être exprimée que de manière numérique ou bien peut-on envisager une évaluation plus qualitative sous forme de chaîne de caractères ou de variable muette (dummy variable) ?
        
> Attention : SDHSS modélise l'information factuelle et ne peut donc pas être utilisé pour modéliser les métadonnées. De même pour la classe E13 Attribute Assignment.
        
Une autre possibilité est de se référer à CRMinf et utiliser I2 Belief :
* Le statement correspondant au rôle serait alors une instance de  I4 Proposition set, il serait associé à I2 Belief par J4 that. 
* la de l'évaluation de l'identification serait une instance de I6 Belief Value, associée à I2 Belief via J5 holds to be.
* reste le problème de la propriété qui devrait associze E39 Actor à I2 Belief. Sauf erreur de ma part, elle n'est pas précisée dans la documentation du modèle (version 0.6, la dernière publiée : http://www.cidoc-crm.org/crminf/sites/default/files/CRM%20Inference%20extension%20CRM-INF%200.6.pdf#%5B%7B%22num%22%3A44%2C%22gen%22%3A0%7D%2C%7B%22name%22%3A%22XYZ%22%7D%2C69%2C190%2C0%5D). Il faudrait donc créer une propriété qui pourrait pourrait être Pxx believes (is believed)

Autre possibilité : utiliser l'ontologie Provenance (PROV-O) https://www.w3.org/TR/prov-o/

## Liste des relations / properties not related to time

Quand les relations n'ont pas de nom elles sont nommées par la concaténation des entités liées.

A COMPLETER ET REVOIR

* Documentation
*     Reproduction  : P62 depicts ;  P138 represents ;
*     Classe : P41 classified (type object)
*     Object name/object
*     Object name type/object_name
*     text_property/object
*     associate_imco
*     localisation_napl_splo
*     association_napl_napl
*     assocation_napl_cofo 
*     Annotation
*     Appartenance à un projet
*     classify_bibl_with_collection
*     content_numeric_property
*     info_numeric_property
*     info_role_text_property
*     info_role_numeric_property
*     material_object_composition
*     material_object_location