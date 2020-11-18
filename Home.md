[**GNU Make Standard Library**]{.s1}

[The GNU Make Standard Library (GMSL) is a collection of functions
implemented using native GNU Make functionality that provide list and
string manipulation, integer arithmetic, associative arrays, stacks, and
debugging facilities.  The GMSL is released under the BSD License.]{.s1}

[]{.s1}\

[[\[Project Page\]](http://sourceforge.net/projects/gmsl/)]{.s2}[
[[\[Download\]]{.s4}](http://sourceforge.net/project/showfiles.php?group_id=129887)
[[\[Discussion
Forum\]]{.s4}](http://sourceforge.net/forum/forum.php?forum_id=443916)]{.s3}

[**Using GMSL**]{.s1}

[The two files needed are ]{.s1}[gmsl]{.s5}[ and
]{.s1}[\_\_gmsl]{.s5}[.  To include the GMSL in your Makefile do]{.s1}

[include gmsl]{.s1}

[gmsl]{.s5}[ automatically includes]{.s1}[ \_\_gmsl]{.s5}[.  To check
that you have the right version of ]{.s1}[gmsl]{.s5}[ use the
]{.s1}[gmsl\_compatible]{.s5}[ function (see below). The current version
is ]{.s1}[1 1 9]{.s5}[.]{.s1}

[]{.s1}\

[The GMSL package also includes a test suite for GMSL.  Just run
]{.s1}[make -f gmsl-tests]{.s5}[.]{.s1}

[**Logical Operators**]{.s1}

[GMSL has boolean \$(true) (a non-empty string) and \$(false) (an empty
string).  The following operators can be used with those
variables.]{.s1}

[]{.s1}\

[]{.s1}\

[**not**]{.s1}

[]{.s1}\

[Arguments: A boolean value]{.s1}

[Returns:   Returns \$(true) if the boolean is \$(false) and vice
versa]{.s1}

[]{.s1}\

[**and**]{.s1}

[]{.s1}\

[Arguments: Two boolean values]{.s1}

[Returns:   Returns \$(true) if both of the booleans are true]{.s1}

[]{.s1}\

[**or**]{.s1}

[]{.s1}\

[Arguments: Two boolean values]{.s1}

[Returns:   Returns \$(true) if either of the booleans is true]{.s1}

[]{.s1}\

[**xor**]{.s1}

[]{.s1}\

[Arguments: Two boolean values]{.s1}

[Returns:   Returns \$(true) if exactly one of the booleans is
true]{.s1}

[]{.s1}\

[**nand**]{.s1}

[]{.s1}\

[Arguments: Two boolean values]{.s1}

[Returns:   Returns value of \'not and\']{.s1}

[]{.s1}\

[**nor**]{.s1}

[]{.s1}\

[Arguments: Two boolean values]{.s1}

[Returns:   Returns value of \'not or\']{.s1}

[]{.s1}\

[**xnor**]{.s1}

[]{.s1}\

[Arguments: Two boolean values]{.s1}

[Returns:   Returns value of \'not xor\']{.s1}

[]{.s1}\

[**List Manipulation Functions**]{.s1}

[ A list is a string of characters; the list separator is a space.]{.s1}

[]{.s1}\

[]{.s1}\

[**first**]{.s1}

[]{.s1}\

[Arguments: 1: A list]{.s1}

[Returns:   Returns the first element of a list]{.s1}

[]{.s1}\

[**last**]{.s1}

[]{.s1}\

[Arguments: 1: A list]{.s1}

[Returns:   Returns the last element of a list]{.s1}

[]{.s1}\

[**rest**]{.s1}

[]{.s1}\

[Arguments: 1: A list]{.s1}

[Returns:   Returns the list with the first element removed]{.s1}

[]{.s1}\

[**chop**]{.s1}

[]{.s1}\

[Arguments: 1: A list]{.s1}

[Returns:   Returns the list with the last element removed]{.s1}

[]{.s1}\

[**map**]{.s1}

[]{.s1}\

[Arguments: 1: Name of function to \$(call) for each element of
list]{.s1}

[           2: List to iterate over calling the function in 1]{.s1}

[Returns:   The list after calling the function on each element]{.s1}

[]{.s1}\

[**pairmap**]{.s1}

[]{.s1}\

[Arguments: 1: Name of function to \$(call) for each pair of
elements]{.s1}

[           2: List to iterate over calling the function in 1]{.s1}

[           3: Second list to iterate over calling the function in
1]{.s1}

[Returns:   The list after calling the function on each pair of
elements]{.s1}

[]{.s1}\

[**leq**]{.s1}

[]{.s1}\

[Arguments: 1: A list to compare against\...]{.s1}

[           2: \...this list]{.s1}

[Returns:   Returns \$(true) if the two lists are identical]{.s1}

[]{.s1}\

[**lne**]{.s1}

[]{.s1}\

[Arguments: 1: A list to compare against\...]{.s1}

[           2: \...this list]{.s1}

[Returns:   Returns \$(true) if the two lists are different]{.s1}

[]{.s1}\

[**reverse**]{.s1}

[]{.s1}\

[Arguments: 1: A list to reverse]{.s1}

[Returns:   The list with its elements in reverse order]{.s1}

[]{.s1}\

[**uniq**]{.s1}

[]{.s1}\

[Arguments: 1: A list to deduplicate]{.s1}

[Returns:   The list with elements in order without duplicates]{.s1}

[]{.s1}\

[**length**]{.s1}

[]{.s1}\

[Arguments: 1: A list]{.s1}

[Returns:   The number of elements in the list]{.s1}

[]{.s1}\

[**String Manipulation Functions**]{.s1}

[A string is any sequence of characters.]{.s1}

[]{.s1}\

[]{.s1}\

[**seq**]{.s1}

[]{.s1}\

[Arguments: 1: A string to compare against\...]{.s1}

[           2: \...this string]{.s1}

[Returns:   Returns \$(true) if the two strings are identical]{.s1}

[]{.s1}\

[**sne**]{.s1}

[]{.s1}\

[Arguments: 1: A string to compare against\...]{.s1}

[           2: \...this string]{.s1}

[Returns:   Returns \$(true) if the two strings are not the same]{.s1}

[]{.s1}\

[**strlen**]{.s1}

[]{.s1}\

[Arguments: 1: A string]{.s1}

[Returns:   Returns the length of the string]{.s1}

[]{.s1}\

[**substr**]{.s1}

[]{.s1}\

[Arguments: 1: A string]{.s1}

[           2: Start offset (first character is 1)]{.s1}

[           3: Ending offset (inclusive)]{.s1}

[Returns:   Returns a substring]{.s1}

[]{.s1}\

[**split**]{.s1}

[]{.s1}\

[Arguments: 1: The character to split on]{.s1}

[           2: A string to split]{.s1}

[Returns:   Splits a string into a list separated by spaces at the
split]{.s1}

[           character in the first argument]{.s1}

[]{.s1}\

[**merge**]{.s1}

[]{.s1}\

[Arguments: 1: The character to put between fields]{.s1}

[           2: A list to merge into a string]{.s1}

[Returns:   Merges a list into a single string, list elements are
separated]{.s1}

[           by the character in the first argument]{.s1}

[]{.s1}\

[**tr**]{.s1}

[]{.s1}\

[Arguments: 1: The list of characters to translate
from[ ]{.Apple-converted-space}]{.s1}

[           2: The list of characters to translate to]{.s1}

[           3: The text to translate]{.s1}

[Returns:   Returns the text after translating characters]{.s1}

[]{.s1}\

[**uc**]{.s1}

[]{.s1}\

[Arguments: 1: Text to upper case]{.s1}

[Returns:   Returns the text in upper case]{.s1}

[]{.s1}\

[**lc**]{.s1}

[]{.s1}\

[Arguments: 1: Text to lower case]{.s1}

[Returns:   Returns the text in lower case]{.s1}

[]{.s1}\

[**Set Manipulation Functions**]{.s1}

[Sets are represented by sorted, deduplicated lists. To create a set
from a list use ]{.s1}[set\_create]{.s5}[, or start with the
]{.s1}[empty\_set]{.s5}[ and ]{.s1}[set\_insert]{.s5}[ individual
elements. The empty set is defined as ]{.s1}[empty\_set]{.s5}[.]{.s1}

[]{.s1}\

[]{.s1}\

[**set\_create**]{.s1}

[]{.s1}\

[Arguments: 1: A list of set elements]{.s1}

[Returns:   Returns the newly created set]{.s1}

[]{.s1}\

[**set\_insert**]{.s1}

[]{.s1}\

[Arguments: 1: A single element to add to a set]{.s1}

[           2: A set]{.s1}

[Returns:   Returns the set with the element added]{.s1}

[]{.s1}\

[**set\_remove**]{.s1}

[]{.s1}\

[Arguments: 1: A single element to remove from a set]{.s1}

[           2: A set]{.s1}

[Returns:   Returns the set with the element removed]{.s1}

[]{.s1}\

[**set\_is\_member**]{.s1}

[]{.s1}\

[Arguments: 1: A single element]{.s1}

[           2: A set]{.s1}

[Returns:   Returns \$(true) if the element is in the set]{.s1}

[]{.s1}\

[**set\_is\_not\_member**]{.s1}

[]{.s1}\

[Arguments: 1: A single element]{.s1}

[           2: A set]{.s1}

[Returns:   Returns \$(false) if the element is in the set]{.s1}

[]{.s1}\

[**set\_union**]{.s1}

[]{.s1}\

[Arguments: 1: A set]{.s1}

[           2: Another set]{.s1}

[Returns:   Returns the union of the two sets]{.s1}

[]{.s1}\

[**set\_intersection**]{.s1}

[]{.s1}\

[Arguments: 1: A set]{.s1}

[           2: Another set]{.s1}

[Returns:   Returns the intersection of the two sets]{.s1}

[]{.s1}\

[**set\_is\_subset**]{.s1}

[]{.s1}\

[Arguments: 1: A set]{.s1}

[           2: Another set]{.s1}

[Returns:   Returns \$(true) if the first set is a subset of the
second]{.s1}

[]{.s1}\

[**set\_equal**]{.s1}

[]{.s1}\

[Arguments: 1: A set]{.s1}

[           2: Another set]{.s1}

[Returns:   Returns \$(true) if the two sets are identical]{.s1}

[]{.s1}\

[**Integer Arithmetic Functions**]{.s1}

[Integers are represented by lists with the equivalent number of x\'s. 
For example the number 4 is x x x x.  The maximum integer that the
library can handle as *input* (i.e. as the argument to a call to
]{.s1}[int\_encode]{.s5}[) is 65536. There is no limit on integer size
for internal computations or output.]{.s1}

[]{.s1}\

[The arithmetic library functions come in two forms: one form of each
function takes integers as arguments and the other form takes the
encoded form (x\'s created by a call to ]{.s1}[int\_encode]{.s5}[).  For
example, there are two plus functions: ]{.s1}[plus]{.s5}[ (called with
integer arguments and returns an integer) and ]{.s1}[int\_plus]{.s5}[
(called with encoded arguments and returns an encoded result).]{.s1}

[]{.s1}\

[plus]{.s5}[ will be slower than ]{.s1}[int\_plus]{.s5}[ because its
arguments and result have to be translated between the x\'s format and
integers.  If doing a complex calculation use the ]{.s1}[int\_\*]{.s5}[
forms with a single encoding of inputs and single decoding of the
output.  For simple calculations the direct forms can be used.]{.s1}

[]{.s1}\

[]{.s1}\

[**int\_decode**]{.s1}

[]{.s1}\

[Arguments: 1: A number of x\'s representation]{.s1}

[Returns:   Returns the integer for human consumption that is
represented]{.s1}

[           by the string of x\'s]{.s1}

[]{.s1}\

[**int\_encode**]{.s1}

[]{.s1}\

[Arguments: 1: A number in human-readable integer form]{.s1}

[Returns:   Returns the integer encoded as a string of x\'s]{.s1}

[]{.s1}\

[**int\_plus**]{.s1}

[]{.s1}\

[Arguments: 1: A number in x\'s representation]{.s1}

[           2: Another number in x\'s represntation]{.s1}

[Returns:   Returns the sum of the two numbers in x\'s
representation]{.s1}

[]{.s1}\

[**plus (wrapped version of int\_plus)**]{.s1}

[]{.s1}\

[Arguments: 1: An integer]{.s1}

[           2: Another integer]{.s1}

[Returns:   Returns the sum of the two integers]{.s1}

[]{.s1}\

[**int\_subtract**]{.s1}

[]{.s1}\

[Arguments: 1: A number in x\'s representation]{.s1}

[           2: Another number in x\'s represntation]{.s1}

[Returns:   Returns the difference of the two numbers in x\'s
representation,]{.s1}

[           or outputs an error on a numeric underflow]{.s1}

[]{.s1}\

[**subtract (wrapped version of int\_subtract)**]{.s1}

[]{.s1}\

[Arguments: 1: An integer]{.s1}

[           2: Another integer]{.s1}

[Returns:   Returns the difference of the two integers,]{.s1}

[           or outputs an error on a numeric underflow]{.s1}

[]{.s1}\

[**int\_multiply**]{.s1}

[]{.s1}\

[Arguments: 1: A number in x\'s representation]{.s1}

[           2: Another number in x\'s represntation]{.s1}

[Returns:   Returns the product of the two numbers in x\'s
representation]{.s1}

[]{.s1}\

[**multiply (wrapped version of int\_multiply)**]{.s1}

[]{.s1}\

[Arguments: 1: An integer]{.s1}

[           2: Another integer]{.s1}

[Returns:   Returns the product of the two integers]{.s1}

[]{.s1}\

[**int\_divide**]{.s1}

[]{.s1}\

[Arguments: 1: A number in x\'s representation]{.s1}

[           2: Another number in x\'s represntation]{.s1}

[Returns:   Returns the result of integer division of argument 1
divided]{.s1}

[           by argument 2 in x\'s representation]{.s1}

[]{.s1}\

[**divide (wrapped version of int\_divide)**]{.s1}

[]{.s1}\

[Arguments: 1: An integer]{.s1}

[           2: Another integer]{.s1}

[Returns:   Returns the integer division of the first argument by the
second]{.s1}

[]{.s1}\

[**int\_modulo**]{.s1}

[]{.s1}\

[Arguments: 1: A number in x\'s representation]{.s1}

[           2: Another number in x\'s represntation]{.s1}

[Returns:   Returns the remainder of integer division of argument 1
divided]{.s1}

[           by argument 2 in x\'s representation]{.s1}

[]{.s1}\

[**modulo (wrapped version of int\_modulo)**]{.s1}

[]{.s1}\

[Arguments: 1: An integer]{.s1}

[           2: Another integer]{.s1}

[Returns:   Returns the remainder of integer division of the first
argument by the second]{.s1}

[]{.s1}\

[**int\_max, int\_min**]{.s1}

[]{.s1}\

[Arguments: 1: A number in x\'s representation]{.s1}

[           2: Another number in x\'s represntation]{.s1}

[Returns:   Returns the maximum or minimum of its arguments in
x\'s]{.s1}

[           representation]{.s1}

[]{.s1}\

[**max, min**]{.s1}

[]{.s1}\

[Arguments: 1: An integer]{.s1}

[           2: Another integer]{.s1}

[Returns:   Returns the maximum or minimum of its integer
arguments]{.s1}

[]{.s1}\

[**int\_gt, int\_gte, int\_lt, int\_lte, int\_eq, int\_ne**]{.s1}

[]{.s1}\

[Arguments: Two x\'s representation numbers to be compared]{.s1}

[Returns:   \$(true) or \$(false)]{.s1}

[]{.s1}\

[int\_gt First argument greater than second argument]{.s1}

[int\_gte First argument greater than or equal to second argument]{.s1}

[int\_lt First argument less than second
argument[ ]{.Apple-converted-space}]{.s1}

[int\_lte First argument less than or equal to second argument]{.s1}

[int\_eq First argument is numerically equal to the second
argument]{.s1}

[int\_ne First argument is not numerically equal to the second
argument]{.s1}

[]{.s1}\

[**gt, gte, lt, lte, eq, ne**]{.s1}

[]{.s1}\

[Arguments: Two integers to be compared]{.s1}

[Returns:   \$(true) or \$(false)]{.s1}

[]{.s1}\

[gt First argument greater than second argument]{.s1}

[gte First argument greater than or equal to second argument]{.s1}

[lt First argument less than second
argument[ ]{.Apple-converted-space}]{.s1}

[lte First argument less than or equal to second argument]{.s1}

[eq First argument is numerically equal to the second argument]{.s1}

[ne First argument is not numerically equal to the second argument]{.s1}

[increment adds 1 to its argument, decrement subtracts 1. Note
that]{.s1}

[decrement does not range check and hence will not underflow, but]{.s1}

[will incorrectly say that 0 - 1 = 0]{.s1}

[]{.s1}\

[**int\_inc**]{.s1}

[]{.s1}\

[Arguments: 1: A number in x\'s representation]{.s1}

[Returns:   The number incremented by 1 in x\'s representation]{.s1}

[]{.s1}\

[**inc**]{.s1}

[]{.s1}\

[Arguments: 1: An integer]{.s1}

[Returns:   The argument incremented by 1]{.s1}

[]{.s1}\

[**int\_dec**]{.s1}

[]{.s1}\

[Arguments: 1: A number in x\'s representation]{.s1}

[Returns:   The number decremented by 1 in x\'s representation]{.s1}

[]{.s1}\

[**dec**]{.s1}

[]{.s1}\

[Arguments: 1: An integer]{.s1}

[Returns:   The argument decremented by 1]{.s1}

[]{.s1}\

[**int\_double**]{.s1}

[]{.s1}\

[Arguments: 1: A number in x\'s representation]{.s1}

[Returns:   The number doubled (i.e. \* 2) and returned in x\'s
representation]{.s1}

[]{.s1}\

[**double**]{.s1}

[]{.s1}\

[Arguments: 1: An integer]{.s1}

[Returns:   The integer times 2]{.s1}

[]{.s1}\

[**int\_halve**]{.s1}

[]{.s1}\

[Arguments: 1: A number in x\'s representation]{.s1}

[Returns:   The number halved (i.e. / 2) and returned in x\'s
representation]{.s1}

[]{.s1}\

[**halve**]{.s1}

[]{.s1}\

[Arguments: 1: An integer]{.s1}

[Returns:   The integer divided by 2]{.s1}

[]{.s1}\

[**sequence**]{.s1}

[]{.s1}\

[Arguments: 1: An integer]{.s1}

[           2: An integer]{.s1}

[Returns:   The sequence \[arg1 arg2\] if arg1 \>= arg2 or \[arg2 arg1\]
if arg2 \> arg1]{.s1}

[]{.s1}\

[**dec2hex, dec2bin, dec2oct**]{.s1}

[]{.s1}\

[Arguments: 1: An integer]{.s1}

[Returns:   The decimal argument converted to hexadecimal, binary or
octal]{.s1}

[]{.s1}\

[**Associative Arrays**]{.s1}

[An associate array maps a key value (a string with no spaces in it) to
a single value (any string).   [ ]{.Apple-converted-space}]{.s1}

[]{.s1}\

[]{.s1}\

[**set**]{.s1}

[]{.s1}\

[Arguments: 1: Name of associative array]{.s1}

[           2: The key value to associate]{.s1}

[           3: The value associated with the key]{.s1}

[Returns:   Nothing]{.s1}

[]{.s1}\

[**get**]{.s1}

[]{.s1}\

[Arguments: 1: Name of associative array]{.s1}

[           2: The key to retrieve]{.s1}

[Returns:   The value stored in the array for that key]{.s1}

[]{.s1}\

[**keys**]{.s1}

[]{.s1}\

[Arguments: 1: Name of associative array]{.s1}

[Returns:   Returns a list of all defined keys in the array]{.s1}

[]{.s1}\

[**defined**]{.s1}

[]{.s1}\

[Arguments: 1: Name of associative array]{.s1}

[           2: The key to test]{.s1}

[Returns:   Returns true if the key is defined (i.e. not empty)]{.s1}

[]{.s1}\

[**Named Stacks**]{.s1}

[A stack is an ordered list of strings (with no spaces in them).]{.s1}

[]{.s1}\

[]{.s1}\

[**push**]{.s1}

[]{.s1}\

[Arguments: 1: Name of stack]{.s1}

[           2: Value to push onto the top of the stack (must not
contain]{.s1}

[           a space)]{.s1}

[Returns:   None]{.s1}

[]{.s1}\

[**pop**]{.s1}

[]{.s1}\

[Arguments: 1: Name of stack]{.s1}

[Returns:   Top element from the stack after removing it]{.s1}

[]{.s1}\

[**peek**]{.s1}

[]{.s1}\

[Arguments: 1: Name of stack]{.s1}

[Returns:   Top element from the stack without removing it]{.s1}

[]{.s1}\

[**depth**]{.s1}

[]{.s1}\

[Arguments: 1: Name of stack]{.s1}

[Returns:   Number of items on the stack]{.s1}

[]{.s1}\

[**Function memoization**]{.s1}

[To reduce the number of calls to slow functions (such as \$(shell) a
single memoization function is provided.]{.s1}

[]{.s1}\

[]{.s1}\

[**memoize**]{.s1}

[]{.s1}\

[Arguments: 1: Name of function to memoize]{.s1}

[           2: String argument for the function]{.s1}

[Returns:   Result of \$1 applied to \$2 but only calls \$1 once for
each unique \$2]{.s1}

[]{.s1}\

[**Miscellaneous and Debugging Facilities**]{.s1}

[GMSL defines the following constants; all are accessed as normal GNU
Make variables by wrapping them in ]{.s1}[\$()]{.s5}[ or
]{.s1}[\${}]{.s5}[.]{.s1}

[]{.s1}\

+-----------------------+-----------------------+-----------------------+
| [*Constant*]{.s1}     | [*Value*]{.s1}        | [*Purpose*]{.s1}      |
+-----------------------+-----------------------+-----------------------+
| [true]{.s1}           | [T]{.s1}              | [Boolean for          |
|                       |                       | ]{.s1}[\$(if)]{.s5}[  |
|                       |                       | and return from  GMSL |
|                       |                       | functions]{.s1}       |
+-----------------------+-----------------------+-----------------------+
| [false]{.s1}          | []{.s1}\              | [Boolean for          |
|                       |                       | ]{.s1}[\$(if)]{.s5}[  |
|                       |                       | and return from GMSL  |
|                       |                       | functions]{.s1}       |
+-----------------------+-----------------------+-----------------------+
| [gmsl\_version]{.s1}  | [1 0 0]{.s1}          | [GMSL version number  |
|                       |                       | as list: major minor  |
|                       |                       | revision]{.s1}        |
+-----------------------+-----------------------+-----------------------+

[]{.s1}\

[**gmsl\_compatible**]{.s1}

[]{.s1}\

[Arguments: List containing the desired library version number (maj min
rev)]{.s1}

[Returns:   \$(true) if this version of the library is compatible]{.s1}

[           with the requested version number, otherwise \$(false)]{.s1}

[]{.s1}\

[**gmsl-print-% (target not a function)**]{.s1}

[]{.s1}\

[Arguments: The % should be replaced by the name of a variable that
you]{.s1}

[           wish to print out.]{.s1}

[Action:    Echos the name of the variable that matches the % and its
value.]{.s1}

[           For example, \'make gmsl-print-SHELL\' will output the value
of]{.s1}

[           the SHELL variable]{.s1}

[]{.s1}\

[**gmsl-echo-% (target not a function)**]{.s1}

[]{.s1}\

[Arguments: The % should be replaced by the name of a variable that
you]{.s1}

[           wish to print out.]{.s1}

[Action:    Echos the value of the variable that matches the %.]{.s1}

[           For example, \'make gmsl-echo-SHELL\' will output the value
of]{.s1}

[           the SHELL variable]{.s1}

[]{.s1}\

[**assert**]{.s1}

[]{.s1}\

[Arguments: 1: A boolean that must be true or the assertion will
fail]{.s1}

[           2: The message to print with the assertion]{.s1}

[Returns:   None]{.s1}

[]{.s1}\

[**assert\_exists**]{.s1}

[]{.s1}\

[Arguments: 1: Name of file that must exist, if it is missing an
assertion]{.s1}

[           will be generated]{.s1}

[Returns:   None]{.s1}

[]{.s1}\

[]{.s1}\

[GMSL has a number of environment variables (or command-line overrides)
that control various bits of functionality:]{.s1}

[]{.s1}\

  --------------------------- ------------------------------------------------------------------------------------------------------------------
  [*Variable*]{.s1}           [*Purpose*]{.s1}
  [GMSL\_NO\_WARNINGS]{.s1}   [If set prevents GMSL from outputting warning messages: artithmetic functions generate underflow warnings.]{.s1}
  [GMSL\_NO\_ERRORS]{.s1}     [If set prevents GMSL from generating fatal errors: division by zero or failed assertions are fatal.]{.s1}
  [GMSL\_TRACE]{.s1}          [Enables function tracing.  Calls to GMSL functions will result in name and arguments being traced.]{.s1}
  --------------------------- ------------------------------------------------------------------------------------------------------------------

[]{.s1}\

[]{.s1}\

[Copyright (c) 2005-2020 [[John
Graham-Cumming]{.s6}](http://www.jgc.org/).]{.s1}

[]{.s1}\

+-----------------------------------+-----------------------------------+
| [John Graham-Cumming\'s work on   | []{.s1}\                          |
| this project was sponsored by     |                                   |
| [[Electric Cloud,                 |                                   |
| Inc]{.s6}](http:                  |                                   |
| //www.electric-cloud.com/).]{.s1} |                                   |
|                                   |                                   |
| []{.s1}\                          |                                   |
+-----------------------------------+-----------------------------------+
