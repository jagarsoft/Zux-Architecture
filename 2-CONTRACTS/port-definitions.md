# I/O Port Definitions

**Single Source of Truth for all I/O port numbers, parameters, semantics, and timing across all three projects.**

This document is the authoritative reference. All other documents (Z80Emulator-spec.md, ARCHITECTURE.md, context-switch.md) link here, not duplicate.

---

## Banking Control Ports

The procedure for switching memory banks involves writing to two specific ports. A pair of ports is used. The first, the command port (_CMD), indicates the intent and prepares the emulator to receive the data. The second (_DAT) is for raw data. The historical little-endian convention used in the Z80 is employed, sending the least significant byte (LSB) first, followed by the most significant byte (MSB).

Any value written to the CMD port will trigger data reception on the DAT port. Therefore, register A is sent without initialization. The value written will be discarded by the emulator.

Sometimes, the undocumented instruction OUT (C), 0 is used to send a constant data item instead of wasting a register. Trapping into kernel is a right place to use it.

CAVEATS: The code samples show that switching from CMD port to DAT port is done with a simple INC C without reloading the entire BC for optimization reasons. It is assumed that this will not cause carry. It is expected that the CMD constants will never have the LSB set to FFh; otherwise, the code will fail.

### Text Bank Control (RST 20h entry)

| Hex | Dec | Name | Direction | Parameters | Timing | Activation | Purpose |
|-----|-----|------|-----------|-----------|--------|------------|---------|
| 0x007B | 123 | SET_TEXT_BANK_CMD | OUT | Signal (any value) | — | — | Pre-announce text bank change (command signal) |
| 0x007C | 124 | SET_TEXT_BANK_DAT | OUT | 2 bytes: text_low, text_hi | — | Deferred to RST 20h | Send text bank number; activates when RST 20h executes |

**Usage Pattern:** (simplification sample)
```asm
ld      bc, SET_TEXT_BANK_CMD
out     (c), a                  ; Signal "accept 2 bytes"
inc     c                       ; bc = SET_TEXT_BANK_DAT (See caveat above)
out     (c), 0                  ; Byte 1
out     (c), 0                  ; Byte 0
; [bank change queued]
rst     0x20                    ; Activation happens HERE
```

**Implementation:** `IOManagementUnit.java` - `SET_TEXT_BANK_CMD`, `SET_TEXT_BANK_DAT` constants and `do_set_text_bank()` method

---

### Both Banks Control (RETI return)

| Hex | Dec | Name | Direction | Parameters | Timing | Activation | Purpose |
|-----|-----|------|-----------|-----------|--------|------------|---------|
| 0x00BB | 187 | SET_BOTH_BANKS_CMD | OUT | Signal (any value) | — | — | Pre-announce both bank changes (command signal) |
| 0x00BC | 188 | SET_BOTH_BANKS_DAT | OUT | 4 bytes: text_L, text_H, data_L, data_H | — | Deferred to RETI | Send both text and data bank numbers; activates when RETI executes |

**Usage Pattern:** (simplification sample)
```asm
ld      bc, SET_BOTH_BANKS_CMD
out     (c), a                  ; Signal "accept 4 bytes"
inc     c                       ; bc = SET_BOTH_BANKS_DAT
out     (c), textbank_low       ; Byte 3
out     (c), textbank_hi        ; Byte 2
out     (c), databank_low       ; Byte 1
out     (c), databank_hi        ; Byte 0
; [bank change queued]
reti                             ; Activation happens HERE
```

**Implementation:** `IOManagementUnit.java` - `SET_BOTH_BANKS_CMD`, `SET_BOTH_BANKS_DAT` constants and `do_set_both_banks()` method

---

### Data Bank Control (Immediate)

| Hex | Dec | Name | Direction | Parameters | Timing | Activation | Purpose |
|-----|-----|------|-----------|-----------|--------|------------|---------|
| 0x00DB | 219 | SET_DATA_BANK_INM_CMD | OUT | Signal (any value) | — | — | Announce data bank change (immediate mode) |
| 0x00DC | 220 | SET_DATA_BANK_INM_DAT | OUT | 2 bytes: bank_low, bank_hi | — | Immediate (when DAT written) | Send data bank number; activates immediately |

**Usage Pattern:** (simplification sample)
```asm
ld      bc, SET_DATA_BANK_INM_CMD
out     (c), a                  ; Signal "accept 2 bytes"
inc     c                       ; bc = SET_DATA_BANK_INM_DAT
out     (c), bank_low           ; Byte 1
out     (c), bank_hi            ; Byte 0
; [bank change ACTIVE immediately, no sync point needed]
```

When compiling with Z88DK, include these as EQU definitions.
This constants comes from IOManagementUnit.java.

**Location:** Z80Emulator/src/com/github/jagarsoft/ZuxApp/modules/zux/IOManagementUnit.java

**Implementation:** `IOManagementUnit.java` - `SET_DATA_BANK_INM_CMD`, `SET_DATA_BANK_INM_DAT` constants and `do_set_data_bank()` method

---

## Timing Semantics

### Deferred to RST 20h

When `SET_TEXT_BANK_DAT` is written:
1. Emulator queues the text bank number
2. No immediate activation
3. When Z80 executes `RST 20h`:
   - Emulator catches the instruction
   - Activates queued textBank
   - RST 20h proceeds normally (pushes return address, sets PC to 0x0020)

**Why:** Allows kernel to receive interrupt in its code bank (0) while user's data bank remains intact for context save.

---

### Deferred to RETI

When `SET_BOTH_BANKS_DAT` is written:
1. Emulator queues the text and data bank numbers
2. No immediate activation
3. When Z80 executes `RETI`:
   - Emulator catches the instruction
   - Before executing RETI, activates queued banks
   - RETI proceeds normally (pops return address from new data bank, sets PC)

**Why:** Ensures return address is popped from the correct bank (next process's stack).

---

### Immediate

When `SET_DATA_BANK_INM_DAT` (second byte) is written:
1. Emulator immediately updates dataBank register
2. Next `peekData()` call uses new bank
3. No synchronization point needed

**Why:** Kernel needs to access its own data structures (in bank 0) as soon as possible after entering kernel code, without waiting for RST 20h or RETI.

---

## Hypervisor Syscall Ports (Planned)

These ports allow Zux to delegate operations to the emulator (hypervisor).

| Hex | Dec | Name | Direction | Parameters | Status | Purpose |
|-----|-----|------|-----------|-----------|--------|---------|
| 0x00EC | 236 | GET_TOT_MEM_CMD | OUT | Signal (any value) | TODO | Request total memory size |
| 0x00ED | 237 | GET_TOT_MEM_DAT | IN | Result (2 bytes: size_low, size_hi) | TODO | Return memory size |
| 0x00EE | 238 | PHYS_COPY_CMD | OUT | Signal (any value) | TODO | Request physical memory copy |
| 0x00EF | 239 | PHYS_COPY_DAT | OUT/IN | 6 bytes (src_addr, dst_addr, len) | TODO | Copy parameters |

---

## Terminal & Debug Ports (Zux-specific)

| Hex | Dec | Name | Direction | Parameters | Purpose |
|-----|-----|------|-----------|-----------|---------|
| 0x00CC | 204 | CONSOLE_OUT | OUT | Character (ASCII byte) | Output to terminal |
| 0x00E0 | 224 | LOGGER_CMD | OUT | Signal (any value) | Logger command |
| 0x00E1 | 225 | LOGGER_DAT | OUT | Data bytes | Logger data |

---

## Spectrum Ports (Compatibility)

When emulating ZX Spectrum (not Zux):

| Hex | Dec | Name | Purpose |
|-----|-----|------|---------|
| 0xFE | 254 | ULA | Beeper, border color, tape output |
| Various | — | Keyboard | Row/column scanning |

These are NOT used in Zux mode. Different architecture applies.

---

## Byte Order Convention

All multi-byte values use **little-endian** ordering:
- 2-byte value (low, hi): First OUT writes low byte, second OUT writes high byte
- 4-byte value (text_low, text_hi, data_low, data_hi): Written in that order

**Example:** To set textBank = 0x0001 (bank 1):
```asm
out (c), 0x01           ; low byte
out (c), 0x00           ; high byte
```

---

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

---

## Implementation Validation

To validate that code and documentation stay in sync:

1. **Port Constants:** Every port in this table has a constant in `IOManagementUnit.java`
2. **Port Handlers:** Every port has a case in `IOManagementUnit.write()` or `IOManagementUnit.read()`
3. **Timing:** Emulator respects Deferred vs Immediate semantics
4. **Z80 Integration:** Z80.java calls emulator at RST 20h and RETI

See `6-CODE-REFERENCES/` for actual implementation links.

---

**Last Updated:** 2026-06-20  
**Maintained By:** jagarsoft  
**Related:** Z80Emulator-spec.md, ARCHITECTURE.md, context-switch.md
