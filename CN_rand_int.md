## 使用方法

### 和Testlib相同的函数接口

```cpp
T rand_int(T n)

T rand_int(T from, T to)
```

`T`为模板类，用于推断传入参数是否是整型。

用法等同于`rnd.next()`传入的参数为整型变量。

### 额外的函数接口

#### long long rand_int(T from, U to)

可以在传入的整型类型不一致的时候使用该函数。

**注意**：输入的参数大小不能超过`long long`的范围。

**示例**

```cpp
#include<bits/stdc++.h>
#include"generator.h"

using namespace std;
using namespace generator::all;

int main(int argc,char * argv[])
{
    registerGen(argc,argv,1);
    long long a = 10;
    auto x = rand_int(3,a);
    cout<<x<<endl;
    return 0;
}

/*
Output:
4
*/

```
#### long long rand_int(const char*,...)

可以传入一个范围区间格式化。

区间由括号和逗号组成，表示随机的左右边界，并且支持格式化形式。

```cpp
#include<bits/stdc++.h>
#include"generator.h"

using namespace std;
using namespace generator::all;

int main(int argc,char * argv[])
{
    registerGen(argc,argv,1);
    long long x=rand_int("[-7,3]");
    long long y=rand_int("[-3,%d]",5+4);
    cout<<x<<" "<<y<<endl;
    return 0;
}

/*
Output:
-6 3
*/
```

#### 随机奇偶数
函数分别为
```cpp
long long rand_odd(T n)
long long rand_odd(T from, U to)
long long rand_odd(const char* format,...)

long long rand_even(T n)
long long rand_even(T from, U to)
long long rand_even(const char* format,...)
```

用法与上面的`rand_int`类似。

如果传入一个参数，`rand_odd`左边界默认为 $1$ ,`rand_even`左边界默认为 $0$ 。

