How to distinguish between older 80486 and lower processors by checking for known behaviours. Those behaviours must be correctly emulated in order to create a functional emulator.

Methods and descriptions taken from a document titled "Processor Identification" by Chris Dragan & Chili, except the SGDT method, which was descovered by me debugging IBMulator.

### EFLAGS Register
On old pre-286 CPUs, bits 12 through 15 of the FLAGS register are always set, so we can  check for this type of processor, in opposition to newer ones, by attempting to clear those bits:
```asm
	pushf
	pop	ax
	and	ax, 0fffh	; clear bits 12-15
	push	ax
	popf
	pushf
	pop	ax
	and	ax, 0f000h
	cmp	ax, 0f000h	; check if bits 12-15 are set
	je	_is_an_older_cpu
	jne	_is_a_286_or_higher
```
Once we know that we are at least on a 286 processor,  we can then check to see if we're on a 32-bit processor (386 or higher)  or on an actual 286. For this purpose we know that bits 12-15 of the FLAGS register are always clear on a 286 processor in real mode:
```asm
	pushf
	pop	ax
	or	ax, 0f000h	; set bits 12-15
	push	ax
	popf
	pushf
	pop	ax
	and	ax, 0f000h	; check if bits 12-15 are clear
	jz	_is_a_286
	jnz	_is_a_386_or_higher
```
If instead, the processor is running in  protected mode these bits are used for the IOPL (bits 12-13) and NT (bit 14) flags. Note that bits 12-14 hold the last value loaded  into them on 32-bit processors  in real mode.  Also remember that there is no virtual-8086 mode on 16-bit processors.

In order to find out if the processor is in real or protected mode we must test if the	Protection Enable  flag  (bit 0 of CR0)  is set,  if so  then we're  in protected mode:
```asm
	smsw	ax
	and	ax, 0001h	; check if bit 0 (PE) is clear
	jz	_real_mode
	jnz	_protected_mode
```
To find out  if it is a 486 or a  newer processor we'll try  to set the AC flag (bit 18),  since it  is always	clear on a  386 processor  (also NexGen Nx586), unlike newer ones that allow it to be toggled:
```asm
	pushfd
	pop	eax
	mov	ebx,eax
	xor	eax,40000h	; toggle bit 18
	push	eax
	popfd
	pushfd
	pop	eax
	xor	eax,ebx 	; check if bit 18 changed
	jz	_is_a_386
	jnz	_is_a_486_or_higher
```
And finally to	check if we're in an  old 486 or in a  new 486 and other  newer processors  (i.e. Pentium),  we'll try to toggle  the ID flag (bit 21)  which indicates the presence of a processor that supports the CPUID instruction.