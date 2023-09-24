## 如何使用

### 自定义数据生成文件

代码中的数据生成文件名是```data_path```，调用成员函数```change_path(std::string)```或者```change_path(const char*)```可以修改文件的文件路径。

**示例**

对于同样的A+B问题，但是数据生成程序的名称是```gen.exe```（在当前路径下）。

```cpp
#include<bits/stdc++.h>
#include"generator.h"

using namespace std;
using namespace generator::all;

int main()
{
    init_gen();
    data_path.change_path("./gen.exe");
    make_inputs_exe(1,1);
    make_inputs_exe(2,2,"-a=%s -b=%d",to_string(36).c_str(),123);
    return 0;
}
/*
1.in 1 2
2.in 36 123
*/
```
**注意**：这里使用的是相对路径，需要注意使用时的目录。

### 自定义标准输出文件

代码中的标准文件名是```std_path```，调用成员函数```change_path(std::string)```或者```change_path(const char*)```可以修改文件的文件路径。

**示例**

对于同样的A+B问题，但是标准输出程序的名称是```sol.exe```（在当前路径下）。

```cpp
#include<bits/stdc++.h>
#include"generator.h"

using namespace std;
using namespace generator::all;

int main()
{
    init_gen();
    std_path.change_path("./sol.exe");
    make_outputs_exe(1,2);
    return 0;
}
/*
1.in 3
2.in 159
*/
```

**注意**：这里使用的是相对路径，需要注意使用时的目录。

