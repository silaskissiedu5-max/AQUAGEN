# KISS AquaGen — Preliminary Design Specification

## 1. Purpose

A compact portable device that extracts atmospheric moisture, condenses it into liquid water, treats the collected water, stores it, and dispenses it from one outlet.

## 2. Current design selections

| Area | Current direction |
|---|---|
| Main water-generation method | Refrigeration-based condensation |
| Future option | Adsorption module may be investigated later; excluded from the first build |
| Enclosure | ABS plastic, simple rectangular form |
| Provisional external dimensions | 45 × 35 × 40 cm (W × D × H) |
| Portability | Integrated carrying handle; no wheels |
| Air intake | Two side vents |
| Air filtration | Washable pre-filter plus replaceable fine-particle filter |
| Warm-air exhaust | Rear |
| Cooling chamber | Closed-cell insulation |
| Condenser/evaporator | Finned heat exchangers; copper coil is a preliminary option requiring material-compatibility review |
| Storage | Opaque, food-safe removable 3 L reservoir with front access |
| Dispensing | One outlet, electric pump and push-button control |
| Power | External solar panels primary; mains backup; removable rechargeable battery |
| Controls | Microcontroller, LCD, physical buttons and local sensors |
| Connectivity | No Wi-Fi, Bluetooth or app in the current concept |

## 3. Functional requirements

- Draw ambient air through the intake and filtration stages.
- Cool the air below its dew point so moisture condenses.
- Collect condensate in a dedicated tray and route it through the treatment stage.
- Store treated water in a removable, opaque, food-safe reservoir.
- Dispense water through one outlet using a controlled pump.
- Monitor relevant environmental, reservoir, battery and fault conditions.
- Prevent operation when critical low-water or fault conditions are detected.
- Protect electrical and battery components from water ingress and condensation.
- Provide safe drainage, leak management and overflow protection.

## 4. Preliminary targets — not validated

- Up to 5 L/day water production target: an investigation target only.
- 3 L removable reservoir.
- 4–6 hours battery-runtime target: unverified.
- Solar operation while running: subject to energy balance, panel output, battery design and environmental conditions.

Production and runtime depend on ambient humidity, temperature, airflow, heat rejection, compressor efficiency, electrical input, solar availability and duty cycle. No guaranteed output or runtime is claimed.

## 5. Water-quality requirement

The design must not assume that condensate is automatically potable. Treatment stages must be selected based on water testing and risk assessment. Sediment filtration, activated carbon where appropriate, and a validated disinfection method may be evaluated. The complete system, reservoir, tubing and outlet require hygienic design, cleaning procedures and independent water-quality testing against applicable requirements before drinking-water use is claimed.

## 6. Items requiring engineering validation

- Confirm enclosure dimensions against actual component packaging, airflow and service access.
- Calculate refrigeration capacity and select a suitable compressor and refrigerant system.
- Establish safe condenser heat rejection and evaporator condensate management.
- Verify materials for corrosion, food-contact suitability and microbial control.
- Size solar panels, charge controller, battery and mains supply from measured energy demand.
- Verify battery protection, fusing, isolation, wiring and thermal management.
- Validate sensors, control logic, fault handling and user interface.
- Test water output and quality over a defined range of environmental conditions.
- Measure noise, vibration, energy consumption, reliability and maintenance intervals.

## 7. Status

This document describes a preliminary concept and design intent. It is not a construction drawing, certified design, or manufacturing-ready specification.
