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


-- TDAQ (Eric)
 - Open Issues:
- Arnab: DAQ Room ORC scheduled for next week. 
- DTC temperatures     calo-11 (fan flow from top of the node to back. Top node has negative clearance):
    Firmware 2022 (burnin) -- 80 C bring down computers  (75 C is software shutdown)
    New EEPROM file -- 59, 50 C
Fan directly at server -- 57, 48 C
Server panel down, fan directly at server -- 55, 44 C
Front panel up, fan directly on DTCs -- 52, 46
Ideas: get fans in formfactor of HDDs. 
 Get stronger fans.
Bottom line: we have some ideas, but no plan we like yet.
<img width="180" height="220" alt="image" src="https://github.com/user-attachments/assets/7388ccd8-5055-42ab-95a1-57836f4dd3ed" />

 - Open Feature Requests:
 - Open Documentation Requests:




-- Tracker (Pasha)
- How do we two subsystems take independent runs with same CFO data and merge CFO events into their events.
- Timing chains can be independent. And individual DTCs can be independent. 
- Preparing for Tracker move. Tested 3 panels pre-move.
- DAQ team has availability ot help transition to ots.
 - Open Issues:
 - New Issues:
 - Feature Requests:
 - Documentation Requests:
 
-- Calo (Luca)
-  
 - Open Issues:
 - New Issues:
 - Feature Requests:
 - Documentation Requests:




-- CRV (Simon)
Over the last two weeks:
- significant ROC firmware changes to avoid buffer overflows (now proper data truncation), this was the key to make data taking at MC2 more stable
- remaining rare-ish issues with links that we are investigating, ones we are running, these are "issues" that happen once every few days (we think), so no large statistics yet, we did develop/find tools to investigate these issues a bit more over the last week (so have a bit of a plan)
 - Open Issues:What we need:
- -priv network ("our" switch) fixed, we are currently not running because of this (I did respond to the original ticket that was not closed yet)
- mu2e-crv-01 "back" when the interface is fixed/replaced (Eric has a open ticket, we postpone this last week because it took me a day to switch over to trk-01)
- if we could install disks to make /scratch a bit larger that would make life easier (for Log files in cases where things go wrong). The absence of this does not stop us from taking data.
- Offline release with latest changes from Ralf (which needs artdaq-core-mu2e tag) to get the crv-pass1 tests started. UPDATE from Ralf: last night we got the tag for artdaq-core-mu2e - now need new release of Offline (need Ray to update the env set).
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




-- TDAQ Action Items:
* IN PROGRESS - Deepen understanding of cooling issues at MC-2 DAQ room.
* DONE - Help Tracker program DTCs
* DONE - Provide Tracker with 30 6” fibers
* DONE - Help Calo take artdaq data at HEERC
* IN PROGRESS - Support CRV MC-2 commissioning (no immediate request)
* Help STM review TCP Board Reader code
* IN PROGRESS - Help STM with mongodb setup at MC-2
* DONE - Cable up the CRV ROC and power injector (2 each) to the management network this week
