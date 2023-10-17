欢迎使用PyTYUT!

# 快速开始

```python
from pytyut import Connection

conn = Connection()
conn.login("学号", "密码")
```

即可与校园网建立连接。

```python
from pytyut import Connection

conn = Connection()
conn.login("学号", "密码")
print(conn.get_user_info())
```

使用conn对象即可调用相关账号API。

```python
from pytyut import Connection
from pytyut import CourseApi

conn = Connection()
conn.login("学号", "密码")

api = CourseApi(conn)
print(api.get_all_course_score())
```

即创建一个简单关于课程的API对象并获取课程成绩。

