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