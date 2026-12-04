+++
title = "Decompiling My First PlayStation Game"
date = "2026-11-29T08:52:34-08:00"
description = "Decompiling Snowboard Kids Plus to byte-for-byte matching C, with lessons in MIPS addressing, PlayStation compiler behaviour, and AI-assisted matching"
tags = []
images = ["sbk-plus-social.png"]
draft = true
+++

I'm very pleased to announce that _Snowboard Kids Plus_ is now 100% decompiled!

The [decompilation project](https://github.com/cdlewis/snowboardkidsplus-decomp) now has matching C implementations of all the game's functions: compiling them reproduces the original machine code byte for byte. As always, there's still plenty of work to do documenting the code and cleaning up the game's data declarations.[^1]

## Snowboard Kids on PlayStation

_Snowboard Kids Plus_ is a Japan-exclusive PlayStation game [released in January 1999](https://www.racjin.co.jp/works/game/?id=works1059/). It's essentially an enhanced version of the original _Snowboard Kids_, with four additional playable characters, altered levels, new board designs and character customisation.

The developers made good use of the CD-ROM medium,[^2] with nicer-looking textures, more elaborate backgrounds and full-motion video cutscenes.

![The Nintendo 64 version on the left and the PlayStation version on the right](/sbk-version-comparison.png "Snowboard Kids (N64, left) compared with Snowboard Kids Plus (PSX, right).")

The PlayStation version also has the familiar wobble of PS1 graphics. The PlayStation's [Geometry Transformation Engine (GTE)](https://psx-spx.consoledev.net/geometrytransformationenginegte/) outputs projected screen coordinates as whole numbers. As a model moves across the screen, its vertices snap to different pixels at different times, causing the model to appear to deform.[^3]

Perhaps the most famous example of this is PS1 Hagrid from _Harry Potter and the Philosopher's Stone_.

![Hagrid's model wobbling as the camera moves](/nightmare-fuel.gif "Note how the vertices of the model snap from one whole-pixel screen coordinate to the next, causing its face to wobble.")

## Decompiling a PlayStation Game

Quite a bit of the experience I had acquired decompiling N64 games translated to the PlayStation. Both consoles use MIPS CPUs, and much of the same decompilation tooling can be used. Like _Snowboard Kids 2_, _Snowboard Kids Plus_ was compiled with a modified version of GCC[^4] rather than the IDO compiler used by the original N64 game (much to my relief).

Reconstructing the original data layout proved more challenging. Even when a function's logic was right, the build toolchain could generate different instructions to access a global variable.

You might think that loading a global variable into a register would be a single instruction, something like `lw $v0, showHUD`. But on MIPS, this would generally assemble to two instructions. A MIPS instruction is 32 bits long, so it can’t hold a full 32-bit memory address alongside the opcode and register numbers. A load instruction instead specifies a base register and a signed 16-bit offset. We first construct a base address and then load the value at an offset from it.

```asm
lui $t0, %hi(showHUD)       # Construct the address's upper part
lw  $v0, %lo(showHUD)($t0)  # Load showHUD using the signed lower offset
```

There is a neat way around this. The PlayStation toolchain makes extensive use of the MIPS global pointer register (`$gp`). This register points to roughly the middle of a region of small global variables. We can use this as the base register in a load instruction:

```asm
lw $v0, %gp_rel(showHUD)($gp)
```

If `showHUD` is four bytes after the address in `$gp`, the linker resolves `%gp_rel(showHUD)` to 4 and the CPU simply executes `lw $v0, 4($gp)`. One instruction instead of two!

Not all data can be accessed this way. A signed 16-bit offset can only address a 64 KiB region around `$gp`. By default the Psy-Q compiler selects [objects of eight bytes or less](https://psx.arthus.net/sdk/Psy-Q/DOCS/FAQ/dev1.pdf#page=4) for small-data placement.

This was the source of quite a few mismatches. The original function might use an absolute address where our reconstructed build generated a GP-relative load. I 'solved' this by adding explicit section annotations to symbols, forcing them into or out of the small-data sections as needed.[^5] Ideally, the correct placement would fall naturally out of reconstructing the original declarations, object sizes, compilation unit boundaries and compiler settings. The sheer number of these annotations suggests I've still got quite a bit of work to do to properly understand the game's data.

In theory, N64 games could have used GP-relative addressing as well. But the SDK was compiled with it disabled and the official programming manual explicitly required `-G 0`.

I don't have a satisfying explanation for why this is. It seems like a missed optimisation opportunity.[^6]

## Model Choice

Despite having no prior PlayStation decompilation experience, I reached 100% matching code 27 days after resuming work, compared with 84 days for the original _Snowboard Kids_ decompilation.[^7] For many functions, the question is increasingly how cheaply an agent can find a match.

I used largely the same process as last time. [Nigel](https://github.com/cdlewis/nigel), my agent harness, selects functions based on factors such as their size, location and similarity to other functions. An agent attempts a function, Nigel checks whether the compiled output matches the original machine code, and the process repeats.

This time I focused more on cost per successful match. After some limited experiments with Luna, GPT-6.2 Sol at low reasoning effort appeared to be the cheapest configuration that could consistently make progress. The vast majority of agent matches came from Sol low, with the more expensive models reserved for particularly difficult functions.

![Bar chart showing the number of functions matched by each model and reasoning effort, with Sol low accounting for the vast majority](/matches-by-model.svg#darksafe "Function matches by model and reasoning effort.")

Around 70 functions still needed my intervention. I've labelled these 'human', although most were collaborative efforts with a model. Towards the end of the project, I increasingly relied on GPT-6.2 Astra at xhigh and ultra reasoning effort. Those configurations matched nine and two functions respectively without my help.

## What Next?

I've been playing around with a recompilation of _Snowboard Kids Plus_ using [PSXRecomp](https://github.com/RetroPortingToolKit/psxrecomp). Much like N64Recomp, the tool translates the game's MIPS code into C which can then be compiled for modern hardware. It also provides a runtime to reproduce the behaviour of the original PlayStation hardware.

![Screenshot of the work-in-progress Snowboard Kids Plus recompilation](/sbkplus-recompiled.png)

There's also some really cool work coming out of the Snowboard Kids community, particularly [_Snowboard Kids Definitive_](https://www.youtube.com/watch?v=CUnpImFvPBo). It's exciting to see people working towards a genuinely modern take on _Snowboard Kids_, which has long been my motivation for working on the two N64 games.

There's one game in the series still left to decompile: _Snowboard Kids DS_. I'm sure I'll be tempted at some point, but for now I think I'm going to take a break.

_If you're interested in helping document the game, or simply curious about how it works, the [Snowboard Kids Plus decompilation project](https://github.com/cdlewis/snowboardkidsplus-decomp) is available on GitHub._

{{< recomp-release-logos >}}

[^1]: The project's current figures are 100% code and 99.93% initialized data for the Japanese release (SLPS-01823).

[^2]: As an N64 stan, I'm obliged to point out that this came at the cost of loading screens.

[^3]: This is visible in the decompiled [model renderer](https://github.com/cdlewis/snowboardkidsplus-decomp/blob/main/src/graphics/model_renderer.c), which copies the GTE's integer screen coordinates directly into the polygon packets sent to the GPU. The N64's graphics pipeline, by contrast, supports subpixel positioning.

[^4]: The matching build uses GCC 2.7.2-cdk (Cygnus' April 1997 build), with [maspsx](https://github.com/mkst/maspsx) configured to reproduce ASPSX 2.67 behaviour. The [library code](https://github.com/cdlewis/snowboardkidsplus-decomp/blob/main/config/compiler.mk) requires several PSX GCC versions (2.7.2, 2.8.0 and 2.8.1).

[^5]: The assembler can also infer small-data eligibility from a symbol's size. Our [compiler wrapper](https://github.com/cdlewis/snowboardkidsplus-decomp/blob/main/tools/cc1psx.py) suppresses that inference for symbols we explicitly place outside the small-data sections.

[^6]: Perhaps it didn't play nicely with something in the SDK or toolchain? See the [Nintendo 64 Programming Manual, section 5.6.1](https://ultra64.ca/files/documentation/online-manuals/man-v5-2/allman52/pro-man/pro05/05-06.htm). This hasn't stopped [modern N64 developers from experimenting with GP-relative addressing](https://www.moria.us/blog/2020/11/n64-part21-gp-relative-addressing).

[^7]: I did some initial [scaffolding work](https://github.com/cdlewis/snowboardkidsplus-decomp/commit/c95f7e4472815c18fe323e6157a236192ac07b60) on August 31 (UTC), then took a two-month break. The project took 27 days from when I [resumed work](https://github.com/cdlewis/snowboardkidsplus-decomp/commit/60bb1da1) on October 31 to the [100% progress update](https://github.com/cdlewis/snowboardkidsplus-decomp/commit/497ea6e90212dfac14a6521fc58b64aa011800ad) on November 27, compared with 84 days for the [original Snowboard Kids decompilation](/decompiling-a-nintendo-64-game-in-84-days/).
