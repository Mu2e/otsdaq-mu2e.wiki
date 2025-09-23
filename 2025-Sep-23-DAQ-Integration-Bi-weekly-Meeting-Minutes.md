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

-- TDAQ Action Items:
- Continue work on sync studies at HEERC with CRV and Calo teams (see Simon's DAQ Ops slides). Would be good to get 2 Tracker ROCs involved.
- Finalize subsystem feedthrough selection.
 

-- TDAQ (Eric/Alex/Ryan) -- Alex says channel 6 and 12 large variations should be ignored - the device is contaminated. The channels should be considered good.
 - Open Issues:
 - Open Feature Requests:
 - Open Documentation Requests:




-- Tracker (Pasha) -- (not present) On the tracker side, we're configuring 2 servers in lab3, that is SLAM/networking, no specific requests to the project
 - Open Issues:
 - New Issues:
 - Feature Requests:
 - Documentation Requests:
 
-- Calo (Luca)
 - Open Issues: Calorimeter team wants 4 feedthroughs selected for the first flange assembly
 - New Issues:
 - Feature Requests:
 - Documentation Requests:




-- CRV (Simon) -- we had a FEB miniCRR two weeks ago. I don't think we have formal feedback, the team is "looking forward" to a larger scale test of the system (in the KPP configuration)
the CRV is preparing to potentially move over to MC-2 on October 1st, we'll keep the setups as we have them at IERC and Wideband
FEBII integration work: (as you know) ongoing work on what I would call secondary issues, some timeouts (identified many) and understand the actual data (timestamps better)
    - one of the main concerns over the last weeks was double peaks between FPGAs (on the same FEB) that change over time. A lot of progress around that, a combination of re-locking the external discrete PLL and, for the moment, manually aligning the phase (80MHz generated from a 160MHz) gets rid of this. We are trying to prove that the PLL stays locked.
I would characterize it as good progress with the synct test at IERC proofing the stability of the CRV ROC
Nathali (UVa) started to work on pre-fetching 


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




