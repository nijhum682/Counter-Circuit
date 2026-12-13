# Counter Circuit in Logisim

A synchronous digital counter built in Logisim. A shared clock drives five T flip-flops, and logic gates determine which flip-flops toggle on each active clock edge. Five LEDs show the stored state, while a seven-segment display gives a separate visual indication.

## Getting started

Use [Logisim 2.7.1](https://www.cburch.com/logisim/download.html), the version recorded in the circuit file.

1. Clone the repository, or choose **Code → Download ZIP** on GitHub and extract it.

   ```bash
   git clone https://github.com/nijhum682/Counter-Circuit.git
   ```

2. In Logisim, choose **File → Open** and select the counter `.circ` file. The circuit examined for this README is named `2 2 0 7 1 1 1-COUNTER.circ`.
3. Select **main** in the project explorer to open the full counter circuit.

## Running the simulation

1. Choose **Simulate → Reset Simulation** to start over. Make sure **Simulation Enabled** is checked.
2. Select **Simulate → Tick Once** to step the clock. Watch the five LEDs to see which state bits change. A single tick can advance only half a clock cycle, so the counter may stay at the same state on alternate ticks.
3. Watch the seven-segment display alongside the LEDs to compare the display indication with the underlying state.
4. To run continuously, select **Simulate → Ticks Enabled**. Use **Simulate → Tick Frequency** to slow down the clock if the states change too quickly to follow.

See the [Logisim simulation guide](https://www.cburch.com/logisim/docs/2.7/en/html/guide/menu/simulate.html) for the clock controls.

## Circuit structure

| Part | Role |
| --- | --- |
| Shared clock | Provides a common timing signal to all five T flip-flops. |
| T flip-flops and gate logic | Store the counter state. The gates use the current signals to decide which state bits toggle next. |
| Five LEDs | Show the stored state bits individually. |
| `7seg` subcircuit | Uses four inputs and combinational logic to drive the seven display segments. |
