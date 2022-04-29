# 6502.Net, A .Net-Based Cross-Assembler for Several 8-Bit Microprocessors.

Version 3.1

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
  - [Arithmetic Operations](#arithmetic-operations)
    - [Unary operators](#unary-operators)
    - [Binary Operators](#binary-operators)
  - [Bitwise Operations](#bitwise-operations)
    - [Unary Operators](#unary-operators)
    - [Binary Operators](#binary-operators-1)
  - [Comparison Operations](#comparison-operations)
    - [Binary Operators](#binary-operators-2)
  - [Equality Operations](#equality-operations)
    - [Binary Operators](#binary-operators-3)
  - [Identity Equality Operations](#identity-equality-operations)
    - [Binary Operators](#binary-operators-4)
  - [Logical Operations](#logical-operations)
    - [Unary Operators](#unary-operators-1)
    - [Binary Operators](#binary-operators-5)
    - [Ternary Operators](#ternary-operators)
  - [String Operations](#string-operations)
    - [Binary Operators](#binary-operators-6)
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
- [Reference](#reference)
  - [How to Use](#how-to-use)
  - [Pseudo-Ops](#pseudo-ops)
    - [Introduction](#introduction)
    - [**.addr**](#addr)
    - [**.align**](#align)
    - [**.bankbytes**](#bankbytes)
    - [**.binary**](#binary)
    - [**.bstring**](#bstring)
    - [**.byte**](#byte)
    - [**.cbmflt**](#cbmflt)
    - [**.cbmfltp**](#cbmfltp)
    - [**.char**](#char)
    - [**.cstring**](#cstring)
    - [**.dint**](#dint)
    - [**.dword**](#dword)
    - [**.fill**](#fill)
    - [**.hibytes**](#hibytes)
    - [**.hiwords**](#hiwords)
    - [**.lint**](#lint)
    - [**.lobytes**](#lobytes)
    - [**.long**](#long)
    - [**.lowords**](#lowords)
    - [**.lstring**](#lstring)
    - [**.nstring**](#nstring)
    - [**.pstring**](#pstring)
    - [**.rta**](#rta)
    - [**.sbyte**](#sbyte)
    - [**.short**](#short)
    - [**.sint**](#sint)
    - [**.string**](#string)
    - [**.word**](#word)
  - [Other Directives](#other-directives)
    - [Introduction](#introduction-1)
    - [**.assert**](#assert)
    - [**.auto**](#auto)
    - [**.bank**](#bank)
    - [**.binclude**](#binclude)
    - [**.block**](#block)
    - [**.break**](#break)
    - [**.continue**](#continue)
    - [**.cpu**](#cpu)
    - [**.do**](#do)
    - [**.dp**](#dp)
    - [**.dsection**](#dsection)
    - [**.echo**](#echo)
    - [**.else**](#else--elseif--elseifconst--elseifdef)
    - [**.encoding**](#encoding)
    - [**.end**](#end)
    - [**.endblock**](#endblock)
    - [**.endenum**](#endenum)
    - [**.endif**](#endif)
    - [**.endmacro**](#endmacro)
    - [**.endnamespace**](#endnamespace)
    - [**.endpage**](#endpage)
    - [**.endproc**](#endproc)
    - [**.endrelocate**](#endrelocate)
    - [**.endrepeat**](#endrepeat)
    - [**.endswitch**](#endswitch)
    - [**.enum**](#enum)
    - [**.eor**](#eor)
    - [**.equ**](#equ)
    - [**.error**](#error)
    - [**.errorif**](#errorif)
    - [**.for**](#for)
    - [**.foreach**](#foreach)
    - [**.forcepass**](#forcepass)
    - [**.format**](#format)
    - [**.function**](#function)
    - [**.global**](#global)
    - [**.goto**](#goto)
    - [**.if**](#if)
    - [**.ifconst**](#ifconst)
    - [**.ifdef**](#ifdef)
    - [**.ifnconst**](#ifnconst)
    - [**.ifndef**](#ifndef)
    - [**.include**](#include)
    - [**.initmem**](#initmem)
    - [**.invoke**](#invoke)
    - [**.label**](#label)
    - [**.let**](#let)
    - [**.m8**](#m8)
    - [**.m16**](#m16)
    - [**.macro**](#macro)
    - [**.manual**](#manual)
    - [**.map**](#map)
    - [**.mx8**](#mx8)
    - [**.mx16**](#mx16)
    - [**.namespace**](#namespace)
    - [**.page**](#page)
    - [**.proc**](#proc)
    - [**.pseudopc**](#pseudopc)
    - [**.realpc**](#realpc)
    - [**.relocate**](#relocate)
    - [**.repeat**](#repeat)
    - [**.section**](#section)
    - [**.switch**](#switch)
    - [**.tfradp**](#tfradp)
    - [**.tfrbdp**](#tfrbdp)
    - [**.unmap**](#unmap)
    - [**.warn**](#warn)
    - [**.warnif**](#warnif)
    - [**.while**](#while)
    - [**.whiletrue**](#whiletrue)
    - [**.x8**](#x8)
    - [**.x16**](#x16)
 - [Built-in Functions](#built-in-functions)
 - [Command Line Options](#command-line-options)
   - [Output](#output)
   - [Directing Assembly](#directing-assembly)
   - [Diagnostics](#diagnostics)
   - [Config](#config)
- [Licensing and Legal](#licensing-and-legal)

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

If not set, the output filename defaults to `a.out`. See the [section on options](#command-line-options) below for more details. 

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

The byte and word extraction operators evaluate at the end of the full expression and thus are lowest in precendece, such that the expressions `<$ffd2+1` and `<($ffd2+1)` are identical.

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

A constant is defined using the assignment **`=`** operator or the [**.equ**](#equ) directive. 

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

See the definitions for [**.block**](#block) and [**.namespace**](#namespace) below for details on how to define and use scope blocks.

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
The program counter can never be assigned a value less than its current address, and it can never exceed the maximum 16-bit address, 65535. This is true even if the target architecture supports long (24-bit) addressing. See the [**.bank**](#bank) directive on how to get around this limitation.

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
See also `--Wambiguous-zp` in the [command-line options](#command-line-options) section.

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

See [**.auto**](#auto), [**.m8**](#m8), [**.m16**](#m16), [**.manual**](#manual), [**.mx8**](#mx8), [**.mx16**](#mx16), [**.x8**](#x8), and [**.x16**](#x16).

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

# Reference

## How to Use

Each definition lists its named followed by the form, either of its arguments, or by the entire definition statement. Every argument is denoted as such in italics as follows:

*`argument`*

Operand arguments for directives are typically expressions, and are denoted as such, unless their required form is a more specific type of expression, such as a string literal. Function arguments are more generally identifed as `value`. 

Optional arguments are placed between open and closed square brackets:

*`value`* [ **`,`** *`value`* ]

Repeated arguments that occur zero or more times are enclosed in curly braces instead:

*`expression`* { **`,`** *`expression`* }

For certain assembler directives, an entire statement may be listed below the defintion, such as when a label is required to precede the instruction:

*`ident`* **`.macro`** [ *`expression`* { **`,`** *`expression`* } ]

## Pseudo-Ops

### Introduction

A pseudo operation, or pseudo-op, directly controls data output. Pseudo-ops insert data needed for programs, such as points tables and string messages.

Unless noted, pseudo-ops generally can take string and numeric expressions in their argument lists. But some pseudo-ops are more appropriate for handling larger text data, since they do not have strict requirements around data sign and size. These pseudo-ops all end in **`string`**. 

The "numeric" pseudo-ops (such as **`.byte`**) can take string expressions, but the encoded value must meet the size and sign requirements of the operation. For instance, the following will assemble:

```
    .byte "h","e","l","l","o"
    .dword "help"
```

But this will not:

```
    .byte "hello" // cannot fit in a byte
```

This behavior differs from many other assemblers, where data directives can take a mix of text strings and values.

### **`.addr`**

*Operands: `expression`* | **`?`** { **`,`**  *`expression`* | **`?`** }

Generate one or more values between 0 and 65535 into the output, with byte order according to CPU endianness. This directive is like **`.word`** except that expressions must be integral. Wildcard **`?`** s represent uninitialized data, two bytes in size.

```
    .addr $2000,$3000,$4000
    .addr ? // uninitialized
```

### **`.align`**

*Operands: `expression`* [ **`,`** *`expression`* ]

Align the program counter to the argument. The first expression is the alignment value, a positive number between 0 and 65536. The second value is the fill bytes, up to the alignment. 

```
    * = $c037
    .align $100, $ea  // 201 nops
```

### **`.bankbytes`**

*Operands: `expression`* | **`?`** { **`,`**  *`expression`* | **`?`** } 

Extract the bank byte from expressions in the list to output. This directive performs an operation equivalent to **`^`** *`expression`* for each of the operands. Wildcard **`?`** s represent uninitialized data, one byte in size.

```
    .bankbytes $0dffff, $020300
    // > $0d, $02
```

### **`.binary`**

*Operands: `expression`* [ **`,`** *`expression`* [ **`,`** *`expression`* ] ]

Generate binary data from disk. The first expression is the file path. The second and third optional expressions are the offset and length of bytes to read from the file, respectively.

```
    .binary     "subroutines.prg",2  // strip off start address
    .binary     "mybin.bin"          // include all of 'mybin.bin'
    .binary     "subroutines.prg",2,1000
                  // strip off start address, only take first
                  // 1000 bytes thereafter.
```

### **`.bstring`**

*Operands: `expression`* | **`?`** { **`,`**  *`expression`* | **`?`** }

Output binary data from the text representation in the arguments. Wildcard **`?`** s represent uninitialized data, one byte in size.

```
.bstring "001110010011100000110111001101100011010100110100001100110011001000110001"
      // > 39 38 37 36 35 34 33 32 31
```

### **`.byte`**

*Operands: `expression`* | **`?`** { **`,`**  *`expression`* | **`?`** }

Generate one or more values between 0 and 255 into the output. Wildcard **`?`** s represent uninitialized data, one byte in size.

```
    .byte 1,2,3,4,?,?
```

### **`.cbmflt`**

*Operands: `expression`* | **`?`** { **`,`**  *`expression`* | **`?`** }

Generate the unpacked CBM/MBF encoded representation of one or more floating point numbers. This format is similar to the IEEE-754 floating point specification, and was adopted by several 8-bit home computers. Wildcard **`?`** s represent uninitialized data, 6 byte in size.

```
    .cbmflt 3.141592653
    // > 82 00 49 0f da a1
```

### **`.cbmfltp`**

*Operands: `expression`* | **`?`** { **`,`**  *`expression`* | **`?`** }

Generate the "packed" CBM/MBF encoded representation of one or more floating point numbers. This format is similar to the IEEE-754 floating point specification, and was adopted by several 8-bit home computers. Wildcard **`?`** s represent uninitialized data, 5 byte in size.

```
    .cbmfltp 3.141592653
    // > 82 49 0f da a1
```

### **`.char`**

*Operands: `expression`* | **`?`** { **`,`**  *`expression`* | **`?`** }

Generate one or more values between -128 and 127 into the output. This directive is identical to **`.sbyte`**. Wildcard **`?`** s represent uninitialized data, one byte in size.

```
    .char '3', -2, 84  // > 03 fe 54
```

### **`.cstring`**

*Operands: `expression`* | **`?`** { **`,`**  *`expression`* | **`?`** }

Insert a C-style null-terminated string into the assembly. Multiple arguments can be passed, with a null only inserted at the end of the argument list. If the expression is a string, the output bytes are per the active encoding, in byte order according to CPU endianness. 

Wildcard **`?`** s represent uninitialized data, one byte in size.

```
    .cstring "hello, world!"    // > 68 65 6c 6c 6f 2c 20 77
                                // > 6f 72 6c 64 21 00
    .cstring $ffd2              // > d2 ff 00
```

### **`.dint`**

*Operands: `expression`* | **`?`** { **`,`**  *`expression`* | **`?`** }

Generate one or more values between -2147483648 and 2147483647 into the output, with byte order according to CPU endianness. Wildcard **`?`** s represent uninitialized data, 4 bytes in size.

```
    .dint 18000000      // > 80 a8 12 01
```

### **`.dword`**

*Operands: `expression`* | **`?`** { **`,`**  *`expression`* | **`?`** }

Generate one or more values between 0 and 4294967295 into the output, with byte order according to CPU endianness. Wildcard **`?`** s represent uninitialized data, 4 bytes in size.

```
    // 65xx 
    .dword $deadfeed     // > ed fe ad de
    // 6809
    .dword $deadfeed     // > de ad fe ed
```

### **`.fill`**

*Operands: `expression`* [ **`,`** *`expression`* ]

Fill the output a specified number of times, advancing the program counter accordingly. The first expression is the number to advance the program counter, a positive number between 0 and 65536. The second, optional expression is the fill bytes, up to the count (but not beyond). 

```
    .fill 5,$ffd2 // > d2 ff d2 ff d2
```

If not second expression is given, then the fill operation leaves data uninitialized.

```
    * = $1000
playerdata   .fill 32 // program counter is $1020
```

### **`.hibytes`**

*Operands: `expression`* | **`?`** { **`,`**  *`expression`* | **`?`** }

Extract the most significant byte from expressions in the list to output. This directive performs an operation equivalent to **`>`** *`expression`* for each of the operands. Wildcard **`?`** s represent uninitialized data, one byte in size.

```
    .hibytes $1000,$2000,$3000 // > 10 20 30
```

### **`.hiwords`**

*Operands: `expression`* | **`?`** { **`,`**  *`expression`* | **`?`** }

Extract the most significant word-sized data from expressions in the list to output. Wildcard **`?`** s represent uninitialized data, two bytes in size.

```
    .hiwords $1100ff, $2200ff // > 00 11 00 22
```

### **`.lint`**

*Operands: `expression`* | **`?`** { **`,`**  *`expression`* | **`?`** }

Generate one or more values between -8388608 and 8388607 into the output, with byte order according to CPU endianness. Wildcard **`?`** s represent uninitialized data, 3 bytes in size.

```
    .lint  -80000    // > 80 c7 fe
```

### **`.lobytes`**

*Operands: `expression`* | **`?`** { **`,`**  *`expression`* | **`?`** }

Extract the least significant byte from expressions in the list to output. This directive performs an operation equivalent to **`<`** *`expression`* for each of the operands. Wildcard **`?`** s represent uninitialized data, one byte in size.

```
        .lobytes $ffcf, $ffd2 // > cf d2
```

### **`.long`**

*Operands: `expression`* | **`?`** { **`,`**  *`expression`* | **`?`** }

Generate one or more values between 0 and 16777215 into the output, with byte order according to CPU endianness. Wildcard **`?`** s represent uninitialized data, 3 bytes in size.

```
    .long   $ffdd22   // > 22 dd ff
```

### **`.lowords`**

*Operands: `expression`* | **`?`** { **`,`**  *`expression`* | **`?`** }

```
    .lowords $30_1000, $40_2000 // > 00 10 00 20
```

Extract the least significant word-sized data from expressions in the list to output. This directive performs an operation equivalent to **`&`** *`expression`* for each of the operands. Wildcard **`?`** s represent uninitialized data, two bytes in size.


### **`.lstring`**

*Operands: `expression`* | **`?`** { **`,`**  *`expression`* | **`?`** }

Insert a a string into the assembly, each byte shifted to the left. Multiple arguments can be passed, with the low bit set on the final byte of the argument list. If the highest bit of any output byte is set, the assembler will error. For string expressions, the output bytes are per the active encoding, in byte order according to CPU endianness. 

Wildcard **`?`** s represent uninitialized data, one byte in size.

```
        and a               // clear carry
        ld  de,screenbuf
        ld  hl,message
-       ld  a,(hl)          // next char
        rrca                // shift right
        ld  (de),a          // save in buffer
        jr  c,done          // carry set on shift? done
        inc hl              // else next char
        inc de              // and buff
        jr  -               // get next
done    ret
message .lstring "HELLO"    // > 90 8a 98 98 9f
```

### **`.nstring`**

*Operands: `expression`* | **`?`** { **`,`**  *`expression`* | **`?`** }

Insert a string into the assembly. Multiple arguments can be passed. This directive is similar to **`.lstring`**, but with high bit set on the final byte of the argument list instead of the low bit. If the highest bit of any output byte is set, the assembler will error. For string expressions, the output bytes are per the active encoding, in byte order according to CPU endianness. 

Wildcard **`?`** s represent uninitialized data, one byte in size.

```
        ld  de,screenbuf
        ld  hl,message
-       ld  a,(hl)          // next char
        ld  b,a             // copy to .b to test high bit
        and %01111111       // turn off high bit...
        ld  (de),a          // and print
        rlc b               // high bit into carry
        jr  c,done          // if set we printed final char
        inc hl:inc de       // else increment pointers
        jr -                // get next
message .nstring "hello"    // > 68 65 6c 6c ef
```

### **`.pstring`**

*Operands: `expression`* | **`?`** { **`,`**  *`expression`* | **`?`** }

Insert a Pascal-style string into the assembly. Multiple arguments can be passed, with the first byte of the output denoting the total size in bytes of all expressions in the list. If the expression is a string, the output bytes are per the active encoding, in byte order according to CPU endianness. 

Wildcard **`?`** s represent uninitialized data, one byte in size.

```
    .pstring $23,$24,$25,$26,1024 // > 06 23 24 25 26 00 04
    .pstring "hello"              // > 05 68 65 6c 6c 6f
```


### **`.rta`**

*Operands: `expression`* | **`?`** { **`,`**  *`expression`* | **`?`** }

Generate one or more values between 1 and 65535 minus one into the output. This directive is like **`.word`** except that expressions must be integral and the value of each expression in the list is decremented by one. Useful for so-called "return jump" tables for 6502-based CPUs. Wildcard **`?`** s represent uninitialized data, two bytes in size.

```
chrin   = $ffcf
chrout  = $ffd2
rtsjmp  txa                 // .x := index of jump
        asl a               // double it
        tax
        lda jumptable+1,x   // push high byte
        pha
        lda jumptable,x     // push low byte
        pha
        rts                 // do the jump
jumptable
        .rta chrout, chrin  // > d1 ff ce ff
```

### **`.sbyte`**

*Operands: `expression`* | **`?`** { **`,`**  *`expression`* | **`?`** }

Generate one or more values between -128 and 127 into the output. This directive is identical to **`.char`**. Wildcard **`?`** s represent uninitialized data, one byte in size.

```
    .sbyte 127, -3  // 7f fd
```

### **`.short`**

*Operands: `expression`* | **`?`** { **`,`**  *`expression`* | **`?`** }

Generate one or more values between -32768 and 32767 into the output, with byte order according to CPU endianness. This directive is identical to **`.sint`**. Wildcard **`?`** s represent uninitialized data, two bytes in size.

```
    .short -16384        // > 00 c0
```

### **`.sint`**

*Operands: `expression`* | **`?`** { **`,`**  *`expression`* | **`?`** }

Generate one or more values between -32768 and 32767 into the output, with byte order according to CPU endianness. This directive is identical to **`.short`**. Wildcard **`?`** s represent uninitialized data, two bytes in size.

```
    .short -32768        // > 00 80
```

### **`.string`**

*Operands: `expression`* | **`?`** { **`,`**  *`expression`* | **`?`** }

Output data into assembly. Multiple arguments can be passed, with a null only inserted at the end of the argument list. If the expression is a string, the output bytes are per the active encoding, in byte order according to CPU endianness. 

Wildcard **`?`** s represent uninitialized data, one byte in size.

```
    .string "hello, world!"    // > 68 65 6c 6c 6f 2c 20 77
                               // > 6f 72 6c 64 21 00
    .string $ffd2              // > d2 ff 00
```

### **`.word`**

*Operands: `expression`* | **`?`** { **`,`**  *`expression`* | **`?`** }

Generate one or more values between 0 and 65535 into the output, with byte order according to CPU endianness. Wildcard **`?`** s represent uninitialized data, two bytes in size.

## Other Directives

### Introduction

None of the directives below generate code or data, but are used primarily to control assembler behavior, and in some cases are architecture-specific. Some directives apply only during the preprocessing phase of source text tokenization, and are noted as such. 

### **`.assert`**

*Operands: `expression`* [ **`,`** *`expression`* ]

Assert the truth of an expression. If the assertion fails, an error is logged. A custom error can optionally be specified.


### **`.auto`**

*Operands*: None

Direct the assembler to adjust the register size automatically when assembling **`rep`** and **`sep`** operations when the assembler is in 65816 mode. Note this behavior can also be enabled with the `--autosize-registers` option from the command-line. 

```
    lda #$c0
    .auto
    rep #%0010_0000
    lda #$c000
```
See also [**.m8**](#m8), [**.m16**](#m16), [**.manual**](#manual), [**.mx8**](#mx8), [**.mx16**](#mx16), [**.x8**](#x8), and [**.x16**](#x16).

### **`.bank`**

*Operands: `expression`*

Set the current bank for calculating symbols in long addressing mode instructions. Used for code with symbols that lie outside the 64KiB boundary, for example for C128 development and 65816 long address instructions.

 By default the current bank is 0. The expression is a value between between 0 and 255.

```
             .cpu "65816"
             jmp somewherefar  // > 5c 00 f0 ff 
             ...
             .bank $ff
             * = $f000  
somewherefar jmp somewherefar   // > 4c 00 f0
```
If the option `--reset-pc-on-bank` is set, this operation will reset the program counter.

### **`.binclude`**

*Operands: `string-literal`*

Include a source file and enclose the expanded source in a scope block. The specified file is 6502.Net-compatible source. If no label precedes the directive then all symbols inside the included source will be inaccessible. 

```
    // Included source is expanded here but no symbols
    // within it are accessible.
    .binclude "inaccessible-source.s" 

    // Included source is expanded and symbols are now
    // in the "mylib" scope
mylib   .binclude "mylib.s"

    jmp mylib.foo   
```

Note that because this directive is evaluated at the preprocessing phase, it is case insensitive, and is not affected by the `-C` option.

See also [**.include**](#include)

### **`.block`**

*Operands:* None

Define a scoped block for symbols, which is useful for preventing label definition clashes. Blocks are closed with the **`.endblock`** directive.

A label preceding the directive is treated like a regular label. All symbols inside the block are considered part of the label's scope, and can be referenced with dot-notation.

```
kernal .block
       chrin  = 0xffcf
       chrout = 0xffd2
       .endblock
       ...
chrout lda message,x
       jsr kernal.chrout   // this is a different
                           // chrout!
done   rts                 // this is not the done
                           // below!
       .block
       beq done            // the done below!
       nop
       nop
done   rts
       .endblock
```
Blocks without preceding labels are considered anonymous and all symbols defined within them are inaccessible outside the block. 

```
    .block
-   lda message,x
    beq done
    jsr $ffd2
    jmp -
done rts // done is inaccessible outside this block
    .block
```
Scopes defined by **`.block`** can only be created once.

See also [**.namespace**](#namespace).

### **`.break`**

*Operands:* None

Break control out of the current block, either a loop or [switch](#switch) case. If not present in such a block, the assembler will error.

```
    .for i=0, i<len(myarr), i++
        .if myarr[i] < 0
            .break
        .endif
        .byte i
    .next
```

### **`.continue`**

*Operands:* None

Returns control from the current block to the next iteration of the block's loop statement. If occurring outside in such a block, the assembler will error.

```
    .for i = 0, i < 16, i++
        .if i % 2 == 0
            .continue // assemble odd bytes only
        .endif
        .byte i
    .next
```

### **`.cpu`**

*Operands: `string-literal`*

Change the target CPU. If this directive appears as the first in the entire source (with a couple of exceptions detailed below), it sets the current CPU and restricts all subsequent uses to those within the specified CPU's family. This option is ignored when the command-line option `--cpu` is set.

```
    // first directive in source
    .cpu "6502"
    lda #$00
    // subsequently change to another CPU in 65xx family
    .cpu "65816"
    jsl mylong_address

    // illegal, will cause assembler error:
    .cpu "z80" 
    ld (hl),a 
```

The full list of supported CPUs by name and family are:

| Name    | Family     | Notable usage                                |
| ------- | ---------- | -------------------------------------------- |
| 4510    | 65xx       | 65CE02-based for the unreleased Commodore 65 |
| 6502    | 65xx       | Many popular 8-bit computer & arcade games   |
| 6502i*  | 65xx       | Undocumented 6502 instructions               |
| 65C02   | 65xx       | Apple *II*c, Atari Lynx                      |
| 65CE02  | 65xx       | Amiga serial port                            |
| c64dtv2 | 65xx       | Commodore 64 on a chip                       |
| HuC6280 | 65xx       | NEC PC Engine/Turbografix-16                 |
| i8080   | i8080/z80  | S80-based micros (MITS Altair, IMSAI 8080)   |
| m65     | 65xx       | Mega65, an open source port of the C65       |
| m6800   | m680x      | Tektronix 4500 series                        |
| m6809   | m680x      | Tandy Color Computer & arcade games          |
| R65C02  | 65xx       | Customized 65C02 used in Rockwell modems     |
| W65C02  | 65xx       | WDC update to the 65C02                      |
| z80     | i8080/z80  | Many popular 8-bit computers & arcade games  |

*-6502i is the 6502 with support for undocumented/illegal opcodes.

If **`.cpu`** is the first directive in a file that is included in the input source, and the **`.include`** directive in turn is the first in the source, **`.cpu`** would be considered the first directive in source, since **`.include`** is a text pre-processing directive, not a formal assembly directive.

```
    // inside "myz80lib.s"
    .cpu "z80"
stdout .equ $8000
    ...
    // inside main source file
    .include "myz80lib.s" // assembler is in z80 mode
```

Likewise, if a macro is defined with **`.cpu`** as its first directive and is expanded into the first place in source, then **`.cpu`** is considered the first directive.

```
mycpumac   .macro 
    .cpu "6809"
    .endmacro
    //---first non-macro directive in source
    .mycpumac  // the assembler is in 6809 mode
```

### **`.do`**

*Operands:* None

Repeat assembling the series of statements following the **`.do`** until the expression in the closing **`.whiletrue`** statement evaluates to true. This loop construct is similar to **`.for`** and **`.while`** except that the block of statements are guaranteed to be executed at least once. 

```
    // output 6 nops
    .let i = 0
    .do 
    nop
    .whiletrue i++ < 5
```

### **`.dp`**

*Operands:* None

Sets or resets the assembler from direct page mode for 65816 and M6809 assembly. Direct page mode treats direct page instructions as extended instructions, and vice versa.

```
    .cpu "65816"
    .dp $ff
    lda $ffd2 // > 96 d2
    .dp 0	
    lda $ffd2 // > b6 ff d2
```

### **`.dsection`**

*Operands: `string-literal`* **`,`** *`expression`* [ **`,`** *`expression`* ]

Define a named code section. 

In 6502.Net, there are several ways to manipulate the program counter. One such way is to define named sections of ranges of target addresses. The expression operand following the string name denotes the start of the section. It is required and must be a positive integer less than 65535.

```
   .dsection "himem", $f000
```

All sections must be defined before they are used, and before the program counter is advanced by any other means, either by code generation, selecting a defined section, or setting the program counter directly.

The third operand is optional and denotes the end of the section exclusive, and must be an integer in the range between 1 and 65536.

```
   .dsection "zp",$02,$0100
```
See [**.section**](#section) for more information on using sections.


### **`.echo`**

*Operands: `expression`*

Send the expression to the output stream.

```
    .echo "HELLO!" // nothing is assembled but a friendly message is printed
```

### **`.else`** , **`.elseif`** , **`.elseifconst`** , **`.elseifdef`**

See [**.if**](#if).

### **`.encoding`**

*Operands: `string-literal`*

Select the text encoding for assembly output. By default, data generated from text strings is UTF-8. But there are cases where this is not desired.

There are four pre-defined encodings:

| Encoding  | Description            |
| --------- | ---------------------- |
| none      | UTF-8 (default)        |
| atascreen | Atari screen codes     |
| cbmscreen | Commodore screen codes |
| petscii   | PETSCII                |

```
    * = $0400
    .encoding "cmbscreen"
    .string "HELLO, WORLD!" // > 08 05 0c 0c 0f 2c 20 17  
                            // > 0f 12 0c 04 21
```

Custom encodings are created simply by selecting them:

```
    .encoding "myencoding"
```
Newly created encodings will generate UTF-8 output. 

All encodings except **`"none"`** can be changed using the **`.map`** directive. 

It is worth noting that, for the Commodore-specific encodings, several of the glyphs in those platforms can be represented by their Unicode counterparts. For instance, for PETSCII encoding, **`♥`** outputs to 211 as expected.


### **`.end`**

*Operands:* None

Terminate source processing in the current source file. This directive effectively tells the assembler it has reached the end of the file.

```
    jsr $ffd2
    beq done            // oops!
    rts
    .end                // stop everything
done    ...             // assembly will never
                        // reach here!
```
This is a preprocessing directive that is case-insensitive and not affected by the `-C` directive.

### **`.endblock`**

*Operands:* None

Closes a scoped block denoted by a **`.block`** statement. If preceded by a label, the label is considered part of the block's scope. See [**.block**](#block) above for full usage.

### **`.endenum`**

*Operands:* None

Closes an enumeration definition. See [**.enum**](#enum) below definition and usage.

### **`.endif`**

*Operands:* None

Closes an **`.if`**-type block. See [**.if**](#if) and its alternatives below for definition and usage.

### **`.endmacro`**

*Operands:* None

Marks the end of a macro definition. If preceded by a label or anonymous reference, that symbol is considered part of the macro definition for scoping purposes. As it is a preprocessing directive, it is case-insensitive and not affected by the `-C` directive.

See [**.macro**](#macro) below for full usage on macros.

### **`.endnamespace`**

*Operands:* None

Closes the current declaration of a namespace block. See [**.namespace**](#namespace) below for definition and usage.

### **`.endpage`**

*Operands:* None

Closes a page block. See [**.page**](#page) below for definition and usage.

### **`.endproc`**

*Operands:* None

Closes a procedure block. See [**.proc**](#proc) below for definition and usage.

### **`.endrelocate`**

*Operands:* None

Synchronizes the logical program counter to the real program counter. This directive is identical to **`.realpc`**.

```
    .endrelocate // logical Program counter is now the same as program counter
```

See [**.relocate**](#relocate) below for a full explanation of this directive.

### **`.endrepeat`**

*Operands:* None

Closes a repeat loop block. See [**.repeat**](#repeat) below for definition and usage.

### **`.endswitch`**

*Operands:* None

Closes a switch block declaration. See [**.switch**](#switch) below for definition and usage.

### **`.enum`** 

*Statement: `ident`* **`.enum`**

Declares an enumeration consisting of named integral constants. By default the constants in the list increment one by one, starting with 0. But the values can be controlled with assignments, so long as the value assigned is constant.

```
direction  .enum
left
right
down
up
           .endenum
           ldx #direction.down // > a2 02

status     .enum
created = 201
pending         // pending automatically is 202
notfound = 404
servererror = 503 
           .endenum
```

### **`.eor`**

*Operands: `expression`*

Transforms each byte in the output by performing a bitwise XOR operation on it. This is mainly useful for simple masking of code and data.

```
    .eor $ff
    .byte 0,1,2,3       // > ff fe fd fc
```

### **`.equ`**

*Statement:* ( *`ident`* | **`*`** ) **`.equ`** *`expression`*

Define a constant or set the program counter to the expression. For constants the expression can be any valid expression; for the program counter it must be numeric. This directive can be considered identical to a statement with an assignment **`=`** operator.

```
chrin      .equ $ffcf
```

### **`.error`**

*Operands: `expression`*

Prints a custom error to console output. The error is treated like any assembler error and will cause failure of assembly. 

```
    .error "We haven't fixed this yet!"
```

### **`.errorif`**

*Operands: `expression`* **`,`** *`string-literal`*

Prints a custom error to the console if the condition is met. Useful for sanity checks and assertions. The error is treated like any assembler error and will cause failure of assembly. The first expression must be a valid condition.

```
* = $0800
    nop
    .errorif * > $0801, "Uh oh!" /* 
                                   if program counter
                                   is greater than 2049,
                                   raise a custom
                                   error
                                */
```

### **`.for`**

*Operands:* [ *`expression`* ] **`,`** [ *`expression`* ] **`,`** *`expression`*

Repeat the execution of the series of statements in the block until a condition, if specified is met. The first expression is a variable assignment, and is optional, as is the second, the condition. The third expression, an assignment, is required.

Symbols declared inside the **`.for`** block are inaccessible outside of the block, including variables declared in the **`.for`** statement itself. 

Beware that the assembler does not check for infinite loops. 

**`.for`** blocks are closed by a corresponding **`.next`** statement.

```
    // generate 5 nops
    .for i = 0, i < 5, i++
        nop
    .next
```

### **`.foreach`**

*Operands: `ident`* **`,`** *`expression`*

Iterates through each element in a sequence, either characters in a string or member elements of an array. **`.foreach`** blocks are closed by a corresponding **`.next`** statement.

```
    .foreach dog, ["FIDO", "ROVER"]
        .foreach chr, dog
           .byte chr
        .next
    .next
```

Symbols defined inside the **`.foreach`** block are inaccessible outside of the block, including the iteration variable declared in the **`.foreach`** statement itself.

Existing variable symbols cannot be reused as iterator variables.

```
    .let myiter = 0
    .foreach myiter, [1,2,3,4,5] // will error because 'myiter' was previously declared
        .echo myiter
    .next
```

When iterating a dictionary, the iteration yields an immutable key-value pair that can be accessed as follows:

```
    .foreach entry, dict
        lda #entry.key
        sta enntry.value
    .next
```

### **`.forcepass`**

*Operands:* None

Force the assembler to make at least two passes through the source. This directive is usually not necessary.

```
mylabel = 3
    lda #mylabel
    .forcepass
```

### **`.format`**

*Operands: `string-literal`*

Set the format of the assembly output. This directive cannot be invoked once assembly has begun. Note that if the `-E` or `--patch` option is passed this directive is ignored.

```
    .format "d64" // assemble as a D64 image
    lda #0
    ...
```

Many formats are specific to the CPU family of the source, though some are available to all CPU types. The full list of valid formats are:

| Format     | CPU Family | Description                                             |
| ---------- | ---------- | ------------------------------------------------------- |
| amsdos     | i8080/z80  | Amstrad CPC DOS (disk)                                  |
| amstap     | i8080/z80  | Amstrad CPC DOS (tape)                                  |
| apple2     | 65xx       | Apple ][ binary with Apple DOS header                   |
| atari-xex  | 65xx       | Atari 8-bit binary with XEX header                      |
| bytesource | All        | Refactor source as **`.byte`** statements               |
| cart       | 65xx       | Vice/CCS64-compatible cartridge image                   |
| cbm        | 65xx       | Commodore DOS binary with load address header (default) |
| d64        | 65xx       | Commodore emulator D64 disk image format                |
| flat       | All        | Flat binary with no header                              |
| hex        | All        | Hex dump of the binary output as plain text             |
| msx        | i8080/z80  | MSX                                                     |
| srec       | All        | Motorola S-record                                       |
| srecmos    | All        | MOS Technology formatted file (S-record variant)        |
| t64        | 65xx       | Commodore emulator T64 tape image format                |
| zx         | i8080/z80  | ZX Spectrum                                             |

### **`.function`**

*Statement: `ident`* **`.function`** [ *`ident`* [ **`=`** *`expression`* ] { **`,`** *`ident`* [ **`=`** *`expression`*  ] } ]

Defines a custom function. If the function is expected to be used in an expression, a **`.return`** statement with a return value is required. 

```
factorial .function num
        .if num < 2 : .return 1
        .else : .return num * factorial(num-1)
        .endif
    .endfunction
    .word factorial(6) // > d0 02
```

Otherwise a function can be called with the **`.invoke`** statement.

```
boundscheck .function amount, bound
                .errorif amount > bound, "Out of bounds!"
            .endfunction
            .invoke boundscheck(*+variable, $1000)
```

Functions can be defined anywhere in source, but only in the global scope, and must be defined before they can be called.

Parameters can be assigned optional default values.

```
calculate_basic \
    .function sob=2049, eob=0xa000
        .return eob-sob
    .endfunction
```

No assembly output from mnemonics and pseudo-ops can be generated inside a function, though the program counter can be changed, and mutation of existing output can be achieved using the `poke` function. All symbols declared inside functions are considered local to it, including its parameters.

### **`.global`**

*Statement: `ident`* **`.global`** *`expression`*

Define a constant that is global in scope, irrespective of the current scope in which it is declared.

```
                .block
GLOBAL_CONST    .global 33
                .endblock
```

### **`.goto`**

*Operands: `label`*

Move assembly forward to the specified label. The label must be in the same scope, or enclosing scope as the statement.

```
                .if V > 0
                    .goto INIT
                .endif
                pop bc     // will not assemble if V > 0
INIT            xor a,a
```

### **`.if`**

*Operands: `expression`*

If the condition evaluates to true, assemble the series of statements following the **`.if`** statement until reaching an alternative condition statement in the form of **`.else`**, **`.elseif`**, **`.elseifconst`**, **`.elseifdef`**, **`.elseifnconst`**, or **`.elseifndef`**, or until reaching an **`.endif`** statement.

```
    .if * > $ff && * < $200
       .fill $100,$ea // fill stack with NOPs
    .endif
```

If the condition evaluates to false, then assembly will skip until either the next alternative statement or until **`.endif`**.

```
    .if somevar > 2
        nop:nop // two nops
    .else 
        nop  // only a single nop
    .endif
```

### **`.ifconst`**

*Operands: `expression`*

If the expression is a constant expression, assemble the series of statements following the **`.ifconst`** statement until reaching an alternative condition statement in the form of **`.else`**, **`.elseif`**, **`.elseifconst`**, **`.elseifdef`**, **`.elseifnconst`**, or **`.elseifndef`**, or until reaching an **`.endif`** statement.

```
    .ifconst MATH_PI 
        .cbmfltp MATH_PI * r^^2
    .endif
```

If the condition is not constant, then assembly will skip until either the next alternative statement or until **`.endif`**.

```
    .let somevar = 2
    .ifconst somevar // this will always be false
        nop:nop // two nops
    .else 
        nop  // only a single nop
    .endif
```

### **`.ifdef`**

*Operands: `ident`*

If the identifier is a defined, assemble the series of statements following the **`.ifdef`** statement until reaching an alternative condition statement in the form of **`.else`**, **`.elseif`**, **`.elseifconst`**, **`.elseifdef`**, **`.elseifnconst`**, or **`.elseifndef`**, or until reaching an **`.endif`** statement.

```
    .ifdef DEBUGGING
        .echo format("Program counter is ${0:X4}", *)
    .endif
```

If the identifier is not defined, then assembly will skip until either the next alternative statement or until **`.endif`**.

```
    .ifdef LONG_MODE
        jsl long_call 
    .else 
        .error "Long mode not supported."
    .endif
```

A note about **`.ifdef`** and its alternatives in regards to constants and labels. Even though constants and labels are technically defined before the statement is evaluated, the assembler tracks where in source labels are defined, and therefore knows if a label has in fact been defined before evaluating **`.ifdef`** statements.


### **`.ifnconst`**

*Operands: `expression`*

If the expression is not constant, assemble the series of statements following the **`.ifnconst`** statement until reaching an alternative condition statement in the form of **`.else`**, **`.elseif`**, **`.elseifconst`**, **`.elseifdef`**, **`.elseifnconst`**, or **`.elseifndef`**, or until reaching an **`.endif`** statement.

```
    .ifnconst MATH_PI // this will never be true
        nop:nop
    .endif
```

If the expression is constant, then assembly will skip until either the next alternative statement or until **`.endif`**.

```
    .ifnconst MY_COMPLEX_LABEL
        nop:nop 
    .else 
        nop  
    .endif
``` 

### **`.ifndef`**

*Operands: `ident`*

If the identifier is not defined, assemble the series of statements following the **`.ifndef`** statement until reaching an alternative condition statement in the form of **`.else`**, **`.elseif`**, **`.elseifconst`**, **`.elseifdef`**, **`.elseifnconst`**, or **`.elseifndef`**, or until reaching an **`.endif`** statement.

```
    .ifndef CPU_6502
        bra some_location
    .endif
```
If the identifier is defined, then assembly will skip until either the next alternative statement or until **`.endif`**.

```
    .ifndef LONG_MODE
        .error "Long mode not supported."
    .else 
        jsl long_call
    .endif
```

### **`.import`**

*Operands: `ident`*

Import a scoped symbol into the current search path when resolving symbol names. 

When referencing symbols defined in a different scope, by default it is necessary to resolve them using their fully qualified name. This directive allows one to refer them by their simple name. 

```
myblock .block
    myconstant = 3
        .endblock
.import myblock
    myglobal = myconstant 
```

The imported symbol must be a valid scope symbol defined either with [**.block**](#block) or [**.namespace**](#namespace) in the global scope.

### **`.include`**

*Operands: `string-literal`*

Include 6502.Net compatible source file into assembly.

```
    .include "mylib.s"
    // mylib is now part of source
```
Note that, because this directive is evaluated at the preprocessing phase, it is case insensitive, since all preprocessor directives are case insensitive, so **`.INCLUDE`** could be used as viable alternative and the `-C` option does not affect it.

See also [**.binclude**](#binclude).

### **`.initmem`**

*Operands: `expression`*

Initialize memory in the address space to the expression. Expression must be between -128 and 127.

```
    .initmem -1 // all fill bytes are now $ff

```

### **`.invoke`**

*Operands: `expression`*

Invoke a function. The expression must be a valid function call. This directive is useful for changing assembly run-time state, or accomplishing some repeated task.

```
boundscheck \
    .function amount, bound
        .errorif amount > bound, "Out of bounds!"
    .endfunction
    .invoke boundscheck(*+variable, $1000)
```

### **`.label`**

*Statement: `ident`* **`.label`**

Mark a label for a **`.goto`**. In prior versions of 6502.Net, labels were read and defined during the first pass of assembly. If a **`.goto`** statement to a previously read label was encountered, the asssembler would error unless the label was explicitly marked with the **`.label`** directive. 

As of version 3.0, all labels and scopes are defined prior to first pass, so this command becomes unnecessary and deprecated.

```
ten		.label
		.echo "hello"
twenty	.goto ten
```

### **`.let`**

*Operands: *`expression`* { **`,`** *`expression`* }

Declares or mutates one or more variables. Each expression in the list must be a variable assignment. 

```
    .let myintvar = 3, mystringvar = "HELLO", 
        myarrayvar = [
            $ffcf, $ffd2
        ]
```

### **`.m8`**

*Operands:* None

Directs the assembler to treat immediate mode operations on the accumulator as 8-bit (one byte). Useful for when the assembler is in 65816 mode. Note accummulator size can be auto-deduced using the `.auto` directive or the `--autosize-registers` command-line option..

```
    sep #$20
    .m8
    lda #$13
```

### **`.m16`**

*Operands:* None

Directs the assembler to treat immediate mode operations on the accumulator as 16-bit (two bytes). Useful for when the assembler is in 65816 mode. Note accummulator size can be auto-deduced using the `.auto` directive or the `--autosize-registers` command-line option.

```
    rep #$20
    .m16
    lda #$1234
```

### **`.macro`**

*Statement: `ident`* **`.macro`** [ *`ident`* [ **`=`** *`user_text`* ] { **`,`** *`ident`* [ **`=`** *`user_text`*  ] } ]

Define a macro. Macros are text substitutions that are defined once, then expanded as text substitution wherever invoked. In this way, they are reusable snippets of code. 

```
cr  .macro
    lda #'\r'
    jsr $ffd2
    .endmacro
```

Macros are invoked with a leading **`.`** preceding the macro name, much like a directive.

```
    .cr // will expand to:
/*
    lda #'\'r
    jsr $ffd2
*/
```

Optional arguments are treated as parameters to pass as text substitutions in the macro source where referenced, with a leading either a backslash **`\`** or as **`@{param}`** from within a string, either by name or by number in the parameter list. 

```
/* macro with named parameter */
inc16 .macro addr
    inc \addr
    bne +
    inc \addr+1
+   .endmacro

/* macro with parameters referenced by one-based parameter index number */
dec16 .macro
    bne +
    dec \1+1
+   dec \1
    .endmacro

/* macro with parameter to interpolate into a string */
taco .macro tuesday
    .string "I'll have @{tuesday}"
    .endmacro
    .taco "fish"
/* expands to:
    .string "I'll have fish"
*/
```

Parameters can be given default values to make them optional upon invocation. 

```
basic .macro sob=2049, start="2061"
    * = \sob
    .word eob,10
    .byte $93
    .cstring "@{start}"
eob .word 0

    .basic 
/* expands to:
    * = 2049
    .word eob,10
    .byte $93
    .cstring "2061"
eob .word 0
*/
```

An example of the above with passed parameters would be:
```
   .basic $1000, "4108"
```

All symbols in the macro definition are local, because when expanded they are placed in their own scope blocks, so macros can be re-used with no symbol clashes.

If a label precedes a macro invocation, all constants expanded inside the macro are part of that label's scope. In this way, macros can be used like C structs.

```
point   .macro x=0, y=0
x_coord .char \x
y_coord .char \y
        .endmacro

player_pos .point 
enemy_pos  .point 64,127

        lda #player_pos.x_coord
        cmp #enemy_pos.x_coord
```

Macros can also reference other macros.

```
m1 .macro a1,a2
    lda \a1
    adc \a2
    .endmacro

m2 .macro a1,a2,a3
    .m1 \a1,\a2
    sta \a3
    .endmacro
    .m2 $1000,$2000,$3000
/* expands to:

    lda $1000
    adc $2000
    sta $3000
*/
```

Arguments passed to macros do not necessarily have to be expressions--they can be anything the assembler recognizes as valid source. This allows even code to be passed as an argument:

```
long_branch .macro mnemif, mnemifnot, dest
    offset := \dest-(* + 2)
    .if offset < INT8_MIN || offset > INT8_MAX
        \mnemifnot * + 5
        jmp \dest
    .else
        \mnemif \dest
    .endif
    .long_branch bne,beq,$2000
```

Macros are similar in form and feature to functions, but have a few important differences. First is that, unlike functions, macro definition and expansion occurs during preprocessing, so the **`.macro`** and **`.endmacro`** keywords are case-insensitive and are not affected by the `--C` option. 

Second, unlike functions, statements inside macro definitions can generate code. But also, unlike functions, macros cannot be invoked as part of expressions.

Third, because macros are textual substitution, the more they are used the larger the source becomes, and therefore, the larger the output potentially. 


### **`.manual`**

*Operands:* None

Directs the assembler not to automatically adjust the register size when assembling **`rep`** and **`sep`** operations when the assembler is in 65816 mode. This is the default behavior. See also the [**.auto**](#auto), [**.m8**](#m8), [**.m16**](#m16), [**.mx8**](#mx8), [**.mx16**](#mx16), [**.x8**](#x8), and [**.x16**](#x16) directives.

```
    .auto
    rep #$20 // Immediate mode now 16-bits for accumulator
    .manual 
    sep #$20 // Immediate mode is still 16-bits
    lda #$13 //
```

### **`.map`**

*Operands: `expression`* [ **`,`** *`expression`* ] **`,`** *`expression`*

Maps a character or range of characters to custom binary output in the selected encoding. See [**.encoding**](#encoding) above for details on encodings.

This directive allows for changing the encoding (except for the built-in encoding **`"none"`**, which cannot be changed.)

The arguments can take a few forms. To map a single character to a custom encoding, the first expression in the list is either any that represents a valid Unicode codepoint, or a single-character string literal. The second expression is the output value.

```
    .encoding "myencoding"
    .map "A", 0 // Uppercase 'A' now outputs zeros

    .string "ABC" // > 00 42 43
    lda #'A' // > a9 00

    .map "\u03c0", $7e // petscii  
```

Ranges of characters can be mapped in one of two ways. 

The first is if the expression is a two-character string, the second character has a higher Unicode codepoint than the first. This means a series of characters within the range of the two will be mapped, and the second argument therefore is the first mapped substitution in the series.

```
    .map "AZ", 0

    .string "HELLO" // > 04 07 0b 0b 0e
```

The second way is to pass three arguments, the first two representing codepoints, with the third now being the output series.

```
    .map 0x48, 0x5a, 0x00

    .string "HELLO" // > 04 07 0b 0b 0e
```

A word of caution: Expressions containing a character literal mapped to a custom code will evaluate the character literal accordingly. This may produce unexpected results.

```
    .map 'A', 'a'
    .map 'a', 'A' // this is now the same as .map 'a', 'a'
```

Instead express character literals as one-character strings in double-quotes, which will resolve to UTF-8 values.

### **`.mx8`**

*Operands:* None

Directs the assembler to treat all immediate mode operations as 8-bit (one byte). Useful for when the assembler is in 65816 mode. Note accummulator and index register sizes can be auto-deduced using the **`.auto`** directive or the `--autosize-registers` command-line option.

```
    sep #$30
    .mx8
    lda #$13
    ldx #$14
    ldy #$15
```

### **`.mx16`**

*Operands:* None

Directs the assembler to treat all immediate mode operations as 16-bit (two bytes). Useful for when the assembler is in 65816 mode. Note accumulator and index register sizes can be auto-deduced using the **`.auto`** directive or the `--autosize-registers` command-line option.

```
    rep #$30
    .mx16
    lda #$1234
    ldx #$5678
    ldy #$9abc
```

### **`.namespace`**

*Operands: `identifier`*

Define a reusable scope. Namespaces are particularly useful for sharing across several sources, or different parts within a scope. As with blocks, symbols inside non-anonymous namespaces can be accessed using dot-notation.

```
    .include "/src/menus.s" // includes a namespace called 'myapp'
    .namespace myapp
init    // ...
    .endnamespace
        // ...
    jsr myapp.init
    jsr myapp.buildmenus   // defined inside "/src/menus.s"	
```
Unlike scopes defined with **`.block`**, namespaces can be nested inline using **`.`** characters to separate them. Consider the following:

```
   .namespace MyOuterNS
   .namespace MyInnerNS
   //...
   .endnamespace
   .endnamespace
```
This can be simplified to:

```
   .namespace MyOuterNS.MyInnerNS
   //...
   .endnamespace
```

See also [**.block**](#block).

### **`.page`**

*Operands:* None

Ensures that the block of code resides within the same page. Useful for time-sensitive code. If code crosses the page an error is issued.

```
    .page
-   ldx #0
    nop
    nop
    jmp - 
    .endpage
```

### **`.proc`**

*Operands:* None

Define a procedure block for symbols. Similar to [**.block.**](#block), where the label preceding the directive is treated like a regular label, but defines a scope, and enclosed symbols are referenced from elsewhere using dot-notation. The statements within the block will only compile if the directive is preceded by a label, and procedure scope symbols are referenced from elsewhere at least once.

Procedure blocks are closed with the **`.endproc`** directive. 

This is useful if packaged in shared libraries or in debugging, since it guarantees routines are only assembled if actually called. 

```
somelibproc .proc
        lda #0
        sta 53280
        sta 53281
        rts
       .endproc
       ...

        jsr somelibproc // somelibproc routine is assembled.
```

### **`.pseudopc`**

*Operands: `expression`*

See [**.relocate**](#relocate) below.

### **`.realpc`**

*Operands:* None

Synchronizes the logical program counter to the real program counter. This directive is identical to **`.endrelocate`**.

```
    .realpc // logical Program counter is now the same as program counter
```
See [**.relocate**](#relocate).

### **`.relocate`**

*Operands: `expression`*

Sets the logical program counter to the expression with the offset of the assembled output not changing. This directive is identical to **`.pseudopc`**. 

While assembly occurs, two internal program counters are kept, a real program counter that is the absolute offset from 0, and a "logical", or virtual program counter, to which all symbolic addresses are resolved.

Usually both are synchronized, but the logical program counter can be changed with **`.relocate`** without affecting the absolute offset in the program output, and then later resynchronized using **`.endrelocate`**. Therefore, this directive is primarily useful for programs that relocate parts of themselves to different memory spaces.

The example below illustrates how these directives work.

```
            * = $0801
            // create a Commodore BASIC stub
            // 10 SYS2061
SYS         = $9e
            .word eob, 10
            .cstring SYS, format("{0}", start)
eob         .word 0
start       ldx #0
-           lda highcode,x
            sta $c000,x
            inx
            bne -
            jmp $c000
highcode
            .relocate $c000
            ldx #0
printloop   lda message,x
            beq done
            jsr $ffd2
            inx
            jmp printloop
done        rts
message     .cstring "HELLO, HIGH CODE!"
program_end .endrelocate  // program_end is set to the "real" program end
            nop
            /* outputs the following =>
            >0801 0b 08 0a 00
            >0805 9e 32 30 36 31 00
            >080b 00 00       eob
            .080d a2 00       start     ldx #0
            .080f bd 1b 08    -         lda highcode,x
            .0812 9d 00 c0              sta $c000,x
            .0815 e8                    inx
            .0816 d0 f7                 bne -
            .0818 4c 00 c0              jmp $c000
            .c000.            highcode
            .c000 a2 00                 ldx #$00
            .c002 bd 0f c0    printloop lda message,x
            .c005 f0 07                 beq done
            .c007 20 d2 ff              jsr $ffd2
            .c00a e8                    inx
            .c00b 4c 02 c0              jmp printloop
            .c00e 60          done      rts
            ;; message
            >c00f 48 45 4c 4c 4f 2c 20 48
            >c017 49 47 48 20 43 4f 44 45
            >c01f 21 00  
	    .083b ea                    nop
            */
```

### **`.repeat`**

*Operands: `expression`*

Repeat the number of times in the expression the series of statements following until the **`.endrepeat`** statement is encountered. The expression must be a positive number.

```
    ldx #$00
    .repeat 3
        inx
    .endrepeat
    rts
    /* will assemble as:
    ldx #$00
    inx
    inx
    inx
    rts
    */
```

### **`.section`**

*Operands: `string-literal`*

Set the binary output to assemble to the specified section. Sections are named memory segments with defined start and end addresses. Sections are first defined before any assembly occurs with the **`.dsection`** directive and the `-D` option.

```
    .dsection "zp",$02,$100
    .dsection "text",$c000,$d000
    .dsection "bss",$f000
    .section "zp"
r0  .byte ?
r1  .byte ?
ptr .addr ?
    .section "text"
    //...code
    .section "bss"
user_stack  .fill $1000
```
In the example above, each of the sections are layed out in the source in ascending order by start address, but this is not a requirement.

```
    .dsection "zp",     $02, $100
    .dsection "bss",  $2000,$8000
    .dsection "data", $8000,$a000
    .dsection "text", $c000

    .section "text"
    lda zpvar1
    sta screen
    sta colors

    .section "data"
message .cstring "SOME MESSAGE"

    .section "zp"
zpvar1 .byte ?
zpvar2 .byte ?
zpvar3 .byte ?
    
    .section "bss"
screen  .fill 1000
        .align 256
colors  .fill 1000
```
The program counter can be assigned within a section, but any assembly or re-assignment to the program counter that causes it to cross the section boundary (except with the **`.relocate`** directive) will cause an error.

```
    .dsection "engine", $1000, $3000
    .section "engine"

    // this will error:
    * = $3000

    // but this would not:
    .relocate $4000
```

### **`.switch`**

*Operands: `expression`*

Perform a switch operation for program execution control, much like the **`.if`** directive, but in a more compact form.

In a switch statement, one or more case statements must be defined, either a **`.case`** statmeent to test an expression's truth, or the **`.default`** statement if no other cases are defined or evaluate to true. Case statements are evaluated until the **`.endswitch`** statement.

Statements under the selected case statement are evaluated until a control directive like **`.break`** or **`.continue`** is encountered. If no such directive is reached, control falls through to the next case, if any.

```
    .switch CPU_NAME
        .case "65816"
            brl long_address
            .break
        .case "65CE02"
            bcs long_address
            .break
        .default
            bcc next
            jmp long_address
    .endswitch
```

Multiple case conditions can select the same branch:

```
    .switch *
        .case $100
        .case $200
        .case $300
            .echo "At page break!"
            .break
        .default
            // do something else
    .endswitch
```

### **`.tfradp`**

*Operands: `expression`*

In m6809 mode, load the accumulator with expression, which is a page in memory, and transfer to the direct page register, and set the page mode.

```
    .tfradp $42
    // assembles to 86 42 1f 8b 
```

### **`.tfrbdp`**

*Operands: `expression`*

In m6809 mode, load the **`B`** register with page, transfer to the direct page register, and set the page mode.

```
    .tfrbdp $42
    // assembles to c6 10 1f 9b 
```

### **`.unmap`**

*Operands: `expression`* [ **`,`** *`expression`* ]

Unmaps a custom code for a character or range of characters in the selected encoding and reverts to UTF-8. 

See [**.encoding**](#encoding) and [**.map**](#map) above for details on encodings and encoding mappings.

This directive resets any custom mapped character encoding for the selected encoding.

The arguments can take a few forms. To unmap a single character in the encoding, the single expression in the list is either any that represents a valid Unicode codepoint, or a single-character string literal.

```
    .encoding "myencoding"
    .unmap "A"
    .unmap "π" // revert to UTF-8 encoding
```

If the expression is a two-character string, with the second of a higher codepoint than the first, then a range of characters is unmapped.

```
    .encoding "petscii" // pre-defined encodings can be altered
    .unmap "az" // These lexemes now are UTF-8
```

The range can also be expressed with two arguments, so that the above would be

```
    .encoding "petscii"
    .unmap "a", "z"
```

### **`.warn`**

*Operands: `string-literal`*

Prints a custom warning to the console. The warning is treated like any assembler warning, and if warnings are treated as errors it will cause failure of assembly.

```
    .warn "We haven't fixed this yet!"
```

### **`.warnif`**

*Operands: `expression`* **`,`** *`string-literal`*

Prints a custom warning to the console if the condition is met. The warning is treated like any assembler warning, and if warnings are treated as errors it will cause failure of assembly. The first expression must be a valid condition.

```
    * = $0800
    nop
    .warnif * > $0801, "Check bound"
    /* 
    if program counter
    is greater than 2049,
    raise a custom warning
    */
```

### **`.while`**

*Operands: `expression`*

Executes the series of statements following the statement until the **`.endwhile`** statement while the expression evaluates to true. This directive is similar to **`.do`**, but with the condition checked before loop execution.

```	
    num := 0
    .while num < 256
        ld b,num
        ld (hl),b
        num++
        inc hl
    .endwhile
```

### **`.whiletrue`**

*Operands: `expression`*

Tests the condition in the expression. If true, repeat the series of statements after **`.do`**.

```
    .do 
        nop
    .whiletrue * < $40 // 64 nops
```

### **`.x8`**

*Operands:* None

Directs the assembler to treat immediate mode operations on the index registers as 8-bit (one byte). Useful for when the assembler is in 65816 mode. Note index register size can be auto-deduced using the **`.auto`** directive or the `--autosize-registers` command-line option.

```
    sep #$10
    .x8
    ldx #$14
    ldy #$15
```

### **`.x16`**

*Operands:* None

Directs the assembler to treat immediate mode operations on the index registers as 8-bit (one byte). Useful for when the assembler is in 65816 mode. Note index register size can be auto-deduced using the **`.auto`** directive or the `--autosize-registers` command-line option.

```
    rep #$10
    .x16
    ldx #$5678
    ldy #$9abc
```
## Built-in Functions

Several built-in functions are available to the programmer.

### **`abs(`** *`value`* **`)`**

The absolute value of a number.

```
    abs(-1) // 1
```

### **`acos(`** *`value`* **`)`**

The arccosine, or inverse cosine, of a number.

```
    acos(-1) // 3.141592653589793
```

### **`atan(`** *`value`* **`)`**

The arctangent of a number.

```
    atan(1) // 0.7853981633974483
```

### **`byte(`** *`value`* **`)`**

Casts a signed number between -127 and 128 into its unsigned form.

```
    byte(-127) // 81
```

### **`cbmflt(`** *`address`* **`)`**

Converts (or attempts to convert) binary output in unpacked CBM/MBF floating point format into a double floating point number, starting from the address parameter.

```
    // assume in the assembled output, $d000-$d005 contains 82 00 49 0f da
    cbmflt($d000) // 3.1415926534682512
    
```

### **`cbmfltp(`** *`address`* **`)`**

Converts (or attempts to convert) binary output in packed CBM/MBF floating point format into a double floating point number, starting from the address parameter.

```
    // assume $d000-$d004 contains 82 49 0f da
    cbmflt($d000) // 3.1415926534682512
    
```

### **`cbrt(`** *`value`* **`)`**

The cubed root of a number

```
    cbrt(2048383) // 127
```

### **`ceil(`** *`value`* **`)`**

Round up expression.

```
    ceil(0.1) // 1
```

### **`char(`** *`codepoint`* **`)`**

Returns the codepoint argument into a string. The codepoint must be valid Unicode.

```
    char(0x41) // "A"
```

### **`cos(`** *`value`* **`)`**

The cosine of a number.

```
    cos(1) // 0.54030230586
```

### **`cosh(`** *`value`* **`)`**

The hyperbolic cosine of a number.

```
    cosh(1) // 1.54308063482
```
### **`deg(`** *`value`* **`)`**

The degree from radians.

```
    deg(1) // 57.2958
```
### **`dword(`** *`value`* **`)`**

Casts a signed number between -2147483648 and -2147483647 into its unsigned form.

```
    dword(-32768) // 32768
```

### **`exp(`** *`value`* **`)`**

The exponential of *e*.

```
    exp(16) // 8886110.52051
```

### **`floor(`** *`value`* **`)`**

Round down.

```
    floor(1.9) // 1
```

### **`format(`** *`format`* [ **`,`** *`expression`* { **`,`** *`expession`* } ] **`)`**

Converts objects to a string in the format specified. The format string must adhere to [Microsoft .Net standards](https://docs.microsoft.com/en-us/dotnet/standard/base-types/standard-numeric-format-strings).

```
    format("Address: ${0:X4}", 49152) // "$C000"
```

### **`frac(`** *`value`* **`)`**

The fractional part.

```
    frac(5.18) // 0.18
```

### **`hypot(`** *`pole1`* **`,`** *`pole2`* **`)`**

Polar distance.

```
    hypot(4,3) // 5
```

### **`len(`** *`expression`* **`)`**

The number of elements in the expression. Note this is not the same as **`sizeof`**, which calculates the number of bytes generated by the expression.

```
    len([1,2,3,4]) // 4
```

### **`ln(`** *`value`* **`)`**

The natural logarithm.

```
    ln(2048) // 7.62461898616
```

### **`log(`** *`value`* **`,`** *`base`* **`)`**

The logarithm in base.

```
    log(2048, 2) // 11
```

### **`log10(`** *`value`* **`)`**

The common logarithm.

```
    log(10000) // 4
```

### **`long(`** *`value`* **`)`**

Casts a signed number between -8388608 and 8388607 into its unsigned form.

```
    long(-32768) // 32768
```

### **`peek(`** *`offset`* **`)`**

Lookup generated code output at the offset.

```
    // assume $c000 is 0xa9
    peek($c000) // 0xa9
```

### **`poke(`** *`offset`* **`,`** *`value`* **`)`**

Mutate code generation at the offset.

### **`pow(`** *`value`* **`,`** *`power`* **`)`**

Raise to the power.

```
    pow(3, 3) // 9
```

### **`rad(`** *`value`* **`)`**

Radians from degrees.

```
    rad(180) // 3.141592653589793
```

### **`random(`** *`start`* **`,`** *`end`* **`)`**

Generate a random number within the specified range of numbers. Both arguments can be negative or positive, but the second argument must be greater than the first, and the difference between them can be no greater than the maximum value of a signed 32-bit integer. This is a .Net limitation.

```
    random(2, 35) // 17 (maybe)
```

### **`round(`** *`value`* **`)`**

Round number.

```
    round(18.6) // 19
```

### **`section(`** *`section`* **`)`**

The starting address of a section. See [**.section**](#section) above.

```
    .dsection "zp", $02, $100
    .echo section("zp") // $02
```

### **`sgn(`** *`value`* **`)`**

The signum.

```
    sgn(-3) // -1
    sgn(0)  //  0
    sgn(34) //  1
```

### **`sin(`** *`value`* **`)`**

The sine of a number.

```
    sin(34) // 0.52908268612
```

### **`sinh(`** *`value`* **`)`**

The hyperbolic sine of a number.

```
    sinh(4) // 27.2899171971
```

### **`sizeof(`** *`value`* **`)`**

The number of bytes generated by the expression. Note this is not the same as **`len`**, which returns the number of elements within an expression.

```
    sizeof(18404) // 2 
```

### **`sqrt(`** *`value`* **`)`**

The square root of a number.

```
    sqrt(25) // 5
```

### **`tan(`** *`value`* **`)`**

The tangent of a number.

```
    tan(1) // 1.55740772465
```

### **`tanh(`** *`value`* **`)`**

The hyperbolic tangent of a number.

```
    tanh(1) // 0.76159415595
```

### **`typeof(`** *`expression`* **`)`**

The type of the expression as a string.

```
mynum = 3.2
myarray = [mynum, 4.5, 6.3]
mynumtype = typeof(mynum) // "String"
myarraytype = typeof(myarray) // "Array<Double>"
```

### **`word(`** *`value`* **`)`**

Casts a signed number between -32768 and -32767 into its unsigned form.

```
    word(-512) // 65024
```

## Command-Line Options

Most options have a simple form, a single `-` followed by a character, though several have longer, alternate forms, with two `--` and a name. 

For options that expect an argument, the argument can either follow the option token or appear as an assignment.

```
6502.net myprog.asm -o myprog.prg
6502.net myprog.asm -o=myprog.prg
```
### Output

**`-a`**, **`--no-assembly`**

*Arguments:* None

For the listing file, do not generate assembly bytes.

Example listing:

```
.c000                    lda #$00          LDA #ZERO // reset .A
```

**`-d`**, **`--no-disassembly`**

*Arguments:* None

For the listing file, do not generate a disassembly.

Example listing:

```
.c000     a9 00                            LDA #ZERO // reset .A
```

**`-E`** 

*Arguments:* None

Preprocess source to output stream. All other output options are ignored. The preprocessed source will dump to the console by default. 

To capture the output in a file, you can do something like this:

```
dotnet 6502.net.dll myprog.asm -E > myprog_preprocessed.txt
```

**`-e`**, **`--error`**

*Arguments: `file`*

Dump all diagnostic messages to the file specified by the argument.

**`-f`**, **`--format`**

*Arguments: `format`*

Specify code output format. Setting this option overrides the **`.format`** directive in source.

```
dotnet 6502.dot.dll mydisk.asm -o mydisk.d64 -format d64
```

See [**.format**](#format) for the list of acceptable arguments.

**`-l`**, **`--labels`**

*Arguments: `file`*

Output all constants and labels to the file specified by the argument. 

**`--labels-addresses-only`**

*Arguments:* None

Used with `l`, it restricts output only to labels.

**`-L`**, **`--list`**

*Arguments: `file`*

Output listing file to the file specified by the argument.

Example listing:

```
.c000     a9 00          lda #$00          LDA #ZERO // reset .A
```

**`-o`**, **`--output`**

*Arguments: `file`*

Specify code output file name. If this option is not given, the default output is `a.out`.

**`--output-section`**

*Arguments: `section name`*

Generate output for the section name in the argument only to the object file.

```
dotnet 6502.net.dll myprog.asm -o myprog.prg --output-section text
```

**`-p`**, **`--patch`**

*Arguments: `offset`*

Patch the existing output file at the offset specified. Mostly for bug fixes. The offset can be any valid constant expression that evaluates to an address.

```
6502.net.exe myfix.asm -o mygame.prg --patch=$452b
```
**`-s`**, **`--no-source`**

*Arguments:* None

For the listing file, do not append the original source.

Example listing:

```
.c000     a9 00          lda #$00
```

**`-t`**, **`--truncate-assembly`**

*Arguments:* None

Truncate the assembly bytes to one line in the listing, rather than expanding to the full series of bytes.

Example listing:

```
>c100     48 45 4c 4c 4f 20 57 4f ...          .string "HELLO WORLD, HOW ARE YOU DOING TODAY?"      
```

**`-v`**, **`--verbose-asm`**

*Arguments:* None

Include all whitespaces, including extraneous newlines, directives and comments, in listing.

Example listing:

```
.c000     a9 00          lda #$00          LDA #ZERO //* here we will
         reset the accumulator before we begin proper execution */
```

### Directing Assembly

**`--autosize-registers`**

*Arguments:* None

In 65816 mode, whenever a **`rep`** or **`sep`** is assembled, the assembler will inspect the flags and adjust the register size. 

```
    // --autosize-registers
    rep #%0010_0000
    lda #$c000
```

This behavior can be turned off with **`.manual`**.

See also [**.auto**](#auto).

**`-b`**, **`--enable-branch-always`**

*Arguments:* None

Allow the mnemonic **`bra`** for 6502 mode. This will assemble to **`bvc`**.

**`-C`**, **`--case-sensitive`**

*Arguments:* None

Process all symbols and reserve words case-sensitive. This flag does not affect preprocessor commands, such as **`.end`**, **`.include`** and **`.macro`**.

**`-c`**, **`--cpu`**

*Arguments: `cpu`*

Specify the target CPU and instruction set. This option overrides the **`.cpu`** directive.

```
6502.dot.exe myspeccyprog.asm -o myspeccyprog.bin --cpu z80 --format zx
```

See [**.cpu**](#cpu) for the list of acceptable arguments.

```
dotnet 6502.net.dll myz80.s -o myz80.bin --cpu=z80
```

**`-D`**, **`--define`**

*Arguments: `expression`*

Define a constant. The assignment expression itself must be constant.

```
dotnet 6502.net.dll mysource.asm -o myprog.prg --define=DEBUG_MODE=true
```

**`--dsections`**

*Arguments: `section name`* , *`start`* [ , *`end`* ]

Define one or more sections. See [**.dsection**](#dsection) and [**.section**](#section) above.

```
6502.net myprog.asm -o myprog.prg --dsections zp,$02,$100 himem,$f000
```
**`I`**, **`--include-path`**

*Arguments: `path`*

Include the path in the argument when attempting to open filenames, for instance with [**.binary**](#binary) or [**.include**](#include).

```
6502.dot.exe myprog.asm -o myprog.prg -I C:\Users\informedcitizenry\Projects\asm\shared
```

**`--long-addressing`**

*Arguments:* None

Support long (24-bit) addressing mode. If set, output can exceed the 64KiB boundary that by default would cause an error.

Even though long addressing mode can be supported this way, the program counter still can only be assigned values between 0 and 65535.

**`--reset-pc-on-bank`**

*Arguments:* None

Reset the program counter on execution of the **`.bank`** directive. By default, changing the bank value will not reset the program counter.

```
    * = $c000
    lda #0
    .bank 1
    nop     // nop address essentially is 01:c002
```

This option changes that behavior.


```
    // --reset-pc-on-bank
    * = $c000
    lda #0
    .bank 1
    nop     // nop address essentially is 01:0000
```

Note that, since banks can be set multiple times, this option overwrites previously generated output. See [**.bank**](#bank).

### Diagnostics

**`-?`**, **`-h`**, **`--help`**

*Arguments:* None

Display all command-line options.

**`--checksum`**

*Arguments:* None

Display MD5 hash of output if assembly is successful.

**`--echo-each-pass`**

*Arguments:* None

Send output from **`.echo`** directives on each pass. By default, messages printed by **`.echo`** to the console are only sent on first pass.

**`--no-highlighting`**

*Arguments:* None

Do not highlight causes of errors or warnings in source when reporting errors and warnings.

**`--no-stats`**

*Arguments:* None

Do not report assembly statistics, such as program start and end addresses, and bytes written.

**`--quiet`**

*Arguments:* None

Do not send any diagnostic or other information when assembling.

**`-V`**, **`--version`**

*Arguments:* None

Report the version of of the 6502.Net assembly.

**`-w`**, **`--no-warn`**

*Arguments:* None

Suppress the display of all warnings.

**`--Wall`**

*Arguments:* None

Enable all warnings. This is a compact alternative to sending these individual flags to the CLI:

`--Wambiguous-zp`, `--Wcase-mismatch`, `--Werror`, `--Wjump-bug`, `--Wleft`, `--Wno-unused-sections`, `--Wsimplify-call-return`, `--Wtext-in-non-text-pseudo-ops`

**`--Wambiguous-zp`**

*Arguments:* None

Warn whenever a statement can either be a zero/direct page or absolute addressing mode.

```
    // --Wambiguous-zp
    lda $20,x // this could also be lda $0020,x, so warn
```

**`--Wcase-mismatch`**

*Arguments:* None

Warn if a symbol reference does not match the case of the definition

```
MyMixedCaseLabel = 3

    lda #mymixedcaselabel // creates warning
```

**`--Werror`**

*Arguments:* None

Treat all warnings as errors. 

**`--Wjump-bug`**

*Arguments:* None

Warn if the assembly generates an indirect **`jmp`** bug if the assembler is in 6502 mode. 

```
    jmp ($01ff) // warn
```

**`--Wleft`**

*Arguments:* None

Warn when a whitespace precedes the label in a statement.

```
  nonleft lda #0 // warn
```

**`--Wno-unused-sections`**

*Arguments:* None

If any defined sections are not used, do not emit a warning. 

```
    .dsection "zp",2,256
    .dsection "text",2049

    .section "text"
    lda #0

    // do not warn if "zp" is never used
```

See [**.section**](#section).

**`--Wsimplify-call-return`**

*Arguments:* None

If a return instruction immediately follows a call instruction, warn that the two instructions can be combined into a single jump instruction. 

```
   // for z80
   call mysub
   ret

   // for 65xx/m68xx
   jsr mysub
   rts
```

**`--Wtext-in-non-text-pseudo-ops`**

*Arguments:* None

Warn if strings are used in pseudo-ops that generate numeric data. 

```
    .byte "H" // warn
```

**`--Wunreferenced-symbols`**

*Arguments:* None

Issue warnings for symbols that have been defined but never used.

```
// --- SOF ---
unusedlabel = 3 // warn
    nop
    nop
// --- EOF ---
```

### Config 

**`--config`**

*Arguments: `file`*

Set options from the configuration file. The file format is a JSON string. A typical configuration might look like this:

```json
{
    "target": {
        "binaryFormat": "zx",
        "cpu": "z80"
	},
    "sources": [
        "zxlib.s",
        "my_app.s"
	],
    "outputFile": "program.bin"
}
```

**`--createconfig`**

*Arguments: `a`* [ *`rgs`* ] | *`f`* [ *`ull`* ] | *`m`* [ *`in`* ] | *`s`* [ *`chema`* ]

Generate a configuration file of the type in the argument. 

```
6502.net myprog.asm -o myprog.bin --createconfig min
```

If `a` or `args` is the argument, then the configuration generated will explicitly set configurations for only the passed arguments.

The option:
```
6502.Net.exe mysource.s /lib/mylib.s --output=myoutput.bin --error=errors.txt --list=mylistfile.s --format=cbm --cpu=6502i --dsections=zp,2,256 text,$0801,$a000 --createconfig=a
```

creates a config file with the contents:

```json
{
    "listingOptions": {
        "listPath": "mylistfile.s"
    },
    "loggingOptions": {
        "errorPath": "errors.txt"
    },
    "outputFile": "myoutput.bin",
    "sources": [
        "mysource.s",
        "/lib/mylib.s"
    ],
    "sections": {
        "zp": {
            "starts": 2,
            "ends": 256
        },
        "text": {
            "starts": "$0801",
            "ends": "$a000"
        }
    },
    "target": {
        "binaryFormat": "cbm",
        "cpu": "6502i"
    }
}
```

If `f` or `full` is the argument, then the configuration generated will have every option configuration, with non-passed options either set to a blank string or to `false`, depending on the option type.

If `m` or `min` is the argument, then the configuration generated will be a sample minimal configuration.

If `s` or `schema` is the argument, then the output will be the configuration schema definition.

# Licensing and Legal

6502.Net, (c) 2017-2022 informedcitizenry informedcitizenry@gmail.com.

See LICENSE and LICENSE-3RD-PARTY for full license information.