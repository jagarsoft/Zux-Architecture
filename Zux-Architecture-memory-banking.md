# Design Decision: Memory Banking Model

## Problem Statement

**Z80 has 16-bit address bus:** Can only directly address 64 KB at a time.

**Minix expects larger memory:** Multiple processes, file system, heap, stack — typically requires hundreds of KB.

**Required:** Mechanism to allow many processes to coexist, each with ~64 KB memory space, isolated from each other.

---

## Options Considered

### Option 1: Paging (Virtual Memory)

**How:** CPU generates virtual addresses → MMU translates to physical via page tables → context switch swaps page tables

**Pros:**
- Standard approach (x86, ARM, etc.)
- Fine-grained memory protection
- Flexible memory layout per process

**Cons:**
- Requires TLB (Translation Lookaside Buffer) hardware
- Z80 has none; would need to simulate in software
- Expensive: every memory access requires page table lookup
- Minix already has paging code for i8088; we'd replicate it

**Verdict:** ❌ Too expensive on Z80 (every memory access slowed down)

---

### Option 2: Segmentation (i8088 Style)

**How:** CPU has segment register (SS, DS, CS, ES) + offset registers. Effective address = (segment << 4) + offset.

**i8088:** 4 segment registers, 4-bit shift, 20-bit physical address space (1 MB)

**Z80 adaptation:** 2 segment registers (textBank, dataBank), 16-bit "shift" (multiply by 64K), 32-bit physical address space (up to 2^32 bytes with 16-bit bank numbers)

**Pros:**
- Minimal hardware: two 16-bit registers (textBank, dataBank)
- Fast: no per-access overhead (bank is fixed during execution)
- Standard concept from i8088 era (Minix already knows segmentation)
- Simple to implement in emulator

**Cons:**
- Code and data must be page-aligned to bank boundaries
- No fine-grained protection within a bank
- Limited isolation (all 64 KB in a bank is accessible)

**Verdict:** ✅ **Chosen.** Fits Z80 constraints; Minix understands segmentation.

---

### Option 3: Hybrid Paging Within Each Bank

**How:** Keep segmentation, but use software paging within each 64 KB bank

**Pros:**
- More fine-grained than pure segmentation
- Each process gets 64 KB but can swap sub-pages

**Cons:**
- Still requires software MMU per memory access
- More complex implementation
- Minix paging code expects i8088 MMU hardware

**Verdict:** ❌ Too complex for marginal benefit

---

## Decision: Segmentation via Bank Registers

Each process lives in one 64K bank. Banking is controlled by two registers:
- **textBank:** Selects which bank CPU fetches instructions from
- **dataBank:** Selects which bank CPU reads/writes data from

### Bank Number Space

- **16-bit bank number:** 0 to 65,535
- **Bank size:** 64 KB (0x10000 bytes)
- **Max physical memory:** 2^32 bytes (4 GB) if host allows
- **Current allocation:** 16 banks (0-15) → 1 MB total for Zux

### Bank Assignment

```
Bank 0:   Kernel + MM (combined, 64 KB)
Bank 1:   FS (File System) + Init (Init process) (combined, 64 KB)
Bank 2:   RAM disk (root device, 64 KB)
Bank 3+:  User processes
```

Each process in its own bank, isolated from others.

### Bank Switching

Banking is NOT controlled by a privileged instruction (Z80 has none). Instead:
- Zux uses OUT instruction to communicate bank changes to emulator
- Emulator (Java) updates textBank and dataBank registers
- Next instruction fetch/data access uses new bank

**Why?** Z80 has no privileged mode. OUT is a user-space instruction. The hypervisor (emulator) trusts the kernel to set correct banks.

---

## Comparison with i8088 Segmentation

### i8088
```
Registers: CS, DS, ES, SS (4 segment registers but Minix only uses 2:CS & DS=ES=SS)
Effective address: (segment_value << 4) + offset
Physical space: 20-bit (1 MB)
Example: CS=0x1000, IP=0x0100 → physical address = (0x1000 << 4) + 0x0100 = 0x10100
```

### Z80 (Zux Model)
```
Registers: textBank, dataBank (2 registers, one for code, one for data)
Effective address: (bank_value * 0x10000) + offset
Physical space: 32-bit (4 GB, if system allows)
Example: textBank=1, PC=0x0100 → physical address = (1 * 0x10000) + 0x0100 = 0x10100
```

**Key difference:** i8088 has 4 segments; Z80 has 2 (code & data). But the principle is identical.

---

## Implementation: Computer.java (simplificated sample)

```java
public class Computer {
    HashMap<Integer, Memory> banks = new HashMap<>();
    
    int textBank = 0;   // Current code bank
    int dataBank = 0;   // Current data bank
    boolean bankingOn = false;  // Detected on first addMemory()
    int sizeMask;       // Computed from module size
    
    public byte peekText(int addr) {
        addr = addr & 0x0000FFFF;
        final int key = (!bankingOn) ? addr & sizeMask : textBank;
        if( banks.containsKey(key) ) {
            return banks.get(key).peek(addr - (addr & sizeMask));
        }
        return (byte) 0xFF;  // Pull-up
    }
    
    public byte peekData(int addr) {
        addr = addr & 0x0000FFFF;
        final int key = (!bankingOn) ? addr & sizeMask : dataBank;
        if( banks.containsKey(key) ) {
            return banks.get(key).peek(addr - (addr & sizeMask));
        }
        return (byte) 0xFF;  // Pull-up
    }
}
```

**Automatic detection:**
```java
void addMemory(int base, Memory memory) {
    int s = memory.getSize();
    
    int key;
    if ( s != 0x1_0000 ) {
        // Module < 64K: address decoding (Spectrum mode)
        key = base2keyData(base);
    } else {
        // Module == 64K: bank register (Zux mode)
        key = base;
        bankingOn = true;
    }
    
    banks.put(key, memory);
}
```

**When bankingOn=false (Spectrum):**
- peekText(addr) uses `addr & sizeMask` to select module
- peekData(addr) uses `addr & sizeMask` to select module
- textBank and dataBank ignored

**When bankingOn=true (Zux):**
- peekText(addr) uses textBank to select bank
- peekData(addr) uses dataBank to select bank
- Memory size **must** be 64K

---

## Process Layout Within a Bank

Each 64K bank contains:

```
Code (program instructions):         (e.g. 0x0000 - 0x07FF)
Initialized data (global variables): (e.g. 0x0800 - 0x3FFF)
BSS (uninitialized data, heap):      (e.g. 0x4000 - 0xF000)
Stack (grows downward):              (e.g. 0xF000 - 0xFFFF)
```

**Constraints:**
- Code and data must not overlap (checked by linker)
- Stack grows downward; heap grows upward; they must not collide (checked at runtime)
- Context switch saves stack pointer → cannot access stack from other bank

---

## Isolation: What Banks Cannot Do

Each bank is isolated:
- Process in bank 3 **cannot** directly access bank 4's memory
- If process needs another's data, kernel must mediate (PHYS_COPY syscall)
- The kernel also cannot access just any bank. It needs the emulator's mediation.

**Protection:** Not cryptographic; just isolation via bank switching. Rogue kernel can, potentially, access any bank, but kernel is trusted.

---

## Context Switch: Bank Activation

When switching from process A (bank 3) to process B (bank 4):

```
1. Kernel (bank 0, data 0) saves process A's state in proc[A]
2. Kernel writes OUT SET_BOTH_BANKS_CMD/DAT with (text=4, data=4)
3. Kernel executes RETI
4. Emulator: activates textBank=4, dataBank=4
5. Z80: pop return address from bank 4's stack
6. Process B (bank 4) resumes
```

**Atomic:** Banking change and stack pop happen together. Stack pointer is already in the right bank.

---

## Limitations & Open Questions

### Limitation: No Sub-Bank Paging

If a process needs > 64K memory:
- No. It's a physical limitation that emulator honors
- Minix doesn't do this; neither will Zux
- At most, you can compile the process with I+D separated

**Consequence:** Processes are limited to 64 KB per bank. For user processes, this is acceptable. For kernel, kernel+MM fit in bank 0 with room to spare.

### Open: Multi-Bank Syscalls

What if syscall needs to copy memory between two user process banks?

**Current approach:** This is a every day uses case, e.g. message passing, buffer reading/writing, ...
1. User's code uses sys_call to MM/FS than package messages to Kernel
2. Kernel call to phys_copy routine to move data
3. phys_copy send OUTs to inform hypervisor
4. Hypervisor moves data direct bak-to-bank


### Open: Separate I+D Segments

Currently, code and data share the same bank. Zux could support (maximalist):
- textBank = bank 0 (kernel code)
- dataBank = bank 1 (kernel data)
- textBank = bank 2 (MM code)
- dataBank = bank 3 (MM data)
- textBank = bank 4 (FS code)
- dataBank = bank 5 (FS data)
- textBank = bank 6 (Init code)
- dataBank = bank 7 (Init data)
- dataBank = bank 8 (RAM device)
- bank 9+ User processes (64 KB each)

**Requires:**
- Z88DK linker support (separate segments)
- Careful memory layout
- More bookkeeping in kernel

**Status:** Not yet implemented. Possible future enhancement.

---

## Why This Works For Zux

Zux is a MINIX port. Minix's design already assumes segmentation:
- Kernel, MM, FS, Init are separate "processes" in Minix jargon (actually more like services)
- Each has a base address, limit, and protection bits
- Minix process control block (proc[]) tracks these

**Key insight:** We map Minix's "base address" to "bank number". The rest of Minix's logic works unchanged.

```c
// In Minix kernel
struct proc {
  int p_reg[NR_REGS];   /* process' registers */
  int *p_sp;            /* stack pointer */
  struct pc_psw p_pcpsw;/* pc and psw as pushed by interrupt */
  int p_flags;          /* P_SLOT_FREE, SENDING, RECEIVING, etc. */
  struct mem_map p_map[NR_SEGS];/* memory map */
  int *p_splimit;       /* lowest legal stack value */
  int p_pid;            /* process id passed in from MM */
  ...
  }
  
struct mem_map {
  vir_clicks mem_vir;   /* virtual address */
  phys_clicks mem_phys; /* physical address */
  vir_clicks mem_len;   /* length */
};

#define NR_SEGS    3    /* # segments per process */
#define T          0    /* proc[i].mem_map[T] is for text */
#define D          1    /* proc[i].mem_map[D] is for data */
#define S          2    /* proc[i].mem_map[S] is for stack */
```

When we set `p_map[T].mem_phys = bank_number`, Zux's memory allocation logic just works.

---

## Validation

- **Manual traces:** Verify bank switching happens at correct times (RST 20h, RETI)
- **Binary loading:** Zux kernel reads bank numbers from sizes[] array and assigns to proc[]
- **Execution traces:** Observe peekText()/peekData() calls use correct banks during context switch

**Test:** (TODO) Automated test that:
1. Loads Zux binary with 4 processes
2. Runs kernel scheduler
3. Verifies each process's memory is isolated
4. Verifies bank switches happen at context transitions

---

**Last Updated:** 2026-06-19  
**Related:** Z80Emulator-spec.md, context-switch-protocol.md, Zux-spec.md
