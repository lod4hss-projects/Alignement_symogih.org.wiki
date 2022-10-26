

##  Effectif des instances par type

``` sql
SELECT t1.fk_type_material_object,
       t2.concat_standard_name,
       COUNT(*) AS eff
FROM bhp.material_object t1
  LEFT JOIN bhp.abstract_object t2 ON t2.pk_abstract_object = t1.fk_type_material_object
GROUP BY t1.fk_type_material_object,
         t2.concat_standard_name
ORDER BY eff DESC;
```

fk_type_material_object | concat_standard_name | eff
-- | -- | --
1054 | Objet individuel | 10859
704 | Collection | 2266
373
291 | Article d'archives | 60
287 | Document manuscrit | 42

