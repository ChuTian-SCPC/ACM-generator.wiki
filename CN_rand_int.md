### 使用方法

函数接口为：

```cpp
T rand_int(T n)

T rand_int(T from, T to)
```

`T`为模板类，用于推断传入参数是否是整型。

用法等同于`rnd.next()`传入的参数为整型变量。

**额外内容：**

提供了函数接口:

```cpp
long long rand_int(T from, U to)
```

可以在传入的整型类型不一致的时候使用该函数。

**注意**：输入的参数大小不能超过`long long`的范围。

### 示例：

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


