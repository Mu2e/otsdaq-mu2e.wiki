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
- Work with CRV team end of June
- Work with STM team week 14-18 July


-- TDAQ (Eric) -- found a bug in artdaq with Pasha. Additional work in artdaq-core-mu2e on data decoders for Calo (offline impact). Helped get quote for Extmon firmware build server (Andrei will take to purchasing). Still waiting on quote for STM 40-core. 
Ryan: Synchronization tests which are showing issues with Loopback and Timestamping of the injection pulse delta Ts are not always mismatching (~5ns mismatches).


 - Open Issues:
 - Open Feature Requests:
 - Open Documentation Requests:




-- Tracker (Pasha) -- working with Eric on artdaq optimization/bug (Data Logger not closing output files). Tracker needs 10Khz steady running.
 - Open Issues: Data Logger not closing output files.
 - New Issues:
 - Feature Requests:
 - Documentation Requests: artdaq parameter effects.
 
-- Calo (Luca) -- testing 2nd disk after water leak. Want to test new firmware at HEERC sync tests. 15th of July at MC-2 with 1 ROC (tested fibers 1 month ago, should be ready to proceed).
 - Open Issues:
 - New Issues:
 - Feature Requests:
 - Documentation Requests:




-- CRV (Simon) -- have new FEB2 firmware to try with DTC-new-prefetch-always.
 - Open Issues:
 - New Issues:
 - Feature Requests:
 - Documentation Requests:




-- exMon (Andrei)
 - Open Issues:
 - New Issues:
 - Feature Requests:
 - Documentation Requests:




-- STM (George S.)
 - Open Issues:
 - New Issues:
 - Feature Requests:
 - Documentation Requests:


-- Accelerator
-- Solenoids
-- Muon Beamline
Alex: Received 18 feedthroughs, all looked fine receiving shipment (one flatten sleeve was ok). One MTP has a mirrored connector (does not require termination). One MTP has ch-4 & 5 swpaped. Alex will post slides to docdb. Alex will present another update at Tuesday’s integrations meeting.




-- TDAQ Action Items:
- Continue debugging of Data Logger with Tracker team
- Continue sync study delta T resolution