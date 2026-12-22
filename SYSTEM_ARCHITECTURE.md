# KISS AquaGen — System Architecture

## Overview

The system is divided into six replaceable modules. Air, water, electrical power and control signals follow separate paths and should be clearly isolated in the physical layout.

## 1. Air intake and filtration

**Purpose:** Supply ambient air to the cooling stage while reducing dust and airborne particles.

**Current concept:** Two side intake vents, washable pre-filter and replaceable fine-particle filter. Air is moved through the unit by fans. Warm air from the condenser is exhausted at the rear.

**Design checks:** Filter pressure drop, airflow rate, filter access, condensation around the intake, noise and cleaning interval.

## 2. Refrigeration and condensation

**Purpose:** Cool incoming air so moisture condenses on the evaporator.

**Conceptual elements:** Hermetic compressor, finned condenser, expansion device, finned evaporator, airflow fans, insulated cooling chamber, condensate tray and drainage.

**Design checks:** Refrigeration capacity, refrigerant selection, heat rejection, coil material compatibility, frost control, condensate drainage and service access. A qualified refrigeration technician must design or service the sealed circuit.

## 3. Water treatment

**Purpose:** Improve the quality of collected condensate before storage.

**Conceptual treatment options:** Sediment filtration, activated carbon where justified by testing, and a validated disinfection process.

**Design checks:** Water chemistry and microbiological testing, food-contact materials, stagnant-water prevention, cleanable components, filter replacement, disinfection validation and applicable drinking-water standards. Do not treat filtration alone as proof of potability.

## 4. Water storage and dispensing

**Purpose:** Hold treated water and deliver it through one outlet.

**Current concept:** Opaque, food-safe removable 3 L reservoir with front access, electronic level sensing, electric pump, push button and a single outlet.

**Required protections:** Low-water shutoff, leak detection or containment, overflow prevention, hygienic tubing and outlet, removable cleaning access.

## 5. Power subsystem

**Purpose:** Supply electrical energy to refrigeration, fans, pump, controls and display.

**Current concept:** External solar panels as primary source, mains electricity as backup, and removable rechargeable battery pack with battery-management protection.

**Design checks:** Full energy budget, panel sizing, charge control, battery chemistry and capacity selection, protective enclosure, fusing, isolation, wiring, thermal management and safe charging. Solar operation while the unit runs must be verified by testing.

## 6. Electronic control and monitoring

**Purpose:** Coordinate operation and report system state.

**Current concept:** Microcontroller, LCD and physical buttons. Inputs include temperature, humidity, reservoir level, battery state and fault signals.

**Control functions to develop:** Startup checks, operating-state control, water-level monitoring, pump control, fault indication, safe shutdown and service alerts. No wireless connectivity is planned for the first version.

## System flow

### Air path
Ambient air → side intake vents → filters → evaporator airflow path → condenser heat-rejection path → rear exhaust.

### Water path
Condensation surface → collection tray → treatment stages → 3 L reservoir → pump → single outlet.

### Energy path
Solar input / mains backup → protected power management and battery system → refrigeration, fans, pump and control electronics.

### Control path
Sensors and user buttons → microcontroller → display, pump and permitted subsystem controls.

## Integration principle

Keep the water circuit physically separated from electrical and battery assemblies. Provide service access to filters, reservoir, pump, fans and refrigeration components without exposing users to hazardous electrical parts or sealed refrigerant components.
