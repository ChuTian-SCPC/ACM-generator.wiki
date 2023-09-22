## 使用方法

### 和Testlib相同的函数接口

```cpp
std::vector<T> rand_sum(int size,T sum)

std::vector<T> rand_sum(int size,T sum,T min_part)
```

用法等同于```rnd.partition()```。

第一个是返回一个长度为 $size$ 的数组，总和为 $sum$, 且数组中元素均为正整数。

第二个是返回一个长度为 $size$ 的数组，总和为 $sum$, 且数组中元素均不小于 $min\textunderscore part$。

### 额外的函数接口

#### std::vector<T> rand_vector(int size,std::function<T()> func)

返回一个长度为 $n$ ,类型为`T`的数组，通过```std::function<T()>```决定它生成的方法。

#### std::vector<T> rand_vector(int from,int to,std::function<T()> func)

返回一个长度在 $[from,to]$ 之间,类型为`T`的数组，通过```std::function<T()>```决定它生成的方法。

**存在问题**：这样的方式可能不太灵活，但并未想到更好的方案。

**示例**

```cpp
#include<bits/stdc++.h>
#include"generator.h"

using namespace std;
using namespace generator::all;

struct edge{
    int u,v;
    double w;
};

int main(int argc,char * argv[])
{
    registerGen(argc,argv,1);
    auto a = rand_vector<int>(5,[](){return rand_int(3,7);});

    auto gen_edge = []() -> edge{
        int u = rand_int(1,10);
        int v = rand_int(1,10);
        double w = rand_real(2.0,5.0);
        return {u,v,w};
    };
    auto b = rand_vector<edge>(5,10,gen_edge);
    println(a);
    cout<<b.size()<<endl;
    for(auto e:b){
        cout<<e.u<<" "<<e.v<<" "<<e.w<<endl;
    }
    return 0;
}
/*
Output:
4 7 3 7 4
7
7 9 2.29919
2 5 3.3492
2 4 2.97621
6 2 4.15186
8 7 3.91622
9 8 4.16842
9 6 2.55654
*/

```

#### std::vector<T> rand_sum(int size,T sum,T from,T to)

返回一个长度为 $size$ 的数组，总和为 $sum$, 且数组中元素均在范围 $[from,to]$ 之内。

**存在问题**: 

由于不是等概率随机的，所以生成的数列在很多情况（ $size$ 较大， $ sum $  在 $[from\times size,to \times size]$ 中间）下**非常不均匀**！

实例中的`b`数组就存在**非常不均匀**的现象！

**示例**

```cpp
#include<bits/stdc++.h>
#include"../generator.h"

using namespace std;
using namespace generator::all;


int main(int argc,char * argv[])
{
    registerGen(argc,argv,1);
    auto a = rand_sum(5,15,1,4);
    auto b = rand_sum(10,100,2,50);
    println(a);
    println(b);
    return 0;
}
/*
Output:
2 3 4 2 4
8 39 36 2 3 2 2 2 4 2
*/
```

