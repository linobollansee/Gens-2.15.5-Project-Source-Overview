# Gens 2.15.5 Project Source Overview

## 1. Scope

This document provides a technical description of the Gens 2.15.5 source tree.
It is based on the files present in this checkout. The project is a Linux port
of Gens that emulates Sega Genesis/Mega Drive hardware and extends that core
to Sega CD/Mega CD and 32X systems.

The executable is a C and NASM application with GTK+ 2 and SDL 1.2 integration.
The source is organized around:

- a process and event-loop layer;
- a system-coordination layer;
- CPU, memory, video, sound, and I/O emulation components;
- platform adapters;
- file-format and state-management utilities;
- a GTK user interface;
- GNU Autotools build definitions.

The source uses legacy C conventions, global state, fixed-size buffers,
function pointers, and hand-written assembly. These characteristics are part
of the implementation and must be considered when modifying the code.

## 2. System Architecture

### 2.1 Runtime layers

The runtime can be divided into four layers.

1. **Application layer**
   - `src/gens/emulator/g_main.c` owns `main()`.
   - It initializes GTK and SDL, loads configuration, processes command-line
     arguments, and owns the application loop.
   - It selects idle, BIOS, logo, paused, or emulator-frame behavior.

2. **System-coordination layer**
   - `src/gens/emulator/gens.c` initializes and resets Genesis, Sega CD, and
     32X systems.
   - It calculates NTSC/PAL timing, resets CPUs and hardware, and selects the
     frame function for the active system.
   - `src/gens/emulator/ui_proxy.c` translates UI actions into emulator state
     changes.

3. **Hardware-emulation layer**
   - CPU cores execute 68000, SH2, and Z80 instructions.
   - Memory handlers route CPU accesses to ROM, RAM, registers, and device
     callbacks.
   - VDP components maintain video registers and render scanlines.
   - Sound components emulate YM2612, PSG, PCM, and PWM devices.
   - Sega CD components emulate the CD controller and disc behavior.

4. **Platform and utility layer**
   - `src/gens/sdllayer/` adapts input, video, and audio to SDL.
   - `src/gens/gtkui/` constructs menus and dialogs and handles GTK callbacks.
   - `src/gens/util/` loads formats, saves states, applies patches, captures
     screenshots, and records or plays audio.
   - `src/gens/port/` supplies timing and platform helpers.

### 2.2 Data flow

The primary runtime data flow is:

```text
GTK/SDL event
    -> g_main.c event handling
    -> emulator control or UI proxy
    -> selected system frame function in gens.c
    -> CPU execution and hardware callbacks
    -> VDP line rendering and sound generation
    -> SDL drawing/audio adapters
    -> host display and audio device
```

ROM loading follows a separate path:

```text
GTK callback or command-line argument
    -> Open_Rom() in util/file/rom.c
    -> format detection
    -> raw/ZIP/GZ/CHD loader
    -> ROM metadata and memory initialization
    -> Init_Genesis(), Init_SegaCD(), or Init_32X()
```

## 3. Startup and Main Loop

The process entry point is `main()` in
`src/gens/emulator/g_main.c`.

The startup sequence is:

1. `Init_Genesis_Bios()` loads the configured Genesis BIOS when available.
2. `InitParameters()` creates `~/.gens`, loads `gens.cfg`, builds language
   strings, initializes configuration values, and initializes the CD driver.
3. `parseArgs()` parses command-line options.
4. GTK is initialized and `create_gens_window()` constructs the main window.
5. `Init()` initializes SDL timer, video, joystick, and CD-ROM subsystems,
   initializes CPU cores, initializes sound chips, and configures input.
6. `Open_Rom()` loads a ROM supplied by the command line.
7. The application loop processes pending GTK events, polls SDL events, and
   dispatches one of the active runtime paths.
8. On termination, configuration is saved and `End_All()` releases resources.

The application loop has the following branches:

- Active Genesis, Sega CD, or 32X system: execute the selected frame function.
- Paused system: render the current VDP state and wait.
- GYM playback: run the GYM player.
- No game: run the configured logo/effect or BIOS frame.
- Debug mode: update the debug display.

The loop uses `Gens_Running`, `Active`, `Paused`, `Genesis_Started`,
`SegaCD_Started`, `_32X_Started`, and `Debug` as state gates.

## 4. Frame Execution

The active system sets `Update_Frame` and `Update_Frame_Fast` in `gens.c`.
The SDL drawing layer invokes the selected function through these pointers.

The normal mappings are:

- Genesis: `Do_Genesis_Frame()`
- 32X: `Do_32X_Frame()`
- Sega CD: `Do_SegaCD_Frame()` or the cycle-accurate variant
- Fast/skipped frame: the corresponding `*_No_VDP()` function

A normal frame executes CPU cycles, updates timers and interrupts, advances the
VDP, renders visible scanlines, and generates sound. The cycle counters
`CPL_M68K`, `CPL_S68K`, `CPL_Z80`, `CPL_MSH2`, and `CPL_SSH2` determine the
work allocated to each CPU during a frame.

The frame path is:

```text
Update_Emulation()
    -> Update_Frame()
    -> CPU execution and hardware callbacks
    -> VDP rendering
    -> sound generation
    -> Flip()
    -> SDL/OpenGL presentation
```

`Update_Frame_Fast()` omits the full VDP render and is used for frame skipping
or fast execution paths.

## 5. Emulator Components

### 5.1 68000 CPU

The main and Sega CD sub-68000 CPUs are provided by the Starscream library in
`src/starscream/`. `src/gens/gens_core/cpu/68k/cpu_68k.c` connects the
Starscream contexts to Gens memory callbacks.

The main CPU context is `Context_68K`. The Sega CD sub-CPU uses a separate
Starscream context and is initialized through `S68K_Init()`.

The CPU core provides:

- register contexts;
- instruction execution;
- cycle accounting;
- interrupt handling;
- reset behavior;
- memory read/write callback dispatch.

### 5.2 SH2 CPU

The 32X system uses two SH2 contexts:

- `M_SH2`, the master SH2;
- `S_SH2`, the slave SH2.

`sh2.c` creates the opcode table and initializes the SH2 core. `sh2a.asm`
contains the instruction execution engine. `cpu_sh2.c` maps Gens memory and
32X hardware callbacks into the SH2 contexts.

### 5.3 Z80 CPU

The Z80 core is implemented in `z80.asm` with context and API declarations in
`z80.h`. `cpu_z80.c` connects the Z80 to Genesis/Sega CD memory and sound
hardware. The Z80 executes the sound program and controls the YM2612.

### 5.4 Memory maps

Memory handlers are the hardware-routing layer. A CPU issues a byte, word, or
long read/write, and the handler determines whether the address refers to:

- ROM;
- work RAM;
- save RAM;
- Sega CD program or word RAM;
- 32X ROM or RAM;
- VDP registers;
- controller I/O;
- sound registers;
- CD controller registers;
- 32X hardware registers.

The main memory implementation is in `mem_m68k.asm`. Sega CD and 32X
extensions are included from `mem_m68k_cd.inc` and `mem_m68k_32x.inc`.
Separate assembly files implement the sub-68000, SH2, and Z80 maps.

### 5.5 VDP

The VDP layer maintains:

- VRAM, CRAM, and VSRAM;
- register state;
- DMA state;
- current scanline;
- visible-line count;
- sprite tables;
- palette and rendered-screen buffers.

`vdp_io.asm` implements register access and DMA. `vdp_rend.asm` renders
Genesis/Mega Drive scanlines. `vdp_32x.asm` implements 32X VDP behavior.

### 5.6 Sound

The sound subsystem consists of:

- YM2612 FM synthesis;
- PSG tone/noise synthesis;
- Sega CD PCM synthesis;
- 32X PWM synthesis;
- SDL audio mixing;
- WAV and GYM output utilities.

Sound chips produce internal samples. `g_sdlsound.c` initializes SDL audio,
mixes or forwards samples, and manages audio timing.

### 5.7 Sega CD

Sega CD emulation combines:

- a sub-68000 CPU;
- Sega CD program and word RAM;
- LC89510 CD controller behavior;
- CD command/status processing;
- track and timing state;
- ISO/CUE/ZIP/file-backed disc reading;
- PCM and CDDA audio;
- BIOS ROM loading;
- backup RAM.

`cd_sys.c` owns CD command and status state. `lc89510.c` implements CD
controller register behavior. `cd_file.c` reads disc image data.
`cdda_mp3.c` routes MP3 CDDA decoding into the CD audio buffer.

### 5.8 32X

32X emulation combines:

- the main 68000;
- a master SH2 and slave SH2;
- 32X ROM/RAM mappings;
- 32X VDP/frame-buffer state;
- PWM sound;
- 32X BIOS ROMs.

`Init_32X()` loads and validates the three required BIOS files, initializes
the CPUs and 32X hardware, and assigns the 32X frame functions.

## 6. Frontend and Platform Integration

### 6.1 GTK

The GTK UI is constructed from generated C code in
`src/gens/gtkui/glade/interface.c`. The `gens.glade` file is the UI definition
source, while `gens.gladep` stores project metadata.

`callbacks.c` handles menu actions. The callbacks call emulator functions
such as `Open_Rom()`, `Init_SegaCD()`, `Save_State()`, `Load_State()`,
`Set_Render()`, and `sync_gens_ui()`.

`support.c` supplies widget lookup, image loading, file chooser dialogs,
message boxes, and common GTK helpers.

### 6.2 SDL

`g_sdldraw.c` manages SDL/OpenGL drawing, frame presentation, and the
selected frame callback. `g_sdlinput.c` collects keyboard and joystick state.
`g_sdlsound.c` initializes SDL audio and manages the audio buffer.

The SDL layer is a platform adapter; the hardware-emulation code does not
normally call SDL directly.

### 6.3 Configuration

Configuration is stored in `~/.gens/gens.cfg`. `port.c` supplies the
configuration parser and writer. The configuration file contains sections and
key/value entries for directories, BIOS paths, rendering, sound, input,
timing, and emulator options.

The language file is `~/.gens/language.dat`. `g_main.c` parses language
section names and uses the configured language selection.

## 7. File and State Utilities

### 7.1 ROM loading

`util/file/rom.c` performs:

- format detection;
- raw ROM loading;
- ZIP and GZ extraction;
- CHD image access;
- ROM metadata parsing;
- BIOS loading;
- checksum correction;
- IPS patch application;
- recent-ROM tracking.

The `Rom` structure in `rom.h` contains Genesis header fields such as console
name, ROM name, version, checksum, I/O support, RAM range, and country data.

### 7.2 Save states

`util/file/save.c` serializes emulator state. It imports and exports:

- main 68000 state;
- sub-68000 state;
- Z80 state;
- VDP state;
- RAM and ROM state;
- Sega CD hardware state;
- 32X SH2 state;
- sound and timing state.

The state buffer and file format are declared in `save.h`.

### 7.3 Other utilities

- `ggenie.c` parses and applies Game Genie codes.
- `scrshot.c` captures the current frame.
- `gym.c` reads and plays GYM music files.
- `wave.c` writes WAV output.
- `unzip.c` supplies ZIP access.
- `chd.c` supplies CHD image access.

## 8. Build System

The project uses GNU Autotools.

The build chain is:

```text
configure.in + aclocal.m4
    -> configure
    -> Makefile

Makefile.am
    -> Makefile.in
    -> Makefile

src/gens/Makefile.am
    -> src/gens/Makefile.in
    -> src/gens/Makefile
```

`src/gens/Makefile.am` is the authoritative executable source manifest. It:

- lists C, header, assembly, and include files;
- defines NASM rules;
- defines include directories;
- links the Starscream main/sub-68000 objects;
- links SDL, GTK+, zlib, and the math library;
- creates the `gens` executable.

The build uses 32-bit ELF NASM output and x86 assembly. The project is not
portable to all architectures without changing the assembly and build rules.

## 9. Complete File Inventory

The following inventory covers all 232 files in the checkout. The file count
includes this document.

### 9.1 Root files

- `aclocal.m4`: generated Autoconf macro definitions.
- `AUTHORS`: project author and contributor list.
- `autom4te.cache/output.0`: cached Autotools output.
- `autom4te.cache/output.1`: cached Autotools output.
- `autom4te.cache/requests`: cached Autotools request data.
- `autom4te.cache/traces.0`: cached Autoconf trace data.
- `autom4te.cache/traces.1`: cached Autoconf trace data.
- `BUGS`: known bug and issue information.
- `compile`: generated compiler wrapper script.
- `config.guess`: generated host-system detection script.
- `config.h.in`: generated configuration-header template.
- `config.sub`: generated host/cpu validation script.
- `configure`: generated configure script.
- `configure.in`: Autoconf input.
- `COPYING`: license and copyright text.
- `depcomp`: generated dependency-compilation script.
- `gens.txt`: user-facing Gens documentation.
- `GENS-DEVS-README-FIRST.txt`: source-tree relocation and merge notes.
- `history.txt`: project history.
- `INSTALL`: generic installation instructions.
- `install-sh`: generated installation script.
- `Makefile.am`: top-level Automake input.
- `Makefile.in`: generated top-level Makefile template.
- `missing`: generated helper for missing build tools.
- `mkinstalldirs`: generated directory creation script.
- `PROJECT_SOURCE_OVERVIEW.md`: this source overview.
- `README`: Linux-port requirements and build instructions.
- `stamp-h.in`: generated configuration-header stamp template.

### 9.2 Pixmap files

- `pixmaps/2rightarrow.png`: GTK UI image.
- `pixmaps/binary.png`: GTK UI image.
- `pixmaps/bitmap1.png`: GTK UI image.
- `pixmaps/bmp00000.png`: GTK UI image.
- `pixmaps/bmp00001.png`: GTK UI image.
- `pixmaps/bmp00002.png`: GTK UI image.
- `pixmaps/bmp00003.png`: GTK UI image.
- `pixmaps/bmp00004.png`: GTK UI image.
- `pixmaps/bmp00005.png`: GTK UI image.
- `pixmaps/bmp00006.png`: GTK UI image.
- `pixmaps/cdrom2_unmount.png`: GTK UI image.
- `pixmaps/editcopy.png`: GTK UI image.
- `pixmaps/file_text.png`: GTK UI image.
- `pixmaps/filleclose.png`: GTK UI image.
- `pixmaps/folder_slin_open.png`: GTK UI image.
- `pixmaps/gens.ico`: Windows/Gens icon.
- `pixmaps/gens_big.bmp`: Gens bitmap image.
- `pixmaps/gens_small.bmp`: Gens small bitmap image.
- `pixmaps/gens_small.png`: Gens small PNG image.
- `pixmaps/Gens2.ico`: Gens 2 icon.
- `pixmaps/history.png`: GTK UI image.
- `pixmaps/kmix.png`: GTK UI image.
- `pixmaps/ksysguard.png`: GTK UI image.
- `pixmaps/Makefile.am`: pixmap installation manifest.
- `pixmaps/Makefile.in`: generated pixmap Makefile template.
- `pixmaps/memory.png`: GTK UI image.
- `pixmaps/Modem.png`: GTK UI image.
- `pixmaps/package_games.png`: GTK UI image.
- `pixmaps/package_settings.png`: GTK UI image.
- `pixmaps/password.png`: GTK UI image.
- `pixmaps/reload.png`: GTK UI image.
- `pixmaps/resource.png`: GTK UI image.
- `pixmaps/sonic.ico`: Sonic icon.
- `pixmaps/sonic2.ico`: Sonic 2 icon.
- `pixmaps/viewmag.png`: GTK UI image.
- `pixmaps/viewmag1.png`: GTK UI image.
- `pixmaps/xpaint.png`: GTK UI image.

### 9.3 Top-level source build files

- `src/Makefile.am`: source-tree build ordering for Starscream and Gens.
- `src/Makefile.in`: generated source-tree Makefile template.

### 9.4 Emulator application files

- `src/gens/emulator/g_main.c`: process entry point, initialization, event
  loop, and shutdown.
- `src/gens/emulator/g_main.h`: application globals and public functions.
- `src/gens/emulator/gens.c`: Genesis, Sega CD, and 32X initialization,
  reset, timing, and frame execution.
- `src/gens/emulator/gens.h`: system-level constants and function declarations.
- `src/gens/emulator/parse.c`: command-line option parsing.
- `src/gens/emulator/parse.h`: command-line option constants and declarations.
- `src/gens/emulator/ui_proxy.c`: emulator/UI state bridge and render selection.
- `src/gens/emulator/ui_proxy.h`: UI proxy declarations.

### 9.5 CPU integration files

- `src/gens/gens_core/cpu/68k/cpu_68k.c`: main/sub-68000 initialization and
  memory callback integration.
- `src/gens/gens_core/cpu/68k/cpu_68k.h`: 68000 integration declarations.
- `src/gens/gens_core/cpu/68k/star_68k.h`: Starscream API/type integration.
- `src/gens/gens_core/cpu/sh2/cpu_sh2.c`: master/slave SH2 integration.
- `src/gens/gens_core/cpu/sh2/cpu_sh2.h`: SH2 integration declarations.
- `src/gens/gens_core/cpu/sh2/sh2.c`: SH2 opcode-table construction and
  initialization.
- `src/gens/gens_core/cpu/sh2/sh2.h`: SH2 context, callbacks, and API.
- `src/gens/gens_core/cpu/sh2/sh2_io.inc`: SH2 I/O assembly definitions.
- `src/gens/gens_core/cpu/sh2/sh2a.asm`: SH2 instruction execution engine.
- `src/gens/gens_core/cpu/z80/cpu_z80.c`: Z80 memory and hardware integration.
- `src/gens/gens_core/cpu/z80/cpu_z80.h`: Z80 integration declarations.
- `src/gens/gens_core/cpu/z80/z80.asm`: Z80 instruction execution engine.
- `src/gens/gens_core/cpu/z80/z80.h`: Z80 context, callbacks, and API.

### 9.6 Memory files

- `src/gens/gens_core/mem/mem_m68k.asm`: main 68000 memory handlers.
- `src/gens/gens_core/mem/mem_m68k.h`: main 68000 memory declarations.
- `src/gens/gens_core/mem/mem_m68k_32x.inc`: 32X main-68000 memory extension.
- `src/gens/gens_core/mem/mem_m68k_cd.inc`: Sega CD main-68000 extension.
- `src/gens/gens_core/mem/mem_s68k.asm`: Sega CD sub-68000 memory handlers.
- `src/gens/gens_core/mem/mem_s68k.h`: sub-68000 memory declarations.
- `src/gens/gens_core/mem/mem_sh2.asm`: SH2 memory handlers.
- `src/gens/gens_core/mem/mem_sh2.h`: SH2 memory declarations.
- `src/gens/gens_core/mem/mem_z80.asm`: Z80 memory handlers.
- `src/gens/gens_core/mem/mem_z80.h`: Z80 memory declarations.

### 9.7 Video files

- `src/gens/gens_core/vdp/vdp_32x.asm`: 32X VDP implementation.
- `src/gens/gens_core/vdp/vdp_32x.h`: 32X VDP declarations.
- `src/gens/gens_core/vdp/vdp_io.asm`: VDP register/DMA implementation.
- `src/gens/gens_core/vdp/vdp_io.h`: VDP register and state declarations.
- `src/gens/gens_core/vdp/vdp_rend.asm`: Genesis/Mega Drive line renderer.
- `src/gens/gens_core/vdp/vdp_rend.h`: renderer declarations and buffers.

### 9.8 Sound files

- `src/gens/gens_core/sound/pcm.c`: Sega CD PCM implementation.
- `src/gens/gens_core/sound/pcm.h`: PCM declarations.
- `src/gens/gens_core/sound/psg.c`: PSG implementation.
- `src/gens/gens_core/sound/psg.h`: PSG declarations.
- `src/gens/gens_core/sound/pwm.asm`: 32X PWM implementation.
- `src/gens/gens_core/sound/pwm.h`: PWM declarations.
- `src/gens/gens_core/sound/ym2612.c`: YM2612 FM implementation.
- `src/gens/gens_core/sound/ym2612.h`: YM2612 declarations.

### 9.9 Graphics files

- `src/gens/gens_core/gfx/blit.asm`: optimized x86 blitters.
- `src/gens/gens_core/gfx/blit.h`: blitter declarations and function pointers.
- `src/gens/gens_core/gfx/blit2.c`: C-side blitter helpers.
- `src/gens/gens_core/gfx/gfx_cd.asm`: Sega CD graphics conversion.
- `src/gens/gens_core/gfx/gfx_cd.h`: Sega CD graphics declarations.
- `src/gens/gens_core/gfx/hq2x16.asm`: HQ2X filter implementation.
- `src/gens/gens_core/gfx/hqfilters.c`: C-side HQ filter support.

### 9.10 I/O and shared core files

- `src/gens/gens_core/io/io.asm`: controller I/O implementation.
- `src/gens/gens_core/io/io.h`: controller I/O declarations.
- `src/gens/gens_core/misc/misc.asm`: optimized shared helper routines.
- `src/gens/gens_core/misc/misc.h`: shared helper declarations.
- `src/gens/gens_core/nasmhead.inc`: shared NASM macros and definitions.

### 9.11 SDL adapter files

- `src/gens/sdllayer/g_sdldraw.c`: SDL/OpenGL drawing and frame presentation.
- `src/gens/sdllayer/g_sdldraw.h`: drawing and frame callback declarations.
- `src/gens/sdllayer/g_sdlinput.c`: keyboard and joystick input adapter.
- `src/gens/sdllayer/g_sdlinput.h`: input adapter declarations.
- `src/gens/sdllayer/g_sdlsound.c`: SDL audio initialization and mixing.
- `src/gens/sdllayer/g_sdlsound.h`: SDL audio declarations.

### 9.12 GTK UI files

- `src/gens/gtkui/glade/callbacks.c`: GTK menu callback implementations.
- `src/gens/gtkui/glade/callbacks.h`: GTK callback declarations.
- `src/gens/gtkui/glade/gens.glade`: Glade UI definition.
- `src/gens/gtkui/glade/gens.gladep`: Glade project metadata.
- `src/gens/gtkui/glade/interface.c`: generated GTK widget construction.
- `src/gens/gtkui/glade/interface.h`: generated interface declarations.
- `src/gens/gtkui/support.c`: GTK widget, chooser, image, and message helpers.
- `src/gens/gtkui/support.h`: GTK support declarations.

### 9.13 GTK UI resource files

- `src/gens/gtkui/glade/resource/2rightarrow.png`: UI resource image.
- `src/gens/gtkui/glade/resource/binary.png`: UI resource image.
- `src/gens/gtkui/glade/resource/bitmap1.png`: UI resource image.
- `src/gens/gtkui/glade/resource/bmp00000.png`: UI resource image.
- `src/gens/gtkui/glade/resource/bmp00001.png`: UI resource image.
- `src/gens/gtkui/glade/resource/bmp00002.png`: UI resource image.
- `src/gens/gtkui/glade/resource/bmp00003.png`: UI resource image.
- `src/gens/gtkui/glade/resource/bmp00004.png`: UI resource image.
- `src/gens/gtkui/glade/resource/bmp00005.png`: UI resource image.
- `src/gens/gtkui/glade/resource/bmp00006.png`: UI resource image.
- `src/gens/gtkui/glade/resource/cdrom2_unmount.png`: UI resource image.
- `src/gens/gtkui/glade/resource/editcopy.png`: UI resource image.
- `src/gens/gtkui/glade/resource/filleclose.png`: UI resource image.
- `src/gens/gtkui/glade/resource/folder_slin_open.png`: UI resource image.
- `src/gens/gtkui/glade/resource/gens_small.png`: UI resource image.
- `src/gens/gtkui/glade/resource/history.png`: UI resource image.
- `src/gens/gtkui/glade/resource/kmix.png`: UI resource image.
- `src/gens/gtkui/glade/resource/ksysguard.png`: UI resource image.
- `src/gens/gtkui/glade/resource/memory.png`: UI resource image.
- `src/gens/gtkui/glade/resource/Modem.png`: UI resource image.
- `src/gens/gtkui/glade/resource/package_games.png`: UI resource image.
- `src/gens/gtkui/glade/resource/package_settings.png`: UI resource image.
- `src/gens/gtkui/glade/resource/password.png`: UI resource image.
- `src/gens/gtkui/glade/resource/reload.png`: UI resource image.
- `src/gens/gtkui/glade/resource/resource.png`: UI resource image.
- `src/gens/gtkui/glade/resource/viewmag.png`: UI resource image.
- `src/gens/gtkui/glade/resource/viewmag1.png`: UI resource image.
- `src/gens/gtkui/glade/resource/xpaint.png`: UI resource image.

### 9.14 File utility files

- `src/gens/util/file/chd.c`: CHD image access implementation.
- `src/gens/util/file/chd.h`: CHD access declarations.
- `src/gens/util/file/ggenie.c`: Game Genie parser and patcher.
- `src/gens/util/file/ggenie.h`: Game Genie declarations.
- `src/gens/util/file/rom.c`: ROM/BIOS format detection and loading.
- `src/gens/util/file/rom.h`: ROM metadata and loader declarations.
- `src/gens/util/file/save.c`: save-state import/export implementation.
- `src/gens/util/file/save.h`: save-state declarations and format constants.
- `src/gens/util/file/unzip.c`: ZIP reading implementation.
- `src/gens/util/file/unzip.h`: ZIP reading declarations.

### 9.15 Graphics and sound utility files

- `src/gens/util/gfx/scrshot.c`: screenshot capture implementation.
- `src/gens/util/gfx/scrshot.h`: screenshot declarations.
- `src/gens/util/sound/gym.c`: GYM playback implementation.
- `src/gens/util/sound/gym.h`: GYM declarations.
- `src/gens/util/sound/wave.c`: WAV output implementation.
- `src/gens/util/sound/wave.h`: WAV output declarations.

### 9.16 Sega CD files

- `src/gens/segacd/cd_aspi.c`: hardware CD/ASPI support.
- `src/gens/segacd/cd_aspi.h`: ASPI declarations.
- `src/gens/segacd/cd_file.c`: disc image file reading.
- `src/gens/segacd/cd_file.h`: disc file declarations.
- `src/gens/segacd/cd_sys.c`: CD command, status, timing, and audio state.
- `src/gens/segacd/cd_sys.h`: CD state and command declarations.
- `src/gens/segacd/cdda_mp3.c`: MP3 CDDA decoding and buffer delivery.
- `src/gens/segacd/cdda_mp3.h`: CDDA decoder declarations.
- `src/gens/segacd/lc89510.c`: LC89510 CD controller implementation.
- `src/gens/segacd/lc89510.h`: LC89510 declarations.

### 9.17 MP3 decoder files

- `src/gens/mp3_dec/common.c`: MP3 decoder common structures and helpers.
- `src/gens/mp3_dec/dct64_i386.c`: i386 DCT64 decoding routine.
- `src/gens/mp3_dec/decode_i386.c`: i386 decoding routine.
- `src/gens/mp3_dec/huffman.h`: Huffman tables and declarations.
- `src/gens/mp3_dec/interface.c`: MP3 decoder interface.
- `src/gens/mp3_dec/layer3.c`: MPEG Layer III decoder.
- `src/gens/mp3_dec/mpg123.h`: decoder API declarations.
- `src/gens/mp3_dec/mpglib.h`: decoder internal declarations.
- `src/gens/mp3_dec/tabinit.c`: decoder table initialization.

### 9.18 Netplay files

- `src/gens/netplay/.dirstamp`: build-directory timestamp marker.
- `src/gens/netplay/ccnet.c`: network client connection implementation.
- `src/gens/netplay/ccnet.h`: network client declarations.
- `src/gens/netplay/net.c`: networking helper implementation.
- `src/gens/netplay/net.h`: networking helper declarations.

The netplay source is not included in `src/gens/Makefile.am` and is not linked
into the current executable.

### 9.19 Port files

- `src/gens/port/port.c`: Unix/portable directory, timing, and configuration
  helpers.
- `src/gens/port/port.h`: portable helper declarations.
- `src/gens/port/timer.c`: timer implementation.
- `src/gens/port/timer.h`: timer declarations.

### 9.20 Debug files

- `src/gens/debug/debug.c`: debug-state coordination.
- `src/gens/debug/debug.h`: debug-state declarations.
- `src/gens/debug/m68kd.c`: 68000 disassembler.
- `src/gens/debug/m68kd.h`: 68000 disassembler declarations.
- `src/gens/debug/sh2d.c`: SH2 disassembler.
- `src/gens/debug/sh2d.h`: SH2 disassembler declarations.
- `src/gens/debug/z80dis.c`: Z80 disassembler.
- `src/gens/debug/z80dis.h`: Z80 disassembler declarations.

### 9.21 Gens build manifest

- `src/gens/Makefile.am`: authoritative Gens executable source and link
  manifest.
- `src/gens/Makefile.in`: generated Gens Makefile template.

### 9.22 Starscream build and source files

- `src/starscream/Makefile.am`: Starscream subdirectory build ordering.
- `src/starscream/Makefile.in`: generated Starscream Makefile template.
- `src/starscream/main68k/Makefile.am`: main 68000 object build input.
- `src/starscream/main68k/Makefile.in`: generated main 68000 Makefile template.
- `src/starscream/main68k/star.c`: main 68000 Starscream implementation.
- `src/starscream/main68k/STARCPU.H`: main 68000 Starscream API.
- `src/starscream/main68k/STARDOC.TXT`: Starscream terms, API, and usage
  documentation.
- `src/starscream/sub68k/Makefile.am`: sub-68000 object build input.
- `src/starscream/sub68k/Makefile.in`: generated sub-68000 Makefile template.
- `src/starscream/sub68k/star.c`: sub-68000 Starscream implementation.
- `src/starscream/sub68k/STARCPU.H`: sub-68000 Starscream API.
- `src/starscream/sub68k/STARDOC.TXT`: sub-68000 Starscream documentation.

## 10. Global State and Naming

The implementation relies on global variables for CPU contexts, hardware
registers, memory arrays, timing, and UI state. Examples include:

- `Genesis_Started`, `SegaCD_Started`, `_32X_Started`;
- `Game`, `Rom_Data`, `Rom_Size`;
- `Context_68K`, `M_SH2`, `S_SH2`, `M_Z80`;
- `VDP_Reg`, `VDP_Current_Line`, `VRam`, `CRam`;
- `CPL_M68K`, `CPL_S68K`, `CPL_Z80`, `CPL_MSH2`, `CPL_SSH2`;
- `Update_Frame`, `Update_Frame_Fast`.

The naming conventions are:

- `M68K`: main 68000;
- `S68K`: Sega CD sub-68000;
- `MSH2`/`SSH2`: master/slave SH2;
- `RB/RW/RL`: read byte/word/long;
- `WB/WW/WL`: write byte/word/long;
- `CPL_*`: cycles per line;
- `ODO`: CPU odometer/cycle count;
- `_32X`: 32X-specific identifier.

## 11. Modification Constraints

- Changes to assembly and C interfaces require coordinated updates.
- Changes to struct layouts may affect assembly register offsets.
- Fixed-size buffers and direct memory writes require bounds and alignment
  checks.
- CPU callback signatures are shared across C and assembly components.
- The build assumes x86 and NASM ELF output.
- Generated `Makefile.in`, `configure`, `aclocal.m4`, and
  `autom4te.cache/` files should be regenerated through the Autotools toolchain
  when their inputs change.
- The netplay source is not part of the current executable.
- The project contains legacy and commented-out paths. The active source list
  and runtime entry point are authoritative for current behavior.
