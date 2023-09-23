## 使用方法

数据会在工作目录下新建一个`testcases`文件夹放入。

### 伪装注册

由于使用函数的时候，给随机函数传入的参数不是依靠命令行的，所以可以不用注册Generator，而是伪装注册。

可以使用```init_gen()```伪装注册Generator。

这样如果命令行传入参数运行代码，代码的结果也不会改变，

**注意**：这样的方式并不一定安全，请谨慎使用！

```cpp
#include<bits/stdc++.h>
#include"generator.h"

using namespace std;
using namespace generator::all;

int main()
{
    init_gen();
    return 0;
}
```

```cpp
#include<bits/stdc++.h>
#include"../generator.h"

using namespace std;
using namespace generator::all;

int main(int argc,char * argv[])
{
    init_gen(argc,argv);
    return 0;
}

```

### 输入样例

使用宏：`make_inputs(__start, __end, __Func, ...)`

表示的含义是：生成编号从 $\textunderscore\textunderscore start$ 到 $\textunderscore\textunderscore end$ 的输入文件，后缀为`.in`，使用函数 $\textunderscore\textunderscore Func$ 。传入的参数支持格式化形式，默认为空。

### 输出样例

使用宏：`make_outputs(__start,__end,__Func)`

表示的含义是：生成编号从 $\textunderscore\textunderscore start$ 到 $\textunderscore\textunderscore end$ 的输出文件，后缀为`.out`，使用函数 $\textunderscore\textunderscore Func$ 。

**示例**

最简单的A+B问题：

```cpp
#include<bits/stdc++.h>
#include"generator.h"

using namespace std;
using namespace generator::all;
void sol()
{
    int a,b;
    cin>>a>>b;
    cout<<a<<" "<<b<<endl;
}
void gen_2()
{
    int a=opt<int>("a",10);
    int b=opt<int>("b",10);
    cout<<a<<" "<<b<<endl;
}
void gen_1()
{
    int a=rand_int(1,10);
    int b=rand_int(1,10);
    cout<<a<<" "<<b<<endl;
}
int main()
{
    init_gen();
    make_inputs(1,2,gen_1());
    make_inputs(3,3,gen_2(),"-a20");
    make_inputs(4,4,gen_2(),"-a=%d -b=%d",15,20);
    make_outputs(1,4,sol());
    return 0;
}
/*
testcases/
1.in 2 5 
2.in 6 5
3.in 20 10
4.in 15 20
1.out 7
2.out 11
3.out 30
4.out 35
*/
```

