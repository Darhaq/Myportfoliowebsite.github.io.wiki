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