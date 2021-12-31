# 6502.Net, A .Net-Based Cross-Assembler for Several 8-Bit Microprocessors.

Version 2.8.1.1

## Table of Contents

- [Overview](#overview)
- [General Features](#general-features)
  - [Assembly Statements](#assembly-statements)
    - [Comments](#comments)
    - [Numbers and Strings](#numbers-and-strings)
- [Symbols](#symbols)
  - [Labels](#labels)
  - [Scoped Symbols](#scoped-symbols)
  - [Global Labels](#global-labels)
  - [Back and Forward References](#back-and-forward-references)
  - [Variables](#variables)
  - [Lists](#lists)
  - [Value types](#value-types)
  - [Enumerations](#enumerations)
- [Non-code (data) assembly](#non-code-%28data%29-assembly)
  - [Binary data](#binary-data)
  - [Uninitialized data](#uninitialized-data)
  - [Text data](#text-data)
  - [Non-Decimal Numeric Strings](#non-decimal-numeric-strings)
  - [String Format function](#string-format-function)
  - [Encodings](#encodings)
  - [Escape sequences](#escape-sequences)
  - [File inclusions](#file-inclusions)
- [Mathematical and Conditional Operations](#mathematical-and-conditional-operations)
  - [Binary Operations](#binary-operations)
  - [Unary Operations](#unary-operations)
  - [Ternary Operations](#ternary-operations)
  - [Built-in functions](#math-functions)
  - [Math and Logical Constants](#math-and-logical-constants)
- [Addressing Model](#addressing-model)
  - [General](#general)
  - [Relocatable Code](#images-with-relocatable-code)
  - [Sections](#sections)
  - [Program Banks](#banks)
- [Macros and Custom Functions](#macros-and-custom-functions)
  - [Macros](#macros)
  - [Functions](#functions)
- [Flow Control](#flow-control)
  - [Assembly Termination](#assembly-termination)
  - [Goto Statement](#goto-statement)
  - [Conditional Assembly](#conditional-assembly)
    - [If Statement Blocks](#if-statement-blocks)
    - [Switch Blocks](#switch-blocks)
  - [Loop Assembly](#loop-assembly)
    - [Simple Repetitions](#simple-repetitions)
    - [For/Next and Foreach/Next](#fornext-and-foreachnext)
    - [While](#while)
	- [Do/Whiletrue](#do-whiletrue)
- [CPU-Specific Assembly](#cpu-specific-assembly)
  - [The .cpu Directive](#setting-the-cpu-in-source)
  - [Addressing Mode Sizes](#addressing-mode-sizes)
  - [65xx Family](#65xx-family)
	- [Pseudo Branch Instructions](#pseudo-branch-instructions)
	- [65816 Specific Directives](#65816-specific-directives)
	- [M65 Modes](#m65-modes)
  - [Z80 and i8080](#z80-and-i8080)
	- [Z80 Implied Accumulator Instructions](#z80-implied-accumulator-instructions)
	- [i8080 and Z-80 Code Mixed In](#i8080-and-z-80-code-mixed-in)
  - [WDC 65816 and Motorola 6809 Direct Page](#wdc-65816-and-motorola-6809-direct-page)
- [Reference](#reference)
  - [Pseudo-Ops](#pseudo-ops)
  - [Other Assembler Directives](#other-assembler-directives)
  - [Built-In functions](#built-in-functions)
  - [Command-line options](#command-line-options)
  - [Building from a Configuration File](#building-from-a-configuration-file)
  - [6502 Illegal Mnemonics](#6502-illegal-mnemonics)  
  - [Reserved Words](#reserved-words)
- [Licensing and Legal](#licensing-and-legal)

## Overview


The 6502.Net Macro Assembler is a cross-assembler targeting several CPUs from the 8-bit era of computing including the Motorola 6800 and 6809, the MOS 6502 and its variants, the Intel 8080, and the Zilog Z80. With the aim of cross-platform compatibility, it is targeted for .Net 5, but is compatible with .Net Core 3.1. 

6502.Net is a multi-pass assembler that supports symbolic and macro assembly, as well as advanced features like conditional and iterative assembly. Invoke it from a command line with the assembly source and (optionally) the output filename in the parameters. For instance, a `dotnet 6502.Net.dll myprg.asm` command will output assembly listing in `myprgm.asm` to binary output. To specify output file name use the `-o <file>` or `--output=<file>` option, otherwise the default output filename will be `a.out`.
You can specify as many source files for assembly input as needed. 

### General Features

#### Assembly Statements

As with other assemblers, source statements are typically in the format:

```
label   mnemonic    operands
```

Source text is assumed to be ASCII- or Unicode-compliant. Normally, assembly statements are terminated by a new line:

```
        ldx #$00
```

However, a statement can span multiple lines if they comprise a single expression:

```
        .byte 1,2,3,4,5,
              6,7,8,9,10,
              11

        .word (39 +
              34)
```

Multiple statements per line are separated by a colon (`:`) character:

```
-       lda MESSAGE,x:jsr CHROUT:inx:bne -:rts // yes, ONE line of code for a full string print statement in assembly!
```

Source is processed case insensitive by default, but this can be controlled using the `-C` option as described in the [command-line section](##command-line-options) below.

#### Comments

C/C++ style comments are recognized. Use `/* */` for block comments and `//` for line comments. For compatibility with traditional 6502 assemblers, semi-colons can be used to denote the beginning of line comments also. If a colon follows a semi-colon, it is considered a new line.

#### Numbers and Strings

Numeric constants can be expressed as decimal, real, hexadecimal, octal and binary, using the following notation schemes:

```
             65490 = 65490
           1.03E+5 = 103000
           0177722 = 65490
          0o177722 = 65490
             $ffd2 = 65490
            0xffd2 = 65490
 %1111111111010010 = 65490
0b1111111111010010 = 65490
```

Negative numbers are assembled according to two's complement rules, with the highest bits set. Binary strings can alternatively be expressed as `.` for `0` and `#` for `1`, which is handy for laying out pixel data:

```
number1     .byte %...###..
            .byte %..####..
            .byte %.#####..
            .byte %...###..
            .byte %...###..
            .byte %...###..
            .byte %...###..
            .byte %.#######
```

Digits can be separated by underscores to make numeric constants more readable.

Character literals are enclosed in single quotes, while string literals are enclosed in double quotes:

```
message     .string "HELLO", ' ', "WORLD"
```

### Symbols

#### Labels

Nearly every line of code can begin with a label, a named part of the program. Labels can also be assigned values to be used as constants.

```
            black   =   0

            lda #black      // load black into acc.
            beq setborder   // now set the border color
            ...
setborder:  sta $d020       // poke border color with acc.
```

In general, once labels are defined they cannot be re-defined or have their values re-assigned in other parts of code. But there are some exceptions. One is to make a label a "cheap local" by appending an underscore at the beginning:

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

In the routine above, there are two labels called `_done` but the assembler will differentiate between them, since the second `_done` follows a different non-local label from the first.

#### Scoped Symbols

Additionally, all symbols can be scoped. There are two ways to accomplish this. The first is to include them between the `.block` and `.endblock` directives:

```
            ...
endloop     lda #$ff
            rts

myblock     .block
            jsr endloop     // accumulator will be 0
            ...             // since endloop is local to myblock
endloop     lda #0
            rts
            .endblock
```

All symbols inside blocks not preceded by a label are only visible within that block:

```
            .block
            jsr increment
            ...
increment   inc mem
            beq done
            inc mem+1
done        rts
            .endblock

            jsr increment // will produce an assembler error
```

Labels inside a named scope block can be referenced with dot notation from other places outside of the scope:

```
kernal      .block

chrin       = $ffcf
chrout      = $ffd2

            .endblock

            jsr kernal.chrout   // call the subroutine whose label
                                // is defined in the kernal block
```

Once assembly reaches the end of the block, no new symbols can be added subsequently to that scope. 

An alternative way to create a scope with the flexibility of adding other symbols to it as needed is to create a namespace:

```
			// in file "/libs/mylib.s"
			.namespace	mylib
printstr	.equ	$8000
loadfile	.equ	$9000
			.endnamespace
			
			// in file "/src.s"
			
			ldx #0
			
			.namespace mylib
			
scanforsp	.equ 	$1000

			.endnamespace
			
			jsr		mylib.printstr
			jmp		mylib.scanforsp		// both in same namespace
```

#### Global Labels

A label can be marked as global in scope regardless of which scope it is declared in:

```
someblock   .block

            // stuff
MYCONSTANT  .global 42
            .endblock

            .word MYCONSTANT // MYCONSTANT is not in someblock's scope.
```

#### Back and Forward References

Back and forward references allow one to do away with the need to think of unique label names altogether. Forward references are declared with a `+`, while back reference labels are declared using a `-`. They are forward or backward to the current assembly line and are referenced in the operand with one or more `+` or `-` symbols:

```
printmessage
            ldx #0
-           lda msg_ptr,x
            beq +               // jump to first forward reference from here
            jsr chrout
            inx
            bne -               // jump to first backward reference from here
+           rts
-           nop
            jmp --              // jump to the second backward reference from here
```

As you can see that, while convenient, back and forward references hinder readability if used too liberally. They are best for small branch jumps, though can be used in expressions:

```
-           .byte $01, $02, $03
            lda -,x
```

#### Variables

Variables are named symbols like labels, but whose values can be changed as often as required. A variable can be declared either with the `.let` directive, followed by an assignment expression, or with the `:=` assignment operator. Variables and labels cannot share the same symbol name within the same scope.

```
            .let myvar = 34
            lda #myvar
            .let myvar = myvar + 1
            ldx #myvar
```

Unlike labels, variables cannot be referenced in other expressions before they are declared, since variables are not preserved between passes.

```
            i := j
            .let j = 3
```

In the above example, the assembler would error assuming `j` has never been declared before.

#### Lists

Labels and variables can also be declared as lists:

```
HIGHSCORES  = [ 10000, 9000, 8000, 7000, 5000 ]

initgame:
			lxi h,curr_hs
			lxi b,HIGHSCORES[1]
			mov m,c
			inx h
			mov m,b
```

List variable elements can be updated accordingly using subscript notation:

```
            .let SCORES[0] = $0000
```

#### Value types

Labels and variables can be assigned both numeric values as well as string literals:

```
WARNING     =   "DO NOT POKE THE LION!"

            .string WARNING
```

Note that all list elements must be of the same type (either numeric or string), and no element within a list can be re-assigned a different type later.

```
    .let myarray = ["1","2","3","4"]
	.let myarray[2] = 2 // this will cause an error
```

String constants act like arrays for the purpose of extracting individual character elements:

```
	mystring := "HELLO, WORLD"
	mychar := mystring[1] // 'E'
```

#### Enumerations

Enumerations can be defined, where similar to other programming languages, definitions are either explicitly given values, or whose values are auto-determined based on their order in the enumeration list.

```
	.enum GameState
	
		Starting
		Intro
		Playing
		Cutscene
		Finishing
		
	.endenum
	
	ld	a,GameState.Playing	// 3e 02
```

Definitions can only assigned integral values and follow the same symbol naming rules as labels and variables.

### Non-code (data) assembly

#### Binary data

In addition to CPU mnemonics, data can also be assembled. Expressions evaluate internally as double-precision floating point numbers before they are cast to an integral value of desired size. If the value given in the expression exceeds the data size, this will cause an illegal quantity error. The following pseudo-ops are available:

| Directive  | Size                      				                |
| :--------- | :------------------------------------------------------- |
| `.byte`    | One byte unsigned         				                |
| `.char`    | One byte signed           				                |
| `.sbyte`   | One byte signed           				                |
| `.addr`    | Two byte address          				                |
| `.sint`    | Two bytes signed          				                |
| `.word`    | Two bytes unsigned        				                |
| `.rta`     | Two byte return address   				                |
| `.lint`    | Three bytes signed        				                |
| `.long`    | Three bytes unsigned      				                |
| `.dint`    | Four bytes signed         				                |
| `.dword`   | Four bytes unsigned       				                |
| `.align`   | Zero or more bytes        				                |
| `.fill`    | One or more bytes        	 			                |
| `.cbmfltp` | Five byte packed (CBM/MS) binary representation of float	|
| `.cbmflt`  | Six byte (CBM/MS) binary representation of float  	    |

Data is assembled in the byte order appropriate to the target CPU. Each value can be a constant or expression:

```
sprite      .byte %......##,%########,%##......
jump        .word sub1, sub2, sub3, sub4
```

The `.addr` and `.rta` directives are the same as `.word`, but `.rta` is the expression minus one. This is useful for doing an "rts jump" in 65xx-based code:

```
            lda jump+1  // high byte ($07)
            pha
            lda jump    // low byte ($ff)
            pha
            rts         // do the jump
jump        .rta $0800  // = $07ff
```

For `.fill` and `.align`, the assembler accepts either one or two arguments. The first is the quantity, while the second is the value. If the second is not given then it is assumed to be uninitialized data (see below). For `.fill`, quantity is number of bytes, for `.align` it is the number of bytes by which the program counter can be divided with no remainder:

```
unused      .fill 256,0 // Assemble 256 bytes with the value 0

atpage      .align 256  // The program counter is guaranteed to be at a page boundary
```

#### Uninitialized data

Sometimes it is desirable to direct the assembler to make a label reference an address, but without assembling bytes at that address. For instance, variables used by the program. Use the `?` keyword in place of an expression:

```
highscore   .dword ?    // set the symbol highscore to the program counter,
                        // but do not output any bytes
```

Note that if uninitialized data is defined, but thereafter initialized data is defined, the output will fill bytes to the program counter from the occurrence of the uninitialized symbol:

```
highscore   .dword ?    // uninitialized highscore variables
            lda #0      // The output is now 6 bytes in size
```

#### Text data

Strings can be assembled in a few different ways, according to the needs of the programmer.

| Directive     | Meaning                                                                       |
| :------------ | :---------------------------------------------------------------------------- |
| `.string`     | A standard string literal                                                     |
| `.cstring`    | A C-style null-terminated string                                              |
| `.lstring`    | A string with output bytes left-shifted and the low bit set on its final byte |
| `.nstring`    | A string with the negative (high) bit set on its final byte                   |
| `.pstring`    | A Pascal-style string, its size in the first byte                             |

Since `.pstring` strings use a single byte to denote size, no string can be greater than 255 bytes. Since `.nstring` and `.lstring` make use of the high and low bits, bytes must not be greater in value than 127, nor less than 0.

#### Non-decimal numeric strings

With `.bstring` and `.hstring`, you can insert long strings of binary or hexadecimal values, represented by string literals.

```
	.bstring "0110101111010100110"
	.hstring "FD306E718905B24CC116"
```

These two statements are essentially the same as

```
	.byte $6b,$d4,$06 
	.byte $fd,$30,$6e,$71,$89,$05,$b2,$4c,$c1,$16
```

##### String Format function

The string function `format()` allows you to convert non-string data to string data using a .Net format string:

```
stdout      = $ffd2
stdstring   .string format("The stdout routine is at ${0:X4}", stdout)
            /* will assemble to:
              "The stdout routine is at $FFD2 */
```

Many traditional assemblers allow programmers to use their character and value string pseudo-ops interchangeably, e.g. `.byte "HELLO"` and `.asc "HELLO"`. Note that 6502.Net treats character strings differently for `.byte` and similar directives. For these pseudo-ops string characters are packed into single values, and the pseudo-op length is still enforced:

```
            .byte "H"       // okay
            .dword "HELP"   // also okay, .dword can accomodate 4 ASCII bytes
            .byte 'H','I'   // still ok--two different literals
            .byte "HELP"    // will error out
```

Generally, therefore, it is best to use the string commands for processing character string literals.

##### Encodings

Assembly source text is assumed to be ASCII/UTF-8, and by default strings and character literals are encoded as such. You can change how text is output with the `.encoding` and `.map` directives. Use `.encoding` to select an encoding, either pre-defined or custom. There are four pre-defined encodings:

| Encoding      | Output bytes       |
| ------------- |--------------------|
| `none`        | UTF-8              |
| `atascreen`   | Atari screen codes |
| `cbmscreen`   | CBM screen codes   |
| `petscii`     | CBM PETSCII        |

The default encoding is `none`. It is worth noting that, for the Commodore-specific encodings, several of the glyphs in those platforms can be represented in Unicode counterparts. For instance, for Petscii encoding, ♥ outputs to `D3` as is expected.

Text encodings are modified using the `.map` and `.unmap` directives. After selecting an encoding, you can map a Unicode character to a custom output code as follows:

```
            /* select encoding */
            .encoding "myencoding"

            // map A to output 0
            .map "A", 0

            .string "ABC"
            // > 00 42 43

            // char literals are also affected
            lda #'A'    // a9 00

            ;; emoji will assemble too!
            .string "😁"    // f0 9f 98 81
```

The output for each text element can be one to four bytes. Entire character sets can also be mapped, with the re-mapped code treated as the first in the output range. The start and endpoints in the character set to be re-mapped can either be expressed as a two-character string literal or as expressions.

```
            // output lower-case chars as uppercase
            .map "az", "A"

            // output digits as actual integral values
            .map "0","9", 0

            // alternatively:
            .map 48, 48+9, 0

            // escape sequences are acceptable too:
            .map "\u21d4", $9f
```

**Caution:** Operand expressions containing a character literal mapped to a custom code will evaluate the character literal accordingly. This may produce unexpected results:

```
            .map 'A', 'a'

            .map 'a', 'A' // this is now the same as .map 'a', 'a'
```

Instead express character literals as one-character strings in double-quotes, which will resolve to UTF-8 values.

A further note about encodings and source files. As mentioned, source files are read and processed as UTF-8. While it is true that the .Net StreamReader class can auto-detect other encodings, this cannot be guaranteed (for instance if the BOM is lacking in a UTF-16-encoded source). If the source does not assemble as expected, consider converting it to UTF-8 or at least ASCII. [This article](https://www.joelonsoftware.com/2003/10/08/the-absolute-minimum-every-software-developer-absolutely-positively-must-know-about-unicode-and-character-sets-no-excuses/) offers a good overview on the issues concerning text encodings.

##### Escape sequences

Most [.Net escape sequences](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/strings/#string-escape-sequences) will also output, including Unicode.

```
            .string "He said, \"How are you?\""
            .byte '\t', '\''
```

Here are a few recognized escape sequences:

| Escape Sequence | ASCII/Unicode Representation |
| :-------------- | :--------------------------- |
| `\n`            | Newline                      |
| `\r`            | Carriage return              |
| `\t`            | Tab                          |
| `\"`            | Double quotation mark        |
| `\unnnn`        | Unicode U+nnnn               |

#### File inclusions

Other files can be included in final assembly, either as 6502.Net-compatible source or as raw binary. Source files are included using the `.include` and `.binclude` directives. This is useful for libraries or other organized source you would not want to include in your main source file. The operand is the file name (and path) enclosed in quotes. `.include` simply inserts the source at the directive.

```
            // inside "../lib/library.s"

            .macro  inc16 mem
            inc \mem
            bne +
            inc \mem+1
+           .endmacro
            ...
```

This file called `"library.s"` inside the path `../lib` contains a macro definition called `inc16` (See the [section below](#macros) for more information about macros).

```
            .include "../lib/library.s"

            .inc16 $033c    // 16-bit increment value at $033c and $033d
```

If the included library file also contained its own symbols, caution would be required to ensure no symbol clashes. An alternative to `.include` is `.binclude`, which resolves this problem by enclosing the included source in its own scoped block.

```
lib         .binclude "../lib/library.s" /* all symbols in "library.s"
                                            are in the "lib" scope */

            jsr lib.memcopy
```

If no label is prefixed to the `.binclude` directive then the block is anonymous and labels are not visible to your code.

External files containing raw binary that will be needed to be included in your final output, such as `.sid` files or sprite data, can be assembled using the `.binary` directive.

```
            * = $1000

            .binary "../rsrc/sprites.raw"

            ...

            lda #64     // pointer to first sprite in "./rsrc/sprites.raw"
            sta 2040    // set first sprite to that sprite shape
```

You can also control how the binary will be included by specifying the offset (number of bytes from the start) and size to include.

```
            * = $1000

            .binary "../rsrc/music.sid", $7e    // skip first 126 bytes
                                                // (SID header)

            .binary "../lib/compiledlib.bin", 2, 256    // skip load header
                                                        // and take 256 bytes
```

### Mathematical and Conditional Operations

All non-string operands are treated as math or conditional expressions. The order of operation generally follows that the .Net languages for matching operators. In addition, binary operations on variables also support compound assignments, e.g. the increment expression:

```
	.let myvar = myvar + 1
```

can expression can also be written as:

```
	myvar += 1
```	

#### Binary Operations

| Operator      | Meaning                        |
| :-----------: | :----------------------------- |
| +             | Add                            |
| -             | Subtract                       |
| *             | Multiply                       |
| /             | Divide                         |
| %             | Modulo (remainder)             |
| ^^            | Raise to the power of          |
| &             | Bitwise AND                    |
| &#124;        | Bitwise OR                     |
| ^             | Bitwise XOR                    |
| <<            | Bitwise left shift             |
| >>            | Bitwise right shift            |
| <             | Less than                      |
| <=            | Less than or equal to          |
| ==            | Equal to                       |
| !=            | Not equal to                   |
| >=            | Greater than or equal to       |
| >             | Greater than                   |
| <=>			| < -1, == 0, > 1				 |
| &&            | Logical AND                    |
| &#124;&#124;  | Logical OR                     |

```
            .addr   HIGHSCORE + 3 * 2 // the third address from HIGHSCORE
            .byte   * > $f000         // if program counter > $f000, assemble as 1
                                      // else 0

            // bounds check START_ADDR
            .assert START_ADDR >= MIN && START_ADDR <= MAX
```

#### Unary Operations

| Operator      | Meaning                                |
| :-----------: | :------------------------------------- |
| ~             | Bitwise complementary                  |
| <             | Extract Least significant (first) byte |
| >             | Extract Most significant (second) byte |
| &             | Extract Word (first two bytes) value   |
| ^             | Extract Bank (third) byte              |
| !             | Logical NOT                            |

```
            lda #>routine-1     // routine MSB
            pha
            lda #<routine-1     // routine LSB
            pha
            rts                 // RTS jump to "routine"

routine     lda &long_address   // load the absolute value of long_address
                                // (truncate bank byte) into accummulator
```

#### Ternary operation

| Operator      | Meaning                                |
| :-----------: | :------------------------------------- |
| a?b:c			| if a then b else c					 |

```
	boundary = cpu=="65816" ? 0x10000 : 0x1000
``` 

#### Math Functions

Several built-in math functions that can also be called as part of the expressions.

```
            lda #sqrt(25)
```

See the [section below](#built-in-functions) on functions for a full list of available built-in functions, including those for determining symbol length and string formatting.

#### Math and Logical Constants

The math constants π and _e_ are defined as `MATH_PI` and `MATH_E`, respectively, and can be referenced in expressions as follows:

```
            .byte sin(MATH_PI/3) * 10  // > 08
            .byte pow(MATH_E,2)        // > 07
```

The logical constants `true` and `false` are available to conditional expressions:

```
            .if (i > 3 == false)
                .goto end
            .endif
```

## Addressing Model

### General

By default, programs start at address 0. As assembly continues, the program counter advances automatically, but you can change this by setting the program counter before the first assembled byte. 6502.Net uses the `*` symbol for the program counter, the current address at which the instruction is evaluated. It can be assigned, and the assignment can be either a constant or expression:

```
            * = ZP + 1000       // program counter now 1000 bytes offset from
                                // the value of the constant ZP
```

Keep in mind that manually moving the program counter forward like this after assembly has started will create a gap that will be filled if any bytes are added to the assembly from that point forward. For instance, consider:

```
            * = $1000
            ld a,0
            call $1234

            * = $2004
            rst $00
```

This will output 4101 bytes, with 4095 zeros between the two sets of instructions. Even if this is the desired result, the intent may still be unclear, so a `.fill` or `.align` directive might be better in that case.

### Images With Relocatable Code

To move the program counter forward for the purposes having the symbols use an address space that code will be relocated to later, use the `.relocate` directive:

```
            * = $0200
            newlocation = $a000

            lda #<torelocate
            sta $02
            lda #>torelocate
            sta $03
            lda #<newlocation
            sta $04
            lda #>newlocation
            sta $05
            ldy #0
            lda ($02),y
            sta ($04),y
            ....
torelocate:
            .relocate newlocation   // no gap created

            jsr relocatedsub    // now in the "newlocation" address space
            ...
relocatedsub    lda #0
                ...
```

To reset the program counter back to its regular position use the `.endrelocate` directive:

```
            jsr relocatedsub
            ...
            jmp finish
torelocate:
            .relocate newlocation
            ...
            .endrelocate
            ;; done with movable code, do final cleanup
finish      rts
```

Bytes are assembled sequentially, but the addresses within the `.relocate` and `.endrelocate` block are calculated with respect to the relocation start address.

### Sections

To help organize your code you can also break it up into sections, named memory segments with defined start and end addresses. Sections are first defined before any assembly occurs with the `.dsection` directive, and then are invoked in the main source with the `.section` directive.

```
		.dsection "zp",     $02, $100
		.dsection "bss",  $2000,$8000
		.dsection "data", $8000,$a000
		.dsection "text", $c000
		
		
		.section "zp"
zpvar1	.byte ?
zpvar2	.byte ?
zpvar3	.byte ?

		.section "text"
		lda zpvar1
		sta screen
		sta colors
		

		.section "bss"
screen	.fill 1000
		.align 256
colors	.fill 1000


		.section "data"
message	.cstring "SOME MESSAGE"	
```

Note that in the example above, even though the "bss" section precedes the "text" section in memory, the latter will assemble first. The assembler keeps track internally where in memory sections begin and end. The Program Counter can be assigned within a section, but any assembly or re-assignment to the Program Counter that causes it to cross the section boundary (unless by using the `.relocate` directive)  will cause an error.

```
		.dsection "engine", $1000, $3000
		.section "engine"
		
		// this will error:
		* = $3000
		
		// but this would not:
		.relocate $4000
```

Section start addresses can be retrieved in source with the `section()` function.

### Banks

For code with symbols that lie outside the 64KiB boundary, the `.bank` directive is an option, for example for C128 development and 65816 long address instructions:

```
            .cpu "65816"
            mvn here,there
            jsl bank1_addr  // > 22 00 10 01
            ...
            .bank 1
            *= $1000
bank1_addr  jmp bank1_addr  // > 4c 00 10
```

Note that if a symbol pointing to an address is in the same bank as the Program Counter, it will be treated as an absolute address for mnemonics that support both long and absolute addressing. Also, as of version 2.6, changing the bank this way will not reset the Program Counter. This is a change in behavior from previous versions, but can be re-enabled by passing the `--reset-pc-on-bank` option in the command line.
## Macros and Custom Functions

### Macros

One of the more powerful features of the 6502.Net cross assembler is the ability to re-use code segments in multiple places in your source. Macros are text substitutions that are defined once, then expanded wherever invoked. Macros can accept parameters, so that the final outputted code can be easily modified for different contexts. For instance, one of the more common operations in 6502 assembly is to do a 16-bit increment. You could use a macro for this purpose like this:

```
inc16       .macro  address
            inc \address
            bne +
            inc \address+1
+           .endmacro
```

The macro is called `inc16` and takes a parameter called `address`. The code inside the macro references the parameter with a backslash `\` followed by the parameter name. The parameter is a textual substitution; whatever you pass will be expanded at the reference point. To invoke a macro simply reference the name with a `.` in front, like any pseudo-op or directive:

```
myvariable  .word ?

            .inc16 myvariable
```

Once assembly on source happens, the line above expands to:

```
            inc myvariable
            bne +
            inc myvariable+1
+           ...
```

Parameter insertions also work in string literals, but the parameter formatting is more like a .Net string format with a `@` symbol in front:

```
hello       .macro name
            .string "Hello, @{name}."
            .endmacro
```

Parameters can be referenced by number in this way:

```
today       .macro
            .string "Today is @{1}"
            .endmacro

        // Expansion of .today "Tuesday"
            .string "Today is Tuesday"
```

Parameters can be referenced by number in this way:

```
today       .macro
            .string "Today is @{1}"
            .endmacro

        // Expansion of .today "Tuesday"
            .string "Today is Tuesday"
```

All symbols inside macro definitions are local in scope to the expansion. To make them available to outside code, declare a label before the invocation:

```
size	.macro w, h
w		.byte \w
h		.byte \h
		.endmacro
	
player	.size 16,16

		ldx player.w
		ldy player.h
		
```

### Functions

Custom functions are similar to macros in that they are composed of several lines and accept parameters:

```
area        .function r=1
                .errorif r < 0, "Radius cannot be negative."
            .return MATH_PI * pow(r,2)
            .endfunction
```

Since the above function returns a value, it can be used as part of any math expression, just like any other function:

```
            .word area(51)+5
```

Functions can even be invoked stand-alone with the `.invoke` directive:

```
            .invoke myfunnyfunction()
```

All variables declared inside functions are considered local in scope to that function.

One critical difference between a function and a macro is that the pseudo ops and CPU mnemonics are not available to function definitions, since output of code this way is not allowed.

## Flow Control

In cases where you want to control the flow of assembly, either based on certain conditions (environmental or target architecture) or in certain iterations, 6502.Net provides certain directives to handle this.

### Assembly Termination

Assembly can be stopped on the current pass with the `.end` directive. But be careful not to use this directive inside a block such as `.if`, otherwise the `.endif` closure will never be reached, and the assembler will report an error.

### Goto Statement

The `.goto` directive will set the assembler to the labeled line specified in the operand:

```
            .goto code_end
            ... // stuff that won't be assembled
code_end    rts
```

Note that labels inside other blocks (such as scoped blocks) are not recognized as valid destinations for `.goto`.

### Conditional Assembly

#### If Statement Blocks

Conditional assembly is available using the `.if` and related directive.  Conditions can be nested. `.ifdef` and `.ifndef` variants are evaluated on first pass only, with their evaluations preserved in subsequent passes.

```
            ld a,$42
            .ifdef SPECCY   // is the SPECCY symbol defined?
                call $10a8
            .endif
```

#### Symbol Scopes

**NOTE**: A recent update has changed the behavior of symbols defined within conditional blocks, such that any scope, label or variable defined within a conditional block is visible outside the block. This allows for such construction as:

```
	.ifdef DEBUG_MODE
log    = 3
	.endif
	
	...
	lda #log
```

To conform to prior behavior where symbols are not available outside the condition block, you will now need to wrap them in an anonymous block or namespace.

#### Switch Blocks

Switch blocks can also be used for more compact conditional branching:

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
                    .break
            .endswitch
```

Multiple cases can also fall through to the same branch:

```
            .switch *
                .case $100
                .case $200
                .case $300
                    .echo "At page break!"
                    .break
                .default
                    // do something else
                    .break
            .endswitch
```

### Loop Assembly

#### Simple Repetitions

On occasions where certain instructions will be repeatedly assembled, it is convenient to repeat their output in a loop. For instance, if you want to pad a series of `nop` instructions. The `.repeat` directive does just that.

```
            // will assemble $ea ten times
            .repeat 10
            nop
            .endrepeat
```

These repetitions can also be nested, as shown below.

```
            // print each letter of the alphabet 3 times
            * = $c000

            lda #$41
            .repeat 26
                .repeat 3
                    jsr $ffd2
                .endrepeat
                tax
                inx
                txa
            .endrepeat
            .repeat 3
               jsr $ffd2
            .endrepeat
            rts
```

#### For/Next and Foreach/Next

Repetitions can also be handled in while and for/next loops, where source can be emitted repeatedly until a condition is met.  iteration variable can optionally be initialized, with the advantage is the variable itself can be referenced inside the loop.

```
            lda #0
            .for i = $0400, i < $0800, i = i + 1
                sta i
            .next
```

Neither the initialization nor conditional parameters are required, but the iteration is.

```
            .let c = 3;
            .let n = 1;
            .for , n < 10 , n = n + 1
                .if c == 3
                    .let n = n + 5;
                .endif
                .echo format("{0}",n);
            .next
            /*
            outputs:

            6
            12
            */
```

If required, loops can be broken out of using the `.break` directive, or continue to the next iteration using the `.continue` directive:

```
            * = $900
            .for i = 0, i < 512, i += 1
                .if * >= $1000
                    .break          // make sure assembly does not go past $1000
                .elseif * >= $900 && * <= $980
					nop
                    .continue       // nop lower 128 iterations
                .endif
                lda #'A'
                jsr $ffd2
            .next
```

You can also enumerate through each element in a list with `.foreach`:

```
            .let mylist = [2,4,6]
            .foreach val, mylist
            	.echo val
            .next
            /*
            outputs:
            
            2
            4
            6
            */
```

#### While

Similarly, `.while` loops continue until a condition is met:

```
            .while * < $100
                .byte 2
            .endwhile
```

#### Do-Whiletrue

While loops can also take the do/while form:

```
		myvar := 2
		.do
			.echo "hello"
			myvar += 1
		.whiletrue myvar < 3
```

## CPU-Specific Assembly

### Setting the CPU in Source

By default, 6502.Net "thinks" like a 6502 assembler, compiling only the published 56 mnemonics and 151 instructions of that microprocessor. But 6502.Net can also compile other 65xx-based instructions, as well as Motorola M6800/6809, and Zilog Z80. The `.cpu` directive tells the assembler the type of source and instruction set it is to assemble.

```
            .cpu "6502i"    // enable illegal instructions

            ldx #0
            slo (zpvar,x)
```

The `.cpu` directive recognizes several options, the same as those available in the command line with the `--cpu` option ([detailed below](#command-line-options)). Note that only one CPU target can be selected, and the directive must precede all others in your source files.

### Addressing Mode Sizes

Because the 65xx architecture uses differing addressing modes for the same mnemonics, by default 6502.Net selects the appropriate instruction based on the minimum required size to express the operand. For instance `lda 42` can either be interpreted to be zero-page or absolute addressing, but 6502.Net will choose zero-page. Similarly, for the 65C816 `lda $c000` could either be an absolute or long address, but 6502.Net will again choose the shorter (and faster!) instruction to assemble. You can, however, force the assembler to choose the larger mode explicitly by pre-fixing the operand with the bit-size enclosed in square brackets.

```
            * = $c000
            // zero-page loadA
            lda 42          // > .c000 a5 2a

            // absolute loadA
            lda [16] 42     // > .c002 ad 2a 00

            // long jsr to bank 0 $ffd2
            jsr [24] $ffd2  // > .c005 22 d2 ff 00
```

*Note*: This width specifier is not available or Z80 assembly.

### 65xx Family

#### Pseudo Branch Instructions

For convenience, long branch instructions are available to the programmer, where the distance is calculated to the offset relative to the current instruction before assembly, and if necessary an absolute jump is inserted. The pseudo-ops for these long branches are `jcc`, `jcs`, `jeq`, `jmi`, `jne`, `jpl`, `jvc`, and `jvs`:

```
            * = $c000
            lda ($19),y
            jne $c100
            ldx #0
            ...
            /* gets assembled as =>
            .c000  b1 19          lda ($19),y
            .C002  f0 03          beq $c007
            .c004  4c 00 c1       jmp $c100
            .c007  a2 00	  ldx #$00
            */
```

There is one additional pseudo branch available for 6502 mode when the option `--enable-branch-always` is set from the CLI. This has the effect of interpreting the `bra` instruction as `bvc` instead. In most cases this is effectively a branch always instruction, and is offered as a convenience.

Naturally, these instructions break compatibility with nearly all other assemblers.

#### 65816 Specific Directives

Immediate mode on the 65816 can emit different output based on the `p` register status. Eight-bit modes for registers are default, but 6502.Net can either infer the size when assembling `rep` and `sep` operations, or explicitly be told which size to use for which register in order to assemble the correct number of bytes for immediate mode operations. For automatically attempting to infer the register size, you can pass the command-line option `--autosize-registers` or include the `.auto` directive in your source:

```
            lda #$c0
            .auto
            rep #%0010_0000
            lda #$c000
```

The `.manual` directive turns this behavior off:

```
            .auto
            rep #%0010_0000
            lda #$c000
            .manual
            sep #%0010_0000
            lda #$c0	// > a9 c0 00 (still 16-bit)
```

If you want to manually set register sizes, use the `.m8` for 8-bit accumulator and `.m16` for 16-bit accumulator; `.x8` for 8-bit index registers and `.x16` for 16-bit index registers.

```
            rep #%00110000

            .m16
            lda #$c000
            ldx #$03

            .x16
            ldy #$1000
            jml $101200
```

You can also set all registers to the same size with `.mx8` and `.mx16` respectively.

```
            sep #%00110000

            .mx8

            lda #$00
            ldx #$01
            ldy #$02
```
As [discussed earlier](#banks), 6502.Net allows you to select the current program bank with the `.bank` directive, which is particularly useful for 65816 assembly, since much of its instruction set deals with addressing greater than 16-bits.

#### M65 Modes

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

The conventions used to distinguish between base 6502/65CE02 mode and long/quad mode variants follows that of the [ACME cross assembler](https://sourceforge.net/projects/acme-crossass/):

```
	lda ($93),y // base 6502 indirect-indexed mode, assembles to: b1 93
	lda [$93],z // long mode, assembles to: ea b2 93
	ldq ($93),y // quad mode with new mnemonic, assembles to: 42 42 b1 93
	ldq [$93]   // quad-long mode, assembles to: 42 42 ea b2 93
```

Note also the `nop` mnemonic is unavailable in m65 mode because the opcode `ea` is used to indicate long mode to the CPU.

### Z80 and i8080

#### Z80 Implied Accumulator Instructions

All of the Z80 instructions that are implied to work on the accumulator, such as `sub b`, can also be written as `sub a,b`. Similarly, the logical operations, such as `xor a` can also be written as `xor a,a`.

#### i8080 and Z-80 Code Mixed In

Even though the Z80 is binary compatible with the i8080, only one instruction set can be used at a time. The `.cpu` directive is required to switch dialects, and a construction like the following would not be allowed:

```
		ldax d
		ld (hl),a // error!
``` 

### WDC 65816 and Motorola 6809 Direct Page

Both the 65816 and the M6809 support direct page mode addressing, for pages other than zero page, which in turn can lead to more efficient code when symbols are referenced whose addresses lie in that page. But the assembler cannot infer the current direct page, so it is necessary to tell it so by using the `.dp` directive.

```
            .cpu "m6809"
            lda #$42
            tfr a,dp
            .dp $42	; treat all extended addresses in page $42 as direct
            lda $4231	; > 96 31
```

For the M6809, the pseudo-op `.tfradp` is a short-hand way to achieve the above code:

```
            .cpu "m6809"
            .tfradp $42
            lda $4231	; > 96 31
```

`.tfrbdp` works similarly, using the `b` register instead of `a`.

This behavior can be reset by setting the `.dp` directive back to zero (default).

## Reference

### Pseudo-Ops

Below is a detailed list of each of the 6502.Net pseudo operations. Optional arguments are in square brackets (`[` and `]`).

Note that every argument, unless specified, is a legal mathematical expression, and can include symbols such as labels (anonymous and named) and the program counter. If the expression evaluates to a value greater than the maximum value allowed by the pseudo-op, the assembler will issue an illegal quantity error.

<table>
<tr><td><b>Name</b></td><td><code>.addr</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Insert an unsigned integral 16-bit value or values between 0 and 65535 into the assembly. Multiple arguments can be passed as needed. If <code>?</code> is passed then the data is uninitialized.</td></tr>
<tr><td><b>Arguments</b></td><td><code>address[, address2[, ...]</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
        * = $c000
mysub   lda #13                 // output newline
        jsr chrout
        rts
        .addr mysub             // >c006 00 c0
</pre>
</td></tr></table>
<table>
<tr><td><b>Name</b></td><td><code>.align</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Set the program counter to a value divisible by the argument. If a second argument is specified, the
expressed bytes will be assembled until the point the program counter reaches its new value, otherwise is treated as uninitialized memory.</td></tr>
<tr><td><b>Arguments</b></td><td><code>amount[, fillvalue]</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
      * = $c023
      .align $10,$ff // >c023 ff ff ff ff ff ff ff ff
                     // >c02b ff ff ff ff ff
      .byte $23      // >c030 23
</pre>
</td></tr></table>
<table>
<tr><td><b>Name</b></td><td><code>.binary</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Insert a file as binary data into the assembly. Optional offset and file size arguments can be passed for greater flexibility.</td></tr>
<tr><td><b>Arguments</b></td><td><code>filename[, offset[, size]</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
      .binary     "subroutines.prg",2  // strip off start address
      .binary     "mybin.bin"          // include all of 'mybin.bin'
      .binary     "soundtrack.sid",$7e // skip SID-header
      .binary     "subroutines.prg",2,1000
                  // strip off start address, only take first
                  // 1000 bytes thereafter.
</pre>
</td></tr></table>
<table>
<tr><td><b>Name</b></td><td><code>.bstring</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Insert a string representation of binary data. Multiple arguments can be passed as needed. If <code>?</code> is passed then the data is uninitialized. String can either be a series of <code>1</code>s and <code>0</code>s, or alternatively, a series of <code>#</code>s and <code>.</code>s.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value[, value[, ...]</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
      * = $033c
      .bstring "001110010011100000110111001101100011010100110100001100110011001000110001"
      // >033c 39 38 37 36 35 34 33 32
      // >0344 31
</pre>
</td></tr></table>
<table>
<tr><td><b>Name</b></td><td><code>.byte</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Insert an unsigned byte-sized value or values between 0 and 255 into the assembly. Multiple arguments can be passed as needed. If <code>?</code> is passed then the data is uninitialized.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value[, value[, ...]</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
      * = $033c
      .byte $39, $38, $37, $36, $35, $34, $33, $32, $31
      // >033c 39 38 37 36 35 34 33 32
      // >0344 31
</pre>
</td></tr></table>
<table>
<tr><td><b>Name</b></td><td><code>.cbmflt</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Insert a six byte binary representation of a floating point expression in CBM/Microsoft Binary format.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value[, value[, ...]</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
      .cbmflt 3.141592653
	  // > 82 00 49 0f da a1
</pre>
</td></tr></table>
<table>
<tr><td><b>Name</b></td><td><code>.cbmfltp</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Insert five byte packed binary represent of a floating point expression in CBM/Microsoft Binary format.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value[, value[, ...]</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
      .cbmfltp 3.141592653
	  // > 82 49 0f da a1
</pre>
</td></tr></table>
<table>
<tr><td><b>Name</b></td><td><code>.cstring</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Insert a C-style null-terminated string into the assembly. Multiple arguments can be passed, with a null only inserted at the end of the argument list. If <code>?</code> is passed then the data is an uninitialized byte. Enclosed text is assembled as string-literal while expressions are assembled to the minimum number of bytes required for storage, in byte order according to CPU endianness.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value[, value[, ...]</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
        * = 1000
        .cstring "hello, world!"    // >1000 68 65 6c 6c 6f 2c 20 77
                                    // >1008 6f 72 6c 64 21 00
        .cstring $93,"ALL CLEAR"    // >100e 93 41 4c 4c 20 43 4c 45
                                    // >1016 41 52 00
        .cstring $ffd2              // >1019 d2 ff 00
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.dint</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Insert a signed 32-bit value or values between −2147483648 and 2147483647 into the assembly, according to CPU endianness. Multiple arguments can be passed as needed. If <code>?</code> is passed then the data is uninitialized.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value[, value[, ...]</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
        * = $0801
        .dint   18000000      // &gt;0801 80 a8 12 01
</pre>
</td></tr></table>
<table>
<tr><td><b>Name</b></td><td><code>.dword</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Insert a signed 32-bit value or values between 0 and 4294967295 into the assembly, according to CPU endianness. Multiple arguments can be passed as needed. If <code>?</code> is passed then the data is uninitialized.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value[, value[, ...]</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
        * = $0801
        .dword  $deadfeed     // &gt;0801 ed fe ad de
</pre>
</td></tr></table>
<table>
<tr><td><b>Name</b></td><td><code>.fill</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Fill the assembly by the specified amount. Similar to align, that if only one argument is passed then space is merely reserved. Otherwise the optional second argument indicates the assembly should be filled with bytes making up the expression, in byte order according to CPU endianness.</td></tr>
<tr><td><b>Arguments</b></td><td><code>amount[, fillvalue]</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
        .fill   23  ; reserve 23 bytes
        * = $1000
        .fill 11,$ffd2 // >1000 d2 ff d2 ff d2 ff d2 ff
                       // >1008 d2 ff d2
</pre>
</td></tr></table>
<table>
<tr><td><b>Name</b></td><td><code>.hstring</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Insert a string representation of hexadecimal data. Multiple arguments can be passed as needed. If <code>?</code> is passed then the data is uninitialized..</td></tr>
<tr><td><b>Arguments</b></td><td><code>value[, value[, ...]</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
        * = $1000
        .hstring "ffc0ffd2" // >1000 ff c0 ff d2                       
</pre>
</td></tr></table>
<table>
<tr><td><b>Name</b></td><td><code>.lint</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Insert a signed 24-bit value or values between -8388608 and 8388607 into the assembly, according to CPU endianness. Multiple arguments can be passed as needed. If <code>?</code> is passed then the data is uninitialized.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value[, value[, ...]</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
        * = $c100
        .lint   -80000    // >c100 80 c7 fe
</pre>
</td></tr></table>
<table>
<tr><td><b>Name</b></td><td><code>.long</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Insert a signed 24-bit value or values between 0 and 16777215 into the assembly, according to CPU endianness. Multiple arguments can be passed as needed. If <code>?</code> is passed then the data is uninitialized.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value[, value[, ...]</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
        * = $c100
        .long   $ffdd22   // >c100 22 dd ff
</pre>
</td></tr></table>
<table>
<tr><td><b>Name</b></td><td><code>.lstring</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Insert a string into the assembly, each byte shifted to the left, with the lowest bit set on the final byte of the statement. See example of how this format can be used. If the highest bit of any output byte is set, the assembler will error. Multiple arguments can be passed, with a null only inserted at the end of the argument list. If <code>?</code> is passed then the data is an uninitialized byte. Enclosed text is assembled as string-literal while expressions are assembled to the minimum number of bytes required for storage, in byte order according to CPU endianness.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value[, value[, ...]</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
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
message .lstring "HELLO"   // >c100 90 8a 98 98 9f
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.nstring</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Insert a string into the assembly, the negative (highest) bit set on the final byte of the statement. See example of how this format can be used. If the highest bit of the last byte is already set, the assembler will error. Multiple arguments can be passed, with a null only inserted at the end of the argument list. If <code>?</code> is passed then the data is an uninitialized byte. Enclosed text is assembled as string-literal while expressions are assembled to the minimum number of bytes required for storage, in byte order according to CPU endianness.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value[, value[, ...]</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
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
message .nstring "hello"    // >68 65 6c 6c ef
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.pstring</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Insert a Pascal-style string into the assembly, the first byte of the statement indicating the full string size. Note this size includes all arguments in the expression. If the size is greater than 255, the assembler will error. If <code>?</code> is passed then the data is an uninitialized byte. Enclosed text is assembled as string-literal while expressions are assembled to the minimum number of bytes required for storage, in byte order according to CPU endianness.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value[, value[, ...]</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
        * = $4000
        .pstring $23,$24,$25,$26,1024 // >4000 06 23 24 25 26 00 04
        .pstring "hello"              // >4007 05 68 65 6c 6c 6f
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.rta</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Insert an unsigned integral 16-bit value or values between 0 and 65535 into the assembly. Similar to <code>.addr</code> and <code>.word</code>, except the value is decremented by one, yielding a return address. This is useful for building "rts jump" tables. Multiple arguments can be passed as needed. If <code>?</code> is passed then the data is uninitialized.</td></tr>
<tr><td><b>Arguments</b></td><td><code>address[, address2[, ...]</code></td></tr>
<tr><td><b>Example</b></td>
<td><pre>
chrin   = $ffcf
chrout  = $ffd2
        * = $c000
rtsjmp  txa                 // .x := index of jump
        asl a               // double it
        tax
        lda jumptable+1,x   // push high byte
        pha
        lda jumptable,x     // push low byte
        pha
        rts                 // do the jump
jumptable
        .rta chrout, chrin  // >c00b d1 ff ce ff
</pre></td>
</tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.sbyte</code></td></tr>
<tr><td><b>Alias</b></td><td><code>.char</code></td></tr>
<tr><td><b>Definition</b></td><td>Insert an unsigned byte-sized value or values between -128 and 127 into the assembly. Multiple arguments can be passed as needed. If <code>?</code> is passed then the data is uninitialized.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value[, value[, ...]</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
        * = $033c
        .sbyte 127, -3  // >033c 7f fd
</pre>
</td></tr></table>
<table>
<tr><td><b>Name</b></td><td><code>.sint</code></td></tr>
<tr><td><b>Alias</b></td><td><code>.short</code></td></tr>
<tr><td><b>Definition</b></td><td>Insert a signed 16-bit value or values between -32768 and 32767 into the assembly, according to CPU endianness. Multiple arguments can be passed as needed. If <code>?</code> is passed then the data is uninitialized.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value[, value[, ...]</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
        * = $c000
mysub   lda #13             // output newline
        jsr chrout
        rts
        .sint -16384        // >c006 00 c0
</pre>
</td></tr></table>
<table>
<tr><td><b>Name</b></td><td><code>.string</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Insert a string into the assembly. Multiple arguments can be passed. If <code>?</code> is passed then the data is an uninitialized byte. Enclosed text is assembled as string-literal while expressions are assembled to the minimum number of bytes required for storage, in byte order according to CPU endianness.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value[, value[, ...]</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
        * = 1000
        .string "hello, world!"   // >1000 68 65 6c 6c 6f 2c 20 77
                                  // >1008 6f 72 6c 64 21
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.word</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Insert an unsigned 16-bit value or values between 0 and 65535 into the assembly. Multiple arguments can be passed as needed. If <code>?</code> is passed then the data is uninitialized.</td></tr>
<tr><td><b>Arguments</b></td><td><code>address[, address2[, ...]</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
        * = $c000
mysub   lda #13                 // output newline
        jsr chrout
        rts
        .addr mysub             // >c006 00 c0
</pre>
</td></tr></table>
<table>

### Other Assembler Directives

The directives below do not directly emit output but are responsible for other useful tasks, such as control of assembly flow execution and macro definitions.

<table>
<tr><td><b>Name</b></td><td><code>.assert</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Asserts the truth of a given expression. If the assertion fails, an error is logged. A custom error can optionally be specified.</td></tr>
<tr><td><b>Arguments</b></td><td><code>condition[, error]</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
        * = $0800
        nop
        .assert 5 == 6              // standard assertion error thrown
        .assert * < $0801, "Uh oh!" // custom error output
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.auto</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Directs the assembler to automatically adjust the register size when assembling <code>rep</code> and <code>sep</code> operations when the assembler is in <code>65816</code> mode. Note this behavior can also be enabled with the <code>--autosize-registers</code> option from the command line. See also the <code>.m8</code>, <code>.m16</code>, <code>.x8</code>, <code>.x16</code>, <code>.mx8</code>, and <code>.mx16</code> directives.</td></tr>
<tr><td><b>Arguments</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>
	  .auto 
      rep #$20 // immediate mode now 16-bits for accumulator
      lda #$13 // < a9 13 00
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.bank</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Sets the current bank for calculating symbols in long address mode instructions. By default the current bank is 0. 
</td></tr>
<tr><td><b>Arguments</b></td><td><code>bank</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
             .cpu "65816"
             jmp somewherefar  // > 5c 00 f0 ff 
             ...
             .bank $ff
             * = $f000  
somewherefar jmp somewherefar   // > 4c 00 f0
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.binclude</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Include a source file and enclose the expanded source into a scoped block. The specified file is 6502.Net-compatible source. If no name is given in front of the directive then all symbols inside the included source will be inaccessible. Note that to prevent infinite recursion, a source file can only be included once in the entire source, including from other included files.</td></tr>
<tr><td><b>Arguments</b></td><td><code>filename</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
soundlib    .binclude "sound.s"
            jsr soundlib.play   // Invoke the
                                // play subroutine
                                // inside the
                                // sound.s source
            ;; whereas...
            .binclude "sound.s"
            jsr play            // will not assemble!
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.block</code>/<code>.endblock</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Define a scoped block for symbols. Useful for preventing label definition clashes. Blocks can be nested as needed. Unnamed blocks are considered anonymous and all symbols defined within them are inaccessible outside the block. Otherwise symbols inside blocks can be accessed with dot-notation.</td></tr>
<tr><td><b>Arguments</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>
kernal .block
        chrout = $ffd2
        chrin  = $ffcf
        .endblock
        ...
chrout  lda message,x
        jsr kernal.chrout   // this is a different
                            // chrout!
done    rts                 // this is not the done
                            // below!
        .block
        beq done            // the done below!
        nop
        nop
done    rts
        .endblock
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.break</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>In a for/next or while loop, it breaks out of the loop block. In a switch statement it sends control to the next or default case.</td></tr>
<tr><td><b>Arguments</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>
        .for n = 0, n < 1000, n = n + 1
            .if * > $7fff   // unless address >= $8000
                .break
            .endif
            nop             // do 1000 nops
        .next
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.case</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Used in switch blocks for cases. A corresponding <code>.break</code> is required.</td></tr>
<tr><td><b>Arguments</b></td><td>Expression to compare.</td></tr>
<tr><td><b>Example</b></td><td>
<pre>
        .switch *
            .case $100
                .echo "Program Counter is now at $100"
                .break
            .case $1000
                .echo "Program Counter is now at $1000"
                .break
        .endswitch
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.continue</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Continue the next iteration in a repetition loop.</td></tr>
<tr><td><b>Arguments</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>
		.org 0
        .for n = 0, n < 1000, n = n + 1
            .if (n % $100) == 0 // skip page poundaries
                .continue
            .endif
            .byte 42
        .next
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.default</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Used in switch blocks for the default case. A corresponding <code>.break</code> is required. Note that default cases are optional.</td></tr>
<tr><td><b>Arguments</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>
        .switch *
            .case $100
                .echo "Program Counter is now at $100"
                .break
            .default
                .echo "Program Counter is some value other than $100"
                .break
        .endswitch
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.do</code>/<code>.whiletrue</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Repeat until codition is met. Similar to <code>.while</code>/<code>.endwhile</code>, but with the condition not checked until first loop execution.</td></tr>
<tr><td><b>Arguments</b></td><td><code>condition</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
        * = $0000
		.do
			nop
		.whiletrue * < 1
		// > ea
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.dp</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Sets or resets the assembler from direct page mode for 65816 and M6809 assembly. Direct page mode treats direct page instructions as extended instructions, and vice versa.</td></tr>
<tr><td><b>Arguments</b></td><td><code>name</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
		.cpu "65816"
		.dp $ff
        lda $ffd2	// > 96 d2
		.dp 0	
		lda $ffd2	// > b6 ff d2
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.dsection</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Define a named code section. Sections must be defined before they are used, and before any other code is assembled.</td></tr>
<tr><td><b>Arguments</b></td><td><code>"name", start[, end]</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
        .dsection "zp", $02, $100
		.dsection "text",$8000
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.echo</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Send a message to the console output on first pass, or each pass if <code>--echo-each-pass</code> was specified. Note if the assembler
is in quiet mode, no output will be seen.</td></tr>
<tr><td><b>Arguments</b></td><td>message</td></tr>
<tr><td><b>Example</b></td><td>
<pre>
    .echo "hi there!"
    // console will output "hi there!"
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.encoding</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Select the text encoding for assembly output. Four encodings are pre-defined:
<ul>
        <li><code>none</code>       - UTF-8 (default)</li>
        <li><code>atascreen</code>       - Atari screen codes</li>
        <li><code>cbmscreen</code>       - Commodore screen codes</li>
        <li><code>petscii</code>       - Commodore PETSCII</li>
</ul>
Note: <code>none</code> is default and will not be affected by <code>.map</code> and <code>.unmap</code> directives.
</td></tr>
<tr><td><b>Arguments</b></td><td><code>encoding</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
      .encoding "petscii"
      .string "hello"       // >> 45 48 4c 4c 4f
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.end</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Terminate the assembly.</td></tr>
<tr><td><b>Arguments</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>
        jsr $ffd2
        beq done            // oops!
        rts
        .end                // stop everything
done    ...                 // assembly will never
                            // reach here!
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.enum</code>/<code>.enum</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Define an enumeration. Definitions within the enumeration can be given explicit values, like labels, are can be auto-assigned values based on their order in the enumeration list.</td></tr>
<tr><td><b>Arguments</b></td><td><code>type name</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
        .enum PlayerDirection
			left = 1
			right
			up
			down
		.endenum
		lda #PlayerDirection.up	// a9 03
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.eor</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>XOR output with 8-bit value. Quick and dirty obfuscation trick.</td></tr>
<tr><td><b>Arguments</b></td><td><code>xormask</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
      .eor $ff
      .byte 0,1,2,3       // > ff fe fd fc
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.equ</code></td></tr>
<tr><td><b>Alias</b></td><td><code>=</code></td></tr>
<tr><td><b>Definition</b></td><td>Assign the label, anonymous symbol, or program counter to the expression. Note that there is an implied version of this directive, such that if the directive and expression are ommitted altogether, the label or symbol is set to the program counter.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
chrin      .equ $ffcf
chrout      =   $ffd2
          * .equ $c000
-           =   255
start       ; same as start .equ *
            ldx #$00
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.error</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Prints a custom error to the console. The error is treated like any assembler error and will cause failure of assembly.</td></tr>
<tr><td><b>Arguments</b></td><td><code>error</code></td></tr>
<tr><td><b>Example</b></td><td>
<code>.error "We haven't fixed this yet!" </code>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.errorif</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Prints a custom error to the console if the condition is met. Useful for sanity checks and assertions. The error is treated like any assembler error and will cause failure of assembly. The condition is any logical expression.</td></tr>
<tr><td><b>Arguments</b></td><td><code>condition, error</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
        * = $0800
        nop
        .errorif * > $0801, "Uh oh!" /*
                                       if program counter
                                       is greater than 2049,
                                       raise a custom error
                                     */
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.[else]if[[n]def]</code>/<code>.endif</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>All source inside condition blocks are assembled if evaluated to true. The "non-definition" conditions are evaluated on each pass:
    <ul>
        <li><code>.if &lt;expression&gt;</code>     - Assemble if the expression is true</li>
        <li><code>.ifdef &lt;symbol&gt;</code>      - Assemble if the symbol is defined on first pass</li>
        <li><code>.ifndef &lt;symbol&gt;</code>     - Assemble if the symbol is not defined on first pass</li>
        <li><code>.elseif &lt;expression&gt;</code> - Assemble if expression is true and previous conditions are false</li>
        <li><code>.elseifdef &lt;symbol&gt;</code>  - Assemble if symbol is defined on first pass and previous conditions are false</li>
        <li><code>.elseifndef &lt;symbol&gt;</code> - Assemble if symbol is not defined on first pass and previous conditions are false</li>
        <li><code>.else</code>                      - Assemble if previous conditions are false</li>
        <li><code>.endif</code>                     - End of condition block
    </ul>
</td></tr>
    <tr><td><b>Arguments</b></td><td><code>condition</code>/<code>symbol</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
        * = $0400
        cycles = 1
        .if cycles == 1
            nop
        .elseif cycles == 2
            nop
            nop
        .endif
        /*
        will result as:
          nop
        */
</pre>
</td></tr></table>
<table>
<tr><td><b>Name</b></td><td><code>.for</code>/<code>.next</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Repeat until codition is met. The iteration variable can be used in source like any other variable. Like all symbols in a block, the iteration variable will be within the block's own scope, unless a variable with the same name exists at a higher scope. The initialization and conditional expression can both be blank, and multiple iteration expressions can be specified, but at least one is required.</td></tr>
<tr><td><b>Arguments</b></td><td><code>[init_expression[, condition, ],iteration_expression[, ...]</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
        .let value = 0
        .for pages = $100, pages < $800, pages = pages + $100, value = value + 1
            ldx #value
            stx pages
        .next
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.foreach</code>/<code>.next</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Enumerate the contents of a list symbol, or the characters in a string symbol.</td></tr>
<tr><td><b>Arguments</b></td><td><code>enumeration, list</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
	.let dogs = ["FIDO", "ROVER"]
	.foreach dog, dogs
		.foreach chr, dog
			.char chr 
		.next
	.next
	// > 46 49 44 4f 52 ...
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.forcepass</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Force assembly to at least two passes. This directive is usually not necessary.</td></tr>
<tr><td><b>Arguments</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>
mylabel		= 3
			lda #mylabel
			.forcepass
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.format</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Set the format of the assembly output. This directive cannot be invoked once assembly has begun. See the <code>--format</code> option in the command-line notes below for the available formats. Also, note that this directive will have no effective if the <code>--patch</code> option is passed.</td></tr>
<tr><td><b>Arguments</b></td><td><code>format</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
      .format "apple2"
      // the output binary will have an Apple DOS header
      ...
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.function</code>/<code>.endfunction</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Defines a custom function. Must be named. If the function is expected to be used in a math expression, a return value is required, otherwise it can only be used with <code>.invoke</code>. No assembly output is allowed inside a function. All symbols declared within a function are considered local to it, including its parameters. Parameters can be given default values to make them optional upon invocation.</td></tr>
<tr><td><b>Arguments</b></td><td><code>parameter[=default, parameter[, ...]</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
factorial   .function n
            .if n == 0
                .return 1
            .endif
                .return n * factorial(n - 1)
            .endfunction
            .word factorial(6) // > D0 02
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.global</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Make the specified label global, irrespective of the current scope it in which it is defined.</td></tr>
<tr><td><b>Arguments</b></td><td><code>expression</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
                .block
GLOBAL_LABEL    .global 33
                .endblock
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.goto</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Go to the specified label and resume assembly there. Scoped labels and previously defined labels are only supported if defined with the <code>.label</code> directive.</td></tr>
<tr><td><b>Arguments</b></td><td><code>label</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
                .if V > 0
                    .goto INIT
                .endif
                pop bc     // will not assemble if V > 0
INIT            xor a,a
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.include</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Include a source file into the assembly. The specified file is 6502.Net-compatible source. Note that to prevent infinite recursion, a source file can only be included once in the entire source, including from other included files.</td></tr>
<tr><td><b>Arguments</b></td><td><code>filename</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
      .include "mylib.s"
      // mylib is now part of source
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.initmem</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Initialize the output memory. Gaps will assemble to the value.
</td></tr>
<tr><td><b>Arguments</b></td><td><code>value</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
      .initmem $ea
	  nop
      .fill 10 
      lda #0   // 11 nops before here
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.invoke</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Invokes a function. Useful for changing assembly run-time state, or accomplishing some repeated task.</td></tr>
<tr><td><b>Arguments</b></td><td><code>filename</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
boundscheck .function amount, bound
                .errorif amount > bound, "Out of bounds!"
            .endfunction
            .invoke boundscheck(*+variable, $1000)
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.label</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Reserves a label to be used for <code>.goto</code> jumps. This directive is only necessary if the <code>.goto</code> statement is referring back to a label previously processed by the assembler, so to avoid label redefinition errors.</td></tr>
<tr><td><b>Arguments</b></td><td><code>expression</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
ten		.label
		.echo "hello"
twenty	.goto ten
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.let</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Declares and assigns or re-assigns a variable to the value of the given expression. Labels cannot be redefined as variables, and vice versa. In addition, variables cannot be forward-referenced, as the variable table is reset each pass.</td></tr>
<tr><td><b>Arguments</b></td><td><code>expression</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
            .let myvar =    $ffd2
            jsr myvar
            .let myvar =    myvar-$1000
            lda myvar
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.m8</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Directs the assembler to treat immediate mode operations on the accumulator as 8-bit (one byte). Useful for when the assembler is in <code>65816</code> mode. Note accummulator size can be auto-deduced using the <code>.auto</code> directive or the <code>--autosize-registers</code> command line option.</td></tr>
<tr><td><b>Arguments</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>
      sep #$20
      .m8
      lda #$13
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.m16</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Directs the assembler to treat immediate mode operations on the accumulator as 16-bit (two bytes). Useful for when the assembler is in <code>65816</code> mode. Note accummulator size can be auto-deduced using the <code>.auto</code> directive or the <code>--autosize-registers</code> command line option.</td></tr>
<tr><td><b>Arguments</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>
      rep #$20
      .m16
      lda #$1234
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.macro</code>/<code>.endmacro</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Define a macro that when invoked will expand into source before assembly. Must be named. Optional arguments are treated as parameters to pass as text substitutions in the macro source where referenced, with a leading either a backslash <code>\</code> or as <code>@{param}</code> from within a string, either by name or by number in the parameter list. Parameters can be given default values to make them optional upon invocation. Macros are invoked with a leading <code>.</code>. All symbols in the macro definition are local, so macros can be re-used with no symbol clashes.</td></tr>
<tr><td><b>Arguments</b></td><td><code>parameter[=default, parameter[, ...]</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
inc16       .macro
            inc \1
            bne +
            inc \1+1
&#43;          .endmacro
            .inc16 $c000
            /* 
            expands to =>
            inc $c000
            bne +
            inc $c001
            */
&#43;
print       .macro  value = 13, printsub = $ffd2
            lda #\value     // or lda #\1
            jsr \printsub   // or jsr \2
            rts
            .endmacro
            .print
            /*
             expands to =>
             lda #$0d
             jsr $ffd2
             rts
            .print 'E',$fded
             expands to =>
             lda #$45
             jsr $fded
              rts
            */
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.manual</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Directs the assembler not to automatically adjust the register size when assembling <code>rep</code> and <code>sep</code> operations when the assembler is in <code>65816</code> mode. Note this behavior is enabled by the <code>.auto</code> directive and the <code>--autosize-registers</code> option from the command-line. See also the <code>.m8</code>, <code>.m16</code>, <code>.x8</code>, <code>.x16</code>, <code>.mx8</code>, and <code>.mx16</code> directives.</td></tr>
<tr><td><b>Arguments</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>
	  .auto
	  rep #$20	// Immediate mode now 16-bits for accumulator
	  .manual 
      sep #$20 // Immediate mode is still 16-bits
      lda #$13 // < a9 13 00
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.map</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Maps a character or range of characters to custom binary output in the selected encoding. Note: <code>none</code> is not affected by <code>.map</code> and <code>.unmap</code> directives. It is recommended to represent individual char literals as strings.
</td></tr>
<tr><td><b>Arguments</b></td><td><code>start[, end]</code>,<code>code</code>/<br>
<code>"&lt;start&gt;&lt;end&gt;"</code>,<code>code</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
      .encoding "myencoding"
      .map "A", "a"
      .map "π", $5e
      .byte 'A', 'π' ;; >> 61 5e
      .map "09", $00
      .string "2017" ;; >> 02 00 01 07
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.mx8</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Directs the assembler to treat all immediate mode operations as 8-bit (one byte). Useful for when the assembler is in <code>65816</code> mode. Note accummulator and index register sizes can be auto-deduced using the <code>.auto</code> directive or the <code>--autosize-registers</code> command-line option.</td></tr>
<tr><td><b>Arguments</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>
      sep #$30
      .mx8
      lda #$13
      ldx #$14
      ldy #$15
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.mx16</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Directs the assembler to treat all immediate mode operations as 16-bit (two bytes). Useful for when the assembler is in <code>65816</code> mode. Note accumulator and index register sizes can be auto-deduced using the <code>.auto</code> directive or the <code>--autosize-registers</code> command-line option.</td></tr>
<tr><td><b>Arguments</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>
      rep #$30
      .mx16
      lda #$1234
      ldx #$5678
      ldy #$9abc
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.namespace</code>/<code>.endnamespace</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Define a namespace for symbols. Can be nested as needed, and additional sources can share the same namespace. Symbols inside namespaces can be accessed with dot-notation.</td></tr>
<tr><td><b>Arguments</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>
		.include "/src/menus.s"	// includes a namespace called 'myapp'
		.namespace myapp
init	// ...
		.endnamespace
		// ...
		jsr myapp.init
        jsr myapp.buildmenus	// defined inside "/src/menus.s"		
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.page</code>/<code>.endpage</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Ensures that the block of code resides within the same page. Useful for time-sensitive code. If code crosses the page an error is issued.
</td></tr>
<tr><td><b>Arguments</b></td><td>None</d></tr>
<tr><td><b>Example</b></td><td>
<pre>
      .page
-     ldx #0
      nop
      nop
      jmp - 
      .endpage
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.relocate</code>/<code>.endrelocate</code></td></tr>
<tr><td><b>Alias</b></td><td><code>.pseudopc</code>/<code>.realpc</code></td></tr>
<tr><td><b>Definition</b></td><td>Sets the logical program counter to the specified address with the offset of the assembled output not changing. Useful for programs that relocate parts of themselves to different memory spaces.</td></tr>
<tr><td><b>Arguments</b></td><td><code>address</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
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
            .endrelocate
            nop
            /* outputs the following =>
            &gt;0801 0b 08 0a 00
            &gt;0805 9e 32 30 36 31 00
            &gt;080b 00 00
            &gt;080d a2 00                 ldx #0
            &gt;080f bd 1b 08    -         lda highcode,x
            &gt;0812 9d 00 c0              sta $c000,x
            &gt;0815 e8                    inx
            &gt;0816 d0 f7                 bne -
            &gt;0818 4c 00 c0              jmp $c000
            &gt;c000			 highcode
            &gt;c000 a2 00                 ldx #$00
            &gt;c002 bd 0f c0    printloop lda message,x
            &gt;c005 f0 07                 beq done
            &gt;c007 20 d2 ff              jsr $ffd2
            &gt;c00a e8                    inx
            &gt;c00b 4c 02 c0              jmp printloop
            &gt;c00e 60          done      rts
            ;; message
            &gt;c00f 48 45 4c 4c 4f 2c 20 48
            &gt;c017 49 47 48 20 43 4f 44 45
            &gt;c01f 21 00  
	    &gt;083b ea                    nop
            */
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.repeat</code>/<code>.endrepeat</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Repeat the specified source the specified number of times. Can be nested, but must be terminated with an <code>.endrepeat</code>.</td></tr>
<tr><td><b>Arguments</b></td><td><code>repeatvalue</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
        * = $0400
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
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.section</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Set the binary output to assemble to the specified section. A section must be defined with <code>.dsection</code> before it is used.</td></tr>
<tr><td><b>Arguments</b></td><td><code>name</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
		.dsection "text", $c000, $d000
        .section "text"
        ldx #0	// > c000 a2 00
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.switch</code>/<code>.endswitch</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Perform a switch operation for program execution control, similar to <code>.if</code>/<code>.endif</code>. A switch must have at least one case or default specified.</td></tr>
<tr><td><b>Arguments</b></td><td><code>The symbol or constant expression to compare.</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
        .switch true
            .case 1 > 0
                .echo "One IS greater than zero!"
                .break
            .case 1 < 0
                .echo "One is less than zero?! #mindblown"
                .break
        .endswitch
</pre>
</td></tr></table>
<table>
<tr><td><b>Name</b></td><td><code>.tfradp</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>In M6809 mode, load the accumulator with <code>page</code>, transfer to the direct page register, and set the page mode.</td></tr>
<tr><td><b>Arguments</b></td><td><code>page</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
        .tfradp $42
		// assembles to 86 42 1f 8b 
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.tfrbdp</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>In M6809 mode, load the B register with <code>page</code>, transfer to the direct page register, and set the page mode.</td></tr>
<tr><td><b>Arguments</b></td><td><code>page</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
        .tfrbdp $42
		// assembles to c6 10 1f 9b 
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.unmap</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Unmaps a custom code for a character or range of characters in the selected encoding and reverts to UTF-8. Note: <code>none</code> is not affected by <code>.map</code> and <code>.unmap</code> directives. It is recommended to represent individual char literals as strings.
</td></tr>
<tr><td><b>Arguments</b></td><td><code>start[, end]</code>/<br>
<code>"&lt;start&gt;&lt;end&gt;"</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
      .encoding "myencoding"
      .unmap "A"
      .unmap "π"        // revert to UTF-8 encoding
      .word 'A', 'π'    // >> 41 00 cf 80
      .unmap "09"
      .string "2017"    // >> 32 30 31 37
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.warn</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Prints a custom warning to the console. The warning is treated like any assembler warning, and if warnings are treated as errors it will cause failure of assembly.</td></tr>
<tr><td><b>Arguments</b></td><td><code>warning</code></td></tr>
<tr><td><b>Example</b></td><td>
<code>.warn "We haven't fixed this yet!" </code>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.warnif</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Prints a custom warning to the console if the condition is met. The warning is treated like any assembler warning, and if warnings are treated as errors it will cause failure of assembly The condition is any logical expression.</td></tr>
<tr><td><b>Arguments</b></td><td><code>condition, warning</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
    * = $0800
    nop
    .warnif   * > $0801, "Check bound"
    /* if program counter
       is greater than 2049,
       raise a custom warning */
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.while</code>/<code>.endwhile</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Repeat until codition is met. Similar to <code>.do</code>/<code>.whiletrue</code>, but with the condition checked before loop execution.</td></tr>
<tr><td><b>Arguments</b></td><td><code>condition</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
        n := 0
        .while n &lt; 256
            ld b,n
            ld (hl),b
            n += 1
            inc hl
        .endwhile
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.x8</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Directs the assembler to treat immediate mode operations on the index registers as 8-bit (one byte). Useful for when the assembler is in <code>65816</code> mode. Note index register size can be auto-deduced using the <code>.auto</code> directive or the <code>--autosize-registers</code> command-line option.</td></tr>
<tr><td><b>Arguments</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>
      sep #$10
      .x8
      ldx #$14
      ldy #$15
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>.x16</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Directs the assembler to treat immediate mode operations on the index registers as 8-bit (one byte). Useful for when the assembler is in <code>65816</code> mode. Note index register size can be auto-deduced using the <code>.auto</code> directive or the <code>--autosize-registers</code> command-line option.</td></tr>
<tr><td><b>Arguments</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>
      rep #$10
      .x16
      ldx #$5678
      ldy #$9abc
</pre>
</td></tr>
</table>

### Built-In functions

<table>
<tr><td><b>Name</b></td><td><code>abs</code></td></tr>
<tr><td><b>Definition</b></td><td>The absolute (positive sign) value of the expression.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value</code></td></tr>
<tr><td><b>Example</b></td><td><code>.word abs(-2234)     // > ba 08</code></td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>acos</code></td></tr>
<tr><td><b>Definition</b></td><td>The arc cosine of the expression.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value</code></td></tr>
<tr><td><b>Example</b></td><td><code>.byte acos(1.0)      // > 00</code></td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>atan</code></td></tr>
<tr><td><b>Definition</b></td><td>The arc tangent of the expression.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value</code></td></tr>
<tr><td><b>Example</b></td><td><code>.byte atan(0.0)      // > 00</code></td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>byte</code></td></tr>
<tr><td><b>Definition</b></td><td>Converts the expression to a byte.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value</code></td></tr>
<tr><td><b>Example</b></td><td><code>.byte byte(-127)      // > 81</code></td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>cbmflt</code></td></tr>
<tr><td><b>Definition</b></td><td>Convert bytes in CBM/MBF format to value.</td></tr>
<tr><td><b>Arguments</b></td><td><code>address</code></td></tr>
<tr><td><b>Example</b></td><td><code>.long cbmflt(myfloatbytes) // > 01 00 00</code>/<td></tr>
</table><table>
<tr><td><b>Name</b></td><td><code>cbmfltp</code></td></tr>
<tr><td><b>Definition</b></td><td>Convert bytes in CBM/MBF packed format to value.</td></tr>
<tr><td><b>Arguments</b></td><td><code>address</code></td></tr>
<tr><td><b>Example</b></td><td><code>.long cbmfltp(myfloatbytes) // > 01 00 00</code></td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>cbrt</code></td></tr>
<tr><td><b>Definition</b></td><td>The cubed root of the expression.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value</code></td></tr>
<tr><td><b>Example</b></td><td><code>.long cbrt(2048383)   // > 7f 00 00</code></td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>ceil</code></td></tr>
<tr><td><b>Definition</b></td><td>Round up expression.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value</code></td></tr>
<tr><td><b>Example</b></td><td><code>.byte ceil(1.1)       // > 02</code></td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>char</code></td></tr>
<tr><td><b>Definition</b></td><td>If in a string expression, returns the codepoint as a string character, or the Unicode codepoint mapped from the selected encoding.</td></tr>
<tr><td><b>Arguments</b></td><td><code>codepoint</code></td></tr>
<tr><td><b>Example</b></td><td><code>.echo char(34)		  // will output a space for default encoding</code></td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>cos</code></td></tr>
<tr><td><b>Definition</b></td><td>The cosine of the expression.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value</code></td></tr>
<tr><td><b>Example</b></td><td><code>.byte cos(0.0)        // > 01</code></td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>cosh</code></td></tr>
<tr><td><b>Definition</b></td><td>The hyperbolic cosine of the expression.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value</code></td></tr>
<tr><td><b>Example</b></td><td><code>.byte cosh(0.0)       // > 01</code></td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>deg</code></td></tr>
<tr><td><b>Definition</b></td><td>Degrees from radians.</td></tr>
<tr><td><b>Arguments</b></td><td><code>radian</code></td></tr>
<tr><td><b>Example</b></td><td><code>.byte deg(1.0)        // > 39</code></td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>dword</code></td></tr>
<tr><td><b>Definition</b></td><td>Converts the expression to an unsigned 32-bit integer.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value</code></td></tr>
<tr><td><b>Example</b></td><td><code>.dword dword(-1000000) // > c0 bd f0 ff</code></td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>exp</code></td></tr>
<tr><td><b>Definition</b></td><td>Exponential of <i>e</i>.</td></tr>
<tr><td><b>Arguments</b></td><td><code>power</code></td></tr>
<tr><td><b>Example</b></td><td><code>.dint exp(16.0)       // > 5e 97 87 00</code></td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>floor</code></td></tr>
<tr><td><b>Definition</b></td><td>Round down expression.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value</code></td></tr>
<tr><td><b>Example</b></td><td><code>.sbyte floor(-4.8)     // > fb</code></td></tr>
</table>
<table>
<table>
<tr><td><b>Name</b></td><td><code>format</code></td></tr>
<tr><td><b>Definition</b></td><td>Converts objects to a string in the format specified. The format string must adhere to Microsoft .Net standards. Please see <a href="https://docs.microsoft.com/en-us/dotnet/standard/base-types/standard-numeric-format-strings">the documentation on standard .Net format strings</a> for more information.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value</code></td></tr>
<tr><td><b>Example</b></td><td><code>.echo format("Program counter is ${0:x4}", *)</code></td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>frac</code></td></tr>
<tr><td><b>Definition</b></td><td>The fractional part.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value</code></td></tr>
<tr><td><b>Example</b></td><td><code>.byte frac(5.18)*100  // > 12</code></td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>hypot</code></td></tr>
<tr><td><b>Definition</b></td><td>Polar distance.</td></tr>
<tr><td><b>Arguments</b></td><td><code>pole1, pole2</code></td></tr>
<tr><td><b>Example</b></td><td><code>.byte hypot(4.0, 3.0) // > 05</code></td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>len</code></td></tr>
<tr><td><b>Definition</b></td><td>The length (number of elements) of the given symbol.</td></tr>
<tr><td><b>Arguments</b></td><td><code>symbol name</code></td></tr>
<tr><td><b>Example</b></td><td><code>mysym = [1,2]:.byte len(mysym) // > 02</code></td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>ln</code></td></tr>
<tr><td><b>Definition</b></td><td>Natural logarithm.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value</code></td></tr>
<tr><td><b>Example</b></td><td><code>.byte ln(2048.0)      // > 07</code></td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>log</code></td></tr>
<tr><td><b>Definition</b></td><td>Logarithm in base.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value</code></td></tr>
<tr><td><b>Example</b></td><td><code>.byte log(2048.0, 2)  // > 0b</code></td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>log10</code></td></tr>
<tr><td><b>Definition</b></td><td>Common logarithm.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value</code></td></tr>
<tr><td><b>Example</b></td><td><code>.byte log($7fffff)    // > 06</code></td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>long</code></td></tr>
<tr><td><b>Definition</b></td><td>Converts the expression to a 24-bit unsigned integer.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value</code></td></tr>
<tr><td><b>Example</b></td><td><code>.long long(-1000000)  // > c0 bd f0 </code></td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>peek</code></td></tr>
<tr><td><b>Definition</b></td><td>Lookup address. The address can only be in the range of assembled bytes.</td></tr>
<tr><td><b>Arguments</b></td><td><code>address</code></td></tr>
<tr><td><b>Example</b></td><td><code>.assert peek($c000) == $a2</code></td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>poke</code></td></tr>
<tr><td><b>Definition</b></td><td>Set address. The address can only be in the range of assembled bytes.</td></tr>
<tr><td><b>Arguments</b></td><td><code>address, value</code></td></tr>
<tr><td><b>Example</b></td><td><code>.invoke poke($c000,$a9)</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>pow</code></td></tr>
<tr><td><b>Definition</b></td><td>Exponentiation.</td></tr>
<tr><td><b>Arguments</b></td><td><code>base, power</code></td></tr>
<tr><td><b>Example</b></td><td><code>.lint pow(2,16)       // > 00 00 01</code></td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>rad</code></td></tr>
<tr><td><b>Definition</b></td><td>Radians from degrees.</td></tr>
<tr><td><b>Arguments</b></td><td><code>degree</code></td></tr>
<tr><td><b>Example</b></td><td><code>.word rad(79999.9)    // > 74 05</code></td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>random</code></td></tr>
<tr><td><b>Definition</b></td><td>Generate a random number within the specified range of numbers. Both arguments can be negative or positive, but the second argument must be greater than the first, and the difference between them can be no greater than the maximum value of a signed 32-bit integer. This is a .Net limitation.</td></tr>
<tr><td><b>Arguments</b></td><td><code>range1, range2</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
 .word random(251,255)   // generate a random # between
                         // 251 and 255.
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>round</code></td></tr>
<tr><td><b>Definition</b></td><td>Round number.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value</code></td></tr>
<tr><td><b>Example</b></td><td><code>.byte round(18.21) // > 12</code></td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>section</code></td></tr>
<tr><td><b>Definition</b></td><td>The starting address of a section.</td></tr>
<tr><td><b>Arguments</b></td><td><code>section</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
  .dsection "bss",$c000,$d000
  .addr section("bss") // > 00 c0
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>sgn</code></td></tr>
<tr><td><b>Definition</b></td><td>The sign of the expression, returned as -1 for negative, 1 for positive, and 0 for no sign.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
 .sbyte sgn(-8.0), sgn(14.0), sgn(0)
 // > ff 01 00
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>sin</code></td></tr>
<tr><td><b>Definition</b></td><td>The sine of the expression.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value</code></td></tr>
<tr><td><b>Example</b></td><td><code>.sbyte sin(1003.9) * 14 // > f2</code></td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>sinh</code></td></tr>
<tr><td><b>Definition</b></td><td>The hyperbolic sine of the expression.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value</code></td></tr>
<tr><td><b>Example</b></td><td><code>.byte sinh(0.0)        // > f2</code></td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>sizeof</code></td></tr>
<tr><td><b>Definition</b></td><td>The size, in bytes, of the expression.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value</code></td></tr>
<tr><td><b>Example</b></td><td><code>.byte sizeof(65490)    // > 02</code></td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>sqrt</code></td></tr>
<tr><td><b>Definition</b></td><td>The square root of the expression.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value</code></td></tr>
<tr><td><b>Example</b></td><td><code>.byte sqrt(65536) - 1  // > ff</code></td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>tan</code></td></tr>
<tr><td><b>Definition</b></td><td>The tangent the expression.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value</code></td></tr>
<tr><td><b>Example</b></td><td><code>.byte tan(444.0)*5.0   // > 08</code></td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>tanh</code></td></tr>
<tr><td><b>Definition</b></td><td>The hyperbolic tangent the expression.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value</code></td></tr>
<tr><td><b>Example</b></td><td><code>.byte tanh(0.0)        // > 00</code></td></tr>
</table>
<table>
<tr><td><b>Name</b></td><td><code>word</code></td></tr>
<tr><td><b>Definition</b></td><td>Converts the expression to a 16-bit unsigned integer.</td></tr>
<tr><td><b>Arguments</b></td><td><code>value</code></td></tr>
<tr><td><b>Example</b></td><td><code>.word byte(-$1000)  // > 00 f0</code></td></tr>
</table>

### Command-line options

6502.Net accepts several arguments, requiring at least one. If no option flag precedes the argument, it is considered an input file. Multiple input files can be assembled. If no output file is specified, source is assembled to `a.out` within the current working directory. Below are the available option flags and their parameters.

<table>
<tr><td><b>Option</b></td><td><code>-a</code></td></tr>
<tr><td><b>Alias</b></td><td><code>--no-assembly</code></td></tr>
<tr><td><b>Definition</b></td><td>Suppress assembled bytes from assembly listing.</td></tr>
<tr><td><b>Parameter</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>
6502.Net.exe myasm.asm -a -L mylist.asm
6502.Net.exe myasm.asm --no-assembly --list=mylist.asm
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Option</b></td><td><code>--allow-overflow</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Allow value overflow for Pseudo-Op assembly (e.g., <code>.byte</code> and <code>.word</code>).</td></tr>
<tr><td><b>Parameter</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>
	// in "myasm.asm"
	.byte -23
	// $ dotnet 6502.Net.dll myasm.asm --allow-overflow # will not error
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Option</b></td><td><code>-b</code></td></tr>
<tr><td><b>Alias</b></td><td><code>--enable-branch-always</code></td></tr>
<tr><td><b>Definition</b></td><td>Enables the branch-always pseudo-mnemonic <code>bra</code> for 6502 mode, which is interpreted as an alternative to <code>bvc</code>, but for technical reasons the effect is a branch always one for most cases.</td></tr>
<tr><td><b>Parameter</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>
6502.Net.exe myasm.asm -b
6502.Net.exe myasm.asm --enable-branch-always
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Option</b></td><td><code>-C</code></td></tr>
<tr><td><b>Alias</b></td><td><code>--case-sensitive</code></td></tr>
<tr><td><b>Definition</b></td><td>Set the assembly mode to case-sensitive. All tokens, including assembly mnemonics, directives, and symbols, are treated as case-sensitive. By default, 6502.Net is not case-sensitive.</td></tr>
<tr><td><b>Parameter</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>
6502.Net.exe mycsasm.asm -C
6502.Net.exe mycsasm.asm --case-sensitive
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Option</b></td><td><code>-c</code></td></tr>
<tr><td><b>Alias</b></td><td><code>--cpu</code></td></tr>
<tr><td><b>Definition</b></td><td>Direct the assembler to the given cpu target By default, 6502.Net targets only legal 6502 instructions. The following options are available:
<ul>
        <li><code>6502</code>        - Legal 6502 instructions only (default)</li>
        <li><code>6502i</code>       - Legal and illegal 6502 instructions</li>
        <li><code>65C02</code>       - Legal 6502 and 65C02 instructions</li>
        <li><code>65CS02</code>      - Legal 6502, 65C02 and W65C02 instructions</li>
        <li><code>R65C02</code>      - Legal 6502, 65C02 and RC6502 instructions</li>
        <li><code>W65C02</code>      - Legal 6502, 65C02, RC6502 and W65C02 instructions</li>
        <li><code>65CE02</code>      - Legal 6502, 65C02, RC6502 and 65CE02 instructions</li>
		<li><code>c64dtv2</code>	 - Legal 6502 and c64dtv2 instructions</li>
		<li><code>45GS02</code>		 - All the 65CE02 instructions, plus two new opcodes: EOM and MAP</li>
		<li><code>m65</code>		 - MEGA65 variant of the 45GS02 with support for long and quad modes</li>
		<li><code>HuC6280</code>     - Legal 6502, 65C02, RC6502 and Hudson C6280 instructions</li>
        <li><code>65816</code>       - Legal 6502, 65C02 and W65C816 instructions</li>
		<li><code>m6800</code>		 - Motorola 6800 instructions</li>
		<li><code>m6809</code>		 - Motorola 6809 instructions</li>
		<li><code>i8080</code>		 - Intel 8080 instructions</li>
        <li><code>z80</code>         - Z80 instructions</li>
</ul>
</td></tr>
<tr><td><b>Parameter</b></td><td><code>cpu</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
6502.Net.exe mysupernesgame.asm -C 65816
6502.Net.exe myspeccyproggy.asm --cpu=z80
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Option</b></td><td><code>--checksum</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Display MDA5 hash for output file after successful assembly.</td></tr>
<tr><td><b>Example</b></td><td>
<pre>6502.Net.exe myasm.asm --checksum</pre>
</td></tr>
</table>
<table>
<tr><td><b>Option</b></td><td><code>--config</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Set options from a configuration. See the <a href="#building-from-a-configuration-file">section below</a> on usage.</td></tr>
<tr><td><b>Parameter</b></td><td><code>config file</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>6502.Net.exe --config make.json</pre>
</td></tr>
</table>
<table>
<tr><td><b>Option</b></td><td><code>--createconfig</code></td></tr>
<tr><td><b>Alias</b></td><td><code>None</code></td></tr>
<tr><td><b>Definition</b></td><td>Create a config file. See the <a href="#building-from-a-configuration-file">section below</a> on config files. The following options are available:
<ul>
	<li><code>a[rgs]</code> - Create a config file from passed arguments</li>
	<li><code>f[ull]</code> - Create a config template with full options</li>
	<li><code>m[in]</code> - Create a config template with miminal options</li>
	<li><code>s[chema]</code> - Dump the config file schema</li>
</ul>
</td></tr>
<tr><td><b>Parameter</b></td><td><code>option</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
6502.Net.exe mycsasm.asm --createconfig=a
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Option</b></td><td><code>-D</code></td></tr>
<tr><td><b>Alias</b></td><td><code>--define</code></td></tr>
<tr><td><b>Definition</b></td><td>Assign a global label a value. Note that within the source the label cannot be redefined again. The value can be any expression 6502.Net can evaluate at assembly time. If no value is given the default value is 1.</td></tr>
<tr><td><b>Parameter</b></td><td><code>&lt;label&gt;=&lt;value&gt;</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>6502.Net.exe -D chrout=$ffd2 myasm.asm -o myoutput</pre>
</td></tr>
</table>
<table>
<tr><td><b>Option</b></td><td><code>-d</code></td></tr>
<tr><td><b>Alias</b></td><td><code>--no-disassembly</code></td></tr>
<tr><td><b>Definition</b></td><td>Suppress disassembly from assembly listing.</td></tr>
<tr><td><b>Parameter</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>
6502.Net.exe myasm.asm -d -L mylist.asm
6502.Net.exe myasm.asm --no-disassembly --list=mylist.asm
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Option</b></td><td><code>--dsections</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Define one or more sections.</td></tr>
<tr><td><b>Parameter</b></td><td><code>&lt;name&gt;,&lt;starts&gt;[,&lt;ends&gt;]</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>6502.Net.exe --dsections=zp,$02,$100 bss,$033c,$03ff myasm.asm -o myoutput</pre>
</td></tr>
</table>
<table>
<tr><td><b>Option</b></td><td><code>--echo-each-pass</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Tell the assembler to send output from the <code>.echo</code> directive on each pass. Default behavior for <code>.echo</code> is to output on first pass only.</td></tr>
<tr><td><b>Parameter</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>6502.Net.exe --echo-each-pass myasm.asm -o myoutput</pre>
</td></tr>
</table>
<table>
<tr><td><b>Option</b></td><td><code>-E</code></td></tr>
<tr><td><b>Alias</b></td><td><code>--error</code></td></tr>
<tr><td><b>Definition</b></td><td>Dump all errors to file.</td></tr>
<tr><td><b>Parameter</b></td><td><code>filename</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
6502.Net.exe myasm.asm buggy.a -E error.txt
6502.Net.exe myasm.asm buggy.a --error=error.txt
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Option</b></td><td>-f</td></tr>
<tr><td><b>Alias</b></td><td><code>--format</code></td></tr>
<tr><td><b>Definition</b></td><td>Specify the format of the binary output. Different options are available depending on the CPU being targeted, while some are available to either. The default is <code>cbm</code> for 6502 and flat for M680x and Z80 CPUs. The options:
    <ul>
        <li>65xx
            <ul>
                <li><code>apple2</code>    - Apple ][ binary with Apple DOS header</li>
                <li><code>atari-xex</code> - Atari 8-bit binary with XEX header</li>
				<li><code>cart</code> - Vice/CCS64-compatible cartridge image</li>
                <li><code>cbm</code>       - Commodore DOS binary with load address header (default)</li>
                <li><code>d64</code>       - Commodore emulator D64 disk image format</li>
				<li><code>t64</code>	   - Commodore emulator T64 tape image format</li>
            </ul>
        </li>
        <li>Z80
            <ul>
                <li><code>amsdos</code>  - Amstrad CPC DOS (disk)</li>
                <li><code>amstap</code>  - Amstrad CPC DOS (tape)</li>
                <li><code>msx</code> - MSX</li>
                <li><code>zx</code>       - ZX Spectrum</li>
            </ul>
        </li>
        <li>All
            <ul>
                <li><code>bytesource</code> - Output as lines of assembly <code>.byte</code> strings
				<li><code>flat</code>      - Flat binary with no header
				<li><code>hex</code> - Hex string output
				<li><code>srec</code> - Motorola S-record
                <li><code>srecmos</code> - <a href="http://srecord.sourceforge.net/man/man5/srec_mos_tech.html">MOS Technology formatted file</a>
            </ul>
        </li>
    </ul><b>NOTE:</b> This option is ignored if the <code>--patch</code> option is passed.
</td></tr>
<tr><td><b>Parameter</b></td><td><code>format</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
6502.Net.exe myasm.asm -f d64 -o mydisk.d64
6502.Net.exe myasm.asm --format=flat -o flat.bin
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Option</b></td><td><code>--help</code></td></tr>
<tr><td><b>Alias</b></td><td><code>-?</code>,<code>-h</code></td></tr>
<tr><td><b>Definition</b></td><td>Print all command-line options to console output.</td></tr>
<tr><td><b>Parameter</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>
6502.Net.exe --help
6502.Net.exe -h
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Option</b></td><td><code>-I</code></td></tr>
<tr><td><b>Alias</b></td><td><code>--include-path</code></td></tr>
<tr><td><b>Definition</b></td><td>Include path for processing input files.</td></tr>
<tr><td><b>Parameter</b></td><td><code>pathname</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
6502.Net.exe myasm.asm myasm.asm -I /project/game/src
6502.Net.exe myasm.asm myasm.asm --include-path=/project/game/src
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Option</b></td><td><code>--ignore-colons</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Ignore colons as new line delimitters in semi-colon commons. For backwards compatibility with previous versions of 6502.Net where semi-colon line comments ignored colons.</td></tr>
<tr><td><b>Parameter</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>6502.Net.exe myasm.asm --ignore-colons</pre>
</td></tr>
</table>
<table>
<tr><td><b>Option</b></td><td><code>-l</code></td></tr>
<tr><td><b>Alias</b></td><td><code>--labels</code></td></tr>
<tr><td><b>Definition</b></td><td>Dump all label definitions to listing.</td></tr>
<tr><td><b>Parameter</b></td><td><code>filename</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
6502.Net.exe myasm.asm -l labels.asm
6502.Net.exe myasm.asm --labels=labels.asm
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Option</b></td><td><code>-L</code></td></tr>
<tr><td><b>Alias</b></td><td><code>--list</code></td></tr>
<tr><td><b>Definition</b></td><td>Output the assembly listing to the specified file.</td></tr>
<tr><td><b>Parameter</b></td><td><code>filename</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
6502.Net.exe myasm.asm -L listing.asm
6502.Net.exe myasm.asm --list=listing.asm
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Option</b></td><td><code>-labels-addresses-only</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Dump only symbolic addresses to label listing.</td></tr>
<tr><td><b>Parameter</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>
6502.Net.exe myasm.asm -l labels.asm --labels-addresses-only
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Option</b></td><td><code>-long-addressing</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Enable 24-bit (long) addressing. By default the assembler supports only a 16-bit address space. This option allows the output to wrap the Program Counter without raising an overflow error.</td></tr>
<tr><td><b>Parameter</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>
6502.Net.exe mylargeprog.asm --long-addressing 
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Option</b></td><td><code>-n</code></td></tr>
<tr><td><b>Alias</b></td><td>--no-stats</td></tr>
<tr><td><b>Definition</b></td><td>Do not print assembly statistics, such as start address, end addresssed, bytes assembled.</td></tr>
<tr><td><b>Parameter</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>
6502.Net.exe myasm.asm -n
6502.Net.exe myasm.asm --no-stats
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Option</b></td><td><code>-o</code></td></tr>
<tr><td><b>Alias</b></td><td>--output</td></tr>
<tr><td><b>Definition</b></td><td>Output the assembly to the specified output file. A valid output filename is a required parameter.</td></tr>
<tr><td><b>Parameter</b></td><td><code>filename</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
6502.Net.exe myasm.asm -o myoutput
6502.Net.exe myasm.asm -output=myoutput
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Option</b></td><td><code>--output-section</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Output only the specified section to object file.</td></tr>
<tr><td><b>Parameter</b></td><td><code>section</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
6502.Net.exe myasm.asm --dsections=zp,$02,$100 text,$033c,$03ff --output-section=text
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Option</b></td><td><code>-p</code></td></tr>
<tr><td><b>Alias</b></td><td><code>--patch</code></td></tr>
<tr><td><b>Definition</b></td><td>Patch the existing output file with the object code at the given byte offset. The offset can be any valid expression. <b>NOTE</b>: The <code>--format</code> option and the <code>.format</code> directive are ignored when this option is passed.</td></tr>
<tr><td><b>Parameter</b></td><td><code>offset</code></td></tr>
<tr><td><b>Example</b></td><td>
<pre>
6502.Net.exe fixes.asm -o myoutput.bin -p 4096
6502.Net.exe fixes.asm --output=myoutput.bin --patch=BUGGY_CODE+$20
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Option</b></td><td><code>-q</code></td></tr>
<tr><td><b>Alias</b></td><td><code>--quiet</code></td></tr>
<tr><td><b>Definition</b></td><td>Assemble in quiet mode, with no messages sent to console output, including errors and warnings.</td></tr>
<tr><td><b>Parameter</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>
6502.Net.exe -q myasm.asm
6502.Net.exe --quiet myasm.asm
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Option</b></td><td><code>-r</code></td></tr>
<tr><td><b>Alias</b></td><td><code>--autosize-registers</code></td></tr>
<tr><td><b>Definition</b></td><td>Direct assembler to autosize the accumulator and index registers to 8- or 16-bit when assembling the <code>rep</code> and <code>sep</code> operations in <code>65816</code> mode.</td></tr>
<tr><td><b>Parameter</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>
6502.Net.exe -r myasm.asm --cpu=65816
6502.Net.exe --autosize-registers myasm.asm -cpu=65816
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Option</b></td><td><code>--reset-pc-on-bank</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Reset the Program Counter after each <code>.bank</code> directive.</td></tr>
<tr><td><b>Parameter</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>
6502.Net.exe mybankedprog.asm --reset-pc-on-bank
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Option</b></td><td><code>-s</code></td></tr>
<tr><td><b>Alias</b></td><td><code>--no-source</code></td></tr>
<tr><td><b>Definition</b></td><td>Do not list original source in the assembly listing.</td></tr>
<tr><td><b>Parameter</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>
6502.Net.exe myasm.asm -s -L mylist.asm
6502.Net.exe myasm.asm --no-source --list=mylist.asm
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Option</b></td><td><code>-t</code></td></tr>
<tr><td><b>Alias</b></td><td><code>--truncate-assembly</code></td></tr>
<tr><td><b>Definition</b></td><td>Truncate the listing of bytes in the assembly listing.</td></tr>
<tr><td><b>Parameter</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>
6502.Net.exe myasm.asm -t -L mylist.asm
6502.Net.exe myasm.asm --truncate-assembly --list=mylist.asm
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Option</b></td><td><code>-V</code></td></tr>
<tr><td><b>Alias</b></td><td><code>--version</code></td></tr>
<tr><td><b>Definition</b></td><td>Prints the current version of 6502.Net.</td></tr>
<tr><td><b>Parameter</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>
6502.Net.exe -V
6502.Net.exe --version
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Option</b></td><td><code>--verbose-asm</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Make the assembly listing verbose. If the verbose option is set then all non-assembled lines are included, such as blocks and comment blocks.</td></tr>
<tr><td><b>Parameter</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>6502.Net.exe myasm.asm --verbose-asm -L myverboselist.asm</pre>
</td></tr>
</table>
<table>
<tr><td><b>Option</b></td><td><code>-w</code></td></tr>
<tr><td><b>Alias</b></td><td><code>--no-warn</code></td></tr>
<tr><td><b>Definition</b></td><td>Suppress the display of all warnings.</td></tr>
<tr><td><b>Parameter</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>
6502.Net.exe -w myasm.asm
6502.Net.exe --no-warn myasm.asm
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Option</b></td><td><code>--Wcase-mismatch</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Warn on symbol case mismatch.</td></tr>
<tr><td><b>Parameter</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>
6502.Net.exe --Wcase-mismatch myasm.asm
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Option</b></td><td><code>--Werror</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Treat all warnings as errors.</td></tr>
<tr><td><b>Parameter</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>
6502.Net.exe --Werror myasm.asm
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Option</b></td><td><code>--Wleft</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Issue warnings about whitespaces before labels.</td></tr>
<tr><td><b>Parameter</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>
6502.Net.exe --Wleft myasm.asm
</pre>
</td></tr>
</table>
<table>
<tr><td><b>Option</b></td><td><code>--Wno-unused-sections</code></td></tr>
<tr><td><b>Alias</b></td><td>None</td></tr>
<tr><td><b>Definition</b></td><td>Suppress warnings about unused sections.</td></tr>
<tr><td><b>Parameter</b></td><td>None</td></tr>
<tr><td><b>Example</b></td><td>
<pre>
6502.Net.exe --Wno-unused-sections myasm.asm
</pre>
</td></tr>
</table>

### Building from a Configuration File

To simplify handling of build options, the `--config` option allows one to pre-configure the assembler so that options are set in a configuration file. The file format is a JSON string. A typical configuration might look like this:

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
You can also have 6502.Net generate a config file for you by passing the `--createconfig` option and specifying the template from the other command-line options:
```
6502.Net.exe mysource.s /lib/mylib.s --output=myoutput.bin --error=errors.txt --list=mylistfile.s --format=cbm --cpu=6502i --dsections=zp,$02,$100 text,$0801,$a000 --createconfig=a
```
will produce a file called "config.json" in the assembly output path with the following contents:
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
            "starts": "$02",
            "ends": "$100"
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
Pass `f` or `full` to the `--createconfig` option to generate a template with full config options.

### 6502 Illegal Mnemonics

When setting the `.cpu` directive to `"6502i"`, the various unpublished and so-called illegal instructions can be assembled. Since they are technically undocumented, mnemonics for illegal instructions vary among assemblers. 6502.Net closely follows those used by [VICE](http://vice-emu.sourceforge.net/), a popular Commodore 64 emulator. Illegal mnemonics, operations and opcodes are as follows:

<table>
<tr>
<td>
<table>
<tr><th>Mnemonic</th><th>Addressing Mode</th><th>Opcode</th></tr>
<tr><td>ANC</td><td>Immediate             </td><td>2B</td></tr>
<tr><td>ANE</td><td>Immediate             </td><td>8B</td></tr>
<tr><td>ARR</td><td>Immediate             </td><td>6B</td></tr>
<tr><td>ASR</td><td>Immediate             </td><td>4B</td></tr>
<tr><td>DCP</td><td>Indexed Indirect      </td><td>C3</td></tr>
<tr><td>DCP</td><td>Zero-Page             </td><td>C7</td></tr>
<tr><td>DCP</td><td>Absolute              </td><td>CF</td></tr>
<tr><td>DCP</td><td>Indirect Indexed      </td><td>D3</td></tr>
<tr><td>DCP</td><td>Zero-Page Indexed X   </td><td>D7</td></tr>
<tr><td>DCP</td><td>Absolute Indexed Y    </td><td>DB</td></tr>
<tr><td>DCP</td><td>Absolute Indexed X    </td><td>DF</td></tr>
<tr><td>DOP</td><td>Implied/Immediate     </td><td>80</td></tr>
<tr><td>ISB</td><td>Indexed Indirect      </td><td>E3</td></tr>
<tr><td>ISB</td><td>Zero-Page             </td><td>E7</td></tr>
<tr><td>ISB</td><td>Absolute              </td><td>EF</td></tr>
<tr><td>ISB</td><td>Indirect Indexed      </td><td>F3</td></tr>
<tr><td>ISB</td><td>Zero-Page Indexed X   </td><td>F7</td></tr>
<tr><td>ISB</td><td>Absolute Indexed Y    </td><td>FB</td></tr>
<tr><td>ISB</td><td>Absolute Indexed X    </td><td>FF</td></tr>
<tr><td>JAM*</td><td>Implied              </td><td>02</td></tr>
<tr><td>LAS</td><td>Absolute Indexed Y    </td><td>BB</td></tr>
<tr><td>LAX</td><td>Indexed Indirect      </td><td>A3</td></tr>
<tr><td>LAX</td><td>Zero-Page             </td><td>A7</td></tr>
<tr><td>LAX</td><td>Absolute              </td><td>AF</td></tr>
<tr><td>LAX</td><td>Indirect Indexed      </td><td>B3</td></tr>
<tr><td>LAX</td><td>Zero-Page Indexed X   </td><td>B7</td></tr>
<tr><td>LAX</td><td>Absolute Indexed Y    </td><td>BF</td></tr>  
<tr><td>RLA</td><td>Indexed Indirect      </td><td>23</td></tr>
<tr><td>RLA</td><td>Zero-Page             </td><td>27</td></tr>
<tr><td>RLA</td><td>Absolute              </td><td>2F</td></tr>
<tr><td>RLA</td><td>Indirect Indexed      </td><td>33</td></tr>
<tr><td>RLA</td><td>Zero-Page Indexed X   </td><td>37</td></tr>
<tr><td>RLA</td><td>Absolute Indexed Y    </td><td>3B</td></tr>
</table>
</td>
<td>
<table>
<tr><th>Mnemonic</th><th>Addressing Mode</th><th>Opcode</th></tr>
<tr><td>RLA</td><td>Absolute Indexed X    </td><td>3F</td></tr>
<tr><td>RRA</td><td>Indexed Indirect      </td><td>63</td></tr>
<tr><td>RRA</td><td>Zero-Page             </td><td>67</td></tr>
<tr><td>RRA</td><td>Absolute              </td><td>6F</td></tr>
<tr><td>RRA</td><td>Indirect Indexed      </td><td>73</td></tr>
<tr><td>RRA</td><td>Zero-Page Indexed X   </td><td>77</td></tr>
<tr><td>RRA</td><td>Absolute Indexed Y    </td><td>7B</td></tr>
<tr><td>RRA</td><td>Absolute Indexed X    </td><td>7F</td></tr>
<tr><td>SAX</td><td>Indexed Indirect      </td><td>83</td></tr>
<tr><td>SAX</td><td>Zero-Page             </td><td>87</td></tr>
<tr><td>SAX</td><td>Absolute              </td><td>8F</td></tr>
<tr><td>SAX</td><td>Zero-Page Indexed X   </td><td>97</td></tr>
<tr><td>SAX</td><td>Absolute Indexed Y    </td><td>9B</td></tr>
<tr><td>SHX</td><td>Absolute Indexed Y    </td><td>9E</td></tr>
<tr><td>SHY</td><td>Absolute Indexed X    </td><td>9C</td></tr>
<tr><td>SLO</td><td>Indexed Indirect      </td><td>03</td></tr>
<tr><td>SLO</td><td>Zero-Page             </td><td>07</td></tr>
<tr><td>SLO</td><td>Absolute              </td><td>0F</td></tr>
<tr><td>SLO</td><td>Indirect Indexed      </td><td>13</td></tr>
<tr><td>SLO</td><td>Zero-Page Indexed X   </td><td>17</td></tr>
<tr><td>SLO</td><td>Absolute Indexed Y    </td><td>1B</td></tr>
<tr><td>SLO</td><td>Absolute Indexed X    </td><td>1F</td></tr>
<tr><td>SRE</td><td>Indexed Indirect      </td><td>43</td></tr>
<tr><td>SRE</td><td>Zero-Page             </td><td>47</td></tr>
<tr><td>SRE</td><td>Absolute              </td><td>4F</td></tr>
<tr><td>SRE</td><td>Indirect Indexed      </td><td>53</td></tr>
<tr><td>SRE</td><td>Zero-Page Indexed X   </td><td>57</td></tr>
<tr><td>SRE</td><td>Absolute Indexed Y    </td><td>5B</td></tr>
<tr><td>SRE</td><td>Absolute Indexed X    </td><td>5F</td></tr>
<tr><td>STP*</td><td>Implied			  </td><td>12</td></tr>
<tr><td>TAS</td><td>Absolute Indexed Y    </td><td>9B</td></tr>
<tr><td>TOP</td><td>Immediate/Absolute    </td><td>0C</td></tr>
<tr><td>TOP</td><td>Absolute Indexed X    </td><td>1C</td></tr>
</table>
</td>
</tr>
</table>

*-`JAM` and `STP` are essentially the same command; they both halt the CPU.

### Reserved Words

All directives and mnemonics are reserved, and cannot be used for symbol names, such as variables or functions. In addition, the following are considered reserved if the assembler is in 6502 mode:

```
a,s,sp,x,y,z
```

In i8080 Mode, the following are reserved:

```
a,b,c,d,e,h,l,m,psw
```

In Z80 mode, the following are reserved:

```
a,af,b,bc,c,d,de,e,h,hl,i,ix,ixh,ixl,iy,iyh,iyl,l,m,nc,nz,p,e,po,r,sp,z
```

In M6809 mode, the following are reserved:

```
a,b,cc,d,dp,pc,s,u,x,y
```

In all modes, the following are reserved:

| Symbol      	 | Meaning                       |
| :------------- | :---------------------------- |
| `CURRENT_PASS` | The current pass of assembly  |
| `false`        | Literal false 		         |
| `true`         | Literal true			         |
| `MATH_E`		 | Constant _e_					 |
| `MATH_PI`		 | Constant π					 |
| `INT8_MAX`     | Signed 8-bit maximum value    |
| `INT8_MIN`     | Signed 8-bit minimum value    |
| `INT16_MAX`    | Signed 16-bit maximum value   |
| `INT16_MIN`    | Signed 16-bit minimum value   |
| `INT24_MAX`    | Signed 24-bit maximum value   |
| `INT24_MIN`    | Signed 24-bit minimum value   |
| `INT32_MAX`    | Signed 32-bit maximum value   |
| `INT32_MIN`    | Signed 24-bit minimum value   |
| `UINT8_MAX`    | Unsigned 8-bit maximum value  |
| `UINT8_MIN`    | Unsigned 8-bit minimum value  |
| `UINT16_MAX`   | Unsigned 16-bit maximum value |
| `UINT16_MIN`   | Unsigned 16-bit minimum value |
| `UINT24_MAX`   | Unsigned 24-bit maximum value |
| `UINT24_MIN`   | Unsigned 24-bit minimum value |
| `UINT32_MAX`   | Unsigned 32-bit maximum value |
| `UINT32_MiN`   | Unsigned 32-bit minimum value |

## Licensing and Legal

6502.Net, (c) 2017-2021 informedcitizenry <informedcitizenry@gmail.com>.

CommandLineParser, (c) 2005 - 2015 Giacomo Stelluti Scala & Contributors

Newtonsoft.Json, (c) 2007 James Newton-King

See LICENSE and LICENSE-3RD-PARTY for full license information. 