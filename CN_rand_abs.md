## 使用方法

### 额外的函数接口

#### double rand_abs()

返回 $(-1,1)$ 之间的一个浮点数。

#### auto rand_abs(T n) -> decltype(n)

返回 $(-n,n)$ 之间的一个数，返回类型由传入的参数 $n$ 的类型推导。

#### double rand_abs(T from, U to)

返回 $(-from,-to] \cup [from,to)$ 之间的一个浮点数。

#### long long rand_abs(T from, T to)

返回 $[-from,-to] \cup [from,to]$ 之间的一个整数。

由于负数的存在，返回值为```long long```，注意输入参数的范围。

#### double rand_abs(const char* format,...)

返回一个浮点数，范围是格式化的范围和它的相反数。




