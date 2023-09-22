## 使用方法

### 和Testlib相同的函数接口

```cpp
char rand_char(const char* format,...)
```

等同于```rnd.next()```传入一个正则表达式。

稍微有些不同的是，即便你传入的表达式生成的字符串长度超过 $1$ ，也**只会**返回第一个字符。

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

#### char rand_char(CharType type = LowerLetter)

返回一个字符，使用内置的字符类型，不传入参数则默认为 $26$ 个小写字母。

**示例**

```cpp
#include<bits/stdc++.h>
#include"generator.h"

using namespace std;
using namespace generator::all;

int main(int argc,char * argv[])
{
    registerGen(argc,argv,1);
    char a = rand_char(); // equal to rand_char(LowerLetter)
    char b = rand_char(Number);
    cout<<a<<" "<<b<<endl;
    return 0;
}
/*
Output:
m 9
*/

```


