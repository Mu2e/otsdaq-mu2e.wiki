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
 - Open Issues: Potential cooling issues being identified in the DAQ room. Calo-11 is not staying on because of DTC overtemp. G-2 nodes are hotter than Mu2e purchased nodes.
 - Open Feature Requests:
 - Open Documentation Requests:
<img width="1264" alt="image" src="https://github.com/user-attachments/assets/d2f3cb32-fcab-4ef3-9cf9-e554bc8ec6e4" />




-- Tracker (Pasha) -- 3 servers in Lab 3 are now running. Eric/SLAM helping.
 - Open Issues: 
 - New Issues: -- Would like Ryan’s help programming DTCs on new servers. 29 short 6” fibers needed (asking Joe if we have some onhand). .. then would try to bring up 3 stations.
 - Feature Requests:
 - Documentation Requests:
 
-- Calo (Luca) -- Calo team has been working on representing thresholds, etc for each ROC on otsdaq Configuration Tree.  Trying to take data with Event Builders in HEERC. 
 - Open Issues:
 - New Issues:
Need support getting working example at HEERC. No fragments being transferred, or no run number.. Having issues.
CFO → DTC sees counts, but no values counting in Grafana.
Eric is busy today, but Ryan can try to reuse Sidet
 - Feature Requests:
 - Documentation Requests:




-- CRV (Simon) -- moved 8 modules for KPP configuration in detector hall. Working to set them up. Will be 28 FEBs (2 power injectors, 2 ROCs). Going for ORC at the end of the week. 
 - Open Issues:
 - New Issues: Will need support with commissioning of KPP configuration.
 - Feature Requests:
 - Documentation Requests:




-- exMon (Andrei)
 - Open Issues:
 - New Issues:
 - Feature Requests:
 - Documentation Requests:




-- STM (George S.) -- the 2 production servers are installed for STM.
 - Open Issues:
 - New Issues: 
Need help with mongodb setup in new area.
Could use a review of the TCP Receiver Board Reader
TCP socket seems to always close after 30GB received
Would like to add metrics for more visibility
 - Feature Requests:
 - Documentation Requests:


-- Accelerator
-- Solenoids
-- Muon Beamline




-- TDAQ Action Items:
-- TDAQ Action Items:
> * Deepen understanding of cooling issues at MC-2 DAQ room.
> * Help Tracker program DTCs (complete)
> * Provide Tracker with 30 6” fibers
> * Help Calo take artdaq data at HEERC
> * Support CRV MC-2 commissioning (no immediate request)
> * Help STM review TCP Board Reader code
> * Help STM with mongodb setup at MC-2

