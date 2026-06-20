# Documentation Validation Checklist

**Purpose:** Ensure documentation stays synchronized with implementation code.

Use this checklist before committing documentation changes to verify everything is consistent.

---

## Port Definitions Consistency

### Port Constants

- [ ] **SET_TEXT_BANK_CMD**
  - [ ] `port-definitions.md` lists as 0x007B
  - [ ] `IOManagementUnit.java` constant = 0x007B
  - [ ] `Z80Emulator-spec.md` references port-definitions.md, not duplicates value
  - [ ] `ARCHITECTURE.md` references port-definitions.md, not duplicates value

- [ ] **SET_TEXT_BANK_DAT**
  - [ ] `port-definitions.md` lists as 0x007C
  - [ ] `IOManagementUnit.java` constant = 0x007C
  - [ ] Timing = "Deferred to RST 20h"
  - [ ] `context-switch.md` examples use 0x007C
  - [ ] ASM example shows 2 bytes (low, hi)

- [ ] **SET_BOTH_BANKS_CMD**
  - [ ] `port-definitions.md` lists as 0x00BB
  - [ ] `IOManagementUnit.java` constant = 0x00BB
  - [ ] `Z80Emulator-spec.md` references it
  - [ ] `context-switch.md` examples use 0x00BB

- [ ] **SET_BOTH_BANKS_DAT**
  - [ ] `port-definitions.md` lists as 0x00BC
  - [ ] `IOManagementUnit.java` constant = 0x00BC
  - [ ] Timing = "Deferred to RETI"
  - [ ] `context-switch.md` examples use 0x00BC
  - [ ] ASM example shows 4 bytes (text_L, text_H, data_L, data_H)

- [ ] **SET_DATA_BANK_INM_CMD**
  - [ ] `port-definitions.md` lists as 0x00DB
  - [ ] `IOManagementUnit.java` constant = 0x00DB
  - [ ] Timing = "Immediate"
  - [ ] `Z80Emulator-spec.md` references it
  - [ ] `context-switch.md` examples use 0x00DB

- [ ] **SET_DATA_BANK_INM_DAT**
  - [ ] `port-definitions.md` lists as 0x00DC
  - [ ] `IOManagementUnit.java` constant = 0x00DC
  - [ ] Timing = "Immediate"
  - [ ] ASM example shows 2 bytes (low, hi)
  - [ ] Activation happens immediately, not at sync point

---

## Timing Semantics

- [ ] **RST 20h Semantics**
  - [ ] `port-definitions.md` explains "Deferred to RST 20h"
  - [ ] `Z80Emulator-spec.md#RST 20h` matches explanation
  - [ ] `context-switch.md` shows execution sequence with timing
  - [ ] Z80.java interrupt handler respects timing

- [ ] **RETI Semantics**
  - [ ] `port-definitions.md` explains "Deferred to RETI"
  - [ ] `Z80Emulator-spec.md#RETI` matches explanation
  - [ ] `context-switch.md` shows RETI activating deferred banks
  - [ ] Z80.java RETI handler checks for deferred banks before pop

- [ ] **Immediate Semantics**
  - [ ] `port-definitions.md` explains "Immediate"
  - [ ] `Z80Emulator-spec.md#Immediate` explains why (kernel data access)
  - [ ] `context-switch.md` shows immediate activation use case
  - [ ] IOManagementUnit.java applies bank immediately on DAT write

---

## Cross-Document References

### ARCHITECTURE.md

- [ ] Section "I/O Ports: Context Switch Protocol" references `port-definitions.md`
- [ ] Port table in ARCHITECTURE.md either:
  - [ ] Minimal (just links to port-definitions.md), OR
  - [ ] Duplicated but with clear warning: "See port-definitions.md for canonical values"
- [ ] No conflicting values or timing descriptions

### Z80Emulator-spec.md

- [ ] Section "Port Definitions" references `port-definitions.md`
- [ ] No standalone port table (references instead)
- [ ] Code samples match port numbers in port-definitions.md
- [ ] Timing descriptions match port-definitions.md exactly
- [ ] [CODE_SAMPLE: ...] placeholders identify actual Java locations

### context-switch.md

- [ ] All ASM examples use port numbers from port-definitions.md
- [ ] No hardcoded numbers without reference
- [ ] Timing explanations match port-definitions.md
- [ ] Example flow matches emulator behavior described in Z80Emulator-spec.md
- [ ] Byte order matches port-definitions.md (little-endian)

---

## Code Implementation Matching

### IOManagementUnit.java

- [ ] Constants defined for all ports in port-definitions.md:
  - [ ] SET_TEXT_BANK_CMD = 0x007B
  - [ ] SET_TEXT_BANK_DAT = 0x007C
  - [ ] SET_BOTH_BANKS_CMD = 0x00BB
  - [ ] SET_BOTH_BANKS_DAT = 0x00BC
  - [ ] SET_DATA_BANK_INM_CMD = 0x00DB
  - [ ] SET_DATA_BANK_INM_DAT = 0x00DC

- [ ] `write(int addr, byte data)` method handles all ports
  - [ ] SET_TEXT_BANK_CMD case: sets data_cnt = 1 (expect 2 bytes)
  - [ ] SET_TEXT_BANK_DAT case: accumulates bytes, calls do_set_text_bank() after 2 bytes
  - [ ] SET_BOTH_BANKS_CMD case: sets data_cnt = 3 (expect 4 bytes)
  - [ ] SET_BOTH_BANKS_DAT case: accumulates bytes, calls do_set_both_banks() after 4 bytes
  - [ ] SET_DATA_BANK_INM_CMD case: sets data_cnt = 1 (expect 2 bytes)
  - [ ] SET_DATA_BANK_INM_DAT case: accumulates bytes, calls do_set_data_bank() after 2 bytes, applies immediately

- [ ] Handler methods exist:
  - [ ] `do_set_text_bank()` — queues textBank change (applies at RST 20h)
  - [ ] `do_set_both_banks()` — queues both banks (applies at RETI)
  - [ ] `do_set_data_bank()` — sets dataBank immediately

### Z80.java (CPU Emulation)

- [ ] RST 20h handler:
  - [ ] Checks if deferred textBank change is queued
  - [ ] If yes: activates textBank BEFORE pushing return address
  - [ ] Pushes return address to current dataBank's stack
  - [ ] Sets PC = 0x0020

- [ ] RETI handler:
  - [ ] Checks if deferred bank change (text+data) is queued
  - [ ] If yes: activates both banks BEFORE popping return address
  - [ ] Pops return address from current dataBank's stack
  - [ ] Continues execution

### Computer.java (Memory Management)

- [ ] `peekText(int addr)` uses `textBank` register when `bankingOn = true`
- [ ] `peekData(int addr)` uses `dataBank` register when `bankingOn = true`
- [ ] Bank registers are updated by IOManagementUnit

---

## Byte Order Validation

- [ ] All 2-byte port writes follow little-endian (low, hi)
  - [ ] SET_TEXT_BANK_DAT: out(c), low; out(c), hi
  - [ ] SET_DATA_BANK_INM_DAT: out(c), low; out(c), hi

- [ ] All 4-byte port writes follow order: text_low, text_hi, data_low, data_hi
  - [ ] SET_BOTH_BANKS_DAT: out(c), text_low; out(c), text_hi; out(c), data_low; out(c), data_hi

- [ ] IOManagementUnit.java extraction matches byte order
  - [ ] `do_set_text_bank()` reconstructs as: (data[1] & 0xFF) * 256 + (data[0] & 0xFF)
  - [ ] `do_set_both_banks()` reconstructs correctly for both text and data banks

---

## Zux Kernel Code (mpx88.asm) Matching

- [ ] Context switch entry routine uses SET_TEXT_BANK_CMD/DAT (0x007B/0x007C)
- [ ] Kernel save routine uses SET_DATA_BANK_INM_CMD/DAT (0x00DB/0x00DC)
- [ ] Context switch exit uses SET_BOTH_BANKS_CMD/DAT (0x00BB/0x00BC)
- [ ] Port values match port-definitions.md exactly
- [ ] Byte ordering matches (little-endian)

---

## Documentation Integrity

- [ ] No conflicting port numbers between documents
  - [ ] port-definitions.md is canonical
  - [ ] Other docs reference it, don't duplicate values

- [ ] No conflicting timing descriptions
  - [ ] SET_TEXT_BANK_DAT timing is consistent (Deferred-RST 20h)
  - [ ] SET_BOTH_BANKS_DAT timing is consistent (Deferred-RETI)
  - [ ] SET_DATA_BANK_INM_DAT timing is consistent (Immediate)

- [ ] All CODE_SAMPLE placeholders have actual file locations
  - [ ] Example: `[CODE_SAMPLE: Z80Emulator - IOManagementUnit.java - write() method]`
  - [ ] Can be filled by Claude Code or manually

---

## Sign-Off

**Pre-Commit Validation:**

- [ ] All items above checked
- [ ] No conflicting values between documents and code
- [ ] Port values verified against IOManagementUnit.java (or commit hash if checking old version)
- [ ] Timing semantics confirmed with Z80.java RST 20h and RETI handlers
- [ ] ASM examples match actual Zux kernel code (or marked as TODO)

**Validated By:** ________________  
**Date:** ________________  
**Commit Hash (Z80Emulator):** ________________  
**Commit Hash (Zux):** ________________  

---

## When to Run This Checklist

1. **Before committing documentation changes** to Zux-Architecture
2. **Before adding new ports** (update port-definitions.md first)
3. **When refactoring port numbers** (verify all references)
4. **When updating timing semantics** (verify all documents agree)
5. **As CI/CD gate** (automated checker in future)

---

**Last Updated:** 2026-06-20  
**Related:** port-definitions.md, Z80Emulator-spec.md, ARCHITECTURE.md, context-switch.md
