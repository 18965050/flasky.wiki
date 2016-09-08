## 安装
flask是个可扩展的微型web框架.其内部有两个主要的依赖:
- WSGI: 来自于Werkzeug的Web Server Gateway Interface
- Jinjia2: 模板渲染

```python
pip install flask
```

## 基本应用结构

### 初始化
所有的flask应用都需要有个应用实例
```python
from flask import Flask
app = Flask(__name__)
```

### 路由和view函数
```python
@app.route('/')
def index():
    return '<h1>Hello World!</h1>'
```

路由还支持动态路由, 比如:
```python
@app.route('/user/<name>')
def user(name):
    return '<h1>Hello, %s!</h1>' % name
```

动态变量还可以支持类型绑定. 比如`/user/<int:id>`

### 启动server
```python
if __name__ == '__main__':
    app.run(debug=False)
```
debug设置为True支持模块修改热加载

## 请求-响应模型

### 应用和请求上下文
flask中提供了两种上下文(应用上下文和请求上下文)对象来方便使用. 
![flask-context](attachment/img/1/flask-context-globals.png)  

flask在派发请求前会先将变量在应用和请求上下文入栈, 请求处理后,再在应用和请求上下文出栈. 
当应用上下文入栈时, `current_app`和`g`变量在线程中可用; 当请求上下文入栈时, `request`和`session`变量在线程中可用. 不在应用上下文和请求上下文中的变量都是不可用的.
```python
from hello import app
from flask import current_app

# print(current_app.name)	# 抛异常, 未放入应用上下文

app_ctx = app.app_context()
app_ctx.push()
print(current_app.name)
app_ctx.pop()

```

### 请求转发
flask通过`app.route`装饰器或`app.add_url_rule()`方法来映射ur和视图方法. 可通过Flask实例的url_map属性查看
```python
from hello import app
print(app.url_map)

#输出
Map([<Rule '/' (OPTIONS, HEAD, GET) -> index>,
 <Rule '/static/<filename>' (OPTIONS, HEAD, GET) -> static>,
 <Rule '/user/<name>' (OPTIONS, HEAD, GET) -> user>])
```

### 请求钩子(Request Hook)
有时候, 我们希望在请求前后有个钩子函数来处理公共的部分, 比如数据库连接, 认证等等. 
在flask中, 请求钩子以装饰器的方式实现:
- before_first_request: 在第一个请求前注册钩子函数
- before_request: 在每个请求前注册钩子函数
- after_request: 在每个请求执行成功后(没有异常抛出)注册钩子函数
- teardown_request: 在每个请求执行后(即使有异常抛出)注册钩子函数

### 响应
视图函数返回的是响应结果, 一般情况下是HTML字符串. 有时候, 我们想返回状态码, 这可以在返回对象的第二个参数中指定. 
```python
@app.route('/')
def index():
	return '<h1>Bad Request</h1>', 400
```
视图函数返回结果还可以包含第三个参数: header的map类型,用于添加到HTTP响应中.  
视图函数除了返回上述的tuple对象外, 还可以返回Response对象, 通过`make_response()`方法进行组装. 
```python
from flask import make_response
@app.route('/')
def index():
	response = make_response('<h1>This document carries a cookie!</h1>')
	response.set_cookie('answer', '42')
	return response
```

还有种特殊的响应类型, 称之为redirect. 这种响应不包含页面内容, 只是返回一个URL.redirect典型用在302状态码的响应中
```python
from flask import redirect
@app.route('/')
def index():
	return redirect('http://www.example.com')
```

另一种响应可使用`abort`方法, 一般用于错误处理
```python
from flask import abort
@app.route('/user/<id>')
def get_user(id):
	user = load_user(id)
	if not user:
		abort(404)
	return '<h1>Hello, %s</h1>' % user.name
```

## flask 扩展
Flask可通过插件形式进行扩展. 比如在上面的例子中, 对web应用的配置都需要通过`app.run()`方法来配置, 很不方便. 我们可以安装flask-script插件来进行配置
```python
pip install flask-script
```

修改hello.py:
```python
from flask_script import Manager

manager = Manager(app)

if __name__ == '__main__':
    manager.run()
```

这样, 在启动时就可以指定ip,port等信息
```python
python hello.py runserver -h localhost -p 1234
```