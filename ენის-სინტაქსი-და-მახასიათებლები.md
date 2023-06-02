# სინტაქსი

### Booleans
Booleans are either ჭეშმარიტი or მცდარი.

Example:
```
ფუნქცია მთავარი() {
  მაჩვენე ჭეშმარიტი
  მაჩვენე მცდარი
}
```
Output:
```
true
false
```

### Numerals
Numerals support bases (e.g., decimal, binary, octal, or hexadecimal) and exponential notation.

Example:
```
ფუნქცია მთავარი() {
  მაჩვენე 01 1010 # binary
  მაჩვენე 07 12 # octal
  მაჩვენე 0f A # hexadecimal
  მაჩვენე 1e3 # exponential notation
}
```
Output:
```
10
10
10
1000
```

### Strings
Strings are enclosed in either double quotes or single quotes. special characters are escaped automatically. Strings can be concatenated using the + operator.

Example:
```
ფუნქცია მთავარი() {
  ა = "გამარჯობა"
  მაჩვენე ა + " სამყარო"
}
```
Output:
```
გამარჯობა სამყარო
```

### Function declaration
Functions are declared using the ფუნქცია keyword, followed by the function name, a list of parameters enclosed in parentheses, and a block of code.

Example:
```
ფუნქცია მთავარი() {
  დააბრუნე ჭეშმარიტი
}
```
Result:
```
true
```

### Function call
Functions are called using the function name, followed by a list of arguments enclosed in parentheses.

Example:
```
ფუნქცია ფაქტორიალი(ნ = 6) {
  თუ ნ != 0 {
      დააბრუნე ნ * ფაქტორიალი(ნ - 1)
  } თუარა {
      დააბრუნე 1
  }
}
ფუნქცია მთავარი() {
    დააბრუნე ფაქტორიალი()
}
```
Result:
```
720
```

### Variables
variables are assigned using variable name, an equals sign, and the new value.

Example:
```
ფუნქცია მთავარი() {
  ა = 1
  მაჩვენე ა
}
```
Output:
```
1
```

### Return
the return keyword is used to return a value from a function. It can also have an expression.

Example:
```
ფუნქცია მთავარი() {
  დააბრუნე 1 + 1
}
```
Result:
```
2
```

### Arrays
when creating an array you use ახალი keyword. Followed by open and close brackets; inside the brackets you can put any value you want to indicate the size. Finally it has default value. Array indexing starts from 1** not 0 like in most programming languages.

Example:
```
ფუნქცია მთავარი() {
  მასივი = ახალი[5] 0
  მასივი[1] = 1
  მაჩვენე მასივი
}
```
Output:
```
[1, 0, 0, 0, 0]
```
We can create multidimensional arrays by nesting arrays.
Example:
```
ფუნქცია მთავარი() {
  მასივი = ახალი[2][2] 0
  მასივი[1][1] = 1
  მასივი[1][2] = 2
  მასივი[2][1] = 3
  მაჩვენე მასივი
}
```
Output:
```
[
 [1, 2],
 [3, 0]
]
```

### If statements
თუ, თუარა, and თუარადა are used for conditional execution. Expressions doesn't need to be surrounded by parentheses. The body of each branch must be surrounded by curly braces.

Example:
```
ფუნქცია მთავარი() {
  ციფრი = 5
  თუ ციფრი > 0 {
    მაჩვენე ციფრი
  } თუარადა ციფრი < 0 {
    მაჩვენე "ციფრი ნაკლებია ნულზე"
  } თუარა {
    მაჩვენე "ციფრი არის ნული"
  }
}
```
Output:
```
5
```

### While statements
სანამ is used for while looping.

Example:
```
ფუნქცია მთავარი() {
  ციფრი = 5
  სანამ ციფრი > 0 {
    მაჩვენე ციფრი
    ციფრი = ციფრი - 1
  }
}
```
Output:
```
5
4
3
2
1
```

### Shell Commands
ბრძანება or $ is used for executing shell commands.

Example:
```
ფუნქცია მთავარი() {
  ბრძანება "echo გამარჯობა, მსოფლიო!"
}
```
Output:
```
გამარჯობა, მსოფლიო!
```
or
```
ფუნქცია მთავარი() {
  $ "echo გამარჯობა, მსოფლიო!"
}
```
Output:
```
გამარჯობა, მსოფლიო!
```

### Print
მაჩვენე or @ is used for printing.

Example:
```
ფუნქცია მთავარი() {
  მაჩვენე "გამარჯობა, მსოფლიო!"
}
```
Output:
```
გამარჯობა, მსოფლიო!
```
or
```
ფუნქცია მთავარი() {
  @ "გამარჯობა, მსოფლიო!"
}
```
Output:
```
გამარჯობა, მსოფლიო!
```

### Comments
single-line comments start with # and continue until the end of the line. Multi-line comments start with #{ and end with #}.

Example:
```
ფუნქცია მთავარი() {
  მაჩვენე "გამარჯობა, მსოფლიო!" # This is a comment.
  #{
    This is a multi-line comment.
    This is a comment.
  #}
}
```
Language rules:

### Array indexing
Array indexing starts from 1 not 0 like in most programming languages.

### Statement
Statemenet separator ";" is optional. Statements are separated by newlines.

### Identifier
identifiers are allowed to contain the letters ა-ჰ, the digits 0-9, and underscores. Identifiers must start with a letter or an underscore. Identifiers are case-sensitive.
For Example: ცვლადი, ცვლადი_2, ცვლადი2, _ცვლადი, _ცვლადი2

### Numeral base notation
Digits 0-9 are used in numerals. Indicate non-decimal bases using "0val", with val ranging from 0-9 and a-z. 
Examples: 
- "123" - Decimal for 123.
- "00 1" - Binary for 1.
- "01 10" - Base 2 for 2.
- "02 11" - Base 3 for 4.
- "0e 13" - Base 15 for 18.
- "0f 14" - Base 16 for 20.
Octal, Hexadecimal, and Binary can be represented as:
- "07 21" - Octal for 7.
- "0f 210" - Hexadecimal for 15.
- "01 10" - Binary for 2.
Or in a format with "b":
- "10 b2" - Binary for 2.
- "170 b8" - Octal for 120.
- "FF00 b16" - Hexadecimal for 65280.

### Numeral exponent notation
Exponential notation represents scientific numbers. It includes a base, "e" (lowercase or uppercase), and an exponent.
Examples:
"1e2" or "1E2" - Equals 1 * 10^2.
"1e-2" - Equals 1 * 10^-2.

### Operators
Ena includes these operators:
- Arithmetic: +, -, *, /, %, ^
- Comparison: <, <=, >, >=, ==, !=
- Logical: &&, ||, და, ან, !

Operator precedence from low to high:
- Logical: &&, || (და, ან)
- Comparison: <, <=, >, >=, ==, !=
- Not: !
- Addition, subtraction: +, -
- Multiplication, division, modulo: *, /, %
- Unary minus: -
- Exponentiation: ^

### Falsy values
Falsy values are მცდარი, 0, and nil. All other values are truthy.

### Assignemnts
Addition assignemnts, subtraction assignemnts, multiplication assignemnts, division assignemnts, and modulus assignemnts are not allowed. Use the following instead: ა = ა + 1, ა = ა - 1, ა = ა * 1, ა = ა / 1, ა = ა % 1.

### Increment and decrement
Increment and decrement operators are not allowed. Use the following instead: ა = ა + 1, ა = ა - 1.

### Structured programming
Structured programming is enforced. This means that all code must be written inside functions. It has entrypoint function მთავარი which is called when the program starts. Entrypoint function doesn't take any parameters.
Example:
```
ფუნქცია მთელი_რიცხვი() {
    დააბრუნე ჭეშმარიტი
}
ფუნქცია მთავარი() {
    მთელი_რიცხვი()
}
```

### Todo
- local and global variables
- scopes
- abscence of value