# Z80 Emulator Specification

**This document defines what the Z80Emulator guarantees to Z88DK and Zux.**

---

## CPU: Z80 Instruction Set

The emulator executes the full Z80 instruction set:
- **8-bit operations:** A, B, C, D, E, H, L
- **16-bit operations:** AF, BC, DE, HL, IX, IY, SP, PC
- **All standard instructions:** LD, ADD, SUB, AND, OR, XOR, BIT, SET, RES, JP, CALL, RET, PUSH, POP, etc.
- **Block instructions:** LDI, LDD, LDIR, LDDR, CPI, CPD, CPIR, CPDR, INI, IND, INIR, INDR, OUTI, OUTD, OTIR, OTDR
- **Undocumented instructions:** Supported (XF, YF flags in BIT instruction; SCF/CCF flag effects)
- **Interrupt modes:** IM 0, IM 1, IM 2
- **Special instructions:** RETI, RETN, EI, DI, HALT, STOP (if implemented)

**Validation:** zexall, zexall2 test suites pass

**Cycle accuracy:** Instruction execution is cycle-counted, but context-switch timing is not yet emulator-managed (see Memory Banking below).

---

## Memory: Banking Model

Z80 CPU sees 16-bit address space (0x0000-0xFFFF). Physical memory is segmented.

### Architecture

```
CPU address (16-bit): 0x0000 - 0xFFFF
    ↓
    Uses: textBank (for code fetch) or dataBank (for data access)
    ↓
Physical address: (bank * 64K) + offset
```

### Terminology

- **Bank:** One 64K segment of physical memory (addressed by 16-bit bank number: 0..65535)
- **Text Bank:** Which bank CPU fetches instructions from (code)
- **Data Bank:** Which bank CPU accesses data from (LD, PUSH, POP, IN, OUT, etc.)
- **Offset:** 16-bit address within a bank (what CPU sees)

### Behavior

```java
public byte peekText(int addr) {
    addr = addr & 0x0000FFFF;
    int key = (!bankingOn) ? addr & sizeMask : textBank;
    return banks.get(key).peek(addr - (addr & sizeMask));
}

public byte peekData(int addr) {
    addr = addr & 0x0000FFFF;
    int key = (!bankingOn) ? addr & sizeMask : dataBank;
    return banks.get(key).peek(addr - (addr & sizeMask));
}
```

**Banking detection:** Automatic on first addMemory() call:
- If module size < 64K: `bankingOn = false` → use address decoding (Spectrum mode)
- If module size == 64K: `bankingOn = true` → use bank registers (Zux mode)

### Memory Constraints

- **Spectrum mode:** Multiple modules of different sizes (ROM 16K, VRAM 16K, RAM 16K, RAM 16K)
  - No bank registers
  - Address decoding determines which module

- **Zux mode:** Multiple banks of identical size (64K each)
  - Bank registers (textBank, dataBank)
  - Each process gets one bank
  - Kernel in bank 0

---

## I/O Ports: Context Switch Protocol

Processes communicate banking changes via OUT instructions. The emulator intercepts these and updates internal bank registers.

### Port Definitions

**Location:** `IOManagementUnit.java`, constants at top of file

```
[CODE_SAMPLE: Z80Emulator - IOManagementUnit.java - Port constant definitions]
```

### Two-Step Context Switch (RST 20h)

**Step 1:** User process pre-announces next bank (deferred)

```asm
; In Zux user library routine, before RST 20h
ld      bc, 0x00BB              ; SET_BOTH_BANKS_CMD
out     (c), a                  ; any value
inc     c                        ; SET_BOTH_BANKS_DAT (0x00BC)
out     (c), textBank_low       ; byte 3
out     (c), textBank_hi        ; byte 2
out     (c), dataBank_low       ; byte 1
out     (c), dataBank_hi        ; byte 0
rst     0x20
```

**Emulator behavior (at RST 20h reception):**
- Code bank switches to announced textBank immediately
- Data bank remains as current (still user process's bank)
- Return address is pushed to user bank's stack
- PC jumps to 0x0020 (kernel code)

**Why two steps:** Allows kernel to execute CALL instruction in user's data bank before switching to kernel data bank. Enables common context-save routine.

**Step 2:** Kernel switches data bank

```asm
; In kernel, after RST 20h
exx                             ; save all registers temporarily
pop     hl                      ; pop ret_save

ld      bc, SET_DATA_BANK_INM_CMD  ; 0x00DB
out     (c), a                  ; any value
inc     c                        ; SET_DATA_BANK_INM_DAT (0x00DC)
out     (c), 0                  ; bank 0 (kernel) low byte
out     (c), 0                  ; bank 0 (kernel) high byte

ld      (ret_save), hl          ; save hl
; [now can CALL .save to save context in bank 0]
; [kernel proceeds with syscall handling]
```

**Emulator behavior (at each data bank OUT):**
- Immediately updates dataBank register
- Subsequent peekData() calls use new bank
- No synchronization point needed (applies immediately)

### Port Semantics

| Port | Name | Direction | Parameters | Timing | Code Location |
|------|------|-----------|-----------|--------|---|
| 0x00BB | SET_BOTH_BANKS_CMD | OUT | Cmd signal | - | [CODE_SAMPLE: IOManagementUnit.java - SET_BOTH_BANKS_CMD] |
| 0x00BC | SET_BOTH_BANKS_DAT | OUT | 4 bytes (text_low, text_hi, data_low, data_hi) | Deferred to RETI | [CODE_SAMPLE: IOManagementUnit.java - SET_BOTH_BANKS_DAT] |
| 0x00DB | SET_DATA_BANK_INM_CMD | OUT | Cmd signal | - | [CODE_SAMPLE: IOManagementUnit.java - SET_DATA_BANK_INM_CMD] |
| 0x00DC | SET_DATA_BANK_INM_DAT | OUT | 2 bytes (bank_low, bank_hi) | Immediate | [CODE_SAMPLE: IOManagementUnit.java - SET_DATA_BANK_INM_DAT] |

**Deferred vs Immediate:**
- **Deferred:** Bank change queued, applied when RETI is executed
- **Immediate:** Bank change applied when second byte is written

---

## Context Switch: RETI Instruction

RETI (return from interrupt) is special: it's the synchronization point for process switching.

### Emulator Behavior at RETI

```
1. Before instruction execution:
   - Check if deferred bank change is queued
   - If yes: update textBank and dataBank registers

2. Execute RETI:
   - Pop return address from current data bank's stack
   - Return to that address in current text bank
   - Continue execution

```

**Code location:** `Z80.java` execute() method, RETI case

```
[CODE_SAMPLE: Z80Emulator - Z80.java - RETI instruction handling]
```

### Zux Kernel Workflow

```
Before RETI:
- textBank, dataBank set to next process's banks (via SET_BOTH_BANKS)
- Stack pointer restored to next process's stack (via proc[])
- All registers restored (via proc[])

At RETI:
- Emulator: activate queued banks
- Z80: pop return address from next process's bank
- Resume next process

Result: Process switch is atomic with respect to memory access
```

---

## Syscall: RST 20h Instruction

RST 20h is the Z80 software interrupt that triggers context switching.

### Flow

```
User code:
  [announce next bank via OUT ports]
  RST 20h          ← Trap point

Emulator:
  - Acknowledge RST 20h
  - Activate code bank (from deferred queue)
  - Push return address to user bank's stack
  - Set PC = 0x0020

Kernel:
  - Execute code at 0x0020 (kernel code, bank 0)
  - Switch data bank if needed (immediate OUT)
  - Handle syscall
  - Prepare next process
  - Execute RETI
```

**Code location:** `Z80.java` execute() method, RST 20h case

```
[CODE_SAMPLE: Z80Emulator - Z80.java - RST 20h instruction handling]
```

---

## Hypervisor Syscall Ports (Planned)

These ports allow Zux to request services from the emulator (analogous to DMA, PIO, coprocessor).

| Port | Purpose | Status | See Also |
|------|---------|--------|----------|
| 0x00EC/0x00ED | GET_TOT_MEM | Not implemented | Zux-spec.md |
| 0x00EE/0x00EF | PHYS_COPY | Not implemented | Zux-spec.md |

---

## Peripherals

### ULA Timing (Spectrum)

**Status:** Planned; not yet integrated with contention model

The ULA causes memory contention on the Spectrum: accesses to video memory (0x4000-0x8000) during active display cause CPU delays.

**Contention pattern:** 6, 5, 4, 3, 2, 1, 0, 0 cycles delay (repeating)

**Current status:** 
- Contention delays are calculated per access but not yet applied per-instruction
- Frame timing is approximate (not cycle-accurate)
- Beeper audio derives timing from OUT port writes, not from contention model

**Impact on Zux:** None currently (Zux doesn't use VRAM), but architecture must support this.

```
[CODE_SAMPLE: Z80Emulator - ULA contention model (if exists)]
```

### Beeper Audio

**Status:** Functional; timing not yet cycle-accurate

The beeper toggles on OUT to port 0xFE (Spectrum) or via emulator hypervisor ports (Zux).

```
[CODE_SAMPLE: Z80Emulator - Beeper implementation]
```

### Keyboard Input

**Status:** Implemented for Spectrum; analog for Zux via terminal emulation

---

## Validation & Testing

### Emulator-Only Tests

- **zexall/zexall2:** Z80 instruction set validation (all opcodes, all flags)
- **FUSE test suite:** Per-instruction memory event validation (timing, flags)

### Cross-Project Tests

- **Binary loading:** Verify Zux binary (compiled by Z88DK) loads correctly
- **Context switch:** Kernel + user process bank switching (manual trace)
- **Syscall protocol:** Verify OUT port sequences and bank activation

---

## Known Issues & Limitations

See: `5-KNOWN-FRAGILITIES/minix-z80-impedance-mismatch.md`

### Current

- [ ] ULA contention not integrated with CPU cycle counting
- [ ] Beeper timing is OUT-port based, not contention-aware
- [ ] No per-instruction memory event timing (FUSE suite)

### Future

- [ ] Support separate I+D segments (requires Z88DK compiler support)
- [ ] Interrupt timing accuracy (edge cases with EI/DI/HALT)
- [ ] Multi-processor simulation (if needed)

---

**Last Updated:** 2026-06-19  
**Validated By:** Zexall, manual traces  
**Related:** Zux-spec.md, Z88DK-spec.md, memory-banking-model.md, context-switch-protocol.md
