# Meeting Agenda

Please come to the DAQ Integration meeting if your subsystem needs support from the TDAQ Project team toward a KPP deliverable. This could be support on otsdaq/artdaq, ROC firmware, DTC, CFO, timing, optical fibers, DCS/EPICS, etc..

Each detector subsystem has identified a POC, and non-detector subsystems are also welcome:
* Tracker (Pasha)
* Calo (Luca)
* CRV (Simon)
* extMon (Andrei)
* STM (George)

Each subsystem's representative will be asked to give a brief (e.g., 5-minute) update on support they need or anticipate with a focus on the next two weeks.

At this meeting, the TDAQ Project team will present open requests/issues and their priorities/progress.

This DAQ Integration meeting is intended to be different from the Monday DAQ Ops meeting which focuses beyond the KPP on Global Run coordination, general detector status, long-term Mu2e software management, Trigger, DQM, and Analysis.

# Notes

* CRV (Simon): Second DTC installed in mu2edaq08 at Wideband. FEB2 can now be tested. FEB1 taking data in KPP configuration. Help needed with Iterator to run sequence of runs.
* Tracker (Pasha): Identified issue with data corruption, most likely in Tracker ROC firmware. Need help with jumps in time offset between DTCs when they lose CFO connection (not necessarily Tracker-specific, may need standalone debugging). **Timing stability test stand in DAQ room; those DTCs may be currently being used for trigger testing.**
* Calorimeter (Luca): @Fermi, Disk 1 is powered, starting to power Disk 0. Should just be a repeat of what was done for previous disk. May need expert support with quick turnaround due to visit. Would like to have TDAQ time next week once hardware work is completed.
* ExtMon (Andrei): Make sure communications with DAQ room are established. Removed fibers from existing pipe (full of water). Alex and Joe and Ryan are determining length of cables. Will re-use old conduits, test fibers.
* STM (George): (not present)

* DCS (Antonio): Nothing specific to report, will work with Luca
* DQM (Kamal): Starting work on system, getting in touch with people
* Operations (Yongyi): Nothing to report
* DAQ (Andrew): Nothing to report

