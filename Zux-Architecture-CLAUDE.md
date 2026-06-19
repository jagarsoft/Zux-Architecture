# Zux-Architecture Context

**Purpose:** This repository is the single source of truth for architecture shared between Z80Emulator, Z88DK, and Zux. Changes here cascade to all three projects.

---

## What This Repository Is

- **NOT** implementation code (that's in Z80Emulator, Z88DK, Zux)
- **IS** contracts, design decisions, and explicit boundaries between projects
- **IS** rationale for why things are structured as they are
- **IS** version compatibility and known fragility points

---

## The Three Projects

### Z80Emulator (Java/Swing)
- CPU emulation: Z80 instruction execution, cycle-accurate
- Hardware simulation: ULA contention, I/O ports, banking
- Peripherals: beeper audio, VRAM, keyboard input
- Hypervisor: manages banking, handles I/O requests from OS

**Key files:** `Computer.java`, `IOManagementUnit.java`, `Z80.java`

### Z88DK (C/ASM compiler)
- Cross-compiler targeting Z80
- Target architecture: defines memory layout, segment model, calling conventions
- Codegen: must respect 64K banking constraints
- Linker: produces binary that can be loaded into emulator

**Key files:** `target-z80/`, linker scripts, library definitions

### Zux (C/ASM, MINIX 1.x adaptation)
- Kernel + MM (Memory Manager) + FS (File System) + Init process
- Compiled with Z88DK targeting emulated Z80
- Communicates with emulator via I/O ports
- Each process gets one 64K bank; kernel in bank 0

**Key files:** `kernel/mpx88.asm`, `mm/`, `fs/`, context switch protocol

---

## Critical Decisions

### Why Three Separate Repos?

1. **Z80Emulator** (Java) — Different language, origin, build system
2. **Z88DK** (C compiler) — Not owned by us; we maintain target definitions
3. **Zux** (MINIX port) — Different origin; architectural decisions must predate our work

**Consequence:** No shared code repository. Communication only via:
- I/O ports (Zux ↔ Z80Emulator)
- Binary protocols (compilation output → loaded into emulator)
- This documentation (shared contracts)

### Why Banking, Not Paging?

Z80 has 16-bit address space (64K). Zux processes need to be isolated. Could use:
- **Hardware paging** ← Not available on Z80
- **Segmentation** ← i8088 style: segment register + offset → full address
- **Banking** ← Select which 64K "bank" is active, CPU sees 0x0000-0xFFFF

**Decision:** Segmentation model (2^16 possible banks, each 64K) mapped to Java HashMap.
- Each process = 1 bank
- Kernel always in bank 0
- Context switch = change active bank before RETI

---

## Sync Rules: When to Update What

### If you change a **2-CONTRACTS/** file:

These are formal specs. Check:
1. **Z80Emulator**: Does IOManagementUnit/Computer implement this?
2. **Zux**: Does kernel/syscall code match this protocol?
3. **Z88DK**: Does compiler output respect these constraints?

If not, you need code changes too. Document which version of each project supports the new spec.

**Example:** If you add a new I/O port in Z80Emulator-spec.md:
- Verify IOManagementUnit.java handles it
- Verify Zux kernel has code to use it (or leave as TODO)
- Update 3-DEPENDENCIES/compatibility-matrix.md

### If you change a **4-DESIGN-DECISIONS/** file:

These are "why" docs. They inform code but don't require immediate changes.
**But** if rationale changes, check if implementation still matches the old rationale. If not, update contracts.

### If you change **5-KNOWN-FRAGILITIES/**:

These document gaps. When a gap is closed:
1. Move the section to 4-DESIGN-DECISIONS/ or 2-CONTRACTS/
2. Remove from fragilities
3. Update version compatibility

---

## How to Validate Changes

Before committing changes to this repo:

### For Contracts (2-CONTRACTS/):
```
1. Read the section you changed
2. Find the corresponding code file (use 6-CODE-REFERENCES/)
3. Verify the code still matches the spec
4. If not, flag it as "requires implementation" and document where
```

### For Design Decisions (4-DESIGN-DECISIONS/):
```
1. Does the rationale still hold?
2. Are there counter-examples in the code?
3. Is this decision still relevant, or superseded?
```

### For Fragilities (5-KNOWN-FRAGILITIES/):
```
1. Is this still a fragility, or has it been resolved?
2. Which version of which project resolves it?
3. Should it move to contracts or design decisions?
```

---

## Code References (6-CODE-REFERENCES/)

These files link documentation to actual implementation. Format:

```markdown
# File: IOManagementUnit.java

**Location:** Z80Emulator/src/com/github/jagarsoft/ZuxApp/modules/zux/

**Sections:**
- Port definitions (GET_TOT_MEM_CMD, SET_DATA_BANK_INM_CMD, etc.)
- write() method: dispatcher for port writes
- do_set_data_bank(): extracts 16-bit bank from data[] array
- do_set_both_banks(): extracts text + data banks

**Called by:**
- Zux kernel/mpx88.asm: OUT instructions before RST 20h / after context switch
- Computer.java: triggered on Z80 OUT instruction

**Related contract:** 2-CONTRACTS/Z80Emulator-spec.md#context-switch-protocol
```

When you create a new code reference, add:
1. **Location** in project
2. **Sections** (what methods/functions)
3. **Called by** (who uses it)
4. **Related contract** (what spec does it implement)

---

## Version Compatibility

**3-DEPENDENCIES/compatibility-matrix.md** tracks which versions work together:

```
Z80Emulator v10 + Z88DK v1.2 + Zux v0.1
  ✓ Context switch protocol
  ✓ Memory banking (0x10000 banks × 64K)
  ✗ Interrupt timing (known fragility, see 5-KNOWN-FRAGILITIES/)

Z80Emulator v11 + Z88DK v1.3 + Zux v0.2
  ✓ Context switch protocol
  ✓ Memory banking
  ✓ Interrupt timing (fixed in v11)
```

Update this when you change a contract and the implementation changes.

---

## Known Unknowns

These are questions we haven't answered yet:

- [ ] How does Zux handle signals/async events across banking?
- [ ] What happens if a process in bank N tries to access syscall while kernel is in bank 0?
- [ ] Should there be a "read-only kernel bank" accessible from all user banks?
- [ ] Z88DK separate I+D support (not yet implemented)

Document these as you discover them. Move to fragilities when you find the problem; move to decisions when you find the answer.

---

## Quick Navigation

- **Starting a new feature?** → Check 2-CONTRACTS/ first
- **Debugging why something is fragile?** → Check 5-KNOWN-FRAGILITIES/
- **Need to understand a design choice?** → Check 4-DESIGN-DECISIONS/
- **Need to know which code implements a spec?** → Check 6-CODE-REFERENCES/
- **Need to know if versions are compatible?** → Check 3-DEPENDENCIES/

---

**This is the source of truth. Update it before updating code.**

**Last Updated:** 2026-06-19
