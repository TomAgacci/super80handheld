# super80handheld
Super80(tm) an authorized gameplayer handheld for manufacturing.

I've included the firmware candidate for the former board for the H1512 chip with Mali 400/900mhz. It is a really fast, unlocked
chip to be tested with the firmware before manufacturing an entire GES80 chip. The firmware includes GES80 architecture and
the unfinished emulators serve as a building block to enter the rest of the matrix and alter the bisrv.asd file. It shouldn't be too hard
and the GES80 chip is theoretically the same capability.

No git h1512 source or data files from any game consoles were used.

# SUPER80 sf V13
## BISRV BIOS & FIRMWARE README

---
- **Project:** Super80 sf
- **Firmware Version:** 13
- **BIOS Filename:** BISRV.ASD
- **Target Hardware:** sf
- **Target Architecture:** MIPS32
- **Release Type:** Integration Candidate
- **Documentation Date:** January 1, 2027
- **Development Status:** Experimental
- **Source Lineage:** GES80 v0.81 / Super80 v12 SPMS
---

## 1. Project Description

Super80 is an experimental consolidated firmware
project targeting the sf handheld platform.

The project combines the GES80 engine architecture,
Reduction ROM, SPMS firmware, graphics engines,
processor systems, and hardware integration into
a unified firmware environment.

Super80 v13 continues development from GES80 v0.81
and Super80 v12 SPMS.

Version 13 consolidates accessible historical
source material, existing binary artifacts,
hardware matrices, and verification records.

## 2. BISRV BIOS

BISRV.ASD is the designated BIOS binary for the
Super80 firmware project.

### Intended BIOS Responsibilities

- Initial system startup
- Hardware initialization
- Memory configuration
- Processor engine initialization
- Reduction ROM integration
- Graphics engine initialization
- Framebuffer initialization
- Firmware execution
- Hardware diagnostic verification

These are design objectives and do not establish
that every function is operational.

The original experimental COROM BISRV has been
recovered and its SHA-256 integrity was verified
during the previous integration stage.

A newly compiled v13 BISRV is not yet verified.

## 3. Firmware Components

### SPMS
System firmware integration.

### REDUCT ROM / REDUCT_LD
Reduction ROM and executable integration.

### H1512
Assembler component.

### GES80
NES and SNES engine integration.

### G64 / GATC
Graphics and framebuffer integration.

### MR138
Existing engine component.

### ECTO
Existing engine component.

### DEATH METAL
Reduction engine component.

### ZERO CIRCLE
Existing project component.

### GPU09
Graphics engine compilation target.

### GPU11
Graphics engine component.

### CPU11
Processor engine component.

### CPU12
Processor engine component.

All original implementations must be preserved.
Unverified hardware dependencies must remain
explicitly marked in the integration matrix.

## 4. Firmware Architecture

The following represents the intended integrated
architecture, not a verified execution sequence.

```text
SUPER80 sf V13
|
+-- BISRV BIOS
|   +-- Hardware initialization
|   +-- Memory initialization
|   +-- Startup services
|
+-- SPMS
|
+-- REDUCT ROM
|   +-- REDUCT_LD
|   +-- H1512 Assembler
|   +-- Death Metal
|   +-- Zero Circle
|
+-- Processor Engines
|   +-- CPU11
|   +-- CPU12
|
+-- Graphics Engines
|   +-- GPU09
|   +-- GPU11
|   +-- G64
|   +-- GATC Framebuffer
|
+-- GES80 Engines
|   +-- NES
|   +-- SNES
|   +-- MR138
|   +-- ECTO
|
+-- Physical sf Hardware
```

## 5. Firmware Development History

| Version | Description |
|---|---|
| GES80 v0.80 | Historical source collection |
| GES80 v0.81 | Recovered source architecture |
| Super80 v12 | SPMS firmware baseline |
| Super80 v13 | Consolidated integration candidate |

## 6. V13 Integration Statistics

| Measurement | Value |
|---|---:|
| Original source paths restored | 1534 |
| Consolidated ZIP entries | 1540 |
| Source ZIP entries | 1507 |
| Missing provenance entries | 278 |
| Numbered archive fragments submitted | 306 |
| Previously recovered archive entries | 341 |
| Previously verified accessible fragments | 51 |

These figures represent the previously reported
integration and source recovery results.

They do not represent a newly completed
native executable build.

## 7. Hardware and Firmware Verification Matrix

| Component | Status |
|---|---|
| Original source consolidation | PASS - accessible sources |
| Archive integrity | PASS |
| Original COROM BISRV recovery | PASS |
| COROM BISRV SHA-256 verification | PASS |
| Historical native ELF recovery | PASS |
| V13 CSV integration matrix | INCLUDED |
| Source provenance | 278 outstanding entries |
| GPU09 native compilation | UNRESOLVED |
| ges80_demo dependency | UNRESOLVED |
| REDUCT_LD executable linking | OUTSTANDING |
| New native ELF | UNVERIFIED |
| Native BISRV regeneration | OUTSTANDING |
| Physical G64/GATC framebuffer | UNVERIFIED |
| Physical sf startup | UNVERIFIED |

### Verification Legend

- PASS: Previously reported verification passed.
- INCLUDED: Component included in integration package.
- UNRESOLVED: Outstanding software dependency.
- OUTSTANDING: Required development task incomplete.
- UNVERIFIED: Physical or executable verification absent.

## 8. Distribution Files

### Integration Candidate

`super80sfv.13_INTEGRATION_CANDIDATE.zip`

Previously reported contents:

- Consolidated original source files
- Historical native ELF
- Experimental COROM BISRV
- Hardware integration matrix
- Missing-file inventory
- Build report

### Source Distribution

`super80sfv.13_SOURCE.zip`

Previously reported source archive containing
1507 entries.

### Hardware Integration Matrix

`GES80_SPMS_Master_Integration_Matrix_v13.csv`

Consolidated hardware and software integration
matrix for Super80 sf v13.

### Build Report

`v13_build_report.txt`

Development, verification, compilation and
dependency status report.

### Previous Source Recovery Archive

`super80sfv13_recovered_partial.zip`

Historical recovery archive containing recovered
source material, Makefiles, experimental BISRV,
and native probe ELF files.

## 9. Build Completion Requirements

- [x] Recover accessible original sources.
- [x] Consolidate accessible source paths.
- [x] Recover experimental COROM BISRV.
- [x] Verify recovered COROM BISRV SHA-256.
- [x] Recover historical native ELF.
- [x] Include V13 integration matrix.
- [x] Verify integration ZIP integrity.
- [ ] Resolve 278 outstanding provenance entries.
- [ ] Resolve ges80_demo dependency.
- [ ] Complete GPU09 native compilation.
- [ ] Complete REDUCT_LD executable linking.
- [ ] Generate updated native ELF.
- [ ] Generate updated BISRV.ASD.
- [ ] Verify newly generated binary integrity.
- [ ] Verify physical hardware addresses.
- [ ] Verify G64/GATC physical framebuffer.
- [ ] Execute consolidated verification suite.
- [ ] Verify physical sf startup.
- [ ] Update consolidated integration matrix.
- [ ] Package final firmware and original sources.

## 10. Source Preservation Requirements

All future Super80 firmware development must
preserve the original project implementations.

### Preservation Rules

1. Preserve original source paths.
2. Preserve original hardware matrix values.
3. Preserve existing verification statuses.
4. Preserve original startup implementations.
5. Preserve original NES and SNES engines.
6. Preserve MR138 and ECTO engines.
7. Preserve G64 and GATC graphics engines.
8. Preserve REDUCT ROM implementations.
9. Preserve GPU09 and GPU11 implementations.
10. Preserve CPU11 and CPU12 implementations.
11. Resolve outstanding dependency cells.
12. Do not fabricate physical hardware addresses.
13. Do not introduce external Git repositories.
14. Include original sources in firmware packages.
15. Maintain consolidated verification records.

## 11. Hardware Integration Requirements

The intended Super80 firmware must integrate
the original hardware matrix with its native
startup and firmware implementations.

Required verification includes:

- Processor startup
- Memory initialization
- Physical memory addressing
- Graphics initialization
- Framebuffer addressing
- G64/GATC framebuffer integration
- Native executable loading
- BIOS execution
- Engine initialization
- Consolidated system diagnostics

Unverified physical addresses must remain
explicitly marked as unverified.

## 12. Archive Recovery Information

| Archive | Submitted Parts | Status |
|---|---:|---|
| FILE_00019 | 102/102 | Complete sequence |
| FILE_00021 | 102/102 | Complete sequence |
| FILE_00059 | 102/102 | Complete sequence |
| TOTAL | 306/306 | All numbered parts submitted |

Submission completeness does not establish
that every archive fragment has been verified,
reconstructed, or successfully compiled.

## 13. Current Firmware Limitations

Super80 sf v13 is not currently established
as a fully compiled or physically verified
replacement firmware.

Outstanding limitations include:

- Unresolved GPU09 dependency.
- Incomplete REDUCT_LD linking.
- Outstanding native BISRV regeneration.
- Unverified physical framebuffer integration.
- Unverified physical sf startup.
- Incomplete source provenance.

## 14. Hardware Safety Warning

**DO NOT FLASH THE EXPERIMENTAL BISRV.ASD
ONTO PHYSICAL sf HARDWARE YET.**

The experimental BISRV must not be flashed
until binary, startup, memory, and hardware
verification requirements have been satisfied.

A recovered binary is not necessarily a working
or compatible replacement BIOS.

Successful SHA-256 verification establishes
binary integrity against its reference hash,
not hardware compatibility or correct execution.

## 15. Latest Firmware Version

```text
==================================================
              SUPER80 sf
==================================================

FIRMWARE VERSION:          V13
BIOS IMAGE:                BISRV.ASD
TARGET PLATFORM:           sf
TARGET ARCHITECTURE:       MIPS32
SOURCE BASE:               GES80 V0.81
PREVIOUS FIRMWARE:         SUPER80 V12 SPMS

RESTORED SOURCE PATHS:     1534
INTEGRATION ZIP ENTRIES:   1540
SOURCE ZIP ENTRIES:        1507
PROVENANCE OUTSTANDING:    278

COROM BISRV RECOVERY:      PASS
COROM SHA-256:             PASS
HISTORICAL ELF RECOVERY:   PASS
ARCHIVE INTEGRITY:         PASS

GPU09 COMPILATION:         UNRESOLVED
REDUCT_LD LINKING:         OUTSTANDING
NATIVE BISRV GENERATION:   OUTSTANDING
PHYSICAL FRAMEBUFFER:      UNVERIFIED
PHYSICAL sf BOOT:      UNVERIFIED

RELEASE CLASSIFICATION:

          SOURCE INTEGRATION CANDIDATE

       NOT A VERIFIED FLASHABLE RELEASE

==================================================
```

## 16. Next Development Milestone

Complete Super80 sf v13 by resolving
existing dependencies without replacing
the original engine implementations.

The next development milestone requires:

- GPU09 native compilation.
- REDUCT_LD executable linking.
- Native ELF generation.
- Native BISRV.ASD generation.
- Consolidated verification.
- Physical sf hardware verification.
- Final firmware and source distribution.

## 17. Documentation Sources

- Super200 project development records.
- Combine Reduction ROM Chats.
- Super80 sf v13 integration report.
- Historical GES80 source recovery records.

## 18. Final Release Statement

Super80 sf v13 is the latest documented
firmware version as of January 1, 2027.

The accessible source consolidation has been
completed, but the full native executable
build and physical hardware verification
remain outstanding.

---

**SUPER80 sf V13**

**BISRV BIOS / REDUCTION ROM / GES80 / SPMS**

**END OF README.md**

```text
==================================================
              SUPER80 SF2000
==================================================

FIRMWARE VERSION:          V13
BIOS IMAGE:                BISRV.ASD
TARGET PLATFORM:           SF2000
TARGET ARCHITECTURE:       MIPS32
SOURCE BASE:               GES80 V0.81
PREVIOUS FIRMWARE:         SUPER80 V12 SPMS

RESTORED SOURCE PATHS:     1534
INTEGRATION ZIP ENTRIES:   1540
SOURCE ZIP ENTRIES:        1507
PROVENANCE OUTSTANDING:    278

COROM BISRV RECOVERY:      PASS
COROM SHA-256:             PASS
HISTORICAL ELF RECOVERY:   PASS
ARCHIVE INTEGRITY:         PASS

GPU09 COMPILATION:         UNRESOLVED
REDUCT_LD LINKING:         OUTSTANDING
NATIVE BISRV GENERATION:   OUTSTANDING
PHYSICAL FRAMEBUFFER:      UNVERIFIED
PHYSICAL SF2000 BOOT:      UNVERIFIED

RELEASE CLASSIFICATION:

          SOURCE INTEGRATION CANDIDATE

       NOT A VERIFIED FLASHABLE RELEASE

==================================================
```

## 16. Next Development Milestone

Complete Super80 SF2000 v13 by resolving
existing dependencies without replacing
the original engine implementations.

The next development milestone requires:

- GPU09 native compilation.
- REDUCT_LD executable linking.
- Native ELF generation.
- Native BISRV.ASD generation.
- Consolidated verification.
- Physical SF2000 hardware verification.
- Final firmware and source distribution.

## 17. Documentation Sources

- Super200 project development records.
- Combine Reduction ROM Chats.
- Super80 SF2000 v13 integration report.
- Historical GES80 source recovery records.

## 18. Final Release Statement

Super80 SF2000 v13 is the latest documented
firmware version as of January 1, 2027.

The accessible source consolidation has been
completed, but the full native executable
build and physical hardware verification
remain outstanding.

---

**SUPER80 SF2000 V13**

**BISRV BIOS / REDUCTION ROM / GES80 / SPMS**

**END OF README.md**
Super80 bisrv.asd bios.

SUPER80™
GES80 SYSTEM-ON-CHIP ARCHITECTURE

COPYRIGHT AND LICENSING DECLARATION

Copyright © 2026 Maximillian C Smith
Super80™ and GES80 Project.

CREATIVE COMMONS LICENSE

Attribution-NonCommercial-NoDerivatives
4.0 International (CC BY-NC-ND 4.0)

1. SCOPE OF COPYRIGHT

This copyright notice applies to original
copyrightable materials owned by the licensor
associated with the Super80™ project, including:

- GES80 architecture documentation
- TAMA-PAM16 documentation
- Original semiconductor design files
- Original firmware and source code
- Engineering specifications
- Mechanical design drawings
- Manufacturing documentation
- Product illustrations
- Technical manuals

2. ATTRIBUTION (BY)

Redistribution must retain appropriate credit
to the original copyright holder, the Super80™
project designation, applicable copyright
notices and a reference to this license.

3. NONCOMMERCIAL (NC)

The licensed materials may not be used for
commercial purposes under this public license.

Commercial licensing arrangements require
separate authorization from the relevant
rights holder.

4. NO DERIVATIVES (ND)

Unmodified licensed materials may be copied
and redistributed for noncommercial purposes.

Modified or derivative versions may not be
distributed under this license.

Private noncommercial adaptations are
permitted under the applicable CC terms.

5. HISTORICAL DESIGN AND PRIOR ART

Super80™ represents an independently developed
gaming system based on the GES80 architecture.

Historical controller configurations and
previously disclosed technical conventions
are referenced as potential prior art.

No exclusive copyright is claimed over
public-domain materials, historical functional
conventions or third-party intellectual
property.

6. PRODUCT IDENTITY

Super80™ identifies the GES80-based handheld
gaming system and its associated original
product materials.

The Creative Commons license does not grant
trademark, patent or semiconductor mask
work rights.

7. THIRD-PARTY MATERIALS

This license does not extend to third-party
game ROMs, trademarks, copyrighted firmware,
proprietary artwork or other materials not
owned or controlled by the licensor.

Super80™ is an independent project and does
not claim affiliation with Nintendo.

8. COPYRIGHT PUBLICATION

Original copyrightable works published through
authorized servers, repositories and digital
distribution platforms retain their applicable
copyright protections.

Applicable protections include Title 17 of
the United States Code and the Digital
Millennium Copyright Act of 1998.

9. DISCLAIMER

Materials are provided as available, without
warranties, subject to the official license
terms and applicable law.

10. GOVERNING LICENSE

The official Creative Commons
Attribution-NonCommercial-NoDerivatives
4.0 International license governs the
licensed materials.

License:
https://creativecommons.org/licenses/by-nc-nd/4.0/

Legal Code:
https://creativecommons.org/licenses/by-nc-nd/4.0/legalcode

SUPER80™
GES80 SYSTEM-ON-CHIP
TAMA-PAM16 ARCHITECTURE

Copyright © 2026 Max C Smith

CC BY-NC-ND 4.0 INTERNATIONAL

All rights not granted under the applicable
license or applicable law are reserved.
