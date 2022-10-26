# Actr

* Effectifs des 'Actors' par type

``` sql
SELECT t1.fk_abob_type_actor,
       t2.concat_standard_name,
       COUNT(*) AS eff
FROM bhp.actor t1
  LEFT JOIN bhp.abstract_object t2 ON t2.pk_abstract_object = t1.fk_abob_type_actor
GROUP BY t1.fk_abob_type_actor,
         t2.concat_standard_name
ORDER BY eff DESC;
```