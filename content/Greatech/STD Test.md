**GID-1740107 Detectability of Sampling Handling**

Required Tools:

SDB shuttle - 1 qty

FLCC - 1 qty

LCC - 1 qty

LC - 5 qty

Stub - 1 qty

Trays - 1 qty

Instead of OHT/AGV, feeding the trays is manually performed by an operator

Microscope dummy load lock.

Steps:

Part 1:

Verify walking through the activity diagram if all the actions (such as open of a clamp) have detectability by a sensor.

Part 2:

Open the door of system by command from ECS. Place the SDB shuttle in the parking location.

Load a tray containing an LCC and a stub. Then close the door and command from ECS to lock.

Create a cycle to test all possible pick and place commands from all possible stations (E.g. from both tray stations).

Queue the cycle from ECS  and start executing the job. Check through the logs if T1000 SW sends event codes to ECS SW at each step.

Acceptance Criteria

Pass - If all individual action within the system have detectability by a sensor and if the change in event is sent to ECS.

Fail - If any one of the individual action has no detectability by a sensor or if the change in the event is not sent to ECS.

UnlockDoor/EFEMFrontDoor

Place SDB Shuttle to parking location

Place Tray containing LCC and Stub

**GID-1740147 Vacuum Generation at LCC**

Required tools:

LCC - 2 qty

Tray - 2 qty

Steps:

Open the door of system by the command from ECS. Load 2 trays containing LCCs in each of them. Ensure that the LCC pockets are empty.

Command from ECS to pick and place the LCC from the first tray to the LLM. Open the covers.

Monitor the pressure value from the internal pressure sensor display.

Use the log files to record the time it takes to reach the set vacuum pressure.

Repeat the steps from 2 till 4 for 25 cycles.

Repeat the steps from 2 till 4 for 25 cycles for the second LCC in the second tray.

Acceptance Criteria

Pass - If the measured vacuum is < -500 mbar (g).

Fail - If the measured vacuum is out of the tolerance budget.

**PickFromStation/TrayLCCStation1/LCC/**

**PlaceToStation/LCCAutoIOStage/LCC**

**PickFromStation/LCCAutoIOStage/LCC/**

**PlaceToStation/TrayLCCStation1/LCC**

**25 cycles**

**PickFromStation/TrayLCCStation2/LCC/**

**PlaceToStation/LCCAutoIOStage/LCC**

**PickFromStation/LCCAutoIOStage/LCC/**

**PlaceToStation/TrayLCCStation2/LCC**

**25 cycles**

**GID-1740334 Automatic Transport Interface**

Required tools:

LCC - 1 qty

Tray - 1 qty

Steps:

Open the door of the system by the command from ECS. Place a tray containing LCC.

Then close the door and command from ECS to lock.

Command the system from ECS to pick an LCC and place it in LLM.

Visually inspect if the robot gripper interfaces with the pins or cover of the LCC to move it.

Make a video of the pick and place.

Command the system from ECS to pick the LCC from LLM and place it in the tray.

Acceptance Criteria

Pass - If the robot gripper can pick and place the LCC from the pin interface/ cover

Fail - If the robot gripper cannot pick and place the LCC from the pin interface/cover

**PickFromStation/TrayLCCStation1/LCC/**

**PlaceToStation/LCCAutoIOStage/LCC**

**PickFromStation/LCCAutoIOStage/LCC/**

**PlaceToStation/TrayLCCStation1/LCC**

**GID-1740125 FLCC Unloading Accesibility**

Required tools:

FLCC - 1 qty

Steps:

Open the door of the system by the command from ECS (If necessary)

Demonstrate that the operator can request permission to load or unload FLCC according to the needs.

Demonstrate that the operator can access to the FLCC loading station.

Acceptance Criteria

Pass - If (un)loading of FLCC does not need any tool and the process of (un)loading can be completed.

Fail - If (un)loading of FLCC needs any tool and the process of (un)loading can not be completed due to any reasons