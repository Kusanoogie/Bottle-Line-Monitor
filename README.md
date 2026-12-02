# Bottling Line Monitor (Micro850, Ignition Perspective, MySQL)

A simulated bottling line: PLC logic on a Micro850, an Ignition Perspective operator screen, and production logging to MySQL.

![Line running](https://github.com/user-attachments/assets/e93d458a-b6fa-46ea-ac54-e3ee3ac04de6)

This monitor counts bottles, groups them into cases of 12 and batches of 4 cases, and keeps a running total. It stops the line and latches a fault when a jam is detected, and it logs every change to a MySQL database.

## How it fits together

The Connected Components Workbench Micro850 simulator connects to the Ignition Gateway over EtherNet/IP. Ignition reads the controller's tags, which drive the Perspective operator screen. An Ignition Transaction Group writes selected tags to MySQL.

## Tools Used

- Connected Components Workbench with the Micro850 simulator
- Ignition 8.3 (trial mode), Perspective module
- MySQL 8.0 and MySQL Workbench
- Everything was run in a Windows 11 virtual machine

## PLC logic (CCW, ladder)

- Seal-in start circuit
- Multiple CTUs for bottles, batches and cases
- Reset circuits
- HMI bits in either series or parallel with the PLC inputs for use with the Perspective screen
- Jam detection circuit

![Start/stop and jam rungs](https://github.com/user-attachments/assets/42552417-c502-47e1-a3d5-54a806124141)

*Jam fault: if the jam sensor stays on for 5 seconds while the conveyor runs, the fault latches and stops the line. Stop clears the fault.*

![Counters](https://github.com/user-attachments/assets/d26e20a3-81a3-4ea6-8eac-34c656e3d251)

*Counters: 12 bottles per case, 4 cases per batch, plus a net total that only clears on Complete Reset.*

## Operator screen (Ignition Perspective)

![Jam state](https://github.com/user-attachments/assets/09b28376-b504-424d-bb10-4addfe297227)

*Jam state: the fault has latched, the conveyor has stopped, and the JAM light is on.*

The start button will start the system, and flip the red stopped light to the green running light, and the stop button will stop the system and flip to the red stopped light.
The bottle counter counts bottles, up to 12, and then automatically resets and raises the case counter by one. The case counter resets upon reaching 4 and counts 1 batch. The batch and net bottle counters do not automatically reset as they are there for historical purposes.

![JAM button script](https://github.com/user-attachments/assets/9fae3955-ce2e-44d6-a065-ef4bedabb4bd)

*Each button writes True to its HMI bit, waits, then writes False. For example, START pulses for 0.5 seconds. JAM holds for 6 so the 5-second timer can trip.*

## Table creation script (MySQL)

```sql
CREATE TABLE bottle_factory (
  id INTEGER PRIMARY KEY auto_increment,
  Bottles INTEGER,
  Cases INTEGER,
  Batches INTEGER,
  Net_Bottles INTEGER,
  IfJammed BOOLEAN,
  t_stamp datetime
);
```

The Transaction Group inserts a new row in the SQL table whenever a value changes.

![Logged rows](https://github.com/user-attachments/assets/efc786cb-c3ed-4114-b46d-a52fcb8ed8f1)

*Rows from normal counting. Rows 60-61 are zeros from a reset.*

![Jam rows](https://github.com/user-attachments/assets/a20874c9-a1a0-4287-8d50-88948407eb9d)

*Rows logged while the jam fault was active (`IfJammed = 1`).*


## Design decisions

- Latched jam fault so the JAM light stays on to inform the operator
- The bottle and case counters reset automatically, while the net and batch totals don't, so they work as historical records.
- HMI bits instead of writing to physical inputs, because the simulator rejected writes to inputs
- Transaction Group for writing to my table without custom scripting. 

## Troubleshooting notes

- Had a problem where the Transaction Group was logging every second, but I fixed it with an on-change trigger.
- Python script errors in Ignition (unquoted tag paths, lowercase `true`, indentation), fixed by correcting
- Simulator fault 0xF000, fixed by re-downloading the program

## Known limitations

- Counters aren't retained, so counts reset when the controller restarts.
- The HMI pulse bits are cleared by an Ignition script. Clearing the bit in the PLC would make it independent of Ignition.

## Files

- `IgnitionProject.zip`: Ignition project export
- `CCW Project.ccwarc`: CCW project export

## How to run it

Import the CCW project, download it to the Micro850 sim, connect it to the Ignition gateway by creating a Device Connection, selecting the Allen-Bradley Micro800 Driver and entering the IP on the simulator during setup. Then you open the Ignition Designer and import the Ignition project there. Connect MySQL to the Gateway in Database Connections, and then in Designer, go to Transaction groups, and set the table name created with the SQL command above. 

## Credits

Built and tested by me. I wrote the ladder logic, built the Perspective screen, and configured the Transaction Group and built the SQL table. I used AI for planning and troubleshooting.
