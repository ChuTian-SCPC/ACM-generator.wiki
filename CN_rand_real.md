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
WARN Input is not a real number, change it to 1.000000.Please ensure it's correct.(stderr)
1.30607(stdout)
*/

```

#### double rand_real(const char* format,...)

可以传入一个范围区间格式化。

区间由括号和逗号组成，表示随机的左右边界，并且支持格式化形式。

由于```rnd.next()```都是左闭右开。所以会做等效处理：

$[from,to) \rightarrow [from,to)$

$[from,to] \rightarrow [from,to+eps)$

$(from,to] \rightarrow [from+eps,to+eps)$

$(from,to) \rightarrow [from+eps,to)$

其中 $eps$ 为 $from$ 和 $to$ 中精度最小的(最小值为 $10^{-1}$ )。

格式中也支持科学计数法，在统计精度的时候也会把科学计数法考虑上。

这样的精度会保证，输出```%.xlf```的时候。对于左开区间，小数点后的第 $x$ 位至少为 $1$，永远大于 $from$；对于右闭区间, 结果永远不可能达到 $to+eps$ ，永远小于等于 $to$ 。

**示例**

```cpp
#include<bits/stdc++.h>
#include"generator.h"

using namespace std;
using namespace generator::all;

int main(int argc,char * argv[])
{
    registerGen(argc,argv,1);
    double a = rand_real("[1.0,2.0)"); // equal to rand_real(1.0,2.0)
    double b = rand_real("[1.0,%.5lf]",2.0); // equla to rand_real(1.0,2.00001), accuarcy = 10^-5
    double c = rand_real("(%d,%d]",1,2); // equal to rand_real(1.1,2.1), accuarcy = 10^-1
    double d = rand_real("(10.3e-5,2E-2)"); // equal to rand_real(0.000104,0.02), accuarcy = 10^-6
    cout<<a<<" "<<b<<" "<<c<<" "<<d<<endl;
    return 0;
}
/*
Output:
1.30607 1.32833 1.29294 0.0186083
*/
```





