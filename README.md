# Shell Eco-marathon 2026 – Urban Concept Vehicle (Innovators GUC)

CAD, manufacturing files and brake calculations for the **Innovators GUC** urban concept car built for **Shell Eco-marathon 2026**, where the team competed in Qatar.

The repository focuses on the vehicle dynamics systems: **braking, front suspension, steering and wheel fixation**. A team of 36 designed these systems in under three months, keeping the complete dynamics package **under 20 kg** and validating it against the competition regulations from first principles.

> **My role:** Khalid Shehabeldin – Brakes Subteam Head (Mar 2025 – Feb 2026), then Dynamics Team Vice President (Feb 2026 – present).
>
> **I designed the complete brake system:** the pedal box and master cylinder, the calipers, rotors and their mounts, the handbrake and the brake-line routing. I also wrote the MATLAB brake sizing in `analysis/`. Front suspension and steering were designed by the dynamics team under my lead.

---

## Systems

| System | What's in it | Where |
|---|---|---|
| **Brake pedal box** | Pedal, pedal rod, plunger and coupler linkage, master cylinder with reservoir, pedal–master-cylinder fixation sheet, linear potentiometer for pedal-travel sensing | `cad/brake-pedal-box/` |
| **Calipers and rotors** | Front and rear twin-piston caliper assemblies, caliper mounts (original and topology-optimised), spacers, flat and bent rotors, 5- and 6-bolt rotor adapters | `cad/full-vehicle/Brake_Caliper/`, `cad/full-vehicle/Rotors/` |
| **Handbrake** | Handbrake handle, extension and ball valve | `cad/handbrake/` |
| **Front suspension and wheel fixation** | Upper and lower control arms, links, ball joints and their fixations, steering knuckle, stabiliser link | `cad/full-vehicle/Front_Wheel_Fixation/` |
| **Steering** | Upper and lower steering columns and shaft mounts, 6004ZZ bearing housing, tie rods with PHS10 rod ends, tie-rod mounts | `cad/full-vehicle/Steering/` |
| **Rear wheel fixation** | Inner and outer rear fixations with integrated caliper mounts, hub-motor nuts and chassis mounts | `cad/full-vehicle/Rear_Wheel_Fixation/` |
| **Wheels** | Front spiral-rim wheels, rear hub-motor wheel | `cad/full-vehicle/Wheels/` |
| **Steering wheel** | Base plate, grips, PCB hub, buttons | `cad/full-vehicle/Steering_Wheel/` |
| **Chassis, body and seat** | Chassis, body shell and bucket seat used for packaging the systems above | `cad/full-vehicle/Chassis/`, `Body/`, `Bucket_Seat/` |
| **Ancillaries** | Brake-line fixation, door lock, head- and brake-lights, ball-joint test fixtures | `cad/brake-line-fixation/`, `cad/door-lock/`, `cad/lights/`, `cad/test-fixtures/` |

## Engineering highlights

- **Brake sizing in MATLAB** – [`analysis/BrakeForceCalculations.mlx`](analysis/BrakeForceCalculations.mlx) works from pedal force through master-cylinder pressure and caliper clamp force to deceleration, longitudinal load transfer, stopping time and stopping distance, and includes a section for regenerative braking.
- **Topology optimisation** – the front and rear caliper mounts (`*_Optimized.SLDPRT`), the steering knuckle and the pedal–master-cylinder fixation were topology-optimised in SolidWorks Simulation to cut mass while keeping stiffness.
- **Static FEA** – the brake pedal and the pedal–master-cylinder fixation were checked with static studies in SolidWorks Simulation.
- **Design for manufacture** – sheet-metal parts come with flat-pattern DXFs for laser cutting, and machined parts with dimensioned drawings and STEP files. Caliper mounts and fixation parts were 3D-printed as test pieces to check fit.

### Brake design inputs

These are the inputs used in the brake calculation script.

| Parameter | Value |
|---|---|
| Vehicle mass | 170 kg |
| Wheelbase | 1200 mm |
| Centre-of-gravity height | 250 mm |
| Static front weight distribution | 35 % |
| Pedal ratio | 4 : 1 |
| Design pedal force | 50 N |
| Master-cylinder bore | Ø17 mm |
| Caliper pistons | 2 × Ø26 mm, front and rear |
| Effective rotor radius | 110 mm |
| Tyre diameter | 550 mm |
| Pad / tyre friction coefficients | 0.35 / 0.9 |

## Repository structure

```
.
├── analysis/
│   └── BrakeForceCalculations.mlx      # brake sizing and load-transfer calculations
├── cad/
│   ├── full-vehicle/                   # complete car – open Zefta.SLDASM
│   │   ├── Brake_Caliper/   Rotors/   Pedal_Assembly_V2/
│   │   ├── Front_Wheel_Fixation/   Rear_Wheel_Fixation/
│   │   ├── Steering/   Steering_Wheel/   Wheels/
│   │   └── Chassis/   Body/   Bucket_Seat/
│   ├── brake-pedal-box/                # latest standalone pedal box – open Pedal Assembly.SLDASM
│   ├── handbrake/
│   ├── brake-line-fixation/
│   ├── door-lock/
│   ├── lights/
│   ├── linear-potentiometer/
│   └── test-fixtures/                  # ball-joint lab fixtures
└── manufacturing/
    ├── drawings/                       # dimensioned drawings (PDF + SLDDRW)
    ├── dxf/                            # flat patterns for laser cutting
    ├── step/                           # neutral STEP exports, including door-lock parts
    └── 3d-print-prototypes/            # STL/STEP files for fit-check prints
```

## Opening the files

- **SolidWorks (2025 or newer):** open `cad/full-vehicle/Zefta.SLDASM` for the whole car, or `cad/brake-pedal-box/Pedal Assembly.SLDASM` for the pedal box. Keep the folder structure as it is, so that the assemblies find their parts.
- **Without SolidWorks:** the PDF drawings, STEP and DXF files in `manufacturing/` open in any CAD viewer or free tool such as FreeCAD.
- `cad/brake-pedal-box/` is the latest revision of the pedal box (January 2026). It is newer than the `Pedal_Assembly_V2` copy that sits inside the full-vehicle assembly.
- `Front_Wheel_Fixation/front fixation V15/` and `V9/` hold earlier front-fixation iterations. They are kept in case parts of the full assembly still reference them.

## What's not included

- **Simulation results:** SolidWorks Simulation and topology result databases are excluded because they are several gigabytes. The optimised geometry they produced is included.
- **Vendor documents:** supplier catalogues and installation manuals for the calipers and master cylinder are not included.

---

Team project by **Innovators GUC**, German University in Cairo. Brake system designed by [Khalid Shehabeldin](https://www.linkedin.com/in/khalidshehabeldin), who also led the dynamics systems.
