# UVM Verification of an SPI Slave Driving a Single-Port RAM

Two UVM environments for one design: an SPI slave that receives 10-bit command words over a serial link and executes them against a 256 x 8 single-port RAM.

- `UVM_DUAL_PORT_RAM/` verifies the RAM on its own, at the command-word interface.
- `uvm_spi_wrapper/` verifies the whole path, SPI slave feeding the RAM, with both agents in one test.

SystemVerilog and UVM, run in Questa. Built as the final project of my digital verification training.

## The design under test

**`SPI_Slave`** is a serial-to-parallel command receiver. It samples MOSI while SS_n is low and assembles a 10-bit word: two opcode bits and eight payload bits. Its state machine runs `IDLE → CHK_CMD → WRITE / READ_ADD / READ_DATA`, asserts `rx_valid` with the assembled word on `rx_data[9:0]`, and shifts the RAM's `tx_data[7:0]` back out on MISO with `tx_valid`.

**`Dp_Sync_RAM`** is a 256 x 8 memory that decodes the opcode in `din[9:8]` on every `rx_valid`:

| `din[9:8]` | Operation |
| --- | --- |
| `2'b00` | Latch `din[7:0]` as the write address |
| `2'b01` | Write `din[7:0]` to `mem[write_addr]` |
| `2'b10` | Latch `din[7:0]` as the read address |
| `2'b11` | Read `mem[read_addr]` into `dout`, pulse `tx_valid` |

So the interface carries a small command language rather than an address-and-data bus, and both environments verify that language.

## Environment 1: the RAM on its own

```mermaid
graph TD
    T[ram_test] --> E[ram_env]
    E --> A[ram_agent]
    A --> SQ[ram_sequencer]
    A --> DR[ram_driver]
    A --> MO[ram_monitor]
    A --> CFG[ram_config_obj]
    DR --> IF[ram_if]
    IF --> DUT[Dp_Sync_RAM]
    IF -->|din, rst_n, rx_valid| GIF[ram_G_if]
    GIF --> GM[RAM_GOLD<br/>reference RTL model]
    MO -->|ram_seq_item| SB[ram_scoreboard]
    MO -->|ram_seq_item| COV[ram_coverage]
```

The DUT is driven through `ram_if`. A separate RTL reference model of the RAM (`RAM_GOLD`) sits behind a second interface, `ram_G_if`, whose stimulus signals are wired straight off `ram_if` in `top_module.sv`, so both see the same commands on the same cycle. The monitor samples both, packs the DUT outputs (`dout`, `tx_valid`) and the golden outputs (`dout_G`, `tx_valid_G`) into one `ram_seq_item`, and broadcasts it to the scoreboard and the coverage collector.

**Files:** `RAM.sv` (DUT), `RAM_golden_model.sv`, `RAM_if.sv`, `RAM_G_if.sv`, `RAM_agent.sv`, `RAM_driver.sv`, `RAM_monitor.sv`, `RAM_sequencer.sv`, `RAM_sequence.sv` (the item), `RAM_only_write_seq.sv`, `RAM_only_read_seq.sv`, `RAM_read_write_seq.sv`, `RAM_reset_seq.sv`, `RAM_env.sv`, `RAM_scoreboard.sv`, `RAM_coverage_collector.sv`, `RAM_assirtions.sv`, `RAM_config_obj.sv`, `RAM_test.sv`, `top_module.sv`.

**Test:** one test, `ram_test`. It runs four sequences in order: `ram_reset_seq`, then `ram_main_seq1` (5000 randomised write commands), `ram_main_seq2` (5000 randomised read commands) and `ram_main_seq3` (5000 randomised read and write commands).

## Environment 2: the SPI slave driving the RAM

```mermaid
graph TD
    T[SPI_test] --> ES[SPI_env]
    T --> ER[ram_env<br/>passive]
    ES --> AS[SPI_agent]
    AS --> SQS[SPI_sequencer]
    AS --> DRS[SPI_driver]
    AS --> MOS[SPI_monitor]
    DRS --> WIF[SPI_wrapper_if]
    WIF --> SLV[SPI_Slave]
    SLV -->|rx_valid, rx_data| RAM[Dp_Sync_RAM]
    WIF --> GMW[SPI slave golden model<br/>+ RAM_GOLD]
    MOS -->|SPI_seq_item| SBS[SPI_scoreboard]
    MOS -->|SPI_seq_item| COVS[SPI_coverage]
    ER --> AR[ram_agent<br/>monitor + scoreboard + coverage]
    AR --> RIF[ram_if / ram_G_if]
```

Here the SPI agent is active and drives the serial link; the RAM agent runs passive and watches the RAM's command interface from inside the wrapper. `SPI_test` builds both environments and runs `SPI_reset_seq` plus `SPI_main_seq1` to `SPI_main_seq4` on the SPI sequencer, each 5000 randomised transactions, then the RAM reset and the three RAM sequences on the RAM sequencer.

**SPI-side files:** `SPI_Slave.sv`, `SPI_wrapper_if.sv`, `SPI_wrapper_G_if.sv`, `SPI_agent.sv`, `SPI_driver.sv`, `SPI_monitor.sv`, `SPI_sequencer.sv`, `SPI_sequence.sv`, `SPI_main_seq1.sv` to `SPI_main_seq4.sv`, `SPI_reset_seq.sv`, `SPI_env.sv`, `SPI_score_board.sv`, `SPI_slave_golden_model.sv`, `SPI_coverage_collector.sv`, `SPI_config_obj.sv`, `SPI_test.sv`, `top_module.sv`. The RAM-side files are duplicated into this directory so the wrapper test can instantiate the same RAM environment.

**Test:** one test, `SPI_test`.

## What the scoreboards compare

**RAM scoreboard** (`RAM_scoreboard.sv`) takes one `ram_seq_item` per transaction from an analysis FIFO. Each item carries both what the DUT produced and what the golden model produced. If `dout`/`tx_valid` disagree with `dout_G`/`tx_valid_G`, it raises `uvm_error` with the transaction printed in full; at `report_phase` it prints total successful and total failed transactions.

**SPI scoreboard** (`SPI_score_board.sv`) compares the serial output: whenever `SS_n` is high it checks `MISO` against `MISO_G` from the SPI slave golden model, and raises `uvm_error` with the reference value on a mismatch.

## Assertions

Three properties, all with a matching `cover` so that hitting them is visible in the coverage report:

| Property | Where | What it checks |
| --- | --- | --- |
| `p1` | `RAM.sv`, inside `ifdef SIM_PARAM` | After a read command (`din[9:8] == 2'b11`), next cycle `dout` equals `mem[past(read_addr)]` |
| `p2` | `RAM.sv`, inside `ifdef SIM_PARAM` | After a write command (`din[9:8] == 2'b01`), next cycle `mem[write_addr]` holds `past(din[7:0])` |
| `p3` | `RAM_assirtions.sv`, bound onto the DUT | After a read command, next cycle `tx_valid` is high |

`p1` and `p2` live inside the DUT behind `SIM_PARAM`, so the compile must pass `+define+SIM_PARAM`. `p3` is in a separate module bound onto `Dp_Sync_RAM` from `top_module.sv`.

## Coverage

**RAM covergroup** (`ram_coverage`, 6 coverpoints, 200 bins): `rx_valid_cp` (enabled/disabled), `operation_cov` (one bin per opcode), `write_add_cp` (the 8-bit write address split into 64 ranges, sampled only when the opcode is a write address), `read_add_cp` (the same for read addresses), `tx_valid_cv`, `dout_cv`.

**SPI covergroup** (`SPI_coverage`, 9 coverpoints, 144 bins): `rst_n_cp`, `SS_n_cp`, `MOSI_cp`, `MISO_cp`, `MOSI_seq_cp`, `rx_valid_cp`, `tx_valid_cp`, `rx_data_cp`, `tx_data_cp`.

## Results

Taken from the coverage reports committed with the project (`fcover_report.txt` in each directory), not re-run for this README.

**RAM environment:** total covergroup coverage **100%** (200 of 200 bins) and total directive coverage **100%** (3 of 3).

| Item | Hits |
| --- | --- |
| `rx_valid_cp` enabled / disabled | 14,861 / 138 |
| `operation_cov` write_data / read_data / write_add / read_add | 4,186 / 4,176 / 3,322 / 3,315 |
| `cover p1` (read returns the addressed word) | 457 |
| `cover p2` (write lands in the addressed location) | 4,154 |
| `cover p3` (read command produces tx_valid) | 4,138 |

**SPI environment:** total covergroup coverage **94.44%** across two covergroups, and total directive coverage **43.75%** (7 of 16 covers hit).

| Covergroup | Coverage | Detail |
| --- | --- | --- |
| `ram_coverage` | 100% | all six coverpoints covered |
| `SPI_coverage` | 88.88% | 140 of 144 bins; `MOSI_seq_cp` is at zero, the other eight coverpoints are at 100% |

The honest summary: the RAM environment closes cleanly, and the wrapper environment has one coverpoint that never fires and roughly half its assertion covers untouched. That gap is the next thing to close, and I would rather show it than quote the good number alone.

## How to run it

Questa, one environment at a time. Each directory has its own `run.do`.

```tcl
# RAM environment
cd UVM_DUAL_PORT_RAM
vsim -do run.do
```

which runs:

```tcl
vlib work
vlog -sv +define+SIM_PARAM *v
vsim -voptargs=+acc work.top -classdebug -uvmcontrol=all
add wave -position insertpoint sim:/top/ramif/*
run -all
```

```tcl
# SPI wrapper environment
cd uvm_spi_wrapper
vsim -do run.do
```

which runs the same flow against `sim:/top/spiwrapperif/*` and `sim:/top/spiwrappergif/*`.

The `+define+SIM_PARAM` matters: without it the two inline properties in `Dp_Sync_RAM` are not compiled in. The test that runs is chosen by `run_test("ram_test")` and `run_test("SPI_test")` in each `top_module.sv`.

`uvm_spi_wrapper/task.do` is a leftover from the earlier non-UVM flow and does not run against this repository: it references `pack1.sv`, `tb.sv` and `top.sv`, none of which exist here. Use `run.do`.

## Known gaps

- `MOSI_seq_cp` never fires in the wrapper environment, and 9 of the 16 assertion covers are untouched.
- In `SPI_test` the RAM agent is configured `UVM_PASSIVE`, and a passive agent creates only its monitor: `sqr` and `drv` are built inside an `if (ram_active == UVM_ACTIVE)` branch. The test still calls `ram_env_obj.agt.sqr` to start the RAM sequences, so those calls have no sequencer behind them. Either the agent should be active in that test, or the RAM sequences should not run.
- The Questa build trees (`work/`), waveform files (`vsim.wlf`) and simulator metadata are committed. They should be gitignored.
- No `+UVM_TESTNAME` support: each environment hardcodes its test in `top_module.sv`, so adding a second test means editing the top.

## My part

Both environments, the sequences, scoreboards, coverage collectors and the golden models were written by me as the final project of my digital verification training. The DUT (`SPI_Slave.sv`, `RAM.sv`) is the exercise design the project was built around.
