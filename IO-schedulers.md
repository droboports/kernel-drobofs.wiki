## Preparation

Before compiling the Deadline and CFQ modules, we have to move a header file out of the way:

```
mv include/asm-arm/div64.h include/asm-arm/div64.h.orig
cp include/asm-generic/div64.h include/asm-arm/div64.h
```

We have to do this because the original version hardcodes a short-call (in assembler: `BL`) to a kernel function (symbol `__do_div64`). If compiled with the original include, the CFQ module will produce this error message:

`cfq_iosched: relocation out of range, section 92 reloc 0 sym '__do_div64'`

The "wrong" call type can be easily spotted using an ARM version of objdump. If compiled with the original include, we observe this:

```
$ ./objdump -r cfq-iosched.ko | grep div
0000023c R_ARM_CALL        __do_div64
```

The generic version shows this instead:

```
$ ./objdump -r cfq-iosched.ko | grep div
000004bc R_ARM_ABS32       __div64_32
```

The error message stems from the fact that an `R_ARM_CALL` can't be relocated far enough to allow the module to be loaded. By using the generic version of `div64.h` which is implemented in pure C, the method call becomes an `R_ARM_ABS32`, which can be relocated far enough by the kernel module loader.

## Menuconfig

```
Block layer  --->
  IO Schedulers  --->
    <M> Deadline I/O scheduler
    <M> CFQ I/O scheduler     
```

## Files

* block/cfq-iosched.ko
* block/deadline-iosched.ko
