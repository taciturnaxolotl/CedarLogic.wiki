# WebAssembly Engine

CedarLogic's simulation engine is available as a standalone WebAssembly module. This lets you run digital logic simulations in the browser or in Node.js without the desktop application.

The WASM bundle includes TypeScript type definitions and weighs ~385KB total (96KB JS + 289KB WASM).

## Installation

### From GitHub Releases

Download `CedarLogic-<version>-wasm.tar.gz` from the [Releases](https://github.com/taciturnaxolotl/cedarlogic/releases) page. The archive contains:

- `cedarlogic.js` — Emscripten loader
- `cedarlogic.wasm` — compiled simulation engine
- `cedarlogic.d.ts` — TypeScript type definitions
- `package.json` — npm package metadata

### From npm

```bash
npm install @cedarville/cedarlogic-engine
```

## Quick Start

```ts
import CedarLogic from "@cedarville/cedarlogic-engine";

const engine = await CedarLogic();
const circuit = new engine.Circuit();

// Create an AND gate with 2 inputs
const and = circuit.newGateAuto("AND");
circuit.setGateParameter(and, "INPUT_BITS", "2");

// Create driver gates to provide input signals
const drv0 = circuit.newGateAuto("DRIVER");
circuit.setGateParameter(drv0, "OUTPUT_BITS", "1");
circuit.setGateParameter(drv0, "OUTPUT_NUM", "1"); // drives HIGH

const drv1 = circuit.newGateAuto("DRIVER");
circuit.setGateParameter(drv1, "OUTPUT_BITS", "1");
circuit.setGateParameter(drv1, "OUTPUT_NUM", "1"); // drives HIGH

// Create wires and connect everything
const w0 = circuit.newWireAuto();
const w1 = circuit.newWireAuto();
const wOut = circuit.newWireAuto();

circuit.connectGateOutput(drv0, "OUT_0", w0);
circuit.connectGateOutput(drv1, "OUT_0", w1);
circuit.connectGateInput(and, "IN_0", w0);
circuit.connectGateInput(and, "IN_1", w1);
circuit.connectGateOutput(and, "OUT", wOut);

// Run simulation
const result = circuit.step();
console.log(result.changedWires); // [{id: ..., state: 1}, ...]
console.log(circuit.getWireState(wOut)); // 1 (ONE)

// Clean up (frees C++ memory)
circuit.delete();
```

## API Reference

### Module Constants

| Constant | Value | Description |
|----------|-------|-------------|
| `ZERO` | `0` | Logic low |
| `ONE` | `1` | Logic high |
| `HI_Z` | `2` | High impedance (floating) |
| `CONFLICT` | `3` | Two drivers disagree |
| `UNKNOWN` | `4` | Uninitialized / indeterminate |

### Circuit

#### Creating and Destroying Elements

| Method | Description |
|--------|-------------|
| `newGateAuto(type)` | Create a gate, returns auto-assigned ID |
| `newGate(type, id)` | Create a gate with a specific ID |
| `newWireAuto()` | Create a wire, returns auto-assigned ID |
| `newWire(id)` | Create a wire with a specific ID |
| `deleteGate(id)` | Delete a gate and disconnect its wires |
| `deleteWire(id)` | Delete a wire and disconnect it from gates |

#### Connecting Elements

| Method | Description |
|--------|-------------|
| `connectGateInput(gateID, inputName, wireID)` | Connect a wire to a gate's input pin |
| `connectGateOutput(gateID, outputName, wireID)` | Connect a gate's output pin to a wire |
| `disconnectGateInput(gateID, inputName)` | Disconnect a gate input |
| `disconnectGateOutput(gateID, outputName)` | Disconnect a gate output |

#### Parameters

| Method | Description |
|--------|-------------|
| `setGateParameter(gateID, name, value)` | Set a gate parameter (all values are strings) |
| `getGateParameter(gateID, name)` | Get a gate parameter value |
| `setGateInputParameter(gateID, inputID, name, value)` | Set an input pin parameter |
| `setGateOutputParameter(gateID, outputID, name, value)` | Set an output pin parameter |

#### Simulation

| Method | Returns | Description |
|--------|---------|-------------|
| `step()` | `StepResult` | Advance one timestep |
| `stepN(n)` | `StepResult` | Advance n timesteps |
| `stepOnlyGates()` | `void` | Re-evaluate gates without advancing time |
| `getWireState(wireID)` | `WireState` | Get current state of a wire |
| `getSystemTime()` | `number` | Get current simulation time |
| `destroyAllEvents()` | `void` | Clear the event queue |
| `delete()` | `void` | **Must call when done** — frees C++ memory |

The `StepResult` object contains:
- `changedWires` — array of `{id: number, state: WireState}` for wires that changed
- `time` — simulation time after the step

## Gate Types and Pin Names

All gates inherit `ENABLE_0`..`ENABLE_7` input pins from the base Gate class. All gates accept `DEFAULT_DELAY` as a parameter.

Bus pins named `FOO` with width n create pins `FOO_0`, `FOO_1`, ..., `FOO_{n-1}`.

> To make NAND/NOR gates, create an AND/OR gate and set the output's `INVERTED` parameter to `"true"` via `setGateOutputParameter`.

### Combinational Logic

#### `AND` — N-input AND gate
- **Inputs:** `IN_0`..`IN_{n-1}`
- **Outputs:** `OUT`
- **Parameters:** `INPUT_BITS`

#### `OR` — N-input OR gate
- **Inputs:** `IN_0`..`IN_{n-1}`
- **Outputs:** `OUT`
- **Parameters:** `INPUT_BITS`

#### `XOR` — N-input XOR gate (parity)
- **Inputs:** `IN_0`..`IN_{n-1}`
- **Outputs:** `OUT`
- **Parameters:** `INPUT_BITS`

#### `EQUIVALENCE` — N-input XNOR gate
- **Inputs:** `IN_0`..`IN_{n-1}`
- **Outputs:** `OUT`
- **Parameters:** `INPUT_BITS`

#### `BUFFER` — N-bit pass-through / tri-state buffer
- **Inputs:** `IN_0`..`IN_{n-1}`
- **Outputs:** `OUT_0`..`OUT_{n-1}`
- **Parameters:** `INPUT_BITS` (default: 1)

### Input / Output

#### `DRIVER` — Constant value driver
- **Outputs:** `OUT_0`..`OUT_{n-1}`
- **Parameters:** `OUTPUT_BITS`, `OUTPUT_NUM` (decimal value to drive)

#### `CLOCK` — Clock oscillator (polled gate)
- **Outputs:** `CLK`
- **Parameters:** `HALF_CYCLE` (steps per half-cycle)

#### `PULSE` — Single pulse generator (polled gate)
- **Outputs:** `OUT_0`
- **Parameters:** `PULSE` (duration in steps)

### Multiplexer / Decoder

#### `MUX` — Multiplexer
- **Inputs:** `IN_0`..`IN_{n-1}` (data), `SEL_0`..`SEL_{m-1}` (m = ceil(log2(n)))
- **Outputs:** `OUT`
- **Parameters:** `INPUT_BITS` (number of data inputs; select width is computed automatically)

#### `DECODER` — Binary decoder
- **Inputs:** `IN_0`..`IN_{n-1}`, `ENABLE`, `ENABLE_B`, `ENABLE_C`
- **Outputs:** `OUT_0`..`OUT_{2^n - 1}`
- **Parameters:** `INPUT_BITS`

#### `PRI_ENCODER` — Priority encoder
- **Inputs:** `IN_0`..`IN_{n-1}`, `ENABLE`
- **Outputs:** `OUT_0`..`OUT_{m-1}` (m = ceil(log2(n))), `VALID`
- **Parameters:** `INPUT_BITS`

### Arithmetic

#### `ADDER` — Full adder
- **Inputs:** `IN_0`..`IN_{n-1}` (A), `IN_B_0`..`IN_B_{n-1}` (B), `carry_in`
- **Outputs:** `OUT_0`..`OUT_{n-1}` (sum), `carry_out`, `overflow`
- **Parameters:** `INPUT_BITS`

#### `COMPARE` — Magnitude comparator
- **Inputs:** `IN_0`..`IN_{n-1}` (A), `IN_B_0`..`IN_B_{n-1}` (B), `in_A_equal_B`, `in_A_greater_B`, `in_A_less_B`
- **Outputs:** `A_equal_B`, `A_greater_B`, `A_less_B`
- **Parameters:** `INPUT_BITS`

### Sequential Logic

#### `JKFF` — JK flip-flop
- **Inputs:** `clock` (edge-triggered), `J`, `K`, `set`, `clear`
- **Outputs:** `Q`, `nQ`
- **Parameters:** `SYNC_SET`, `SYNC_CLEAR` (`"true"`/`"false"`, default: `"false"`)

#### `REGISTER` — Multi-function register/counter
- **Inputs:** `IN_0`..`IN_{n-1}`, `clock` (edge-triggered), `clock_enable`, `clear`, `set`, `load`, `count_enable`, `count_up`, `shift_enable`, `shift_left`, `carry_in`
- **Outputs:** `OUT_0`..`OUT_{n-1}`, `OUTINV_0`..`OUTINV_{n-1}` (inverted), `carry_out`
- **Parameters:** `INPUT_BITS`, `CURRENT_VALUE`, `UNKNOWN_OUTPUTS`, `MAX_COUNT`, `SYNC_SET`, `SYNC_CLEAR`, `SYNC_LOAD`, `NO_HOLD`

### Memory

#### `RAM` — Random access memory
- **Inputs:** `ADDRESS_0`..`ADDRESS_{a-1}`, `DATA_IN_0`..`DATA_IN_{d-1}`, `write_clock` (edge-triggered), `write_enable`
- **Outputs:** `DATA_OUT_0`..`DATA_OUT_{d-1}`
- **Parameters:** `ADDRESS_BITS`, `DATA_BITS`, `READ_FILE`, `WRITE_FILE`

### Connectivity

#### `FROM` / `TO` — Named junction nodes
- **Parameters:** `JUNCTION_ID` (string identifier)

#### `TGATE` — Transmission gate
- **Inputs:** `T_in`, `T_in2`, `T_ctrl`

#### `NODE` — Multi-port bidirectional node
- **Inputs:** `N_in0`..`N_in7`

#### `BUS_END` — Bus-to-wire adapter
- **Inputs:** `IN_0`..`IN_{n-1}`, `OUT_0`..`OUT_{n-1}`
- **Parameters:** `INPUT_BITS` (bus width)

### Miscellaneous

#### `Pauseulator` — Pauses simulation when input goes high
- **Inputs:** `signal` (edge-triggered)
- **Parameters:** `PAUSE_SIM`

## Web Worker Usage

For real-time simulation without blocking the UI thread, run the engine in a Web Worker:

```ts
// worker.ts
import CedarLogic from "@cedarville/cedarlogic-engine";

let engine: Awaited<ReturnType<typeof CedarLogic>>;
let circuit: InstanceType<typeof engine.Circuit>;

self.onmessage = async (e) => {
  const { type, ...data } = e.data;

  if (type === "init") {
    engine = await CedarLogic();
    circuit = new engine.Circuit();
    self.postMessage({ type: "ready" });
  }

  if (type === "step") {
    const result = circuit.step();
    self.postMessage({ type: "stepResult", ...result });
  }

  if (type === "newGate") {
    const id = circuit.newGateAuto(data.gateType);
    self.postMessage({ type: "gateCreated", id });
  }

  // ... handle other messages
};
```

## Building from Source

### Prerequisites

- [Emscripten SDK](https://emscripten.org/docs/getting_started/downloads.html)

### Build

```bash
cd wasm
./build.sh
```

Output goes to `wasm/dist/`. You can also build manually:

```bash
cd wasm
mkdir -p build && cd build
emcmake cmake .. -DCMAKE_BUILD_TYPE=Release
emmake make -j$(nproc)
```
