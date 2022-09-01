# About Code Rover

The "itch" to make Code Rover was born out a presentation I did at a local user group regarding Scala parser combinators. The [Scala Logo](/daltontf/scala-logo) project was used for that talk. My children where young at the time and we once played a Flash game called Lightbot. I wanted to make something like Lightbot but with actual textual programming language. 

The Code Rover project provides a parser and an Abstract Syntax Tree (AST) evaluator for a minimalist programming language called CORAL (COde Rover Automation Language). It is intended to be used by other projects that can provide a user interface to the parser and evaluator.

## The CORAL Language

CORAL is designed to adhere to a separation of commands and queries. Commands can alter state such as the direction of the rover, position, values in memory, etc and do not return values.  Queries return values, but can not alter state of any kind.

### Internals

The rover is "equipped" with a built-in stack and random access memory. The only type of data that can be stored in either are integers. 

### Externals

The rover operates on a grid of finite size and capable of turning, moving forward and painting the grid square it occupies. Grid squares can be "obstructed" and the rover can not move onto them.

### Expressions

Integers are the only "first class" type in CORAL. There is lesser support of boolean values.

#### Integer Expressions

The simplest integer expression is a constant. Valid infix operations on integer are addition (+), subtraction (-), multiplication (*), division (/) and modulo (%) along with unary negation of an expression. 

Nesting expressions require the use of parenthesis. This expression is legal:

    (1 + 2) - 2

Where this one is not:

    1 + 2 - 2

Other valid integer expressions include invocations of built-in and user defined functions. 

##### Queries Returning Integers

###### X and Y

Returns the integer value of the current grid "x" or "y" location.

###### DX and DY 

Short for delta-x or delta-y. These return the integer value which reflects the change in the X or Y location if the rover was to move FORWARD. 

###### TOP 

Returns the integer value on top of stack. 

If there is no value the program will fail with "Illegal operation performed on empty stack" message.

###### DEPTH

Returns the integer value of the current size of the stack. Zero value means empty.

###### ABS ( value:integer-expression )

Return the absolute value of the expression value. 

Examples that all elevate to 2:

    ABS(2)
    ABS(-2)
    ABS(0 - 2)

###### MEM ( value:integer-expression )

Retrieve value stored in memory. Will fail program with "Invalid MEM address" if location is less than zero or exceeds the upper bound of memory.

###### MAX ( value1:integer-expression, value2:integer-expression ) 

Return the larger value of "value1" and "value2".

###### MIN ( value1:integer-expression, value2:integer-expression ) 

Return the smaller value of "value1" and "value2".

###### DISTANCEX ( entity:entity-specification )

Returns the between the rover current x location and the location of the specified entity. Program will fail with "Unknown entity" message, if entity does not exist. 

For example, if the rover (x,y) = (2,2) and a FLAG is at (7,5), DISTANCEX(FLAG) will return 5. 

###### DISTANCEY ( entity:entity-specification )

Returns the between the rover current x location and the location of the specified entity. Program will fail with "Unknown entity" message, if entity does not exist. 

For example, if the rover (x,y) = (2,2) and a FLAG is at (7,5), DISTANCEY(FLAG) will return 3. 

#### Boolean Expressions

Boolean expressions are used by IF and WHILE instructions. 

##### Comparison operators 

 * =  : Equals
 * \>  : Greater than
 * \>= : Greater than or equals
 * <  : Less than
 * <= : Less than or equals
 * <> : Not Equals

##### Queries Returning Boolean Value

Such queries are usable by IF and WHILE 

###### PAINTED (x: integer-expression, y:integer-expression)

Returns whether a particular grid location is painted. Will fail program with "Grid location out of bounds" if specified location falls outside of the grid bounds. 

###### OBSTRUCTED (x: integer-expression, y:integer-expression)

Returns whether a particular grid location is obstructed or outside of the grid bounds.

### Commands

#### FORWARD

Advances the rover one square forward provided the square in front is not obstructed or out of the grid bounds. In that case FORWARD will have no effect.

#### LEFT and RIGHT

Turns the rover 90 degrees in specified direction.

#### PUSH (value:integer-expression)

Pushes specified value onto top of stack. The stack does have a finite size and the program will fail with "Stack overflow" message if the size is exceeded.

#### POP 

Removed values on top of stack. 

If there is no value the program will fail with "Illegal operation performed on empty stack" message.

#### REPLACE (value:integer-expression)

Replaces value on top of stack with specified value.

If there is no value the program will fail with "Illegal operation performed on empty stack" message.

#### PAINT

Paints the current square the rover occupies.

#### STORE ( locaton:integer-expression, value:integer-expression )

Stores the value at location in memory. Will fail program with "Invalid MEM address" if location is less than zero or exceeds the upper bound of memory.

#### PRINT integer-expression | boolean-expression | string-constant [ . integer-expression | boolean-expression | string-constant ]...

Prints the value of one or more expressions to the console. The separator for the PRINT command is a period, ".".

Example, to print "true foo false 42" to the console:

    PRINT (1 < 2)." foo ".(1 > 2)." ".(2 + 2).2

### Flow Control

#### IF boolean-expression { commands } [ ELSE { commands } ]

Execute commands based on the result of the boolean-expression.

#### WHILE boolean-expression { commands }

Execute command while the result of the boolean-expression is true.

Example, Turn right while DX is not equal 1:

    WHILE (DX <> 1) {
        RIGHT
    }

#### REPEAT integer-expression { commands }

Repeat commands a number of times as specified by the integer-expression.

Example, move RIGHT FORWARD three times:

    REPEAT 3 { RIGHT FORWARD }

### Procedures, Functions and Predicates

In CORAL, procedures and functions are differentiated by the factor the procedures can invoke commands, can change the state of the "world" (produce side-effects) and do not return any value. Functions do return a value but cannot invoke commands. Predicates are functions that return a boolean result.

Parameters are not formally declared and referenced by position using '$<parameter-position>' syntax where the first parameter-position is 1. Parameters are a comma-separated list of values enclosed in parenthesis 

#### PROC[EDURE] <procedure-name> { commands }

Declare a procedure that execute commands when invoked.

Example, Move in a square of a size passed to the procedure:

    PROC SQUARE {
      REPEAT 4 {
        FORWARD 
        RIGHT
      }
    }   
    SQUARE(4) 

#### FUNC[TION] <function-name> ( integer-expression )

Declare a function that that will evaluate the nested integer-expression. Functions declared use parenthesis, '('/')', instead of curly braces,'{'/'}', because the convention of CORAL is only commands go into curly braces. 

    FUNC MAX (
        ($1 > $2) ? $1 : $2
    )
    PRINT "MAX(2,1) = " . MAX(2,2)

#### PRED[ICATE] <predicate-name> ( boolean-expression )

Declare a function that evaluates nested boolean-expression. Once again parenthesis are used 

    PRED RELATIVE_SQUARE_PAINTED (
        PAINTED(X + $1, Y + $2) 
    )
    PRED FORWARD_SQUARE_PAINTED (
        RELATIVE_SQUARE_PAINTED(DX, DY) 
    )
    IF FORWARD_SQUARE_PAINTED {
       RIGHT
    }

## Example

Here is CORAL program that programs the rover to move until obstructed, then turns right and continues until 
it has turned nine times:

    PUSH 9
    WHILE (TOP > 0) {
      WHILE NOT(OBSTRUCTED(X+DX, Y+DY)) {
        FORWARD
      }
      RIGHT 
      REPLACE (TOP - 1)
    }




