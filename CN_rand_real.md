## 使用方法

### 和Testlib相同的函数接口

```cpp
double rand_real()

double rand_real(T n)

double rand_real(T from, T to)
```

`T`为模板类，用于推断传入参数是否是浮点型。

用法等同于`rnd.next()`传入的参数为浮点变量或者能否转换成浮点型变量。

### 额外的函数接口

#### double rand_real(T from, U to)

可以在传入的浮点型类型不一致（或可以转换成double）的时候使用该函数。

对于不是浮点数类型，但是能够强转成double类型的会报出一个WARN，供检查转化是否存在问题。

**注意**：输入的参数大小不能超过`double`的范围。

**示例**

```cpp
#include<bits/stdc++.h>
#include"generator.h"

using namespace std;
using namespace generator::all;

int main(int argc,char * argv[])
{
    registerGen(argc,argv,1);
    auto x = rand_real(1,2.0);
    cout<<x<<endl;
    return 0;
}

/*
Output:
WARN Input is not a real number, change it to 1.000000.Please ensure it's correct.
1.30607
*/

```

#### double rand_real(const char* format,...)

可以传入一个范围区间格式化。

区间由括号和逗号组成，表示随机的左右边界，并且支持格式化形式。

由于```rnd.next()```都是左闭右开。所以会做等效处理：

[from,to) $\rightarrow$ [from,to)

[from,to] $\rightarrow$ [from,to+eps)

(from,to] 






