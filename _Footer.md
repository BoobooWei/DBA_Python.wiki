```python
# -*- coding: UTF-8 -*-
# Python每日一练
user_list = [
   { 'name': 'batman', 'age': 18},
   { 'name': 'superman', 'age': 6},
   { 'name': 'tom', 'age': 50},
   { 'name': 'jack', 'age': 15}
]
# 输出:xxx的年纪最大为xxx岁。
user = max(user_list, 
		   key=lambda x:x['age'])
print '{0}的年纪最大为{1}岁'.format(
	user['name'], user['age'])

# 输出年纪等于6的人
print filter(lambda x:x['age'] == 6, user_list)
[{'age': 6, 'name': 'superman'}]

# 输出年纪大于18的人
print filter(lambda x:x['age'] > 18, user_list)
[{'age': 50, 'name': 'tom'}]

# 只输出所有的年纪的字典
In [19]: map(lambda x:{'age':x['age']}, user_list)
Out[19]: [{'age': 18}, {'age': 6}, {'age': 50}, {'age': 15}]
```