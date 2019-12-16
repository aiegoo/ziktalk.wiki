# 제어문

## [01] 제어문 - 분기문 if

     - 조건에따라 판단을하여 코드를 실행합니다.
     - 조건에 따라 분기를 할 수 있습니다. 
     - if 조건식:
         참일 경우 실행
       else:
         거짓일 경우 실행
     - 중괄호 블럭안은 경계를 위해 들여쓰기를 2칸(2~4칸)정도해야합니다.  
      . 콜론 다음 라인부터 시작하는 코드는 들여쓰기 간격이 모두 동일해야합니다.
      . 들여쓰기 간격이 일정하지 않으면 ERROR 발생(JAVA는 상관 없음)
     - 블럭 지정후 'TAB' 키를 누르면 모두 들여쓰기가 됨.
     - 블럭 지정후 'Shift+TAB' 키를 누르면 모두 내어쓰기가 됨.  

![if](./images/08_(1).jpg)

1. If문의 기본 형태
   - 참일 경우만 실행하는 단순 if문
    ![if1](./images/09_(1).jpg)
   - 참과 거짓일 경우 각각 다르게 실행되는 if문
    ![if2](./images/10_(1).jpg)
   - 여러개의 if 조건을 나열하고 해당하는 조건에 참인 if 문을 실행하고 if 문 전체를
     종료합니다.
    ![if3](./images/11_(1).jpg)

   - if문은 if문을 포함 할 수 있습니다.
   - or: OR 연산자, 조건중 하나라도 참이면 참 처리, '또는'의 의미. 
     예) if su % 2 == 0 or su % 3 == 0:
   - and: AND 연산자, 모든 조건을 만족해야 참으로 처리, '그리고'의 의미. 
     예) if su % 2 == 0 and su % 3 == 0:

2. IF문의 다양한 사용예
- 'control'이란 폴더를 만들어 소스를 실습합니다.
  
▷ /ws_python/notebook/basic/IfTest.ipynb
-------------------------------------------------------------------------------------
 
 
 
-------------------------------------------------------------------------------------
 
 
3. 콘솔 파라미터 입력
import sys

var0 = sys.argv[0] <- 파일명
var1 = sys.argv[1]
var2 = int(sys.argv[1])

/ws_python/notebook/basic> python 파일명.py 인수1 인수2... 

 
  
[실습 1] 하나의 수를 정의하고 2, 3, 4, 5의 배수인지 판단하는 프로그램을 제작하세요. 
- Python 파일의 저장: Jupyter Notebook --> File --> Download as --> Python(.py)
- 실행
  C:\ai4\ws_python\notebook\basic>python IfExam1.py 100
  파일명: IfExam1.py
  입력수: 100
  
▷ /ws_python/notebook/basic/IfExam1.ipynb
-------------------------------------------------------------------------------------
 
 
 
-------------------------------------------------------------------------------------
 
 
* python 명령어가 실행이 안될경우 Path 확인 및 등록
C:\ai2\ws_python\python\control>echo %Path%

C:\ProgramData\Anaconda3;C:\ProgramData\Anaconda3\Library\mingw-w64\bin;C:\ProgramData\Anaconda3\Library\usr\bin;C:\ProgramData\An
aconda3\Library\bin;C:\ProgramData\Anaconda3\Scripts;C:\oraclexe\app\oracle\product\11.2.0\server\bin;C:\jdk1.8.0\bin;C:\ProgramDa
ta\Oracle\Java\javapath;C:\oraclexe\app\oracle\product\11.2.0\server\bin;C:\Program Files (x86)\AMD APP\bin\x86_64;C:\Program File
s (x86)\AMD APP\bin\x86;C:\Windows\system32;C:\Windows;C:\Windows\System32\Wbem;C:\Windows\System32\WindowsPowerShell\v1.0\;C:\Pro
gram Files (x86)\ATI Technologies\ATI.ACE\Core-Static;C:\mysql_16\mysql-5.7.17-winx64\bin;C:\spring_2017\spring-1.5.3.RELEASE\bin;
C:\spring_2017\apache-maven-3.5.0\bin;C:\Program Files\Bandizip\;C:\Program Files (x86)\ESTsoft\ALSee\x64
  
   
 
## [02] 제어문 - 반복문 While, for 문 

- switch ~ case, do ~ while문은 존재하지 않는다.

1. While 문 
   - 참일동안 실행합니다. 
   - 조건을 만족하지 않으면 한번도 실행을 하지 않습니다. 
   - 순환 횟수를 정확히 지정할 수 없을 경우 사용합니다.
   ![while](./images/06_(2).jpg)
2. for 문  
   - 반복 횟수가 지정되어 있는 경우 사용합니다. 

1) 유형 1
  for 변수 in 범위:
    반복으로 실행할 코드
 
2) 유형 2
  for 변수 in 범위:
    반복으로 실행할 코드
  else:
    for 구문이 모두 실행되었을 때 실행할 코드  
   
  
3. 실습
▷ /ws_python/notebook/basic/While_For.ipynb

> from udemy bootcamp
# Functions

## Introduction to Functions

This lecture will consist of explaining what a function is in Python and how to create one. Functions will be one of our main building blocks when we construct larger and larger amounts of code to solve problems.

**So what is a function?**

Formally, a function is a useful device that groups together a set of statements so they can be run more than once. They can also let us specify parameters that can serve as inputs to the functions.

On a more fundamental level, functions allow us to not have to repeatedly write the same code again and again. If you remember back to the lessons on strings and lists, remember that we used a function len() to get the length of a string. Since checking the length of a sequence is a common task you would want to write a function that can do this repeatedly at command.

Functions will be one of most basic levels of reusing code in Python, and it will also allow us to start thinking of program design (we will dive much deeper into the ideas of design when we learn about Object Oriented Programming).

## def Statements

Let's see how to build out a function's syntax in Python. It has the following form:


```python
def name_of_function(arg1,arg2):
    '''
    This is where the function's Document String (docstring) goes
    '''
    # Do stuff here
    # Return desired result
```

We begin with <code>def</code> then a space followed by the name of the function. Try to keep names relevant, for example len() is a good name for a length() function. Also be careful with names, you wouldn't want to call a function the same name as a [built-in function in Python](https://docs.python.org/2/library/functions.html) (such as len).

Next come a pair of parentheses with a number of arguments separated by a comma. These arguments are the inputs for your function. You'll be able to use these inputs in your function and reference them. After this you put a colon.

Now here is the important step, you must indent to begin the code inside your function correctly. Python makes use of *whitespace* to organize code. Lots of other programing languages do not do this, so keep that in mind.

Next you'll see the docstring, this is where you write a basic description of the function. Using iPython and iPython Notebooks, you'll be able to read these docstrings by pressing Shift+Tab after a function name. Docstrings are not necessary for simple functions, but it's good practice to put them in so you or other people can easily understand the code you write.

After all this you begin writing the code you wish to execute.

The best way to learn functions is by going through examples. So let's try to go through examples that relate back to the various objects and data structures we learned about before.

### Example 1: A simple print 'hello' function


```python
def say_hello():
    print('hello')
```


```python
def say_hello():
    print('hello')
```

Call the function:


```python
say_hello()
```

    hello



```python
say_hello()
```

    hello


### Example 2: A simple greeting function
Let's write a function that greets people with their name.


```python
def greeting(name):
    print('Hello %s' %(name))
```


```python
def greeting(name):
    print('hello %s' %(name))
```

"Hello %s, my name is %s" % ('john', 'mike') # Hello john, my name is mike"
"My name is %s and i'm %d" % ('john', 12) #My name is john and i'm 12


```python
greeting('Jose')
```

    Hello Jose
[specifier](https://github.com/aiegoo/resume/wiki/specifier)

## Using return
Let's see some example that use a <code>return</code> statement. <code>return</code> allows a function to *return* a result that can then be stored as a variable, or used in whatever manner a user wants.

### Example 3: Addition function


```python
def add_num(num1,num2):
    return num1+num2
```


```python
add_num(4,5)
```




    9




```python
# Can also save as variable due to return
result = add_num(4,5)
```


```python
print(result)
```

    9


What happens if we input two strings?


```python
add_num('one','two')
```




    'onetwo'



Note that because we don't declare variable types in Python, this function could be used to add numbers or sequences together! We'll later learn about adding in checks to make sure a user puts in the correct arguments into a function.

Let's also start using <code>break</code>, <code>continue</code>, and <code>pass</code> statements in our code. We introduced these during the <code>while</code> lecture.

Finally let's go over a full example of creating a function to check if a number is prime (a common interview exercise).

We know a number is prime if that number is only evenly divisible by 1 and itself. Let's write our first version of the function to check all the numbers from 1 to N and perform modulo checks.


```python
def is_prime(num):
    '''
    Naive method of checking for primes. 
    '''
    for n in range(2,num):
        if num % n == 0:
            print(num,'is not prime')
            break
    else: # If never mod zero, then prime
        print(num,'is prime!')
```


```python
is_prime(16)
```

    16 is not prime



```python
is_prime(17)
```

    17 is prime!


Note how the <code>else</code> lines up under <code>for</code> and not <code>if</code>. This is because we want the <code>for</code> loop to exhaust all possibilities in the range before printing our number is prime.

Also note how we break the code after the first print statement. As soon as we determine that a number is not prime we break out of the <code>for</code> loop.

We can actually improve this function by only checking to the square root of the target number, and by disregarding all even numbers after checking for 2. We'll also switch to returning a boolean value to get an example of using return statements:


```python
import math

def is_prime2(num):
    '''
    Better method of checking for primes. 
    '''
    if num % 2 == 0 and num > 2: 
        return False
    for i in range(3, int(math.sqrt(num)) + 1, 2):
        if num % i == 0:
            return False
    return True
```


```python
is_prime2(18)
```




    False



Why don't we have any <code>break</code> statements? It should be noted that as soon as a function *returns* something, it shuts down. A function can deliver multiple print statements, but it will only obey one <code>return</code>.

Great! You should now have a basic understanding of creating your own functions to save yourself from repeatedly writing code!

