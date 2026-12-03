# Sample sorter

A TwinCAT 3 PLC project for a small lab conveyor that sorts blood sample tubes by barcode. Hematology tubes get pushed into bin 1, chemistry tubes into bin 2, and anything the reader can't identify rides to the end of the belt and drops into bin 3.

There is no hardware behind it. A simulation block inside the PLC plays the machine (belt, photo eyes, barcode reader, cylinders), so the whole thing runs on a laptop with TwinCAT in run mode. You can also break it on purpose from the HMI and watch how the control logic reacts.

![Sample sorter HMI demo](docs/demo.gif)

I use Beckhoff PLCs at my student job, but there I mostly extend code someone else designed. I wanted one project where I made every decision myself, from the I/O list to the fault handling. I wrote the PLC code in early November 2026 and built the HMI afterwards.

## The machine

A straight belt, 1100 mm long, running at 100 mm/s. An encoder gives the belt position, 1 count per mm. The PLC task runs every 10 ms.

| Station | Position | What it does |
|---|---|---|
| B1 | 0 mm | Entry photo eye, a new tube is registered here |
| Barcode reader | 200 mm | Reads the tube type (1 = hematology, 2 = chemistry) |
| Pusher 1 | 500 mm | Pneumatic cylinder, pushes hematology tubes into bin 1 |
| Pusher 2 | 800 mm | Pushes chemistry tubes into bin 2 |
| B2 | 1100 mm | Exit photo eye, everything left goes to bin 3 |

## How it works

### Tube tracking

When a tube breaks B1, it gets a slot in a list (up to 10 tubes on the belt) together with the encoder value at that moment. After that, every decision is based on how far the tube has travelled since B1. Nothing depends on timers or on guessing belt speed.

When the reader sends a code, it goes to the first unread tube that is within 30 mm of the reader. A tube that gets past 230 mm without a read is marked unknown. Pushers fire 20 mm before the tube reaches them, which covers the valve delay at 100 mm/s.

### State machine

| State | Meaning |
|---|---|
| IDLE | Stopped, ready to start. Manual mode is only allowed here |
| RUNNING | Belt runs, upstream may send new tubes |
| STOPPING | No new tubes, the belt keeps running until it is empty (or 15 s pass) |
| FAULT | Belt stopped. Needs a reset, and reset only works with the E-stop released |

The tower lamp is green in RUNNING, yellow in IDLE, STOPPING or with a warning, and red in FAULT.

### Faults

Conveyor faults stop the line. If the contactor doesn't confirm within 1 s, or the motor is on but the encoder doesn't move for 2 s, the sorter goes to FAULT. More than 10 tubes on the belt also stops it, because tracking can't be trusted anymore and someone has to clear the belt.

Pusher faults don't stop the line. If a cylinder doesn't reach its end position within 500 ms, or both end sensors are on at the same time, that pusher goes into fault and stays retracted. The tubes meant for it ride on to bin 3 and are counted as missed, and the yellow lamp comes on. I chose this on purpose: stopping a whole sample line because of one stuck cylinder seemed worse than sending a few tubes to the manual bin.

## Simulation

FB_Sim models the plant: belt movement from the motor output, the photo eyes, the barcode reader with a 50 ms valid pulse, and the cylinders with a 150 ms valve delay. Tubes come in a fixed repeating pattern (H, C, ?, H, C), so two test runs give the same result.

The simulation also keeps its own count of where tubes physically ended up. It doesn't use anything from the control logic for that. The "Wrong bin" value on the HMI compares the two, so a tracking bug shows up as a number instead of something you have to spot by eye.

From the Simulation page you can inject these faults:

- E-stop pressed
- Pusher 1 stuck (the cylinder never extends)
- No barcode read
- No motor feedback from the contactor

There is also a button to feed a single tube.

## HMI

Three pages in TwinCAT HMI:

- Overview: state banner, animated belt with the tubes labelled H, C or ?, bin counters, diagnostics, Start, Stop and Reset, plus maintenance buttons to clear the tracking and reset the counters.
- Manual: jog the conveyor and the two pushers (only in IDLE).
- Simulation: the fault injection switches.

## Project structure

```
Sample_Sorter.sln
TwinCAT Project3/          PLC project
  Sample_Sorter/
    DUTs/                  E_SampleType, E_SorterState, ST_Tube, ST_SimTube
    GVLs/                  GVL_IO (process image), GVL_Param (positions, limits), GVL_HMI
    POUs/
      MAIN                 calls the simulation and the sorter, feeds the HMI
      FB_Sorter            state machine, faults, counters, lamps
      FB_Tracking          tube list, barcode assignment, push decisions
      FB_Conveyor          motor command, contactor feedback, stall detection
      FB_Pusher            one cylinder: push sequence, timeout, manual mode
      FB_Sim               plant model and fault injection
TcHmiProject1/             TwinCAT HMI project
```

## Running it

You need TwinCAT 3.1 (XAE in Visual Studio or TcXaeShell) with TwinCAT HMI installed. A trial license is enough.

1. Open `Sample_Sorter.sln`.
2. Activate the configuration on the local runtime, log in and start the PLC.
3. Start the HMI (Live View, or publish it to the local HMI server).
4. Simulation is on by default (`GVL_HMI.bSimulation`). Press Start on the Overview page.

## Limitations

This is a demo. Don't put it on a real machine as it is.

- The E-stop here is only a status input. On real hardware it has to be wired through a safety relay or TwinSAFE, and the PLC should only read whether it tripped. In simulation mode FB_Sim writes directly to the input variables, including the E-stop, so simulation must never be switched on with real I/O connected.
- A tube is taken off the tracking list when its push is commanded, not when the cylinder confirms it. If a pusher fails on that exact tube, the controller's bin count is off by one. The simulation counters show the difference.
- The 20 mm push lead is tuned for 100 mm/s. At a much higher belt speed it would have to be recalculated from speed and valve time.

## Author

Mohammed Aouad, M.Sc. Medical Engineering, FH Aachen
[GitHub](https://github.com/mohammedaouad) | [LinkedIn](https://www.linkedin.com/in/mohammed-aouad)
