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
 - Open Feature Requests:
 - Open Documentation Requests:




-- Tracker (Pasha)
 - Open Issues:
 - New Issues:
 - Feature Requests:
 - Documentation Requests:
 
-- Calo (Luca) - Received enough fiber breakouts for installation. Started mounting on Disk 1; tested links with clock and data - no issues. 2 days from now, will move Disk 1. Want to test Friday in the hall. Test in hall is one DTC, one cassette, one MTP - only moving the detector side of the MTP.


Test will be 2 power supplies and laptop. 25m jumper MTP used to reach Calo ROC crates. Turn on 4 boards at a time to avoid heating issues.


Feedthroughs, we have seen 20 feedthroughs. Sent 2 back. And should receive last 3 feedthroughs in next week. 


Ryan’s Google spreadsheet Anaylsis of Alex/Joe data:
https://docs.google.com/spreadsheets/d/1zLm3VpIy6cDUPjvRPhEf0XTPvihUzfSrpCXDKem4nMM/edit?usp=sharing


George notes the magnetic response of connectors and showed images (attached):

How do minimizing risk? How to constrain or not? Tracker team not present.

<img width="618" height="407" alt="Screenshot 2025-09-09 at 10 06 40 AM" src="https://github.com/user-attachments/assets/c64b697f-8a1b-415a-9911-35d660515a07" />

 - Open Issues: 
 - New Issues:
 - Feature Requests:
 - Documentation Requests:




-- CRV (Simon)
- its really great to see the timing injection and loopbacks at IERC with two ROCs now
- there is the CRV FEB-II miniCRR this week *Thursday), that's our current focus. Taking data at Wideband with FEB-II now for that.
- FEB-II: currently, we see a timing issue between different FPGAs on the FEB-II (there are 4). We believe it's a firmware issue (phase of an 80MHz clock that drives the difitizers with respect to the 160MHz clock from the external oscillator). Jamieson is working on this.
 - Open Issues:
 - New Issues:
 - Feature Requests:
 - Documentation Requests:




-- exMon (Andrei) - Time is almost now to start installing networking/fibering. Thinking about the network topology. Want local switch to be a simple switch on a private network (dcs network 192.168.157.X). Local ExMon server (currently in Ryan’s office) will be connected to switch, and other NIC will connect to copper line provided by site networking. Need to open 2 tickets, one for simple switch fiber connection to DCS network; and one for copper line from server NIC to lab network. Fibers need to be pulled again (Timeline October).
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
