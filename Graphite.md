##Install on Windows

* 新版官方安装说明文档(不完整)：http://graphite.readthedocs.org/en/latest/install.html 
* 旧版官方安装说明：http://graphite.wikidot.com/quickstart-guide
* 民间Windows安装小结： http://www.s2-industries.com/wordpress/blog

### 1.1 准备
* 安装Python 2.7 http://www.python.org/download/
* 安装Pip http://www.pip-installer.org/en/latest/installing.html
* 安装Windows版的Twisted http://www.lfd.uci.edu/~gohlke/pythonlibs/#twisted

### 1.2 安装
* pip install whisper
* pip install carbon --install-option="--prefix=c:\python27\graphite" --install-option="--install-lib=c:\python27\graphite\lib"
* pip install graphite-web --install-option="--prefix=c:\python27\graphite" --install-option="--install-lib=c:\python27\graphite\webapp"
* pip install zope.interface
* pip install django
* pip install django-tagging

### 1.3 后处理
* C:\Python27\graphite\conf 下的storage-schemas.conf.example 和 carbon.conf.example去掉example,C:\Python27\graphite\webapp\graphite下的local_settings.py.example 去掉example.
* 修改carbon代码，以支持windows, idea from https://github.com/stephanstapel/carbon
* 修改webapp\graphite\thirparty\pytz\__init_.py 在92行给tz_path随便赋值 tz_path = 'c:\python27\zoneinfo'
* 如果装了最新版的Django, 修改webapp\graphite\下所有的urls.py 将"from django.conf.urls.defaults import *"改为"from django.conf.urls import patterns, url, include"
* c:\Python27\graphite\webapp\graphite>python manage.py syncdb 输入登录用户名，如root/rootroot

### 1.4 启动
* C:\Python27\graphite\Scripts>carbon-cache.py start
* django-admin.py runserver --pythonpath C:\Python27\graphite\webapp --settings graphite.settings 0.0.0.0:8080



