# Table information_role

## Associated_object_identification_certainty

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

# Liste des relations / properties not related to time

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