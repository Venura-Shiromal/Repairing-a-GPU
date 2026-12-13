# Repairing a Dead GTX 1060 3GB (Windforce OC)

This isn't a typical code repository. There are no source files or software packages here—just a real board-level repair log documenting how a dead **Gigabyte GeForce GTX 1060 3GB Windforce OC** was diagnosed and isolated down to a shorted power stage.

## Background & Cost Context

* **Card:** NVIDIA GeForce GTX 1060 3GB Windforce OC (GP106 architecture, ~2016 era)
* **History:** Bought used in 2022 using YouTube income for **LKR 27,500**; used for roughly **4 years** (~10 years old since launch).
* **Failure:** Screen suddenly went black with no signal and never came back.

Earlier in life, I had around three cheap GPUs fail and threw them away assuming a dead GPU is gone for good. Studying electrical engineering—and working with PCBs—changed how I looked at it. With local repair quotes around **LKR 13,000** (against a card value of roughly **LKR 30,000**), paying nearly half the card's value didn't make sense. I decided to troubleshoot it myself.

---

## Diagnostic & Repair Log

### Day 1 — Teardown and Reality Check
* Disassembled the cooler and cleaned the card thoroughly.
* Inspected the bare PCB, put it in my locker, and went to sleep—complete with repair nightmares.

### Day 2 — Checking External Power & PCIe Edge Pins
* Started asking an AI for help and got generic beginner checklists first (loose cables, loose slot seating, monitor plugged into iGPU), so I pushed past basic checks to board-level testing.
* Checked the PSU **6-pin** power rail and motherboard **PCIe x16** slot—both looked good.
* Probed the GPU's PCIe edge connector pins with a multimeter for shorts or corrosion; none found. The fault was deeper on the card.

*(Insert reference image: `media/pcie-pinout.png` — PCIe edge pinout used during initial checks)*

### Day 3 — Symptoms, VRM Theory, and Finding Blown Fuse `F3`
* Mapped the symptoms:
  1. No display signal.
  2. Not detected in Windows Device Manager (even with multi-GPU enabled and running on iGPU).
  3. Fans do not spin during POST.
* Because the board wasn't enumerating or spinning fans, I focused on the VRM / power delivery path.
* Learned how board-level fuses protect rails against overcurrent: a good fuse reads near `0 Ω` (continuity), while a blown fuse reads open (`OL`).
* Located the **10 A SMD fuse (`F3`)** marked `"10"` near the `12V` input side and measured **open circuit (`OL`)** across its pads—confirming it had blown.
* Found boardview software and a matching boardview file to trace the rail.

*(Insert screenshot: `media/boardview-f3.png` — Boardview around `F3` and the `12V` rail)*

### Day 4 — Tracing the `12V` Short to an `AON6414A` MOSFET
* Measured from both sides of `F3`: one side tied to the `12V` PCIe input, and the downstream side read **~0.4 Ω to Ground**—a hard short that would pull well over `10 A` and blow the fuse.
* Used boardview tracing and an AI assistant to follow the downstream `12V` path toward VRM power phase 1, which uses **AON6414A** (`DFN 5×6`) N-channel MOSFETs (15 power MOSFETs in the VRM area).
* Measured resistance across the MOSFETs:
  * Typical neighboring readings: roughly **~30 Ω** across Source–Drain and **~24 kΩ** from Gate to the other terminals.
  * First/closest suspect **AON6414A** on the traced path: near-zero resistance across Source–Drain and **~0.5 Ω** from Gate to the other pins.
* With only one basic soldering iron, I removed the blown `F3` fuse first; its downstream pad still read shorted to Ground as expected.

### Day 5 — Stalled on Removal
* Attempted to desolder the suspect `AON6414A` with a single standard soldering iron. Heat sinking on the board made removal tough, so I paused for the day rather than forcing it.

### Day 6 — Prying the Shorted IC Off & Proving the Short With a Jumper
* Without a hot-air station/preheater available, I worked the damaged `AON6414A` free using my soldering iron and careful prying.
* **Trade-off:** The IC broke during removal and I **lifted the Gate (`Pin 4`) pad** off the PCB.
* **Win:** Re-checking the `F3` downstream pad to Ground jumped from near-short to **~5 kΩ**—the dead short was gone.
* **Jumper proof:** With meter probes on Ground and the `F3` downstream pad, briefly touching a jumper wire across the empty **Source** and **Drain** pads brought the short right back (`~0 Ω`); removing the jumper returned it to **~5 kΩ**.

*(Insert photo: `media/lifted-gate-pad.jpg` — PCB after removing the shorted `AON6414A`, showing the lifted Gate pad)*

* **Next step:** Ordered a replacement `10 A` SMD fuse and replacement `AON6414A` MOSFET. Next up is repairing/bodging the lifted `Pin 4` gate connection cleanly, soldering the new MOSFET and fuse, checking for shorts, and testing POST.

---

## Planned Updates
* [ ] Repair / bodge the lifted Gate (`Pin 4`) trace without bridging to Source or Drain
* [ ] Solder replacement `AON6414A` (`DFN 5×6`) and `10 A` SMD fuse (`≥ 24–32 V` rating)
* [ ] Verify rail resistances unpowered before inserting into PC
* [ ] Test POST, fan spin, Device Manager detection, and stability