## 使用方法

### 内置类型

字符以及字符串的生成包括了一些常用的内置类型```enum CharType```。

类型包括：

```cpp
LowerLetter // 26个小写字母
UpperLetter // 26个大写字母
Letter // 26个大小写字母
Number // 数字0~9
LetterNumber // 26个大小写字母和数字0~9
ZeroOne // 数字0和1
```

### 额外的函数接口

#### std::string rand_string(int n,CharType type = LowerLetter)

返回一个长度为 $n$ 的字符串，使用内置的字符类型，不传入参数则默认为 $26$ 个小写字母。

#### std::string rand_string(int from,int to,CharType type = LowerLetter)

返回一个长度在 $[from,to]$ 之间的字符串，使用内置的字符类型，不传入参数则默认为 $26$ 个小写字母。

#### std::string rand_string(int n,const char* format,...)

返回一个长度为 $n$ 的字符串，使用传入的正则表达式。

#### std::string rand_string(int from,int to,const char* format,...)

返回一个长度在 $[from,to]$ 之间的字符串，使用传入的正则表达式。

**示例**

```cpp
#include<bits/stdc++.h>
#include"generator.h"

using namespace std;
using namespace generator::all;

int main(int argc,char * argv[])
{
    registerGen(argc,argv,1);
    string a = rand_string(5,ZeroOne); // equal to rand.next("[01]{5,5}");
    string b = rand_string(3,7,"[%cbd]",'a'); // equal to rand.next("[abd]{3,7}");
    cout<<a<<" "<<b<<endl;
    return 0;
}
/*
Output:
10101 bdadad
*/

```


