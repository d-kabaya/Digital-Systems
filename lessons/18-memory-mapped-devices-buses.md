# Lesson 5.4 — Memory-Mapped Devices, Buses & Computer Architectures

> Based on lecture slides **5.4 Memory-mapped devices, buses and computer architectures** (COMP20020).
> ⬅️ [5.3 BEAG Organisation](17-beag-organisation.md) · [Index](../README.md) · ➡️ [5.5 Serial Communications](19-serial-communications.md)

## What are we learning?

How a CPU talks to everything outside itself, using nothing but **addresses**:

1. The **memory address space** and the **memory map**.
2. **Address decoding**: how one address picks ROM, RAM or a device.
3. **Memory-mapped I/O**: driving a display or reading a keyboard with `lw` and `sw`.
4. **Tri-state gates**: how several devices share one data wire.
5. **Buses and adapters** in real computers: PCs, phones and systems-on-a-chip.

You already used all of 1–3 in the BEAG (Lesson 5.2 and Assignment 4). This lesson explains the hardware behind it.

---

## 1. Memory address space

The **memory address space** is the **range of all addresses a program can use**. Its size depends on the number of address bits:

- **n address bits → 2ⁿ addresses**, from 0 to 2ⁿ − 1.
- The BEAG has a **16-bit** address bus, so 2¹⁶ = **65,536** locations, **0x0000 to 0xFFFF**.

Different **ranges** of the address space are given to different parts. That plan is the **memory map**.

### The BEAG memory map (simplified, not to scale)

| Addresses | Used by |
|---|---|
| 0x0000 – 0x1FFF | **ROM** (program) |
| 0x2000 – 0x3FFF | **RAM** (data) |
| 0x4000 | **Display data register**: write a character to print it |
| 0x4001 | **Keyboard control register**: reads 1 if a key is waiting |
| 0x4002 | **Keyboard data register**: the key's ASCII code (reading it removes the key) |
| everything else | unused |

## 2. The memory interface

The CPU and the memory are joined by a set of wires:

| Signal | Direction | Purpose |
|---|---|---|
| **16-bit Address** | CPU → memory | which location |
| **16-bit Data to Write** | CPU → memory | the value for `sw` |
| **16-bit Read Data** | memory → CPU | the value for `lw` (and instruction fetch) |
| **MemRead** | CPU → memory | "read this address now" |
| **MemWrite** | CPU → memory | "write this address now" |

The instructions that use it:

- **`lw reg1, (reg2)`**: read the word at address reg2 into reg1.
- **`sw reg1, (reg2)`**: write reg1 to the word at address reg2.

## 3. Address decoding: who answers an address?

The CPU just puts an address on the wires. Each part needs to work out "**is this address mine?**". The trick: **split the address**.

- The **top bits** pick **which part** (ROM, RAM or a device).
- The **bottom bits** pick **which location inside** that part.

### Slide example: the RAM connection, address 0x2004

```
0x2004 = 0010 | 0000 0000 0100
         bits 15–12   bits 11–0
           0x2          0x004
```

1. Bits 15–12 (**0x2**) go into a **comparator** that checks "= 0x2?". Yes, so the comparator outputs **1**: this address belongs to the RAM.
2. The comparator's output is **ANDed with MemRead** and **ANDed with MemWrite**. The RAM only reads or writes when the CPU asks **and** the address is its own.
3. Bits 11–0 (**0x004**) go to the RAM as its own address: location **4** inside the RAM.

The ROM, display and keyboard each have their own comparator checking for their own address. That's the **address decoder** on the left of the `memsys` circuit in Assignment 4 (selROM, selRAM, selDISP, selRDY, selKEY).

> 📌 *Additional: 12 bits for the location inside means each 0x?000 block holds 2¹² = 4096 = 0x1000 words.*

## 4. Memory-mapped input/output

Memory was invented to **store data**, but the same mechanism is also used to **talk to peripheral devices** (keyboards, displays, network cards and so on).

- Certain addresses are reserved for devices. These are called **memory-mapped registers**.
- **Reading or writing** one of these addresses makes the device **do something**, instead of storing a value.

### How the BEAG's devices are wired (slide circuit)

| Device | Comparator checks | Enabled when | What happens |
|---|---|---|---|
| **Display** | address = 0x4000 | comparator AND **MemW** | the display takes bits 6–0 of Data-to-write and prints that character |
| **Keyboard data** | address = 0x4002 | comparator AND **MemR** | the 7-bit key code (zero-extended to 16 bits) goes onto Read data, and the key is removed |
| **Keyboard ready** | address = 0x4001 | comparator AND **MemR** | the 1-bit "key available" flag (zero-extended) goes onto Read data |

So `sw r6,(r1)` with r1 = 0x4000 **prints** r6, and `lw r4,(r2)` with r2 = 0x4001 **checks for a key**. To the program they look exactly like memory accesses.

## 5. Tri-state gates: sharing the Read data wire

Look at the keyboard rows above: **two different devices both drive the same Read data wire**. Normally, connecting two outputs together is a short circuit: one could output 1 while the other outputs 0.

The fix is a **tri-state gate** (circled in the slide circuit). It has an extra **ENABLE** input:

| ENABLE | OUT |
|---|---|
| 1 | works normally (OUT follows IN; inverted for a tri-state *inverter*) |
| 0 | **disconnected**: called **high-impedance**, or **High-Z** (Z) |

**How it works (tri-state inverter slide):** it's a normal CMOS inverter with an **extra pair of transistors** on the outside, one pMOS to power and one nMOS to ground. When ENABLE = 0, that outer pair switches **off**, so OUT is connected to **neither** power nor ground, whatever IN is.

> ⚠️ **Rule:** many High-Z outputs **can** be connected to one wire, but **only one of them may be enabled at a time**.

In the BEAG, the address decoder guarantees this: only one comparator can match a given address, so only one tri-state gate is ever enabled.

> 📌 *Additional: a shared wire like this is what makes it a **bus**, a set of wires many devices take turns to use.*

## 6. Computer organisation: buses and adapters

A real computer has several buses, each built for a different job:

| Bus type | Examples | Connects | Style |
|---|---|---|---|
| **High-speed (memory) bus** | DDR4, ARM AHB | CPU ↔ RAM and other high-throughput devices | **wide parallel** (e.g. 128 bits), very high clock (≈ 100–500 MHz) |
| **Local bus** | PCI / PCIe, ARM APB | CPU ↔ the **adapters** of peripheral devices | modern ones tend to be **serial** |
| **Peripheral bus** | USB, HDMI, SATA | adapter ↔ the device itself (display, SSD and so on) | specified by **groups of device makers** (consortia); modern ones tend to be **serial** |

**Adapters** (also called **controllers**) are circuits that:

- give the CPU a set of **memory-mapped registers**, and
- contain the extra circuitry to communicate with, and control, the devices on their peripheral bus.

Example: a monitor adapter sits on the local bus (CPU side) and drives an HDMI cable (device side). The CPU just reads and writes its registers.

> 💡 The BEAG's display and keyboard are tiny versions of this idea: a few memory-mapped registers with a device behind them.

## 7. Real hardware

### A PC

1. **Power supply unit (PSU)**
2. **Motherboard**: the main board everything plugs into
3. **Adapter cards** ("daughter boards") in slots
4. **Data storage bays** (drives)
5. **Front panel** (power and reset buttons)

On the **motherboard**: the **CPU** (one or more cores), **RAM slots** (DDR), **adapter card slots**, **external connectors** (keyboard, serial and so on), **internal connectors** (front panel, storage), **PSU connectors**, and **"bridges"** (historically the **Northbridge** and **Southbridge**) that link the different buses together.

### A mobile phone

1. **System on a chip (SoC)**: the equivalent of a whole PC motherboard, with the CPU **and** the adapters inside **one chip**.
2. **Internal flash storage** for apps and the OS.
3. **Extra adapters** that didn't fit inside the SoC (radio circuitry, display circuitry and so on).

### An ARM system-on-a-chip

Inside the chip, the ARM processor sits on the **AHB** (Advanced High-performance Bus) with the memory controller. A **peripheral bridge** connects that to the **APB** (Advanced Peripheral Bus), where the slower peripherals live: timers, USART (serial ports), SPI, ADC, USB, Ethernet and so on. The **EBI** (External Bus Interface) connects to memory outside the chip.

## 8. Key points

- Computers of every size have **broadly similar internal organisation**.
- Modern computers use **many buses**: high-speed parallel (CPU ↔ RAM), local (CPU ↔ adapters) and peripheral (computer ↔ devices).
- An **adapter** gives the CPU **memory-mapped registers** for controlling a particular peripheral bus and its devices.
- The **minimum hardware to run a general-purpose operating system** typically includes:
  - a CPU with a **32- or 64-bit datapath** and a **memory management unit**;
  - a **data storage device** (SSD, hard disk or SD card) for the OS, programs and user data;
  - **either** a separate **display and keyboard**, **or** a **serial port** for connecting an external "visual display terminal".

---

## Common mistakes

- Thinking `sw` to 0x4000 **stores** a value. It doesn't; it **prints** it. Device addresses aren't storage.
- Forgetting that reading 0x4002 **removes** the key, so read it only once you've seen the ready flag at 0x4001 = 1.
- Mixing up the two parts of an address: the **top** bits choose the part, the **bottom** bits choose the location inside it.
- Forgetting the AND with MemRead/MemWrite. A matching address alone does nothing; the CPU has to ask for a read or write.
- Saying a tri-state output in High-Z is "0". It isn't 0 or 1; it's **disconnected**.
- Enabling two tri-state outputs on the same wire at once. **Only one at a time.**

## Quick summary

- n address bits → 2ⁿ addresses. The BEAG: 16 bits → 0x0000 – 0xFFFF.
- A **memory map** shares the address space between ROM, RAM and devices.
- **Address decoding:** comparator on the top bits → "is it mine?"; the bottom bits → location inside.
- **Memory-mapped I/O:** devices appear as addresses; `lw`/`sw` to them make the device act.
- **Tri-state gates** let several outputs share one wire; only one enabled at a time; the rest are High-Z.
- Real computers: memory bus (fast, parallel), local bus (to adapters), peripheral buses (USB, HDMI, SATA); **adapters** provide memory-mapped registers.

---

## 📝 Quiz

**Q1.** A processor has a **20-bit** address bus. How many memory locations can it address, and what is the highest address in hex?

<details><summary>Answer</summary>

2²⁰ = **1,048,576** locations (1 Mi). The highest address is **0xFFFFF**.
</details>

**Q2.** In the BEAG, which part responds to address **0x2A10**, and which location inside it?

<details><summary>Answer</summary>

Bits 15–12 = **0x2**, so the **RAM**. Bits 11–0 = **0xA10**, so location **0xA10** inside the RAM.
</details>

**Q3.** What is a **memory-mapped register**?

<details><summary>Answer</summary>

A memory address **reserved for a device**. Reading or writing it makes the device perform an action, instead of storing data.
</details>

**Q4.** In the RAM connection circuit, why is the comparator's output ANDed with MemRead and MemWrite?

<details><summary>Answer</summary>

So the RAM only reads or writes when **both** the address is in the RAM's range **and** the CPU is actually asking for a read or write. A matching address on its own isn't a request.
</details>

**Q5.** `r1 = 0x4000` and `r6 = 0x0041`. What does `sw r6,(r1)` do?

<details><summary>Answer</summary>

It prints **'A'** (ASCII 0x41) on the **display**. Nothing is stored.
</details>

**Q6.** What does a tri-state gate output when ENABLE = 0, and how is that done in CMOS?

<details><summary>Answer</summary>

**High-Z**: it is disconnected from both power and ground. An extra outer pair of transistors (pMOS to power, nMOS to ground) turns **off**, cutting OUT off whatever IN is.
</details>

**Q7.** Why can the keyboard's data register and ready flag both connect to the same Read data wire without a short circuit?

<details><summary>Answer</summary>

Each goes through a **tri-state gate**, enabled only when its own address (0x4002 or 0x4001) is read. Only one address can match at a time, so **only one gate is ever enabled**; the other is High-Z.
</details>

**Q8.** Name the three kinds of bus in a modern computer, with one example each.

<details><summary>Answer</summary>

- **High-speed / memory bus**: DDR4 (or ARM AHB).
- **Local bus**: PCIe (or ARM APB).
- **Peripheral bus**: USB, HDMI or SATA.
</details>

**Q9.** What does an **adapter** (controller) do?

<details><summary>Answer</summary>

It gives the CPU **memory-mapped registers** for a particular peripheral bus, plus the circuitry to communicate with and control the devices connected to that bus.
</details>

**Q10.** What's the main difference between a PC motherboard and a phone's system-on-a-chip?

<details><summary>Answer</summary>

A PC spreads the CPU, bridges and adapters across a **motherboard and add-in cards**. A phone's **SoC** puts the CPU **and** most adapters inside **one chip**, with only a few extra adapters (radio, display) outside it.
</details>

**Q11.** List the typical minimum hardware needed to run a general-purpose operating system.

<details><summary>Answer</summary>

- A CPU with a **32- or 64-bit datapath** and a **memory management unit**.
- A **data storage device** (SSD, HDD or SD card).
- A **display and keyboard**, **or** a **serial port** for an external terminal.
</details>
