Welcome to the Myportfoliowebsite.github.io wiki!

## 1. Write a program that accepts an integer n then displays all the numbers from 1 to n on the screen, which are separated by space.

For example, if you enter 10 from the keyboard, the program will produce the following result:

1 2 3 4 5 6 7 8 9 10 

Theory

Use for loop to solve this task. To understand what for loop is, see the examples below.

Example 1: Write a program to print numbers from 1 to 5 using for loop:
```csharp
using System;

namespace Loop {
    class Program {
        static void Main(string[] args) {
            // i++ equivalent to i = i + 1 and i += 1
            for (int i = 1; i <= 5; i++) {
                Console.Write(i + " ");
            }
        }
    }
}
```
When the above code is compiled and executed, it produces the following result:

1 2 3 4 5 

Note:

- In previous lessons, we learned that Console.WriteLine() method is used when you want the result in separate lines.

- In the code above, Console.Write() method gives the result in one line. 

Example 2: Write a program to print numbers from 10 to 1 using for loop:
```csharp
using System;

namespace Loop {
    class Program {
        static void Main(string[] args) {
            // i-- equivalent to i = i -1 and i -= 1
            for (int i = 10; i >= 1; i--) {
                Console.Write(i + " ");
            }
        }
    }
}
```
When the above code is compiled and executed, it produces the following result:

10 9 8 7 6 5 4 3 2 1

Example 3: Write a program to print all even numbers from 0 to 100 using for loop:
```csharp
using System;

namespace Loop {
    class Program {
        static void Main(string[] args) {
            // i += 2 equivalent to i = i + 2
            for (int i = 0; i <= 100; i += 2) {
                Console.Write(i + " ");
            }
        }
    }
}
```
When the above code is compiled and executed, it produces the following result:

2 4 6 8 10 12 14 16 18 20 22 24 26 28 30 32 34 36 38 40 42 44 46 48 50 52 54 56 58 60 62 64 66 68 70 72 74 76 78 80 82 84 86 88 90 92 94 96 98 100

The flow of control of a for loop:
```csharp
using System;

namespace Loop {
    class Program {
        static void Main(string[] args) {
            for (int i = 1; i <= 5; i++) {
                Console.Write(i + " ");
            }
        }
    }
}
```
Step 1: Declare an integer variable i and assign value 1 to i

Step 2: If i <= 5, the code block inside for loop, which is Console.Write(i + " ");, will be executed. If i <= 5 is false, the code stops here and not goes to step 3.

Step 3: i increases by 1 unit. Back to step 2 (i++ means i = i + 1 or i += 1).

Now you can return to the Task and solve it or refer to the instruction below.

Instruction

Code sample:
```csharp
using System;

namespace Loop {
    class Program {
        static void Main(string[] args) {
            int n = int.Parse(Console.ReadLine());
            for (int i = 1; i <= n; i++) {
                Console.Write(i + " ");
            }
        }
    }
}
```

## 2. Write a program that accepts two integers a and b from the user and displays all numbers from a to b (including a and b) on the screen.

For example, if a = 5, b = 9, the code will produce the following result:

5 6 7 8 9
 
Instruction

Code sample:
```csharp
using System;

namespace Loop {
    class Program {
        static void Main(string[] args) {
            int a = int.Parse(Console.ReadLine());
            int b = int.Parse(Console.ReadLine());
            for (int i = a; i <= b; i++) {
                Console.Write(i + " ");
            }
        }
    }
}
```

## 3. Write a program that accepts an integer n from the user then displays all numbers from n to -n in descending order.

For example, if n = 5, the code will produce the following result:

5 4 3 2 1 0 -1 -2 -3 -4 -5

Instruction

Code sample:
```csharp
using System;

namespace Loop {
    class Program {
        static void Main(string[] args) {
            int n = int.Parse(Console.ReadLine());
            for (int i = n; i >= -n; i--) {
                Console.Write(i + " ");
            }
        }
    }
}
```

## 4. Write a program that accepts two integers a and b from the user and displays the sum of all the numbers from a to b on the screen:

For example, if a = 5, b = 9, the program will produce the following result:

35

Because 5 + 6 + 7 + 8 + 9 = 35

Instruction

Code sample:
```csharp
using System;

namespace Loop {
    class Program {
        static void Main(string[] args) {
			int a = int.Parse(Console.ReadLine());
			int b = int.Parse(Console.ReadLine());
			int answer = 0;
			for (int i = a; i <= b; i++) {
				// answer += i means answer = answer + i
				answer += i;
			}
			Console.WriteLine(answer);
		}
    }
}
```

## 5. Write a program that accepts an integer n from the user and displays the sum of all odd numbers from 0 to n on the screen.

For example, if n = 7, the program will produce the following result:

16

Because 1 + 3 + 5 + 7 = 16

Instruction

Code sample:
```csharp
using System;

namespace Loop {
    class Program {
        static void Main(string[] args) {
			int n = int.Parse(Console.ReadLine());
			int answer = 0;
			for (int i = 0; i <= n; i++) {
				if (i % 2 != 0) { //In each iteration, the program checks if the current value of 'i' is odd by using the condition i % 2 != 0. The modulus operator % calculates the remainder when 'i' is divided by 2.
//If the remainder is not 0 (i.e., 'i' is not divisible by 2), then 'i' is an odd number. If 'i' is odd, the current value of 'i' is added to the answer using answer += i, which means "add 'i' to the current value of answer."
					answer += i;
				}
			}
			Console.WriteLine(answer);
		}
    }
}
```

## 6. Write a program that accepts two integers a and b from the user and prints all the numbers from a to b, which are divisible by 3:

For example, if a = 1, b = 20, the program will produce the following result:

3 6 9 12 15 18

Instruction

To check whether i is divisible by 3 or not, use the statement below:
```csharp
if (i % 3 == 0) {
	Console.WriteLine("i is divisible by 3");
}
```
Code sample:
```csharp
using System;

namespace Loop {
    class Program {
        static void Main(string[] args) {
            int a = int.Parse(Console.ReadLine());
			int b = int.Parse(Console.ReadLine());
			for (int i = a; i <= b; i++) {
				if (i % 3 == 0) {
					Console.Write(i + " ");
				}
			}
		}
    }
}
```


## 7. Write a program that accepts an integer n from the user and displays the result of n! on the screen.

For example, if n = 5, the program will display on the screen as below:

120

Because 1 * 2 * 3 * 4 * 5 = 120.

Instruction

Code sample:
```csharp
using System;

namespace Loop {
    class Program {
        static void Main(string[] args) {
			int n = int.Parse(Console.ReadLine());
			int answer = 1;
			for (int i = 1; i <= n; i++) {
				// answer *= i means answer = answer * i;
				answer *= i;
			}
			Console.Write(answer);
		}
    }
}
```

## 8. Write a program that accepts an integer n from the user and prints the divisors of n where n > 0.

For example, if n = 12, the screen will display as below:

1 2 3 4 6 12

Instruction

Code sample:
```csharp
using System;

namespace Loop {
    class Program {
        static void Main(string[] args) {
			int n = int.Parse(Console.ReadLine());
            for (int i = 1; i <= n; i++){
                if (n % i == 0){
                    Console.Write(i + " ");
                }
            }
	}
    }
}
```
