Given two integer variables a and b. Write a program that accepts two given variables from the keyboard and displays true if a is greater than b or false if a is less than b.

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
When the code is compiled and executed, it produces the following result:

True
Comparison operators are used to compare two values:

Operator: Example: Description:
==	a == b	Check whether a is equal to b.
!=	a != b	Check whether a is not equal to b.
>	a > b	Check whether a is greater than b.
<	a < b	Check whether a is less than b.
>=	a >= b	Check whether a is greater than or equal to b.
<=	a <= b	Check whether a is less than or equal to b.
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