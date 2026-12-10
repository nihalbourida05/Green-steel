# Green Steel Decarbonization System

> **Conceptual architecture and workflow diagrams for a closed-loop green steel manufacturing system.**

This repository documents a proposed system architecture for cleaner steel production. It brings together four connected subsystems—green energy, energy efficiency, material tracking, and green finance—and a carbon-tracking workflow for measuring, calculating, verifying, and reporting emissions.

## Overview

The repository contains two conceptual views:

1. **Subsystem Flow** — how physical inputs and outputs move across four sustainability-focused subsystems.
2. **Carbon Tracking Data Pipeline** — how industrial measurements are collected, converted into carbon-footprint information, verified, and used for reporting.

## 1. Subsystem Flow

The architecture is organized into four interconnected subsystems.

![System architecture diagram](images/system-architecture.webp)

### Subsystem 1 — Green Energy
- Uses sunlight, wind, and seawater as renewable-energy inputs.
- Produces green hydrogen and renewable power.
- Supplies clean energy to industrial furnaces, with the goal of reducing process emissions.

### Subsystem 2 — Energy Efficiency
- Identifies waste heat from furnaces.
- Captures and recovers heat.
- Supports recovered-electricity monitoring and loss alerts.

### Subsystem 3 — Material Tracking
- Brings together raw-material and energy data.
- Tracks production batches.
- Uses AI-based optimization to identify lower-carbon material mixes and estimate batch footprints.

### Subsystem 4 — Green Finance
- Uses verified CO₂-footprint information.
- Generates compliant reports.
- Connects reporting outputs with EU export reporting and green-funding evidence.

## 2. Carbon Tracking Workflow

The second diagram describes a four-stage data pipeline.

![Carbon tracking workflow diagram](images/carbon-tracking-workflow.webp)

1. **Measure** — IoT sensors and RFID scanners provide measurements.
2. **Collect** — energy and material data are gathered.
3. **Calculate** — carbon-tracking software determines CO₂ emissions per tonne.
4. **Verify** — a tamper-evident register supports the integrity of recorded information.

### Reporting outputs

The verified information can support:
- Management monthly KPIs.
- EU CBAM export reports.
- Green-financing ESG and loan evidence.

## Project Scope

This repository currently contains **conceptual diagrams and their explanations**. It does not claim to contain an implemented software platform, deployed sensors, or validated emissions calculations.

Decarbonization-System-Diagrams/
├── README.md
├── images/
│   ├── system-architecture.webp
│   └── carbon-tracking-workflow.webp
├── diagrams/
│   ├── diagram1.html
    └── diagram2.html

```

## Purpose

The objective of this concept is to show how renewable energy, energy efficiency, material traceability, and carbon reporting could work together to support the decarbonization of steel manufacturing.

