##Install on Windows

总安装说明文档：http://graphite.readthedocs.org/en/latest/install.html

### 1.1 准备
* 安装Python 2.7 http://www.python.org/download/
* 安装Pip http://www.pip-installer.org/en/latest/installing.html
* 安装Twisted http://www.lfd.uci.edu/~gohlke/pythonlibs/#twisted

### 1.2 安装
* pip install whisper
* pip install carbon --install-option="--prefix=c:\python27\graphite" --install-option="--install-lib=c:\python27\graphite\lib"
* pip install graphite-web --install-option="--prefix=c:\python27\graphite" --install-option="--install-lib=c:\python27\graphite\webapp"

