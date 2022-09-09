# 6502.Net, A .Net-Based Cross-Assembler for Several 8-Bit Microprocessors.

Version 3.2

# Table of Contents

- [Overview](#overview)
  - [Usage](#usage)
  - [Syntax](#syntax)
    - [Statements](#statements)
    - [Case-sensitivity](#case-sensitivity)
      - [Case-sensitivity and preprocessing](#case-sensitivity-and-preprocessing)
    - [Comments](#comments)
      - [Single-line](#single-line)
      - [Multiline](#multiline)
- [Data Types](#data-types)
  - [Numeric constants](#numeric-constants)
  - [Character and String literals](#character-and-string-literals)
    - [Substrings](#substrings)
    - [Escape sequences](#escape-sequences)
  - [Boolean constants](#boolean-constants)
  - [Complex Types](#complex-types)
    - [Arrays](#arrays)
    - [Dictionaries](#dictionaries)
- [Expressions](#expressions)
- [Symbols](#symbols)
  - [Symbol Names](#symbol-names)
  - [Labels](#labels)
    - [Anonymous Labels](#anonymous-labels)
  - [Constants and Variables](#constants-and-variables)
    - [Constants](#constants)
      - [Built-In Constants](#built-in-constants)
    - [Variables](#variables)
      - [Compound Assignments](#compound-assignments)
      - [Pre- and Postfix Operators](#pre--and-postfix-operators)
      - [Constant Expressions and Variables](#constant-expressions-and-variables)
      - [CURRENT_PASS Variable](#current_pass-variable)
  - [Symbol Scopes](#symbol-scopes)
    - [Cheap Locals](#cheap-locals)
    - [Scope Blocks](#scope-blocks)
    - [Reserved Words](#reserved-words)
  - [Program Counter (*) Symbol](#program-counter--symbol)
- [CPU-Specific Assembly](#cpu-specific-assembly)
  - [Addressing Mode Sizes](#addressing-mode-sizes)
  - [65xx Long Branch Pseudo Mnemonics](#65xx-long-branch-pseudo-mnemonics)
  - [6502i](#6502i)
  - [65816](#65816)
  - [M65 Quad Modes](#m65-quad-modes)
  - [Z80 Implied Accumulator Mode](#z80-implied-mode)
- [Reference](https://github.com/informedcitizenry/6502.Net/wiki/Reference)
  - [How to Use](https://github.com/informedcitizenry/6502.Net/wiki/Reference#how-to-use)
  - [Pseudo-Ops](https://github.com/informedcitizenry/6502.Net/wiki/Reference#pseudo-ops)
  - [Other Directives](https://github.com/informedcitizenry/6502.Net/wiki/Reference#other-directives)
  - [Built-in Functions](https://github.com/informedcitizenry/6502.Net/wiki/Reference#built-in-functions)
  - [Command Line Options](https://github.com/informedcitizenry/6502.Net/wiki/Reference#command-line-options)
   - [Output](https://github.com/informedcitizenry/6502.Net/wiki/Reference#output)
   - [Directing Assembly](https://github.com/informedcitizenry/6502.Net/wiki/Reference#directing-assembly)
   - [Diagnostics](https://github.com/informedcitizenry/6502.Net/wiki/Reference#diagnostics)
   - [Config](https://github.com/informedcitizenry/6502.Net/wiki/Reference#config)
- [Licensing and Legal](https://github.com/informedcitizenry/6502.Net/wiki/Reference#licensing-and-legal)

# Overview

The 6502.Net Assembler is a cross-assembler for several CPUs from the 8-bit era of computing including the Motorola 6800 and 6809, the MOS 6502 and its variants, the Intel 8080, and the Zilog Z80. 

6502.Net is a multi-pass assembler that supports user comments, symbolic and macro assembly, as well as advanced features like conditional and iterative assembly. Its dialect and style generally follows that of the [TASS/TMP assemblers](http://turbo.style64.org/), and to a lesser extent [ca65](https://cc65.github.io/doc/ca65.html).

This document does assume basic knowledge of assembly language, though the examples and explanations incorporating assembly code throughout should be easy to follow along even for the less familiar. 

## Usage

The executable requires at least one input file as an argument. 

```
dotnet 6502.net.dll mygame.asm
```

Several inputs can be specified, processed in the order they are listed.

The output filename can be set with the `-o`/`--output` option.

```
6502.net.exe mygame.asm -o mygame.prg
```

If not set, the output filename defaults to `a.out`. See the [section on options](https://github.com/informedcitizenry/6502.Net/wiki/Reference#command-line-options) for more details. 

## Syntax

### Statements

A typical assembly statement might take the form of:

```
label        instruction        operands
```

This format should feel familiar to anyone who has developed using other assemblers. Labels are optional in statements, and do not need to be followed by a colon **`:`**, unlike other assemblers, though this is allowed. Labels are discussed in detail [below](#labels).

Statements are typically terminated by newline characters, but can also be separated inline by colons.

```
    lda #$41:jsr $ffd2:rts
```

A statement can span multiple source code lines. There are five conditions under which a newline character does not terminate a statement:

1. When preceded by a backslash:

```
    lda \
      #$41
    jsr \
    $ffd2
    rts
```
2. After the operator in an infix expression:

```
    lda #$40 +
        1
```
3. Inside an expression group, array declaration, or dictionary declaration:

```
    lda #(
        $41
    ) + 3
```
4. After a comma in an expression or argument list:

```
    .string "hello",
            "world"
```
5. Inside a multiline string:

```
   .string \
"""
    PRESS <RETURN>
    TO BEGIN
 """
```

### Case-sensitivity

By default, 6502.Net processes text case-insensitive.

```
    // both forms are acceptable
    lda #$41
    LDA #$41 
```

Passing command-line option `-C` forces all tokens to be evaluated case-sensitive. This is useful, for instance, when you want to create symbols that are the same name but vary by case.

```
// with -C the two labels are different
Loop   lda #$41
loop   jsr $ffd2
```

#### Case-sensitivity and preprocessing

Certain directives are considered part of the preprocessing step, and their case is not considered. See the [section below on directives](#other-directives) for more information.

### Comments

#### Single-line

All characters after the first occurrence of `//` or `;` are treated as comments and are ignored until the newline:

```
    lda #$41  ;load character 'A'
    jsr $ffd2 // output to screen
```
In prior versions of 6502.Net, the colon character was a delimiter for single-line comments. As of version 3.0, colons are now ignored and are treated as part of comments.

#### Multiline

All characters between `/*` and `*/`, including newline characters, are comments and are not processed.

```
    /* 
    the following code
    will print the letter "A"
    to the screen
    */
    lda #$41
    jsr $ffd2   
```

# Data Types

## Numeric constants

Numeric data will generally be the most common type of data the programmer will use. Numbers can be represented in several ways. 

| Notation              | Examples                             |
| --------------------- | ------------------------------------ |
| Decimal               | `42`, `3.14`                         |
| Decimal Exponent      | `6.0221409E+23`, `6.549e4`           |
| Binary                | `%00101010`, `0b00101010`, `%10.10`  |
| Binary Exponent       | `%010e-12`, `0b10101p+4`             |
| Octal                 | `052`, `0o52`, `07.201`              |
| Octal Exponent        | `041e+4`, `0o23p-2`                  |
| Hexadecimal           | `$ffd2`, `0x2A`, `$f.29`             |
| Hexadecimal Exponent  | `$1.ffa4p+15`, `0x1.5P5`             |

Use underscores to separate digits to aid in reading (e.g, `0xffff_ffff`). In addition, floating point representations of NaN can be expressed using `NaN`.

Be aware that decimal numbers with leading zeros are considered octal (and so any `8` and `9` digits that followed would be illegal). 

Binary numbers can be alternatively represented as a series of dots (`.`) and hashes (`#`), which is useful when bit patterns represent other types of data, like pixels:

```
    .byte %...###..
    .byte %..####..
    .byte %.#####..
    .byte %...###..
    .byte %...###..
    .byte %...###..
    .byte %...###..
    .byte %.#######
```

## Character and String literals

Character literals are expressed in single quotes, i.e. `'H'`, while strings are always enclosed in double quotation marks. Strings can be either be represented as single-line or multiline. Single-line strings begin and end with a single quotation mark:

```
    .string "HELLO, WORLD"
```

Multiline strings begin and end with three consecutive quotation marks, and can contain carriage returns and line feeds:

```
    .string """
   Press <F1> For Options
   Press <FIRE> Button To Start
   Press <ESC> To Exit To BASIC
"""
```

### Substrings

Character elements can be accessed in strings either by index or by range. Negative indices or range elements access from the end of the string.

```
// single char 
"HELLO, WORLD"[1]  // 'E' 
"HELLO, WORLD"[-1] // 'D'

// substring
"GOODBYE, WORLD"[0..3]   // "GOOD"
"GOODBYE, WORLD"[-5..-1] // "WORLD"

```

### Escape sequences

For characters and single-line strings, all of the [.Net escape sequences](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/strings/#string-escape-sequences) are supported, where a backslash followed by an escape character or characters represent a textual element.

```
"He said, \"Hello,\" to me!"
```

Here a few recognized escape sequences:

| Escape Sequence | Representation  |
| --------------- | --------------- |
| `\n`            | New line        |
| `\r`            | Carriage return |
| `\t`            | Horizontal tab  |
| `\v`            | Vertical tab    |
| `\uHHHH`        | Unicode         |
| `\UHHHHHHHH`    | Unicode         |
| `\xH`           | Unicode         |

## Boolean constants

Certain contexts require conditional expressions. These can be represented by the boolean literals `false` and `true`:

```
   .assert 42 >= 0 == true
```

## Complex Types

### Arrays

Arrays are collections of data elements of the same type can be tracked and accessed according to their declaration order. Array elements can be accessed individually by index or as subsequences by range.

```
myarray = [1, 2, 3, 4, 5]
   lda #myarray[1] // same as lda #2
```
For accessing elements, positive index or range elements are zero-based, negative the n-to-the-last element, like in Python.

Array sizes and element types cannot be changed once declared, but individual array elements can. 

```
myarrayVar := [1,2,3,4] // note, must be array, labels are immutable
myarrayVar[2] = 7
myarrayVar[-1] = 5 // access from the end
// myarrayVar is nowo [1,2,7,5] 
```
Arrays can be sliced into subsequences using range operations.

```
mysubarray := ["first","second","third","fourth"][1..2] 
// mysubarray is ["second","third"]
```

Arrays can be multi-dimensional as well.

```
maze_data = [
    [ -1, -1, -1, -1, -1, -1, -1, -1, -1, -1 ],
    [ -1,  0,  0,  0, -1, -1,  0,  0,  0, -1 ],
    [ -1,  0, -1, -1, -1, -1, -1, -1,  0, -1 ],
    [ -1,  0, -1,  0,  0,  0,  0, -1,  0, -1 ],
    ...
]
```
Access to elements within multi-dimensional arrays is done through stacking the subscript operators.

```
    lda #maze_data[y_coord][x_coord]
    cmp #-1
```

### Dictionaries

Dictionaries are associative arrays of key-value pairs, where each key in the collection is unique in value.

```
somedict = { key1: val1, key2: val2, key3: val3 }
```

Keys in a dictionary must share the same type, as must values, though keys do not need to be of the same type as values. Keys also are limited in type to primitives (strings, characters, numbers, and booleans). Values can be any type, simple, or complex. 

```
points_table = {
    1000: "1000 PTS",
    2000: "2000 PTS",
    10000: "1UP"
}
```

Like arrays, a dictionary's size cannot be changed, nor can any of its keys, though its values can. Dictionary elements are accessed by key using the subscript operator.

```
points_table[10000] = "10000 PTS"

// a more complex dictionary
world_map = {
    "level 1": [ 1, 2, 3, 4, 5 ],
    "level 2": [ 2, 5, 7, 8, 9 ],
    ...
}
level1_data = world_map["level 1"]
```

# Expressions

In 6502.Net an expression is either a single operand consisting of a data element as described above, or a series of operations and operands. Operators are restricted according to the types of their operands, evaluated in order of precendence. Expressions can be grouped in parentheses to be evaluated first.

## Arithmetic Operations

Arithmetic operators are available both to numeric types and string types, which become recast as integers from their current [encoding](#encoding) during evaluation. The exception to this is the string concatenation operation described [below](#string-operations).

### Unary operators

| Operator | Type                               | Example              |
| -------- | ---------------------------------- | -------------------- |
| `~`      | Positive floor                     | `~3.14` (`3`)        |
| `+`      | Expression itself                  | `+42`                |
| `-`      | Negation                           | `-42`                |
| `++`     | Pre/postfix increment              | `++myvar`/`myvar++`  |
| `--`     | Pre/postfix decrement              | `--myvar`/`myvar--`  |
| `<`      | Extract the least significant byte | `<$ffd2` (`$d2`)     |
| `>`      | Extract the most significant byte  | `>$ffd2` (`$ff`)     |
| `&`      | Extract the least significant word | `&$10ffff` (`$ffff`) |
| `^`      | Extract the bank byte              | `^$10ffff` (`$10`)   |

`~` rounds down the floating point number. Note this is a different operation from the [bitwise complement](#unary-operators-1) which operates on integers.

`+` and `-` are evaluated as highest precedence in an expression, excepting expressions in parentheses. 

The pre and postfix increment and decrement operators are only available to [variables](#variables).

The byte and word extraction operators evaluate at the end of the full expression and thus are lowest in precedece, such that the expressions `<$ffd2+1` and `<($ffd2+1)` are identical.

### Binary Operators

| Operator | Type                               | Example              |
| -------- | ---------------------------------- | -------------------- |
| `*`      | Multiplication                     | `8*5`                |
| `/`      | Division                           | `$ffd2 / 256`        |
| `%`      | Modulo (Remainder)                 | `65536 % 16`         |
| `+`      | Addition                           | `5+1`                |
| `-`      | Subtraction                        | `7-32.5`             |
| `^^`     | Exponentiation                     | `3.14^^24`           |

Expressions with mixes of integer and floating point operands evaluate to floating point. 

## Bitwise Operations

Bitwise operators are available only to numeric types. Floating points are downcast to integers before being evaluated, though the `~` operator is interpreted differently for floats, as [noted above](#unary-operators).

### Unary Operators

| Operator | Type                               | Example              |
| -------- | ---------------------------------- | -------------------- |
| `~`      | Complement                         | `~%1111`             |

### Binary Operators

| Operator | Type                               | Example              |
| -------- | ---------------------------------- | -------------------- |
| `<<`     | Logical Leftwise Shift             | `1 << 8`             |
| `>>`     | Logical Rightwise Shift            | `256 >> 4`           |
| `>>>`    | Arithmetic Rightwise Shift         | `-3 >>> 1` (`-1`)    |
| `&`      | AND                                | `0xffd2 & 0xff00`    |
| `^`      | XOR                                | `15 ^ 1`             |
| `\|`     | OR                                 | `0b110 \| 1`         |

## Comparison Operations

Comparison operators are available only to numeric types, and generally evaluate to booleans, except for the `<=>` operator, which is the sign of the comparison.

### Binary Operators

| Operator | Type                               | Example              |
| -------- | ---------------------------------- | -------------------- |
| `<`      | Less Than                          | `5 < 6`              |
| `<=`     | Less Than or Equal To              | `5 <= 6`             |
| `>`      | Greater Than                       | `5 > 2`              |
| `>=`     | Greater Than or Equal To           | `5 >= 2`             |
| `<=>`    | Three-way Compare                  | <ul><li>`5 <=> 6` (`-1`)</li><li>`6 <=> 6` (`0`)</li><li>`7 <=> 6` (`1`)</li></ul> |

## Equality Operations

Equality operators are available to all primitive types, including strings.

### Binary Operators

| Operator | Type                               | Example              |
| -------- | ---------------------------------- | -------------------- |
| `==`     | Equality                           | `5==6`               |
| `!=`     | Non-equality                       | `5 != 2`             |

## Identity Equality Operations

### Binary Operators

There are no type restrictions on identity equality operators, nor are either the left-hand side or right-hand side required to be an identifier. In such cases, the left-hand side and right-hand side expressions will simply not be identical. Identifiers are identical when one is assigned to the other and both are [complex types](#complex-types).

| Operator | Type                               | Example              |
| -------- | ---------------------------------- | -------------------- |
| `===`    | Identity equality                  | `this === that`      |
| `!=`     | Identity Non-equality              | `something !== else` |

## Logical Operations

All logical operators are available to boolean expressions only. The expression `1 && 1` is not legal.

### Unary Operators

| Operator | Type                               | Example              |
| -------- | ---------------------------------- | -------------------- |
| `!`      | Not                                | `!(5 > 2)`           |

### Binary Operators

| Operator | Type                               | Example              |
| -------- | ---------------------------------- | -------------------- |
| `&&`     | AND                                | `5 > 2 && !true`     |
| `\|\|`   | OR                                 | `false \|\| 6 != 2`  |

### Ternary Operators

| Operators | Type                              | Example              |
| --------- | --------------------------------- | -------------------- |
| `?` `:`   | Conditional                       | `true ? $ff : $d2`   |

## String Operations

### Binary Operators

| Operator | Type                               | Example              |
| -------- | ---------------------------------- | -------------------- |
| `+`      | Concatenation                      | `"HELL" + 'O'`       |

## Function Expressions

Certain built-in functions like **`filter`** and **`map`** require function expressions as parameters. These so-called "arrow" functions can either be in the form of a source block or a single inline expression:

```
    .let arr = [1,2,3,4]
    .let evens = filter(arr, (num) => num % 2 == 0)
    // evens is [2,4]

    .let pots = map(arr, (num) => {
        .if num == 3
            .return 3*3
        .endif
        .return 2 ^^ num
    })
    // pots is [2,4,9,16]
```

If the arrow function takes the form of the block, the same restrictions that apply to regular [function definitions](https://github.com/informedcitizenry/6502.Net/wiki/Reference#function) apply.

# Symbols

## Symbol Names

6502.Net is a symbolic assembler, meaning named symbols can substitute for literals, expressions, and parts of code. Symbols are identifiers that begin with a letter or underscore, followed by zero or more letters, numbers or underscores. Symbol name length is unlimited. If a symbol is a single `_`, it is discarded, and thus cannot be referenced from elsewhere.

## Labels

Most assembly statements can begin with a label, a symbol referenced by other instructions and expressions as a jump destination.

```
        ldx #0
loop    nop
        dex
        bne loop // 256 nops
```

Labels appear either before the statement instruction or are free-standing statements themselves. Because 6502.Net is a multi-pass assembler, a label can be forward referenced, that is, before it appears in source.

```
readbuf
        lda buffer
        beq done
        dex
        jmp readbuf
done    rts 
buffer  
```

Label names must be unique within their own [scope](#symbol-scopes). 

### Anonymous Labels

Because label names must be unique, and since branching can be a common task in assembly, it often becomes necessary for the programmer to be creative in assigning label names. One solution for this problem is to use anonymous labels, or backward and forward references.

Forward references are declared with a `+`, while backward reference labels are declared using a `-`. They are forward or backward from the current assembly line and are referenced in the operand with one or more `+` or `-` symbols:

```
printmessage
    ldx #0
-   lda msg_ptr,x
    beq +               // jump to first forward reference from here
    jsr chrout
    inx
    bne -               // jump to first backward reference from here
+   rts
-   nop
    jmp --              // jump to the second backward reference from here
```
Like standard labels, anonymous labels can be used in expressions as well:

```
-   .byte $01, $02, $03
    lda - + 2,x // read second from offset from backward reference.

```

## Constants and Variables

### Constants

Constants are symbols that, like labels, make it convenient to represent addresses or values that referenced from other parts of code. 

A constant is defined using the assignment **`=`** operator or the [**.equ**](https://github.com/informedcitizenry/6502.Net/wiki/Reference#equ) directive. 

```
CHROUT = $ffd2

    jsr CHROUT
```

Constants can be forward referenced, and also must be unique in name--as they are constant, their values cannot be changed.

#### Built-In Constants

6502.Net defines several built-in constants.

| Name         | Value                                       |
| ------------ | ------------------------------------------- |
| `false`      | Literal false                               | 
| `INT8_MAX`   | Signed 8-bit maximum value (127)            |
| `INT8_MIN`   | Signed 8-bit mininum value (-128)           |
| `INT16_MAX`  | Signed 16-bit maximum value (32768)         |
| `INT16_MIN`  | Signed 16-bit minimum value (-32768)        |
| `INT24_MAX`  | Signed 24-bit maximum value (8388607)       |
| `INT24_MIN`  | Signed 24-bit minimum value (-8388608)      |
| `INT32_MAX`  | Signed 32-bit maximum value (2147483647)    |
| `INT32_MIN`  | Signed 32-bit minimum value (-2147483648)   |
| `MATH_E`     | Constant *e*                                |
| `MATH_PI`    | Constant π                                  |
| `MATH_TAU`   | Constant τ (2×π)                            |
| `NaN`        | Floating-point NaN                          |
| `true`       | Literal true                                |
| `UINT8_MAX`  | Unsigned 8-bit maximum value (255)          |
| `UINT8_MIN`  | Unsigned 8-bit minimum value (0)            |
| `UINT16_MAX` | Unsigned 16-bit maximum value (65535)       |
| `UINT16_MIN` | Unsigned 16-bit minimum value (0)           |
| `UINT24_MAX` | Unsigned 24-bit maximum value (16777215)    |
| `UINT24_MIN` | Unsigned 24-bit minimum value (0)           |
| `UINT32_MAX` | Unsigned 32-bit maximum value (4294967295)  |
| `UINT32_MIN` | Unsigned 32-bit minimum value (0)           |

### Variables

Variables are symbols assigned to values that can be changed as often as needed. The assignment **`:=`** operator can declares a new variable or re-assign the contents of an existing variable to a new value.

```
myvar := 32

myvar := 16 // now myvar is 16
```
Alternatively, one or more variables can be defined or have their values changed with the **`.let`** directive.

```
    .let myvar = 1, myvar2 = 2 // etc.
```
Unlike constants and labels, variables cannot be referenced before they are defined, as they are not preserved between passes. In the example below, assuming **`num`** has not previously been defined, the following code would error:

```
    lda #num
num := 3
```
When a variable is first used, the type of the value at declaration cannot change, only its value. Re-assigning a variable to a different type causes a type mismatch error. 

```
myint := 3 // good

myint := 5 // good

myint := [7] // type mismatch error
```

#### Compound Assignments

Existing variables can be modified with compound assignments. 

```
myvar = myvar + 1
    // can be rewritten as:

myvar += 1
```
Compound assignment operators are available for all other binary operations besides addition.

#### Pre- and Postfix Operators

The example above can further be simplified using an increment operator.

```
myvar++

// -or-

++myvar
```

If the increment precedes the variable, the operation is the same except the expression performs the increment operation first before returning the value of the increment operation.

```
myvar := 2
othervar := myvar++ // othervar is 2, myvar is 3

othervar := ++myvar // othervar is now 4, same as myvar
```
#### Constant Expressions and Variables

Constant assignment expressions cannot contain variables and calls to [user-defined functions](#function). The following would not be allowed:

```
myvar := 3
myconst = myvar + 1 // illegal
```
#### CURRENT_PASS Variable

There is one system variable, `CURRENT_PASS` that is read-only and represents the current pass of code at assembly runtime.

## Symbol Scopes

All symbols have scope. Scopes group symbols together. The default scope is the global scope.

Symbols in separate scopes can share a common name.

### Cheap Locals

When a label, constant, or variable starts with an underscore, it is considered local in scope to the most recent label not starting with an underscore. 

```
routine1    lda message,x
            beq _done
            jsr $ffd2
            inx
            jmp routine1
_done       rts

routine2    ldy flag
            beq _done
            jmp dosomething
_done       rts
```
In the routine above, there are two labels called **`_done`** but the assembler will differentiate between them, since the second _done follows a different non-local label from the first.

### Scope Blocks

Symbols can also be wrapped into scope blocks. The above could be written using the **.`block`** directive.

```
routine1   .block
            beq done
            jsr $ffd2
            inx
            jmp routine1
done        rts
            .endblock
routine2    ldy flag
            beq done
            jmp dosomething
done        rts
```
The two `done` labels do not begin with an underscore, but are still tracked separately; the first label is in the scope owned by **`routine1`**'s scope block, the second is in the global scope.

Anonymous reference labels are also scoped, so any such labels are only accessable within their scope.

```
myblock     .block
            ldx #0
-           lda table,x
            beq +       // legal because myblock is enclosed in the global scope
            jsr process
            jmp -       
            .endblock
+           rts

            // if the only back reference occurs in myblock, this is not legal:
            jmp -       
```

See the definitions for [**.block**](https://github.com/informedcitizenry/6502.Net/wiki/Reference#block) and [**.namespace**](https://github.com/informedcitizenry/6502.Net/wiki/Reference#namespace) for details on how to define and use scope blocks.

### Reserved Words

Symbols cannot share names with the constants listed above, nor with mnemonics and registers of the current target CPU, unless their case does not match and the assembler is set to case-sensitive. For instance, in 6502 mode all of the 56 6502 mnemonics and **`a`**, **`x`**, and **`y`** are reserved.

```
lda nop // this would error "lda" cannot be used as a label

    // with option -C set
Lda nop // no error
```

## Program Counter (*) Symbol

As code is generated, the assembler internally keeps track of the program counter, which can be changed and referenced using the **`*`** symbol.

```
    * = $c000
    lda score
```
The program counter can never be assigned a value less than its current address, and it can never exceed the maximum 16-bit address, 65535. This is true even if the target architecture supports long (24-bit) addressing. See the [**.bank**](https://github.com/informedcitizenry/6502.Net/wiki/Reference#bank) directive on how to get around this limitation.

# CPU-Specific Assembly

## Addressing Mode Sizes

Because the 65xx and m680x CPUs use differing addressing modes for the same mnemonics, by default 6502.Net selects the appropriate instruction based on the minimum required size to express the operand. 

For instance the operand in `lda 42` can either be interpreted to be a zero-page or absolute address, but 6502.Net will choose zero-page. Similarly, for the 65C816 the operand in `lda $c000` could either be an absolute or long address, but 6502.Net will again choose the shorter instruction to assemble. 

You can change this behavior explicitly by pre-fixing the operand with the bit-size of the desired addressing mode enclosed in square brackets.

```
            * = $c000
            // zero-page loadA
            lda 42          // > .c000 a5 2a

            // absolute loadA
            lda [16] 42     // > .c002 ad 2a 00

            // long jsr to bank 0 $ffd2
            jsr [24] $ffd2  // > .c005 22 d2 ff 00
```
See also `--Wambiguous-zp` in the [command-line options](https://github.com/informedcitizenry/6502.Net/wiki/Reference#command-line-options) section.

## 65xx Long Branch Pseudo Mnemonics

For convenience, long branch instructions are available to the programmer, where the distance is calculated to the offset relative to the current instruction before assembly, and if the branch is too far, an absolute jump is created. The pseudo-ops for these long branches are **`jcc`**, **`jcs`**, **`jeq`**, **`jmi`**, **`jne`**, **`jpl`**, **`jvc`**, and **`jvs`**.

```
            * = $c000
            lda ($19),y
            jne $c100
            ldx #0
            ...
            /* gets assembled as =>
            .c000  b1 19          lda ($19),y
            .c002  f0 03          beq $c007
            .c004  4c 00 c1       jmp $c100
            .c007  a2 00	      ldx #$00
            */
```
There is one additional pseudo branch available for 6502 mode when the option `--enable-branch-always` is set. This re-interprets the **`bra`** mnemonic as **`bvc`**, which is effectively a branch always instruction.

Naturally, these pseudo-branch mnemonics break compatibility with nearly all other assemblers.

## 6502i

If either the `--cpu` option argument or **`.cpu`** directive argument is **`"6502i"`**, the assembler will recognize mnemonics for various "illegal" (undocumented) 6502 opcodes. 6502.Net closely follows those used by [VICE](https://vice-emu.sourceforge.io/), a popular Commodore 64 emulator.

## 65816 

Immediate addressing in 65816 mode can emit different output based on the `p` register status. Eight-bit modes for registers are default, but 6502.Net can either infer the size when assembling **`rep`** and **`sep`** operations, or explicitly be told which size to use for which register in order to assemble the correct number of bytes for immediate mode operations. For automatically attempting to infer the register size, you can pass the command-line option `--autosize-registers` or include the **`.auto`** directive in your source. Conversely, the **`.manual`** directive turns this behavior off.

See [**.auto**](https://github.com/informedcitizenry/6502.Net/wiki/Reference#auto), [**.m8**](https://github.com/informedcitizenry/6502.Net/wiki/Reference#m8), [**.m16**](https://github.com/informedcitizenry/6502.Net/wiki/Reference#m16), [**.manual**](https://github.com/informedcitizenry/6502.Net/wiki/Reference#manual), [**.mx8**](https://github.com/informedcitizenry/6502.Net/wiki/Reference#mx8), [**.mx16**](https://github.com/informedcitizenry/6502.Net/wiki/Reference#mx16), [**.x8**](https://github.com/informedcitizenry/6502.Net/wiki/Reference#x8), and [**.x16**](https://github.com/informedcitizenry/6502.Net/wiki/Reference#x16).

## M65 Quad Modes

The MEGA65-based variant of the 65CE02 adds long and quad support through several new mnemonics:

```
adcq
aslq
andq
cpq
deq
eom
eorq
inq
ldq
lsrq
neg
orq
rolq
rorq
sbcq
stq
```
The conventions used to distinguish between base 6502/65CE02 mode and long/quad mode variants follows that of the [ACME](https://sourceforge.net/projects/acme-crossass/) cross-assembler.

```
    lda ($93),y // base 6502 indirect-indexed mode, assembles to: b1 93
    lda [$93],z // long mode, assembles to: ea b2 93
    ldq ($93),y // quad mode with new mnemonic, assembles to: 42 42 b1 93
    ldq [$93]   // quad-long mode, assembles to: 42 42 ea b2 93
```

Note also the **`nop`** mnemonic is unavailable in m65 mode because the opcode `$ea` is used to indicate long mode to the CPU.

## Z80 Implied Mode

All of the Z80 instructions that are implied to work on the accumulator, such as **`sub b`**, can also be written as **`sub a,b`**. Similarly, the logical operations, such as **`xor a`** can also be written as **`xor a,a`**.

