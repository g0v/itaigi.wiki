`docker-compose exec gunicorn python manage.py shell`

```
su = 'XX'

from 臺灣言語平臺.外語請教條 import 外語請教條
from 臺灣言語平臺.項目模型 import 平臺項目表

mih = 外語請教條.無建議講法的外語表_管理頁面().get(外語資料__contains=su)
平臺項目表.把無建議的外語資料藏起來(mih.平臺項目.編號())
```