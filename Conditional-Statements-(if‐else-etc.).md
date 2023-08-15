## 1. Write a program that accepts an integer n from the user then checks whether n is an even or odd number.

If n is an even number, print the following line:

n is an even number

If n is an odd number, print the following line:

n is an odd number

Theory

In this lesson, we learn how to use conditional statements (if or if-else).

The if Statement:

We use the if statement to specify a block of code to be executed if a condition is true.

For example, to check whether n is divisible by 2 or not, do the following:
```csharp
if (n % 2 == 0) {
    // If n is divisible by 2, print "n is an even number"
    Console.WriteLine("n is an even number");
}
if (n % 2 != 0) {
    // If n is not divisible by 2, print "n is an odd number"
    Console.WriteLine("n is an odd number");
}
```
In C#, == operator compares whether the values on both sides of the operator are equal, != operator compares whether values on both sides of the operator are not equal. As the above example, if (n % 2 == 0) is the statement to check whether the n leaves remainder 0 when divided by 2, if (n % 2 != 0) is the statement to check whether the remainder is not equal to 0 when n divided by 2.

Note: The assignment operator (= operator, with one equal sign) is not the same as the equality comparison operator (== operator, with two equal signs); the first one (=) assigns the value on the right-hand to the variable on its left, while the other (==) compares whether the values on both sides of the operator are equal.

The if-else statement:

It's used to execute some statement code block if the expression is evaluated to true, otherwise executes else statement code block.
```csharp
if (n % 2 == 0) {
	// If n is divisible by 2, print "n is an even number"
	Console.WriteLine("n is an even number");
} else {
	// If n is not divisible by 2, print "n is an odd number"
	Console.WriteLine("n is an odd number");
}
```
Now you can return to the Task and solve it or refer to the instruction below.

Instruction

Code sample using if:
```csharp
using System;

namespace Input {
    class Program {
        static void Main(string[] args) {
            int n = int.Parse(Console.ReadLine());
            if (n % 2 == 0) {
                Console.WriteLine("n is an even number");
            }
            if (n % 2 != 0) {
                Console.WriteLine("n is an odd number");
            }
        }
    }
}
```
Code sample using if-else:
```csharp
using System;

namespace Input {
    class Program {
        static void Main(string[] args) {
            int n = int.Parse(Console.ReadLine());
            if (n % 2 == 0) {
                Console.WriteLine("n is an even number");
            } else {
                Console.WriteLine("n is an odd number");
            }
        }
    }
}
```

## 2. Write a program that accepts an integer n from the user then checks the following conditions:

If n is a positive integer, print the following line on the screen:

n is a positive number

If n is a negative integer, print the following line on the screen:

n is a negative number

If n is equal to 0, print the following line on the screen:

n is equal to 0

Theory

To check whether a number is equal to 0 or not, use if statement and == operator. Example:
```csharp
if (n == 0) {
    Console.WriteLine("n is equal to 0");
}
```
To check whether a number is positive or negative, use if statement and > operator and < operator. Example:
```csharp
if (n > 0) {
    Console.WriteLine("n is a positive number");
}
if (n < 0) {
    Console.WriteLine("n is a negaive number");
}
```
Now you can return to the Task and solve it or refer to the instruction below.

Instruction

See the 3 code samples below:

Code using if statement:
```csharp
using System;

namespace Statement {
    class Program {
        static void Main(string[] args) {
            int n = int.Parse(Console.ReadLine());
            if (n == 0) {
                Console.WriteLine("n is equal to 0");
            }
            if (n < 0) {
                Console.WriteLine("n is a negative number");
            }
            if (n > 0) {
                Console.WriteLine("n is a positive number");
            }
        }
    }
}
```
Code sample using if-else statement:
```csharp
using System;

namespace Statement {
    class Program {
        static void Main(string[] args) {
            int n = int.Parse(Console.ReadLine());
			if (n == 0) {
				Console.WriteLine("n is equal to 0");
			} else {
				if (n < 0) {
					Console.WriteLine("n is a negative number");
				} else {
					Console.WriteLine("n is a positive number");
				}
			}
		}
    }
}
```
The above code can be written shorter as below:
```csharp
using System;

namespace Statement {
    class Program {
        static void Main(string[] args) {
            int n = int.Parse(Console.ReadLine());
			if (n == 0) {
				Console.WriteLine("n is equal to 0");
			} else if (n < 0) {
				Console.WriteLine("n is a negative number");
			} else {
				Console.WriteLine("n is a positive number");
			}
		}
    }
}
```

## 3. Write a program that accepts two integers a and b from the user then checks the following conditions:

If a is greater than or equal to b, print the following line on the screen:

a is greater than or equal to b
otherwise, if a is smaller than b, print the following line on the screen:

a is smaller than b

Theory

To check whether a number is greater than or equal to another number, we use the >= operator. Example:
```csharp
if (a >= b) {
	/* 
	If a is greater than or equal to b, print "a is greater than or equal to b"
	on the screen
	*/
	Console.WriteLine("a is greater than or equal to b");
}
```
Now you can return to the Task and solve it or refer to the instruction below.

Instruction
```csharp
using System;

namespace Statement {
    class Program {
        static void Main(string[] args) {
            int a = int.Parse(Console.ReadLine());
            int b = int.Parse(Console.ReadLine());
            if (a >= b)
            {
                Console.WriteLine("a is greater than or equal to b");
            }
            else if (a < b)
            {
                Console.WriteLine("a is smaller than b");
            }
	}
    }
}
```

## 4. Write a program that accepts the names of two people from the user then checks whether these two names are the same or not.

If two names are the same, print the following line on the screen:

two people have the same name

If two names are different, print the following line on the screen:

two people don't have the same name

Theory

In C#, we use == operator to compare the two given strings. Example:
```csharp
using System;

namespace Statement {
    class Program {
        static void Main(string[] args) {
            string a = "abc";
            string b = "abc";
            Console.WriteLine(a == b);            
        }
    }
}
```
When the above code is compiled and executed, it produces the following result:

True

Now you can return to the Task and solve it or refer to the instruction below.

Instruction

Code sample:
```csharp
using System;

namespace Statement {
    class Program {
        static void Main(string[] args) {
            string name1 = Console.ReadLine();
            string name2 = Console.ReadLine();
            if(name1 == name2) {
                Console.WriteLine("two people have the same name");
            } else {
                Console.WriteLine("two people don't have the same name");
            }
        }
    }
}
```

## 5. Write a program that accepts two integers a and b from the user then checks whether both a and b are not equal to zero or not. 
If two values are not equal to 0, print the following line on the screen:

a is not equal to 0 and b is not equal to 0
If a or b is equal to 0, print the following line on the screen:

a is equal to 0 or b is equal to 0

Theory

To check if a number is not equal to 0, you can use the if statement and the not-equal-to operator (!=). For example, to check if variable a is not equal to 0, do the following:
```csharp
if (a != 0) {
    // If a is not equal to 0, print "a is not equal to zero"
    System.out.println("a is not equal to 0");
}
```
Therefore, to check whether a and b are not equal to 0, we use both two statements if (a != 0) and if (b != 0). To combine, use the nested if statement or the logical AND operator (&&).

An example of using nested if statement:
```csharp
if (a != 0) {
    if (b != 0) {
        // If a and b are not equal to 0, print "a is not equal to 0 and b is not equal to 0"
        Console.WriteLine("a is not equal to 0 and b is not equal to 0");
    }
}
```
An example of using && operator:

if (a != 0 && b != 0) {
    // If a and b are not equal to 0, print "a is not equal to 0 and b is not equal to 0"
    Console.WriteLine("a is not equal to 0 and b is not equal to 0");
}
```
Now you can return to the Task and solve it or refer to the instruction below.

Instruction

Code sample:
```csharp
using System;

namespace Statement {
    class Program {
        static void Main(string[] args) {
            int a = int.Parse(Console.ReadLine());
            int b = int.Parse(Console.ReadLine());
            if (a != 0 && b != 0)
            {
                Console.WriteLine("a is not equal to 0 and b is not equal to 0");
            }
            else
            {
                Console.WriteLine("a is equal to 0 or b is equal to 0");
            }
        }
    }
}
```

## 6. Write a program that accepts three integers from the user and prints the biggest number among them on the screen.

For example, if you enter three numbers as below:

4 7 3

the code will produce the following result:

7

If you enter three numbers as below:

4 4 4

the code will produce the following result:

4

Instruction

Note that if a, b and c have the same value, you cannot use three if statements because the program will output the wrong result. See the following program:
```csharp
using System;

namespace Statement {
    class Program {
        static void Main(string[] args) {
			int a, b, c;
			a = 5;
			b = 5;
			c = 5;

			if (a >= b && a >= c) {
				Console.WriteLine(a);
			}
			if (b >= a && b >= c) {
				Console.WriteLine(b);
			}
			if (c >= a && c >= b) {
				Console.WriteLine(c);
			}
		}
	}
}
```
When the above code is compiled and executed, it produces the following result:

5

5

5

To solve the Task, use the if-else statement. 

Code sample:
```csharp
using System;

namespace Statement {
    class Program {
        static void Main(string[] args) {
            int a = int.Parse(Console.ReadLine());
            int b = int.Parse(Console.ReadLine());
            int c = int.Parse(Console.ReadLine());
            if (a >= b && a >= c) 
            {
                Console.WriteLine(a);
            } 
            else if (b >= c) 
            {
                Console.WriteLine(b);
            } 
            else 
            {
                Console.WriteLine(c);
            }
        }
    }
}
```

## 7. Write a program that accepts an integer a from the user then checks whether a is in the range [10, 100] or not.

If a is in the range [10, 100], print the following line on the screen:

{P} is in the range [10, 100]

If a is not in the range, print the following line on the screen: :

{P} is not in the range [10, 100]

where {P} is the value of a.

Note: if x is in the range [10, 100], it means 10 ≤ x ≤ 100.

For example, if you enter the following value:

55

the code will produce the following result:

55 is in the range [10, 100]

Instruction

Note: You cannot write if (10 <= a <= 100) to check whether a is in the range [10, 100] or not, use the logical AND operator (&&) to solve the task. 

Code sample:
```csharp
using System;

namespace Statement {
    class Program {
        static void Main(string[] args) {
            int a = int.Parse(Console.ReadLine());
            if (a >= 10 && a <= 100) 
            {
                Console.WriteLine(a + " is in the range [10, 100]");
            } 
            else 
            {
                Console.WriteLine(a + " is not in the range [10, 100]");
            }
        }
    }
}
```

## 8. Write a program that accepts the test score of a student (knowing that the valid score is greater than or equal to 0 and less than or equal to 10) from the user and checks whether the entered score is valid or not.

If the score is valid, print the following line on the screen:

The score is valid

If the score is invalid, print the following line on the screen:

The score is not valid

Theory

In this lesson, you can use the if statement and the logical AND operator (&&) or use the if statement and the logical OR operator (||) instead. The logical OR operator is used to check if one of the expressions is correct or not, if an expression is correct, the code within the if statement will be executed (for logical AND operator, all expressions must be correct then the code within the if statement will be executed). For example, to check whether variable score is less than 0 or greater than 10 or not, do the following:
```csharp
if (score < 0 || score > 10) {
	// If score is less than 0 or greater than 10, the code in this statement will be executed
}
```
Now you can use the logical AND (&&) or OR (||) operators to solve the Task.

Instruction

Code sample using the OR operator (||):
```csharp
using System;

namespace Statement {
    class Program {
        static void Main(string[] args) {
            int score = int.Parse(Console.ReadLine());
            if (score < 0 || score > 10) {
                Console.WriteLine("The score is not valid");
            } else {
                Console.WriteLine("The score is valid");
            }
        }
    }
}
```
Code sample using the AND operator (&&):
```csharp
using System;

namespace Statement {
    class Program {
        static void Main(string[] args) {
            int score = int.Parse(Console.ReadLine());
            if (score >= 0 && score <= 10) 
            {
                Console.WriteLine("The score is valid");
            }
            else
            {
                Console.WriteLine("The score is not valid");
            }
        }
    }
}
```

## 9. Write a program that accepts 3 integers a, b, c from the user then checks whether a, b, c (in this order) can make an increasing numeric sequence.

If a ≤ b and b ≤ c, print the following line:

increasing

If a ≥ b and b ≥ c, print the following line:

decreasing

If a, b, c are not in the 2 cases above, print the following line:

neither increasing nor decreasing order

Instruction

Use if, else if and else with the greater than or equal to operator (>=)

Code sample:
```csharp
using System;

namespace Statement {
    class Program {
        static void Main(string[] args) {
            int a = int.Parse(Console.ReadLine());
            int b = int.Parse(Console.ReadLine());
            int c = int.Parse(Console.ReadLine());
            if (a <= b && b <= c) 
            {
                Console.WriteLine("increasing");
            } 
            else if (a >= b && b >= c) 
            {
                Console.WriteLine("decreasing");
            } 
            else 
            {
                Console.WriteLine("neither increasing nor decreasing order");
            }
        }
    }
}
```