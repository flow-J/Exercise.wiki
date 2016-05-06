安装 postgresql数据库

sudo apt-get install postgresql-9.4

sudo apt-get pgadmin3 一个图形界面的管理器# ## # 

进入postgresql
sudo -u postgres -i
createuser -s (username)
createdb -O (username) (databasename)

创建好以后需要设置用户密码
alter user (username) with password '密码'

连接数据库
psql-h 127.0.0.1 -p 5432 -U (username) -d (databsename)

修改flask数据库引擎参数
SQLALCHEMY_DATABASE_URI = 'postgresql://username:password@localhost:5432/databasename'


sudo python manage.py db init 初始化

sudo python manage.py db migrate 迁移脚本

sudo python manage.py db upgrade 更新



然后 psql xv
xv=# \d 查看数据库的表

xv=# \d users 查看users表结构

巴拉巴拉巴拉~