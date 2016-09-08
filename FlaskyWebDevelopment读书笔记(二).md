## 模板

### jinjia2模板引擎
```python
from flask import Flask, render_template
from flask_script import Manager

app = Flask(__name__)

manager = Manager(app)


@app.route('/')
def index():
    return render_template('index.html')


@app.route('/user/<name>')
def user(name):
    return render_template('user.html', name=name)


if __name__ == '__main__':
    manager.run()

```

```html
<h1>Hello, {{ name }}!</h1>
```

jinjia2中可使用变量替换. 除了上述例子外, 还支持list,map和object等对象. 
```html
<p>A value from a dictionary: {{ mydict['key'] }}.</p>
<p>A value from a list: {{ mylist[3] }}.</p>
<p>A value from a list, with a variable index: {{ mylist[myintvar] }}.</p>
<p>A value from an object's method: {{ myobj.somemethod() }}.</p>
```

变量还可以被filter修改, 比如:
```html
Hello, {{ name|capitalize }}
```
会将变量name变成首字母大写. 

一些常用的jinjina2 filter列表:
![jinjia2-filter](attachment/img/2/jinjia-filters.png)  

### 结构控制
- if/else语句
```jinjia2
{% if user %}
	Hello, {{ user }}!
{% else %}
	Hello, Stranger!
{% endif %}
```

- for语句
```jinjia2
<ul>
	{% for comment in comments %}
		<li>{{ comment }}</li>
	{% endfor %}
</ul>
```

- 自定义宏(macro)
```jinjia2
{% macro render_comment(comment) %}
	<li>{{ comment }}</li>
{% endmacro %}

<ul>
	{% for comment in comments %}
		{{ render_comment(comment) }}
	{% endfor %}
</ul>
```

自定义宏还可放入独立的文件中
```jinjia2
{% import 'macros.html' as macros %}
<ul>
	{% for comment in comments %}
		{{ macros.render_comment(comment) }}
	{% endfor %}
</ul>
```

- include标签
```jinjia2
{% include 'common.html' %}
```

- 模板继承
比如我们可定义一个base.html
```html
<html>
<head>
	{% block head %}
	<title>{% block title %}{% endblock %} - My Application</title>
	{% endblock %}
</head>
<body>
	{% block body %}
	{% endblock %}
</body>
</html>
```

再定义使用此模板的html文件
```html
{% extends "base.html" %}
{% block title %}Index{% endblock %}
{% block head %}
	{{ super() }}
	<style>
	</style>
{% endblock %}
{% block body %}
	<h1>Hello, World!</h1>
{% endblock %}
```

## 使用flask-bootstrap
安装:
```python
pip install flask-bootstrap
```

flask-bootstrap包含了bootstrap和jquery的文件, 可直接继承使用. 其里面有个重要的模板`base.html`,主要元素包括
![basetemplate-block](attachment/img/2/bootstrap-base-template-blocks.png) 

上面`styles`和`scripts`标签在使用时需要加上`super()`,这样不会覆盖原有的样式或js脚本, 否则会出错. 
```python
{% block scripts %}
	{{ super() }}
	<script type="text/javascript" src="my-script.js"></script>
{% endblock %}
```

### 定义错误页面
```python
@app.errorhandler(404)
def page_not_found(e):
    return render_template('404.html'), 404


@app.errorhandler(500)
def internal_server_error(e):
    return render_template('500.html'), 500
```
并定义错误页面404.html和500.html

### url_for
url_for函数是为了解决动态路由的问题. 最简单的使用为:此函数使用视图函数名称或定义在`app.add_url_route()`中的endpoint作为单一参数并返回对应的url. 例如: `url_for('index', _external=True)`返回的url为'/', `_external`表明这是个绝对路径, 即`http://localhost:5000/`
url_for函数中的kv参数将作为url中的查询字符串. 比如: `url_for('index', page=2)` 对应的是`/?page=2`

### 静态文件
flask默认配置中, /static/ 目录被作为静态文件存放路径. 
`url_for('static', filename='css/styles.css', _external=True)`对应于 `http://localhost:5000/static/css/styles.css`

### 使用flask-moment来本地化日期和时间
- 安装flask-moment
```python
pip install flask-moment
```

- 引入moment.js, 在base.html中:
```html
{% block scripts %}
	{{ super() }}
	{{ moment.include_moment() }}
{% endblock %}
```

- 视图函数中添加current_time变量
```python
@app.route('/')
def index():
	return render_template('index.html',
	current_time=datetime.utcnow())
```

- 页面进行本地化渲染
```html
<p>The local date and time is {{ moment(current_time).format('LLL') }}.</p>
<p>That was {{ moment(current_time).fromNow(refresh=True) }}</p>
```