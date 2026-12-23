# Autonomous Line Follower Robot

A compact autonomous mobile robot that detects and follows a marked path using embedded sensing and motor control.

> **Project status:** Planning / initial development  
> **Documentation language:** English

## Overview

This project aims to build an autonomous mobile robot that follows a marked line on a prepared surface. The work covers sensor selection, motor control, navigation logic, chassis design, and repeatable performance testing.

This repository contains the design, firmware/software, documentation, simulations, and validation material for the project. Implementation details will be updated as design decisions are made and tested.

## Problem Statement

Line-following robots provide a practical platform for studying embedded systems, sensing, feedback control, and autonomous navigation. This project will develop and evaluate a complete electromechanical prototype.

## Objectives

- Detect a marked line reliably under documented conditions.
- Control left and right drive motors to follow the path.
- Implement a documented line-following algorithm.
- Define behavior for curves and temporary line loss.
- Evaluate performance using repeatable track tests.

## Planned Features

- Reflectance-based line detection
- Differential motor control
- Embedded navigation logic
- Configurable speed and control parameters
- Defined line-loss behavior
- Repeatable performance testing

## System Architecture

The system is organized into independent functional blocks:

- Reflectance sensors → line position estimate
- Controller / firmware → navigation and control logic
- Motor driver → left/right motor commands
- Chassis and wheels → robot motion
- Power subsystem → regulated supply for logic and motors

The architecture is provisional. The exact microcontroller, sensors, actuators, communication method, and software stack will be selected and documented before implementation.

## Repository Structure

```text
autonomous-line-follower-robot/
├── README.md
├── docs/
├── hardware/
├── firmware/
├── simulations/
├── tests/
├── media/
└── .github/
```

## Hardware

Hardware design files are stored in `hardware/`. The bill of materials is maintained in `hardware/BOM/`. Datasheets and schematics should be added only for the components and revisions actually used.

## Firmware and Software

Firmware and application code are kept separate where applicable. Configuration values and credentials must not be committed. Use `.env.example` for documenting required environment variables without including secret values.

## Setup

Setup instructions will be completed after the development platform and components are selected.

## Testing and Validation

Test plans are maintained in `tests/`. No performance result is considered validated until the test method, setup, conditions, and measured data are recorded.

## Results

No measured results are published yet. Results will be added after repeatable tests have been performed.

## Roadmap

- [ ] Confirm requirements and operating constraints
- [ ] Select components and freeze the first hardware revision
- [ ] Implement the first firmware/software prototype
- [ ] Perform subsystem tests
- [ ] Integrate the complete system
- [ ] Record measured results and demonstration media
- [ ] Review limitations and future improvements

## Author

**COGNYAX DIGITAL**

## License

This project is released under the MIT License. See [LICENSE](LICENSE).
