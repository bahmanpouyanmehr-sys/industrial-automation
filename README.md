# Industrial Automation Engineering Lab

A practical engineering portfolio for industrial control systems, Siemens PLC programming, motor control, HMI engineering, and industrial electrical systems.

This repository contains original exercises, documented experiments, simulation files, and project-level engineering documentation. Only work that has actually been implemented or tested is marked as completed.

## Engineering Scope

- Siemens SIMATIC S7-1200 and S7-1500
- Siemens LOGO!
- TIA Portal and PLCSIM
- IEC 61131-3 programming: LAD and FBD
- Digital and analog I/O
- Motor control: direct-on-line, star-delta, and VFD applications
- HMI screens, operating modes, alarms, and diagnostics
- Industrial communication fundamentals, including Modbus
- Electrical schematics and control-panel documentation

## Repository Structure

```text
industrial-automation/
├── Siemens-PLC/
│   ├── S7-1200/
│   ├── S7-1500/
│   └── LOGO/
├── Motor-Control/
│   ├── Star-Delta/
│   └── VFD/
├── HMI/
├── Electrical-Drawings/
├── Documentation/
├── simulations/
└── README.md
```

Project folders should contain their own README with the objective, hardware/software requirements, I/O list, control sequence, implementation status, test procedure, and known limitations.

## Working Principles

1. Keep each experiment or system as a self-contained project.
2. Separate source files, simulation artifacts, drawings, and documentation.
3. Record the exact PLC family, firmware, TIA Portal version, and simulator where relevant.
4. Distinguish simulated results from hardware-validated results.
5. Never claim a test or commissioning activity that has not been performed.
6. Do not commit proprietary vendor software, license files, credentials, or large generated build artifacts.

## Development and Verification

- Use version control for source code, exported PLC blocks, documentation, and reviewable project assets.
- Include test cases for normal operation, interlocks, fault conditions, and recovery behavior.
- Document safety-related assumptions. A simulation or portfolio example is not a substitute for a validated machine risk assessment or safety-rated control system.

## Portfolio Status

This repository is being developed incrementally. Each project will identify its status, for example: **planned**, **in progress**, **simulated**, or **hardware tested**.

## Language

Repository documentation is maintained in English. Explanations and learning notes may be added in separate documents where useful.
