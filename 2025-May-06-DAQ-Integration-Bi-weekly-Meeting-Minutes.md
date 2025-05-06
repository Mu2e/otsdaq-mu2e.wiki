Biweekly DAQ Integration Agenda:

Please come to the DAQ Integration meeting if your subsystem needs support from the TDAQ Project team toward a KPP deliverable. This could be support on otsdaq/artdaq, ROC firmware, DTC, CFO, timing, optical fibers, DCS/EPICS, etc..


Each subsystem has identified a POC:


Tracker (Pasha)
Calo (Luca)
CRV (Simon)
exMon (Andrei)
STM (George S.)


Each subsystem's representative will be asked to give a brief (e.g., 5-minute) update on support they need or anticipate (2-week horizon).


At this meeting, the TDAQ Project team will present open requests/issues and their priorities/progress.


-- TDAQ Issues [github.com/Mu2e/projects/6/views/1](http://github.com/Mu2e/projects/6/views/1)
-- TDAQ Action Items:
* Work with Calo team week of May 12 (programming over fiber!)
> - May 27-30 is final disk commissioning.
* Repeat sync injection tests with respect to loopback with Tracker ROCs at HEERC
* Work with CRV team end of June


-- Fibers:
- Calo wants one for disk qualification that is all MTP to on DTC, then change after qualification
- Tracker not ready to decide
 
 
-- Tracker (Pasha): Investigating noise. Seeing 2 independent DCS interfering and slow controls interfering with Data. Supported Mode: DCS access is independent but not from two sources (only one instance of DTC class is allowed).
 - Open Issues:
 - New Issues:
 - Feature Requests:
 - Documentation Requests:
 
-- Calo (Luca) May 27-30 is final disk commissioning.
 - Open Issues:
 - New Issues:
 - Feature Requests:
 - Documentation Requests:




-- CRV (Simon)
* Wideband: Sam switched slow controls back on
* Wideband: Sam and Merrill are working on setting up an alarm server for Wideband (might need help from Glenn)
* Sam and Ralf are taking data in the KPP-config, testing "CRV pass1", Ralf working on "calibration chain"
* we started to work on VST for FEB-II
* to us, the timing of when the CRV modules for KPP will be moved to the Mu2e building is really unclear. Maybe we could just schedule a “CRV focus week” for the end of June-ish and we either work on the setup at Mu2e if we moved by then and otherwise we fall back to the setup at Wideband?

 - Open Issues:
 - New Issues:
 - Feature Requests:
 - Documentation Requests:




-- exMon (Andrei). Update on fiber tests that were pulled out? Ryan will ping Joe and Alex. Telecom cables - Ryan check service desk ticket.
 - Open Issues:
 - New Issues:
 - Feature Requests:
 - Documentation Requests:




-- STM (George S.)
 - Open Issues:
 - New Issues:
 - Feature Requests:
 - Documentation Requests: Explanation of null heartbeats. (They come to indicate not reading out) Erdem wants to setup firmware rules.


-- Accelerator
-- Solenoids
-- Muon Beamline