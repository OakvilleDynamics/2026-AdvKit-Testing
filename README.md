# AdvantageKit Swerve/Vision Testing

Testing repository to get a working swerve drive and vision to work together cohesively. Off-season project for 2026.

## Build Status

| Action   | Status                                                                                                                                                                                                              |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CI       | [![Build](https://github.com/OakvilleDynamics/2026-AdvKit-Testing/actions/workflows/ci.yml/badge.svg)](https://github.com/OakvilleDynamics/2026-AdvKit-Testing/actions/workflows/ci.yml)                            |
| Qodana   | [![Qodana](https://github.com/OakvilleDynamics/2026-AdvKit-Testing/actions/workflows/qodana.yml/badge.svg)](https://github.com/OakvilleDynamics/2026-AdvKit-Testing/actions/workflows/qodana.yml)                   |
| CodeQL   | [![CodeQL Scanning](https://github.com/OakvilleDynamics/2026-AdvKit-Testing/actions/workflows/codeql.yml/badge.svg)](https://github.com/OakvilleDynamics/2026-AdvKit-Testing/actions/workflows/codeql.yml)          |
| Spotless | [![Syntax Check](https://github.com/OakvilleDynamics/2026-AdvKit-Testing/actions/workflows/syntax-check.yml/badge.svg)](https://github.com/OakvilleDynamics/2026-AdvKit-Testing/actions/workflows/syntax-check.yml) |

## How to use

1. Clone repository
2. Open the project in your WPILib Visual Studio Code (VS Code) after cloning
3. Start hacking away!

## Features

- AdvantageKit TalonFX Swerve Template base for the drivetrain (needs to be adapted to other motor controllers and reflect real robot)
- Added AdvantageKit Vision Template hardware for the vision specific tracking and pose estimation (needs to be adapted to real robot placements of cameras)
- Swerve Calibration AdvantageScope layout already included
- Advanced simulation with MapleSim for realtime physics of fuel and drivetrain.

## Requirements

- WPILib 2026.2.1
- Internet connection (for Gradle to download dependencies)
