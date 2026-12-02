# Lesson 5.5 — Serial Communications

> Based on lecture slides **5.5 Serial communications** (COMP20020).
> ⬅️ [5.4 Memory-Mapped Devices & Buses](18-memory-mapped-devices-buses.md) · [Index](../README.md)

## What are we learning?

How a computer sends data to another device **one bit at a time**:

1. **Serial vs parallel** communication, and why serial won.
2. **Shift registers**: converting a word to bits and back.
3. Why **standards** matter.
4. Three serial standards: **SPI**, **RS-232** and **LVDS**.

Prerequisite: shift registers and flip-flops from [Lesson 4.2](12-synchronous-circuits.md).

---

## 1. Serial vs parallel

**Serial communication** is sending data **one bit at a time** across a communication channel (for example, an optical fibre).

| | Parallel | Serial |
|---|---|---|
| How | a group of bits at the **same time**, on many separate wires | one bit after another, on **one wire or a pair of wires** |
| Example | the ALU sending its result to a register | USB, SATA, HDMI |

The problem: the ALU produces bits **in parallel**, as a whole **word**. So serial communication needs a way to:

1. **remember** the word and **send it out one bit at a time**, and
2. **reassemble** the bits back into a word at the receiving end.

### Why serial has largely replaced parallel (outside chips)

- **More pins make chips more expensive** and circuit boards more complex.
- Serial needs **more complex transmitters and receivers**, but improvements in chip technology have made that extra hardware cost **insignificant**.

So overall, serial designs are **cheaper**.

## 2. Shift registers

A shift register is a chain of D flip-flops on **one shared clock**, where each flip-flop's Q feeds the next one's D. On every clock edge, every bit moves **one place along**.

### Parallel-In Serial-Out (PISO): the transmitter

- 4 D flip-flops (Tx3, Tx2, Tx1, Tx0), with a **2:1 MUX** in front of each D input.
- The MUXes are controlled by a **Load/Shift** signal:
  - **Load:** each MUX passes a data input (D3, D2, D1, D0), so on the next clock edge the **whole word is loaded at once** (parallel in).
  - **Shift:** each MUX passes the **previous flip-flop's Q** (the first one gets a constant 0), so each clock edge moves the bits one place towards the output.
- **Serial Data Out** is the last flip-flop's Q (Tx0). One bit leaves per clock.

### Serial-In Parallel-Out (SIPO): the receiver

- 4 D flip-flops (Rx3, Rx2, Rx1, Rx0) in a plain chain.
- **Serial Data In** goes into the first D. Each clock edge shifts the bits one place along.
- After **4 clock edges**, all 4 bits are in place and can be read **at once** (parallel out).

### Serial synchronous communication (the two joined up)

```
Transmitter (PISO) ──DATA──▶ Receiver (SIPO)
        └───────────CLK────────────┘   (same clock)
```

The transmitter's serial output connects to the receiver's serial input with a **DATA** wire, and both share a **CLK** wire. Load the word, then shift 4 times: the word now sits in the receiver. Because a clock wire travels with the data, this is called **synchronous** serial communication.

> 💡 Logisim-evolution has a built-in **Shift Register** component (Memory library) that does all of this, with Load/Shift options in its properties.

## 3. Why standards matter

- Digital designs **reuse** existing components and modules heavily.
- Designing new components, modules and especially **integrated circuits** is laborious and expensive: **design once, use many times**.
- Market competition and the wish to avoid **vendor lock-in** drive **standard interfaces** for each kind of component.
- So a digital system can be seen as a **hierarchy of modules** that talk to each other across **well-defined interfaces**.

### Common serial standards

| Speed | Standards | Used for |
|---|---|---|
| **High speed**, based on **differential signalling** | USB, SATA, SAS, PCIe, FireWire, Thunderbolt, DVI, HDMI, DisplayPort, FPD-Link, SD card UHS-II, S/PDIF | SSDs and hard drives, cameras, displays, hi-fi audio |
| **Lower speed** (simpler hardware and cables) | RS-232 ("serial port"), SPI, I²C, 1-Wire, JTAG | system console, software debugging, hardware testing, firmware updates |

## 4. SPI: Serial Peripheral Interface

Invented at **Motorola in the 1980s**. One **master**, several **slaves**.

### The four kinds of wire

| Wire | Name | Driven by |
|---|---|---|
| **SCLK** | Serial Clock | master |
| **MOSI** | Master Out, Slave In (data from the master) | master |
| **MISO** | Master In, Slave Out (data from the slave) | slave |
| **SS** | Slave Select (often **active low**), one per slave | master |

SCLK, MOSI and MISO are shared by all the slaves; each slave has **its own SS** wire, so the master picks which slave it's talking to.

### How data moves

- The master and the slave each have a **shift register** of the same size (for example 8 bits). Together they form a **ring**.
- The master **selects** a slave by activating its SS line.
- On each clock edge, **both** shift out one bit onto their output line, to the other side. So the master's word moves into the slave **while** the slave's word moves into the master.
- Data is usually shifted out **most significant bit first**.

After 8 clocks, the master and slave have **swapped** their 8-bit words.

### Pros and cons

| Advantages | Disadvantages |
|---|---|
| Very simple hardware | Speed limited to a few MHz (hundreds of kbit/s) |
| Not limited to 8 bits: any word length | **No way for the slave to pause** the master |
| Only **4 pins** | Other comparable interfaces need only 3, 2 or even 1 pin |

Typical uses: relatively low-speed devices such as **temperature sensors** or **SD cards**.

## 5. RS-232: the "serial port"

**Recommended Standard 232**, introduced by the **Electronic Industries Association (EIA)** in the **1960s** to connect computers to telecommunications equipment. In the 1960s–70s a terminal (for example a teletype) was connected by RS-232 to a **modem**, the modem sent the data over the phone line to another modem, and that modem was connected by RS-232 to a mainframe computer.

**Today:** engineers and IT administrators use RS-232 (and its variants) to connect a laptop to the **maintenance console** of Linux-based devices, such as TV set-top boxes and CCTV video recorders.

### Two key properties

- **Character-oriented:** data is sent as a stream of **characters**. "HELLO" is sent as the ASCII codes 72, 69, 76, 76, 79.
- **Asynchronous:** there is **no clock wire**, and characters are sent **whenever they're ready**, for example as a user types 'h' (104) then 'i' (105), with gaps in between.

### Minimal wiring

| Wire | Purpose |
|---|---|
| **TxD** | transmit data |
| **RxD** | receive data |
| **GND** | ground (common reference) |

Only **3 wires** for two-way communication (TxD of one side goes to RxD of the other), or **2 wires** for one-way. The full **DE-9** connector has 9 pins, including extra control lines such as RTS, CTS, DTR, DSR, CD and RI.

### How one character is sent: ASCII 'K'

'K' = **0100 1011** = **0x4B**. With no clock wire, the receiver needs to know when a character starts and ends, so each one is **framed**:

| Start | b0 | b1 | b2 | b3 | b4 | b5 | b6 | b7 | Stop |
|---|---|---|---|---|---|---|---|---|---|
| **0** | 1 | 1 | 0 | 1 | 0 | 0 | 1 | 0 | **1** |

- The line **idles at 1**.
- A **start bit (0)** marks the beginning of a character.
- The 8 data bits follow, **least significant bit (b0) first**. Read right to left (b7 … b0): 0100 1011 = 'K'.
- A **stop bit (1)** marks the end, and the line returns to idle.

> ⚠️ RS-232 sends **LSB first**; SPI usually sends **MSB first**.

### Baud rate

- **Baud rate** = the number of **symbols** sent per second.
- In RS-232, a symbol is one voltage reading, **high or low**.
- One 8-bit character with no parity checking takes **10 symbols**: 1 start + 8 data + 1 stop.
- So **throughput (bytes per second) ≈ baud rate ÷ 10**.

**Example:** at 9600 baud, about 9600 ÷ 10 = **960 characters per second**.

## 6. LVDS: Low-Voltage Differential Signalling

**LVDS** is a technical standard (**TIA/EIA-644**; the slide writes "664", a typo) for the electrical side of **differential signalling**. It's used by **SATA, FireWire and FPD-Link**, and other high-speed interfaces (**USB, PCIe**) use the same principle.

> 📌 *Additional: "differential" means each signal uses a **pair** of wires carrying opposite signals. The receiver looks at the **difference** between them (which way the current flows), not at the voltage of one wire against ground.*

### Clocking information

Like RS-232, LVDS has **no separate clock wire**. The clock information is **built into the data signal** by either:

- inserting **start and stop bits**, which guarantee regular transitions that act like a clock, or
- **8b/10b encoding**: sending each 8 bits as a 10-bit pattern that is guaranteed to change often enough.

### Compared with other serial standards

| LVDS has **lower** | LVDS **requires** |
|---|---|
| electromagnetic emissions (from coupling between wires) | carefully designed cables or circuit-board tracks |
| sensitivity to interference (which changes voltage, but not the direction of current) | special transmitter and receiver circuits, **not ordinary logic gates** |
| effect on the voltage and noise of the power supply lines | |
| power consumption | |

## 7. Summary (from the slides)

- Digital systems are built from **standardised components**, which needs standard communication interfaces.
- Serial communication needs more complex hardware than parallel, but uses **fewer chip pins**, so designs are **cheaper overall**.
- **SPI** is used for relatively low-speed devices, such as temperature sensors or SD cards.
- **RS-232** is widely used for connecting to the consoles of Linux-based embedded devices.
- Most **high-speed** interfaces, such as SATA and PCIe, are based on **differential signalling**.

---

## Common mistakes

- Thinking serial is used because it's **faster per wire**. The main reason is **fewer pins → cheaper**.
- Mixing up the shift registers: **PISO** sends (transmitter), **SIPO** receives.
- Forgetting the MUXes in a PISO register. Without them, it can't **load** a word in parallel.
- Mixing up MOSI and MISO: **MOSI = Master Out**, so data **from** the master.
- Saying SPI or RS-232 has a clock wire when it doesn't: **SPI has SCLK; RS-232 has none** (it's asynchronous).
- Writing RS-232 bits in the wrong order. Data goes **LSB first**, between a **start 0** and a **stop 1**.
- Dividing the baud rate by **8**. Each character takes **10** symbols, so divide by **10**.

## Quick summary

- Serial = one bit at a time on one wire (or pair). It needs fewer pins than parallel.
- **PISO** shift register (with a Load/Shift MUX per stage) sends; **SIPO** receives.
- **SPI:** SCLK, MOSI, MISO, SS; master/slave shift registers swap words; usually MSB first; simple but slow.
- **RS-232:** asynchronous, character-oriented; TxD/RxD/GND; frame = start 0 + 8 data bits (LSB first) + stop 1; bytes/s ≈ baud ÷ 10.
- **LVDS:** differential signalling, no clock wire (clock embedded), low noise and power, but needs special circuits and cables.

---

## 📝 Quiz

**Q1.** Give two reasons why serial communication has largely replaced parallel communication outside chips.

<details><summary>Answer</summary>

- More pins make chips **more expensive** and boards more complex; serial needs far fewer pins.
- Serial needs more complex transmitters and receivers, but chip technology has made that extra cost **insignificant**.
</details>

**Q2.** What does the Load/Shift signal do in a Parallel-In Serial-Out shift register?

<details><summary>Answer</summary>

It controls the MUX in front of each flip-flop. **Load:** each flip-flop takes its data input, so the whole word is loaded at once. **Shift:** each flip-flop takes the previous one's output, so the bits move one place towards Serial Data Out on each clock.
</details>

**Q3.** How many clock edges does a 4-bit SIPO receiver need to collect a full word?

<details><summary>Answer</summary>

**4**, one per bit.
</details>

**Q4.** Name SPI's four kinds of wire and who drives each one.

<details><summary>Answer</summary>

- **SCLK** (serial clock): master.
- **MOSI** (Master Out Slave In): master.
- **MISO** (Master In Slave Out): slave.
- **SS** (Slave Select, often active low): master, one per slave.
</details>

**Q5.** After 8 clock edges of an 8-bit SPI transfer, what has happened to the master's and slave's data?

<details><summary>Answer</summary>

They have **swapped**: the master's word is now in the slave's shift register, and the slave's word is in the master's.
</details>

**Q6.** Give one advantage and one disadvantage of SPI.

<details><summary>Answer</summary>

Advantages (any one): very simple hardware; any word length; only 4 pins.
Disadvantages (any one): only a few MHz; the slave can't pause the master; other interfaces need fewer pins.
</details>

**Q7.** Why is RS-232 called **asynchronous**?

<details><summary>Answer</summary>

There is **no clock wire**, and characters are sent whenever they're ready, with gaps between them. The receiver uses the **start bit** to find each character.
</details>

**Q8.** Write the full RS-232 frame for ASCII **'A'** (0x41 = 0100 0001), from first bit sent to last.

<details><summary>Answer</summary>

Start **0**, then b0…b7 = **1 0 0 0 0 0 1 0**, then stop **1**:

**0 1000 0010 1**
</details>

**Q9.** A serial port runs at **115,200 baud** with 8 data bits and no parity. Roughly how many bytes per second can it send?

<details><summary>Answer</summary>

Each byte takes 10 symbols, so 115,200 ÷ 10 ≈ **11,520 bytes per second**.
</details>

**Q10.** Which three wires make a minimal two-way RS-232 connection?

<details><summary>Answer</summary>

**TxD, RxD and GND.** (TxD on one side connects to RxD on the other.)
</details>

**Q11.** LVDS has no clock wire. Give the two ways the clock information is carried.

<details><summary>Answer</summary>

- Inserting **start and stop bits** to guarantee regular transitions.
- **8b/10b encoding** of the data.
</details>

**Q12.** Give two advantages of LVDS and one thing it requires.

<details><summary>Answer</summary>

Advantages (any two): lower electromagnetic emissions; less sensitive to interference; less impact on power supply noise; lower power.
Requires (any one): carefully designed cables/PCB tracks; special transmitter and receiver circuits rather than ordinary logic gates.
</details>
