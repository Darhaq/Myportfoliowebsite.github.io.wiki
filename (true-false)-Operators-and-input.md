

## Write a program that accepts the values of two integers a and b from the user then displays the results of the following operations:
```csharp
a + b = {P1}
a - b = {P2}
a * b = {P3}
a / b = {P4}
a % b = {P5}
```
Where:

{P1} is the sum of a and b.

{P2} is the difference between a and b.

{P3} is the product of a and b.

{P4} is the quotient of a and b.

{P5} is the remainder when we divide a by b.

For example, if you input the following values:
```csharp
10 5
```
the code will produce the following result:
```csharp
a + b = 15
a - b = 5
a * b = 50
a / b = 2
a % b = 0
```
Instruction

Code sample:
```csharp
using System;

namespace Input {
    class Program {
        static void Main(string[] args) {
            int a = int.Parse(Console.ReadLine());
            int b = int.Parse(Console.ReadLine());
            Console.WriteLine("a + b = " + (a + b));
            Console.WriteLine("a - b = " + (a - b));
            Console.WriteLine("a * b = " + (a * b));
            Console.WriteLine("a / b = " + (a / b));
            Console.WriteLine("a % b = " + (a % b));
        }
    }
}
```

## Write a program to read the name and age of a random person then display the following line on the screen:
```csharp
In 15 years, age of {P1} will be {P2}
```
With {P1} is the name and {P2} is the age of that person in 15 years.

For example, if you enter:

Tuan 23

the screen will display as below:
```csharp
In 15 years, age of Tuan will be 38
```
Instruction:

Code sample:
```csharp
using System;

namespace Input {
    class Program {
        static void Main(string[] args) {
            string name = Console.ReadLine();
            int age = int.Parse(Console.ReadLine());
            Console.WriteLine("In 15 years, age of " + name + " will be " + (age + 15));
        }
    }
}
```

## Given two integer values a and b. Write a program that accepts a and b from the user and swaps the value of a and b then prints the following line on the screen:
```csharp
after swapping, a = {P1}, b = {P2}
```
where {P1} is the value of a after swapping and {P2} is the value of b after swapping.

For example, if a = 3 and b = 4, we enter the following values:
```csharp
3 4
```
When the code is compiled and executed, it produces the following result:
```csharp
after swapping, a = 4, b = 3
```
Instruction

You can swap a and b with a temporary variable c as below:
```csharp
int c = a;

a = b;

b = c;
```
code sample:
```csharp
            int a = int.Parse(Console.ReadLine());
            int b = int.Parse(Console.ReadLine());
            int c = a;
            a = b;
            b = c;
            Console.WriteLine("after swapping, a = " + a + ", b = " + b);
```

## Write a program that accepts the radius r of a circle from the user then displays the circumference of that circle knowing that π = 3.14:

Circumference = {P}

Where {P} is the circumference of a circle with radius r.

For example, if you input the following value:

7.5

the code will produce the following result:

Circumference = 47.1

Instruction

The radius of a circle could be a real number so you should declare a variable of type double.

Code sample:
```csharp
using System;

namespace Input {
    class Program {
        static void Main(string[] args) {
            double r = double.Parse(Console.ReadLine());
            double pi = 3.14;
            Console.WriteLine("Circumference = " + (2 * pi * r));
        }
    }
}
```

## Write a program that reads a character from the user then displays the next character of the given character (in the English alphabet) on the screen.

For example, if you enter:

c

the screen will display:

d

Explanation: 'd' is the next character of 'c' in the alphabet.

Theory

To input values of type string, we use char.Parse() method. See the example below:
```csharp
using System;

namespace Input {
    class Program {
        static void Main(string[] args) {
            char c = char.Parse(Console.ReadLine());
            Console.WriteLine("c = " + c);
        }
    }
}
```
If you enter the following value:

x

the code will produce the following result:

c = x

Now you can return to the Task and solve it or refer to the instruction below.

Instruction

Code sample:
```csharp
using System;

namespace Input {
    class Program {
        static void Main(string[] args) {
            char c = (char)(char.Parse(Console.ReadLine()) + 1);
            Console.WriteLine(c);
        }
    }
}
```

## Given two integer variables a and b. Write a program that accepts two given variables from the keyboard and displays true if a is greater than b or false if a is less than b.

For example, if a = 5, b = 4, enter the following values:

5 4

When the code is compiled and executed, it produces the following result:

True

If a = 3, b = 4, enter the following values:

3 4

When the code is compiled and executed, it produces the following result:

False

Theory

true and false are two values of type boolean, they are used as the values of expressions that have yes-or-no answers. In C#, to know whether a is greater than b or not, you can use > operator as below:
```csharp
using System;

namespace Input {
    class Program {
        static void Main(string[] args) {
            int a = 5;
            int b = 4;
            Console.WriteLine(a > b);
        }
    }
}
```
When the code is compiled and executed, it produces the following result:

True

Comparison operators are used to compare two values:

<html>
<body>
<!--StartFragment-->

Operator | Example | Description
-- | -- | --
== | a == b | Check whether a is equal to b.
!= | a != b | Check whether a is not equal to b.
|> | a > b | Check whether a is greater than b.
< | a < b | Check whether a is less than b.
|>= | a >= b | Check whether a is greater than or equal to b.
<= | a <= b | Check whether a is less than or equal to b.

<!--EndFragment-->
</body>
</html>

Instruction

Code sample:
```csharp
using System;

namespace Input {
    class Program {
        static void Main(string[] args) {
            int a = int.Parse(Console.ReadLine());
            int b = int.Parse(Console.ReadLine());
            Console.WriteLine(a > b);
        }
    }
}
```