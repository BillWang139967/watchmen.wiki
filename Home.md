Welcome to the watchmen wiki!

# django 实践

## 第一步

只用urls.py 和 view.py 文件完成服务端 api 功能

**注意点**

关闭 csrf 防御机制(解决post时403错误)

```
在视图函数当中添加csrf_exempt装饰器
from django.views.decorators.csrf import csrf_exempt

@csrf_exempt
def post_data(request):
    pass
```

