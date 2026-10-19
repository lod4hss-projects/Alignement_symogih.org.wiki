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
## Espaces de noms d'alignement (mise à jour 10/2026)
| Préfixe | Espace de noms                                                                               |
|---------|----------------------------------------------------------------------------------------------|
| sym     | [Ontologie symogih.org](https://ontome.net/namespace/2)                                      |
| symcrm  | [Alignement de symogih.org vers le CIDOC CRM](https://ontome.net/namespace/80)               |

## Espaces de noms de référence
| Préfixe | Espace de noms                                                                               |
|---------|----------------------------------------------------------------------------------------------|
| crm     | [CIDOC CRM 7.1.3](https://ontome.net/namespace/188)                                              |
| --crmba--   | --[CRMba 1.4](https://ontome.net/namespace/114)--                                                |
| crmdig  | CRMdig 5.0. En cours de mise à jour dans OntoME |
| --frbroo--  | --[FRBRoo 2.4](https://ontome.net/namespace/6)--                                                 |
| lrmoo   | [LRMoo 1.1.1](https://ontome.net/namespace/423) |
| sdh     | [SDHSS Core](https://ontome.net/namespace/3). Version ongoing, privilégier la future version publiée. |
| sdh-slc  | [SDHSS Social Life Core](https://ontome.net/namespace/112). Version ongoing, privilégier la future version publiée. |
| sdh-sls | [SDHSS Social Life – Specific Aspects](https://ontome.net/namespace/160). Version ongoing, privilégier la future version publiée.                     |
| sdh-info | [SDHSS Information Sources and Metadata](https://ontome.net/namespace/74). Version ongoing, privilégier la future version publiée.              |
| crm-sup | [SDHSS CRM Supplement](https://ontome.net/namespace/110). Version ongoing, privilégier la future version publiée. |