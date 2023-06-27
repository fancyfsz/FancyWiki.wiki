代码格式化工具，传送门：https://pypi.org/project/autopep8/ <br>
安装 `pip3 install autopep8` <br>
设置环境变量，举个例子 `export PATH="$PATH:/Users/fancy/Library/Python/3.9/bin"` <br>
使用 `autopep8 --in-place --aggressive --aggressive <filename>` <br>

文件重定向，传送门：https://www.techiedelight.com/zh/redirect-standard-output-to-file-python/ <br>

1.最常用的就是shell重定向

`python or python3 your_file.py > your_save_file`

2.使用sys.stdout

```python
import sys

path = 'path/to/some/dir/file.txt'
sys.stdout = open(path, 'w')
print('Hello, World')
```

3.使用contextlib.redirect_stdout()

```python
import contextlib

path = 'path/to/some/dir/file.txt'
with open(path, 'w') as f:
  with contextlib.redirect_stdout(f):
    print('Hello, World')
```

4.自定义日志类

```python
import sys

class Logger: 
    def __init__(self, filename):
        self.console = sys.stdout
        self.file = open(filename, 'w')
 
    def write(self, message):
        self.console.write(message)
        self.file.write(message)
 
    def flush(self):
        self.console.flush()
        self.file.flush()
 
path = 'path/to/some/dir/file.txt'
sys.stdout = Logger(path)
print('Hello, World')
```

