# KISS AquaGen

**A preliminary concept for a compact, portable atmospheric water generator.**

KISS AquaGen is intended to collect moisture from ambient air through refrigeration-based condensation, treat the collected water, store it safely, and dispense it through one outlet. The concept is designed around modular construction, solar-first power with mains backup, and simple local controls.

> **Development status:** Early engineering concept. This repository records the current design direction; it is not a validated product or manufacturing-ready design. Water safety, output, energy use, dimensions, component selection, and operating life must be established through engineering calculations, prototyping, and independent testing.

## Current concept at a glance

- **Provisional enclosure:** 45 × 35 × 40 cm (W × D × H); ABS casing.
- **Air handling:** Two side intakes, washable pre-filter and replaceable fine-particle filter; warm-air exhaust at the rear.
- **Water generation:** Refrigeration-based condensation using a hermetic compressor, evaporator, condenser, expansion device and fans.
- **Water path:** Condensate collection → treatment → opaque, food-safe removable 3 L reservoir → single dispensing outlet.
- **Power:** External solar panels as the primary source, mains electricity as backup, and a removable rechargeable battery pack with battery-management protection.
- **Controls:** Local microcontroller, LCD and physical buttons; sensors for temperature, humidity, water level, battery and faults. No Wi-Fi or Bluetooth in the current concept.
- **Portability:** Integrated carrying handle; no wheels.

## Functional modules

1. Air intake and filtration
2. Refrigeration and condensation
3. Water treatment
4. Water storage and dispensing
5. Solar, mains and battery power
6. Electronic control and monitoring

## Important performance notes

The early target of **up to 5 litres per day** is an aspiration for investigation, not a guaranteed rating. Actual production will depend on ambient humidity and temperature, airflow, electrical input, heat rejection, and operating conditions. The 4–6 hour battery-runtime target is also unverified.

Two filters alone do not establish drinking-water safety. The complete treatment process and stored water must be validated and independently tested against applicable drinking-water requirements before any potable-use claim is made.

## Repository guide

- [Design specification](DESIGN_SPECIFICATION.md)
- [System architecture](SYSTEM_ARCHITECTURE.md)
- [Components and subsystems](COMPONENTS.md)
- [Development roadmap](DEVELOPMENT_ROADMAP.md)

## Safety and engineering boundaries

Electrical and battery assemblies must be protected from water and condensation. Refrigeration-circuit design and servicing must be handled by a qualified technician. The design must include appropriate leak, overflow, low-water, electrical and thermal protections.

## Project principle

Build the concept in replaceable modules, verify each subsystem, and only then integrate and test the complete unit.
