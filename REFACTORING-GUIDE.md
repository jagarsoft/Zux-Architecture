# Refactoring Guide: Single Source of Truth

**Goal:** Update existing documentation to reference `port-definitions.md` as the canonical port definitions, eliminating duplication.

This guide shows what needs to change in each file.

---

## Overview of Changes

### Before (Current State)

```
ARCHITECTURE.md
├─ Port table (duplicated)
├─ Values: 0x007B, 0x007C, 0x00BB, 0x00BC, 0x00DB, 0x00DC
└─ Timing descriptions (duplicated)

Z80Emulator-spec.md
├─ Port table (duplicated)
├─ Values: 0x007B, 0x007C, 0x00BB, 0x00BC, 0x00DB, 0x00DC
├─ Timing descriptions (duplicated)
└─ CODE_SAMPLE placeholders

context-switch.md
├─ ASM examples (hardcoded port numbers)
├─ Timing explanations (duplicated)
└─ Flow diagrams

[DUPLICATION RISK: If you change 0x007C → 0x007D in one file, others become inconsistent]
```

### After (Proposed)

```
port-definitions.md  ← CANONICAL SOURCE
├─ Port numbers (0x007B, 0x007C, etc.)
├─ Parameters (2 bytes, 4 bytes, etc.)
├─ Timing (Deferred-RST, Deferred-RETI, Immediate)
└─ Implementation links

ARCHITECTURE.md  ← References port-definitions.md
├─ Brief overview diagram
└─ "See port-definitions.md for complete port specifications"

Z80Emulator-spec.md  ← References port-definitions.md
├─ Semantic explanation of each port
└─ "Complete port reference: port-definitions.md"

context-switch.md  ← References port-definitions.md
├─ ASM examples (uses port names, not numbers where possible)
├─ "Port numbers: See port-definitions.md"
└─ Flow diagrams (clear and concise)

[SINGLE POINT OF UPDATE: Change port number in port-definitions.md, all others stay valid]
```

---

## File-by-File Changes

### 1. ARCHITECTURE.md

**Section to Change:** "I/O Ports: Context Switch Protocol" (around line 140)

**Current (Duplicated):**
```markdown
| Port | Purpose | Parameters | Timing |
|------|---------|-----------|--------|
| 0x007B (CMD) | Announce text bank | Write any value | - |
| 0x007C (DAT) | Send 2 bytes | text_low, text_hi | Deferred |
| 0x00BB (CMD) | Announce both banks | Write any value | - |
| 0x00BC (DAT) | Send 4 bytes | text_low, text_hi, data_low, data_hi | Deferred |
| 0x00DB (CMD) | Announce data bank | Write any value | - |
| 0x00DC (DAT) | Send 2 bytes | bank_low, bank_hi | Immediate |

**Deferred:** Activation happens after RST 20h or before RETI
Thus, RST 20h pushes return in user's stack and RETI pops return from user's stack.

**Immediate:** Activation happens when second data byte is written
```

**Refactored (Reference):**
```markdown
### I/O Ports: Context Switch Protocol

**Complete port reference:** See `2-CONTRACTS/port-definitions.md`

Zux uses three I/O port pairs to communicate banking changes:

1. **Text Bank Only** (RST 20h entry)
   - Ports: 0x007B (CMD), 0x007C (DAT)
   - Used by: User process before RST 20h
   - Timing: Activated when RST 20h executes
   - See: `port-definitions.md#Text Bank Control`

2. **Both Banks** (RETI exit)
   - Ports: 0x00BB (CMD), 0x00BC (DAT)
   - Used by: Kernel before RETI
   - Timing: Activated when RETI executes
   - See: `port-definitions.md#Both Banks Control`

3. **Data Bank Immediate**
   - Ports: 0x00DB (CMD), 0x00DC (DAT)
   - Used by: Kernel immediately after RST 20h
   - Timing: Activated immediately (no sync point)
   - See: `port-definitions.md#Data Bank Control`

For exact byte parameters, byte order, and implementation details, refer to `port-definitions.md`.
```

**Result:** ARCHITECTURE.md is now a summary; port-definitions.md is the reference.

---

### 2. Z80Emulator-spec.md

**Sections to Change:** "Port Semantics" (around line 145) and anywhere port numbers are listed

**Current (Duplicated):**
```markdown
| Port | Name | Direction | Parameters | Timing | Code Location |
|------|------|-----------|-----------|--------|---|
| 0x00BB | SET_BOTH_BANKS_CMD | OUT | Cmd signal | - | [CODE_SAMPLE: ...] |
| 0x00BC | SET_BOTH_BANKS_DAT | OUT | 4 bytes (...) | Deferred to RETI | [CODE_SAMPLE: ...] |
| 0x00DB | SET_DATA_BANK_INM_CMD | OUT | Cmd signal | - | [CODE_SAMPLE: ...] |
| 0x00DC | SET_DATA_BANK_INM_DAT | OUT | 2 bytes (...) | Immediate | [CODE_SAMPLE: ...] |

**Deferred vs Immediate:**
- **Deferred:** Bank change queued, applied when RST 20h/RETI is executed
- **Immediate:** Bank change applied when second byte is written
```

**Refactored (Reference):**
```markdown
### Port Definitions

**Canonical Reference:** See `2-CONTRACTS/port-definitions.md` for complete port specifications including:
- Hex and decimal port numbers
- Byte parameters and byte order
- Timing semantics (Deferred-RST, Deferred-RETI, Immediate)
- ASM usage patterns
- Implementation links

This section describes the emulator's behavior in response to each port write.

#### Text Bank (0x007C)

When user process writes to `SET_TEXT_BANK_DAT` (0x007C):
1. Emulator queues the 16-bit text bank value
2. No immediate activation
3. When RST 20h executes:
   - Emulator activates the queued textBank
   - RST 20h pushes return address to (current) dataBank's stack
   - PC jumps to 0x0020

**Why deferred?** Allows RST 20h handler to run in kernel code (bank 0) while user's data remains accessible for context save.

See: `port-definitions.md#Text Bank Control`

[CODE_SAMPLE: Z80Emulator - IOManagementUnit.java - do_set_text_bank() method]
[CODE_SAMPLE: Z80Emulator - Z80.java - RST 20h handler - textBank activation]

#### Both Banks (0x00BC)

When kernel writes to `SET_BOTH_BANKS_DAT` (0x00BC):
1. Emulator queues both textBank and dataBank values
2. No immediate activation
3. When RETI executes:
   - Emulator activates queued banks (text and data)
   - RETI pops return address from (now-correct) dataBank's stack
   - PC jumps to return address

**Why deferred?** Ensures return address is popped from the correct (next process's) bank.

See: `port-definitions.md#Both Banks Control`

[CODE_SAMPLE: Z80Emulator - IOManagementUnit.java - do_set_both_banks() method]
[CODE_SAMPLE: Z80Emulator - Z80.java - RETI handler - bank activation]

#### Data Bank Immediate (0x00DC)

When kernel writes to `SET_DATA_BANK_INM_DAT` (0x00DC):
1. Emulator immediately updates dataBank register
2. Next peekData() call uses new bank
3. No synchronization point needed

**Why immediate?** Kernel needs to access its own data (bank 0) as soon as possible after RST 20h entry, without waiting for sync point.

See: `port-definitions.md#Data Bank Control`

[CODE_SAMPLE: Z80Emulator - IOManagementUnit.java - do_set_data_bank() method]
```

**Result:** Z80Emulator-spec.md explains *why* each port behaves as it does; port-definitions.md provides *what* (numbers, bytes).

---

### 3. context-switch.md

**Sections to Change:** ASM examples throughout

**Current (Hardcoded):**
```asm
; User process
ld      bc, 0x007B              ; SET_TEXT_BANK_CMD
out     (c), a
inc     c                        ; SET_TEXT_BANK_DAT (0x007C)
out     (c), textBank_low
out     (c), textBank_hi
rst     0x20
```

**Refactored (Named constants):**
```asm
; User process
; See port-definitions.md#Text Bank Control for port numbers
ld      bc, SET_TEXT_BANK_CMD   ; Announce text bank command
out     (c), a                  ; Signal "accept 2 bytes"
inc     c                        ; Switch to SET_TEXT_BANK_DAT
out     (c), textBank_low       ; Low byte (little-endian)
out     (c), textBank_hi        ; High byte
rst     0x20                     ; Emulator activates bank HERE
```

**Also add a note at the top:**
```markdown
## Port Numbers Reference

All port numbers are defined in `2-CONTRACTS/port-definitions.md`.

When compiling with Z88DK, include these as EQU definitions:
```asm
SET_TEXT_BANK_CMD   EQU 0x007B
SET_TEXT_BANK_DAT   EQU 0x007C
SET_BOTH_BANKS_CMD  EQU 0x00BB
SET_BOTH_BANKS_DAT  EQU 0x00BC
SET_DATA_BANK_INM_CMD EQU 0x00DB
SET_DATA_BANK_INM_DAT EQU 0x00DC
```

Or link directly from `port-definitions.md`.
```

**Result:** ASM examples are clearer (no magic numbers); developers can reference port-definitions.md for values.

---

### 4. New File: 6-CODE-REFERENCES/IOManagementUnit.md

Create this to document actual implementation:

```markdown
# IOManagementUnit.java

**Location:** Z80Emulator/src/com/github/jagarsoft/ZuxApp/modules/zux/IOManagementUnit.java

**Purpose:** Handle all I/O port writes related to banking and hypervisor syscalls.

## Port Constants

```java
public final static short SET_TEXT_BANK_CMD = 0x007B;
public final static short SET_TEXT_BANK_DAT = 0x007C;
public final static short SET_BOTH_BANKS_CMD = 0x00BB;
public final static short SET_BOTH_BANKS_DAT = 0x00BC;
public final static short SET_DATA_BANK_INM_CMD = 0x00DB;
public final static short SET_DATA_BANK_INM_DAT = 0x00DC;
```

**Canonical Port Reference:** `2-CONTRACTS/port-definitions.md`

## Key Methods

- `write(int addr, byte data)` — Dispatcher for all port writes
  - Case SET_TEXT_BANK_CMD: Sets up to receive 2 bytes
  - Case SET_TEXT_BANK_DAT: Accumulates and queues text bank
  - Case SET_BOTH_BANKS_CMD: Sets up to receive 4 bytes
  - Case SET_BOTH_BANKS_DAT: Accumulates and queues both banks
  - Case SET_DATA_BANK_INM_CMD: Sets up to receive 2 bytes
  - Case SET_DATA_BANK_INM_DAT: Applies data bank immediately

- `do_set_text_bank()` — Queue text bank change
  - Called after 2 bytes received
  - Queues bank for RST 20h activation
  - Does NOT activate immediately

- `do_set_both_banks()` — Queue both banks
  - Called after 4 bytes received
  - Queues banks for RETI activation
  - Does NOT activate immediately

- `do_set_data_bank()` — Activate data bank immediately
  - Called after 2 bytes received
  - Calls `computer.setDataBankInmediate(bank)`
  - Activation is immediate

## Related Documentation

- Spec: `2-CONTRACTS/Z80Emulator-spec.md#Port Definitions`
- Ports: `2-CONTRACTS/port-definitions.md`
- Usage: `4-DESIGN-DECISIONS/context-switch-protocol.md`

## Tests

- [ ] Unit test: each port constant matches expected value
- [ ] Integration test: port writes update Computer's bank registers correctly
- [ ] Timing test: Deferred banks activate at RST 20h/RETI, Immediate at DAT write
```

---

## Migration Steps

1. **Create** `port-definitions.md` (already done)
2. **Create** `validation-checklist.md` (already done)
3. **Update** ARCHITECTURE.md sections 140-150 to reference port-definitions.md
4. **Update** Z80Emulator-spec.md sections 145-165 to reference port-definitions.md
5. **Update** context-switch.md ASM examples to use named constants
6. **Create** `6-CODE-REFERENCES/IOManagementUnit.md` with actual code locations
7. **Verify** using `validation-checklist.md` before commit

---

## Validation

After migration, verify:
- [ ] No port numbers in ARCHITECTURE.md, Z80Emulator-spec.md except as links to port-definitions.md
- [ ] ASM examples in context-switch.md use symbolic names (can reference constants in port-definitions.md)
- [ ] All timing descriptions match port-definitions.md exactly
- [ ] validation-checklist.md passes completely

---

**Time Estimate:** 30 minutes to manually update three files + verify

**Benefit:** Future port changes only require editing port-definitions.md + running checklist

---

**Last Updated:** 2026-06-20
