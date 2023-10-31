### 增量添加

函数`make_inputs`和`make_inputs_exe`以及`make_ouputs`和`make_outputs_exe`都是覆盖式更新。

现在提供函数满足增量添加，可以不用再去计算编号具体是几到几了，只要指定生成输入样例的个数即可。

#### fill_inputs(__num,__Func,...)

检测`testcases`文件夹，从编号 $1$ 开始向后检测，如果不存在相关编号的输入文件(.in)，就用 $\textunderscore\textunderscore Func$ 函数生成，一共生成 $\textunderscore\textunderscore num$ 个输入文件。

比如文件夹中已有的输入文件是`2.in`,`4.in`。对于 $\textunderscore\textunderscore num = 3$ ，就会生成`1.in`,`3.in`,`5.in`。

同样的，它和`make_inputs`一样可以传入参数。

#### fill_inputs_exe(int sum,const char* format = "",...)

同样的，它和`make_inputs_exe`类似，只不过它是增量添加。

#### fill_outputs(__Func)

检测`testcases`文件夹中所有的输入文件是否有对应的输出文件，如果没有则调用 $\textunderscore\textunderscore Func$ 函数生成。

#### fill_outputs_exe()

同样的，它和`make_outputs_exe`类似，只不过它是生成文件夹中没有的输出文件。
