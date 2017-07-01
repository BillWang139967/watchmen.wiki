## 操作记录
```
virtualenv venv
source venv/bin/activate
pip install django==1.9.4
django-admin startproject mysite_tpl
cd mysite_tpl/
python manage.py startapp auth
更新auth中urls.py,views.py
添加static和templates目录
更新mysite_tpl中urls.py
更新mysite_tpl中settints.py
	TEMPLATES
	STATICFILES_DIRS
	LOGIN_URL

// 初始化表
python manage.py makemigrations
python manage.py migrate
// 创建管理用户	
python manage.py createsuperuser
(root qwer1234)
```