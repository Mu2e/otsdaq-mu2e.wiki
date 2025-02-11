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


-- TDAQ (Eric) [https://github.com/orgs/Mu2e/projects/6](https://github.com/orgs/Mu2e/projects/6)
Note: on Pull Requests please pick an Assignee (who is responsible for doing the work) and a Reviewer ( who is going to check the work, or do a test, or assign someone to do a test).
Recommend review/test approach is to switch to branch and test in a development area - if need help, TDAQ team can help setup a test area.
If there is an error, the Pull Request might not show up in Projects->TDAQ Issues (on right pane), Eric will debug.
Note: hardware/firmware (i.e. DTC, CFO, RTF) issues should go in otsdaq_mu2e
 - Open Issues:
 - Open Feature Requests:
 - Open Documentation Requests:


-- Tracker (Pasha) - will test Eric fix for DCS lockout.
 - Open Issues: Seeing DTC transmission stopping at Lab 3. Only way to realize it is happening is to monitor a DTC destination (or have a loopback fiber at DTC). At Lab 3, happens once every few days? Or so. 
 - New Issues: Horizon: Station 0 coming soon (March), want to read two stations - requires 4 DTCs.
 - Feature Requests:
 - Documentation Requests:
 
-- Calo (Luca) - Currently reading 35 ROCs at Sidet. Using 100us EW (KPP style). 1st used otsdaq Buffer Test, started artdaq in last week. With emulated ROCs, can run hours. With real ROCs, can run 20 minutes so far.. Actively debugging.
 - Open Issues: 
 - New Issues: Will need support to understand why failure at 20 minutes (when ROC timeouts start) (need Eric, Ron, Giani). Will need help integrating EPICS (need Antonio, Merrill)
 - Feature Requests:
 - Documentation Requests:


-- CRV (Simon). Wideband test is 1 DTC, 1 ROC, 6 FEB-I. Shifting focus to readout latency and synchronization. Then will want to redo with FEB-II. FEB-II is planned for Cosmic Ray Test at end of 2025.
 - Open Issues: Demonstrate synchronization (in GR4).
 - New Issues: Potentially data corruption identified, investigating. How to send errors from artdaq to user?
 - Feature Requests: Common configuration approach for all subsystems, what do subsystems want it to look like.
 - Documentation Requests:


-- exMon (Andrei) - Summer 2025 should have electronics, unknown at HEERC (but should be able to provide an FPGA-only system). Note extMon is not part of KPP, but possibly part of Accelerator KPP.
 - Open Issues:
 - New Issues: Need a dedicated ExtMon server in DAQ room. Provide two links: to TDAQ and to Slow Extraction. Once electronics are present, will need TDAQ expert help setting up artdaq/otsdaq, EPICS, network.
 - Feature Requests:
 - Documentation Requests:


-- STM (George S.) - working on integrating DQM with otsdaq/artdaq, should be ready for GR4.
 - Open Issues: Keeping socket alive for null heartbeats.
 - New Issues:
 - Feature Requests:
 - Documentation Requests:


-- Accelerator
-- Solenoids
-- Muon Beamline




-- TDAQ Action Items:
Top Priority -- Tracker injection
- Eric will debug Github actions on Ralf’s PR. 
- Ryan will add issue for DTC tx to otsdaq_mu2e. Verify all new issues are in Github.
- Ryan will ask Brendan K for Tracker server purchase.
- Show Simon how to view errors through otsdaq from artdaq.