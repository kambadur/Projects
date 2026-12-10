# Projects

Personal embedded systems & FPGA project collection.

## Structure

| Directory    | Contents                                                                                          |
| ------------ | ------------------------------------------------------------------------------------------------- |
| `fpga/`      | Vivado projects (Zynq-7000, MicroBlaze, Artix-7), RTL + testbenches, Xilinx System Generator examples |
| `embedded/`  | Bare-metal firmware: nRF52 (SEGGER Embedded Studio), STM32F4 (CubeIDE), RP2040 (Pico SDK), C exercises |
| `pcb/`       | KiCad designs (Pmod DA2) + reference datasheets                                                   |
| `notes/`     | Course notes & Simulink Power Electronics lab material (PE1/PE2, lecture PDFs)                    |

## Conventions

- Build artifacts are **not** tracked — see `.gitignore`: simulation output (`*.vvp`),
  compiled binaries (`a.out`, `*.elf`, `*.map`), generated files (`compile_commands.json`),
  KiCad backups/autosaves/locks, Vivado caches & checkpoints (`.cache/`, `.runs/`, `*.dcp`).
- Simulation waveforms (`.vcd`) and large build outputs stay local.
