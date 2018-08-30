# coding: 'utf8'

# 1. 请用 python 编写函数 find_string，从文本中搜索并打印内容，要求支持通配符星号和问号。
# 例子：
# >>> find_string('hello\nworld\n', 'wor')
# ['wor']
# >>> find_string('hello\nworld\n', 'l*d')
# ['ld']
# >>> find_string('hello\nworld\n', 'o?')
# ['or’]
# 请在下面直接输入，内容会被自动保存。


def find_string(text, keyword):
    pass
    import re
    return re.findall(keyword,text,re.I)


# 2. 请为 find_string 编写单元测试
print(find_string('hello\nworld\n','wor'))


# 3. 有一个 csv 文件，其中的字段为date,url,atimes，实例如下：
# 2017-06-01,/api/v1/users/,10
# 2017-06-01,/api/v1/subjects/,55
# 2017-06-02,/api/v1/users/1/,15
# …
# 现需要一个函数 get_daily_access(filename)，打印每天有多少条记录：
# 2017-06-01 2
# 2016-06-02 1
# …
# 请在下面直接输入，内容会被自动保存。

import csv


def get_daily_access(filename):
    d = {}
    with open(str(filename)) as f:
        reader = csv.reader(f)
        s = next(reader)
        for i in s:
            d[i[2:12]] = d.get(i[2:12], 0) + 1
    return d.items()



# 4. 请为 get_daily_access 编写单元测试
from pathlib import Path

p = Path('test2.csv')
print(get_daily_access(p))
