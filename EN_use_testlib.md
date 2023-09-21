**All text translated by ChatGPT**

# Testlib Official Documentation

- [Testlib-Codeforces](https://codeforces.com/testlib)
- [Testlib-Github](https://github.com/MikeMirzayanov/testlib)

# Testlib Community Usage Documentation

- [Testlib-OIWiki](https://oi-wiki.org/tools/testlib)

# Personal Usage Documentation

- [Personal Usage Documentation](http://scpc.fun/discussion-detail/254)

**The following is from the personal usage documentation**

## Why Use testlib.h for Writing Generators?

To understand why to use testlib.h, you need to know what makes a good data generator. Let's take a look at testlib.h's definition of a good generator (translated from OIWIKI): A good generator should satisfy this point: **It should produce the same output for the same input in any environment**.

Of course, someone might ask why. Let me explain briefly.

**First**, for the `rand()` function, the maximum value it can randomize depends on `RAND_MAX`, which can vary on different compilers and systems. So, this value is uncertain. It might lead to a random data range much smaller than the range you set for your problem, which can allow all sorts of strange solutions to pass.

The simplest example: in some cases, `RAND_MAX = 32767`. So, if your data range is $1\sim 10^9$, the data you randomize will allow $O(n)$ solutions to pass, which is clearly unacceptable as problem data!

Of course, you might think you can randomize two numbers and multiply them to reach the upper limit. But if you examine the distribution of the results of multiplying two integers, you'll find that this approach is flawed because the data is unbalanced.

Therefore, `rand()` should **never** be used in a generator!

Some may choose `mt19937` or `uniform_int_distribution`. These two do not have the issue of an insufficient range, but the problem lies in what `testlib.h` itself states: its output may not necessarily be the same for any input in any environment. Aside from various environments, when most people generate data, they use timestamps as seeds to ensure that the random values are not the same every time.

The problem with this approach is that if you encounter an error, it becomes difficult to reproduce. For a very low probability error, if you use the above random generator to check, once you haven't saved the error, it becomes challenging to reproduce it. Or, from another perspective, if you want to share some erroneous examples with others, and these erroneous examples are large, why would you choose to share a large file rather than a piece of generator code and a few parameters?

A good generator is very helpful for reproducing errors and collaborating on problem creation. Not to mention that it also provides many useful functions to help generate data more quickly.

Of course, if you think you can encapsulate `mt19937` or `uniform_int_distribution`, why not use the more convenient `testlib.h`?

## Common Functions

For `testlib.h`, I have only used a few functions, and I will try to list what I know. You can explore more usages on your own.

I will explain the functions from commonly used to less commonly used (in my opinion).

### rnd.next

`rnd.next()` should be the most commonly used function.

Since there is quite a bit of related content, I will divide it into three parts: Integer, Real, and String.

The Integer part includes signed and unsigned integers like int and long long, while the Real part includes floating-point numbers like float and double.

#### Integer

There are two main functions related to integers:

```cpp
rnd.next(n) //Randomly returns an integer in the range [0, n-1]
rnd.next(from,to) //Randomly returns an integer in the range [from, to]
```

So, if you want to obtain an integer between $0$ and $9$, your previous approach was:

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
**However, now you should use:**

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

It may seem that the two approaches are similar in terms of code complexity, but let's look at the second function.

For example, if you want a random value in the range $-5$ to $9$, your previous approach was:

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

Although you can use rand() % (b - a + 1) + a to get a random number in the range $[a, b]$, doesn't it seem easy to make a mistake with a shaky hand?

If I now ask you to generate many random numbers $x, y, z,$ etc., and their random ranges are all different. Would you consider encapsulating rand() % (b - a + 1) + a into a function rand_int()?

Then why not directly call rnd.next()? You not only don't need to consider how it is implemented internally, but also don't need to think about error handling. Compared to reinventing a wheel that may not be as good as testlib.h (I believe most people don't have the ability to write a better one), why not try an existing and widely used wheel?

So, you should use:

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

#### Real

There are three main functions related to floating-point numbers:

```cpp
rnd.next() //Randomly returns a floating-point number in the range [0, 1)
rnd.next(n) //Randomly returns a floating-point number in the range [0, n)
rnd.next(from,to) //Randomly returns a floating-point number in the range [from, to)
```

It's worth noting that testlib.h does not seem to provide an interface for float types. I believe this implies that for problem setters, when generating floating-point data, you should use double to achieve higher precision.

It should be noted that the function parameters should be ensured to be of floating-point type.

Now, all these functions return values that are left-closed and right-open. What if I want a left-open and right-closed value?

My method is to add an error equal to the number of digits you specify as a limit, for example, if I need a random floating-point number range $(0, 1]$ and do not exceed $6$ decimal places when outputting. My code would be:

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

#### string

Here is only one function, but it has multiple uses:

```cpp
rnd.next(str) // Generate data based on a minimal regular expression str
```


I won't go into the details of some regular expression usages here. Instead, I'll describe some of the common usages I've used before.

##### Generate a lowercase letter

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


In testlib.h, I couldn't find a char return value interface for rnd.next().

##### Generating One from a Few Strings

For instance, with classic names like Alice and Bob, I want to randomly generate one.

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

##### Generating a large integer

In some problems, you may need to generate large integers, for example, generating an integer where $0\leq n\leq 10^{100}$.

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

This regular expression represents: equally likely matching one of three options - the first one is $0$, the second one is $1$ followed by $100$ zeros, and the third one matches all numbers in the range $[1, 10^{100})$ .

However, since these three options are equally likely, you might encounter a significant number of $0$ and $10^{100}$ occurrences. This might not be ideal. Here are some compromise solutions I provide below:

1、Increase the probability of the third option. In the following code, there is a probability of $\cfrac{100}{102}$ to match the third option (adjustable as needed):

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
2. Special Considerations for $0$ and $10^{100}$ :

   Since $0$ and $10^{100}$ are the upper and lower bounds, you can handle generating numbers within the range $[1, 10^{100})$ in one generator, and then handle the special cases of $0$ and $10^{100}$ in a separate generator.
##### Generating a Random Length String:

Generating a random length string is straightforward. For example, if you need to generate a string containing only lowercase and uppercase letters with a length between $1$ and $10$:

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
If you need to generate $10$ strings where the length of the $i$-th string is in the range $[i, i+10]$, you can do it like this:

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

Is this correct? No, no, no! Writing it this way is too cumbersome, and you still need to consider whether you might miss a character when using `to_string()`.

In fact, `rnd.next()` also supports a format similar to `printf()`. So, writing it like this is more elegant:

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

This function returns a random value from the container, but it requires that the container **must have both ```begin``` and ```end```**.

```cpp
rnd.next(Container) // Return a random value from this container
rnd.next(beginIter,endIter) // Return a random value between these two iterators
```

So, if you want to return any value from a vector, you can:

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

Of course, if you want to return any element from a vector except the first one, you can:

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

This is the latest function I've discovered, and it's exceptionally useful. It allows you to easily output a container.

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

Of course, it can also output several variables, for example:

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

**Note**: There is a limitation when using this function for variable output – the number of variables in a single line output should not exceed 
 $7$ . In other words, you cannot pass more than $7$ arguments to this function.

Additionally, it's important to be aware that this function internally utilizes `std::cout`, and as a result, there are no formatting options available. For standard variable output, you can still use `cout` or `printf`.

Furthermore, in the official documentation, it is advised that when using `testlib.h` in conjunction with `std::cout`, it is preferable not to disable synchronized streams. For operations involving large data input/output, you can consider using `printf`.

### shuffle

Shuffling the Order of a Sequence

This function serves as a replacement for `random_shuffle`.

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

Now, if you want to obtain a permutation of length $10$, starting from $1$, you wouldn't write it like this, would you?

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
Similarly, testlib.h also provides functions like this:

```cpp
rnd.perm(n) // Generates a permutation of length n, starting from 0
rnd.perm(n,from) // Generates a permutation of length n, starting from 'from'
```

In that case, you can write it like this:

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


Certainly, here's a direct translation of the text:

Now, I want an array of length $10$ , with values ranging from $1$ to $20$, and each value must be unique. testlib.h provides the following functions:

```cpp
rnd.distinct(n,from,to) // Returns an array (vector) of length n with unique values in the range [from, to]
rnd.distinst(n,to) // Returns an array (vector) of length n with unique values in the range [0, to)
```

So, you can do it like this:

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

This function has two interfaces:

```cpp
rnd.partition(n,sum,min) // Returns an array (vector) of length n with elements that sum up to 'sum' and are all greater than or equal to 'min'
rnd.partition(n,sum) // Returns an array (vector) of length n with elements that sum up to 'sum' and are all integers
```

What can this be used for?

For example, if your problem statement requires $T$ ($1 \leq T \leq 10$) sets of data, where each set contains a positive integer $n$ ($2 \leq n \leq 10$), and it's guaranteed that the sum of all 'n' values does not exceed 10, you can express it as follows:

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

Combining with the previous context, I now present a new requirement:

There are $T$ sets of data ($1 \leq T \leq 10$). Each set of data consists of two lines. In the first line, there is a positive integer $n$ ($2 \leq n \leq 10$), and it's guaranteed that the sum of all $n$ values does not exceed $10$. In the second line, there is a string $s$ of length $n$, and the string only contains lowercase letters.

You can express this requirement as follows:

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

The usage of this function is similar to rnd.next, but it has an additional parameter t.

If $t=0$, it is equivalent to rnd.next.

If $t>0$, it performs rnd.next t times and returns the maximum value.

If $t<0$, it performs rnd.next |t| times and returns the minimum value.

## Generating Multiple Sets of Data from the Command Line

Once you have written your code, if you run it repeatedly, you may notice that it produces the same random results every time.

For example, consider the following code:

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

You will always get the same result:

```
22 75
```

This is because they share the same random seed. To obtain different results, you need to provide different command-line arguments.

You can write a script to automate this task. Here's an example using the Windows command line:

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

This way, you will notice that the random values are different each time you run the program.

Python is also a relatively simple scripting language for this purpose. Here's a simple Python script:

```py
import subprocess

path = "./data.exe"
for i in range(1,11):
    with open(f'./{i}.in',"w") as file:
        subprocess.run([path , str(i)],stdout = file, check=True)
        print(i)
```


## Passing Parameters

testlib.h allows you to work with passed parameters.

Now, if you have a requirement to generate two random values, $n$ and $m$, where both $n$ and $m$ can be either $10$ or $20$, you can achieve this by passing parameters as follows:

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
Where opt<int>(1) represents passing the first command-line argument to $n$, and $m$ follows the same logic.

You can assign $n$ to $10$ and $m$ to $20$ through the command line with data 10 20 > 1.in.

However, this is dependent on the order of command-line arguments and can also be achieved using:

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


The naming scheme can accept parameters in several ways (excerpt from OIWIKI):

-`--key=value` or `-key=value`;
-`--key value` or `-key value` — if value does not start a new parameter (it doesn't begin with a hyphen - or if there are no letters immediately following one or two hyphens);
-`--k12345` or `-k12345` — if the key k is a letter, followed by a number;
-`-prop` or `--prop` — for enabling boolean properties.

It can also provide default parameters, which are required in the command line if not provided:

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

This means that if there are no input parameters for $n$, then $n$ takes the value of $10$, and the same applies to $m$.