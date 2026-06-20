# Design Decision: Context Switch Protocol

## Problem Statement

**Challenge:** Z80 RETI instruction only pops 16-bit return address. How does the kernel select which process runs next?

**Answer:** Via banking. But banking must be coordinated with the return address pop, so instruction and memory access use the same bank.

---

## The i8088 Problem (and Solution)

### i8088 IRET
```asm
IRET        ; Pop IP (16-bit), CS (16-bit), Flags (16-bit)
            ; Return address = (CS << 4) + IP
            ; Segment selected automatically during pop
```

The segment (CS) is popped from stack. Return address assembly is atomic.

### Z80 RETI
```asm
RETI        ; Pop return address (16-bit only)
            ; No segment register; where is it?
```

Z80 RETI only pops 16 bits. The question is: **Which bank is the return address in?**

---

## Requirements

1. **Kernel must control which process runs next**
   - Process A is running, OUT instructions communicate "next process is B"
   - RETI should return to B, not A

2. **Return address must be in B's bank**
   - A's stack is in bank A
   - B's stack is in bank B
   - RETI pops from B's bank, not A's

3. **Context must be saved safely**
   - While kernel (bank 0) is executing, must access both A's and B's data
   - Must switch banks at right moments

---

## Solution: Two-Step Context Switch with RST 20h

### Step 1: Trap Entry (RST 20h)

User process announces kernel's bank **before** trap:

```asm
; User process (bank A)
; Announce next bank
ld      bc, SET_TEXT_BANK_CMD  ; 0x007B
out     (c), a                  ; Write any value to signal command
inc     c                       ; Now bc = 0x007C (data port)
; Send 2 bytes: kernel's text_bank_low and text_bank_hi
out     (c), 0                  ; Next text bank = 0 (low)
out     (c), 0                  ; Next text bank = 0 (high)
; [Deferred]
; Now issue trap
RST     20h                     ; ← Emulator intercepts
```

**Emulator behavior at RST 20h:**
1. Acknowledge RST 20h (push return address to user's stack)
2. **Activate textBank = 0** (kernel code)
3. **Keep dataBank = A** (user's bank) — NOT changed yet!
4. Push return address to **A's stack** (because dataBank still = A)
5. Set PC = 0x0020 (kernel code)

**Result:**
- Code is in bank 0 (kernel)
- Stack is still in bank A (return address pushed there)
- Kernel can execute code in bank 0, data in bank A

### Step 2: Context Save (in kernel)

Kernel is now running bank 0 code, bank A data:

```asm
; Kernel code (bank 0), data (bank A)
rst_20:
    call save   ; A's context
    [process sys_call here]
    jp restart
    
.save:
    exx                 ; Save all registers temporarily

    ; At this point: return address is on bank A's stack
    ; But we need to save context in bank 0 (kernel data)
    
    pop     hl          ; Pop return address from A's stack
    ld      (ret_save), hl

    ; Now switch data bank to kernel
    ld      bc, SET_DATA_BANK_INM_CMD  ; 0x00DB
    out     (c), a                     ; Signal command
    inc     c                          ; Now bc = 0x00DC
    out     (c), 0                     ; Bank 0 low
    out     (c), 0                     ; Bank 0 high
    
    ; Now dataBank = 0; can save context in proc[] (bank 0)
    ld      hl, (_proc_ptr)  ; proc_ptr points to proc[A] in bank 0
    ; [save all registers to proc[A] in bank 0]
    
    ; At this point:
    ; - proc[A] contains full state of process A
    ; - ret_save contains original return address
    ; - proc_ptr points to proc[A]
    ; - set kernel's Stack
    ld      hl, (ret_save)
    jp      (hl)
```

**Why two data bank switches?**

1. **After RST 20h:** dataBank is still A. Kernel code can CALL a save routine which pushes return in bank A's data. It's the only safe place until kernel can set its own stack
2. **After second OUT (SET_DATA_BANK_INM_DAT):** dataBank becomes 0. Kernel can save to proc[] in bank 0.

This is the elegance: the first OUT happens while still in bank A, allowing CALL save to work.

### Step 3: Syscall Handling (in kernel) (simplificated sample)

Kernel now handles the syscall:

```asm
; Kernel code (bank 0), data (bank 0)
    ; [syscall handling logic]
    ; [decide next process is B]
    
    ; Restore process B's state from proc[B]
    ld      hl, (_proc_ptr)  ; proc_ptr points to proc[B]
    ld      sp, hl
    
    ; Pop B's registers from proc[B]
    pop     af
    pop     bc
    pop     de
    pop     hl
    pop     ix
    pop     iy
    
    ; Now announce B as next process
    ld      bc, SET_BOTH_BANKS_CMD  ; 0x00BB
    out     (c), a
    inc     c                        ; 0x00BC
    out     (c), textB_low           ; p_map[T].mem_phys
    out     (c), textB_high
    out     (c), dataB_low           ; p_map[D].mem_phys
    out     (c), dataB_high
    
    ; RETI pops return address from B's stack
    RETI
```

### Step 4: Trap Exit (RETI)

**Emulator behavior at RETI:**
1. **Check for deferred bank change** (from SET_BOTH_BANKS)
2. **If yes: activate textBank and dataBank** from queued values
3. Execute RETI: pop return address from **current dataBank** (now B)
4. Set PC to return address (in bank B)

**Result:**
- textBank = 0 (kernel), immediately overridden by B's textBank
- dataBank = B (process B), matches the stack being popped
- Return address is popped from B's stack
- Process B resumes at saved return address

---

## Port-Based Protocol

### Why OUT, Not Instruction?

Z80 has no privileged instruction for "set bank register". Options:
1. **OUT instruction** ← Uses I/O address space, interpreted by emulator
2. **Load into special register** ← No such register in Z80
3. **Memory-mapped I/O** ← Requires reserved memory range

**Decision:** OUT instruction. It's:
- Standard Z80 instruction
- Can be used from any privilege level (no concept of "privilege" on Z80)
- Emulator simply watches certain OUT ports and updates internal state
- Analogous to real hardware: DMA, PIO, coprocessor

### Port Assignments

#### Deferred (SET_BOTH_BANKS)

```
Port 0x00BB: SET_BOTH_BANKS_CMD
  OUT (0x00BB), any_value    ; Signals "accept 4 bytes"

Port 0x00BC: SET_BOTH_BANKS_DAT
  OUT (0x00BC), byte3        ; textBank low
  OUT (0x00BC), byte2        ; textBank high
  OUT (0x00BC), byte1        ; dataBank low
  OUT (0x00BC), byte0        ; dataBank high
  
After byte0:
  - Data queued in emulator
  - Activation deferred: happens at next RETI
```

**Why deferred?** Allows kernel to prepare B's state before switch. Switch happens when RETI is executed, which is the safest synchronization point.

#### Immediate (SET_DATA_BANK_INM)

```
Port 0x00DB: SET_DATA_BANK_INM_CMD
  OUT (0x00DB), any_value    ; Signals "accept 2 bytes"

Port 0x00DC: SET_DATA_BANK_INM_DAT
  OUT (0x00DC), byte1        ; dataBank low
  OUT (0x00DC), byte0        ; dataBank high
  
After byte0:
  - dataBank register updated immediately
  - Next peekData() uses new bank
```

**Why immediate?** Kernel needs to access its own data (bank 0) as soon as possible in order to save calleer's context in kernel's structures. Can't wait for synchronization point.

---

## Timing Diagram

```
User Process (Bank A)
  OUT (SET_TEXT_BANK_CMD), any
  OUT (SET_TEXT_BANK_DAT), 0, 0
  RST 20h ───────────┬────────────────────────────┐
                     │                            │
                     ▼                            │
           [Emulator: catch RST]                  │
           [textBank = 0]                         │
           [dataBank = A still]                   │
           [Push retaddr to A's stack]            │
           [PC = 0x0020]                          │
                     │                            │
                     ▼                            │
           Kernel Text (Bank 0), Data (A)         │
           exx                                    │
           pop hl (ret to save from A's stack)    │
           OUT (SET_DATA_BANK_INM_CMD), any       │
           OUT (SET_DATA_BANK_INM_DAT), 0, 0      │
                     │                            │
                     ▼                            │
           [Emulator: update dataBank = 0]        │
                     │                            │
                     ▼                            │
           Kernel Text (Bank 0), Data (Bank 0)    │
           [save proc[A] in bank 0]               │
           [...syscall handling...]               │
           [restore proc[B] from bank 0]          │
           OUT (SET_BOTH_BANKS_CMD), any          │
           OUT (SET_BOTH_BANKS_DAT), textB, dataB │
                     │                            │
                     ▼                            │
           [Bank change queued]                   │
           RETI ──────────┬───────────────────────┘
                     │
                     ▼
           [Emulator: catch RETI]
           [activate textBank = 0, dataBank = B]
           [pop retaddr from B's stack]
           [PC = retaddr (in bank B)]
                     │
                     ▼
           Process B (Bank B) resumes
```

---

## Key Insights

### 1. RST 20h Is Not Atomic

The emulator **starts** the bank switch at RST 20h (text bank only), completes it at RETI.

**Why two-step?** Allows kernel to execute CALL save while still in user's data bank.

### 2. Return Address Is In The Stack

Unlike IRET on i8088, the "segment" (bank) is **not** popped from the stack. Instead:
- Kernel communicates next bank via OUT
- Emulator activates it before RETI
- RETI pops return address from already-correct bank

### 3. Segmentation Replaces IRET's Segment Field

On i8088:
```
IRET pops: IP, CS, FLAGS
           ↑   ↑   ↑
    offset seg flags
```

On Z80 (Zux):
```
RETI pops: return_address
           ↑
    offset (16-bit)
    
Segment (bank) communicated separately via OUT ports
Activated before RETI execution
```

### 4. Kernel Is Trusted

Since bank switching happens via OUT (user instruction), kernel must manage it correctly. 

**In real hardware:** This would require MMU, protection bits, or privilege mode.

**In our emulator:** We trust the kernel. Rogue kernel can switch banks arbitrarily.

**In a real Z80 computer with banking:** Banking would be in privileged hardware (not user-accessible).

---

## Variations & Alternatives

### Alternative 1: Single Deferred (No Immediate)

Use SET_BOTH_BANKS for everything, never immediate:

```asm
RST 20h → textBank = next (deferred), dataBank = A
KERNEL CODE:
  POP hl (from A's stack)
  OUT SET_BOTH_BANKS (textBank = 0, dataBank = 0)
  RETI → both banks activated
  POP hl (from kernel's stack???)
```

**Problem:** Can't CALL save in A's data bank; would need to inline save code.

### Alternative 2: Hardware Bank Register (Real Z80 Computer)

If this were real hardware:
```asm
LD A, nextBank
OUT (BANK_SELECT), A    ; Hardware: update bank register immediately
JP RETI_LOCATION
```

**Problem:** Doesn't fit Z80's architecture (no such instruction exists).

### Alternative 3: Single Deferred, Inline Save

```asm
RST 20h → textBank = 0, dataBank = A

; Inline save (no CALL):
POP hl
[inline save code for all registers]

; Restore next process
[inline restore code]

; Switch both
OUT SET_BOTH_BANKS (next banks)
RETI
```

**Pros:** Simpler (no immediate port), more efficient (no CALL overhead)
**Cons:** Larger code footprint, less flexible

**Status:** Not used; CALL save is cleaner.

---

## Validation

### Manual Trace

1. Load Zux binary (4 processes)
2. Break at RST 20h: verify OUT sequence
3. Observe: textBank changes at RST, dataBank at immediate OUT
4. Observe: RETI pops from correct bank
5. Verify: next process resumes in its own bank

### Automated Test

```c
// In Zux test harness
assert(proc[0].textBank == 0);
assert(proc[1].textBank == 1);
assert(proc[2].textBank == 2);

// Trigger context switch from proc 0 to proc 1
call_syscall();

// Verify next process is running
assert(textBank == 1);
assert(dataBank == 1);
assert(SP == proc[1].p_sp);  // Stack pointer restored
```

---

**Last Updated:** 2026-06-19  
**Related:** Z80Emulator-spec.md#context-switch, memory-banking-model.md, Zux-spec.md
