# Testlib 官方文档

[Testlib-Codeforces](https://codeforces.com/testlib)

[Testlib-Github](https://github.com/MikeMirzayanov/testlib)

# Testlib 民间使用文档

[Testlib-OIWiki](https://oi-wiki.org/tools/testlib)

# 个人使用文档

[个人使用文档](http://scpc.fun/discussion-detail/254)

**以下摘自个人使用文档**

## 为什么要用testlib.h写generator

要理解为什么用testlib.h，就需要知道什么是一个好的数据生成器。来看一下testlib.h对于好的generator的定义（翻译自OIWIKI）：一个好的 generator 应该满足这一点： **在任何环境下对于相同输入它给出相同输出** 。

当然可能又有人会问为什么，我试着简单解释一下。

**首先**，对于```rand()```函数来说，其能够随机到的最大值取决于```RAND_MAX```，这个值在不同的编译器和系统上可能会有所不同。所以，这个值是一个不确定的值。它可能会导致数据随机的范围远小于你题目所设定的范围，而这就可能让各种各样奇怪的解法莽过去。

最简单的一个例子，对于有些情况下，```RAND_MAX = 32767```。那么如果你的数据范围是 $1\sim 10^9$ ,那么你随机出来的数据就会放过 $O(n)$ 的做法，那这样的数据显然是不能够作为题目数据的！

当然，你要是认为可以随机出两个数据乘一下以达到上限，那么你可以试一下将两个整数相乘看他们的结果分布。你会发现这样的做法错误在于数据是不均衡的。

因此，```rand()```在generator中是**绝对**不应该被使用的！

那么可能有人会选择```mt19937```或者```uniform_int_distribution```。这两者不再有范围不够的问题，但是它的问题就是在于```testlib.h```本身所说的：在任何环境下对于任何的输入，它的输出**不一定**相同。抛开各种环境，一般人数据的时候都会采用时间戳做种子以保证每次随机的值都不会相同。

这样会带来的问题就是，如果发现错误，那么很难再重现。对于一个很小概率会出现的错误，如果你用上述的随机生成器对拍，一旦你对错误没有保存，那么就很难去复现。或者从另一个角度说，如果你希望将一些错误的样例给别人，而这些错误的样例又很大，为什么你要选择给一个很大的文件而不是一段generator的代码和几个参数呢？

一个好的generator对于重现错误，协作出题有着很好的帮助。更不用提它还提供了许多有用的函数，以帮助更快的出数据。

当然，有人要是觉得自己可以把```mt19937```或者```uniform_int_distribution```封装一遍，那么为什么不用更加方便快捷的```testlib.h```呢？

## 常用函数

对于```testlib.h```我只使用过一些功能，我将尽可能的将我所知道的写下来。你们还可以去探索更多的用法。

我将从常用到不常用（我认为的）依次讲解函数。

### rnd.next

```rnd.next()```应该是最常用的函数了。

当然由于其相关内容比较多，则将他分成三个部分讲：整型（Integer），浮点型（Real），字符串（String）。

其中整型包括了int,long long等等有符号无符号的整数，浮点型包括了float，double之类的浮点数。

#### 整型（Integer）

整型相关的有两个主要的函数：

```cpp
rnd.next(n) //随机返回[0,n-1]中的整数
rnd.next(from,to) //随机返回一个[from,to]中的整数
```

所以，你如果想要得到一个 $0\sim 9$ 之间的整数，你之前的做法是：

```cpp
#include<bits/stdc++.h>
using namespace std;
int main()
{
	srand(time(0));
	int x = rand()%10;
	cout<<x<<endl;
	return 0;
}
```

**而现在，应该使用：**

```cpp
#include"testlib.h"
using namespace std;
int main(int argc,char *argv[])
{
	registerGen(argc, argv, 1);
	int x = rnd.next(10);
	cout<<x<<endl;
	return 0;
}
```

这样看起来两者似乎是差不多的（从代码复杂性上），但是我们再看第二个函数。

比如我要一个 $-5 \sim 9$ 的随机值，你之前的做法是：

```cpp
#include<bits/stdc++.h>
using namespace std;
int main()
{
	srand(time(0));
	int x = rand()%(9-(-5)+1)+(-5);
	cout<<x<<endl;
	return 0;
}
```

虽然通过```rand()%(b-a+1)+a```能够获得一个 $[a,b]$ 之间的随机数，但是这样看起来是不是很容易手一抖出错？

如果我现在需要你给我许多个随机数 $x,y,z,\cdots$ ，而他们随机的范围均不相同。那么你是不是会考虑将```rand()%(b-a+1)+a```封装一下成为一个函数```rand_int()```了？

那这为什么不直接调用```rnd.next()```呢？你不仅不需要考虑内部怎么实现，并且也不用考虑异常处理，相比于自己再造一个不那么好用的轮子（我相信大部分人没有能力写的比```testlib.h```好），为什么不用一下已有的且被广泛地使用的轮子呢？

所以，你**应该**使用：

```cpp
#include"testlib.h"
using namespace std;
int main(int argc,char *argv[])
{
	registerGen(argc, argv, 1);
	int x = rnd.next(-5,9);
	cout<<x<<endl;
	return 0;
}
```

#### 浮点型（Real）

浮点型相关的有三个主要函数：

```cpp
rnd.next() //随机返回一个[0,1)中的浮点数
rnd.next(n) //随机返回[0,n)中的浮点数
rnd.next(from,to) //随机返回一个[from,to)中的浮点数
```

值得一提的是，```testlib.h```似乎并没有提供```float```类型的接口。我觉得这表示对于出题人而言，在出浮点数相关的数据时，应该尽可能地使用```double```，以得到较高的精度。

需要注意的是，函数传入的参数应该**确保是浮点型**的。

那么，这些函数的返回值都是左闭右开的，如果我想要得到一个左开右闭的值怎么办呢？

我使用的方法是加上一个等于所给位数限制的误差，比如我现在需要一个随机的浮点数范围是 $(0,1]$ ，并且输出的时候小数点后不超过 $6$ 位。那么我的代码是：

```cpp
#include"testlib.h"
using namespace std;
int main(int argc,char *argv[])
{
	registerGen(argc, argv, 1);
	double eps = 1e-6;
	double x = rnd.next(0.0+eps,1.0+eps);
	cout<<x<<endl;
	return 0;
}
```

#### 字符型（String）

这里只有一个函数，但是却有很多用法：

```cpp
rnd.next(str) // 根据极简正则表达式str生成数据
```

对于正则表达式的一些用法不在这里赘述，我讲一些我以前常用的用法。

##### 生成一个小写字母

```cpp
#include"testlib.h"
using namespace std;
int main(int argc,char *argv[])
{
	registerGen(argc, argv, 1);
	string c = rnd.next("[a-z]");
	cout<<c<<endl;
	return 0;
}
```

在```testlib.h```中我并没有找到```rnd.next()```有提供```char```的返回值的接口。

##### 生成几个字符串中随机一个

比如经典的Alice和Bob，我想随机生成一个。

```cpp
#include"testlib.h"
using namespace std;
int main(int argc,char *argv[])
{
	registerGen(argc, argv, 1);
	string s = rnd.next("Alice|Bob");
	cout<<s<<endl;	
	return 0;
}
```

##### 生成一个大整数

在一些题目中可能会需要生成一些大整数，比如生成一个 $0\le n\le 10^{100}$ 的整数。

```cpp
#include"testlib.h"
using namespace std;
int main(int argc,char *argv[])
{
	registerGen(argc, argv, 1);
	string s = rnd.next("0|10{100}|[1-9][0-9]{1,99}");
	cout<<s<<endl;	
	return 0;
}
```

这个正则表达式表示：等概率匹配三个中的任意一个，第一个是 $0$ ；第二个是一个 $1$ 后面有 $100$ 个 $0$ ；第三个表示匹配 $[1, 10^{100})$ 中的所有数字。

但是由于这三个是等概率的，所以出的数据会遇到比较多的 $0$ 和 $10^{100}$ ，这样的情况似乎并不好，以下是我提供的一些折中的方案：

1、增大第三种情况的概率，在下面的代码中有 $\cfrac{100}{102}$ 的概率匹配到第三种情况（当然可以根据需要再加减）：

```cpp
#include"testlib.h"
using namespace std;
int main(int argc,char *argv[])
{
	registerGen(argc, argv, 1);
	string pattern = "0|10{100}";
	for(int i=1;i<=100;i++)
		pattern += "|[1-9][0-9]{1,99}";
	string s = rnd.next(pattern);
	cout<<s<<endl;	
	return 0;
}
```

2、对于 $0$ 和 $10^{100}$ 的情况特殊考虑。

由于正好 $0$ 和 $10^{100}$ 是上下边界，所以可以在一个generator中只考虑出 $[1, 10^{100})$ 中的数字，再来一个generator考虑 $0$ 和 $10^{100}$ 这样的特殊情况。

##### 生成一个随机长度的字符串

生成一个随机长度的字符串很简单，比如我需要生成一个长度为 $[1,10]$ 的只包含大小写字母的字符串：

```cpp
#include"testlib.h"
using namespace std;
int main(int argc,char *argv[])
{
	registerGen(argc, argv, 1);
	string s = rnd.next("[a-zA-Z]{1,10}");
	cout<<s<<endl;
	return 0;
}
```

现在我有一个需求，生成 $10$ 个字符串，第 $i$ 个字符串的长度为 $[i,i+10]$ ，你会怎么做？

```cpp
#include"testlib.h"
using namespace std;
int main(int argc,char *argv[])
{
	registerGen(argc, argv, 1);
	for(int i=1;i<=10;i++)
	{
		string pattern = "[a-zA-Z]{"+to_string(i)+","+to_string(i+10)+"}";
		string s = rnd.next(pattern);
		cout<<s<<endl;	
	}
	return 0;
}
```

这样吗？不，不，不！这样写可太废功夫了，而且你还需要考虑```to_string()```后你会不会少写一个符号什么的。

事实上，```rnd.next()```中也支持类似于```printf()```的传参 。所以，这样写更加优雅：

```cpp
#include"testlib.h"
using namespace std;
int main(int argc,char *argv[])
{
	registerGen(argc, argv, 1);
	for(int i=1;i<=10;i++)
	{
		string s = rnd.next("[a-zA-Z]{%d,%d}",i,i+10);
		cout<<s<<endl;	
	}
	return 0;
}
```

### rnd.any

这个函数返回的是容器中的一个随机值，但是要求是这个容器**必须有```begin```和```end```**。

```cpp
rnd.next(Container) // 返回这个容器中随机一个值
rnd.next(beginIter,endIter) // 返回这两个Iter之间随机一个值
```

所以，对于如果想要返回```vector```中的任意一个值，可以：

```cpp
#include"testlib.h"
using namespace std;
int main(int argc,char *argv[])
{
	registerGen(argc, argv, 1);
	vector<int> v={1,2,3};
	int x = rnd.any(v);
	cout<<x<<endl;	
	return 0;
}
```

当然，如果要求返回```vector```中除了第一个元素之外的任意一个元素，则：

```cpp
#include"testlib.h"
using namespace std;
int main(int argc,char *argv[])
{
	registerGen(argc, argv, 1);
	vector<int> v={1,2,3};
	int x = rnd.any(v.begin()+1,v.end());
	cout<<x<<endl;	
	return 0;
}
```

### println

这是我最新发现的一个函数，但是异常好用，它可以方便地输出一个容器。

```cpp
#include"testlib.h"
using namespace std;
int main(int argc,char *argv[])
{
	registerGen(argc, argv, 1);
	set<int> s = {3,2,1};
	vector<int> v = {1,2,3};
	println(s);
	println(v.begin()+1,v.end());
	return 0;
}
/*
output:
1 2 3
2 3
*/
```

当然它也可以输出若干个变量，比如：

```cpp
#include"testlib.h"
using namespace std;
int main(int argc,char *argv[])
{
	registerGen(argc, argv, 1);
	int a = 10;
	double b = 1.234;
	char c = 'z';
	string d = "scpc";
	println(a,b,c,d);
	return 0;
}
/*
output:
10 1.234 z scpc
*/
```

不过注意的是，一行输出的变量**不能超过 $7$ 个**，即它的传参不能超过 $7$ 个。

还有注意的是，它内部调用的是```std::cout```，所以没有什么格式化的选项。

所以输出一般的变量还是可以直接采用```cout```或```printf```的。

在官方文档中还提到，用```testlib.h```和```std::cout```的时候最好**不要**关闭同步流，对于大数据的读写可以用```printf```。

### shuffle

打乱一个序列的顺序。

这个函数取代了```random_shuffle```。

```cpp
#include"testlib.h"
using namespace std;
int main(int argc,char *argv[])
{
	registerGen(argc, argv, 1);
	vector<int> v = {1,2,3,4,5};
	shuffle(v.begin(),v.end());
	println(v);
	return 0;
}
```

### rnd.perm

现在我想要得到一个长度为 $10$ ，从 $1$ 开始的排列，你不会这样写吧？

```cpp
#include"testlib.h"
using namespace std;
int main(int argc,char *argv[]) 
{
	registerGen(argc, argv, 1);
	vector<int> v;
	for(int i=1; i<=10; i++)
		v.push_back(i);
	shuffle(v.begin(),v.end());
	println(v);
	return 0;
}
```

```testlib.h```也提供了这样的函数：

```cpp
rnd.perm(n) // 生成一个长度为n，从0开始的排列
rnd.perm(n,from) // 生成一个长度为n，从from开始的排列
```

那么就可以这么写了：

```cpp
#include"testlib.h"
using namespace std;
int main(int argc,char *argv[]) 
{
	registerGen(argc, argv, 1);
	vector<int> v = rnd.perm(10,1); 
	println(v);
	return 0;
}
```

### rnd.distinct

我现在想要一个长度为 $10$ ，范围在 $[1,20]$ 之间的值各不相同的数组，你会怎么实现？

```testlib.h```提供了以下函数：

```cpp
rnd.distinct(n,from,to) // 返回一个长度为n，范围在[from,to]之间值各不相同的数组(vector)
rnd.distinst(n,to) // 返回一个长度为n，范围在[0,to)之间值各不相同的数组(vector)
```

所以你可以使用：

```cpp
#include"testlib.h"
using namespace std;
int main(int argc,char *argv[]) 
{
	registerGen(argc, argv, 1);
	vector<int> v = rnd.distinct(10,1,20); 
	println(v);
	return 0;
}
```

### rnd.partition

这个函数有两个接口：

```cpp
rnd.partition(n,sum,min) // 返回一个长度为n的数组(vector)，里面元素和为sum,且均大于等于min
rnd.partition(n,sum) // 返回一个长度为n的数组(vector)，里面元素和为sum,且均为整数
```

这可以有什么用呢？

比如我题目要求 $T(1\le T\le 10)$ 组数据，每组数据有一个正整数 $n(2\le n\le 10)$ ，且保证 $\sum n\le 10$ 。那么就可以这样写：

```cpp
#include"testlib.h"
using namespace std;
int main(int argc,char *argv[]) 
{
	registerGen(argc, argv, 1);
	int T = rnd.next(1,10);
	vector<int> v = rnd.partition(T,10,2); 
	println(v);
	return 0;
}
```

结合上面，我现在提出一个要求：

有 $T(1\le T\le 10)$ 组数据，每组数据第一行有一个正整数 $n(2\le n\le 10)$ ，且保证 $\sum n\le 10$ 。第二行有一个长度为 $n$ 的字符串 $s$ ，字符串只包含小写字母。

那么就可以这么写了：

```cpp
#include"testlib.h"
using namespace std;
int main(int argc,char *argv[]) 
{
	registerGen(argc, argv, 1);
	int T = rnd.next(1,10);
	vector<int> v = rnd.partition(T,10,2); 
	cout<<T<<endl;
	for(auto n:v){
		string s = rnd.next("[a-z]{%d}",n);
		cout<<n<<endl;
		cout<<s<<endl;
	}
	return 0;
}
```

### rnd.wnext

这个函数使用的方式和```rnd.next```类似，不过它最后多了一个参数```t```。

如果 $t=0$ ，那么它等价于```rnd.next```。

如果 $t>0$ ，那么它是```rnd.next```执行 $t$ 次，并取最大值。

如果 $t<0$ ，那么它是```rnd.next```执行 $|t|$ 次，并取最小值。

## 命令行生成多组数据

当你编写好代码之后，你不断的运行，会发现它随机的结果永远相同。

比如以下代码：

```cpp
#include"testlib.h"
using namespace std;
int main(int argc,char *argv[]) 
{
	registerGen(argc, argv, 1);
	int a = rnd.next(1,100),b = rnd.next(1,100);
	cout<<a<<" "<<b<<endl;
	return 0;
}
```

你永远都会得到结果：

```
22 75
```

这实际上是因为它的随机种子都相同，而要想要结果不同，则需要传入不同的命令行参数。

可以编写一个脚本去做这件事，现在提供一个示范（Windows命令行）：

```
 @echo off  
 set a=0
 :loop  
    set /a a=%a%+1
    data.exe %a% >%a%.in
    echo %a%
    ping -n 2 127.0.0.1>nul
 if %a% == 10 goto NEXT
goto loop  
 :NEXT
pause  
```

这样你就可以发现你每次运行得到的随机值就不相同了。

当然作为脚本语言来说，python是相对简单的，这里提供一个简单的python脚本：

```py
import subprocess

path = "./data.exe"
for i in range(1,11):
    with open(f'./{i}.in',"w") as file:
        subprocess.run([path , str(i)],stdout = file, check=True)
        print(i)
```

## 传入参数

```testlib.h```允许你用传入参数的值。

现在我有一个需求，要求随机两个值 $n,m$ ，要求是 $n,m$ 为 $10$ 或者 $20$ 。

这样就存在 $4$ 中组合，如果我们想要通过 $4$ 个输入就把所有情况囊括，可以这么做：

```cpp
#include"testlib.h"
using namespace std;
int main(int argc,char *argv[]) 
{
	registerGen(argc, argv, 1);
	int n = opt<int>(1);
	int m = opt<int>(2);
	cout<<n<<" "<<m<<endl;
	return 0;
}
```

其中```opt<int>(1)```表示命令行第一个参数传递给 $n$ ， $m$ 同理。

就可以通过命令行```data 10 20 > 1.in```将 $n$ 赋予 $10$ ， $m$ 赋予 $20$ 了。

但是这样与命令行传参的顺序有关，还可以用：

```cpp
#include"testlib.h"
using namespace std;
int main(int argc,char *argv[]) 
{
	registerGen(argc, argv, 1);
	int n = opt<int>("n");
	int m = opt<int>("m");
	cout<<n<<" "<<m<<endl;
	return 0;
}
```

这样的命名方案可以以下面几种方式传参（摘自OIWIKI）：

- `--key=value` 或 `-key=value` ；
- `--key value` 或 `-key value` ——如果 `value` 不是新参数的开头（不以连字符 `-` 开头或一个/两个连字符后没有跟随字母）；
- `--k12345` 或 `-k12345` ——如果 key `k` 是一个字母，且后面是一个数字；
- `-prop` 或 `--prop` ——启用 bool 属性。

它还可以给默认参数，如果不给的话，那么在命令行就必须要传入参数：

```cpp
#include"testlib.h"
using namespace std;
int main(int argc,char *argv[]) 
{
	registerGen(argc, argv, 1);
	int n = opt<int>("n",10);
	int m = opt<int>("m",10);
	cout<<n<<" "<<m<<endl;
	return 0;
}
```
这个表示如果 $n$ 没有输入参数的话，那么 $n=10$ ， $m$ 也是同理。
