# 6502.Net, A .Net-Based Cross-Assembler for Several 8-Bit Microprocessors.

Version 3.2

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

### **`.stringify`**

*Operands: `expression`* | **`?`** { **`,`**  *`expression`* | **`?`** }

Output expressions into assembly in its stringified form. If the expression is a numeric or boolean value, the data is represented as ASCII characters. Multiple arguments can be passed, with a null only inserted at the end of the argument list. If the expression is a string, the output bytes are per the active encoding, in byte order according to CPU endianness. 

Wildcard **`?`** s represent uninitialized data, one byte in size.

```
    .stringify "hello, world!" // > 68 65 6c 6c 6f 2c 20 77
                               // > 6f 72 6c 64 21 00
    .stringify $ffd2           // > 36 35 34 39 30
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

### **`concat(`** *`expression`* **`,`** *`expression`* **`)`**

Concatentate the contents of the expression arrays or strings. 

```
    .let odds = [1,3,5]
    .let evens [2,4,6]
    .let all = concat(odds, evens) // all = [1,3,5,2,4,6]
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

### **`filter(`** *`expression`* **`,`** *`predicate`* **`)`**

Copy the array or string expression and filter down to those elements that cause the predicate to return true. The predicate is a user-provided [function expression](https://github.com/informedcitizenry/6502.Net/wiki#function-expressions).

```
    .let str = "HELLO"
    .let no_ls = filter(str, (chr) => chr != 'L') // no_ls = "HEO"
```

### **`floor(`** *`value`* **`)`**

Round down.

```
    floor(1.9) // 1
```

### **`format(`** *`format`* [ **`,`** *`expression`* { **`,`** *`expression`* } ] **`)`**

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

### **`map(`** *`array`* **`,`** *`transform`* **`)`**

Creates a copy of the array whose elements are results of the transform, a user-provided [function expression](https://github.com/informedcitizenry/6502.Net/wiki#function-expressions).

```
    .let bits = [0,1,2,3,4,5,6,7]
    .let pots = map(bits, (num) => 2 ^^ num) // pots = [1,2,4,8,16,32,64,128]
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

### **`reduce(`** *`array`* **`,`** *`function`* **`)`**

Reduce the content of the array parameter to a value as determined by the [function expression](https://github.com/informedcitizenry/6502.Net/wiki#function-expressions) parameter. 

```
    .let arr = [1,2,3,4]
    .let sum = reduce(arr, (num1, num2) => num1 + num2) // sum = 10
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

### **`sort(`** *`expression`* **`)`**

Sort the expression by its elements in ascending order.

```
    .let nums = [5,1,9,16,3]
    .let sorted = sort(nums) // sorted = [1,3,5,9,16]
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