We will have the Mu2e DAQ Integration meeting  Tuesday, 25-March at 09:00/16:00 CDT/CET.

Please come to the DAQ Integration meeting if your subsystem needs support from the TDAQ Project team toward a KPP deliverable. This could be support on otsdaq/artdaq, ROC firmware, DTC, CFO, timing, optical fibers, DCS/EPICS, etc..

Each detector subsystem has identified a POC, and non-detector subsystems are also welcome:
* Tracker (Pasha)
** otsdaq-mu2e [Issue #149](https://github.com/Mu2e/otsdaq-mu2e/issues/149) reproduced with log. DTC complaining about non-included ROC (actually looks like corrupted/missed data from the stream)
** Measuring timing offset between reconstructed pulses between DTCs. 5ns jump of relative timing offset.
* Calo (Luca)
* CRV (Simon)
**  DQM and latency measurements
**  FEB-II ROC and DTC. Setting up independent VST for this. Network hw in the way of DTC (No additional TDAQ needs)
**  Crv "pass1" and calibration. May need help with Iterator
* exMon (Andrei)
* STM (George)

* DCS (Antonio)
**  Working on database, setting up new DB and table with subrun info. Calo group working on using MongoDB
**  Discussions ongoing about adding UPS for DL and DCS machines in DAQ room. Potential safety issues.

* Rack Protection (Arnab)
** Do we have an update on the new smoke detector installation? (Joe and Jason)

Each subsystem's representative will be asked to give a brief (e.g., 5-minute) update on support they need or anticipate with a focus on the next two weeks.

At this meeting, the TDAQ Project team will present open requests/issues and their priorities/progress.
