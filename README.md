# npt-handler-hvci

145-byte NPF trampoline patched into Hyper-V's VMEXIT handler while HVCI is active.

HyperDbg, SimpleSvmHook, DdiMon, gbhv, they all load their own hypervisor. This one runs inside Microsoft's.

hvax64.exe has ~380 bytes of CC padding between functions. Patch one rel32 on the exit dispatcher CALL and you're in. The trampoline swaps nCR3 in the VMCB and jumps back. Hyper-V doesn't know.

```
read  VMCB+0xB0
cmp   ORIG
je    .clone
mov   VMCB+0xB0, ORIG
jmp   .out
.clone:
mov   VMCB+0xB0, CLONE
.out:
btr   VMCB+0x108, 4
jmp   original_handler
```

Don't hook hot pages. The 2MB→4KB PDE split kills TLB coverage for 512 neighbors and you'll clock watchdog if any of them are busy. The trampoline itself is 25 cycles. The TLB damage from splitting the wrong PDE is what actually crashes you.

Zen 5, Win10 22H2, Hyper-V.
