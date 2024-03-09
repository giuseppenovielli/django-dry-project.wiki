### Overview
_Manger Query Engine_ use [QuerySet](https://docs.djangoproject.com/en/3.2/topics/db/managers/#creating-a-manager-with-queryset-methods) to store any query associated to a Model.
* Use into every part of your project
* One place to store queries (DRY Design)

### Rule

1. Every [Model](https://github.com/giuseppenovielli/django_dry_project/blob/main/src/motorizations/models.py#L26) must have one [Manager](https://github.com/giuseppenovielli/django_dry_project/blob/main/src/motorizations/models.py#L29).

2. [Manager](https://github.com/giuseppenovielli/django_dry_project/blob/main/src/motorizations/managers.py#L41) class (use [QuerySet class](https://docs.djangoproject.com/en/3.2/topics/db/managers/#creating-a-manager-with-queryset-methods)) is stored into [managers.py](https://github.com/giuseppenovielli/django_dry_project/blob/main/src/motorizations/managers.py) file.

3. For each model's field write a [Single Method](https://github.com/giuseppenovielli/django_dry_project/blob/main/src/motorizations/managers.py#L56)

4. Every method MUST HAVE ONE filter, referenced by manager model.

5. Use [Subquery](https://github.com/giuseppenovielli/django_dry_project/blob/main/src/motorizations/managers.py#L70) to join into another table
 
### Method Naming
1. [Single model field](https://github.com/giuseppenovielli/django_dry_project/blob/main/src/motorizations/managers.py#L99): `<name_field>`
2. [App model Subquery](https://github.com/giuseppenovielli/django_dry_project/blob/main/src/motorizations/managers.py#L127): `<name_model>__<method subquery name>`
3. [External app model Subquery](https://github.com/giuseppenovielli/django_dry_project/blob/main/src/users/managers.py#L69): `<name_app>__<name_model>__<method subquery name>`
4. Multiple method call: `<method1>___<method2>___<method3>`
5. Subquery Multiple method call: `<name_model>__<method subquery name1>__<method subquery name2>`
