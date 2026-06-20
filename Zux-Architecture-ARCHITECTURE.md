# Architecture Overview

## The Ecosystem

Three independent projects working together:

```
┌─────────────────────────────────────────────────────────┐
│                      Zux OS (C/ASM)                     │
│                                                         │
│  kernel+MM    FS+Init  RAM disk   User's processes      │
│  (bank 0)     (bank 2) (bank 3)   (bank 4+)             │
│                                                         │
│  Communicates via message passing                       │
│  Kernel communicates via OUT/IN ports → hypervisor      │
└─────────────────┬───────────────────────────────────────┘
                  │
                  │ Binary image compiled by Z88DK
                  │ Loaded at startup
                  │
┌─────────────────▼───────────────────────────────────────┐
│              Z80 Emulator (Java/Swing)                  │
│                                                         │
│  Computer (hardware model)                              │
│  ├─ Z80 CPU (instruction execution)                     │
│  ├─ Memory (banking: 64K banks × 0x10000)               │
│  ├─ IOManagementUnit (port handler)                     │
│  └─ ULA (timing, contention)                            │
│                                                         │
│  Responds to:                                           │
│  ├─ OUT 0x007B/0x007C (SET_TEXT_BANK)                   │
│  ├─ OUT 0x00DB/0x00DC (SET_DATA_BANK_INM)               │
│  ├─ OUT 0x00BB/0x00BC (SET_BOTH_BANKS)                  │
│  ├─ OUT 0x00CC        (Output to Terminal)              │
│  ├─ OUT 0x00E0/0x00E1 (LOGGER)                          │
│  ├─ OUT 0xFE/etc      (Spectrum's beeper,border & tape) │
│  ├─ RST 20h           (syscall entry)                   │
│  └─ RETI              (context switch & bank activation)│
└─────────────────┬───────────────────────────────────────┘
                  │
                  │ Targets
                  │ (architecture definitions)
                  │
┌─────────────────▼───────────────────────────────────────┐
│            Z88DK Cross-Compiler (C/ASM)                 │
│                                                         │
│  Codegen respects:                                      │
│  ├─ 64K memory limit per segment                        │
│  ├─ Z80 banking model (segment = bank register)         │
│  ├─ Minix syscall protocol (RST 20h)                    │
│  └─ Calling conventions (registers, stack)              │
└─────────────────────────────────────────────────────────┘
```

---

## The Core Idea: Segmentation on Z80

**Problem:** Z80 has 16-bit address bus (64K). Minix expects much larger memory to manage processes.

**Solution:** Segment model, analogous to i8088 (but simpler):
- CPU sees: PC (16-bit), SP (16-bit), other registers (16-bit)
- Actual address = segment_register * 64K + offset
- Segment register = "bank number" (0..65535)

**Consequence:** Each process lives in one bank; can't cross bank boundaries. Z80's architecture ensures this.

---

## Execution Flow: System Call

```
User Process (bank N)
├─ OUT SET_TEXT_BANK_CMD, text_bank=0 (pre-announce kernel text banks)
├─ OUT SET_TEXT_BANK_DAT, (send 2 bytes)
├─ RST 20h                          ← Emulator catches
└─
   Emulator:
   ├─ Acknowledges RST 20h
   ├─ Code bank activated = 0 (kernel)
   ├─ Data bank STILL = N (user process)
   ├─ RST 20h pushes return address to user bank's stack
   └─ PC = 0x0020 (kernel code)

Kernel code (bank 0, data still bank N)
├─ exx (save all registers)
├─ OUT SET_DATA_BANK_INM_CMD  (pre-announce kernel data banks)
├─ OUT SET_DATA_BANK_INM_DAT  (set data bank to 0 immediately)
├─ CALL save (save context in proc[] in bank 0)
├─ [...handle syscall...]
├─ [...Kernel picks next process...]
├─ OUT SET_BOTH_BANKS_CMD, next_text=X, next_data=Y
├─ OUT SET_BOTH_BANKS_DAT, (send 4 bytes) (Deferred)
├─ Restore next process's registers from proc[]
└─ RETI

   Emulator:
   ├─ Catches RETI
   ├─ Before pop: activates banks (text=X, data=Y)
   ├─ Pop return address from next process's bank
   └─ PC = return address

Next Process (bank X, data bank Y, stack restored)
├─ [execution resumes]
└─
```

---

## Memory Layout

### Spectrum (Multiple Fixed Segments)

```
0x0000-0x3FFF: ROM (16 KB)
0x4000-0x7FFF: VRAM (16 KB) 
0x8000-0xBFFF: RAM (16 KB)
0xC000-0xFFFF: RAM (16 KB)

Bank selection: address decoding, not register
(No banking register; different models for 48K vs 128K)
```

### Zux (Dynamic Banking)

```
Bank 0:   Kernel + MM  (share 64 KB bank)
Bank 1:   FS+Init process (share 64 KB bank)
Bank 2:   Root in RAM disk (64 KB)
Bank 3+:  User processes (64 KB each)

Bank selection: OUT instruction writes to CMD port, then
next OUT instructions send DAT (textBank register, dataBank register, set via IOManagementUnit)
```

---

### I/O Ports: Context Switch Protocol

**Complete port reference:** See `2-CONTRACTS/port-definitions.md`

Zux uses three I/O port pairs to communicate banking changes:

1. **Text Bank Only** (RST 20h entry)
    - Ports: SET_TEXT_BANK_CMD, 0SET_TEXT_BANK_DAT
    - Used by: lib service routine from user process sys_call
    - Timing: Activated when RST 20h executes
    - See: `port-definitions.md#Text Bank Control`

2. **Both Banks** (RETI exit)
    - Ports: SET_BOTH_BANKS_CMD, SET_BOTH_BANKS_DAT
    - Used by: Kernel before RETI
    - Timing: Activated when RETI executes
    - See: `port-definitions.md#Both Banks Control`

3. **Data Bank Immediate**
    - Ports: SET_DATA_BANK_INM_CMD, SET_DATA_BANK_INM_DAT
    - Used by: Kernel during safeguarding the user process context
    - Timing: Activated immediately (no sync point)
    - See: `port-definitions.md#Data Bank Control`

For exact byte parameters, byte order, and implementation details, refer to `port-definitions.md`.

### Syscall Ports (Zux hypervisor)

| Port | Purpose | Parameters | Implemented |
|------|---------|-----------|-------------|
| 0x00EC (CMD) | GET_TOT_MEM command | Write any value | TODO |
| 0x00ED (DAT) | Return total memory | Read result | TODO |
| 0x00EE (CMD) | PHYS_COPY command | Write any value | TODO |
| 0x00EF (DAT) | Copy data (3 long) | src_addr, dst_addr, len | TODO |

---

## Version Compatibility

**See:** `3-DEPENDENCIES/compatibility-matrix.md`

Currently:
- Z80Emulator v10
- Z88DK v1.2 (with Z80 target definitions)
- Zux v0.1 (kernel + 3 system processes)

---

## Design Rationale

### Why Not Paging?

Paging requires TLB, page tables, virtual memory management. Z80 has none of this. Banking (segment selection) is simpler and sufficient.

### Why Not Monorepo?

- Z80Emulator (Java) has different build, dependencies, platform
- Z88DK (C compiler) is not ours; we maintain target definitions
- Zux (MINIX port) comes from different origin
- Each can be tested/developed independently
- Communication via formal contracts (this repo)

### Why Banking at Hypervisor Level (Java), Not Z80?

Z80 doesn't have a banking instruction. We use:
- OUT instruction to communicate bank change requests
- RETI/RST 20h as synchronization points
- Java IOManagementUnit intercepts OUT, updates Computer's banks

This is analogous to a real hardware DMA or PIO: the CPU delegates memory management to hardware.

---

## Known Issues & Fragilities

**See:** `5-KNOWN-FRAGILITIES/`

- **Minix ↔ Z80 impedance mismatch:** Minix designed for 8086/8088 (segments + real mode). Z80 is simpler. Some assumptions don't translate.
- **Interrupt timing:** ULA contention not yet fully modeled
- **Separate I+D:** Z88DK doesn't yet support separate instruction/data segments (only combined)
- **Multi-bank syscalls:** What happens if a syscall needs to access multiple process banks?

---

## Next Steps (In Priority Order)

1. **Validate context switch protocol** with actual execution traces
2. **Implement hypervisor syscall ports** (GET_TOT_MEM, PHYS_COPY)
3. **Add ULA contention timing** to emulator
4. **Support separate I+D** in Z88DK
5. **Handle signal delivery** across banking boundaries
6. **Implement file I/O** in Zux FS

---

**Last Updated:** 2026-06-19
**Maintained By:** jagarsoft2000@gmail.com
