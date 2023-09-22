## 使用方法

### 额外的函数接口

#### key_type rand_prob(const Con& map)

传入一个```map```或者```unordered_map```，返回类型为键值```key```的类型。

键值对```[key:value]```表示键值```key```的权重为```value```,```value```为非负整数。

权重的含义是指随机到的概率是权重/总权重。

比如有:

```cpp
map<int,int> m;
m[1] = 2;
m[2] = 1;
m[3] = 3;
```
表示随机到 $1$ 的概率是 $\cfrac{2}{6}$ ;随机到 $2$ 的概率是 $\cfrac{1}{6}$ ;随机到 $3$ 的概率是 $\cfrac{3}{6}$。

**注意**：该函数的复杂度为 $O(size())$。

**示例**

```cpp
#include<bits/stdc++.h>
#include"generator.h"

using namespace std;
using namespace generator::all;

int main(int argc,char * argv[])
{
    registerGen(argc,argv,1);
    map<int,int> m;
    m[1] = 2;
    m[2] = 1;
    m[3] = 3;
    int cnt[4] = {0};
    for(int i=1;i<=600000;i++)
    {
        int x = rand_prob(m);
        cnt[x]++;
    }
    for(int i=1;i<=3;i++)
        cout<<i<<":"<<cnt[i]<<endl;
    return 0;
}
/*
Output:
1:200365
2:100026
3:299609
*/

```


