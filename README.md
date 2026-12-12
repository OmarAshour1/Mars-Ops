# MARS-OPS

A Java console simulator of a Mars colony, built with object-oriented design. It models habitats, labs, power, storage and communication facilities, human personnel, robotic units, shared resources, missions and emergencies, all driven by a discrete time step.

## Project structure

```
Mars-Ops/
├── JavaApplication4.java      # Entry point (package MarsOpsApp): the console menu
├── docs/uml/source/           # UML diagrams (editable sources)
└── src/MarsOps/               # NetBeans / Ant project
    └── src/
        ├── Colony/            # ColonyManager, Environment
        ├── Agents/            # HumanPersonnel (Engineer, Scientist, MedicalOfficer),
        │                      # RoboticUnit (Drone, ExplorationRover, RepairRobot)
        ├── FacilitiesAndResources/  # Facility types, Equipment, Resources
        ├── Missions/          # Research, Rescue, Exploration, Repair
        └── Emergencies/       # OxygenLeak, Fire, MedicalEmergency, RoverBreakdown
```

## Requirements

- JDK 14 or newer (the menu uses the `switch` arrow syntax). The NetBeans project is set to JDK 25.

## Build and run

From the repository root:

```bash
javac -d out JavaApplication4.java $(find src/MarsOps/src -name "*.java")
java -cp out MarsOpsApp.JavaApplication4
```

On Windows PowerShell:

```powershell
javac -d out JavaApplication4.java (Get-ChildItem -Recurse src/MarsOps/src -Filter *.java).FullName
java -cp out MarsOpsApp.JavaApplication4
```

**NetBeans / Ant:** the project's main class is `MarsOpsApp.JavaApplication4`. Copy `JavaApplication4.java` into `src/MarsOps/src/MarsOpsApp/` first, then open `src/MarsOps` in NetBeans and press Run, or run `ant jar` in `src/MarsOps`.

## Using the simulator

The program shows a menu:

| Option | Action |
|--------|--------|
| 1 | Colony report (resources, mission, emergencies, facilities, people, robots) |
| 2 | Start a mission: `research`, `rescue`, `exploration`, `repair` |
| 3 | Trigger an emergency: `oxygenleak`, `fire`, `medicalemergency`, `roverbreak` |
| 4 | Change environment: `normal`, `dust`, `comm` (communication disruption) |
| 5 | Advance time by N ticks |
| 0 | Exit |

Only one mission can run at a time, and up to 5 emergencies can be active. Missions and emergencies resolve after 3 ticks if their personnel, robot and facility stay operational.

- **Dust** aborts exploration missions.
- **Comm disruption** aborts rescue missions.
- A **fire** doubles the laboratory's oxygen consumption until it is resolved.
- Facilities that can no longer cover their per-tick consumption become non-operational.

## Emergency protocols

| Emergency | Human responder | Robot responder | Resources | Notes |
|-----------|-----------------|-----------------|-----------|-------|
| Oxygen Leak | Engineer | Repair unit | 4 repair units | Strikes one of the habitats |
| Fire | Medical Officer | Repair unit | 10 medical supplies | Disables the lab and its equipment |
| Rover Breakdown | Engineer | Repair robot | 2 spare parts | Needs a rover on a mission; may create a repair mission |
| Medical Emergency | Medical Officer | Rover | 5 medical supplies | Checks that the facility is operational before dispatch |

## Missions

| Mission | Human | Robot | Resources |
|---------|-------|-------|-----------|
| Research | Scientist (scientific skill) | Repair robot | water 3, fuel 2, food 2, battery 4, parts 4 |
| Rescue | Any (rescue skill) | Drone | food 2, battery 4, parts 4 |
| Exploration | Exploration skill | Rover | see `Exploration.java` |
| Repair | Engineer (repairing skill) | Repair robot | see `Repair.java` |

## Known issues

- Responder type strings are inconsistent (for example, `Fire` asks for `"MedicalOfficer"` while personnel use `"medicalofficer"`, and `Fire` wants robot `"repairunit"` but no robot has that type), so some emergencies cannot find a responder.
- `RoboticUnit` does not store `typeRobot` from its constructor, so `getTypeRobot()` returns `null` and robot matching fails.
- Both power stations share the name `"PowerStation1"`.
- `ColonyManager` creates its own `Scanner(System.in)` for the exploration and repair prompts.

## Contributing

1. Create a branch from `main`.
2. Keep UML sources in `docs/uml/source`.
3. Open a pull request.
