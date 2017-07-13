## 静态资源文件
taticfiles:这是一个静态资源管理的app，django.contrib.staticfiles。老的版本中，静态资源管理一直是一个问题，部分app发布的时候需要带上静态资源，在部署的时候必须将每个app存在的static静态资源复制到同一个static目录。引入staticfiles之后，执行命令：Python manage.py collectstatic 就可以方便的将所用到的app中的静态资源复制到同一目录。

staticfiles的主要相关配置与分析(在settings.py中设置)
* STATIC_ROOT：运行上边提到的命令：python manage.py collectstatic 之后静态文件将要复制到的目录，这个目录只有在运行collectstatic时候才会用到，不能想当然的以为这个目录和MEDIA_ROOT的作用是相同的，否则在开发环境的时候可能一直无法找到静态文件。
* STATIC_URL：设置的static file的起始url，这个只是在template里边引用到，这个参数和MEDIA_URL的含义相同。
* STATICFILES_DIRS：和TEMPLATE_DIRS的含义差不多，就是除了各个app的static目录以外还需要管理的静态文件设置，比如项目的公共文件差不多。

## static 文件处理方法

### 修改setting.py

追加
```
STATIC_URL = '/static/'                                                                                                                                                                                                                                                       
STATICFILES_DIRS = ( BASE_DIR + '/static',)
```

### 修改 urls.py

在urls.py中导入2个库
```
from django.conf import settings
from django.conf.urls.static import static
```

并在结尾追加

```
if not settings.DEBUG:
    urlpatterns = urlpatterns + static(settings.STATIC_URL, document_root = settings.STATICFILES_DIRS)
```
`ps` django 的DEBUG关闭后，默认不会加载static资源