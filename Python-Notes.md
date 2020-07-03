# Python Notes

## Function

A function is a block of code that does some useful work for you, e.g. prints a text. 
In some sense, a function is a subprogram that can be reused within your programs. 
When the name of a function is followed by parentheses, it means that it was called to get the result.

## PEP8

### Using quotes convention

Use double quotes if your string contains single quotes, for example, "You're doing great!"
Use single quotes if your string contains double quotes, for example, 'Have you read "Hamlet"?'
do NOT mix two styles in one literal, for example, something like "string!' is NOT correct

### Avoid extra spaces
Sometimes you may add some spaces even if you don't really need it. This will reduce the readability of your code.

Avoid extra spaces within parentheses.
```
Good:print('Hello!')
Bad:print( 'Hello!' )
```
Avoid an extra space before an open parenthesis.
```
Good:print('some text')
Bad:print ('some text')
```
most importantly, be consistent in your use!

### Code style convention

To define `variable` use `lowercase and underscores` to split words. Even if it's an abbreviation.
```
http_response  # yes!
httpresponse   # no
myVariable     # no, that's from Java
```
To define a `constant`, it's common to write its name in `ALL CAPITAL LETTERS` and, again, separate words with `underscores`.
```
SPEED_OF_LIGHT = 299792458
```
Choose a name that makes sense. The variable name must be readable and descriptive and should explain to the reader what sort of values will be stored in it.
```
score  # yes!
s      # no
 
count  # yes!
n      # no
```
Don't use too generic names. Try to choose a name that will explain the meaning of the variable. But don't make it too wordy. 1-3 words are usually enough.
```
http_response                  # yes!
var1                           # no
http_response_from_the_server  # no, some words can be dropped
```
If a word is long, try to find the most common and expected short form to make it be guessed easily later.
```
output_file_path  # yes!
fpath             # no
output_flpth      # no
```
Avoid names from the built-in types list.
```
str = 'Hello!'  # no, because in the further code you can't use str type as it'
```

## Multiple lines 

You can also write multi-line strings in Python, and to do that you need to use triple quotes on each side of the string literal.
`Example:`
```
print("""This
is
a
multi-line
string""")
```

## Type Casting

The process of converting a value to another type is also called type casting
Example.
```` 
raw_age = "22"
print(type(raw_age))  # <class 'str'>
age = int(raw_age)
print(type(age))  # <class 'int'>
````
string containing float numbers cannot be converted to int directly. Change to float then to int. But str with int number can be converted to float directly

## Arithmetic Operation

Four arithmetic operation. Double slash(//) used for integer division. Error if try to divide by zero.
Reminder of division to find of even or odd number

`Examples:`
```
print(7 % 2)  # 1, because 7 is an odd number
print(8 % 2)  # 0, because 8 is an even number
```   
```
# Divide the number by itself
print(4 % 4)     # 0
# At least one number is a float
print(11 % 6.0)  # 5.0
# The first number is less than the divisor
print(55 % 77)   # 55
# With negative numbers, it preserves the divisor sign
print(-11 % 5)    # 4. 5 is positive so reminder is positive.
print(11 % -5)    # -4 5 is negative so reminder is negative.
```
  
Exponention means to the power
`Example:`
```
print(10 ** 2)  # 100
```

## Operation priority

To sum up, there is a list of priorities for all considered operations:
* parentheses
* power
* unary minus
* multiplication, division, and remainder
* addition and subtraction
    
In case of same priority operations, Python follows a left-to-right operation convention from mathematics

## PEP on binary operation

surround a binary operator with a single space on both sides
`Example:`
```
number=30+12      # No!
number = 30 + 12  # It's better this way
```  
## Knuth's style

formulas always break before binary operations
`Yes: easy to match operators with operands`
```
income = (gross_wages
              + taxable_interest
              + (dividends - qualified_dividends)
              - ira_deduction
              - student_loan_interest)

```
## Boolean logic

* True False value
* 3 boolean operators
* 2 binay operators; and & or, 1 unary operator; not

And operator:
```
* a = True and True    # True
* b = True and False   # False
* c = False and False  # False
* d = False and True   # False
```
OR operator:
```
* a = True or True    # True
* b = True or False   # True
* c = False or False  # False
* d = False or True   # True
```

NOT operator:
```
* to_be = True           # to_be is True
* not_to_be = not to_be  # not_to_be is False
```
   
Here are the operators in order of their priorities: not, and, or. So, not is considered first, than and, finally or.
```
print(False or not False)  # True
```

### Truthy and Falsy Values

When used with logical operators, values of non-boolean types, such as integers or strings, are called truthy or falsy
It depends on whether they are interpreted as True or False.

`The following values are evaluated to False in Python:`
* constants defined to be false: None and False,
* zero of any numeric type: 0, 0.0,
* empty sequences and containers: "", [], {}.
* Anything else generally evaluates to True
     
`Example: Falsy;`
``` 
print(0.0 or False)  # False
print(False and "")  # False
```

`Truthy;`
```
* # `and` has a higher priority than `or`
* truthy_integer = False or 5 and 100  # 100
```

The operators or and and return one of their operands, not necessarily of the boolean type. But, not always returns a boolean value.
`Example: `
```
tricky = not (False or '')  # True
```

## Short-circuit evaluation

The second operand in such an expression is evaluated only if the first one is not sufficient to evaluate the whole expression.
* x and y returns x if x is falsy; otherwise, it evaluates and returns y.
* x or y returns x if x is truthy; otherwise, it evaluates and returns y.

For instance:
```
# division is never evaluated, because the first argument is True
lazy_or = True or (1 / 0)  # True
 
# division is never evaluated, because the first argument is False
lazy_and = False and (1 / 0)  # False
```
## Escape sequences
Escaping is using backslashes(\) to be able to use quotes(',") inside a string

* Backslashes to escape quotes
```
print('deleted\b sign')  # delete sign
```
* \t – horizontal tabulation
* \v – vertical tabulation
* \n – newline.
```
print('Hello \nWorld!') #new line
Hello
World!
```
len() of string with escaping character included in it includes in its counting.

## Comparison operators
Comparison or relation operations let you compare two values and determine the relation between them. There are ten comparison operators in Python:

* `<` strictly less than
* `<=` less than or equal
* `>` strictly greater than
* `>=` greater than or equal
* `==` equal
* `!=` not equal
* `is` object identity
* `is not` negated object identity
* `in` membership
* `not in` negated membership.

The `result` of applying these operators is `always bool`. The following sections focus on the first six operators, but you can find more details about identity and membership testing in the next topics.
```
a = 5
b = -10
c = 15
 
result_1 = a < b   # False
result_2 = a == a  # True
result_3 = a != b  # True
result_4 = b >= c  # False
```
Any expression that returns integer is a valid comparison operand too:
```
calculated_result = a == b + c  # True
```
Comparison chaining - joining logical operators.
```
#joining example 
x = -5
y = 10
z = 12 
result = x < y and y <= z  # True

#chaining example
x < y <= z # same as above but y is evaluated only once
```

## String Formatting
### The str. format() method
The operation of the method is already described in its name: in the string part, we introduce curly braces as placeholders for variables enlisted in the format part:
```
print('Mix {}, {} and a {} to make an ideal omelet.'.format('2 eggs', '30 g of milk', 'pinch of salt'))
```
Output:
```
Mix 2 eggs, 30 g of milk and a pinch of salt to make an ideal omelet.
```
Changing positions:
```
print('{0} in the {1} by Frank Sinatra'.format('Strangers', 'Night'))
print('{1} in the {0} by Frank Sinatra'.format('Strangers', 'Night'))

outputs:
Strangers in the Night by Frank Sinatra
Night in the Strangers by Frank Sinatra
```
can also use keywords to make such string more readable
```
print('The {film} at {theatre} was {adjective}!'.format(film='Lord of the Rings',
                                                        adjective='incredible',
                                                        theatre='BFI IMAX'))
Output:
The Lord of the Rings at BFI IMAX was incredible!
```
Also, you can combine both positional and keyword arguments:
```
print('The {0} was {adjective}!'.format('Lord of the Rings', adjective='incredible'))
# The Lord of the Rings was incredible!
```
Keep tabs on the order of your arguments, though:
```
print('The {0} was {adjective}!'.format(adjective='incredible', 'Lord of the Rings'))
# SyntaxError: positional argument follows keyword argument
```
### Formatted string literals
Formatted string literals (or, simply, f-strings) are used to embed the values of expressions inside string literals
```
name = 'Elizabeth II'
title = 'Queen of the United Kingdom and the other Commonwealth realms'
reign = 'the longest-lived and longest-reigning British monarch'
f'{name}, the {title}, is {reign}.'
```
can also use different formatting specifications with f-literals, for example rounding decimals would look like this:
```
hundred_percent_number = 1823
needed_percent = 16
needed_percent_number = hundred_percent_number * needed_percent / 100
 
print(f'{needed_percent}% from {hundred_percent_number} is {needed_percent_number}')
# 16% from 1823 is 291.68
 
print(f'Rounding {needed_percent_number} to 1 decimal place is {needed_percent_number:.1f}')
# Rounding 291.68 to 1 decimal place is 291.7
```

## Changing Strings

First string is assigned to a variable then a changing method is called having string inside a parenthesis
a list of common string methods of that kind:
* `str.replace(old, new[, count])` replaces all occurrences of the `old` string with the `new` one. The `count` parameter is optional, and if specified, only the first `count` occurrences are replaced in the given string.
* `str.upper()` converts all characters of the string to the upper case.
* `str.lower()` converts all characters of the string to the lower case.
* `str.title()` converts the first character of each word to upper case.
* `str.swapcase()` converts upper case to lower case and vice versa.
* `str.capitalize()` changes the first character of the string to the title case and the rest to the lower case.

## "Editing" a string

* `str.lstrip([chars])` removes the leading characters (i.e. characters from the left side). If the argument chars isn’t specified, leading whitespaces are removed.
* `str.rstrip([chars])` removes the trailing characters (i.e. characters from the right side). The default for the argument chars is also whitespace.
* `str.strip([chars])` removes both the leading and the trailing characters. The default is whitespace.

## Identity testing
### Many copies of equal values
```
a = [1, 2, 3]
b = [1, 2, 3]
c = a
print(a)  # [1, 2, 3]
print(b)  # [1, 2, 3]
print(c)  # [1, 2, 3]
```
After Modification
```
a = [1, 2, 3]
b = [1, 2, 3]
c = a
a[0] = 5
print(a)  # [5, 2, 3] - changed
print(b)  # [1, 2, 3] - didn't change
print(c)  # [5, 2, 3] - also changed
```

## Search in a string
Membership testing
```
print("apple" in "pineapple")  # True
print('' not in "lemon")  # False
```
Boolean search in a string
```
email = "email_address@something.com"
print(email.startswith("www."))          # False
print(email.endswith("@something.com"))  # True
```
Start and end in given position

## Datetime module
The `datetime` module has several classes that make working with time easy:

`datetime.date` represents standard date;
`datetime.time` represents standard time, independent from the date;
`datetime.timedelta` represents the difference between two points in time;
`datetime.tzinfo` represents timezones;
`datetime.datetime` represents both time and date together.

### datetime.datetime
```
import datetime
vostok_1 = datetime.datetime(1961, 4, 12, 6, 7)
print(vostok_1)  # 1961-04-12 06:07:00
print(vostok_1.time())  # 06:07:00
print(vostok_1.date())  # 1961-04-12
```
current time and date
```
print(datetime.datetime.now())  # 2019-09-12 17:18:23.620734
print(datetime.datetime.today())  # 2019-09-12 17:18:23.625716
```

## Datetime parsing and formatting
Dealing with different date formats


## List
```
List_ = ['apple', 'orange', 'mango']
Listofwords = list('Dipendra')
len(list)
empty_list = []
empty_list2 = ()
```

## Indexes
List
```
colors = ['red', 'green', 'blue']
first_elem = colors[0]   # 'red'
```
String
```
pet = "cat"
first_char = pet[0]   # 'c'
```
When using indexes, it's important to stay within the range of your sequence: you'll get an error `(called IndexError)`

```
colors = ['red', 'green', 'blue']
pet = "cat"
print(colors[3])  # IndexError: list index out of range
print(pet[3])     # IndexError: string index out of range
```
Changing Element of list and string
List element can be changed but not string
```
colors = ['red', 'green', 'blue']
colors[1] = 'white'
print(colors)  # ['red', 'white', 'blue']

pet = "cat"
pet[0] = "b"
# TypeError: 'str' object does not support item assignment
```
Negative indexes
```
colors = ['red', 'green', 'blue']
last_elem = colors[-1]    # 'blue
pet = "cat"
second_char = pet[-2]  # 'a'
```
## Slicing
getting elements from a particular section by their indexes. This is called slicing
```
fib_nums = [0, 1, 1, 2, 3, 5, 8, 13, 21]
print(fib_nums[2:5])  # [1, 2, 3]
```
The full syntax for slicing looks like this:
```
sequence[start:stop:step]  # from start to end-1, by step
```
This statement produces a slice of the sequence where `start` is an index of the first needed element (the element is included in the slice) and `stop` is an index of the last element (the element is not included in the slice), `step` is an interval between elements to be chosen.

In the case the start stop and step not specified returns values without any constraints.

Can also use on string inside a list value
```
snakes = ['python', 'cobra', 'viper']
print(snakes[:2])     # ['python', 'cobra']
print(snakes[0][:2])  # py
```
Negative Index
```
pets = ['dog', 'cat', 'parrot', 'gecko']
print(pets[-2:])   # ['parrot', 'gecko']
print(pets[:-2])   # ['dog', 'cat']
print(pets[::-1])  # ['gecko', 'parrot', 'cat', 'dog']
print(pets[::-2])  # ['gecko', 'cat']
```
## For loop
If the for range defined it takes the value as last
for loop for list 
```
a = int(input())
l = []
for _i in range(a):
    b = int(input())
    l.append(b)
for k in l:
    if k % 7 == 0:
        print(k ** 2)
```






















































