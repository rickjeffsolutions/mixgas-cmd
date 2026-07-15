# MixGas Commander
> Saturation diving ops management for people who bill $18,000/day and deserve better than Excel

MixGas Commander is an early-stage prototype for managing saturation diving operations — tracking bell runs, heliox mix calculations, diver certifications, and gas consumption across a DSV fleet. It is built for commercial diving supervisors and vessel operators who currently piece together compliance records from whiteboards, spreadsheets, and memory at the worst possible moments.

## Features
- Bell run logging with timestamps and diver assignment
- Heliox and mixed-gas blend tracking per dive system
- Diver certification records and expiry visibility
- Gas consumption log per run and per system
- Decompression schedule record-keeping for approval workflows
- IMCA compliance report drafting

## Integrations
None yet.

## Architecture
This is a single-application prototype with no external services wired up. Data is handled in-process; there is no persistent database or networked backend at this stage. The structure is designed to be extended toward a multi-vessel fleet view, but that infrastructure does not yet exist.

## Status
> 🧪 Early prototype / concept. Not production-ready.

This project is at the concept and scaffolding stage. Features listed above reflect the intended scope, not a finished implementation. Do not use this in an operational diving context.

## License
MIT