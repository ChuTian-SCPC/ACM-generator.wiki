## 使用方法

数据会在工作目录下新建一个`testcases`文件夹放入。

### 输入样例

函数接口为：```void make_inputs_exe(int start,int end,const char* format = "",...)```。

表示的含义是：生成编号从 $start$ 到 $end$ 的输入文件，后缀为`.in`。传入的参数为`format`,支持格式化形式，默认为空。

**注意1**：

函数调用生成输入文件的程序为：

工作目录下的`data.exe`(Windows)

工作目录下的`data`(Linux)

**注意2**：

如果要使用传入参数的话，那么生成数据的程序```data(.exe)```**必须**要有:

```cpp
int main(int argc,char * argv[])
{
    registerGen(argc,argv,1);
}
```

### 输出样例

函数接口为：```void make_outputs_exe(int start,int end)```。

表示的含义是：生成编号从 $start$ 到 $end$ 的输出文件，后缀为`.out`。

必须存在编号的输入文件才能有输出文件。

**注意**：

函数调用生成输出文件的标答程序为：

工作目录下的`std.exe`(Windows)

工作目录下的`std`(Linux)

### Todo
- [ ] 支持自定义std和data的路径。