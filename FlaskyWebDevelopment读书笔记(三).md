## Web Forms
flask提供了wtf插件用于表单提交
```python
pip install flask-wtf
```

wtf插件具有防止CSRF(Cross-Site Request Forgery)攻击的保护, 则通过配置`SECRET_KEY`来实现
```python
app = Flask(__name__)
app.config['SECRET_KEY'] = 'hard to guess string'
```

wtf中的一些常用组件:
![wtf-standard-fields](attachment/img/3/wtf-standard-fields.png) 

wtf中常用的校验器:
![wtf-validators](attachment/img/3/wtf-validators.png)

### 重定向和用户会话
上述例子(表单提交)有个问题, 但submit后对浏览器进行刷新(F5), 浏览器会报一个告警(确认重新提交表单). 这是由于对一个post请求后进行刷新造成的. 要解决这个问题, 可将post请求变成rediect方式. 但redirect后数据没法保存, 这可通过session来保存数据
```python
# 原先的方式
@app.route('/', methods=['GET', 'POST'])
def index():
    name = None
    form = NameForm()
    if form.validate_on_submit():
        name = form.name.data
        form.name.data = ''
    return render_template('index.html', form=form, name=name)

# 修改后的方式
@app.route('/', methods=['GET', 'POST'])
def index():
    form = NameForm()
    if form.validate_on_submit():
        session['name'] = form.name.data
        return redirect(url_for('index'))
    return render_template('index.html', form=form, name=session.get('name'))
```

### message flush

## 数据库访问
毫无疑问, 我们需要一个ORM框架来访问数据库. flask已经基础了Sqlalchemy.
```python
pip install flask-sqlalchemy
```

flask-sqlalchemy的一些常用配置:
- SQLALCHEMY_DATABASE_URI: 数据库访问URL
- SQLALCHEMY_COMMIT_ON_TEARDOWN: 是否自动提交

sqlalchemy中一些常用的列类型:
![sqlalchemy-column-types](attachment/img/3/sqlalchemy-column-types.png)

sqlalchemy中一些常用的类选项:
![sqlalchemy-column-options](attachment/img/3/sqlalchemy-column-options.png)

sqlalchemy中表示关系的选项:
![sqlalchemy-relationship-options](attachment/img/3/sqlalchemy-relationship-options.png)

sqlalchemy中的一些查询过滤器:
![sqlalchemy-query-filters](attachment/img/3/sqlalchemy-query-filters.png)

sqlalchemy中的一些查询执行器:
![sqlalchemy-query-executors](attachment/img/3/sqlalchemy-query-executors.png)

### 数据迁移
sqlalchemy提供了一个工具用于数据迁移(alembic), flask中同样有次工具的插件
```python
pip install flask-migrate
```

1. 在py文件中添加db命令
```python
from flask.ext.migrate import Migrate, MigrateCommand
# ...
migrate = Migrate(app, db)
manager.add_command('db', MigrateCommand)
```

2. 运行:
```python
python hello.py db init
```

则会生成数据移植仓储

3. 创建移植脚本
```python
python hello.py db migrate -m "initial migration"
```

则会在仓储的version目录下生成移植脚本

4. 升级数据库
```python
python hello.py db upgrade
```

## 邮件
虽然我们可以通过python标准库中的smtplib包来处理邮件, 但flask也提供了邮件插件
```python
pip install flask-mail
```

flask-email中的一些配置:
![flask-email-configuration-keys](attachment/img/3/flask-email-configuration-keys.png)

```python
app.config['MAIL_SERVER'] = 'smtp.googlemail.com'
app.config['MAIL_PORT'] = 587
app.config['MAIL_USE_TLS'] = True
app.config['MAIL_USERNAME'] = os.environ.get('MAIL_USERNAME')
app.config['MAIL_PASSWORD'] = os.environ.get('MAIL_PASSWORD')
app.config['FLASKY_MAIL_SUBJECT_PREFIX'] = '[Flasky]'
app.config['FLASKY_MAIL_SENDER'] = 'Flasky Admin <flasky@example.com>'
app.config['FLASKY_ADMIN'] = os.environ.get('FLASKY_ADMIN')

mail = Mail(app)

def send_email(to, subject, template, **kwargs):
    msg = Message(app.config['FLASKY_MAIL_SUBJECT_PREFIX'] + ' ' + subject,
                  sender=app.config['FLASKY_MAIL_SENDER'], recipients=[to])
    msg.body = render_template(template + '.txt', **kwargs)
    msg.html = render_template(template + '.html', **kwargs)
    mail.send(msg)
```

## 大应用结构
作者推荐的一种应用结构为:
![large-app-structure](attachment/img/3/large-app-structure.png) 

- Blueprint的引入: 
在作者的分层结构中, Flask实例对象app是通过`create_app()`方法动态创建的, 这就引出了一个问题. 由于之前的路由是根据静态app进行的, 但现在这种方式就不行了. 这就需要Blueprint来帮忙. 

```python
from flask import Blueprint
main = Blueprint('main', __name__)

from .main import main as main_blueprint
app.register_blueprint(main_blueprint)
``` 

- requirements.txt:
此文件可通过
```python
pip freeze >requirements.txt
```
命令生成, 安装时可通过
```python
pip install -r requirements.txt
```
