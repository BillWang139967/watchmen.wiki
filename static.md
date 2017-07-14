## 静态资源文件
taticfiles:这是一个静态资源管理的app，django.contrib.staticfiles。老的版本中，静态资源管理一直是一个问题，部分app发布的时候需要带上静态资源，在部署的时候必须将每个app存在的static静态资源复制到同一个static目录。引入staticfiles之后，执行命令：Python manage.py collectstatic 就可以方便的将所用到的app中的静态资源复制到同一目录。

staticfiles的主要相关配置与分析(在settings.py中设置)
* STATIC_ROOT：运行上边提到的命令：python manage.py collectstatic 之后静态文件将要复制到的目录，这个目录只有在运行collectstatic时候才会用到，不能想当然的以为这个目录和MEDIA_ROOT的作用是相同的，否则在开发环境的时候可能一直无法找到静态文件。这个变量是个目录
* STATIC_URL：设置的static file的起始url，这个只是在template里边引用到，这个参数和MEDIA_URL的含义相同。
* STATICFILES_DIRS：和TEMPLATE_DIRS的含义差不多，就是除了各个app的static目录以外还需要管理的静态文件设置，比如项目的公共文件差不多。这个变量是个元组

**注:**STATICFILES_DIRS 元组里面不能包含STATIC_ROOT目录


**个人理解:**

说到static，不能不说说Django开发环境和部署环境的区别，Django配置文件settings.py里的DEBUG变量就是主要的区别， DEBUG=True，说明是在开发环境（调试模式）下，DEBUG=False反之是在正式部署环境下使用。两者有很大的区别，比如缓存，出错信息的方式等等，还有今天说的静态文件的处理方式上。开发环境下静态文件都是通过Django自带的web服务器来处理的（这样会更方面）。如果把DEBUG设置成False，那么Django自带的web服务器自然不处理静态文件了，静态文件都交给nginx，apache来处理吧（这样会更高效）。

> * STATICFILES_DIRS 是开发环境static资源目录，STATIC_ROOT 是生产环境static资源目录
> * debug设置为ture时，直接启动django时会从STATICFILES_DIRS查找静态资源文件
> * debug设置为false时，直接启动django时会从STATIC_ROOT 查找静态资源文件
> * 无论debug设置ture or false ，uwsgi 和 gunicorn 启动时都会从 STATIC_ROOT 查找静态资源文件

## static 文件处理方法

### 修改setting.py

追加
```
STATIC_URL = '/static/'                                                                                                                                                                                                                                                       
STATIC_ROOT = os.path.join(BASE_DIR, 'static')
```

### 修改 urls.py

在urls.py中导入2个库
```
from django.conf import settings
from django.conf.urls.static import static
```

并在结尾追加

```
urlpatterns = urlpatterns + static(settings.STATIC_URL, document_root = settings.STATIC_ROOT)
```
`ps` django 的DEBUG关闭后，默认不会加载static资源