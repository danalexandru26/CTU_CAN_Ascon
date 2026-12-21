# CTU_CAN_Ascon

Vivado 2025.2 project for the Digilent Arty Z7-20 (xc7z020clg400-1). It puts two
[CTU CAN FD](https://github.com/Logic-Design-Services/CTU-CAN-FD) controllers and an
Ascon-AEAD128 encryption block (`secModule_AXI`) in the Zynq PL, all driven from the PS
over AXI. It is the hardware side of a CANsec-over-CAN-FD prototype that uses Ascon
instead of AES.

The bare-metal firmware lives in a separate repo
([CTU-CAN-FD-Firmware](https://github.com/danalexandru26/CTU-CAN-FD-Firmware)).

## Block designs

`CAN_Double_Node_System` is the current top (`CAN_Double_Node_System_wrapper`).

| Block | Address | Notes |
|---|---|---|
| CTU CAN FD node 0 | `0x43C0_0000` (64 KB) | SmartConnect M00, AXI APB bridge (APB4) |
| CTU CAN FD node 1 | `0x43C1_0000` (64 KB) | SmartConnect M01, AXI APB bridge (APB4) |
| `secModule_AXI` | `0x43C2_0000` (64 KB) | SmartConnect M02, AXI-Lite slave |

- Clock: `FCLK_CLK0` at 100 MHz for everything. Reset from `rst_ps7_0_100M`.
- CAN bus: both `can_tx` lines go into a 1-bit AND gate (`CAN_LOGIC_AND_BUS`), whose
  output feeds both `can_rx`. No transceiver, the bus stays inside the fabric.
- Interrupts: only node 0 `irq` is wired, to `IRQ_F2P[0]`. Node 1 and the sec block
  have no interrupt; the firmware polls.
- ILA: `ila_tx_network` on both `can_tx` lines, 131072 samples deep.
- Both CTU nodes use the wrapper defaults: 2 TXT buffers, 128-word RX buffer, no
  filters, test registers on. TXT buffers were cut from 4 to 2 to meet timing at
  100 MHz, so the driver must only use buffers 1 and 2.

`CAN_System` is the older single-node design (one CTU node at `0x43C0_0000`, `can_tx`
looped to `can_rx`). It is still in the project but no longer the top.

## secModule_AXI

AXI-Lite wrapper around `sec`: input FIFO, word scheduler and the Ascon core
(Ascon-AEAD128, encrypt only for now, 64-bit tag). 16 registers of 32 bits:

| Offset | Name | Access | Bits |
|---|---|---|---|
| `0x00` | CTRL | W | [0] rst, [1] start, [2] in_wr, [3] out_rd (1-cycle pulses) |
| `0x04` | STATUS | R | [0] busy, [1] done, [2] in_full, [3] out_empty |
| `0x08`-`0x14` | KEY0-3 | RW | key[127:0], KEY0 = bits 31:0 |
| `0x18`-`0x24` | NONCE0-3 | RW | nonce[127:0], NONCE0 = bits 31:0 |
| `0x28` | IN_DATA | RW | input data word |
| `0x2C` | IN_CTRL | RW | [3:0] keep, [4] last |
| `0x30` | OUT_DATA | R | output data word |
| `0x34` | OUT_CTRL | R | [3:0] keep, [4] last |
| `0x38` | TAG0 | R | tag[31:0] |
| `0x3C` | TAG1 | R | tag[63:32] |

Write IN_DATA and IN_CTRL first, then pulse in_wr to push the word into the FIFO.
`done` is only a one-cycle pulse, so software should wait for `busy == 0` and
`out_empty == 0` instead of polling `done`.

The sec RTL (`sec.sv`, `wordSender.sv`, `Sync_FIFO.sv`, `ascon_core_flat_xim.sv`) is in my
word scheduler repo, which you need to clone separately:
[Sequential-Word-Scheduler](https://github.com/danalexandru26/Sequential-Word-Scheduler).
The IP expects it at `D:\Sequential-Word-Scheduler`.

The project uses the packaged IP from `../ip_repo/secModule_AXI_1_0`, outside this repo.
`ip_repo/secModule_AXI_1_0/` in this repo is a copy of that folder (taken 2026-12-21),
kept here for reference. The project does not use it. It is not updated
automatically: when the IP is repackaged in `../ip_repo`, copy it over again by hand.
The copies under `CTU_CAN_Ascon.srcs/sources_1/imports/new/` (`sec.sv`,
`wordSender.sv`, `Sync_FIFO.sv`, `ascon_core_flat_xim.sv`) are disabled in the project
and not used for synthesis.

## Results

Implementation with `Performance_ExplorePostRoutePhysOpt` at 100 MHz:

| | |
|---|---|
| WNS / WHS | +0.062 ns / +0.051 ns |
| LUT | 7,882 (14.8 %) |
| FF | 5,844 (5.5 %) |
| BRAM tiles | 15 |

The worst path is inside CTU node 1, from a bit-timing register to the bit-timing
segment meter, not in the sec block.

On the board (firmware app `CTU_CAN_FD_DUAL_NODE_FIRMWARE`):

- Ascon known-answer test, 8-byte message: ciphertext and tag match.
- 1000 random frames (random key, nonce and 1-56 byte payload), encrypted by sec, sent
  from node 0 to node 1 at 1 Mbit/s arbitration / 5 Mbit/s data: 1000/1000 received
  correctly. Average per frame: about 21.8 us in sec (including AXI-Lite traffic) and
  139 us in total.

## What is in git

| Path | What it is |
|---|---|
| `CTU_CAN_Ascon.xpr` | Vivado project |
| `CTU_CAN_Ascon.srcs/sources_1/new/ctu_can_fd_top_apb_wrapper.vhd` | Wrapper with Xilinx interface attributes so the block design sees `s_apb` as one APB bus |
| `CTU_CAN_Ascon.srcs/sources_1/bd/` | Both block designs (`.bd`, `.bda`, `ui/`) and each IP's `.xci` |
| `CTU_CAN_Ascon.srcs/sources_1/imports/new/` | Unused copies of the sec sources (see above) |
| `ip_repo/secModule_AXI_1_0/` | Copy of the sec AXI-Lite IP, updated by hand (see above) |
| `external/CTU-CAN-FD` | CTU CAN FD, git submodule |
| `project.sigasi` | Sigasi project file |

Everything Vivado regenerates (`.runs`, `.gen`, `.cache`, IP output products, `.xsa`,
`.bit`, `.ltx`) is ignored, see `.gitignore`.

## Notes

- All CTU CAN FD sources must be in the VHDL library `ctu_can_fd_rtl`. The wrapper
  stays in `xil_defaultlib`.
- The upstream packaged CTU IP (`src/component.xml`) is stale, so the core is added as a
  module reference through the wrapper.
- The AXI APB bridges must be set to APB4. With APB3, `pstrb` is tied to 0 and every
  register write is dropped.
- When exporting the XSA for Vitis, untick "Include binary".

## Building from a clean clone

```
git clone --recurse-submodules https://github.com/danalexandru26/CTU_CAN_Ascon
```

Then open `CTU_CAN_Ascon.xpr` in Vivado 2025.2 and generate the bitstream.

The project still points at files outside the repo, so a clean clone will not build as
is:

- CTU CAN FD sources in `D:\CTU-CAN-FD\src`, not the `external/CTU-CAN-FD` submodule.
- The constraints file `..\..\Arty-Z7-20-Master.xdc`.
- The sec IP repository `..\ip_repo\secModule_AXI_1_0` (a copy is in `ip_repo/`) and
  the sec RTL from the
  [Sequential-Word-Scheduler](https://github.com/danalexandru26/Sequential-Word-Scheduler)
  repo, cloned to `D:\Sequential-Word-Scheduler`.
