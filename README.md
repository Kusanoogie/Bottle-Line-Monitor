# Bottling Line Monitor

A simulated bottling line: PLC logic on a Micro850, an Ignition Perspective operator screen, and production logging to MySQL.

![Line running](https://github.com/user-attachments/assets/e93d458a-b6fa-46ea-ac54-e3ee3ac04de6)

The purpose of this monitor is to count bottles into individual bottles, cases (12 bottles) and batches (4 cases). It stops and latches a fault when a jam is detected, and it logs every change in a MySQL database.

## How it fits together

The Connected Components Workbench Micro850 Simulator connects to the Ignition Gateway via IP, allowing for the creation and launching of the Perspective screen. With the Transaction Group,
it allows select tags to connect and work with MySQL.

## Tools Used

- Connected Components Workbench with the Micro850 simulator
- Ignition 8.3 (trial mode), Perspective module
- MySQL 8.0 and MySQL Workbench
- Everything was ran in a Windows 11 virtual machine

## PLC logic (CCW, ladder)

- Seal-in start circuit
- Multiple CTUs for bottles, batches and cases
- Reset circuits
- HMI variables in either series or parallel with the PLC inputs for use with the Perspective screen
- Jam detection circuit

![Start/stop and jam rungs](https://github.com/user-attachments/assets/42552417-c502-47e1-a3d5-54a806124141)

*Jam fault: if the jam sensor stays on for 5 seconds while the conveyor runs, the fault latches and stops the line. Stop clears the fault.*

![Counters](https://github.com/user-attachments/assets/d26e20a3-81a3-4ea6-8eac-34c656e3d251)

*Counters: 12 bottles per case, 4 cases per batch, plus a net total that only clears on Complete Reset.*

## Operator screen (Ignition Perspective)

![Jam state](https://github.com/user-attachments/assets/09b28376-b504-424d-bb10-4addfe297227)

*[Caption: jam state, conveyor stopped, jam light on.]*

The start button will start the system, and flip the red stopped light to the green running light, and the stop button will stop the system and flip to the red STOPPED light.
The bottle counter counts bottles, up to 12, and then automatically resets and raises the case counter by one. The case counter resets upon reaching 4 and counts 1 batch. The batch and net bottle counters do not automatically reset as they are there for historical purposes.

![JAM button script](https://github.com/user-attachments/assets/9fae3955-ce2e-44d6-a065-ef4bedabb4bd)

*Each button writes True to its HMI bit, waits, then writes False. For example, START pulses for 0.5 seconds. JAM holds for 6 so the 5-second timer can trip.*

## Database logging (MySQL)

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

*[1-2 sentences: a Transaction Group inserts a new row whenever a monitored value changes.]*
The Transaction Group inserts a new row in the SQL table whenever a value changes.

![Logged rows](https://github.com/user-attachments/assets/efc786cb-c3ed-4114-b46d-a52fcb8ed8f1)

*Rows from normal counting. Rows 60-61 are zeros from a reset.*

![Jam rows](https://github.com/user-attachments/assets/a20874c9-a1a0-4287-8d50-88948407eb9d)

*Rows logged while the jam fault was active (`IfJammed = 1`).*


## Design decisions

- Latched jam fault so the JAM light stays on to inform the operator
- Auto-resetting dozen/case counters, the non-resetting net and batch totals are for historical records
- HMI bits instead of writing to physical inputs, because the simulator rejected writes to inputs
- Transaction Group for writing to my table. Had a problem where it was logging every second, but I fixed it with an on-change trigger.

## Troubleshooting notes

- Python script errors in Ignition (unquoted tag paths, lowercase `true`, indentation)
- Simulator fault 0xF000, recovered by re-downloading the program

## Files

- `ccw/`: CCW project
- `ignition/`: Ignition project export
- `sql/`: table creation script
- `images/`: screenshots

## Credits

Built and tested by me. I used AI for planning and troubleshooting.
