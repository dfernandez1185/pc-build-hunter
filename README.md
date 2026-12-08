# Desktop Build From New Parts: AMD Ryzen Lab PC

**Daniel Fernandez** · Aspiring Systems Administrator · [dferntech.com](https://dferntech.com) · [daniel@dferntech.com](mailto:daniel@dferntech.com) · [github.com/dfernandez1185](https://github.com/dfernandez1185)

**Project type:** Coursework: Computer Technician / Networking Specialist program · **Date:** Fall 2026 · **Role:** Builder: parts research, assembly, testing, documentation · **Status:** In progress · board assembly done

| | |
|---|---|
| **Objective** | Build a desktop from all-new parts that I'll use for hands-on labs throughout my course, and later as a personal machine. |
| **Outcome** | Assembled from all-new parts, passed POST on the first try, and booted into Windows 11 setup. |
| **Skills** | Component selection · compatibility verification · ESD safety · CPU/RAM/cooler installation · documentation |

## Background
As part of my computer technician course, each student builds a desktop from new parts. Our class sourced parts for identical builds within a budget of about $325 per student, with a multi-core CPU and integrated graphics to keep costs down. This PC stays at school for labs during the course, and I'll take it home for personal use when the course ends.

## Requirements
- All new parts within the class budget (about $325 per student)
- Multi-core AMD or Intel CPU with integrated graphics (no separate graphics card needed)
- Room to upgrade later: a second memory slot and an M.2 slot
- Reliable enough for daily lab use: OS installs, imaging, networking and troubleshooting exercises

## Parts
| Component | Detail |
|---|---|
| CPU | AMD Ryzen 3 3200G: 4 cores / 4 threads, 3.6 GHz base / 4.0 GHz boost, Radeon Vega 8 graphics, 65 W |
| Cooler | AMD Wraith Stealth (stock, factory-applied thermal compound) |
| Motherboard | ASRock B550M-HDV (micro-ATX, AM4, rev. 1.04): 2 DDR4 slots, 1 Hyper M.2, 4 SATA, HDMI/DVI-D/D-Sub |
| Memory | Patriot Viper Steel 8GB DDR4-3200 CL16, 1.35 V (1 × 8GB) |
| Storage | Patriot P210 256GB 2.5″ SATA SSD, mounted on the back of the motherboard tray |
| Power supply | Thermaltake Smart Series 500 W, 80 Plus White |
| Case | Micro-ATX case with tempered-glass panels and 3 pre-installed ARGB fans (2 top, 1 rear exhaust); front USB-C, 2 × USB-A, audio |

## Compatibility checks (before building)
| Check | Why it matters | Result |
|---|---|---|
| CPU ↔ motherboard | B550 boards didn't support Ryzen 3000 G-series APUs at launch, so this pairing needed checking. | ASRock lists 3000 G-series support for the B550M-HDV. The BIOS chip on this board is labeled P3.90. |
| CPU ↔ socket | Both must be AM4. | Ryzen 3 3200G (AM4) on an AM4 board. |
| Memory ↔ board | Board takes DDR4; module must be DDR4. | DDR4-3200 module; runs at its rated speed once its XMP profile is enabled in BIOS. |
| Cooler ↔ socket | Stock cooler must fit AM4. | Wraith Stealth ships with the CPU and mounts with 4 screws to the AM4 backplate. |

## Tools
| Item | Purpose |
|---|---|
| Anti-static wrist strap | ESD protection while handling components |
| Phillips screwdriver | Retention brackets, cooler, board standoffs |
| Motherboard Quick Installation Guide | Slot and header locations |

## Safety & data handling
- Wore an anti-static wrist strap for all component handling.
- Kept the board on its foam pad and handled the CPU and memory by their edges only.
- Blurred serial numbers on boxes, labels, and the CPU in all published photos.

## Procedure
1. **Checked compatibility** between CPU, board, memory and cooler before building (see table above).
2. **Unboxed and inventoried** every part and the board's accessories (Fig. 1).
3. **Set up an ESD-safe workspace** with the board on its foam pad and a wrist strap (Fig. 2).
4. **Installed the memory** outside the case, pressing until both latches locked (Fig. 3).
5. **Installed the CPU** by aligning the triangle markers and dropping it in with no force, then locking the lever (Fig. 4–5).
6. **Installed the stock cooler** after removing the plastic retention brackets. Its base has factory-applied thermal compound, so I didn't add paste to the CPU (Fig. 6).
7. **Prepared the case** and installed the I/O shield from the inside before the board went in (Fig. 7).
8. **Mounted the motherboard** on its standoffs and connected the cooler fan (Fig. 8).
9. **Installed the SSD and power supply**, then connected the 24-pin, CPU power, SATA and front-panel cables.
10. **Powered on:** the system passed POST and booted into Windows 11 setup (Fig. 9–10).

<table>
<tr><td align="center" valign="top"><img src="images/01-02-contents--manual--driver-dvd--m-2-screw.jpg" height="170"><br><sub>Fig. 1 - Parts and accessories inventoried</sub></td><td align="center" valign="top"><img src="images/02-01-wrist-strap-on-and-clipped-to-the-board.jpg" height="170"><br><sub>Fig. 2 - ESD strap clipped to the board</sub></td></tr>
<tr><td align="center" valign="top"><img src="images/03-02-module-fully-seated--latches-closed--ser.jpg" height="170"><br><sub>Fig. 3 - Memory seated</sub></td><td align="center" valign="top"><img src="images/04-01-empty-am4-socket--retention-lever-raised.jpg" height="170"><br><sub>Fig. 4 - AM4 socket, lever up</sub></td><td align="center" valign="top"><img src="images/04-03-cpu-seated--triangle-aligned--lever-down.jpg" height="170"><br><sub>Fig. 5 - CPU seated and locked</sub></td><td align="center" valign="top"><img src="images/05-02-cooler-base-with-factory-applied-thermal.jpg" height="170"><br><sub>Fig. 6 - Factory-applied thermal compound</sub></td></tr>
<tr><td align="center" valign="top"><img src="images/07-01-i-o-shield-seated--viewed-from-outside.jpg" height="170"><br><sub>Fig. 7 - I/O shield seated</sub></td><td align="center" valign="top"><img src="images/08-01-board-mounted-on-its-standoffs--cooler-c.jpg" height="170"><br><sub>Fig. 8 - Board mounted in the case</sub></td><td align="center" valign="top"><img src="images/10-01-rear-i-o-through-the-shield--usb--ps-2.jpg" height="170"><br><sub>Fig. 9 - Finished rear I/O</sub></td></tr>
<tr><td align="center" valign="top"><img src="images/10-02-running-windows-11-setup-on-first-boot.jpg" height="170"><br><sub>Fig. 10 - First boot into Windows 11 setup</sub></td></tr>
</table>

Full step-by-step photo log: [docs/photo-log.md](docs/photo-log.md)

## Verification & results
| Test | Method | Result | Status |
|---|---|---|---|
| Memory seated | Visual check | Both slot latches fully closed | Pass |
| CPU orientation and lock | Visual check | Triangle aligned, lever down and latched | Pass |
| Cooler secure | Physical check | Mounted, fan cable on the CPU fan header | Pass |
| I/O shield | Visual check | All ports line up with the shield cutouts | Pass |
| POST | Power on | Passed on first boot | Pass |
| Cable management | Visual check | Cables routed behind the tray; slack bundled with ties | Pass |
| Boot from installer | Windows 11 setup | Setup started and detected the SSD | Pass |
| BIOS version and memory speed | BIOS | Check BIOS version; enable XMP for DDR4-3200 | Pending |
| Temperatures | BIOS hardware monitor | Idle CPU temperature and fan speed | Pending |

## Design decisions
- **Integrated graphics (APU).** The 3200G's Radeon Vega 8 graphics run displays for lab work without a graphics card, saving budget and power.
- **Memory installed before mounting the board.** The slots and latches are easier to reach with the board on the bench.
- **Room for a second memory module.** Adding a matching 8GB stick gives 16GB in dual-channel mode, which noticeably speeds up integrated graphics because they share system memory.

## Lessons learned
- Stock coolers often ship with thermal compound already applied. Checking the cooler base before reaching for paste avoids a double layer, which insulates instead of helping.
- AM4 CPUs have pins underneath (PGA), unlike the Intel LGA1150 board in my ASUS refurb, where the pins are in the socket. Each type needs different care.
- The stock Wraith Stealth mounts with screws, not clips, so the plastic retention brackets have to come off first. Reading the cooler's mounting style before starting saves rework.
- Checking the CPU support list is essential: B550 boards didn't support Ryzen 3000 APUs at launch, and support came later from the board maker.

## Next steps
- [ ] Add a photo of the BIOS screen
- [ ] Finish Windows 11 Pro setup per the class lab (partitioning, computer name, workgroup, updates)
- [ ] In BIOS: record the BIOS version, enable XMP for DDR4-3200, and check idle temperatures
- [ ] Run a stress test to check temperatures under load
- [ ] Later: add a second 8GB module for dual-channel memory

## Skills & certification objectives
| Exam | Objectives practiced |
|---|---|
| CompTIA A+ Core 1 (220-1201) | 3.0 Hardware: motherboards, CPUs, memory, cooling, storage, power supplies |
| CompTIA A+ Core 2 (220-1202) | 4.0 Operational Procedures: ESD safety and documentation |

---
*Documentation: [PDF version](docs/pc-build-hunter.pdf) · Last updated December 2026*
