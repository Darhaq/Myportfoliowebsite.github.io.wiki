## Write a program to create 2 integer variables a and b, assign value 254 to a and 343 to b then display the following result on the screen:
```csharp
a + b = {P}
```
Where {P} is the sum of a and b.

Theory

The definition of variables in C# is just the same as that of variables in Mathematics. Variables are containers for storing data values. 

To declare an integer variable, use keyword int as below:
```csharp
int variable_name;
```
Example of a declaration of integer variables: 
```csharp
using System;

namespace Variable {
    class Program {
        static void Main(string[] args) {
            // Declare an integer a
            int a;
            // Assign 5 to a
            a = 5;
            // Display the value of variable a on the screen
            Console.WriteLine("a = " + a);
        }
    }
}
```
When the above code is compiled and executed, it produces the following result:
```csharp
a = 5
```
You can also declare and assign value to a variable in a statement as below:
```csharp
using System;

namespace Variable {
    class Program {
        static void Main(string[] args) {
            // Declare integer variable a and assign value 438 to a
            int a = 438;
            // Decalare integer variable b and assign value 238 to b
            int b = 238;
            // Display the difference between a and b on the screen
            Console.WriteLine("a - b = " + (a - b));
        }
    }
}
```
When the above code is compiled and executed, it produces the following result:
```csharp
a - b = 200
```
In addition, you can also declare variables and assign values to them in a statement as below:
```csharp
using System;

namespace Variable {
    class Program {
        static void Main(string[] args) {
            int a = 438, b = 238;
            Console.WriteLine("a - b = " + (a - b));
        }
    }
}
```
Variable naming conventions:

- Variable names can have letters, numbers and underscores, but it must start with an underscore or a letter.
- Variable names cannot contain spaces.
- Variable names can be anything but not the keywords such as int, float, double, class, etc.

Legal variable names:
```csharp
int a;
int _a;
int a10_;
```
Illegal variable names:
```csharp
int 10a;
int a 10;
int int;
```
Now you can return to the Task above and solve it or refer to the instruction below.

Instruction

Code sample:
```csharp
using System;

namespace Variable {
    class Program {
        static void Main(string[] args) {
            int a = 254;
            int b = 343;
            Console.WriteLine("a + b = " + (a + b));
        }
    }
}
```

## Write a program to declare 2 integer variables a and b, assign value 8343 to a and 6453 to b and display the following line on the screen:
```csharp
a - b = {P}
```
where {P} is the difference between variables a and b.

Instruction

The statement to declare integer variable a and assign value 8343 to a is:
```csharp
int a = 8343;
```
Code sample:
```csharp
using System;

namespace Variable {
    class Program {
        static void Main(string[] args) {
            int a = 8343;
            int b = 6453;
            Console.WriteLine("a - b = " + (a - b));
        }
    }
}
```

## Write a program to declare 2 integer variables a and b, assign value 6 to a and 2 to b and display the following expressions on the screen:
```csharp
a + b = {P1}
a - b = {P2}
a * b = {P3}
a / b = {P4}
```
where:

{P1} is the sum of a and b.

{P2} is the difference between a and b.

{P3} is the product of a and b.

{P4} is the quotient of a and b.

Instruction

Code sample:
```csharp
using System;

namespace Variable {
    class Program {
        static void Main(string[] args) {
            int a = 6;
            int b = 2;
            Console.WriteLine("a + b = " + (a + b));
            Console.WriteLine("a - b = " + (a - b));
            Console.WriteLine("a * b = " + (a * b));
            Console.WriteLine("a / b = " + (a / b));
        }
    }
}
```

## Write a program to declare a variable name, assign value "Codelearn" to name and display the following line on the screen:
```csharp
Hello Codelearn
```
Theory

In the previous lesson, you learned how to declare an integer variable as below:
```csharp
int a;
```
However, you cannot use int to assign "Codelearn" to a because keyword int is used only for integers. This is a wrong statement:
```csharp
int a = "Codelearn";
```
For values like "Codelearn", you have to declare variables of type string instead of int. Example:
```csharp
using System;

namespace Variable {
    class Program {
        static void Main(string[] args) {
            // Decalre variable name, data type string and assign value "Codelearn" to name
            string name = "Codelearn";
            Console.WriteLine(name);
        }
    }
}
```
When the above code is compiled and executed, it produces the following result:
```csharp
Codelearn
```
Now you can return to the Task and solve it or refer to the instruction below.

Instruction

Code sample:
```csharp
using System;

namespace Variable {
    class Program {
        static void Main(string[] args) {
            string name = "Codelearn";
            Console.WriteLine("Hello " + name);
        }
    }
}
```

## Write a program to declare a variable name of type string and a variable dob of type int, assign value "Codelearn" to name and 2019 to dob and display the following information on the screen:
```csharp
Name: Codelearn
Date of birth: 2019
```
Instruction

The statement to declare a variable of type string and assign a value to it:
```csharp
String name = "Codelearn";
```
The statement to declare a variable of type int and assign a value to it:
```csharp
int dob = 2019;
```
Code sample:
```csharp
using System;

namespace Variable {
    class Program {
        static void Main(string[] args) {
            string name = "Codelearn";
            int dob = 2019;
            Console.WriteLine("Name: " + name);
            Console.WriteLine("Date of birth: " + dob);
        }
    }
}
```

## Write a program to declare 2 variables a and b which are real numbers, assign value 10.5 to a, 7 to b and display the following line on the screen:
```csharp
a / b = {P}
```
where {P} is the quotient of a and b.

Theory

To declare a variable which is a real number and assign a value to it, we use keyword double:
```csharp
// Declare variable a and assign 10.5 to it
double a = 10.5;
```
An example of a program that declares a variable of type double and displays it on the screen:
```csharp
using System;

namespace Variable {
    class Program {
        static void Main(string[] args) {
            double a = 1.5;
            Console.WriteLine("a = " + a);
        }
    }
}
```
When the above code is compiled and executed, it produces the following result:
```csharp
a = 1.5
```
Except double, C# programming language also uses float to store the values of real numbers. However, you can use double in most cases.

Note: You cannot use type int to store values of real numbers. Example:
```csharp
using System;

namespace Variable {
    class Program {
        static void Main(string[] args) {
            int a = 4;
            int b = 3;
            Console.WriteLine(a / b);
            Console.WriteLine(4 / 3);
        }
    }
}
```
When the above code is compiled and executed, it produces the following result:
```csharp
1
1
```
As you can see, when using int, the output is wrong because the values of a and b were stored in type int so the compiler understands that result of a/b is an integer. Therefore, you need to use the right data type for each value. 

In order for the above program to display the results correctly, you can do the following:
```csharp
using System;

namespace Variable {
    class Program {
        static void Main(string[] args) {
            double a = 4;
            double b = 3;
            Console.WriteLine(a / b);
            Console.WriteLine(4.0 / 3);
        }
    }
}
```
When the above code is compiled and executed, it produces the following result:
```csharp
1.3333333333333333
1.3333333333333333
```
Now you can return to the Task and solve it or refer to the instruction below.

Instruction

Code sample:
```csharp
using System;

namespace Variable {
    class Program {
        static void Main(string[] args) {
            double a = 10.5;
            double b = 7;
            Console.WriteLine("a / b = " + a / b);
        }
    }
}
```
Because 7 is an integer, you can declare variable b of type int instead of double as below:
```csharp
using System;

namespace Variable {
    class Program {
        static void Main(string[] args) {
            double a = 10.5;
            int b = 7;
            Console.WriteLine("a / b = " + a / b);
        }
    }
}
```

## Given a rectangle with the length of 7.5 and the width of 3.8. Write a program to print the area of this rectangle on the screen as below: 
```csharp
Area = {P}
```
Where {P} is the area of the rectangle.

Instruction

Because the length and the width of the rectangle are real numbers, declare them of type double

Code sample:
```csharp
using System;

namespace Variable {
    class Program {
        static void Main(string[] args) {
            double length = 7.5;
            double width = 3.8;
            Console.WriteLine("Area = " + length * width);
        }
    }
}
```
Or:
```csharp
using System;

namespace Variable {
    class Program {
        static void Main(string[] args) {
            Console.WriteLine("Area = " + 7.5 * 3.8);
        }
    }
}
```

## Write a program to declare a character variable c, assign value 'x' to c and display the value of c on the screen.

Theory

In C#, the character data type allows a variable to store only one character in [UTF-16](https://en.wikipedia.org/wiki/UTF-16) character set. This character can be a letter (a, b, c, ... x, y, z), a number (0, 1, 2,..., 9), an operator (+, -, *, /) or a special character (!, &, ...).

Keyword used for the character data type is char (char stands for character). Below is an example of a program that declares and displays a variable of type char:
```csharp
using System;

namespace Variable {
    class Program {
        static void Main(string[] args) {
            // Declare variable c of type char and assign 'x' to c
            char c = 'x';
            Console.WriteLine(c);
        }
    }
}
```
When the above code is compiled and executed, it produces the following result:
```csharp
x
```
Now you can return to the Task above and solve it or refer to the instruction below.

Instruction

Code sample:
```csharp
using System;

namespace Variable {
    class Program {
        static void Main(string[] args) {
            char c = 'x';
            Console.WriteLine(c);
        }
    }
}
```

## Write a program to display character 'd' on the screen.

Theory

The goal of this lesson is to help you understand more about the character type. Read the theory below to know how to fill the blank (...) to display the character 'd'.

Characters essentially are integers, you can display the integer value of a character with the statement (int)character; as below:
```csharp
using System;

namespace Variable {
    class Program {
        static void Main(string[] args) {
            Console.WriteLine("a = " + (int)'a');
            Console.WriteLine("b = " + (int)'b');
            Console.WriteLine("c = " + (int)'c');
            Console.WriteLine("...");
            Console.WriteLine("x = " + (int)'x');
            Console.WriteLine("y = " + (int)'y');
            Console.WriteLine("z = " + (int)'z');
        }
    }
}
```
When the above code is compiled and executed, it produces the following result:
```csharp
a = 97
b = 98
c = 99
...
x = 120
y = 121
z = 122
```
As you can see, the list of numeric values of all characters from 'a' to 'z' makes an ascending sequence, each pair of successive values in the sequence are separated by 1 unit.

Because characters essentially are integers, you can also apply operators (+, -, *, /) to declare a variable. According to the result of the program above, the letter 'd' is equal to 'a' + 3, the letter 'e' is equal to 'd' + 1. See the example below:
```csharp
using System;

namespace Variable {
    class Program {
        static void Main(string[] args) {
            // Type casting: 'a' + 3 to char
            char d = (char)('a' + 3);
            // Type casting: 'd' + 1 to char
            char e = (char)('d' + 1);
            Console.WriteLine(d);
            Console.WriteLine(e);
        }
    }
}
```
When the above code is compiled and executed, it produces the following result:
```csharp
d
e
```
Now you can return to the Task above and solve it or refer to the instruction below.

Instruction

Code sample:
```csharp
using System;

namespace Variable {
    class Program {
        static void Main(string[] args) {
            char d = (char)('a' + 3);
            Console.WriteLine(d);
        }
    }
}
```

## Write a program to declare two integers variables a and b, assign 384847522 to a, 988347273 to b and display the product of a and b on the screen.

Theory

In C# programming language, there are integer data types such as: short, int, long, long long...

The difference among these data types are:

The range of type byte is from 0 to 255.

The range of type short is from -32768 to 32767.

The range of type int is from -2147483648 to 2147483647.

The range of type long is from -9223372036854775808 to 9223372036854775807.

It can be seen that the range of the type long is the largest so you can use this data type in most cases rather than using others. However, it consumes more memory (the larger the range of data type, the more memory it will consume). Therefore, you need to use data types appropriately. For example, to store the number of students in a class, you should use type short because a class usually has only several dozen students.

Return to the task above, you cannot use type int to store the values of a and b because the product of two number of type int is a number of type int. However, the range of type int is not sufficient to store the product of 384847522 and 988347273. Example:
```csharp
using System;

namespace Variable {
    class Program {
        static void Main(string[] args) {
            int a = 384847522;
            int b = 988347273;
            Console.WriteLine(a * b);
        }
    }
}
```
When the above code is compiled and executed, it produces the following result:
```csharp
-628954446
```
This result is absolutely wrong. You need to use type long which have a larger range for a and b. See the example below:
```csharp
using System;

namespace Variable {
    class Program {
        static void Main(string[] args) {
            long a = 384847522;
            long b = 988347273;
            Console.WriteLine(a * b);
        }
    }
}
```
When the above code is compiled and executed, it produces the following result:
```csharp
380362998889507506
```
Now you can return to the Task and solve it or refer to the instruction below.

Instruction

Use type long instead of int to store the values of a and b.

Code sample:
```csharp
using System;

namespace Variable {
    class Program {
        static void Main(string[] args) {
            long a = 384847522;
            long b = 988347273;
            Console.WriteLine(a * b);
        }
    }
}
```
Or if you want to use type int, do the following:
```csharp
using System;

namespace Variable {
    class Program {
        static void Main(string[] args) {
            int a = 384847522;
            int b = 988347273;
            Console.WriteLine((long)a * b);
        }
    }
}
```

## Write a program to declare variable b of type bool, assign value true to b and display value of variable b on the screen.

Theory

In addition to the data types you have learned such as char, string, short, int, long long, another basic data type in C# is bool (boolean).

This type stores only two values true and false. Booleans have only two values which are true and false. Example:
```csharp
using System;

namespace Variable {
    class Program {
        static void Main(string[] args) {
            bool a = true;
            bool b = false;
            Console.WriteLine(a);
            Console.WriteLine(b);
        }
    }
}
```
When the above code is compiled and executed, it produces the following result:
```csharp
true
false
```
The boolean type is often used to store the results of conditional expressions such as a > b, a < b, a == b. See the example below:
```csharp
using System;

namespace Variable {
    class Program {
        static void Main(string[] args) {
            int a = 5;
            int b = 4;

            bool c = a > b;
            Console.WriteLine(c);
        }
    }
}
```
When the above code is compiled and executed, it produces the following result:
```csharp
true
```
Now you can return to the Task and solve it or refer to the instruction below.

Instruction

Code sample:
```csharp
using System;

namespace Variable {
    class Program {
        static void Main(string[] args) {
            bool b = true;
            Console.WriteLine(b);
        }
    }
}
```

## Given an integer variable a knowing that a is in range [-1000, 1000]. What is the most appropriate data type to store a?

Theory

In addition to the data types you have learned such as short, int, long long, double, bool, today we learn about other data types in C#:
<html>
<body>
<!--StartFragment-->

Type | Size | Range
-- | -- | --
bool | 1byte | true or false
byte | 1byte | 0 to 255
sbyte | 1byte | -128 to 127
char | 2 byte | characters
int | 4bytes | -2147483648 to 2147483647
uint | 4bytes | 0 to 4294967295
short | 2bytes | -32768 to 32767
ushort | 2bytes | 0 to 65,535
long | 8bytes | -(2^63) to (2^63) - 1
ulong | 8bytes | 0 to 18446744073709551615
float | 4bytes | Stores fractional numbers. Sufficient for storing 6 to 7 decimal digits
double | 8bytes | Stores fractional numbers. Sufficient for storing 15 decimal digits

<!--EndFragment-->
</body>
</html>

Column Size in the above table shows the number of bytes that the program needs to store the value of a specific data type. For example, if you want to declare variable a of type int, the program's RAM needs 4 bytes to store it.

The table does not include string because the size of type string depends on its number of characters.

It can be seen that the larger the range of data type, the more memory it needs. Therefore, you need to use data types appropriately. For example, to store the number of students in a class, you should use type short or int instead of using long long.

The unsigned keyword in front of a datatype is a data type specifier, that makes a variable only represent natural numbers (positive numbers and zero). For example, if an int typically holds values from -32768 to 32767, an unsigned int will hold values from 0 to 65535

Note: When using unsigned value types with substractions, remember that this data type can only store positive integers, see the following example:
```csharp
#include<iostream>

using namespace std;

int main(){
    unsigned int a = 5;
    unsigned int b = 8;
    cout << a - b;
    return 0;
}
```
When the above code is compiled and executed, it produces the following result:
```csharp
4294967293
```
The answer to the question is "short".