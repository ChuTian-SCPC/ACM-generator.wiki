## 如何使用

**注意**：对拍需要使用到```python```命令，且目前只支持Window系统。

### 测评说明

测评的结果会全部放在工作目录下的`cmp`文件夹，每个对拍程序会根据程序名生成相应的文件夹存放输出，以及log文件。

对拍会因为本地机器的效率而波动。python也有可能会使速度变慢，所以运行时间并不一定会准确。

所以采取措施措施：

真实运行时间是时间限制的 $2$ 倍。在时间限制的 $1.5$ 倍内会被checker检查是否正确。

测评结果为：

AC 答案正确

WA 答案错误

TLE 超时 $1.5$ 倍以上

TLE(AC) 超时 $1.5$ 倍之内，并且答案正确

TLE(WA) 超时 $1.5$ 倍之内，并且答案错误

ERROR 程序运行错误

**注意**：

由于写的不行，出现`ERROR`可能要多试几次，并报告给开发者。

### 默认checker

默认的checker是枚举类`enum Checker`。

```cpp
lcmp // checker/lcmp.exe
yesno // checker/yesno.exe
rcmp4 // checker/rcmp4.exe
rcmp6 // checker/rcmp6.exe
rcmp9 // checker/rcmp9.exe
wcmp // checker/wcmp.exe
```

### 使用默认checker对拍

函数接口为：`void compare(int start,int end,int time_limit,Checker checker,Args ... args)`。

表示的含义：对 $start$ 和 $end$ 的样例测试，时间限制为 $time\textunderscore limit(ms)$ ,使用的判题器为 $checker$。对拍的程序路径为 $args$，可以对**多个**程序同时对拍。

### 使用自定义checker对拍

函数接口为：`void compare(int start,int end,int time_limit,std::string checker,Args ... args)`。

表示的含义：对 $start$ 和 $end$ 的样例测试，时间限制为 $time\textunderscore limit(ms)$ ,使用的判题器的路径为 $checker$。对拍的程序路径为 $args$，可以对**多个**程序同时对拍。

### Todo

- [ ] 支持Linux

- [ ] 不采用额外的python代码