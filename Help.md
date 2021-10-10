## Target puts `nop` in delay slot instead of using it

```mips
      TARGET                       CURRENT
lui    a0, %hi(foo)          lui    a0, %hi(foo)
addiu  a0, %lo(foo)
jal    bar                   jal    bar
nop                          addiu  a0, %lo(foo)
```

This usually means `foo` is a `.data` or `.rodata` symbol of this file, rather than `extern`ed elsewhere. (TODO: could it be the other way around? alex has forgotten)

## mips_to_c outputs MULT_HI()

This issue lists the constants and the division they actually are:
https://github.com/NationalSecurityAgency/ghidra/issues/668