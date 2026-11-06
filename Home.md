# TuningSuites wiki

This repository holds the open-source **T5Suite II**, **T7Suite** and **T8Suite** (together "TxSuites") for tuning Saab cars with Trionic 5, Trionic 7 and Trionic 8 engine management, plus the T5/T7/T8 CAN flashers and the tuning packs.

This page is a reading list. The knowledge around the suites lives on the **[trionictuning.com forum](https://www.trionictuning.com/forum/)**, and the threads below are the ones that answer most questions: the tuning-school series, the getting-started guides, the adapter threads and the long reference discussions. Each link opens the forum thread.

Please add a thread if it helped you. Keep the list to threads that teach something or settle a question. The suites' own bug and wish lists are linked under each platform.

## Start here

- [Trionic 5, 7 & 8 documentation on GitHub](https://github.com/roffe/TrionicDocumentation) - the old Dilemma Trionic books and the TxSuite manuals, rebuilt as Markdown with PDFs on the [releases page](https://github.com/roffe/TrionicDocumentation/releases/latest). Forum thread: [documentation is on GitHub, come help keep it alive](https://www.trionictuning.com/forum/viewtopic.php?t=18576).
- [TxSuite](https://github.com/roffe/TuningSuites/releases/latest) - the combined T5/T7/T8 suite built from this code base, with Windows, Linux and macOS builds.
- [Documentation (Suites and Manuals)](https://www.trionictuning.com/forum/viewtopic.php?t=2672) - history of the manuals and where the originals came from.
- [Beginner's guide and symbol explanations](https://www.trionictuning.com/forum/viewtopic.php?t=11897) - what the common map and symbol names mean (written for T8, useful on all three).
- [Mapping - Basics](https://www.trionictuning.com/forum/viewtopic.php?t=4544) - how a tune is built up, for someone who has never opened a bin.
- [A beginner's bin](https://www.trionictuning.com/forum/viewtopic.php?t=5258) - a first tune walked through step by step.
- [How to prepare a laptop for tuning](https://www.trionictuning.com/forum/viewtopic.php?t=11517)

## Adapters and hardware

- [Combi Adapter](https://www.trionictuning.com/forum/viewtopic.php?t=191) - the main thread on the CAN+BDM adapter that all three suites support.
- [Homebrew combiadapter with Waveshare Open1768](https://www.trionictuning.com/forum/viewtopic.php?t=5202) - build your own.
- [USB BDM adapter](https://www.trionictuning.com/forum/viewtopic.php?t=75) and [Alternative USBBDM adapter - build your own](https://www.trionictuning.com/forum/viewtopic.php?t=2010)
- [Different speed interfaces](https://www.trionictuning.com/forum/viewtopic.php?t=5614) - how long a read or flash takes per adapter.
- [A different USB CAN adapter](https://www.trionictuning.com/forum/viewtopic.php?t=3646) and [CombiAdapter vs Lawicel](https://www.trionictuning.com/forum/viewtopic.php?t=10779)
- [ELM327 experts needed](https://www.trionictuning.com/forum/viewtopic.php?t=556) and [Tracing the history of the ELM327 clone](https://www.trionictuning.com/forum/viewtopic.php?t=9046) - why cheap ELM327 clones fail at flashing.
- [Make sure you are using the right OBDII to DB9 adapter](https://www.trionictuning.com/forum/viewtopic.php?t=17636)
- [Wiring an OBDLink SX for T7 flashing](https://www.trionictuning.com/forum/viewtopic.php?t=5538)
- [D-PDU to J2534 open-source project](https://www.trionictuning.com/forum/viewtopic.php?t=15526) - using OEM D-PDU interfaces with the suites.
- Tech2: [Tech2 tips and tricks](https://www.trionictuning.com/forum/viewtopic.php?t=440), [Tech 2 USB mod](https://www.trionictuning.com/forum/viewtopic.php?t=3353), [Repairing Tech2](https://www.trionictuning.com/forum/viewtopic.php?t=3588), [Tech 2 - Vetronix](https://www.trionictuning.com/forum/viewtopic.php?t=4631)
- Wideband: [What is your wideband of choice?](https://www.trionictuning.com/forum/viewtopic.php?t=355), [How to install a wideband controller in Saabs](https://www.trionictuning.com/forum/viewtopic.php?t=3810), [Direct Innovate LC1/LC2 WBO2 logging](https://www.trionictuning.com/forum/viewtopic.php?t=5009)

## Trionic 5 (T5Suite II)

Software and flashing

- [T5Suite 2.0](https://www.trionictuning.com/forum/viewtopic.php?t=11) - the main T5Suite II thread, and the [T5Suite 2.0 buglist](https://www.trionictuning.com/forum/viewtopic.php?t=92)
- [T5 Suite using the tuning wizard](https://www.trionictuning.com/forum/viewtopic.php?t=547) and [Tune me up problems](https://www.trionictuning.com/forum/viewtopic.php?t=7707)
- [Learner needs help for T5 suite start up](https://www.trionictuning.com/forum/viewtopic.php?t=5808)
- [Trionic 5 flash and wiring](https://www.trionictuning.com/forum/viewtopic.php?t=17971) and [T5 CAN flasher speed](https://www.trionictuning.com/forum/viewtopic.php?t=400)
- [OBDLink SX and T5.2](https://www.trionictuning.com/forum/viewtopic.php?t=7242) and [T5 for OBD2 ELM327](https://www.trionictuning.com/forum/viewtopic.php?t=7263)
- [T5.2 vs T5.5](https://www.trionictuning.com/forum/viewtopic.php?t=5083) and [Doubling 5.2 bins to work with a 5.5 ECU](https://www.trionictuning.com/forum/viewtopic.php?t=2519)
- [Power supplies for bench mapping](https://www.trionictuning.com/forum/viewtopic.php?t=6996)
- [T5Suite in Linux](https://www.trionictuning.com/forum/viewtopic.php?t=3644)

Tuning

- [Adaption / PID / Boost](https://www.trionictuning.com/forum/viewtopic.php?t=14508) - how the T5 boost control and adaption work.
- [Not getting the requested boost](https://www.trionictuning.com/forum/viewtopic.php?t=11302) and [Not reaching boost](https://www.trionictuning.com/forum/viewtopic.php?t=18383)
- [Trionic 7 APC valve on Trionic 5](https://www.trionictuning.com/forum/viewtopic.php?t=192)
- [Guide: how to connect an AFR wideband to T5Suite](https://www.trionictuning.com/forum/viewtopic.php?t=6154)
- [Question datalogging (incl. log)](https://www.trionictuning.com/forum/viewtopic.php?t=161)
- [Engine knocking at WOT](https://www.trionictuning.com/forum/viewtopic.php?t=5619) and [B234 2.3 Turbo / TD04HL-19T knocking](https://www.trionictuning.com/forum/viewtopic.php?t=17494)
- [3 bar MAP sensor conversion bin](https://www.trionictuning.com/forum/viewtopic.php?t=3565) and [3 bar MAP sensor calibration](https://www.trionictuning.com/forum/viewtopic.php?t=15588)
- [Setting the correct wheel diameter for accurate speed](https://www.trionictuning.com/forum/viewtopic.php?t=1513)

Hardware

- [Make your own adapter loom for the T5 engine loom](https://www.trionictuning.com/forum/viewtopic.php?t=3486)
- [Trionic 5.2 in a classic 900 16S of 1989](https://www.trionictuning.com/forum/viewtopic.php?t=3802)
- [SFI interface T5 guide](https://www.trionictuning.com/forum/viewtopic.php?t=12262)
- [B204L TD04-15T or TD04-19T](https://www.trionictuning.com/forum/viewtopic.php?t=18325)

## Trionic 7 (T7Suite)

T7 Tuning School

- [Basics](https://www.trionictuning.com/forum/viewtopic.php?t=1134)
- [Fuel](https://www.trionictuning.com/forum/viewtopic.php?t=1136)
- [Ignition](https://www.trionictuning.com/forum/viewtopic.php?t=1138)
- [Limiters](https://www.trionictuning.com/forum/viewtopic.php?t=1135)
- [BoostCal](https://www.trionictuning.com/forum/viewtopic.php?t=3474)
- [Logging](https://www.trionictuning.com/forum/viewtopic.php?t=3612)
- [Scaling support points](https://www.trionictuning.com/forum/viewtopic.php?t=4825)
- [How to tune for power / system understanding](https://www.trionictuning.com/forum/viewtopic.php?t=9416)
- [Basefile and calibration names and numbers](https://www.trionictuning.com/forum/viewtopic.php?t=14295)
- [Converting to BioPower](https://www.trionictuning.com/forum/viewtopic.php?t=3462)
- [Guide to OpenSID](https://www.trionictuning.com/forum/viewtopic.php?t=4037)
- [P-BUS connections in car and CAN wiring](https://www.trionictuning.com/forum/viewtopic.php?t=9999)
- [Tips and tricks - air leaks and related faults](https://www.trionictuning.com/forum/viewtopic.php?t=3578)
- [T7 Tuning for Dummies](https://www.trionictuning.com/forum/viewtopic.php?t=2173)

T7Suite and the T7 CAN flasher

- [T7suite buglist](https://www.trionictuning.com/forum/viewtopic.php?t=109) and [T7suite wishlist](https://www.trionictuning.com/forum/viewtopic.php?t=115)
- [Howto start T7Suite](https://www.trionictuning.com/forum/viewtopic.php?t=384)
- [T7 suite realtime tuning](https://www.trionictuning.com/forum/viewtopic.php?t=1692)
- [Airmass result graph predictions](https://www.trionictuning.com/forum/viewtopic.php?t=4236) and [AIRMASS result viewer in T7Suite - 350 Nm](https://www.trionictuning.com/forum/viewtopic.php?t=8414)
- [Torque and limiters](https://www.trionictuning.com/forum/viewtopic.php?t=8514)
- [Symboltable absent](https://www.trionictuning.com/forum/viewtopic.php?t=2171) and [Genuine stock SW?](https://www.trionictuning.com/forum/viewtopic.php?t=6003)
- [Project: converting BioPower to open bin](https://www.trionictuning.com/forum/viewtopic.php?t=1834)
- [canusbdrv.dll problem (Win 7 and Win 10 solution)](https://www.trionictuning.com/forum/viewtopic.php?t=5181)
- [OBDLink SX not detected in TrionicCANFlasher](https://www.trionictuning.com/forum/viewtopic.php?t=8613)
- [Unable to start session, wait for the previous session to time out](https://www.trionictuning.com/forum/viewtopic.php?t=9012)
- [On-desk flashing with ELM327 and TrionicCANFlasher](https://www.trionictuning.com/forum/viewtopic.php?t=4736) and [CAN reading/flashing on desk](https://www.trionictuning.com/forum/viewtopic.php?t=788)
- [Is BDM worth it?](https://www.trionictuning.com/forum/viewtopic.php?t=14483)

Logging and sensors

- [Fast logging for Trionic 7. Finally?](https://www.trionictuning.com/forum/viewtopic.php?t=14297)
- [Proper logging speed for cheap (T7 specific)](https://www.trionictuning.com/forum/viewtopic.php?t=6831)
- [Request: MAF sensor calibration in T7](https://www.trionictuning.com/forum/viewtopic.php?t=273)
- [How to: add an Innovate LC-2 wideband to a T7 car](https://www.trionictuning.com/forum/viewtopic.php?t=12061)
- [T7Dashboard](https://www.trionictuning.com/forum/viewtopic.php?t=2781)

Engine, parts and fault tracing

- [Trionic 7 engine fault-tracing thread](https://www.trionictuning.com/forum/viewtopic.php?t=6777)
- [TP for B235E, all MY, petrol only](https://www.trionictuning.com/forum/viewtopic.php?t=1354) - a worked tuning pack.
- [Installing Siemens Deka 630 injectors](https://www.trionictuning.com/forum/viewtopic.php?t=3090)
- [How to: upgrade your EVAP system](https://www.trionictuning.com/forum/viewtopic.php?t=5065)
- [Installing a 9-5 06-> MIU in earlier T7 cars](https://www.trionictuning.com/forum/viewtopic.php?t=3819)
- [Trionic 7 standalone in any car](https://www.trionictuning.com/forum/viewtopic.php?t=9298)
- [LPG oriented tuning](https://www.trionictuning.com/forum/viewtopic.php?t=3025)
- [WARNING: bad injectors](https://www.trionictuning.com/forum/viewtopic.php?t=4719)
- [Dyno results - post them here](https://www.trionictuning.com/forum/viewtopic.php?t=1352)

## Trionic 8 (T8Suite)

T8 Tuning School and guides

- [Getting started with T8Suite](https://www.trionictuning.com/forum/viewtopic.php?t=7053) and [Tuning guide with T8 suite](https://www.trionictuning.com/forum/viewtopic.php?t=733)
- [How to get started on T8 with Lawicel, OBD/DB9 and Win 8 64-bit](https://www.trionictuning.com/forum/viewtopic.php?t=2724)
- [Beginner Stage 1 guide (MY03-06)](https://www.trionictuning.com/forum/viewtopic.php?t=15633)
- [Tuning school: B207R St1 2007-2011](https://www.trionictuning.com/forum/viewtopic.php?t=9210)
- [B207E BioPower MY07 St1+ tuning guide](https://www.trionictuning.com/forum/viewtopic.php?t=1571)
- [Tuning school: T8 torque limiter removal 03-06](https://www.trionictuning.com/forum/viewtopic.php?t=12636) and [07-11](https://www.trionictuning.com/forum/viewtopic.php?t=12637)
- [T8 Tuning School - hardware-to-basefile configurations](https://www.trionictuning.com/forum/viewtopic.php?t=16843)
- [Introducing the Tuning Wizard](https://www.trionictuning.com/forum/viewtopic.php?t=3482)
- [T8, differences during the years + BioPower](https://www.trionictuning.com/forum/viewtopic.php?t=535)
- [MY07 B207R to BioPower conversion](https://www.trionictuning.com/forum/viewtopic.php?t=6406) and [Tuning T8 BioPower](https://www.trionictuning.com/forum/viewtopic.php?t=554)
- [Xmas special 2020, 500 Nm T8](https://www.trionictuning.com/forum/viewtopic.php?t=12378)
- [What is the actual limit of a stock B207?](https://www.trionictuning.com/forum/viewtopic.php?t=17862)

Boost, torque and logging

- [Torque limiters, base boost pressure, overshoots and more](https://www.trionictuning.com/forum/viewtopic.php?t=2116)
- [Airmass and torque maps linearized?](https://www.trionictuning.com/forum/viewtopic.php?t=11389)
- [T8 base bin for automatic gearbox (no TCM limit)](https://www.trionictuning.com/forum/viewtopic.php?t=5004)
- [Trionic 8 - 3 bar MAP sensor](https://www.trionictuning.com/forum/viewtopic.php?t=7511)
- [T8 logging - what am I missing?](https://www.trionictuning.com/forum/viewtopic.php?t=6357)
- [R&D: T8 FD0M, set emissions always ready](https://www.trionictuning.com/forum/viewtopic.php?t=9379)

Cloning, BDM and recovery

- [Cloning a T8 ECU - instructions](https://www.trionictuning.com/forum/viewtopic.php?t=8094) and [T8 ECU cloning](https://www.trionictuning.com/forum/viewtopic.php?t=6432)
- [Make a copy ECU to play with](https://www.trionictuning.com/forum/viewtopic.php?t=7403)
- [Easy BDM T8 connections](https://www.trionictuning.com/forum/viewtopic.php?t=1953) and [Trionic 8 CPU #2 BDM read](https://www.trionictuning.com/forum/viewtopic.php?t=3531)
- [Recover ECU via CAN](https://www.trionictuning.com/forum/viewtopic.php?t=716)
- [Bricked ECU after trying to flash stock bin](https://www.trionictuning.com/forum/viewtopic.php?t=6782) and [ECU bricked](https://www.trionictuning.com/forum/viewtopic.php?t=4560)
- [Trionic CanFlasher - restore T8](https://www.trionictuning.com/forum/viewtopic.php?t=7835)

T8Suite and the T8 CAN flasher

- [T8Suite buglist](https://www.trionictuning.com/forum/viewtopic.php?t=206) and [T8Suite wishlist](https://www.trionictuning.com/forum/viewtopic.php?t=205)
- [T8canflasher](https://www.trionictuning.com/forum/viewtopic.php?t=638)
- [T8canflasher ELM327 support](https://www.trionictuning.com/forum/viewtopic.php?t=2230), [Which ELM327 works for flashing?](https://www.trionictuning.com/forum/viewtopic.php?t=5820), [ELM327 latency](https://www.trionictuning.com/forum/viewtopic.php?t=6064) and [ELM327 removed from CAN Flasher](https://www.trionictuning.com/forum/viewtopic.php?t=10893)
- [T8Suite realtime panel problem](https://www.trionictuning.com/forum/viewtopic.php?t=947)
- [Symboltables no longer automatically loaded](https://www.trionictuning.com/forum/viewtopic.php?t=9425)

Engine and parts

- [Common errors in 9-3SS/SC with B207 engines](https://www.trionictuning.com/forum/viewtopic.php?t=1588)
- [9-3SS/SC upgrades](https://www.trionictuning.com/forum/viewtopic.php?t=1655)
- [B207R turbo upgrade](https://www.trionictuning.com/forum/viewtopic.php?t=15942)
- [550cc vs 630cc - which is better for the B207?](https://www.trionictuning.com/forum/viewtopic.php?t=9304)
- [P0201-P0204 injector driver faults, DIYing T8?](https://www.trionictuning.com/forum/viewtopic.php?t=11514) and [ECM refurbishment](https://www.trionictuning.com/forum/viewtopic.php?t=13678)

## Injectors, ignition and other parts (all platforms)

- [Bosch 0280158279 550cc EV14](https://www.trionictuning.com/forum/viewtopic.php?t=3601) and [Medium-length Bosch 550cc EV14 30-degree spray](https://www.trionictuning.com/forum/viewtopic.php?t=4180)
- [Bosch 0280158298 630cc EV14](https://www.trionictuning.com/forum/viewtopic.php?t=5922)
- [Injector data, batt/volt compensation tables](https://www.trionictuning.com/forum/viewtopic.php?t=568)
- [Choosing spark plugs for tuned Saabs](https://www.trionictuning.com/forum/viewtopic.php?t=14943)
- [Saab Direct Ignition Cassette (DIC) teardown](https://www.trionictuning.com/forum/viewtopic.php?t=6237)
- [Understanding backpressure and the importance of exhaust size](https://www.trionictuning.com/forum/viewtopic.php?t=11945)
- [MAF pipe - 3D printed - 300 g/s measurement](https://www.trionictuning.com/forum/viewtopic.php?t=2859)
- [eSID alternative: pSID (PublicSID) project](https://www.trionictuning.com/forum/viewtopic.php?t=8566) and [SID shenanigans](https://www.trionictuning.com/forum/viewtopic.php?t=9605)
- [3D printing parts](https://www.trionictuning.com/forum/viewtopic.php?t=10306)
- [Saabiste: open web-based EPC and WIS for the Saab community](https://www.trionictuning.com/forum/viewtopic.php?t=18144)

## Other Saab engine management on the forum

Not covered by the suites, but the same forum has sections for them.

- ME9.6 (9-3 2.8 V6 and 9-5 2.3 2006+): [Cloning ME9.6 E55, pinout and procedure](https://www.trionictuning.com/forum/viewtopic.php?t=14863)
- E39 (NG 9-5 and 9-3 2011+): [E39 turbocharger info](https://www.trionictuning.com/forum/viewtopic.php?t=2636), [Tools for NG9-5](https://www.trionictuning.com/forum/viewtopic.php?t=2982)
- Diesel (EDC16/EDC17): [Interfaces for Saab/Opel diesels](https://www.trionictuning.com/forum/viewtopic.php?t=13594), [All Saab 1.9 diesel files](https://www.trionictuning.com/forum/viewtopic.php?t=1467)
- Aftermarket ECUs: [Trionic 8 on aftermarket ECU](https://www.trionictuning.com/forum/viewtopic.php?t=17535)

## Contributing to the suites

- Source: [mattiasclaesson/TuningSuites](https://github.com/mattiasclaesson/TuningSuites) (this repo, T5Suite II / T7Suite / T8Suite) and [roffe/TuningSuites](https://github.com/roffe/TuningSuites) (TxSuite).
- Flasher: [roffe/Trionic](https://github.com/roffe/Trionic)
- Developer discussion: the Trionic Suites Developers Area on the forum, for example the [Documentation (Suites and Manuals)](https://www.trionictuning.com/forum/viewtopic.php?t=2672) thread.
- Edit this wiki: anyone with write access to the repo can edit pages here. Keep links to public forum threads, and prefer threads that explain or conclude over threads that only ask.
