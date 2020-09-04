### **Register Transmutation**

Here I present two macros that do similar things in different ways. Simply, a register is multiplied by five using LEA, but in 64-bit mode address calculations default to 64-bit. Which results in a prefix byte if 32-bit registers are used. So, it's desireable to promote the 32-bit registers to 64-bit; as the high-dword is discarded.

The first one creates an alias for a register. The downside of this method is that aliases are needed for every register. Next, we have a more flexible approach - digging into the definitions within the assembler. This time we're creating a variable on every use.

```asm
define r64.edi rdi

macro mul5 reg
	if 1 metadataof reg relativeto x86.r32
		lea reg,[r64.reg*4+r64.reg]
	else
		lea reg,[reg*4+reg]
	end if
end macro
```

```asm
macro mul5 reg32
	local t0
	if ~ 1 metadataof reg32 relativeto x86.r32
		err "mul5: expecting a 32-bit register"
	end if

	element t0 : x86.r64 + ((1 metadataof reg32) scale 0)
	lea reg32,[t0*4+t0]
end macro
```
In amd64 code, there are a lot of opportunities to reduce code size with register selection. Using a register scheme can simplify creating macros that work in more varied situations without a great deal of syntactical overhead.
```asm
iterate <reg,rlow>, ax,al, cx,cl, dx,dl, bx,bl, sp,spl, bp,bpl, si,sil, di,dil
define reg32.r#reg? e#reg
define reg16low.r#reg? reg
define reg8low.r#reg? rlow
end iterate
repeat 8, i:8
define reg32.r#i? r#i#d
define reg16low.r#i? r#i#w
define reg8low.r#i? r#i#b
end repeat
```
The above naming of aliases is very deliberate. In the case of dwords, the full 64-bits are always used. Yet, other sizes preserve the most significant bits. Hopefully, the 'low' emphasis reduces errors in use.