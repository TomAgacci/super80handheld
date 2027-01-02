# super80handheld
Super80(tm) an authorized gameplayer handheld for manufacturing.

I've included the firmware candidate for the former board for the H1512 chip with Mali 400/900mhz. It is a really fast, unlocked
chip to be tested with the firmware before manufacturing an entire GES80 chip. The firmware includes GES80 architecture and
the unfinished emulators serve as a building block to enter the rest of the matrix and alter the bisrv.asd file. It shouldn't be too hard
and the GES80 chip is theoretically the same capability.

No git h1512 source or data files from any game consoles were used.

# SUPER80 sf FIRMWARE
## BISRV BIOS / REDUCTION ROM

Version:       13
Platform:      sf
Architecture:  MIPS32 target
Release:       Integration Candidate
BIOS:          BISRV.ASD
Date:          January 1, 2027

==================================================
1. PROJECT DESCRIPTION
==================================================

Super80 is an experimental consolidated firmware
project targeting the sf handheld platform.

The project combines the GES80 engine architecture,
Reduction ROM, SPMS firmware, graphics engines,
processor systems, and hardware integration into
a unified firmware environment.

Super80 v13 continues development from GES80 v0.81
and Super80 v12 SPMS.

==================================================
2. BISRV BIOS
==================================================

BISRV.ASD is the designated BIOS binary for the
Super80 firmware project.

The intended BIOS responsibilities include:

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

==================================================
3. FIRMWARE COMPONENTS
==================================================

SPMS
    System firmware integration.

REDUCT ROM / REDUCT_LD
    Reduction ROM and executable integration.

H1512
    Assembler component.

GES80
    NES and SNES engine integration.

G64 / GATC
    Graphics and framebuffer integration.

MR138
    Existing engine component.

ECTO
    Existing engine component.

DEATH METAL
    Reduction engine component.

ZERO CIRCLE
    Existing project component.

GPU09
    Graphics engine compilation target.

GPU11
    Graphics engine component.

CPU11
    Processor engine component.

CPU12
    Processor engine component.

All original implementations must be preserved.
Unverified hardware dependencies must remain
explicitly marked in the integration matrix.

==================================================
4. DEVELOPMENT LINEAGE
==================================================

GES80 v0.80
GES80 v0.81
Super80 v12 SPMS
Super80 sf v13 Integration Candidate

Version 13 consolidates accessible historical
source material and existing binary artifacts.

==================================================
5. V13 INTEGRATION RESULTS
==================================================

Original source paths restored:       1534
Integration ZIP entries:              1540
Source ZIP entries:                   1507
Missing provenance entries:            278

ZIP integrity checks:                 PASS
Original COROM BISRV SHA-256:          PASS
Historical native ELF recovery:       PASS
V13 integration matrix:               INCLUDED

GPU09 native compilation:             UNRESOLVED
REDUCT_LD executable linking:         OUTSTANDING
Native BISRV regeneration:            OUTSTANDING
Physical sf startup:              UNVERIFIED

==================================================
6. DISTRIBUTION FILES
==================================================

super80sfv.13_INTEGRATION_CANDIDATE.zip

super80sfv.13_SOURCE.zip

GES80_SPMS_Master_Integration_Matrix_v13.csv

v13_build_report.txt

==================================================
7. BUILD COMPLETION REQUIREMENTS
==================================================

[ ] Resolve ges80_demo dependency.
[ ] Complete GPU09 native compilation.
[ ] Complete REDUCT_LD linking.
[ ] Generate updated native ELF.
[ ] Generate updated BISRV.ASD.
[ ] Verify binary integrity.
[ ] Verify physical hardware addresses.
[ ] Verify G64/GATC physical framebuffer.
[ ] Execute consolidated verification suite.
[ ] Verify physical sf startup.
[ ] Update integration matrix.
[ ] Package final firmware and original sources.

==================================================
8. HARDWARE SAFETY
==================================================

The experimental BISRV.ASD must not be flashed
onto physical sf hardware until binary,
startup, memory and hardware verification
requirements have been satisfied.

A recovered binary is not necessarily a working
or compatible replacement BIOS.

==================================================
9. SOURCE PRESERVATION
==================================================

Preserve original source paths.
Preserve original hardware matrix values.
Preserve existing verification statuses.
Preserve original engine implementations.
Resolve outstanding dependency cells.
Do not substitute fabricated hardware addresses.
Do not introduce external Git repositories.

==================================================
10. RELEASE STATUS
==================================================

SUPER80 sf V13

SOURCE INTEGRATION CANDIDATE

NOT A VERIFIED FLASHABLE FIRMWARE RELEASE.

==================================================
END OF README
==================================================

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
