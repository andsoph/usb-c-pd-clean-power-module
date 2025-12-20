# Foundational Hardware Design Rules

> Learned during the design of a USB-C PD clean power module.  
> Saved to avoid re-learning the hard way.

---

## 1. USB-C connectors must be mechanically anchored

### The rule
USB-C connectors experience significant mechanical stress during normal use.
Signal pins are **not** structural elements.

### Good practice
- Use USB-C receptacles with **through-hole shield tabs**
- Solder shield tabs into plated through-holes
- Let the metal shell absorb insertion and side-load forces

This is how:
- Development boards
- Industrial modules
- Long-lived products  
are designed.

### Bad alternative
- SMT-only USB-C connectors (no through-hole shield tabs)

These often:
- Rip pads off the PCB
- Fail after repeated plug/unplug cycles
- Die from one bad cable pull

**Rule of thumb:**  
If a connector can be unplugged by a human, it needs mechanical anchoring.

---

## 2. “Chassis ground” only exists if there is a metal chassis

### The rule
A chassis ground is a **physical thing**, not just a schematic net name.

You only have a real chassis ground if your PCB is mounted in:
- A metal enclosure
- A metal frame
- A conductive structure connected to the outside world

No metal enclosure → no real chassis ground.

### Practical implication for bare PCBs
For bench modules, dev boards, and prototypes:
- Tie connector shields **directly to circuit GND**
- Do not create a separate `GND_CHASSIS` net without a physical chassis
- Never leave shields floating

This is why most evaluation boards simply do:
### When to introduce GND_CHASSIS
Introduce a separate chassis ground only if:
- The PCB is mounted in a metal enclosure
- Connector shells contact the enclosure
- EMC compliance or controlled ESD paths are required

Then:
- Shield → chassis
- Chassis → GND at one controlled point (0Ω or RC)

**Rule of thumb:**  
No metal enclosure → no chassis ground.

---

## Notes
These rules are subtle, easy to miss, and rarely taught explicitly.
They prevent silent failures and improve long-term robustness.