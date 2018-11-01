Checklist and work tracker for OpenTK 4.0
=========================================

So version 4.0 has been in the works for some time now, and we're slowly yet surely collecting our thoughts about it, how we'd like it to be structured, what needs to be done, and so on.

This issue is meant to act as a todo list for 4.0, a milestone tracker, and a central place for anyone wanting to contribute get the latest news on 4.0. It is a living document, and will change significantly over time.

Without further ado, let's get into it.

**Table of Contents**
* [Current state of 4.0](#current-state-of-4.0)
* [Overall goals of 4.0](#overall-goals-of-4.0)
* [Current milestone](#current-milestone)
  * [Milestone 1.1](#milestone-1.1)
  * [Milestone 1.2](#milestone-1.2)
  * [Milestone 1.3](#milestone-1.3)
    * [Details of each subsystem](#details-of-each-subsystem)
  * [Milestone 1.4](#milestone-1.4)
  * [Milestone 1.5](#milestone-1.5)
* [Completed milestones](#completed-milestones)
* [Planned milestones](#planned-milestones)

**Related issues**
* [OpenTK.Audio subsystem checklist and work tracker](#TODO)

## Current state of 4.0
4.0 is currently

- [x] Building
- [ ] Testable
- [ ] Usable
- [ ] Released

We are currently working on `Milestone 1`.

## Overall goals of 4.0

### TL;DR

- Target .netstandard 2.0
- Change root namespace to OTK
- Split the library
- Adopt ADL and move everything but graphics to ADL.

### Details

4.0 as a whole has a number of goals that makes it significantly different from the legacy versions of OpenTK. In short, these are the goals we want to attain in 4.0.

* A modularized library.
  In the past, OpenTK has been one single monolithic assembly, containing everything from sound to graphics to input to math. This  has been problematic from both a development and a user perspective requiring the presence of the entire library even if only a small portion is used.

  Mirroring the structure of Microsoft's recently released .NET Core, we want to split the previously monolithic structure into several independently consumable subsystems. If a user only needs audio, all they get is audio. If they only need OpenGL 3.3, all they get is OpenGL 3.3.

  Each subsystem should live in its own project, and be published as its own nuget package.

* Wider platform support.
  Until 4.0, OpenTK has targeted .NET 2.0 for maximum platform support. This has worked fine, but it has been a major hurdle in keeping up with the evolving .NET ecosystem. Furthermore, with the advent of new runtimes like .NET Core, we've reached the end of what can be done with .NET 2.0. It is, simply put, too old and too unsupported.

  Our goal is to retarget the library to .NET Standard 2.0, ensuring its language-guaranteed compatibility with all known runtimes out there (without any runtime-specific hacks!) and giving us all of the new tools and features that has evolved over the last 16 years.

* Code quality.
  It's an unfortunate fact that a lot of the code in OpenTK isn't the best. This stems from its long history, and the fact that it's been targeting .NET 2.0 up until now. We've been crippled in our tool repertoire, and been unable to use new language features, standard library types, and external libraries.

  In 4.0, we want to change this. We are updating the target framework to .NET Standard 2.0 (as described above), and we intend to use it to its fullest degree. This means updating old patterns, using more specialized types, and leveraging new language features wherever we can.

* Consistency.
  As a result of the library's long history and numerous contributors over the years, the consistency of the code has suffered. Multiple naming styles, indentation styles, documentation styles, brace styles, et cetera are present in the codebase. There is no common set of rules  that everyone must follow.

  Normalizing and standardizing the code style across OpenTK is one of our primary goals, and to that end, we've written a style guide that any new contributions must follow. Every subsystem needs to be updated to match this guide, and we'll be continuously working to ensure that the codebase is kept up to date.

* Reliability.
  With its large and arcane codebase, OpenTK has been subject to more than its fair share of strange behaviour and bugs. Unit and integration testing has, up until now, not been standard practice, and it was only recently that the mathematical subsystem was given a reasonable set of tests (uncovering several bugs in the process)

  The future brings tests and reliability guarantees. Anything that canbe tested, should be tested. Writing automated tests should be as high as a priority as writing the business code itself, and we hope to one day be able to confidently say that the library is thoroughly tested.

## Current milestone (`Milestone 1`)

The current milestone has the following goals:

* Get all OpenTK subsystems ported over to the new solution file
* Get 4.0 into a buildable state

This first milestone involves getting people to know the subsystems, finding contributors willing to adopt a subsystem as their own, and ironing out our exact wishes and goals for 4.0 as a whole. Therefore, `Milestone 1` has the following sub-milestones:

- [x] `Milestone 1.1` - Complete and publish a joint work tracker for the community and the maintainers.
- [x] `Milestone 1.2` - Determine and enumerate the goals of 4.0 as a whole.
- [ ] `Milestone 1.3` - Find adopters for all of the subsystems in 4.0.
- [ ] `Milestone 1.4` - Assist each adopter in getting their subsystem ported over to the new structure and format.
- [ ] `Milestone 1.5` - Ensure all subsystems are in a building state, both locally and on CI.

### `Milestone 1.1`
This document serves to complete `Milestone 1.1`, and will act as the central hub of information for all future milestones. Until the structure outlined here is accepted and realized, `Milestone 1.1` will remain open.

`Milestone 1.1` has the following goals:

- [ ] Decide an administrative structure for the continued work on 4.0.
- [ ] Finalize the structure of this document.
- [x] Finalize the style guide.

### `Milestone 1.2`
Section 2 of this document serves to complete `Milestone 1.2`, and will be considered complete after there's been some discussion on the topic.

`Milestone 1.2` has the following goals:

- [ ] Thoroughly document the overarching goals of 4.0.

### `Milestone 1.3`
For this milestone, we need to determine what subsystems we want to divide the library into, and find people willing to adopt each system as their own. The currently proposed subsystems are:

* OpenTK.Math
* OpenTK.Audio
  * OpenTK.OpenAL
* OpenTK.Graphics
  * OpenTK.OpenGL
  * OpenTK.OpenGLES
  * OpenTK.OpenGLSC
  * OpenTK.Vulkan
  * OpenTK.EGL
* OpenTK.Compute
  * OpenTK.OpenCL
* OpenTK.Input
* OpenTK.NT
  * OpenTK.Win32
* OpenTK.Mac
  * OpenTK.Cocoa
* OpenTK.Linux
  * OpenTK.X11
* OpenTK.SDL
* OpenTK.Bind
* OpenTK.Rewrite
* OpenTK.Translate
* OpenTK.Core

It's a lot. Many of these subsystems can be taken on by one person and we won't need one person for every single one, but there should be at least one person per second-level subsystem, and at least one of those persons should have adopted the relevant first-level subsystem.

Each adopter should create their own separate issue from this one, similar in layout, where they set their own milestones and plan their approach.

You can read a description of each of the subsystems on [the wiki](https://github.com/opentk/opentk/wiki/Subsystems-of-OpenTK).

### `Milestone 1.4`
`Milestone 1.4` can be considered the first "real" milestone where we start to get our hands dirty with the code. We've already started working on parts of this milestone before the advent of this document,
in porting over the audio and NT subsystems.

We continue this work in this milestone, and subdivide and bring over the remaining subsystems.

### `Milestone 1.5`
`Milestone 1.5` takes 4.0 into a beta state, where every subsystem is expected to conform well enough to the new specifications and structure to build out of the box on both our CI service and an end
user's machine.

We update the build scripts, eliminate redundancies, and get 4.0 approachable and hackable for a general public.

## Completed milestones

- [x] Milestone 0 - Release the final version of 3.0, and begin work on 4.0 proper.

## Planned milestones

- [ ] Milestone 2 - All subsystems are in good enough shape to run on their relevant platforms.
- [ ] Milestone 3 - All subsystems are usable and well-tested enough to be used in real-life applications
- [ ] Milestone 4 - Release of the first version of 4.0.