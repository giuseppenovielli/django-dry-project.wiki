1. [Single model field](https://github.com/giuseppenovielli/django_dry_project/blob/main/src/motorizations/managers.py#L98): `<name_field>`
2. [App model Subquery](https://github.com/giuseppenovielli/django_dry_project/blob/main/src/motorizations/managers.py#L128): `<name_model>__<method subquery name>`
3. [OR](https://github.com/giuseppenovielli/django_dry_project/blob/main/src/motorizations/managers.py#L39): `OR__<method subquery name>`
4. [External app model Subquery](https://github.com/giuseppenovielli/django_dry_project/blob/main/src/users/managers.py#L69): `<name_app>__<name_model>__<method subquery name>`
5. Multiple method call: `<method1>___<method2>___<method3>`
6. Subquery Multiple method call: `<name_model>__<method subquery name1>__<method subquery name2>`