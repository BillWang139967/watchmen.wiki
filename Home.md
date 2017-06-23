Welcome to the watchmen wiki!

# django 实践

## 第一步

只用urls.py 和 view.py 文件完成服务端 api 功能

### 注意点

**关闭 csrf 防御机制(解决post时403错误)**

```
在视图函数当中添加csrf_exempt装饰器
from django.views.decorators.csrf import csrf_exempt

@csrf_exempt
def post_data(request):
    pass
```

**django的QueryDict**

客户端 curl  -d "ceshi=xxxxxxxxxx"   http://127.0.0.1:8001/api/ceshi
```
request.POST                <QueryDict: {u'ceshi': [u'xxxxxxxxxx']}
request.POST.get('ceshi')   xxxxxxxxxx
request.POST.dict()         {u'ceshi': u'xxxxxxxxxx'}
```
客户端不能使用 -d "{'ceshi':'xxxxxxxx'}" 方式

