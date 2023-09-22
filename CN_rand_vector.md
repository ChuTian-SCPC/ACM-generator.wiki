## 使用方法

### 额外的函数接口

#### std::vector<T> rand_vector(int size,std::function<T()> func)

返回一个长度为 $n$ ,类型为`T`的数组，通过```std::function<T()>```决定它生成的方法。

#### std::vector<T> rand_vector(int from,int to,std::function<T()> func)

返回一个长度在 $[from,to]$ 之间,类型为`T`的数组，通过```std::function<T()>```决定它生成的方法。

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


