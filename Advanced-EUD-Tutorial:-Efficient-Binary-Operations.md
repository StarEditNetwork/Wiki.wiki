## In-Place Memory Operations

Assume `ADDRESS` is the memory address to modify, and `VALUE` is the value you are trying to apply with the operation.

You can also tweak these masks if you don't want to affect all 32 bits.

### Negation
Calculates `a = -a`. Same as [Bitwise NOT](#bitwise-not) but with a +1.

|Actions|
|:-|
|Masked MemoryAddr(ADDRESS, Add, 0xffffffff, 0xaaaaaaaa);|
|Masked MemoryAddr(ADDRESS, Add, 0xffffffff, 0x55555555);|
|Masked MemoryAddr(ADDRESS, Add, 1, 0xffffffff, 0xffffffff);|

### Bitwise NOT
Calculates `a = ~a`. Costs only two actions to perform a bitwise NOT in-place.

|Actions|
|:-|
|Masked MemoryAddr(ADDRESS, Add, 0xffffffff, 0xaaaaaaaa);|
|Masked MemoryAddr(ADDRESS, Add, 0xffffffff, 0x55555555);|


### Bitwise AND

Bitwise negate `VALUE` and use it in the mask field as `NOT_VALUE = ~VALUE`. This method erases bits that don't match VALUE.

|Actions|
|:-|
|Masked MemoryAddr(ADDRESS, Set To, 0, NOT_VALUE);|

### Bitwise OR
This sets the bits to 1 for each 1 bit in `VALUE`.

|Actions|
|:-|
|Masked MemoryAddr(ADDRESS, Set To, 0xffffffff, VALUE);|


### Bitwise XOR
This is the same as [Bitwise NOT](#bitwise-not), but with a value.

|Actions|
|:-|
|Masked MemoryAddr(ADDRESS, Add, VALUE, 0xaaaaaaaa);|
|Masked MemoryAddr(ADDRESS, Add, VALUE, 0x55555555);|


### Bitwise Shift Right
This uses the subtraction property where if the result is less than 0, only 0 gets written. As well as carry mechanics. i.e. If you subtract binary b0111 from b1000 you end up with b0001 (shifting the 1 right by 3), however with Starcraft logic if you subtract binary b0111 from b0000 you just end up with 0. This algorithm starts by setting the rightmost part to 0 (the number of bits to shift), and then performs repeated subtraction using the mask mechanics from right to left, shifting every bit by the amount we want to shift by. The larger the shift, the fewer actions are needed.

#### By 1
|Actions|
|:-|
|Masked MemoryAddr(ADDRESS, Set To, 0, 0x1);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x1, 0x3);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x2, 0x6);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x4, 0xc);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x8, 0x18);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x10, 0x30);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x20, 0x60);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x40, 0xc0);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x80, 0x180);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x100, 0x300);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x200, 0x600);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x400, 0xc00);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x800, 0x1800);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x1000, 0x3000);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x2000, 0x6000);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x4000, 0xc000);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x8000, 0x18000);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x10000, 0x30000);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x20000, 0x60000);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x40000, 0xc0000);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x80000, 0x180000);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x100000, 0x300000);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x200000, 0x600000);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x400000, 0xc00000);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x800000, 0x1800000);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x1000000, 0x3000000);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x2000000, 0x6000000);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x4000000, 0xc000000);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x8000000, 0x18000000);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x10000000, 0x30000000);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x20000000, 0x60000000);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x40000000, 0xc0000000);|

#### By 16
|Actions|
|:-|
|Masked MemoryAddr(ADDRESS, Set To, 0, 0xFFFF);|
|Masked MemoryAddr(ADDRESS, Subtract, 0xFFFF, 0x1FFFF);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x1FFFE, 0x3FFFE);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x3FFFC, 0x7FFFC);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x7FFF8, 0xFFFF8);|
|Masked MemoryAddr(ADDRESS, Subtract, 0xFFFF0, 0x1FFFF0);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x1FFFE0, 0x3FFFE0);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x3FFFC0, 0x7FFFC0);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x7FFF80, 0xFFFF80);|
|Masked MemoryAddr(ADDRESS, Subtract, 0xFFFF00, 0x1FFFF00);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x1FFFE00, 0x3FFFE00);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x3FFFC00, 0x7FFFC00);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x7FFF800, 0xFFFF800);|
|Masked MemoryAddr(ADDRESS, Subtract, 0xFFFF000, 0x1FFFF000);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x1FFFE000, 0x3FFFE000);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x3FFFC000, 0x7FFFC000);|
|Masked MemoryAddr(ADDRESS, Subtract, 0x7FFF8000, 0xFFFF8000);|


### Bitwise Shift Left
This works very similar to [Bitwise Shift Right](bitwise-shift-right), however we use addition and work from left to right. We also need to overwrite bits with zero each round, because there is no property to abuse with addition like there is with subtraction when the shifted bit happens to be 0.

#### By 16
|Actions|
|:-|
|Masked MemoryAddr(ADDRESS, Set To, 0, 0xFFFF0000);|
|Masked MemoryAddr(ADDRESS, Add, 0x7FFF8000, 0xFFFF8000);|
|Masked MemoryAddr(ADDRESS, Set To, 0, 0x7FFF8000);|
|Masked MemoryAddr(ADDRESS, Add, 0x3FFFC000, 0x7FFFC000);|
|Masked MemoryAddr(ADDRESS, Set To, 0, 0x3FFFC000);|
|Masked MemoryAddr(ADDRESS, Add, 0x1FFFE000, 0x3FFFE000);|
|Masked MemoryAddr(ADDRESS, Set To, 0, 0x1FFFE000);|
|Masked MemoryAddr(ADDRESS, Add, 0xFFFF000, 0x1FFFF000);|
|Masked MemoryAddr(ADDRESS, Set To, 0, 0xFFFF000);|
|Masked MemoryAddr(ADDRESS, Add, 0x7FFF800, 0xFFFF800);|
|Masked MemoryAddr(ADDRESS, Set To, 0, 0x7FFF800);|
|Masked MemoryAddr(ADDRESS, Add, 0x3FFFC00, 0x7FFFC00);|
|Masked MemoryAddr(ADDRESS, Set To, 0, 0x3FFFC00);|
|Masked MemoryAddr(ADDRESS, Add, 0x1FFFE00, 0x3FFFE00);|
|Masked MemoryAddr(ADDRESS, Set To, 0, 0x1FFFE00);|
|Masked MemoryAddr(ADDRESS, Add, 0xFFFF00, 0x1FFFF00);|
|Masked MemoryAddr(ADDRESS, Set To, 0, 0xFFFF00);|
|Masked MemoryAddr(ADDRESS, Add, 0x7FFF80, 0xFFFF80);|
|Masked MemoryAddr(ADDRESS, Set To, 0, 0x7FFF80);|
|Masked MemoryAddr(ADDRESS, Add, 0x3FFFC0, 0x7FFFC0);|
|Masked MemoryAddr(ADDRESS, Set To, 0, 0x3FFFC0);|
|Masked MemoryAddr(ADDRESS, Add, 0x1FFFE0, 0x3FFFE0);|
|Masked MemoryAddr(ADDRESS, Set To, 0, 0x1FFFE0);|
|Masked MemoryAddr(ADDRESS, Add, 0xFFFF0, 0x1FFFF0);|
|Masked MemoryAddr(ADDRESS, Set To, 0, 0xFFFF0);|
|Masked MemoryAddr(ADDRESS, Add, 0x7FFF8, 0xFFFF8);|
|Masked MemoryAddr(ADDRESS, Set To, 0, 0x7FFF8);|
|Masked MemoryAddr(ADDRESS, Add, 0x3FFFC, 0x7FFFC);|
|Masked MemoryAddr(ADDRESS, Set To, 0, 0x3FFFC);|
|Masked MemoryAddr(ADDRESS, Add, 0x1FFFE, 0x3FFFE);|
|Masked MemoryAddr(ADDRESS, Set To, 0, 0x1FFFE);|
|Masked MemoryAddr(ADDRESS, Add, 0xFFFF, 0x1FFFF);|
|Masked MemoryAddr(ADDRESS, Set To, 0, 0xFFFF);|


## See Also
- [llvm-bw: Instruction Implementation](https://github.com/heinermann/llvm-bw/wiki/Instruction-Implementation)

