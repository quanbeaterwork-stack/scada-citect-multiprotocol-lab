# Multi-Protocol Industrial SCADA Monitoring Lab (Citect SCADA)

A simulated 15-motor industrial plant monitoring and control system built in **Citect SCADA** (AVEVA Plant SCADA), integrating multiple industrial communication protocols across three motor groups.

## System Architecture
- **Motors 1–5 (Modbus TCP):** Communicates with Schneider Quantum PLC (Unity Pro Simulator) via coils (`00001–00011`) and holding registers (`40001`, `40101`) for Speed (LONG) and Power (REAL).
- **Motors 6–10 (Modbus RTU):** Communicates via `Mod_RSim` over serial Modbus RTU (`40001 INT`, `40003 REAL`).
- **Motors 11–15 (DNP3 TCP & Kepware OPC):** Communicates with a DNP3 Outstation simulator (`FreyrDNPserverSim`), mapping **50 DNP3 I/O points** (`10 BI`, `10 BO`, `15 AI`, `15 AO`).

## Key Engineering & Troubleshooting Highlights
- Audited `.DBF` variable tag databases, `.ctg`/`.ctf` graphic bindings, and **Cicode** scripts (`MotorLogic.ci`).
- Resolved `#COM` communication failures and socket timeouts caused by Modbus-style 2-word register spacing (`AI0, AI2, AI4...`) and DNP3 unsolicited messaging conflicts.
- Standardized feedback indicator bindings to actual Binary Input (`BI`) feedback rather than output command tags.
