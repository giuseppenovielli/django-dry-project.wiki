1. Every [Model](https://github.com/giuseppenovielli/django_dry_project/blob/main/src/motorizations/models.py#L23) must have one [Manager](https://github.com/giuseppenovielli/django_dry_project/blob/main/src/motorizations/models.py#L27).

2. [Manager](https://github.com/giuseppenovielli/django_dry_project/blob/main/src/motorizations/managers.py#L54) class (use [QuerySet class](https://docs.djangoproject.com/en/3.2/topics/db/managers/#creating-a-manager-with-queryset-methods) is stored into managers.py file.

3. For each model's field write a [Single Method](https://github.com/giuseppenovielli/django_dry_project/blob/main/src/motorizations/managers.py#L56)

4. Every method MUST HAVE ONE filter, referenced by manager model.

5. Use [Subquery](https://github.com/giuseppenovielli/django_dry_project/blob/main/src/motorizations/managers.py#L56) to join into another table
  