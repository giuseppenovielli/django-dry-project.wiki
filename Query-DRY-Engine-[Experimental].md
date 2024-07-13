### Overview
_Manger Query Engine_ use [QuerySet](https://docs.djangoproject.com/en/3.2/topics/db/managers/#creating-a-manager-with-queryset-methods) to store any query associated to a Model.
* Use into every part of your project
* One place to store queries (DRY Design)

### Rule

1. Every [Model](https://github.com/giuseppenovielli/django_dry_project/blob/main/src/motorizations/models.py#L55) must have at least one  [Manager](https://github.com/giuseppenovielli/django_dry_project/blob/main/src/motorizations/models.py#L69).

2. [QuerySet](https://github.com/giuseppenovielli/django_dry_project/blob/main/src/motorizations/querysets.py#L78) class (use [QuerySet class](https://docs.djangoproject.com/en/3.2/topics/db/managers/#creating-a-manager-with-queryset-methods)) is stored into [querysets.py](https://github.com/giuseppenovielli/django_dry_project/blob/main/src/motorizations/querysets.py) file.
Into QuerySet class write ALL queries.

2. [Manager](https://github.com/giuseppenovielli/django_dry_project/blob/main/src/motorizations/managers.py#L12) class (use [QuerySet as base, class created into step 2](https://docs.djangoproject.com/en/3.2/topics/db/managers/#creating-a-manager-with-queryset-methods)) is stored into [managers.py](https://github.com/giuseppenovielli/django_dry_project/blob/main/src/motorizations/managers.py) file.

3. For each model's field write a [Single Method](https://github.com/giuseppenovielli/django_dry_project/blob/main/src/motorizations/querysets.py#L81)

4. Every method MUST HAVE ONE filter, referenced by manager model.

5. Use [Subquery](https://github.com/giuseppenovielli/django_dry_project/blob/main/src/motorizations/querysets.py#L111) to join into another table
 
### Method Naming
1. [Single model field](https://github.com/giuseppenovielli/django_dry_project/blob/main/src/motorizations/querysets.py#L95): `<name_field>`
2. [App model Subquery](https://github.com/giuseppenovielli/django_dry_project/blob/main/src/motorizations/querysets.py#L111): `<name_model>__<method subquery name>`
3. [External app model Subquery](https://github.com/giuseppenovielli/django_dry_project/blob/main/src/users/managers.py#L52): `<name_app>___<name_model>__<method subquery name>`
4. Multiple method call: `<method1>___<method2>___<method3>`
5. Subquery Multiple method call: `<name_model>__<method subquery name1>___<method subquery name2>`
