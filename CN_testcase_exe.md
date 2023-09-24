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

**示例**

假设是一个最简单的A+B问题。

比如在当前目录下面已经编译好了一个```data.exe```:

```cpp
#include<bits/stdc++.h>
#include"generator.h"
using namespace std;
using namespace generator::all;
int main(int argc,char * argv[])
{
	registerGen(argc,argv,1);
	int a=opt<int>("a",1);
	int b=opt<int>("b",2);
	cout<<a<<" "<<b<<endl;
	return 0;
}
```

那么可以通过以下方式生成多组输入样例，并且可以通过命令行传参。

```cpp
#include<bits/stdc++.h>
#include"generator.h"

using namespace std;
using namespace generator::all;

int main()
{
    init_gen();
    make_inputs_exe(1,1);
    make_inputs_exe(2,2,"-a=%s -b=%d",to_string(36).c_str(),123);
    return 0;
}
/*
1.in 1 2
2.in 36 123
*/
```

### 输出样例

函数接口为：```void make_outputs_exe(int start,int end)```。

表示的含义是：生成编号从 $start$ 到 $end$ 的输出文件，后缀为`.out`。

必须存在编号的输入文件才能有输出文件。

**注意**：

函数调用生成输出文件的标答程序为：

工作目录下的`std.exe`(Windows)

工作目录下的`std`(Linux)

**示例**

对于上面的A+B问题，在当前目录下面已经编译好了一个```std.exe```。

那么可以通过以下方式生成多组输出样例。

```cpp
#include<bits/stdc++.h>
#include"generator.h"

using namespace std;
using namespace generator::all;

int main()
{
    init_gen();
    make_outputs_exe(1,2);
    return 0;
}
/*
1.out 3
2.out 159
*/
```

如果需要**自定义**相关文件的路径，请查看[自定义文件路径](CN_testcase_exe_change)。