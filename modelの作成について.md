1. table classの作成
table classを作成し、modelの定義を記述する。
class名はupper_camel_caseで記入することとなるため、必ずMetaにsnake_caseで変換したtable名を登録すること。

https://tortoise-orm.readthedocs.io/en/latest/models.html?highlight=rename_table#the-meta-class

2. migrationファイルへの登録
追加したtable classを読み込みtableを作成するため、migrationファイルへ追加したtable classのパスを登録すること。
``` python
from tortoise import Tortoise, run_async

async def migrate():
    await Tortoise.init(
        db_url="mysql://root:password@db:3306/docker_db",
        modules={
            "models": [
                "models.auth.table",
                "models.task.table",
                "models.sub_task.table",
            ]
        }
    )
    await Tortoise.generate_schemas()

    print("Success migration!!")

run_async(migrate())
```
