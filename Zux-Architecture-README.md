# Zux Architecture

**Central source of truth for cross-project architecture documentation.**

This repository documents the contracts, design decisions, and constraints shared between three interdependent projects:
- **Z80Emulator** — Z80 CPU emulator in Java/Swing with hardware simulation
- **Z88DK** — Cross-compiler targeting Z80, with architecture definitions
- **Zux** — MINIX 1.x port/adaptation to emulated Z80 environment

---

## Repository Structure

- **ARCHITECTURE.md** — High-level conceptual map of the ecosystem
- **1-ECOSYSTEM/** — Why these three projects exist separately, how they integrate
- **2-CONTRACTS/** — Formal specifications each project must implement
  - `Z80Emulator-spec.md` — What the emulator guarantees
  - `Z88DK-spec.md` — What the compiler provides
  - `Zux-spec.md` — What the OS expects
- **3-DEPENDENCIES/** — Version compatibility matrix
- **4-DESIGN-DECISIONS/** — Why we made certain choices, rationale
- **5-KNOWN-FRAGILITIES/** — Where things are fragile, what could break
- **6-CODE-REFERENCES/** — Pointers to actual implementation files

---

## How to Use This Repository

### For Developers

Each project should have a symbolic link to this repository:

```bash
# In Z80Emulator root:
ln -s ../Zux-Architecture docs/architecture
```

```cmd
rem In Z80Emulator root:
mkdir docs
cd docs
mklink /D architecture ..\..\Zux-Architecture
```

Same in Z88DK and Zux.

Then reference these docs in CLAUDE.md with Claude Code.

### For Changes

When you modify architecture (e.g., add a new I/O protocol):

1. Edit the relevant file in this repository
2. Run tests/validation in the affected project(s)
3. Commit and push here
4. Update CLAUDE.md in affected projects to point to new section

### For Validation

Before committing changes to contracts (2-CONTRACTS/):
1. Verify the implementation matches in all affected projects
2. Check compatibility matrix — which versions work together?
3. Document any version changes needed

---

## Critical Contracts

These are the boundaries between systems:

| Contract | Location | Last Updated |
|----------|----------|--------------|
| Context Switch Protocol (RST 20h, RETI, port-based banking) | `2-CONTRACTS/Z80Emulator-spec.md` | TBD |
| I/O Port Protocol (GET_TOT_MEM, PHYS_COPY, SET_BANKS) | `2-CONTRACTS/Z80Emulator-spec.md` | TBD |
| Zux Interrupt Model | `2-CONTRACTS/Zux-spec.md` | TBD |
| Z88DK Target Definition | `2-CONTRACTS/Z88DK-spec.md` | TBD |
| Memory Banking Model (64K banks, segment+offset) | `4-DESIGN-DECISIONS/memory-banking-model.md` | TBD |

---

## Contributing

This is a single-person architecture document (for now). When editing:

1. Keep language precise and unambiguous
2. Include rationale for decisions (not just "what" but "why")
3. If you change a contract, verify all implementations still match
4. Use code references (in 6-CODE-REFERENCES/) to point to actual implementations

---

## Questions or Conflicts?

If you find a contradiction between:
- Documentation vs code → Update docs, then code
- Two sections disagreeing → Highest-level contract wins (2-CONTRACTS/)
- Design decision vs reality → Document the gap in 5-KNOWN-FRAGILITIES/, fix iteratively

---

**Last Updated:** 2026-06-19  
**Maintained By:** Javier
