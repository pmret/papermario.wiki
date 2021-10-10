This page lists patterns and problems that frequently show up when decomping, and how to go about matching them.

## Target puts `nop` in delay slot instead of using it

```mips
      TARGET                       CURRENT
lui    a0, %hi(foo)          lui    a0, %hi(foo)
addiu  a0, %lo(foo)
jal    bar                   jal    bar
nop                          addiu  a0, %lo(foo)
```

This usually means `foo` is a `.data` or `.rodata` symbol of this file, rather than `extern`ed elsewhere. (TODO: could it be the other way around? alex has forgotten)

## MULT_HI

This
```c
f32 x;
MULT_HI(x, constant) >> shift
```
should be rewritten as
```c
f32 x;
x / y
```

This issue lists the constants/shifts:
https://github.com/NationalSecurityAgency/ghidra/issues/668

e.g.
`MULT_HI(x, 0x51EB851F)` >> 5 is `x / 10`