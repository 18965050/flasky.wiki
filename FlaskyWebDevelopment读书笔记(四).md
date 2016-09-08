## 用户认证

### password hash
将密码保存下来并不安全, 需要保存密码的hash值. 可以使用werkzeug工具包
- `generate_password_hash(password, method=pbkdf2:sha1, salt_length=8)`
- `check_password_hash(hash, password)`

### 使用flask-login插件来认证
```python
pip install flask-login
```

flask-login使用一些方法来判断用户是否通过认证:
![flask-login-methods](attachment/img/4/flask-login-methods.png) 

同时提供了一个类: `flask_login.UserMixin`, 提供了这些方法的默认实现

#### 初始化
```python
from flask.ext.login import LoginManager
login_manager = LoginManager()
login_manager.session_protection = 'strong'
login_manager.login_view = 'auth.login'

def create_app(config_name):
	# ...
	login_manager.init_app(app)
	# ...
```

#### 路由保护
flask-login提供了一个装饰器`login_required`, 可装饰在路由函数上:
```python
from flask.ext.login import login_required

@app.route('/secret')
@login_required
def secret():
	return 'Only authenticated users are allowed!'
```

#### 用户注册
用户注册需要对诸如用户名, 密码等进行校验. 在使用flask-wtf插件时可通过`validators` kv参数来指定校验方式. 同时,flask-wtf也支持自定义校验, 这可通过在Form继承类中以`validate_+字段名`的方式来实现

#### 使用token
flask_login提供了itsdangerous模块用于各种方式的token生成
```python
from manage import app
from itsdangerous import TimedJSONWebSignatureSerializer as Serializer

s = Serializer(app.config['SECRET_KEY'], expires_in = 3600)
token = s.dumps({ 'confirm': 23 })
data = s.loads(token)
```

## 角色
这章主要讲了角色的加入
