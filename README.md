# Bottling Line Monitor

A simulated bottling line: PLC logic on a Micro850, an Ignition Perspective operator screen, and production logging to MySQL.

![Line running](https://github.com/user-attachments/assets/e93d458a-b6fa-46ea-ac54-e3ee3ac04de6)

*[One sentence: what it does. Example: counts bottles into dozens, cases, and batches, stops and latches a fault on a jam, and logs every change to a database.]*

## How it fits together

CCW Micro800 simulator → EtherNet/IP → Ignition → Perspective screen + Transaction Group → MySQL

<!-- Add the architecture diagram here once you've made it:
![Architecture diagram](URL-after-uploading) -->

## Tools

- Connected Components Workbench (Standard) with the Micro800 simulator, Micro850 controller
- Ignition 8.3 (trial mode), Perspective module
- MySQL 8.0, MySQL Workbench
- Everything ran in one Windows 11 virtual machine

## PLC logic (CCW, ladder)

*[3-5 short bullets in your words: seal-in, jam detection, counters, resets, HMI bits.]*

![Start/stop and jam rungs](https://github.com/user-attachments/assets/42552417-c502-47e1-a3d5-54a806124141)

*Jam fault: if the jam sensor stays on for 5 seconds while the conveyor runs, the fault latches and stops the line. Stop clears it.*

![Counters](https://github.com/user-attachments/assets/d26e20a3-81a3-4ea6-8eac-34c656e3d251)

*Counter cascade: 12 bottles per case, 4 cases per batch, plus a net total that only clears on Complete Reset.*

## Operator screen (Ignition Perspective)

![Jam state](https://github.com/user-attachments/assets/09b28376-b504-424d-bb10-4addfe297227)

*[Caption: jam state, conveyor stopped, jam light on.]*

*[2-3 sentences: status lights, counters, buttons, how the buttons work.]*

![JAM button script](https://github.com/user-attachments/assets/9fae3955-ce2e-44d6-a065-ef4bedabb4bd)

*Each button writes True to its HMI bit, waits, then writes False. START pulses for 0.5 seconds. JAM holds for 6 so the 5-second timer can trip.*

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

![Logged rows](https://github.com/user-attachments/assets/efc786cb-c3ed-4114-b46d-a52fcb8ed8f1)

*Rows from normal counting. Rows 60-61 are zeros from a reset.*

![Jam rows](https://github.com/user-attachments/assets/a20874c9-a1a0-4287-8d50-88948407eb9d)

*Rows logged while the jam fault was active (`IfJammed = 1`).*

(keep the rest of your README from "Design decisions" down exactly as it is)
