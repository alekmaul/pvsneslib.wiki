The SNES cartridge decides how its ROM appears in the 24-bit address space of the CPU. PVSnesLib supports the three usual mappings, **LoROM**, **HiROM** and **ExHiROM**, each one in **SlowROM** or **FastROM** speed.  

You only choose the mapping and the speed in your **Makefile**: the C source code stays exactly the same.  

## LoROM, HiROM and ExHiROM

| Mapping | Makefile | ROM size | ROM seen at | SRAM used by PVSnesLib |
|---|---|---|---|---|
| LoROM (mode 20) | default | up to 4 MB | $00-$7D and $80-$FF, $8000-$FFFF (32 KB per bank) | $70:0000 |
| HiROM (mode 21) | `HIROM=1` | up to 4 MB | $40-$7D and $C0-$FF, $0000-$FFFF (64 KB per bank) | $30:6000 |
| ExHiROM (mode 25) | `EXHIROM=1` | more than 4 MB, up to 8 MB | first 4 MB at $C0-$FF, next 4 MB at $40-$7D | $B0:6000 |

Banks $7E and $7F are always the WRAM of the SNES (128 KB), whatever the mapping: these banks never show the ROM.  

### LoROM

In LoROM mode, the ROM is always mapped in the upper half of each bank ($8000 - $FFFF), thus 32 KB per chunk. 32 KB * $80 banks == 4 MB.  

The banks $00 - $7D hold continuous data, as well as banks $80 - $FF.  

LoROM basically means that the address line A15 is ignored by the cartridge, so the lower half of the system banks ($00 - $3F) stays free for the WRAM mirror and the hardware registers. Smaller ROMs use this model.  

### HiROM

HiROM does not use $80 banks of 32 KB, but $40 banks of 64 KB. 64 KB * $40 banks == 4 MB. The banks $40 - $7D (address $0000 - $FFFF) hold continuous data, as well as banks $C0 - $FF.  

HiROM also creates mappings in banks $00 - $3F and $80 - $BF: their lower half is already used by the system (WRAM mirror and hardware registers), but their upper half ($8000 - $FFFF) shows the upper half of the corresponding 64 KB bank of the ROM.  

SRAM on the cartridge is mapped into the banks $20 - $3F, address $6000 - $7FFF, in 8 KB chunks.  

### ExHiROM

ExHiROM extends HiROM to ROMs bigger than 4 MB, up to 8 MB. The ROM is split in two halves that the CPU does not see in the same place:  

- the **first 4 MB** (ROM banks 0 to 63) are seen at banks **$C0 - $FF** (and their upper halves also at $80 - $BF),  
- the **next 4 MB** (ROM banks 64 to 125) are seen at banks **$40 - $7D** (and their upper halves also at $00 - $3D).  

The SNES starts at $00:8000 - $FFFF, which shows ROM bank 64 in ExHiROM. That is why the ROM header and the interrupt vectors are at $40FFC0 in the ROM file (copied at $FFC0 by the linker), and why the boot code and the VBlank interrupt of PVSnesLib live in ROM bank 64.  

SRAM on the cartridge is mapped into the banks $80 - $BF, address $6000 - $7FFF.  

## FastROM

SNES games can run with a SlowROM (2.68 MHz, 200 ns) or a FastROM (3.58 MHz, 120 ns) cartridge. FastROM allows the SNES CPU to read data and opcodes from the ROM 33.58% faster.  

The fast speed is only used for the ROM seen at banks $80 - $FF, and only if the value at address $420D (hardware register) is set to 1. PVSnesLib sets it at start when your project uses FastROM.  

Depending on the game, FastROM will make it run about 10% - 33% faster. It depends on how often the game reads the ROM, since the other components keep the same speed: WRAM @ 2.68 MHz, PPU @ 3.58 MHz, DMA @ 2.68 MHz and SRAM @ 2.68 MHz.  

## Using the mappings with PVSnesLib

PVSnesLib is shipped with a full set of lib binaries in 6 configurations, in the **pvsneslib/lib** folder:  

| Configuration | Folder | Sections of the lib |
|---|---|---|
| LoROM - SlowROM | LoROM_SlowROM | default, .BASE $00 |
| LoROM - FastROM | LoROM_FastROM | .BASE $80 |
| HiROM - SlowROM | HiROM_SlowROM | core sections .BASE $00 ORG $8000, everything else .BASE $40 |
| HiROM - FastROM | HiROM_FastROM | core sections .BASE $80 ORG $8000, everything else .BASE $C0 |
| ExHiROM - SlowROM | ExHiROM_SlowROM | boot code and VBlank .BASE $00 in ROM bank 64, core sections .BASE $80 ORG $8000, everything else .BASE $C0 |
| ExHiROM - FastROM | ExHiROM_FastROM | same as ExHiROM - SlowROM, $420D set to 1 at start |

`snes_rules` chooses the right lib folder, the right options of the **816-tcc** compiler (**-H** for HiROM, **-F** for FastROM, **-X** for ExHiROM) and the right header keywords from the variables of your Makefile.  

To use HiROM, add it to your Makefile, before including **snes_rules**:  
```bash
HIROM=1
```

To use ExHiROM, add it to your Makefile, with the number of 64 KB banks of your ROM (at least **65**, as the header is in ROM bank 64):  
```bash
EXHIROM=1
ROMBANKS=66
```

To use FastROM, with any of the 3 mappings, add:  
```bash
FASTROM=1
```

>[!NOTE]
>`hdr.asm`, which is generated automatically since **v4.6** of PVSnesLib, doesn't need to change between LoROM/HiROM/ExHiROM or Slow/FastROM projects.  
>`snes_rules` picks the right `LOROM/HIROM/EXHIROM` and `SLOWROM/FASTROM` header keywords from these same `HIROM`/`EXHIROM`/`FASTROM` variables automatically.  

The actual bank-mapping differences are handled with **.BASE** in the library (crt0_snes.asm and the other sources), not in the header.  

### Assembly files: .BASE and RAM sections

If you allocate a RAM variable inside an assembly file, you will need to reset the **.base** to **0** before the **.ramsection**, or else the memory will be allocated to the wrong bank.  

For example, without the **.base 0**, the memory could be erroneously allocated to bank **$be** if **.base** is **$40** (SlowROM HiROM) or **$13e** if **.base** is **$c0** (FastROM HiROM, ExHiROM).  

```bash
.base 0
.ramsection "asm_vars" BANK $7e SLOT 2
   asm_variable:    dw
.ends
```

You will need to restore **.base** to **$80/$40/$c0** (depending on the mapping) if you add code or data after the **.ramsection**.  

### ExHiROM: the two halves of the ROM

With ExHiROM, keep in mind the two halves of the ROM:  

- your C code, the library and the **superfree** sections of your **data.asm** files go in the **first 4 MB** (ROM banks 0 to 63). The generated `hdr.asm` already sets **.BASE $C0** for them, nothing to change,  
- if you put data in the **second half** (ROM bank 64 and more), you have to set **.BASE $00** yourself, as these banks are seen at $40 - $7D.  

```bash
.include "hdr.asm"

; data in the second half of the ROM: bank 65 is seen at $41:0000
.BANK 65
.ORG 0
.BASE $00
.SECTION ".highdata" FREE
hightext:
.db "TEXT IN THE SECOND HALF", 0
.ENDS
```

ROM bank 64 already holds the header, the boot code and the VBlank interrupt of PVSnesLib: use it only if you know there is enough room left.  

### SRAM

The SRAM functions of the console module (`consoleCopySram`, `consoleLoadSram`...) use the right SRAM bank for each mapping ($70:0000, $30:6000 or $B0:6000).  

Declare the size of the SRAM in your Makefile. To have it saved by the battery (and by the emulators in a .srm file), also use a cartridge type with a battery:  
```bash
SRAMSIZE=01
CARTRIDGETYPE=02
```

### Music and sound effects

With HiROM and ExHiROM, the sound bank must be converted for 64 KB banks (option **-i** of **smconv**). `snes_rules` adds it automatically when **HIROM** or **EXHIROM** is set, you don't need to change **SMCONVFLAGS**.  

With ExHiROM, keep the sound bank in the first 4 MB: the bank number given with **-b** must be lower than 64.  

## memory_mapping example to help you with coding

In this example, all the source code is in the **src** directory. It consists of only one file **memory_mapping.c**.  

We declared that we are using FastROM and HiROM in the **Makefile**, just before including **snes_rules**:  
```bash
# Tell the compiler to export a Mode 21 (HiROM) memory mapped ROM
HIROM=1
# Tell the compiler to use FastROM.
# $420D reg is enabled on start and reset, nmi and vectors jumps with an offset of $80 banks
FASTROM=1

include ${PVSNESLIB_HOME}/devkitsnes/snes_rules
```

That's all, the source code is exactly the same as a LoROM/SlowROM source code.  

## exhirom example

The **systems/exhirom** example builds a ROM of 66 banks (4 MB + 128 KB) and checks the three points specific to ExHiROM:  

- a text in the first 4 MB (bank $C2) and a text in the second half (bank $41), both read from C,  
- numbers and strings displayed with `consoleDrawText`, which uses the constants of the library,  
- the SRAM at $B0:6000: the number of starts is saved, and must increase each time you restart the game in your emulator.  

```bash
export ROMNAME := exhirom

# ExHiROM: more than 4 MB. Bank 65 is used by data.asm, so 66 banks at least
export EXHIROM  := 1
export ROMBANKS := 66
export SRAMSIZE := 01
export CARTRIDGETYPE := 02

include ${PVSNESLIB_HOME}/devkitsnes/snes_rules
```

## Checking the mapping in an emulator

You can see FastROM and HiROM support in **no$snes** emulator with **F10** key:  
![fasthi_1](https://github.com/alekmaul/pvsneslib/assets/2528347/c2ace721-19dc-4a1f-a958-0f17c58ef7d2)

And also with menu **Windows/Cart Profile**:  
![fasthi_2](https://github.com/alekmaul/pvsneslib/assets/2528347/779a6226-4ef1-4577-9bf1-1b3c9b91d976)

You can see FastROM, HiROM and ExHiROM support in **Mesen** with menu **Tools/Log Window**:  
![fasthi_3](https://github.com/alekmaul/pvsneslib/assets/2528347/5442900e-4a13-40de-b8f8-31311662d405)

You can also check the map mode byte of the header, at $FFD5 in the CPU memory: **$20** LoROM, **$21** HiROM, **$25** ExHiROM, plus **$10** for FastROM (for example **$35** for ExHiROM - FastROM).  

Some parts of this article are from https://en.wikibooks.org/wiki/Super_NES_Programming/SNES_memory_map#LoROM.
